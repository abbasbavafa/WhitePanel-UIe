

================================================================================
FILE: Kronos-master\finetune_csv\finetune_tokenizer.py
SIZE: 13741
SHA256: 4177A6C2CB537B2221490957B6C691E13990547C8E70C5B759FCE859D59266C3
================================================================================
import os
import sys
import json
import time
import random
import numpy as np
import torch
import torch.nn.functional as F
from torch.utils.data import DataLoader
from torch.utils.data.distributed import DistributedSampler
from time import gmtime, strftime
import datetime
import logging
from logging.handlers import RotatingFileHandler
import torch.distributed as dist
from torch.nn.parallel import DistributedDataParallel as DDP

sys.path.append("../")
from model import KronosTokenizer
from finetune_base_model import CustomKlineDataset
from config_loader import CustomFinetuneConfig


def set_seed(seed: int, rank: int = 0):
    actual_seed = seed
    random.seed(actual_seed)
    np.random.seed(actual_seed)
    torch.manual_seed(actual_seed)
    if torch.cuda.is_available():
        torch.cuda.manual_seed_all(actual_seed)
        torch.backends.cudnn.deterministic = True
        torch.backends.cudnn.benchmark = False


def get_model_size(model: torch.nn.Module) -> str:
    total_params = sum(p.numel() for p in model.parameters() if p.requires_grad)
    if total_params >= 1e9:
        return f"{total_params / 1e9:.1f}B"
    elif total_params >= 1e6:
        return f"{total_params / 1e6:.1f}M"
    else:
        return f"{total_params / 1e3:.1f}K"


def format_time(seconds: float) -> str:
    return str(datetime.timedelta(seconds=int(seconds)))


def setup_logging(exp_name: str, log_dir: str, rank: int = 0) -> logging.Logger:
    os.makedirs(log_dir, exist_ok=True)
    
    logger = logging.getLogger(f"tokenizer_training_rank_{rank}")
    logger.setLevel(logging.INFO)
    
    if logger.handlers:
        return logger
    
    log_file = os.path.join(log_dir, f"tokenizer_training_rank_{rank}.log")
    file_handler = RotatingFileHandler(
        log_file, 
        maxBytes=10*1024*1024,
        backupCount=5,
        encoding='utf-8'
    )
    file_handler.setLevel(logging.INFO)
    
    console_handler = None
    if rank == 0:
        console_handler = logging.StreamHandler()
        console_handler.setLevel(logging.INFO)
    
    formatter = logging.Formatter(
        '%(asctime)s - %(name)s - %(levelname)s - %(message)s',
        datefmt='%Y-%m-%d %H:%M:%S'
    )
    file_handler.setFormatter(formatter)
    if console_handler is not None:
        console_handler.setFormatter(formatter)
    
    logger.addHandler(file_handler)
    if console_handler is not None:
        logger.addHandler(console_handler)
    
    logger.info(f"=== Tokenizer Training Started ===")
    logger.info(f"Experiment Name: {exp_name}")
    logger.info(f"Log Directory: {log_dir}")
    logger.info(f"Rank: {rank}")
    logger.info(f"Timestamp: {datetime.datetime.now().strftime('%Y-%m-%d %H:%M:%S')}")
    
    return logger


def create_dataloaders(config):
    if not dist.is_available() or not dist.is_initialized() or dist.get_rank() == 0:
        print("Creating tokenizer training data loaders...")
    
    train_dataset = CustomKlineDataset(
        data_path=config.data_path,
        data_type="train",
        lookback_window=config.lookback_window,
        predict_window=config.predict_window,
        clip=config.clip,
        seed=config.seed,
        train_ratio=config.train_ratio,
        val_ratio=config.val_ratio,
        test_ratio=config.test_ratio
    )
    
    val_dataset = CustomKlineDataset(
        data_path=config.data_path,
        data_type="val",
        lookback_window=config.lookback_window,
        predict_window=config.predict_window,
        clip=config.clip,
        seed=config.seed + 1,
        train_ratio=config.train_ratio,
        val_ratio=config.val_ratio,
        test_ratio=config.test_ratio
    )
    
    use_ddp = dist.is_available() and dist.is_initialized()
    train_sampler = DistributedSampler(train_dataset, num_replicas=dist.get_world_size(), rank=dist.get_rank(), shuffle=True) if use_ddp else None
    val_sampler = DistributedSampler(val_dataset, num_replicas=dist.get_world_size(), rank=dist.get_rank(), shuffle=False, drop_last=False) if use_ddp else None

    train_loader = DataLoader(
        train_dataset,
        batch_size=config.batch_size,
        shuffle=(train_sampler is None),
        num_workers=config.num_workers,
        pin_memory=True,
        drop_last=True,
        sampler=train_sampler
    )
    
    val_loader = DataLoader(
        val_dataset,
        batch_size=config.batch_size,
        shuffle=False,
        num_workers=config.num_workers,
        pin_memory=True,
        drop_last=False,
        sampler=val_sampler
    )
    
    if not dist.is_available() or not dist.is_initialized() or dist.get_rank() == 0:
        print(f"Training set size: {len(train_dataset)}, Validation set size: {len(val_dataset)}")
    
    return train_loader, val_loader, train_dataset, val_dataset, train_sampler, val_sampler


def train_tokenizer(model, device, config, save_dir, logger):
    logger.info("Starting tokenizer training...")
    use_ddp = dist.is_available() and dist.is_initialized()
    rank = dist.get_rank() if use_ddp else 0
    world_size = dist.get_world_size() if use_ddp else 1
    
    train_loader, val_loader, train_dataset, val_dataset, train_sampler, val_sampler = create_dataloaders(config)
    
    optimizer = torch.optim.AdamW(
        model.parameters(),
        lr=config.tokenizer_learning_rate,
        weight_decay=config.adam_weight_decay
    )
    
    scheduler = torch.optim.lr_scheduler.OneCycleLR(
        optimizer,
        max_lr=config.tokenizer_learning_rate,
        steps_per_epoch=len(train_loader),
        epochs=config.tokenizer_epochs,
        pct_start=0.03,
        div_factor=10
    )
    
    if use_ddp:
        local_rank = int(os.environ.get("LOCAL_RANK", "0"))
        model = DDP(model, device_ids=[local_rank], output_device=local_rank, find_unused_parameters=False)

    best_val_loss = float("inf")
    batch_idx_global = 0
    
    accumulation_steps = getattr(config, 'accumulation_steps', 1)
    
    for epoch in range(config.tokenizer_epochs):
        epoch_start_time = time.time()
        model.train()
        
        train_dataset.set_epoch_seed(epoch * 10000)
        val_dataset.set_epoch_seed(0)
        if train_sampler is not None:
            train_sampler.set_epoch(epoch)
        
        for batch_idx, (ori_batch_x, _) in enumerate(train_loader):
            ori_batch_x = ori_batch_x.to(device, non_blocking=True)
            
            current_batch_total_loss = 0.0
            for j in range(accumulation_steps):
                start_idx = j * (ori_batch_x.shape[0] // accumulation_steps)
                end_idx = (j + 1) * (ori_batch_x.shape[0] // accumulation_steps)
                batch_x = ori_batch_x[start_idx:end_idx]
                
                zs, bsq_loss, _, _ = (model.module if use_ddp else model)(batch_x)
                z_pre, z = zs
                
                recon_loss_pre = F.mse_loss(z_pre, batch_x)
                recon_loss_all = F.mse_loss(z, batch_x)
                recon_loss = recon_loss_pre + recon_loss_all
                loss = (recon_loss + bsq_loss) / 2
                
                loss_scaled = loss / accumulation_steps
                current_batch_total_loss += loss.item()
                loss_scaled.backward()
            
            torch.nn.utils.clip_grad_norm_((model.module if use_ddp else model).parameters(), max_norm=2.0)
            optimizer.step()
            scheduler.step()
            optimizer.zero_grad()
            
            if (batch_idx_global + 1) % config.log_interval == 0:
                avg_loss = current_batch_total_loss / accumulation_steps
                lr = optimizer.param_groups[0]["lr"]
                log_msg = (f"[Epoch {epoch+1}/{config.tokenizer_epochs}, Step {batch_idx+1}/{len(train_loader)}] "
                          f"LR: {lr:.6f}, Loss: {avg_loss:.4f}")
                logger.info(log_msg)
                if rank == 0:
                    print(log_msg)
                
                detail_msg = (f"  - VQ Loss: {bsq_loss.item():.4f}\n"
                            f"  - Recon Loss Pre: {recon_loss_pre.item():.4f}\n"
                            f"  - Recon Loss All: {recon_loss_all.item():.4f}")
                logger.info(detail_msg)
                if rank == 0:
                    print(detail_msg)
            
            batch_idx_global += 1
        
        model.eval()
        tot_val_loss_sum_rank = 0.0
        val_sample_count_rank = 0
        
        with torch.no_grad():
            for ori_batch_x, _ in val_loader:
                ori_batch_x = ori_batch_x.to(device, non_blocking=True)
                zs, _, _, _ = (model.module if use_ddp else model)(ori_batch_x)
                _, z = zs
                val_loss_item = F.mse_loss(z, ori_batch_x)
                
                tot_val_loss_sum_rank += val_loss_item.item() * ori_batch_x.size(0)
                val_sample_count_rank += ori_batch_x.size(0)
        
        if use_ddp:
            tensor_sum = torch.tensor([tot_val_loss_sum_rank, val_sample_count_rank], dtype=torch.float64, device=device)
            dist.all_reduce(tensor_sum, op=dist.ReduceOp.SUM)
            tot_val_loss_all = tensor_sum[0].item()
            val_count_all = int(tensor_sum[1].item())
            avg_val_loss = (tot_val_loss_all / val_count_all) if val_count_all > 0 else 0.0
        else:
            avg_val_loss = tot_val_loss_sum_rank / val_sample_count_rank if val_sample_count_rank > 0 else 0
        
        epoch_time = time.time() - epoch_start_time
        epoch_summary = (f"\n--- Epoch {epoch+1}/{config.tokenizer_epochs} Summary ---\n"
                       f"Validation Loss: {avg_val_loss:.4f}\n"
                       f"Epoch Time: {format_time(epoch_time)}\n"
                       f"Total Training Time: {format_time(time.time() - epoch_start_time)}\n")
        logger.info(epoch_summary)
        if rank == 0:
            print(epoch_summary)
        
        if avg_val_loss < best_val_loss:
            best_val_loss = avg_val_loss
            if rank == 0:
                model_save_path = os.path.join(save_dir, "best_model")
                os.makedirs(model_save_path, exist_ok=True)
                (model.module if use_ddp else model).save_pretrained(model_save_path)
                save_msg = f"Best model saved to: {model_save_path} (validation loss: {best_val_loss:.4f})"
                logger.info(save_msg)
                print(save_msg)
    
    return best_val_loss


def main():
    import argparse
    
    parser = argparse.ArgumentParser(description='Kronos Tokenizer Fine-tuning Training')
    parser.add_argument('--config', type=str, default='config.yaml', 
                       help='Configuration file path (default: config.yaml)')
    args = parser.parse_args()
    
    config = CustomFinetuneConfig(args.config)

    device = torch.device("cuda" if torch.cuda.is_available() else "cpu")
    print(f"Using device: {device}")
    
    config = CustomFinetuneConfig(args.config)
    
    os.makedirs(config.tokenizer_save_path, exist_ok=True)
    
    log_dir = os.path.join(config.base_save_path, "logs")
    logger = setup_logging(config.exp_name, log_dir, 0)
    
    set_seed(config.seed)
    
    # 加载预训练tokenizer
    if getattr(config, 'pre_trained_tokenizer', True):
        logger.info("Loading pretrained tokenizer...")
        print("Loading pretrained tokenizer...")
        tokenizer = KronosTokenizer.from_pretrained(config.pretrained_tokenizer_path)
    else:
        print("pre_trained_tokenizer=False, randomly initializing Tokenizer architecture")
        import json, os
        cfg_path = os.path.join(config.pretrained_tokenizer_path, 'config.json')
        with open(cfg_path, 'r') as f:
            arch = json.load(f)
        tokenizer = KronosTokenizer(
            d_in=arch.get('d_in', 6),
            d_model=arch.get('d_model', 256),
            n_heads=arch.get('n_heads', 4),
            ff_dim=arch.get('ff_dim', 512),
            n_enc_layers=arch.get('n_enc_layers', 4),
            n_dec_layers=arch.get('n_dec_layers', 4),
            ffn_dropout_p=arch.get('ffn_dropout_p', 0.0),
            attn_dropout_p=arch.get('attn_dropout_p', 0.0),
            resid_dropout_p=arch.get('resid_dropout_p', 0.0),
            s1_bits=arch.get('s1_bits', 10),
            s2_bits=arch.get('s2_bits', 10),
            beta=arch.get('beta', 0.05),
            gamma0=arch.get('gamma0', 1.0),
            gamma=arch.get('gamma', 1.1),
            zeta=arch.get('zeta', 0.05),
            group_size=arch.get('group_size', 4)
        )
    tokenizer = tokenizer.to(device)
    
    model_size = get_model_size(tokenizer)
    logger.info(f"Tokenizer parameters: {model_size}")
    print(f"Tokenizer parameters: {model_size}")
    
    logger.info("=== Training Configuration ===")
    logger.info(f"Data path: {config.data_path}")
    logger.info(f"Lookback window: {config.lookback_window}")
    logger.info(f"Predict window: {config.predict_window}")
    logger.info(f"Batch size: {config.batch_size}")
    logger.info(f"Learning rate: {config.tokenizer_learning_rate}")
    logger.info(f"Training epochs: {config.tokenizer_epochs}")
    logger.info(f"Device: {device}")
    logger.info(f"Distributed training: False")
    
    logger.info("Starting tokenizer fine-tuning training...")
    print("Starting tokenizer fine-tuning training...")
    best_val_loss = train_tokenizer(tokenizer, device, config, config.tokenizer_save_path, logger)
    
    final_msg = f"Tokenizer training completed! Best validation loss: {best_val_loss:.4f}\nModel saved to: {config.tokenizer_save_path}"
    logger.info(final_msg)
    print(final_msg)


if __name__ == "__main__":
    main()
    



================================================================================
FILE: Kronos-master\finetune_csv\train_sequential.py
SIZE: 15358
SHA256: 6A2A8C95284767F85A5D9CCED71DCC0E2FC42C6E8CAE6BE1BFF81F059E83679E
================================================================================
import os
import sys
import time
import argparse
import torch
import torch.nn as nn
from torch.utils.data import DataLoader
import torch.distributed as dist

sys.path.append('../')
from model import Kronos, KronosTokenizer, KronosPredictor

from config_loader import CustomFinetuneConfig
from finetune_tokenizer import train_tokenizer, set_seed, setup_logging as setup_tokenizer_logging
from finetune_base_model import train_model, create_dataloaders, setup_logging as setup_basemodel_logging


class SequentialTrainer:
    
    def __init__(self, config_path: str = None):
        self.config = CustomFinetuneConfig(config_path)
        self.rank = int(os.environ.get("RANK", "0"))
        self.world_size = int(os.environ.get("WORLD_SIZE", "1"))
        self.local_rank = int(os.environ.get("LOCAL_RANK", str(self.config.device_id if hasattr(self.config, 'device_id') else 0)))
        self.device = self._setup_device()
        
        self.config.print_config_summary()
    
    def _setup_device(self):
        if self.config.use_cuda and torch.cuda.is_available():
            torch.cuda.set_device(self.local_rank)
            device = torch.device(f"cuda:{self.local_rank}")
        else:
            device = torch.device("cpu")
        
        if self.rank == 0:
            print(f"Using device: {device} (rank={self.rank}, world_size={self.world_size}, local_rank={self.local_rank})")
        return device
    
    def _setup_distributed(self):
        if self.world_size > 1 and torch.cuda.is_available():
            backend = os.environ.get("DIST_BACKEND", "nccl").lower()
            if not dist.is_initialized():
                dist.init_process_group(backend=backend)
            if self.rank == 0:
                print(f"Distributed training initialized: backend={backend}, world_size={self.world_size}")
        else:
            if self.rank == 0:
                print("Distributed training not enabled, using single GPU/CPU training")
    
    def _check_existing_models(self):
        tokenizer_exists = os.path.exists(self.config.tokenizer_best_model_path)
        basemodel_exists = os.path.exists(self.config.basemodel_best_model_path)
        
        print(f"Tokenizer model exists: {tokenizer_exists}")
        print(f"Basemodel model exists: {basemodel_exists}")
        
        return tokenizer_exists, basemodel_exists
    
    def _create_directories(self):
        os.makedirs(self.config.tokenizer_save_path, exist_ok=True)
        os.makedirs(self.config.basemodel_save_path, exist_ok=True)
        print(f"Created directory: {self.config.tokenizer_save_path}")
        print(f"Created directory: {self.config.basemodel_save_path}")
    
    def train_tokenizer_phase(self):
        print("\n" + "="*60)
        print("Starting Tokenizer Fine-tuning Phase")
        print("="*60)
        
        tokenizer_exists, _ = self._check_existing_models()
        if tokenizer_exists and self.config.skip_existing:
            print("Tokenizer model already exists, skipping training")
            return True
        
        log_dir = os.path.join(self.config.base_save_path, "logs")
        logger = setup_tokenizer_logging(self.config.exp_name, log_dir, self.rank)
        
        set_seed(self.config.seed)
        
        if getattr(self.config, 'pre_trained_tokenizer', True):
            logger.info("Loading pretrained tokenizer...")
            if self.rank == 0:
                print("Loading pretrained tokenizer...")
            tokenizer = KronosTokenizer.from_pretrained(self.config.pretrained_tokenizer_path)
        else:
            if self.rank == 0:
                print("pre_trained_tokenizer=False, randomly initializing Tokenizer architecture")
            import json
            cfg_path = os.path.join(self.config.pretrained_tokenizer_path, 'config.json')
            with open(cfg_path, 'r') as f:
                arch = json.load(f)
            tokenizer = KronosTokenizer(
                d_in=arch.get('d_in', 6),
                d_model=arch.get('d_model', 256),
                n_heads=arch.get('n_heads', 4),
                ff_dim=arch.get('ff_dim', 512),
                n_enc_layers=arch.get('n_enc_layers', 4),
                n_dec_layers=arch.get('n_dec_layers', 4),
                ffn_dropout_p=arch.get('ffn_dropout_p', 0.0),
                attn_dropout_p=arch.get('attn_dropout_p', 0.0),
                resid_dropout_p=arch.get('resid_dropout_p', 0.0),
                s1_bits=arch.get('s1_bits', 10),
                s2_bits=arch.get('s2_bits', 10),
                beta=arch.get('beta', 0.05),
                gamma0=arch.get('gamma0', 1.0),
                gamma=arch.get('gamma', 1.1),
                zeta=arch.get('zeta', 0.05),
                group_size=arch.get('group_size', 4)
            )
        tokenizer = tokenizer.to(self.device)
        
        model_size = sum(p.numel() for p in tokenizer.parameters())
        logger.info(f"Tokenizer parameters: {model_size:,}")
        if self.rank == 0:
            print(f"Tokenizer parameters: {model_size:,}")
        
        logger.info("=== Training Configuration ===")
        logger.info(f"Data path: {self.config.data_path}")
        logger.info(f"Lookback window: {self.config.lookback_window}")
        logger.info(f"Predict window: {self.config.predict_window}")
        logger.info(f"Batch size: {self.config.batch_size}")
        logger.info(f"Learning rate: {self.config.tokenizer_learning_rate}")
        logger.info(f"Training epochs: {self.config.tokenizer_epochs}")
        logger.info(f"Device: {self.device}")
        logger.info(f"Distributed training: False")
        
        logger.info("Starting tokenizer fine-tuning training...")
        if self.rank == 0:
            print("Starting tokenizer fine-tuning training...")
        start_time = time.time()
        best_val_loss = train_tokenizer(
            tokenizer,
            self.device,
            self.config,
            self.config.tokenizer_save_path,
            logger,
        )
        training_time = time.time() - start_time
        
        final_msg = f"Tokenizer training completed! Best validation loss: {best_val_loss:.4f}\nTraining time: {training_time/60:.2f} minutes\nModel saved to: {self.config.tokenizer_save_path}"
        logger.info(final_msg)
        if self.rank == 0:
            print(f"\n{final_msg}")
        
        return True
    
    def train_basemodel_phase(self):
        print("\n" + "="*60)
        print("Starting Basemodel Fine-tuning Phase")
        print("="*60)
        
        if getattr(self.config, 'pre_trained_tokenizer', True):
            if not os.path.exists(self.config.finetuned_tokenizer_path):
                raise FileNotFoundError(f"Fine-tuned tokenizer does not exist: {self.config.finetuned_tokenizer_path}")
        
        _, basemodel_exists = self._check_existing_models()
        if basemodel_exists and self.config.skip_existing:
            print("Basemodel model already exists, skipping training")
            return True
        
        log_dir = os.path.join(self.config.base_save_path, "logs")
        logger = setup_basemodel_logging(self.config.exp_name, log_dir, self.rank)
        
        set_seed(self.config.seed)
        
        if getattr(self.config, 'pre_trained_tokenizer', True):
            logger.info("Loading fine-tuned tokenizer...")
            if self.rank == 0:
                print("Loading fine-tuned tokenizer...")
            tokenizer = KronosTokenizer.from_pretrained(self.config.finetuned_tokenizer_path)
        else:
            if self.rank == 0:
                print("pre_trained_tokenizer=False, randomly initializing Tokenizer architecture for Predictor training")
            import json
            cfg_path = os.path.join(self.config.pretrained_tokenizer_path, 'config.json')
            with open(cfg_path, 'r') as f:
                arch = json.load(f)
            tokenizer = KronosTokenizer(
                d_in=arch.get('d_in', 6),
                d_model=arch.get('d_model', 256),
                n_heads=arch.get('n_heads', 4),
                ff_dim=arch.get('ff_dim', 512),
                n_enc_layers=arch.get('n_enc_layers', 4),
                n_dec_layers=arch.get('n_dec_layers', 4),
                ffn_dropout_p=arch.get('ffn_dropout_p', 0.0),
                attn_dropout_p=arch.get('attn_dropout_p', 0.0),
                resid_dropout_p=arch.get('resid_dropout_p', 0.0),
                s1_bits=arch.get('s1_bits', 10),
                s2_bits=arch.get('s2_bits', 10),
                beta=arch.get('beta', 0.05),
                gamma0=arch.get('gamma0', 1.0),
                gamma=arch.get('gamma', 1.1),
                zeta=arch.get('zeta', 0.05),
                group_size=arch.get('group_size', 4)
            )
        tokenizer = tokenizer.to(self.device)
        
        if getattr(self.config, 'pre_trained_predictor', True):
            logger.info("Loading pretrained predictor...")
            if self.rank == 0:
                print("Loading pretrained predictor...")
            model = Kronos.from_pretrained(self.config.pretrained_predictor_path)
        else:
            if self.rank == 0:
                print("pre_trained_predictor=False, randomly initializing Predictor architecture")
            import json
            cfg_path = os.path.join(self.config.pretrained_predictor_path, 'config.json')
            with open(cfg_path, 'r') as f:
                arch = json.load(f)
            print("model_config: ", arch)
            model = Kronos(
                s1_bits=arch.get('s1_bits', 10),
                s2_bits=arch.get('s2_bits', 10),
                n_layers=arch.get('n_layers', 12),
                d_model=arch.get('d_model', 832),
                n_heads=arch.get('n_heads', 16),
                ff_dim=arch.get('ff_dim', 2048),
                ffn_dropout_p=arch.get('ffn_dropout_p', 0.2),
                attn_dropout_p=arch.get('attn_dropout_p', 0.0),
                resid_dropout_p=arch.get('resid_dropout_p', 0.2),
                token_dropout_p=arch.get('token_dropout_p', 0.0),
                learn_te=arch.get('learn_te', True)
            )
        model = model.to(self.device)
        
        model_size = sum(p.numel() for p in model.parameters())
        logger.info(f"Model parameters: {model_size:,}")
        if self.rank == 0:
            print(f"Model parameters: {model_size:,}")
        
        logger.info("=== Training Configuration ===")
        logger.info(f"Data path: {self.config.data_path}")
        logger.info(f"Lookback window: {self.config.lookback_window}")
        logger.info(f"Predict window: {self.config.predict_window}")
        logger.info(f"Batch size: {self.config.batch_size}")
        logger.info(f"Learning rate: {self.config.predictor_learning_rate}")
        logger.info(f"Training epochs: {self.config.basemodel_epochs}")
        logger.info(f"Device: {self.device}")
        logger.info(f"Tokenizer path: {self.config.finetuned_tokenizer_path}")
        logger.info(f"Pretrained model path: {self.config.pretrained_predictor_path}")
        
        logger.info("Starting fine-tuning training...")
        if self.rank == 0:
            print("Starting fine-tuning training...")
        start_time = time.time()
        best_val_loss = train_model(
            model,
            tokenizer,
            self.device,
            self.config,
            self.config.basemodel_save_path,
            logger,
        )
        training_time = time.time() - start_time
        
        final_msg = f"Basemodel training completed! Best validation loss: {best_val_loss:.4f}\nTraining time: {training_time/60:.2f} minutes\nModel saved to: {self.config.basemodel_save_path}"
        logger.info(final_msg)
        if self.rank == 0:
            print(f"\n{final_msg}")
        
        return True
    
    def run_training(self):
        if self.rank == 0:
            print("Starting Kronos model sequential fine-tuning training")
            print(f"Experiment name: {self.config.experiment_name}")
            print(f"Experiment description: {self.config.experiment_description}")
        
        self._setup_distributed()
        
        self._create_directories()
        
        tokenizer_exists, basemodel_exists = self._check_existing_models()
        
        total_start_time = time.time()
        
        try:
            if self.config.train_tokenizer:
                success = self.train_tokenizer_phase()
                if not success:
                    print("Tokenizer training failed, terminating training")
                    return False
            else:
                print("Skipping Tokenizer training phase")
            
            if self.config.train_basemodel:
                success = self.train_basemodel_phase()
                if not success:
                    print("Basemodel training failed, terminating training")
                    return False
            else:
                print("Skipping Basemodel training phase")
            
            total_time = time.time() - total_start_time
            
            if self.rank == 0:
                print("\n" + "="*60)
                print("Training completed!")
                print("="*60)
                print(f"Total training time: {total_time/60:.2f} minutes")
                print(f"Tokenizer model: {self.config.tokenizer_best_model_path}")
                print(f"Basemodel model: {self.config.basemodel_best_model_path}")
                print("="*60)
            
            return True
            
        except Exception as e:
            if self.rank == 0:
                print(f"Error occurred during training: {str(e)}")
            import traceback
            traceback.print_exc()
            return False
        
        finally:
            pass


def main():
    parser = argparse.ArgumentParser(description='Kronos Model Sequential Fine-tuning Training')
    parser.add_argument('--config', type=str, default='config.yaml', 
                       help='Configuration file path (default: config.yaml)')
    parser.add_argument('--skip-tokenizer', action='store_true', 
                       help='Skip tokenizer training phase')
    parser.add_argument('--skip-basemodel', action='store_true', 
                       help='Skip basemodel training phase')
    parser.add_argument('--skip-existing', action='store_true', 
                       help='Skip training for existing models')
    
    args = parser.parse_args()
    
    trainer = SequentialTrainer(args.config)
    
    if args.skip_tokenizer:
        trainer.config.train_tokenizer = False
    if args.skip_basemodel:
        trainer.config.train_basemodel = False
    if args.skip_existing:
        trainer.config.skip_existing = True
    
    success = trainer.run_training()
    
    if success:
        print("Training completed successfully!")
        if dist.is_available() and dist.is_initialized():
            dist.barrier()
            dist.destroy_process_group()
        sys.exit(0)
    else:
        print("Training failed!")
        if dist.is_available() and dist.is_initialized():
            try:
                dist.barrier()
                dist.destroy_process_group()
            except Exception:
                pass
        sys.exit(1)


if __name__ == "__main__":
    main()



================================================================================
FILE: Kronos-master\model\__init__.py
SIZE: 412
SHA256: F8F856CA3FEDADCAAC97E196BE23D1AEDA1C3C9FFE8903D66D43EA3BCAC6240C
================================================================================
from .kronos import KronosTokenizer, Kronos, KronosPredictor

model_dict = {
    'kronos_tokenizer': KronosTokenizer,
    'kronos': Kronos,
    'kronos_predictor': KronosPredictor
}


def get_model_class(model_name):
    if model_name in model_dict:
        return model_dict[model_name]
    else:
        print(f"Model {model_name} not found in model_dict")
        raise NotImplementedError





================================================================================
FILE: Kronos-master\model\kronos.py
SIZE: 30133
SHA256: 0A5F90282E2039C2DE0771473419715C845DEF154896DBD0F5747837E6241032
================================================================================
import numpy as np
import pandas as pd
import torch
from huggingface_hub import PyTorchModelHubMixin
import sys

from tqdm import trange

sys.path.append("../")
from model.module import *


class KronosTokenizer(nn.Module, PyTorchModelHubMixin):
    """
    KronosTokenizer module for tokenizing input data using a hybrid quantization approach.

    This tokenizer utilizes a combination of encoder and decoder Transformer blocks
    along with the Binary Spherical Quantization (BSQuantizer) to compress and decompress input data.

    Args:
           d_in (int): Input dimension.
           d_model (int): Model dimension.
           n_heads (int): Number of attention heads.
           ff_dim (int): Feed-forward dimension.
           n_enc_layers (int): Number of encoder layers.
           n_dec_layers (int): Number of decoder layers.
           ffn_dropout_p (float): Dropout probability for feed-forward networks.
           attn_dropout_p (float): Dropout probability for attention mechanisms.
           resid_dropout_p (float): Dropout probability for residual connections.
           s1_bits (int): Number of bits for the pre token in BSQuantizer.
           s2_bits (int): Number of bits for the post token in BSQuantizer.
           beta (float): Beta parameter for BSQuantizer.
           gamma0 (float): Gamma0 parameter for BSQuantizer.
           gamma (float): Gamma parameter for BSQuantizer.
           zeta (float): Zeta parameter for BSQuantizer.
           group_size (int): Group size parameter for BSQuantizer.

    """

    def __init__(self, d_in, d_model, n_heads, ff_dim, n_enc_layers, n_dec_layers, ffn_dropout_p, attn_dropout_p, resid_dropout_p, s1_bits, s2_bits, beta, gamma0, gamma, zeta, group_size):

        super().__init__()
        self.d_in = d_in
        self.d_model = d_model
        self.n_heads = n_heads
        self.ff_dim = ff_dim
        self.enc_layers = n_enc_layers
        self.dec_layers = n_dec_layers
        self.ffn_dropout_p = ffn_dropout_p
        self.attn_dropout_p = attn_dropout_p
        self.resid_dropout_p = resid_dropout_p

        self.s1_bits = s1_bits
        self.s2_bits = s2_bits
        self.codebook_dim = s1_bits + s2_bits # Total dimension of the codebook after quantization
        self.embed = nn.Linear(self.d_in, self.d_model)
        self.head = nn.Linear(self.d_model, self.d_in)

        # Encoder Transformer Blocks
        self.encoder = nn.ModuleList([
            TransformerBlock(self.d_model, self.n_heads, self.ff_dim, self.ffn_dropout_p, self.attn_dropout_p, self.resid_dropout_p)
            for _ in range(self.enc_layers - 1)
        ])
        # Decoder Transformer Blocks
        self.decoder = nn.ModuleList([
            TransformerBlock(self.d_model, self.n_heads, self.ff_dim, self.ffn_dropout_p, self.attn_dropout_p, self.resid_dropout_p)
            for _ in range(self.dec_layers - 1)
        ])
        self.quant_embed = nn.Linear(in_features=self.d_model, out_features=self.codebook_dim) # Linear layer before quantization
        self.post_quant_embed_pre = nn.Linear(in_features=self.s1_bits, out_features=self.d_model) # Linear layer after quantization (pre part - s1 bits)
        self.post_quant_embed = nn.Linear(in_features=self.codebook_dim, out_features=self.d_model) # Linear layer after quantization (full codebook)
        self.tokenizer = BSQuantizer(self.s1_bits, self.s2_bits, beta, gamma0, gamma, zeta, group_size) # BSQuantizer module

    def forward(self, x):
        """
        Forward pass of the KronosTokenizer.

        Args:
            x (torch.Tensor): Input tensor of shape (batch_size, seq_len, d_in).

        Returns:
            tuple: A tuple containing:
                - tuple: (z_pre, z) - Reconstructed outputs from decoder with s1_bits and full codebook respectively,
                         both of shape (batch_size, seq_len, d_in).
                - torch.Tensor: bsq_loss - Loss from the BSQuantizer.
                - torch.Tensor: quantized - Quantized representation from BSQuantizer.
                - torch.Tensor: z_indices - Indices from the BSQuantizer.
        """
        z = self.embed(x)

        for layer in self.encoder:
            z = layer(z)

        z = self.quant_embed(z) # (B, T, codebook)

        bsq_loss, quantized, z_indices = self.tokenizer(z)

        quantized_pre = quantized[:, :, :self.s1_bits] # Extract the first part of quantized representation (s1_bits)
        z_pre = self.post_quant_embed_pre(quantized_pre)

        z = self.post_quant_embed(quantized)

        # Decoder layers (for pre part - s1 bits)
        for layer in self.decoder:
            z_pre = layer(z_pre)
        z_pre = self.head(z_pre)

        # Decoder layers (for full codebook)
        for layer in self.decoder:
            z = layer(z)
        z = self.head(z)

        return (z_pre, z), bsq_loss, quantized, z_indices

    def indices_to_bits(self, x, half=False):
        """
        Converts indices to bit representations and scales them.

        Args:
            x (torch.Tensor): Indices tensor.
            half (bool, optional): Whether to process only half of the codebook dimension. Defaults to False.

        Returns:
            torch.Tensor: Bit representation tensor.
        """
        if half:
            x1 = x[0] # Assuming x is a tuple of indices if half is True
            x2 = x[1]
            mask = 2 ** torch.arange(self.codebook_dim//2, device=x1.device, dtype=torch.long) # Create a mask for bit extraction
            x1 = (x1.unsqueeze(-1) & mask) != 0 # Extract bits for the first half
            x2 = (x2.unsqueeze(-1) & mask) != 0 # Extract bits for the second half
            x = torch.cat([x1, x2], dim=-1) # Concatenate the bit representations
        else:
            mask = 2 ** torch.arange(self.codebook_dim, device=x.device, dtype=torch.long) # Create a mask for bit extraction
            x = (x.unsqueeze(-1) & mask) != 0 # Extract bits

        x = x.float() * 2 - 1 # Convert boolean to bipolar (-1, 1)
        q_scale = 1. / (self.codebook_dim ** 0.5) # Scaling factor
        x = x * q_scale
        return x

    def encode(self, x, half=False):
        """
        Encodes the input data into quantized indices.

        Args:
            x (torch.Tensor): Input tensor of shape (batch_size, seq_len, d_in).
            half (bool, optional): Whether to use half quantization in BSQuantizer. Defaults to False.

        Returns:
            torch.Tensor: Quantized indices from BSQuantizer.
        """
        z = self.embed(x)
        for layer in self.encoder:
            z = layer(z)
        z = self.quant_embed(z)

        bsq_loss, quantized, z_indices = self.tokenizer(z, half=half, collect_metrics=False)
        return z_indices

    def decode(self, x, half=False):
        """
        Decodes quantized indices back to the input data space.

        Args:
            x (torch.Tensor): Quantized indices tensor.
            half (bool, optional): Whether the indices were generated with half quantization. Defaults to False.

        Returns:
            torch.Tensor: Reconstructed output tensor of shape (batch_size, seq_len, d_in).
        """
        quantized = self.indices_to_bits(x, half)
        z = self.post_quant_embed(quantized)
        for layer in self.decoder:
            z = layer(z)
        z = self.head(z)
        return z


class Kronos(nn.Module, PyTorchModelHubMixin):
    """
    Kronos Model.

    Args:
        s1_bits (int): Number of bits for pre tokens.
        s2_bits (int): Number of bits for post tokens.
        n_layers (int): Number of Transformer blocks.
        d_model (int): Dimension of the model's embeddings and hidden states.
        n_heads (int): Number of attention heads in the MultiheadAttention layers.
        ff_dim (int): Dimension of the feedforward network in the Transformer blocks.
        ffn_dropout_p (float): Dropout probability for the feedforward network.
        attn_dropout_p (float): Dropout probability for the attention layers.
        resid_dropout_p (float): Dropout probability for residual connections.
        token_dropout_p (float): Dropout probability for token embeddings.
        learn_te (bool): Whether to use learnable temporal embeddings.
    """

    def __init__(self, s1_bits, s2_bits, n_layers, d_model, n_heads, ff_dim, ffn_dropout_p, attn_dropout_p, resid_dropout_p, token_dropout_p, learn_te):
        super().__init__()
        self.s1_bits = s1_bits
        self.s2_bits = s2_bits
        self.n_layers = n_layers
        self.d_model = d_model
        self.n_heads = n_heads
        self.learn_te = learn_te
        self.ff_dim = ff_dim
        self.ffn_dropout_p = ffn_dropout_p
        self.attn_dropout_p = attn_dropout_p
        self.resid_dropout_p = resid_dropout_p
        self.token_dropout_p = token_dropout_p

        self.s1_vocab_size = 2 ** self.s1_bits
        self.token_drop = nn.Dropout(self.token_dropout_p)
        self.embedding = HierarchicalEmbedding(self.s1_bits, self.s2_bits, self.d_model)
        self.time_emb = TemporalEmbedding(self.d_model, self.learn_te)
        self.transformer = nn.ModuleList([
            TransformerBlock(self.d_model, self.n_heads, self.ff_dim, self.ffn_dropout_p, self.attn_dropout_p, self.resid_dropout_p)
            for _ in range(self.n_layers)
        ])
        self.norm = RMSNorm(self.d_model)
        self.dep_layer = DependencyAwareLayer(self.d_model)
        self.head = DualHead(self.s1_bits, self.s2_bits, self.d_model)
        self.apply(self._init_weights)

    def _init_weights(self, module):

        if isinstance(module, nn.Linear):
            nn.init.xavier_normal_(module.weight)
            if module.bias is not None:
                nn.init.zeros_(module.bias)
        elif isinstance(module, nn.Embedding):
            nn.init.normal_(module.weight, mean=0, std=self.embedding.d_model ** -0.5)
        elif isinstance(module, nn.LayerNorm):
            nn.init.ones_(module.weight)
            nn.init.zeros_(module.bias)
        elif isinstance(module, RMSNorm):
            nn.init.ones_(module.weight)

    def forward(self, s1_ids, s2_ids, stamp=None, padding_mask=None, use_teacher_forcing=False, s1_targets=None):
        """
        Args:
            s1_ids (torch.Tensor): Input tensor of s1 token IDs. Shape: [batch_size, seq_len]
            s2_ids (torch.Tensor): Input tensor of s2 token IDs. Shape: [batch_size, seq_len]
            stamp (torch.Tensor, optional): Temporal stamp tensor. Shape: [batch_size, seq_len]. Defaults to None.
            padding_mask (torch.Tensor, optional): Mask for padding tokens. Shape: [batch_size, seq_len]. Defaults to None.
            use_teacher_forcing (bool, optional): Whether to use teacher forcing for s1 decoding. Defaults to False.
            s1_targets (torch.Tensor, optional): Target s1 token IDs for teacher forcing. Shape: [batch_size, seq_len]. Defaults to None.

        Returns:
            Tuple[torch.Tensor, torch.Tensor]:
                - s1 logits: Logits for s1 token predictions. Shape: [batch_size, seq_len, s1_vocab_size]
                - s2_logits: Logits for s2 token predictions, conditioned on s1. Shape: [batch_size, seq_len, s2_vocab_size]
        """
        x = self.embedding([s1_ids, s2_ids])
        if stamp is not None:
            time_embedding = self.time_emb(stamp)
            x = x + time_embedding
        x = self.token_drop(x)

        for layer in self.transformer:
            x = layer(x, key_padding_mask=padding_mask)

        x = self.norm(x)

        s1_logits = self.head(x)

        if use_teacher_forcing:
            sibling_embed = self.embedding.emb_s1(s1_targets)
        else:
            s1_probs = F.softmax(s1_logits.detach(), dim=-1)
            sample_s1_ids = torch.multinomial(s1_probs.view(-1, self.s1_vocab_size), 1).view(s1_ids.shape)
            sibling_embed = self.embedding.emb_s1(sample_s1_ids)

        x2 = self.dep_layer(x, sibling_embed, key_padding_mask=padding_mask) # Dependency Aware Layer: Condition on s1 embeddings
        s2_logits = self.head.cond_forward(x2)
        return s1_logits, s2_logits

    def decode_s1(self, s1_ids, s2_ids, stamp=None, padding_mask=None):
        """
        Decodes only the s1 tokens.

        This method performs a forward pass to predict only s1 tokens. It returns the s1 logits
        and the context representation from the Transformer, which can be used for subsequent s2 decoding.

        Args:
            s1_ids (torch.Tensor): Input tensor of s1 token IDs. Shape: [batch_size, seq_len]
            s2_ids (torch.Tensor): Input tensor of s2 token IDs. Shape: [batch_size, seq_len]
            stamp (torch.Tensor, optional): Temporal stamp tensor. Shape: [batch_size, seq_len]. Defaults to None.
            padding_mask (torch.Tensor, optional): Mask for padding tokens. Shape: [batch_size, seq_len]. Defaults to None.

        Returns:
            Tuple[torch.Tensor, torch.Tensor]:
                - s1 logits: Logits for s1 token predictions. Shape: [batch_size, seq_len, s1_vocab_size]
                - context: Context representation from the Transformer. Shape: [batch_size, seq_len, d_model]
        """
        x = self.embedding([s1_ids, s2_ids])
        if stamp is not None:
            time_embedding = self.time_emb(stamp)
            x = x + time_embedding
        x = self.token_drop(x)

        for layer in self.transformer:
            x = layer(x, key_padding_mask=padding_mask)

        x = self.norm(x)

        s1_logits = self.head(x)
        return s1_logits, x

    def decode_s2(self, context, s1_ids, padding_mask=None):
        """
        Decodes the s2 tokens, conditioned on the context and s1 tokens.

        This method decodes s2 tokens based on a pre-computed context representation (typically from `decode_s1`)
        and the s1 token IDs. It uses the dependency-aware layer and the conditional s2 head to predict s2 tokens.

        Args:
            context (torch.Tensor): Context representation from the transformer (output of decode_s1).
                                     Shape: [batch_size, seq_len, d_model]
            s1_ids (torch.Tensor): Input tensor of s1 token IDs. Shape: [batch_size, seq_len]
            padding_mask (torch.Tensor, optional): Mask for padding tokens. Shape: [batch_size, seq_len]. Defaults to None.

        Returns:
            torch.Tensor: s2 logits. Shape: [batch_size, seq_len, s2_vocab_size]
        """
        sibling_embed = self.embedding.emb_s1(s1_ids)
        x2 = self.dep_layer(context, sibling_embed, key_padding_mask=padding_mask)
        return self.head.cond_forward(x2)


def top_k_top_p_filtering(
        logits,
        top_k: int = 0,
        top_p: float = 1.0,
        filter_value: float = -float("Inf"),
        min_tokens_to_keep: int = 1,
):
    """Filter a distribution of logits using top-k and/or nucleus (top-p) filtering
    Args:
        logits: logits distribution shape (batch size, vocabulary size)
        if top_k > 0: keep only top k tokens with highest probability (top-k filtering).
        if top_p < 1.0: keep the top tokens with cumulative probability >= top_p (nucleus filtering).
            Nucleus filtering is described in Holtzman et al. (http://arxiv.org/abs/1904.09751)
        Make sure we keep at least min_tokens_to_keep per batch example in the output
    From: https://gist.github.com/thomwolf/1a5a29f6962089e871b94cbd09daf317
    """
    if top_k > 0:
        top_k = min(max(top_k, min_tokens_to_keep), logits.size(-1))  # Safety check
        # Remove all tokens with a probability less than the last token of the top-k
        indices_to_remove = logits < torch.topk(logits, top_k)[0][..., -1, None]
        logits[indices_to_remove] = filter_value
        return logits

    if top_p < 1.0:
        sorted_logits, sorted_indices = torch.sort(logits, descending=True)
        cumulative_probs = torch.cumsum(F.softmax(sorted_logits, dim=-1), dim=-1)

        # Remove tokens with cumulative probability above the threshold (token with 0 are kept)
        sorted_indices_to_remove = cumulative_probs > top_p
        if min_tokens_to_keep > 1:
            # Keep at least min_tokens_to_keep (set to min_tokens_to_keep-1 because we add the first one below)
            sorted_indices_to_remove[..., :min_tokens_to_keep] = 0
        # Shift the indices to the right to keep also the first token above the threshold
        sorted_indices_to_remove[..., 1:] = sorted_indices_to_remove[..., :-1].clone()
        sorted_indices_to_remove[..., 0] = 0

        # scatter sorted tensors to original indexing
        indices_to_remove = sorted_indices_to_remove.scatter(1, sorted_indices, sorted_indices_to_remove)
        logits[indices_to_remove] = filter_value
        return logits


def sample_from_logits(logits, temperature=1.0, top_k=None, top_p=None, sample_logits=True):
    logits = logits / temperature
    if top_k is not None or top_p is not None:
        if top_k > 0 or top_p < 1.0:
            logits = top_k_top_p_filtering(logits, top_k=top_k, top_p=top_p)

    probs = F.softmax(logits, dim=-1)

    if not sample_logits:
        _, x = torch.topk(probs, k=1, dim=-1)
    else:
        x = torch.multinomial(probs, num_samples=1)

    return x


def auto_regressive_inference(tokenizer, model, x, x_stamp, y_stamp, max_context, pred_len, clip=5, T=1.0, top_k=0, top_p=0.99, sample_count=5, verbose=False):
    with torch.no_grad():
        x = torch.clip(x, -clip, clip)

        device = x.device
        x = x.unsqueeze(1).repeat(1, sample_count, 1, 1).reshape(-1, x.size(1), x.size(2)).to(device)
        x_stamp = x_stamp.unsqueeze(1).repeat(1, sample_count, 1, 1).reshape(-1, x_stamp.size(1), x_stamp.size(2)).to(device)
        y_stamp = y_stamp.unsqueeze(1).repeat(1, sample_count, 1, 1).reshape(-1, y_stamp.size(1), y_stamp.size(2)).to(device)

        x_token = tokenizer.encode(x, half=True)
        
        initial_seq_len = x.size(1)
        batch_size = x_token[0].size(0)
        total_seq_len = initial_seq_len + pred_len
        full_stamp = torch.cat([x_stamp, y_stamp], dim=1)

        generated_pre = x_token[0].new_empty(batch_size, pred_len)
        generated_post = x_token[1].new_empty(batch_size, pred_len)

        pre_buffer = x_token[0].new_zeros(batch_size, max_context)
        post_buffer = x_token[1].new_zeros(batch_size, max_context)
        buffer_len = min(initial_seq_len, max_context)
        if buffer_len > 0:
            start_idx = max(0, initial_seq_len - max_context)
            pre_buffer[:, :buffer_len] = x_token[0][:, start_idx:start_idx + buffer_len]
            post_buffer[:, :buffer_len] = x_token[1][:, start_idx:start_idx + buffer_len]

        if verbose:
            ran = trange
        else:
            ran = range
        for i in ran(pred_len):
            current_seq_len = initial_seq_len + i
            window_len = min(current_seq_len, max_context)

            if current_seq_len <= max_context:
                input_tokens = [
                    pre_buffer[:, :window_len],
                    post_buffer[:, :window_len]
                ]
            else:
                input_tokens = [pre_buffer, post_buffer]

            context_end = current_seq_len
            context_start = max(0, context_end - max_context)
            current_stamp = full_stamp[:, context_start:context_end, :].contiguous()

            s1_logits, context = model.decode_s1(input_tokens[0], input_tokens[1], current_stamp)
            s1_logits = s1_logits[:, -1, :]
            sample_pre = sample_from_logits(s1_logits, temperature=T, top_k=top_k, top_p=top_p, sample_logits=True)

            s2_logits = model.decode_s2(context, sample_pre)
            s2_logits = s2_logits[:, -1, :]
            sample_post = sample_from_logits(s2_logits, temperature=T, top_k=top_k, top_p=top_p, sample_logits=True)

            generated_pre[:, i] = sample_pre.squeeze(-1)
            generated_post[:, i] = sample_post.squeeze(-1)

            if current_seq_len < max_context:
                pre_buffer[:, current_seq_len] = sample_pre.squeeze(-1)
                post_buffer[:, current_seq_len] = sample_post.squeeze(-1)
            else:
                pre_buffer.copy_(torch.roll(pre_buffer, shifts=-1, dims=1))
                post_buffer.copy_(torch.roll(post_buffer, shifts=-1, dims=1))
                pre_buffer[:, -1] = sample_pre.squeeze(-1)
                post_buffer[:, -1] = sample_post.squeeze(-1)

        full_pre = torch.cat([x_token[0], generated_pre], dim=1)
        full_post = torch.cat([x_token[1], generated_post], dim=1)

        context_start = max(0, total_seq_len - max_context)
        input_tokens = [
            full_pre[:, context_start:total_seq_len].contiguous(),
            full_post[:, context_start:total_seq_len].contiguous()
        ]
        z = tokenizer.decode(input_tokens, half=True)
        z = z.reshape(-1, sample_count, z.size(1), z.size(2))
        preds = z.cpu().numpy()
        preds = np.mean(preds, axis=1)

        return preds


def calc_time_stamps(x_timestamp):
    time_df = pd.DataFrame()
    time_df['minute'] = x_timestamp.dt.minute
    time_df['hour'] = x_timestamp.dt.hour
    time_df['weekday'] = x_timestamp.dt.weekday
    time_df['day'] = x_timestamp.dt.day
    time_df['month'] = x_timestamp.dt.month
    return time_df


class KronosPredictor:

    def __init__(self, model, tokenizer, device=None, max_context=512, clip=5):
        self.tokenizer = tokenizer
        self.model = model
        self.max_context = max_context
        self.clip = clip
        self.price_cols = ['open', 'high', 'low', 'close']
        self.vol_col = 'volume'
        self.amt_vol = 'amount'
        self.time_cols = ['minute', 'hour', 'weekday', 'day', 'month']
        
        # Auto-detect device if not specified
        if device is None:
            if torch.cuda.is_available():
                device = "cuda:0"
            elif hasattr(torch.backends, 'mps') and torch.backends.mps.is_available():
                device = "mps"
            else:
                device = "cpu"
        
        self.device = device

        self.tokenizer = self.tokenizer.to(self.device)
        self.model = self.model.to(self.device)

    def generate(self, x, x_stamp, y_stamp, pred_len, T, top_k, top_p, sample_count, verbose):

        x_tensor = torch.from_numpy(np.array(x).astype(np.float32)).to(self.device)
        x_stamp_tensor = torch.from_numpy(np.array(x_stamp).astype(np.float32)).to(self.device)
        y_stamp_tensor = torch.from_numpy(np.array(y_stamp).astype(np.float32)).to(self.device)

        preds = auto_regressive_inference(self.tokenizer, self.model, x_tensor, x_stamp_tensor, y_stamp_tensor, self.max_context, pred_len,
                                          self.clip, T, top_k, top_p, sample_count, verbose)
        preds = preds[:, -pred_len:, :]
        return preds

    def predict(self, df, x_timestamp, y_timestamp, pred_len, T=1.0, top_k=0, top_p=0.9, sample_count=1, verbose=True):

        if not isinstance(df, pd.DataFrame):
            raise ValueError("Input must be a pandas DataFrame.")

        if not all(col in df.columns for col in self.price_cols):
            raise ValueError(f"Price columns {self.price_cols} not found in DataFrame.")

        df = df.copy()
        if self.vol_col not in df.columns:
            df[self.vol_col] = 0.0  # Fill missing volume with zeros
            df[self.amt_vol] = 0.0  # Fill missing amount with zeros
        if self.amt_vol not in df.columns and self.vol_col in df.columns:
            df[self.amt_vol] = df[self.vol_col] * df[self.price_cols].mean(axis=1)

        if df[self.price_cols + [self.vol_col, self.amt_vol]].isnull().values.any():
            raise ValueError("Input DataFrame contains NaN values in price or volume columns.")

        x_time_df = calc_time_stamps(x_timestamp)
        y_time_df = calc_time_stamps(y_timestamp)

        x = df[self.price_cols + [self.vol_col, self.amt_vol]].values.astype(np.float32)
        x_stamp = x_time_df.values.astype(np.float32)
        y_stamp = y_time_df.values.astype(np.float32)

        x_mean, x_std = np.mean(x, axis=0), np.std(x, axis=0)

        x = (x - x_mean) / (x_std + 1e-5)
        x = np.clip(x, -self.clip, self.clip)

        x = x[np.newaxis, :]
        x_stamp = x_stamp[np.newaxis, :]
        y_stamp = y_stamp[np.newaxis, :]

        preds = self.generate(x, x_stamp, y_stamp, pred_len, T, top_k, top_p, sample_count, verbose)

        preds = preds.squeeze(0)
        preds = preds * (x_std + 1e-5) + x_mean

        pred_df = pd.DataFrame(preds, columns=self.price_cols + [self.vol_col, self.amt_vol], index=y_timestamp)
        return pred_df


    def predict_batch(self, df_list, x_timestamp_list, y_timestamp_list, pred_len, T=1.0, top_k=0, top_p=0.9, sample_count=1, verbose=True):
        """
        Perform parallel (batch) prediction on multiple time series. All series must have the same historical length and prediction length (pred_len).

        Args:
            df_list (List[pd.DataFrame]): List of input DataFrames, each containing price columns and optional volume/amount columns.
            x_timestamp_list (List[pd.DatetimeIndex or Series]): List of timestamps corresponding to historical data, length should match the number of rows in each DataFrame.
            y_timestamp_list (List[pd.DatetimeIndex or Series]): List of future prediction timestamps, length should equal pred_len.
            pred_len (int): Number of prediction steps.
            T (float): Sampling temperature.
            top_k (int): Top-k filtering threshold.
            top_p (float): Top-p (nucleus sampling) threshold.
            sample_count (int): Number of parallel samples per series, automatically averaged internally.
            verbose (bool): Whether to display autoregressive progress.

        Returns:
            List[pd.DataFrame]: List of prediction results in the same order as input, each DataFrame contains
                                `open, high, low, close, volume, amount` columns, indexed by corresponding `y_timestamp`.
        """
        # Basic validation
        if not isinstance(df_list, (list, tuple)) or not isinstance(x_timestamp_list, (list, tuple)) or not isinstance(y_timestamp_list, (list, tuple)):
            raise ValueError("df_list, x_timestamp_list, y_timestamp_list must be list or tuple types.")
        if not (len(df_list) == len(x_timestamp_list) == len(y_timestamp_list)):
            raise ValueError("df_list, x_timestamp_list, y_timestamp_list must have consistent lengths.")

        num_series = len(df_list)

        x_list = []
        x_stamp_list = []
        y_stamp_list = []
        means = []
        stds = []
        seq_lens = []
        y_lens = []

        for i in range(num_series):
            df = df_list[i]
            if not isinstance(df, pd.DataFrame):
                raise ValueError(f"Input at index {i} is not a pandas DataFrame.")
            if not all(col in df.columns for col in self.price_cols):
                raise ValueError(f"DataFrame at index {i} is missing price columns {self.price_cols}.")

            df = df.copy()
            if self.vol_col not in df.columns:
                df[self.vol_col] = 0.0
                df[self.amt_vol] = 0.0
            if self.amt_vol not in df.columns and self.vol_col in df.columns:
                df[self.amt_vol] = df[self.vol_col] * df[self.price_cols].mean(axis=1)

            if df[self.price_cols + [self.vol_col, self.amt_vol]].isnull().values.any():
                raise ValueError(f"DataFrame at index {i} contains NaN values in price or volume columns.")

            x_timestamp = x_timestamp_list[i]
            y_timestamp = y_timestamp_list[i]

            x_time_df = calc_time_stamps(x_timestamp)
            y_time_df = calc_time_stamps(y_timestamp)

            x = df[self.price_cols + [self.vol_col, self.amt_vol]].values.astype(np.float32)
            x_stamp = x_time_df.values.astype(np.float32)
            y_stamp = y_time_df.values.astype(np.float32)

            if x.shape[0] != x_stamp.shape[0]:
                raise ValueError(f"Inconsistent lengths at index {i}: x has {x.shape[0]} vs x_stamp has {x_stamp.shape[0]}.")
            if y_stamp.shape[0] != pred_len:
                raise ValueError(f"y_timestamp length at index {i} should equal pred_len={pred_len}, got {y_stamp.shape[0]}.")

            x_mean, x_std = np.mean(x, axis=0), np.std(x, axis=0)
            x_norm = (x - x_mean) / (x_std + 1e-5)
            x_norm = np.clip(x_norm, -self.clip, self.clip)

            x_list.append(x_norm)
            x_stamp_list.append(x_stamp)
            y_stamp_list.append(y_stamp)
            means.append(x_mean)
            stds.append(x_std)

            seq_lens.append(x_norm.shape[0])
            y_lens.append(y_stamp.shape[0])

        # Require all series to have consistent historical and prediction lengths for batch processing
        if len(set(seq_lens)) != 1:
            raise ValueError(f"Parallel prediction requires all series to have consistent historical lengths, got: {seq_lens}")
        if len(set(y_lens)) != 1:
            raise ValueError(f"Parallel prediction requires all series to have consistent prediction lengths, got: {y_lens}")

        x_batch = np.stack(x_list, axis=0).astype(np.float32)           # (B, seq_len, feat)
        x_stamp_batch = np.stack(x_stamp_list, axis=0).astype(np.float32) # (B, seq_len, time_feat)
        y_stamp_batch = np.stack(y_stamp_list, axis=0).astype(np.float32) # (B, pred_len, time_feat)

        preds = self.generate(x_batch, x_stamp_batch, y_stamp_batch, pred_len, T, top_k, top_p, sample_count, verbose)
        # preds: (B, pred_len, feat)

        pred_dfs = []
        for i in range(num_series):
            preds_i = preds[i] * (stds[i] + 1e-5) + means[i]
            pred_df = pd.DataFrame(preds_i, columns=self.price_cols + [self.vol_col, self.amt_vol], index=y_timestamp_list[i])
            pred_dfs.append(pred_df)

        return pred_dfs




================================================================================
FILE: Kronos-master\model\module.py
SIZE: 23426
SHA256: A07EDBADC0E96804C8158C021BBC6063BB7CC43B34D7FC470D5C8FF2005A409F
================================================================================
import math

from einops import rearrange, reduce
import torch
import torch.nn as nn
from torch.autograd import Function
import torch.nn.functional as F


class DifferentiableEntropyFunction(Function):
    @staticmethod
    def forward(ctx, zq, basis, K, eps):
        zb = (zq + 1) / 2
        zi = ((zb * basis).sum(-1)).to(torch.int64)
        cnt = torch.scatter_reduce(torch.zeros(2 ** K, device=zq.device, dtype=zq.dtype),
                                   0,
                                   zi.flatten(),
                                   torch.ones_like(zi.flatten()).to(zq.dtype),
                                   'sum')
        prob = (cnt + eps) / (cnt + eps).sum()
        H = -(prob * torch.log(prob)).sum()
        ctx.save_for_backward(zq, zi, prob)
        ctx.K = K
        return H

    @staticmethod
    def backward(ctx, grad_output):
        zq, zi, prob = ctx.saved_tensors
        grad_array = -grad_output * (torch.log(prob) + 1) / zi.numel() / ctx.K
        reord_grad = grad_array[zi.flatten()].reshape(zi.shape)
        grad_input = reord_grad.unsqueeze(-1) * zq
        return grad_input, None, None, None, None


def codebook_entropy(zq, basis, K, eps=1e-4):
    return DifferentiableEntropyFunction.apply(zq, basis, K, eps)


class BinarySphericalQuantizer(nn.Module):
    def __init__(self, embed_dim, beta, gamma0, gamma, zeta,
                 input_format='bchw',
                 soft_entropy=True, group_size=9,
                 persample_entropy_compute='analytical',
                 cb_entropy_compute='group',
                 l2_norm=True,
                 inv_temperature=1):
        """
        Paper link: https://arxiv.org/pdf/2406.07548.pdf
        Here we use the official implementation of the BinarySphericalQuantizer.
        """
        super().__init__()
        self.embed_dim = embed_dim
        self.beta = beta  # loss weight for commit loss
        self.gamma0 = gamma0  # loss weight for entropy penalty
        self.gamma = gamma  # loss weight for entropy penalty
        self.zeta = zeta  # loss weight for entire entropy penalty
        self.input_format = input_format
        assert self.embed_dim % group_size == 0, "embed_dim must be divisible by group_size"
        self.num_groups = self.embed_dim // group_size
        self.group_size = group_size
        assert persample_entropy_compute in ['group', 'analytical'], "persample_entropy_compute must be either 'group' or 'analytical'"
        assert cb_entropy_compute in ['group', 'nce'], "cb_entropy_compute must be either 'group' or 'nce'"
        self.persample_entropy_compute = persample_entropy_compute
        self.cb_entropy_compute = cb_entropy_compute
        self.l2_norm = l2_norm
        self.inv_temperature = inv_temperature

        self.register_buffer('basis', 2 ** torch.arange(embed_dim - 1, -1, -1))
        self.register_buffer('group_basis', 2 ** torch.arange(group_size - 1, -1, -1))

        self.num_dimensions = 2 ** embed_dim
        self.bits_per_index = embed_dim

        # we only need to keep the codebook portion up to the group size
        # because we approximate the H loss with this subcode
        group_codes = torch.arange(2 ** self.group_size)
        group_codebook = self.indexes_to_codes(group_codes).float()[:, -group_size:]
        self.register_buffer('group_codebook', group_codebook, persistent=False)

        self.soft_entropy = soft_entropy  # soft_entropy: Sec 3.2 of https://arxiv.org/pdf/1911.05894.pdf

    def quantize(self, z):
        assert z.shape[-1] == self.embed_dim, f"Expected {self.embed_dim} dimensions, got {z.shape[-1]}"

        zhat = torch.where(z > 0,
                           torch.tensor(1, dtype=z.dtype, device=z.device),
                           torch.tensor(-1, dtype=z.dtype, device=z.device))
        return z + (zhat - z).detach()

    def forward(self, z, collect_metrics=True):
        # if self.input_format == 'bchw':
        #     z = rearrange(z, 'b c h w -> b h w c')
        zq = self.quantize(z)

        q_scale = 1. / (self.embed_dim ** 0.5) if self.l2_norm else 1.

        zq = zq * q_scale

        if not collect_metrics:
            return zq, zq.new_zeros(()), {}

        indices = self.codes_to_indexes(zq.detach())
        group_indices = self.codes_to_group_indexes(zq.detach())
        if not self.training:
            used_codes = torch.unique(indices, return_counts=False)
        else:
            used_codes = None

        if self.soft_entropy:
            persample_entropy, cb_entropy, avg_prob = self.soft_entropy_loss(z)
            entropy_penalty = self.gamma0 * persample_entropy - self.gamma * cb_entropy
        else:
            zb_by_sample = ((zq + 1) / 2).reshape(z.shape[0], -1, z.shape[-1]).to(torch.float32)
            persample_entropy = self.get_hard_per_sample_entropy(zb_by_sample)
            cb_entropy = codebook_entropy(zq, self.basis, self.embed_dim)
            entropy_penalty = self.gamma0 * persample_entropy - self.gamma * cb_entropy

        # commit loss
        commit_loss = self.beta * torch.mean(((zq.detach() - z) ** 2).sum(dim=-1))

        # if self.input_format == 'bchw':
        #     zq = rearrange(zq, 'b h w c -> b c h w')

        return (
            zq,
            commit_loss + self.zeta * entropy_penalty / self.inv_temperature,
            {"H": cb_entropy, "used_codes": used_codes, "indices": indices, "group_indices": group_indices,
             "avg_prob": avg_prob}
        )

    def soft_entropy_loss(self, z):
        # if we divide the code in subgroups of size group_size, the codebook will be of size 2 ** group_size
        # the sub-code is the last group_size bits of the full code
        group_code_book = self.group_codebook / (self.embed_dim ** 0.5 if self.l2_norm else 1)
        divided_z = rearrange(z, '... (g c) -> ... g c', c=self.group_size)

        # we calculate the distance between the divided_z and the codebook for each subgroup
        distance = - 2 * torch.einsum('... g c, d c ->... g d', divided_z, group_code_book)
        prob = (-distance * self.inv_temperature).softmax(dim=-1)
        if self.persample_entropy_compute == 'analytical':
            if self.l2_norm:
                p = torch.sigmoid(-4 * z / (self.embed_dim ** 0.5) * self.inv_temperature)
            else:
                p = torch.sigmoid(-4 * z * self.inv_temperature)
            prob = torch.stack([p, 1 - p], dim=-1)
            per_sample_entropy = self.get_entropy(prob, dim=-1, normalize=False).sum(dim=-1).mean()
        else:
            per_sample_entropy = self.get_entropy(prob, dim=-1, normalize=False).sum(dim=-1).mean()

        # macro average of the probability of each subgroup
        avg_prob = reduce(prob, '... g d ->g d', 'mean')
        codebook_entropy = self.get_entropy(avg_prob, dim=-1, normalize=False)

        # the approximation of the entropy is the sum of the entropy of each subgroup
        return per_sample_entropy, codebook_entropy.sum(), avg_prob

    def get_hard_per_sample_entropy(self, zb_by_sample):
        probs_per_dim = zb_by_sample.sum(1) / zb_by_sample.shape[1]
        persample_entropy = - probs_per_dim * torch.log(probs_per_dim + 1e-8) - (1 - probs_per_dim) * torch.log(1 - probs_per_dim + 1e-8)
        persample_entropy = persample_entropy.sum(-1)
        return persample_entropy.mean()

    def codes_to_indexes(self, zhat):
        """Converts a `code` to an index in the codebook.
        Args:
            zhat: A tensor of shape (B, ..., C) containing the codes. must be in {-1, 1}
        """
        assert zhat.shape[-1] == self.embed_dim, f"Expected {self.embed_dim} dimensions, got {zhat.shape[-1]}"
        return ((zhat + 1) / 2 * self.basis).sum(axis=-1).to(torch.int64)

    def codes_to_group_indexes(self, zhat):
        """Converts a `code` to a list of indexes (in groups) in the codebook.
        Args:
            zhat: A tensor of shape (B, ..., C) containing the codes. must be in {-1, 1}
        """
        zhat_in_group = rearrange(zhat, 'b ... (g c) -> b ... g c', c=self.group_size)
        return ((zhat_in_group + 1) / 2 * self.group_basis).sum(axis=-1).to(torch.int64)

    def indexes_to_codes(self, indices):
        """Inverse of `indexes_to_codes`."""
        indices = indices.unsqueeze(-1)
        codes_non_centered = torch.remainder(
            torch.floor_divide(indices, self.basis), 2
        )
        return codes_non_centered * 2 - 1

    def group_indexes_to_codes(self, group_indices):
        """Inverse of `group_indexes_to_codes`."""
        group_indices = group_indices.unsqueeze(-1)
        codes_non_centered = torch.remainder(
            torch.floor_divide(group_indices, self.group_basis), 2
        )
        codes_non_centered = rearrange(codes_non_centered, 'b ... g c -> b ... (g c)')
        return codes_non_centered * 2 - 1

    def get_entropy(self, count, dim=-1, eps=1e-4, normalize=True):
        if normalize:
            probs = (count + eps) / (count + eps).sum(dim=dim, keepdim=True)
        else:
            probs = count
        H = -(probs * torch.log(probs + 1e-8)).sum(dim=dim)
        return H

    def get_group_codebook_entry(self, group_indices):
        z_q = self.group_indexes_to_codes(group_indices)
        q_scale = 1. / (self.embed_dim ** 0.5) if self.l2_norm else 1.
        z_q = z_q * q_scale
        if self.input_format == 'bchw':
            h, w = int(z_q.shape[1] ** 0.5)
            assert h * w == z_q.shape[1], 'Invalid sequence length'
            z_q = rearrange(z_q, 'b (h w) c -> b c h w', h=h)
        return z_q

    def get_codebook_entry(self, indices):
        z_q = self.indexes_to_codes(indices)
        q_scale = 1. / (self.embed_dim ** 0.5) if self.l2_norm else 1.
        z_q = z_q * q_scale
        if self.input_format == 'bchw':
            h, w = int(z_q.shape[1] ** 0.5)
            assert h * w == z_q.shape[1], 'Invalid sequence length'
            z_q = rearrange(z_q, 'b (h w) c -> b c h w', h=h)
        return z_q


class BSQuantizer(nn.Module):

    def __init__(self, s1_bits, s2_bits, beta, gamma0, gamma, zeta, group_size):
        super().__init__()
        self.codebook_dim = s1_bits + s2_bits
        self.s1_bits = s1_bits
        self.s2_bits = s2_bits
        self.bsq = BinarySphericalQuantizer(self.codebook_dim, beta, gamma0, gamma, zeta, group_size=group_size)

    def bits_to_indices(self, bits):
        bits = (bits >= 0).to(torch.long)
        indices = 2 ** torch.arange(
            0,
            bits.shape[-1],
            1,
            dtype=torch.long,
            device=bits.device,
        )
        return (bits * indices).sum(-1)

    def forward(self, z, half=False, collect_metrics=True):
        z = F.normalize(z, dim=-1)
        quantized, bsq_loss, metrics = self.bsq(z, collect_metrics=collect_metrics)
        if half:
            q_pre = quantized[:, :, :self.s1_bits]
            q_post = quantized[:, :, self.s1_bits:]
            z_indices = [self.bits_to_indices(q_pre), self.bits_to_indices(q_post)]
        else:
            z_indices = self.bits_to_indices(quantized)
        return bsq_loss, quantized, z_indices


class RMSNorm(torch.nn.Module):
    def __init__(self, dim: int, eps: float = 1e-5):
        super().__init__()
        self.eps = eps
        self.weight = nn.Parameter(torch.ones(dim))

    def _norm(self, x):
        return x * torch.rsqrt(torch.mean(x * x, dim=-1, keepdim=True) + self.eps)

    def forward(self, x):
        output = self._norm(x.float()).type_as(x)
        return output * self.weight


class FeedForward(nn.Module):
    def __init__(self, d_model, ff_dim, ffn_dropout_p=0.0):
        super().__init__()

        self.w1 = nn.Linear(d_model, ff_dim, bias=False)
        self.w3 = nn.Linear(d_model, ff_dim, bias=False)
        self.w2 = nn.Linear(ff_dim, d_model, bias=False)
        self.ffn_dropout = nn.Dropout(ffn_dropout_p)

    def forward(self, x):
        return self.ffn_dropout(self.w2(F.silu(self.w1(x)) * self.w3(x)))


class RotaryPositionalEmbedding(nn.Module):
    def __init__(self, dim):
        super().__init__()
        inv_freq = 1.0 / (10000 ** (torch.arange(0, dim, 2).float() / dim))
        self.register_buffer("inv_freq", inv_freq)
        self.seq_len_cached = None
        self.cos_cached = None
        self.sin_cached = None

    def _update_cos_sin_cache(self, x, seq_len):
        if seq_len != self.seq_len_cached:
            self.seq_len_cached = seq_len
            t = torch.arange(seq_len, device=x.device).type_as(self.inv_freq)
            freqs = torch.einsum('i,j->ij', t, self.inv_freq)
            emb = torch.cat((freqs, freqs), dim=-1).to(x.device)
            self.cos_cached = emb.cos()[None, None, :, :]
            self.sin_cached = emb.sin()[None, None, :, :]
        return self.cos_cached, self.sin_cached

    def forward(self, q, k):
        cos, sin = self._update_cos_sin_cache(q, q.shape[-2])
        return (
            (q * cos) + (self._rotate_half(q) * sin),
            (k * cos) + (self._rotate_half(k) * sin),
        )

    def _rotate_half(self, x):
        x1, x2 = x.chunk(2, dim=-1)
        return torch.cat((-x2, x1), dim=-1)


class MultiHeadAttentionWithRoPE(nn.Module):
    def __init__(self, d_model, n_heads, attn_dropout_p=0.0, resid_dropout_p=0.0):
        super().__init__()
        self.d_model = d_model
        self.n_heads = n_heads
        self.head_dim = d_model // n_heads

        self.q_proj = nn.Linear(d_model, d_model)
        self.k_proj = nn.Linear(d_model, d_model)
        self.v_proj = nn.Linear(d_model, d_model)
        self.out_proj = nn.Linear(d_model, d_model)
        self.rotary = RotaryPositionalEmbedding(self.head_dim)
        self.attn_dropout_p = attn_dropout_p
        self.resid_dropout = nn.Dropout(resid_dropout_p)

    def forward(self, x, key_padding_mask=None):
        batch_size, seq_len, _ = x.shape

        q = self.q_proj(x).view(batch_size, seq_len, self.n_heads, self.head_dim).transpose(1, 2)
        k = self.k_proj(x).view(batch_size, seq_len, self.n_heads, self.head_dim).transpose(1, 2)
        v = self.v_proj(x).view(batch_size, seq_len, self.n_heads, self.head_dim).transpose(1, 2)

        q, k = self.rotary(q, k)

        if key_padding_mask is not None:
            attn_mask = key_padding_mask.unsqueeze(1).unsqueeze(2)  # [batch, 1, 1, seq_len]
            attn_mask = attn_mask.expand(-1, self.n_heads, seq_len, -1)  # [batch, n_heads, q_len, k_len]
        else:
            attn_mask = None

        attn_output = F.scaled_dot_product_attention(
            q, k, v,
            attn_mask=attn_mask,
            dropout_p=self.attn_dropout_p if self.training else 0.0,
            is_causal=True
        )

        attn_output = attn_output.transpose(1, 2).contiguous().view(batch_size, seq_len, self.d_model)
        return self.resid_dropout(self.out_proj(attn_output))


class MultiHeadCrossAttentionWithRoPE(nn.Module):
    def __init__(self, d_model, n_heads, attn_dropout_p=0.0, resid_dropout=0.0):
        super().__init__()
        self.d_model = d_model
        self.n_heads = n_heads
        self.head_dim = d_model // n_heads

        self.q_proj = nn.Linear(d_model, d_model)
        self.k_proj = nn.Linear(d_model, d_model)
        self.v_proj = nn.Linear(d_model, d_model)
        self.out_proj = nn.Linear(d_model, d_model)
        self.rotary = RotaryPositionalEmbedding(self.head_dim)
        self.attn_dropout_p = attn_dropout_p
        self.resid_dropout = nn.Dropout(resid_dropout)

    def forward(self, query, key, value, key_padding_mask=None):
        batch_size, q_len, _ = query.shape
        _, seq_len, _ = key.shape

        q = self.q_proj(query).view(batch_size, q_len, self.n_heads, self.head_dim).transpose(1, 2)
        k = self.k_proj(key).view(batch_size, seq_len, self.n_heads, self.head_dim).transpose(1, 2)
        v = self.v_proj(value).view(batch_size, seq_len, self.n_heads, self.head_dim).transpose(1, 2)

        q, k = self.rotary(q, k)

        if key_padding_mask is not None:
            attn_mask = key_padding_mask.unsqueeze(1).unsqueeze(2)
            attn_mask = attn_mask.expand(-1, self.n_heads, q_len, -1)
        else:
            attn_mask = None

        is_causal_flag = self.training

        attn_output = F.scaled_dot_product_attention(
            q, k, v,
            attn_mask=attn_mask,
            dropout_p=self.attn_dropout_p if self.training else 0.0,
            is_causal=is_causal_flag
        )

        attn_output = attn_output.transpose(1, 2).contiguous().view(batch_size, q_len, self.d_model)
        return self.resid_dropout(self.out_proj(attn_output))


class HierarchicalEmbedding(nn.Module):
    def __init__(self, s1_bits, s2_bits, d_model=256):
        super().__init__()
        self.s1_bits = s1_bits
        self.s2_bits = s2_bits

        vocab_s1 = 2 ** s1_bits
        vocab_s2 = 2 ** s2_bits

        self.emb_s1 = nn.Embedding(vocab_s1, d_model)
        self.emb_s2 = nn.Embedding(vocab_s2, d_model)
        self.d_model = d_model
        self.fusion_proj = nn.Linear(d_model * 2, d_model)

        nn.init.normal_(self.emb_s1.weight, mean=0, std=d_model ** -0.5)
        nn.init.normal_(self.emb_s2.weight, mean=0, std=d_model ** -0.5)

    def split_token(self, token_ids: torch.Tensor, s2_bits: int):
        """Inputs:
            token_ids (torch.Tensor): Composite token IDs of shape [batch_size, seq_len] or [N], each in range [0, 2^(s1_bits + s2_bits) - 1].
            s2_bits (int): Number of low bits used for the fine token (s2).
        """
        assert isinstance(s2_bits, int) and s2_bits > 0, "s2_bits must be a positive integer"

        t = token_ids.long()
        mask = (1 << s2_bits) - 1
        s2_ids = t & mask           # extract low bits
        s1_ids = t >> s2_bits       # extract high bits
        return s1_ids, s2_ids

    def forward(self, token_ids):
        """Inputs:
        token_ids:
            - tuple or list: (s1_ids, s2_ids), each of shape [batch_size, seq_len], or
            - torch.Tensor: composite token IDs of shape [batch_size, seq_len], which will be split into (s1_ids, s2_ids) internally.
        Output: [batch_size, seq_len, d_model]
        """
        if isinstance(token_ids, tuple) or isinstance(token_ids, list):
            s1_ids, s2_ids = token_ids
        else:
            s1_ids, s2_ids = self.split_token(token_ids, self.s2_bits)
        s1_emb = self.emb_s1(s1_ids) * math.sqrt(self.d_model)
        s2_emb = self.emb_s2(s2_ids) * math.sqrt(self.d_model)
        return self.fusion_proj(torch.cat([s1_emb, s2_emb], dim=-1))


class DependencyAwareLayer(nn.Module):
    def __init__(self, d_model, n_heads=4, attn_dropout_p=0.0, resid_dropout=0.0):
        super().__init__()
        self.cross_attn = MultiHeadCrossAttentionWithRoPE(d_model, n_heads, attn_dropout_p, resid_dropout)
        self.norm = RMSNorm(d_model)

    def forward(self, hidden_states, sibling_embed, key_padding_mask=None):
        """hidden_states: [batch, seq_len, d_model]
        sibling_embed: Embedding from another subtoken
        """
        attn_out = self.cross_attn(
            query=sibling_embed,
            key=hidden_states,
            value=hidden_states,
            key_padding_mask=key_padding_mask
        )
        return self.norm(hidden_states + attn_out)


class TransformerBlock(nn.Module):
    def __init__(self, d_model, n_heads, ff_dim=1024, ffn_dropout_p=0.0, attn_dropout_p=0.0, resid_dropout_p=0.0):
        super().__init__()
        self.norm1 = RMSNorm(d_model)
        self.self_attn = MultiHeadAttentionWithRoPE(d_model, n_heads, attn_dropout_p, resid_dropout_p)
        self.norm2 = RMSNorm(d_model)
        self.ffn = FeedForward(d_model, ff_dim, ffn_dropout_p)

    def forward(self, x, key_padding_mask=None):
        residual = x
        x = self.norm1(x)
        attn_out = self.self_attn(x, key_padding_mask=key_padding_mask)
        x = residual + attn_out

        residual = x
        x = self.norm2(x)
        ffn_out = self.ffn(x)
        x = residual + ffn_out
        return x


class DualHead(nn.Module):
    def __init__(self, s1_bits, s2_bits, d_model):
        super().__init__()
        self.vocab_s1 = 2 ** s1_bits
        self.vocab_s2 = 2 ** s2_bits
        self.proj_s1 = nn.Linear(d_model, self.vocab_s1)
        self.proj_s2 = nn.Linear(d_model, self.vocab_s2)

    def compute_loss(self, s1_logits, s2_logits, s1_targets, s2_targets, padding_mask=None):
        if padding_mask is not None:
            valid_mask = (padding_mask == 0)
            s1_logits = s1_logits[valid_mask]
            s2_logits = s2_logits[valid_mask]
            s1_targets = s1_targets[valid_mask]
            s2_targets = s2_targets[valid_mask]
            ce_s1 = F.cross_entropy(s1_logits, s1_targets)
            ce_s2 = F.cross_entropy(s2_logits, s2_targets)
        else:
            ce_s1 = F.cross_entropy(s1_logits.reshape(-1, self.vocab_s1), s1_targets.reshape(-1))
            ce_s2 = F.cross_entropy(s2_logits.reshape(-1, self.vocab_s2), s2_targets.reshape(-1))
        ce_loss = (ce_s1 + ce_s2) / 2
        return ce_loss, ce_s1, ce_s2

    def forward(self, x):
        return self.proj_s1(x)

    def cond_forward(self, x2):
        return self.proj_s2(x2)


class FixedEmbedding(nn.Module):
    def __init__(self, c_in, d_model):
        super(FixedEmbedding, self).__init__()

        w = torch.zeros(c_in, d_model).float()
        w.require_grad = False

        position = torch.arange(0, c_in).float().unsqueeze(1)
        div_term = (torch.arange(0, d_model, 2).float() * -(math.log(10000.0) / d_model)).exp()

        w[:, 0::2] = torch.sin(position * div_term)
        w[:, 1::2] = torch.cos(position * div_term)

        self.emb = nn.Embedding(c_in, d_model)
        self.emb.weight = nn.Parameter(w, requires_grad=False)

    def forward(self, x):
        return self.emb(x).detach()


class TemporalEmbedding(nn.Module):
    def __init__(self, d_model, learn_pe):
        super(TemporalEmbedding, self).__init__()

        minute_size = 60
        hour_size = 24
        weekday_size = 7
        day_size = 32
        month_size = 13

        Embed = FixedEmbedding if not learn_pe else nn.Embedding
        self.minute_embed = Embed(minute_size, d_model)
        self.hour_embed = Embed(hour_size, d_model)
        self.weekday_embed = Embed(weekday_size, d_model)
        self.day_embed = Embed(day_size, d_model)
        self.month_embed = Embed(month_size, d_model)

    def forward(self, x):
        x = x.long()

        minute_x = self.minute_embed(x[:, :, 0])
        hour_x = self.hour_embed(x[:, :, 1])
        weekday_x = self.weekday_embed(x[:, :, 2])
        day_x = self.day_embed(x[:, :, 3])
        month_x = self.month_embed(x[:, :, 4])

        return hour_x + weekday_x + day_x + month_x + minute_x











================================================================================
FILE: Kronos-master\tests\data\generate_regression_output.py
SIZE: 2814
SHA256: 66E29271B0AB2D5A5EE2464598B3D44E60A0A97F71F2887951B1FE59288BB826
================================================================================
import random
from pathlib import Path

import numpy as np
import pandas as pd
import torch

from model import Kronos, KronosPredictor, KronosTokenizer


TEST_DATA_ROOT = Path(__file__).parent
INPUT_DATA_PATH = TEST_DATA_ROOT / "regression_input.csv"
OUTPUT_DATA_DIR = TEST_DATA_ROOT
MAX_CTX_LEN = 512
TEST_CTX_LEN = [512, 256]
PRED_LEN = 8
FEATURE_NAMES = ["open", "high", "low", "close", "volume", "amount"]

MODEL_REVISION = "901c26c1332695a2a8f243eb2f37243a37bea320"
TOKENIZER_REVISION = "0e0117387f39004a9016484a186a908917e22426"
SEED = 123

DEVICE = "cpu"


def set_seed(seed: int) -> None:
    random.seed(seed)
    np.random.seed(seed)
    torch.manual_seed(seed)
    if torch.backends.cudnn.is_available():
        torch.backends.cudnn.deterministic = True
        torch.backends.cudnn.benchmark = False


def generate_output(ctx_len: int) -> None:
    if ctx_len > MAX_CTX_LEN:
        raise ValueError(
            f"Context length for output generation ({ctx_len}) "
            f"cannot exceed maximum context length ({MAX_CTX_LEN})."
        )

    context_df = df.iloc[:ctx_len].copy()
    future_timestamps = df["timestamps"].iloc[
        ctx_len : ctx_len + PRED_LEN
    ].reset_index(drop=True)

    tokenizer = KronosTokenizer.from_pretrained("NeoQuasar/Kronos-Tokenizer-base", revision=TOKENIZER_REVISION)
    model = Kronos.from_pretrained("NeoQuasar/Kronos-small", revision=MODEL_REVISION)
    tokenizer.eval()
    model.eval()

    predictor = KronosPredictor(
        model, tokenizer, device=DEVICE, max_context=MAX_CTX_LEN
    )

    with torch.no_grad():
        pred_df = predictor.predict(
            df=context_df[FEATURE_NAMES].reset_index(drop=True),
            x_timestamp=context_df["timestamps"].reset_index(drop=True),
            y_timestamp=future_timestamps,
            pred_len=PRED_LEN,
            T=1.0,
            top_k=1,
            top_p=1.0,
            verbose=False,
            sample_count=1,
        )

    if pred_df.shape != (PRED_LEN, len(FEATURE_NAMES)):
        raise ValueError(f"Unexpected prediction shape: {pred_df.shape}")

    output_df = pred_df.reset_index(drop=True)
    output_df["timestamps"] = future_timestamps
    output_df = output_df[["timestamps"] + FEATURE_NAMES]
    output_df.to_csv(OUTPUT_DATA_DIR / f"regression_output_{ctx_len}.csv", index=False)
    print(f"Saved {ctx_len} fixture to {OUTPUT_DATA_DIR / f'regression_output_{ctx_len}.csv'}")


if __name__ == "__main__":
    set_seed(SEED)


    df = pd.read_csv(INPUT_DATA_PATH, parse_dates=["timestamps"])
    if df.shape[0] < MAX_CTX_LEN + PRED_LEN:
        raise ValueError(
            f"Input data must have at least {MAX_CTX_LEN + PRED_LEN} rows, "
            f"found {df.shape[0]} instead."
        )

    for ctx_len in TEST_CTX_LEN:
        generate_output(ctx_len)



================================================================================
FILE: Kronos-master\tests\test_kronos_regression.py
SIZE: 5326
SHA256: 527E74D137C40E2567477754CDA43C649552287BF11AB27A1E31FF0E3706A0C4
================================================================================
import random
from pathlib import Path

import numpy as np
import pandas as pd
import pytest
import torch
from tqdm import tqdm

from model import Kronos, KronosPredictor, KronosTokenizer

TEST_DATA_ROOT = Path(__file__).parent / "data"
INPUT_DATA_PATH = TEST_DATA_ROOT / "regression_input.csv"

# Regression test configuration
OUTPUT_DATA_DIR = TEST_DATA_ROOT
TEST_CTX_LEN = [512, 256]
PRED_LEN = 8
REL_TOLERANCE = 1e-5
FEATURE_NAMES = ["open", "high", "low", "close", "volume", "amount"]

# MSE regression test configuration
MSE_SAMPLE_SIZE = 4
MSE_CTX_LEN = [512, 256]
MSE_EXPECTED = [0.008979, 0.003741]
MSE_PRED_LEN = 30
MSE_TOLERANCE = 0.000001
MSE_FEATURE_NAMES = ["open", "high", "low", "close"]

MODEL_REVISION = "901c26c1332695a2a8f243eb2f37243a37bea320"
TOKENIZER_REVISION = "0e0117387f39004a9016484a186a908917e22426"
MAX_CTX_LEN = 512
SEED = 123
DEVICE = "cpu"

def set_seed(seed: int) -> None:
    random.seed(seed)
    np.random.seed(seed)
    torch.manual_seed(seed)
    if torch.backends.cudnn.is_available():
        torch.backends.cudnn.deterministic = True
        torch.backends.cudnn.benchmark = False


@pytest.mark.parametrize("context_len", TEST_CTX_LEN)
def test_kronos_predictor_regression(context_len):
    set_seed(SEED)

    expected_output_path = OUTPUT_DATA_DIR / f"regression_output_{context_len}.csv"
    df = pd.read_csv(INPUT_DATA_PATH, parse_dates=["timestamps"])
    expected_df = pd.read_csv(expected_output_path, parse_dates=["timestamps"])

    if df.shape[0] < context_len + len(expected_df):
        raise ValueError("Example data does not contain enough rows for the regression test.")

    context_df = df.iloc[:context_len].copy()
    context_features = context_df[FEATURE_NAMES].reset_index(drop=True)
    x_timestamp = context_df["timestamps"].reset_index(drop=True)
    future_timestamp = df["timestamps"].iloc[context_len:context_len + len(expected_df)].reset_index(drop=True)
    expected = expected_df[FEATURE_NAMES].values.astype(np.float32)

    tokenizer = KronosTokenizer.from_pretrained("NeoQuasar/Kronos-Tokenizer-base", revision=TOKENIZER_REVISION)
    model = Kronos.from_pretrained("NeoQuasar/Kronos-small", revision=MODEL_REVISION)
    tokenizer.eval()
    model.eval()

    predictor = KronosPredictor(model, tokenizer, device=DEVICE, max_context=MAX_CTX_LEN)

    with torch.no_grad():
        pred_df = predictor.predict(
            df=context_features,
            x_timestamp=x_timestamp,
            y_timestamp=future_timestamp,
            pred_len=expected.shape[0],
            T=1.0,
            top_k=1,
            top_p=1.0,
            verbose=False,
            sample_count=1,
        )

    obtained = pred_df[FEATURE_NAMES].to_numpy(dtype=np.float32)

    abs_diff = np.abs(obtained - expected)
    rel_diff = abs_diff / (np.abs(expected) + 1e-9)
    print(f"Abs diff: {np.max(abs_diff)}, Rel diff: {np.max(rel_diff)}")

    np.testing.assert_allclose(obtained, expected, rtol=REL_TOLERANCE)

@pytest.mark.parametrize("context_len, expected_mse", zip(MSE_CTX_LEN, MSE_EXPECTED))
def test_kronos_predictor_mse(context_len, expected_mse):
    set_seed(SEED)

    df = pd.read_csv(INPUT_DATA_PATH, parse_dates=["timestamps"])
    if df.shape[0] <= context_len + MSE_PRED_LEN:
        raise ValueError("Example data does not contain enough rows for the random sample regression test.")

    tokenizer = KronosTokenizer.from_pretrained("NeoQuasar/Kronos-Tokenizer-base", revision=TOKENIZER_REVISION)
    model = Kronos.from_pretrained("NeoQuasar/Kronos-small", revision=MODEL_REVISION)
    tokenizer.eval()
    model.eval()

    predictor = KronosPredictor(model, tokenizer, device=DEVICE, max_context=MAX_CTX_LEN)

    valid_region = df.iloc[context_len : df.shape[0] - MSE_PRED_LEN]
    if valid_region.shape[0] < MSE_SAMPLE_SIZE:
        raise ValueError("Not enough data points to draw the requested random samples.")

    sampled_rows = valid_region.sample(n=MSE_SAMPLE_SIZE, random_state=SEED).sort_index()

    mse_values = []
    sample_indices = sampled_rows.index.to_list()
    with torch.no_grad():
        for row_idx in tqdm(sample_indices):
            context_slice = df.iloc[row_idx - context_len : row_idx].copy()
            future_slice = df.iloc[row_idx : row_idx + MSE_PRED_LEN].copy()

            pred_df = predictor.predict(
                df=context_slice[FEATURE_NAMES].reset_index(drop=True),
                x_timestamp=context_slice["timestamps"].reset_index(drop=True),
                y_timestamp=future_slice["timestamps"].reset_index(drop=True),
                pred_len=MSE_PRED_LEN,
                T=1.0,
                top_k=1,
                top_p=1.0,
                verbose=False,
                sample_count=1,
            )

            obtained = pred_df[MSE_FEATURE_NAMES].to_numpy(dtype=np.float32)
            expected = future_slice[MSE_FEATURE_NAMES].to_numpy(dtype=np.float32)
            mse_values.append(float(np.mean((obtained - expected) ** 2)))

    assert len(mse_values) == MSE_SAMPLE_SIZE, f"Expected {MSE_SAMPLE_SIZE} MSE values, got {len(mse_values)}."

    mse = np.mean(mse_values).item()
    mse_diff = mse - expected_mse
    print(f"Average MSE: {mse} (Diff vs expected: {mse_diff:+})")

    assert abs(mse_diff) <= MSE_TOLERANCE, f"MSE {mse} differs from expected {expected_mse}"



================================================================================
FILE: Kronos-master\webui\app.py
SIZE: 30464
SHA256: 7C2EF7FD28097674805A39DCFDF5918E4030B1F1E9CDDA905ED4B7D2D63672F8
================================================================================
import os
import pandas as pd
import numpy as np
import json
import plotly.graph_objects as go
import plotly.utils
from flask import Flask, render_template, request, jsonify
from flask_cors import CORS
import sys
import warnings
import datetime
warnings.filterwarnings('ignore')

# Add project root directory to path
sys.path.append(os.path.dirname(os.path.dirname(os.path.abspath(__file__))))

try:
    from model import Kronos, KronosTokenizer, KronosPredictor
    MODEL_AVAILABLE = True
except ImportError:
    MODEL_AVAILABLE = False
    print("Warning: Kronos model cannot be imported, will use simulated data for demonstration")

app = Flask(__name__)
CORS(app)

# Global variables to store models
tokenizer = None
model = None
predictor = None

# Available model configurations
AVAILABLE_MODELS = {
    'kronos-mini': {
        'name': 'Kronos-mini',
        'model_id': 'NeoQuasar/Kronos-mini',
        'tokenizer_id': 'NeoQuasar/Kronos-Tokenizer-2k',
        'context_length': 2048,
        'params': '4.1M',
        'description': 'Lightweight model, suitable for fast prediction'
    },
    'kronos-small': {
        'name': 'Kronos-small',
        'model_id': 'NeoQuasar/Kronos-small',
        'tokenizer_id': 'NeoQuasar/Kronos-Tokenizer-base',
        'context_length': 512,
        'params': '24.7M',
        'description': 'Small model, balanced performance and speed'
    },
    'kronos-base': {
        'name': 'Kronos-base',
        'model_id': 'NeoQuasar/Kronos-base',
        'tokenizer_id': 'NeoQuasar/Kronos-Tokenizer-base',
        'context_length': 512,
        'params': '102.3M',
        'description': 'Base model, provides better prediction quality'
    }
}

def load_data_files():
    """Scan data directory and return available data files"""
    data_dir = os.path.join(os.path.dirname(os.path.dirname(os.path.abspath(__file__))), 'data')
    data_files = []
    
    if os.path.exists(data_dir):
        for file in os.listdir(data_dir):
            if file.endswith(('.csv', '.feather')):
                file_path = os.path.join(data_dir, file)
                file_size = os.path.getsize(file_path)
                data_files.append({
                    'name': file,
                    'path': file_path,
                    'size': f"{file_size / 1024:.1f} KB" if file_size < 1024*1024 else f"{file_size / (1024*1024):.1f} MB"
                })
    
    return data_files

def load_data_file(file_path):
    """Load data file"""
    try:
        if file_path.endswith('.csv'):
            df = pd.read_csv(file_path)
        elif file_path.endswith('.feather'):
            df = pd.read_feather(file_path)
        else:
            return None, "Unsupported file format"
        
        # Check required columns
        required_cols = ['open', 'high', 'low', 'close']
        if not all(col in df.columns for col in required_cols):
            return None, f"Missing required columns: {required_cols}"
        
        # Process timestamp column
        if 'timestamps' in df.columns:
            df['timestamps'] = pd.to_datetime(df['timestamps'])
        elif 'timestamp' in df.columns:
            df['timestamps'] = pd.to_datetime(df['timestamp'])
        elif 'date' in df.columns:
            # If column name is 'date', rename it to 'timestamps'
            df['timestamps'] = pd.to_datetime(df['date'])
        else:
            # If no timestamp column exists, create one
            df['timestamps'] = pd.date_range(start='2024-01-01', periods=len(df), freq='1H')
        
        # Ensure numeric columns are numeric type
        for col in ['open', 'high', 'low', 'close']:
            df[col] = pd.to_numeric(df[col], errors='coerce')
        
        # Process volume column (optional)
        if 'volume' in df.columns:
            df['volume'] = pd.to_numeric(df['volume'], errors='coerce')
        
        # Process amount column (optional, but not used for prediction)
        if 'amount' in df.columns:
            df['amount'] = pd.to_numeric(df['amount'], errors='coerce')
        
        # Remove rows containing NaN values
        df = df.dropna()
        
        return df, None
        
    except Exception as e:
        return None, f"Failed to load file: {str(e)}"

def save_prediction_results(file_path, prediction_type, prediction_results, actual_data, input_data, prediction_params):
    """Save prediction results to file"""
    try:
        # Create prediction results directory
        results_dir = os.path.join(os.path.dirname(os.path.abspath(__file__)), 'prediction_results')
        os.makedirs(results_dir, exist_ok=True)
        
        # Generate filename
        timestamp = datetime.datetime.now().strftime('%Y%m%d_%H%M%S')
        filename = f'prediction_{timestamp}.json'
        filepath = os.path.join(results_dir, filename)
        
        # Prepare data for saving
        save_data = {
            'timestamp': datetime.datetime.now().isoformat(),
            'file_path': file_path,
            'prediction_type': prediction_type,
            'prediction_params': prediction_params,
            'input_data_summary': {
                'rows': len(input_data),
                'columns': list(input_data.columns),
                'price_range': {
                    'open': {'min': float(input_data['open'].min()), 'max': float(input_data['open'].max())},
                    'high': {'min': float(input_data['high'].min()), 'max': float(input_data['high'].max())},
                    'low': {'min': float(input_data['low'].min()), 'max': float(input_data['low'].max())},
                    'close': {'min': float(input_data['close'].min()), 'max': float(input_data['close'].max())}
                },
                'last_values': {
                    'open': float(input_data['open'].iloc[-1]),
                    'high': float(input_data['high'].iloc[-1]),
                    'low': float(input_data['low'].iloc[-1]),
                    'close': float(input_data['close'].iloc[-1])
                }
            },
            'prediction_results': prediction_results,
            'actual_data': actual_data,
            'analysis': {}
        }
        
        # If actual data exists, perform comparison analysis
        if actual_data and len(actual_data) > 0:
            # Calculate continuity analysis
            if len(prediction_results) > 0 and len(actual_data) > 0:
                last_pred = prediction_results[0]  # First prediction point
            first_actual = actual_data[0]      # First actual point
                
            save_data['analysis']['continuity'] = {
                    'last_prediction': {
                        'open': last_pred['open'],
                        'high': last_pred['high'],
                        'low': last_pred['low'],
                        'close': last_pred['close']
                    },
                    'first_actual': {
                        'open': first_actual['open'],
                        'high': first_actual['high'],
                        'low': first_actual['low'],
                        'close': first_actual['close']
                    },
                    'gaps': {
                        'open_gap': abs(last_pred['open'] - first_actual['open']),
                        'high_gap': abs(last_pred['high'] - first_actual['high']),
                        'low_gap': abs(last_pred['low'] - first_actual['low']),
                        'close_gap': abs(last_pred['close'] - first_actual['close'])
                    },
                    'gap_percentages': {
                        'open_gap_pct': (abs(last_pred['open'] - first_actual['open']) / first_actual['open']) * 100,
                        'high_gap_pct': (abs(last_pred['high'] - first_actual['high']) / first_actual['high']) * 100,
                        'low_gap_pct': (abs(last_pred['low'] - first_actual['low']) / first_actual['low']) * 100,
                        'close_gap_pct': (abs(last_pred['close'] - first_actual['close']) / first_actual['close']) * 100
                    }
                }
        
        # Save to file
        with open(filepath, 'w', encoding='utf-8') as f:
            json.dump(save_data, f, indent=2, ensure_ascii=False)
        
        print(f"Prediction results saved to: {filepath}")
        return filepath
        
    except Exception as e:
        print(f"Failed to save prediction results: {e}")
        return None

def create_prediction_chart(df, pred_df, lookback, pred_len, actual_df=None, historical_start_idx=0):
    """Create prediction chart"""
    # Use specified historical data start position, not always from the beginning of df
    if historical_start_idx + lookback + pred_len <= len(df):
        # Display lookback historical points + pred_len prediction points starting from specified position
        historical_df = df.iloc[historical_start_idx:historical_start_idx+lookback]
        prediction_range = range(historical_start_idx+lookback, historical_start_idx+lookback+pred_len)
    else:
        # If data is insufficient, adjust to maximum available range
        available_lookback = min(lookback, len(df) - historical_start_idx)
        available_pred_len = min(pred_len, max(0, len(df) - historical_start_idx - available_lookback))
        historical_df = df.iloc[historical_start_idx:historical_start_idx+available_lookback]
        prediction_range = range(historical_start_idx+available_lookback, historical_start_idx+available_lookback+available_pred_len)
    
    # Create chart
    fig = go.Figure()
    
    # Add historical data (candlestick chart)
    fig.add_trace(go.Candlestick(
        x=historical_df['timestamps'] if 'timestamps' in historical_df.columns else historical_df.index,
        open=historical_df['open'],
        high=historical_df['high'],
        low=historical_df['low'],
        close=historical_df['close'],
        name='Historical Data (400 data points)',
        increasing_line_color='#26A69A',
        decreasing_line_color='#EF5350'
    ))
    
    # Add prediction data (candlestick chart)
    if pred_df is not None and len(pred_df) > 0:
        # Calculate prediction data timestamps - ensure continuity with historical data
        if 'timestamps' in df.columns and len(historical_df) > 0:
            # Start from the last timestamp of historical data, create prediction timestamps with the same time interval
            last_timestamp = historical_df['timestamps'].iloc[-1]
            time_diff = df['timestamps'].iloc[1] - df['timestamps'].iloc[0] if len(df) > 1 else pd.Timedelta(hours=1)
            
            pred_timestamps = pd.date_range(
                start=last_timestamp + time_diff,
                periods=len(pred_df),
                freq=time_diff
            )
        else:
            # If no timestamps, use index
            pred_timestamps = range(len(historical_df), len(historical_df) + len(pred_df))
        
        fig.add_trace(go.Candlestick(
            x=pred_timestamps,
            open=pred_df['open'],
            high=pred_df['high'],
            low=pred_df['low'],
            close=pred_df['close'],
            name='Prediction Data (120 data points)',
            increasing_line_color='#66BB6A',
            decreasing_line_color='#FF7043'
        ))
    
    # Add actual data for comparison (if exists)
    if actual_df is not None and len(actual_df) > 0:
        # Actual data should be in the same time period as prediction data
        if 'timestamps' in df.columns:
            # Actual data should use the same timestamps as prediction data to ensure time alignment
            if 'pred_timestamps' in locals():
                actual_timestamps = pred_timestamps
            else:
                # If no prediction timestamps, calculate from the last timestamp of historical data
                if len(historical_df) > 0:
                    last_timestamp = historical_df['timestamps'].iloc[-1]
                    time_diff = df['timestamps'].iloc[1] - df['timestamps'].iloc[0] if len(df) > 1 else pd.Timedelta(hours=1)
                    actual_timestamps = pd.date_range(
                        start=last_timestamp + time_diff,
                        periods=len(actual_df),
                        freq=time_diff
                    )
                else:
                    actual_timestamps = range(len(historical_df), len(historical_df) + len(actual_df))
        else:
            actual_timestamps = range(len(historical_df), len(historical_df) + len(actual_df))
        
        fig.add_trace(go.Candlestick(
            x=actual_timestamps,
            open=actual_df['open'],
            high=actual_df['high'],
            low=actual_df['low'],
            close=actual_df['close'],
            name='Actual Data (120 data points)',
            increasing_line_color='#FF9800',
            decreasing_line_color='#F44336'
        ))
    
    # Update layout
    fig.update_layout(
        title='Kronos Financial Prediction Results - 400 Historical Points + 120 Prediction Points vs 120 Actual Points',
        xaxis_title='Time',
        yaxis_title='Price',
        template='plotly_white',
        height=600,
        showlegend=True
    )
    
    # Ensure x-axis time continuity
    if 'timestamps' in historical_df.columns:
        # Get all timestamps and sort them
        all_timestamps = []
        if len(historical_df) > 0:
            all_timestamps.extend(historical_df['timestamps'])
        if 'pred_timestamps' in locals():
            all_timestamps.extend(pred_timestamps)
        if 'actual_timestamps' in locals():
            all_timestamps.extend(actual_timestamps)
        
        if all_timestamps:
            all_timestamps = sorted(all_timestamps)
            fig.update_xaxes(
                range=[all_timestamps[0], all_timestamps[-1]],
                rangeslider_visible=False,
                type='date'
            )
    
    return json.dumps(fig, cls=plotly.utils.PlotlyJSONEncoder)

@app.route('/')
def index():
    """Home page"""
    return render_template('index.html')

@app.route('/api/data-files')
def get_data_files():
    """Get available data file list"""
    data_files = load_data_files()
    return jsonify(data_files)

@app.route('/api/load-data', methods=['POST'])
def load_data():
    """Load data file"""
    try:
        data = request.get_json()
        file_path = data.get('file_path')
        
        if not file_path:
            return jsonify({'error': 'File path cannot be empty'}), 400
        
        df, error = load_data_file(file_path)
        if error:
            return jsonify({'error': error}), 400
        
        # Detect data time frequency
        def detect_timeframe(df):
            if len(df) < 2:
                return "Unknown"
            
            time_diffs = []
            for i in range(1, min(10, len(df))):  # Check first 10 time differences
                diff = df['timestamps'].iloc[i] - df['timestamps'].iloc[i-1]
                time_diffs.append(diff)
            
            if not time_diffs:
                return "Unknown"
            
            # Calculate average time difference
            avg_diff = sum(time_diffs, pd.Timedelta(0)) / len(time_diffs)
            
            # Convert to readable format
            if avg_diff < pd.Timedelta(minutes=1):
                return f"{avg_diff.total_seconds():.0f} seconds"
            elif avg_diff < pd.Timedelta(hours=1):
                return f"{avg_diff.total_seconds() / 60:.0f} minutes"
            elif avg_diff < pd.Timedelta(days=1):
                return f"{avg_diff.total_seconds() / 3600:.0f} hours"
            else:
                return f"{avg_diff.days} days"
        
        # Return data information
        data_info = {
            'rows': len(df),
            'columns': list(df.columns),
            'start_date': df['timestamps'].min().isoformat() if 'timestamps' in df.columns else 'N/A',
            'end_date': df['timestamps'].max().isoformat() if 'timestamps' in df.columns else 'N/A',
            'price_range': {
                'min': float(df[['open', 'high', 'low', 'close']].min().min()),
                'max': float(df[['open', 'high', 'low', 'close']].max().max())
            },
            'prediction_columns': ['open', 'high', 'low', 'close'] + (['volume'] if 'volume' in df.columns else []),
            'timeframe': detect_timeframe(df)
        }
        
        return jsonify({
            'success': True,
            'data_info': data_info,
            'message': f'Successfully loaded data, total {len(df)} rows'
        })
        
    except Exception as e:
        return jsonify({'error': f'Failed to load data: {str(e)}'}), 500

@app.route('/api/predict', methods=['POST'])
def predict():
    """Perform prediction"""
    try:
        data = request.get_json()
        file_path = data.get('file_path')
        lookback = int(data.get('lookback', 400))
        pred_len = int(data.get('pred_len', 120))
        
        # Get prediction quality parameters
        temperature = float(data.get('temperature', 1.0))
        top_p = float(data.get('top_p', 0.9))
        sample_count = int(data.get('sample_count', 1))
        
        if not file_path:
            return jsonify({'error': 'File path cannot be empty'}), 400
        
        # Load data
        df, error = load_data_file(file_path)
        if error:
            return jsonify({'error': error}), 400
        
        if len(df) < lookback:
            return jsonify({'error': f'Insufficient data length, need at least {lookback} rows'}), 400
        
        # Perform prediction
        if MODEL_AVAILABLE and predictor is not None:
            try:
                # Use real Kronos model
                # Only use necessary columns: OHLCV, excluding amount
                required_cols = ['open', 'high', 'low', 'close']
                if 'volume' in df.columns:
                    required_cols.append('volume')
                
                # Process time period selection
                start_date = data.get('start_date')
                
                if start_date:
                    # Custom time period - fix logic: use data within selected window
                    start_dt = pd.to_datetime(start_date)
                    
                    # Find data after start time
                    mask = df['timestamps'] >= start_dt
                    time_range_df = df[mask]
                    
                    # Ensure sufficient data: lookback + pred_len
                    if len(time_range_df) < lookback + pred_len:
                        return jsonify({'error': f'Insufficient data from start time {start_dt.strftime("%Y-%m-%d %H:%M")}, need at least {lookback + pred_len} data points, currently only {len(time_range_df)} available'}), 400
                    
                    # Use first lookback data points within selected window for prediction
                    x_df = time_range_df.iloc[:lookback][required_cols]
                    x_timestamp = time_range_df.iloc[:lookback]['timestamps']
                    
                    # Use last pred_len data points within selected window as actual values
                    y_timestamp = time_range_df.iloc[lookback:lookback+pred_len]['timestamps']
                    
                    # Calculate actual time period length
                    start_timestamp = time_range_df['timestamps'].iloc[0]
                    end_timestamp = time_range_df['timestamps'].iloc[lookback+pred_len-1]
                    time_span = end_timestamp - start_timestamp
                    
                    prediction_type = f"Kronos model prediction (within selected window: first {lookback} data points for prediction, last {pred_len} data points for comparison, time span: {time_span})"
                else:
                    # Use latest data
                    x_df = df.iloc[:lookback][required_cols]
                    x_timestamp = df.iloc[:lookback]['timestamps']
                    y_timestamp = df.iloc[lookback:lookback+pred_len]['timestamps']
                    prediction_type = "Kronos model prediction (latest data)"
                
                # Ensure timestamps are Series format, not DatetimeIndex, to avoid .dt attribute error in Kronos model
                if isinstance(x_timestamp, pd.DatetimeIndex):
                    x_timestamp = pd.Series(x_timestamp, name='timestamps')
                if isinstance(y_timestamp, pd.DatetimeIndex):
                    y_timestamp = pd.Series(y_timestamp, name='timestamps')
                
                pred_df = predictor.predict(
                    df=x_df,
                    x_timestamp=x_timestamp,
                    y_timestamp=y_timestamp,
                    pred_len=pred_len,
                    T=temperature,
                    top_p=top_p,
                    sample_count=sample_count
                )
                
            except Exception as e:
                return jsonify({'error': f'Kronos model prediction failed: {str(e)}'}), 500
        else:
            return jsonify({'error': 'Kronos model not loaded, please load model first'}), 400
        
        # Prepare actual data for comparison (if exists)
        actual_data = []
        actual_df = None
        
        if start_date:  # Custom time period
            # Fix logic: use data within selected window
            # Prediction uses first 400 data points within selected window
            # Actual data should be last 120 data points within selected window
            start_dt = pd.to_datetime(start_date)
            
            # Find data starting from start_date
            mask = df['timestamps'] >= start_dt
            time_range_df = df[mask]
            
            if len(time_range_df) >= lookback + pred_len:
                # Get last 120 data points within selected window as actual values
                actual_df = time_range_df.iloc[lookback:lookback+pred_len]
                
                for i, (_, row) in enumerate(actual_df.iterrows()):
                    actual_data.append({
                        'timestamp': row['timestamps'].isoformat(),
                        'open': float(row['open']),
                        'high': float(row['high']),
                        'low': float(row['low']),
                        'close': float(row['close']),
                        'volume': float(row['volume']) if 'volume' in row else 0,
                        'amount': float(row['amount']) if 'amount' in row else 0
                    })
        else:  # Latest data
            # Prediction uses first 400 data points
            # Actual data should be 120 data points after first 400 data points
            if len(df) >= lookback + pred_len:
                actual_df = df.iloc[lookback:lookback+pred_len]
                for i, (_, row) in enumerate(actual_df.iterrows()):
                    actual_data.append({
                        'timestamp': row['timestamps'].isoformat(),
                        'open': float(row['open']),
                        'high': float(row['high']),
                        'low': float(row['low']),
                        'close': float(row['close']),
                        'volume': float(row['volume']) if 'volume' in row else 0,
                        'amount': float(row['amount']) if 'amount' in row else 0
                    })
        
        # Create chart - pass historical data start position
        if start_date:
            # Custom time period: find starting position of historical data in original df
            start_dt = pd.to_datetime(start_date)
            mask = df['timestamps'] >= start_dt
            historical_start_idx = df[mask].index[0] if len(df[mask]) > 0 else 0
        else:
            # Latest data: start from beginning
            historical_start_idx = 0
        
        chart_json = create_prediction_chart(df, pred_df, lookback, pred_len, actual_df, historical_start_idx)
        
        # Prepare prediction result data - fix timestamp calculation logic
        if 'timestamps' in df.columns:
            if start_date:
                # Custom time period: use selected window data to calculate timestamps
                start_dt = pd.to_datetime(start_date)
                mask = df['timestamps'] >= start_dt
                time_range_df = df[mask]
                
                if len(time_range_df) >= lookback:
                    # Calculate prediction timestamps starting from last time point of selected window
                    last_timestamp = time_range_df['timestamps'].iloc[lookback-1]
                    time_diff = df['timestamps'].iloc[1] - df['timestamps'].iloc[0]
                    future_timestamps = pd.date_range(
                        start=last_timestamp + time_diff,
                        periods=pred_len,
                        freq=time_diff
                    )
                else:
                    future_timestamps = []
            else:
                # Latest data: calculate from last time point of entire data file
                last_timestamp = df['timestamps'].iloc[-1]
                time_diff = df['timestamps'].iloc[1] - df['timestamps'].iloc[0]
                future_timestamps = pd.date_range(
                    start=last_timestamp + time_diff,
                    periods=pred_len,
                    freq=time_diff
                )
        else:
            future_timestamps = range(len(df), len(df) + pred_len)
        
        prediction_results = []
        for i, (_, row) in enumerate(pred_df.iterrows()):
            prediction_results.append({
                'timestamp': future_timestamps[i].isoformat() if i < len(future_timestamps) else f"T{i}",
                'open': float(row['open']),
                'high': float(row['high']),
                'low': float(row['low']),
                'close': float(row['close']),
                'volume': float(row['volume']) if 'volume' in row else 0,
                'amount': float(row['amount']) if 'amount' in row else 0
            })
        
        # Save prediction results to file
        try:
            save_prediction_results(
                file_path=file_path,
                prediction_type=prediction_type,
                prediction_results=prediction_results,
                actual_data=actual_data,
                input_data=x_df,
                prediction_params={
                    'lookback': lookback,
                    'pred_len': pred_len,
                    'temperature': temperature,
                    'top_p': top_p,
                    'sample_count': sample_count,
                    'start_date': start_date if start_date else 'latest'
                }
            )
        except Exception as e:
            print(f"Failed to save prediction results: {e}")
        
        return jsonify({
            'success': True,
            'prediction_type': prediction_type,
            'chart': chart_json,
            'prediction_results': prediction_results,
            'actual_data': actual_data,
            'has_comparison': len(actual_data) > 0,
            'message': f'Prediction completed, generated {pred_len} prediction points' + (f', including {len(actual_data)} actual data points for comparison' if len(actual_data) > 0 else '')
        })
        
    except Exception as e:
        return jsonify({'error': f'Prediction failed: {str(e)}'}), 500

@app.route('/api/load-model', methods=['POST'])
def load_model():
    """Load Kronos model"""
    global tokenizer, model, predictor
    
    try:
        if not MODEL_AVAILABLE:
            return jsonify({'error': 'Kronos model library not available'}), 400
        
        data = request.get_json()
        model_key = data.get('model_key', 'kronos-small')
        device = data.get('device', 'cpu')
        
        if model_key not in AVAILABLE_MODELS:
            return jsonify({'error': f'Unsupported model: {model_key}'}), 400
        
        model_config = AVAILABLE_MODELS[model_key]
        
        # Load tokenizer and model
        tokenizer = KronosTokenizer.from_pretrained(model_config['tokenizer_id'])
        model = Kronos.from_pretrained(model_config['model_id'])
        
        # Create predictor
        predictor = KronosPredictor(model, tokenizer, device=device, max_context=model_config['context_length'])
        
        return jsonify({
            'success': True,
            'message': f'Model loaded successfully: {model_config["name"]} ({model_config["params"]}) on {device}',
            'model_info': {
                'name': model_config['name'],
                'params': model_config['params'],
                'context_length': model_config['context_length'],
                'description': model_config['description']
            }
        })
        
    except Exception as e:
        return jsonify({'error': f'Model loading failed: {str(e)}'}), 500

@app.route('/api/available-models')
def get_available_models():
    """Get available model list"""
    return jsonify({
        'models': AVAILABLE_MODELS,
        'model_available': MODEL_AVAILABLE
    })

@app.route('/api/model-status')
def get_model_status():
    """Get model status"""
    if MODEL_AVAILABLE:
        if predictor is not None:
            return jsonify({
                'available': True,
                'loaded': True,
                'message': 'Kronos model loaded and available',
                'current_model': {
                    'name': predictor.model.__class__.__name__,
                    'device': str(next(predictor.model.parameters()).device)
                }
            })
        else:
            return jsonify({
                'available': True,
                'loaded': False,
                'message': 'Kronos model available but not loaded'
            })
    else:
        return jsonify({
            'available': False,
            'loaded': False,
            'message': 'Kronos model library not available, please install related dependencies'
        })

if __name__ == '__main__':
    print("Starting Kronos Web UI...")
    print(f"Model availability: {MODEL_AVAILABLE}")
    if MODEL_AVAILABLE:
        print("Tip: You can load Kronos model through /api/load-model endpoint")
    else:
        print("Tip: Will use simulated data for demonstration")
    
    app.run(debug=True, host='0.0.0.0', port=7070)



================================================================================
FILE: Kronos-master\webui\prediction_results\prediction_20250826_163800.json
SIZE: 53680
SHA256: BB9A1478AC36303264550920C7A75B42C92DC08784F0A114F8FFB44E4F913E57
================================================================================
{
  "timestamp": "2025-08-26T16:38:00.302387",
  "file_path": "/Users/charles/Kronos/data/BTC_USDT_USDT-5m-futures.feather",
  "prediction_type": "Kronos模型预测 (选择的窗口内：前400个数据点预测，后120个数据点对比，时间跨度: 1 days 19:15:00)",
  "prediction_params": {
    "lookback": 400,
    "pred_len": 120,
    "temperature": 1.0,
    "top_p": 0.9,
    "sample_count": 1,
    "start_date": "2025-08-02T13:24"
  },
  "input_data_summary": {
    "rows": 400,
    "columns": [
      "open",
      "high",
      "low",
      "close",
      "volume"
    ],
    "price_range": {
      "open": {
        "min": 112046.9,
        "max": 114231.95
      },
      "high": {
        "min": 112200.0,
        "max": 114260.31
      },
      "low": {
        "min": 111920.0,
        "max": 114085.61
      },
      "close": {
        "min": 112046.9,
        "max": 114231.95
      }
    },
    "last_values": {
      "open": 113769.56,
      "high": 113852.6,
      "low": 113731.29,
      "close": 113818.87
    }
  },
  "prediction_results": [
    {
      "timestamp": "2025-08-03T22:45:00",
      "open": 113381.140625,
      "high": 113437.6171875,
      "low": 113326.859375,
      "close": 113379.7890625,
      "volume": 36.73231506347656,
      "amount": 4109972.25
    },
    {
      "timestamp": "2025-08-03T22:50:00",
      "open": 113381.140625,
      "high": 113437.6171875,
      "low": 113326.859375,
      "close": 113379.7890625,
      "volume": 36.73231506347656,
      "amount": 4109972.25
    },
    {
      "timestamp": "2025-08-03T22:55:00",
      "open": 113381.140625,
      "high": 113437.6171875,
      "low": 113326.859375,
      "close": 113379.7890625,
      "volume": 36.73231506347656,
      "amount": 4109972.0
    },
    {
      "timestamp": "2025-08-03T23:00:00",
      "open": 113381.140625,
      "high": 113437.6171875,
      "low": 113326.859375,
      "close": 113379.7890625,
      "volume": 36.73231506347656,
      "amount": 4109972.0
    },
    {
      "timestamp": "2025-08-03T23:05:00",
      "open": 113381.140625,
      "high": 113437.6171875,
      "low": 113326.859375,
      "close": 113379.7890625,
      "volume": 36.73231887817383,
      "amount": 4109972.0
    },
    {
      "timestamp": "2025-08-03T23:10:00",
      "open": 113381.140625,
      "high": 113437.6171875,
      "low": 113326.859375,
      "close": 113379.7890625,
      "volume": 36.73231506347656,
      "amount": 4109972.0
    },
    {
      "timestamp": "2025-08-03T23:15:00",
      "open": 113381.140625,
      "high": 113437.6171875,
      "low": 113326.859375,
      "close": 113379.7890625,
      "volume": 36.73231506347656,
      "amount": 4109972.0
    },
    {
      "timestamp": "2025-08-03T23:20:00",
      "open": 113381.140625,
      "high": 113437.6171875,
      "low": 113326.859375,
      "close": 113379.7890625,
      "volume": 36.73231506347656,
      "amount": 4109972.0
    },
    {
      "timestamp": "2025-08-03T23:25:00",
      "open": 113381.140625,
      "high": 113437.6171875,
      "low": 113326.859375,
      "close": 113379.7890625,
      "volume": 36.73231506347656,
      "amount": 4109972.0
    },
    {
      "timestamp": "2025-08-03T23:30:00",
      "open": 113381.140625,
      "high": 113437.6171875,
      "low": 113326.859375,
      "close": 113379.7890625,
      "volume": 36.73231506347656,
      "amount": 4109972.0
    },
    {
      "timestamp": "2025-08-03T23:35:00",
      "open": 113381.140625,
      "high": 113437.6171875,
      "low": 113326.859375,
      "close": 113379.7890625,
      "volume": 36.73231506347656,
      "amount": 4109972.0
    },
    {
      "timestamp": "2025-08-03T23:40:00",
      "open": 113381.140625,
      "high": 113437.6171875,
      "low": 113326.859375,
      "close": 113379.7890625,
      "volume": 36.73231506347656,
      "amount": 4109972.0
    },
    {
      "timestamp": "2025-08-03T23:45:00",
      "open": 113381.140625,
      "high": 113437.6171875,
      "low": 113326.859375,
      "close": 113379.7890625,
      "volume": 36.73231506347656,
      "amount": 4109972.25
    },
    {
      "timestamp": "2025-08-03T23:50:00",
      "open": 113381.140625,
      "high": 113437.6171875,
      "low": 113326.859375,
      "close": 113379.7890625,
      "volume": 36.73231506347656,
      "amount": 4109972.0
    },
    {
      "timestamp": "2025-08-03T23:55:00",
      "open": 113381.140625,
      "high": 113437.6171875,
      "low": 113326.859375,
      "close": 113379.7890625,
      "volume": 36.73231506347656,
      "amount": 4109972.25
    },
    {
      "timestamp": "2025-08-04T00:00:00",
      "open": 113381.140625,
      "high": 113437.6171875,
      "low": 113326.859375,
      "close": 113379.7890625,
      "volume": 36.73231506347656,
      "amount": 4109972.25
    },
    {
      "timestamp": "2025-08-04T00:05:00",
      "open": 113381.140625,
      "high": 113437.6171875,
      "low": 113326.859375,
      "close": 113379.7890625,
      "volume": 36.73231887817383,
      "amount": 4109972.0
    },
    {
      "timestamp": "2025-08-04T00:10:00",
      "open": 113381.140625,
      "high": 113437.6171875,
      "low": 113326.859375,
      "close": 113379.7890625,
      "volume": 36.73231506347656,
      "amount": 4109972.0
    },
    {
      "timestamp": "2025-08-04T00:15:00",
      "open": 113381.140625,
      "high": 113437.6171875,
      "low": 113326.859375,
      "close": 113379.7890625,
      "volume": 36.73231506347656,
      "amount": 4109972.0
    },
    {
      "timestamp": "2025-08-04T00:20:00",
      "open": 113381.140625,
      "high": 113437.6171875,
      "low": 113326.859375,
      "close": 113379.7890625,
      "volume": 36.73231506347656,
      "amount": 4109972.0
    },
    {
      "timestamp": "2025-08-04T00:25:00",
      "open": 113381.140625,
      "high": 113437.6171875,
      "low": 113326.859375,
      "close": 113379.7890625,
      "volume": 36.73231506347656,
      "amount": 4109972.25
    },
    {
      "timestamp": "2025-08-04T00:30:00",
      "open": 113381.140625,
      "high": 113437.6171875,
      "low": 113326.859375,
      "close": 113379.7890625,
      "volume": 36.73231506347656,
      "amount": 4109972.0
    },
    {
      "timestamp": "2025-08-04T00:35:00",
      "open": 113381.140625,
      "high": 113437.6171875,
      "low": 113326.859375,
      "close": 113379.7890625,
      "volume": 36.73231506347656,
      "amount": 4109972.0
    },
    {
      "timestamp": "2025-08-04T00:40:00",
      "open": 113381.140625,
      "high": 113437.6171875,
      "low": 113326.859375,
      "close": 113379.7890625,
      "volume": 36.73231506347656,
      "amount": 4109972.0
    },
    {
      "timestamp": "2025-08-04T00:45:00",
      "open": 113381.140625,
      "high": 113437.6171875,
      "low": 113326.859375,
      "close": 113379.7890625,
      "volume": 36.73231506347656,
      "amount": 4109972.25
    },
    {
      "timestamp": "2025-08-04T00:50:00",
      "open": 113381.140625,
      "high": 113437.6171875,
      "low": 113326.859375,
      "close": 113379.7890625,
      "volume": 36.73231506347656,
      "amount": 4109972.25
    },
    {
      "timestamp": "2025-08-04T00:55:00",
      "open": 113381.140625,
      "high": 113437.6171875,
      "low": 113326.859375,
      "close": 113379.7890625,
      "volume": 36.73231506347656,
      "amount": 4109972.0
    },
    {
      "timestamp": "2025-08-04T01:00:00",
      "open": 113381.140625,
      "high": 113437.6171875,
      "low": 113326.859375,
      "close": 113379.7890625,
      "volume": 36.73231506347656,
      "amount": 4109972.25
    },
    {
      "timestamp": "2025-08-04T01:05:00",
      "open": 113381.140625,
      "high": 113437.6171875,
      "low": 113326.859375,
      "close": 113379.7890625,
      "volume": 36.73231506347656,
      "amount": 4109972.0
    },
    {
      "timestamp": "2025-08-04T01:10:00",
      "open": 113381.140625,
      "high": 113437.6171875,
      "low": 113326.859375,
      "close": 113379.7890625,
      "volume": 36.73231506347656,
      "amount": 4109972.25
    },
    {
      "timestamp": "2025-08-04T01:15:00",
      "open": 113381.140625,
      "high": 113437.6171875,
      "low": 113326.859375,
      "close": 113379.7890625,
      "volume": 36.73231506347656,
      "amount": 4109972.25
    },
    {
      "timestamp": "2025-08-04T01:20:00",
      "open": 113381.140625,
      "high": 113437.6171875,
      "low": 113326.859375,
      "close": 113379.7890625,
      "volume": 36.73231506347656,
      "amount": 4109972.0
    },
    {
      "timestamp": "2025-08-04T01:25:00",
      "open": 113381.140625,
      "high": 113437.6171875,
      "low": 113326.859375,
      "close": 113379.7890625,
      "volume": 36.73231506347656,
      "amount": 4109972.0
    },
    {
      "timestamp": "2025-08-04T01:30:00",
      "open": 113381.140625,
      "high": 113437.6171875,
      "low": 113326.859375,
      "close": 113379.7890625,
      "volume": 36.73231506347656,
      "amount": 4109972.0
    },
    {
      "timestamp": "2025-08-04T01:35:00",
      "open": 113381.140625,
      "high": 113437.6171875,
      "low": 113326.859375,
      "close": 113379.7890625,
      "volume": 36.73231506347656,
      "amount": 4109972.25
    },
    {
      "timestamp": "2025-08-04T01:40:00",
      "open": 113381.140625,
      "high": 113437.6171875,
      "low": 113326.859375,
      "close": 113379.7890625,
      "volume": 36.73231506347656,
      "amount": 4109972.0
    },
    {
      "timestamp": "2025-08-04T01:45:00",
      "open": 113381.140625,
      "high": 113437.6171875,
      "low": 113326.859375,
      "close": 113379.7890625,
      "volume": 36.73231506347656,
      "amount": 4109972.0
    },
    {
      "timestamp": "2025-08-04T01:50:00",
      "open": 113381.140625,
      "high": 113437.6171875,
      "low": 113326.859375,
      "close": 113379.7890625,
      "volume": 36.73231506347656,
      "amount": 4109972.0
    },
    {
      "timestamp": "2025-08-04T01:55:00",
      "open": 113381.140625,
      "high": 113437.6171875,
      "low": 113326.859375,
      "close": 113379.7890625,
      "volume": 36.73231506347656,
      "amount": 4109972.0
    },
    {
      "timestamp": "2025-08-04T02:00:00",
      "open": 113381.140625,
      "high": 113437.6171875,
      "low": 113326.859375,
      "close": 113379.7890625,
      "volume": 36.73231506347656,
      "amount": 4109972.25
    },
    {
      "timestamp": "2025-08-04T02:05:00",
      "open": 113381.140625,
      "high": 113437.6171875,
      "low": 113326.859375,
      "close": 113379.7890625,
      "volume": 36.7323112487793,
      "amount": 4109972.0
    },
    {
      "timestamp": "2025-08-04T02:10:00",
      "open": 113381.140625,
      "high": 113437.6171875,
      "low": 113326.859375,
      "close": 113379.7890625,
      "volume": 36.73231506347656,
      "amount": 4109972.0
    },
    {
      "timestamp": "2025-08-04T02:15:00",
      "open": 113381.140625,
      "high": 113437.6171875,
      "low": 113326.859375,
      "close": 113379.7890625,
      "volume": 36.73231506347656,
      "amount": 4109972.25
    },
    {
      "timestamp": "2025-08-04T02:20:00",
      "open": 113381.140625,
      "high": 113437.6171875,
      "low": 113326.859375,
      "close": 113379.7890625,
      "volume": 36.73231506347656,
      "amount": 4109972.0
    },
    {
      "timestamp": "2025-08-04T02:25:00",
      "open": 113381.140625,
      "high": 113437.6171875,
      "low": 113326.859375,
      "close": 113379.7890625,
      "volume": 36.73231506347656,
      "amount": 4109972.25
    },
    {
      "timestamp": "2025-08-04T02:30:00",
      "open": 113381.140625,
      "high": 113437.6171875,
      "low": 113326.859375,
      "close": 113379.7890625,
      "volume": 36.73231506347656,
      "amount": 4109972.0
    },
    {
      "timestamp": "2025-08-04T02:35:00",
      "open": 113381.140625,
      "high": 113437.6171875,
      "low": 113326.859375,
      "close": 113379.7890625,
      "volume": 36.73231506347656,
      "amount": 4109972.0
    },
    {
      "timestamp": "2025-08-04T02:40:00",
      "open": 113381.140625,
      "high": 113437.6171875,
      "low": 113326.859375,
      "close": 113379.7890625,
      "volume": 36.73231506347656,
      "amount": 4109972.0
    },
    {
      "timestamp": "2025-08-04T02:45:00",
      "open": 113381.140625,
      "high": 113437.6171875,
      "low": 113326.859375,
      "close": 113379.7890625,
      "volume": 36.7323112487793,
      "amount": 4109972.0
    },
    {
      "timestamp": "2025-08-04T02:50:00",
      "open": 113381.140625,
      "high": 113437.6171875,
      "low": 113326.859375,
      "close": 113379.7890625,
      "volume": 36.73231506347656,
      "amount": 4109972.0
    },
    {
      "timestamp": "2025-08-04T02:55:00",
      "open": 113381.140625,
      "high": 113437.6171875,
      "low": 113326.859375,
      "close": 113379.7890625,
      "volume": 36.73231506347656,
      "amount": 4109972.0
    },
    {
      "timestamp": "2025-08-04T03:00:00",
      "open": 113381.140625,
      "high": 113437.6171875,
      "low": 113326.859375,
      "close": 113379.7890625,
      "volume": 36.73231506347656,
      "amount": 4109972.0
    },
    {
      "timestamp": "2025-08-04T03:05:00",
      "open": 113381.140625,
      "high": 113437.6171875,
      "low": 113326.859375,
      "close": 113379.7890625,
      "volume": 36.73231506347656,
      "amount": 4109972.25
    },
    {
      "timestamp": "2025-08-04T03:10:00",
      "open": 113381.140625,
      "high": 113437.6171875,
      "low": 113326.859375,
      "close": 113379.7890625,
      "volume": 36.73231506347656,
      "amount": 4109972.25
    },
    {
      "timestamp": "2025-08-04T03:15:00",
      "open": 113381.140625,
      "high": 113437.6171875,
      "low": 113326.859375,
      "close": 113379.7890625,
      "volume": 36.73231506347656,
      "amount": 4109972.25
    },
    {
      "timestamp": "2025-08-04T03:20:00",
      "open": 113381.140625,
      "high": 113437.6171875,
      "low": 113326.859375,
      "close": 113379.7890625,
      "volume": 36.73231506347656,
      "amount": 4109972.0
    },
    {
      "timestamp": "2025-08-04T03:25:00",
      "open": 113381.140625,
      "high": 113437.6171875,
      "low": 113326.859375,
      "close": 113379.7890625,
      "volume": 36.73231506347656,
      "amount": 4109972.0
    },
    {
      "timestamp": "2025-08-04T03:30:00",
      "open": 113381.140625,
      "high": 113437.6171875,
      "low": 113326.859375,
      "close": 113379.7890625,
      "volume": 36.73231506347656,
      "amount": 4109972.0
    },
    {
      "timestamp": "2025-08-04T03:35:00",
      "open": 113381.140625,
      "high": 113437.6171875,
      "low": 113326.859375,
      "close": 113379.7890625,
      "volume": 36.73231506347656,
      "amount": 4109972.0
    },
    {
      "timestamp": "2025-08-04T03:40:00",
      "open": 113381.140625,
      "high": 113437.6171875,
      "low": 113326.859375,
      "close": 113379.7890625,
      "volume": 36.73231887817383,
      "amount": 4109972.25
    },
    {
      "timestamp": "2025-08-04T03:45:00",
      "open": 113381.140625,
      "high": 113437.6171875,
      "low": 113326.859375,
      "close": 113379.7890625,
      "volume": 36.73231506347656,
      "amount": 4109972.0
    },
    {
      "timestamp": "2025-08-04T03:50:00",
      "open": 113381.140625,
      "high": 113437.6171875,
      "low": 113326.859375,
      "close": 113379.7890625,
      "volume": 36.73231506347656,
      "amount": 4109972.25
    },
    {
      "timestamp": "2025-08-04T03:55:00",
      "open": 113381.140625,
      "high": 113437.6171875,
      "low": 113326.859375,
      "close": 113379.7890625,
      "volume": 36.73231506347656,
      "amount": 4109972.0
    },
    {
      "timestamp": "2025-08-04T04:00:00",
      "open": 113381.140625,
      "high": 113437.6171875,
      "low": 113326.859375,
      "close": 113379.7890625,
      "volume": 36.73231506347656,
      "amount": 4109972.0
    },
    {
      "timestamp": "2025-08-04T04:05:00",
      "open": 113381.140625,
      "high": 113437.6171875,
      "low": 113326.859375,
      "close": 113379.7890625,
      "volume": 36.73231506347656,
      "amount": 4109972.0
    },
    {
      "timestamp": "2025-08-04T04:10:00",
      "open": 113381.140625,
      "high": 113437.6171875,
      "low": 113326.859375,
      "close": 113379.7890625,
      "volume": 36.73231506347656,
      "amount": 4109972.0
    },
    {
      "timestamp": "2025-08-04T04:15:00",
      "open": 113381.140625,
      "high": 113437.6171875,
      "low": 113326.859375,
      "close": 113379.7890625,
      "volume": 36.73231506347656,
      "amount": 4109972.0
    },
    {
      "timestamp": "2025-08-04T04:20:00",
      "open": 113381.140625,
      "high": 113437.6171875,
      "low": 113326.859375,
      "close": 113379.7890625,
      "volume": 36.73231506347656,
      "amount": 4109972.25
    },
    {
      "timestamp": "2025-08-04T04:25:00",
      "open": 113381.140625,
      "high": 113437.6171875,
      "low": 113326.859375,
      "close": 113379.7890625,
      "volume": 36.73231506347656,
      "amount": 4109972.0
    },
    {
      "timestamp": "2025-08-04T04:30:00",
      "open": 113381.140625,
      "high": 113437.6171875,
      "low": 113326.859375,
      "close": 113379.7890625,
      "volume": 36.73231506347656,
      "amount": 4109972.0
    },
    {
      "timestamp": "2025-08-04T04:35:00",
      "open": 113381.140625,
      "high": 113437.6171875,
      "low": 113326.859375,
      "close": 113379.7890625,
      "volume": 36.73231506347656,
      "amount": 4109972.0
    },
    {
      "timestamp": "2025-08-04T04:40:00",
      "open": 113381.140625,
      "high": 113437.6171875,
      "low": 113326.859375,
      "close": 113379.7890625,
      "volume": 36.73231506347656,
      "amount": 4109972.0
    },
    {
      "timestamp": "2025-08-04T04:45:00",
      "open": 113381.140625,
      "high": 113437.6171875,
      "low": 113326.859375,
      "close": 113379.7890625,
      "volume": 36.73231506347656,
      "amount": 4109972.0
    },
    {
      "timestamp": "2025-08-04T04:50:00",
      "open": 113381.140625,
      "high": 113437.6171875,
      "low": 113326.859375,
      "close": 113379.7890625,
      "volume": 36.73231506347656,
      "amount": 4109972.0
    },
    {
      "timestamp": "2025-08-04T04:55:00",
      "open": 113381.140625,
      "high": 113437.6171875,
      "low": 113326.859375,
      "close": 113379.7890625,
      "volume": 36.73231506347656,
      "amount": 4109972.0
    },
    {
      "timestamp": "2025-08-04T05:00:00",
      "open": 113381.140625,
      "high": 113437.6171875,
      "low": 113326.859375,
      "close": 113379.7890625,
      "volume": 36.73231506347656,
      "amount": 4109972.0
    },
    {
      "timestamp": "2025-08-04T05:05:00",
      "open": 113381.140625,
      "high": 113437.6171875,
      "low": 113326.859375,
      "close": 113379.7890625,
      "volume": 36.73231506347656,
      "amount": 4109972.0
    },
    {
      "timestamp": "2025-08-04T05:10:00",
      "open": 113381.140625,
      "high": 113437.6171875,
      "low": 113326.859375,
      "close": 113379.7890625,
      "volume": 36.73231506347656,
      "amount": 4109972.25
    },
    {
      "timestamp": "2025-08-04T05:15:00",
      "open": 113381.140625,
      "high": 113437.6171875,
      "low": 113326.859375,
      "close": 113379.7890625,
      "volume": 36.73231506347656,
      "amount": 4109972.0
    },
    {
      "timestamp": "2025-08-04T05:20:00",
      "open": 113381.140625,
      "high": 113437.6171875,
      "low": 113326.859375,
      "close": 113379.7890625,
      "volume": 36.73231506347656,
      "amount": 4109972.0
    },
    {
      "timestamp": "2025-08-04T05:25:00",
      "open": 113381.140625,
      "high": 113437.6171875,
      "low": 113326.859375,
      "close": 113379.7890625,
      "volume": 36.73231506347656,
      "amount": 4109972.0
    },
    {
      "timestamp": "2025-08-04T05:30:00",
      "open": 113381.140625,
      "high": 113437.6171875,
      "low": 113326.859375,
      "close": 113379.7890625,
      "volume": 36.73231506347656,
      "amount": 4109972.0
    },
    {
      "timestamp": "2025-08-04T05:35:00",
      "open": 113381.140625,
      "high": 113437.6171875,
      "low": 113326.859375,
      "close": 113379.7890625,
      "volume": 36.73231506347656,
      "amount": 4109972.0
    },
    {
      "timestamp": "2025-08-04T05:40:00",
      "open": 113381.140625,
      "high": 113437.6171875,
      "low": 113326.859375,
      "close": 113379.7890625,
      "volume": 36.73231506347656,
      "amount": 4109972.0
    },
    {
      "timestamp": "2025-08-04T05:45:00",
      "open": 113381.140625,
      "high": 113437.6171875,
      "low": 113326.859375,
      "close": 113379.7890625,
      "volume": 36.73231506347656,
      "amount": 4109972.0
    },
    {
      "timestamp": "2025-08-04T05:50:00",
      "open": 113381.140625,
      "high": 113437.6171875,
      "low": 113326.859375,
      "close": 113379.7890625,
      "volume": 36.73231506347656,
      "amount": 4109972.0
    },
    {
      "timestamp": "2025-08-04T05:55:00",
      "open": 113381.140625,
      "high": 113437.6171875,
      "low": 113326.859375,
      "close": 113379.7890625,
      "volume": 36.73231506347656,
      "amount": 4109971.75
    },
    {
      "timestamp": "2025-08-04T06:00:00",
      "open": 113381.140625,
      "high": 113437.6171875,
      "low": 113326.859375,
      "close": 113379.7890625,
      "volume": 36.73231506347656,
      "amount": 4109972.0
    },
    {
      "timestamp": "2025-08-04T06:05:00",
      "open": 113381.140625,
      "high": 113437.6171875,
      "low": 113326.859375,
      "close": 113379.7890625,
      "volume": 36.73231887817383,
      "amount": 4109972.25
    },
    {
      "timestamp": "2025-08-04T06:10:00",
      "open": 113381.140625,
      "high": 113437.6171875,
      "low": 113326.859375,
      "close": 113379.7890625,
      "volume": 36.73231506347656,
      "amount": 4109972.0
    },
    {
      "timestamp": "2025-08-04T06:15:00",
      "open": 113381.140625,
      "high": 113437.6171875,
      "low": 113326.859375,
      "close": 113379.7890625,
      "volume": 36.73231887817383,
      "amount": 4109972.25
    },
    {
      "timestamp": "2025-08-04T06:20:00",
      "open": 113381.140625,
      "high": 113437.6171875,
      "low": 113326.859375,
      "close": 113379.7890625,
      "volume": 36.73231506347656,
      "amount": 4109972.0
    },
    {
      "timestamp": "2025-08-04T06:25:00",
      "open": 113381.140625,
      "high": 113437.6171875,
      "low": 113326.859375,
      "close": 113379.7890625,
      "volume": 36.73231506347656,
      "amount": 4109972.0
    },
    {
      "timestamp": "2025-08-04T06:30:00",
      "open": 113381.140625,
      "high": 113437.6171875,
      "low": 113326.859375,
      "close": 113379.7890625,
      "volume": 36.73231506347656,
      "amount": 4109972.25
    },
    {
      "timestamp": "2025-08-04T06:35:00",
      "open": 113381.140625,
      "high": 113437.6171875,
      "low": 113326.859375,
      "close": 113379.7890625,
      "volume": 36.73231506347656,
      "amount": 4109972.0
    },
    {
      "timestamp": "2025-08-04T06:40:00",
      "open": 113381.140625,
      "high": 113437.6171875,
      "low": 113326.859375,
      "close": 113379.7890625,
      "volume": 36.73231506347656,
      "amount": 4109972.0
    },
    {
      "timestamp": "2025-08-04T06:45:00",
      "open": 113381.140625,
      "high": 113437.6171875,
      "low": 113326.859375,
      "close": 113379.7890625,
      "volume": 36.73231887817383,
      "amount": 4109972.0
    },
    {
      "timestamp": "2025-08-04T06:50:00",
      "open": 113381.140625,
      "high": 113437.6171875,
      "low": 113326.859375,
      "close": 113379.7890625,
      "volume": 36.73231506347656,
      "amount": 4109972.0
    },
    {
      "timestamp": "2025-08-04T06:55:00",
      "open": 113381.140625,
      "high": 113437.6171875,
      "low": 113326.859375,
      "close": 113379.7890625,
      "volume": 36.7323112487793,
      "amount": 4109971.75
    },
    {
      "timestamp": "2025-08-04T07:00:00",
      "open": 113381.140625,
      "high": 113437.6171875,
      "low": 113326.859375,
      "close": 113379.7890625,
      "volume": 36.73231506347656,
      "amount": 4109972.25
    },
    {
      "timestamp": "2025-08-04T07:05:00",
      "open": 113381.140625,
      "high": 113437.6171875,
      "low": 113326.859375,
      "close": 113379.7890625,
      "volume": 36.73231506347656,
      "amount": 4109972.0
    },
    {
      "timestamp": "2025-08-04T07:10:00",
      "open": 113381.140625,
      "high": 113437.6171875,
      "low": 113326.859375,
      "close": 113379.7890625,
      "volume": 36.73231506347656,
      "amount": 4109972.0
    },
    {
      "timestamp": "2025-08-04T07:15:00",
      "open": 113381.140625,
      "high": 113437.6171875,
      "low": 113326.859375,
      "close": 113379.7890625,
      "volume": 36.73231506347656,
      "amount": 4109972.0
    },
    {
      "timestamp": "2025-08-04T07:20:00",
      "open": 113381.140625,
      "high": 113437.6171875,
      "low": 113326.859375,
      "close": 113379.7890625,
      "volume": 36.73231506347656,
      "amount": 4109972.0
    },
    {
      "timestamp": "2025-08-04T07:25:00",
      "open": 113381.140625,
      "high": 113437.6171875,
      "low": 113326.859375,
      "close": 113379.7890625,
      "volume": 36.7323112487793,
      "amount": 4109972.0
    },
    {
      "timestamp": "2025-08-04T07:30:00",
      "open": 113381.140625,
      "high": 113437.6171875,
      "low": 113326.859375,
      "close": 113379.7890625,
      "volume": 36.73231506347656,
      "amount": 4109972.0
    },
    {
      "timestamp": "2025-08-04T07:35:00",
      "open": 113381.140625,
      "high": 113437.6171875,
      "low": 113326.859375,
      "close": 113379.7890625,
      "volume": 36.73231506347656,
      "amount": 4109972.0
    },
    {
      "timestamp": "2025-08-04T07:40:00",
      "open": 113381.140625,
      "high": 113437.6171875,
      "low": 113326.859375,
      "close": 113379.7890625,
      "volume": 36.73231506347656,
      "amount": 4109972.0
    },
    {
      "timestamp": "2025-08-04T07:45:00",
      "open": 113381.140625,
      "high": 113437.6171875,
      "low": 113326.859375,
      "close": 113379.7890625,
      "volume": 36.73231506347656,
      "amount": 4109972.5
    },
    {
      "timestamp": "2025-08-04T07:50:00",
      "open": 113381.140625,
      "high": 113437.6171875,
      "low": 113326.859375,
      "close": 113379.7890625,
      "volume": 36.73231506347656,
      "amount": 4109972.25
    },
    {
      "timestamp": "2025-08-04T07:55:00",
      "open": 113381.140625,
      "high": 113437.6171875,
      "low": 113326.859375,
      "close": 113379.7890625,
      "volume": 36.7323112487793,
      "amount": 4109972.0
    },
    {
      "timestamp": "2025-08-04T08:00:00",
      "open": 113381.140625,
      "high": 113437.6171875,
      "low": 113326.859375,
      "close": 113379.7890625,
      "volume": 36.73231506347656,
      "amount": 4109971.75
    },
    {
      "timestamp": "2025-08-04T08:05:00",
      "open": 113381.140625,
      "high": 113437.6171875,
      "low": 113326.859375,
      "close": 113379.7890625,
      "volume": 36.73231506347656,
      "amount": 4109972.0
    },
    {
      "timestamp": "2025-08-04T08:10:00",
      "open": 113381.140625,
      "high": 113437.6171875,
      "low": 113326.859375,
      "close": 113379.7890625,
      "volume": 36.73231506347656,
      "amount": 4109972.0
    },
    {
      "timestamp": "2025-08-04T08:15:00",
      "open": 113381.140625,
      "high": 113437.6171875,
      "low": 113326.859375,
      "close": 113379.7890625,
      "volume": 36.73231506347656,
      "amount": 4109972.0
    },
    {
      "timestamp": "2025-08-04T08:20:00",
      "open": 113381.140625,
      "high": 113437.6171875,
      "low": 113326.859375,
      "close": 113379.7890625,
      "volume": 36.73231506347656,
      "amount": 4109972.0
    },
    {
      "timestamp": "2025-08-04T08:25:00",
      "open": 113381.140625,
      "high": 113437.6171875,
      "low": 113326.859375,
      "close": 113379.7890625,
      "volume": 36.73231506347656,
      "amount": 4109972.0
    },
    {
      "timestamp": "2025-08-04T08:30:00",
      "open": 113381.140625,
      "high": 113437.6171875,
      "low": 113326.859375,
      "close": 113379.7890625,
      "volume": 36.7323112487793,
      "amount": 4109971.75
    },
    {
      "timestamp": "2025-08-04T08:35:00",
      "open": 113381.140625,
      "high": 113437.6171875,
      "low": 113326.859375,
      "close": 113379.7890625,
      "volume": 36.73231506347656,
      "amount": 4109971.75
    },
    {
      "timestamp": "2025-08-04T08:40:00",
      "open": 113381.140625,
      "high": 113437.6171875,
      "low": 113326.859375,
      "close": 113379.7890625,
      "volume": 36.73231506347656,
      "amount": 4109972.0
    }
  ],
  "actual_data": [
    {
      "timestamp": "2025-08-03T22:45:00",
      "open": 113818.86,
      "high": 113818.87,
      "low": 113720.0,
      "close": 113778.65,
      "volume": 14.54254,
      "amount": 0
    },
    {
      "timestamp": "2025-08-03T22:50:00",
      "open": 113778.65,
      "high": 113830.45,
      "low": 113746.49,
      "close": 113794.0,
      "volume": 10.12156,
      "amount": 0
    },
    {
      "timestamp": "2025-08-03T22:55:00",
      "open": 113794.0,
      "high": 113814.29,
      "low": 113780.0,
      "close": 113792.28,
      "volume": 9.65969,
      "amount": 0
    },
    {
      "timestamp": "2025-08-03T23:00:00",
      "open": 113792.29,
      "high": 113792.29,
      "low": 113680.0,
      "close": 113760.0,
      "volume": 13.58601,
      "amount": 0
    },
    {
      "timestamp": "2025-08-03T23:05:00",
      "open": 113760.0,
      "high": 113760.0,
      "low": 113695.89,
      "close": 113721.74,
      "volume": 16.83734,
      "amount": 0
    },
    {
      "timestamp": "2025-08-03T23:10:00",
      "open": 113721.74,
      "high": 113767.96,
      "low": 113704.05,
      "close": 113767.96,
      "volume": 14.03855,
      "amount": 0
    },
    {
      "timestamp": "2025-08-03T23:15:00",
      "open": 113767.95,
      "high": 113873.72,
      "low": 113767.95,
      "close": 113820.02,
      "volume": 15.00857,
      "amount": 0
    },
    {
      "timestamp": "2025-08-03T23:20:00",
      "open": 113820.02,
      "high": 113848.21,
      "low": 113759.12,
      "close": 113759.13,
      "volume": 13.7604,
      "amount": 0
    },
    {
      "timestamp": "2025-08-03T23:25:00",
      "open": 113759.12,
      "high": 113851.91,
      "low": 113759.12,
      "close": 113844.7,
      "volume": 6.74711,
      "amount": 0
    },
    {
      "timestamp": "2025-08-03T23:30:00",
      "open": 113844.7,
      "high": 113867.23,
      "low": 113674.05,
      "close": 113704.06,
      "volume": 29.17784,
      "amount": 0
    },
    {
      "timestamp": "2025-08-03T23:35:00",
      "open": 113704.05,
      "high": 113868.0,
      "low": 113704.05,
      "close": 113868.0,
      "volume": 53.0785,
      "amount": 0
    },
    {
      "timestamp": "2025-08-03T23:40:00",
      "open": 113868.0,
      "high": 113958.76,
      "low": 113846.0,
      "close": 113934.03,
      "volume": 20.4192,
      "amount": 0
    },
    {
      "timestamp": "2025-08-03T23:45:00",
      "open": 113934.03,
      "high": 113966.0,
      "low": 113891.02,
      "close": 113935.59,
      "volume": 17.1532,
      "amount": 0
    },
    {
      "timestamp": "2025-08-03T23:50:00",
      "open": 113935.59,
      "high": 113935.59,
      "low": 113891.02,
      "close": 113920.86,
      "volume": 7.42782,
      "amount": 0
    },
    {
      "timestamp": "2025-08-03T23:55:00",
      "open": 113920.86,
      "high": 113964.35,
      "low": 113920.85,
      "close": 113959.06,
      "volume": 9.28142,
      "amount": 0
    },
    {
      "timestamp": "2025-08-04T00:00:00",
      "open": 113959.06,
      "high": 113959.06,
      "low": 113905.5,
      "close": 113905.51,
      "volume": 35.04635,
      "amount": 0
    },
    {
      "timestamp": "2025-08-04T00:05:00",
      "open": 113905.5,
      "high": 113905.51,
      "low": 113837.54,
      "close": 113837.54,
      "volume": 9.44145,
      "amount": 0
    },
    {
      "timestamp": "2025-08-04T00:10:00",
      "open": 113837.55,
      "high": 113876.25,
      "low": 113775.55,
      "close": 113783.17,
      "volume": 41.09326,
      "amount": 0
    },
    {
      "timestamp": "2025-08-04T00:15:00",
      "open": 113783.16,
      "high": 113834.97,
      "low": 113775.61,
      "close": 113834.97,
      "volume": 40.77413,
      "amount": 0
    },
    {
      "timestamp": "2025-08-04T00:20:00",
      "open": 113834.96,
      "high": 113845.0,
      "low": 113810.03,
      "close": 113845.0,
      "volume": 14.31007,
      "amount": 0
    },
    {
      "timestamp": "2025-08-04T00:25:00",
      "open": 113844.99,
      "high": 113880.71,
      "low": 113844.99,
      "close": 113877.4,
      "volume": 14.59128,
      "amount": 0
    },
    {
      "timestamp": "2025-08-04T00:30:00",
      "open": 113877.4,
      "high": 113945.83,
      "low": 113877.39,
      "close": 113926.0,
      "volume": 9.72979,
      "amount": 0
    },
    {
      "timestamp": "2025-08-04T00:35:00",
      "open": 113926.0,
      "high": 113978.44,
      "low": 113925.99,
      "close": 113978.44,
      "volume": 19.72191,
      "amount": 0
    },
    {
      "timestamp": "2025-08-04T00:40:00",
      "open": 113978.43,
      "high": 113978.44,
      "low": 113946.6,
      "close": 113964.36,
      "volume": 11.21113,
      "amount": 0
    },
    {
      "timestamp": "2025-08-04T00:45:00",
      "open": 113964.36,
      "high": 113989.85,
      "low": 113964.36,
      "close": 113989.84,
      "volume": 10.03616,
      "amount": 0
    },
    {
      "timestamp": "2025-08-04T00:50:00",
      "open": 113989.85,
      "high": 114026.82,
      "low": 113912.0,
      "close": 113919.19,
      "volume": 31.76459,
      "amount": 0
    },
    {
      "timestamp": "2025-08-04T00:55:00",
      "open": 113919.19,
      "high": 113995.16,
      "low": 113919.19,
      "close": 113995.16,
      "volume": 8.94067,
      "amount": 0
    },
    {
      "timestamp": "2025-08-04T01:00:00",
      "open": 113995.15,
      "high": 114026.12,
      "low": 113990.0,
      "close": 114023.79,
      "volume": 16.75389,
      "amount": 0
    },
    {
      "timestamp": "2025-08-04T01:05:00",
      "open": 114023.78,
      "high": 114083.23,
      "low": 114023.78,
      "close": 114083.23,
      "volume": 13.01267,
      "amount": 0
    },
    {
      "timestamp": "2025-08-04T01:10:00",
      "open": 114083.23,
      "high": 114165.09,
      "low": 114083.22,
      "close": 114128.27,
      "volume": 55.82393,
      "amount": 0
    },
    {
      "timestamp": "2025-08-04T01:15:00",
      "open": 114128.27,
      "high": 114154.0,
      "low": 114029.74,
      "close": 114048.0,
      "volume": 17.89744,
      "amount": 0
    },
    {
      "timestamp": "2025-08-04T01:20:00",
      "open": 114047.99,
      "high": 114060.0,
      "low": 114007.62,
      "close": 114023.31,
      "volume": 11.70459,
      "amount": 0
    },
    {
      "timestamp": "2025-08-04T01:25:00",
      "open": 114023.32,
      "high": 114065.0,
      "low": 114020.09,
      "close": 114020.09,
      "volume": 8.46842,
      "amount": 0
    },
    {
      "timestamp": "2025-08-04T01:30:00",
      "open": 114020.1,
      "high": 114106.7,
      "low": 114020.09,
      "close": 114077.01,
      "volume": 7.85848,
      "amount": 0
    },
    {
      "timestamp": "2025-08-04T01:35:00",
      "open": 114077.01,
      "high": 114104.93,
      "low": 114043.13,
      "close": 114080.01,
      "volume": 10.12075,
      "amount": 0
    },
    {
      "timestamp": "2025-08-04T01:40:00",
      "open": 114080.0,
      "high": 114080.01,
      "low": 113953.97,
      "close": 113955.69,
      "volume": 19.28733,
      "amount": 0
    },
    {
      "timestamp": "2025-08-04T01:45:00",
      "open": 113955.7,
      "high": 114030.03,
      "low": 113955.69,
      "close": 114006.0,
      "volume": 20.34982,
      "amount": 0
    },
    {
      "timestamp": "2025-08-04T01:50:00",
      "open": 114005.99,
      "high": 114080.0,
      "low": 114005.99,
      "close": 114060.01,
      "volume": 10.21555,
      "amount": 0
    },
    {
      "timestamp": "2025-08-04T01:55:00",
      "open": 114060.01,
      "high": 114117.42,
      "low": 114060.0,
      "close": 114117.42,
      "volume": 7.46354,
      "amount": 0
    },
    {
      "timestamp": "2025-08-04T02:00:00",
      "open": 114117.42,
      "high": 114117.42,
      "low": 114100.0,
      "close": 114106.0,
      "volume": 6.1071,
      "amount": 0
    },
    {
      "timestamp": "2025-08-04T02:05:00",
      "open": 114106.0,
      "high": 114118.74,
      "low": 114060.36,
      "close": 114114.29,
      "volume": 22.4216,
      "amount": 0
    },
    {
      "timestamp": "2025-08-04T02:10:00",
      "open": 114114.3,
      "high": 114119.99,
      "low": 114107.34,
      "close": 114119.99,
      "volume": 4.34802,
      "amount": 0
    },
    {
      "timestamp": "2025-08-04T02:15:00",
      "open": 114119.98,
      "high": 114124.35,
      "low": 114077.0,
      "close": 114113.01,
      "volume": 13.87815,
      "amount": 0
    },
    {
      "timestamp": "2025-08-04T02:20:00",
      "open": 114113.02,
      "high": 114150.0,
      "low": 114113.01,
      "close": 114150.0,
      "volume": 12.15861,
      "amount": 0
    },
    {
      "timestamp": "2025-08-04T02:25:00",
      "open": 114150.0,
      "high": 114460.15,
      "low": 114149.99,
      "close": 114302.3,
      "volume": 169.23554,
      "amount": 0
    },
    {
      "timestamp": "2025-08-04T02:30:00",
      "open": 114302.3,
      "high": 114358.14,
      "low": 114180.91,
      "close": 114180.91,
      "volume": 23.19143,
      "amount": 0
    },
    {
      "timestamp": "2025-08-04T02:35:00",
      "open": 114180.92,
      "high": 114198.72,
      "low": 114127.23,
      "close": 114198.72,
      "volume": 12.00735,
      "amount": 0
    },
    {
      "timestamp": "2025-08-04T02:40:00",
      "open": 114198.71,
      "high": 114371.02,
      "low": 114198.71,
      "close": 114339.43,
      "volume": 16.59558,
      "amount": 0
    },
    {
      "timestamp": "2025-08-04T02:45:00",
      "open": 114339.44,
      "high": 114429.3,
      "low": 114339.43,
      "close": 114384.61,
      "volume": 49.04333,
      "amount": 0
    },
    {
      "timestamp": "2025-08-04T02:50:00",
      "open": 114384.6,
      "high": 114409.31,
      "low": 114331.26,
      "close": 114354.57,
      "volume": 19.45813,
      "amount": 0
    },
    {
      "timestamp": "2025-08-04T02:55:00",
      "open": 114354.57,
      "high": 114380.41,
      "low": 114316.3,
      "close": 114380.4,
      "volume": 13.20374,
      "amount": 0
    },
    {
      "timestamp": "2025-08-04T03:00:00",
      "open": 114380.41,
      "high": 114485.17,
      "low": 114340.0,
      "close": 114359.99,
      "volume": 30.96198,
      "amount": 0
    },
    {
      "timestamp": "2025-08-04T03:05:00",
      "open": 114360.0,
      "high": 114371.55,
      "low": 114294.34,
      "close": 114350.0,
      "volume": 16.87914,
      "amount": 0
    },
    {
      "timestamp": "2025-08-04T03:10:00",
      "open": 114349.99,
      "high": 114396.74,
      "low": 114349.99,
      "close": 114392.01,
      "volume": 11.86589,
      "amount": 0
    },
    {
      "timestamp": "2025-08-04T03:15:00",
      "open": 114392.02,
      "high": 114424.21,
      "low": 114392.01,
      "close": 114422.97,
      "volume": 12.78059,
      "amount": 0
    },
    {
      "timestamp": "2025-08-04T03:20:00",
      "open": 114422.97,
      "high": 114635.0,
      "low": 114422.96,
      "close": 114593.0,
      "volume": 70.03601,
      "amount": 0
    },
    {
      "timestamp": "2025-08-04T03:25:00",
      "open": 114593.0,
      "high": 114593.0,
      "low": 114506.15,
      "close": 114522.0,
      "volume": 27.71148,
      "amount": 0
    },
    {
      "timestamp": "2025-08-04T03:30:00",
      "open": 114522.01,
      "high": 114626.61,
      "low": 114522.0,
      "close": 114622.91,
      "volume": 45.2752,
      "amount": 0
    },
    {
      "timestamp": "2025-08-04T03:35:00",
      "open": 114622.91,
      "high": 114799.97,
      "low": 114622.91,
      "close": 114664.52,
      "volume": 98.8005,
      "amount": 0
    },
    {
      "timestamp": "2025-08-04T03:40:00",
      "open": 114664.53,
      "high": 114664.53,
      "low": 114412.66,
      "close": 114412.66,
      "volume": 65.30105,
      "amount": 0
    },
    {
      "timestamp": "2025-08-04T03:45:00",
      "open": 114412.67,
      "high": 114480.0,
      "low": 114384.48,
      "close": 114410.67,
      "volume": 22.98096,
      "amount": 0
    },
    {
      "timestamp": "2025-08-04T03:50:00",
      "open": 114410.68,
      "high": 114410.68,
      "low": 114286.29,
      "close": 114316.91,
      "volume": 27.2507,
      "amount": 0
    },
    {
      "timestamp": "2025-08-04T03:55:00",
      "open": 114316.91,
      "high": 114334.77,
      "low": 114259.95,
      "close": 114313.19,
      "volume": 17.85581,
      "amount": 0
    },
    {
      "timestamp": "2025-08-04T04:00:00",
      "open": 114313.19,
      "high": 114313.19,
      "low": 114206.87,
      "close": 114207.21,
      "volume": 22.04442,
      "amount": 0
    },
    {
      "timestamp": "2025-08-04T04:05:00",
      "open": 114207.21,
      "high": 114260.0,
      "low": 114182.5,
      "close": 114239.16,
      "volume": 27.39766,
      "amount": 0
    },
    {
      "timestamp": "2025-08-04T04:10:00",
      "open": 114239.16,
      "high": 114242.81,
      "low": 114190.0,
      "close": 114242.81,
      "volume": 30.72225,
      "amount": 0
    },
    {
      "timestamp": "2025-08-04T04:15:00",
      "open": 114242.81,
      "high": 114246.3,
      "low": 114163.49,
      "close": 114180.01,
      "volume": 13.52939,
      "amount": 0
    },
    {
      "timestamp": "2025-08-04T04:20:00",
      "open": 114180.01,
      "high": 114208.3,
      "low": 114180.0,
      "close": 114208.29,
      "volume": 10.35018,
      "amount": 0
    },
    {
      "timestamp": "2025-08-04T04:25:00",
      "open": 114208.3,
      "high": 114226.05,
      "low": 114202.45,
      "close": 114202.46,
      "volume": 14.62979,
      "amount": 0
    },
    {
      "timestamp": "2025-08-04T04:30:00",
      "open": 114202.45,
      "high": 114260.24,
      "low": 114172.8,
      "close": 114260.24,
      "volume": 7.79683,
      "amount": 0
    },
    {
      "timestamp": "2025-08-04T04:35:00",
      "open": 114260.24,
      "high": 114288.25,
      "low": 114235.27,
      "close": 114288.25,
      "volume": 4.61217,
      "amount": 0
    },
    {
      "timestamp": "2025-08-04T04:40:00",
      "open": 114288.24,
      "high": 114410.69,
      "low": 114288.24,
      "close": 114403.74,
      "volume": 40.54159,
      "amount": 0
    },
    {
      "timestamp": "2025-08-04T04:45:00",
      "open": 114403.73,
      "high": 114442.11,
      "low": 114403.73,
      "close": 114442.11,
      "volume": 10.63003,
      "amount": 0
    },
    {
      "timestamp": "2025-08-04T04:50:00",
      "open": 114442.11,
      "high": 114442.11,
      "low": 114375.36,
      "close": 114375.36,
      "volume": 10.22888,
      "amount": 0
    },
    {
      "timestamp": "2025-08-04T04:55:00",
      "open": 114375.37,
      "high": 114467.0,
      "low": 114375.36,
      "close": 114423.77,
      "volume": 8.3364,
      "amount": 0
    },
    {
      "timestamp": "2025-08-04T05:00:00",
      "open": 114423.77,
      "high": 114423.77,
      "low": 114407.34,
      "close": 114407.34,
      "volume": 11.48587,
      "amount": 0
    },
    {
      "timestamp": "2025-08-04T05:05:00",
      "open": 114407.35,
      "high": 114436.52,
      "low": 114383.67,
      "close": 114436.51,
      "volume": 14.46805,
      "amount": 0
    },
    {
      "timestamp": "2025-08-04T05:10:00",
      "open": 114436.51,
      "high": 114519.48,
      "low": 114436.51,
      "close": 114519.47,
      "volume": 18.32643,
      "amount": 0
    },
    {
      "timestamp": "2025-08-04T05:15:00",
      "open": 114519.48,
      "high": 114521.68,
      "low": 114442.52,
      "close": 114455.99,
      "volume": 21.24864,
      "amount": 0
    },
    {
      "timestamp": "2025-08-04T05:20:00",
      "open": 114456.0,
      "high": 114520.2,
      "low": 114456.0,
      "close": 114520.19,
      "volume": 10.03355,
      "amount": 0
    },
    {
      "timestamp": "2025-08-04T05:25:00",
      "open": 114520.19,
      "high": 114520.2,
      "low": 114467.9,
      "close": 114482.45,
      "volume": 32.52701,
      "amount": 0
    },
    {
      "timestamp": "2025-08-04T05:30:00",
      "open": 114482.45,
      "high": 114506.5,
      "low": 114425.36,
      "close": 114459.99,
      "volume": 34.85391,
      "amount": 0
    },
    {
      "timestamp": "2025-08-04T05:35:00",
      "open": 114459.99,
      "high": 114460.0,
      "low": 114387.42,
      "close": 114419.52,
      "volume": 22.28425,
      "amount": 0
    },
    {
      "timestamp": "2025-08-04T05:40:00",
      "open": 114419.51,
      "high": 114448.33,
      "low": 114363.46,
      "close": 114363.47,
      "volume": 23.48871,
      "amount": 0
    },
    {
      "timestamp": "2025-08-04T05:45:00",
      "open": 114363.46,
      "high": 114396.04,
      "low": 114363.46,
      "close": 114370.65,
      "volume": 9.87248,
      "amount": 0
    },
    {
      "timestamp": "2025-08-04T05:50:00",
      "open": 114370.66,
      "high": 114462.5,
      "low": 114370.18,
      "close": 114462.49,
      "volume": 10.33327,
      "amount": 0
    },
    {
      "timestamp": "2025-08-04T05:55:00",
      "open": 114462.5,
      "high": 114485.54,
      "low": 114435.46,
      "close": 114435.47,
      "volume": 14.52641,
      "amount": 0
    },
    {
      "timestamp": "2025-08-04T06:00:00",
      "open": 114435.46,
      "high": 114612.24,
      "low": 114312.5,
      "close": 114364.95,
      "volume": 50.52707,
      "amount": 0
    },
    {
      "timestamp": "2025-08-04T06:05:00",
      "open": 114364.95,
      "high": 114364.95,
      "low": 114212.53,
      "close": 114226.19,
      "volume": 38.66139,
      "amount": 0
    },
    {
      "timestamp": "2025-08-04T06:10:00",
      "open": 114226.19,
      "high": 114300.0,
      "low": 114226.19,
      "close": 114228.23,
      "volume": 14.23298,
      "amount": 0
    },
    {
      "timestamp": "2025-08-04T06:15:00",
      "open": 114228.23,
      "high": 114245.69,
      "low": 114114.29,
      "close": 114184.0,
      "volume": 31.90813,
      "amount": 0
    },
    {
      "timestamp": "2025-08-04T06:20:00",
      "open": 114184.01,
      "high": 114191.99,
      "low": 114086.14,
      "close": 114095.93,
      "volume": 18.56614,
      "amount": 0
    },
    {
      "timestamp": "2025-08-04T06:25:00",
      "open": 114095.92,
      "high": 114120.11,
      "low": 114066.56,
      "close": 114113.99,
      "volume": 11.64822,
      "amount": 0
    },
    {
      "timestamp": "2025-08-04T06:30:00",
      "open": 114113.99,
      "high": 114239.56,
      "low": 114113.99,
      "close": 114239.56,
      "volume": 15.50322,
      "amount": 0
    },
    {
      "timestamp": "2025-08-04T06:35:00",
      "open": 114239.56,
      "high": 114263.19,
      "low": 114201.17,
      "close": 114217.45,
      "volume": 7.00873,
      "amount": 0
    },
    {
      "timestamp": "2025-08-04T06:40:00",
      "open": 114217.44,
      "high": 114263.48,
      "low": 114193.04,
      "close": 114263.47,
      "volume": 11.15356,
      "amount": 0
    },
    {
      "timestamp": "2025-08-04T06:45:00",
      "open": 114263.48,
      "high": 114337.01,
      "low": 114245.65,
      "close": 114337.01,
      "volume": 10.33899,
      "amount": 0
    },
    {
      "timestamp": "2025-08-04T06:50:00",
      "open": 114337.0,
      "high": 114369.55,
      "low": 114300.77,
      "close": 114369.55,
      "volume": 11.06049,
      "amount": 0
    },
    {
      "timestamp": "2025-08-04T06:55:00",
      "open": 114369.54,
      "high": 114369.54,
      "low": 114300.83,
      "close": 114324.83,
      "volume": 17.20435,
      "amount": 0
    },
    {
      "timestamp": "2025-08-04T07:00:00",
      "open": 114324.84,
      "high": 114380.0,
      "low": 114268.38,
      "close": 114376.64,
      "volume": 33.85083,
      "amount": 0
    },
    {
      "timestamp": "2025-08-04T07:05:00",
      "open": 114376.65,
      "high": 114390.97,
      "low": 114306.52,
      "close": 114389.99,
      "volume": 21.15709,
      "amount": 0
    },
    {
      "timestamp": "2025-08-04T07:10:00",
      "open": 114389.99,
      "high": 114400.0,
      "low": 114359.25,
      "close": 114393.46,
      "volume": 17.35674,
      "amount": 0
    },
    {
      "timestamp": "2025-08-04T07:15:00",
      "open": 114393.47,
      "high": 114500.0,
      "low": 114375.36,
      "close": 114497.36,
      "volume": 26.08279,
      "amount": 0
    },
    {
      "timestamp": "2025-08-04T07:20:00",
      "open": 114497.36,
      "high": 114497.37,
      "low": 114360.0,
      "close": 114387.84,
      "volume": 19.90634,
      "amount": 0
    },
    {
      "timestamp": "2025-08-04T07:25:00",
      "open": 114387.84,
      "high": 114387.84,
      "low": 114270.71,
      "close": 114270.72,
      "volume": 19.03655,
      "amount": 0
    },
    {
      "timestamp": "2025-08-04T07:30:00",
      "open": 114270.72,
      "high": 114298.6,
      "low": 114229.15,
      "close": 114244.0,
      "volume": 17.99023,
      "amount": 0
    },
    {
      "timestamp": "2025-08-04T07:35:00",
      "open": 114244.93,
      "high": 114251.43,
      "low": 114222.0,
      "close": 114225.02,
      "volume": 7.78682,
      "amount": 0
    },
    {
      "timestamp": "2025-08-04T07:40:00",
      "open": 114225.01,
      "high": 114240.99,
      "low": 114213.91,
      "close": 114238.0,
      "volume": 11.39665,
      "amount": 0
    },
    {
      "timestamp": "2025-08-04T07:45:00",
      "open": 114238.0,
      "high": 114238.0,
      "low": 114176.25,
      "close": 114180.31,
      "volume": 20.17824,
      "amount": 0
    },
    {
      "timestamp": "2025-08-04T07:50:00",
      "open": 114180.31,
      "high": 114191.87,
      "low": 114176.0,
      "close": 114176.0,
      "volume": 10.04168,
      "amount": 0
    },
    {
      "timestamp": "2025-08-04T07:55:00",
      "open": 114176.0,
      "high": 114218.71,
      "low": 114176.0,
      "close": 114208.8,
      "volume": 13.33327,
      "amount": 0
    },
    {
      "timestamp": "2025-08-04T08:00:00",
      "open": 114208.81,
      "high": 114331.7,
      "low": 114208.8,
      "close": 114228.15,
      "volume": 55.79622,
      "amount": 0
    },
    {
      "timestamp": "2025-08-04T08:05:00",
      "open": 114228.15,
      "high": 114228.15,
      "low": 114122.64,
      "close": 114136.0,
      "volume": 76.21831,
      "amount": 0
    },
    {
      "timestamp": "2025-08-04T08:10:00",
      "open": 114135.99,
      "high": 114183.93,
      "low": 114107.6,
      "close": 114158.99,
      "volume": 26.91726,
      "amount": 0
    },
    {
      "timestamp": "2025-08-04T08:15:00",
      "open": 114159.0,
      "high": 114160.0,
      "low": 114112.09,
      "close": 114160.0,
      "volume": 37.65251,
      "amount": 0
    },
    {
      "timestamp": "2025-08-04T08:20:00",
      "open": 114159.99,
      "high": 114342.63,
      "low": 114131.95,
      "close": 114302.81,
      "volume": 36.96573,
      "amount": 0
    },
    {
      "timestamp": "2025-08-04T08:25:00",
      "open": 114302.8,
      "high": 114400.0,
      "low": 114250.25,
      "close": 114350.47,
      "volume": 46.18823,
      "amount": 0
    },
    {
      "timestamp": "2025-08-04T08:30:00",
      "open": 114350.47,
      "high": 114404.23,
      "low": 114292.52,
      "close": 114329.57,
      "volume": 27.5398,
      "amount": 0
    },
    {
      "timestamp": "2025-08-04T08:35:00",
      "open": 114329.58,
      "high": 114440.0,
      "low": 114329.58,
      "close": 114430.11,
      "volume": 18.80649,
      "amount": 0
    },
    {
      "timestamp": "2025-08-04T08:40:00",
      "open": 114430.11,
      "high": 114590.91,
      "low": 114430.11,
      "close": 114590.91,
      "volume": 24.74966,
      "amount": 0
    }
  ],
  "analysis": {
    "continuity": {
      "last_prediction": {
        "open": 113381.140625,
        "high": 113437.6171875,
        "low": 113326.859375,
        "close": 113379.7890625
      },
      "first_actual": {
        "open": 113818.86,
        "high": 113818.87,
        "low": 113720.0,
        "close": 113778.65
      },
      "gaps": {
        "open_gap": 437.7193750000006,
        "high_gap": 381.25281249999534,
        "low_gap": 393.140625,
        "close_gap": 398.8609374999942
      },
      "gap_percentages": {
        "open_gap_pct": 0.3845754341591548,
        "high_gap_pct": 0.3349645032497646,
        "low_gap_pct": 0.34570930794934923,
        "close_gap_pct": 0.35055868346125935
      }
    }
  }
}


================================================================================
FILE: Kronos-master\webui\prediction_results\prediction_20250826_164030.json
SIZE: 53423
SHA256: 59C8501626E9EFE8A3F74F8B9C59F06611B461C039E565868D44989D6D2F9035
================================================================================
{
  "timestamp": "2025-08-26T16:40:30.376779",
  "file_path": "/Users/charles/Kronos/data/BTC_USDT_USDT-5m-futures.feather",
  "prediction_type": "Kronos模型预测 (选择的窗口内：前400个数据点预测，后120个数据点对比，时间跨度: 1 days 19:15:00)",
  "prediction_params": {
    "lookback": 400,
    "pred_len": 120,
    "temperature": 0.5,
    "top_p": 0.9,
    "sample_count": 2,
    "start_date": "2025-08-02T13:24"
  },
  "input_data_summary": {
    "rows": 400,
    "columns": [
      "open",
      "high",
      "low",
      "close",
      "volume"
    ],
    "price_range": {
      "open": {
        "min": 112046.9,
        "max": 114231.95
      },
      "high": {
        "min": 112200.0,
        "max": 114260.31
      },
      "low": {
        "min": 111920.0,
        "max": 114085.61
      },
      "close": {
        "min": 112046.9,
        "max": 114231.95
      }
    },
    "last_values": {
      "open": 113769.56,
      "high": 113852.6,
      "low": 113731.29,
      "close": 113818.87
    }
  },
  "prediction_results": [
    {
      "timestamp": "2025-08-03T22:45:00",
      "open": 115455.015625,
      "high": 115571.484375,
      "low": 115575.203125,
      "close": 115632.1328125,
      "volume": 129.63934326171875,
      "amount": 10159292.0
    },
    {
      "timestamp": "2025-08-03T22:50:00",
      "open": 115436.078125,
      "high": 115442.3359375,
      "low": 115549.5,
      "close": 115522.7421875,
      "volume": 81.58992004394531,
      "amount": 7537994.5
    },
    {
      "timestamp": "2025-08-03T22:55:00",
      "open": 115401.7265625,
      "high": 115467.5390625,
      "low": 115562.6796875,
      "close": 115595.859375,
      "volume": 70.7117919921875,
      "amount": 7003661.0
    },
    {
      "timestamp": "2025-08-03T23:00:00",
      "open": 115321.984375,
      "high": 115397.4140625,
      "low": 115441.3828125,
      "close": 115466.328125,
      "volume": 104.09275817871094,
      "amount": 9397030.0
    },
    {
      "timestamp": "2025-08-03T23:05:00",
      "open": 115406.6953125,
      "high": 115398.4296875,
      "low": 115518.6796875,
      "close": 115481.6640625,
      "volume": 76.43174743652344,
      "amount": 7945189.0
    },
    {
      "timestamp": "2025-08-03T23:10:00",
      "open": 115332.546875,
      "high": 115327.4921875,
      "low": 115474.265625,
      "close": 115450.6171875,
      "volume": 70.987548828125,
      "amount": 7257327.0
    },
    {
      "timestamp": "2025-08-03T23:15:00",
      "open": 115366.5234375,
      "high": 115257.703125,
      "low": 115367.5703125,
      "close": 115269.59375,
      "volume": 74.90011596679688,
      "amount": 7746324.0
    },
    {
      "timestamp": "2025-08-03T23:20:00",
      "open": 115292.7734375,
      "high": 115185.4453125,
      "low": 115280.1171875,
      "close": 115178.015625,
      "volume": 63.781890869140625,
      "amount": 6376956.0
    },
    {
      "timestamp": "2025-08-03T23:25:00",
      "open": 115252.2890625,
      "high": 115150.5859375,
      "low": 115130.421875,
      "close": 115026.59375,
      "volume": 77.04185485839844,
      "amount": 6413622.0
    },
    {
      "timestamp": "2025-08-03T23:30:00",
      "open": 115152.3828125,
      "high": 115032.9296875,
      "low": 115205.875,
      "close": 115119.4296875,
      "volume": 59.65519332885742,
      "amount": 6371597.5
    },
    {
      "timestamp": "2025-08-03T23:35:00",
      "open": 115228.234375,
      "high": 115163.1640625,
      "low": 115209.3515625,
      "close": 115112.234375,
      "volume": 67.44253540039062,
      "amount": 7185112.0
    },
    {
      "timestamp": "2025-08-03T23:40:00",
      "open": 115239.3515625,
      "high": 115191.03125,
      "low": 115251.1640625,
      "close": 115176.578125,
      "volume": 61.71026611328125,
      "amount": 6203269.5
    },
    {
      "timestamp": "2025-08-03T23:45:00",
      "open": 115139.859375,
      "high": 115153.703125,
      "low": 115279.4921875,
      "close": 115277.203125,
      "volume": 58.20198059082031,
      "amount": 6317138.0
    },
    {
      "timestamp": "2025-08-03T23:50:00",
      "open": 115220.25,
      "high": 115138.4453125,
      "low": 115203.515625,
      "close": 115115.46875,
      "volume": 62.63746643066406,
      "amount": 6791257.0
    },
    {
      "timestamp": "2025-08-03T23:55:00",
      "open": 115023.9609375,
      "high": 114954.9765625,
      "low": 115108.5,
      "close": 115044.453125,
      "volume": 51.43902587890625,
      "amount": 5702650.5
    },
    {
      "timestamp": "2025-08-04T00:00:00",
      "open": 115037.3828125,
      "high": 114908.296875,
      "low": 114975.046875,
      "close": 114888.4765625,
      "volume": 58.63633728027344,
      "amount": 6069637.5
    },
    {
      "timestamp": "2025-08-04T00:05:00",
      "open": 114997.125,
      "high": 114862.3046875,
      "low": 114930.4765625,
      "close": 114811.03125,
      "volume": 56.432838439941406,
      "amount": 6108039.0
    },
    {
      "timestamp": "2025-08-04T00:10:00",
      "open": 114911.3828125,
      "high": 114777.3671875,
      "low": 114912.0390625,
      "close": 114804.0703125,
      "volume": 47.34467315673828,
      "amount": 5211691.5
    },
    {
      "timestamp": "2025-08-04T00:15:00",
      "open": 114935.9921875,
      "high": 114746.28125,
      "low": 114800.1484375,
      "close": 114668.2265625,
      "volume": 45.670166015625,
      "amount": 5104524.5
    },
    {
      "timestamp": "2025-08-04T00:20:00",
      "open": 114821.25,
      "high": 114656.921875,
      "low": 114567.546875,
      "close": 114448.7578125,
      "volume": 52.655662536621094,
      "amount": 5720540.0
    },
    {
      "timestamp": "2025-08-04T00:25:00",
      "open": 114577.0390625,
      "high": 114575.609375,
      "low": 114638.421875,
      "close": 114611.0859375,
      "volume": 44.83567810058594,
      "amount": 4933846.0
    },
    {
      "timestamp": "2025-08-04T00:30:00",
      "open": 114754.8828125,
      "high": 114596.671875,
      "low": 114696.1328125,
      "close": 114574.6796875,
      "volume": 44.28451156616211,
      "amount": 4908147.5
    },
    {
      "timestamp": "2025-08-04T00:35:00",
      "open": 114662.6875,
      "high": 114541.8125,
      "low": 114634.2578125,
      "close": 114537.03125,
      "volume": 45.450439453125,
      "amount": 4953531.0
    },
    {
      "timestamp": "2025-08-04T00:40:00",
      "open": 114626.96875,
      "high": 114500.6484375,
      "low": 114542.4375,
      "close": 114445.6171875,
      "volume": 53.83380889892578,
      "amount": 5832328.5
    },
    {
      "timestamp": "2025-08-04T00:45:00",
      "open": 114509.2578125,
      "high": 114467.578125,
      "low": 114494.515625,
      "close": 114409.8046875,
      "volume": 57.09456253051758,
      "amount": 6184631.0
    },
    {
      "timestamp": "2025-08-04T00:50:00",
      "open": 114650.4140625,
      "high": 114530.359375,
      "low": 114569.421875,
      "close": 114476.015625,
      "volume": 53.96592712402344,
      "amount": 5701854.0
    },
    {
      "timestamp": "2025-08-04T00:55:00",
      "open": 114588.984375,
      "high": 114475.9921875,
      "low": 114458.8125,
      "close": 114334.59375,
      "volume": 44.77265548706055,
      "amount": 4864808.0
    },
    {
      "timestamp": "2025-08-04T01:00:00",
      "open": 114555.5078125,
      "high": 114469.3515625,
      "low": 114520.9140625,
      "close": 114439.7734375,
      "volume": 52.58253479003906,
      "amount": 5537041.5
    },
    {
      "timestamp": "2025-08-04T01:05:00",
      "open": 114583.9921875,
      "high": 114509.8359375,
      "low": 114630.1640625,
      "close": 114541.75,
      "volume": 44.1363525390625,
      "amount": 4819767.0
    },
    {
      "timestamp": "2025-08-04T01:10:00",
      "open": 114670.75,
      "high": 114545.65625,
      "low": 114655.2890625,
      "close": 114546.484375,
      "volume": 49.939693450927734,
      "amount": 5390451.5
    },
    {
      "timestamp": "2025-08-04T01:15:00",
      "open": 114648.859375,
      "high": 114544.9453125,
      "low": 114690.3359375,
      "close": 114584.09375,
      "volume": 43.12535858154297,
      "amount": 4739526.0
    },
    {
      "timestamp": "2025-08-04T01:20:00",
      "open": 114597.71875,
      "high": 114459.8671875,
      "low": 114460.0,
      "close": 114350.40625,
      "volume": 56.180572509765625,
      "amount": 6021029.0
    },
    {
      "timestamp": "2025-08-04T01:25:00",
      "open": 114504.359375,
      "high": 114434.09375,
      "low": 114531.4296875,
      "close": 114444.0234375,
      "volume": 48.609458923339844,
      "amount": 5313200.0
    },
    {
      "timestamp": "2025-08-04T01:30:00",
      "open": 114530.4375,
      "high": 114445.7421875,
      "low": 114540.0703125,
      "close": 114448.0859375,
      "volume": 49.6751594543457,
      "amount": 5381909.0
    },
    {
      "timestamp": "2025-08-04T01:35:00",
      "open": 114627.203125,
      "high": 114605.6484375,
      "low": 114688.140625,
      "close": 114628.8203125,
      "volume": 46.03386688232422,
      "amount": 5051325.0
    },
    {
      "timestamp": "2025-08-04T01:40:00",
      "open": 114636.546875,
      "high": 114529.0234375,
      "low": 114651.84375,
      "close": 114548.6796875,
      "volume": 45.36480712890625,
      "amount": 4971201.0
    },
    {
      "timestamp": "2025-08-04T01:45:00",
      "open": 114638.0234375,
      "high": 114537.5625,
      "low": 114687.328125,
      "close": 114581.7734375,
      "volume": 42.009212493896484,
      "amount": 4625290.5
    },
    {
      "timestamp": "2025-08-04T01:50:00",
      "open": 114656.765625,
      "high": 114552.953125,
      "low": 114702.875,
      "close": 114610.9453125,
      "volume": 46.88824462890625,
      "amount": 5202476.5
    },
    {
      "timestamp": "2025-08-04T01:55:00",
      "open": 114675.34375,
      "high": 114617.859375,
      "low": 114730.25,
      "close": 114650.5859375,
      "volume": 44.68227767944336,
      "amount": 4932471.5
    },
    {
      "timestamp": "2025-08-04T02:00:00",
      "open": 114634.125,
      "high": 114566.8046875,
      "low": 114611.9296875,
      "close": 114539.515625,
      "volume": 51.637699127197266,
      "amount": 5522006.0
    },
    {
      "timestamp": "2025-08-04T02:05:00",
      "open": 114641.0625,
      "high": 114514.6015625,
      "low": 114574.0703125,
      "close": 114465.2578125,
      "volume": 52.26225280761719,
      "amount": 5619689.0
    },
    {
      "timestamp": "2025-08-04T02:10:00",
      "open": 114647.546875,
      "high": 114545.0078125,
      "low": 114469.796875,
      "close": 114338.0859375,
      "volume": 45.991455078125,
      "amount": 5034860.0
    },
    {
      "timestamp": "2025-08-04T02:15:00",
      "open": 114656.53125,
      "high": 114504.1875,
      "low": 114529.7578125,
      "close": 114422.9765625,
      "volume": 44.97373580932617,
      "amount": 4899156.0
    },
    {
      "timestamp": "2025-08-04T02:20:00",
      "open": 114548.5703125,
      "high": 114422.9609375,
      "low": 114532.125,
      "close": 114434.1875,
      "volume": 44.235923767089844,
      "amount": 4920179.0
    },
    {
      "timestamp": "2025-08-04T02:25:00",
      "open": 114592.8125,
      "high": 114462.984375,
      "low": 114519.2109375,
      "close": 114400.8125,
      "volume": 50.830650329589844,
      "amount": 5523088.0
    },
    {
      "timestamp": "2025-08-04T02:30:00",
      "open": 114536.4375,
      "high": 114443.8046875,
      "low": 114538.8671875,
      "close": 114451.1328125,
      "volume": 49.23502731323242,
      "amount": 5376713.5
    },
    {
      "timestamp": "2025-08-04T02:35:00",
      "open": 114568.6953125,
      "high": 114445.8359375,
      "low": 114461.359375,
      "close": 114370.1875,
      "volume": 49.81633377075195,
      "amount": 5353058.5
    },
    {
      "timestamp": "2025-08-04T02:40:00",
      "open": 114632.25,
      "high": 114446.0078125,
      "low": 114492.21875,
      "close": 114373.4140625,
      "volume": 43.7186279296875,
      "amount": 4785727.0
    },
    {
      "timestamp": "2025-08-04T02:45:00",
      "open": 114430.765625,
      "high": 114379.3125,
      "low": 114464.1328125,
      "close": 114404.203125,
      "volume": 42.92765808105469,
      "amount": 4719897.5
    },
    {
      "timestamp": "2025-08-04T02:50:00",
      "open": 114463.828125,
      "high": 114389.1875,
      "low": 114499.1015625,
      "close": 114432.09375,
      "volume": 41.29632568359375,
      "amount": 4577248.0
    },
    {
      "timestamp": "2025-08-04T02:55:00",
      "open": 114487.1640625,
      "high": 114399.96875,
      "low": 114506.5078125,
      "close": 114423.2890625,
      "volume": 40.11952590942383,
      "amount": 4408992.0
    },
    {
      "timestamp": "2025-08-04T03:00:00",
      "open": 114575.71875,
      "high": 114457.375,
      "low": 114529.171875,
      "close": 114433.890625,
      "volume": 51.846248626708984,
      "amount": 5457906.5
    },
    {
      "timestamp": "2025-08-04T03:05:00",
      "open": 114473.0625,
      "high": 114387.9375,
      "low": 114467.3203125,
      "close": 114379.75,
      "volume": 46.06415557861328,
      "amount": 5096906.0
    },
    {
      "timestamp": "2025-08-04T03:10:00",
      "open": 114479.7109375,
      "high": 114408.078125,
      "low": 114511.1796875,
      "close": 114447.4921875,
      "volume": 49.344482421875,
      "amount": 5461043.0
    },
    {
      "timestamp": "2025-08-04T03:15:00",
      "open": 114487.0,
      "high": 114515.0234375,
      "low": 114421.0859375,
      "close": 114343.0546875,
      "volume": 45.10841369628906,
      "amount": 4927545.0
    },
    {
      "timestamp": "2025-08-04T03:20:00",
      "open": 114458.71875,
      "high": 114444.5703125,
      "low": 114494.5390625,
      "close": 114449.7578125,
      "volume": 47.62921905517578,
      "amount": 5202516.0
    },
    {
      "timestamp": "2025-08-04T03:25:00",
      "open": 114490.484375,
      "high": 114414.125,
      "low": 114482.7109375,
      "close": 114402.328125,
      "volume": 50.91501235961914,
      "amount": 5397512.5
    },
    {
      "timestamp": "2025-08-04T03:30:00",
      "open": 114528.3046875,
      "high": 114420.25,
      "low": 114534.0546875,
      "close": 114429.5390625,
      "volume": 46.04032897949219,
      "amount": 5035857.5
    },
    {
      "timestamp": "2025-08-04T03:35:00",
      "open": 114426.90625,
      "high": 114323.3203125,
      "low": 114445.71875,
      "close": 114352.8671875,
      "volume": 40.96333312988281,
      "amount": 4455150.0
    },
    {
      "timestamp": "2025-08-04T03:40:00",
      "open": 114517.3984375,
      "high": 114323.5546875,
      "low": 114383.7109375,
      "close": 114261.75,
      "volume": 45.44715118408203,
      "amount": 4934157.5
    },
    {
      "timestamp": "2025-08-04T03:45:00",
      "open": 114302.3515625,
      "high": 114231.4296875,
      "low": 114289.2578125,
      "close": 114228.7578125,
      "volume": 43.93486404418945,
      "amount": 4766163.5
    },
    {
      "timestamp": "2025-08-04T03:50:00",
      "open": 114325.3125,
      "high": 114231.0859375,
      "low": 114307.03125,
      "close": 114229.265625,
      "volume": 48.3401985168457,
      "amount": 5313459.0
    },
    {
      "timestamp": "2025-08-04T03:55:00",
      "open": 114317.09375,
      "high": 114286.2734375,
      "low": 114311.90625,
      "close": 114205.96875,
      "volume": 48.20363998413086,
      "amount": 5201108.0
    },
    {
      "timestamp": "2025-08-04T04:00:00",
      "open": 114486.6484375,
      "high": 114379.171875,
      "low": 114482.9453125,
      "close": 114397.328125,
      "volume": 48.610496520996094,
      "amount": 5270547.0
    },
    {
      "timestamp": "2025-08-04T04:05:00",
      "open": 114371.609375,
      "high": 114278.96875,
      "low": 114373.578125,
      "close": 114293.6875,
      "volume": 43.09859848022461,
      "amount": 4705478.0
    },
    {
      "timestamp": "2025-08-04T04:10:00",
      "open": 114435.2890625,
      "high": 114333.2421875,
      "low": 114441.015625,
      "close": 114352.9921875,
      "volume": 48.47732162475586,
      "amount": 5337748.5
    },
    {
      "timestamp": "2025-08-04T04:15:00",
      "open": 114414.609375,
      "high": 114336.7890625,
      "low": 114461.09375,
      "close": 114369.3984375,
      "volume": 40.00413131713867,
      "amount": 4422664.5
    },
    {
      "timestamp": "2025-08-04T04:20:00",
      "open": 114422.125,
      "high": 114369.0625,
      "low": 114330.1015625,
      "close": 114207.734375,
      "volume": 55.52768325805664,
      "amount": 5987836.5
    },
    {
      "timestamp": "2025-08-04T04:25:00",
      "open": 114430.53125,
      "high": 114312.390625,
      "low": 114218.390625,
      "close": 114110.6171875,
      "volume": 42.835262298583984,
      "amount": 4609226.0
    },
    {
      "timestamp": "2025-08-04T04:30:00",
      "open": 114391.609375,
      "high": 114279.0546875,
      "low": 114213.671875,
      "close": 114116.03125,
      "volume": 45.641937255859375,
      "amount": 4967376.0
    },
    {
      "timestamp": "2025-08-04T04:35:00",
      "open": 114181.5859375,
      "high": 114098.2421875,
      "low": 114053.921875,
      "close": 114001.4453125,
      "volume": 41.108131408691406,
      "amount": 4446063.0
    },
    {
      "timestamp": "2025-08-04T04:40:00",
      "open": 114271.71875,
      "high": 114169.2734375,
      "low": 114200.0546875,
      "close": 114109.6953125,
      "volume": 48.31465148925781,
      "amount": 5255990.0
    },
    {
      "timestamp": "2025-08-04T04:45:00",
      "open": 114278.2734375,
      "high": 114181.40625,
      "low": 114117.4765625,
      "close": 114016.3046875,
      "volume": 48.39365768432617,
      "amount": 5304154.0
    },
    {
      "timestamp": "2025-08-04T04:50:00",
      "open": 114134.109375,
      "high": 114036.875,
      "low": 113992.125,
      "close": 113945.6484375,
      "volume": 51.550209045410156,
      "amount": 5205732.5
    },
    {
      "timestamp": "2025-08-04T04:55:00",
      "open": 114005.65625,
      "high": 113978.609375,
      "low": 113892.375,
      "close": 113905.421875,
      "volume": 50.096675872802734,
      "amount": 5233212.0
    },
    {
      "timestamp": "2025-08-04T05:00:00",
      "open": 114124.09375,
      "high": 114016.890625,
      "low": 114014.4296875,
      "close": 113970.84375,
      "volume": 46.65256118774414,
      "amount": 4999025.0
    },
    {
      "timestamp": "2025-08-04T05:05:00",
      "open": 114219.0546875,
      "high": 114055.8359375,
      "low": 114061.2578125,
      "close": 113951.2578125,
      "volume": 44.452850341796875,
      "amount": 4800438.0
    },
    {
      "timestamp": "2025-08-04T05:10:00",
      "open": 114105.34375,
      "high": 114000.0078125,
      "low": 114049.21875,
      "close": 113980.234375,
      "volume": 47.237831115722656,
      "amount": 5112302.0
    },
    {
      "timestamp": "2025-08-04T05:15:00",
      "open": 114085.4140625,
      "high": 114027.2890625,
      "low": 114084.5078125,
      "close": 114025.421875,
      "volume": 42.26242446899414,
      "amount": 4621165.0
    },
    {
      "timestamp": "2025-08-04T05:20:00",
      "open": 114142.3671875,
      "high": 114098.2265625,
      "low": 114101.046875,
      "close": 114083.9609375,
      "volume": 44.56639862060547,
      "amount": 4874376.5
    },
    {
      "timestamp": "2025-08-04T05:25:00",
      "open": 114134.6640625,
      "high": 114068.671875,
      "low": 113980.9296875,
      "close": 113906.1640625,
      "volume": 53.919227600097656,
      "amount": 5653179.5
    },
    {
      "timestamp": "2025-08-04T05:30:00",
      "open": 114111.6328125,
      "high": 114004.0546875,
      "low": 113989.390625,
      "close": 113943.21875,
      "volume": 43.64080047607422,
      "amount": 4748617.0
    },
    {
      "timestamp": "2025-08-04T05:35:00",
      "open": 114051.296875,
      "high": 113977.609375,
      "low": 113858.484375,
      "close": 113839.96875,
      "volume": 45.261497497558594,
      "amount": 4823755.5
    },
    {
      "timestamp": "2025-08-04T05:40:00",
      "open": 113945.484375,
      "high": 113930.78125,
      "low": 113902.296875,
      "close": 113884.7109375,
      "volume": 47.80230712890625,
      "amount": 5095228.0
    },
    {
      "timestamp": "2025-08-04T05:45:00",
      "open": 113999.1171875,
      "high": 113964.9921875,
      "low": 113968.8125,
      "close": 113941.28125,
      "volume": 41.19496154785156,
      "amount": 4502209.5
    },
    {
      "timestamp": "2025-08-04T05:50:00",
      "open": 114075.453125,
      "high": 113966.09375,
      "low": 113948.359375,
      "close": 113884.9375,
      "volume": 41.609500885009766,
      "amount": 4496321.0
    },
    {
      "timestamp": "2025-08-04T05:55:00",
      "open": 113925.09375,
      "high": 113898.4609375,
      "low": 113923.328125,
      "close": 113904.2578125,
      "volume": 40.20378875732422,
      "amount": 4321534.0
    },
    {
      "timestamp": "2025-08-04T06:00:00",
      "open": 114006.578125,
      "high": 113949.6953125,
      "low": 113887.953125,
      "close": 113875.1640625,
      "volume": 45.09434509277344,
      "amount": 4867345.5
    },
    {
      "timestamp": "2025-08-04T06:05:00",
      "open": 114042.46875,
      "high": 113972.2265625,
      "low": 113911.875,
      "close": 113857.171875,
      "volume": 40.76708984375,
      "amount": 4392584.5
    },
    {
      "timestamp": "2025-08-04T06:10:00",
      "open": 113972.65625,
      "high": 113932.7578125,
      "low": 113827.3359375,
      "close": 113775.609375,
      "volume": 47.66476821899414,
      "amount": 5144365.0
    },
    {
      "timestamp": "2025-08-04T06:15:00",
      "open": 113876.2421875,
      "high": 113833.703125,
      "low": 113830.9921875,
      "close": 113817.03125,
      "volume": 39.47554016113281,
      "amount": 4257173.5
    },
    {
      "timestamp": "2025-08-04T06:20:00",
      "open": 114007.6171875,
      "high": 113918.3203125,
      "low": 113914.5,
      "close": 113871.8671875,
      "volume": 45.153079986572266,
      "amount": 4899981.0
    },
    {
      "timestamp": "2025-08-04T06:25:00",
      "open": 113950.0546875,
      "high": 113930.8125,
      "low": 113931.0859375,
      "close": 113917.25,
      "volume": 42.11788558959961,
      "amount": 4552095.0
    },
    {
      "timestamp": "2025-08-04T06:30:00",
      "open": 114048.5234375,
      "high": 113975.7109375,
      "low": 113989.1875,
      "close": 113949.5078125,
      "volume": 43.60395050048828,
      "amount": 4750070.5
    },
    {
      "timestamp": "2025-08-04T06:35:00",
      "open": 114066.0078125,
      "high": 114006.671875,
      "low": 114018.0546875,
      "close": 113969.3046875,
      "volume": 43.23912048339844,
      "amount": 4688447.5
    },
    {
      "timestamp": "2025-08-04T06:40:00",
      "open": 114006.0859375,
      "high": 113928.9765625,
      "low": 113949.359375,
      "close": 113904.3046875,
      "volume": 38.59415054321289,
      "amount": 4248942.5
    },
    {
      "timestamp": "2025-08-04T06:45:00",
      "open": 113971.1484375,
      "high": 113926.5078125,
      "low": 113884.125,
      "close": 113863.21875,
      "volume": 44.6035041809082,
      "amount": 4747270.5
    },
    {
      "timestamp": "2025-08-04T06:50:00",
      "open": 114174.4375,
      "high": 114026.890625,
      "low": 114079.4609375,
      "close": 114005.8515625,
      "volume": 39.133811950683594,
      "amount": 4297767.0
    },
    {
      "timestamp": "2025-08-04T06:55:00",
      "open": 113964.03125,
      "high": 113891.1875,
      "low": 113984.03125,
      "close": 113919.4296875,
      "volume": 35.98876190185547,
      "amount": 3838203.75
    },
    {
      "timestamp": "2025-08-04T07:00:00",
      "open": 113981.7109375,
      "high": 113854.421875,
      "low": 113873.9609375,
      "close": 113805.5078125,
      "volume": 42.88663864135742,
      "amount": 4608428.5
    },
    {
      "timestamp": "2025-08-04T07:05:00",
      "open": 113855.328125,
      "high": 113791.359375,
      "low": 113781.0625,
      "close": 113775.046875,
      "volume": 42.31264877319336,
      "amount": 4409249.0
    },
    {
      "timestamp": "2025-08-04T07:10:00",
      "open": 114016.0,
      "high": 113883.59375,
      "low": 113923.015625,
      "close": 113856.453125,
      "volume": 38.264442443847656,
      "amount": 4177523.5
    },
    {
      "timestamp": "2025-08-04T07:15:00",
      "open": 113830.8671875,
      "high": 113805.046875,
      "low": 113807.140625,
      "close": 113805.4140625,
      "volume": 39.571720123291016,
      "amount": 4225126.5
    },
    {
      "timestamp": "2025-08-04T07:20:00",
      "open": 114004.6640625,
      "high": 113872.3203125,
      "low": 113915.15625,
      "close": 113845.234375,
      "volume": 38.07830047607422,
      "amount": 4152206.5
    },
    {
      "timestamp": "2025-08-04T07:25:00",
      "open": 113867.2109375,
      "high": 113845.2890625,
      "low": 113886.71875,
      "close": 113855.5078125,
      "volume": 34.99419021606445,
      "amount": 3753919.75
    },
    {
      "timestamp": "2025-08-04T07:30:00",
      "open": 113953.0234375,
      "high": 113878.7578125,
      "low": 113929.390625,
      "close": 113880.0078125,
      "volume": 41.29441833496094,
      "amount": 4502050.5
    },
    {
      "timestamp": "2025-08-04T07:35:00",
      "open": 113938.28125,
      "high": 113867.296875,
      "low": 113893.5625,
      "close": 113849.71875,
      "volume": 42.02617263793945,
      "amount": 4532322.0
    },
    {
      "timestamp": "2025-08-04T07:40:00",
      "open": 113981.078125,
      "high": 113916.1484375,
      "low": 113958.7265625,
      "close": 113913.96875,
      "volume": 39.11062240600586,
      "amount": 4258040.0
    },
    {
      "timestamp": "2025-08-04T07:45:00",
      "open": 113892.1796875,
      "high": 113874.3671875,
      "low": 113899.9140625,
      "close": 113879.65625,
      "volume": 37.458473205566406,
      "amount": 4035411.75
    },
    {
      "timestamp": "2025-08-04T07:50:00",
      "open": 114071.1953125,
      "high": 113929.171875,
      "low": 113928.9296875,
      "close": 113845.6796875,
      "volume": 40.300376892089844,
      "amount": 4361533.5
    },
    {
      "timestamp": "2025-08-04T07:55:00",
      "open": 113920.015625,
      "high": 113840.2421875,
      "low": 113879.546875,
      "close": 113829.90625,
      "volume": 41.73031997680664,
      "amount": 4465553.5
    },
    {
      "timestamp": "2025-08-04T08:00:00",
      "open": 113836.0859375,
      "high": 113834.5703125,
      "low": 113831.2734375,
      "close": 113817.78125,
      "volume": 44.532440185546875,
      "amount": 4769090.5
    },
    {
      "timestamp": "2025-08-04T08:05:00",
      "open": 113819.78125,
      "high": 113780.8515625,
      "low": 113824.4921875,
      "close": 113790.5546875,
      "volume": 38.99913787841797,
      "amount": 4211254.0
    },
    {
      "timestamp": "2025-08-04T08:10:00",
      "open": 113903.890625,
      "high": 113845.234375,
      "low": 113875.796875,
      "close": 113843.2734375,
      "volume": 41.77584457397461,
      "amount": 4571208.5
    },
    {
      "timestamp": "2025-08-04T08:15:00",
      "open": 113837.34375,
      "high": 113827.5,
      "low": 113824.234375,
      "close": 113824.0078125,
      "volume": 37.30759048461914,
      "amount": 4033785.25
    },
    {
      "timestamp": "2025-08-04T08:20:00",
      "open": 113846.046875,
      "high": 113763.609375,
      "low": 113776.8515625,
      "close": 113731.1875,
      "volume": 43.29218673706055,
      "amount": 4632921.0
    },
    {
      "timestamp": "2025-08-04T08:25:00",
      "open": 113798.25,
      "high": 113783.6796875,
      "low": 113753.0625,
      "close": 113764.7109375,
      "volume": 42.041622161865234,
      "amount": 4499699.5
    },
    {
      "timestamp": "2025-08-04T08:30:00",
      "open": 113882.421875,
      "high": 113803.921875,
      "low": 113857.9375,
      "close": 113809.234375,
      "volume": 43.092411041259766,
      "amount": 4638434.0
    },
    {
      "timestamp": "2025-08-04T08:35:00",
      "open": 113854.3125,
      "high": 113780.09375,
      "low": 113783.1953125,
      "close": 113743.7265625,
      "volume": 40.99473190307617,
      "amount": 4396814.5
    },
    {
      "timestamp": "2025-08-04T08:40:00",
      "open": 113831.2890625,
      "high": 113853.140625,
      "low": 113816.4609375,
      "close": 113776.7890625,
      "volume": 43.13540267944336,
      "amount": 4580502.0
    }
  ],
  "actual_data": [
    {
      "timestamp": "2025-08-03T22:45:00",
      "open": 113818.86,
      "high": 113818.87,
      "low": 113720.0,
      "close": 113778.65,
      "volume": 14.54254,
      "amount": 0
    },
    {
      "timestamp": "2025-08-03T22:50:00",
      "open": 113778.65,
      "high": 113830.45,
      "low": 113746.49,
      "close": 113794.0,
      "volume": 10.12156,
      "amount": 0
    },
    {
      "timestamp": "2025-08-03T22:55:00",
      "open": 113794.0,
      "high": 113814.29,
      "low": 113780.0,
      "close": 113792.28,
      "volume": 9.65969,
      "amount": 0
    },
    {
      "timestamp": "2025-08-03T23:00:00",
      "open": 113792.29,
      "high": 113792.29,
      "low": 113680.0,
      "close": 113760.0,
      "volume": 13.58601,
      "amount": 0
    },
    {
      "timestamp": "2025-08-03T23:05:00",
      "open": 113760.0,
      "high": 113760.0,
      "low": 113695.89,
      "close": 113721.74,
      "volume": 16.83734,
      "amount": 0
    },
    {
      "timestamp": "2025-08-03T23:10:00",
      "open": 113721.74,
      "high": 113767.96,
      "low": 113704.05,
      "close": 113767.96,
      "volume": 14.03855,
      "amount": 0
    },
    {
      "timestamp": "2025-08-03T23:15:00",
      "open": 113767.95,
      "high": 113873.72,
      "low": 113767.95,
      "close": 113820.02,
      "volume": 15.00857,
      "amount": 0
    },
    {
      "timestamp": "2025-08-03T23:20:00",
      "open": 113820.02,
      "high": 113848.21,
      "low": 113759.12,
      "close": 113759.13,
      "volume": 13.7604,
      "amount": 0
    },
    {
      "timestamp": "2025-08-03T23:25:00",
      "open": 113759.12,
      "high": 113851.91,
      "low": 113759.12,
      "close": 113844.7,
      "volume": 6.74711,
      "amount": 0
    },
    {
      "timestamp": "2025-08-03T23:30:00",
      "open": 113844.7,
      "high": 113867.23,
      "low": 113674.05,
      "close": 113704.06,
      "volume": 29.17784,
      "amount": 0
    },
    {
      "timestamp": "2025-08-03T23:35:00",
      "open": 113704.05,
      "high": 113868.0,
      "low": 113704.05,
      "close": 113868.0,
      "volume": 53.0785,
      "amount": 0
    },
    {
      "timestamp": "2025-08-03T23:40:00",
      "open": 113868.0,
      "high": 113958.76,
      "low": 113846.0,
      "close": 113934.03,
      "volume": 20.4192,
      "amount": 0
    },
    {
      "timestamp": "2025-08-03T23:45:00",
      "open": 113934.03,
      "high": 113966.0,
      "low": 113891.02,
      "close": 113935.59,
      "volume": 17.1532,
      "amount": 0
    },
    {
      "timestamp": "2025-08-03T23:50:00",
      "open": 113935.59,
      "high": 113935.59,
      "low": 113891.02,
      "close": 113920.86,
      "volume": 7.42782,
      "amount": 0
    },
    {
      "timestamp": "2025-08-03T23:55:00",
      "open": 113920.86,
      "high": 113964.35,
      "low": 113920.85,
      "close": 113959.06,
      "volume": 9.28142,
      "amount": 0
    },
    {
      "timestamp": "2025-08-04T00:00:00",
      "open": 113959.06,
      "high": 113959.06,
      "low": 113905.5,
      "close": 113905.51,
      "volume": 35.04635,
      "amount": 0
    },
    {
      "timestamp": "2025-08-04T00:05:00",
      "open": 113905.5,
      "high": 113905.51,
      "low": 113837.54,
      "close": 113837.54,
      "volume": 9.44145,
      "amount": 0
    },
    {
      "timestamp": "2025-08-04T00:10:00",
      "open": 113837.55,
      "high": 113876.25,
      "low": 113775.55,
      "close": 113783.17,
      "volume": 41.09326,
      "amount": 0
    },
    {
      "timestamp": "2025-08-04T00:15:00",
      "open": 113783.16,
      "high": 113834.97,
      "low": 113775.61,
      "close": 113834.97,
      "volume": 40.77413,
      "amount": 0
    },
    {
      "timestamp": "2025-08-04T00:20:00",
      "open": 113834.96,
      "high": 113845.0,
      "low": 113810.03,
      "close": 113845.0,
      "volume": 14.31007,
      "amount": 0
    },
    {
      "timestamp": "2025-08-04T00:25:00",
      "open": 113844.99,
      "high": 113880.71,
      "low": 113844.99,
      "close": 113877.4,
      "volume": 14.59128,
      "amount": 0
    },
    {
      "timestamp": "2025-08-04T00:30:00",
      "open": 113877.4,
      "high": 113945.83,
      "low": 113877.39,
      "close": 113926.0,
      "volume": 9.72979,
      "amount": 0
    },
    {
      "timestamp": "2025-08-04T00:35:00",
      "open": 113926.0,
      "high": 113978.44,
      "low": 113925.99,
      "close": 113978.44,
      "volume": 19.72191,
      "amount": 0
    },
    {
      "timestamp": "2025-08-04T00:40:00",
      "open": 113978.43,
      "high": 113978.44,
      "low": 113946.6,
      "close": 113964.36,
      "volume": 11.21113,
      "amount": 0
    },
    {
      "timestamp": "2025-08-04T00:45:00",
      "open": 113964.36,
      "high": 113989.85,
      "low": 113964.36,
      "close": 113989.84,
      "volume": 10.03616,
      "amount": 0
    },
    {
      "timestamp": "2025-08-04T00:50:00",
      "open": 113989.85,
      "high": 114026.82,
      "low": 113912.0,
      "close": 113919.19,
      "volume": 31.76459,
      "amount": 0
    },
    {
      "timestamp": "2025-08-04T00:55:00",
      "open": 113919.19,
      "high": 113995.16,
      "low": 113919.19,
      "close": 113995.16,
      "volume": 8.94067,
      "amount": 0
    },
    {
      "timestamp": "2025-08-04T01:00:00",
      "open": 113995.15,
      "high": 114026.12,
      "low": 113990.0,
      "close": 114023.79,
      "volume": 16.75389,
      "amount": 0
    },
    {
      "timestamp": "2025-08-04T01:05:00",
      "open": 114023.78,
      "high": 114083.23,
      "low": 114023.78,
      "close": 114083.23,
      "volume": 13.01267,
      "amount": 0
    },
    {
      "timestamp": "2025-08-04T01:10:00",
      "open": 114083.23,
      "high": 114165.09,
      "low": 114083.22,
      "close": 114128.27,
      "volume": 55.82393,
      "amount": 0
    },
    {
      "timestamp": "2025-08-04T01:15:00",
      "open": 114128.27,
      "high": 114154.0,
      "low": 114029.74,
      "close": 114048.0,
      "volume": 17.89744,
      "amount": 0
    },
    {
      "timestamp": "2025-08-04T01:20:00",
      "open": 114047.99,
      "high": 114060.0,
      "low": 114007.62,
      "close": 114023.31,
      "volume": 11.70459,
      "amount": 0
    },
    {
      "timestamp": "2025-08-04T01:25:00",
      "open": 114023.32,
      "high": 114065.0,
      "low": 114020.09,
      "close": 114020.09,
      "volume": 8.46842,
      "amount": 0
    },
    {
      "timestamp": "2025-08-04T01:30:00",
      "open": 114020.1,
      "high": 114106.7,
      "low": 114020.09,
      "close": 114077.01,
      "volume": 7.85848,
      "amount": 0
    },
    {
      "timestamp": "2025-08-04T01:35:00",
      "open": 114077.01,
      "high": 114104.93,
      "low": 114043.13,
      "close": 114080.01,
      "volume": 10.12075,
      "amount": 0
    },
    {
      "timestamp": "2025-08-04T01:40:00",
      "open": 114080.0,
      "high": 114080.01,
      "low": 113953.97,
      "close": 113955.69,
      "volume": 19.28733,
      "amount": 0
    },
    {
      "timestamp": "2025-08-04T01:45:00",
      "open": 113955.7,
      "high": 114030.03,
      "low": 113955.69,
      "close": 114006.0,
      "volume": 20.34982,
      "amount": 0
    },
    {
      "timestamp": "2025-08-04T01:50:00",
      "open": 114005.99,
      "high": 114080.0,
      "low": 114005.99,
      "close": 114060.01,
      "volume": 10.21555,
      "amount": 0
    },
    {
      "timestamp": "2025-08-04T01:55:00",
      "open": 114060.01,
      "high": 114117.42,
      "low": 114060.0,
      "close": 114117.42,
      "volume": 7.46354,
      "amount": 0
    },
    {
      "timestamp": "2025-08-04T02:00:00",
      "open": 114117.42,
      "high": 114117.42,
      "low": 114100.0,
      "close": 114106.0,
      "volume": 6.1071,
      "amount": 0
    },
    {
      "timestamp": "2025-08-04T02:05:00",
      "open": 114106.0,
      "high": 114118.74,
      "low": 114060.36,
      "close": 114114.29,
      "volume": 22.4216,
      "amount": 0
    },
    {
      "timestamp": "2025-08-04T02:10:00",
      "open": 114114.3,
      "high": 114119.99,
      "low": 114107.34,
      "close": 114119.99,
      "volume": 4.34802,
      "amount": 0
    },
    {
      "timestamp": "2025-08-04T02:15:00",
      "open": 114119.98,
      "high": 114124.35,
      "low": 114077.0,
      "close": 114113.01,
      "volume": 13.87815,
      "amount": 0
    },
    {
      "timestamp": "2025-08-04T02:20:00",
      "open": 114113.02,
      "high": 114150.0,
      "low": 114113.01,
      "close": 114150.0,
      "volume": 12.15861,
      "amount": 0
    },
    {
      "timestamp": "2025-08-04T02:25:00",
      "open": 114150.0,
      "high": 114460.15,
      "low": 114149.99,
      "close": 114302.3,
      "volume": 169.23554,
      "amount": 0
    },
    {
      "timestamp": "2025-08-04T02:30:00",
      "open": 114302.3,
      "high": 114358.14,
      "low": 114180.91,
      "close": 114180.91,
      "volume": 23.19143,
      "amount": 0
    },
    {
      "timestamp": "2025-08-04T02:35:00",
      "open": 114180.92,
      "high": 114198.72,
      "low": 114127.23,
      "close": 114198.72,
      "volume": 12.00735,
      "amount": 0
    },
    {
      "timestamp": "2025-08-04T02:40:00",
      "open": 114198.71,
      "high": 114371.02,
      "low": 114198.71,
      "close": 114339.43,
      "volume": 16.59558,
      "amount": 0
    },
    {
      "timestamp": "2025-08-04T02:45:00",
      "open": 114339.44,
      "high": 114429.3,
      "low": 114339.43,
      "close": 114384.61,
      "volume": 49.04333,
      "amount": 0
    },
    {
      "timestamp": "2025-08-04T02:50:00",
      "open": 114384.6,
      "high": 114409.31,
      "low": 114331.26,
      "close": 114354.57,
      "volume": 19.45813,
      "amount": 0
    },
    {
      "timestamp": "2025-08-04T02:55:00",
      "open": 114354.57,
      "high": 114380.41,
      "low": 114316.3,
      "close": 114380.4,
      "volume": 13.20374,
      "amount": 0
    },
    {
      "timestamp": "2025-08-04T03:00:00",
      "open": 114380.41,
      "high": 114485.17,
      "low": 114340.0,
      "close": 114359.99,
      "volume": 30.96198,
      "amount": 0
    },
    {
      "timestamp": "2025-08-04T03:05:00",
      "open": 114360.0,
      "high": 114371.55,
      "low": 114294.34,
      "close": 114350.0,
      "volume": 16.87914,
      "amount": 0
    },
    {
      "timestamp": "2025-08-04T03:10:00",
      "open": 114349.99,
      "high": 114396.74,
      "low": 114349.99,
      "close": 114392.01,
      "volume": 11.86589,
      "amount": 0
    },
    {
      "timestamp": "2025-08-04T03:15:00",
      "open": 114392.02,
      "high": 114424.21,
      "low": 114392.01,
      "close": 114422.97,
      "volume": 12.78059,
      "amount": 0
    },
    {
      "timestamp": "2025-08-04T03:20:00",
      "open": 114422.97,
      "high": 114635.0,
      "low": 114422.96,
      "close": 114593.0,
      "volume": 70.03601,
      "amount": 0
    },
    {
      "timestamp": "2025-08-04T03:25:00",
      "open": 114593.0,
      "high": 114593.0,
      "low": 114506.15,
      "close": 114522.0,
      "volume": 27.71148,
      "amount": 0
    },
    {
      "timestamp": "2025-08-04T03:30:00",
      "open": 114522.01,
      "high": 114626.61,
      "low": 114522.0,
      "close": 114622.91,
      "volume": 45.2752,
      "amount": 0
    },
    {
      "timestamp": "2025-08-04T03:35:00",
      "open": 114622.91,
      "high": 114799.97,
      "low": 114622.91,
      "close": 114664.52,
      "volume": 98.8005,
      "amount": 0
    },
    {
      "timestamp": "2025-08-04T03:40:00",
      "open": 114664.53,
      "high": 114664.53,
      "low": 114412.66,
      "close": 114412.66,
      "volume": 65.30105,
      "amount": 0
    },
    {
      "timestamp": "2025-08-04T03:45:00",
      "open": 114412.67,
      "high": 114480.0,
      "low": 114384.48,
      "close": 114410.67,
      "volume": 22.98096,
      "amount": 0
    },
    {
      "timestamp": "2025-08-04T03:50:00",
      "open": 114410.68,
      "high": 114410.68,
      "low": 114286.29,
      "close": 114316.91,
      "volume": 27.2507,
      "amount": 0
    },
    {
      "timestamp": "2025-08-04T03:55:00",
      "open": 114316.91,
      "high": 114334.77,
      "low": 114259.95,
      "close": 114313.19,
      "volume": 17.85581,
      "amount": 0
    },
    {
      "timestamp": "2025-08-04T04:00:00",
      "open": 114313.19,
      "high": 114313.19,
      "low": 114206.87,
      "close": 114207.21,
      "volume": 22.04442,
      "amount": 0
    },
    {
      "timestamp": "2025-08-04T04:05:00",
      "open": 114207.21,
      "high": 114260.0,
      "low": 114182.5,
      "close": 114239.16,
      "volume": 27.39766,
      "amount": 0
    },
    {
      "timestamp": "2025-08-04T04:10:00",
      "open": 114239.16,
      "high": 114242.81,
      "low": 114190.0,
      "close": 114242.81,
      "volume": 30.72225,
      "amount": 0
    },
    {
      "timestamp": "2025-08-04T04:15:00",
      "open": 114242.81,
      "high": 114246.3,
      "low": 114163.49,
      "close": 114180.01,
      "volume": 13.52939,
      "amount": 0
    },
    {
      "timestamp": "2025-08-04T04:20:00",
      "open": 114180.01,
      "high": 114208.3,
      "low": 114180.0,
      "close": 114208.29,
      "volume": 10.35018,
      "amount": 0
    },
    {
      "timestamp": "2025-08-04T04:25:00",
      "open": 114208.3,
      "high": 114226.05,
      "low": 114202.45,
      "close": 114202.46,
      "volume": 14.62979,
      "amount": 0
    },
    {
      "timestamp": "2025-08-04T04:30:00",
      "open": 114202.45,
      "high": 114260.24,
      "low": 114172.8,
      "close": 114260.24,
      "volume": 7.79683,
      "amount": 0
    },
    {
      "timestamp": "2025-08-04T04:35:00",
      "open": 114260.24,
      "high": 114288.25,
      "low": 114235.27,
      "close": 114288.25,
      "volume": 4.61217,
      "amount": 0
    },
    {
      "timestamp": "2025-08-04T04:40:00",
      "open": 114288.24,
      "high": 114410.69,
      "low": 114288.24,
      "close": 114403.74,
      "volume": 40.54159,
      "amount": 0
    },
    {
      "timestamp": "2025-08-04T04:45:00",
      "open": 114403.73,
      "high": 114442.11,
      "low": 114403.73,
      "close": 114442.11,
      "volume": 10.63003,
      "amount": 0
    },
    {
      "timestamp": "2025-08-04T04:50:00",
      "open": 114442.11,
      "high": 114442.11,
      "low": 114375.36,
      "close": 114375.36,
      "volume": 10.22888,
      "amount": 0
    },
    {
      "timestamp": "2025-08-04T04:55:00",
      "open": 114375.37,
      "high": 114467.0,
      "low": 114375.36,
      "close": 114423.77,
      "volume": 8.3364,
      "amount": 0
    },
    {
      "timestamp": "2025-08-04T05:00:00",
      "open": 114423.77,
      "high": 114423.77,
      "low": 114407.34,
      "close": 114407.34,
      "volume": 11.48587,
      "amount": 0
    },
    {
      "timestamp": "2025-08-04T05:05:00",
      "open": 114407.35,
      "high": 114436.52,
      "low": 114383.67,
      "close": 114436.51,
      "volume": 14.46805,
      "amount": 0
    },
    {
      "timestamp": "2025-08-04T05:10:00",
      "open": 114436.51,
      "high": 114519.48,
      "low": 114436.51,
      "close": 114519.47,
      "volume": 18.32643,
      "amount": 0
    },
    {
      "timestamp": "2025-08-04T05:15:00",
      "open": 114519.48,
      "high": 114521.68,
      "low": 114442.52,
      "close": 114455.99,
      "volume": 21.24864,
      "amount": 0
    },
    {
      "timestamp": "2025-08-04T05:20:00",
      "open": 114456.0,
      "high": 114520.2,
      "low": 114456.0,
      "close": 114520.19,
      "volume": 10.03355,
      "amount": 0
    },
    {
      "timestamp": "2025-08-04T05:25:00",
      "open": 114520.19,
      "high": 114520.2,
      "low": 114467.9,
      "close": 114482.45,
      "volume": 32.52701,
      "amount": 0
    },
    {
      "timestamp": "2025-08-04T05:30:00",
      "open": 114482.45,
      "high": 114506.5,
      "low": 114425.36,
      "close": 114459.99,
      "volume": 34.85391,
      "amount": 0
    },
    {
      "timestamp": "2025-08-04T05:35:00",
      "open": 114459.99,
      "high": 114460.0,
      "low": 114387.42,
      "close": 114419.52,
      "volume": 22.28425,
      "amount": 0
    },
    {
      "timestamp": "2025-08-04T05:40:00",
      "open": 114419.51,
      "high": 114448.33,
      "low": 114363.46,
      "close": 114363.47,
      "volume": 23.48871,
      "amount": 0
    },
    {
      "timestamp": "2025-08-04T05:45:00",
      "open": 114363.46,
      "high": 114396.04,
      "low": 114363.46,
      "close": 114370.65,
      "volume": 9.87248,
      "amount": 0
    },
    {
      "timestamp": "2025-08-04T05:50:00",
      "open": 114370.66,
      "high": 114462.5,
      "low": 114370.18,
      "close": 114462.49,
      "volume": 10.33327,
      "amount": 0
    },
    {
      "timestamp": "2025-08-04T05:55:00",
      "open": 114462.5,
      "high": 114485.54,
      "low": 114435.46,
      "close": 114435.47,
      "volume": 14.52641,
      "amount": 0
    },
    {
      "timestamp": "2025-08-04T06:00:00",
      "open": 114435.46,
      "high": 114612.24,
      "low": 114312.5,
      "close": 114364.95,
      "volume": 50.52707,
      "amount": 0
    },
    {
      "timestamp": "2025-08-04T06:05:00",
      "open": 114364.95,
      "high": 114364.95,
      "low": 114212.53,
      "close": 114226.19,
      "volume": 38.66139,
      "amount": 0
    },
    {
      "timestamp": "2025-08-04T06:10:00",
      "open": 114226.19,
      "high": 114300.0,
      "low": 114226.19,
      "close": 114228.23,
      "volume": 14.23298,
      "amount": 0
    },
    {
      "timestamp": "2025-08-04T06:15:00",
      "open": 114228.23,
      "high": 114245.69,
      "low": 114114.29,
      "close": 114184.0,
      "volume": 31.90813,
      "amount": 0
    },
    {
      "timestamp": "2025-08-04T06:20:00",
      "open": 114184.01,
      "high": 114191.99,
      "low": 114086.14,
      "close": 114095.93,
      "volume": 18.56614,
      "amount": 0
    },
    {
      "timestamp": "2025-08-04T06:25:00",
      "open": 114095.92,
      "high": 114120.11,
      "low": 114066.56,
      "close": 114113.99,
      "volume": 11.64822,
      "amount": 0
    },
    {
      "timestamp": "2025-08-04T06:30:00",
      "open": 114113.99,
      "high": 114239.56,
      "low": 114113.99,
      "close": 114239.56,
      "volume": 15.50322,
      "amount": 0
    },
    {
      "timestamp": "2025-08-04T06:35:00",
      "open": 114239.56,
      "high": 114263.19,
      "low": 114201.17,
      "close": 114217.45,
      "volume": 7.00873,
      "amount": 0
    },
    {
      "timestamp": "2025-08-04T06:40:00",
      "open": 114217.44,
      "high": 114263.48,
      "low": 114193.04,
      "close": 114263.47,
      "volume": 11.15356,
      "amount": 0
    },
    {
      "timestamp": "2025-08-04T06:45:00",
      "open": 114263.48,
      "high": 114337.01,
      "low": 114245.65,
      "close": 114337.01,
      "volume": 10.33899,
      "amount": 0
    },
    {
      "timestamp": "2025-08-04T06:50:00",
      "open": 114337.0,
      "high": 114369.55,
      "low": 114300.77,
      "close": 114369.55,
      "volume": 11.06049,
      "amount": 0
    },
    {
      "timestamp": "2025-08-04T06:55:00",
      "open": 114369.54,
      "high": 114369.54,
      "low": 114300.83,
      "close": 114324.83,
      "volume": 17.20435,
      "amount": 0
    },
    {
      "timestamp": "2025-08-04T07:00:00",
      "open": 114324.84,
      "high": 114380.0,
      "low": 114268.38,
      "close": 114376.64,
      "volume": 33.85083,
      "amount": 0
    },
    {
      "timestamp": "2025-08-04T07:05:00",
      "open": 114376.65,
      "high": 114390.97,
      "low": 114306.52,
      "close": 114389.99,
      "volume": 21.15709,
      "amount": 0
    },
    {
      "timestamp": "2025-08-04T07:10:00",
      "open": 114389.99,
      "high": 114400.0,
      "low": 114359.25,
      "close": 114393.46,
      "volume": 17.35674,
      "amount": 0
    },
    {
      "timestamp": "2025-08-04T07:15:00",
      "open": 114393.47,
      "high": 114500.0,
      "low": 114375.36,
      "close": 114497.36,
      "volume": 26.08279,
      "amount": 0
    },
    {
      "timestamp": "2025-08-04T07:20:00",
      "open": 114497.36,
      "high": 114497.37,
      "low": 114360.0,
      "close": 114387.84,
      "volume": 19.90634,
      "amount": 0
    },
    {
      "timestamp": "2025-08-04T07:25:00",
      "open": 114387.84,
      "high": 114387.84,
      "low": 114270.71,
      "close": 114270.72,
      "volume": 19.03655,
      "amount": 0
    },
    {
      "timestamp": "2025-08-04T07:30:00",
      "open": 114270.72,
      "high": 114298.6,
      "low": 114229.15,
      "close": 114244.0,
      "volume": 17.99023,
      "amount": 0
    },
    {
      "timestamp": "2025-08-04T07:35:00",
      "open": 114244.93,
      "high": 114251.43,
      "low": 114222.0,
      "close": 114225.02,
      "volume": 7.78682,
      "amount": 0
    },
    {
      "timestamp": "2025-08-04T07:40:00",
      "open": 114225.01,
      "high": 114240.99,
      "low": 114213.91,
      "close": 114238.0,
      "volume": 11.39665,
      "amount": 0
    },
    {
      "timestamp": "2025-08-04T07:45:00",
      "open": 114238.0,
      "high": 114238.0,
      "low": 114176.25,
      "close": 114180.31,
      "volume": 20.17824,
      "amount": 0
    },
    {
      "timestamp": "2025-08-04T07:50:00",
      "open": 114180.31,
      "high": 114191.87,
      "low": 114176.0,
      "close": 114176.0,
      "volume": 10.04168,
      "amount": 0
    },
    {
      "timestamp": "2025-08-04T07:55:00",
      "open": 114176.0,
      "high": 114218.71,
      "low": 114176.0,
      "close": 114208.8,
      "volume": 13.33327,
      "amount": 0
    },
    {
      "timestamp": "2025-08-04T08:00:00",
      "open": 114208.81,
      "high": 114331.7,
      "low": 114208.8,
      "close": 114228.15,
      "volume": 55.79622,
      "amount": 0
    },
    {
      "timestamp": "2025-08-04T08:05:00",
      "open": 114228.15,
      "high": 114228.15,
      "low": 114122.64,
      "close": 114136.0,
      "volume": 76.21831,
      "amount": 0
    },
    {
      "timestamp": "2025-08-04T08:10:00",
      "open": 114135.99,
      "high": 114183.93,
      "low": 114107.6,
      "close": 114158.99,
      "volume": 26.91726,
      "amount": 0
    },
    {
      "timestamp": "2025-08-04T08:15:00",
      "open": 114159.0,
      "high": 114160.0,
      "low": 114112.09,
      "close": 114160.0,
      "volume": 37.65251,
      "amount": 0
    },
    {
      "timestamp": "2025-08-04T08:20:00",
      "open": 114159.99,
      "high": 114342.63,
      "low": 114131.95,
      "close": 114302.81,
      "volume": 36.96573,
      "amount": 0
    },
    {
      "timestamp": "2025-08-04T08:25:00",
      "open": 114302.8,
      "high": 114400.0,
      "low": 114250.25,
      "close": 114350.47,
      "volume": 46.18823,
      "amount": 0
    },
    {
      "timestamp": "2025-08-04T08:30:00",
      "open": 114350.47,
      "high": 114404.23,
      "low": 114292.52,
      "close": 114329.57,
      "volume": 27.5398,
      "amount": 0
    },
    {
      "timestamp": "2025-08-04T08:35:00",
      "open": 114329.58,
      "high": 114440.0,
      "low": 114329.58,
      "close": 114430.11,
      "volume": 18.80649,
      "amount": 0
    },
    {
      "timestamp": "2025-08-04T08:40:00",
      "open": 114430.11,
      "high": 114590.91,
      "low": 114430.11,
      "close": 114590.91,
      "volume": 24.74966,
      "amount": 0
    }
  ],
  "analysis": {
    "continuity": {
      "last_prediction": {
        "open": 115455.015625,
        "high": 115571.484375,
        "low": 115575.203125,
        "close": 115632.1328125
      },
      "first_actual": {
        "open": 113818.86,
        "high": 113818.87,
        "low": 113720.0,
        "close": 113778.65
      },
      "gaps": {
        "open_gap": 1636.1556249999994,
        "high_gap": 1752.6143750000047,
        "low_gap": 1855.203125,
        "close_gap": 1853.4828125000058
      },
      "gap_percentages": {
        "open_gap_pct": 1.4375083575779968,
        "high_gap_pct": 1.5398276006430258,
        "low_gap_pct": 1.6313780557509674,
        "close_gap_pct": 1.6290251400416562
      }
    }
  }
}


================================================================================
FILE: Kronos-master\webui\prediction_results\prediction_20250826_164422.json
SIZE: 53885
SHA256: C9EF045E6AFC79B85D4249FC9D31CD4E5BE4B4FF8B5DA9DAF27AA3E9C03E056C
================================================================================
{
  "timestamp": "2025-08-26T16:44:22.447117",
  "file_path": "/Users/charles/Kronos/data/BCH_USDT_USDT-5m-futures.feather",
  "prediction_type": "Kronos模型预测 (选择的窗口内：前400个数据点预测，后120个数据点对比，时间跨度: 1 days 19:15:00)",
  "prediction_params": {
    "lookback": 400,
    "pred_len": 120,
    "temperature": 0.7,
    "top_p": 0.9,
    "sample_count": 1,
    "start_date": "2024-09-28T20:16"
  },
  "input_data_summary": {
    "rows": 400,
    "columns": [
      "open",
      "high",
      "low",
      "close",
      "volume"
    ],
    "price_range": {
      "open": {
        "min": 342.2,
        "max": 357.7
      },
      "high": {
        "min": 343.9,
        "max": 358.2
      },
      "low": {
        "min": 341.1,
        "max": 357.3
      },
      "close": {
        "min": 342.2,
        "max": 357.7
      }
    },
    "last_values": {
      "open": 347.2,
      "high": 347.4,
      "low": 346.9,
      "close": 347.1
    }
  },
  "prediction_results": [
    {
      "timestamp": "2024-09-30T05:40:00",
      "open": 349.88104248046875,
      "high": 350.3778076171875,
      "low": 350.4383850097656,
      "close": 351.1005859375,
      "volume": 120.72401428222656,
      "amount": 42832.15625
    },
    {
      "timestamp": "2024-09-30T05:45:00",
      "open": 349.0283508300781,
      "high": 350.1497497558594,
      "low": 349.5098571777344,
      "close": 350.8943176269531,
      "volume": 149.44244384765625,
      "amount": 50542.7578125
    },
    {
      "timestamp": "2024-09-30T05:50:00",
      "open": 351.1438293457031,
      "high": 350.4390869140625,
      "low": 350.412109375,
      "close": 349.8726806640625,
      "volume": 174.37803649902344,
      "amount": 61612.171875
    },
    {
      "timestamp": "2024-09-30T05:55:00",
      "open": 348.91375732421875,
      "high": 350.38916015625,
      "low": 350.36883544921875,
      "close": 351.8592529296875,
      "volume": 126.71339416503906,
      "amount": 44712.26953125
    },
    {
      "timestamp": "2024-09-30T06:00:00",
      "open": 347.26153564453125,
      "high": 348.27325439453125,
      "low": 348.4448547363281,
      "close": 349.23516845703125,
      "volume": 234.9990234375,
      "amount": 79112.9921875
    },
    {
      "timestamp": "2024-09-30T06:05:00",
      "open": 352.28387451171875,
      "high": 351.16552734375,
      "low": 350.4853515625,
      "close": 349.8226318359375,
      "volume": 148.034912109375,
      "amount": 51631.1328125
    },
    {
      "timestamp": "2024-09-30T06:10:00",
      "open": 352.1443786621094,
      "high": 351.1634216308594,
      "low": 350.2574462890625,
      "close": 349.66986083984375,
      "volume": 155.4030303955078,
      "amount": 53623.1640625
    },
    {
      "timestamp": "2024-09-30T06:15:00",
      "open": 352.1980895996094,
      "high": 350.94818115234375,
      "low": 351.3537292480469,
      "close": 350.8272399902344,
      "volume": 91.30323791503906,
      "amount": 32208.8203125
    },
    {
      "timestamp": "2024-09-30T06:20:00",
      "open": 350.87933349609375,
      "high": 350.6799621582031,
      "low": 350.5690002441406,
      "close": 351.1093444824219,
      "volume": 164.15231323242188,
      "amount": 57945.5234375
    },
    {
      "timestamp": "2024-09-30T06:25:00",
      "open": 350.1260681152344,
      "high": 350.7549743652344,
      "low": 351.07879638671875,
      "close": 352.326904296875,
      "volume": 87.06541442871094,
      "amount": 30940.94140625
    },
    {
      "timestamp": "2024-09-30T06:30:00",
      "open": 350.0593566894531,
      "high": 351.39898681640625,
      "low": 350.52764892578125,
      "close": 349.6072998046875,
      "volume": 126.08800506591797,
      "amount": 44595.83203125
    },
    {
      "timestamp": "2024-09-30T06:35:00",
      "open": 350.0736083984375,
      "high": 350.8800354003906,
      "low": 351.090576171875,
      "close": 352.4623107910156,
      "volume": 79.97918701171875,
      "amount": 28250.552734375
    },
    {
      "timestamp": "2024-09-30T06:40:00",
      "open": 351.2719421386719,
      "high": 350.8529357910156,
      "low": 351.19085693359375,
      "close": 351.2560729980469,
      "volume": 82.8580322265625,
      "amount": 29344.126953125
    },
    {
      "timestamp": "2024-09-30T06:45:00",
      "open": 350.99237060546875,
      "high": 350.88232421875,
      "low": 352.0491027832031,
      "close": 351.0804748535156,
      "volume": 14.321823120117188,
      "amount": 7737.75
    },
    {
      "timestamp": "2024-09-30T06:50:00",
      "open": 350.3780212402344,
      "high": 350.5768737792969,
      "low": 351.3277282714844,
      "close": 351.77294921875,
      "volume": 65.224853515625,
      "amount": 25190.1953125
    },
    {
      "timestamp": "2024-09-30T06:55:00",
      "open": 351.41754150390625,
      "high": 349.8300476074219,
      "low": 351.2454833984375,
      "close": 350.72186279296875,
      "volume": 73.63922119140625,
      "amount": 27748.67578125
    },
    {
      "timestamp": "2024-09-30T07:00:00",
      "open": 349.8486328125,
      "high": 349.8327941894531,
      "low": 351.8124694824219,
      "close": 351.39013671875,
      "volume": 23.503501892089844,
      "amount": 10632.49609375
    },
    {
      "timestamp": "2024-09-30T07:05:00",
      "open": 352.4984130859375,
      "high": 351.4498291015625,
      "low": 350.5066223144531,
      "close": 350.2591247558594,
      "volume": 118.2868881225586,
      "amount": 42732.2734375
    },
    {
      "timestamp": "2024-09-30T07:10:00",
      "open": 350.7892761230469,
      "high": 350.6354064941406,
      "low": 350.140625,
      "close": 350.96588134765625,
      "volume": 142.22537231445312,
      "amount": 49940.171875
    },
    {
      "timestamp": "2024-09-30T07:15:00",
      "open": 350.5674133300781,
      "high": 350.1827087402344,
      "low": 351.22991943359375,
      "close": 351.40032958984375,
      "volume": 133.70883178710938,
      "amount": 46766.28125
    },
    {
      "timestamp": "2024-09-30T07:20:00",
      "open": 352.06378173828125,
      "high": 351.7637939453125,
      "low": 351.1514587402344,
      "close": 351.3128662109375,
      "volume": 131.3613739013672,
      "amount": 46357.6171875
    },
    {
      "timestamp": "2024-09-30T07:25:00",
      "open": 351.84869384765625,
      "high": 351.1951599121094,
      "low": 350.9742736816406,
      "close": 350.501220703125,
      "volume": 115.2957534790039,
      "amount": 42172.3359375
    },
    {
      "timestamp": "2024-09-30T07:30:00",
      "open": 352.72027587890625,
      "high": 352.25067138671875,
      "low": 351.218994140625,
      "close": 350.3277587890625,
      "volume": 39.30299377441406,
      "amount": 14425.94921875
    },
    {
      "timestamp": "2024-09-30T07:35:00",
      "open": 350.027587890625,
      "high": 352.049072265625,
      "low": 351.2931823730469,
      "close": 351.3650207519531,
      "volume": 113.99808502197266,
      "amount": 39889.82421875
    },
    {
      "timestamp": "2024-09-30T07:40:00",
      "open": 351.3070373535156,
      "high": 350.99102783203125,
      "low": 351.692138671875,
      "close": 351.7043762207031,
      "volume": 40.5587158203125,
      "amount": 15237.01171875
    },
    {
      "timestamp": "2024-09-30T07:45:00",
      "open": 351.435302734375,
      "high": 351.4424743652344,
      "low": 351.4224853515625,
      "close": 351.9193115234375,
      "volume": 85.4884033203125,
      "amount": 30394.03125
    },
    {
      "timestamp": "2024-09-30T07:50:00",
      "open": 351.5832824707031,
      "high": 351.07269287109375,
      "low": 351.9242248535156,
      "close": 351.8478088378906,
      "volume": 39.15790557861328,
      "amount": 15504.35546875
    },
    {
      "timestamp": "2024-09-30T07:55:00",
      "open": 351.7443542480469,
      "high": 351.20526123046875,
      "low": 351.6796875,
      "close": 351.6311950683594,
      "volume": 73.98442077636719,
      "amount": 27065.244140625
    },
    {
      "timestamp": "2024-09-30T08:00:00",
      "open": 351.0729675292969,
      "high": 351.9164733886719,
      "low": 350.600830078125,
      "close": 351.44482421875,
      "volume": 4.299224853515625,
      "amount": 4342.90625
    },
    {
      "timestamp": "2024-09-30T08:05:00",
      "open": 350.51611328125,
      "high": 350.98431396484375,
      "low": 351.4903869628906,
      "close": 352.5477600097656,
      "volume": 69.08224487304688,
      "amount": 25054.578125
    },
    {
      "timestamp": "2024-09-30T08:10:00",
      "open": 349.9834289550781,
      "high": 349.6620178222656,
      "low": 351.46173095703125,
      "close": 351.3096923828125,
      "volume": 53.160987854003906,
      "amount": 19915.703125
    },
    {
      "timestamp": "2024-09-30T08:15:00",
      "open": 349.9952392578125,
      "high": 349.72845458984375,
      "low": 351.7281188964844,
      "close": 351.6046142578125,
      "volume": 66.50025177001953,
      "amount": 25040.314453125
    },
    {
      "timestamp": "2024-09-30T08:20:00",
      "open": 352.1114501953125,
      "high": 351.9026184082031,
      "low": 351.3959655761719,
      "close": 351.5130310058594,
      "volume": 114.93946838378906,
      "amount": 40839.0078125
    },
    {
      "timestamp": "2024-09-30T08:25:00",
      "open": 351.0882263183594,
      "high": 350.7109680175781,
      "low": 351.1129455566406,
      "close": 351.3221130371094,
      "volume": 96.21161651611328,
      "amount": 34346.828125
    },
    {
      "timestamp": "2024-09-30T08:30:00",
      "open": 351.3921203613281,
      "high": 351.08404541015625,
      "low": 351.0389709472656,
      "close": 351.2544860839844,
      "volume": 58.839752197265625,
      "amount": 21432.490234375
    },
    {
      "timestamp": "2024-09-30T08:35:00",
      "open": 351.1520690917969,
      "high": 350.7889404296875,
      "low": 351.2200622558594,
      "close": 351.4886474609375,
      "volume": 29.732505798339844,
      "amount": 11754.291015625
    },
    {
      "timestamp": "2024-09-30T08:40:00",
      "open": 351.23211669921875,
      "high": 351.2282409667969,
      "low": 350.8905334472656,
      "close": 351.8162841796875,
      "volume": 159.45639038085938,
      "amount": 56023.796875
    },
    {
      "timestamp": "2024-09-30T08:45:00",
      "open": 351.63336181640625,
      "high": 351.0758056640625,
      "low": 351.5848388671875,
      "close": 351.5592346191406,
      "volume": 69.37159729003906,
      "amount": 25731.779296875
    },
    {
      "timestamp": "2024-09-30T08:50:00",
      "open": 351.5319519042969,
      "high": 351.1490478515625,
      "low": 351.5323181152344,
      "close": 351.4994201660156,
      "volume": 74.45753479003906,
      "amount": 27215.740234375
    },
    {
      "timestamp": "2024-09-30T08:55:00",
      "open": 350.0575256347656,
      "high": 350.2710876464844,
      "low": 351.09869384765625,
      "close": 351.43634033203125,
      "volume": 50.82325744628906,
      "amount": 19312.056640625
    },
    {
      "timestamp": "2024-09-30T09:00:00",
      "open": 351.34210205078125,
      "high": 351.1015319824219,
      "low": 351.0439147949219,
      "close": 351.2701416015625,
      "volume": 59.48804473876953,
      "amount": 21855.330078125
    },
    {
      "timestamp": "2024-09-30T09:05:00",
      "open": 351.094482421875,
      "high": 350.6721496582031,
      "low": 351.5455017089844,
      "close": 351.65570068359375,
      "volume": 43.839012145996094,
      "amount": 16523.048828125
    },
    {
      "timestamp": "2024-09-30T09:10:00",
      "open": 350.1760559082031,
      "high": 350.6990966796875,
      "low": 351.0591125488281,
      "close": 351.6315002441406,
      "volume": 47.891517639160156,
      "amount": 19392.03125
    },
    {
      "timestamp": "2024-09-30T09:15:00",
      "open": 351.5585632324219,
      "high": 351.04638671875,
      "low": 351.5865478515625,
      "close": 351.57562255859375,
      "volume": 67.8700942993164,
      "amount": 24958.322265625
    },
    {
      "timestamp": "2024-09-30T09:20:00",
      "open": 351.6950988769531,
      "high": 350.7864074707031,
      "low": 350.40728759765625,
      "close": 349.75482177734375,
      "volume": 69.63029479980469,
      "amount": 26352.474609375
    },
    {
      "timestamp": "2024-09-30T09:25:00",
      "open": 351.064453125,
      "high": 350.8891906738281,
      "low": 351.55224609375,
      "close": 351.75665283203125,
      "volume": 46.50000762939453,
      "amount": 17659.068359375
    },
    {
      "timestamp": "2024-09-30T09:30:00",
      "open": 350.7519836425781,
      "high": 350.7958068847656,
      "low": 351.1712341308594,
      "close": 351.44659423828125,
      "volume": 111.4477310180664,
      "amount": 39068.5234375
    },
    {
      "timestamp": "2024-09-30T09:35:00",
      "open": 351.386474609375,
      "high": 349.9659423828125,
      "low": 351.32427978515625,
      "close": 350.9066162109375,
      "volume": 65.57836151123047,
      "amount": 26051.1484375
    },
    {
      "timestamp": "2024-09-30T09:40:00",
      "open": 351.4410705566406,
      "high": 351.39154052734375,
      "low": 351.5874328613281,
      "close": 351.8450012207031,
      "volume": 74.39366912841797,
      "amount": 26735.462890625
    },
    {
      "timestamp": "2024-09-30T09:45:00",
      "open": 351.6757507324219,
      "high": 351.0689697265625,
      "low": 351.64044189453125,
      "close": 351.57525634765625,
      "volume": 65.91658020019531,
      "amount": 24548.75390625
    },
    {
      "timestamp": "2024-09-30T09:50:00",
      "open": 350.8908996582031,
      "high": 350.47381591796875,
      "low": 350.8529357910156,
      "close": 351.12725830078125,
      "volume": 95.19743347167969,
      "amount": 34780.15234375
    },
    {
      "timestamp": "2024-09-30T09:55:00",
      "open": 350.8031921386719,
      "high": 350.6644592285156,
      "low": 351.30487060546875,
      "close": 351.0348205566406,
      "volume": 111.24480438232422,
      "amount": 39359.59375
    },
    {
      "timestamp": "2024-09-30T10:00:00",
      "open": 351.19244384765625,
      "high": 351.0009765625,
      "low": 350.9891052246094,
      "close": 351.19805908203125,
      "volume": 60.596038818359375,
      "amount": 22076.873046875
    },
    {
      "timestamp": "2024-09-30T10:05:00",
      "open": 351.1651611328125,
      "high": 350.9088439941406,
      "low": 350.9143981933594,
      "close": 351.17901611328125,
      "volume": 66.71295166015625,
      "amount": 24253.486328125
    },
    {
      "timestamp": "2024-09-30T10:10:00",
      "open": 351.4062194824219,
      "high": 351.0070495605469,
      "low": 351.5175476074219,
      "close": 351.3874816894531,
      "volume": 64.72201538085938,
      "amount": 24089.6875
    },
    {
      "timestamp": "2024-09-30T10:15:00",
      "open": 351.1305236816406,
      "high": 350.881103515625,
      "low": 351.3736877441406,
      "close": 351.58343505859375,
      "volume": 107.29609680175781,
      "amount": 38928.01953125
    },
    {
      "timestamp": "2024-09-30T10:20:00",
      "open": 351.5537414550781,
      "high": 351.2342224121094,
      "low": 351.5245361328125,
      "close": 349.9744873046875,
      "volume": 33.62382507324219,
      "amount": 15494.447265625
    },
    {
      "timestamp": "2024-09-30T10:25:00",
      "open": 350.3812561035156,
      "high": 352.11273193359375,
      "low": 350.8578796386719,
      "close": 350.5395202636719,
      "volume": 124.13053131103516,
      "amount": 43879.99609375
    },
    {
      "timestamp": "2024-09-30T10:30:00",
      "open": 351.1236267089844,
      "high": 350.8272399902344,
      "low": 351.69354248046875,
      "close": 351.2787170410156,
      "volume": 39.614723205566406,
      "amount": 15699.478515625
    },
    {
      "timestamp": "2024-09-30T10:35:00",
      "open": 350.0166931152344,
      "high": 350.9806213378906,
      "low": 351.0086975097656,
      "close": 352.9821472167969,
      "volume": 92.89840698242188,
      "amount": 32451.81640625
    },
    {
      "timestamp": "2024-09-30T10:40:00",
      "open": 351.43695068359375,
      "high": 352.3022766113281,
      "low": 350.6714782714844,
      "close": 350.1324462890625,
      "volume": 58.51782989501953,
      "amount": 22315.05859375
    },
    {
      "timestamp": "2024-09-30T10:45:00",
      "open": 352.87750244140625,
      "high": 351.8954162597656,
      "low": 351.9593200683594,
      "close": 351.62921142578125,
      "volume": 72.94619750976562,
      "amount": 26311.64453125
    },
    {
      "timestamp": "2024-09-30T10:50:00",
      "open": 350.64495849609375,
      "high": 350.917236328125,
      "low": 351.62799072265625,
      "close": 352.0368347167969,
      "volume": 60.64860534667969,
      "amount": 22793.12109375
    },
    {
      "timestamp": "2024-09-30T10:55:00",
      "open": 350.9412536621094,
      "high": 351.01605224609375,
      "low": 351.02593994140625,
      "close": 351.5843811035156,
      "volume": 96.61129760742188,
      "amount": 34819.25390625
    },
    {
      "timestamp": "2024-09-30T11:00:00",
      "open": 351.41168212890625,
      "high": 351.1170959472656,
      "low": 351.4937438964844,
      "close": 351.0711669921875,
      "volume": 68.967041015625,
      "amount": 25513.86328125
    },
    {
      "timestamp": "2024-09-30T11:05:00",
      "open": 351.1966247558594,
      "high": 351.0068054199219,
      "low": 350.55572509765625,
      "close": 351.28887939453125,
      "volume": 133.24600219726562,
      "amount": 47428.17578125
    },
    {
      "timestamp": "2024-09-30T11:10:00",
      "open": 352.34466552734375,
      "high": 351.2429504394531,
      "low": 352.0500793457031,
      "close": 351.4336853027344,
      "volume": 38.55224609375,
      "amount": 15810.955078125
    },
    {
      "timestamp": "2024-09-30T11:15:00",
      "open": 350.5980224609375,
      "high": 349.75115966796875,
      "low": 351.3186950683594,
      "close": 350.89971923828125,
      "volume": 117.10125732421875,
      "amount": 41711.4609375
    },
    {
      "timestamp": "2024-09-30T11:20:00",
      "open": 351.4021301269531,
      "high": 351.2501525878906,
      "low": 351.8296813964844,
      "close": 352.1452331542969,
      "volume": 44.14613342285156,
      "amount": 15515.888671875
    },
    {
      "timestamp": "2024-09-30T11:25:00",
      "open": 351.31634521484375,
      "high": 350.8910217285156,
      "low": 351.70855712890625,
      "close": 351.7568359375,
      "volume": 44.80420684814453,
      "amount": 17420.853515625
    },
    {
      "timestamp": "2024-09-30T11:30:00",
      "open": 350.59912109375,
      "high": 350.7760009765625,
      "low": 351.69683837890625,
      "close": 351.99078369140625,
      "volume": 56.416221618652344,
      "amount": 21462.587890625
    },
    {
      "timestamp": "2024-09-30T11:35:00",
      "open": 351.6920471191406,
      "high": 351.1635437011719,
      "low": 351.68499755859375,
      "close": 351.6219177246094,
      "volume": 68.43814086914062,
      "amount": 25300.974609375
    },
    {
      "timestamp": "2024-09-30T11:40:00",
      "open": 350.3885803222656,
      "high": 350.8700866699219,
      "low": 351.30987548828125,
      "close": 351.7797546386719,
      "volume": 46.667808532714844,
      "amount": 18551.640625
    },
    {
      "timestamp": "2024-09-30T11:45:00",
      "open": 351.5184020996094,
      "high": 351.0882873535156,
      "low": 351.2103576660156,
      "close": 351.4114074707031,
      "volume": 58.73841857910156,
      "amount": 22113.939453125
    },
    {
      "timestamp": "2024-09-30T11:50:00",
      "open": 349.9241943359375,
      "high": 351.263916015625,
      "low": 351.5752868652344,
      "close": 351.5929870605469,
      "volume": 17.386146545410156,
      "amount": 7536.33203125
    },
    {
      "timestamp": "2024-09-30T11:55:00",
      "open": 350.6040954589844,
      "high": 350.7165832519531,
      "low": 351.5656433105469,
      "close": 351.9580078125,
      "volume": 60.56389617919922,
      "amount": 23447.150390625
    },
    {
      "timestamp": "2024-09-30T12:00:00",
      "open": 350.42950439453125,
      "high": 350.8681945800781,
      "low": 351.3282470703125,
      "close": 351.7633972167969,
      "volume": 46.88813781738281,
      "amount": 18977.4609375
    },
    {
      "timestamp": "2024-09-30T12:05:00",
      "open": 351.7368469238281,
      "high": 351.1841125488281,
      "low": 351.7070007324219,
      "close": 351.6459655761719,
      "volume": 66.542236328125,
      "amount": 24360.26953125
    },
    {
      "timestamp": "2024-09-30T12:10:00",
      "open": 351.7086181640625,
      "high": 351.2688293457031,
      "low": 351.7628173828125,
      "close": 351.615234375,
      "volume": 64.2525634765625,
      "amount": 23459.828125
    },
    {
      "timestamp": "2024-09-30T12:15:00",
      "open": 351.6170959472656,
      "high": 351.17657470703125,
      "low": 351.6613464355469,
      "close": 351.6265563964844,
      "volume": 67.65657043457031,
      "amount": 24942.08984375
    },
    {
      "timestamp": "2024-09-30T12:20:00",
      "open": 350.71038818359375,
      "high": 350.845947265625,
      "low": 351.8382873535156,
      "close": 352.08251953125,
      "volume": 53.87654113769531,
      "amount": 20950.873046875
    },
    {
      "timestamp": "2024-09-30T12:25:00",
      "open": 351.3974304199219,
      "high": 351.01202392578125,
      "low": 351.50616455078125,
      "close": 351.6675109863281,
      "volume": 32.75536346435547,
      "amount": 12698.146484375
    },
    {
      "timestamp": "2024-09-30T12:30:00",
      "open": 351.6634521484375,
      "high": 351.248779296875,
      "low": 351.7834167480469,
      "close": 351.6299743652344,
      "volume": 61.220855712890625,
      "amount": 22829.27734375
    },
    {
      "timestamp": "2024-09-30T12:35:00",
      "open": 351.5965270996094,
      "high": 351.0548400878906,
      "low": 351.96856689453125,
      "close": 351.90838623046875,
      "volume": 38.702056884765625,
      "amount": 15215.4609375
    },
    {
      "timestamp": "2024-09-30T12:40:00",
      "open": 351.34820556640625,
      "high": 351.1514892578125,
      "low": 351.6159973144531,
      "close": 351.7482604980469,
      "volume": 99.55027770996094,
      "amount": 36194.453125
    },
    {
      "timestamp": "2024-09-30T12:45:00",
      "open": 351.2839050292969,
      "high": 350.986083984375,
      "low": 351.54638671875,
      "close": 351.7404479980469,
      "volume": 103.78610229492188,
      "amount": 37542.96484375
    },
    {
      "timestamp": "2024-09-30T12:50:00",
      "open": 350.92510986328125,
      "high": 350.894287109375,
      "low": 351.9607238769531,
      "close": 352.1383056640625,
      "volume": 57.412384033203125,
      "amount": 22234.388671875
    },
    {
      "timestamp": "2024-09-30T12:55:00",
      "open": 351.8943176269531,
      "high": 351.5577392578125,
      "low": 351.9157409667969,
      "close": 352.10479736328125,
      "volume": 73.45797729492188,
      "amount": 26838.125
    },
    {
      "timestamp": "2024-09-30T13:00:00",
      "open": 350.6767578125,
      "high": 350.93701171875,
      "low": 351.5765686035156,
      "close": 351.89312744140625,
      "volume": 47.25408935546875,
      "amount": 19124.162109375
    },
    {
      "timestamp": "2024-09-30T13:05:00",
      "open": 350.9090270996094,
      "high": 350.9453430175781,
      "low": 351.85711669921875,
      "close": 352.1695556640625,
      "volume": 60.47571563720703,
      "amount": 23223.994140625
    },
    {
      "timestamp": "2024-09-30T13:10:00",
      "open": 351.9595031738281,
      "high": 351.74169921875,
      "low": 351.9621276855469,
      "close": 352.127197265625,
      "volume": 70.00473022460938,
      "amount": 24995.60546875
    },
    {
      "timestamp": "2024-09-30T13:15:00",
      "open": 350.7513427734375,
      "high": 350.8215637207031,
      "low": 351.7594909667969,
      "close": 352.1162414550781,
      "volume": 60.79901123046875,
      "amount": 22951.099609375
    },
    {
      "timestamp": "2024-09-30T13:20:00",
      "open": 350.7950744628906,
      "high": 350.89263916015625,
      "low": 351.9223937988281,
      "close": 352.1312561035156,
      "volume": 58.735618591308594,
      "amount": 22157.82421875
    },
    {
      "timestamp": "2024-09-30T13:25:00",
      "open": 350.8824157714844,
      "high": 350.82696533203125,
      "low": 351.92425537109375,
      "close": 352.2076416015625,
      "volume": 58.333595275878906,
      "amount": 22193.830078125
    },
    {
      "timestamp": "2024-09-30T13:30:00",
      "open": 351.3796691894531,
      "high": 351.08184814453125,
      "low": 351.7707824707031,
      "close": 351.89398193359375,
      "volume": 100.4906234741211,
      "amount": 36387.9765625
    },
    {
      "timestamp": "2024-09-30T13:35:00",
      "open": 350.85736083984375,
      "high": 350.81005859375,
      "low": 351.88775634765625,
      "close": 352.15643310546875,
      "volume": 65.07643127441406,
      "amount": 24207.234375
    },
    {
      "timestamp": "2024-09-30T13:40:00",
      "open": 350.8752746582031,
      "high": 350.93243408203125,
      "low": 351.9943542480469,
      "close": 352.17022705078125,
      "volume": 60.50807189941406,
      "amount": 22562.587890625
    },
    {
      "timestamp": "2024-09-30T13:45:00",
      "open": 351.22039794921875,
      "high": 350.976318359375,
      "low": 351.61712646484375,
      "close": 351.8421936035156,
      "volume": 103.56774139404297,
      "amount": 37199.8359375
    },
    {
      "timestamp": "2024-09-30T13:50:00",
      "open": 351.394287109375,
      "high": 351.43365478515625,
      "low": 351.80987548828125,
      "close": 352.27532958984375,
      "volume": 111.3847885131836,
      "amount": 39535.578125
    },
    {
      "timestamp": "2024-09-30T13:55:00",
      "open": 351.6943054199219,
      "high": 351.560302734375,
      "low": 351.90667724609375,
      "close": 352.3683166503906,
      "volume": 111.13639068603516,
      "amount": 39643.3984375
    },
    {
      "timestamp": "2024-09-30T14:00:00",
      "open": 352.00567626953125,
      "high": 351.5101623535156,
      "low": 350.9945373535156,
      "close": 351.64678955078125,
      "volume": 133.65628051757812,
      "amount": 47617.890625
    },
    {
      "timestamp": "2024-09-30T14:05:00",
      "open": 351.30816650390625,
      "high": 351.4426574707031,
      "low": 351.62884521484375,
      "close": 352.23883056640625,
      "volume": 116.27099609375,
      "amount": 41004.73046875
    },
    {
      "timestamp": "2024-09-30T14:10:00",
      "open": 350.7523498535156,
      "high": 350.4435729980469,
      "low": 351.7309875488281,
      "close": 351.2743225097656,
      "volume": 62.069664001464844,
      "amount": 21204.576171875
    },
    {
      "timestamp": "2024-09-30T14:15:00",
      "open": 351.21685791015625,
      "high": 351.07464599609375,
      "low": 351.2209777832031,
      "close": 351.6126708984375,
      "volume": 96.83070373535156,
      "amount": 34486.72265625
    },
    {
      "timestamp": "2024-09-30T14:20:00",
      "open": 351.55706787109375,
      "high": 351.0526123046875,
      "low": 352.01300048828125,
      "close": 351.8994445800781,
      "volume": 44.03015899658203,
      "amount": 16745.779296875
    },
    {
      "timestamp": "2024-09-30T14:25:00",
      "open": 351.8243103027344,
      "high": 351.13763427734375,
      "low": 351.79376220703125,
      "close": 351.28564453125,
      "volume": 68.61161804199219,
      "amount": 26061.00390625
    },
    {
      "timestamp": "2024-09-30T14:30:00",
      "open": 351.7214660644531,
      "high": 351.2511901855469,
      "low": 351.32574462890625,
      "close": 351.423095703125,
      "volume": 59.14781951904297,
      "amount": 22064.908203125
    },
    {
      "timestamp": "2024-09-30T14:35:00",
      "open": 351.0517883300781,
      "high": 350.9366760253906,
      "low": 351.0711364746094,
      "close": 351.40472412109375,
      "volume": 97.84043884277344,
      "amount": 35116.46875
    },
    {
      "timestamp": "2024-09-30T14:40:00",
      "open": 350.81158447265625,
      "high": 350.427001953125,
      "low": 350.7970886230469,
      "close": 351.03582763671875,
      "volume": 94.71969604492188,
      "amount": 34455.48046875
    },
    {
      "timestamp": "2024-09-30T14:45:00",
      "open": 351.50341796875,
      "high": 351.06982421875,
      "low": 351.5429382324219,
      "close": 351.49676513671875,
      "volume": 74.17505645751953,
      "amount": 26810.955078125
    },
    {
      "timestamp": "2024-09-30T14:50:00",
      "open": 351.5199279785156,
      "high": 350.847900390625,
      "low": 351.4925537109375,
      "close": 350.78436279296875,
      "volume": 62.22728729248047,
      "amount": 23487.896484375
    },
    {
      "timestamp": "2024-09-30T14:55:00",
      "open": 351.1538391113281,
      "high": 350.9319152832031,
      "low": 351.511962890625,
      "close": 351.6835021972656,
      "volume": 104.57814025878906,
      "amount": 37902.01953125
    },
    {
      "timestamp": "2024-09-30T15:00:00",
      "open": 351.3454284667969,
      "high": 350.98504638671875,
      "low": 351.4728698730469,
      "close": 351.49798583984375,
      "volume": 41.2222900390625,
      "amount": 15861.41796875
    },
    {
      "timestamp": "2024-09-30T15:05:00",
      "open": 351.11968994140625,
      "high": 350.9578552246094,
      "low": 351.1206970214844,
      "close": 351.4378662109375,
      "volume": 96.89668273925781,
      "amount": 35019.265625
    },
    {
      "timestamp": "2024-09-30T15:10:00",
      "open": 352.01983642578125,
      "high": 351.53924560546875,
      "low": 350.82122802734375,
      "close": 350.7998046875,
      "volume": 93.25271606445312,
      "amount": 34193.70703125
    },
    {
      "timestamp": "2024-09-30T15:15:00",
      "open": 351.4254150390625,
      "high": 351.1678771972656,
      "low": 351.1044921875,
      "close": 351.37744140625,
      "volume": 63.709163665771484,
      "amount": 23454.294921875
    },
    {
      "timestamp": "2024-09-30T15:20:00",
      "open": 350.994384765625,
      "high": 350.9373779296875,
      "low": 351.3152770996094,
      "close": 351.5340270996094,
      "volume": 105.02102661132812,
      "amount": 37914.5078125
    },
    {
      "timestamp": "2024-09-30T15:25:00",
      "open": 351.6354064941406,
      "high": 351.1443176269531,
      "low": 351.2447204589844,
      "close": 351.39404296875,
      "volume": 61.27623748779297,
      "amount": 23146.748046875
    },
    {
      "timestamp": "2024-09-30T15:30:00",
      "open": 350.5065612792969,
      "high": 350.8359069824219,
      "low": 351.302978515625,
      "close": 351.6524658203125,
      "volume": 52.01031494140625,
      "amount": 21370.546875
    },
    {
      "timestamp": "2024-09-30T15:35:00",
      "open": 351.0798034667969,
      "high": 350.3010559082031,
      "low": 351.6654357910156,
      "close": 351.3313293457031,
      "volume": 104.96308898925781,
      "amount": 38203.37109375
    }
  ],
  "actual_data": [
    {
      "timestamp": "2024-09-30T05:40:00",
      "open": 347.1,
      "high": 347.1,
      "low": 346.5,
      "close": 346.5,
      "volume": 24.757,
      "amount": 0
    },
    {
      "timestamp": "2024-09-30T05:45:00",
      "open": 346.5,
      "high": 346.8,
      "low": 346.1,
      "close": 346.8,
      "volume": 39.231,
      "amount": 0
    },
    {
      "timestamp": "2024-09-30T05:50:00",
      "open": 346.9,
      "high": 347.1,
      "low": 346.4,
      "close": 346.6,
      "volume": 84.317,
      "amount": 0
    },
    {
      "timestamp": "2024-09-30T05:55:00",
      "open": 346.6,
      "high": 347.5,
      "low": 346.6,
      "close": 347.4,
      "volume": 40.085,
      "amount": 0
    },
    {
      "timestamp": "2024-09-30T06:00:00",
      "open": 347.5,
      "high": 348.1,
      "low": 347.3,
      "close": 348.1,
      "volume": 49.382,
      "amount": 0
    },
    {
      "timestamp": "2024-09-30T06:05:00",
      "open": 348.1,
      "high": 348.8,
      "low": 348.0,
      "close": 348.4,
      "volume": 249.554,
      "amount": 0
    },
    {
      "timestamp": "2024-09-30T06:10:00",
      "open": 348.5,
      "high": 348.6,
      "low": 348.1,
      "close": 348.5,
      "volume": 100.513,
      "amount": 0
    },
    {
      "timestamp": "2024-09-30T06:15:00",
      "open": 348.5,
      "high": 348.5,
      "low": 347.7,
      "close": 347.7,
      "volume": 172.294,
      "amount": 0
    },
    {
      "timestamp": "2024-09-30T06:20:00",
      "open": 347.7,
      "high": 347.9,
      "low": 347.4,
      "close": 347.7,
      "volume": 44.573,
      "amount": 0
    },
    {
      "timestamp": "2024-09-30T06:25:00",
      "open": 347.6,
      "high": 347.6,
      "low": 346.5,
      "close": 346.8,
      "volume": 94.592,
      "amount": 0
    },
    {
      "timestamp": "2024-09-30T06:30:00",
      "open": 346.8,
      "high": 347.3,
      "low": 346.5,
      "close": 347.3,
      "volume": 42.307,
      "amount": 0
    },
    {
      "timestamp": "2024-09-30T06:35:00",
      "open": 347.2,
      "high": 347.2,
      "low": 346.6,
      "close": 346.6,
      "volume": 43.364,
      "amount": 0
    },
    {
      "timestamp": "2024-09-30T06:40:00",
      "open": 346.5,
      "high": 347.5,
      "low": 346.3,
      "close": 347.3,
      "volume": 283.994,
      "amount": 0
    },
    {
      "timestamp": "2024-09-30T06:45:00",
      "open": 347.2,
      "high": 347.7,
      "low": 346.5,
      "close": 346.8,
      "volume": 92.217,
      "amount": 0
    },
    {
      "timestamp": "2024-09-30T06:50:00",
      "open": 346.7,
      "high": 346.9,
      "low": 346.3,
      "close": 346.3,
      "volume": 71.946,
      "amount": 0
    },
    {
      "timestamp": "2024-09-30T06:55:00",
      "open": 346.3,
      "high": 346.3,
      "low": 345.3,
      "close": 345.3,
      "volume": 70.692,
      "amount": 0
    },
    {
      "timestamp": "2024-09-30T07:00:00",
      "open": 345.4,
      "high": 346.5,
      "low": 345.4,
      "close": 346.3,
      "volume": 90.575,
      "amount": 0
    },
    {
      "timestamp": "2024-09-30T07:05:00",
      "open": 346.3,
      "high": 346.6,
      "low": 346.2,
      "close": 346.5,
      "volume": 33.808,
      "amount": 0
    },
    {
      "timestamp": "2024-09-30T07:10:00",
      "open": 346.5,
      "high": 348.2,
      "low": 346.5,
      "close": 347.8,
      "volume": 312.591,
      "amount": 0
    },
    {
      "timestamp": "2024-09-30T07:15:00",
      "open": 347.8,
      "high": 348.5,
      "low": 347.3,
      "close": 348.2,
      "volume": 150.628,
      "amount": 0
    },
    {
      "timestamp": "2024-09-30T07:20:00",
      "open": 348.2,
      "high": 348.5,
      "low": 347.7,
      "close": 347.9,
      "volume": 81.056,
      "amount": 0
    },
    {
      "timestamp": "2024-09-30T07:25:00",
      "open": 347.9,
      "high": 348.3,
      "low": 347.7,
      "close": 348.2,
      "volume": 51.535,
      "amount": 0
    },
    {
      "timestamp": "2024-09-30T07:30:00",
      "open": 348.3,
      "high": 348.5,
      "low": 347.9,
      "close": 348.5,
      "volume": 85.159,
      "amount": 0
    },
    {
      "timestamp": "2024-09-30T07:35:00",
      "open": 348.5,
      "high": 348.5,
      "low": 347.7,
      "close": 347.7,
      "volume": 35.732,
      "amount": 0
    },
    {
      "timestamp": "2024-09-30T07:40:00",
      "open": 347.8,
      "high": 348.3,
      "low": 347.6,
      "close": 347.9,
      "volume": 160.164,
      "amount": 0
    },
    {
      "timestamp": "2024-09-30T07:45:00",
      "open": 347.8,
      "high": 348.1,
      "low": 347.6,
      "close": 348.1,
      "volume": 52.837,
      "amount": 0
    },
    {
      "timestamp": "2024-09-30T07:50:00",
      "open": 348.1,
      "high": 348.3,
      "low": 347.8,
      "close": 348.3,
      "volume": 59.071,
      "amount": 0
    },
    {
      "timestamp": "2024-09-30T07:55:00",
      "open": 348.2,
      "high": 348.7,
      "low": 348.1,
      "close": 348.3,
      "volume": 44.538,
      "amount": 0
    },
    {
      "timestamp": "2024-09-30T08:00:00",
      "open": 348.2,
      "high": 348.6,
      "low": 347.8,
      "close": 348.0,
      "volume": 52.631,
      "amount": 0
    },
    {
      "timestamp": "2024-09-30T08:05:00",
      "open": 348.0,
      "high": 348.7,
      "low": 347.8,
      "close": 347.8,
      "volume": 68.688,
      "amount": 0
    },
    {
      "timestamp": "2024-09-30T08:10:00",
      "open": 347.8,
      "high": 348.2,
      "low": 347.4,
      "close": 348.1,
      "volume": 171.063,
      "amount": 0
    },
    {
      "timestamp": "2024-09-30T08:15:00",
      "open": 348.0,
      "high": 348.2,
      "low": 347.2,
      "close": 347.2,
      "volume": 105.671,
      "amount": 0
    },
    {
      "timestamp": "2024-09-30T08:20:00",
      "open": 347.3,
      "high": 347.3,
      "low": 346.5,
      "close": 346.7,
      "volume": 95.508,
      "amount": 0
    },
    {
      "timestamp": "2024-09-30T08:25:00",
      "open": 346.6,
      "high": 347.5,
      "low": 346.6,
      "close": 347.5,
      "volume": 111.36,
      "amount": 0
    },
    {
      "timestamp": "2024-09-30T08:30:00",
      "open": 347.5,
      "high": 348.4,
      "low": 347.3,
      "close": 348.2,
      "volume": 135.611,
      "amount": 0
    },
    {
      "timestamp": "2024-09-30T08:35:00",
      "open": 348.2,
      "high": 348.2,
      "low": 347.0,
      "close": 347.5,
      "volume": 138.266,
      "amount": 0
    },
    {
      "timestamp": "2024-09-30T08:40:00",
      "open": 347.5,
      "high": 347.9,
      "low": 347.2,
      "close": 347.4,
      "volume": 161.733,
      "amount": 0
    },
    {
      "timestamp": "2024-09-30T08:45:00",
      "open": 347.4,
      "high": 347.8,
      "low": 346.7,
      "close": 347.7,
      "volume": 71.428,
      "amount": 0
    },
    {
      "timestamp": "2024-09-30T08:50:00",
      "open": 347.8,
      "high": 348.5,
      "low": 347.8,
      "close": 348.1,
      "volume": 112.982,
      "amount": 0
    },
    {
      "timestamp": "2024-09-30T08:55:00",
      "open": 348.0,
      "high": 348.5,
      "low": 348.0,
      "close": 348.4,
      "volume": 67.148,
      "amount": 0
    },
    {
      "timestamp": "2024-09-30T09:00:00",
      "open": 348.3,
      "high": 348.4,
      "low": 347.0,
      "close": 347.9,
      "volume": 94.591,
      "amount": 0
    },
    {
      "timestamp": "2024-09-30T09:05:00",
      "open": 347.8,
      "high": 348.2,
      "low": 347.0,
      "close": 347.2,
      "volume": 204.715,
      "amount": 0
    },
    {
      "timestamp": "2024-09-30T09:10:00",
      "open": 347.1,
      "high": 347.7,
      "low": 346.3,
      "close": 346.7,
      "volume": 75.246,
      "amount": 0
    },
    {
      "timestamp": "2024-09-30T09:15:00",
      "open": 346.7,
      "high": 347.4,
      "low": 345.4,
      "close": 347.3,
      "volume": 220.904,
      "amount": 0
    },
    {
      "timestamp": "2024-09-30T09:20:00",
      "open": 347.4,
      "high": 347.6,
      "low": 346.6,
      "close": 347.4,
      "volume": 145.324,
      "amount": 0
    },
    {
      "timestamp": "2024-09-30T09:25:00",
      "open": 347.6,
      "high": 348.1,
      "low": 347.6,
      "close": 347.7,
      "volume": 266.46,
      "amount": 0
    },
    {
      "timestamp": "2024-09-30T09:30:00",
      "open": 347.7,
      "high": 348.2,
      "low": 346.9,
      "close": 346.9,
      "volume": 46.065,
      "amount": 0
    },
    {
      "timestamp": "2024-09-30T09:35:00",
      "open": 346.8,
      "high": 347.0,
      "low": 346.2,
      "close": 346.4,
      "volume": 115.77,
      "amount": 0
    },
    {
      "timestamp": "2024-09-30T09:40:00",
      "open": 346.4,
      "high": 346.4,
      "low": 345.2,
      "close": 345.8,
      "volume": 216.929,
      "amount": 0
    },
    {
      "timestamp": "2024-09-30T09:45:00",
      "open": 345.9,
      "high": 346.1,
      "low": 343.9,
      "close": 344.6,
      "volume": 232.092,
      "amount": 0
    },
    {
      "timestamp": "2024-09-30T09:50:00",
      "open": 344.5,
      "high": 344.7,
      "low": 343.8,
      "close": 344.1,
      "volume": 141.371,
      "amount": 0
    },
    {
      "timestamp": "2024-09-30T09:55:00",
      "open": 344.1,
      "high": 344.1,
      "low": 342.2,
      "close": 342.2,
      "volume": 373.429,
      "amount": 0
    },
    {
      "timestamp": "2024-09-30T10:00:00",
      "open": 342.1,
      "high": 343.3,
      "low": 341.6,
      "close": 342.9,
      "volume": 249.804,
      "amount": 0
    },
    {
      "timestamp": "2024-09-30T10:05:00",
      "open": 343.0,
      "high": 343.6,
      "low": 340.6,
      "close": 341.1,
      "volume": 238.464,
      "amount": 0
    },
    {
      "timestamp": "2024-09-30T10:10:00",
      "open": 340.9,
      "high": 341.6,
      "low": 338.6,
      "close": 339.6,
      "volume": 989.306,
      "amount": 0
    },
    {
      "timestamp": "2024-09-30T10:15:00",
      "open": 339.6,
      "high": 341.8,
      "low": 339.2,
      "close": 341.2,
      "volume": 472.97,
      "amount": 0
    },
    {
      "timestamp": "2024-09-30T10:20:00",
      "open": 341.1,
      "high": 341.7,
      "low": 340.1,
      "close": 341.6,
      "volume": 241.204,
      "amount": 0
    },
    {
      "timestamp": "2024-09-30T10:25:00",
      "open": 341.7,
      "high": 342.4,
      "low": 341.4,
      "close": 341.9,
      "volume": 108.239,
      "amount": 0
    },
    {
      "timestamp": "2024-09-30T10:30:00",
      "open": 341.9,
      "high": 342.0,
      "low": 341.0,
      "close": 341.2,
      "volume": 41.487,
      "amount": 0
    },
    {
      "timestamp": "2024-09-30T10:35:00",
      "open": 341.2,
      "high": 341.6,
      "low": 340.8,
      "close": 341.1,
      "volume": 80.8,
      "amount": 0
    },
    {
      "timestamp": "2024-09-30T10:40:00",
      "open": 341.1,
      "high": 341.5,
      "low": 340.9,
      "close": 341.2,
      "volume": 23.351,
      "amount": 0
    },
    {
      "timestamp": "2024-09-30T10:45:00",
      "open": 341.1,
      "high": 341.8,
      "low": 340.5,
      "close": 341.8,
      "volume": 253.881,
      "amount": 0
    },
    {
      "timestamp": "2024-09-30T10:50:00",
      "open": 341.6,
      "high": 342.6,
      "low": 341.4,
      "close": 341.6,
      "volume": 265.534,
      "amount": 0
    },
    {
      "timestamp": "2024-09-30T10:55:00",
      "open": 341.5,
      "high": 342.6,
      "low": 341.5,
      "close": 342.6,
      "volume": 260.872,
      "amount": 0
    },
    {
      "timestamp": "2024-09-30T11:00:00",
      "open": 342.6,
      "high": 342.8,
      "low": 341.9,
      "close": 342.2,
      "volume": 199.335,
      "amount": 0
    },
    {
      "timestamp": "2024-09-30T11:05:00",
      "open": 342.1,
      "high": 342.8,
      "low": 341.2,
      "close": 342.7,
      "volume": 129.256,
      "amount": 0
    },
    {
      "timestamp": "2024-09-30T11:10:00",
      "open": 342.7,
      "high": 343.3,
      "low": 342.2,
      "close": 343.3,
      "volume": 90.602,
      "amount": 0
    },
    {
      "timestamp": "2024-09-30T11:15:00",
      "open": 343.1,
      "high": 343.5,
      "low": 342.9,
      "close": 343.5,
      "volume": 98.124,
      "amount": 0
    },
    {
      "timestamp": "2024-09-30T11:20:00",
      "open": 343.5,
      "high": 343.5,
      "low": 342.7,
      "close": 343.2,
      "volume": 298.909,
      "amount": 0
    },
    {
      "timestamp": "2024-09-30T11:25:00",
      "open": 343.2,
      "high": 343.9,
      "low": 343.1,
      "close": 343.9,
      "volume": 345.98,
      "amount": 0
    },
    {
      "timestamp": "2024-09-30T11:30:00",
      "open": 344.0,
      "high": 344.3,
      "low": 343.4,
      "close": 344.0,
      "volume": 94.481,
      "amount": 0
    },
    {
      "timestamp": "2024-09-30T11:35:00",
      "open": 344.0,
      "high": 344.1,
      "low": 343.3,
      "close": 343.7,
      "volume": 61.813,
      "amount": 0
    },
    {
      "timestamp": "2024-09-30T11:40:00",
      "open": 343.5,
      "high": 343.7,
      "low": 343.2,
      "close": 343.6,
      "volume": 55.894,
      "amount": 0
    },
    {
      "timestamp": "2024-09-30T11:45:00",
      "open": 343.5,
      "high": 343.8,
      "low": 342.5,
      "close": 342.5,
      "volume": 224.42,
      "amount": 0
    },
    {
      "timestamp": "2024-09-30T11:50:00",
      "open": 342.7,
      "high": 343.1,
      "low": 342.5,
      "close": 343.1,
      "volume": 95.252,
      "amount": 0
    },
    {
      "timestamp": "2024-09-30T11:55:00",
      "open": 343.0,
      "high": 344.5,
      "low": 343.0,
      "close": 343.9,
      "volume": 601.379,
      "amount": 0
    },
    {
      "timestamp": "2024-09-30T12:00:00",
      "open": 344.0,
      "high": 344.4,
      "low": 343.5,
      "close": 344.1,
      "volume": 71.782,
      "amount": 0
    },
    {
      "timestamp": "2024-09-30T12:05:00",
      "open": 344.1,
      "high": 344.4,
      "low": 343.7,
      "close": 344.4,
      "volume": 48.444,
      "amount": 0
    },
    {
      "timestamp": "2024-09-30T12:10:00",
      "open": 344.4,
      "high": 344.5,
      "low": 343.7,
      "close": 344.4,
      "volume": 70.129,
      "amount": 0
    },
    {
      "timestamp": "2024-09-30T12:15:00",
      "open": 344.4,
      "high": 344.5,
      "low": 343.7,
      "close": 343.8,
      "volume": 40.088,
      "amount": 0
    },
    {
      "timestamp": "2024-09-30T12:20:00",
      "open": 343.8,
      "high": 344.3,
      "low": 343.7,
      "close": 344.0,
      "volume": 32.27,
      "amount": 0
    },
    {
      "timestamp": "2024-09-30T12:25:00",
      "open": 344.0,
      "high": 344.1,
      "low": 343.6,
      "close": 343.9,
      "volume": 74.202,
      "amount": 0
    },
    {
      "timestamp": "2024-09-30T12:30:00",
      "open": 343.8,
      "high": 344.4,
      "low": 343.5,
      "close": 343.9,
      "volume": 127.508,
      "amount": 0
    },
    {
      "timestamp": "2024-09-30T12:35:00",
      "open": 343.8,
      "high": 344.4,
      "low": 343.6,
      "close": 344.1,
      "volume": 173.166,
      "amount": 0
    },
    {
      "timestamp": "2024-09-30T12:40:00",
      "open": 344.1,
      "high": 344.1,
      "low": 343.3,
      "close": 343.3,
      "volume": 74.342,
      "amount": 0
    },
    {
      "timestamp": "2024-09-30T12:45:00",
      "open": 343.4,
      "high": 344.4,
      "low": 343.4,
      "close": 344.2,
      "volume": 78.02,
      "amount": 0
    },
    {
      "timestamp": "2024-09-30T12:50:00",
      "open": 344.5,
      "high": 345.4,
      "low": 344.4,
      "close": 345.2,
      "volume": 187.004,
      "amount": 0
    },
    {
      "timestamp": "2024-09-30T12:55:00",
      "open": 345.1,
      "high": 345.3,
      "low": 344.8,
      "close": 345.2,
      "volume": 142.948,
      "amount": 0
    },
    {
      "timestamp": "2024-09-30T13:00:00",
      "open": 345.1,
      "high": 346.0,
      "low": 344.9,
      "close": 345.6,
      "volume": 104.205,
      "amount": 0
    },
    {
      "timestamp": "2024-09-30T13:05:00",
      "open": 345.6,
      "high": 345.7,
      "low": 344.8,
      "close": 345.4,
      "volume": 97.587,
      "amount": 0
    },
    {
      "timestamp": "2024-09-30T13:10:00",
      "open": 345.4,
      "high": 345.8,
      "low": 345.2,
      "close": 345.7,
      "volume": 74.658,
      "amount": 0
    },
    {
      "timestamp": "2024-09-30T13:15:00",
      "open": 345.7,
      "high": 346.0,
      "low": 345.2,
      "close": 345.5,
      "volume": 141.931,
      "amount": 0
    },
    {
      "timestamp": "2024-09-30T13:20:00",
      "open": 345.7,
      "high": 345.9,
      "low": 345.2,
      "close": 345.5,
      "volume": 77.217,
      "amount": 0
    },
    {
      "timestamp": "2024-09-30T13:25:00",
      "open": 345.5,
      "high": 345.6,
      "low": 344.6,
      "close": 344.8,
      "volume": 65.549,
      "amount": 0
    },
    {
      "timestamp": "2024-09-30T13:30:00",
      "open": 344.7,
      "high": 345.6,
      "low": 344.5,
      "close": 345.6,
      "volume": 38.706,
      "amount": 0
    },
    {
      "timestamp": "2024-09-30T13:35:00",
      "open": 345.6,
      "high": 346.0,
      "low": 345.0,
      "close": 345.0,
      "volume": 44.248,
      "amount": 0
    },
    {
      "timestamp": "2024-09-30T13:40:00",
      "open": 345.1,
      "high": 345.1,
      "low": 344.2,
      "close": 345.0,
      "volume": 228.234,
      "amount": 0
    },
    {
      "timestamp": "2024-09-30T13:45:00",
      "open": 345.0,
      "high": 345.5,
      "low": 344.8,
      "close": 344.9,
      "volume": 43.917,
      "amount": 0
    },
    {
      "timestamp": "2024-09-30T13:50:00",
      "open": 344.9,
      "high": 345.1,
      "low": 344.2,
      "close": 344.3,
      "volume": 90.842,
      "amount": 0
    },
    {
      "timestamp": "2024-09-30T13:55:00",
      "open": 344.2,
      "high": 344.4,
      "low": 343.6,
      "close": 343.6,
      "volume": 35.045,
      "amount": 0
    },
    {
      "timestamp": "2024-09-30T14:00:00",
      "open": 343.6,
      "high": 344.3,
      "low": 342.2,
      "close": 342.5,
      "volume": 170.414,
      "amount": 0
    },
    {
      "timestamp": "2024-09-30T14:05:00",
      "open": 342.4,
      "high": 342.8,
      "low": 341.3,
      "close": 342.2,
      "volume": 475.667,
      "amount": 0
    },
    {
      "timestamp": "2024-09-30T14:10:00",
      "open": 342.2,
      "high": 342.9,
      "low": 341.8,
      "close": 342.6,
      "volume": 49.75,
      "amount": 0
    },
    {
      "timestamp": "2024-09-30T14:15:00",
      "open": 342.6,
      "high": 342.8,
      "low": 341.5,
      "close": 341.5,
      "volume": 205.455,
      "amount": 0
    },
    {
      "timestamp": "2024-09-30T14:20:00",
      "open": 341.6,
      "high": 342.3,
      "low": 341.4,
      "close": 341.6,
      "volume": 114.635,
      "amount": 0
    },
    {
      "timestamp": "2024-09-30T14:25:00",
      "open": 341.6,
      "high": 342.8,
      "low": 341.5,
      "close": 342.7,
      "volume": 233.185,
      "amount": 0
    },
    {
      "timestamp": "2024-09-30T14:30:00",
      "open": 342.7,
      "high": 343.0,
      "low": 342.3,
      "close": 342.9,
      "volume": 53.325,
      "amount": 0
    },
    {
      "timestamp": "2024-09-30T14:35:00",
      "open": 343.0,
      "high": 343.7,
      "low": 342.9,
      "close": 343.6,
      "volume": 81.241,
      "amount": 0
    },
    {
      "timestamp": "2024-09-30T14:40:00",
      "open": 343.6,
      "high": 343.8,
      "low": 343.0,
      "close": 343.4,
      "volume": 56.364,
      "amount": 0
    },
    {
      "timestamp": "2024-09-30T14:45:00",
      "open": 343.3,
      "high": 343.7,
      "low": 342.5,
      "close": 342.9,
      "volume": 55.659,
      "amount": 0
    },
    {
      "timestamp": "2024-09-30T14:50:00",
      "open": 342.8,
      "high": 343.3,
      "low": 342.6,
      "close": 342.7,
      "volume": 61.589,
      "amount": 0
    },
    {
      "timestamp": "2024-09-30T14:55:00",
      "open": 342.6,
      "high": 343.1,
      "low": 342.4,
      "close": 342.5,
      "volume": 104.965,
      "amount": 0
    },
    {
      "timestamp": "2024-09-30T15:00:00",
      "open": 342.4,
      "high": 343.4,
      "low": 342.3,
      "close": 343.4,
      "volume": 87.071,
      "amount": 0
    },
    {
      "timestamp": "2024-09-30T15:05:00",
      "open": 343.3,
      "high": 343.4,
      "low": 341.8,
      "close": 341.9,
      "volume": 64.655,
      "amount": 0
    },
    {
      "timestamp": "2024-09-30T15:10:00",
      "open": 341.9,
      "high": 342.7,
      "low": 341.5,
      "close": 342.5,
      "volume": 113.05,
      "amount": 0
    },
    {
      "timestamp": "2024-09-30T15:15:00",
      "open": 342.5,
      "high": 343.5,
      "low": 342.5,
      "close": 343.3,
      "volume": 197.467,
      "amount": 0
    },
    {
      "timestamp": "2024-09-30T15:20:00",
      "open": 343.4,
      "high": 344.0,
      "low": 343.2,
      "close": 343.6,
      "volume": 87.985,
      "amount": 0
    },
    {
      "timestamp": "2024-09-30T15:25:00",
      "open": 343.5,
      "high": 343.9,
      "low": 343.3,
      "close": 343.5,
      "volume": 38.255,
      "amount": 0
    },
    {
      "timestamp": "2024-09-30T15:30:00",
      "open": 343.6,
      "high": 343.9,
      "low": 343.1,
      "close": 343.2,
      "volume": 63.602,
      "amount": 0
    },
    {
      "timestamp": "2024-09-30T15:35:00",
      "open": 343.2,
      "high": 343.2,
      "low": 342.2,
      "close": 342.4,
      "volume": 62.896,
      "amount": 0
    }
  ],
  "analysis": {
    "continuity": {
      "last_prediction": {
        "open": 349.88104248046875,
        "high": 350.3778076171875,
        "low": 350.4383850097656,
        "close": 351.1005859375
      },
      "first_actual": {
        "open": 347.1,
        "high": 347.1,
        "low": 346.5,
        "close": 346.5
      },
      "gaps": {
        "open_gap": 2.7810424804687273,
        "high_gap": 3.2778076171874773,
        "low_gap": 3.938385009765625,
        "close_gap": 4.6005859375
      },
      "gap_percentages": {
        "open_gap_pct": 0.801222264612137,
        "high_gap_pct": 0.9443410017826208,
        "low_gap_pct": 1.1366190504374099,
        "close_gap_pct": 1.3277304292929293
      }
    }
  }
}


================================================================================
FILE: Kronos-master\webui\prediction_results\prediction_20250826_170831.json
SIZE: 54467
SHA256: 9691103CC9A701417D8B07A404F549DDD5FDEA5E6E2F5CD0008902779A4AF21B
================================================================================
{
  "timestamp": "2025-08-26T17:08:31.462977",
  "file_path": "/Users/charles/Kronos/data/BCH_USDT_USDT-5m-futures.feather",
  "prediction_type": "Kronos模型预测 (选择的窗口内：前400个数据点预测，后120个数据点对比，时间跨度: 1 days 19:15:00)",
  "prediction_params": {
    "lookback": 400,
    "pred_len": 120,
    "temperature": 0.7,
    "top_p": 0.9,
    "sample_count": 1,
    "start_date": "2024-09-28T20:16"
  },
  "input_data_summary": {
    "rows": 400,
    "columns": [
      "open",
      "high",
      "low",
      "close",
      "volume"
    ],
    "price_range": {
      "open": {
        "min": 342.2,
        "max": 357.7
      },
      "high": {
        "min": 343.9,
        "max": 358.2
      },
      "low": {
        "min": 341.1,
        "max": 357.3
      },
      "close": {
        "min": 342.2,
        "max": 357.7
      }
    },
    "last_values": {
      "open": 347.2,
      "high": 347.4,
      "low": 346.9,
      "close": 347.1
    }
  },
  "prediction_results": [
    {
      "timestamp": "2024-09-30T05:40:00",
      "open": 352.1961364746094,
      "high": 352.50030517578125,
      "low": 352.1946105957031,
      "close": 352.4941711425781,
      "volume": 126.87240600585938,
      "amount": -0.02312704361975193
    },
    {
      "timestamp": "2024-09-30T05:45:00",
      "open": 352.1961364746094,
      "high": 352.50030517578125,
      "low": 352.1946105957031,
      "close": 352.494140625,
      "volume": 126.87242126464844,
      "amount": -0.02312704361975193
    },
    {
      "timestamp": "2024-09-30T05:50:00",
      "open": 352.1961364746094,
      "high": 352.50030517578125,
      "low": 352.1946105957031,
      "close": 352.494140625,
      "volume": 126.87240600585938,
      "amount": -0.023127062246203423
    },
    {
      "timestamp": "2024-09-30T05:55:00",
      "open": 352.1961364746094,
      "high": 352.50030517578125,
      "low": 352.1946105957031,
      "close": 352.494140625,
      "volume": 126.87242126464844,
      "amount": -0.023127062246203423
    },
    {
      "timestamp": "2024-09-30T06:00:00",
      "open": 352.1961364746094,
      "high": 352.50030517578125,
      "low": 352.1946105957031,
      "close": 352.494140625,
      "volume": 126.8724365234375,
      "amount": -0.023127049207687378
    },
    {
      "timestamp": "2024-09-30T06:05:00",
      "open": 352.1961364746094,
      "high": 352.50030517578125,
      "low": 352.1946105957031,
      "close": 352.494140625,
      "volume": 126.87242889404297,
      "amount": -0.023127062246203423
    },
    {
      "timestamp": "2024-09-30T06:10:00",
      "open": 352.1961364746094,
      "high": 352.50030517578125,
      "low": 352.1946105957031,
      "close": 352.494140625,
      "volume": 126.8724136352539,
      "amount": -0.023127052932977676
    },
    {
      "timestamp": "2024-09-30T06:15:00",
      "open": 352.1961364746094,
      "high": 352.50030517578125,
      "low": 352.1946105957031,
      "close": 352.494140625,
      "volume": 126.87242126464844,
      "amount": -0.023127052932977676
    },
    {
      "timestamp": "2024-09-30T06:20:00",
      "open": 352.1961364746094,
      "high": 352.50030517578125,
      "low": 352.1946105957031,
      "close": 352.494140625,
      "volume": 126.87242126464844,
      "amount": -0.023127049207687378
    },
    {
      "timestamp": "2024-09-30T06:25:00",
      "open": 352.1961364746094,
      "high": 352.50030517578125,
      "low": 352.1946105957031,
      "close": 352.494140625,
      "volume": 126.87242126464844,
      "amount": -0.023127052932977676
    },
    {
      "timestamp": "2024-09-30T06:30:00",
      "open": 352.1961364746094,
      "high": 352.50030517578125,
      "low": 352.1946105957031,
      "close": 352.494140625,
      "volume": 126.87240600585938,
      "amount": -0.02312707155942917
    },
    {
      "timestamp": "2024-09-30T06:35:00",
      "open": 352.1961364746094,
      "high": 352.50030517578125,
      "low": 352.1946105957031,
      "close": 352.494140625,
      "volume": 126.87242126464844,
      "amount": -0.023127062246203423
    },
    {
      "timestamp": "2024-09-30T06:40:00",
      "open": 352.1961364746094,
      "high": 352.50030517578125,
      "low": 352.1946105957031,
      "close": 352.494140625,
      "volume": 126.87242126464844,
      "amount": -0.02312704361975193
    },
    {
      "timestamp": "2024-09-30T06:45:00",
      "open": 352.1961364746094,
      "high": 352.50030517578125,
      "low": 352.1946105957031,
      "close": 352.494140625,
      "volume": 126.87240600585938,
      "amount": -0.023127082735300064
    },
    {
      "timestamp": "2024-09-30T06:50:00",
      "open": 352.1961364746094,
      "high": 352.50030517578125,
      "low": 352.1946105957031,
      "close": 352.494140625,
      "volume": 126.87242126464844,
      "amount": -0.02312704361975193
    },
    {
      "timestamp": "2024-09-30T06:55:00",
      "open": 352.1961364746094,
      "high": 352.50030517578125,
      "low": 352.1946105957031,
      "close": 352.494140625,
      "volume": 126.87242126464844,
      "amount": -0.023127034306526184
    },
    {
      "timestamp": "2024-09-30T07:00:00",
      "open": 352.1961364746094,
      "high": 352.50030517578125,
      "low": 352.1946105957031,
      "close": 352.494140625,
      "volume": 126.87242889404297,
      "amount": -0.023127052932977676
    },
    {
      "timestamp": "2024-09-30T07:05:00",
      "open": 352.1961364746094,
      "high": 352.50030517578125,
      "low": 352.1946105957031,
      "close": 352.494140625,
      "volume": 126.8724136352539,
      "amount": -0.023127062246203423
    },
    {
      "timestamp": "2024-09-30T07:10:00",
      "open": 352.1961364746094,
      "high": 352.50030517578125,
      "low": 352.1946105957031,
      "close": 352.494140625,
      "volume": 126.87242126464844,
      "amount": -0.023127062246203423
    },
    {
      "timestamp": "2024-09-30T07:15:00",
      "open": 352.1961364746094,
      "high": 352.50030517578125,
      "low": 352.1946105957031,
      "close": 352.494140625,
      "volume": 126.87242889404297,
      "amount": -0.023127058520913124
    },
    {
      "timestamp": "2024-09-30T07:20:00",
      "open": 352.1961364746094,
      "high": 352.50030517578125,
      "low": 352.1946105957031,
      "close": 352.494140625,
      "volume": 126.87242126464844,
      "amount": -0.02312704361975193
    },
    {
      "timestamp": "2024-09-30T07:25:00",
      "open": 352.1961364746094,
      "high": 352.50030517578125,
      "low": 352.1946105957031,
      "close": 352.494140625,
      "volume": 126.87242126464844,
      "amount": -0.023127049207687378
    },
    {
      "timestamp": "2024-09-30T07:30:00",
      "open": 352.1961364746094,
      "high": 352.50030517578125,
      "low": 352.1946105957031,
      "close": 352.494140625,
      "volume": 126.87242126464844,
      "amount": -0.02312706783413887
    },
    {
      "timestamp": "2024-09-30T07:35:00",
      "open": 352.1961364746094,
      "high": 352.50030517578125,
      "low": 352.1946105957031,
      "close": 352.494140625,
      "volume": 126.87242126464844,
      "amount": -0.023127082735300064
    },
    {
      "timestamp": "2024-09-30T07:40:00",
      "open": 352.1961364746094,
      "high": 352.50030517578125,
      "low": 352.1946105957031,
      "close": 352.4941711425781,
      "volume": 126.8724136352539,
      "amount": -0.023127034306526184
    },
    {
      "timestamp": "2024-09-30T07:45:00",
      "open": 352.1961364746094,
      "high": 352.50030517578125,
      "low": 352.1946105957031,
      "close": 352.494140625,
      "volume": 126.87242889404297,
      "amount": -0.02312704361975193
    },
    {
      "timestamp": "2024-09-30T07:50:00",
      "open": 352.1961364746094,
      "high": 352.50030517578125,
      "low": 352.1946105957031,
      "close": 352.494140625,
      "volume": 126.87242126464844,
      "amount": -0.023127062246203423
    },
    {
      "timestamp": "2024-09-30T07:55:00",
      "open": 352.1961364746094,
      "high": 352.50030517578125,
      "low": 352.1946105957031,
      "close": 352.494140625,
      "volume": 126.87242889404297,
      "amount": -0.023127034306526184
    },
    {
      "timestamp": "2024-09-30T08:00:00",
      "open": 352.1961364746094,
      "high": 352.50030517578125,
      "low": 352.1946105957031,
      "close": 352.4941711425781,
      "volume": 126.87242126464844,
      "amount": -0.023127058520913124
    },
    {
      "timestamp": "2024-09-30T08:05:00",
      "open": 352.1961364746094,
      "high": 352.50030517578125,
      "low": 352.1946105957031,
      "close": 352.494140625,
      "volume": 126.8724136352539,
      "amount": -0.02312704361975193
    },
    {
      "timestamp": "2024-09-30T08:10:00",
      "open": 352.1961364746094,
      "high": 352.50030517578125,
      "low": 352.1946105957031,
      "close": 352.4941711425781,
      "volume": 126.87242889404297,
      "amount": -0.023127034306526184
    },
    {
      "timestamp": "2024-09-30T08:15:00",
      "open": 352.1961364746094,
      "high": 352.50030517578125,
      "low": 352.1946105957031,
      "close": 352.494140625,
      "volume": 126.87242126464844,
      "amount": -0.023127052932977676
    },
    {
      "timestamp": "2024-09-30T08:20:00",
      "open": 352.1961364746094,
      "high": 352.50030517578125,
      "low": 352.1946105957031,
      "close": 352.494140625,
      "volume": 126.87240600585938,
      "amount": -0.023127077147364616
    },
    {
      "timestamp": "2024-09-30T08:25:00",
      "open": 352.1961364746094,
      "high": 352.50030517578125,
      "low": 352.1946105957031,
      "close": 352.494140625,
      "volume": 126.8724136352539,
      "amount": -0.023127082735300064
    },
    {
      "timestamp": "2024-09-30T08:30:00",
      "open": 352.1961364746094,
      "high": 352.50030517578125,
      "low": 352.1946105957031,
      "close": 352.494140625,
      "volume": 126.87242126464844,
      "amount": -0.02312702313065529
    },
    {
      "timestamp": "2024-09-30T08:35:00",
      "open": 352.1961364746094,
      "high": 352.50030517578125,
      "low": 352.1946105957031,
      "close": 352.494140625,
      "volume": 126.87242126464844,
      "amount": -0.023127062246203423
    },
    {
      "timestamp": "2024-09-30T08:40:00",
      "open": 352.1961364746094,
      "high": 352.50030517578125,
      "low": 352.1946105957031,
      "close": 352.494140625,
      "volume": 126.87242126464844,
      "amount": -0.023127052932977676
    },
    {
      "timestamp": "2024-09-30T08:45:00",
      "open": 352.1961364746094,
      "high": 352.50030517578125,
      "low": 352.1946105957031,
      "close": 352.494140625,
      "volume": 126.8724136352539,
      "amount": -0.02312707155942917
    },
    {
      "timestamp": "2024-09-30T08:50:00",
      "open": 352.1961364746094,
      "high": 352.50030517578125,
      "low": 352.1946105957031,
      "close": 352.494140625,
      "volume": 126.87242126464844,
      "amount": -0.023127058520913124
    },
    {
      "timestamp": "2024-09-30T08:55:00",
      "open": 352.1961364746094,
      "high": 352.50030517578125,
      "low": 352.1946105957031,
      "close": 352.494140625,
      "volume": 126.8724136352539,
      "amount": -0.023127013817429543
    },
    {
      "timestamp": "2024-09-30T09:00:00",
      "open": 352.1961364746094,
      "high": 352.50030517578125,
      "low": 352.1946105957031,
      "close": 352.494140625,
      "volume": 126.87240600585938,
      "amount": -0.023127082735300064
    },
    {
      "timestamp": "2024-09-30T09:05:00",
      "open": 352.1961364746094,
      "high": 352.50030517578125,
      "low": 352.1946105957031,
      "close": 352.494140625,
      "volume": 126.87242126464844,
      "amount": -0.02312707155942917
    },
    {
      "timestamp": "2024-09-30T09:10:00",
      "open": 352.1961364746094,
      "high": 352.50030517578125,
      "low": 352.1946105957031,
      "close": 352.494140625,
      "volume": 126.8724136352539,
      "amount": -0.023127034306526184
    },
    {
      "timestamp": "2024-09-30T09:15:00",
      "open": 352.1961364746094,
      "high": 352.50030517578125,
      "low": 352.1946105957031,
      "close": 352.494140625,
      "volume": 126.8724136352539,
      "amount": -0.023127049207687378
    },
    {
      "timestamp": "2024-09-30T09:20:00",
      "open": 352.1961364746094,
      "high": 352.50030517578125,
      "low": 352.1946105957031,
      "close": 352.494140625,
      "volume": 126.87242126464844,
      "amount": -0.023127034306526184
    },
    {
      "timestamp": "2024-09-30T09:25:00",
      "open": 352.1961364746094,
      "high": 352.50030517578125,
      "low": 352.1946105957031,
      "close": 352.494140625,
      "volume": 126.87242126464844,
      "amount": -0.023127062246203423
    },
    {
      "timestamp": "2024-09-30T09:30:00",
      "open": 352.1961364746094,
      "high": 352.50030517578125,
      "low": 352.1946105957031,
      "close": 352.494140625,
      "volume": 126.87242126464844,
      "amount": -0.023127062246203423
    },
    {
      "timestamp": "2024-09-30T09:35:00",
      "open": 352.1961364746094,
      "high": 352.50030517578125,
      "low": 352.1946105957031,
      "close": 352.494140625,
      "volume": 126.8724136352539,
      "amount": -0.023127082735300064
    },
    {
      "timestamp": "2024-09-30T09:40:00",
      "open": 352.1961364746094,
      "high": 352.50030517578125,
      "low": 352.1946105957031,
      "close": 352.494140625,
      "volume": 126.87240600585938,
      "amount": -0.02312707155942917
    },
    {
      "timestamp": "2024-09-30T09:45:00",
      "open": 352.1961364746094,
      "high": 352.50030517578125,
      "low": 352.1946105957031,
      "close": 352.494140625,
      "volume": 126.8724136352539,
      "amount": -0.023127062246203423
    },
    {
      "timestamp": "2024-09-30T09:50:00",
      "open": 352.1961364746094,
      "high": 352.50030517578125,
      "low": 352.1946105957031,
      "close": 352.494140625,
      "volume": 126.87242889404297,
      "amount": -0.023127062246203423
    },
    {
      "timestamp": "2024-09-30T09:55:00",
      "open": 352.1961364746094,
      "high": 352.50030517578125,
      "low": 352.1946105957031,
      "close": 352.494140625,
      "volume": 126.87242889404297,
      "amount": -0.023127052932977676
    },
    {
      "timestamp": "2024-09-30T10:00:00",
      "open": 352.1961364746094,
      "high": 352.50030517578125,
      "low": 352.1946105957031,
      "close": 352.494140625,
      "volume": 126.87242126464844,
      "amount": -0.023127013817429543
    },
    {
      "timestamp": "2024-09-30T10:05:00",
      "open": 352.1961364746094,
      "high": 352.50030517578125,
      "low": 352.1946105957031,
      "close": 352.494140625,
      "volume": 126.87242126464844,
      "amount": -0.02312704361975193
    },
    {
      "timestamp": "2024-09-30T10:10:00",
      "open": 352.1961364746094,
      "high": 352.50030517578125,
      "low": 352.1946105957031,
      "close": 352.494140625,
      "volume": 126.87242126464844,
      "amount": -0.023127038031816483
    },
    {
      "timestamp": "2024-09-30T10:15:00",
      "open": 352.1961364746094,
      "high": 352.50030517578125,
      "low": 352.1946105957031,
      "close": 352.494140625,
      "volume": 126.87242126464844,
      "amount": -0.023127062246203423
    },
    {
      "timestamp": "2024-09-30T10:20:00",
      "open": 352.1961364746094,
      "high": 352.50030517578125,
      "low": 352.1946105957031,
      "close": 352.494140625,
      "volume": 126.87242126464844,
      "amount": -0.023127052932977676
    },
    {
      "timestamp": "2024-09-30T10:25:00",
      "open": 352.1961364746094,
      "high": 352.50030517578125,
      "low": 352.1946105957031,
      "close": 352.494140625,
      "volume": 126.87242126464844,
      "amount": -0.023127052932977676
    },
    {
      "timestamp": "2024-09-30T10:30:00",
      "open": 352.1961364746094,
      "high": 352.50030517578125,
      "low": 352.1946105957031,
      "close": 352.494140625,
      "volume": 126.87242126464844,
      "amount": -0.023127062246203423
    },
    {
      "timestamp": "2024-09-30T10:35:00",
      "open": 352.1961364746094,
      "high": 352.50030517578125,
      "low": 352.1946105957031,
      "close": 352.494140625,
      "volume": 126.87242889404297,
      "amount": -0.02312702313065529
    },
    {
      "timestamp": "2024-09-30T10:40:00",
      "open": 352.1961364746094,
      "high": 352.50030517578125,
      "low": 352.1946105957031,
      "close": 352.494140625,
      "volume": 126.87242889404297,
      "amount": -0.023127052932977676
    },
    {
      "timestamp": "2024-09-30T10:45:00",
      "open": 352.1961364746094,
      "high": 352.50030517578125,
      "low": 352.1946105957031,
      "close": 352.494140625,
      "volume": 126.87240600585938,
      "amount": -0.023127028718590736
    },
    {
      "timestamp": "2024-09-30T10:50:00",
      "open": 352.1961364746094,
      "high": 352.50030517578125,
      "low": 352.1946105957031,
      "close": 352.494140625,
      "volume": 126.87242126464844,
      "amount": -0.023127052932977676
    },
    {
      "timestamp": "2024-09-30T10:55:00",
      "open": 352.1961364746094,
      "high": 352.50030517578125,
      "low": 352.1946105957031,
      "close": 352.494140625,
      "volume": 126.87242126464844,
      "amount": -0.02312706783413887
    },
    {
      "timestamp": "2024-09-30T11:00:00",
      "open": 352.1961364746094,
      "high": 352.50030517578125,
      "low": 352.1946105957031,
      "close": 352.494140625,
      "volume": 126.87242889404297,
      "amount": -0.023127049207687378
    },
    {
      "timestamp": "2024-09-30T11:05:00",
      "open": 352.1961364746094,
      "high": 352.50030517578125,
      "low": 352.1946105957031,
      "close": 352.494140625,
      "volume": 126.8724136352539,
      "amount": -0.023127052932977676
    },
    {
      "timestamp": "2024-09-30T11:10:00",
      "open": 352.1961364746094,
      "high": 352.50030517578125,
      "low": 352.1946105957031,
      "close": 352.494140625,
      "volume": 126.8724136352539,
      "amount": -0.023127062246203423
    },
    {
      "timestamp": "2024-09-30T11:15:00",
      "open": 352.1961364746094,
      "high": 352.50030517578125,
      "low": 352.1946105957031,
      "close": 352.494140625,
      "volume": 126.87242126464844,
      "amount": -0.023127034306526184
    },
    {
      "timestamp": "2024-09-30T11:20:00",
      "open": 352.1961364746094,
      "high": 352.50030517578125,
      "low": 352.1946105957031,
      "close": 352.494140625,
      "volume": 126.8724136352539,
      "amount": -0.023127082735300064
    },
    {
      "timestamp": "2024-09-30T11:25:00",
      "open": 352.1961364746094,
      "high": 352.50030517578125,
      "low": 352.1946105957031,
      "close": 352.494140625,
      "volume": 126.87242889404297,
      "amount": -0.023127052932977676
    },
    {
      "timestamp": "2024-09-30T11:30:00",
      "open": 352.1961364746094,
      "high": 352.50030517578125,
      "low": 352.1946105957031,
      "close": 352.494140625,
      "volume": 126.8724136352539,
      "amount": -0.023127052932977676
    },
    {
      "timestamp": "2024-09-30T11:35:00",
      "open": 352.1961364746094,
      "high": 352.50030517578125,
      "low": 352.1946105957031,
      "close": 352.494140625,
      "volume": 126.87242126464844,
      "amount": -0.023127062246203423
    },
    {
      "timestamp": "2024-09-30T11:40:00",
      "open": 352.1961364746094,
      "high": 352.50030517578125,
      "low": 352.1946105957031,
      "close": 352.494140625,
      "volume": 126.87240600585938,
      "amount": -0.02312707155942917
    },
    {
      "timestamp": "2024-09-30T11:45:00",
      "open": 352.1961364746094,
      "high": 352.50030517578125,
      "low": 352.1946105957031,
      "close": 352.494140625,
      "volume": 126.87242126464844,
      "amount": -0.023127062246203423
    },
    {
      "timestamp": "2024-09-30T11:50:00",
      "open": 352.1961364746094,
      "high": 352.50030517578125,
      "low": 352.1946105957031,
      "close": 352.494140625,
      "volume": 126.87240600585938,
      "amount": -0.023127052932977676
    },
    {
      "timestamp": "2024-09-30T11:55:00",
      "open": 352.1961364746094,
      "high": 352.50030517578125,
      "low": 352.1946105957031,
      "close": 352.494140625,
      "volume": 126.87240600585938,
      "amount": -0.023127062246203423
    },
    {
      "timestamp": "2024-09-30T12:00:00",
      "open": 352.1961364746094,
      "high": 352.50030517578125,
      "low": 352.1946105957031,
      "close": 352.494140625,
      "volume": 126.8724136352539,
      "amount": -0.023127062246203423
    },
    {
      "timestamp": "2024-09-30T12:05:00",
      "open": 352.1961364746094,
      "high": 352.50030517578125,
      "low": 352.1946105957031,
      "close": 352.494140625,
      "volume": 126.87242126464844,
      "amount": -0.02312704361975193
    },
    {
      "timestamp": "2024-09-30T12:10:00",
      "open": 352.1961364746094,
      "high": 352.50030517578125,
      "low": 352.1946105957031,
      "close": 352.494140625,
      "volume": 126.87242126464844,
      "amount": -0.023127052932977676
    },
    {
      "timestamp": "2024-09-30T12:15:00",
      "open": 352.1961364746094,
      "high": 352.50030517578125,
      "low": 352.1946105957031,
      "close": 352.494140625,
      "volume": 126.87242126464844,
      "amount": -0.023127062246203423
    },
    {
      "timestamp": "2024-09-30T12:20:00",
      "open": 352.1961364746094,
      "high": 352.50030517578125,
      "low": 352.1946105957031,
      "close": 352.494140625,
      "volume": 126.8724136352539,
      "amount": -0.023127082735300064
    },
    {
      "timestamp": "2024-09-30T12:25:00",
      "open": 352.1961364746094,
      "high": 352.50030517578125,
      "low": 352.1946105957031,
      "close": 352.494140625,
      "volume": 126.8724136352539,
      "amount": -0.023127052932977676
    },
    {
      "timestamp": "2024-09-30T12:30:00",
      "open": 352.1961364746094,
      "high": 352.50030517578125,
      "low": 352.1946105957031,
      "close": 352.494140625,
      "volume": 126.8724136352539,
      "amount": -0.023127058520913124
    },
    {
      "timestamp": "2024-09-30T12:35:00",
      "open": 352.1961364746094,
      "high": 352.50030517578125,
      "low": 352.1946105957031,
      "close": 352.494140625,
      "volume": 126.87242126464844,
      "amount": -0.02312707155942917
    },
    {
      "timestamp": "2024-09-30T12:40:00",
      "open": 352.1961364746094,
      "high": 352.50030517578125,
      "low": 352.1946105957031,
      "close": 352.494140625,
      "volume": 126.87242126464844,
      "amount": -0.023127052932977676
    },
    {
      "timestamp": "2024-09-30T12:45:00",
      "open": 352.1961364746094,
      "high": 352.50030517578125,
      "low": 352.1946105957031,
      "close": 352.494140625,
      "volume": 126.8724136352539,
      "amount": -0.023127062246203423
    },
    {
      "timestamp": "2024-09-30T12:50:00",
      "open": 352.1961364746094,
      "high": 352.50030517578125,
      "low": 352.1946105957031,
      "close": 352.494140625,
      "volume": 126.87240600585938,
      "amount": -0.02312709204852581
    },
    {
      "timestamp": "2024-09-30T12:55:00",
      "open": 352.1961364746094,
      "high": 352.50030517578125,
      "low": 352.1946105957031,
      "close": 352.494140625,
      "volume": 126.8724136352539,
      "amount": -0.023127062246203423
    },
    {
      "timestamp": "2024-09-30T13:00:00",
      "open": 352.1961364746094,
      "high": 352.50030517578125,
      "low": 352.1946105957031,
      "close": 352.494140625,
      "volume": 126.87242889404297,
      "amount": -0.02312704361975193
    },
    {
      "timestamp": "2024-09-30T13:05:00",
      "open": 352.1961364746094,
      "high": 352.50030517578125,
      "low": 352.1946105957031,
      "close": 352.494140625,
      "volume": 126.8724136352539,
      "amount": -0.023127052932977676
    },
    {
      "timestamp": "2024-09-30T13:10:00",
      "open": 352.1961364746094,
      "high": 352.50030517578125,
      "low": 352.1946105957031,
      "close": 352.494140625,
      "volume": 126.8724365234375,
      "amount": -0.02312704361975193
    },
    {
      "timestamp": "2024-09-30T13:15:00",
      "open": 352.1961364746094,
      "high": 352.50030517578125,
      "low": 352.1946105957031,
      "close": 352.494140625,
      "volume": 126.87240600585938,
      "amount": -0.023127077147364616
    },
    {
      "timestamp": "2024-09-30T13:20:00",
      "open": 352.1961364746094,
      "high": 352.50030517578125,
      "low": 352.1946105957031,
      "close": 352.494140625,
      "volume": 126.87240600585938,
      "amount": -0.023127062246203423
    },
    {
      "timestamp": "2024-09-30T13:25:00",
      "open": 352.1961364746094,
      "high": 352.50030517578125,
      "low": 352.1946105957031,
      "close": 352.494140625,
      "volume": 126.87240600585938,
      "amount": -0.02312704361975193
    },
    {
      "timestamp": "2024-09-30T13:30:00",
      "open": 352.1961364746094,
      "high": 352.50030517578125,
      "low": 352.1946105957031,
      "close": 352.494140625,
      "volume": 126.8724136352539,
      "amount": -0.023127052932977676
    },
    {
      "timestamp": "2024-09-30T13:35:00",
      "open": 352.1961364746094,
      "high": 352.50030517578125,
      "low": 352.1946105957031,
      "close": 352.494140625,
      "volume": 126.8724136352539,
      "amount": -0.023127049207687378
    },
    {
      "timestamp": "2024-09-30T13:40:00",
      "open": 352.1961364746094,
      "high": 352.50030517578125,
      "low": 352.1946105957031,
      "close": 352.494140625,
      "volume": 126.87242889404297,
      "amount": -0.023127052932977676
    },
    {
      "timestamp": "2024-09-30T13:45:00",
      "open": 352.1961364746094,
      "high": 352.50030517578125,
      "low": 352.1946105957031,
      "close": 352.494140625,
      "volume": 126.8724136352539,
      "amount": -0.023127086460590363
    },
    {
      "timestamp": "2024-09-30T13:50:00",
      "open": 352.1961364746094,
      "high": 352.50030517578125,
      "low": 352.1946105957031,
      "close": 352.494140625,
      "volume": 126.87240600585938,
      "amount": -0.02312709204852581
    },
    {
      "timestamp": "2024-09-30T13:55:00",
      "open": 352.1961364746094,
      "high": 352.50030517578125,
      "low": 352.1946105957031,
      "close": 352.494140625,
      "volume": 126.87242889404297,
      "amount": -0.023127034306526184
    },
    {
      "timestamp": "2024-09-30T14:00:00",
      "open": 352.1961364746094,
      "high": 352.50030517578125,
      "low": 352.1946105957031,
      "close": 352.494140625,
      "volume": 126.8724136352539,
      "amount": -0.023127052932977676
    },
    {
      "timestamp": "2024-09-30T14:05:00",
      "open": 352.1961364746094,
      "high": 352.50030517578125,
      "low": 352.1946105957031,
      "close": 352.494140625,
      "volume": 126.8724136352539,
      "amount": -0.023127062246203423
    },
    {
      "timestamp": "2024-09-30T14:10:00",
      "open": 352.1961364746094,
      "high": 352.50030517578125,
      "low": 352.1946105957031,
      "close": 352.494140625,
      "volume": 126.87242889404297,
      "amount": -0.02312707155942917
    },
    {
      "timestamp": "2024-09-30T14:15:00",
      "open": 352.1961364746094,
      "high": 352.50030517578125,
      "low": 352.1946105957031,
      "close": 352.494140625,
      "volume": 126.87242126464844,
      "amount": -0.023127062246203423
    },
    {
      "timestamp": "2024-09-30T14:20:00",
      "open": 352.1961364746094,
      "high": 352.50030517578125,
      "low": 352.1946105957031,
      "close": 352.494140625,
      "volume": 126.87239837646484,
      "amount": -0.023127052932977676
    },
    {
      "timestamp": "2024-09-30T14:25:00",
      "open": 352.1961364746094,
      "high": 352.50030517578125,
      "low": 352.1946105957031,
      "close": 352.494140625,
      "volume": 126.87240600585938,
      "amount": -0.02312707155942917
    },
    {
      "timestamp": "2024-09-30T14:30:00",
      "open": 352.1961364746094,
      "high": 352.50030517578125,
      "low": 352.1946105957031,
      "close": 352.494140625,
      "volume": 126.87242126464844,
      "amount": -0.023127052932977676
    },
    {
      "timestamp": "2024-09-30T14:35:00",
      "open": 352.1961364746094,
      "high": 352.50030517578125,
      "low": 352.1946105957031,
      "close": 352.494140625,
      "volume": 126.8724136352539,
      "amount": -0.023127062246203423
    },
    {
      "timestamp": "2024-09-30T14:40:00",
      "open": 352.1961364746094,
      "high": 352.50030517578125,
      "low": 352.1946105957031,
      "close": 352.494140625,
      "volume": 126.87242126464844,
      "amount": -0.023127000778913498
    },
    {
      "timestamp": "2024-09-30T14:45:00",
      "open": 352.1961364746094,
      "high": 352.50030517578125,
      "low": 352.1946105957031,
      "close": 352.494140625,
      "volume": 126.87242126464844,
      "amount": -0.023127034306526184
    },
    {
      "timestamp": "2024-09-30T14:50:00",
      "open": 352.1961364746094,
      "high": 352.50030517578125,
      "low": 352.1946105957031,
      "close": 352.494140625,
      "volume": 126.87240600585938,
      "amount": -0.023127062246203423
    },
    {
      "timestamp": "2024-09-30T14:55:00",
      "open": 352.1961364746094,
      "high": 352.50030517578125,
      "low": 352.1946105957031,
      "close": 352.494140625,
      "volume": 126.87240600585938,
      "amount": -0.023127110674977303
    },
    {
      "timestamp": "2024-09-30T15:00:00",
      "open": 352.1961364746094,
      "high": 352.50030517578125,
      "low": 352.1946105957031,
      "close": 352.494140625,
      "volume": 126.8724136352539,
      "amount": -0.023127058520913124
    },
    {
      "timestamp": "2024-09-30T15:05:00",
      "open": 352.1961364746094,
      "high": 352.50030517578125,
      "low": 352.1946105957031,
      "close": 352.494140625,
      "volume": 126.8724136352539,
      "amount": -0.023127052932977676
    },
    {
      "timestamp": "2024-09-30T15:10:00",
      "open": 352.1961364746094,
      "high": 352.50030517578125,
      "low": 352.1946105957031,
      "close": 352.494140625,
      "volume": 126.8724136352539,
      "amount": -0.023127086460590363
    },
    {
      "timestamp": "2024-09-30T15:15:00",
      "open": 352.1961364746094,
      "high": 352.50030517578125,
      "low": 352.1946105957031,
      "close": 352.494140625,
      "volume": 126.8724136352539,
      "amount": -0.023127082735300064
    },
    {
      "timestamp": "2024-09-30T15:20:00",
      "open": 352.1961364746094,
      "high": 352.50030517578125,
      "low": 352.1946105957031,
      "close": 352.494140625,
      "volume": 126.87240600585938,
      "amount": -0.023127082735300064
    },
    {
      "timestamp": "2024-09-30T15:25:00",
      "open": 352.1961364746094,
      "high": 352.50030517578125,
      "low": 352.1946105957031,
      "close": 352.494140625,
      "volume": 126.87240600585938,
      "amount": -0.02312709204852581
    },
    {
      "timestamp": "2024-09-30T15:30:00",
      "open": 352.1961364746094,
      "high": 352.50030517578125,
      "low": 352.1946105957031,
      "close": 352.494140625,
      "volume": 126.87240600585938,
      "amount": -0.023127105087041855
    },
    {
      "timestamp": "2024-09-30T15:35:00",
      "open": 352.1961364746094,
      "high": 352.50030517578125,
      "low": 352.1946105957031,
      "close": 352.494140625,
      "volume": 126.87242126464844,
      "amount": -0.023127052932977676
    }
  ],
  "actual_data": [
    {
      "timestamp": "2024-09-30T05:40:00",
      "open": 347.1,
      "high": 347.1,
      "low": 346.5,
      "close": 346.5,
      "volume": 24.757,
      "amount": 0
    },
    {
      "timestamp": "2024-09-30T05:45:00",
      "open": 346.5,
      "high": 346.8,
      "low": 346.1,
      "close": 346.8,
      "volume": 39.231,
      "amount": 0
    },
    {
      "timestamp": "2024-09-30T05:50:00",
      "open": 346.9,
      "high": 347.1,
      "low": 346.4,
      "close": 346.6,
      "volume": 84.317,
      "amount": 0
    },
    {
      "timestamp": "2024-09-30T05:55:00",
      "open": 346.6,
      "high": 347.5,
      "low": 346.6,
      "close": 347.4,
      "volume": 40.085,
      "amount": 0
    },
    {
      "timestamp": "2024-09-30T06:00:00",
      "open": 347.5,
      "high": 348.1,
      "low": 347.3,
      "close": 348.1,
      "volume": 49.382,
      "amount": 0
    },
    {
      "timestamp": "2024-09-30T06:05:00",
      "open": 348.1,
      "high": 348.8,
      "low": 348.0,
      "close": 348.4,
      "volume": 249.554,
      "amount": 0
    },
    {
      "timestamp": "2024-09-30T06:10:00",
      "open": 348.5,
      "high": 348.6,
      "low": 348.1,
      "close": 348.5,
      "volume": 100.513,
      "amount": 0
    },
    {
      "timestamp": "2024-09-30T06:15:00",
      "open": 348.5,
      "high": 348.5,
      "low": 347.7,
      "close": 347.7,
      "volume": 172.294,
      "amount": 0
    },
    {
      "timestamp": "2024-09-30T06:20:00",
      "open": 347.7,
      "high": 347.9,
      "low": 347.4,
      "close": 347.7,
      "volume": 44.573,
      "amount": 0
    },
    {
      "timestamp": "2024-09-30T06:25:00",
      "open": 347.6,
      "high": 347.6,
      "low": 346.5,
      "close": 346.8,
      "volume": 94.592,
      "amount": 0
    },
    {
      "timestamp": "2024-09-30T06:30:00",
      "open": 346.8,
      "high": 347.3,
      "low": 346.5,
      "close": 347.3,
      "volume": 42.307,
      "amount": 0
    },
    {
      "timestamp": "2024-09-30T06:35:00",
      "open": 347.2,
      "high": 347.2,
      "low": 346.6,
      "close": 346.6,
      "volume": 43.364,
      "amount": 0
    },
    {
      "timestamp": "2024-09-30T06:40:00",
      "open": 346.5,
      "high": 347.5,
      "low": 346.3,
      "close": 347.3,
      "volume": 283.994,
      "amount": 0
    },
    {
      "timestamp": "2024-09-30T06:45:00",
      "open": 347.2,
      "high": 347.7,
      "low": 346.5,
      "close": 346.8,
      "volume": 92.217,
      "amount": 0
    },
    {
      "timestamp": "2024-09-30T06:50:00",
      "open": 346.7,
      "high": 346.9,
      "low": 346.3,
      "close": 346.3,
      "volume": 71.946,
      "amount": 0
    },
    {
      "timestamp": "2024-09-30T06:55:00",
      "open": 346.3,
      "high": 346.3,
      "low": 345.3,
      "close": 345.3,
      "volume": 70.692,
      "amount": 0
    },
    {
      "timestamp": "2024-09-30T07:00:00",
      "open": 345.4,
      "high": 346.5,
      "low": 345.4,
      "close": 346.3,
      "volume": 90.575,
      "amount": 0
    },
    {
      "timestamp": "2024-09-30T07:05:00",
      "open": 346.3,
      "high": 346.6,
      "low": 346.2,
      "close": 346.5,
      "volume": 33.808,
      "amount": 0
    },
    {
      "timestamp": "2024-09-30T07:10:00",
      "open": 346.5,
      "high": 348.2,
      "low": 346.5,
      "close": 347.8,
      "volume": 312.591,
      "amount": 0
    },
    {
      "timestamp": "2024-09-30T07:15:00",
      "open": 347.8,
      "high": 348.5,
      "low": 347.3,
      "close": 348.2,
      "volume": 150.628,
      "amount": 0
    },
    {
      "timestamp": "2024-09-30T07:20:00",
      "open": 348.2,
      "high": 348.5,
      "low": 347.7,
      "close": 347.9,
      "volume": 81.056,
      "amount": 0
    },
    {
      "timestamp": "2024-09-30T07:25:00",
      "open": 347.9,
      "high": 348.3,
      "low": 347.7,
      "close": 348.2,
      "volume": 51.535,
      "amount": 0
    },
    {
      "timestamp": "2024-09-30T07:30:00",
      "open": 348.3,
      "high": 348.5,
      "low": 347.9,
      "close": 348.5,
      "volume": 85.159,
      "amount": 0
    },
    {
      "timestamp": "2024-09-30T07:35:00",
      "open": 348.5,
      "high": 348.5,
      "low": 347.7,
      "close": 347.7,
      "volume": 35.732,
      "amount": 0
    },
    {
      "timestamp": "2024-09-30T07:40:00",
      "open": 347.8,
      "high": 348.3,
      "low": 347.6,
      "close": 347.9,
      "volume": 160.164,
      "amount": 0
    },
    {
      "timestamp": "2024-09-30T07:45:00",
      "open": 347.8,
      "high": 348.1,
      "low": 347.6,
      "close": 348.1,
      "volume": 52.837,
      "amount": 0
    },
    {
      "timestamp": "2024-09-30T07:50:00",
      "open": 348.1,
      "high": 348.3,
      "low": 347.8,
      "close": 348.3,
      "volume": 59.071,
      "amount": 0
    },
    {
      "timestamp": "2024-09-30T07:55:00",
      "open": 348.2,
      "high": 348.7,
      "low": 348.1,
      "close": 348.3,
      "volume": 44.538,
      "amount": 0
    },
    {
      "timestamp": "2024-09-30T08:00:00",
      "open": 348.2,
      "high": 348.6,
      "low": 347.8,
      "close": 348.0,
      "volume": 52.631,
      "amount": 0
    },
    {
      "timestamp": "2024-09-30T08:05:00",
      "open": 348.0,
      "high": 348.7,
      "low": 347.8,
      "close": 347.8,
      "volume": 68.688,
      "amount": 0
    },
    {
      "timestamp": "2024-09-30T08:10:00",
      "open": 347.8,
      "high": 348.2,
      "low": 347.4,
      "close": 348.1,
      "volume": 171.063,
      "amount": 0
    },
    {
      "timestamp": "2024-09-30T08:15:00",
      "open": 348.0,
      "high": 348.2,
      "low": 347.2,
      "close": 347.2,
      "volume": 105.671,
      "amount": 0
    },
    {
      "timestamp": "2024-09-30T08:20:00",
      "open": 347.3,
      "high": 347.3,
      "low": 346.5,
      "close": 346.7,
      "volume": 95.508,
      "amount": 0
    },
    {
      "timestamp": "2024-09-30T08:25:00",
      "open": 346.6,
      "high": 347.5,
      "low": 346.6,
      "close": 347.5,
      "volume": 111.36,
      "amount": 0
    },
    {
      "timestamp": "2024-09-30T08:30:00",
      "open": 347.5,
      "high": 348.4,
      "low": 347.3,
      "close": 348.2,
      "volume": 135.611,
      "amount": 0
    },
    {
      "timestamp": "2024-09-30T08:35:00",
      "open": 348.2,
      "high": 348.2,
      "low": 347.0,
      "close": 347.5,
      "volume": 138.266,
      "amount": 0
    },
    {
      "timestamp": "2024-09-30T08:40:00",
      "open": 347.5,
      "high": 347.9,
      "low": 347.2,
      "close": 347.4,
      "volume": 161.733,
      "amount": 0
    },
    {
      "timestamp": "2024-09-30T08:45:00",
      "open": 347.4,
      "high": 347.8,
      "low": 346.7,
      "close": 347.7,
      "volume": 71.428,
      "amount": 0
    },
    {
      "timestamp": "2024-09-30T08:50:00",
      "open": 347.8,
      "high": 348.5,
      "low": 347.8,
      "close": 348.1,
      "volume": 112.982,
      "amount": 0
    },
    {
      "timestamp": "2024-09-30T08:55:00",
      "open": 348.0,
      "high": 348.5,
      "low": 348.0,
      "close": 348.4,
      "volume": 67.148,
      "amount": 0
    },
    {
      "timestamp": "2024-09-30T09:00:00",
      "open": 348.3,
      "high": 348.4,
      "low": 347.0,
      "close": 347.9,
      "volume": 94.591,
      "amount": 0
    },
    {
      "timestamp": "2024-09-30T09:05:00",
      "open": 347.8,
      "high": 348.2,
      "low": 347.0,
      "close": 347.2,
      "volume": 204.715,
      "amount": 0
    },
    {
      "timestamp": "2024-09-30T09:10:00",
      "open": 347.1,
      "high": 347.7,
      "low": 346.3,
      "close": 346.7,
      "volume": 75.246,
      "amount": 0
    },
    {
      "timestamp": "2024-09-30T09:15:00",
      "open": 346.7,
      "high": 347.4,
      "low": 345.4,
      "close": 347.3,
      "volume": 220.904,
      "amount": 0
    },
    {
      "timestamp": "2024-09-30T09:20:00",
      "open": 347.4,
      "high": 347.6,
      "low": 346.6,
      "close": 347.4,
      "volume": 145.324,
      "amount": 0
    },
    {
      "timestamp": "2024-09-30T09:25:00",
      "open": 347.6,
      "high": 348.1,
      "low": 347.6,
      "close": 347.7,
      "volume": 266.46,
      "amount": 0
    },
    {
      "timestamp": "2024-09-30T09:30:00",
      "open": 347.7,
      "high": 348.2,
      "low": 346.9,
      "close": 346.9,
      "volume": 46.065,
      "amount": 0
    },
    {
      "timestamp": "2024-09-30T09:35:00",
      "open": 346.8,
      "high": 347.0,
      "low": 346.2,
      "close": 346.4,
      "volume": 115.77,
      "amount": 0
    },
    {
      "timestamp": "2024-09-30T09:40:00",
      "open": 346.4,
      "high": 346.4,
      "low": 345.2,
      "close": 345.8,
      "volume": 216.929,
      "amount": 0
    },
    {
      "timestamp": "2024-09-30T09:45:00",
      "open": 345.9,
      "high": 346.1,
      "low": 343.9,
      "close": 344.6,
      "volume": 232.092,
      "amount": 0
    },
    {
      "timestamp": "2024-09-30T09:50:00",
      "open": 344.5,
      "high": 344.7,
      "low": 343.8,
      "close": 344.1,
      "volume": 141.371,
      "amount": 0
    },
    {
      "timestamp": "2024-09-30T09:55:00",
      "open": 344.1,
      "high": 344.1,
      "low": 342.2,
      "close": 342.2,
      "volume": 373.429,
      "amount": 0
    },
    {
      "timestamp": "2024-09-30T10:00:00",
      "open": 342.1,
      "high": 343.3,
      "low": 341.6,
      "close": 342.9,
      "volume": 249.804,
      "amount": 0
    },
    {
      "timestamp": "2024-09-30T10:05:00",
      "open": 343.0,
      "high": 343.6,
      "low": 340.6,
      "close": 341.1,
      "volume": 238.464,
      "amount": 0
    },
    {
      "timestamp": "2024-09-30T10:10:00",
      "open": 340.9,
      "high": 341.6,
      "low": 338.6,
      "close": 339.6,
      "volume": 989.306,
      "amount": 0
    },
    {
      "timestamp": "2024-09-30T10:15:00",
      "open": 339.6,
      "high": 341.8,
      "low": 339.2,
      "close": 341.2,
      "volume": 472.97,
      "amount": 0
    },
    {
      "timestamp": "2024-09-30T10:20:00",
      "open": 341.1,
      "high": 341.7,
      "low": 340.1,
      "close": 341.6,
      "volume": 241.204,
      "amount": 0
    },
    {
      "timestamp": "2024-09-30T10:25:00",
      "open": 341.7,
      "high": 342.4,
      "low": 341.4,
      "close": 341.9,
      "volume": 108.239,
      "amount": 0
    },
    {
      "timestamp": "2024-09-30T10:30:00",
      "open": 341.9,
      "high": 342.0,
      "low": 341.0,
      "close": 341.2,
      "volume": 41.487,
      "amount": 0
    },
    {
      "timestamp": "2024-09-30T10:35:00",
      "open": 341.2,
      "high": 341.6,
      "low": 340.8,
      "close": 341.1,
      "volume": 80.8,
      "amount": 0
    },
    {
      "timestamp": "2024-09-30T10:40:00",
      "open": 341.1,
      "high": 341.5,
      "low": 340.9,
      "close": 341.2,
      "volume": 23.351,
      "amount": 0
    },
    {
      "timestamp": "2024-09-30T10:45:00",
      "open": 341.1,
      "high": 341.8,
      "low": 340.5,
      "close": 341.8,
      "volume": 253.881,
      "amount": 0
    },
    {
      "timestamp": "2024-09-30T10:50:00",
      "open": 341.6,
      "high": 342.6,
      "low": 341.4,
      "close": 341.6,
      "volume": 265.534,
      "amount": 0
    },
    {
      "timestamp": "2024-09-30T10:55:00",
      "open": 341.5,
      "high": 342.6,
      "low": 341.5,
      "close": 342.6,
      "volume": 260.872,
      "amount": 0
    },
    {
      "timestamp": "2024-09-30T11:00:00",
      "open": 342.6,
      "high": 342.8,
      "low": 341.9,
      "close": 342.2,
      "volume": 199.335,
      "amount": 0
    },
    {
      "timestamp": "2024-09-30T11:05:00",
      "open": 342.1,
      "high": 342.8,
      "low": 341.2,
      "close": 342.7,
      "volume": 129.256,
      "amount": 0
    },
    {
      "timestamp": "2024-09-30T11:10:00",
      "open": 342.7,
      "high": 343.3,
      "low": 342.2,
      "close": 343.3,
      "volume": 90.602,
      "amount": 0
    },
    {
      "timestamp": "2024-09-30T11:15:00",
      "open": 343.1,
      "high": 343.5,
      "low": 342.9,
      "close": 343.5,
      "volume": 98.124,
      "amount": 0
    },
    {
      "timestamp": "2024-09-30T11:20:00",
      "open": 343.5,
      "high": 343.5,
      "low": 342.7,
      "close": 343.2,
      "volume": 298.909,
      "amount": 0
    },
    {
      "timestamp": "2024-09-30T11:25:00",
      "open": 343.2,
      "high": 343.9,
      "low": 343.1,
      "close": 343.9,
      "volume": 345.98,
      "amount": 0
    },
    {
      "timestamp": "2024-09-30T11:30:00",
      "open": 344.0,
      "high": 344.3,
      "low": 343.4,
      "close": 344.0,
      "volume": 94.481,
      "amount": 0
    },
    {
      "timestamp": "2024-09-30T11:35:00",
      "open": 344.0,
      "high": 344.1,
      "low": 343.3,
      "close": 343.7,
      "volume": 61.813,
      "amount": 0
    },
    {
      "timestamp": "2024-09-30T11:40:00",
      "open": 343.5,
      "high": 343.7,
      "low": 343.2,
      "close": 343.6,
      "volume": 55.894,
      "amount": 0
    },
    {
      "timestamp": "2024-09-30T11:45:00",
      "open": 343.5,
      "high": 343.8,
      "low": 342.5,
      "close": 342.5,
      "volume": 224.42,
      "amount": 0
    },
    {
      "timestamp": "2024-09-30T11:50:00",
      "open": 342.7,
      "high": 343.1,
      "low": 342.5,
      "close": 343.1,
      "volume": 95.252,
      "amount": 0
    },
    {
      "timestamp": "2024-09-30T11:55:00",
      "open": 343.0,
      "high": 344.5,
      "low": 343.0,
      "close": 343.9,
      "volume": 601.379,
      "amount": 0
    },
    {
      "timestamp": "2024-09-30T12:00:00",
      "open": 344.0,
      "high": 344.4,
      "low": 343.5,
      "close": 344.1,
      "volume": 71.782,
      "amount": 0
    },
    {
      "timestamp": "2024-09-30T12:05:00",
      "open": 344.1,
      "high": 344.4,
      "low": 343.7,
      "close": 344.4,
      "volume": 48.444,
      "amount": 0
    },
    {
      "timestamp": "2024-09-30T12:10:00",
      "open": 344.4,
      "high": 344.5,
      "low": 343.7,
      "close": 344.4,
      "volume": 70.129,
      "amount": 0
    },
    {
      "timestamp": "2024-09-30T12:15:00",
      "open": 344.4,
      "high": 344.5,
      "low": 343.7,
      "close": 343.8,
      "volume": 40.088,
      "amount": 0
    },
    {
      "timestamp": "2024-09-30T12:20:00",
      "open": 343.8,
      "high": 344.3,
      "low": 343.7,
      "close": 344.0,
      "volume": 32.27,
      "amount": 0
    },
    {
      "timestamp": "2024-09-30T12:25:00",
      "open": 344.0,
      "high": 344.1,
      "low": 343.6,
      "close": 343.9,
      "volume": 74.202,
      "amount": 0
    },
    {
      "timestamp": "2024-09-30T12:30:00",
      "open": 343.8,
      "high": 344.4,
      "low": 343.5,
      "close": 343.9,
      "volume": 127.508,
      "amount": 0
    },
    {
      "timestamp": "2024-09-30T12:35:00",
      "open": 343.8,
      "high": 344.4,
      "low": 343.6,
      "close": 344.1,
      "volume": 173.166,
      "amount": 0
    },
    {
      "timestamp": "2024-09-30T12:40:00",
      "open": 344.1,
      "high": 344.1,
      "low": 343.3,
      "close": 343.3,
      "volume": 74.342,
      "amount": 0
    },
    {
      "timestamp": "2024-09-30T12:45:00",
      "open": 343.4,
      "high": 344.4,
      "low": 343.4,
      "close": 344.2,
      "volume": 78.02,
      "amount": 0
    },
    {
      "timestamp": "2024-09-30T12:50:00",
      "open": 344.5,
      "high": 345.4,
      "low": 344.4,
      "close": 345.2,
      "volume": 187.004,
      "amount": 0
    },
    {
      "timestamp": "2024-09-30T12:55:00",
      "open": 345.1,
      "high": 345.3,
      "low": 344.8,
      "close": 345.2,
      "volume": 142.948,
      "amount": 0
    },
    {
      "timestamp": "2024-09-30T13:00:00",
      "open": 345.1,
      "high": 346.0,
      "low": 344.9,
      "close": 345.6,
      "volume": 104.205,
      "amount": 0
    },
    {
      "timestamp": "2024-09-30T13:05:00",
      "open": 345.6,
      "high": 345.7,
      "low": 344.8,
      "close": 345.4,
      "volume": 97.587,
      "amount": 0
    },
    {
      "timestamp": "2024-09-30T13:10:00",
      "open": 345.4,
      "high": 345.8,
      "low": 345.2,
      "close": 345.7,
      "volume": 74.658,
      "amount": 0
    },
    {
      "timestamp": "2024-09-30T13:15:00",
      "open": 345.7,
      "high": 346.0,
      "low": 345.2,
      "close": 345.5,
      "volume": 141.931,
      "amount": 0
    },
    {
      "timestamp": "2024-09-30T13:20:00",
      "open": 345.7,
      "high": 345.9,
      "low": 345.2,
      "close": 345.5,
      "volume": 77.217,
      "amount": 0
    },
    {
      "timestamp": "2024-09-30T13:25:00",
      "open": 345.5,
      "high": 345.6,
      "low": 344.6,
      "close": 344.8,
      "volume": 65.549,
      "amount": 0
    },
    {
      "timestamp": "2024-09-30T13:30:00",
      "open": 344.7,
      "high": 345.6,
      "low": 344.5,
      "close": 345.6,
      "volume": 38.706,
      "amount": 0
    },
    {
      "timestamp": "2024-09-30T13:35:00",
      "open": 345.6,
      "high": 346.0,
      "low": 345.0,
      "close": 345.0,
      "volume": 44.248,
      "amount": 0
    },
    {
      "timestamp": "2024-09-30T13:40:00",
      "open": 345.1,
      "high": 345.1,
      "low": 344.2,
      "close": 345.0,
      "volume": 228.234,
      "amount": 0
    },
    {
      "timestamp": "2024-09-30T13:45:00",
      "open": 345.0,
      "high": 345.5,
      "low": 344.8,
      "close": 344.9,
      "volume": 43.917,
      "amount": 0
    },
    {
      "timestamp": "2024-09-30T13:50:00",
      "open": 344.9,
      "high": 345.1,
      "low": 344.2,
      "close": 344.3,
      "volume": 90.842,
      "amount": 0
    },
    {
      "timestamp": "2024-09-30T13:55:00",
      "open": 344.2,
      "high": 344.4,
      "low": 343.6,
      "close": 343.6,
      "volume": 35.045,
      "amount": 0
    },
    {
      "timestamp": "2024-09-30T14:00:00",
      "open": 343.6,
      "high": 344.3,
      "low": 342.2,
      "close": 342.5,
      "volume": 170.414,
      "amount": 0
    },
    {
      "timestamp": "2024-09-30T14:05:00",
      "open": 342.4,
      "high": 342.8,
      "low": 341.3,
      "close": 342.2,
      "volume": 475.667,
      "amount": 0
    },
    {
      "timestamp": "2024-09-30T14:10:00",
      "open": 342.2,
      "high": 342.9,
      "low": 341.8,
      "close": 342.6,
      "volume": 49.75,
      "amount": 0
    },
    {
      "timestamp": "2024-09-30T14:15:00",
      "open": 342.6,
      "high": 342.8,
      "low": 341.5,
      "close": 341.5,
      "volume": 205.455,
      "amount": 0
    },
    {
      "timestamp": "2024-09-30T14:20:00",
      "open": 341.6,
      "high": 342.3,
      "low": 341.4,
      "close": 341.6,
      "volume": 114.635,
      "amount": 0
    },
    {
      "timestamp": "2024-09-30T14:25:00",
      "open": 341.6,
      "high": 342.8,
      "low": 341.5,
      "close": 342.7,
      "volume": 233.185,
      "amount": 0
    },
    {
      "timestamp": "2024-09-30T14:30:00",
      "open": 342.7,
      "high": 343.0,
      "low": 342.3,
      "close": 342.9,
      "volume": 53.325,
      "amount": 0
    },
    {
      "timestamp": "2024-09-30T14:35:00",
      "open": 343.0,
      "high": 343.7,
      "low": 342.9,
      "close": 343.6,
      "volume": 81.241,
      "amount": 0
    },
    {
      "timestamp": "2024-09-30T14:40:00",
      "open": 343.6,
      "high": 343.8,
      "low": 343.0,
      "close": 343.4,
      "volume": 56.364,
      "amount": 0
    },
    {
      "timestamp": "2024-09-30T14:45:00",
      "open": 343.3,
      "high": 343.7,
      "low": 342.5,
      "close": 342.9,
      "volume": 55.659,
      "amount": 0
    },
    {
      "timestamp": "2024-09-30T14:50:00",
      "open": 342.8,
      "high": 343.3,
      "low": 342.6,
      "close": 342.7,
      "volume": 61.589,
      "amount": 0
    },
    {
      "timestamp": "2024-09-30T14:55:00",
      "open": 342.6,
      "high": 343.1,
      "low": 342.4,
      "close": 342.5,
      "volume": 104.965,
      "amount": 0
    },
    {
      "timestamp": "2024-09-30T15:00:00",
      "open": 342.4,
      "high": 343.4,
      "low": 342.3,
      "close": 343.4,
      "volume": 87.071,
      "amount": 0
    },
    {
      "timestamp": "2024-09-30T15:05:00",
      "open": 343.3,
      "high": 343.4,
      "low": 341.8,
      "close": 341.9,
      "volume": 64.655,
      "amount": 0
    },
    {
      "timestamp": "2024-09-30T15:10:00",
      "open": 341.9,
      "high": 342.7,
      "low": 341.5,
      "close": 342.5,
      "volume": 113.05,
      "amount": 0
    },
    {
      "timestamp": "2024-09-30T15:15:00",
      "open": 342.5,
      "high": 343.5,
      "low": 342.5,
      "close": 343.3,
      "volume": 197.467,
      "amount": 0
    },
    {
      "timestamp": "2024-09-30T15:20:00",
      "open": 343.4,
      "high": 344.0,
      "low": 343.2,
      "close": 343.6,
      "volume": 87.985,
      "amount": 0
    },
    {
      "timestamp": "2024-09-30T15:25:00",
      "open": 343.5,
      "high": 343.9,
      "low": 343.3,
      "close": 343.5,
      "volume": 38.255,
      "amount": 0
    },
    {
      "timestamp": "2024-09-30T15:30:00",
      "open": 343.6,
      "high": 343.9,
      "low": 343.1,
      "close": 343.2,
      "volume": 63.602,
      "amount": 0
    },
    {
      "timestamp": "2024-09-30T15:35:00",
      "open": 343.2,
      "high": 343.2,
      "low": 342.2,
      "close": 342.4,
      "volume": 62.896,
      "amount": 0
    }
  ],
  "analysis": {
    "continuity": {
      "last_prediction": {
        "open": 352.1961364746094,
        "high": 352.50030517578125,
        "low": 352.1946105957031,
        "close": 352.4941711425781
      },
      "first_actual": {
        "open": 347.1,
        "high": 347.1,
        "low": 346.5,
        "close": 346.5
      },
      "gaps": {
        "open_gap": 5.096136474609352,
        "high_gap": 5.400305175781227,
        "low_gap": 5.694610595703125,
        "close_gap": 5.994171142578125
      },
      "gap_percentages": {
        "open_gap_pct": 1.4682041125351057,
        "high_gap_pct": 1.5558355447367407,
        "low_gap_pct": 1.6434662613861832,
        "close_gap_pct": 1.7299195216675685
      }
    }
  }
}


================================================================================
FILE: Kronos-master\webui\prediction_results\prediction_20250826_171720.json
SIZE: 54467
SHA256: 2967BFBF1066F113010DB2949672957E59A280123403EAF2CA98197148114CAF
================================================================================
{
  "timestamp": "2025-08-26T17:17:20.963944",
  "file_path": "/Users/charles/Kronos/data/BCH_USDT_USDT-5m-futures.feather",
  "prediction_type": "Kronos模型预测 (选择的窗口内：前400个数据点预测，后120个数据点对比，时间跨度: 1 days 19:15:00)",
  "prediction_params": {
    "lookback": 400,
    "pred_len": 120,
    "temperature": 0.7,
    "top_p": 0.9,
    "sample_count": 1,
    "start_date": "2024-09-28T20:16"
  },
  "input_data_summary": {
    "rows": 400,
    "columns": [
      "open",
      "high",
      "low",
      "close",
      "volume"
    ],
    "price_range": {
      "open": {
        "min": 342.2,
        "max": 357.7
      },
      "high": {
        "min": 343.9,
        "max": 358.2
      },
      "low": {
        "min": 341.1,
        "max": 357.3
      },
      "close": {
        "min": 342.2,
        "max": 357.7
      }
    },
    "last_values": {
      "open": 347.2,
      "high": 347.4,
      "low": 346.9,
      "close": 347.1
    }
  },
  "prediction_results": [
    {
      "timestamp": "2024-09-30T05:40:00",
      "open": 352.1961364746094,
      "high": 352.50030517578125,
      "low": 352.1946105957031,
      "close": 352.4941711425781,
      "volume": 126.87240600585938,
      "amount": -0.02312704361975193
    },
    {
      "timestamp": "2024-09-30T05:45:00",
      "open": 352.1961364746094,
      "high": 352.50030517578125,
      "low": 352.1946105957031,
      "close": 352.494140625,
      "volume": 126.87242126464844,
      "amount": -0.02312704361975193
    },
    {
      "timestamp": "2024-09-30T05:50:00",
      "open": 352.1961364746094,
      "high": 352.50030517578125,
      "low": 352.1946105957031,
      "close": 352.494140625,
      "volume": 126.87240600585938,
      "amount": -0.023127062246203423
    },
    {
      "timestamp": "2024-09-30T05:55:00",
      "open": 352.1961364746094,
      "high": 352.50030517578125,
      "low": 352.1946105957031,
      "close": 352.494140625,
      "volume": 126.87242126464844,
      "amount": -0.023127062246203423
    },
    {
      "timestamp": "2024-09-30T06:00:00",
      "open": 352.1961364746094,
      "high": 352.50030517578125,
      "low": 352.1946105957031,
      "close": 352.494140625,
      "volume": 126.8724365234375,
      "amount": -0.023127049207687378
    },
    {
      "timestamp": "2024-09-30T06:05:00",
      "open": 352.1961364746094,
      "high": 352.50030517578125,
      "low": 352.1946105957031,
      "close": 352.494140625,
      "volume": 126.87242889404297,
      "amount": -0.023127062246203423
    },
    {
      "timestamp": "2024-09-30T06:10:00",
      "open": 352.1961364746094,
      "high": 352.50030517578125,
      "low": 352.1946105957031,
      "close": 352.494140625,
      "volume": 126.8724136352539,
      "amount": -0.023127052932977676
    },
    {
      "timestamp": "2024-09-30T06:15:00",
      "open": 352.1961364746094,
      "high": 352.50030517578125,
      "low": 352.1946105957031,
      "close": 352.494140625,
      "volume": 126.87242126464844,
      "amount": -0.023127052932977676
    },
    {
      "timestamp": "2024-09-30T06:20:00",
      "open": 352.1961364746094,
      "high": 352.50030517578125,
      "low": 352.1946105957031,
      "close": 352.494140625,
      "volume": 126.87242126464844,
      "amount": -0.023127049207687378
    },
    {
      "timestamp": "2024-09-30T06:25:00",
      "open": 352.1961364746094,
      "high": 352.50030517578125,
      "low": 352.1946105957031,
      "close": 352.494140625,
      "volume": 126.87242126464844,
      "amount": -0.023127052932977676
    },
    {
      "timestamp": "2024-09-30T06:30:00",
      "open": 352.1961364746094,
      "high": 352.50030517578125,
      "low": 352.1946105957031,
      "close": 352.494140625,
      "volume": 126.87240600585938,
      "amount": -0.02312707155942917
    },
    {
      "timestamp": "2024-09-30T06:35:00",
      "open": 352.1961364746094,
      "high": 352.50030517578125,
      "low": 352.1946105957031,
      "close": 352.494140625,
      "volume": 126.87242126464844,
      "amount": -0.023127062246203423
    },
    {
      "timestamp": "2024-09-30T06:40:00",
      "open": 352.1961364746094,
      "high": 352.50030517578125,
      "low": 352.1946105957031,
      "close": 352.494140625,
      "volume": 126.87242126464844,
      "amount": -0.02312704361975193
    },
    {
      "timestamp": "2024-09-30T06:45:00",
      "open": 352.1961364746094,
      "high": 352.50030517578125,
      "low": 352.1946105957031,
      "close": 352.494140625,
      "volume": 126.87240600585938,
      "amount": -0.023127082735300064
    },
    {
      "timestamp": "2024-09-30T06:50:00",
      "open": 352.1961364746094,
      "high": 352.50030517578125,
      "low": 352.1946105957031,
      "close": 352.494140625,
      "volume": 126.87242126464844,
      "amount": -0.02312704361975193
    },
    {
      "timestamp": "2024-09-30T06:55:00",
      "open": 352.1961364746094,
      "high": 352.50030517578125,
      "low": 352.1946105957031,
      "close": 352.494140625,
      "volume": 126.87242126464844,
      "amount": -0.023127034306526184
    },
    {
      "timestamp": "2024-09-30T07:00:00",
      "open": 352.1961364746094,
      "high": 352.50030517578125,
      "low": 352.1946105957031,
      "close": 352.494140625,
      "volume": 126.87242889404297,
      "amount": -0.023127052932977676
    },
    {
      "timestamp": "2024-09-30T07:05:00",
      "open": 352.1961364746094,
      "high": 352.50030517578125,
      "low": 352.1946105957031,
      "close": 352.494140625,
      "volume": 126.8724136352539,
      "amount": -0.023127062246203423
    },
    {
      "timestamp": "2024-09-30T07:10:00",
      "open": 352.1961364746094,
      "high": 352.50030517578125,
      "low": 352.1946105957031,
      "close": 352.494140625,
      "volume": 126.87242126464844,
      "amount": -0.023127062246203423
    },
    {
      "timestamp": "2024-09-30T07:15:00",
      "open": 352.1961364746094,
      "high": 352.50030517578125,
      "low": 352.1946105957031,
      "close": 352.494140625,
      "volume": 126.87242889404297,
      "amount": -0.023127058520913124
    },
    {
      "timestamp": "2024-09-30T07:20:00",
      "open": 352.1961364746094,
      "high": 352.50030517578125,
      "low": 352.1946105957031,
      "close": 352.494140625,
      "volume": 126.87242126464844,
      "amount": -0.02312704361975193
    },
    {
      "timestamp": "2024-09-30T07:25:00",
      "open": 352.1961364746094,
      "high": 352.50030517578125,
      "low": 352.1946105957031,
      "close": 352.494140625,
      "volume": 126.87242126464844,
      "amount": -0.023127049207687378
    },
    {
      "timestamp": "2024-09-30T07:30:00",
      "open": 352.1961364746094,
      "high": 352.50030517578125,
      "low": 352.1946105957031,
      "close": 352.494140625,
      "volume": 126.87242126464844,
      "amount": -0.02312706783413887
    },
    {
      "timestamp": "2024-09-30T07:35:00",
      "open": 352.1961364746094,
      "high": 352.50030517578125,
      "low": 352.1946105957031,
      "close": 352.494140625,
      "volume": 126.87242126464844,
      "amount": -0.023127082735300064
    },
    {
      "timestamp": "2024-09-30T07:40:00",
      "open": 352.1961364746094,
      "high": 352.50030517578125,
      "low": 352.1946105957031,
      "close": 352.4941711425781,
      "volume": 126.8724136352539,
      "amount": -0.023127034306526184
    },
    {
      "timestamp": "2024-09-30T07:45:00",
      "open": 352.1961364746094,
      "high": 352.50030517578125,
      "low": 352.1946105957031,
      "close": 352.494140625,
      "volume": 126.87242889404297,
      "amount": -0.02312704361975193
    },
    {
      "timestamp": "2024-09-30T07:50:00",
      "open": 352.1961364746094,
      "high": 352.50030517578125,
      "low": 352.1946105957031,
      "close": 352.494140625,
      "volume": 126.87242126464844,
      "amount": -0.023127062246203423
    },
    {
      "timestamp": "2024-09-30T07:55:00",
      "open": 352.1961364746094,
      "high": 352.50030517578125,
      "low": 352.1946105957031,
      "close": 352.494140625,
      "volume": 126.87242889404297,
      "amount": -0.023127034306526184
    },
    {
      "timestamp": "2024-09-30T08:00:00",
      "open": 352.1961364746094,
      "high": 352.50030517578125,
      "low": 352.1946105957031,
      "close": 352.4941711425781,
      "volume": 126.87242126464844,
      "amount": -0.023127058520913124
    },
    {
      "timestamp": "2024-09-30T08:05:00",
      "open": 352.1961364746094,
      "high": 352.50030517578125,
      "low": 352.1946105957031,
      "close": 352.494140625,
      "volume": 126.8724136352539,
      "amount": -0.02312704361975193
    },
    {
      "timestamp": "2024-09-30T08:10:00",
      "open": 352.1961364746094,
      "high": 352.50030517578125,
      "low": 352.1946105957031,
      "close": 352.4941711425781,
      "volume": 126.87242889404297,
      "amount": -0.023127034306526184
    },
    {
      "timestamp": "2024-09-30T08:15:00",
      "open": 352.1961364746094,
      "high": 352.50030517578125,
      "low": 352.1946105957031,
      "close": 352.494140625,
      "volume": 126.87242126464844,
      "amount": -0.023127052932977676
    },
    {
      "timestamp": "2024-09-30T08:20:00",
      "open": 352.1961364746094,
      "high": 352.50030517578125,
      "low": 352.1946105957031,
      "close": 352.494140625,
      "volume": 126.87240600585938,
      "amount": -0.023127077147364616
    },
    {
      "timestamp": "2024-09-30T08:25:00",
      "open": 352.1961364746094,
      "high": 352.50030517578125,
      "low": 352.1946105957031,
      "close": 352.494140625,
      "volume": 126.8724136352539,
      "amount": -0.023127082735300064
    },
    {
      "timestamp": "2024-09-30T08:30:00",
      "open": 352.1961364746094,
      "high": 352.50030517578125,
      "low": 352.1946105957031,
      "close": 352.494140625,
      "volume": 126.87242126464844,
      "amount": -0.02312702313065529
    },
    {
      "timestamp": "2024-09-30T08:35:00",
      "open": 352.1961364746094,
      "high": 352.50030517578125,
      "low": 352.1946105957031,
      "close": 352.494140625,
      "volume": 126.87242126464844,
      "amount": -0.023127062246203423
    },
    {
      "timestamp": "2024-09-30T08:40:00",
      "open": 352.1961364746094,
      "high": 352.50030517578125,
      "low": 352.1946105957031,
      "close": 352.494140625,
      "volume": 126.87242126464844,
      "amount": -0.023127052932977676
    },
    {
      "timestamp": "2024-09-30T08:45:00",
      "open": 352.1961364746094,
      "high": 352.50030517578125,
      "low": 352.1946105957031,
      "close": 352.494140625,
      "volume": 126.8724136352539,
      "amount": -0.02312707155942917
    },
    {
      "timestamp": "2024-09-30T08:50:00",
      "open": 352.1961364746094,
      "high": 352.50030517578125,
      "low": 352.1946105957031,
      "close": 352.494140625,
      "volume": 126.87242126464844,
      "amount": -0.023127058520913124
    },
    {
      "timestamp": "2024-09-30T08:55:00",
      "open": 352.1961364746094,
      "high": 352.50030517578125,
      "low": 352.1946105957031,
      "close": 352.494140625,
      "volume": 126.8724136352539,
      "amount": -0.023127013817429543
    },
    {
      "timestamp": "2024-09-30T09:00:00",
      "open": 352.1961364746094,
      "high": 352.50030517578125,
      "low": 352.1946105957031,
      "close": 352.494140625,
      "volume": 126.87240600585938,
      "amount": -0.023127082735300064
    },
    {
      "timestamp": "2024-09-30T09:05:00",
      "open": 352.1961364746094,
      "high": 352.50030517578125,
      "low": 352.1946105957031,
      "close": 352.494140625,
      "volume": 126.87242126464844,
      "amount": -0.02312707155942917
    },
    {
      "timestamp": "2024-09-30T09:10:00",
      "open": 352.1961364746094,
      "high": 352.50030517578125,
      "low": 352.1946105957031,
      "close": 352.494140625,
      "volume": 126.8724136352539,
      "amount": -0.023127034306526184
    },
    {
      "timestamp": "2024-09-30T09:15:00",
      "open": 352.1961364746094,
      "high": 352.50030517578125,
      "low": 352.1946105957031,
      "close": 352.494140625,
      "volume": 126.8724136352539,
      "amount": -0.023127049207687378
    },
    {
      "timestamp": "2024-09-30T09:20:00",
      "open": 352.1961364746094,
      "high": 352.50030517578125,
      "low": 352.1946105957031,
      "close": 352.494140625,
      "volume": 126.87242126464844,
      "amount": -0.023127034306526184
    },
    {
      "timestamp": "2024-09-30T09:25:00",
      "open": 352.1961364746094,
      "high": 352.50030517578125,
      "low": 352.1946105957031,
      "close": 352.494140625,
      "volume": 126.87242126464844,
      "amount": -0.023127062246203423
    },
    {
      "timestamp": "2024-09-30T09:30:00",
      "open": 352.1961364746094,
      "high": 352.50030517578125,
      "low": 352.1946105957031,
      "close": 352.494140625,
      "volume": 126.87242126464844,
      "amount": -0.023127062246203423
    },
    {
      "timestamp": "2024-09-30T09:35:00",
      "open": 352.1961364746094,
      "high": 352.50030517578125,
      "low": 352.1946105957031,
      "close": 352.494140625,
      "volume": 126.8724136352539,
      "amount": -0.023127082735300064
    },
    {
      "timestamp": "2024-09-30T09:40:00",
      "open": 352.1961364746094,
      "high": 352.50030517578125,
      "low": 352.1946105957031,
      "close": 352.494140625,
      "volume": 126.87240600585938,
      "amount": -0.02312707155942917
    },
    {
      "timestamp": "2024-09-30T09:45:00",
      "open": 352.1961364746094,
      "high": 352.50030517578125,
      "low": 352.1946105957031,
      "close": 352.494140625,
      "volume": 126.8724136352539,
      "amount": -0.023127062246203423
    },
    {
      "timestamp": "2024-09-30T09:50:00",
      "open": 352.1961364746094,
      "high": 352.50030517578125,
      "low": 352.1946105957031,
      "close": 352.494140625,
      "volume": 126.87242889404297,
      "amount": -0.023127062246203423
    },
    {
      "timestamp": "2024-09-30T09:55:00",
      "open": 352.1961364746094,
      "high": 352.50030517578125,
      "low": 352.1946105957031,
      "close": 352.494140625,
      "volume": 126.87242889404297,
      "amount": -0.023127052932977676
    },
    {
      "timestamp": "2024-09-30T10:00:00",
      "open": 352.1961364746094,
      "high": 352.50030517578125,
      "low": 352.1946105957031,
      "close": 352.494140625,
      "volume": 126.87242126464844,
      "amount": -0.023127013817429543
    },
    {
      "timestamp": "2024-09-30T10:05:00",
      "open": 352.1961364746094,
      "high": 352.50030517578125,
      "low": 352.1946105957031,
      "close": 352.494140625,
      "volume": 126.87242126464844,
      "amount": -0.02312704361975193
    },
    {
      "timestamp": "2024-09-30T10:10:00",
      "open": 352.1961364746094,
      "high": 352.50030517578125,
      "low": 352.1946105957031,
      "close": 352.494140625,
      "volume": 126.87242126464844,
      "amount": -0.023127038031816483
    },
    {
      "timestamp": "2024-09-30T10:15:00",
      "open": 352.1961364746094,
      "high": 352.50030517578125,
      "low": 352.1946105957031,
      "close": 352.494140625,
      "volume": 126.87242126464844,
      "amount": -0.023127062246203423
    },
    {
      "timestamp": "2024-09-30T10:20:00",
      "open": 352.1961364746094,
      "high": 352.50030517578125,
      "low": 352.1946105957031,
      "close": 352.494140625,
      "volume": 126.87242126464844,
      "amount": -0.023127052932977676
    },
    {
      "timestamp": "2024-09-30T10:25:00",
      "open": 352.1961364746094,
      "high": 352.50030517578125,
      "low": 352.1946105957031,
      "close": 352.494140625,
      "volume": 126.87242126464844,
      "amount": -0.023127052932977676
    },
    {
      "timestamp": "2024-09-30T10:30:00",
      "open": 352.1961364746094,
      "high": 352.50030517578125,
      "low": 352.1946105957031,
      "close": 352.494140625,
      "volume": 126.87242126464844,
      "amount": -0.023127062246203423
    },
    {
      "timestamp": "2024-09-30T10:35:00",
      "open": 352.1961364746094,
      "high": 352.50030517578125,
      "low": 352.1946105957031,
      "close": 352.494140625,
      "volume": 126.87242889404297,
      "amount": -0.02312702313065529
    },
    {
      "timestamp": "2024-09-30T10:40:00",
      "open": 352.1961364746094,
      "high": 352.50030517578125,
      "low": 352.1946105957031,
      "close": 352.494140625,
      "volume": 126.87242889404297,
      "amount": -0.023127052932977676
    },
    {
      "timestamp": "2024-09-30T10:45:00",
      "open": 352.1961364746094,
      "high": 352.50030517578125,
      "low": 352.1946105957031,
      "close": 352.494140625,
      "volume": 126.87240600585938,
      "amount": -0.023127028718590736
    },
    {
      "timestamp": "2024-09-30T10:50:00",
      "open": 352.1961364746094,
      "high": 352.50030517578125,
      "low": 352.1946105957031,
      "close": 352.494140625,
      "volume": 126.87242126464844,
      "amount": -0.023127052932977676
    },
    {
      "timestamp": "2024-09-30T10:55:00",
      "open": 352.1961364746094,
      "high": 352.50030517578125,
      "low": 352.1946105957031,
      "close": 352.494140625,
      "volume": 126.87242126464844,
      "amount": -0.02312706783413887
    },
    {
      "timestamp": "2024-09-30T11:00:00",
      "open": 352.1961364746094,
      "high": 352.50030517578125,
      "low": 352.1946105957031,
      "close": 352.494140625,
      "volume": 126.87242889404297,
      "amount": -0.023127049207687378
    },
    {
      "timestamp": "2024-09-30T11:05:00",
      "open": 352.1961364746094,
      "high": 352.50030517578125,
      "low": 352.1946105957031,
      "close": 352.494140625,
      "volume": 126.8724136352539,
      "amount": -0.023127052932977676
    },
    {
      "timestamp": "2024-09-30T11:10:00",
      "open": 352.1961364746094,
      "high": 352.50030517578125,
      "low": 352.1946105957031,
      "close": 352.494140625,
      "volume": 126.8724136352539,
      "amount": -0.023127062246203423
    },
    {
      "timestamp": "2024-09-30T11:15:00",
      "open": 352.1961364746094,
      "high": 352.50030517578125,
      "low": 352.1946105957031,
      "close": 352.494140625,
      "volume": 126.87242126464844,
      "amount": -0.023127034306526184
    },
    {
      "timestamp": "2024-09-30T11:20:00",
      "open": 352.1961364746094,
      "high": 352.50030517578125,
      "low": 352.1946105957031,
      "close": 352.494140625,
      "volume": 126.8724136352539,
      "amount": -0.023127082735300064
    },
    {
      "timestamp": "2024-09-30T11:25:00",
      "open": 352.1961364746094,
      "high": 352.50030517578125,
      "low": 352.1946105957031,
      "close": 352.494140625,
      "volume": 126.87242889404297,
      "amount": -0.023127052932977676
    },
    {
      "timestamp": "2024-09-30T11:30:00",
      "open": 352.1961364746094,
      "high": 352.50030517578125,
      "low": 352.1946105957031,
      "close": 352.494140625,
      "volume": 126.8724136352539,
      "amount": -0.023127052932977676
    },
    {
      "timestamp": "2024-09-30T11:35:00",
      "open": 352.1961364746094,
      "high": 352.50030517578125,
      "low": 352.1946105957031,
      "close": 352.494140625,
      "volume": 126.87242126464844,
      "amount": -0.023127062246203423
    },
    {
      "timestamp": "2024-09-30T11:40:00",
      "open": 352.1961364746094,
      "high": 352.50030517578125,
      "low": 352.1946105957031,
      "close": 352.494140625,
      "volume": 126.87240600585938,
      "amount": -0.02312707155942917
    },
    {
      "timestamp": "2024-09-30T11:45:00",
      "open": 352.1961364746094,
      "high": 352.50030517578125,
      "low": 352.1946105957031,
      "close": 352.494140625,
      "volume": 126.87242126464844,
      "amount": -0.023127062246203423
    },
    {
      "timestamp": "2024-09-30T11:50:00",
      "open": 352.1961364746094,
      "high": 352.50030517578125,
      "low": 352.1946105957031,
      "close": 352.494140625,
      "volume": 126.87240600585938,
      "amount": -0.023127052932977676
    },
    {
      "timestamp": "2024-09-30T11:55:00",
      "open": 352.1961364746094,
      "high": 352.50030517578125,
      "low": 352.1946105957031,
      "close": 352.494140625,
      "volume": 126.87240600585938,
      "amount": -0.023127062246203423
    },
    {
      "timestamp": "2024-09-30T12:00:00",
      "open": 352.1961364746094,
      "high": 352.50030517578125,
      "low": 352.1946105957031,
      "close": 352.494140625,
      "volume": 126.8724136352539,
      "amount": -0.023127062246203423
    },
    {
      "timestamp": "2024-09-30T12:05:00",
      "open": 352.1961364746094,
      "high": 352.50030517578125,
      "low": 352.1946105957031,
      "close": 352.494140625,
      "volume": 126.87242126464844,
      "amount": -0.02312704361975193
    },
    {
      "timestamp": "2024-09-30T12:10:00",
      "open": 352.1961364746094,
      "high": 352.50030517578125,
      "low": 352.1946105957031,
      "close": 352.494140625,
      "volume": 126.87242126464844,
      "amount": -0.023127052932977676
    },
    {
      "timestamp": "2024-09-30T12:15:00",
      "open": 352.1961364746094,
      "high": 352.50030517578125,
      "low": 352.1946105957031,
      "close": 352.494140625,
      "volume": 126.87242126464844,
      "amount": -0.023127062246203423
    },
    {
      "timestamp": "2024-09-30T12:20:00",
      "open": 352.1961364746094,
      "high": 352.50030517578125,
      "low": 352.1946105957031,
      "close": 352.494140625,
      "volume": 126.8724136352539,
      "amount": -0.023127082735300064
    },
    {
      "timestamp": "2024-09-30T12:25:00",
      "open": 352.1961364746094,
      "high": 352.50030517578125,
      "low": 352.1946105957031,
      "close": 352.494140625,
      "volume": 126.8724136352539,
      "amount": -0.023127052932977676
    },
    {
      "timestamp": "2024-09-30T12:30:00",
      "open": 352.1961364746094,
      "high": 352.50030517578125,
      "low": 352.1946105957031,
      "close": 352.494140625,
      "volume": 126.8724136352539,
      "amount": -0.023127058520913124
    },
    {
      "timestamp": "2024-09-30T12:35:00",
      "open": 352.1961364746094,
      "high": 352.50030517578125,
      "low": 352.1946105957031,
      "close": 352.494140625,
      "volume": 126.87242126464844,
      "amount": -0.02312707155942917
    },
    {
      "timestamp": "2024-09-30T12:40:00",
      "open": 352.1961364746094,
      "high": 352.50030517578125,
      "low": 352.1946105957031,
      "close": 352.494140625,
      "volume": 126.87242126464844,
      "amount": -0.023127052932977676
    },
    {
      "timestamp": "2024-09-30T12:45:00",
      "open": 352.1961364746094,
      "high": 352.50030517578125,
      "low": 352.1946105957031,
      "close": 352.494140625,
      "volume": 126.8724136352539,
      "amount": -0.023127062246203423
    },
    {
      "timestamp": "2024-09-30T12:50:00",
      "open": 352.1961364746094,
      "high": 352.50030517578125,
      "low": 352.1946105957031,
      "close": 352.494140625,
      "volume": 126.87240600585938,
      "amount": -0.02312709204852581
    },
    {
      "timestamp": "2024-09-30T12:55:00",
      "open": 352.1961364746094,
      "high": 352.50030517578125,
      "low": 352.1946105957031,
      "close": 352.494140625,
      "volume": 126.8724136352539,
      "amount": -0.023127062246203423
    },
    {
      "timestamp": "2024-09-30T13:00:00",
      "open": 352.1961364746094,
      "high": 352.50030517578125,
      "low": 352.1946105957031,
      "close": 352.494140625,
      "volume": 126.87242889404297,
      "amount": -0.02312704361975193
    },
    {
      "timestamp": "2024-09-30T13:05:00",
      "open": 352.1961364746094,
      "high": 352.50030517578125,
      "low": 352.1946105957031,
      "close": 352.494140625,
      "volume": 126.8724136352539,
      "amount": -0.023127052932977676
    },
    {
      "timestamp": "2024-09-30T13:10:00",
      "open": 352.1961364746094,
      "high": 352.50030517578125,
      "low": 352.1946105957031,
      "close": 352.494140625,
      "volume": 126.8724365234375,
      "amount": -0.02312704361975193
    },
    {
      "timestamp": "2024-09-30T13:15:00",
      "open": 352.1961364746094,
      "high": 352.50030517578125,
      "low": 352.1946105957031,
      "close": 352.494140625,
      "volume": 126.87240600585938,
      "amount": -0.023127077147364616
    },
    {
      "timestamp": "2024-09-30T13:20:00",
      "open": 352.1961364746094,
      "high": 352.50030517578125,
      "low": 352.1946105957031,
      "close": 352.494140625,
      "volume": 126.87240600585938,
      "amount": -0.023127062246203423
    },
    {
      "timestamp": "2024-09-30T13:25:00",
      "open": 352.1961364746094,
      "high": 352.50030517578125,
      "low": 352.1946105957031,
      "close": 352.494140625,
      "volume": 126.87240600585938,
      "amount": -0.02312704361975193
    },
    {
      "timestamp": "2024-09-30T13:30:00",
      "open": 352.1961364746094,
      "high": 352.50030517578125,
      "low": 352.1946105957031,
      "close": 352.494140625,
      "volume": 126.8724136352539,
      "amount": -0.023127052932977676
    },
    {
      "timestamp": "2024-09-30T13:35:00",
      "open": 352.1961364746094,
      "high": 352.50030517578125,
      "low": 352.1946105957031,
      "close": 352.494140625,
      "volume": 126.8724136352539,
      "amount": -0.023127049207687378
    },
    {
      "timestamp": "2024-09-30T13:40:00",
      "open": 352.1961364746094,
      "high": 352.50030517578125,
      "low": 352.1946105957031,
      "close": 352.494140625,
      "volume": 126.87242889404297,
      "amount": -0.023127052932977676
    },
    {
      "timestamp": "2024-09-30T13:45:00",
      "open": 352.1961364746094,
      "high": 352.50030517578125,
      "low": 352.1946105957031,
      "close": 352.494140625,
      "volume": 126.8724136352539,
      "amount": -0.023127086460590363
    },
    {
      "timestamp": "2024-09-30T13:50:00",
      "open": 352.1961364746094,
      "high": 352.50030517578125,
      "low": 352.1946105957031,
      "close": 352.494140625,
      "volume": 126.87240600585938,
      "amount": -0.02312709204852581
    },
    {
      "timestamp": "2024-09-30T13:55:00",
      "open": 352.1961364746094,
      "high": 352.50030517578125,
      "low": 352.1946105957031,
      "close": 352.494140625,
      "volume": 126.87242889404297,
      "amount": -0.023127034306526184
    },
    {
      "timestamp": "2024-09-30T14:00:00",
      "open": 352.1961364746094,
      "high": 352.50030517578125,
      "low": 352.1946105957031,
      "close": 352.494140625,
      "volume": 126.8724136352539,
      "amount": -0.023127052932977676
    },
    {
      "timestamp": "2024-09-30T14:05:00",
      "open": 352.1961364746094,
      "high": 352.50030517578125,
      "low": 352.1946105957031,
      "close": 352.494140625,
      "volume": 126.8724136352539,
      "amount": -0.023127062246203423
    },
    {
      "timestamp": "2024-09-30T14:10:00",
      "open": 352.1961364746094,
      "high": 352.50030517578125,
      "low": 352.1946105957031,
      "close": 352.494140625,
      "volume": 126.87242889404297,
      "amount": -0.02312707155942917
    },
    {
      "timestamp": "2024-09-30T14:15:00",
      "open": 352.1961364746094,
      "high": 352.50030517578125,
      "low": 352.1946105957031,
      "close": 352.494140625,
      "volume": 126.87242126464844,
      "amount": -0.023127062246203423
    },
    {
      "timestamp": "2024-09-30T14:20:00",
      "open": 352.1961364746094,
      "high": 352.50030517578125,
      "low": 352.1946105957031,
      "close": 352.494140625,
      "volume": 126.87239837646484,
      "amount": -0.023127052932977676
    },
    {
      "timestamp": "2024-09-30T14:25:00",
      "open": 352.1961364746094,
      "high": 352.50030517578125,
      "low": 352.1946105957031,
      "close": 352.494140625,
      "volume": 126.87240600585938,
      "amount": -0.02312707155942917
    },
    {
      "timestamp": "2024-09-30T14:30:00",
      "open": 352.1961364746094,
      "high": 352.50030517578125,
      "low": 352.1946105957031,
      "close": 352.494140625,
      "volume": 126.87242126464844,
      "amount": -0.023127052932977676
    },
    {
      "timestamp": "2024-09-30T14:35:00",
      "open": 352.1961364746094,
      "high": 352.50030517578125,
      "low": 352.1946105957031,
      "close": 352.494140625,
      "volume": 126.8724136352539,
      "amount": -0.023127062246203423
    },
    {
      "timestamp": "2024-09-30T14:40:00",
      "open": 352.1961364746094,
      "high": 352.50030517578125,
      "low": 352.1946105957031,
      "close": 352.494140625,
      "volume": 126.87242126464844,
      "amount": -0.023127000778913498
    },
    {
      "timestamp": "2024-09-30T14:45:00",
      "open": 352.1961364746094,
      "high": 352.50030517578125,
      "low": 352.1946105957031,
      "close": 352.494140625,
      "volume": 126.87242126464844,
      "amount": -0.023127034306526184
    },
    {
      "timestamp": "2024-09-30T14:50:00",
      "open": 352.1961364746094,
      "high": 352.50030517578125,
      "low": 352.1946105957031,
      "close": 352.494140625,
      "volume": 126.87240600585938,
      "amount": -0.023127062246203423
    },
    {
      "timestamp": "2024-09-30T14:55:00",
      "open": 352.1961364746094,
      "high": 352.50030517578125,
      "low": 352.1946105957031,
      "close": 352.494140625,
      "volume": 126.87240600585938,
      "amount": -0.023127110674977303
    },
    {
      "timestamp": "2024-09-30T15:00:00",
      "open": 352.1961364746094,
      "high": 352.50030517578125,
      "low": 352.1946105957031,
      "close": 352.494140625,
      "volume": 126.8724136352539,
      "amount": -0.023127058520913124
    },
    {
      "timestamp": "2024-09-30T15:05:00",
      "open": 352.1961364746094,
      "high": 352.50030517578125,
      "low": 352.1946105957031,
      "close": 352.494140625,
      "volume": 126.8724136352539,
      "amount": -0.023127052932977676
    },
    {
      "timestamp": "2024-09-30T15:10:00",
      "open": 352.1961364746094,
      "high": 352.50030517578125,
      "low": 352.1946105957031,
      "close": 352.494140625,
      "volume": 126.8724136352539,
      "amount": -0.023127086460590363
    },
    {
      "timestamp": "2024-09-30T15:15:00",
      "open": 352.1961364746094,
      "high": 352.50030517578125,
      "low": 352.1946105957031,
      "close": 352.494140625,
      "volume": 126.8724136352539,
      "amount": -0.023127082735300064
    },
    {
      "timestamp": "2024-09-30T15:20:00",
      "open": 352.1961364746094,
      "high": 352.50030517578125,
      "low": 352.1946105957031,
      "close": 352.494140625,
      "volume": 126.87240600585938,
      "amount": -0.023127082735300064
    },
    {
      "timestamp": "2024-09-30T15:25:00",
      "open": 352.1961364746094,
      "high": 352.50030517578125,
      "low": 352.1946105957031,
      "close": 352.494140625,
      "volume": 126.87240600585938,
      "amount": -0.02312709204852581
    },
    {
      "timestamp": "2024-09-30T15:30:00",
      "open": 352.1961364746094,
      "high": 352.50030517578125,
      "low": 352.1946105957031,
      "close": 352.494140625,
      "volume": 126.87240600585938,
      "amount": -0.023127105087041855
    },
    {
      "timestamp": "2024-09-30T15:35:00",
      "open": 352.1961364746094,
      "high": 352.50030517578125,
      "low": 352.1946105957031,
      "close": 352.494140625,
      "volume": 126.87242126464844,
      "amount": -0.023127052932977676
    }
  ],
  "actual_data": [
    {
      "timestamp": "2024-09-30T05:40:00",
      "open": 347.1,
      "high": 347.1,
      "low": 346.5,
      "close": 346.5,
      "volume": 24.757,
      "amount": 0
    },
    {
      "timestamp": "2024-09-30T05:45:00",
      "open": 346.5,
      "high": 346.8,
      "low": 346.1,
      "close": 346.8,
      "volume": 39.231,
      "amount": 0
    },
    {
      "timestamp": "2024-09-30T05:50:00",
      "open": 346.9,
      "high": 347.1,
      "low": 346.4,
      "close": 346.6,
      "volume": 84.317,
      "amount": 0
    },
    {
      "timestamp": "2024-09-30T05:55:00",
      "open": 346.6,
      "high": 347.5,
      "low": 346.6,
      "close": 347.4,
      "volume": 40.085,
      "amount": 0
    },
    {
      "timestamp": "2024-09-30T06:00:00",
      "open": 347.5,
      "high": 348.1,
      "low": 347.3,
      "close": 348.1,
      "volume": 49.382,
      "amount": 0
    },
    {
      "timestamp": "2024-09-30T06:05:00",
      "open": 348.1,
      "high": 348.8,
      "low": 348.0,
      "close": 348.4,
      "volume": 249.554,
      "amount": 0
    },
    {
      "timestamp": "2024-09-30T06:10:00",
      "open": 348.5,
      "high": 348.6,
      "low": 348.1,
      "close": 348.5,
      "volume": 100.513,
      "amount": 0
    },
    {
      "timestamp": "2024-09-30T06:15:00",
      "open": 348.5,
      "high": 348.5,
      "low": 347.7,
      "close": 347.7,
      "volume": 172.294,
      "amount": 0
    },
    {
      "timestamp": "2024-09-30T06:20:00",
      "open": 347.7,
      "high": 347.9,
      "low": 347.4,
      "close": 347.7,
      "volume": 44.573,
      "amount": 0
    },
    {
      "timestamp": "2024-09-30T06:25:00",
      "open": 347.6,
      "high": 347.6,
      "low": 346.5,
      "close": 346.8,
      "volume": 94.592,
      "amount": 0
    },
    {
      "timestamp": "2024-09-30T06:30:00",
      "open": 346.8,
      "high": 347.3,
      "low": 346.5,
      "close": 347.3,
      "volume": 42.307,
      "amount": 0
    },
    {
      "timestamp": "2024-09-30T06:35:00",
      "open": 347.2,
      "high": 347.2,
      "low": 346.6,
      "close": 346.6,
      "volume": 43.364,
      "amount": 0
    },
    {
      "timestamp": "2024-09-30T06:40:00",
      "open": 346.5,
      "high": 347.5,
      "low": 346.3,
      "close": 347.3,
      "volume": 283.994,
      "amount": 0
    },
    {
      "timestamp": "2024-09-30T06:45:00",
      "open": 347.2,
      "high": 347.7,
      "low": 346.5,
      "close": 346.8,
      "volume": 92.217,
      "amount": 0
    },
    {
      "timestamp": "2024-09-30T06:50:00",
      "open": 346.7,
      "high": 346.9,
      "low": 346.3,
      "close": 346.3,
      "volume": 71.946,
      "amount": 0
    },
    {
      "timestamp": "2024-09-30T06:55:00",
      "open": 346.3,
      "high": 346.3,
      "low": 345.3,
      "close": 345.3,
      "volume": 70.692,
      "amount": 0
    },
    {
      "timestamp": "2024-09-30T07:00:00",
      "open": 345.4,
      "high": 346.5,
      "low": 345.4,
      "close": 346.3,
      "volume": 90.575,
      "amount": 0
    },
    {
      "timestamp": "2024-09-30T07:05:00",
      "open": 346.3,
      "high": 346.6,
      "low": 346.2,
      "close": 346.5,
      "volume": 33.808,
      "amount": 0
    },
    {
      "timestamp": "2024-09-30T07:10:00",
      "open": 346.5,
      "high": 348.2,
      "low": 346.5,
      "close": 347.8,
      "volume": 312.591,
      "amount": 0
    },
    {
      "timestamp": "2024-09-30T07:15:00",
      "open": 347.8,
      "high": 348.5,
      "low": 347.3,
      "close": 348.2,
      "volume": 150.628,
      "amount": 0
    },
    {
      "timestamp": "2024-09-30T07:20:00",
      "open": 348.2,
      "high": 348.5,
      "low": 347.7,
      "close": 347.9,
      "volume": 81.056,
      "amount": 0
    },
    {
      "timestamp": "2024-09-30T07:25:00",
      "open": 347.9,
      "high": 348.3,
      "low": 347.7,
      "close": 348.2,
      "volume": 51.535,
      "amount": 0
    },
    {
      "timestamp": "2024-09-30T07:30:00",
      "open": 348.3,
      "high": 348.5,
      "low": 347.9,
      "close": 348.5,
      "volume": 85.159,
      "amount": 0
    },
    {
      "timestamp": "2024-09-30T07:35:00",
      "open": 348.5,
      "high": 348.5,
      "low": 347.7,
      "close": 347.7,
      "volume": 35.732,
      "amount": 0
    },
    {
      "timestamp": "2024-09-30T07:40:00",
      "open": 347.8,
      "high": 348.3,
      "low": 347.6,
      "close": 347.9,
      "volume": 160.164,
      "amount": 0
    },
    {
      "timestamp": "2024-09-30T07:45:00",
      "open": 347.8,
      "high": 348.1,
      "low": 347.6,
      "close": 348.1,
      "volume": 52.837,
      "amount": 0
    },
    {
      "timestamp": "2024-09-30T07:50:00",
      "open": 348.1,
      "high": 348.3,
      "low": 347.8,
      "close": 348.3,
      "volume": 59.071,
      "amount": 0
    },
    {
      "timestamp": "2024-09-30T07:55:00",
      "open": 348.2,
      "high": 348.7,
      "low": 348.1,
      "close": 348.3,
      "volume": 44.538,
      "amount": 0
    },
    {
      "timestamp": "2024-09-30T08:00:00",
      "open": 348.2,
      "high": 348.6,
      "low": 347.8,
      "close": 348.0,
      "volume": 52.631,
      "amount": 0
    },
    {
      "timestamp": "2024-09-30T08:05:00",
      "open": 348.0,
      "high": 348.7,
      "low": 347.8,
      "close": 347.8,
      "volume": 68.688,
      "amount": 0
    },
    {
      "timestamp": "2024-09-30T08:10:00",
      "open": 347.8,
      "high": 348.2,
      "low": 347.4,
      "close": 348.1,
      "volume": 171.063,
      "amount": 0
    },
    {
      "timestamp": "2024-09-30T08:15:00",
      "open": 348.0,
      "high": 348.2,
      "low": 347.2,
      "close": 347.2,
      "volume": 105.671,
      "amount": 0
    },
    {
      "timestamp": "2024-09-30T08:20:00",
      "open": 347.3,
      "high": 347.3,
      "low": 346.5,
      "close": 346.7,
      "volume": 95.508,
      "amount": 0
    },
    {
      "timestamp": "2024-09-30T08:25:00",
      "open": 346.6,
      "high": 347.5,
      "low": 346.6,
      "close": 347.5,
      "volume": 111.36,
      "amount": 0
    },
    {
      "timestamp": "2024-09-30T08:30:00",
      "open": 347.5,
      "high": 348.4,
      "low": 347.3,
      "close": 348.2,
      "volume": 135.611,
      "amount": 0
    },
    {
      "timestamp": "2024-09-30T08:35:00",
      "open": 348.2,
      "high": 348.2,
      "low": 347.0,
      "close": 347.5,
      "volume": 138.266,
      "amount": 0
    },
    {
      "timestamp": "2024-09-30T08:40:00",
      "open": 347.5,
      "high": 347.9,
      "low": 347.2,
      "close": 347.4,
      "volume": 161.733,
      "amount": 0
    },
    {
      "timestamp": "2024-09-30T08:45:00",
      "open": 347.4,
      "high": 347.8,
      "low": 346.7,
      "close": 347.7,
      "volume": 71.428,
      "amount": 0
    },
    {
      "timestamp": "2024-09-30T08:50:00",
      "open": 347.8,
      "high": 348.5,
      "low": 347.8,
      "close": 348.1,
      "volume": 112.982,
      "amount": 0
    },
    {
      "timestamp": "2024-09-30T08:55:00",
      "open": 348.0,
      "high": 348.5,
      "low": 348.0,
      "close": 348.4,
      "volume": 67.148,
      "amount": 0
    },
    {
      "timestamp": "2024-09-30T09:00:00",
      "open": 348.3,
      "high": 348.4,
      "low": 347.0,
      "close": 347.9,
      "volume": 94.591,
      "amount": 0
    },
    {
      "timestamp": "2024-09-30T09:05:00",
      "open": 347.8,
      "high": 348.2,
      "low": 347.0,
      "close": 347.2,
      "volume": 204.715,
      "amount": 0
    },
    {
      "timestamp": "2024-09-30T09:10:00",
      "open": 347.1,
      "high": 347.7,
      "low": 346.3,
      "close": 346.7,
      "volume": 75.246,
      "amount": 0
    },
    {
      "timestamp": "2024-09-30T09:15:00",
      "open": 346.7,
      "high": 347.4,
      "low": 345.4,
      "close": 347.3,
      "volume": 220.904,
      "amount": 0
    },
    {
      "timestamp": "2024-09-30T09:20:00",
      "open": 347.4,
      "high": 347.6,
      "low": 346.6,
      "close": 347.4,
      "volume": 145.324,
      "amount": 0
    },
    {
      "timestamp": "2024-09-30T09:25:00",
      "open": 347.6,
      "high": 348.1,
      "low": 347.6,
      "close": 347.7,
      "volume": 266.46,
      "amount": 0
    },
    {
      "timestamp": "2024-09-30T09:30:00",
      "open": 347.7,
      "high": 348.2,
      "low": 346.9,
      "close": 346.9,
      "volume": 46.065,
      "amount": 0
    },
    {
      "timestamp": "2024-09-30T09:35:00",
      "open": 346.8,
      "high": 347.0,
      "low": 346.2,
      "close": 346.4,
      "volume": 115.77,
      "amount": 0
    },
    {
      "timestamp": "2024-09-30T09:40:00",
      "open": 346.4,
      "high": 346.4,
      "low": 345.2,
      "close": 345.8,
      "volume": 216.929,
      "amount": 0
    },
    {
      "timestamp": "2024-09-30T09:45:00",
      "open": 345.9,
      "high": 346.1,
      "low": 343.9,
      "close": 344.6,
      "volume": 232.092,
      "amount": 0
    },
    {
      "timestamp": "2024-09-30T09:50:00",
      "open": 344.5,
      "high": 344.7,
      "low": 343.8,
      "close": 344.1,
      "volume": 141.371,
      "amount": 0
    },
    {
      "timestamp": "2024-09-30T09:55:00",
      "open": 344.1,
      "high": 344.1,
      "low": 342.2,
      "close": 342.2,
      "volume": 373.429,
      "amount": 0
    },
    {
      "timestamp": "2024-09-30T10:00:00",
      "open": 342.1,
      "high": 343.3,
      "low": 341.6,
      "close": 342.9,
      "volume": 249.804,
      "amount": 0
    },
    {
      "timestamp": "2024-09-30T10:05:00",
      "open": 343.0,
      "high": 343.6,
      "low": 340.6,
      "close": 341.1,
      "volume": 238.464,
      "amount": 0
    },
    {
      "timestamp": "2024-09-30T10:10:00",
      "open": 340.9,
      "high": 341.6,
      "low": 338.6,
      "close": 339.6,
      "volume": 989.306,
      "amount": 0
    },
    {
      "timestamp": "2024-09-30T10:15:00",
      "open": 339.6,
      "high": 341.8,
      "low": 339.2,
      "close": 341.2,
      "volume": 472.97,
      "amount": 0
    },
    {
      "timestamp": "2024-09-30T10:20:00",
      "open": 341.1,
      "high": 341.7,
      "low": 340.1,
      "close": 341.6,
      "volume": 241.204,
      "amount": 0
    },
    {
      "timestamp": "2024-09-30T10:25:00",
      "open": 341.7,
      "high": 342.4,
      "low": 341.4,
      "close": 341.9,
      "volume": 108.239,
      "amount": 0
    },
    {
      "timestamp": "2024-09-30T10:30:00",
      "open": 341.9,
      "high": 342.0,
      "low": 341.0,
      "close": 341.2,
      "volume": 41.487,
      "amount": 0
    },
    {
      "timestamp": "2024-09-30T10:35:00",
      "open": 341.2,
      "high": 341.6,
      "low": 340.8,
      "close": 341.1,
      "volume": 80.8,
      "amount": 0
    },
    {
      "timestamp": "2024-09-30T10:40:00",
      "open": 341.1,
      "high": 341.5,
      "low": 340.9,
      "close": 341.2,
      "volume": 23.351,
      "amount": 0
    },
    {
      "timestamp": "2024-09-30T10:45:00",
      "open": 341.1,
      "high": 341.8,
      "low": 340.5,
      "close": 341.8,
      "volume": 253.881,
      "amount": 0
    },
    {
      "timestamp": "2024-09-30T10:50:00",
      "open": 341.6,
      "high": 342.6,
      "low": 341.4,
      "close": 341.6,
      "volume": 265.534,
      "amount": 0
    },
    {
      "timestamp": "2024-09-30T10:55:00",
      "open": 341.5,
      "high": 342.6,
      "low": 341.5,
      "close": 342.6,
      "volume": 260.872,
      "amount": 0
    },
    {
      "timestamp": "2024-09-30T11:00:00",
      "open": 342.6,
      "high": 342.8,
      "low": 341.9,
      "close": 342.2,
      "volume": 199.335,
      "amount": 0
    },
    {
      "timestamp": "2024-09-30T11:05:00",
      "open": 342.1,
      "high": 342.8,
      "low": 341.2,
      "close": 342.7,
      "volume": 129.256,
      "amount": 0
    },
    {
      "timestamp": "2024-09-30T11:10:00",
      "open": 342.7,
      "high": 343.3,
      "low": 342.2,
      "close": 343.3,
      "volume": 90.602,
      "amount": 0
    },
    {
      "timestamp": "2024-09-30T11:15:00",
      "open": 343.1,
      "high": 343.5,
      "low": 342.9,
      "close": 343.5,
      "volume": 98.124,
      "amount": 0
    },
    {
      "timestamp": "2024-09-30T11:20:00",
      "open": 343.5,
      "high": 343.5,
      "low": 342.7,
      "close": 343.2,
      "volume": 298.909,
      "amount": 0
    },
    {
      "timestamp": "2024-09-30T11:25:00",
      "open": 343.2,
      "high": 343.9,
      "low": 343.1,
      "close": 343.9,
      "volume": 345.98,
      "amount": 0
    },
    {
      "timestamp": "2024-09-30T11:30:00",
      "open": 344.0,
      "high": 344.3,
      "low": 343.4,
      "close": 344.0,
      "volume": 94.481,
      "amount": 0
    },
    {
      "timestamp": "2024-09-30T11:35:00",
      "open": 344.0,
      "high": 344.1,
      "low": 343.3,
      "close": 343.7,
      "volume": 61.813,
      "amount": 0
    },
    {
      "timestamp": "2024-09-30T11:40:00",
      "open": 343.5,
      "high": 343.7,
      "low": 343.2,
      "close": 343.6,
      "volume": 55.894,
      "amount": 0
    },
    {
      "timestamp": "2024-09-30T11:45:00",
      "open": 343.5,
      "high": 343.8,
      "low": 342.5,
      "close": 342.5,
      "volume": 224.42,
      "amount": 0
    },
    {
      "timestamp": "2024-09-30T11:50:00",
      "open": 342.7,
      "high": 343.1,
      "low": 342.5,
      "close": 343.1,
      "volume": 95.252,
      "amount": 0
    },
    {
      "timestamp": "2024-09-30T11:55:00",
      "open": 343.0,
      "high": 344.5,
      "low": 343.0,
      "close": 343.9,
      "volume": 601.379,
      "amount": 0
    },
    {
      "timestamp": "2024-09-30T12:00:00",
      "open": 344.0,
      "high": 344.4,
      "low": 343.5,
      "close": 344.1,
      "volume": 71.782,
      "amount": 0
    },
    {
      "timestamp": "2024-09-30T12:05:00",
      "open": 344.1,
      "high": 344.4,
      "low": 343.7,
      "close": 344.4,
      "volume": 48.444,
      "amount": 0
    },
    {
      "timestamp": "2024-09-30T12:10:00",
      "open": 344.4,
      "high": 344.5,
      "low": 343.7,
      "close": 344.4,
      "volume": 70.129,
      "amount": 0
    },
    {
      "timestamp": "2024-09-30T12:15:00",
      "open": 344.4,
      "high": 344.5,
      "low": 343.7,
      "close": 343.8,
      "volume": 40.088,
      "amount": 0
    },
    {
      "timestamp": "2024-09-30T12:20:00",
      "open": 343.8,
      "high": 344.3,
      "low": 343.7,
      "close": 344.0,
      "volume": 32.27,
      "amount": 0
    },
    {
      "timestamp": "2024-09-30T12:25:00",
      "open": 344.0,
      "high": 344.1,
      "low": 343.6,
      "close": 343.9,
      "volume": 74.202,
      "amount": 0
    },
    {
      "timestamp": "2024-09-30T12:30:00",
      "open": 343.8,
      "high": 344.4,
      "low": 343.5,
      "close": 343.9,
      "volume": 127.508,
      "amount": 0
    },
    {
      "timestamp": "2024-09-30T12:35:00",
      "open": 343.8,
      "high": 344.4,
      "low": 343.6,
      "close": 344.1,
      "volume": 173.166,
      "amount": 0
    },
    {
      "timestamp": "2024-09-30T12:40:00",
      "open": 344.1,
      "high": 344.1,
      "low": 343.3,
      "close": 343.3,
      "volume": 74.342,
      "amount": 0
    },
    {
      "timestamp": "2024-09-30T12:45:00",
      "open": 343.4,
      "high": 344.4,
      "low": 343.4,
      "close": 344.2,
      "volume": 78.02,
      "amount": 0
    },
    {
      "timestamp": "2024-09-30T12:50:00",
      "open": 344.5,
      "high": 345.4,
      "low": 344.4,
      "close": 345.2,
      "volume": 187.004,
      "amount": 0
    },
    {
      "timestamp": "2024-09-30T12:55:00",
      "open": 345.1,
      "high": 345.3,
      "low": 344.8,
      "close": 345.2,
      "volume": 142.948,
      "amount": 0
    },
    {
      "timestamp": "2024-09-30T13:00:00",
      "open": 345.1,
      "high": 346.0,
      "low": 344.9,
      "close": 345.6,
      "volume": 104.205,
      "amount": 0
    },
    {
      "timestamp": "2024-09-30T13:05:00",
      "open": 345.6,
      "high": 345.7,
      "low": 344.8,
      "close": 345.4,
      "volume": 97.587,
      "amount": 0
    },
    {
      "timestamp": "2024-09-30T13:10:00",
      "open": 345.4,
      "high": 345.8,
      "low": 345.2,
      "close": 345.7,
      "volume": 74.658,
      "amount": 0
    },
    {
      "timestamp": "2024-09-30T13:15:00",
      "open": 345.7,
      "high": 346.0,
      "low": 345.2,
      "close": 345.5,
      "volume": 141.931,
      "amount": 0
    },
    {
      "timestamp": "2024-09-30T13:20:00",
      "open": 345.7,
      "high": 345.9,
      "low": 345.2,
      "close": 345.5,
      "volume": 77.217,
      "amount": 0
    },
    {
      "timestamp": "2024-09-30T13:25:00",
      "open": 345.5,
      "high": 345.6,
      "low": 344.6,
      "close": 344.8,
      "volume": 65.549,
      "amount": 0
    },
    {
      "timestamp": "2024-09-30T13:30:00",
      "open": 344.7,
      "high": 345.6,
      "low": 344.5,
      "close": 345.6,
      "volume": 38.706,
      "amount": 0
    },
    {
      "timestamp": "2024-09-30T13:35:00",
      "open": 345.6,
      "high": 346.0,
      "low": 345.0,
      "close": 345.0,
      "volume": 44.248,
      "amount": 0
    },
    {
      "timestamp": "2024-09-30T13:40:00",
      "open": 345.1,
      "high": 345.1,
      "low": 344.2,
      "close": 345.0,
      "volume": 228.234,
      "amount": 0
    },
    {
      "timestamp": "2024-09-30T13:45:00",
      "open": 345.0,
      "high": 345.5,
      "low": 344.8,
      "close": 344.9,
      "volume": 43.917,
      "amount": 0
    },
    {
      "timestamp": "2024-09-30T13:50:00",
      "open": 344.9,
      "high": 345.1,
      "low": 344.2,
      "close": 344.3,
      "volume": 90.842,
      "amount": 0
    },
    {
      "timestamp": "2024-09-30T13:55:00",
      "open": 344.2,
      "high": 344.4,
      "low": 343.6,
      "close": 343.6,
      "volume": 35.045,
      "amount": 0
    },
    {
      "timestamp": "2024-09-30T14:00:00",
      "open": 343.6,
      "high": 344.3,
      "low": 342.2,
      "close": 342.5,
      "volume": 170.414,
      "amount": 0
    },
    {
      "timestamp": "2024-09-30T14:05:00",
      "open": 342.4,
      "high": 342.8,
      "low": 341.3,
      "close": 342.2,
      "volume": 475.667,
      "amount": 0
    },
    {
      "timestamp": "2024-09-30T14:10:00",
      "open": 342.2,
      "high": 342.9,
      "low": 341.8,
      "close": 342.6,
      "volume": 49.75,
      "amount": 0
    },
    {
      "timestamp": "2024-09-30T14:15:00",
      "open": 342.6,
      "high": 342.8,
      "low": 341.5,
      "close": 341.5,
      "volume": 205.455,
      "amount": 0
    },
    {
      "timestamp": "2024-09-30T14:20:00",
      "open": 341.6,
      "high": 342.3,
      "low": 341.4,
      "close": 341.6,
      "volume": 114.635,
      "amount": 0
    },
    {
      "timestamp": "2024-09-30T14:25:00",
      "open": 341.6,
      "high": 342.8,
      "low": 341.5,
      "close": 342.7,
      "volume": 233.185,
      "amount": 0
    },
    {
      "timestamp": "2024-09-30T14:30:00",
      "open": 342.7,
      "high": 343.0,
      "low": 342.3,
      "close": 342.9,
      "volume": 53.325,
      "amount": 0
    },
    {
      "timestamp": "2024-09-30T14:35:00",
      "open": 343.0,
      "high": 343.7,
      "low": 342.9,
      "close": 343.6,
      "volume": 81.241,
      "amount": 0
    },
    {
      "timestamp": "2024-09-30T14:40:00",
      "open": 343.6,
      "high": 343.8,
      "low": 343.0,
      "close": 343.4,
      "volume": 56.364,
      "amount": 0
    },
    {
      "timestamp": "2024-09-30T14:45:00",
      "open": 343.3,
      "high": 343.7,
      "low": 342.5,
      "close": 342.9,
      "volume": 55.659,
      "amount": 0
    },
    {
      "timestamp": "2024-09-30T14:50:00",
      "open": 342.8,
      "high": 343.3,
      "low": 342.6,
      "close": 342.7,
      "volume": 61.589,
      "amount": 0
    },
    {
      "timestamp": "2024-09-30T14:55:00",
      "open": 342.6,
      "high": 343.1,
      "low": 342.4,
      "close": 342.5,
      "volume": 104.965,
      "amount": 0
    },
    {
      "timestamp": "2024-09-30T15:00:00",
      "open": 342.4,
      "high": 343.4,
      "low": 342.3,
      "close": 343.4,
      "volume": 87.071,
      "amount": 0
    },
    {
      "timestamp": "2024-09-30T15:05:00",
      "open": 343.3,
      "high": 343.4,
      "low": 341.8,
      "close": 341.9,
      "volume": 64.655,
      "amount": 0
    },
    {
      "timestamp": "2024-09-30T15:10:00",
      "open": 341.9,
      "high": 342.7,
      "low": 341.5,
      "close": 342.5,
      "volume": 113.05,
      "amount": 0
    },
    {
      "timestamp": "2024-09-30T15:15:00",
      "open": 342.5,
      "high": 343.5,
      "low": 342.5,
      "close": 343.3,
      "volume": 197.467,
      "amount": 0
    },
    {
      "timestamp": "2024-09-30T15:20:00",
      "open": 343.4,
      "high": 344.0,
      "low": 343.2,
      "close": 343.6,
      "volume": 87.985,
      "amount": 0
    },
    {
      "timestamp": "2024-09-30T15:25:00",
      "open": 343.5,
      "high": 343.9,
      "low": 343.3,
      "close": 343.5,
      "volume": 38.255,
      "amount": 0
    },
    {
      "timestamp": "2024-09-30T15:30:00",
      "open": 343.6,
      "high": 343.9,
      "low": 343.1,
      "close": 343.2,
      "volume": 63.602,
      "amount": 0
    },
    {
      "timestamp": "2024-09-30T15:35:00",
      "open": 343.2,
      "high": 343.2,
      "low": 342.2,
      "close": 342.4,
      "volume": 62.896,
      "amount": 0
    }
  ],
  "analysis": {
    "continuity": {
      "last_prediction": {
        "open": 352.1961364746094,
        "high": 352.50030517578125,
        "low": 352.1946105957031,
        "close": 352.4941711425781
      },
      "first_actual": {
        "open": 347.1,
        "high": 347.1,
        "low": 346.5,
        "close": 346.5
      },
      "gaps": {
        "open_gap": 5.096136474609352,
        "high_gap": 5.400305175781227,
        "low_gap": 5.694610595703125,
        "close_gap": 5.994171142578125
      },
      "gap_percentages": {
        "open_gap_pct": 1.4682041125351057,
        "high_gap_pct": 1.5558355447367407,
        "low_gap_pct": 1.6434662613861832,
        "close_gap_pct": 1.7299195216675685
      }
    }
  }
}

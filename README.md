

================================================================================
FILE: advanced_machines.py
SIZE: 3143
SHA256: 3EB025CCE82D2F79037402D0FF5C903A16C1565876F8685B74D200FA925DE686
================================================================================
# advanced_machines.py
import numpy as np
import pandas as pd
import urllib.request
import json
from hmmlearn import hmm

# ۱. ماشین HMM (تشخیص رژیم بازار)
def detect_market_regime(returns):
    if len(returns) < 50:
        return "unknown"
    
    # آموزش مدل با ۳ حالت (صعودی، نزولی، رِنج)
    model = hmm.GaussianHMM(n_components=3, covariance_type="full", n_iter=100)
    model.fit(returns.reshape(-1, 1))
    hidden_states = model.predict(returns.reshape(-1, 1))
    
    # تحلیل حالت آخر
    last_state = hidden_states[-1]
    means = model.means_.flatten()
    
    # پیدا کردن کدام حالت صعودی، نزولی یا رِنج است
    bull_state = np.argmax(means)
    bear_state = np.argmin(means)
    
    if last_state == bull_state:
        return "trending_bullish"
    elif last_state == bear_state:
        return "trending_bearish"
    else:
        return "choppy_range"

# ۲. ماشین همبستگی متقاطع (Cross-Asset)
def get_cross_asset_correlation(symbol="BTCUSDT"):
    try:
        # دریافت داده ETH
        url_eth = "https://fapi.binance.com/fapi/v1/klines?symbol=ETHUSDT&interval=15m&limit=50"
        req = urllib.request.Request(url_eth, headers={"User-Agent": "Mozilla/5.0"})
        with urllib.request.urlopen(req, timeout=5) as r:
            eth_data = json.loads(r.read().decode())
            eth_closes = [float(k[4]) for k in eth_data]
            
        # دریافت داده BTC
        url_btc = f"https://fapi.binance.com/fapi/v1/klines?symbol={symbol}&interval=15m&limit=50"
        req = urllib.request.Request(url_btc, headers={"User-Agent": "Mozilla/5.0"})
        with urllib.request.urlopen(req, timeout=5) as r:
            btc_data = json.loads(r.read().decode())
            btc_closes = [float(k[4]) for k in btc_data]
            
        # محاسبه همبستگی
        if len(eth_closes) == len(btc_closes):
            corr = np.corrcoef(eth_closes, btc_closes)[0, 1]
            return float(corr)
    except Exception as e:
        print(f"Error in correlation: {e}")
    return 0.0

# ۳. ماشین اوردربوک عمیق (Order Book Imbalance)
def get_order_book_imbalance(symbol="BTCUSDT"):
    try:
        url = f"https://fapi.binance.com/fapi/v1/depth?symbol={symbol}&limit=10"
        req = urllib.request.Request(url, headers={"User-Agent": "Mozilla/5.0"})
        with urllib.request.urlopen(req, timeout=5) as r:
            data = json.loads(r.read().decode())
            
        bids_vol = sum(float(b[1]) for b in data['bids'])
        asks_vol = sum(float(a[1]) for a in data['asks'])
        
        total_vol = bids_vol + asks_vol
        if total_vol == 0:
            return 0.0
            
        # اگر مثبت باشد، فشار خرید است. اگر منفی باشد، فشار فروش.
        imbalance = (bids_vol - asks_vol) / total_vol
        return float(imbalance)
    except Exception as e:
        print(f"Error in order book: {e}")
    return 0.0


================================================================================
FILE: analysis\models\logit_15m.json
SIZE: 1229
SHA256: 2FE8C2C9DD1132D3C2516FD3491D0B37754A38A6FDFF8CB5468BF858A5FA6C45
================================================================================
{"type": "logit_v3", "tf": "15m", "w": [0.29838601805875464, -0.25126469092047327, -0.18855953715434023, -0.0636695143656491, -1.332361506283189, 0.10651325440050523, 0.2718471290604002, 0.311887294615737, 0.8009624383731326, 1.5014705890932523, -0.08089396727384708, 0.15441075728637144, -2.0730224065179774, -2.2820426985928086, -0.3080224212007807, -0.016944459453887627, -0.16178096891807037, 0.28974698532110654, -0.16549414510289126], "b": 0.6778096173241228, "features": ["r1", "r3", "r8", "r20", "rng", "vr", "body", "ema_spread", "ema200_dist", "rsi", "macd_norm", "macd_trend", "bb_pos", "bb_width", "atr_norm", "upper_wick", "lower_wick", "body_ratio", "clv"], "metrics": {"rf_train_acc": 0.7335448118603777, "rf_test_acc": 0.5261296477267439, "n": 322334, "importances": [0.054827883675715845, 0.07692182339360534, 0.058972353580078796, 0.051991469437178896, 0.04802231187188851, 0.05494455772290722, 0.053667310956183045, 0.04963157153656788, 0.052384487280341445, 0.05945427585839117, 0.05180266616290309, 0.0023141436367576456, 0.06489369727473057, 0.04817251254731139, 0.04800522193507275, 0.05333200972742471, 0.052785387516749833, 0.04889473790912695, 0.06898157797706499], "logit_test_acc": 0.519940434640979}}


================================================================================
FILE: analysis\models\logit_1d.json
SIZE: 1222
SHA256: 483381A368A5D120B2363BBCCB08949A57DB2E103028DEB7B63628E8D6390776
================================================================================
{"type": "logit_v3", "tf": "1d", "w": [-0.5095620633756537, 1.7990090127526066, -0.43027911546115616, -1.9388449160036425, 0.004043957373301501, 0.9258982814930874, -0.5812230363937388, 1.2491075097129039, -0.2684952847634081, -0.3605229809481619, -0.42342941117564453, -0.09639959057877055, 0.8206100366971687, -1.090695122298017, -1.4352757960715479, 0.07838526581428457, 0.9046479257921605, 0.37494039057362555, -0.40023362158196363], "b": -1.3291513980550804, "features": ["r1", "r3", "r8", "r20", "rng", "vr", "body", "ema_spread", "ema200_dist", "rsi", "macd_norm", "macd_trend", "bb_pos", "bb_width", "atr_norm", "upper_wick", "lower_wick", "body_ratio", "clv"], "metrics": {"rf_train_acc": 0.9119273301737757, "rf_test_acc": 0.5007898894154819, "n": 3165, "importances": [0.051015298312643016, 0.05326850718359942, 0.05330194538989301, 0.0541730102439476, 0.05556719104540118, 0.05839895929389593, 0.05818934031766203, 0.05795221844664977, 0.05480298387848007, 0.05175352028749021, 0.052273533960096284, 0.003362182551043613, 0.054104050322536686, 0.05381510027070209, 0.05735207601235741, 0.06913457902902949, 0.049773664341712764, 0.04705252561252864, 0.06470931350033098], "logit_test_acc": 0.4802527646129542}}


================================================================================
FILE: analysis\models\logit_1h.json
SIZE: 1228
SHA256: B76D0F67DBCF9B2D12D7F34D1DBA424D612BBF81FC7A4FEDCE043FC0CF27FB51
================================================================================
{"type": "logit_v3", "tf": "1h", "w": [0.3877834853300228, 1.4849982873970116, 0.6959029853035599, 0.11569642217158212, 1.0895755665551552, 0.03996371118146678, 0.36508019224651306, -0.44233492261381224, -1.2421857699059373, -0.2894423221763153, -0.010259191422770975, -0.03400066357950574, -0.9657947563220707, 0.47318485673265476, 0.3114649021907668, 0.0605393705563739, 0.16549860835212016, -0.3924147722824214, -0.09734821511096858], "b": 0.22678033463396033, "features": ["r1", "r3", "r8", "r20", "rng", "vr", "body", "ema_spread", "ema200_dist", "rsi", "macd_norm", "macd_trend", "bb_pos", "bb_width", "atr_norm", "upper_wick", "lower_wick", "body_ratio", "clv"], "metrics": {"rf_train_acc": 0.8000372919806703, "rf_test_acc": 0.5251087632069609, "n": 80447, "importances": [0.059033444646234584, 0.07425420093452519, 0.05787917765506822, 0.05141644436826168, 0.049136421444212396, 0.05498295008988868, 0.05690211156473047, 0.050553141015267984, 0.05254952493718964, 0.052443436453295716, 0.051698075589207144, 0.0021821161754504983, 0.05727168025569972, 0.05025535683135932, 0.048904738397295165, 0.054966898034182136, 0.05233646585987288, 0.05287046928875856, 0.07036334645949999], "logit_test_acc": 0.5120571783716594}}


================================================================================
FILE: analysis\models\logit_1m.json
SIZE: 1231
SHA256: 1973BD4889823C5839012425138CBAC0756F8DB06B79467994FDD885C8034321
================================================================================
{"type": "logit_v3", "tf": "1m", "w": [0.050235481619656304, -0.06290081825862959, -0.1285239836944558, 0.06764319645488827, 0.09965653554413012, -0.5933731396046792, 0.05008350852573277, 0.10702046583299381, 0.3067477961624494, -0.9119578315896972, -0.01324728197774533, 0.022360871337359464, -0.3606144815555919, 0.23545247657675963, 0.038667746071040246, -0.0061318147347577045, 0.012138696022180028, 0.20114419378063414, 0.255366001107285], "b": 0.20044098845871072, "features": ["r1", "r3", "r8", "r20", "rng", "vr", "body", "ema_spread", "ema200_dist", "rsi", "macd_norm", "macd_trend", "bb_pos", "bb_width", "atr_norm", "upper_wick", "lower_wick", "body_ratio", "clv"], "metrics": {"rf_train_acc": 0.6265406867862986, "rf_test_acc": 0.5342382429784455, "n": 1224799, "importances": [0.060568786563397106, 0.0556544229655652, 0.051563070818441484, 0.05154691584504949, 0.06585205819812907, 0.051845681127003, 0.060704782692762194, 0.05215759368684453, 0.054051822100429865, 0.05374849472132647, 0.04949946184756391, 0.0016906330076154469, 0.051831565099121596, 0.056715543583871, 0.08845443565463976, 0.043341389316985585, 0.05080833274011124, 0.04578531769212093, 0.05417969233902216], "logit_test_acc": 0.5177580013063358}}


================================================================================
FILE: analysis\models\logit_30m.json
SIZE: 1231
SHA256: 7643A1C6E4416A42FD39293F2D59A495EE28EEA8C8115A0AC4BC9FC543E7E806
================================================================================
{"type": "logit_v3", "tf": "30m", "w": [-0.06899145762537193, -0.45460019128356044, 0.3832290765240045, -0.16064795804971502, -0.6345559341098527, 0.14600109943273426, -0.08394440032229754, 0.7347085376716657, 0.9971745439948083, -2.447285460904094, -0.019164937404286316, 0.011076229269292777, 0.8828861283585357, -0.8701140039636173, -0.11858008214776761, -0.0009482633114406408, -0.16642432740029126, -0.258056013323137, -0.45079370425935106], "b": -0.32495989540894266, "features": ["r1", "r3", "r8", "r20", "rng", "vr", "body", "ema_spread", "ema200_dist", "rsi", "macd_norm", "macd_trend", "bb_pos", "bb_width", "atr_norm", "upper_wick", "lower_wick", "body_ratio", "clv"], "metrics": {"rf_train_acc": 0.774189042371566, "rf_test_acc": 0.5227999379171193, "n": 161075, "importances": [0.05994398276201952, 0.07224709222987143, 0.05469205695041726, 0.05109877563444087, 0.04918302344574798, 0.05589760480425594, 0.0632952501740233, 0.04933075529427937, 0.05324037602847098, 0.054871039844567024, 0.05190179328730411, 0.0020681659282796015, 0.05902843128072042, 0.049673194142355624, 0.0493403849799236, 0.05418896893819777, 0.052733586820524224, 0.05305445005276527, 0.0642110674018357], "logit_test_acc": 0.5222101505509855}}


================================================================================
FILE: analysis\models\logit_3m.json
SIZE: 1239
SHA256: 651B0B48F4AE5C008D683AB3D71A798E8929A5DD211A2ABA7E14B23B7AF1496C
================================================================================
{"type": "logit_v3", "tf": "3m", "w": [-0.1325654887608259, -0.039206400707820686, 0.022401553810198586, -0.02924974190653083, -0.061165208437088156, -0.5391099859073836, -0.13247603124447765, 0.04773273687543283, 0.10580303369452682, -1.1408580052639203, -0.0026201968999006483, 0.11324108647769418, 0.5282831174012874, 0.04771076505497314, 0.017611717969009524, -0.021312917737250994, 0.02941285016131725, -0.7817450290535303, -0.36280180494191316], "b": 0.40803972416920986, "features": ["r1", "r3", "r8", "r20", "rng", "vr", "body", "ema_spread", "ema200_dist", "rsi", "macd_norm", "macd_trend", "bb_pos", "bb_width", "atr_norm", "upper_wick", "lower_wick", "body_ratio", "clv"], "metrics": {"rf_train_acc": 0.7322437239272389, "rf_test_acc": 0.5150071462601239, "n": 419799, "importances": [0.050941678774337244, 0.06308665848311405, 0.05906035109086795, 0.05680639027332769, 0.05651875386627267, 0.05874340931783529, 0.051393231812346146, 0.05676500782554584, 0.05851474430482367, 0.06135699495560806, 0.0562303529379923, 0.0016903838390895632, 0.059287589723950374, 0.05585620439084015, 0.05963138237406711, 0.04656739928781457, 0.04692629743421789, 0.051888397588451644, 0.04873477171949778], "logit_test_acc": 0.5077298713673177}}


================================================================================
FILE: analysis\models\logit_4h.json
SIZE: 1221
SHA256: CAB386AC39F074BD0FFE0FC2A1FFCE1B6889808A2C8EFD5B40B5D05F0D007885
================================================================================
{"type": "logit_v3", "tf": "4h", "w": [-0.028972611704650715, 0.23790427608952874, -1.8513778863801298, 0.9211612567179108, 1.8392740542310282, 0.9613388207449121, -0.030058732765765005, -0.2590267457347516, -1.2821109050349646, 1.181281863966196, -0.043455075479220076, 0.3498487877105043, -1.2702014945622593, 1.0891454385614043, 0.5914336144902793, 0.336228666708559, 0.016834302333072516, 0.482677231830825, -0.9104360142277365], "b": -0.44512484028469235, "features": ["r1", "r3", "r8", "r20", "rng", "vr", "body", "ema_spread", "ema200_dist", "rsi", "macd_norm", "macd_trend", "bb_pos", "bb_width", "atr_norm", "upper_wick", "lower_wick", "body_ratio", "clv"], "metrics": {"rf_train_acc": 0.8414367060884801, "rf_test_acc": 0.5320320320320321, "n": 19977, "importances": [0.06218382171879394, 0.06008353327404314, 0.054659563628855636, 0.05132893451281854, 0.050677392767307164, 0.05313355686614484, 0.05873458283697123, 0.05285919779058326, 0.05394076252368195, 0.050152943965649614, 0.052856521760573025, 0.0023119319742177656, 0.0579429608540738, 0.05140346826201339, 0.05196761087022114, 0.05520261904568011, 0.054524061224769216, 0.05111994164642209, 0.0749165944771801], "logit_test_acc": 0.5267767767767768}}


================================================================================
FILE: analysis\models\logit_5m.json
SIZE: 1229
SHA256: 23ACD2D83C6E5B7FFCA03058412B1A24B599643BD8F5FC9F34877EF159059CCA
================================================================================
{"type": "logit_v3", "tf": "5m", "w": [-0.08328357379862608, -0.2335207139104659, -0.16736538309311666, 0.04075539156366846, 0.10799428185838204, -0.30341702385603236, -0.08382480194827668, 0.03200833869004854, -0.03788632273485835, 1.8925502323179717, -0.01537513620700166, -0.12026553864282459, -1.2825944672296803, 0.17158741852004683, 0.0237898741566217, -0.02230895665676222, 0.09149004472815452, 0.7120051919653968, 0.1674051718208297], "b": 0.6175303230516378, "features": ["r1", "r3", "r8", "r20", "rng", "vr", "body", "ema_spread", "ema200_dist", "rsi", "macd_norm", "macd_trend", "bb_pos", "bb_width", "atr_norm", "upper_wick", "lower_wick", "body_ratio", "clv"], "metrics": {"rf_train_acc": 0.7267917067404321, "rf_test_acc": 0.5159480705097665, "n": 419799, "importances": [0.0502255252687428, 0.061286029220474394, 0.0628088439745921, 0.056904401967356855, 0.05263242495545831, 0.05572342320613871, 0.050972519711346476, 0.05519158305574411, 0.05796883552149061, 0.06741642946799899, 0.054958442964269334, 0.002307415903312738, 0.06741729185246693, 0.05225007174646247, 0.054923487126705646, 0.047932175832729816, 0.04803320861029067, 0.05171426159661597, 0.04933362801780303], "logit_test_acc": 0.4975107193901858}}


================================================================================
FILE: backtest_ohlc_15m.py
SIZE: 13549
SHA256: 44797DB7C41E201C6ABAC80957605D4388CCCFC60237C0C71E45F1FBA12670E1
================================================================================
#!/usr/bin/env python3
# -*- coding: utf-8 -*-
"""Leakage-aware OHLC walk-forward evaluator for 15-minute crypto candles.

Input: CSV, Parquet, JSONL or JSON. Required: timestamp/time/t, OHLC; volume and
symbol are optional. A file may contain one symbol or a `symbol` column.
"""
from __future__ import annotations
import argparse, json, math, sys, time
from dataclasses import asdict, dataclass
from pathlib import Path
from typing import Any
import numpy as np
import pandas as pd

TF_SECONDS = 900
PRICE_FIELDS = ("open", "high", "low", "close")
REQUIRED_FIELDS = ("timestamp",) + PRICE_FIELDS

@dataclass
class ForecastRecord:
    symbol: str
    origin_timestamp: int
    target_timestamp: int
    horizon_step: int
    field: str
    predicted: float
    actual: float
    origin_close: float
    model: str

def _timestamp_seconds(series: pd.Series) -> pd.Series:
    if pd.api.types.is_numeric_dtype(series):
        vals = pd.to_numeric(series, errors="coerce")
        median = vals.dropna().abs().median() if vals.notna().any() else 0
        if median > 1e11:
            vals = vals / 1000.0
        return vals.round().astype("Int64")
    dt = pd.to_datetime(series, utc=True, errors="coerce")
    return (dt.astype("int64") // 10**9).where(dt.notna(), pd.NA).astype("Int64")

def load_frame(path: Path) -> pd.DataFrame:
    suffix = path.suffix.lower()
    if suffix == ".csv": frame = pd.read_csv(path)
    elif suffix in (".parquet", ".pq"): frame = pd.read_parquet(path)
    elif suffix in (".jsonl", ".ndjson"): frame = pd.read_json(path, lines=True)
    elif suffix == ".json": frame = pd.read_json(path)
    else: raise ValueError(f"Unsupported input format: {path}")
    aliases = {"time":"timestamp", "t":"timestamp", "ts":"timestamp", "o":"open", "h":"high", "l":"low", "c":"close", "v":"volume"}
    frame = frame.rename(columns={c: aliases.get(str(c).lower(), str(c).lower()) for c in frame.columns})
    missing = [c for c in REQUIRED_FIELDS if c not in frame.columns]
    if missing: raise ValueError(f"{path}: missing columns {missing}")
    frame["timestamp"] = _timestamp_seconds(frame["timestamp"])
    for col in (*PRICE_FIELDS, "volume"):
        if col not in frame.columns: frame[col] = 0.0 if col == "volume" else np.nan
        frame[col] = pd.to_numeric(frame[col], errors="coerce")
    frame["volume"] = frame["volume"].where(np.isfinite(frame["volume"]) & (frame["volume"] >= 0), 0.0)
    if "symbol" not in frame.columns: frame["symbol"] = path.stem.split("_")[0].upper()
    frame = frame.dropna(subset=["timestamp", *PRICE_FIELDS]).copy()
    frame["timestamp"] = frame["timestamp"].astype("int64")
    return frame[["symbol", "timestamp", *PRICE_FIELDS, "volume"]]

def validate_and_prepare(frame: pd.DataFrame, symbol: str):
    x = frame[frame["symbol"].astype(str).str.upper() == symbol.upper()].copy()
    x = x.sort_values("timestamp", kind="stable")
    duplicates = int(x["timestamp"].duplicated(keep="last").sum())
    x = x.drop_duplicates("timestamp", keep="last").reset_index(drop=True)
    a = x[list(PRICE_FIELDS)].to_numpy(dtype=float)
    finite = np.isfinite(a).all(axis=1)
    positive = (a > 0).all(axis=1)
    high_ok = x.high.to_numpy() >= np.maximum(x.open.to_numpy(), x.close.to_numpy())
    low_ok = x.low.to_numpy() <= np.minimum(x.open.to_numpy(), x.close.to_numpy())
    valid = finite & positive & high_ok & low_ok & (x.high.to_numpy() >= x.low.to_numpy())
    invalid = int((~valid).sum())
    x = x.loc[valid].reset_index(drop=True)
    ts = x.timestamp.to_numpy(dtype=np.int64)
    diffs = np.diff(ts)
    diagnostics = {"rows_after_cleaning": int(len(x)), "duplicate_timestamps_removed": duplicates,
                   "invalid_ohlc_rows_removed": invalid,
                   "non_15m_intervals": int(np.sum(diffs != TF_SECONDS)) if len(diffs) else 0,
                   "strictly_increasing": bool(not np.any(diffs <= 0))}
    return x, diagnostics

class PersistencePredictor:
    """Naive reference model: predicts every future OHLC field at last known close."""
    name = "persistence_last_close"
    def predict(self, history: pd.DataFrame, horizon: int) -> pd.DataFrame:
        c = float(history.close.iloc[-1])
        return pd.DataFrame([{k:c for k in PRICE_FIELDS} for _ in range(horizon)])

class KronosPredictorAdapter:
    name = "kronos-small"
    def __init__(self, device="cpu", model_name="NeoQuasar/Kronos-small", tokenizer_name="NeoQuasar/Kronos-Tokenizer-base"):
        import torch
        from model import Kronos, KronosPredictor, KronosTokenizer
        self.torch = torch
        tokenizer = KronosTokenizer.from_pretrained(tokenizer_name)
        model = Kronos.from_pretrained(model_name)
        self.predictor = KronosPredictor(model, tokenizer, device=device, max_context=512)
    def predict(self, history: pd.DataFrame, horizon: int) -> pd.DataFrame:
        hist = history.tail(512).copy()
        x_ts = pd.to_datetime(hist.timestamp, unit="s", utc=True).dt.tz_localize(None)
        last_ts = int(hist.timestamp.iloc[-1])
        y_ts = pd.Series(pd.to_datetime([last_ts + TF_SECONDS*i for i in range(1,horizon+1)], unit="s", utc=True).tz_localize(None))
        model_input = hist[list(PRICE_FIELDS)+["volume"]].copy()
        model_input["volume"] = model_input.volume.fillna(0.0)
        with self.torch.inference_mode():
            pred = self.predictor.predict(df=model_input, x_timestamp=pd.Series(x_ts), y_timestamp=y_ts,
                pred_len=horizon, T=1.0, top_p=0.9, sample_count=1, verbose=False)
        return pred[list(PRICE_FIELDS)].reset_index(drop=True)

def _metric_pack(actual, predicted, scale):
    err = predicted - actual
    ae = np.abs(err)
    return {"samples":int(len(err)), "mae":float(np.mean(ae)),
            "rmse":float(np.sqrt(np.mean(err**2))),
            "mae_pct_of_origin_close":float(np.mean(ae)/max(scale,1e-12)*100),
            "smape_pct":float(np.mean(2*ae/np.maximum(np.abs(actual)+np.abs(predicted),1e-12))*100)}

def _candle_valid(row):
    o,h,l,c = (float(row[k]) for k in PRICE_FIELDS)
    return all(math.isfinite(v) and v>0 for v in (o,h,l,c)) and h>=max(o,c) and l<=min(o,c) and h>=l

def evaluate_symbol(frame, symbol, predictor, lookback=256, horizon=1, step=None, max_origins=None, output_dir=None):
    x, diagnostics = validate_and_prepare(frame, symbol)
    step = max(horizon, step or horizon)
    if len(x) < lookback+horizon:
        return {"ok":False,"symbol":symbol,"reason":"insufficient_data","required_rows":lookback+horizon,**diagnostics}
    origins = list(range(lookback, len(x)-horizon+1, step))
    if max_origins and len(origins)>max_origins:
        ix=np.linspace(0,len(origins)-1,max_origins,dtype=int)
        origins=[origins[i] for i in sorted(set(ix.tolist()))]
    records=[]; invalid_predictions=0; windows=0
    for origin in origins:
        hist=x.iloc[origin-lookback:origin].copy()
        hts=hist.timestamp.to_numpy(dtype=np.int64)
        if len(hts)!=lookback or np.any(np.diff(hts)!=TF_SECONDS): continue
        # The model is passed strictly pre-origin history; future rows are accessed only afterwards.
        pred=predictor.predict(hist,horizon)
        if len(pred)!=horizon or any(c not in pred.columns for c in PRICE_FIELDS):
            raise ValueError(f"{predictor.name}: expected {horizon} OHLC forecast rows")
        pred=pred.reset_index(drop=True)
        future=x.iloc[origin:origin+horizon].copy().reset_index(drop=True)
        expected_future_ts = np.asarray([int(hist.timestamp.iloc[-1]) + TF_SECONDS * (j + 1) for j in range(horizon)], dtype=np.int64)
        if not np.array_equal(future.timestamp.to_numpy(dtype=np.int64), expected_future_ts):
            continue
        origin_close=float(hist.close.iloc[-1]); origin_ts=int(hist.timestamp.iloc[-1])
        for j in range(horizon):
            p=pred.iloc[j]
            if not _candle_valid(p): invalid_predictions+=1
            actual=future.iloc[j]
            for field in PRICE_FIELDS:
                records.append(ForecastRecord(symbol.upper(),origin_ts,int(actual.timestamp),j+1,field,
                    float(p[field]),float(actual[field]),origin_close,predictor.name))
        windows+=1
    if not records:
        return {"ok":False,"symbol":symbol,"reason":"no_valid_walk_forward_windows","windows":0,**diagnostics}
    out=pd.DataFrame(asdict(r) for r in records)
    if output_dir:
        output_dir.mkdir(parents=True,exist_ok=True)
        out.to_csv(output_dir/f"{symbol.upper()}_15m_predictions.csv",index=False)
    metrics={}
    for field in PRICE_FIELDS:
        sub=out[out.field==field]
        actual_values=sub.actual.to_numpy(float); predicted_values=sub.predicted.to_numpy(float)
        finite=np.isfinite(actual_values)&np.isfinite(predicted_values)
        metrics[field]=_metric_pack(actual_values[finite],predicted_values[finite],float(sub.origin_close.median())) if finite.any() else {"samples":0,"mae":None,"rmse":None,"mae_pct_of_origin_close":None,"smape_pct":None}
    close=out[out.field=="close"]
    pclose=close.predicted.to_numpy(float); aclose=close.actual.to_numpy(float); origins_close=close.origin_close.to_numpy(float)
    finite_close=np.isfinite(pclose)&np.isfinite(aclose)&np.isfinite(origins_close)
    pdirection=np.sign(pclose[finite_close]-origins_close[finite_close])
    adirection=np.sign(aclose[finite_close]-origins_close[finite_close])
    nonneutral=(pdirection!=0)&(adirection!=0)
    return {"ok":True,"symbol":symbol.upper(),"model":predictor.name,"timeframe":"15m","lookback":lookback,
        "horizon":horizon,"step":step,"windows":windows,"forecast_candles":int(len(close)),
        "invalid_predicted_candles":invalid_predictions,"invalid_prediction_rate":invalid_predictions/max(windows*horizon,1),
        "directional_accuracy_close":float(np.mean(pdirection[nonneutral]==adirection[nonneutral])) if nonneutral.any() else None,
        "direction_samples":int(nonneutral.sum()),"ohlc_metrics":metrics,"data_diagnostics":diagnostics,
        "prediction_file":f"{symbol.upper()}_15m_predictions.csv" if output_dir else None,
        "limitations":["Result depends on the supplied historical dataset and model checkpoint.",
          "Historical walk-forward evaluation is not proof of future profitability.",
          "Run the persistence baseline on identical symbols, origins and horizon."]}

def discover_inputs(path):
    if path.is_file(): return [path]
    allowed={".csv",".parquet",".pq",".jsonl",".ndjson",".json"}
    return sorted(p for p in path.rglob("*") if p.is_file() and p.suffix.lower() in allowed
                  and not p.name.endswith("_15m_predictions.csv") and p.name != "summary.json")

def main():
    ap=argparse.ArgumentParser(description="15m leakage-aware OHLC walk-forward backtest")
    ap.add_argument("--input",required=True,help="CSV/Parquet/JSONL file or folder")
    ap.add_argument("--output",default="data/ohlc_backtest_15m")
    ap.add_argument("--predictor",choices=("kronos","persistence","both"),default="both")
    ap.add_argument("--device",default="cpu")
    ap.add_argument("--lookback",type=int,default=256)
    ap.add_argument("--horizon",type=int,default=1)
    ap.add_argument("--step",type=int,default=None)
    ap.add_argument("--max-origins",type=int,default=None)
    ap.add_argument("--symbols",default="",help="comma-separated symbol filter")
    a=ap.parse_args(); files=discover_inputs(Path(a.input))
    if not files: ap.error(f"No supported data files found under {a.input}")
    frames=[]
    for f in files:
        try: frames.append(load_frame(f))
        except Exception as e: print(f"[WARN] Skipping {f}: {e}",file=sys.stderr)
    if not frames: print("No readable input files.",file=sys.stderr); return 2
    data=pd.concat(frames,ignore_index=True)
    symbols=[s.strip().upper() for s in a.symbols.split(",") if s.strip()]
    if not symbols: symbols=sorted(data.symbol.dropna().astype(str).str.upper().unique().tolist())
    predictors=[]
    initialization_errors=[]
    if a.predictor in ("persistence","both"): predictors.append(PersistencePredictor())
    if a.predictor in ("kronos","both"):
        try:
            predictors.append(KronosPredictorAdapter(a.device))
        except Exception as exc:
            initialization_errors.append({"ok":False,"model":"kronos-small",
                "error":f"Kronos initialization failed: {type(exc).__name__}: {exc}"})
            print(initialization_errors[-1]["error"],file=sys.stderr)
    outdir=Path(a.output); results=list(initialization_errors)
    for predictor in predictors:
        for symbol in symbols:
            started=time.time()
            try:
                result=evaluate_symbol(data,symbol,predictor,a.lookback,a.horizon,a.step,a.max_origins,outdir)
                result["elapsed_seconds"]=round(time.time()-started,3)
            except Exception as e: result={"ok":False,"symbol":symbol,"model":predictor.name,"error":f"{type(e).__name__}: {e}"}
            results.append(result); print(json.dumps(result,ensure_ascii=False))
    report={"schema_version":1,"created_utc":pd.Timestamp.now(tz="UTC").isoformat(),"timeframe":"15m",
        "predictors":[p.name for p in predictors],"input_files":[str(p) for p in files],"symbols_requested":symbols,"results":results}
    outdir.mkdir(parents=True,exist_ok=True)
    (outdir/"summary.json").write_text(json.dumps(report,ensure_ascii=False,indent=2),encoding="utf-8")
    return 0 if any(r.get("ok") for r in results) else 3

if __name__=="__main__": raise SystemExit(main())



================================================================================
FILE: bayesian_regime.py
SIZE: 5025
SHA256: 3488AF222C666748C882834B2D79FA0326A171D52DE836E96DADDA8EDBB3F37B
================================================================================
# bayesian_regime.py
import numpy as np
import pandas as pd
import urllib.request
import json

# ═══════════════════════════════════════════
# ۱. تشخیص نقطه تغییر بیزی (Bayesian Change Point Detection)
# ═══════════════════════════════════════════
def detect_regime_bayesian(returns, hazard_rate=0.01):
    """
    تشخیص نقطه تغییر در بازده‌ها با استفاده از مدل بیزی ساده.
    hazard_rate: احتمال تغییر رژیم در هر گام (پیش‌فرض ۱٪)
    
    Returns:
        dict: {
            "regime": "bullish" | "bearish" | "range",
            "uncertainty": 0.0 - 1.0,
            "change_probability": 0.0 - 1.0,
            "run_length": int
        }
    """
    if len(returns) < 20:
        return {
            "regime": "unknown",
            "uncertainty": 1.0,
            "change_probability": 0.5,
            "run_length": 0
        }
    
    n = len(returns)
    
    # محاسبه میانگین و انحراف معیار متحرک
    window = min(20, n)
    recent = returns[-window:]
    mean_ret = np.mean(recent)
    std_ret = np.std(recent) + 1e-9
    
    # مدل ساده بیزی: احتمال اینکه میانگین بازده در ۵ گام اخیر تغییر کرده باشد
    if n >= 40:
        prev_window = returns[-2*window:-window]
        prev_mean = np.mean(prev_window)
        prev_std = np.std(prev_window) + 1e-9
        
        # محاسبه z-score برای تغییر میانگین
        z_score = abs(mean_ret - prev_mean) / (np.sqrt(std_ret**2 + prev_std**2) + 1e-9)
        
        # احتمال تغییر (با استفاده از تابع لاجستیک)
        change_prob = 1 / (1 + np.exp(-(z_score - 1.5) * 2))
    else:
        change_prob = 0.3
    
    # تشخیص رژیم بر اساس میانگین بازده
    # اگر میانگین بازده مثبت و قابل توجه باشد → صعودی
    # اگر میانگین بازده منفی و قابل توجه باشد → نزولی
    # در غیر این صورت → رِنج
    threshold = 0.0005  # ۰.۰۵٪
    if mean_ret > threshold and change_prob < 0.6:
        regime = "bullish"
    elif mean_ret < -threshold and change_prob < 0.6:
        regime = "bearish"
    else:
        regime = "range"
    
    # عدم قطعیت = هرچه تغییر احتمال بیشتر باشد، عدم قطعیت بیشتر است
    uncertainty = float(change_prob)
    
    # طول روند فعلی (تخمینی)
    run_length = 0
    for i in range(len(returns) - 1, 0, -1):
        if (regime == "bullish" and returns[i] > 0) or \
           (regime == "bearish" and returns[i] < 0) or \
           (regime == "range" and abs(returns[i]) < threshold):
            run_length += 1
        else:
            break
    
    return {
        "regime": regime,
        "uncertainty": round(uncertainty, 3),
        "change_probability": round(change_prob, 3),
        "run_length": int(run_length)
    }

# ═══════════════════════════════════════════
# ۲. دریافت داده و تشخیص رژیم
# ═══════════════════════════════════════════
def get_regime_state(symbol="BTCUSDT", interval="15m", limit=100):
    """دریافت داده و تشخیص رژیم فعلی"""
    try:
        url = f"https://fapi.binance.com/fapi/v1/klines?symbol={symbol}&interval={interval}&limit={limit}"
        req = urllib.request.Request(url, headers={"User-Agent": "Mozilla/5.0"})
        with urllib.request.urlopen(req, timeout=10) as r:
            data = json.loads(r.read().decode())
        
        closes = np.array([float(k[4]) for k in data])
        returns = np.diff(np.log(closes))
        
        result = detect_regime_bayesian(returns)
        result["ok"] = True
        result["price"] = float(closes[-1])
        result["at"] = int(pd.Timestamp.now().timestamp() * 1000)
        return result
    except Exception as e:
        print(f"❌ Bayesian regime error: {e}", flush=True)
        return {
            "ok": False,
            "regime": "unknown",
            "uncertainty": 1.0,
            "error": str(e)
        }

# ═══════════════════════════════════════════
# ۳. تست مستقیم
# ═══════════════════════════════════════════
if __name__ == "__main__":
    print(json.dumps(get_regime_state(), indent=2, ensure_ascii=False))


================================================================================
FILE: bookt\book.py
SIZE: 5283
SHA256: 5B05FB8351490D237026DB76DBB4698BD5B850BDE7F24B22ECEBB6E7B3CF6FFF
================================================================================
#!/usr/bin/env python3
# -*- coding: utf-8 -*-
"""
bookt/book.py — موتور تجربه ربات (از نتایج تاریخی)
خروجی: results/summary.txt + data/research/bookt-experience.json (اگر از ریشه ترمینال اجرا شود)

اجرا:
  cd bookt
  py book.py
"""
from __future__ import annotations

import csv
import json
from collections import Counter, defaultdict
from pathlib import Path

ROOT = Path(__file__).resolve().parent
RESULTS = ROOT / "results"
DECISIONS = RESULTS / "decisions.csv"
STRONG = RESULTS / "strong_signals.csv"
SUMMARY = RESULTS / "summary.txt"
# مسیر اختیاری برای ترمینال وب
WEB_EXP = ROOT.parent / "data" / "research" / "bookt-experience.json"


def load_csv(path: Path):
    if not path.exists():
        return []
    with path.open(encoding="utf-8-sig", newline="") as f:
        return list(csv.DictReader(f))


def build_experience(rows, strong):
    n = max(1, len(rows))
    dec_c = Counter(r.get("decision") or "UNKNOWN" for r in rows)
    pat_stats = {}
    for p in set((r.get("pattern") or "NONE") for r in rows):
        subset = [r for r in rows if (r.get("pattern") or "NONE") == p]
        c = Counter(r["decision"] for r in subset)
        tot = len(subset) or 1
        pat_stats[p] = {
            "n": tot,
            "avoid_pct": round(c.get("AVOID", 0) / tot, 3),
            "long_bias": round(
                (c.get("LONG", 0) + c.get("STRONG_LONG", 0) * 2
                 - c.get("SHORT", 0) - c.get("STRONG_SHORT", 0) * 2) / tot, 3),
            "strong_long": c.get("STRONG_LONG", 0),
            "strong_short": c.get("STRONG_SHORT", 0),
            "hint": None,
        }
    for k, h in {
        "EveningStar": "bearish_bias",
        "MorningStar": "bullish_bias",
        "BearEngulf": "bearish_bias",
        "BullEngulf": "bullish_bias",
        "Hammer": "bullish_bias",
        "ShootingStar": "bearish_bias",
        "HighWave": "caution_high_noise",
    }.items():
        if k in pat_stats:
            pat_stats[k]["hint"] = h

    reg_stats = {}
    for reg in set(r.get("regime") or "unknown" for r in rows):
        subset = [r for r in rows if (r.get("regime") or "unknown") == reg]
        c = Counter(r["decision"] for r in subset)
        tot = len(subset) or 1
        reg_stats[reg] = {
            "n": tot,
            "avoid_pct": round(c.get("AVOID", 0) / tot, 3),
            "trade_pct": round(1 - c.get("AVOID", 0) / tot, 3),
        }

    rules = [
        {"id": "evening_star", "when": "pattern=EveningStar", "action": "prefer_short", "weight": 0.35},
        {"id": "morning_star", "when": "pattern=MorningStar", "action": "prefer_long", "weight": 0.35},
        {"id": "bear_engulf", "when": "pattern=BearEngulf", "action": "prefer_short", "weight": 0.30},
        {"id": "bull_engulf", "when": "pattern=BullEngulf", "action": "prefer_long", "weight": 0.30},
        {"id": "highwave_noise", "when": "pattern=HighWave", "action": "raise_threshold", "weight": 0.15},
        {"id": "range_caution", "when": "regime=range", "action": "raise_threshold", "weight": 0.10},
        {"id": "trend_allow", "when": "regime=trend", "action": "follow_trend", "weight": 0.20},
        {"id": "default_avoid", "when": "weak_score", "action": "hold", "weight": 0.25},
    ]

    return {
        "version": 1,
        "source": "bookt/results",
        "samples": len(rows),
        "strong_samples": len(strong),
        "distribution": {k: round(v / n, 4) for k, v in dec_c.items()},
        "patterns": pat_stats,
        "regimes": reg_stats,
        "rules": rules,
        "lessons": [
            "ربات bookt بیشتر AVOID می‌دهد — کیفیت > کمیت",
            "EveningStar → بایاس فروش",
            "MorningStar → بایاس خرید",
            "HighWave نویز زیاد — آستانه بالاتر",
            "regime=range محتاط؛ trend دنبال‌کننده",
            "فقط STRONG برای سایز بزرگ",
        ],
    }


def write_summary(rows):
    c = Counter(r.get("decision") or "UNKNOWN" for r in rows)
    n = max(1, len(rows))
    lines = ["===== خلاصه (با پیش‌بینی نوسان) ====="]
    for k in ("STRONG_LONG", "STRONG_SHORT", "LONG", "SHORT", "AVOID", "FLAT"):
        lines.append(f"{k:14s}:  {100 * c.get(k, 0) / n:6.2f} %")
    RESULTS.mkdir(parents=True, exist_ok=True)
    SUMMARY.write_text("\n".join(lines) + "\n", encoding="utf-8")
    print("\n".join(lines))


def main():
    rows = load_csv(DECISIONS)
    strong = load_csv(STRONG)
    if not rows:
        print("decisions.csv پیدا نشد در", DECISIONS)
        return 1
    write_summary(rows)
    exp = build_experience(rows, strong)
    RESULTS.mkdir(parents=True, exist_ok=True)
    (RESULTS / "bookt-experience.json").write_text(
        json.dumps(exp, ensure_ascii=False, indent=2), encoding="utf-8"
    )
    if WEB_EXP.parent.exists():
        WEB_EXP.parent.mkdir(parents=True, exist_ok=True)
        WEB_EXP.write_text(json.dumps(exp, ensure_ascii=False, indent=2), encoding="utf-8")
        print("web experience ->", WEB_EXP)
    print("OK · samples=", len(rows), "strong=", len(strong))
    return 0


if __name__ == "__main__":
    raise SystemExit(main())



================================================================================
FILE: brain\__init__.py
SIZE: 38
SHA256: 00F9AD1B73EBEB4FE8DFC15FCE837FF60DCD9C605B41B48007A9B46586DC2239
================================================================================
# BitKing Pro · Python brain package



================================================================================
FILE: brain\bookt_trainer.py
SIZE: 4136
SHA256: 358B7B1510A6F7E878E567670FCF135F7F7C37092D13ED3736DAB9637CB829D0
================================================================================
# -*- coding: utf-8 -*-
"""Bookt Trainer — بازآموزی مدل تجربه در پایتون"""
from __future__ import annotations
import json
import time
import shutil
from pathlib import Path
from brain.data_store import deep_fetch
from brain.core import walk_forward

ROOT = Path(__file__).resolve().parent.parent
BOOKT_EXP = ROOT / "data" / "research" / "bookt-experience.json"
TRAIN_KEY = ROOT / "data" / "research" / "bookt_train_state.json"

def load_state() -> dict:
    if TRAIN_KEY.exists():
        try:
            return json.loads(TRAIN_KEY.read_text(encoding="utf-8"))
        except Exception:
            pass
    return {"last_acc": 0, "last_tf": None, "last_train": 0, "retrain_count": 0}

def save_state(state: dict):
    TRAIN_KEY.parent.mkdir(parents=True, exist_ok=True)
    TRAIN_KEY.write_text(json.dumps(state, ensure_ascii=False, indent=2), encoding="utf-8")

def retrain_bookt(symbol: str, tf: str = '15m', limit: int = 1000) -> dict:
    candles = deep_fetch(symbol, tf, limit)
    if len(candles) < 200:
        return {"ok": False, "error": f"not enough data: {len(candles)} < 200"}
    
    wf = walk_forward(candles, train=120, test=20, step=1)
    new_acc = wf.get("acc", 0)
    new_n = wf.get("trades", wf.get("n", 0))
    new_net = float(wf.get("net_return") or 0.0)
    new_dd = float(wf.get("max_drawdown") or 0.0)
    
    state = load_state()
    prev_acc = state.get("last_acc", 0)
    prev_net = float(state.get("last_net_return") or 0.0)
    prev_score = prev_net - 0.5 * float(state.get("last_max_drawdown") or 0.0)
    new_score = new_net - 0.5 * new_dd
    
    if new_n < 30:
        return {"ok": True, "promoted": False, "new_acc": new_acc,
                "new_net_return": new_net, "samples": new_n,
                "reason": "insufficient OOS trades"}
    if prev_acc > 0 and new_score <= prev_score + 0.001:
        return {
            "ok": True,
            "promoted": False,
            "new_acc": new_acc,
            "prev_acc": prev_acc,
            "new_net_return": new_net,
            "prev_net_return": prev_net,
            "samples": new_n,
            "reason": f"risk-adjusted OOS score not improved: {new_score:.5f} <= {prev_score:.5f}",
        }

    if BOOKT_EXP.exists():
        stamp = time.strftime("%Y%m%dT%H%M%SZ", time.gmtime())
        backup = BOOKT_EXP.with_name(BOOKT_EXP.name + "." + stamp + ".bak")
        shutil.copy2(BOOKT_EXP, backup)
    
    state["last_acc"] = new_acc
    state["last_net_return"] = new_net
    state["last_max_drawdown"] = new_dd
    state["last_score"] = new_score
    state["last_tf"] = tf
    state["last_train"] = int(time.time() * 1000)
    state["retrain_count"] = state.get("retrain_count", 0) + 1
    save_state(state)
    
    if BOOKT_EXP.exists():
        try:
            exp = json.loads(BOOKT_EXP.read_text(encoding="utf-8"))
            if "train_report" not in exp:
                exp["train_report"] = {}
            exp["train_report"][tf] = {
                "test_acc": new_acc,
                "net_return": new_net,
                "max_drawdown": new_dd,
                "score": new_score,
                "n": new_n,
                "retrained_at": time.strftime("%Y-%m-%dT%H:%M:%SZ", time.gmtime()),
            }
            exp.setdefault("version_history", []).append({
                "tf": tf, "score": new_score, "net_return": new_net,
                "max_drawdown": new_dd, "at": int(time.time() * 1000),
            })
            tmp = BOOKT_EXP.with_suffix(BOOKT_EXP.suffix + ".tmp")
            tmp.write_text(json.dumps(exp, ensure_ascii=False, indent=2), encoding="utf-8")
            tmp.replace(BOOKT_EXP)
        except Exception as e:
            return {"ok": False, "error": f"failed to update experience: {e}"}
    
    return {
        "ok": True,
        "promoted": True,
        "new_acc": new_acc,
        "new_net_return": new_net,
        "new_max_drawdown": new_dd,
        "new_score": new_score,
        "prev_acc": prev_acc,
        "samples": new_n,
        "retrain_count": state["retrain_count"],
    }



================================================================================
FILE: brain\bt_scanner.py
SIZE: 2145
SHA256: 061815EA8B58469937E1DD1869C8EACF5E083DEF62485C8241FF6EF7DE41CA6E
================================================================================
# -*- coding: utf-8 -*-
"""BT SCAN — اجرای Walk-Forward روی همه TFها در پایتون"""
from __future__ import annotations
from brain.data_store import deep_fetch
from brain.core import analyze_tf

SCAN_TFS = ['30m', '15m', '1h', '5m', '4h', '3m', '1d', '1m']
MIN_SAMPLES = {
    '1m': 80, '3m': 60, '5m': 50,
    '15m': 40, '30m': 40, '1h': 30, '4h': 30, '1d': 30
}

def run_bt_scan(symbol: str, limit: int = 500) -> dict:
    results = {}
    for tf in SCAN_TFS:
        try:
            r = analyze_tf(symbol, tf, limit)
            wf = r.get("walkforward", {})
            acc = wf.get("acc")
            samples = wf.get("n", 0)
            results[tf] = {
                "acc": acc,
                "samples": samples,
                "trades": wf.get("trades", samples),
                "net_return": wf.get("net_return", 0.0),
                "max_drawdown": wf.get("max_drawdown", 0.0),
                "profit_factor": wf.get("profit_factor", 0.0),
                "signal": r.get("signal", {}).get("side"),
                "conf": r.get("signal", {}).get("conf"),
            }
        except Exception as e:
            results[tf] = {"error": str(e), "acc": None, "samples": 0}
    
    best = None
    best_score = float("-inf")
    for tf, r in results.items():
        net = float(r.get("net_return") or 0.0)
        dd = float(r.get("max_drawdown") or 0.0)
        samples = r.get("trades", r.get("samples", 0))
        min_s = MIN_SAMPLES.get(tf, 20)
        # risk-adjusted OOS score; negative/under-sampled strategies are rejected
        candidate_score = net - dd * 0.5
        if samples >= min_s and net > 0 and candidate_score > best_score:
                best_score = candidate_score
                best = tf
    
    return {
        "ok": True,
        "results": results,
        "best_tf": best,
        "best_acc": results.get(best, {}).get("acc", 0.0) if best else 0.0,
        "best_net_return": results.get(best, {}).get("net_return", 0.0) if best else 0.0,
        "best_score": round(best_score, 6) if best else None,
        "scanned": len(SCAN_TFS),
    }



================================================================================
FILE: brain\core.py
SIZE: 8453
SHA256: EC371590E4F28163A2D499FAD6EE5D3AFA1A5F1AB2F88F47E1A10607C1C108F8
================================================================================
# -*- coding: utf-8 -*-
"""مغز اصلی v2 — داده عمیق + ensemble + multi-TF + walk-forward قوی‌تر."""
from __future__ import annotations

import time
from typing import Any

from brain.data_store import cache_stats, deep_fetch, load_cached, growth_status
from brain.engines import ensemble

FEE_RT = 0.0015
TF_WEIGHTS = {
    "1m": 0.05, "3m": 0.08, "5m": 0.12, "15m": 0.22,
    "30m": 0.22, "1h": 0.18, "4h": 0.08, "1d": 0.05,
}


def detect_regime(candles: list[dict]) -> str:
    if len(candles) < 40:
        return "unknown"
    closes = [c["c"] for c in candles[-40:]]
    rets = [(closes[i] - closes[i - 1]) / max(closes[i - 1], 1e-12) for i in range(1, len(closes))]
    mean = sum(rets) / len(rets)
    var = sum((x - mean) ** 2 for x in rets) / len(rets)
    vol = var ** 0.5
    trend = (closes[-1] - closes[0]) / max(closes[0], 1e-12)
    if vol > 0.012:
        return "volatile"
    if abs(trend) < 0.008:
        return "range"
    return "bull" if trend > 0 else "bear"


def walk_forward(candles: list[dict], train: int = 120, test: int = 20,
                 step: int = 1, min_score: float = 0.15,
                 only_strong: bool = False, costs: float = FEE_RT,
                 slippage: float = 0.0003, strategy: dict | None = None) -> dict[str, Any]:
    """بک‌تست OOS رویدادمحور؛ سیگنال فقط از کندل‌های بسته‌شده ساخته می‌شود.

    ورود در open کندل بعدی و خروج در close همان کندل است. کارمزد و
    اسلیپیج از بازده کم می‌شوند و علاوه بر accuracy، سود خالص و drawdown گزارش می‌شود.
    """
    n = len(candles)
    if n < train + max(5, test):
        return {"ok": False, "message": "data_short", "acc": 0, "n": 0, "trades": 0}
    returns: list[float] = []
    start, end = train, min(n, train + test)
    while start < n:
        for i in range(start, end):
            history = candles[max(0, i - train):i]
            if len(history) < 55:
                continue
            regime = detect_regime(history)
            sig = ensemble(history, regime, strategy)
            score = float(sig.get("score") or 0.0)
            side = 1 if score >= min_score else (-1 if score <= -min_score else 0)
            if only_strong and not sig.get("strong"):
                side = 0
            bar = candles[i]
            entry = float(bar.get("o", bar.get("open", 0)) or 0)
            exit_px = float(bar.get("c", bar.get("close", 0)) or 0)
            if side == 0 or entry <= 0 or exit_px <= 0:
                continue
            gross = side * (exit_px - entry) / entry
            returns.append(gross - costs - slippage)
        if end >= n:
            break
        start = end
        end = min(n, start + test)
    if not returns:
        return {"ok": True, "acc": 0.0, "hits": 0, "n": 0, "trades": 0,
                "net_return": 0.0, "max_drawdown": 0.0, "profit_factor": 0.0,
                "message": "OOS no eligible trades"}
    hits = sum(1 for r in returns if r > 0)
    equity = peak = 1.0
    max_dd = 0.0
    for r in returns:
        equity *= 1.0 + r
        peak = max(peak, equity)
        max_dd = max(max_dd, (peak - equity) / peak)
    gains = sum(r for r in returns if r > 0)
    losses = -sum(r for r in returns if r < 0)
    pf = gains / losses if losses > 0 else (float("inf") if gains > 0 else 0.0)
    acc = hits / len(returns)
    return {
        "ok": True, "acc": round(acc, 4), "hits": hits, "n": len(returns),
        "trades": len(returns), "net_return": round(equity - 1.0, 6),
        "max_drawdown": round(max_dd, 6),
        "profit_factor": round(pf, 4) if pf != float("inf") else "inf",
        "avg_trade": round(sum(returns) / len(returns), 6),
        "costs": costs, "slippage": slippage,
        "message": f"OOS net={(equity-1)*100:.2f}% · trades={len(returns)} · acc={acc*100:.1f}%",
    }


def analyze_tf(symbol: str, interval: str, limit: int = 5000) -> dict[str, Any]:
    candles = deep_fetch(symbol, interval, limit)
    if len(candles) < 80:
        candles = load_cached(symbol, interval, limit) or candles
    regime = detect_regime(candles)
    sig = ensemble(candles, regime)
    sig["regime"] = regime
    sig["price"] = candles[-1]["c"] if candles else None
    sig["reason"] = f"ensemble-{sig.get('n_engines', 0)} · {regime}"
    wf = walk_forward(candles)
    pf = wf.get("profit_factor", 0)
    try:
        pf_ok = float(pf) > 1.0
    except (TypeError, ValueError):
        pf_ok = pf == "inf"
    sig["tradable"] = bool(wf.get("trades", 0) >= 30 and
                            float(wf.get("net_return", 0) or 0) > 0 and pf_ok)
    if not sig["tradable"] and wf.get("trades", 0) >= 30:
        sig["side"] = "NO_TRADE"
        sig["strong"] = False
        sig["reason"] += " · OOS gate blocked"
    return {
        "tf": interval,
        "bars": len(candles),
        "signal": sig,
        "walkforward": wf,
    }


def multi_tf_analyze(symbol: str = "BTCUSDT", primary: str = "15m",
                     extra: list[str] | None = None, limit: int = 3000) -> dict[str, Any]:
    """تحلیل چند تایم‌فریم و رأی وزنی."""
    t0 = time.time()
    tfs = [primary]
    for x in (extra or ["5m", "30m", "1h"]):
        if x not in tfs:
            tfs.append(x)

    results = {}
    score_sum = 0.0
    w_sum = 0.0
    for tf in tfs:
        try:
            # TF کوچکتر → داده بیشتر برای همان «عمق زمانی» تقریبی
            lim = limit if tf in ("15m", "30m", "1h", "4h", "1d") else min(8000, limit * 2)
            r = analyze_tf(symbol, tf, lim)
            results[tf] = r
            sc = float(r["signal"].get("score") or 0)
            w = TF_WEIGHTS.get(tf, 0.1)
            score_sum += sc * w
            w_sum += w
        except Exception as e:
            results[tf] = {"error": str(e)}

    score = score_sum / w_sum if w_sum else 0.0
    conf = int(min(94, max(10, abs(score) * 55 + 44)))
    strong = abs(score) >= 0.36 and conf >= 62
    if score > 0.12:
        side = "STRONG_BUY" if strong else "BUY"
    elif score < -0.12:
        side = "STRONG_SELL" if strong else "SELL"
    else:
        side = "NO_TRADE"
        conf = min(conf, 50)

    primary_r = results.get(primary) or {}
    primary_gate = (primary_r.get("signal") or {}).get("tradable")
    if primary_gate is False:
        side = "NO_TRADE"
        strong = False
        conf = min(conf, 50)
    return {
        "ok": True,
        "symbol": symbol,
        "tf": primary,
        "bars": primary_r.get("bars", 0),
        "signal": {
            "side": side,
            "conf": conf,
            "strong": strong,
            "score": round(score, 4),
            "regime": (primary_r.get("signal") or {}).get("regime", "unknown"),
            "reason": "multi-TF ensemble",
            "tradable": primary_gate is True,
            "engines": (primary_r.get("signal") or {}).get("engines"),
        },
        "walkforward": primary_r.get("walkforward"),
        "multi": {k: {
            "side": (v.get("signal") or {}).get("side"),
            "conf": (v.get("signal") or {}).get("conf"),
            "bars": v.get("bars"),
            "acc": (v.get("walkforward") or {}).get("acc"),
        } for k, v in results.items() if isinstance(v, dict) and "signal" in v},
        "cache": cache_stats(),
        "growth": growth_status(),
        "ms": int((time.time() - t0) * 1000),
        "source": "python-brain-v2",
        "ts": int(time.time() * 1000),
    }


def analyze(symbol: str = "BTCUSDT", interval: str = "15m", limit: int = 5000) -> dict[str, Any]:
    """API سازگار با قبل + multi-TF."""
    return multi_tf_analyze(symbol, primary=interval, limit=max(500, limit))


def bulk_seed(symbol: str = "BTCUSDT", tfs: list[str] | None = None, per_tf: int = 8000) -> dict:
    """پر کردن کش برای چند TF — نزدیک‌شدن به حجم داده بزرگ."""
    tfs = tfs or ["1m", "5m", "15m", "30m", "1h"]
    out = {}
    for tf in tfs:
        try:
            rows = deep_fetch(symbol, tf, per_tf)
            out[tf] = len(rows)
        except Exception as e:
            out[tf] = f"err:{e}"
    st = cache_stats()
    return {"seeded": out, "cache": st, "note": "مجموع bars در کش؛ ۱۰M نیاز به دانلود چندروزه/چند‌نماد دارد"}



================================================================================
FILE: brain\data_store.py
SIZE: 25217
SHA256: F229E3023B2595C81A4B47A38D08C261C02293C64A626A70954B911669C5E3CC
================================================================================
# -*- coding: utf-8 -*-
"""کش کندل + چندمنبع صرافی (نوبیتکس اولویت اول، سپس والکس/Bybit/OKX)."""
from __future__ import annotations

import json
import time
import urllib.request
from pathlib import Path

ROOT = Path(__file__).resolve().parent.parent
CACHE = ROOT / "data" / "brain_cache"
CACHE.mkdir(parents=True, exist_ok=True)

MAX_BARS_PER_TF = 20000
PAGE = 1000
GROWTH_FILE = CACHE / "_growth.json"

# ترتیب اولویت منابع داده
SOURCE_PRIORITY = ["tabdeal", "bybit", "okx", "nobitex", "wallex"]  # Tabdeal اول


def _http_json(url: str, timeout: int = 15):
    req = urllib.request.Request(url, headers={
        "User-Agent": "Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36",
        "Accept": "application/json",
    })
    with urllib.request.urlopen(req, timeout=timeout) as r:
        return json.loads(r.read().decode("utf-8"))


def _cache_path(symbol: str, interval: str) -> Path:
    return CACHE / f"{symbol}_{interval}.jsonl"


def load_cached(symbol: str, interval: str, limit: int | None = None) -> list[dict]:
    p = _cache_path(symbol, interval)
    if not p.exists():
        return []
    out = []
    with p.open("r", encoding="utf-8") as f:
        for line in f:
            line = line.strip()
            if not line:
                continue
            try:
                out.append(json.loads(line))
            except Exception:
                continue
    seconds_by_tf = {"1m": 60, "3m": 180, "5m": 300, "15m": 900,
                     "30m": 1800, "1h": 3600, "4h": 14400, "1d": 86400}
    cutoff = int(time.time()) - seconds_by_tf.get(interval, 900)
    clean = []
    for r in out:
        try:
            t, o, h, l, c = int(r["t"]), float(r["o"]), float(r["h"]), float(r["l"]), float(r["c"])
            if t <= cutoff and min(o, h, l, c) > 0 and h >= max(o, c) and l <= min(o, c) and h >= l:
                clean.append(r)
        except (KeyError, TypeError, ValueError):
            continue
    clean.sort(key=lambda r: int(r["t"]))
    if limit and len(clean) > limit:
        clean = clean[-limit:]
    return clean


def append_cache(symbol: str, interval: str, rows: list[dict]) -> int:
    if not rows:
        return 0
    p = _cache_path(symbol, interval)
    existing_t = set()
    if p.exists():
        for line in p.open("r", encoding="utf-8"):
            try:
                existing_t.add(json.loads(line)["t"])
            except Exception:
                pass
    n = 0
    with p.open("a", encoding="utf-8") as f:
        for row in rows:
            if row["t"] in existing_t:
                continue
            f.write(json.dumps(row, ensure_ascii=False) + "\n")
            existing_t.add(row["t"])
            n += 1
    if n:
        _bump_growth(symbol, interval, n)
    return n


def _bump_growth(symbol: str, interval: str, added: int) -> None:
    try:
        g = {}
        if GROWTH_FILE.exists():
            g = json.loads(GROWTH_FILE.read_text(encoding="utf-8"))
        g["total_added"] = int(g.get("total_added") or 0) + added
        g["last"] = {"symbol": symbol, "tf": interval, "added": added, "ts": int(time.time() * 1000)}
        g["bars_total"] = cache_stats()["bars_total"]
        GROWTH_FILE.write_text(json.dumps(g, ensure_ascii=False), encoding="utf-8")
    except Exception:
        pass


def growth_status() -> dict:
    st = cache_stats()
    g = {}
    if GROWTH_FILE.exists():
        try:
            g = json.loads(GROWTH_FILE.read_text(encoding="utf-8"))
        except Exception:
            pass
    return {
        "bars_total": st["bars_total"],
        "files": st["files"],
        "total_added": g.get("total_added", 0),
        "last": g.get("last"),
        "detail": st.get("detail", {}),
        "message": f"رشد داده: {st['bars_total']} کندل در کش · منابع چندصرافی",
    }


# ═══════════════════════════════════════════
# ─── نوبیتکس (اولویت اول) ───
# ═══════════════════════════════════════════
def _nobitex_symbol(symbol: str) -> str:
    """تبدیل BTCUSDT به BTCIRT (نوبیتکس معمولاً از IRT استفاده می‌کند)"""
    if symbol.endswith("USDT"):
        return symbol[:-4] + "IRT"
    if symbol.endswith("IRT"):
        return symbol
    return symbol


def _nobitex_resolution(interval: str) -> str:
    """نوبیتکس از رشته‌های زمانی مانند '60' برای 1 ساعت استفاده می‌کند"""
    m = {
        "1m": "1", "3m": "3", "5m": "5", "15m": "15", "30m": "30",
        "1h": "60", "4h": "240", "1d": "D",
    }
    return m.get(interval, "15")


def _fetch_nobitex(symbol: str, interval: str, limit: int = 1000, end_ms: int | None = None) -> list[dict]:
    """دریافت کندل‌های تاریخی از نوبیتکس (API عمومی)"""
    sym = _nobitex_symbol(symbol)
    res = _nobitex_resolution(interval)
    now = int(time.time())
    # بازه زمانی: برای 1m، 300 کندل * 60 ثانیه = 18000 ثانیه
    # برای 1h، 300 کندل * 3600 = 1080000 ثانیه
    seconds = {
        "1": 60, "3": 180, "5": 300, "15": 900, "30": 1800,
        "60": 3600, "240": 14400, "D": 86400,
    }.get(res, 900)
    from_ts = now - (limit * seconds)
    to_ts = int(end_ms / 1000) if end_ms else now

    url = (
        f"https://apiv2.nobitex.ir/market/udf/history"
        f"?symbol={sym}&resolution={res}&from={from_ts}&to={to_ts}"
    )
    j = _http_json(url)
    if not isinstance(j, dict) or j.get("s") != "ok":
        raise RuntimeError(f"nobitex: {j}")

    ts = j.get("t") or []
    opens = j.get("o") or []
    highs = j.get("h") or []
    lows = j.get("l") or []
    closes = j.get("c") or []
    vols = j.get("v") or []

    out = []
    n = min(len(ts), len(opens), len(highs), len(lows), len(closes))
    for i in range(n):
        out.append({
            "t": int(ts[i]),
            "o": float(opens[i]),
            "h": float(highs[i]),
            "l": float(lows[i]),
            "c": float(closes[i]),
            "v": float(vols[i]) if i < len(vols) else 0.0,
            "src": "nobitex",
        })
    out.sort(key=lambda x: x["t"])
    return out[-limit:]


# ═══════════════════════════════════════════
# ─── والکس (گزینه دوم) ───
# ═══════════════════════════════════════════
def _wallex_resolution(interval: str) -> str:
    m = {"1m": "1", "3m": "3", "5m": "5", "15m": "15", "30m": "30", "1h": "60", "4h": "240", "1d": "1D"}
    return m.get(interval, "15")


def _fetch_wallex(symbol: str, interval: str, limit: int = 1000, end_ms: int | None = None) -> list[dict]:
    """دریافت کندل از والکس (API عمومی — ممکن است نیاز به کلید داشته باشد)"""
    # والکس نماد را به صورت BTCUSDT یا BTCTMN می‌شناسد
    res = _wallex_resolution(interval)
    now = int(time.time())
    seconds = {
        "1": 60, "3": 180, "5": 300, "15": 900, "30": 1800,
        "60": 3600, "240": 14400, "1D": 86400,
    }.get(res, 900)
    from_ts = now - (limit * seconds)
    to_ts = int(end_ms / 1000) if end_ms else now

    url = (
        f"https://api.wallex.ir/v1/udf/history"
        f"?symbol={symbol}&resolution={res}&from={from_ts}&to={to_ts}"
    )
    j = _http_json(url)
    if not isinstance(j, dict) or j.get("s") != "ok":
        raise RuntimeError(f"wallex: {j}")

    ts = j.get("t") or []
    opens = j.get("o") or []
    highs = j.get("h") or []
    lows = j.get("l") or []
    closes = j.get("c") or []
    vols = j.get("v") or []

    out = []
    n = min(len(ts), len(opens), len(highs), len(lows), len(closes))
    for i in range(n):
        out.append({
            "t": int(ts[i]),
            "o": float(opens[i]),
            "h": float(highs[i]),
            "l": float(lows[i]),
            "c": float(closes[i]),
            "v": float(vols[i]) if i < len(vols) else 0.0,
            "src": "wallex",
        })
    out.sort(key=lambda x: x["t"])
    return out[-limit:]


# ═══════════════════════════════════════════
# ─── Bybit (گزینه سوم) ───
# ═══════════════════════════════════════════
def _bybit_interval(interval: str) -> str:
    m = {"1m": "1", "3m": "3", "5m": "5", "15m": "15", "30m": "30", "1h": "60", "4h": "240", "1d": "D"}
    return m.get(interval, "15")


def _fetch_bybit(symbol: str, interval: str, limit: int = 1000, end_ms: int | None = None) -> list[dict]:
    iv = _bybit_interval(interval)
    extra = f"&end={int(end_ms)}" if end_ms else ""
    url = f"https://api.bybit.com/v5/market/kline?category=linear&symbol={symbol}&interval={iv}&limit={min(1000, limit)}{extra}"
    j = _http_json(url)
    data = ((j.get("result") or {}).get("list")) or []
    out = []
    for k in data:
        out.append({
            "t": int(k[0]) // 1000,
            "o": float(k[1]),
            "h": float(k[2]),
            "l": float(k[3]),
            "c": float(k[4]),
            "v": float(k[5]),
            "src": "bybit",
        })
    out.sort(key=lambda x: x["t"])
    return out


# ═══════════════════════════════════════════
# ─── OKX (گزینه چهارم) ───
# ═══════════════════════════════════════════
def _okx_inst(symbol: str) -> str:
    if "-" in symbol:
        return symbol
    if symbol.endswith("USDT"):
        return symbol[:-4] + "-USDT"
    return symbol


def _okx_bar(interval: str) -> str:
    m = {"1m": "1m", "3m": "3m", "5m": "5m", "15m": "15m", "30m": "30m", "1h": "1H", "4h": "4H", "1d": "1D"}
    return m.get(interval, "15m")


def _fetch_okx(symbol: str, interval: str, limit: int = 1000, end_ms: int | None = None) -> list[dict]:
    inst = _okx_inst(symbol)
    bar = _okx_bar(interval)
    extra = f"&before={int(end_ms)}" if end_ms else ""
    url = f"https://www.okx.com/api/v5/market/candles?instId={inst}&bar={bar}&limit={min(300, limit)}{extra}"
    j = _http_json(url)
    data = j.get("data") or []
    out = []
    for k in data:
        out.append({
            "t": int(k[0]) // 1000,
            "o": float(k[1]),
            "h": float(k[2]),
            "l": float(k[3]),
            "c": float(k[4]),
            "v": float(k[5]),
            "src": "okx",
        })
    out.sort(key=lambda x: x["t"])
    return out


# ═══════════════════════════════════════════
# ─── fetch_page با اولویت نوبیتکس ───
# ═══════════════════════════════════════════
def fetch_page(symbol: str, interval: str, limit: int = 1000, end_ms: int | None = None) -> list[dict]:
    errs = []
    for src in SOURCE_PRIORITY:
        if src == "tabdeal":
            try:
                bars = _fetch_tabdeal_klines(symbol, interval, limit, end_ms)
                if bars and len(bars) >= 20:
                    return bars
            except Exception:
                pass
            continue
        try:
            if src == "nobitex":
                return _fetch_nobitex(symbol, interval, limit, end_ms)
            elif src == "wallex":
                return _fetch_wallex(symbol, interval, limit, end_ms)
            elif src == "bybit":
                return _fetch_bybit(symbol, interval, limit, end_ms)
            elif src == "okx":
                return _fetch_okx(symbol, interval, limit, end_ms)
        except Exception as e:
            errs.append(f"{src}:{e}")
    raise RuntimeError("; ".join(errs))


def deep_fetch(symbol: str = "BTCUSDT", interval: str = "15m", target: int = 5000) -> list[dict]:
    target = min(MAX_BARS_PER_TF, max(100, target))
    cached = load_cached(symbol, interval)
    if len(cached) >= target:
        return cached[-target:]

    rows: list[dict] = []
    end_ms = None
    pages = 0
    max_pages = max(1, (target // PAGE) + 3)
    while len(rows) < target and pages < max_pages:
        try:
            page = fetch_page(symbol, interval, PAGE, end_ms)
        except Exception as e:
            print(f"[data_store] fetch_page failed: {e}")
            break
        if not page:
            break
        rows = page + rows
        end_ms = int(page[0]["t"] * 1000) - 1
        pages += 1
        time.sleep(0.12)
        if len(page) < 40:
            break

    by_t = {r["t"]: r for r in cached}
    for r in rows:
        by_t[r["t"]] = r
    seconds_by_tf = {"1m": 60, "3m": 180, "5m": 300, "15m": 900,
                     "30m": 1800, "1h": 3600, "4h": 14400, "1d": 86400}
    cutoff = int(time.time()) - seconds_by_tf.get(interval, 900)
    merged = []
    for k in sorted(by_t.keys()):
        r = by_t[k]
        try:
            t, o, h, l, c = int(r["t"]), float(r["o"]), float(r["h"]), float(r["l"]), float(r["c"])
            if t > cutoff or min(o, h, l, c) <= 0 or h < max(o, c) or l > min(o, c) or h < l:
                continue
            r["t"], r["o"], r["h"], r["l"], r["c"] = t, o, h, l, c
            merged.append(r)
        except (KeyError, TypeError, ValueError):
            continue
    append_cache(symbol, interval, merged)
    return merged[-target:]


def cache_stats() -> dict:
    files = list(CACHE.glob("*.jsonl"))
    total = 0
    detail = {}
    for p in files:
        if p.name.startswith("_"):
            continue
        n = sum(1 for _ in p.open("r", encoding="utf-8"))
        detail[p.stem] = n
        total += n
    return {"files": len(detail), "bars_total": total, "detail": detail, "path": str(CACHE)}



def _to_tabdeal_sym(symbol: str) -> str:
    s = (symbol or "BTCUSDT").upper().replace("-", "").replace("/", "")
    if "_" in s:
        return s
    if s.endswith("USDT"):
        return s[:-4] + "_USDT"
    return s + "_USDT"


def _fetch_tabdeal_price(symbol: str = "BTCUSDT") -> dict | None:
    """قیمت از Tabdeal (api1.tabdeal.org) — اولویت اصلی سیستم."""
    td = _to_tabdeal_sym(symbol)
    bases = [
        "http://127.0.0.1:8787",           # پروکسی محلی اگر روشن باشد
        "https://api1.tabdeal.org",
    ]
    paths = [
        f"/r/fapi/v1/ticker/price?symbol={td}",
        f"/r/fapi/v1/ticker/price?symbol={symbol}",
        f"/r/fapi/v1/ticker/24hr?symbol={td}",
        f"/r/fapi/v1/depth?symbol={td}&limit=5",
        f"/r/api/v3/ticker/price?symbol={td}",
    ]
    for base in bases:
        for path in paths:
            try:
                j = _http_json(base + path, timeout=8)
                if not j:
                    continue
                price = high = low = chg = 0.0
                # ticker/price → {"price": "..."} یا لیست
                if isinstance(j, dict):
                    if j.get("price") is not None:
                        price = float(j["price"])
                    elif j.get("lastPrice") is not None:
                        price = float(j["lastPrice"])
                    if j.get("highPrice") is not None:
                        high = float(j["highPrice"])
                    if j.get("lowPrice") is not None:
                        low = float(j["lowPrice"])
                    if j.get("priceChangePercent") is not None:
                        try:
                            chg = float(j["priceChangePercent"])
                        except Exception:
                            pass
                    # depth mid
                    if price <= 0 and j.get("bids") and j.get("asks"):
                        try:
                            bid = float(j["bids"][0][0])
                            ask = float(j["asks"][0][0])
                            price = (bid + ask) / 2.0
                        except Exception:
                            pass
                elif isinstance(j, list) and j:
                    row = j[0] if isinstance(j[0], dict) else None
                    if row and row.get("price") is not None:
                        price = float(row["price"])
                if price and price > 100:  # USDT sanity for BTC-like
                    return {
                        "ok": True,
                        "symbol": symbol,
                        "price": price,
                        "src": "tabdeal",
                        "high": high or price,
                        "low": low or price,
                        "chg": chg,
                    }
            except Exception:
                continue
    return None


def _fetch_tabdeal_klines(symbol: str, interval: str = "15m", limit: int = 500, end_ms: int | None = None) -> list[dict]:
    """کندل از Tabdeal futures."""
    td = _to_tabdeal_sym(symbol)
    bases = ["http://127.0.0.1:8787", "https://api1.tabdeal.org"]
    suffix = f"&endTime={int(end_ms)}" if end_ms else ""
    qs = [
        f"/r/fapi/v1/klines?symbol={td}&interval={interval}&limit={limit}{suffix}",
        f"/r/fapi/v1/klines?symbol={symbol}&interval={interval}&limit={limit}{suffix}",
        f"/r/api/v3/klines?symbol={td}&interval={interval}&limit={min(limit,1000)}{suffix}",
    ]
    out = []
    for base in bases:
        for path in qs:
            try:
                raw = _http_json(base + path, timeout=15)
                if not isinstance(raw, list) or len(raw) < 10:
                    continue
                for k in raw:
                    if not isinstance(k, (list, tuple)) or len(k) < 6:
                        continue
                    t0 = int(k[0])
                    if t0 > 1e12:
                        t0 = t0 // 1000
                    out.append({
                        "t": t0,
                        "o": float(k[1]),
                        "h": float(k[2]),
                        "l": float(k[3]),
                        "c": float(k[4]),
                        "v": float(k[5] or 0),
                        "src": "tabdeal",
                    })
                if out:
                    return out
            except Exception:
                continue
    return out


def _fetch_versland_price(symbol: str = "BTCUSDT") -> dict | None:
    """قیمت فیوچرز از API عمومی پنل ورسلند (با شبکه کاربر)."""
    try:
        url = "https://api.versland.io/api/v2/coin?market=futures&ticker=true&favorite=true"
        data = _http_json(url, timeout=12)
        if not data:
            return None
        # ساختارهای رایج: list / {data: list} / {result: list}
        rows = data
        if isinstance(data, dict):
            for k in ("data", "result", "coins", "items", "list"):
                if isinstance(data.get(k), list):
                    rows = data[k]
                    break
            else:
                if isinstance(data.get("data"), dict):
                    rows = [data["data"]]
        if not isinstance(rows, list):
            return None
        sym = (symbol or "BTCUSDT").upper().replace("-", "").replace("_", "")
        base = sym.replace("USDT", "").replace("USD", "") or "BTC"
        best = None
        for row in rows:
            if not isinstance(row, dict):
                continue
            name = str(row.get("symbol") or row.get("name") or row.get("coin") or row.get("pair") or row.get("ticker") or "").upper()
            name_clean = name.replace("-", "").replace("_", "").replace("/", "")
            if base in name_clean or name_clean in (sym, base + "USDT", "BTCUSDT", "BTC"):
                best = row
                if base == "BTC" and ("BTC" in name_clean and "USDT" in name_clean or name_clean in ("BTC", "BTCUSDT")):
                    best = row
                    break
                if name_clean in (sym, base + "USDT"):
                    break
        if not best and base == "BTC":
            for row in rows:
                if not isinstance(row, dict):
                    continue
                name = str(row.get("symbol") or row.get("name") or row.get("coin") or "").upper()
                if "BTC" in name and "ETH" not in name:
                    best = row
                    break
        if not best:
            return None
        # فیلدهای قیمت
        price = None
        for k in ("price", "last", "lastPrice", "close", "markPrice", "mark", "last_price", "p", "c"):
            if best.get(k) is not None:
                try:
                    price = float(best[k])
                    if price > 0:
                        break
                except Exception:
                    pass
        if not price or price <= 0:
            return None
        high = low = chg = 0.0
        for k in ("high", "high24h", "highPrice24h", "h"):
            try:
                if best.get(k) is not None:
                    high = float(best[k]); break
            except Exception:
                pass
        for k in ("low", "low24h", "lowPrice24h", "l"):
            try:
                if best.get(k) is not None:
                    low = float(best[k]); break
            except Exception:
                pass
        for k in ("change", "changePercent", "change24h", "percent", "chg", "P"):
            try:
                if best.get(k) is not None:
                    chg = float(best[k]); break
            except Exception:
                pass
        return {
            "ok": True,
            "symbol": symbol,
            "price": price,
            "src": "versland",
            "high": high or price,
            "low": low or price,
            "chg": chg,
        }
    except Exception:
        return None



def live_price(symbol: str = "BTCUSDT") -> dict:
    """قیمت زنده — اولویت: Tabdeal → Bybit → OKX → Versland."""
    symbol = (symbol or "BTCUSDT").upper()
    # 0) Tabdeal
    try:
        td = _fetch_tabdeal_price(symbol)
        if td and td.get("ok") and float(td.get("price") or 0) > 0:
            return td
    except Exception:
        pass
    # 0b) Versland (اختیاری)
    try:
        v = _fetch_versland_price(symbol)
        if v and v.get("ok") and float(v.get("price") or 0) > 0:
            return v
    except Exception:
        pass
    try:
        v = _fetch_versland_price(symbol)
        if v and v.get("ok") and float(v.get("price") or 0) > 0:
            return v
    except Exception:
        pass
    """قیمت زنده USDT از منابع عمومی (بدون بایننس)."""
    symbol = (symbol or "BTCUSDT").upper()
    errors = []

    # 1) Bybit
    try:
        url = f"https://api.bybit.com/v5/market/tickers?category=linear&symbol={symbol}"
        j = _http_json(url)
        lst = (((j or {}).get("result") or {}).get("list") or [])
        if lst:
            p = float(lst[0].get("lastPrice") or 0)
            if p > 0:
                return {"ok": True, "symbol": symbol, "price": p, "src": "bybit",
                        "high": float(lst[0].get("highPrice24h") or p),
                        "low": float(lst[0].get("lowPrice24h") or p),
                        "chg": float(lst[0].get("price24hPcnt") or 0) * 100}
    except Exception as e:
        errors.append(f"bybit:{e}")

    # 2) OKX
    try:
        inst = symbol.replace("USDT", "-USDT")
        if not inst.endswith("-USDT"):
            inst = symbol
        url = f"https://www.okx.com/api/v5/market/ticker?instId={inst}"
        j = _http_json(url)
        data = (j or {}).get("data") or []
        if data:
            p = float(data[0].get("last") or 0)
            if p > 0:
                return {"ok": True, "symbol": symbol, "price": p, "src": "okx",
                        "high": float(data[0].get("high24h") or p),
                        "low": float(data[0].get("low24h") or p),
                        "chg": 0.0}
    except Exception as e:
        errors.append(f"okx:{e}")

    # 3) آخرین close از کش/deep_fetch
    try:
        bars = load_cached(symbol, "1m", 5)
        if len(bars) < 2:
            bars = deep_fetch(symbol, "1m", 30)
        if bars:
            p = float(bars[-1].get("c") or bars[-1].get("close") or 0)
            # رد کردن قیمت IRT (معمولاً خیلی بزرگ برای BTC)
            if p > 0 and not (symbol.startswith("BTC") and p > 500000):
                return {"ok": True, "symbol": symbol, "price": p, "src": "cache",
                        "high": p, "low": p, "chg": 0.0}
    except Exception as e:
        errors.append(f"cache:{e}")

    return {"ok": False, "symbol": symbol, "price": 0, "src": "none", "errors": errors}



================================================================================
FILE: brain\engines.py
SIZE: 6198
SHA256: C080F2F51F57B9F1D533F98024C71955B9B22F74D00D56F038138D7F4C4D032D
================================================================================
# -*- coding: utf-8 -*-
"""موتورهای تحلیلی متعدد → رأی‌گیری ensemble."""
from __future__ import annotations

import math
from typing import Any


def _ema(xs: list[float], n: int) -> list[float | None]:
    out: list[float | None] = [None] * len(xs)
    if not xs:
        return out
    k = 2.0 / (n + 1)
    e = xs[0]
    for i, x in enumerate(xs):
        e = x if i == 0 else x * k + e * (1 - k)
        out[i] = e if i >= n - 1 else None
    return out


def _sma(xs: list[float], n: int) -> list[float | None]:
    out: list[float | None] = [None] * len(xs)
    s = 0.0
    for i, x in enumerate(xs):
        s += x
        if i >= n:
            s -= xs[i - n]
        if i >= n - 1:
            out[i] = s / n
    return out


def _rsi(closes: list[float], n: int = 14) -> list[float | None]:
    out: list[float | None] = [None] * len(closes)
    if len(closes) < n + 1:
        return out
    gains, losses = [], []
    for i in range(1, len(closes)):
        d = closes[i] - closes[i - 1]
        gains.append(max(d, 0.0))
        losses.append(max(-d, 0.0))
    ag = sum(gains[:n]) / n
    al = sum(losses[:n]) / n
    for i in range(n, len(closes)):
        if i > n:
            ag = (ag * (n - 1) + gains[i - 1]) / n
            al = (al * (n - 1) + losses[i - 1]) / n
        rs = ag / al if al > 1e-12 else 100.0
        out[i] = 100.0 - (100.0 / (1.0 + rs))
    return out


def _macd(closes: list[float]):
    e12 = _ema(closes, 12)
    e26 = _ema(closes, 26)
    dif = []
    for a, b in zip(e12, e26):
        dif.append(None if a is None or b is None else a - b)
    # signal 9 on dif (skip None)
    filled = [d if d is not None else 0.0 for d in dif]
    sig = _ema(filled, 9)
    hist = []
    for d, s in zip(dif, sig):
        if d is None or s is None:
            hist.append(None)
        else:
            hist.append(d - s)
    return dif, sig, hist


def eng_trend(candles: list[dict]) -> dict:
    c = [x["c"] for x in candles]
    e20, e50 = _ema(c, 20), _ema(c, 50)
    i = len(c) - 1
    if e20[i] is None or e50[i] is None:
        return {"name": "trend", "vote": 0, "w": 1.0}
    v = 1 if e20[i] > e50[i] else -1
    gap = abs(e20[i] - e50[i]) / c[i]
    return {"name": "trend", "vote": v, "w": 1.0 + min(0.5, gap * 40)}


def eng_momentum(candles: list[dict]) -> dict:
    c = [x["c"] for x in candles]
    if len(c) < 12:
        return {"name": "mom", "vote": 0, "w": 0.8}
    mom = (c[-1] - c[-10]) / c[-10]
    v = 1 if mom > 0.002 else (-1 if mom < -0.002 else 0)
    return {"name": "mom", "vote": v, "w": 0.9 + min(0.4, abs(mom) * 20)}


def eng_rsi(candles: list[dict]) -> dict:
    c = [x["c"] for x in candles]
    r = _rsi(c, 14)
    i = len(c) - 1
    if r[i] is None:
        return {"name": "rsi", "vote": 0, "w": 0.7}
    if r[i] < 32:
        return {"name": "rsi", "vote": 1, "w": 1.1}
    if r[i] > 68:
        return {"name": "rsi", "vote": -1, "w": 1.1}
    return {"name": "rsi", "vote": 0, "w": 0.6}


def eng_macd(candles: list[dict]) -> dict:
    c = [x["c"] for x in candles]
    _, _, hist = _macd(c)
    i = len(c) - 1
    if hist[i] is None:
        return {"name": "macd", "vote": 0, "w": 0.8}
    v = 1 if hist[i] > 0 else -1
    return {"name": "macd", "vote": v, "w": 1.0}


def eng_volume(candles: list[dict]) -> dict:
    if len(candles) < 25:
        return {"name": "vol", "vote": 0, "w": 0.5}
    vols = [x["v"] for x in candles]
    c = [x["c"] for x in candles]
    sma = _sma(vols, 20)
    i = len(c) - 1
    if not sma[i]:
        return {"name": "vol", "vote": 0, "w": 0.5}
    surge = vols[i] > sma[i] * 1.25
    direction = 1 if c[-1] >= c[-2] else -1
    return {"name": "vol", "vote": direction if surge else 0, "w": 0.85 if surge else 0.4}


def eng_breakout(candles: list[dict]) -> dict:
    if len(candles) < 30:
        return {"name": "brk", "vote": 0, "w": 0.7}
    window = candles[-21:-1]
    hi = max(x["h"] for x in window)
    lo = min(x["l"] for x in window)
    last = candles[-1]["c"]
    if last > hi:
        return {"name": "brk", "vote": 1, "w": 1.15}
    if last < lo:
        return {"name": "brk", "vote": -1, "w": 1.15}
    return {"name": "brk", "vote": 0, "w": 0.5}


def eng_structure(candles: list[dict]) -> dict:
    """Higher highs / lower lows ساده."""
    if len(candles) < 16:
        return {"name": "struct", "vote": 0, "w": 0.6}
    highs = [x["h"] for x in candles[-12:]]
    lows = [x["l"] for x in candles[-12:]]
    hh = highs[-1] > max(highs[:-1]) * 0.999
    ll = lows[-1] < min(lows[:-1]) * 1.001
    if hh and not ll:
        return {"name": "struct", "vote": 1, "w": 0.95}
    if ll and not hh:
        return {"name": "struct", "vote": -1, "w": 0.95}
    return {"name": "struct", "vote": 0, "w": 0.5}


ENGINES = [eng_trend, eng_momentum, eng_rsi, eng_macd, eng_volume, eng_breakout, eng_structure]


def ensemble(candles: list[dict], regime: str = "unknown", strategy: dict | None = None) -> dict[str, Any]:
    votes = [fn(candles) for fn in ENGINES]
    strategy = strategy or {}
    multipliers = {
        "trend": float(strategy.get("trendW", 1.0)),
        "mom": float(strategy.get("momW", 1.0)),
        "vol": float(strategy.get("volW", 1.0)),
    }
    for vote in votes:
        vote["w"] *= max(0.1, multipliers.get(vote["name"], 1.0))
    num = sum(v["vote"] * v["w"] for v in votes)
    den = sum(v["w"] for v in votes) or 1.0
    score = num / den  # حدود -1..1

    # رژیم
    if regime == "range":
        score *= 0.5
    elif regime == "volatile":
        score *= 0.65

    conf = int(min(94, max(8, abs(score) * 55 + 42)))
    min_score = float(strategy.get("minScore", 0.15))
    strong = abs(score) >= max(0.38, min_score * 1.6) and conf >= 60
    if score > min_score:
        side = "STRONG_BUY" if strong else "BUY"
    elif score < -min_score:
        side = "STRONG_SELL" if strong else "SELL"
    else:
        side = "NO_TRADE"
        conf = min(conf, 48)

    return {
        "side": side,
        "conf": conf,
        "strong": strong,
        "score": round(score, 4),
        "engines": [{k: v[k] for k in ("name", "vote", "w")} for v in votes],
        "n_engines": len(votes),
    }



================================================================================
FILE: brain\lab_engine.py
SIZE: 2967
SHA256: B8616518A50B4294A7EA33594AC2AD06D023103D112541277909B4B9328FAAA3
================================================================================
# -*- coding: utf-8 -*-
"""Lab Analysis — پیش‌بینی چند-موتوره در پایتون"""
from __future__ import annotations
from brain.core import multi_tf_analyze, analyze_tf
from brain.data_store import deep_fetch

def run_lab_analysis(symbol: str, tf: str, limit: int = 500) -> dict:
    result = multi_tf_analyze(symbol, primary=tf, limit=limit)
    candles = deep_fetch(symbol, tf, limit)
    forecast = build_forecast(candles, horizon=10, dir=result.get("signal", {}).get("score", 0))
    result["forecast"] = forecast
    result["bars"] = len(candles)
    return result

def build_forecast(candles: list, horizon: int = 10, dir: float = 0) -> list:
    if len(candles) < 50:
        return []
    
    closes = [c["c"] for c in candles]
    last = candles[-1]
    n = len(closes)
    
    atr_sum = 0
    for i in range(max(1, n - 14), n):
        atr_sum += max(
            candles[i]["h"] - candles[i]["l"],
            abs(candles[i]["h"] - candles[i-1]["c"]),
            abs(candles[i]["l"] - candles[i-1]["c"]),
        )
    atr = atr_sum / 14 if n >= 14 else last["c"] * 0.01
    
    win = min(20, n)
    s = closes[-win:]
    sx = sy = sxy = sx2 = 0
    for i in range(win):
        sx += i
        sy += s[i]
        sxy += i * s[i]
        sx2 += i * i
    den = win * sx2 - sx * sx or 1
    slope = (win * sxy - sx * sy) / den
    slope_pct = slope / last["c"] if last["c"] > 0 else 0
    
    sigma2 = atr * atr
    for i in range(1, min(30, n)):
        ret = (closes[n-i] - closes[n-i-1]) / closes[n-i-1] if closes[n-i-1] > 0 else 0
        sigma2 = atr * 0.00001 + 0.1 * ret * ret + 0.85 * sigma2
    forecast_atr = sigma2 ** 0.5
    
    forecast = []
    px = last["c"]
    st_sec = 900
    trend_bias = max(-1, min(1, slope_pct / 0.002))
    
    import random
    random.seed(int(last.get("t", 0)))
    
    for i in range(1, horizon + 1):
        o = px
        trend_move = trend_bias * forecast_atr * (0.5 + 0.5 * (i / horizon))
        volatility = forecast_atr * (1 - (i / (horizon * 2)))
        noise = (random.random() - 0.5) * volatility * 0.8
        c = o + trend_move + noise
        
        wick_up = forecast_atr * (0.2 + random.random() * 0.3)
        wick_down = forecast_atr * (0.2 + random.random() * 0.3)
        
        h = max(o, c) + wick_up
        l = min(o, c) - wick_down
        h = max(h, o, c)
        l = min(l, o, c)
        
        if h - l < forecast_atr * 0.3:
            mid = (h + l) / 2
            h = mid + forecast_atr * 0.2
            l = mid - forecast_atr * 0.2
            h = max(h, o, c)
            l = min(l, o, c)
        
        forecast.append({
            "time": last.get("t", 0) + i * st_sec,
            "open": round(o, 8),
            "high": round(h, 8),
            "low": round(l, 8),
            "close": round(c, 8),
        })
        px = c
    
    return forecast


================================================================================
FILE: brain\meta_gate.py
SIZE: 4126
SHA256: 866531444632DBE9145BB780B5C6E4469A9E6600A53B92423B3DC4189C887A23
================================================================================
# -*- coding: utf-8 -*-
"""
meta_gate.py — Gate هم‌تراز با Meta-Ensemble + Strict Quality سمت JS

روی خروجی Brain اعمال می‌شود تا سیگنال سرور همان فلسفه fail-closed را داشته باشد.
"""
from __future__ import annotations
from typing import Any


# آستانه‌های عادی
OOS_FLOOR = 0.552
OOS_FLOOR_STRICT = 0.575
MIN_OOS_TRADES = 22
MIN_OOS_TRADES_STRICT = 28
MIN_SCORE = 0.15
MIN_SCORE_STRICT = 0.22
MIN_CONF = 52
MIN_CONF_STRICT = 58
MIN_CONF_STRONG = 62
MIN_CONF_STRONG_STRICT = 68
MIN_PF = 1.0


def _f(x, default=0.0) -> float:
    try:
        if x is None:
            return default
        return float(x)
    except (TypeError, ValueError):
        return default


def apply_meta_gate(payload: dict[str, Any], strict: bool = False) -> dict[str, Any]:
    """
    payload: خروجی analyze / multi_tf_analyze / lab-analyze
    strict: اگر True، آستانه‌های Strict Quality اعمال می‌شود
    """
    if not isinstance(payload, dict):
        return payload

    out = dict(payload)
    sig = dict(out.get("signal") or {})
    wf = out.get("walkforward") or {}
    if not isinstance(wf, dict):
        wf = {}

    oos_floor = OOS_FLOOR_STRICT if strict else OOS_FLOOR
    min_trades = MIN_OOS_TRADES_STRICT if strict else MIN_OOS_TRADES
    min_score = MIN_SCORE_STRICT if strict else MIN_SCORE
    min_conf = MIN_CONF_STRICT if strict else MIN_CONF
    min_conf_strong = MIN_CONF_STRONG_STRICT if strict else MIN_CONF_STRONG

    side = str(sig.get("side") or "NO_TRADE").upper()
    score = _f(sig.get("score"))
    conf = int(_f(sig.get("conf"), 50))
    tradable = sig.get("tradable")
    reasons: list[str] = []

    # Walk-forward metrics
    acc = _f(wf.get("acc"), -1.0)
    trades = int(_f(wf.get("trades") or wf.get("n"), 0))
    net = _f(wf.get("net_return"), 0.0)
    pf_raw = wf.get("profit_factor", 0)
    try:
        pf = float("inf") if pf_raw == "inf" else float(pf_raw)
    except (TypeError, ValueError):
        pf = 0.0

    # 1) OOS gate (هم‌تراز Meta JS)
    oos_ok = True
    if trades >= 12 and acc >= 0:
        if acc < oos_floor:
            oos_ok = False
            reasons.append(f"oos_acc={acc:.3f}<{oos_floor}")
        if trades < min_trades:
            oos_ok = False
            reasons.append(f"oos_n={trades}<{min_trades}")
        if net <= 0:
            oos_ok = False
            reasons.append(f"net_return={net:.4f}<=0")
        if pf != float("inf") and pf < MIN_PF:
            oos_ok = False
            reasons.append(f"pf={pf:.3f}<{MIN_PF}")

    # 2) Score / conf
    if abs(score) < min_score and "STRONG" not in side:
        oos_ok = False
        reasons.append(f"|score|={abs(score):.3f}<{min_score}")

    need_conf = min_conf_strong if "STRONG" in side else min_conf
    if conf < need_conf and side not in ("NO_TRADE", "HOLD"):
        oos_ok = False
        reasons.append(f"conf={conf}<{need_conf}")

    # 3) primary tradable از core
    if tradable is False:
        oos_ok = False
        reasons.append("core_tradable=false")

    if not oos_ok:
        sig["side"] = "NO_TRADE"
        sig["strong"] = False
        sig["tradable"] = False
        sig["conf"] = min(conf, 48)
        prev = sig.get("reason") or ""
        gate_tag = "StrictGate" if strict else "MetaGate"
        sig["reason"] = (prev + f" · {gate_tag} blocked: " + "; ".join(reasons)).strip(" ·")
        sig["gate"] = {
            "blocked": True,
            "strict": strict,
            "reasons": reasons,
            "oos_acc": acc if acc >= 0 else None,
            "oos_trades": trades,
            "net_return": net,
            "profit_factor": pf_raw,
        }
    else:
        sig["tradable"] = True if tradable is not False else False
        sig["gate"] = {
            "blocked": False,
            "strict": strict,
            "reasons": [],
            "oos_acc": acc if acc >= 0 else None,
            "oos_trades": trades,
        }

    out["signal"] = sig
    out["meta_gate"] = sig.get("gate")
    out["strict"] = bool(strict)
    return out



================================================================================
FILE: brain\radar.py
SIZE: 1694
SHA256: DEFB82467899F044E3746CDF318D5D4E4B737697F6FFB32906BF8F78E769332C
================================================================================
# -*- coding: utf-8 -*-
"""Radar symbol availability audit against live Tabdeal exchangeInfo."""
from __future__ import annotations

import json
import re
import time
import urllib.request
from pathlib import Path

ROOT = Path(__file__).resolve().parent.parent
SYMBOLS_FILE = ROOT / "js" / "config" / "symbols.js"


def _get_json(url: str, timeout: int = 15):
    req = urllib.request.Request(url, headers={"User-Agent": "Tabdeal-Terminal/6", "Accept": "application/json"})
    with urllib.request.urlopen(req, timeout=timeout) as r:
        return json.loads(r.read().decode("utf-8"))


def radar_symbols() -> list[str]:
    text = SYMBOLS_FILE.read_text(encoding="utf-8")
    return sorted(set(re.findall(r"'([A-Z0-9]+USDT)'", text)))


def audit_radar() -> dict:
    radar = radar_symbols()
    errors = []
    tabdeal = set()
    try:
        data = _get_json("https://api1.tabdeal.org/r/fapi/v1/exchangeInfo")
        tabdeal = {str(x.get("symbol", "")).replace("_", "").upper() for x in data.get("symbols", [])}
    except Exception as exc:
        errors.append(f"tabdeal_exchangeInfo: {exc}")
    supported = sorted(set(radar) & tabdeal)
    unavailable = sorted(set(radar) - tabdeal) if tabdeal else sorted(radar)
    return {
        "ok": bool(tabdeal),
        "at": int(time.time() * 1000),
        "radar_count": len(radar),
        "tabdeal_futures_count": len(tabdeal),
        "supported_count": len(supported),
        "unavailable_count": len(unavailable),
        "supported": supported,
        "unavailable": unavailable,
        "api_errors": errors,
        "policy": "unavailable symbols are reported and must not be presented as active Tabdeal futures symbols",
    }



================================================================================
FILE: brain\strat_evo.py
SIZE: 4342
SHA256: 3E6F81793AFF5B9A272BB364855CB576C4E9C32CADE3ACF593A4B1DD28833D62
================================================================================
# -*- coding: utf-8 -*-
"""Strategy Evolver — ژنتیک روی پارامترهای سیگنال در پایتون"""
from __future__ import annotations
import random
from concurrent.futures import ThreadPoolExecutor, as_completed
from brain.data_store import deep_fetch
from brain.core import walk_forward

TFS = ['15m', '30m', '1h', '5m', '4h', '3m', '1d', '1m']
POP_SIZE = 10

def make_individual() -> dict:
    return {
        "minScore": round(random.uniform(0.22, 0.48), 3),
        "onlyStrong": random.random() < 0.35,
        "volW": round(random.uniform(0.85, 1.35), 3),
        "momW": round(random.uniform(0.7, 1.3), 3),
        "trendW": round(random.uniform(0.7, 1.3), 3),
    }

def evaluate(ind: dict, candles: list, tf: str) -> tuple[float, int, dict]:
    # سریع‌تر از قبل: train/test کوچک‌تر + step=2 (هنوز OOS معنا‌دار)
    wf = walk_forward(
        candles, train=80, test=16, step=2,
        min_score=float(ind.get("minScore", 0.15)),
        only_strong=bool(ind.get("onlyStrong", False)),
        strategy=ind,
    )
    # score is net OOS return penalized by drawdown; accuracy is only secondary
    net = float(wf.get("net_return") or 0.0)
    dd = float(wf.get("max_drawdown") or 0.0)
    score = net - 0.5 * dd
    n = int(wf.get("trades", wf.get("n", 0)) or 0)
    return score, n, wf

def mutate(parent: dict) -> dict:
    c = make_individual()
    c["minScore"] = round(max(0.18, min(0.52, parent["minScore"] + random.uniform(-0.06, 0.06))), 3)
    c["volW"] = round(max(0.7, min(1.45, parent["volW"] + random.uniform(-0.12, 0.12))), 3)
    c["momW"] = round(max(0.6, min(1.45, parent["momW"] + random.uniform(-0.12, 0.12))), 3)
    c["trendW"] = round(max(0.6, min(1.45, parent["trendW"] + random.uniform(-0.12, 0.12))), 3)
    return c

def crossover(a: dict, b: dict) -> dict:
    return {
        "minScore": a["minScore"] if random.random() < 0.5 else b["minScore"],
        "onlyStrong": a["onlyStrong"] if random.random() < 0.5 else b["onlyStrong"],
        "volW": round((a["volW"] + b["volW"]) / 2, 3),
        "momW": a["momW"] if random.random() < 0.5 else b["momW"],
        "trendW": a["trendW"] if random.random() < 0.5 else b["trendW"],
    }

def run_evolution(symbol: str, generations: int = 5, pop_size: int = 10) -> dict:
    results = {}
    for tf in TFS:
        try:
            candles = deep_fetch(symbol, tf, 220)
            if len(candles) < 100:
                continue
            
            pop = [make_individual() for _ in range(pop_size)]
            best = None
            best_acc = 0
            
            for gen in range(generations):
                scored = []
                for ind in pop:
                    score, n, wf = evaluate(ind, candles, tf)
                    scored.append((score, n, ind, wf))
                scored.sort(key=lambda x: x[0], reverse=True)
                
                if scored[0][0] > best_acc and scored[0][1] >= 20:
                    best_acc = scored[0][0]
                    best = {**scored[0][2], "score": scored[0][0], "n": scored[0][1],
                            "tf": tf, "net_return": scored[0][3].get("net_return"),
                            "max_drawdown": scored[0][3].get("max_drawdown"),
                            "accuracy": scored[0][3].get("acc")}
                
                top = [s[2] for s in scored[:3]]
                new_pop = top[:]
                while len(new_pop) < pop_size:
                    r = random.random()
                    if r < 0.5 and len(top) >= 2:
                        new_pop.append(crossover(top[0], top[1]))
                    elif r < 0.8:
                        new_pop.append(mutate(top[0]))
                    else:
                        new_pop.append(make_individual())
                pop = new_pop
            
            if best:
                results[tf] = best
        except Exception as e:
            results[tf] = {"error": str(e)}
    
    overall_best = None
    overall_acc = 0
    for tf, r in results.items():
        acc = r.get("score", 0)
        if acc > overall_acc:
            overall_acc = acc
            overall_best = {**r, "tf": tf}
    
    return {
        "ok": True,
        "best": results,
        "overall_best": overall_best,
        "generations": generations,
    }



================================================================================
FILE: brain_server.py
SIZE: 16173
SHA256: A806D0BB861C1D2ED6162221F6BF06E7744A713DCA24BE008CD104B467C1D2C3
================================================================================
#!/usr/bin/env python3
# -*- coding: utf-8 -*-
"""
brain_server.py v4 - مغز سنگین BitKing Pro :8791
مسیرهای قبلی: /health /status /analyze /signal /walkforward /seed /cache /growth
مسیرهای جدید: /bt-scan /strat-evo /bookt-train /lab-analyze /candles
"""
from __future__ import annotations

import json
import sys
import threading
import time
from http.server import BaseHTTPRequestHandler, ThreadingHTTPServer
from pathlib import Path
from urllib.parse import parse_qs, urlparse
from urllib.request import Request, urlopen

ROOT = Path(__file__).resolve().parent
sys.path.insert(0, str(ROOT))

from brain.core import analyze, bulk_seed  # noqa: E402
from brain.data_store import cache_stats, growth_status, load_cached, deep_fetch, live_price  # noqa: E402

# ماژول‌های جدید
from brain.bt_scanner import run_bt_scan  # noqa: E402
from brain.strat_evo import run_evolution  # noqa: E402
from brain.bookt_trainer import retrain_bookt  # noqa: E402
from brain.lab_engine import run_lab_analysis  # noqa: E402
from brain.radar import audit_radar  # noqa: E402

PORT = 8791
_cache: dict = {}
_cache_lock = threading.Lock()
_last: dict = {"ok": False, "ts": 0}


def _json(handler: BaseHTTPRequestHandler, code: int, obj: dict) -> None:
    body = json.dumps(obj, ensure_ascii=False).encode("utf-8")
    handler.send_response(code)
    handler.send_header("Content-Type", "application/json; charset=utf-8")
    handler.send_header("Access-Control-Allow-Origin", "*")
    handler.send_header("Access-Control-Allow-Methods", "GET, OPTIONS")
    handler.send_header("Access-Control-Allow-Headers", "*")
    handler.send_header("Content-Length", str(len(body)))
    handler.end_headers()
    handler.wfile.write(body)



def _http_get_json(url: str, timeout: float = 8.0):
    """GET JSON با User-Agent ساده (سرور-ساید — بدون CORS)."""
    req = Request(url, headers={
        "User-Agent": "BitKingBrain/4 OF-aggTrades",
        "Accept": "application/json",
    })
    with urlopen(req, timeout=timeout) as resp:
        raw = resp.read().decode("utf-8", errors="replace")
    return json.loads(raw)


def fetch_agg_trades_server(symbol: str = "BTCUSDT", limit: int = 500) -> dict:
    """
    نوار معاملات واقعی برای Order Flow.
    خروجی: لیست سازگار با Binance aggTrades (a,p,q,T,m) تا parseAgg در فرانت کار کند.
    """
    symbol = "".join(ch for ch in str(symbol or "BTCUSDT").upper() if ch.isalnum()) or "BTCUSDT"
    limit = max(50, min(1000, int(limit or 500)))
    errors = []

    # 1) Binance Futures
    urls = [
        ("binance-fapi", f"https://fapi.binance.com/fapi/v1/aggTrades?symbol={symbol}&limit={limit}"),
        ("binance-spot", f"https://api.binance.com/api/v3/aggTrades?symbol={symbol}&limit={limit}"),
        ("binance-vision", f"https://data-api.binance.vision/api/v3/aggTrades?symbol={symbol}&limit={limit}"),
    ]

    for src, url in urls:
        try:
            data = _http_get_json(url)
            if isinstance(data, list) and len(data) >= 5:
                return {"ok": True, "source": src, "n": len(data), "trades": data}
            errors.append(f"{src}: empty_or_bad")
        except Exception as e:
            errors.append(f"{src}: {e}")

    # 2) Bybit public recent trades (fallback)
    try:
        bybit_sym = symbol
        url = f"https://api.bybit.com/v5/market/recent-trade?category=linear&symbol={bybit_sym}&limit={min(limit, 1000)}"
        data = _http_get_json(url)
        rows = (data or {}).get("result", {}).get("list") or []
        out = []
        for t in rows:
            price = float(t.get("price") or 0)
            qty = float(t.get("size") or 0)
            ts = int(t.get("time") or 0)
            side_raw = str(t.get("side") or "").lower()
            # Bybit: Buy = تهاجم خریدار → m=false در استاندارد Binance
            is_buyer_maker = side_raw.startswith("s")  # Sell → buyer is maker
            if price > 0 and qty > 0 and ts > 0:
                out.append({
                    "a": t.get("execId") or f"{ts}-{price}",
                    "p": str(price),
                    "q": str(qty),
                    "T": ts,
                    "m": bool(is_buyer_maker),
                })
        if len(out) >= 5:
            out.sort(key=lambda x: x["T"])
            return {"ok": True, "source": "bybit-linear", "n": len(out), "trades": out}
        errors.append("bybit: empty")
    except Exception as e:
        errors.append(f"bybit: {e}")

    return {"ok": False, "source": "none", "n": 0, "trades": [], "errors": errors}


class Handler(BaseHTTPRequestHandler):
    def log_message(self, fmt: str, *args) -> None:
        sys.stdout.write("[brain] " + (fmt % args) + "\n")
        sys.stdout.flush()

    def do_OPTIONS(self) -> None:
        self.send_response(204)
        self.send_header("Access-Control-Allow-Origin", "*")
        self.send_header("Access-Control-Allow-Methods", "GET, OPTIONS")
        self.send_header("Access-Control-Allow-Headers", "*")
        self.end_headers()

    def do_GET(self) -> None:
        global _last
        u = urlparse(self.path)
        path = u.path.rstrip("/") or "/"
        q = parse_qs(u.query)
        sym = (q.get("symbol") or ["BTCUSDT"])[0].upper()
        tf = (q.get("tf") or q.get("interval") or ["15m"])[0]
        try:
            limit = int((q.get("limit") or ["5000"])[0])
        except ValueError:
            limit = 5000
        limit = min(15000, max(200, limit))

        if path in ("/health", "/"):
            _json(self, 200, {
                "ok": True,
                "service": "BitKing-Brain-v4",
                "port": PORT,
                "engines": 7,
                "endpoints": [
                    "/health", "/status", "/cache", "/growth", "/seed",
                    "/analyze", "/signal", "/walkforward",
                    "/bt-scan", "/strat-evo", "/bookt-train", "/lab-analyze",
                    "/candles", "/price", "/radar-status", "/aggTrades", "/depth",
                ],
            })
            return

        if path == "/cache":
            _json(self, 200, {"ok": True, **cache_stats()})
            return

        if path == "/growth":
            _json(self, 200, {"ok": True, **growth_status()})
            return

        if path == "/radar-status":
            try:
                _json(self, 200, audit_radar())
            except Exception as e:
                _json(self, 500, {"ok": False, "error": str(e)})
            return

        if path == "/status":
            with _cache_lock:
                _json(self, 200, {"ok": True, "last": _last, "cache": cache_stats()})
            return

        if path == "/seed":
            try:
                per = min(10000, limit)
                data = bulk_seed(sym, per_tf=per)
                _json(self, 200, {"ok": True, **data})
            except Exception as e:
                _json(self, 500, {"ok": False, "error": str(e)})
            return

        # === Candles جدید (کندل خام از کش/نوبیتکس) ===
        if path == "/price":
            try:
                data = live_price(sym)
                _json(self, 200 if data.get("ok") else 503, data)
            except Exception as e:
                _json(self, 500, {"ok": False, "error": str(e), "price": 0})
            return

        # === Order Flow: نوار معاملات واقعی (aggTrades) ===
        if path == "/aggTrades":
            try:
                try:
                    lim = int((q.get("limit") or ["500"])[0])
                except ValueError:
                    lim = 500
                lim = max(50, min(1000, lim))
                data = fetch_agg_trades_server(sym, lim)
                # برای سازگاری با of-trades.parseAgg: اگر ok بود آرایهٔ خام هم قابل خواندن است
                # فرانت هم object با trades را می‌فهمد (پس از پچ of-trades)
                if data.get("ok") and data.get("trades"):
                    _json(self, 200, data)
                else:
                    _json(self, 503, data)
            except Exception as e:
                _json(self, 500, {"ok": False, "error": str(e), "trades": []})
            return


        if path == "/depth":
            try:
                from brain.data_store import _to_tabdeal_sym, _http_json
                td = _to_tabdeal_sym(sym)
                limit_d = 20
                try:
                    limit_d = min(50, int((q.get("limit") or ["20"])[0]))
                except Exception:
                    pass
                data = None
                for base in ("http://127.0.0.1:8787", "https://api1.tabdeal.org"):
                    for path_d in (
                        f"/r/fapi/v1/depth?symbol={td}&limit={limit_d}",
                        f"/r/fapi/v1/depth?symbol={sym}&limit={limit_d}",
                    ):
                        try:
                            data = _http_json(base + path_d, timeout=6)
                            if data and data.get("bids") and data.get("asks"):
                                break
                        except Exception:
                            data = None
                    if data and data.get("bids"):
                        break
                if data and data.get("bids"):
                    _json(self, 200, {"ok": True, "symbol": sym, "src": "tabdeal", **{k: data[k] for k in data if k in ("bids","asks","lastUpdateId")}})
                else:
                    _json(self, 503, {"ok": False, "error": "depth unavailable"})
            except Exception as e:
                _json(self, 500, {"ok": False, "error": str(e)})
            return

        if path == "/candles":
            try:
                force = (q.get("force") or ["0"])[0].lower() in ("1", "true", "yes")
                candles = load_cached(sym, tf, limit)
                # اگر آخرین کندل با قیمت زنده خیلی فاصله داشت → کش کهنه است (IRT/قدیمی)
                try:
                    lp = live_price(sym)
                    if lp.get("ok") and candles:
                        last_c = float(candles[-1].get("c") or 0)
                        px = float(lp["price"])
                        if px > 0 and last_c > 0 and abs(last_c - px) / px > 0.004:
                            force = True
                except Exception:
                    pass
                if len(candles) < max(30, int(limit * 0.3)):
                    candles = deep_fetch(sym, tf, max(limit, 300))
                elif force and len(candles) < limit:
                    # force سبک: فقط اگر کم است؛ deep سنگین را بلاک نکن
                    try:
                        more = deep_fetch(sym, tf, max(limit, 300))
                        if more and len(more) > len(candles):
                            candles = more
                    except Exception:
                        pass
                src = "cache"
                if candles:
                    src = str(candles[-1].get("src") or "bybit")
                out = []
                for c in candles[-limit:]:
                    out.append({
                        "time": int(c["t"]),
                        "open": float(c["o"]),
                        "high": float(c["h"]),
                        "low": float(c["l"]),
                        "close": float(c["c"]),
                        "volume": float(c.get("v", 0)),
                        "src": c.get("src") or src,
                    })
                _json(self, 200, {
                    "ok": True,
                    "symbol": sym,
                    "tf": tf,
                    "limit": limit,
                    "count": len(out),
                    "src": src,
                    "forced": force,
                    "candles": out,
                })
            except Exception as e:
                _json(self, 500, {"ok": False, "error": str(e)})
            return

        # === BT SCAN جدید ===
        if path == "/bt-scan":
            try:
                result = run_bt_scan(sym, limit=max(300, min(limit, 1000)))
                _json(self, 200, result)
            except Exception as e:
                _json(self, 500, {"ok": False, "error": str(e)})
            return

        # === Strategy Evolver جدید ===
        if path == "/strat-evo":
            try:
                gens = int((q.get("generations") or ["8"])[0])
                gens = max(1, min(30, gens))
                pop = int((q.get("pop") or ["12"])[0])
                pop = max(6, min(20, pop))
                result = run_evolution(sym, generations=gens, pop_size=pop)
                _json(self, 200, result)
            except Exception as e:
                _json(self, 500, {"ok": False, "error": str(e)})
            return

        # === Bookt Trainer جدید ===
        if path == "/bookt-train":
            try:
                result = retrain_bookt(sym, tf=tf, limit=min(2000, max(500, limit)))
                _json(self, 200, result)
            except Exception as e:
                _json(self, 500, {"ok": False, "error": str(e)})
            return

        # === Lab Analysis جدید ===
        if path == "/lab-analyze":
            try:
                result = run_lab_analysis(sym, tf, limit=max(200, min(limit, 1000)))
                with _cache_lock:
                    _last = result
                _json(self, 200, result)
            except Exception as e:
                _json(self, 500, {"ok": False, "error": str(e)})
            return

        # === مسیرهای قبلی ===
        if path in ("/analyze", "/signal", "/walkforward"):
            key = f"{sym}|{tf}|{limit}"
            now = time.time()
            with _cache_lock:
                hit = _cache.get(key)
                if hit and now - hit["at"] < 40:
                    _json(self, 200, hit["data"])
                    return
            try:
                data = analyze(sym, tf, limit)
                if path == "/signal":
                    data = {
                        "ok": True, "symbol": sym, "tf": tf,
                        "signal": data.get("signal"), "bars": data.get("bars"),
                        "multi": data.get("multi"), "ms": data.get("ms"),
                        "source": data.get("source"), "ts": data.get("ts"),
                    }
                elif path == "/walkforward":
                    data = {
                        "ok": True, "symbol": sym, "tf": tf,
                        "walkforward": data.get("walkforward"),
                        "bars": data.get("bars"), "ms": data.get("ms"),
                    }
                with _cache_lock:
                    _cache[key] = {"at": now, "data": data}
                    _last = data
                _json(self, 200, data)
            except Exception as e:
                _json(self, 500, {"ok": False, "error": str(e)})
            return

        _json(self, 404, {
            "ok": False, "error": "not_found",
            "paths": [
                "/health", "/status", "/cache", "/growth", "/seed",
                "/analyze", "/signal", "/walkforward",
                "/bt-scan", "/strat-evo", "/bookt-train", "/lab-analyze",
                "/candles", "/radar-status", "/aggTrades", "/depth",
            ],
        })


def main() -> None:
    try:
        sys.stdout.reconfigure(encoding="utf-8", errors="replace")  # type: ignore[attr-defined]
    except Exception:
        pass
    httpd = ThreadingHTTPServer(("127.0.0.1", PORT), Handler)
    print(f"[brain] BitKing Brain v4 on http://127.0.0.1:{PORT}", flush=True)
    print("[brain] 7 engines · multi-TF · disk cache · deep klines", flush=True)
    print("[brain] endpoints: /price /candles /aggTrades /analyze /bt-scan /strat-evo /bookt-train /lab-analyze", flush=True)
    try:
        httpd.serve_forever()
    except KeyboardInterrupt:
        print("[brain] stop", flush=True)


if __name__ == "__main__":
    main()



================================================================================
FILE: css\components.css
SIZE: 36259
SHA256: F508A0349DC19FB2C474042E51558AEF68414FEB26DE86E9C654D9BECDE5BD26
================================================================================
/**
 * css/components.css
 * BitKing Pro Terminal — دکمه‌ها، فرم‌ها، جدول‌ها، Order Form
 */

/* ═══════════════════════════════════════════ */
/* ─── Buttons ─── */
/* ═══════════════════════════════════════════ */
.btn {
  background: var(--bg3);
  border: 1px solid var(--bd);
  color: var(--tx);
  padding: 6px 11px;
  border-radius: 4px;
  cursor: pointer;
  font-size: 12px;
  font-weight: 600;
  transition: all .15s ease;
  font-family: inherit;
}

.btn:hover {
  background: var(--bg4);
  border-color: var(--tx2);
}

.btn-gn {
  background: var(--gn) !important;
  border: none !important;
  color: #fff !important;
  font-weight: 700;
}

.btn-rd {
  background: var(--rd) !important;
  border: none !important;
  color: #fff !important;
  font-weight: 700;
}

.btn-gn:hover,
.btn-rd:hover {
  filter: brightness(1.1);
}

/* ═══════════════════════════════════════════ */
/* ─── Ticker ─── */
/* ═══════════════════════════════════════════ */
.ticker {
  grid-column: 1 / -1;
  background: var(--bg2);
  display: flex;
  align-items: center;
  gap: 14px;
  padding: 0 10px;
  flex-wrap: wrap;
  font-size: 12px;
}

.ticker .price {
  font-size: 17px;
  font-weight: 800;
  font-variant-numeric: tabular-nums;
}

.ticker .price.up { color: var(--gn); }
.ticker .price.dn { color: var(--rd); }

.ticker .chg {
  font-weight: 700;
  font-size: 13px;
}

.ticker .chg.up { color: var(--gn); }
.ticker .chg.dn { color: var(--rd); }

.ticker .meta {
  color: var(--tx2);
  display: flex;
  gap: 12px;
  flex-wrap: wrap;
  font-size: 12px;
}

.ticker .meta b {
  color: var(--tx);
  font-weight: 700;
}

.dot {
  display: inline-block;
  width: 8px;
  height: 8px;
  border-radius: 50%;
  vertical-align: middle;
  margin-left: 3px;
}

.dot.on {
  background: var(--gn);
  box-shadow: 0 0 6px var(--gn);
}

.dot.off {
  background: var(--tx3);
}

/* ═══════════════════════════════════════════ */
/* ─── Orderbook ─── */
/* ═══════════════════════════════════════════ */
.ob-h {
  display: grid;
  grid-template-columns: 1fr 1fr 1fr;
  color: var(--tx2);
  font-size: 11px;
  padding: 4px 8px;
  border-bottom: 1px solid var(--bd);
  font-weight: 600;
}

.ob-r {
  display: grid;
  grid-template-columns: 1fr 1fr 1fr;
  padding: 2px 8px;
  font-variant-numeric: tabular-nums;
  font-size: 12px;
  position: relative;
  cursor: pointer;
}

.ob-r:hover { background: var(--bg3); }

.ob-r .bar {
  position: absolute;
  top: 0;
  bottom: 0;
  opacity: .2;
  pointer-events: none;
  left: 0;
}

.ob-r.ask .bar { background: var(--rd); }
.ob-r.bid .bar { background: var(--gn); }

.ob-r.ask .pr {
  color: var(--rd);
  font-weight: 600;
}

.ob-r.bid .pr {
  color: var(--gn);
  font-weight: 600;
}

.ob-mid {
  text-align: center;
  padding: 6px;
  font-size: 15px;
  font-weight: 800;
  border-top: 1px solid var(--bd);
  border-bottom: 1px solid var(--bd);
  background: var(--bg2);
  font-variant-numeric: tabular-nums;
}

/* ═══════════════════════════════════════════ */
/* ─── Chart ─── */
/* ═══════════════════════════════════════════ */
#chartBox {
  flex: 1;
  min-height: 200px;
  position: relative;
}

.cload {
  position: absolute;
  inset: 0;
  background: rgba(13, 17, 23, .7);
  display: flex;
  align-items: center;
  justify-content: center;
  color: var(--tx2);
  font-size: 13px;
  z-index: 5;
}

.ctool {
  display: flex;
  gap: 2px;
  padding: 5px 6px;
  background: var(--bg2);
  border-bottom: 1px solid var(--bd);
  align-items: center;
  flex-wrap: wrap;
  flex-shrink: 0;
}

.ctool button {
  background: transparent;
  border: 1px solid transparent;
  color: var(--tx2);
  padding: 4px 8px;
  border-radius: 4px;
  cursor: pointer;
  font-size: 12px;
  font-weight: 600;
  font-family: inherit;
}

.ctool button:hover {
  color: var(--tx);
  background: var(--bg3);
}

.ctool button.on {
  color: #fff;
  background: var(--ac2);
  border-color: var(--ac2);
}

.ind-bar {
  display: flex;
  gap: 4px;
  padding: 4px 8px;
  background: var(--bg2);
  border-bottom: 1px solid var(--bd);
  flex-wrap: wrap;
  align-items: center;
  flex-shrink: 0;
}

.ind-bar span {
  font-size: 11px;
  color: var(--tx2);
  font-weight: 700;
  margin-left: 4px;
}

.ind-bar button {
  padding: 3px 8px;
  font-size: 11px;
  font-weight: 700;
  border-radius: 3px;
  cursor: pointer;
  border: 1px solid var(--bd);
  background: var(--bg3);
  color: var(--tx2);
  font-family: inherit;
}

.ind-bar button.on {
  background: var(--ac2);
  color: #fff;
  border-color: var(--ac2);
}

.ind-bar button:hover {
  border-color: var(--ac);
  color: var(--ac);
}

.rsi-box,
.macd-box {
  height: 80px;
  border-top: 1px solid var(--bd);
  flex-shrink: 0;
  display: none;
}

.rsi-box.show,
.macd-box.show {
  display: block;
}

.macd-box {
  height: 90px;
}

.pred-box {
  display: none;
  padding: 8px 12px;
  background: var(--bg2);
  border-top: 1px solid var(--bd);
  flex-shrink: 0;
  font-size: 12px;
}

.pred-box.show { display: block; }

.pred-box .pred-row {
  display: flex;
  gap: 12px;
  flex-wrap: wrap;
  align-items: center;
}

.pred-box .pred-badge {
  padding: 4px 10px;
  border-radius: 4px;
  font-weight: 800;
  font-size: 13px;
}

.pred-box .pred-badge.up {
  background: var(--gnb);
  color: var(--gn);
}

.pred-box .pred-badge.dn {
  background: var(--rdb);
  color: var(--rd);
}

.pred-box .pred-acc {
  font-weight: 700;
  color: var(--ac);
}

.pred-box .pred-note {
  color: var(--tx2);
  font-size: 11px;
  margin-top: 4px;
}

/* ═══════════════════════════════════════════ */
/* ─── Balance cards ─── */
/* ═══════════════════════════════════════════ */
.bal {
  background: var(--bg3);
  border: 1px solid var(--bd);
  border-radius: 5px;
  padding: 8px 10px;
  margin-bottom: 5px;
}

.bal .lb {
  color: var(--tx2);
  font-size: 11px;
  font-weight: 600;
}

.bal .vl {
  font-size: 16px;
  font-weight: 800;
  font-variant-numeric: tabular-nums;
  margin-top: 2px;
}

/* ═══════════════════════════════════════════ */
/* ─── Tabs & Tables ─── */
/* ═══════════════════════════════════════════ */
.bot {
  grid-column: 1 / -1;
  background: var(--bg);
  display: flex;
  flex-direction: column;
  overflow: hidden;
  min-height: 0;
}

.tabs {
  display: flex;
  background: var(--bg2);
  border-bottom: 1px solid var(--bd);
  flex-shrink: 0;
}

.tabs button {
  background: none;
  border: none;
  color: var(--tx2);
  padding: 8px 14px;
  cursor: pointer;
  font-size: 12px;
  font-weight: 700;
  border-bottom: 3px solid transparent;
  font-family: inherit;
}

.tabs button:hover { color: var(--tx); }

.tabs button.on {
  color: var(--ac);
  border-bottom-color: var(--ac);
}

.tc {
  display: none;
  overflow: auto;
  flex: 1;
  padding: 0 6px;
  min-height: 0;
}

.tc.on { display: block; }

table {
  width: 100%;
  border-collapse: collapse;
  font-size: 12px;
}

th {
  text-align: right;
  color: var(--tx2);
  font-weight: 700;
  padding: 6px 4px;
  border-bottom: 1px solid var(--bd);
  font-size: 11px;
  position: sticky;
  top: 0;
  background: var(--bg);
  z-index: 1;
}

td {
  padding: 5px 4px;
  border-bottom: 1px solid var(--bd);
  font-variant-numeric: tabular-nums;
  font-weight: 500;
}

.lg, .pp {
  color: var(--gn);
  font-weight: 700;
}

.sh, .pn {
  color: var(--rd);
  font-weight: 700;
}

.em {
  color: var(--tx2);
  text-align: center;
  padding: 14px;
  font-size: 12px;
}

/* ═══════════════════════════════════════════ */
/* ─── Toast ─── */
/* ═══════════════════════════════════════════ */
.toast {
  position: fixed;
  bottom: 20px;
  left: 50%;
  transform: translateX(-50%);
  background: var(--bg3);
  border: 1px solid var(--bd);
  padding: 9px 16px;
  border-radius: 6px;
  z-index: 100;
  display: none;
  box-shadow: 0 6px 24px rgba(0, 0, 0, .4);
  font-size: 13px;
  font-weight: 600;
  color: var(--tx);
}

.toast.show { display: block; }
.toast.ok { border-color: var(--gn); }
.toast.er { border-color: var(--rd); }

/* ═══════════════════════════════════════════ */
/* ─── Market mode visibility ─── */
/* ═══════════════════════════════════════════ */
body.mode-spot [data-fut] { display: none !important; }
body.mode-futures #spotFlags { display: none !important; }
body.mode-spot #fundWrap,
body.mode-spot #oiWrap { display: none !important; }
body.mode-spot #tabPosBtn,
body.mode-spot #tabTpslBtn { display: none !important; }
body.mode-futures .type-t [data-fut] { display: inline-block !important; }
body.mode-futures .row2[data-fut] { display: grid !important; }
body.mode-futures .chk-row[data-fut] { display: flex !important; }
body.mode-futures div[data-fut] { display: block !important; }

/* ═══════════════════════════════════════════ */
/* ─── Order Form ─── */
/* ═══════════════════════════════════════════ */
.oform {
  padding: 0;
  border-top: 2px solid var(--bd);
  background: var(--bg2);
  flex: 1;
  display: flex;
  flex-direction: column;
  overflow: hidden;
  min-height: 0;
}

.oform-top {
  padding: 8px 10px 0;
  flex-shrink: 0;
}

.oform-body {
  padding: 0 10px;
  overflow-y: auto;
  flex: 1;
  min-height: 0;
}

.oform-foot {
  padding: 8px 10px;
  flex-shrink: 0;
  border-top: 1px solid var(--bd);
  background: var(--bg2);
}

.side-t {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 5px;
  margin-bottom: 8px;
}

.side-t button {
  padding: 10px;
  border: 2px solid var(--bd);
  background: var(--bg3);
  color: var(--tx2);
  border-radius: 5px;
  cursor: pointer;
  font-weight: 800;
  font-size: 14px;
  transition: all .15s;
  font-family: inherit;
}

.side-t button.on.buy {
  background: var(--gn) !important;
  color: #fff !important;
  border-color: var(--gn) !important;
  box-shadow: 0 2px 8px rgba(63, 185, 80, .35);
}

.side-t button.on.sell {
  background: var(--rd) !important;
  color: #fff !important;
  border-color: var(--rd) !important;
  box-shadow: 0 2px 8px rgba(248, 81, 73, .35);
}

.type-t {
  display: flex;
  flex-wrap: wrap;
  gap: 0;
  margin-bottom: 8px;
  border-bottom: 2px solid var(--bd);
}

.type-t button {
  padding: 7px 10px;
  background: none;
  border: none;
  color: var(--tx2);
  cursor: pointer;
  font-size: 12px;
  font-weight: 700;
  border-bottom: 3px solid transparent;
  margin-bottom: -2px;
  font-family: inherit;
}

.type-t button:hover { color: var(--tx); }

.type-t button.on {
  color: var(--ac);
  border-bottom-color: var(--ac);
}

.tog-row {
  display: flex;
  gap: 4px;
  margin-bottom: 7px;
  flex-wrap: wrap;
}

.tog-row button {
  flex: 1;
  min-width: 55px;
  padding: 6px;
  font-size: 12px;
  font-weight: 700;
  background: var(--bg3);
  border: 2px solid var(--bd);
  color: var(--tx2);
  border-radius: 4px;
  cursor: pointer;
  font-family: inherit;
}

.tog-row button.on {
  border-color: var(--ac);
  color: #fff;
  background: var(--ac2);
}

.lev-row {
  display: flex;
  gap: 4px;
  align-items: center;
  margin-bottom: 6px;
  flex-wrap: wrap;
}

.lev-row input {
  width: 50px;
  text-align: center;
  padding: 5px;
  background: var(--bg3);
  border: 1px solid var(--bd);
  color: var(--tx);
  border-radius: 4px;
  font-size: 13px;
  font-weight: 700;
  font-family: inherit;
}

.lev-btns {
  display: flex;
  gap: 3px;
  flex-wrap: wrap;
}

.lev-btns button {
  padding: 4px 7px;
  font-size: 11px;
  font-weight: 700;
  background: var(--bg3);
  border: 1px solid var(--bd);
  color: var(--tx2);
  border-radius: 3px;
  cursor: pointer;
  font-family: inherit;
}

.lev-btns button.on {
  border-color: var(--ac);
  color: #fff;
  background: var(--ac2);
}

.row2 {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 6px;
}

.fg {
  margin-bottom: 6px;
}

.fg label {
  display: block;
  color: var(--tx2);
  margin-bottom: 3px;
  font-size: 12px;
  font-weight: 600;
}

.fg input,
.fg select {
  width: 100%;
  background: var(--bg3);
  border: 1px solid var(--bd);
  color: var(--tx);
  padding: 7px 9px;
  border-radius: 4px;
  font-size: 13px;
  font-weight: 500;
  font-family: inherit;
}

.fg input:focus,
.fg select:focus {
  outline: none;
  border-color: var(--ac);
  box-shadow: 0 0 0 2px var(--acb);
}

.pct-row {
  display: flex;
  gap: 3px;
  margin-bottom: 6px;
}

.pct-row button {
  flex: 1;
  padding: 5px;
  font-size: 12px;
  font-weight: 700;
  background: var(--bg3);
  border: 1px solid var(--bd);
  color: var(--tx);
  border-radius: 4px;
  cursor: pointer;
  font-family: inherit;
}

.pct-row button:hover {
  border-color: var(--ac);
  color: var(--ac);
  background: var(--acb);
}

.chk-row {
  display: flex;
  gap: 12px;
  margin-bottom: 6px;
  flex-wrap: wrap;
}

.chk-row label {
  display: flex;
  align-items: center;
  gap: 5px;
  color: var(--tx);
  font-size: 12px;
  cursor: pointer;
  font-weight: 600;
}

.chk-row input {
  accent-color: var(--ac);
  width: 15px;
  height: 15px;
}

.notional {
  color: var(--tx);
  font-size: 12px;
  margin-bottom: 7px;
  font-weight: 600;
  background: var(--bg3);
  padding: 5px 8px;
  border-radius: 4px;
  border: 1px solid var(--bd);
}

/* ═══════════════════════════════════════════ */
/* ─── Modal / Drawer (برای مراحل بعد) ─── */
/* ═══════════════════════════════════════════ */
.modal-overlay {
  position: fixed;
  inset: 0;
  background: rgba(0, 0, 0, .65);
  z-index: 200;
  display: none;
  align-items: center;
  justify-content: center;
  padding: 12px;
}

.modal-overlay.open { display: flex; }

.modal {
  background: var(--bg);
  border: 1px solid var(--bd);
  border-radius: 10px;
  width: min(1100px, 96vw);
  max-height: 92vh;
  display: flex;
  flex-direction: column;
  box-shadow: 0 12px 48px rgba(0, 0, 0, .45);
  overflow: hidden;
}

.modal.full {
  width: 96vw;
  height: 92vh;
  max-height: 92vh;
}

.modal-head {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 10px;
  padding: 12px 16px;
  border-bottom: 1px solid var(--bd);
  background: var(--bg2);
  flex-shrink: 0;
}

.modal-head h2 {
  font-size: 16px;
  font-weight: 800;
  margin: 0;
}

.modal-body {
  padding: 12px 16px;
  overflow: auto;
  flex: 1;
  min-height: 0;
}

.modal-close {
  background: var(--bg3);
  border: 1px solid var(--bd);
  color: var(--tx);
  padding: 6px 12px;
  border-radius: 5px;
  cursor: pointer;
  font-weight: 700;
  font-family: inherit;
}

.modal-close:hover {
  border-color: var(--rd);
  color: var(--rd);
}

/* Position Drawer */
.pos-drawer {
  position: fixed;
  bottom: 0;
  left: 0;
  right: 0;
  z-index: 90;
  background: var(--bg2);
  border-top: 2px solid var(--ac);
  box-shadow: 0 -8px 32px rgba(0, 0, 0, .35);
  max-height: 55vh;
  display: none;
  flex-direction: column;
}

.pos-drawer.open { display: flex; }

.pos-drawer .pd-head {
  display: flex;
  align-items: center;
  justify-content: space-between;
  padding: 10px 14px;
  border-bottom: 1px solid var(--bd);
  gap: 10px;
  flex-wrap: wrap;
}

.pos-drawer .pd-head .title {
  font-weight: 800;
  font-size: 15px;
}

.pos-drawer .pd-body {
  padding: 12px 14px;
  overflow: auto;
  flex: 1;
}

.pos-drawer .pd-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(120px, 1fr));
  gap: 8px;
  margin-bottom: 12px;
}

.pos-drawer .pd-card {
  background: var(--bg3);
  border: 1px solid var(--bd);
  border-radius: 6px;
  padding: 8px 10px;
}

.pos-drawer .pd-card .lb {
  font-size: 11px;
  color: var(--tx2);
  font-weight: 600;
}

.pos-drawer .pd-card .vl {
  font-size: 15px;
  font-weight: 800;
  font-variant-numeric: tabular-nums;
  margin-top: 2px;
}

.pos-drawer .pd-actions {
  display: flex;
  gap: 8px;
  flex-wrap: wrap;
  margin-top: 10px;
}

.pos-drawer .pd-actions button {
  flex: 1;
  min-width: 100px;
  padding: 10px;
  font-size: 13px;
  font-weight: 700;
  border-radius: 5px;
  cursor: pointer;
  border: 1px solid var(--bd);
  font-family: inherit;
}

.pos-drawer .pd-actions .close-all {
  background: var(--rd);
  color: #fff;
  border: none;
}

.pos-drawer .pd-actions .close-half {
  background: var(--bg3);
  color: var(--tx);
}

.pos-row { cursor: pointer; }
.pos-row:hover { background: var(--bg3); }
.pos-row.active { background: var(--acb); }
/* ═══════════════════════════════════════════ */
/* ─── Symbol Search Combobox ─── */
/* ═══════════════════════════════════════════ */
.sym-search-wrap {
  position: relative;
  min-width: 180px;
  max-width: 240px;
  flex-shrink: 0;
}

.sym-search-input {
  width: 100%;
  background: var(--bg3);
  border: 1px solid var(--bd);
  color: var(--tx);
  padding: 6px 10px;
  border-radius: 6px;
  font-size: 13px;
  font-weight: 700;
  font-family: inherit;
  transition: border-color .15s, box-shadow .15s;
}

.sym-search-input:focus {
  outline: none;
  border-color: var(--ac);
  box-shadow: 0 0 0 2px var(--acb);
}

.sym-dropdown {
  position: absolute;
  top: 100%;
  left: 0;
  right: 0;
  z-index: 50;
  background: var(--bg2);
  border: 1px solid var(--bd);
  border-radius: 8px;
  max-height: 320px;
  overflow-y: auto;
  margin-top: 4px;
  box-shadow: 0 8px 24px rgba(0, 0, 0, .35);
}

.sym-dropdown .item {
  padding: 8px 12px;
  cursor: pointer;
  font-weight: 700;
  font-size: 13px;
  display: flex;
  justify-content: space-between;
  gap: 8px;
  transition: all .1s;
}

.sym-dropdown .item:hover,
.sym-dropdown .item.active {
  background: var(--acb);
  color: var(--ac);
}

.sym-dropdown .item .base {
  color: var(--tx);
}

.sym-dropdown .item:hover .base {
  color: var(--ac);
}

.sym-dropdown .item .quote {
  color: var(--tx2);
  font-size: 11px;
  font-weight: 600;
}

.sym-dropdown .empty {
  padding: 12px;
  text-align: center;
  color: var(--tx2);
  font-size: 12px;
}

/* ═══════════════════════════════════════════ */
/* ─── Volatility Radar ─── */
/* ═══════════════════════════════════════════ */
/* ═══════════════════════════════════════════ */
/* ─── Volatility Radar ─── */
/* ═══════════════════════════════════════════ */
.vol-radar {
  position: fixed;
  bottom: 72px;
  left: 14px;
  z-index: 200;
  background: var(--bg2);
  border: 1px solid var(--bd);
  border-radius: 12px;
  padding: 10px 12px;
  min-width: 280px;
  max-width: 340px;
  box-shadow: 0 8px 32px rgba(0, 0, 0, .45);
  font-size: 12px;
  display: none;
  animation: vrFadeIn .2s ease-out;
}

@keyframes vrFadeIn {
  from {
    opacity: 0;
    transform: translateY(10px);
  }
  to {
    opacity: 1;
    transform: translateY(0);
  }
}

.vol-radar .vr-head {
  display: flex;
  align-items: center;
  gap: 8px;
  margin-bottom: 8px;
  font-weight: 800;
}

.vol-radar .vr-lamp {
  width: 12px;
  height: 12px;
  border-radius: 50%;
  background: var(--tx3);
  flex-shrink: 0;
  transition: all .3s;
}

.vol-radar .vr-lamp.on {
  background: var(--gn);
  box-shadow: 0 0 10px var(--gn);
  animation: vrBlinkUp 0.8s ease-in-out infinite;
}
.vol-radar .vr-lamp.on-dn {
  background: var(--rd);
  box-shadow: 0 0 10px var(--rd);
  animation: vrBlinkDn 0.8s ease-in-out infinite;
}

@keyframes vrBlinkUp {
  0%, 100% { opacity: 1; box-shadow: 0 0 10px var(--gn); }
  50%      { opacity: .4; box-shadow: 0 0 2px var(--gn); }
}
@keyframes vrBlinkDn {
  0%, 100% { opacity: 1; box-shadow: 0 0 10px var(--rd); }
  50%      { opacity: .4; box-shadow: 0 0 2px var(--rd); }
}

/* لامپ دکمه گرد رادار — چشمک سبز/قرمز */
#volRadarLamp.blink-up {
  animation: vrBtnBlinkUp 0.7s ease-in-out infinite alternate;
}
#volRadarLamp.blink-dn {
  animation: vrBtnBlinkDn 0.7s ease-in-out infinite alternate;
}
@keyframes vrBtnBlinkUp {
  from { box-shadow: 0 0 4px var(--gn); }
  to   { box-shadow: 0 0 16px var(--gn), 0 0 4px #fff; }
}
@keyframes vrBtnBlinkDn {
  from { box-shadow: 0 0 4px var(--rd); }
  to   { box-shadow: 0 0 16px var(--rd), 0 0 4px #fff; }
}

.vol-radar .vr-badge.hot-dn {
  background: rgba(248, 81, 73, 0.2);
  color: var(--rd);
  border-color: var(--rd);
}

.vol-radar .vr-title { flex: 1; }

.vol-radar .vr-badge {
  font-size: 10px;
  padding: 2px 7px;
  border-radius: 4px;
  font-weight: 800;
  background: var(--bg3);
  color: var(--tx2);
  transition: all .15s;
}

.vol-radar .vr-badge.hot {
  background: var(--gnb);
  color: var(--gn);
}

.vol-radar .vr-toggle {
  cursor: pointer;
  font-size: 14px;
  padding: 0 4px;
  color: var(--tx2);
  font-family: inherit;
}

.vol-radar .vr-toggle:hover {
  color: var(--rd);
}

.vol-radar select,
.vol-radar .vr-select {
  width: 100%;
  background: var(--bg3);
  border: 1px solid var(--bd);
  color: var(--tx);
  padding: 7px 8px;
  border-radius: 6px;
  font-size: 12px;
  font-weight: 700;
  cursor: pointer;
  font-family: inherit;
  transition: border-color .15s;
}

.vol-radar .vr-meta {
  margin-top: 8px;
  color: var(--tx2);
  font-size: 11px;
  line-height: 1.5;
  min-height: 40px;
}

.vol-radar .vr-meta b { color: var(--tx); }

.vol-radar .up { color: var(--gn); font-weight: 800; }
.vol-radar .dn { color: var(--rd); font-weight: 800; }

.vol-radar .vr-actions {
  display: flex;
  gap: 6px;
  margin-top: 10px;
}

.vol-radar .vr-actions button {
  flex: 1;
  padding: 7px 6px;
  font-size: 11px;
  font-weight: 700;
  border-radius: 5px;
  border: 1px solid var(--bd);
  background: var(--bg3);
  color: var(--tx);
  cursor: pointer;
  font-family: inherit;
  transition: all .12s;
}

.vol-radar .vr-actions button:hover {
  border-color: var(--ac);
  color: var(--ac);
  transform: translateY(-1px);
}
/* ─── API Inputs ─── */
.hr input[type="password"] {
  transition: border-color .15s, box-shadow .15s;
}

.hr input[type="password"]:focus {
  outline: none;
  border-color: var(--ac);
  box-shadow: 0 0 0 2px var(--acb);
}
/* ═══════════════════════════════════════════ */
/* ─── Position Drawer (کشوی مدیریت پوزیشن) ─── */
/* ═══════════════════════════════════════════ */
.drawer {
  position: fixed;
  top: 0;
  right: -400px; /* مخفی در سمت راست */
  width: 400px;
  height: 100vh;
  background: var(--bg2);
  border-left: 1px solid var(--bd);
  box-shadow: -8px 0 32px rgba(0,0,0,.5);
  z-index: 300;
  transition: right 0.3s ease;
  display: flex;
  flex-direction: column;
}

/* ⭐ کلاس open که Drawer را نمایش می‌دهد */
.drawer.open {
  right: 0;
}

.drawer-head {
  display: flex;
  align-items: center;
  justify-content: space-between;
  padding: 12px 16px;
  background: var(--bg3);
  border-bottom: 1px solid var(--bd);
}

.drawer-head h3 {
  font-size: 14px;
  font-weight: 800;
  margin: 0;
}

.drawer-body {
  flex: 1;
  overflow-y: auto;
  padding: 16px;
}

.drawer-foot {
  display: flex;
  gap: 8px;
  padding: 12px 16px;
  background: var(--bg3);
  border-top: 1px solid var(--bd);
}

/* ── Backtest status sticker ── */
.bt-sticker {
  display: inline-flex;
  align-items: center;
  gap: 6px;
  margin-inline-start: 10px;
  padding: 3px 10px 3px 8px;
  border-radius: 999px;
  border: 1px solid var(--bd);
  background: var(--bg3);
  cursor: pointer;
  font-size: 11px;
  font-weight: 800;
  user-select: none;
  transition: border-color .2s, box-shadow .2s, background .2s;
}
.bt-sticker:hover { border-color: #3a6a9c; }
.bt-dot {
  width: 8px; height: 8px; border-radius: 50%;
  background: #666;
  box-shadow: 0 0 0 0 transparent;
  flex-shrink: 0;
}
.bt-sticker.ready .bt-dot,
.bt-sticker.on .bt-dot {
  background: #22c55e;
  box-shadow: 0 0 8px #22c55eaa;
  animation: btPulse 1.6s ease-in-out infinite;
}
.bt-sticker.running .bt-dot {
  background: #eab308;
  box-shadow: 0 0 8px #eab308aa;
  animation: btPulse 0.7s ease-in-out infinite;
}
.bt-sticker.fail .bt-dot {
  background: #ef4444;
  box-shadow: 0 0 8px #ef4444aa;
}
.bt-sticker.idle .bt-dot { background: #6b7280; }
.bt-label { color: var(--tx); letter-spacing: 0.5px; }
.bt-meta { color: var(--tx2); font-weight: 700; font-size: 10px; max-width: 120px; overflow: hidden; text-overflow: ellipsis; white-space: nowrap; }
.bt-sticker.ready, .bt-sticker.on {
  border-color: #166534;
  background: rgba(34, 197, 94, 0.12);
}
.bt-sticker.running {
  border-color: #a16207;
  background: rgba(234, 179, 8, 0.12);
}
.bt-sticker.fail {
  border-color: #991b1b;
  background: rgba(239, 68, 68, 0.12);
}
@keyframes btPulse {
  0%, 100% { transform: scale(1); opacity: 1; }
  50% { transform: scale(1.25); opacity: 0.75; }
}


/* ── BT SCAN button (چشمک قرمز) ── */
.bt-scan-btn {
  display: inline-flex;
  align-items: center;
  gap: 6px;
  margin-inline-start: 8px;
  padding: 3px 11px 3px 8px;
  border-radius: 999px;
  border: 1px solid #7f1d1d;
  background: rgba(239, 68, 68, 0.12);
  color: #fecaca;
  cursor: pointer;
  font-size: 11px;
  font-weight: 800;
  font-family: inherit;
  user-select: none;
  transition: background .2s, border-color .2s, box-shadow .2s;
}
.bt-scan-btn:hover {
  border-color: #ef4444;
  background: rgba(239, 68, 68, 0.22);
}
.bt-scan-btn .bt-scan-dot {
  width: 8px; height: 8px; border-radius: 50%;
  background: #ef4444;
  box-shadow: 0 0 8px #ef4444;
  flex-shrink: 0;
}
.bt-scan-btn.scanning .bt-scan-dot {
  animation: btScanBlink 0.7s ease-in-out infinite;
}
.bt-scan-btn.scanning {
  border-color: #ef4444;
  background: rgba(239, 68, 68, 0.25);
  box-shadow: 0 0 12px rgba(239, 68, 68, 0.35);
}
.bt-scan-btn.off {
  opacity: 0.75;
  border-color: #7f1d1d;
}
.bt-scan-btn.off .bt-scan-dot {
  animation: none;
  background: #991b1b;
  box-shadow: none;
}
.bt-scan-meta {
  font-size: 10px;
  font-weight: 700;
  color: #fca5a5;
  max-width: 48px;
  overflow: hidden;
  text-overflow: ellipsis;
  white-space: nowrap;
}
@keyframes btScanBlink {
  0%, 100% { opacity: 1; transform: scale(1); box-shadow: 0 0 8px #ef4444; }
  50% { opacity: 0.35; transform: scale(1.35); box-shadow: 0 0 14px #ef4444; }
}

/* Research Worker */
.rw-card{border:1px solid var(--bd);border-radius:10px;padding:10px 12px;margin:8px 0;background:var(--bg3)}
.rw-title{font-weight:800;font-size:13px;margin-bottom:4px}
.rw-meta{font-size:11px;opacity:.8;margin:2px 0}
.rw-hyp{font-size:12px;margin:6px 0;line-height:1.5}
.rw-claims{margin:6px 0 0 16px;font-size:12px;line-height:1.45}
.rw-badge{display:inline-block;padding:1px 6px;border-radius:6px;background:#1a3a5c;color:#7ec8ff;font-size:10px;font-weight:700}
.rw-grid{display:grid;grid-template-columns:1fr 1fr;gap:10px}
@media(max-width:900px){.rw-grid{grid-template-columns:1fr}}

/* Worker learning button — آبی چشمک‌زن */
.rw-learn-btn {
  display: inline-flex;
  align-items: center;
  gap: 6px;
  margin-inline-start: 8px;
  padding: 3px 11px 3px 8px;
  border-radius: 999px;
  border: 1px solid #1e3a8a;
  background: rgba(59, 130, 246, 0.15);
  color: #bfdbfe;
  cursor: pointer;
  font-size: 11px;
  font-weight: 800;
  font-family: inherit;
  user-select: none;
}
.rw-learn-btn:hover {
  border-color: #3b82f6;
  background: rgba(59, 130, 246, 0.28);
}
.rw-learn-btn .rw-learn-dot {
  width: 8px; height: 8px; border-radius: 50%;
  background: #3b82f6;
  box-shadow: 0 0 8px #3b82f6;
  flex-shrink: 0;
}
.rw-learn-btn.learning .rw-learn-dot {
  animation: rwLearnBlink 0.85s ease-in-out infinite;
}
.rw-learn-btn.learning {
  border-color: #3b82f6;
  background: rgba(59, 130, 246, 0.32);
  box-shadow: 0 0 14px rgba(59, 130, 246, 0.4);
}
.rw-learn-btn.off .rw-learn-dot {
  animation: none;
  background: #1e40af;
  box-shadow: none;
  opacity: 0.7;
}
.rw-learn-pct {
  font-size: 10px;
  font-weight: 800;
  color: #93c5fd;
  min-width: 28px;
}
@keyframes rwLearnBlink {
  0%, 100% { opacity: 1; transform: scale(1); box-shadow: 0 0 8px #3b82f6; }
  50% { opacity: 0.35; transform: scale(1.3); box-shadow: 0 0 16px #60a5fa; }
}

/* کارآگاه — چراغ پلیس گردان */
.det-light {
  display: inline-flex;
  align-items: center;
  gap: 6px;
  margin-inline-start: 8px;
  padding: 3px 10px 3px 8px;
  border-radius: 999px;
  border: 1px solid #166534;
  background: rgba(34, 197, 94, 0.15);
  color: #bbf7d0;
  cursor: pointer;
  font-size: 11px;
  font-weight: 800;
  font-family: inherit;
}
.det-light .det-spin {
  width: 10px; height: 10px; border-radius: 50%;
  background: #22c55e;
  box-shadow: 0 0 8px #22c55e;
  animation: detSpin 1.2s linear infinite;
  flex-shrink: 0;
}
.det-light.green {
  border-color: #166534;
  background: rgba(34, 197, 94, 0.18);
  color: #bbf7d0;
}
.det-light.green .det-spin { background: #22c55e; box-shadow: 0 0 10px #22c55e; }
.det-light.yellow {
  border-color: #a16207;
  background: rgba(234, 179, 8, 0.2);
  color: #fef08a;
}
.det-light.yellow .det-spin {
  background: #eab308;
  box-shadow: 0 0 12px #eab308;
  animation: detSpin 0.7s linear infinite;
}
.det-light.red {
  border-color: #991b1b;
  background: rgba(239, 68, 68, 0.22);
  color: #fecaca;
}
.det-light.red .det-spin {
  background: #ef4444;
  box-shadow: 0 0 14px #ef4444;
  animation: detSpin 0.45s linear infinite;
}
.det-meta { font-size: 10px; opacity: 0.9; }
@keyframes detSpin {
  0% { transform: scale(1); opacity: 1; filter: brightness(1); }
  50% { transform: scale(1.35); opacity: 0.55; filter: brightness(1.4); }
  100% { transform: scale(1); opacity: 1; filter: brightness(1); }
}


/* ── Auto Trader ── */
.at-panel {
  position: fixed; top: 56px; left: 50%; transform: translateX(-50%);
  width: min(420px, 96vw); max-height: 80vh; overflow: auto;
  background: #0e1520; border: 1px solid #2a3a50; border-radius: 12px;
  box-shadow: 0 12px 40px rgba(0,0,0,.55); z-index: 9999;
  display: none; flex-direction: column; color: #e8eef7;
  font-family: inherit;
}
.at-head {
  display: flex; align-items: center; gap: 10px;
  padding: 12px 14px; border-bottom: 1px solid #243044;
  background: #121a28; position: sticky; top: 0;
}
.at-mode {
  font-size: 12px; font-weight: 800; padding: 3px 10px; border-radius: 999px;
}
.at-mode.demo { background: #5c4a1a; color: #ffd666; }
.at-mode.live { background: #0d5c2e; color: #7dffa6; }
.at-body { padding: 12px 14px 16px; display: flex; flex-direction: column; gap: 10px; }
.at-row { display: flex; justify-content: space-between; font-size: 13px; opacity: .95; }
.at-lab { display: flex; flex-direction: column; gap: 4px; font-size: 12px; color: #9ab; }
.at-lab input {
  background: #0a1018; border: 1px solid #2a3a50; color: #e8eef7;
  border-radius: 8px; padding: 8px 10px; font-size: 14px;
}
.at-check { font-size: 12px; display: flex; gap: 8px; align-items: center; }
.at-hint { font-size: 11px; color: #7a8a9a; line-height: 1.5; margin: 0; }
.at-actions { display: flex; gap: 8px; }
.at-run {
  flex: 1; background: #1b5e20; color: #fff; font-weight: 800;
  padding: 10px; border-radius: 8px; border: none; cursor: pointer;
}
.at-run.on { background: #b71c1c; }
.at-log {
  margin-top: 6px; max-height: 160px; overflow: auto;
  background: #080c12; border-radius: 8px; padding: 8px;
  font-size: 11px; color: #9ab; font-family: ui-monospace, monospace;
}
.at-log div { padding: 2px 0; border-bottom: 1px solid #15202e; }
#btnAutoTrade.on { background: #1b5e20 !important; color: #fff !important; box-shadow: 0 0 8px #1b5e2088; }
#btnAutoMini.on { background: #0369a1 !important; color: #fff !important; box-shadow: 0 0 8px #0ea5e988; }
/* Smart TF badge */
.smart-tf-badge {
  display: inline-flex; align-items: center; gap: 6px;
  padding: 3px 10px; border-radius: 999px; cursor: pointer;
  font-size: 11px; font-weight: 800; border: 1px solid #2a4a6a;
  background: #122030; color: #9cf; margin-inline-start: 4px;
  user-select: none; white-space: nowrap;
}
.smart-tf-badge .stf-lab { opacity: .75; font-weight: 600; font-size: 10px; }
.smart-tf-badge .stf-val { color: #e8f4ff; }
.smart-tf-badge.good { border-color: #1b7a45; background: #0d2a1a; color: #8f8; }
.smart-tf-badge.good .stf-val { color: #7dffa6; }
.smart-tf-badge.mid { border-color: #7a6a1b; background: #2a2410; color: #fd6; }
.smart-tf-badge.mid .stf-val { color: #ffe08a; }
.smart-tf-badge.bad { border-color: #7a2a2a; background: #2a1212; color: #f99; }
.smart-tf-badge.active { box-shadow: 0 0 10px #1b7a4588; }
.smart-tf-badge:hover { filter: brightness(1.12); }

.ticker .smart-tf-badge {
  margin: 0 8px 0 4px;
  padding: 2px 8px;
  font-size: 10px;
  vertical-align: middle;
}
.ticker .smart-tf-badge .stf-lab { font-size: 9px; }

.api-status-badge {
  display: inline-flex; align-items: center;
  padding: 3px 10px; border-radius: 999px;
  font-size: 11px; font-weight: 800;
  border: 1px solid #555; background: #2a2a2a; color: #ccc;
  margin: 0 4px; white-space: nowrap;
}
.api-status-badge.on {
  border-color: #1b7a45; background: #0d2a1a; color: #7dffa6;
}
.api-status-badge.off {
  border-color: #7a2a2a; background: #2a1212; color: #ff8a80;
}

#volRadarLamp.alive{background:#26a69a!important;box-shadow:0 0 8px rgba(38,166,154,.75)!important}

#volRadarLamp.blink-dn {
  background: #26a69a !important;
  box-shadow: 0 0 12px #26a69a !important;
  animation: volBlinkUp 0.8s ease-in-out infinite alternate;
}

/* BitKing Pro — API menu fully disabled */
#btnOpenApi, #apiConnectModal, #apiStatusBar, #apiStatus,
button[onclick*="openApiConnect"], button[onclick*="connectAPI"] {
  display: none !important;
  visibility: hidden !important;
  pointer-events: none !important;
}

/* Chart indicators: always visible, independent of chart canvas sizing. */
#indBar.ind-bar {
  display: flex !important;
  visibility: visible !important;
  opacity: 1 !important;
  position: relative;
  z-index: 20;
  min-height: 34px;
  height: auto;
  flex: 0 0 auto;
  overflow-x: auto;
  overflow-y: visible;
  white-space: nowrap;
  scrollbar-width: thin;
}
#indBar.ind-bar > span,
#indBar.ind-bar > button {
  display: inline-flex !important;
  visibility: visible !important;
  flex: 0 0 auto;
  align-items: center;
}
#indBar.ind-bar > button[data-ind] {
  min-width: 42px;
  min-height: 26px;
  position: relative;
  z-index: 21;
  pointer-events: auto !important;
  touch-action: manipulation;
}



================================================================================
FILE: css\layout.css
SIZE: 3415
SHA256: 5C26EE6735EE3B6A2633DF1EEAB6D9AAB2FEB80856D80A1EE9E05DC2BDA853CC
================================================================================
/**
 * css/layout.css
 * BitKing Pro Terminal — چیدمان کلی
 */

* { box-sizing: border-box; margin: 0; padding: 0; }

html, body {
  height: 100%;
  overflow: hidden;
}

body {
  font-family: "Segoe UI", Tahoma, system-ui, -apple-system, sans-serif;
  background: var(--bg);
  color: var(--tx);
  font-size: 13px;
  line-height: 1.45;
  transition: background .2s, color .2s;
}

/* ─── Header (دو ردیف — ارتفاع خودکار) ─── */
header, header.app-header {
  background: var(--bg2);
  border-bottom: 1px solid var(--bd);
  height: auto !important;
  min-height: 42px;
  max-height: none !important;
  overflow: visible !important;
  display: flex;
  flex-direction: column;
  align-items: stretch;
  justify-content: flex-start;
  padding: 6px 10px;
  gap: 4px;
}

.logo {
  display: flex;
  align-items: center;
  gap: 8px;
  font-weight: 700;
  font-size: 14px;
  white-space: nowrap;
}

.logo .brand { color: var(--ac); }

.badge {
  font-size: 11px;
  padding: 3px 8px;
  border-radius: 4px;
  font-weight: 600;
}

.badge.fut { background: var(--gnb); color: var(--gn); }
.badge.spt { background: var(--acb); color: var(--ac); }

.mode-b {
  font-size: 11px;
  padding: 3px 8px;
  border-radius: 4px;
  background: var(--yl);
  color: #000;
  font-weight: 600;
}

.hr {
  display: flex;
  gap: 6px;
  align-items: center;
}

/* ─── Market switch ─── */
.mkt-switch {
  display: flex;
  border: 1px solid var(--bd);
  border-radius: 5px;
  overflow: hidden;
}

.mkt-switch button {
  padding: 6px 14px;
  border: none;
  background: var(--bg3);
  color: var(--tx2);
  cursor: pointer;
  font-size: 12px;
  font-weight: 700;
  font-family: inherit;
}

.mkt-switch button.on {
  background: var(--ac2);
  color: #fff;
}

/* ─── Layout grid ─── */
.layout {
  display: grid;
  grid-template-columns: minmax(200px, 240px) minmax(0, 1fr) minmax(280px, 340px);
  grid-template-rows: 40px minmax(0, 1fr) minmax(168px, 22vh); /* پایین: معاملات/پوزیشن دیده شود */
  height: calc(100vh - var(--hdr-h, 90px));
  gap: 1px;
  background: var(--bd);
  min-height: 0;
}

@media (max-width: 1200px) {
  .layout {
    grid-template-columns: minmax(180px, 210px) minmax(0, 1fr) minmax(260px, 300px);
    grid-template-rows: 40px minmax(0, 1fr) minmax(150px, 24vh);
  }
}

@media (max-width: 1100px) {
  .layout {
    grid-template-columns: 1fr;
    grid-template-rows: auto;
    height: auto;
  }
  body { overflow: auto; height: auto; }
}

/* ─── Panels ─── */
.panel {
  background: var(--bg);
  display: flex;
  flex-direction: column;
  overflow: hidden;
  min-height: 0;
}

.ptitle {
  font-size: 12px;
  color: var(--tx2);
  padding: 7px 9px;
  border-bottom: 1px solid var(--bd);
  background: var(--bg2);
  display: flex;
  justify-content: space-between;
  align-items: center;
  font-weight: 700;
  flex-shrink: 0;
}

.pscroll {
  overflow: auto;
  flex: 1;
  padding: 6px 8px;
  min-height: 0;
}

/* ─── Scrollbar ─── */
.pscroll::-webkit-scrollbar,
.oform-body::-webkit-scrollbar,
.tc::-webkit-scrollbar {
  width: 6px;
  height: 6px;
}

.pscroll::-webkit-scrollbar-thumb,
.oform-body::-webkit-scrollbar-thumb,
.tc::-webkit-scrollbar-thumb {
  background: var(--bd);
  border-radius: 4px;
}

.pscroll::-webkit-scrollbar-thumb:hover,
.oform-body::-webkit-scrollbar-thumb:hover {
  background: var(--tx3);
}


================================================================================
FILE: css\main.css
SIZE: 2507
SHA256: C2EC3EAA1338EA9450D9DF8696245556F16D880C8B5F479D033146A0342E050E
================================================================================
/**
 * css/main.css
 * BitKing Pro Terminal — نقطه ورود همه CSS
 */

@import url('variables.css');
@import url('layout.css');
@import url('components.css');
@import url('modals.css');
/* API connected blink */
@keyframes apiBlink {
  0%, 100% { opacity: 1; box-shadow: 0 0 0 0 rgba(76, 175, 80, 0.55); }
  50% { opacity: 0.75; box-shadow: 0 0 10px 2px rgba(76, 175, 80, 0.45); }
}
.api-status-badge.on {
  background: #1b5e20 !important;
  color: #b9f6ca !important;
  border: 1px solid #69f0ae !important;
  animation: apiBlink 1.2s ease-in-out infinite;
  font-weight: 800 !important;
}
.api-status-badge.off {
  background: #3a1a1a !important;
  color: #ff8a80 !important;
  border: 1px solid #c62828 !important;
  animation: none;
}
.mode-b.mode-demo {
  background: #5c4a1a !important;
  color: #ffd666 !important;
  border: 1px solid #c9a227 !important;
}
.mode-b.mode-live {
  background: #0d5c2e !important;
  color: #7dffa6 !important;
  border: 1px solid #69f0ae !important;
}


/* ═══ Header دو طبقه ═══ */
:root { --hdr-h: 88px; }
header.app-header {
  display: flex !important;
  flex-direction: column !important;
  gap: 6px !important;
  padding: 8px 10px !important;
  background: var(--bg2, #0d1218);
  border-bottom: 1px solid var(--bd, #1e2a38);
  flex-shrink: 0;
  height: auto !important;
  overflow: visible !important;
}
header.app-header .hdr-row {
  display: flex !important;
  flex-wrap: wrap;
  align-items: center;
  gap: 6px 8px;
  width: 100%;
  visibility: visible !important;
  opacity: 1 !important;
}
header.app-header .hdr-status { min-height: 34px; }
header.app-header .hdr-tools {
  min-height: 36px;
  padding-top: 6px;
  border-top: 1px solid rgba(255,255,255,0.08);
  display: flex !important;
}
header.app-header .hdr-tools .btn {
  display: inline-flex !important;
  align-items: center;
  justify-content: center;
  padding: 6px 10px;
  font-size: 12px;
  white-space: nowrap;
}

.quality-badge {
  font-size: 11px; font-weight: 900; padding: 4px 10px; border-radius: 999px;
  cursor: pointer; border: 1px solid #c9a227; background: #4a3a10; color: #ffe082;
}
.quality-badge.on { background: #1b5e20; color: #b9f6ca; border-color: #69f0ae; }
.quality-badge.off { background: #333; color: #999; border-color: #555; }

/* پایین — پوزیشن/سفارش همیشه دیده شود */
.layout > .panel.bottom,
.panel.bottom,
#bottomPanel,
.tabs-bottom {
  min-height: 150px !important;
}
.ui-zoom-group .btn { min-width: 32px; }



================================================================================
FILE: css\modals.css
SIZE: 17498
SHA256: 504176BFA4F25102D6DCB297320B845B331C05E8CC353C51A951A35E551303DC
================================================================================
/**
 * css/modals.css
 * BitKing Pro Terminal — مودال‌ها و drawer
 */

.modal-overlay {
  position: fixed;
  inset: 0;
  background: rgba(0, 0, 0, .65);
  z-index: 200;
  display: none;
  align-items: center;
  justify-content: center;
  padding: 12px;
}

.modal-overlay.open { display: flex; }

.modal {
  background: var(--bg);
  border: 1px solid var(--bd);
  border-radius: 10px;
  width: min(1100px, 96vw);
  max-height: 92vh;
  display: flex;
  flex-direction: column;
  box-shadow: 0 12px 48px rgba(0, 0, 0, .45);
  overflow: hidden;
}

.modal.full {
  width: 96vw;
  height: 92vh;
  max-height: 92vh;
}

.modal-head {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 10px;
  padding: 12px 16px;
  border-bottom: 1px solid var(--bd);
  background: var(--bg2);
  flex-shrink: 0;
}

.modal-head h2 {
  font-size: 16px;
  font-weight: 800;
  margin: 0;
}

.modal-body {
  padding: 12px 16px;
  overflow: auto;
  flex: 1;
  min-height: 0;
}

.modal-close {
  background: var(--bg3);
  border: 1px solid var(--bd);
  color: var(--tx);
  padding: 6px 12px;
  border-radius: 5px;
  cursor: pointer;
  font-weight: 700;
  font-family: inherit;
}

.modal-close:hover {
  border-color: var(--rd);
  color: var(--rd);
}

/* ═══════════════════════════════════════════ */
/* ─── Position Drawer ─── */
/* ═══════════════════════════════════════════ */
.pos-drawer {
  position: fixed;
  bottom: 0;
  left: 0;
  right: 0;
  z-index: 90;
  background: var(--bg2);
  border-top: 2px solid var(--ac);
  box-shadow: 0 -8px 32px rgba(0, 0, 0, .35);
  max-height: 55vh;
  display: none;
  flex-direction: column;
}

.pos-drawer.open { display: flex; }

.pos-drawer .pd-head {
  display: flex;
  align-items: center;
  justify-content: space-between;
  padding: 10px 14px;
  border-bottom: 1px solid var(--bd);
  gap: 10px;
  flex-wrap: wrap;
}

.pos-drawer .pd-head .title {
  font-weight: 800;
  font-size: 15px;
}

.pos-drawer .pd-body {
  padding: 12px 14px;
  overflow: auto;
  flex: 1;
}

.pos-drawer .pd-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(120px, 1fr));
  gap: 8px;
  margin-bottom: 12px;
}

.pos-drawer .pd-card {
  background: var(--bg3);
  border: 1px solid var(--bd);
  border-radius: 6px;
  padding: 8px 10px;
}

.pos-drawer .pd-card .lb {
  font-size: 11px;
  color: var(--tx2);
  font-weight: 600;
}

.pos-drawer .pd-card .vl {
  font-size: 15px;
  font-weight: 800;
  font-variant-numeric: tabular-nums;
  margin-top: 2px;
}

.pos-drawer .pd-actions {
  display: flex;
  gap: 8px;
  flex-wrap: wrap;
  margin-top: 10px;
}

.pos-drawer .pd-actions button {
  flex: 1;
  min-width: 100px;
  padding: 10px;
  font-size: 13px;
  font-weight: 700;
  border-radius: 5px;
  cursor: pointer;
  border: 1px solid var(--bd);
  font-family: inherit;
}

.pos-drawer .pd-actions .close-all {
  background: var(--rd);
  color: #fff;
  border: none;
}

.pos-drawer .pd-actions .close-half {
  background: var(--bg3);
  color: var(--tx);
}

.pos-row {
  cursor: pointer;
}

.pos-row:hover {
  background: var(--bg3);
}

.pos-row.active {
  background: var(--acb);
}

/* ═══════════════════════════════════════════ */
/* ─── Balance Modal (ویرایش موجودی دمو) ─── */
/* ═══════════════════════════════════════════ */

#balanceModal .modal {
  animation: balanceModalIn .2s ease-out;
}

@keyframes balanceModalIn {
  from {
    opacity: 0;
    transform: translateY(-20px) scale(.96);
  }
  to {
    opacity: 1;
    transform: translateY(0) scale(1);
  }
}

#balInput {
  transition: border-color .15s, box-shadow .15s;
}

#balInput:focus {
  outline: none;
  border-color: var(--ac) !important;
  box-shadow: 0 0 0 3px var(--acb);
}

/* حذف فلش‌های پیش‌فرض input number */
#balInput::-webkit-outer-spin-button,
#balInput::-webkit-inner-spin-button {
  -webkit-appearance: none;
  margin: 0;
}
#balInput {
  -moz-appearance: textfield;
}

/* دکمه‌های preset و adjust */
#balanceModal .btn {
  font-family: inherit;
  transition: all .12s;
}

#balanceModal .btn:hover {
  transform: translateY(-1px);
  border-color: var(--ac);
  color: var(--ac);
}

/* ═══════════════════════════════════════════ */
/* ─── Scrollbar داخل modal ─── */
/* ═══════════════════════════════════════════ */
.modal-body::-webkit-scrollbar {
  width: 6px;
}

.modal-body::-webkit-scrollbar-thumb {
  background: var(--bd);
  border-radius: 4px;
}

.modal-body::-webkit-scrollbar-thumb:hover {
  background: var(--tx3);
}
/* ═══════════════════════════════════════════ */
/* ─── Analysis Modal ─── */
/* ═══════════════════════════════════════════ */
.an-grid {
  display: grid;
  grid-template-columns: 1.2fr 1fr;
  gap: 12px;
}

@media (max-width: 800px) {
  .an-grid { grid-template-columns: 1fr; }
}

.an-table {
  width: 100%;
  border-collapse: collapse;
  font-size: 12px;
}

.an-table th {
  text-align: right;
  padding: 8px 6px;
  border-bottom: 2px solid var(--bd);
  color: var(--tx2);
  font-weight: 700;
  background: var(--bg2);
  position: static;
}

.an-table td {
  padding: 7px 6px;
  border-bottom: 1px solid var(--bd);
  font-weight: 600;
}

.an-table tr:hover td {
  background: var(--bg3);
}

.sig-buy  { color: var(--gn); font-weight: 800; }
.sig-sell { color: var(--rd); font-weight: 800; }
.sig-neu  { color: var(--tx2); }

.an-summary {
  display: flex;
  gap: 10px;
  flex-wrap: wrap;
  margin-bottom: 12px;
}

.an-card {
  background: var(--bg2);
  border: 1px solid var(--bd);
  border-radius: 8px;
  padding: 10px 14px;
  min-width: 140px;
}

.an-card .lb {
  font-size: 11px;
  color: var(--tx2);
  font-weight: 600;
}

.an-card .vl {
  font-size: 17px;
  font-weight: 800;
  margin-top: 2px;
}

.candle-detail {
  background: var(--bg2);
  border: 1px solid var(--bd);
  border-radius: 10px;
  padding: 10px 12px;
}

.candle-detail h4 {
  font-size: 13px;
  font-weight: 800;
  margin-bottom: 8px;
}

.cd-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(100px, 1fr));
  gap: 6px;
}

.cd-item {
  background: var(--bg3);
  border-radius: 5px;
  padding: 6px 8px;
}

.cd-item .lb {
  font-size: 10px;
  color: var(--tx2);
  font-weight: 600;
}

.cd-item .vl {
  font-size: 13px;
  font-weight: 800;
  font-variant-numeric: tabular-nums;
}
/* ═══════════════════════════════════════════ */
/* ─── Focus Chart Modal ─── */
/* ═══════════════════════════════════════════ */
#focusChartBox {
  width: 100%;
  height: calc(92vh - 140px);
  min-height: 400px;
  background: var(--bg);
  border-radius: 6px;
  overflow: hidden;
}

.focus-tools {
  display: flex;
  gap: 6px;
  flex-wrap: wrap;
  align-items: center;
}

.focus-tools button {
  padding: 6px 12px;
  font-size: 12px;
  font-weight: 700;
  border-radius: 6px;
  border: 1px solid var(--bd);
  background: var(--bg3);
  color: var(--tx);
  cursor: pointer;
  font-family: inherit;
  transition: all .12s;
}

.focus-tools button:hover {
  border-color: var(--ac);
  color: var(--ac);
  transform: translateY(-1px);
}

.focus-tools button.on {
  background: var(--ac2);
  color: #fff;
  border-color: var(--ac2);
}

.focus-ind-bar {
  display: flex !important;
  align-items: center;
  gap: 6px;
  flex-wrap: wrap;
  min-height: 36px;
  padding: 4px 6px;
  margin-bottom: 6px;
  background: var(--bg2);
  border: 1px solid var(--bd);
  border-radius: 6px;
  position: relative;
  z-index: 5;
  overflow-x: auto;
}
.focus-ind-bar span { color: var(--tx2); font-size: 11px; font-weight: 800; white-space: nowrap; }
.focus-ind-bar button {
  min-width: 48px;
  padding: 4px 8px;
  border: 1px solid var(--bd);
  border-radius: 5px;
  background: var(--bg3);
  color: var(--tx2);
  cursor: pointer;
  font: 700 11px inherit;
  pointer-events: auto !important;
  touch-action: manipulation;
}
.focus-ind-bar button:hover { border-color: var(--ac); color: var(--ac); }
.focus-ind-bar button.on { background: var(--ac2); border-color: var(--ac2); color: #fff; }
.focus-ind-bar small { margin-right: auto; color: #d4a72c; font-size: 10px; white-space: nowrap; }

/* #focusModal با کلاس full پر شده */
#focusModal .modal.full {
  width: 96vw;
  height: 92vh;
}
/* ═══════════════════════════════════════════ */
/* ─── Prediction Lab ─── */
/* ═══════════════════════════════════════════ */
.lab-overlay {
  position: fixed;
  inset: 0;
  background: rgba(0, 0, 0, .72);
  z-index: 220;
  display: none;
  align-items: center;
  justify-content: center;
  padding: 8px;
}

.lab-overlay.open { display: flex; }

.lab {
  background: var(--bg);
  border: 1px solid var(--bd);
  border-radius: 12px;
  width: min(1280px, 98vw);
  height: min(94vh, 920px);
  display: flex;
  flex-direction: column;
  overflow: hidden;
  box-shadow: 0 20px 60px rgba(0, 0, 0, .5);
}

.lab-head {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 10px;
  padding: 12px 16px;
  border-bottom: 1px solid var(--bd);
  background: var(--bg2);
  flex-shrink: 0;
  flex-wrap: wrap;
}

.lab-head h2 {
  font-size: 15px;
  font-weight: 800;
  margin: 0;
}

.lab-body {
  display: grid;
  grid-template-columns: 280px 1fr 300px;
  flex: 1;
  min-height: 0;
}

@media (max-width: 1000px) {
  .lab-body {
    grid-template-columns: 1fr;
    overflow: auto;
  }
}

.lab-col {
  overflow: auto;
  border-left: 1px solid var(--bd);
  padding: 10px;
  min-height: 0;
}

.lab-col:first-child { border-left: none; }

.lab-sec { margin-bottom: 12px; }

.lab-sec h3 {
  font-size: 12px;
  font-weight: 800;
  color: var(--tx2);
  margin-bottom: 6px;
  text-transform: uppercase;
  letter-spacing: .3px;
}

/* Engine cards */
.eng-card {
  background: var(--bg2);
  border: 1px solid var(--bd);
  border-radius: 8px;
  padding: 8px 10px;
  margin-bottom: 6px;
}

.eng-card .name {
  font-weight: 800;
  font-size: 12px;
}

.eng-card .out {
  font-size: 12px;
  margin-top: 4px;
  display: flex;
  justify-content: space-between;
  gap: 6px;
  align-items: center;
}

.eng-card .badge {
  padding: 2px 7px;
  border-radius: 4px;
  font-weight: 800;
  font-size: 11px;
}

.badge-buy   { background: var(--gnb); color: var(--gn); }
.badge-sell  { background: var(--rdb); color: var(--rd); }
.badge-hold  { background: var(--bg3); color: var(--tx2); }
.badge-wait  { background: rgba(210,153,34,.15); color: var(--yl); }

/* Signal box */
.sig-box {
  border-radius: 10px;
  padding: 14px;
  text-align: center;
  border: 2px solid var(--bd);
  margin-bottom: 10px;
}

.sig-box.BUY {
  border-color: var(--gn);
  background: var(--gnb);
}

.sig-box.SELL {
  border-color: var(--rd);
  background: var(--rdb);
}

.sig-box.HOLD,
.sig-box.WAIT,
.sig-box.NO_TRADE {
  border-color: var(--bd);
  background: var(--bg2);
}

.sig-box .sig-label {
  font-size: 28px;
  font-weight: 900;
  letter-spacing: 1px;
}

.sig-box .sig-meta {
  font-size: 11px;
  color: var(--tx2);
  margin-top: 6px;
  line-height: 1.5;
}

/* Chart */
#labChart {
  height: 300px;
  border: 1px solid var(--bd);
  border-radius: 8px;
  overflow: hidden;
  background: var(--bg);
}

/* Metrics */
.lab-metrics {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 6px;
}

.lab-metrics .m {
  background: var(--bg2);
  border: 1px solid var(--bd);
  border-radius: 6px;
  padding: 6px 8px;
}

.lab-metrics .m .l {
  font-size: 10px;
  color: var(--tx2);
}

.lab-metrics .m .v {
  font-size: 14px;
  font-weight: 800;
}

/* Table */
.lab-table {
  width: 100%;
  border-collapse: collapse;
  font-size: 11px;
}

.lab-table th,
.lab-table td {
  padding: 5px 4px;
  border-bottom: 1px solid var(--bd);
  text-align: right;
}

.lab-table th {
  color: var(--tx2);
  font-weight: 700;
  background: var(--bg2);
}

/* Run button */
.lab-run {
  background: var(--ac2);
  color: #fff;
  border: none;
  padding: 8px 14px;
  border-radius: 6px;
  font-weight: 800;
  cursor: pointer;
  font-family: inherit;
}

.lab-run:hover { filter: brightness(1.1); }

/* Note */
.lab-note {
  font-size: 10px;
  color: var(--tx2);
  line-height: 1.5;
  margin-top: 8px;
}

/* Config rows */
.cfg-row {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 6px;
  margin-bottom: 4px;
  font-size: 11px;
}

.cfg-row input[type=number] {
  width: 60px;
  padding: 3px 5px;
  border-radius: 4px;
  border: 1px solid var(--bd);
  background: var(--bg);
  color: var(--tx);
  font-family: inherit;
}
/* ═══════════════════════════════════════════ */
/* ─── Signal Change Alert ─── */
/* ═══════════════════════════════════════════ */
.sig-alert {
  position: fixed;
  top: 52px;
  left: 50%;
  transform: translateX(-50%);
  z-index: 200;
  min-width: 320px;
  max-width: 92vw;
  background: var(--bg2);
  border: 2px solid var(--yl);
  border-radius: 10px;
  padding: 14px 20px;
  box-shadow: 0 8px 32px rgba(0, 0, 0, .5);
  display: none;
  text-align: center;
  font-weight: 700;
  color: var(--tx);
}

.sig-alert.show {
  display: block;
  animation: pulseAlert 1s ease infinite alternate;
}

.sig-alert .cd {
  font-size: 30px;
  font-weight: 900;
  color: var(--yl);
  font-variant-numeric: tabular-nums;
  margin: 6px 0;
}

.sig-alert .fromto {
  font-size: 13px;
  margin-top: 6px;
  color: var(--tx);
}

.sig-alert.flip-up {
  border-color: var(--gn);
}

.sig-alert.flip-up .cd {
  color: var(--gn);
}

.sig-alert.flip-dn {
  border-color: var(--rd);
}

.sig-alert.flip-dn .cd {
  color: var(--rd);
}

@keyframes pulseAlert {
  from {
    opacity: .92;
    box-shadow: 0 8px 32px rgba(210, 153, 34, .25);
  }
  to {
    opacity: 1;
    box-shadow: 0 0 24px rgba(210, 153, 34, .5);
  }
}

.sig-alert.flip-up.show {
  animation: pulseAlertUp 1s ease infinite alternate;
}

@keyframes pulseAlertUp {
  from {
    box-shadow: 0 8px 32px rgba(63, 185, 80, .25);
  }
  to {
    box-shadow: 0 0 24px rgba(63, 185, 80, .5);
  }
}

.sig-alert.flip-dn.show {
  animation: pulseAlertDn 1s ease infinite alternate;
}

@keyframes pulseAlertDn {
  from {
    box-shadow: 0 8px 32px rgba(248, 81, 73, .25);
  }
  to {
    box-shadow: 0 0 24px rgba(248, 81, 73, .5);
  }
}
/* ═══════════════════════════════════════════ */
/* ─── Advanced TA v2 ─── */
/* ═══════════════════════════════════════════ */
#advTA {
  max-height: none;
}

#advTA .cd-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(100px, 1fr));
  gap: 6px;
}

#advTA .cd-item {
  background: var(--bg3);
  border-radius: 5px;
  padding: 6px 8px;
}
/* ═══════════════════════════════════════════ */
/* ─── Trend Alert (اعلام خطر روند بزرگ) ─── */
/* ═══════════════════════════════════════════ */
.trend-alert {
  position: fixed;
  bottom: 18px;
  left: 50%;
  transform: translateX(-50%) translateY(120%);
  z-index: 200;
  display: flex;
  align-items: center;
  gap: 10px;
  padding: 12px 22px;
  border-radius: 12px;
  font-size: 14px;
  font-weight: 800;
  color: #fff;
  background: rgba(30, 34, 44, 0.95);
  border: 2px solid transparent;
  box-shadow: 0 8px 28px rgba(0,0,0,.45);
  pointer-events: none;
  opacity: 0;
  transition: transform .35s ease, opacity .35s ease;
  max-width: min(520px, calc(100vw - 32px));
  text-align: center;
  direction: rtl;
}
.trend-alert.show {
  transform: translateX(-50%) translateY(0);
  opacity: 1;
}
.trend-alert.up {
  background: linear-gradient(135deg, #0d3d24, #1a6b3c);
  border-color: #3fb950;
  animation: trendBlinkUp 0.7s ease-in-out infinite alternate;
}
.trend-alert.dn {
  background: linear-gradient(135deg, #4a1515, #8b2222);
  border-color: #f85149;
  animation: trendBlinkDn 0.7s ease-in-out infinite alternate;
}
.trend-alert .ta-icon {
  font-size: 20px;
}
@keyframes trendBlinkUp {
  from { box-shadow: 0 0 8px rgba(63,185,80,.35); }
  to   { box-shadow: 0 0 28px rgba(63,185,80,.85); }
}
@keyframes trendBlinkDn {
  from { box-shadow: 0 0 8px rgba(248,81,73,.35); }
  to   { box-shadow: 0 0 28px rgba(248,81,73,.85); }
}



================================================================================
FILE: css\variables.css
SIZE: 897
SHA256: C2975558071D9328D956012678984BA7D9D3E76F581DE98AC67315A9A75A8E58
================================================================================
/**
 * css/variables.css
 * BitKing Pro Terminal — متغیرهای CSS (تم روشن/تاریک)
 */

:root, [data-theme="dark"] {
  --bg: #0d1117;
  --bg2: #161b22;
  --bg3: #21262d;
  --bg4: #30363d;
  --bd: #30363d;
  --tx: #e6edf3;
  --tx2: #8b949e;
  --tx3: #6e7681;
  --gn: #3fb950;
  --gnb: rgba(63, 185, 80, .2);
  --rd: #f85149;
  --rdb: rgba(248, 81, 73, .2);
  --yl: #d29922;
  --ac: #58a6ff;
  --ac2: #1f6feb;
  --acb: rgba(88, 166, 255, .18);
  --chart-bg: #0d1117;
  --grid: #21262d;
}

[data-theme="light"] {
  --bg: #f6f8fa;
  --bg2: #ffffff;
  --bg3: #eaeef2;
  --bg4: #d0d7de;
  --bd: #d0d7de;
  --tx: #1f2328;
  --tx2: #656d76;
  --tx3: #8c959f;
  --gn: #1a7f37;
  --gnb: rgba(26, 127, 55, .15);
  --rd: #cf222e;
  --rdb: rgba(207, 34, 46, .12);
  --yl: #9a6700;
  --ac: #0969da;
  --ac2: #0550ae;
  --acb: rgba(9, 105, 218, .12);
  --chart-bg: #ffffff;
  --grid: #eaeef2;
}


================================================================================
FILE: data\backtest_results\backtest_15m.json
SIZE: 663
SHA256: FF2DC253963968D274CED9EAF0BE5586DC6F4A257BCF8F0E9EC546657050604A
================================================================================
{
  "tf": "15m",
  "success": true,
  "timestamp": "2026-10-04T11:36:13.611538",
  "n_candles": 200000,
  "test_size": 500,
  "elapsed_sec": 2465.27574,
  "mae_close": 0.1135188611062401,
  "rmse_close": 0.1689330431230371,
  "mae_high": 0.09966692079661779,
  "mae_low": 0.10257272377363359,
  "direction_accuracy": 0.519774011299435,
  "direction_accuracy_strong": 0.5035460992907801,
  "coverage": 0.35470941883767537,
  "neutral_rate": 0.12424849699398798,
  "hit_rate_1pct": 0.9979959919839679,
  "hit_rate_05pct": 0.9819639278557114,
  "hit_rate_02pct": 0.8356713426853707,
  "avg_confidence": 39.39590161349249,
  "n_predictions": 499
}


================================================================================
FILE: data\backtest_results\backtest_1d.json
SIZE: 659
SHA256: 825D1EC1E0C92C979550349C39FF3C84DE7239A74189BFE8104EE83AD9EFE965
================================================================================
{
  "tf": "1d",
  "success": true,
  "timestamp": "2026-10-04T17:14:42.776120",
  "n_candles": 3333,
  "test_size": 500,
  "elapsed_sec": 332.451223,
  "mae_close": 1.5985466175569538,
  "rmse_close": 2.238589082446804,
  "mae_high": 1.4223000729592625,
  "mae_low": 1.8388593909785704,
  "direction_accuracy": 0.5989847715736041,
  "direction_accuracy_strong": 0.5989010989010989,
  "coverage": 0.39478957915831664,
  "neutral_rate": 0.1523046092184369,
  "hit_rate_1pct": 0.40480961923847697,
  "hit_rate_05pct": 0.23446893787575152,
  "hit_rate_02pct": 0.09218436873747494,
  "avg_confidence": 53.5037772616062,
  "n_predictions": 499
}


================================================================================
FILE: data\backtest_results\backtest_1h.json
SIZE: 661
SHA256: 9234A302DB8AFDCEAFCC2F43FBA2011E00C038F9B3B768902EB3A9B1CB7EA351
================================================================================
{
  "tf": "1h",
  "success": true,
  "timestamp": "2026-10-04T19:59:00.961554",
  "n_candles": 79849,
  "test_size": 500,
  "elapsed_sec": 935.398448,
  "mae_close": 0.2432183657803016,
  "rmse_close": 0.3753344513260624,
  "mae_high": 0.23871050378600828,
  "mae_low": 0.24888431097342015,
  "direction_accuracy": 0.5555555555555556,
  "direction_accuracy_strong": 0.5587188612099644,
  "coverage": 0.5951903807615231,
  "neutral_rate": 0.16432865731462926,
  "hit_rate_1pct": 0.9779559118236473,
  "hit_rate_05pct": 0.8877755511022044,
  "hit_rate_02pct": 0.6032064128256514,
  "avg_confidence": 46.68058241190591,
  "n_predictions": 499
}


================================================================================
FILE: data\backtest_results\backtest_1m.json
SIZE: 636
SHA256: 483AEEC4CE5C5120759D6DD651B10F08B12A35D6CE4BFE9922DD19D8889DF7FF
================================================================================
{
  "tf": "1m",
  "success": true,
  "timestamp": "2026-10-04T15:44:03.599324",
  "n_candles": 100000,
  "test_size": 500,
  "elapsed_sec": 1068.007556,
  "mae_close": 0.03255623265349057,
  "rmse_close": 0.04592119760005157,
  "mae_high": 0.02092008861863192,
  "mae_low": 0.02048345377212478,
  "direction_accuracy": 0.5291479820627802,
  "direction_accuracy_strong": 0.5283018867924528,
  "coverage": 0.4468937875751503,
  "neutral_rate": 0.32665330661322645,
  "hit_rate_1pct": 1.0,
  "hit_rate_05pct": 1.0,
  "hit_rate_02pct": 0.9959919839679359,
  "avg_confidence": 43.104631297817846,
  "n_predictions": 499
}


================================================================================
FILE: data\backtest_results\backtest_30m.json
SIZE: 664
SHA256: F699DFF1A4181DAB5EAEA6D90799C5E667F2A3272EBB3E904456A02CC1C847AE
================================================================================
{
  "tf": "30m",
  "success": true,
  "timestamp": "2026-10-04T17:03:37.442585",
  "n_candles": 100000,
  "test_size": 500,
  "elapsed_sec": 1129.91277,
  "mae_close": 0.18390639197898048,
  "rmse_close": 0.2846265501187704,
  "mae_high": 0.17434639565613327,
  "mae_low": 0.1753232672511583,
  "direction_accuracy": 0.5352112676056338,
  "direction_accuracy_strong": 0.5555555555555556,
  "coverage": 0.42685370741482964,
  "neutral_rate": 0.13627254509018036,
  "hit_rate_1pct": 0.9919839679358717,
  "hit_rate_05pct": 0.9478957915831663,
  "hit_rate_02pct": 0.687374749498998,
  "avg_confidence": 38.635605877519396,
  "n_predictions": 499
}


================================================================================
FILE: data\backtest_results\backtest_4h.json
SIZE: 659
SHA256: 07E9C087CE300D13941E9BD250DBF855DDDF77FE3345B86C11E7A1A133D1AB23
================================================================================
{
  "tf": "4h",
  "success": true,
  "timestamp": "2026-10-04T15:54:18.308320",
  "n_candles": 19979,
  "test_size": 500,
  "elapsed_sec": 478.174154,
  "mae_close": 0.46730316474661465,
  "rmse_close": 0.7202885552869825,
  "mae_high": 0.4733075007021634,
  "mae_low": 0.47956533672757923,
  "direction_accuracy": 0.5804597701149425,
  "direction_accuracy_strong": 0.5870967741935483,
  "coverage": 0.3486973947895792,
  "neutral_rate": 0.156312625250501,
  "hit_rate_1pct": 0.8997995991983968,
  "hit_rate_05pct": 0.657314629258517,
  "hit_rate_02pct": 0.35070140280561124,
  "avg_confidence": 42.92664177306215,
  "n_predictions": 499
}


================================================================================
FILE: data\backtest_results\backtest_5m.json
SIZE: 665
SHA256: 6B8939577087D83A994245B8947EAA1A0A9CC6955F2E337ECE7E8CEBDD5D8227
================================================================================
{
  "tf": "5m",
  "success": true,
  "timestamp": "2026-10-04T12:13:41.939933",
  "n_candles": 200000,
  "test_size": 500,
  "elapsed_sec": 2072.373895,
  "mae_close": 0.07466068143243991,
  "rmse_close": 0.11744029929266415,
  "mae_high": 0.06108433951455599,
  "mae_low": 0.06081709959744355,
  "direction_accuracy": 0.5231481481481481,
  "direction_accuracy_strong": 0.5051546391752577,
  "coverage": 0.43286573146292584,
  "neutral_rate": 0.4529058116232465,
  "hit_rate_1pct": 0.9979959919839679,
  "hit_rate_05pct": 0.9939879759519038,
  "hit_rate_02pct": 0.9438877755511023,
  "avg_confidence": 40.71937039288493,
  "n_predictions": 499
}


================================================================================
FILE: data\backtest_results\summary.json
SIZE: 5492
SHA256: 1DA4736F63C525B0368E45A72E871838AB9935DC2206FF04D7BA0A070448FF25
================================================================================
{
  "timestamp": "2026-10-03T10:30:55.628363",
  "elapsed_sec": 1444.81325,
  "timeframes": {
    "1m": {
      "tf": "1m",
      "success": true,
      "timestamp": "2026-10-03T10:10:01.814752",
      "n_candles": 100000,
      "test_size": 100,
      "elapsed_sec": 187.786043,
      "mae_close": 0.027295471542236056,
      "rmse_close": 0.03672396839959603,
      "mae_high": 0.017776812128495387,
      "mae_low": 0.015363135849344236,
      "direction_accuracy": 0.5333333333333333,
      "direction_accuracy_strong": 0.6666666666666666,
      "coverage": 0.45454545454545453,
      "neutral_rate": 0.35353535353535354,
      "hit_rate_1pct": 1.0,
      "hit_rate_05pct": 1.0,
      "hit_rate_02pct": 1.0,
      "avg_confidence": 42.973672973030254,
      "n_predictions": 99
    },
    "5m": {
      "tf": "5m",
      "success": true,
      "timestamp": "2026-10-03T10:16:40.024599",
      "n_candles": 200000,
      "test_size": 100,
      "elapsed_sec": 396.898452,
      "mae_close": 0.07957589483716206,
      "rmse_close": 0.1189327694421139,
      "mae_high": 0.06217377898139865,
      "mae_low": 0.05993625928144885,
      "direction_accuracy": 0.425,
      "direction_accuracy_strong": 0.46875,
      "coverage": 0.40404040404040403,
      "neutral_rate": 0.3333333333333333,
      "hit_rate_1pct": 1.0,
      "hit_rate_05pct": 0.98989898989899,
      "hit_rate_02pct": 0.9090909090909091,
      "avg_confidence": 40.136880944238044,
      "n_predictions": 99
    },
    "15m": {
      "tf": "15m",
      "success": true,
      "timestamp": "2026-10-03T10:23:16.287611",
      "n_candles": 200000,
      "test_size": 100,
      "elapsed_sec": 394.928829,
      "mae_close": 0.13676369574364478,
      "rmse_close": 0.21887488438746147,
      "mae_high": 0.1259387212933663,
      "mae_low": 0.13390944757687237,
      "direction_accuracy": 0.47058823529411764,
      "direction_accuracy_strong": 0.375,
      "coverage": 0.3434343434343434,
      "neutral_rate": 0.16161616161616163,
      "hit_rate_1pct": 0.98989898989899,
      "hit_rate_05pct": 0.9595959595959596,
      "hit_rate_02pct": 0.7878787878787878,
      "avg_confidence": 39.51868610302216,
      "n_predictions": 99
    },
    "30m": {
      "tf": "30m",
      "success": true,
      "timestamp": "2026-10-03T10:26:18.796087",
      "n_candles": 100000,
      "test_size": 100,
      "elapsed_sec": 181.58184,
      "mae_close": 0.17943021762688874,
      "rmse_close": 0.28841632090313735,
      "mae_high": 0.17500476138015253,
      "mae_low": 0.16780230604636176,
      "direction_accuracy": 0.46511627906976744,
      "direction_accuracy_strong": 0.4411764705882353,
      "coverage": 0.43434343434343436,
      "neutral_rate": 0.12121212121212122,
      "hit_rate_1pct": 0.98989898989899,
      "hit_rate_05pct": 0.9494949494949495,
      "hit_rate_02pct": 0.7171717171717171,
      "avg_confidence": 37.530881262602904,
      "n_predictions": 99
    },
    "1h": {
      "tf": "1h",
      "success": true,
      "timestamp": "2026-10-03T10:28:51.921024",
      "n_candles": 79849,
      "test_size": 100,
      "elapsed_sec": 152.218326,
      "mae_close": 0.27811113883785576,
      "rmse_close": 0.381731120416107,
      "mae_high": 0.23416881737753167,
      "mae_low": 0.262854132904942,
      "direction_accuracy": 0.43902439024390244,
      "direction_accuracy_strong": 0.40540540540540543,
      "coverage": 0.41414141414141414,
      "neutral_rate": 0.13131313131313133,
      "hit_rate_1pct": 0.9797979797979798,
      "hit_rate_05pct": 0.8484848484848485,
      "hit_rate_02pct": 0.5151515151515151,
      "avg_confidence": 39.33500154245696,
      "n_predictions": 99
    },
    "4h": {
      "tf": "4h",
      "success": true,
      "timestamp": "2026-10-03T10:29:58.573630",
      "n_candles": 19979,
      "test_size": 100,
      "elapsed_sec": 66.036572,
      "mae_close": 0.49669007404945864,
      "rmse_close": 0.7537015267495392,
      "mae_high": 0.5161805609755188,
      "mae_low": 0.5220369184961666,
      "direction_accuracy": 0.5384615384615384,
      "direction_accuracy_strong": 0.6363636363636364,
      "coverage": 0.3939393939393939,
      "neutral_rate": 0.1111111111111111,
      "hit_rate_1pct": 0.8787878787878788,
      "hit_rate_05pct": 0.6161616161616161,
      "hit_rate_02pct": 0.29292929292929293,
      "avg_confidence": 43.33906462075073,
      "n_predictions": 99
    },
    "1d": {
      "tf": "1d",
      "success": true,
      "timestamp": "2026-10-03T10:30:55.551696",
      "n_candles": 3333,
      "test_size": 100,
      "elapsed_sec": 56.38759,
      "mae_close": 1.362667872784099,
      "rmse_close": 1.908236535004799,
      "mae_high": 1.3525353198648498,
      "mae_low": 1.4658723203060362,
      "direction_accuracy": 0.4722222222222222,
      "direction_accuracy_strong": 0.4722222222222222,
      "coverage": 0.36363636363636365,
      "neutral_rate": 0.030303030303030304,
      "hit_rate_1pct": 0.48484848484848486,
      "hit_rate_05pct": 0.30303030303030304,
      "hit_rate_02pct": 0.10101010101010101,
      "avg_confidence": 49.3554091560611,
      "n_predictions": 99
    }
  },
  "averages": {
    "direction_accuracy": 0.4776779998035546,
    "direction_accuracy_strong": 0.49508348589230944,
    "coverage": 0.4011544011544011,
    "neutral_rate": 0.1774891774891775
  }
}


================================================================================
FILE: data\brain_cache\_growth.json
SIZE: 122
SHA256: 21513B6A695E80450A1D0BE3B878C9E3E2AD94AF0BC4CFE9B19434D4E075ABDA
================================================================================
{"total_added": 23997, "last": {"symbol": "BTCUSDT", "tf": "1h", "added": 2999, "ts": 1795376887376}, "bars_total": 23997}


================================================================================
FILE: data\research\bookt-experience.json
SIZE: 6992
SHA256: 3F3E05EA9513085B4FF13FA51B09D2297E6B1E46B62CB8399B8354A45CFC2008
================================================================================
{
  "version": 4,
  "source": "multi-source (binance)",
  "samples": 2651395,
  "bars_total": 2653003,
  "strong_samples": 0,
  "distribution": {},
  "patterns": {},
  "regimes": {},
  "rules": [
    {
      "id": "highwave_avoid",
      "when": "pattern=HighWave",
      "action": "avoid",
      "weight": 0.9
    },
    {
      "id": "high_vol_avoid",
      "when": "regime=high_vol",
      "action": "avoid",
      "weight": 0.95
    },
    {
      "id": "trend_follow",
      "when": "regime=trend",
      "action": "follow_momentum",
      "weight": 0.65
    }
  ],
  "lessons": [
    "آموزش از 1 منبع: binance",
    "مجموع 2,653,003 کندل"
  ],
  "train_report": {
    "1m": {
      "rf_train_acc": 0.6265406867862986,
      "rf_test_acc": 0.5342382429784455,
      "n": 1224799,
      "importances": [
        0.060568786563397106,
        0.0556544229655652,
        0.051563070818441484,
        0.05154691584504949,
        0.06585205819812907,
        0.051845681127003,
        0.060704782692762194,
        0.05215759368684453,
        0.054051822100429865,
        0.05374849472132647,
        0.04949946184756391,
        0.0016906330076154469,
        0.051831565099121596,
        0.056715543583871,
        0.08845443565463976,
        0.043341389316985585,
        0.05080833274011124,
        0.04578531769212093,
        0.05417969233902216
      ],
      "logit_test_acc": 0.5177580013063358
    },
    "3m": {
      "rf_train_acc": 0.7322437239272389,
      "rf_test_acc": 0.5150071462601239,
      "n": 419799,
      "importances": [
        0.050941678774337244,
        0.06308665848311405,
        0.05906035109086795,
        0.05680639027332769,
        0.05651875386627267,
        0.05874340931783529,
        0.051393231812346146,
        0.05676500782554584,
        0.05851474430482367,
        0.06135699495560806,
        0.0562303529379923,
        0.0016903838390895632,
        0.059287589723950374,
        0.05585620439084015,
        0.05963138237406711,
        0.04656739928781457,
        0.04692629743421789,
        0.051888397588451644,
        0.04873477171949778
      ],
      "logit_test_acc": 0.5077298713673177
    },
    "5m": {
      "rf_train_acc": 0.7267917067404321,
      "rf_test_acc": 0.5159480705097665,
      "n": 419799,
      "importances": [
        0.0502255252687428,
        0.061286029220474394,
        0.0628088439745921,
        0.056904401967356855,
        0.05263242495545831,
        0.05572342320613871,
        0.050972519711346476,
        0.05519158305574411,
        0.05796883552149061,
        0.06741642946799899,
        0.054958442964269334,
        0.002307415903312738,
        0.06741729185246693,
        0.05225007174646247,
        0.054923487126705646,
        0.047932175832729816,
        0.04803320861029067,
        0.05171426159661597,
        0.04933362801780303
      ],
      "logit_test_acc": 0.4975107193901858
    },
    "15m": {
      "rf_train_acc": 0.7335448118603777,
      "rf_test_acc": 0.5261296477267439,
      "n": 322334,
      "importances": [
        0.054827883675715845,
        0.07692182339360534,
        0.058972353580078796,
        0.051991469437178896,
        0.04802231187188851,
        0.05494455772290722,
        0.053667310956183045,
        0.04963157153656788,
        0.052384487280341445,
        0.05945427585839117,
        0.05180266616290309,
        0.0023141436367576456,
        0.06489369727473057,
        0.04817251254731139,
        0.04800522193507275,
        0.05333200972742471,
        0.052785387516749833,
        0.04889473790912695,
        0.06898157797706499
      ],
      "logit_test_acc": 0.519940434640979
    },
    "30m": {
      "rf_train_acc": 0.774189042371566,
      "rf_test_acc": 0.5227999379171193,
      "n": 161075,
      "importances": [
        0.05994398276201952,
        0.07224709222987143,
        0.05469205695041726,
        0.05109877563444087,
        0.04918302344574798,
        0.05589760480425594,
        0.0632952501740233,
        0.04933075529427937,
        0.05324037602847098,
        0.054871039844567024,
        0.05190179328730411,
        0.0020681659282796015,
        0.05902843128072042,
        0.049673194142355624,
        0.0493403849799236,
        0.05418896893819777,
        0.052733586820524224,
        0.05305445005276527,
        0.0642110674018357
      ],
      "logit_test_acc": 0.5222101505509855
    },
    "1h": {
      "rf_train_acc": 0.8000372919806703,
      "rf_test_acc": 0.5251087632069609,
      "n": 80447,
      "importances": [
        0.059033444646234584,
        0.07425420093452519,
        0.05787917765506822,
        0.05141644436826168,
        0.049136421444212396,
        0.05498295008988868,
        0.05690211156473047,
        0.050553141015267984,
        0.05254952493718964,
        0.052443436453295716,
        0.051698075589207144,
        0.0021821161754504983,
        0.05727168025569972,
        0.05025535683135932,
        0.048904738397295165,
        0.054966898034182136,
        0.05233646585987288,
        0.05287046928875856,
        0.07036334645949999
      ],
      "logit_test_acc": 0.5120571783716594
    },
    "4h": {
      "rf_train_acc": 0.8414367060884801,
      "rf_test_acc": 0.5320320320320321,
      "n": 19977,
      "importances": [
        0.06218382171879394,
        0.06008353327404314,
        0.054659563628855636,
        0.05132893451281854,
        0.050677392767307164,
        0.05313355686614484,
        0.05873458283697123,
        0.05285919779058326,
        0.05394076252368195,
        0.050152943965649614,
        0.052856521760573025,
        0.0023119319742177656,
        0.0579429608540738,
        0.05140346826201339,
        0.05196761087022114,
        0.05520261904568011,
        0.054524061224769216,
        0.05111994164642209,
        0.0749165944771801
      ],
      "logit_test_acc": 0.5267767767767768
    },
    "1d": {
      "rf_train_acc": 0.9119273301737757,
      "rf_test_acc": 0.5007898894154819,
      "n": 3165,
      "importances": [
        0.051015298312643016,
        0.05326850718359942,
        0.05330194538989301,
        0.0541730102439476,
        0.05556719104540118,
        0.05839895929389593,
        0.05818934031766203,
        0.05795221844664977,
        0.05480298387848007,
        0.05175352028749021,
        0.052273533960096284,
        0.003362182551043613,
        0.054104050322536686,
        0.05381510027070209,
        0.05735207601235741,
        0.06913457902902949,
        0.049773664341712764,
        0.04705252561252864,
        0.06470931350033098
      ],
      "logit_test_acc": 0.4802527646129542
    }
  },
  "trained_at": "2026-11-03T20:10:09Z"
}


================================================================================
FILE: data\research\knowledge_base.json
SIZE: 7592
SHA256: 691FE0BEB68F4644A16A8D19431AA6C90E925A6A52AEF00722D7119935E8A665
================================================================================
{
  "version": 2,
  "updatedAt": "2026-10-29T23:00:00Z",
  "fullParseMode": "structured_lessons",
  "note": "PDF خام در بسته نیست؛ دانش به‌صورت structured claims از منابع پروژه + bookt CSV استخراج شده. tools/ingest_books.py برای PDF محلی.",
  "books": [
    {
      "id": "hudson-urquhart-2021",
      "title": "Hudson & Urquhart — Evidence-Based Technical Analysis principles",
      "status": "structured",
      "parsed": true,
      "claims": [
        {
          "text": "OOS ضعیف → فقط STRONG + آستانه بالاتر",
          "action": "only_strong",
          "weight": 0.9
        },
        {
          "text": "آستانه را با Walk-Forward تنظیم کن نه با حس",
          "action": "raise_threshold",
          "weight": 0.7
        },
        {
          "text": "نرخ برد بدون هزینه معامله معیار نیست",
          "action": "fee_aware",
          "weight": 0.85
        },
        {
          "text": "از انتخاب پسینی بهترین بازه پرهیز کن",
          "action": "no_p_hacking",
          "weight": 0.8
        }
      ]
    },
    {
      "id": "orderflow-crypto",
      "title": "Order Flow / Volume principles for crypto",
      "status": "structured",
      "parsed": true,
      "claims": [
        {
          "text": "ضعف جهت → وزن حجم/delta را بالا ببر",
          "action": "prefer_volume",
          "weight": 0.75
        },
        {
          "text": "delta خلاف قیمت = واگرایی محتمل",
          "action": "flow_divergence",
          "weight": 0.7
        },
        {
          "text": "نوسان HighWave → آستانه بالاتر / AVOID",
          "action": "raise_threshold",
          "weight": 0.6
        },
        {
          "text": "imbalance سفارش‌کتاب کوتاه‌مدت است نه سیگنال روزانه",
          "action": "ob_short_horizon",
          "weight": 0.55
        }
      ]
    },
    {
      "id": "bookt-results",
      "title": "bookt historical decisions (CSV experience)",
      "status": "loaded_from_csv",
      "parsed": true,
      "claims": [
        {
          "text": "Prefer 30m/1h for live edge",
          "action": "prefer_tf_30m",
          "weight": 0.8
        },
        {
          "text": "Meta must use fee-adjusted barriers",
          "action": "fee_aware",
          "weight": 0.85
        },
        {
          "text": "HighWave → caution / AVOID bias",
          "action": "raise_threshold",
          "weight": 0.65
        },
        {
          "text": "AVOID majority in range regime",
          "action": "only_strong",
          "weight": 0.7
        }
      ]
    }
  ],
  "sources": [
    {
      "id": "bookt",
      "title": "bookt experience bot",
      "type": "csv"
    },
    {
      "id": "hudson-urquhart-2021",
      "title": "Technical trading and cryptocurrencies",
      "authors": [
        "Robert Hudson",
        "Andrew Urquhart"
      ],
      "year": 2021,
      "venue": "Annals of Operations Research",
      "doi": "10.1007/s10479-019-03357-1",
      "status": "partially_processed",
      "coverage_note": "Abstract + intro extracted; full 15k-rule study not fully parsed yet",
      "key_claims": [
        {
          "claim": "Large sets of technical trading rules show predictability/profitability across BTC and other cryptos in sample.",
          "type": "author_claim",
          "implication": "Must control data-snooping; many rules inflate false discovery.",
          "testable": true
        },
        {
          "claim": "Breakeven transaction costs matter; profitability shrinks with realistic costs.",
          "type": "author_claim",
          "implication": "WF/backtests must include fees (already in demo terminal).",
          "testable": true
        }
      ],
      "title_fa": "معاملات تکنیکال و رمزارزها",
      "status_fa": "جزئی پردازش‌شده"
    },
    {
      "id": "orderflow-crypto-jfm",
      "title": "Order flow and cryptocurrency returns",
      "authors": [
        "Anastasopoulos et al."
      ],
      "year": 2025,
      "venue": "Journal of Financial Markets (Elsevier)",
      "status": "partially_processed",
      "coverage_note": "Abstract + intro",
      "key_claims": [
        {
          "claim": "World order flow has explanatory and predictive power for crypto returns; can dominate fundamentals OOS, especially with non-linear ML.",
          "type": "author_claim",
          "implication": "CVD/order-flow engines in Lab are scientifically motivated; prioritize volume imbalance features.",
          "testable": true
        }
      ],
      "title_fa": "جریان سفارش و بازده رمزارز",
      "status_fa": "جزئی پردازش‌شده"
    }
  ],
  "rules": [
    {
      "id": "hudson-urquhart-2021_only_strong_0",
      "from": "hudson-urquhart-2021",
      "text": "OOS ضعیف → فقط STRONG + آستانه بالاتر",
      "action": "only_strong",
      "weight": 0.9
    },
    {
      "id": "hudson-urquhart-2021_raise_threshold_1",
      "from": "hudson-urquhart-2021",
      "text": "آستانه را با Walk-Forward تنظیم کن نه با حس",
      "action": "raise_threshold",
      "weight": 0.7
    },
    {
      "id": "hudson-urquhart-2021_fee_aware_2",
      "from": "hudson-urquhart-2021",
      "text": "نرخ برد بدون هزینه معامله معیار نیست",
      "action": "fee_aware",
      "weight": 0.85
    },
    {
      "id": "hudson-urquhart-2021_no_p_hacking_3",
      "from": "hudson-urquhart-2021",
      "text": "از انتخاب پسینی بهترین بازه پرهیز کن",
      "action": "no_p_hacking",
      "weight": 0.8
    },
    {
      "id": "orderflow-crypto_prefer_volume_0",
      "from": "orderflow-crypto",
      "text": "ضعف جهت → وزن حجم/delta را بالا ببر",
      "action": "prefer_volume",
      "weight": 0.75
    },
    {
      "id": "orderflow-crypto_flow_divergence_1",
      "from": "orderflow-crypto",
      "text": "delta خلاف قیمت = واگرایی محتمل",
      "action": "flow_divergence",
      "weight": 0.7
    },
    {
      "id": "orderflow-crypto_raise_threshold_2",
      "from": "orderflow-crypto",
      "text": "نوسان HighWave → آستانه بالاتر / AVOID",
      "action": "raise_threshold",
      "weight": 0.6
    },
    {
      "id": "orderflow-crypto_ob_short_horizon_3",
      "from": "orderflow-crypto",
      "text": "imbalance سفارش‌کتاب کوتاه‌مدت است نه سیگنال روزانه",
      "action": "ob_short_horizon",
      "weight": 0.55
    },
    {
      "id": "bookt-results_prefer_tf_30m_0",
      "from": "bookt-results",
      "text": "Prefer 30m/1h for live edge",
      "action": "prefer_tf_30m",
      "weight": 0.8
    },
    {
      "id": "bookt-results_fee_aware_1",
      "from": "bookt-results",
      "text": "Meta must use fee-adjusted barriers",
      "action": "fee_aware",
      "weight": 0.85
    },
    {
      "id": "bookt-results_raise_threshold_2",
      "from": "bookt-results",
      "text": "HighWave → caution / AVOID bias",
      "action": "raise_threshold",
      "weight": 0.65
    },
    {
      "id": "bookt-results_only_strong_3",
      "from": "bookt-results",
      "text": "AVOID majority in range regime",
      "action": "only_strong",
      "weight": 0.7
    }
  ],
  "booksParsed": 3,
  "claimsCount": 12
}


================================================================================
FILE: data\research\train_million\summary.json
SIZE: 712
SHA256: 9E86695E1B20018DD67DCD2E52300DA64DC2B8C9B075F512B1876E1350003482
================================================================================
{
  "bars_total": 48000,
  "by_tf": {
    "1m": 15000,
    "5m": 10000,
    "15m": 10000,
    "1h": 8000,
    "4h": 5000
  },
  "train_report": {
    "1m": {
      "train_acc": 0.5218371607515657,
      "test_acc": 0.5257181028724115,
      "n": 14969
    },
    "5m": {
      "train_acc": 0.5058307210031348,
      "test_acc": 0.5125376128385155,
      "n": 9969
    },
    "15m": {
      "train_acc": 0.5082131661442006,
      "test_acc": 0.49498495486459376,
      "n": 9969
    },
    "1h": {
      "train_acc": 0.5019607843137255,
      "test_acc": 0.5037641154328732,
      "n": 7969
    },
    "4h": {
      "train_acc": 0.4920754716981132,
      "test_acc": 0.482897384305835,
      "n": 4969
    }
  }
}


================================================================================
FILE: data\research\train_multi\summary.json
SIZE: 6447
SHA256: A54C52B73B14CCF01C7246AD442EF70A08CF9F91C68AFA3EF80B429C5E3743EE
================================================================================
{
  "bars_total": 2653003,
  "by_tf": {
    "1m": 1225000,
    "3m": 420000,
    "5m": 420000,
    "15m": 322535,
    "30m": 161276,
    "1h": 80648,
    "4h": 20178,
    "1d": 3366
  },
  "train_report": {
    "1m": {
      "rf_train_acc": 0.6265406867862986,
      "rf_test_acc": 0.5342382429784455,
      "n": 1224799,
      "importances": [
        0.060568786563397106,
        0.0556544229655652,
        0.051563070818441484,
        0.05154691584504949,
        0.06585205819812907,
        0.051845681127003,
        0.060704782692762194,
        0.05215759368684453,
        0.054051822100429865,
        0.05374849472132647,
        0.04949946184756391,
        0.0016906330076154469,
        0.051831565099121596,
        0.056715543583871,
        0.08845443565463976,
        0.043341389316985585,
        0.05080833274011124,
        0.04578531769212093,
        0.05417969233902216
      ],
      "logit_test_acc": 0.5177580013063358
    },
    "3m": {
      "rf_train_acc": 0.7322437239272389,
      "rf_test_acc": 0.5150071462601239,
      "n": 419799,
      "importances": [
        0.050941678774337244,
        0.06308665848311405,
        0.05906035109086795,
        0.05680639027332769,
        0.05651875386627267,
        0.05874340931783529,
        0.051393231812346146,
        0.05676500782554584,
        0.05851474430482367,
        0.06135699495560806,
        0.0562303529379923,
        0.0016903838390895632,
        0.059287589723950374,
        0.05585620439084015,
        0.05963138237406711,
        0.04656739928781457,
        0.04692629743421789,
        0.051888397588451644,
        0.04873477171949778
      ],
      "logit_test_acc": 0.5077298713673177
    },
    "5m": {
      "rf_train_acc": 0.7267917067404321,
      "rf_test_acc": 0.5159480705097665,
      "n": 419799,
      "importances": [
        0.0502255252687428,
        0.061286029220474394,
        0.0628088439745921,
        0.056904401967356855,
        0.05263242495545831,
        0.05572342320613871,
        0.050972519711346476,
        0.05519158305574411,
        0.05796883552149061,
        0.06741642946799899,
        0.054958442964269334,
        0.002307415903312738,
        0.06741729185246693,
        0.05225007174646247,
        0.054923487126705646,
        0.047932175832729816,
        0.04803320861029067,
        0.05171426159661597,
        0.04933362801780303
      ],
      "logit_test_acc": 0.4975107193901858
    },
    "15m": {
      "rf_train_acc": 0.7335448118603777,
      "rf_test_acc": 0.5261296477267439,
      "n": 322334,
      "importances": [
        0.054827883675715845,
        0.07692182339360534,
        0.058972353580078796,
        0.051991469437178896,
        0.04802231187188851,
        0.05494455772290722,
        0.053667310956183045,
        0.04963157153656788,
        0.052384487280341445,
        0.05945427585839117,
        0.05180266616290309,
        0.0023141436367576456,
        0.06489369727473057,
        0.04817251254731139,
        0.04800522193507275,
        0.05333200972742471,
        0.052785387516749833,
        0.04889473790912695,
        0.06898157797706499
      ],
      "logit_test_acc": 0.519940434640979
    },
    "30m": {
      "rf_train_acc": 0.774189042371566,
      "rf_test_acc": 0.5227999379171193,
      "n": 161075,
      "importances": [
        0.05994398276201952,
        0.07224709222987143,
        0.05469205695041726,
        0.05109877563444087,
        0.04918302344574798,
        0.05589760480425594,
        0.0632952501740233,
        0.04933075529427937,
        0.05324037602847098,
        0.054871039844567024,
        0.05190179328730411,
        0.0020681659282796015,
        0.05902843128072042,
        0.049673194142355624,
        0.0493403849799236,
        0.05418896893819777,
        0.052733586820524224,
        0.05305445005276527,
        0.0642110674018357
      ],
      "logit_test_acc": 0.5222101505509855
    },
    "1h": {
      "rf_train_acc": 0.8000372919806703,
      "rf_test_acc": 0.5251087632069609,
      "n": 80447,
      "importances": [
        0.059033444646234584,
        0.07425420093452519,
        0.05787917765506822,
        0.05141644436826168,
        0.049136421444212396,
        0.05498295008988868,
        0.05690211156473047,
        0.050553141015267984,
        0.05254952493718964,
        0.052443436453295716,
        0.051698075589207144,
        0.0021821161754504983,
        0.05727168025569972,
        0.05025535683135932,
        0.048904738397295165,
        0.054966898034182136,
        0.05233646585987288,
        0.05287046928875856,
        0.07036334645949999
      ],
      "logit_test_acc": 0.5120571783716594
    },
    "4h": {
      "rf_train_acc": 0.8414367060884801,
      "rf_test_acc": 0.5320320320320321,
      "n": 19977,
      "importances": [
        0.06218382171879394,
        0.06008353327404314,
        0.054659563628855636,
        0.05132893451281854,
        0.050677392767307164,
        0.05313355686614484,
        0.05873458283697123,
        0.05285919779058326,
        0.05394076252368195,
        0.050152943965649614,
        0.052856521760573025,
        0.0023119319742177656,
        0.0579429608540738,
        0.05140346826201339,
        0.05196761087022114,
        0.05520261904568011,
        0.054524061224769216,
        0.05111994164642209,
        0.0749165944771801
      ],
      "logit_test_acc": 0.5267767767767768
    },
    "1d": {
      "rf_train_acc": 0.9119273301737757,
      "rf_test_acc": 0.5007898894154819,
      "n": 3165,
      "importances": [
        0.051015298312643016,
        0.05326850718359942,
        0.05330194538989301,
        0.0541730102439476,
        0.05556719104540118,
        0.05839895929389593,
        0.05818934031766203,
        0.05795221844664977,
        0.05480298387848007,
        0.05175352028749021,
        0.052273533960096284,
        0.003362182551043613,
        0.054104050322536686,
        0.05381510027070209,
        0.05735207601235741,
        0.06913457902902949,
        0.049773664341712764,
        0.04705252561252864,
        0.06470931350033098
      ],
      "logit_test_acc": 0.4802527646129542
    }
  }
}


================================================================================
FILE: env_loader.py
SIZE: 790
SHA256: 9D918AB87627E0FF1801940D71DD6F557A275A5EAE8A1BE871EC430D234D4D45
================================================================================
"""Small dependency-free .env loader for local bridge processes."""
from __future__ import annotations
import os
from pathlib import Path


def load_dotenv(path: str | Path | None = None) -> dict[str, str]:
    file_path = Path(path or (Path(__file__).resolve().parent / ".env"))
    loaded: dict[str, str] = {}
    if not file_path.exists():
        return loaded
    for raw in file_path.read_text(encoding="utf-8").splitlines():
        line = raw.strip()
        if not line or line.startswith("#") or "=" not in line:
            continue
        key, value = line.split("=", 1)
        key = key.strip()
        value = value.strip().strip('"').strip("'")
        if key:
            loaded[key] = value
            os.environ.setdefault(key, value)
    return loaded


load_dotenv()



================================================================================
FILE: FIX_PROXY.bat
SIZE: 542
SHA256: C0DFF86860DD356D6C97FA3D0468C51BE14EB3ECE65B6152976F614563006C35
================================================================================
@echo off
chcp 65001 >nul
cd /d "%~dp0"
echo Fixing proxy.py for Windows console...
py -3 -c "from pathlib import Path;p=Path('proxy.py');t=p.read_text(encoding='utf-8');t=t.replace(chr(0x1F680),'');t=t.replace('\u2192','->');p.write_text(t,encoding='utf-8');print('proxy.py cleaned')"
if errorlevel 1 python -c "from pathlib import Path;p=Path('proxy.py');t=p.read_text(encoding='utf-8');t=t.replace(chr(0x1F680),'');t=t.replace('\u2192','->');p.write_text(t,encoding='utf-8');print('proxy.py cleaned')"
echo Done. Now run: py main.py
pause



================================================================================
FILE: index.html
SIZE: 62295
SHA256: 1828AD3B173D7709364C5F082EAC342883C5C870628EF2EA076D717AE80FDB8E
================================================================================
<!DOCTYPE html>
<html lang="fa" dir="rtl" data-theme="dark">
<head>
  <link rel="icon" href="favicon.ico" type="image/x-icon">
  <meta charset="UTF-8"/>
  <meta name="viewport" content="width=device-width,initial-scale=1"/>
  <meta http-equiv="Cache-Control" content="no-cache, no-store, must-revalidate"/>
  <meta http-equiv="Pragma" content="no-cache"/>
  <title>♛ BitKing Pro · اسپات + فیوچرز</title>

  <link rel="stylesheet" href="css/main.css?v=1202">
  

  <script src="https://cdn.jsdelivr.net/npm/lightweight-charts@4.2.0/dist/lightweight-charts.standalone.production.js"></script>
  <script>
    if (typeof LightweightCharts === 'undefined') {
      document.write('<script src="https://cdnjs.cloudflare.com/ajax/libs/lightweight-charts/4.2.0/lightweight-charts.standalone.production.js"><\/script>');
    }
    if (typeof LightweightCharts === 'undefined') {
      document.write('<script src="https://unpkg.com/lightweight-charts@4.2.0/dist/lightweight-charts.standalone.production.js"><\/script>');
    }
  </script>

  <style id="hdr-fix">
    header.app-header{height:auto!important;min-height:78px!important;overflow:visible!important;display:flex!important;flex-direction:column!important}
    header.app-header .hdr-row{display:flex!important;flex-wrap:wrap!important;width:100%!important}
    header.app-header .hdr-tools{display:flex!important;border-top:1px solid rgba(255,255,255,.1);padding-top:6px;gap:6px}
    .layout{height:calc(100vh - 88px)!important}
  
@keyframes fcTimerBlink { 0%,100%{opacity:1} 50%{opacity:.35} }
#fcCandleTimerGlass.up { color:#22c55e; border-color:rgba(34,197,94,.45); }
#fcCandleTimerGlass.down { color:#ef4444; border-color:rgba(239,68,68,.45); }
#fcCandleTimerGlass.blink #fcDirDot { animation: fcTimerBlink .8s ease-in-out infinite; }
#fcCandleTimerGlass.warning #fcCandleTimer { color:#fbbf24; animation: fcTimerBlink .6s ease-in-out infinite; }
</style>

  <!-- ═══ Veto Menu Styles (اصلاح شده) ═══ -->
  <style>
  .veto-menu{
    position:fixed !important; 
    z-index: 999999 !important;
    min-width:320px; max-width:380px;
    background: #141928 !important; /* پس‌زمینه کاملاً مات */
    border: 2px solid #6a5a9c !important;
    border-radius:14px; 
    box-shadow:0 20px 50px rgba(0,0,0,0.9) !important;
    color:#e8eef7; font-family:inherit; overflow:hidden;
    animation:vetoIn .18s ease-out;
  }
  @keyframes vetoIn{from{opacity:0;transform:translateY(-6px) scale(.98)}to{opacity:1;transform:translateY(0) scale(1)}}
  .veto-menu-head{
    display:flex;align-items:center;justify-content:space-between;
    padding:10px 14px;font-weight:800;font-size:13px;
    background:rgba(90,70,160,.5);border-bottom:1px solid rgba(140,120,220,.5);
  }
  .veto-menu-body{padding:8px 10px;max-height:60vh;overflow-y:auto}
  .veto-row{
    display:flex;align-items:center;justify-content:space-between;gap:10px;
    padding:9px 10px;border-radius:10px;margin-bottom:6px;
    background:#1e2536;border:1px solid #3a4555;
    transition:background .15s;
  }
  .veto-row:hover{background:#2a3348}
  .veto-row .info{flex:1;min-width:0}
  .veto-row .title{font-size:12.5px;font-weight:800;color:#e8eef7}
  .veto-row .sub{font-size:10.5px;color:#8a93b0;margin-top:2px;white-space:nowrap;overflow:hidden;text-overflow:ellipsis}
  .veto-switch{
    flex-shrink:0;width:46px;height:26px;border-radius:13px;border:none;cursor:pointer;
    background:#3a2a2a;position:relative;transition:background .2s;
  }
  .veto-switch::after{
    content:'';position:absolute;top:3px;left:3px;width:20px;height:20px;border-radius:50%;
    background:#c4b5fd;transition:transform .2s, background .2s;
  }
  .veto-switch.on{background:#1f5c3a}
  .veto-switch.on::after{transform:translateX(20px);background:#66ffa6}
  .veto-menu-foot{
    display:flex;gap:6px;padding:8px 10px;border-top:1px solid rgba(140,120,220,.25);
    background:rgba(90,70,160,.12);
  }
  .veto-btn-mini{
    flex:1;padding:6px;font-size:11px;font-weight:800;border-radius:8px;cursor:pointer;
    border:1px solid rgba(140,120,220,.4);background:rgba(255,255,255,.04);color:#c4b5fd;
  }
  .veto-btn-mini.on{background:#1f5c3a;color:#66ffa6;border-color:#2a7a4a}

  /* 🆕 دکمه پروفایل هوشمند */
  .veto-smart-btn{
    width:100%; padding:8px; margin-bottom:8px;
    background: linear-gradient(135deg, #1f5c3a, #2a7a4a);
    color:#66ffa6; border:1px solid #2a7a4a; border-radius:8px;
    font-size:11px; font-weight:800; cursor:pointer;
    display:flex; align-items:center; justify-content:center; gap:6px;
    transition: all .2s;
  }
  .veto-smart-btn:hover{ background: linear-gradient(135deg, #2a7a4a, #3a9a6a); transform:translateY(-1px); }
  .veto-smart-btn.off{ background:#2a2a2a; color:#8a93b0; border-color:#3a3a3a; }

  /* 🆕 استایل منوهای شیشه‌ای کوچک */
  .mini-menu {
    position: fixed;
    z-index: 999999;
    min-width: 220px;
    background: #141928; /* مات */
    border: 2px solid #4a4a5a;
    border-radius: 12px;
    box-shadow: 0 10px 30px rgba(0,0,0,0.8);
    color: #e8eef7;
    font-family: inherit;
    display: none;
    animation: miniMenuIn 0.18s ease-out;
  }
  @keyframes miniMenuIn { from { opacity: 0; transform: translateY(-5px) scale(0.98); } to { opacity: 1; transform: translateY(0) scale(1); } }

  .mini-menu-head {
    display: flex; align-items: center; justify-content: space-between;
    padding: 8px 12px; font-weight: 800; font-size: 12px;
    background: rgba(255,255,255,0.05); border-bottom: 1px solid rgba(255,255,255,0.1);
    border-radius: 10px 10px 0 0;
  }
  .mini-menu-head button { background: none; border: none; color: #a0a8c0; font-size: 14px; cursor: pointer; }
  
  .mini-menu-body { padding: 10px; font-size: 11px; color: #a0a8c0; line-height: 1.6; }
  
  .mini-badge {
    display: inline-block; padding: 2px 6px; border-radius: 4px; font-weight: 800; font-size: 10px; margin-left: 4px;
  }
  .mini-badge.on { background: rgba(38, 166, 154, 0.2); color: #26a69a; }
  .mini-badge.off { background: rgba(239, 83, 80, 0.2); color: #ef5350; }

  /* ═══ 🆕 استایل تایمر و پیش‌بینی شیشه‌ای ═══ */
    /* ═══ 🆕 استایل تایمر و پیش‌بینی شیشه‌ای ═══ */
  .glass-widget {
    background: rgba(20, 25, 35, 0.6);
    backdrop-filter: blur(12px);
    -webkit-backdrop-filter: blur(12px);
    border: 1px solid rgba(255, 255, 255, 0.1);
    border-radius: 12px;
    padding: 6px 14px;
    display: inline-flex;
    align-items: center;
    box-shadow: 0 4px 15px rgba(0, 0, 0, 0.3);
    font-family: inherit;
    direction: rtl;
    /* 🆕 اصلاح موقعیت دقیق در سمت چپ */
    position: absolute;
    top: 14px;
    left: 14px; /* ← تغییر از right به left */
    z-index: 100; /* ← اطمینان از اینکه روی چارت قرار می‌گیرد */
    transition: all 0.3s ease;
  }
  .glass-content { display: flex; align-items: center; gap: 12px; }
  .timer-section { display: flex; flex-direction: column; align-items: center; justify-content: center; }
  .timer-label { font-size: 10px; color: #8b949e; margin-bottom: 2px; }
  .timer-value { font-size: 18px; font-weight: bold; font-variant-numeric: tabular-nums; color: #fff; letter-spacing: 1px; transition: color 0.3s ease; }
  .glass-divider { width: 1px; height: 30px; background: linear-gradient(to bottom, transparent, rgba(255,255,255,0.2), transparent); }
  .prediction-section { display: flex; flex-direction: column; align-items: flex-start; justify-content: center; min-width: 80px; }
  .pred-label { font-size: 10px; color: #8b949e; margin-bottom: 2px; }
  .pred-value { font-size: 16px; font-weight: bold; transition: all 0.3s ease; }

  @keyframes pulse-green {
    0% { box-shadow: 0 0 0 0 rgba(38, 166, 154, 0.4); border-color: rgba(38, 166, 154, 0.5); }
    70% { box-shadow: 0 0 0 10px rgba(38, 166, 154, 0); border-color: rgba(38, 166, 154, 0.8); }
    100% { box-shadow: 0 0 0 0 rgba(38, 166, 154, 0); border-color: rgba(255, 255, 255, 0.1); }
  }
  @keyframes pulse-red {
    0% { box-shadow: 0 0 0 0 rgba(239, 83, 80, 0.4); border-color: rgba(239, 83, 80, 0.5); }
    70% { box-shadow: 0 0 0 10px rgba(239, 83, 80, 0); border-color: rgba(239, 83, 80, 0.8); }
    100% { box-shadow: 0 0 0 0 rgba(239, 83, 80, 0); border-color: rgba(255, 255, 255, 0.1); }
  }
  .glass-widget.bullish { animation: pulse-green 2s infinite; border-color: rgba(38, 166, 154, 0.4); }
  .glass-widget.bullish .pred-value { color: var(--gn); text-shadow: 0 0 8px rgba(38,166,154,0.5); }
  .glass-widget.bearish { animation: pulse-red 2s infinite; border-color: rgba(239, 83, 80, 0.4); }
  .glass-widget.bearish .pred-value { color: var(--rd); text-shadow: 0 0 8px rgba(239,83,80,0.5); }
  .timer-value.warning { color: var(--rd); }
  </style>
</head>
<body>

<header class="app-header">
  <!-- ردیف ۱: برند + وضعیت -->
  <div class="hdr-row hdr-status">
    <div class="logo">
      <span class="brand">♛ BitKing</span> Pro
      <span class="badge fut" id="modeBadgeLabel">فیوچرز</span>
    </div>
    <span class="mode-b mode-demo" id="modeBadge">دمو</span>
    <span id="stratEvoBadge" class="evo-badge" title="بهترین استراتژی · کلیک=جزئیات">🧬 EVO</span>
    <span class="bt-sticker" id="btSticker" title="بک‌تست Walk-forward" onclick="openWalkForwardPanel()">
      <span class="bt-dot" id="btDot"></span>
      <span class="bt-label" id="btLabel">BT</span>
      <span class="bt-meta" id="btMeta">—</span>
    </span>
    <button type="button" class="bt-scan-btn off" id="btScanBtn" onclick="toggleBTScan()" title="اسکنر بک‌تست همه TFها">
      <span class="bt-scan-dot"></span>
      <span class="bt-scan-label">BT SCAN</span>
      <span class="bt-scan-meta" id="btScanMeta"></span>
    </button>
    <button type="button" class="btn smart-boot-btn" id="btnSmartBoot"
      onclick="window.runSmartBootstrap && window.runSmartBootstrap()"
      title="یک‌کلیک: BT SCAN + SmartBT + بهترین TF (auto) + Worker — بدون VETO"
      style="font-weight:900;background:linear-gradient(135deg,#1a4a3a,#2a6a4a);color:#9ff5c8;border:1px solid #3a9a6a;padding:4px 10px;border-radius:8px;cursor:pointer">
      ⚡ SMART
    </button>
    <span id="smartTfBadge" class="smart-tf-badge" title="بهترین TF · کلیک=سوییچ · راست‌کلیک=روشن/خاموش">
      <span class="stf-lab">بهترین TF</span>
      <span class="stf-val">—</span>
    </span>
    <button type="button" class="rw-learn-btn off" id="rwLearnBtn" onclick="toggleWorkerLearning()" title="Worker یادگیری">
      <span class="rw-learn-dot"></span>
      <span class="rw-learn-label">WORKER</span>
      <span class="rw-learn-pct" id="rwLearnPct">0%</span>
    </button>
    <button type="button" class="det-light green" id="detLight" onclick="openDetectivePanel()" title="کارآگاه سیستم">
      <span class="det-spin"></span>
      <span class="det-label" id="detLightLabel">سالم</span>
    </button>
    <div class="mkt-toggle">
      <button id="btnFut" class="on" onclick="setMarket('futures')">فیوچرز</button>
      <button id="btnSpot" onclick="setMarket('spot')">اسپات</button>
    </div>
  </div>

  <!-- ردیف ۲: ابزارها -->
  
  <div class="hdr-row hdr-tools">
    <button class="btn" id="btnDemoMode" onclick="switchToDemo()" title="بازگشت به دمو"
      style="display:none;font-weight:900;background:#5c4a1a;color:#ffd666;border:1px solid #a08030">دمو</button>
    <button class="btn" id="btnRefreshBal" onclick="refreshTdBalance()" title="به‌روزرسانی موجودی" style="display:none">🔄 موجودی</button>
    <button class="btn" onclick="openFocusChart()" title="چارت">📈</button>
    <button class="btn" onclick="openAnalysis()" title="تحلیل" style="background:var(--yl);color:#000;font-weight:800">🔍</button>
    <button class="btn" onclick="openLab()" title="Lab" style="font-weight:800;background:var(--ac2);color:#fff">🔬</button>

    <button type="button" class="btn" id="btnVetoMenu" onclick="window.toggleVetoMenu && window.toggleVetoMenu(event)"
      title="فیلترهای وتو" style="font-weight:800;background:#3a2a5c;color:#c4b5fd;border:1px solid #6a5a9c">
      🛡️ VETO <span id="vetoCount" style="font-size:10px;opacity:.8">(0/4)</span>
    </button>

    <button type="button" class="btn" id="btnOrderFlow" onclick="window.openOrderFlowPanel&&window.openOrderFlowPanel()" title="Order Flow · هشدار صوتی/چشمک"
      style="font-weight:800;background:#1a3a5c;color:#7ec8ff;border:1px solid #3a7ab0">OFLOW</button>

    <!-- TOOLS: AI AUTO AUTO MINI Q + بقیه -->
    <div class="tools-dd" id="toolsDropdown" style="position:relative;display:inline-flex;align-items:center">
      <button type="button" class="btn" id="btnToolsMenu" onclick="window.toggleToolsDropdown&&window.toggleToolsDropdown(event)"
        title="ابزارها" style="font-weight:800;background:#1e2a3a;color:#c5d4e8;border:1px solid #3a4a5c">
        TOOLS ▾
      </button>
      <div id="toolsDropdownPanel" class="tools-dd-panel" style="display:none;position:absolute;top:calc(100% + 6px);right:0;min-width:220px;max-height:70vh;overflow:auto;background:#0f1720;border:1px solid #2a3a4a;border-radius:12px;box-shadow:0 12px 40px rgba(0,0,0,.55);padding:8px;z-index:99999;flex-direction:column;gap:4px">
        <div style="font-size:11px;color:#8899aa;padding:4px 8px 6px;font-weight:700">ترید و هوش</div>
        <button type="button" class="btn tools-item" id="btnAutoTrade" onclick="window.openAutoTradePanel&&window.openAutoTradePanel();window.closeToolsDropdown&&window.closeToolsDropdown()" title="ترید اتومات" style="width:100%;text-align:right;font-weight:800;background:#3a1a4a;color:#f0a;border:1px solid #a3f;margin:0;padding:10px 12px;border-radius:8px">AUTO</button>
        <button type="button" class="btn tools-item" id="btnAutoMini" onclick="window.openAutoMiniPanel&&window.openAutoMiniPanel();window.closeToolsDropdown&&window.closeToolsDropdown()" title="ترید کوتاه‌مدت" style="width:100%;text-align:right;font-weight:800;background:#075985;color:#7dd3fc;border:1px solid #0ea5e9;margin:0;padding:10px 12px;border-radius:8px">AUTO MINI</button>
        <button type="button" class="btn tools-item" id="btnAIOps" onclick="typeof openAIOpsPanel==='function'&&openAIOpsPanel();window.closeToolsDropdown&&window.closeToolsDropdown()" title="AI Ops" style="width:100%;text-align:right;font-weight:800;background:#1a3a5c;color:#9cf;margin:0;padding:10px 12px;border-radius:8px">AI</button>
        <button type="button" class="btn tools-item" id="qualityBadgeBtn" onclick="(function(){var q=document.getElementById('qualityBadge'); if(q)q.click(); else if(window.toggleQualityMode)toggleQualityMode(); window.closeToolsDropdown&&window.closeToolsDropdown();})()" title="حالت کیفیت Q" style="width:100%;text-align:right;font-weight:800;background:#2a2a1a;color:#ffd666;border:1px solid #6a5a2a;margin:0;padding:10px 12px;border-radius:8px">Q · کیفیت <span id="qualityBadge" class="quality-badge off" style="margin-right:6px">off</span></button>

        <div style="font-size:11px;color:#8899aa;padding:10px 8px 6px;font-weight:700;border-top:1px solid #1a2a3a;margin-top:4px">تحلیل و بک‌تست</div>
        <button type="button" class="btn tools-item" onclick="openWalkForwardPanel();window.closeToolsDropdown&&window.closeToolsDropdown()" style="width:100%;text-align:right;font-weight:800;background:#1a3a5c;color:#7ec8ff;border:1px solid #3a6a9c;margin:0;padding:10px 12px;border-radius:8px">WF · Walk-forward</button>
        <button type="button" class="btn tools-item" onclick="openResearchPanel();window.closeToolsDropdown&&window.closeToolsDropdown()" style="width:100%;text-align:right;font-weight:800;background:#2a1a4a;color:#c4b5fd;border:1px solid #5b4a8a;margin:0;padding:10px 12px;border-radius:8px">RW · Research</button>
        <button type="button" class="btn tools-item" id="btnAdvanced" onclick="typeof openAdvancedPanel==='function'&&openAdvancedPanel();window.closeToolsDropdown&&window.closeToolsDropdown()" style="width:100%;text-align:right;font-weight:800;margin:0;padding:10px 12px;border-radius:8px">ADV</button>
        <button type="button" class="btn tools-item" id="btnStats" onclick="openStatsDashboard();window.closeToolsDropdown&&window.closeToolsDropdown()" style="width:100%;text-align:right;font-weight:800;background:#1a4a2a;color:#66ffa6;border:1px solid #2a7a4a;margin:0;padding:10px 12px;border-radius:8px">STATS</button>

        <div style="font-size:11px;color:#8899aa;padding:10px 8px 6px;font-weight:700;border-top:1px solid #1a2a3a;margin-top:4px">وضعیت</div>
        <button type="button" class="btn tools-item" id="btnUiOnMenu" onclick="window.toggleUiOnMenu&&window.toggleUiOnMenu(event);window.closeToolsDropdown&&window.closeToolsDropdown()" style="width:100%;text-align:right;font-weight:800;background:#1a4a2a;color:#66ffa6;border:1px solid #2a7a4a;margin:0;padding:10px 12px;border-radius:8px">🟢 UI <span id="uiOnCount" style="font-size:10px;opacity:.8">ON</span></button>
        <button type="button" class="btn tools-item" id="btnTestNoMenu" onclick="window.toggleTestNoMenu&&window.toggleTestNoMenu(event);window.closeToolsDropdown&&window.closeToolsDropdown()" style="width:100%;text-align:right;font-weight:800;background:#4a1a1a;color:#ff6666;border:1px solid #7a2a2a;margin:0;padding:10px 12px;border-radius:8px">🔴 TEST <span id="testNoCount" style="font-size:10px;opacity:.8">NO</span></button>
      </div>
    </div>

    <button class="btn" onclick="openBalanceModal()" title="موجودی دمو">💰</button>
    <span class="ui-zoom-group" title="بزرگ‌نمایی UI">
      <button type="button" class="btn" id="btnUiZoomOut" onclick="uiZoomStep(-1)" title="کوچک‌تر">➖</button>
      <button type="button" class="btn" id="btnUiZoom" onclick="uiZoomReset()" title="ریست زوم">🔍 <span id="uiZoomLabel">100%</span></button>
      <button type="button" class="btn" id="btnUiZoomIn" onclick="uiZoomStep(1)" title="بزرگ‌تر">➕</button>
    </span>
    <button class="btn" onclick="resetDemo()" title="ریست">ریست</button>
    <input type="password" id="apiKey" style="display:none" autocomplete="off" />
    <input type="password" id="apiSecret" style="display:none" autocomplete="off" />
  </div>
</header>

<!-- 🆕 باکس شیشه‌ای تایمر و پیش‌بینی -->
<div id="candleWidget" class="glass-widget">
  <div class="glass-content">
    <div class="timer-section">
      <span class="timer-label">کندل فعلی</span>
      <span id="candleTimer" class="timer-value">15:00</span>
    </div>
    <div class="glass-divider"></div>
    <div class="prediction-section" id="nextCandlePrediction">
      <span class="pred-label">کندل بعدی:</span>
      <span id="predPercentage" class="pred-value">--%</span>
    </div>
  </div>
</div>

<div class="layout">

  <!-- ═══ Ticker ═══ -->
  <div class="ticker">
    <div class="sym-search-wrap" id="symSearchWrap">
      <input type="text" id="symbolSearch" class="sym-search-input" placeholder="🔍 جستجو… BTC ETH SOL" autocomplete="off" spellcheck="false" />
      <input type="hidden" id="symbolSelect" value="BTCUSDT"/>
      <div class="sym-dropdown" id="symDropdown" style="display:none"></div>
    </div>

    <span class="price up" id="lastPrice">—</span>
    <span class="chg up" id="priceChg">—</span>

    <div class="meta">
      <span>Mark <b id="markPrice">—</b></span>
      <span>۲۴س <b id="high24">—</b> / <b id="low24">—</b></span>
      <span>Vol <b id="vol24">—</b></span>
      <span id="fundWrap">Fund <b id="funding">—</b></span>
      <span id="oiWrap">OI <b id="oi">—</b></span>

      <span style="border-right:1px solid var(--bd);padding-right:12px;margin-right:4px">
        <span style="color:var(--tx2);font-weight:600">موجودی:</span>
        <b id="walletBalance" style="color:var(--ac)">10,000.00</b>
      </span>
      <span>
        <span style="color:var(--tx2);font-weight:600">قابل‌استفاده:</span>
        <b id="availableBalance">10,000.00</b>
      </span>
      <span class="hide-fut" data-fut>
        <span style="color:var(--tx2);font-weight:600">PnL:</span>
        <b id="unrealizedPnl">0.00</b>
      </span>
      <span class="hide-fut" data-fut>
        <span style="color:var(--tx2);font-weight:600">مارجین:</span>
        <b id="usedMargin">0.00</b>
      </span>

      <span class="smart-tf-badge" id="smartTfBadge" title="بهترین تایم‌فریم — کلیک: سوئیچ">
        <span class="stf-lab">بهترین TF</span>
        <span class="stf-val">—</span>
      </span>
      <span><span class="dot" id="priceDot"></span> <span id="priceStatus">اتصال...</span></span>
    </div>
  </div>

  <!-- ═══ Orderbook ═══ -->
  <div class="panel">
    <div class="ptitle">اردربوک <span id="obStatus" style="font-size:11px;font-weight:500"></span></div>
    <div class="ob-h"><span>قیمت</span><span>مقدار</span><span>مجموع</span></div>
    <div id="asks" style="overflow:auto;flex:1;min-height:0"></div>
    <div class="ob-mid" id="obMid">—</div>
    <div id="bids" style="overflow:auto;flex:1;min-height:0"></div>
  </div>

  <!-- ═══ Chart ═══ -->
  <div class="panel">
    <div class="ctool" id="tfBar">
      <button data-tf="1m"  onclick="setTF('1m', this)">1m</button>
      <button data-tf="3m"  onclick="setTF('3m', this)">3m</button>
      <button data-tf="5m"  onclick="setTF('5m', this)">5m</button>
      <button class="on" data-tf="15m" onclick="setTF('15m', this)">15m</button>
      <button data-tf="30m" onclick="setTF('30m', this)">30m</button>
      <button data-tf="1h"  onclick="setTF('1h', this)">1H</button>
      <button data-tf="4h"  onclick="setTF('4h', this)">4H</button>
      <button data-tf="1d"  onclick="setTF('1d', this)">1D</button>
      <span style="flex:1"></span>
      <span style="color:var(--tx2);font-size:11px;font-weight:600" id="chartStatus">...</span>
    </div>

    <div class="ind-bar" id="indBar">
      <span>اندیکاتور:</span>
      <button class="on" data-ind="ma" onclick="toggleInd('ma', this)">MA</button>
      <button data-ind="ema" onclick="toggleInd('ema', this)">EMA</button>
      <button data-ind="bb" onclick="toggleInd('bb', this)">Bollinger</button>
      <button data-ind="rsi" onclick="toggleInd('rsi', this)">RSI</button>
      <button data-ind="macd" onclick="toggleInd('macd', this)">MACD</button>
      <button data-ind="stoch" onclick="toggleInd('stoch', this)">Stoch</button>
      <button data-ind="atr" onclick="toggleInd('atr', this)">ATR</button>
      <button data-ind="vol" onclick="toggleInd('vol', this)">Volume</button>
      <button data-ind="frvp" onclick="toggleInd('frvp', this)" title="Fixed Range Volume Profile · POC/VAH/VAL">FRVP</button>
      <button onclick="openAnalysis()" style="background:var(--yl);color:#000;border-color:var(--yl);font-weight:800">پیش‌بینی</button>
    </div>

    <div id="chartBox"><div class="cload" id="chartLoading">بارگذاری کندل‌ها...</div></div>
    <div class="rsi-box" id="rsiBox"></div>
    <div class="macd-box" id="macdBox"></div>
    <div class="rsi-box" id="stochBox"></div>
    <div class="rsi-box" id="atrBox"></div>
    <div class="pred-box" id="predBox"></div>
  </div>

  <!-- ═══ Right Panel: Order Form ═══ -->
  <div class="panel" style="display:flex;flex-direction:column;overflow:hidden">
    <div class="oform" style="flex:1;min-height:0;border-top:none">
      <div class="oform-top">
        <div class="ptitle" style="margin:-8px -10px 8px;padding:7px 10px" id="accTitle">ثبت سفارش فیوچرز</div>
        <div class="side-t">
          <button class="on buy" id="btnBuy" onclick="setSide('BUY')">خرید / Long</button>
          <button id="btnSell" onclick="setSide('SELL')">فروش / Short</button>
        </div>
        <div class="type-t" id="typeTabs">
          <button class="on" onclick="setType('LIMIT', this)">Limit</button>
          <button onclick="setType('MARKET', this)">Market</button>
          <button class="hide-fut" data-fut onclick="setType('STOP_MARKET', this)">Stop Mkt</button>
          <button class="hide-fut" data-fut onclick="setType('STOP', this)">Stop Limit</button>
        </div>
      </div>

      <div class="oform-body">
        <div class="hide-fut" data-fut>
          <div class="tog-row">
            <button class="on" id="mCross" onclick="setMargin('cross')">Cross</button>
            <button id="mIso" onclick="setMargin('isolated')">Isolated</button>
            <button class="on" id="pOne" onclick="setPosMode('oneway')">One-Way</button>
            <button id="pHedge" onclick="setPosMode('hedge')">Hedge</button>
          </div>
          <div class="lev-row">
            <span style="color:var(--tx2);font-size:12px;font-weight:600">اهرم</span>
            <input type="number" id="leverage" value="10" min="1" max="125" onchange="updLev()"/>
            <div class="lev-btns">
              <button onclick="setLev(1)">1x</button>
              <button onclick="setLev(5)">5x</button>
              <button class="on" onclick="setLev(10)">10x</button>
              <button onclick="setLev(20)">20x</button>
              <button onclick="setLev(50)">50x</button>
              <button onclick="setLev(75)">75x</button>
              <button onclick="setLev(100)">100x</button>
              <button onclick="setLev(125)">125x</button>
            </div>
          </div>
        </div>

        <div class="fg" id="priceGroup">
          <label>قیمت (USDT)</label>
          <input type="number" id="orderPrice" step="any"/>
        </div>

        <div class="fg" id="stopGroup" style="display:none">
          <label>قیمت تریگر</label>
          <input type="number" id="stopPrice" step="any"/>
        </div>

        <div class="fg">
          <label>مقدار</label>
          <input type="number" id="orderQty" step="any" value="0.0001"/>
        </div>

        <div class="pct-row">
          <button onclick="setPct(0.1)">10%</button>
          <button onclick="setPct(0.25)">25%</button>
          <button onclick="setPct(0.5)">50%</button>
          <button onclick="setPct(0.75)">75%</button>
          <button onclick="setPct(1)">100%</button>
        </div>

        <div class="row2 hide-fut" data-fut>
          <div class="fg">
            <label>Take Profit</label>
            <input type="number" id="tpPrice" step="any" placeholder="اختیاری"/>
          </div>
          <div class="fg">
            <label>Stop Loss</label>
            <input type="number" id="slPrice" step="any" placeholder="اختیاری"/>
          </div>
        </div>

        <div class="chk-row hide-fut" data-fut>
          <label><input type="checkbox" id="reduceOnly"/> Reduce Only</label>
          <label><input type="checkbox" id="postOnly"/> Post Only</label>
          <label><input type="checkbox" id="closePos"/> بستن پوزیشن</label>
        </div>

        <div class="notional" id="notional">≈ — USDT</div>
      </div>

      <div class="oform-foot">
        <button class="btn btn-gn" id="submitBtn" style="width:100%;padding:12px;font-size:15px;font-weight:800" onclick="placeOrder()">
          خرید / Long
        </button>
      </div>
    </div>
  </div>

  <!-- ═══ Bottom: tabs ═══ -->
  <div class="bot">
    <div class="tabs">
      <button class="on" id="tabPosBtn" onclick="showTab('pos', this)">پوزیشن‌ها</button>
      <button onclick="showTab('ord', this)">سفارشات باز</button>
      <button onclick="showTab('his', this)">تاریخچه</button>
      <button class="hide-fut" data-fut id="tabTpslBtn" onclick="showTab('tpsl', this)">TP / SL</button>
    </div>

    <div id="tab-pos" class="tc on">
      <table>
        <thead><tr><th>نماد</th><th>سایز</th><th>ورود</th><th>مارک</th><th>Liq</th><th>PnL</th><th>ROE%</th><th>اهرم</th><th>TP</th><th>SL</th><th>عملیات</th></tr></thead>
        <tbody id="posBody"></tbody>
      </table>
    </div>

    <div id="tab-ord" class="tc">
      <table>
        <thead><tr><th>نماد</th><th>بازار</th><th>نوع</th><th>ساید</th><th>قیمت</th><th>تریگر</th><th>مقدار</th><th>وضعیت</th><th></th></tr></thead>
        <tbody id="ordBody"></tbody>
      </table>
    </div>

    <div id="tab-his" class="tc">
      <table>
        <thead><tr><th>زمان</th><th>نماد</th><th>بازار</th><th>ساید</th><th>قیمت</th><th>مقدار</th><th>PnL / مبلغ</th></tr></thead>
        <tbody id="hisBody"></tbody>
      </table>
    </div>

    <div id="tab-tpsl" class="tc">
      <table>
        <thead><tr><th>نماد</th><th>نوع</th><th>تریگر</th><th>ساید</th><th>مقدار</th><th></th></tr></thead>
        <tbody id="tpslBody"></tbody>
      </table>
    </div>
  </div>

</div>

<!-- ═══ Analysis Modal ═══ -->
<div class="modal-overlay" id="analysisModal" onclick="if(event.target===this)closeAnalysis()">
  <div class="modal full" onclick="event.stopPropagation()">
    <div class="modal-head">
      <h2>🔍 تحلیل و پیش‌بینی · <span id="anSymbol">BTCUSDT</span></h2>
      <button class="modal-close" onclick="closeAnalysis()">بستن ✕</button>
    </div>
    <div class="modal-body">
      <div class="an-summary" id="anSummary"></div>
      <div class="an-grid">
        <div>
          <h3 style="font-size:13px;margin-bottom:8px;font-weight:800">جدول سیگنال اندیکاتورها</h3>
          <table class="an-table">
            <thead>
              <tr><th>اندیکاتور</th><th>مقدار</th><th>سیگنال</th><th>قدرت</th><th>توضیح</th></tr>
            </thead>
            <tbody id="anTableBody"></tbody>
          </table>
        </div>
        <div>
          <div class="candle-detail" id="advTA"></div>
        </div>
      </div>
    </div>
  </div>
</div>

<!-- ═══ Balance Modal ═══ -->
<div class="modal-overlay" id="balanceModal" onclick="if(event.target===this)closeBalanceModal()">
  <div class="modal" style="width:min(500px, 94vw)" onclick="event.stopPropagation()">
    <div class="modal-head">
      <h2>💰 ویرایش موجودی دمو</h2>
      <button class="modal-close" onclick="closeBalanceModal()">✕</button>
    </div>
    <div class="modal-body">
      <div style="color:var(--tx2);font-size:12px;margin-bottom:8px">
        موجودی فعلی: <b style="color:var(--ac);font-size:14px" id="balCurrent">10,000.00</b> USDT
      </div>
      <input type="number" id="balInput" step="any" placeholder="مثلاً 1000"
        style="width:100%;padding:14px 16px;font-size:24px;font-weight:800;text-align:center;background:var(--bg3);border:2px solid var(--bd);border-radius:8px;color:var(--tx);font-variant-numeric:tabular-nums;margin-bottom:14px;font-family:inherit" />
      <div style="font-size:12px;font-weight:700;color:var(--tx2);margin-bottom:8px">⚡ انتخاب سریع:</div>
      <div style="display:grid;grid-template-columns:repeat(5,1fr);gap:6px;margin-bottom:14px">
        <button class="btn" onclick="setBalPreset(10)" style="padding:8px 4px;font-size:12px">10</button>
        <button class="btn" onclick="setBalPreset(100)" style="padding:8px 4px;font-size:12px">100</button>
        <button class="btn" onclick="setBalPreset(500)" style="padding:8px 4px;font-size:12px">500</button>
        <button class="btn" onclick="setBalPreset(1000)" style="padding:8px 4px;font-size:12px">1K</button>
        <button class="btn" onclick="setBalPreset(5000)" style="padding:8px 4px;font-size:12px">5K</button>
        <button class="btn" onclick="setBalPreset(10000)" style="padding:8px 4px;font-size:12px">10K</button>
        <button class="btn" onclick="setBalPreset(50000)" style="padding:8px 4px;font-size:12px">50K</button>
        <button class="btn" onclick="setBalPreset(100000)" style="padding:8px 4px;font-size:12px">100K</button>
        <button class="btn" onclick="setBalPreset(500000)" style="padding:8px 4px;font-size:12px">500K</button>
        <button class="btn" onclick="setBalPreset(1000000)" style="padding:8px 4px;font-size:12px">1M</button>
      </div>
      <div style="font-size:12px;font-weight:700;color:var(--tx2);margin-bottom:8px">➕ / ➖ تنظیم دقیق:</div>
      <div style="display:grid;grid-template-columns:repeat(6,1fr);gap:4px;margin-bottom:14px">
        <button class="btn" onclick="adjustBal(-10000)" style="padding:6px 4px;font-size:11px">-10K</button>
        <button class="btn" onclick="adjustBal(-1000)" style="padding:6px 4px;font-size:11px">-1K</button>
        <button class="btn" onclick="adjustBal(-100)" style="padding:6px 4px;font-size:11px">-100</button>
        <button class="btn" onclick="adjustBal(100)" style="padding:6px 4px;font-size:11px">+100</button>
        <button class="btn" onclick="adjustBal(1000)" style="padding:6px 4px;font-size:11px">+1K</button>
        <button class="btn" onclick="adjustBal(10000)" style="padding:6px 4px;font-size:11px">+10K</button>
      </div>
      <div class="info-box" style="font-size:11px;line-height:1.6">
        💡 <b>راهنما:</b><br>
        • عدد دلخواه بزن → Enter<br>
        • دکمه‌های آماده برای تغییر سریع<br>
        • <b>Esc</b> برای بستن بدون ذخیره<br>
        • <b>Ctrl+Shift+M</b> برای باز کردن مودال
      </div>
    </div>
    <div class="oform-foot" style="display:flex;gap:8px">
      <button class="btn" style="flex:1;padding:10px" onclick="closeBalanceModal()">لغو</button>
      <button class="btn btn-gn" style="flex:2;padding:10px;font-size:14px;font-weight:800" onclick="applyBalanceModal()">ذخیره ✓</button>
    </div>
  </div>
</div>

<!-- ═══ Focus Chart ═══ -->
<div class="modal-overlay" id="focusModal" onclick="if(event.target===this)closeFocusChart()">
  <div class="modal full" onclick="event.stopPropagation()">
    <div class="modal-head">
      <h2>📈 نمای کندل · <span id="fcSymbol">BTCUSDT</span></h2>
      <div class="focus-tools">
        <button onclick="fcZoom(1)" title="بزرگ‌نمایی">＋</button>
        <button onclick="fcZoom(-1)" title="کوچک‌نمایی">－</button>
        <button onclick="fcReset()" title="بازنشانی">بازنشانی</button>
        <button id="fcPredBtn" class="on" onclick="fcTogglePred()">پیش‌بینی: روشن</button>
        <button type="button" onclick="window.openPredTesterPanel && window.openPredTesterPanel()" title="تستر دقت پیش‌بینی"
          style="padding:4px 8px;border-radius:8px;border:1px solid rgba(56,189,248,.4);background:rgba(14,165,233,.15);color:#7dd3fc;font-size:11px;cursor:pointer">تستر پیش‌بینی</button>
        <button type="button" id="fcMultiTfBtn" onclick="window.toggleMultiTfTester && window.toggleMultiTfTester()"
          title="تست خودکار همه تایم‌فریم‌ها برای آپدیت تستر (مناسب شبانه)"
          style="padding:4px 8px;border-radius:8px;border:1px solid rgba(148,163,184,.35);background:rgba(30,41,59,.6);color:#94a3b8;font-size:11px;cursor:pointer">○ همه TF: خاموش</button>
        <label style="display:inline-flex;align-items:center;gap:4px;font-size:11px;color:var(--tx2)">
          سرعت
          <select id="fcLiveSpeed" onchange="window.setFocusLiveSpeed && window.setFocusLiveSpeed(this.value)"
            style="padding:3px 6px;border-radius:6px;border:1px solid var(--bd);background:var(--bg);color:var(--tx);font-size:11px">
            <option value="50">50 ms</option>
            <option value="33">33 ms</option>
            <option value="16" selected>16 ms</option>
            <option value="8">8 ms</option>
            <option value="4">4 ms</option>
          </select>
        </label>
        <button onclick="fcSetTF('1m')">1m</button>
        <button onclick="fcSetTF('3m')">3m</button>
        <button onclick="fcSetTF('5m')">5m</button>
        <button onclick="fcSetTF('15m')">15m</button>
        <button onclick="fcSetTF('30m')">30m</button>
        <button onclick="fcSetTF('1h')">1H</button>
        <button onclick="fcSetTF('4h')">4H</button>
        <button class="modal-close" onclick="closeFocusChart()">بستن ✕</button>
      </div>
    </div>
    <div class="modal-body" style="padding:8px">
      <div class="focus-ind-bar" id="fcIndBar" aria-label="منوی اندیکاتورهای چارت بزرگ">
        <span>اندیکاتورهای این چارت:</span>
        <button type="button" data-ind="ma" onclick="fcToggleInd('ma', this)">MA</button>
        <button type="button" data-ind="ema" onclick="fcToggleInd('ema', this)">EMA</button>
        <button type="button" data-ind="bb" onclick="fcToggleInd('bb', this)">Bollinger</button>
        <button type="button" data-ind="vol" onclick="fcToggleInd('vol', this)">Volume</button>
        <button type="button" data-ind="frvp" onclick="fcToggleInd('frvp', this)" title="Fixed Range Volume Profile">FRVP</button>
        <small>خط‌چین = پیش‌بینی آینده</small>
        <div id="fcCandleTimerGlass" style="margin-right:auto;display:inline-flex;align-items:center;gap:8px;padding:4px 12px;border-radius:12px;background:rgba(15,23,42,.55);backdrop-filter:blur(10px);border:1px solid rgba(148,163,184,.25);font-size:12px;font-weight:700">
          <span id="fcDirArrow" style="font-size:14px">↔</span>
          <span id="fcDirDot" style="width:8px;height:8px;border-radius:50%;background:#94a3b8;display:inline-block;box-shadow:0 0 8px currentColor"></span>
          <span style="opacity:.75;font-weight:600">کندل</span>
          <span id="fcCandleTimer" style="font-variant-numeric:tabular-nums;letter-spacing:1px;min-width:48px">--:--</span>
        </div>
      </div>
      <div id="focusChartBox"></div>
    </div>
  </div>
</div>

<!-- ═══ Debug Panel ═══ -->
<button id="debugBtn" onclick="toggleDebugPanel()" title="وضعیت سیستم (F9)"
  style="position:fixed;bottom:14px;left:14px;z-index:150;width:46px;height:46px;border-radius:50%;background:var(--ac2);color:#fff;border:none;font-size:22px;cursor:pointer;box-shadow:0 4px 14px rgba(0,0,0,.4);transition:transform .15s"
  onmouseover="this.style.transform='scale(1.1)'" onmouseout="this.style.transform='scale(1)'">🐛</button>

<div id="debugPanel" style="position:fixed;bottom:72px;left:14px;z-index:150;background:var(--bg2);border:1px solid var(--bd);border-radius:10px;box-shadow:0 8px 32px rgba(0,0,0,.5);width:360px;max-width:calc(100vw - 28px);display:none;overflow:hidden;font-size:12px">
  <div style="display:flex;align-items:center;justify-content:space-between;padding:10px 12px;background:var(--bg3);border-bottom:1px solid var(--bd)">
    <b style="color:var(--tx)">🐛 وضعیت سیستم</b>
    <div style="display:flex;gap:6px;align-items:center">
      <span id="debugLive" style="font-size:10px;color:var(--gn);font-weight:800">● زنده</span>
      <button onclick="toggleDebugPanel()" style="background:none;border:none;color:var(--tx2);cursor:pointer;font-size:16px;padding:0 4px">✕</button>
    </div>
  </div>
  <div id="debugContent" style="padding:10px 12px;max-height:55vh;overflow-y:auto;font-family:ui-monospace,monospace;font-size:11px;line-height:1.7;color:var(--tx)">در حال بارگذاری...</div>
  <div style="padding:8px 10px;border-top:1px solid var(--bd);background:var(--bg3);display:flex;gap:6px">
    <button class="btn" style="flex:1;font-size:11px;padding:6px" onclick="debugClearAll()">🗑 پاک کردن</button>
    <button class="btn" style="flex:1;font-size:11px;padding:6px" onclick="debugQuickTest()">⚡ تست سریع</button>
  </div>
</div>

<!-- ═══ Lab Modal ═══ -->
<div class="lab-overlay" id="labModal" onclick="if(event.target===this)closeLab()">
  <div class="lab" onclick="event.stopPropagation()">
    <div class="lab-head">
      <h2 id="labTitle">🔬 آزمایشگاه پیش‌بینی</h2>
      <div style="display:flex;gap:8px;align-items:center;flex-wrap:wrap">
        <select id="labTF" onchange="labRun()" style="padding:5px 8px;border-radius:5px;border:1px solid var(--bd);background:var(--bg);color:var(--tx);font-weight:700;font-family:inherit">
          <option value="1m">1m</option>
          <option value="3m">3m</option>
          <option value="5m">5m</option>
          <option value="15m" selected>15m</option>
          <option value="30m">30m</option>
          <option value="1h">1H</option>
          <option value="4h">4H</option>
          <option value="1d">1D</option>
        </select>
        <button class="lab-run" onclick="labRun()">🔬 اجرای موتورها</button>
        <button class="lab-run" onclick="openWalkForwardPanel()" style="background:#1a3a5c">📊 Walk-forward</button>
        <button id="strictQualityBtn" class="lab-run" onclick="toggleStrictQuality(); refreshMetaStatus && refreshMetaStatus();" style="background:#2a2030" title="حالت کیفیت سخت‌گیرانه">Strict OFF</button>
        <span id="strictQualityBadge" style="display:none;font-size:10px;padding:2px 6px;border-radius:4px;background:#5c1a2a;color:#ffb4b4;font-weight:700">STRICT</span>
        <button class="modal-close" onclick="closeLab()">بستن ✕</button>
      </div>
    </div>
    <div class="lab-body">
      <div class="lab-col">
        <div class="lab-sec">
          <h3>موتورهای فعال</h3>
          <div id="labEngines">—</div>
        </div>
        <div class="lab-sec">
          <h3>⚙️ تنظیمات سیگنال</h3>
          <div class="cfg-row"><span>حداقل توافق</span><input type="number" id="labMinAgree" value="0.50" min="0.40" max="0.95" step="0.05"/></div>
          <div class="cfg-row"><span>حداقل احتمال</span><input type="number" id="labMinProb" value="0.52" min="0.50" max="0.95" step="0.01"/></div>
          <div class="cfg-row"><span>افق کندل</span><input type="number" id="labHorizon" value="8" min="1" max="24" step="1"/></div>
        </div>
        <div class="lab-sec">
          <h3>کیفیت داده</h3>
          <div id="labDataQuality" class="eng-card" style="font-size:11px">—</div>
        </div>
      </div>
      <div class="lab-col">
        <div id="labChart"></div>
        <div class="lab-sec" style="margin-top:10px">
          <h3>پیش‌بینی OHLC (افق آینده)</h3>
          <table class="lab-table">
            <thead><tr><th>#</th><th>O</th><th>H</th><th>L</th><th>C</th><th>جهت</th></tr></thead>
            <tbody id="labOHLC"></tbody>
          </table>
        </div>
        <div class="lab-sec" style="margin-top:10px">
          <h3>🎯 نواحی لیکوییدیشن (Liquidation Zones)</h3>
          <table class="lab-table" id="labLiqTable">
            <thead>
              <tr>
                <th>نوع</th>
                <th>قیمت</th>
                <th>فاصله</th>
                <th>حجم (USD)</th>
                <th>قدرت</th>
              </tr>
            </thead>
            <tbody>
              <tr><td colspan="5" style="text-align:center; opacity:0.6;">در انتظار داده...</td></tr>
            </tbody>
          </table>
        </div>
        <div class="lab-note" id="labDisclaimer">
          اطمینان = امتیاز ۰–۱۰۰ (توافق+روند+OOS). امتیاز مدل در جهت سیگنال کالیبره‌نشده است. OOS از Walk-forward واقعی می‌آید — تضمین سود نیست.
        </div>
      </div>
      <div class="lab-col">
        <div id="labSignal" class="sig-box HOLD">
          <div class="sig-label">HOLD</div>
          <div class="sig-meta">در انتظار اجرا</div>
        </div>
        <div class="lab-sec" id="metaStatusSec">
          <h3>🧠 Meta-Ensemble Status</h3>
          <div id="metaStatusBox" class="eng-card" style="font-size:11px;line-height:1.55;padding:10px 12px">
            <div>وضعیت: <b id="metaReady">—</b></div>
            <div>OOS Precision: <b id="metaOosPrec">—</b></div>
            <div>نمونه‌های OOS: <b id="metaOosN">—</b></div>
            <div>یادگیری آنلاین: <b id="metaOnlineN">—</b></div>
            <div style="margin-top:6px;opacity:.75;font-size:10px" id="metaGateHint">Gate: precision ≥ 54.5٪</div>
            <div style="margin-top:4px;font-size:10px" id="strictStatusLine">Strict Quality: <b id="strictStatusVal">OFF</b></div>
            <button onclick="refreshMetaStatus()" style="margin-top:8px;padding:4px 10px;font-size:11px;border-radius:5px;border:1px solid var(--bd);background:var(--bg2,#1a2030);color:var(--tx);cursor:pointer">بروزرسانی وضعیت</button>
          </div>
        </div>
        <div class="lab-sec">
          <h3>معیارهای Walk-Forward</h3>
          <div class="lab-metrics" id="labMetrics"></div>
        </div>
        <div class="lab-sec">
          <h3>📜 دفتر پیش‌بینی</h3>
          <table class="lab-table">
            <thead><tr><th>زمان</th><th>سیگنال</th><th>احتمال</th><th>نتیجه</th></tr></thead>
            <tbody id="labLedger"></tbody>
          </table>
        </div>
      </div>
    </div>
  </div>
</div>


<!-- ═══ Walk-forward Backtesting & Leakage Control ═══ -->
<div class="lab-overlay" id="wfModal" style="display:none" onclick="if(event.target===this)closeWalkForwardPanel()">
  <div class="lab" onclick="event.stopPropagation()" style="max-width:980px;width:95vw;max-height:92vh;overflow:auto">
    <div class="lab-head">
      <h2>📊 Walk-forward Backtesting &amp; Leakage Control</h2>
      <div style="display:flex;gap:8px;align-items:center;flex-wrap:wrap">
        <button class="lab-run" onclick="executeWalkForwardFromUI()">▶ اجرای Walk-forward</button>
        <button class="modal-close" onclick="closeWalkForwardPanel()">بستن ✕</button>
      </div>
    </div>
    <div class="lab-body" style="display:block">
      <div class="lab-sec" style="margin-bottom:12px">
        <h3>تنظیمات آزمایش</h3>
        <div style="display:grid;grid-template-columns:repeat(auto-fit,minmax(140px,1fr));gap:10px;font-size:12px">
          <label>تایم‌فریم
            <select id="wfTF" style="width:100%;padding:6px;border-radius:6px;border:1px solid var(--bd);background:var(--bg);color:var(--tx);font-weight:700">
              <option value="1m">1m</option>
              <option value="3m">3m</option>
              <option value="5m">5m</option>
              <option value="15m" selected>15m</option>
              <option value="30m">30m</option>
              <option value="1h">1h</option>
              <option value="4h">4h</option>
              <option value="1d">1d</option>
            </select>
          </label>
          <label>افق (کندل)
            <input id="wfHorizon" type="number" value="1" min="1" max="20" style="width:100%;padding:6px;border-radius:6px;border:1px solid var(--bd);background:var(--bg);color:var(--tx)"/>
          </label>
          <label>طول Train
            <input id="wfTrain" type="number" value="60" min="40" max="200" style="width:100%;padding:6px;border-radius:6px;border:1px solid var(--bd);background:var(--bg);color:var(--tx)"/>
          </label>
          <label>طول Test
            <input id="wfTest" type="number" value="12" min="5" max="50" style="width:100%;padding:6px;border-radius:6px;border:1px solid var(--bd);background:var(--bg);color:var(--tx)"/>
          </label>
          <label>گام (Step)
            <input id="wfStep" type="number" value="12" min="1" max="50" style="width:100%;padding:6px;border-radius:6px;border:1px solid var(--bd);background:var(--bg);color:var(--tx)"/>
          </label>
        </div>
        <div id="wfStatus" style="margin-top:8px;font-size:12px;font-weight:700;color:var(--tx2)">آماده اجرا</div>
      </div>
      <div class="lab-sec">
        <h3>نتایج خارج از نمونه + ممیزی نشت</h3>
        <div id="wfResults" style="font-size:12px">
          <div style="opacity:.7">روی «اجرای Walk-forward» بزن. ترتیب زمانی حفظ می‌شود؛ بدون shuffle.</div>
        </div>
      </div>
      <div class="lab-note" style="margin-top:12px">
        این بخش ارزیابی <b>خارج از نمونه</b> روی سیگنال heuristic ترمینال است.
        Diffusion Transformer هنوز در این نسخه پیاده‌سازی نشده و اینجا ادعا نمی‌شود.
        نتیجه مثبت ≠ سود آینده. Baseline برای سنجش لبه واقعی نمایش داده می‌شود.
      </div>
    </div>
  </div>
</div>

<!-- ═══ رادار نوسان ═══ -->
<button id="volRadarBtn" onclick="toggleVolRadar()" title="رادار نوسان (F10)"
  style="position:fixed;bottom:14px;left:72px;z-index:150;width:46px;height:46px;border-radius:50%;background:var(--bg3);color:var(--tx);border:2px solid var(--yl);font-size:22px;cursor:pointer;box-shadow:0 4px 14px rgba(0,0,0,.4);transition:transform .15s"
  onmouseover="this.style.transform='scale(1.1)'" onmouseout="this.style.transform='scale(1)'">
  📡
  <span id="volRadarLamp" style="position:absolute;top:-2px;right:-2px;width:12px;height:12px;border-radius:50%;background:var(--tx3);border:2px solid var(--bg)"></span>
</button>

<div class="vol-radar" id="volRadar" style="bottom:72px;left:14px;display:none">
  <div class="vr-head">
    <span class="vr-lamp" id="volLamp"></span>
    <span class="vr-title">📡 رادار نوسان</span>
    <span class="vr-badge" id="volBadge">اسکن…</span>
    <span class="vr-toggle" onclick="toggleVolRadar()" title="بستن">✕</span>
  </div>
  <div class="vr-body" id="volBody">
    <select class="vr-select" id="volSelect" onchange="onVolSelect()">
      <option>در حال بارگذاری…</option>
    </select>
    <div class="vr-meta" id="volMeta">در حال پایش بازار…</div>
    <div class="vr-actions">
      <button onclick="volScanNow()">🔄 اسکن فوری</button>
      <button onclick="volTradeSelected()">⚡ معامله این نماد</button>
    </div>
  </div>
</div>

<!-- ═══ هشدار سیگنال ═══ -->
<div class="sig-alert" id="sigAlert">
  <div id="sigAlertTitle">⚠ سیگنال در حال تغییر</div>
  <div class="cd" id="sigAlertCD">02:00</div>
  <div class="fromto" id="sigAlertBody">—</div>
</div>

<!-- ═══ Position Drawer ═══ -->
<div class="drawer" id="drawer">
  <div class="drawer-head">
    <h3>مدیریت پوزیشن · <span id="drawerSym">BTCUSDT</span></h3>
    <button class="modal-close" onclick="closeDrawer()">✕</button>
  </div>
  <div class="drawer-body">
    <div class="cd-grid">
      <div class="cd-item"><div class="lb">جهت</div><div class="vl" id="drawerSide">—</div></div>
      <div class="cd-item"><div class="lb">مقدار</div><div class="vl" id="drawerQty">—</div></div>
      <div class="cd-item"><div class="lb">ورود</div><div class="vl" id="drawerEntry">—</div></div>
      <div class="cd-item"><div class="lb">مارک</div><div class="vl" id="drawerMark">—</div></div>
      <div class="cd-item"><div class="lb">اهرم</div><div class="vl" id="drawerLev">—</div></div>
      <div class="cd-item"><div class="lb">PnL</div><div class="vl" id="drawerPnl">—</div></div>
      <div class="cd-item"><div class="lb">ROE%</div><div class="vl" id="drawerRoe">—</div></div>
    </div>

    <div style="margin-top:14px;padding-top:12px;border-top:1px solid var(--bd)">
      <div class="fg">
        <label>Take Profit (قیمت)</label>
        <input type="number" id="drawerTP" step="any" placeholder="اختیاری" />
      </div>
      <div class="fg">
        <label>Stop Loss (قیمت)</label>
        <input type="number" id="drawerSL" step="any" placeholder="اختیاری" />
      </div>
      <button class="btn btn-gn" id="drawerApplyTPSL" style="width:100%;padding:10px;font-weight:800">ذخیره TP/SL</button>
    </div>
  </div>
  <div class="drawer-foot">
    <button class="btn" id="drawerPartialBtn" style="flex:1">بستن جزئی</button>
    <button class="btn btn-rd" id="drawerCloseBtn" style="flex:1">بستن کامل</button>
  </div>
</div>

<!-- اعلام خطر روند بزرگ -->
<div id="trendAlert" class="trend-alert" aria-live="assertive">
  <span class="ta-icon">⚡</span>
  <span class="ta-text" id="trendAlertText">—</span>
</div>

<div class="toast" id="toast"></div>


<!-- Research Worker -->
<div class="lab-overlay" id="researchModal" style="display:none" onclick="if(event.target===this)closeResearchPanel()">
  <div class="lab-modal" style="max-width:920px;max-height:90vh;overflow:auto" onclick="event.stopPropagation()">
    <div class="lab-head">
      <h2>کارگر پژوهشی هوش مصنوعی · فاز ۱</h2>
      <div>
        <button class="lab-run" id="btnRwRefresh" onclick="typeof refreshResearchUI==='function'&&refreshResearchUI()">به‌روزرسانی</button>
        <button class="modal-close" onclick="closeResearchPanel()">بستن ✕</button>
      </div>
    </div>
    <div style="padding:12px 16px">
      <div id="rwStatus" style="font-size:12px;font-weight:700;margin-bottom:10px;color:var(--tx2)">—</div>
      <div class="rw-grid">
        <div>
          <h3 style="margin:0 0 8px">کتابخانه دانش</h3>
          <div id="rwLibrary"></div>
        </div>
        <div>
          <h3 style="margin:0 0 8px">استراتژی‌ها / فرضیه‌ها</h3>
          <div id="rwStrategies"></div>
          <h3 style="margin:16px 0 8px">آزمایش</h3>
          <div id="rwExperiment"><div style="opacity:.7;font-size:12px">آزمایش واقعی روی کندل‌های فعلی — بدون نتیجه جعلی</div></div>
        </div>
      </div>
      <p style="font-size:11px;opacity:.7;margin-top:12px">اصل: هیچ روشی به‌خاطر شهرت پذیرفته نمی‌شود. فقط آزمایش خارج‌از‌نمونه + هزینه + کنترل نشت.</p>
    </div>
  </div>
</div>


<!-- کارآگاه سیستم -->
<div class="lab-overlay" id="detectiveModal" style="display:none" onclick="if(event.target===this)closeDetectivePanel()">
  <div class="lab-modal" style="max-width:720px;max-height:88vh;overflow:auto" onclick="event.stopPropagation()">
    <div class="lab-head">
      <h2>کارآگاه سیستم · نظارت کیفیت</h2>
      <div>
        <button class="lab-run" onclick="runDetectiveAudit();renderDetectivePanel()">ممیزی الآن</button>
        <button class="lab-run" onclick="downloadIntegrityReport()" style="background:#0d47a1">گزارش TXT</button>
        <button class="lab-run" onclick="exportLearningLog()" style="background:#1a3a5c">دانلود آموزش‌ها</button>
        <button class="lab-run" onclick="clearDetectiveIssues()" style="background:#5c1a1a">پاک کردن لیست</button>
        <button class="modal-close" onclick="closeDetectivePanel()">بستن ✕</button>
      </div>
    </div>
    <div style="padding:12px 16px">
      <div id="detStatusLine" style="font-size:12px;font-weight:700;margin-bottom:10px;color:var(--tx2)">—</div>
      <p style="font-size:12px;opacity:.85;line-height:1.5">کارآگاه مسئول تذکر نقایص است: یادگیری ضعیف، بک‌تست مشکوک، داده ناکافی، توابع لودنشده. چراغ سبز=سالم · زرد=هشدار · قرمز=بحرانی.</p>
      <div id="detIssues"></div>
    </div>
  </div>
</div>

<!-- PERF قبل از ماژول‌ها -->
<script>
window.__TABDEAL_PERF = {
  GAP_MS: 10000,
  GAP_HIDDEN_MS: 60000,
  POP_SIZE: 12,
  SCAN_GAP_MS: 15000,
  ROUND_PAUSE_MS: 30000,
  VOL_MS: 60000
};
</script>
<script type="module" src="js/main.js?v=1204-of2"></script>

<!-- 🆕 منوی VETO (شیشه‌ای) -->
<div id="vetoMenu" class="veto-menu" style="display:none">
  <div class="veto-menu-head">
    <span>🛡️ فیلترهای وتو</span>
    <button type="button" onclick="window.closeVetoMenu && window.closeVetoMenu()"
      style="background:none;border:none;color:#c4b5fd;font-size:16px;cursor:pointer;padding:0 4px">✕</button>
  </div>
  <div class="veto-menu-body" id="vetoMenuBody">
    <!-- با JS پر می‌شود -->
  </div>
  <div class="veto-menu-foot">
    <button type="button" class="veto-btn-mini" onclick="window.vetoAllOff && window.vetoAllOff()">همه خاموش</button>
    <button type="button" class="veto-btn-mini on" onclick="window.vetoAllOn && window.vetoAllOn()">همه روشن</button>
  </div>
</div>

<!-- 🆕 منوی UI ON -->
<div id="uiOnMenu" class="mini-menu">
  <div class="mini-menu-head">
    <span>🟢 وضعیت UI</span>
    <button onclick="document.getElementById('uiOnMenu').style.display='none'">✕</button>
  </div>
  <div class="mini-menu-body">
    <div>سیستم رابط کاربری فعال است.</div>
    <div style="margin-top:8px;">
      وضعیت فعلی: <span class="mini-badge on">ON</span>
    </div>
  </div>
</div>

<!-- 🆕 منوی TEST NO -->
<div id="testNoMenu" class="mini-menu">
  <div class="mini-menu-head">
    <span>🔴 وضعیت تست</span>
    <button onclick="document.getElementById('testNoMenu').style.display='none'">✕</button>
  </div>
  <div class="mini-menu-body">
    <div>وضعیت تست خودکار بازار.</div>
    <div style="margin-top:8px;">
      وضعیت فعلی: <span class="mini-badge off">NO TRADE</span>
    </div>
  </div>
</div>

<!-- 🆕 اسکریپت‌های منوی وتو -->
<script type="module">
  import './js/lab/veto-ui.js';
</script>

<!-- 🆕 اسکریپت داشبورد آمار -->
<script type="module">
  import './js/bot-stats-dashboard.js';
</script>

<!-- مودال API غیرفعال -->
<div class="lab-overlay" id="apiConnectModal" style="display:none!important;pointer-events:none;visibility:hidden" onclick="if(event.target===this)closeApiConnectPanel()">
  <div class="lab-modal" style="max-width:420px" onclick="event.stopPropagation()">
    <div class="lab-head">
      <h2>🔌 اتصال API · تب‌دیل</h2>
      <button class="modal-close" onclick="closeApiConnectPanel()">بستن ✕</button>
    </div>
    <div style="padding:16px;display:flex;flex-direction:column;gap:12px">
      <p style="font-size:12px;color:#9ab;margin:0;line-height:1.5">کلید و Secret فیوچرز را از پنل تب‌دیل وارد کن. پروکسی محلی (پورت 8787) باید روشن باشد.</p>
      <label style="font-size:12px;color:#9ab;display:flex;flex-direction:column;gap:4px">API Key
        <input type="password" id="apiKeyModal" placeholder="API Key" autocomplete="off"
          style="background:#0a1018;border:1px solid #2a3a50;color:#e8eef7;border-radius:8px;padding:10px;font-size:14px" />
      </label>
      <label style="font-size:12px;color:#9ab;display:flex;flex-direction:column;gap:4px">API Secret
        <input type="password" id="apiSecretModal" placeholder="API Secret" autocomplete="off"
          style="background:#0a1018;border:1px solid #2a3a50;color:#e8eef7;border-radius:8px;padding:10px;font-size:14px" />
      </label>
      <button type="button" id="apiSaveBtn" onclick="saveApiKeysFromModal()"
        style="background:#3a4555;color:#fff;font-weight:700;padding:11px;border-radius:8px;border:none;cursor:pointer">💾 ذخیره API</button>
      <button type="button" id="apiConnectBtn" onclick="connectAPIFromModal()"
        style="background:#1b5e20;color:#fff;font-weight:800;padding:12px;border-radius:8px;border:none;cursor:pointer;font-size:15px">🔌 اتصال API</button>
      <p id="apiModalHint" style="font-size:11px;color:#7dffa6;margin:0;min-height:16px"></p>
    </div>
  </div>
</div>


<script>
(function(){
  function killBars(){
    document.querySelectorAll('#advTestBadge,#aiOpsBadge,#advTestBadge_DISABLED,#aiOpsBadge_DISABLED').forEach(function(e){ e.remove(); });
    // هر دکمه‌ای که متنش TEST · یا AI · باشد و داخل header باشد
    try {
      document.querySelectorAll('header button, header span, body > button, body > span').forEach(function(el){
        var t = (el.textContent || '').trim();
        if (/^TEST\s*·/.test(t) || /^AI\s*·\s*(GO|ON|…)/.test(t)) {
          if (el.id === 'btnAIOps' || el.id === 'btnTestNoMenu' || el.id === 'btnAdvanced') return;
          el.remove();
        }
      });
    } catch(e) {}
  }
  killBars();
  setInterval(killBars, 800);
  document.addEventListener('DOMContentLoaded', killBars);
  window.addEventListener('load', killBars);
})();
</script>

<script type="module" src="js/lab/orderflow/of-boot.js?v=8"></script>

<script>
(function(){
  window.toggleToolsDropdown = function(ev){
    if(ev){ ev.preventDefault(); ev.stopPropagation(); }
    var p = document.getElementById('toolsDropdownPanel');
    if(!p) return;
    p.style.display = (p.style.display === 'flex') ? 'none' : 'flex';
  };
  window.closeToolsDropdown = function(){
    var p = document.getElementById('toolsDropdownPanel');
    if(p) p.style.display = 'none';
  };
  document.addEventListener('click', function(e){
    var wrap = document.getElementById('toolsDropdown');
    var p = document.getElementById('toolsDropdownPanel');
    if(!wrap || !p || p.style.display==='none') return;
    if(wrap.contains(e.target)) return;
    p.style.display = 'none';
  });
})();
</script>

</body>
</html>



================================================================================
FILE: js\api\tabdeal-account.js
SIZE: 9359
SHA256: 4F031E98005CE7D6767688061A51401FAB8A8E1F1480B6895F0B56F98E090F17
================================================================================
/**
 * js/api/tabdeal-account.js
 * Tabdeal Pro Terminal — موجودی + پوزیشن از Tabdeal
 *
 * ⚠️ نکته مهم:
 * Tabdeal endpoint های /r/fapi/v1/balance و /r/fapi/v1/positionRisk ندارند (404).
 * فقط /r/fapi/v3/account معتبر است و همان موجودی و پوزیشن‌ها را برمی‌گرداند.
 */

import { S } from '../core/state.js';
import { tdSigned, TD } from './tabdeal-client-v2.js';

// ─── فیلتر نام دارایی‌های معتبر ───
function isRealAssetName(name) {
  if (!name) return false;
  const a = String(name).toUpperCase().trim();
  const BAD = /^(MAKER|TAKER|COMMISSION|UPDATE|TIME|UID|ID|STATUS|TYPE|LEVEL|PERMISSION|CAN[A-Z]+|FEE|RATE|MARGIN|LEVERAGE|POSITION|TRADE|DEPOSIT|WITHDRAW|ACCOUNT|TOTAL|AVAILABLE|WALLET|CROSS|ISOLATED|MAX|MIN|FLAG|MODE|BOOLEAN|TRUE|FALSE|NULL|UNDEFINED|SUCCESS|CODE|MSG|MESSAGE|ERROR|RESULT|DATA|LIST)/i;
  if (BAD.test(a)) return false;
  if (/^\d+$/.test(a)) return false;
  if (!/^[A-Z][A-Z0-9]{1,11}$/.test(a)) return false;
  return true;
}

// ─── لیست دارایی‌های Tabdeal (اختیاری) ───
let assetWhitelist = null;
export async function loadAssetsWhitelist() {
  // Tabdeal endpoint /r/fapi/v1/assets ندارد (404)
  console.log('ℹ️ [assets] Tabdeal assets endpoint نداره — skip');
  return null;
}

// ─── استخراج USDT از پاسخ ───
function pickBal(row) {
  return row.availableBalance ?? row.available ?? row.crossWalletBalance ??
         row.walletBalance ?? row.balance ?? row.free ?? row.amount ??
         row.equity ?? 0;
}

// ─── همگام‌سازی پوزیشن لایو از Tabdeal ───
function importLivePositions(rows) {
  if (!Array.isArray(rows) || !rows.length) return;
  if (!Array.isArray(S.positions)) S.positions = [];
  const live = [];
  rows.forEach(r => {
    const amt = parseFloat(r.positionAmt ?? r.positionAmount ?? r.qty ?? 0) || 0;
    if (Math.abs(amt) < 1e-12) return;
    const sym = String(r.symbol || '').toUpperCase();
    if (!sym) return;
    live.push({
      id: 'LIVE_' + sym + '_' + (amt > 0 ? 'L' : 'S'),
      symbol: sym,
      qty: amt,
      entry: parseFloat(r.entryPrice || r.avgPrice || 0) || 0,
      leverage: parseFloat(r.leverage || 10) || 10,
      margin: Math.abs(amt * parseFloat(r.entryPrice || 0)) / (parseFloat(r.leverage || 10) || 10),
      liquidationPrice: parseFloat(r.liquidationPrice || 0) || null,
      live: true,
      openedAt: Date.now()
    });
  });
  if (live.length) {
    const local = S.positions.filter(p => !p.live && !String(p.id || '').startsWith('LIVE_'));
    S.positions = local.concat(live);
    console.log('[account] live positions:', live.length);
  }
}

// ─── پردازش حساب ───
function processAccount(acc, source) {
  if (!acc) return false;
  if (!S.assets) S.assets = {};
  let found = false;

  function put(asset, free, locked, src, extra) {
    if (assetWhitelist && !assetWhitelist.has(asset)) return;
    if (!isRealAssetName(asset)) return;

    const a = String(asset).toUpperCase().trim();
    const f = parseFloat(String(free ?? 0).replace(/,/g, '')) || 0;
    const l = parseFloat(String(locked ?? 0).replace(/,/g, '')) || 0;

    if (!S.assets[a]) {
      S.assets[a] = { free: 0, locked: 0, total: 0, spot: 0, futures: 0 };
    }
    const x = S.assets[a];

    if (extra && typeof extra === 'object') {
      ['walletBalance', 'availableBalance', 'crossWalletBalance', 'marginBalance', 'unrealizedProfit']
        .forEach(k => {
          if (extra[k] != null) {
            const n = parseFloat(extra[k]);
            if (!isNaN(n)) x[k] = n;
          }
        });
    }

    if (src === 'futures') {
      if (f > 0 || x.futures === 0) x.futures = f;
    } else if (src === 'spot') {
      if (f > 0 || x.spot === 0) x.spot = f;
    } else {
      if (f > 0) x.free = Math.max(x.free || 0, f);
    }

    const spotN = Number(x.spot) || 0;
    const futN  = Number(x.futures) || 0;
    if (src === 'spot' || src === 'futures') {
      x.free = spotN + futN;
    }
    x.total = (Number(x.free) || 0) + (Number(x.locked) || 0);
    if (x.total > 0 || x.free > 0) found = true;
  }

  function walk(obj, src) {
    if (!obj) return;
    if (Array.isArray(obj)) {
      obj.forEach(row => {
        if (!row || typeof row !== 'object') return;
        const asset = row.asset || row.coin || row.currency || row.assetName;
        if (!asset) return;
        put(asset, pickBal(row), row.locked ?? row.freeze ?? 0, src, row);
      });
      return;
    }
    if (typeof obj !== 'object') return;

    if (Array.isArray(obj.assets)) walk(obj.assets, src);
    if (Array.isArray(obj.balances)) walk(obj.balances, src);
    if (Array.isArray(obj.data)) walk(obj.data, src);
    if (obj.data && typeof obj.data === 'object' && !Array.isArray(obj.data)) walk(obj.data, src);
    if (Array.isArray(obj.list)) walk(obj.list, src);

    // پوزیشن‌ها — از همان پاسخ account
    if (Array.isArray(obj.positions)) {
      importLivePositions(obj.positions);
    }

    // فیلد مستقیم موجودی
    if (obj.availableBalance != null || obj.totalWalletBalance != null) {
      const u = obj.availableBalance ?? obj.maxWithdrawAmount ?? obj.totalWalletBalance;
      if (u != null) put('USDT', u, 0, src || 'futures');
    }

    // فلت
    Object.keys(obj).forEach(k => {
      if (['assets','balances','data','list','positions','canTrade','canDeposit','canWithdraw',
           'feeTier','updateTime','makerCommission','takerCommission'].includes(k)) return;
      if (!isRealAssetName(k)) return;
      const item = obj[k];
      if (typeof item === 'number' || typeof item === 'string') {
        const n = parseFloat(item);
        if (!isNaN(n)) put(k, n, 0, src);
      } else if (item && typeof item === 'object') {
        put(k, pickBal(item), item.locked ?? 0, src);
      }
    });
  }

  walk(acc, source);

  // مجوزهای ترید
  if (acc && typeof acc === 'object') {
    if (!S.permissions) S.permissions = {};
    if (acc.canTrade != null) S.permissions.canTrade = !!acc.canTrade;
    if (acc.canDeposit != null) S.permissions.canDeposit = !!acc.canDeposit;
    if (acc.canWithdraw != null) S.permissions.canWithdraw = !!acc.canWithdraw;
    if (acc.data && typeof acc.data === 'object') {
      if (acc.data.canTrade != null) S.permissions.canTrade = !!acc.data.canTrade;
      if (acc.data.canDeposit != null) S.permissions.canDeposit = !!acc.data.canDeposit;
      if (acc.data.canWithdraw != null) S.permissions.canWithdraw = !!acc.data.canWithdraw;
    }
  }

  // اطمینان از USDT
  if (S.assets.USDT) {
    const x = S.assets.USDT;
    const mx = Math.max(
      Number(x.free) || 0,
      Number(x.total) || 0,
      Number(x.spot) || 0,
      Number(x.futures) || 0,
      Number(x.availableBalance) || 0
    );
    if (!x.futures || x.futures === 0) x.futures = mx;
    if (!x.spot || x.spot === 0) x.spot = mx;
    x.free = Math.max(x.free || 0, mx);
    x.total = x.free + (Number(x.locked) || 0);
  }

  return found;
}

// ─── Refresh Account ───
export async function refreshAccount() {
  if (!TD.connected) throw new Error('اتصال API برقرار نیست');

  S.assets = {};
  let ok = false;
  let fapiOk = false;
  const errors = [];

  // ═══ فقط endpoint معتبر Tabdeal ═══
  // GET /r/fapi/v3/account  → موجودی + پوزیشن‌ها + مجوزها

  // ۱) حساب فیوچرز (منبع اصلی همه داده‌ها)
  try {
    const res = await tdSigned('GET', '/r/fapi/v3/account', {});
    console.log('[account] /r/fapi/v3/account',
      res && (res.canTrade != null ? 'canTrade=' + res.canTrade : typeof res));

    if (processAccount(res, 'futures')) {
      ok = true;
      fapiOk = true;
    }

    // پوزیشن‌های باز از پاسخ account
    if (res && Array.isArray(res.positions)) {
      importLivePositions(res.positions);
    }

    // مجوزها
    if (res && typeof res === 'object') {
      S.permissions = S.permissions || {};
      if (res.canTrade != null) S.permissions.canTrade = !!res.canTrade;
    }
  } catch (e) {
    errors.push('v3/account: ' + String(e.message || e));
    console.warn('[account] v3 fail', e.message || e);
  }

  // ۲) Spot — اختیاری، خطا را نادیده بگیر
  try {
    const res = await tdSigned('GET', '/r/api/v1/account', {});
    if (processAccount(res, 'spot')) ok = true;
  } catch (e) { /* silent */ }

  // ─── محاسبه نهایی Futures Avail برای USDT ───
  const u = S.assets.USDT || {};
  const fut = Math.max(
    Number(u.futures) || 0,
    Number(u.availableBalance) || 0,
    Number(u.walletBalance) || 0,
    Number(u.crossWalletBalance) || 0,
    Number(u.marginBalance) || 0
  );
  const spot = Number(u.spot) || 0;
  if (fut > 0 || spot > 0) {
    u.futures = Math.max(Number(u.futures) || 0, fut);
    u.free = (Number(u.futures) || 0) + spot;
    u.total = u.free + (Number(u.locked) || 0);
    S.assets.USDT = u;
  }

  if (!ok && fapiOk) ok = true;

  return {
    ok: true,
    futures: fapiOk,
    usdt: u,
    errors,
    soft: !fapiOk
  };
}

// ─── API exports ───
Object.assign(window, {
  tdRefreshAccount: refreshAccount
});


================================================================================
FILE: js\api\tabdeal-client.js
SIZE: 4640
SHA256: B86DDCDCAB2411A8786DB90C6A740A1B697E200C5F68356CE540CD70038F6FCF
================================================================================
/**
 * js/api/tabdeal-client.js
 * Tabdeal Pro Terminal — کلاینت API (فقط از پروکسی)
 * 
 * ⚠️ Tabdeal CORS رو برای هدر x-mbx-apikey بلاک می‌کنه
 * پس فقط از پروکسی محلی استفاده می‌کنیم
 */

const PROXY_BASE = 'http://127.0.0.1:8787';

const TD = {
  base: PROXY_BASE,
  activeBase: PROXY_BASE,
  connected: false,
  lastError: null,
  keys: { key: '', secret: '' }
};

// ─── کلیدها ───
export function saveKeys() {
  try {
    localStorage.setItem('td_api_key', TD.keys.key);
    localStorage.setItem('td_api_secret', TD.keys.secret);
    return true;
  } catch (e) { return false; }
}

export function loadKeys() {
  try {
    TD.keys.key = localStorage.getItem('td_api_key') || '';
    TD.keys.secret = localStorage.getItem('td_api_secret') || '';
    return TD.keys;
  } catch (e) {
    return { key: '', secret: '' };
  }
}

export function clearKeys() {
  try {
    localStorage.removeItem('td_api_key');
    localStorage.removeItem('td_api_secret');
    TD.keys = { key: '', secret: '' };
  } catch (e) {}
}

export function setKeys(key, secret) {
  TD.keys.key = (key || '').trim();
  TD.keys.secret = (secret || '').trim();
}

// ─── HMAC SHA256 ───
async function hmacSHA256(secret, message) {
  const enc = new TextEncoder();
  const cryptoKey = await crypto.subtle.importKey(
    'raw', enc.encode(secret),
    { name: 'HMAC', hash: 'SHA-256' },
    false, ['sign']
  );
  const sig = await crypto.subtle.sign('HMAC', cryptoKey, enc.encode(message));
  return Array.from(new Uint8Array(sig))
    .map(b => b.toString(16).padStart(2, '0'))
    .join('');
}

function buildQS(params) {
  return Object.keys(params)
    .filter(k => params[k] !== undefined && params[k] !== null && params[k] !== '')
    .sort()
    .map(k => encodeURIComponent(k) + '=' + encodeURIComponent(params[k]))
    .join('&');
}

// ─── Signed Request (فقط از پروکسی) ───
export async function tdSigned(method, path, params) {
  if (!TD.keys.key || !TD.keys.secret) {
    throw new Error('API Key/Secret تنظیم نشده');
  }

  params = Object.assign({}, params || {});
  params.timestamp = Date.now();
  Object.keys(params).forEach(k => {
    if (params[k] === undefined || params[k] === null || params[k] === '') {
      delete params[k];
    }
  });

  const qs = buildQS(params);
  const signature = await hmacSHA256(TD.keys.secret, qs);
  const signed = qs + '&signature=' + signature;

  // برای GET و DELETE، پارامترها در URL
  // برای POST و PUT، در body
  let url = PROXY_BASE + path;
  const opt = {
    method,
    headers: { 'X-MBX-APIKEY': TD.keys.key }
  };

  if (method === 'GET' || method === 'DELETE') {
    url += (path.includes('?') ? '&' : '?') + signed;
  } else {
    opt.headers['Content-Type'] = 'application/x-www-form-urlencoded';
    opt.body = signed;
  }

  try {
    const r = await fetch(url, opt);
    const text = await r.text();
    let data;
    try { data = JSON.parse(text); } catch (e) { data = { raw: text }; }

    if (!r.ok) {
      const msg = (data && (data.msg || data.message || data.detail || data.code)) || ('HTTP ' + r.status);
      throw new Error(String(msg));
    }

    if (data && typeof data === 'object' && !Array.isArray(data) &&
        data.code != null && Number(data.code) !== 0 && data.msg) {
      throw new Error(data.msg + ' (code ' + data.code + ')');
    }

    TD.activeBase = PROXY_BASE;
    TD.lastError = null;
    return data;
  } catch (e) {
    TD.lastError = String(e.message || e);
    throw e;
  }
}

// ─── Public Request (فقط از پروکسی) ───
export async function tdPublic(path, params) {
  const qs = params ? ('?' + buildQS(params)) : '';
  const url = PROXY_BASE + path + qs;

  try {
    const r = await fetch(url);
    if (!r.ok) throw new Error('HTTP ' + r.status);
    const data = await r.json();
    TD.activeBase = PROXY_BASE;
    return data;
  } catch (e) {
    TD.lastError = String(e.message || e);
    throw e;
  }
}

// ─── Ping ───
export async function tdPing() {
  try {
    await tdPublic('/r/fapi/v1/ping');
    return { ok: true, base: PROXY_BASE, type: 'fapi' };
  } catch (e1) {
    try {
      await tdPublic('/r/api/v1/ping');
      return { ok: true, base: PROXY_BASE, type: 'spot' };
    } catch (e2) {
      return { ok: false, error: String(e2.message || e2) };
    }
  }
}

export { TD };


================================================================================
FILE: js\api\tabdeal-client-v2.js
SIZE: 6156
SHA256: 14B08A59BE91798B729E568E4F4DDA6BB13A18187C95CD0AD3263FC351DF7836
================================================================================
/**
 * js/api/tabdeal-client-v2.js
 * Tabdeal Pro Terminal — کلاینت API (فقط از پروکسی)
 * 
 * ⚠️ Tabdeal CORS رو برای هدر x-mbx-apikey بلاک می‌کنه
 * پس فقط از پروکسی محلی استفاده می‌کنیم
 */

const PROXY_BASE = 'http://127.0.0.1:8787';

const TD = {
  base: PROXY_BASE,
  activeBase: PROXY_BASE,
  connected: false,
  lastError: null,
  keys: { key: '', secret: '' }
};

// ─── کلیدها ───
export function saveKeys() {
  try {
    localStorage.setItem('td_api_key', TD.keys.key);
    localStorage.setItem('td_api_secret', TD.keys.secret);
    return true;
  } catch (e) { return false; }
}

export function loadKeys() {
  try {
    TD.keys.key = localStorage.getItem('td_api_key') || '';
    TD.keys.secret = localStorage.getItem('td_api_secret') || '';
    return TD.keys;
  } catch (e) {
    return { key: '', secret: '' };
  }
}

export function clearKeys() {
  try {
    localStorage.removeItem('td_api_key');
    localStorage.removeItem('td_api_secret');
    TD.keys = { key: '', secret: '' };
  } catch (e) {}
}

export function setKeys(key, secret) {
  TD.keys.key = (key || '').trim();
  TD.keys.secret = (secret || '').trim();
}

// ─── HMAC SHA256 ───
async function hmacSHA256(secret, message) {
  const enc = new TextEncoder();
  const cryptoKey = await crypto.subtle.importKey(
    'raw', enc.encode(secret),
    { name: 'HMAC', hash: 'SHA-256' },
    false, ['sign']
  );
  const sig = await crypto.subtle.sign('HMAC', cryptoKey, enc.encode(message));
  return Array.from(new Uint8Array(sig))
    .map(b => b.toString(16).padStart(2, '0'))
    .join('');
}

function buildQS(params) {
  return Object.keys(params)
    .filter(k => params[k] !== undefined && params[k] !== null && params[k] !== '')
    .sort()
    .map(k => encodeURIComponent(k) + '=' + encodeURIComponent(params[k]))
    .join('&');
}

// ─── Signed Request (فقط از پروکسی) ───
export async function tdSigned(method, path, params, opts) {
  if (!TD.keys.key || !TD.keys.secret) {
    throw new Error('API Key/Secret تنظیم نشده');
  }
  opts = opts || {};
  const retries = opts.retries != null ? opts.retries : 2;

  let lastErr = null;
  for (let attempt = 0; attempt <= retries; attempt++) {
    try {
      const p = Object.assign({}, params || {});
      p.timestamp = Date.now();
      if (p.recvWindow == null) p.recvWindow = 60000;
      Object.keys(p).forEach(k => {
        if (p[k] === undefined || p[k] === null || p[k] === '') delete p[k];
      });

      const qs = buildQS(p);
      const signature = await hmacSHA256(TD.keys.secret, qs);
      const signed = qs + '&signature=' + signature;

      const url = PROXY_BASE + path + (method === 'GET' || method === 'DELETE'
        ? (path.includes('?') ? '&' : '?') + signed
        : '');

      const opt = {
        method,
        headers: { 'X-MBX-APIKEY': TD.keys.key },
        signal: AbortSignal.timeout ? AbortSignal.timeout(15000) : undefined
      };
      if (method === 'POST' || method === 'PUT') {
        opt.headers['Content-Type'] = 'application/x-www-form-urlencoded';
        opt.body = signed;
      }

      const r = await fetch(url, opt);
      const text = await r.text();
      let data;
      try { data = JSON.parse(text); } catch (e) { data = { raw: text }; }

      if (!r.ok) {
        const msg = (data && (data.msg || data.message || data.detail || data.code)) || ('HTTP ' + r.status);
        // timestamp drift → یک بار دوباره
        if (/timestamp|recvWindow|ahead|behind/i.test(String(msg)) && attempt < retries) {
          lastErr = new Error(String(msg));
          await new Promise(res => setTimeout(res, 200));
          continue;
        }
        throw new Error(String(msg));
      }

      if (data && typeof data === 'object' && !Array.isArray(data) &&
          data.code != null && Number(data.code) !== 0 && data.msg) {
        throw new Error(data.msg + ' (code ' + data.code + ')');
      }

      TD.activeBase = PROXY_BASE;
      TD.lastError = null;
      TD.connected = true;
      return data;
    } catch (e) {
      lastErr = e;
      TD.lastError = String(e.message || e);
      if (attempt < retries && /Failed to fetch|NetworkError|timeout|AbortError/i.test(String(e.message || e))) {
        await new Promise(res => setTimeout(res, 400 * (attempt + 1)));
        continue;
      }
      throw e;
    }
  }
  throw lastErr || new Error('tdSigned failed');
}

// ─── Public Request (فقط از پروکسی) ───
export async function tdPublic(path, params) {
  const qs = params ? ('?' + buildQS(params)) : '';
  const url = PROXY_BASE + path + qs;

  try {
    const r = await fetch(url);
    if (!r.ok) throw new Error('HTTP ' + r.status);
    const data = await r.json();
    TD.activeBase = PROXY_BASE;
    return data;
  } catch (e) {
    TD.lastError = String(e.message || e);
    throw e;
  }
}

// ─── Ping ───
export async function tdPing() {
  // اول خود پروکسی زنده است؟
  try {
    const r = await fetch(PROXY_BASE + '/r/fapi/v1/ping', { method: 'GET', signal: AbortSignal.timeout ? AbortSignal.timeout(5000) : undefined });
    if (r.ok || r.status === 200) {
      return { ok: true, base: PROXY_BASE, type: 'fapi' };
    }
  } catch (e0) {}
  const paths = ['/r/fapi/v1/ping', '/fapi/v1/ping', '/r/api/v1/ping', '/api/v1/ping'];
  for (let i = 0; i < paths.length; i++) {
    try {
      await tdPublic(paths[i]);
      return { ok: true, base: PROXY_BASE, type: paths[i].indexOf('fapi') >= 0 ? 'fapi' : 'spot', path: paths[i] };
    } catch (e) {}
  }
  return {
    ok: false,
    error: 'پروکسی پاسخ نداد · در پوشه ترمینال اجرا کن: py proxy.py  (پورت 8787)'
  };
}

/** تشخیص وضعیت پروکسی برای UI */
export async function checkProxyHealth() {
  try {
    const p = await tdPing();
    return p;
  } catch (e) {
    return { ok: false, error: String(e.message || e) };
  }
}

export { TD };
window.TD = TD;
window.tdPing = tdPing;
window.checkProxyHealth = checkProxyHealth;


================================================================================
FILE: js\api\tabdeal-market-v2.js
SIZE: 4562
SHA256: E340CAD3CA2D83574F41EE42DAEA4493089FDEC69F057DBAF647185F172C7628
================================================================================
/**
 * js/api/tabdeal-market-v2.js
 * Tabdeal Pro Terminal — داده بازار از Tabdeal
 * 
 * ⭐ فیوچرز: /r/fapi/v1/depth (limit مجاز)
 * ⭐ اسپات: /r/api/v3/depth (limit مجاز)
 */

import { S } from '../core/state.js';
import { fmt } from '../core/utils.js';
import { tdPublic, TD } from './tabdeal-client-v2.js';

// ─── کش نمادها ───
let symbolMap = null;

export async function loadSymbols() {
  try {
    let info = null;
    try {
      info = await tdPublic('/r/fapi/v1/exchangeInfo');
    } catch (e) {
      info = await tdPublic('/r/api/v1/exchangeInfo');
    }
    if (!info || !info.symbols) return null;

    symbolMap = {};
    info.symbols.forEach(sym => {
      const name = sym.symbol || sym.name;
      if (!name) return;
      const parts = name.split('_');
      const base = (parts[0] || '').toUpperCase();
      const quote = (parts[1] || 'USDT').toUpperCase();
      const binanceName = base + quote;

      let tickSize = 0.01, stepSize = 0.0001;
      if (sym.filters) {
        const pf = sym.filters.find(f => f.filterType === 'PRICE_FILTER');
        const lf = sym.filters.find(f => f.filterType === 'LOT_SIZE');
        if (pf && pf.tickSize) tickSize = parseFloat(pf.tickSize);
        if (lf && lf.stepSize) stepSize = parseFloat(lf.stepSize);
      }

      symbolMap[binanceName] = {
        tabdealSymbol: name,
        base, quote, tickSize, stepSize,
        minQty: parseFloat(sym.minQty || 0) || stepSize,
        minNotional: parseFloat(sym.minNotional || 0) || 1
      };
    });

    TD._symbolMap = symbolMap;
    // نمادهای رادار فقط پس از تأیید exchangeInfo فعال محسوب می‌شوند.
    window.__TABDEAL_AVAILABLE_SYMBOLS = Object.keys(symbolMap);
    window.__TABDEAL_SYMBOL_STATUS = {
      available: Object.keys(symbolMap),
      checkedAt: Date.now(),
      source: 'tabdeal-exchangeInfo'
    };
    return symbolMap;
  } catch (e) {
    console.warn('loadSymbols fail:', e);
    return null;
  }
}

export function toTabdealSymbol(sym) {
  if (symbolMap && symbolMap[sym]) return symbolMap[sym].tabdealSymbol;
  const base = sym.replace('USDT', '');
  return base + '_USDT';
}

export function getSymbolInfo(sym) {
  if (symbolMap && symbolMap[sym]) return symbolMap[sym];
  return null;
}

// ─── ساخت مسیر بر اساس بازار ───
// ─── ساخت مسیر بر اساس بازار ───
function getMarketPaths(market) {
  if (market === 'spot') {
    // ⚠️ Tabdeal اسپات: limit نمی‌پذیره!
    return {
      depth: ['/r/api/v3/depth'],
      useLimit: false
    };
  }
  // futures (پیش‌فرض)
  return {
    depth: ['/r/fapi/v1/depth'],
    useLimit: true
  };
}

// ⭐ ⭐ ⭐ قیمت دقیق از depth
export async function fetchTabdealTicker(sym, market) {
  const tdSym = toTabdealSymbol(sym);
  const mkt = market || S.market || 'futures';
  const paths = getMarketPaths(mkt);

  for (const path of paths.depth) {
    try {
      const params = paths.useLimit
        ? { symbol: tdSym, limit: 5 }
        : { symbol: tdSym };

      const d = await tdPublic(path, params);
      if (!d || !d.bids || !d.asks || !d.bids.length || !d.asks.length) {
        continue;
      }
      const bid = parseFloat(d.bids[0][0]) || 0;
      const ask = parseFloat(d.asks[0][0]) || 0;
      const mid = (bid + ask) / 2;
      if (mid <= 0) continue;

      return {
        last: mid,
        bid, ask,
        spread: ask - bid,
        spreadPct: ((ask - bid) / mid) * 100,
        chg: 0, hi: mid, lo: mid, vol: 0,
        src: 'tabdeal-' + mkt
      };
    } catch (e) {
      console.warn('fetchTabdealTicker', path, 'fail:', e.message);
    }
  }
  return null;
}

// ─── اردربوک ───
export async function fetchTabdealDepth(sym, limit, market) {
  const tdSym = toTabdealSymbol(sym);
  limit = limit || 20;
  const mkt = market || S.market || 'futures';
  const paths = getMarketPaths(mkt);

  for (const path of paths.depth) {
    try {
      const params = paths.useLimit
        ? { symbol: tdSym, limit }
        : { symbol: tdSym };

      const d = await tdPublic(path, params);
      if (d && d.bids && d.asks) return d;
    } catch (e) {}
  }
  return null;
}

Object.assign(window, {
  tdLoadSymbols: loadSymbols,
  tdGetSymbolInfo: getSymbolInfo,
  tdFetchTicker: fetchTabdealTicker
});



================================================================================
FILE: js\api\tabdeal-order.js
SIZE: 5087
SHA256: 8649D473565B9C5421DC3B2697F6228BF1CC52BEA0A87A706087AC367D2FEC4F
================================================================================
/**
 * js/api/tabdeal-order.js
 * بر اساس مستندات رسمی Tabdeal FAPI:
 *   POST https://api1.tabdeal.org/fapi/v1/order
 *   POST https://api1.tabdeal.org/fapi/v1/leverage
 * نماد: BTCUSDT (بدون _)
 * نوع: فقط LIMIT / MARKET
 * reduceOnly: فعلاً فقط false پشتیبانی می‌شود
 */

import { S } from '../core/state.js';
import { tdSigned, TD } from './tabdeal-client-v2.js';
import { getSymbolInfo } from './tabdeal-market-v2.js';

function defaultTick(sym) {
  const base = (sym || '').replace('USDT', '').replace('_', '');
  if (['BTC', 'ETH'].includes(base)) return 0.1;
  if (['BNB', 'SOL', 'AVAX', 'LINK'].includes(base)) return 0.01;
  return 0.0001;
}

function defaultStep(sym) {
  const base = (sym || '').replace('USDT', '').replace('_', '');
  if (base === 'BTC') return 0.001;
  if (base === 'ETH') return 0.01;
  if (['BNB', 'SOL'].includes(base)) return 0.1;
  return 0.001;
}

function decimalsOf(step) {
  const s = String(step);
  if (/e-/i.test(s)) return parseInt(s.split(/e-/i)[1], 10) || 0;
  const idx = s.indexOf('.');
  return idx >= 0 ? s.length - idx - 1 : 0;
}

function roundToStep(val, step) {
  if (!step || step <= 0) return val;
  const d = decimalsOf(step);
  return +(Math.floor((val / step) + 1e-12) * step).toFixed(d);
}

function roundPriceToTick(price, tick) {
  if (!tick || tick <= 0) return price;
  const d = decimalsOf(tick);
  return +(Math.round(price / tick) * tick).toFixed(d);
}

/** نماد FAPI طبق docs: BTCUSDT */
function fapiSymbol(sym) {
  return String(sym || 'BTCUSDT').replace('_', '').toUpperCase();
}

export function fmtQty(qty, sym) {
  qty = Number(qty);
  if (!isFinite(qty) || qty <= 0) return '0';
  const info = getSymbolInfo(sym);
  const step = (info && info.stepSize) ? Number(info.stepSize) : defaultStep(sym);
  const q = roundToStep(qty, step);
  if (q <= 0) return '0';
  const d = decimalsOf(step);
  return q.toFixed(d).replace(/(\.\d*?)0+$/, '$1').replace(/\.$/, '') || '0';
}

export function fmtPrice(price, sym) {
  price = Number(price);
  if (!isFinite(price) || price <= 0) return '0';
  const info = getSymbolInfo(sym);
  const tick = (info && info.tickSize) ? Number(info.tickSize) : defaultTick(sym || S.symbol);
  const p = roundPriceToTick(price, tick);
  const d = decimalsOf(tick);
  return p.toFixed(d).replace(/(\.\d*?)0+$/, '$1').replace(/\.$/, '') || '0';
}

/**
 * تنظیم اهرم — مسیر رسمی بدون /r/
 * POST /fapi/v1/leverage
 */
export async function setLeverage(sym, lev) {
  const params = {
    symbol: fapiSymbol(sym),
    leverage: String(Math.max(1, Math.min(125, Number(lev) || 1)))
  };
  try {
    return await tdSigned('POST', '/fapi/v1/leverage', params);
  } catch (e1) {
    try {
      return await tdSigned('POST', '/r/fapi/v1/leverage', params);
    } catch (e2) {
      throw e1;
    }
  }
}

export async function setMarginType(sym, type) {
  console.log('[setMarginType] در docs اهرم حرفه‌ای endpoint جدا ندارد — نادیده');
  return { ok: true, skipped: true };
}

/**
 * ثبت سفارش FAPI
 * POST /fapi/v1/order
 * فقط LIMIT و MARKET
 */
export async function placeOrder(o) {
  const type = (o.type === 'MARKET' || o.type === 'LIMIT') ? o.type : 'LIMIT';
  const qtyStr = fmtQty(o.qty, o.symbol);
  if (!qtyStr || qtyStr === '0') {
    throw new Error('مقدار سفارش نامعتبر است (step size)');
  }

  const params = {
    symbol: fapiSymbol(o.symbol),
    side: String(o.side || 'BUY').toUpperCase(),
    type,
    quantity: qtyStr
  };

  if (type === 'LIMIT') {
    const px = o.price || S.last || S.mark;
    if (!px || px <= 0) throw new Error('قیمت سفارش نامعتبر است');
    params.price = fmtPrice(px, o.symbol);
    if (!params.price || params.price === '0') {
      throw new Error('قیمت سفارش نامعتبر است');
    }
    params.timeInForce = 'GTC';
  }

  // فقط سفارش‌های بستن صریح، reduceOnly دریافت می‌کنند؛ سفارش‌های بازکننده بدون آن ارسال می‌شوند.
  // این از بازشدن پوزیشن معکوس هنگام چرخش Auto Mini جلوگیری می‌کند.
  if (o.reduceOnly) params.reduceOnly = 'true';

  console.log('[td order official]', params);

  try {
    return await tdSigned('POST', '/fapi/v1/order', params);
  } catch (e1) {
    const msg = String(e1.message || e1);
    if (/404|Not Found|path/i.test(msg)) {
      console.warn('[td order] fallback /r/fapi/v1/order');
      return await tdSigned('POST', '/r/fapi/v1/order', params);
    }
    throw e1;
  }
}

export async function cancelOrder(sym, orderId) {
  const params = {
    symbol: fapiSymbol(sym),
    orderId: String(orderId)
  };
  try {
    return await tdSigned('DELETE', '/fapi/v1/order', params);
  } catch (e1) {
    return await tdSigned('DELETE', '/r/fapi/v1/order', params);
  }
}

Object.assign(window, {
  tdPlaceOrder: placeOrder,
  tdCancelOrder: cancelOrder,
  tdSetLeverage: setLeverage,
  tdSetMarginType: setMarginType
});



================================================================================
FILE: js\bots\auto-mini.js
SIZE: 40254
SHA256: FB6787DC5D7B546354BEFDEAF2FAB9529BEC3325D0846A2B4F295AF4F628367B
================================================================================
/**
 * js/bots/auto-mini.js
 * Auto Mini: Fixed Margin & Fixed TP/SL Strategy.
 */
import { S } from '../core/state.js';
import { TF_SEC } from '../config/constants.js';
import { predictCandlesAdvanced } from '../chart/prediction.js';
import { VETO_DEFS, VETO_SWITCHES, setAll } from '../lab/veto-switches.js';
import { toast } from '../core/utils.js';

const CFG_KEY = 'tabdeal_auto_mini_cfg_v1';
const HISTORY_KEY = 'tabdeal_auto_mini_history_v1';
const STATS_KEY = 'tabdeal_auto_mini_stats_v1';
const TF_OPTIONS = ['1m', '3m', '5m', '15m'];
const CFG = {
  tf: '1m',
  leverage: 100,
  maxPos: 5,       
  fixedMargin: 100, 
  tpUsdt: 4,        
  slUsdt: 6,        
  pollMs: 300,
  forecastMs: 1200
};

let running = false;
let paused = false; 
let pollTimer = null;
let forecastTimer = null;
let lastForecastAt = 0;
let lastBarTime = null;
let forecast = null;
let logLines = [];
let savedVetoState = null;
let vetoOwned = false;
let minimized = false;
let stats = loadStats();
let history = loadHistory();
const trackedPositions = new Map();
let lastEntryBarTime = null;

function loadCfg() {
  try {
    const saved = JSON.parse(localStorage.getItem(CFG_KEY) || '{}');
    if (TF_OPTIONS.includes(saved.tf)) CFG.tf = saved.tf;
    if (saved.leverage != null) CFG.leverage = Math.max(1, Math.min(125, Number(saved.leverage) || 100));
    if (saved.maxPos != null) CFG.maxPos = Math.max(1, Math.min(50, parseInt(saved.maxPos, 10) || 5));
    if (saved.fixedMargin != null) CFG.fixedMargin = Math.max(1, Number(saved.fixedMargin) || 100);
    if (saved.tpUsdt != null) CFG.tpUsdt = Math.max(1, Number(saved.tpUsdt) || 4);
    if (saved.slUsdt != null) CFG.slUsdt = Math.max(1, Number(saved.slUsdt) || 6);
  } catch (e) {}
}
function saveCfg() {
  try { localStorage.setItem(CFG_KEY, JSON.stringify({ tf: CFG.tf, leverage: CFG.leverage, maxPos: CFG.maxPos, fixedMargin: CFG.fixedMargin, tpUsdt: CFG.tpUsdt, slUsdt: CFG.slUsdt })); } catch (e) {}
}
function loadStats() {
  try {
    const s = JSON.parse(localStorage.getItem(STATS_KEY) || '{}');
    return { wins: Number(s.wins) || 0, losses: Number(s.losses) || 0, pnl: Number(s.pnl) || 0 };
  } catch (e) { return { wins: 0, losses: 0, pnl: 0 }; }
}
function saveStats() {
  try { localStorage.setItem(STATS_KEY, JSON.stringify(stats)); } catch (e) {}
}
function loadHistory() {
  try {
    return JSON.parse(localStorage.getItem(HISTORY_KEY) || '[]');
  } catch (e) { return []; }
}
function saveHistory() {
  try { localStorage.setItem(HISTORY_KEY, JSON.stringify(history)); } catch (e) {}
}

// **اصلاح کلیدی**: پاک کردن کامل حافظه
function resetStats() {
  if (!confirm('آیا مطمئن هستید که می‌خواهید آمار سود/ضرر، برد/باخت و تاریخچه را کاملاً پاک کنید؟')) return;
  
  stats = { wins: 0, losses: 0, pnl: 0 };
  history = [];
  saveStats();
  saveHistory();
  
  updateUI();
  log('🔄 آمار و تاریخچه با موفقیت پاک شد.', true);
  toast('آمار و تاریخچه پاک شد', 'ok');
}

function generateReport() {
  if (history.length === 0) {
    toast('تاریخچه‌ای برای گزارش وجود ندارد', 'er');
    return;
  }

  let report = `📊 گزارش معاملات Auto Mini\n`;
  report += `تاریخ تولید گزارش: ${new Date().toLocaleString('fa-IR')}\n`;
  report += `--------------------------------------------------\n\n`;

  const sortedHistory = [...history].reverse();

  sortedHistory.forEach((h, index) => {
    const time = new Date(h.time).toLocaleString('fa-IR');
    const side = h.side === 'BUY' ? '🟢 LONG' : '🔴 SHORT';
    const result = h.pnl >= 0 ? '✅ سود' : '❌ ضرر';
    const pnlStr = (h.pnl >= 0 ? '+' : '') + h.pnl.toFixed(2);
    
    report += `${index + 1}. تاریخ: ${time}\n`;
    report += `   نماد: ${h.symbol} | جهت: ${side} | اهرم: ${h.leverage}x\n`;
    report += `   قیمت ورود: ${h.entry} | قیمت خروج: ${h.exitPrice}\n`;
    report += `   TP: ${h.tp || '-'} | SL: ${h.sl || '-'} | Liquidation: ~${h.liq || '-'}\n`;
    report += `   سود/ضرر: ${pnlStr} USDT | نتیجه: ${result}\n`;
    report += `   دلیل بسته شدن: ${h.reason}\n`;
    report += `--------------------------------------------------\n`;
  });

  report += `\nخلاصه کل:\n`;
  report += `کل معاملات: ${history.length}\n`;
  report += `برد: ${stats.wins} | باخت: ${stats.losses}\n`;
  report += `سود/ضرر کل: ${(stats.pnl >= 0 ? '+' : '') + stats.pnl.toFixed(2)} USDT\n`;

  const blob = new Blob([report], { type: 'text/plain;charset=utf-8' });
  const url = URL.createObjectURL(blob);
  const a = document.createElement('a');
  a.href = url;
  a.download = `AutoMini_Report_${new Date().toISOString().slice(0,10)}.txt`;
  document.body.appendChild(a);
  a.click();
  document.body.removeChild(a);
  URL.revokeObjectURL(url);
  
  log('📄 گزارش معاملات دانلود شد.', true);
  toast('گزارش دانلود شد', 'ok');
}

function recordResult(pos, price, reason) {
  if (!pos || trackedPositions.has(String(pos.id)) === false) return;
  
  const entry = Number(pos.entry) || Number(pos.price) || 0; 
  const qty = Math.abs(Number(pos.qty) || 0);
  
  if (entry === 0 || qty === 0) {
      trackedPositions.delete(String(pos.id));
      return;
  }

  const pnl = pos.qty > 0 ? qty * (price - entry) : qty * (entry - price);
  
  stats.pnl += pnl;
  if (pnl >= 0) stats.wins++;
  else stats.losses++;
  
  const liq = pos.qty > 0 ? entry * (1 - 1/(pos.leverage||CFG.leverage)) : entry * (1 + 1/(pos.leverage||CFG.leverage));

  history.push({
    time: Date.now(),
    symbol: pos.symbol,
    side: pos.qty > 0 ? 'BUY' : 'SELL',
    entry: entry,
    exitPrice: price,
    tp: pos.tp || null,
    sl: pos.sl || null,
    liq: +liq.toFixed(2),
    pnl: pnl,
    leverage: pos.leverage || CFG.leverage,
    reason: reason
  });
  saveHistory();
  
  trackedPositions.delete(String(pos.id));
  saveStats();
  
  updateUI(); 
  
  log('نتیجه ثبت شد: ' + (pnl >= 0 ? 'برد' : 'باخت') + ' (' + pnl.toFixed(2) + ' USDT)');
}
function reconcileClosedPositions(price) {
  const openIds = new Set(miniPositions().map(p => String(p.id)));
  trackedPositions.forEach((pos, id) => {
    if (!openIds.has(id)) recordResult(pos, price, 'بسته شده در صرافی/داشبورد');
  });
}
function log(message, force = false) {
  const text = new Date().toLocaleTimeString('fa-IR') + ' · ' + message;
  if (!force && logLines[0] && logLines[0].endsWith(message)) return;
  logLines.unshift(text);
  logLines = logLines.slice(0, 35);
  const el = document.getElementById('amiLog');
  if (el) el.innerHTML = logLines.map(x => '<div>' + x + '</div>').join('');
  console.log('[AUTO-MINI]', message);
}
function direction(candle) {
  if (!candle) return '';
  const open = Number(candle.open);
  const close = Number(candle.close);
  if (!(open > 0 && close > 0)) return '';
  return close >= open ? 'BUY' : 'SELL';
}
function currentCandle() {
  const list = S.candles || [];
  return list.length ? list[list.length - 1] : null;
}
function predictedCandle() {
  return forecast && forecast.forecast && forecast.forecast.length ? forecast.forecast[0] : null;
}
function signalConfidence() {
  const value = Number(forecast && forecast.acc);
  return Number.isFinite(value) ? Math.round(value) : 0;
}
function snapshotVetoAndForceAllOn() {
  if (vetoOwned) return;
  savedVetoState = Object.assign({}, VETO_SWITCHES);
  setAll(true);
  vetoOwned = true;
  log('VETO: هر ۴ فیلتر فقط برای Auto Mini روشن شد', true);
}
function restoreVeto() {
  if (!vetoOwned) return;
  VETO_DEFS.forEach(def => { VETO_SWITCHES[def.id] = !!savedVetoState[def.id]; });
  try { window.saveVetoSwitches && window.saveVetoSwitches(); } catch (e) {}
  savedVetoState = null;
  vetoOwned = false;
  log('VETO: وضعیت قبل از Auto Mini بازگردانده شد', true);
}

// ---------------------------------------------------------
// مدیریت موجودی
// ---------------------------------------------------------
function totalFreeBalance() {
  if (S.mode === 'live' && S.assets && S.assets.USDT) {
    const u = S.assets.USDT;
    return Math.max(Number(u.availableBalance) || 0, Number(u.free) || 0, Number(u.futures) || 0);
  }
  const used = (S.positions || []).reduce((sum, p) => sum + Math.abs(p.qty * p.entry) / (p.leverage || CFG.leverage), 0);
  return Math.max(0, (Number(S.wallet) || 1000) - used);
}

function calculateFloatingPnL() {
  const openPositions = (S.positions || []).filter(p => p.symbol === S.symbol);
  
  return openPositions.reduce((sum, p) => {
    if (p.pnl != null) {
        return sum + Number(p.pnl);
    }
    const qty = Math.abs(Number(p.qty) || 0);
    const entry = Number(p.entry) || 0;
    const currentPrice = Number(S.last) || entry;
    
    if (qty === 0 || entry === 0) return sum;
    
    if (p.qty > 0) {
      return sum + (currentPrice - entry) * qty;
    } else {
      return sum + (entry - currentPrice) * qty;
    }
  }, 0);
}

function qtyFor(price) {
  const available = totalFreeBalance();
  
  if (available < CFG.fixedMargin) {
      return 0;
  }
  
  if (!(price > 0 && CFG.leverage > 0)) return 0;
  
  const qty = CFG.fixedMargin * CFG.leverage / price;
  return qty >= 1 ? +qty.toFixed(3) : qty >= 0.01 ? +qty.toFixed(4) : +qty.toFixed(6);
}

// ---------------------------------------------------------
// محاسبه TP و SL بر اساس تتر
// ---------------------------------------------------------
function calculateTpSl(side, entry, qty) {
  if (qty <= 0) return null;
  
  const tpPriceDiff = CFG.tpUsdt / qty;
  const slPriceDiff = CFG.slUsdt / qty;
  
  let tp, sl;
  
  if (side === 'BUY') {
    tp = entry + tpPriceDiff;
    sl = entry - slPriceDiff;
  } else {
    tp = entry - tpPriceDiff;
    sl = entry + slPriceDiff;
  }
  
  return { tp: +tp.toFixed(2), sl: +sl.toFixed(2) };
}

function miniPositions() {
  return (S.positions || []).filter(p => p.symbol === S.symbol && p.autoMini);
}
function findPosition(side) {
  return miniPositions().find(p => (p.qty > 0 ? 'BUY' : 'SELL') === side) || null;
}
async function doFill(order) {
  if (typeof window.fillFut === 'function') return window.fillFut(order);
  const mod = await import('../trading/positions.js');
  return mod.fillFut(order);
}

async function openPosition(side, price) {
  if (paused) {
    log('⏸ ربات در حالت توقف موقت است؛ پوزیشن جدید باز نمی‌شود.');
    return false;
  }
  
  const qty = qtyFor(price);
  if (!(qty > 0)) { 
      log('ورود رد شد: موجودی آزاد کمتر از مارجین ثابت (' + CFG.fixedMargin + ' تتر) است.'); 
      return false; 
  }
  
  try {
    const res = calculateTpSl(side, price, qty);
    if (!res) return false;
    const { tp, sl } = res;

    if (S.mode === 'live') {
      const { placeOrder, setLeverage } = await import('../api/tabdeal-order.js');
      try { await setLeverage(S.symbol, CFG.leverage); } catch (e) { log('اهرم لایو تنظیم نشد؛ سفارش ادامه یافت'); }
      const result = await placeOrder({ symbol: S.symbol, side, type: 'MARKET', qty, reduceOnly: false });
      const fillPx = Number(result?.avgPrice || result?.price || price) || price;
      const fillQty = Number(result?.executedQty || qty) || qty;
      
      const actualRes = calculateTpSl(side, fillPx, fillQty);
      const actualTp = actualRes ? actualRes.tp : tp;
      const actualSl = actualRes ? actualRes.sl : sl;
      
      const newPos = { id: result?.orderId || ('AMI' + Date.now()), symbol: S.symbol, side, type: 'MARKET', entry: fillPx, price: fillPx, qty: fillQty, leverage: CFG.leverage, tp: actualTp, sl: actualSl, status: 'FILLED', autoMini: true, time: Date.now() };
      await doFill(newPos);
      trackedPositions.set(String(newPos.id), newPos);
      
      log((side === 'BUY' ? 'خرید' : 'فروش') + ' · TP: ' + actualTp + ' | SL: ' + actualSl, true);
    } else {
      const newPos = { id: 'AMI' + Date.now(), symbol: S.symbol, side, type: 'MARKET', entry: price, price: price, qty, leverage: CFG.leverage, tp, sl, status: 'FILLED', autoMini: true, time: Date.now() };
      await doFill(newPos);
      trackedPositions.set(String(newPos.id), newPos);
      
      log((side === 'BUY' ? 'خرید' : 'فروش') + ' · TP: ' + tp + ' | SL: ' + sl, true);
      const targetEl = document.getElementById('amiTarget');
      if (targetEl) targetEl.textContent = (side === 'BUY' ? 'BUY → ' : 'SELL → ') + tp;
      log((side === 'BUY' ? '🟢 LONG' : '🔴 SHORT') + ' باز شد @ ' + price + ' · TP=' + tp + ' · SL=' + sl, true);
      if (typeof window.renderAll === 'function') window.renderAll();
      lastEntryBarTime = currentCandle()?.time; 
      return true;
    }
    const actualPosition = (S.positions || []).find(p => p.autoMini && p.symbol === S.symbol && ((p.qty > 0 ? 'BUY' : 'SELL') === side));
    const actualTp = actualPosition?.tp || tp;
    const actualSl = actualPosition?.sl || sl;
    const targetEl = document.getElementById('amiTarget');
    if (targetEl) targetEl.textContent = (side === 'BUY' ? 'BUY → ' : 'SELL → ') + actualTp;
    log((side === 'BUY' ? '🟢 LONG' : '🔴 SHORT') + ' باز شد @ ' + price + ' · TP=' + actualTp + ' · SL=' + actualSl, true);
    if (typeof window.renderAll === 'function') window.renderAll();
    lastEntryBarTime = currentCandle()?.time;
    return true;
  } catch (e) {
    log('خطای ورود: ' + (e.message || e), true);
    toast('Auto Mini: خطای ورود', 'er');
    return false;
  }
}

async function closePosition(pos, price, reason) {
  if (!pos) return false;
  const side = pos.qty > 0 ? 'BUY' : 'SELL';
  const closeSide = side === 'BUY' ? 'SELL' : 'BUY';
  const qty = Math.abs(pos.qty);
  try {
    if (S.mode === 'live') {
      const { placeOrder } = await import('../api/tabdeal-order.js');
      await placeOrder({ symbol: S.symbol, side: closeSide, type: 'MARKET', qty, reduceOnly: true });
    }
    await doFill({ id: 'AMI-CLOSE' + Date.now(), symbol: S.symbol, side: closeSide, type: 'MARKET', price, qty, leverage: pos.leverage || CFG.leverage, reduceOnly: true, closePos: true, posId: pos.id, status: 'FILLED', autoMini: true, time: Date.now() });
    
    recordResult(pos, price, reason);
    
    log('پوزیشن ' + side + ' بسته شد · ' + reason, true);
    if (typeof window.renderAll === 'function') window.renderAll();
    return true;
  } catch (e) {
    log('خطای بستن: ' + (e.message || e), true);
    toast('Auto Mini: بستن پوزیشن ناموفق بود', 'er');
    return false;
  }
}
function refreshForecast(force = false) {
  const data = S.candles || [];
  if (data.length < 50) {
    forecast = null;
    return;
  }
  if (!force && Date.now() - lastForecastAt < CFG.forecastMs) return;
  lastForecastAt = Date.now();
  try { forecast = predictCandlesAdvanced(data, 1); } catch (e) { forecast = null; }
  const pred = predictedCandle();
  const live = currentCandle();
  const liveDir = direction(live);
  const predDir = direction(pred);
  const el = document.getElementById('amiSignal');
  if (el) el.textContent = 'زنده: ' + (liveDir || 'خنثی') + ' · پیش‌بینی: ' + (predDir || 'خنثی');
}

// **بررسی دقیق TP/SL به تتر**
async function checkTpSlHits() {
  if (!running) return;
  const positions = miniPositions();
  const currentPrice = Number(S.last);
  if (!currentPrice) return;
  
  for (const pos of positions) {
    const qty = Math.abs(Number(pos.qty) || 0);
    const entry = Number(pos.entry) || 0;
    if (qty === 0 || entry === 0) continue;
    
    // محاسبه سود/ضرر لحظه‌ای به تتر
    const pnl = pos.qty > 0 ? qty * (currentPrice - entry) : qty * (entry - currentPrice);
    
    // نکته: اگر PnL خود پوزیشن در دسترس است، از آن استفاده کن (دقیق‌تر)
    const actualPnl = pos.pnl != null ? Number(pos.pnl) : pnl;
    
    if (actualPnl >= CFG.tpUsdt) {
      log('🎯 سود به ' + actualPnl.toFixed(2) + ' تتر رسید (TP). بستن پوزیشن...', true);
      await closePosition(pos, currentPrice, 'برخورد با حد سود (TP)');
    } else if (actualPnl <= -CFG.slUsdt) {
      log('🛑 ضرر به ' + actualPnl.toFixed(2) + ' تتر رسید (SL). بستن پوزیشن...', true);
      await closePosition(pos, currentPrice, 'برخورد با حد ضرر (SL)');
    }
  }
}

async function step() {
  if (!running) return;
  
  if (paused) {
    const openPositions = miniPositions();
    if (openPositions.length > 0) {
      const live = currentCandle();
      const barTime = Number(live?.time);
      const newBar = lastBarTime != null && barTime !== lastBarTime;
      if (newBar) {
          for (const p of openPositions.slice()) await closePosition(p, S.last, 'رسیدن به کندل بعدی (در حالت توقف موقت)');
      }
      lastBarTime = barTime;
      const badge = document.getElementById('amiStatus');
      if (badge) badge.textContent = '⏸ توقف موقت (منتظر بسته شدن پوزیشن)';
      updateLiveInfo();
      return; 
    } else {
      paused = false;
      log('▶ توقف موقت پایان یافت (همه پوزیشن‌ها بسته شدند). ربات به حالت عادی بازگشت.', true);
      updateUI();
    }
  }

  // **چک کردن TP/SL قبل از هر چیز**
  await checkTpSlHits();

  refreshForecast();
  const live = currentCandle();
  if (!live || !(S.last > 0)) return;
  
  reconcileClosedPositions(S.last);
  miniPositions().forEach(pos => trackedPositions.set(String(pos.id), { ...pos }));
  
  const barTime = Number(live.time);
  const newBar = lastBarTime != null && barTime !== lastBarTime;
  const predDir = direction(predictedCandle()); 
  const positions = miniPositions();
  const confidence = signalConfidence();
  const confidenceMessage = 'در این تایم‌فریم بخاطر سیگنال کم معامله نمی‌شود؛ صبر کنید تا سیگنال بالای ۶۰٪ بیاید';
  const confidenceEl = document.getElementById('amiConfidence');
  if (confidenceEl) confidenceEl.textContent = confidence + '%';
  
  if (confidence < 60) {
    const notice = document.getElementById('amiNotice');
    if (notice) notice.textContent = confidenceMessage;
    if (!positions.length) log('⏳ ' + confidenceMessage, false);
  } else {
    const notice = document.getElementById('amiNotice');
    if (notice) notice.textContent = 'سیگنال مناسب است؛ آماده بررسی ورود';
  }

  if (newBar && positions.length) {
    for (const p of positions.slice()) await closePosition(p, S.last, 'رسیدن به کندل بعدی');
  }
  lastBarTime = barTime;
  
  const current = findPosition(predDir) || miniPositions()[0];
  const openCount = miniPositions().length;
  
  const availableM = totalFreeBalance(); 
  const canOpenNew = availableM >= CFG.fixedMargin;
  
  const canEnterThisBar = lastEntryBarTime !== barTime;

  if (predDir && confidence >= 60 && openCount < CFG.maxPos && canOpenNew && canEnterThisBar) {
    if (current && newBar && predDir !== (current.qty > 0 ? 'BUY' : 'SELL')) {
       await closePosition(current, S.last, 'تغییر جهت پیش‌بینی در کندل جدید');
    }
    
    if (!findPosition(predDir)) {
        await openPosition(predDir, S.last);
    }
  } else if (predDir && openCount >= CFG.maxPos) {
    const notice = document.getElementById('amiNotice');
    if (notice) notice.textContent = 'سقف تعداد پوزیشن‌های مجاز پر است؛ پس از بسته‌شدن یکی، ورود جدید آزاد می‌شود';
  } else if (predDir && !canOpenNew) {
    const notice = document.getElementById('amiNotice');
    if (notice) notice.textContent = 'موجودی آزاد کمتر از مارجین ثابت (' + CFG.fixedMargin + ' تتر) است.';
  }
  
  const badge = document.getElementById('amiStatus');
  if (badge) badge.textContent = running ? 'در حال اجرا · ' + CFG.tf : 'متوقف';

  updateLiveInfo(); 
}

function updateTpSlProjection() {
  const el = document.getElementById('amiTpSlProjection');
  if (!el) return;

  const price = Number(S.last);
  if (!price) {
    el.innerHTML = '<span style="color:#94a3b8">قیمت فعلی نامشخص است</span>';
    return;
  }

  const available = totalFreeBalance();
  
  if (available < CFG.fixedMargin) {
    el.innerHTML = '<span style="color:#94a3b8">موجودی کافی برای باز کردن پوزیشن وجود ندارد (نیاز به ' + CFG.fixedMargin + ' تتر)</span>';
    return;
  }

  el.innerHTML = `
    <div style="display:flex; justify-content:space-between; margin-bottom:4px;">
      <span style="color:#94a3b8">مارجین هر پوزیشن:</span>
      <span style="font-weight:bold; color:#38bdf8">${CFG.fixedMargin.toFixed(2)} USDT</span>
    </div>
    <div style="display:flex; justify-content:space-between; margin-bottom:4px;">
      <span style="color:#94a3b8">سود هدف (TP):</span>
      <span style="font-weight:bold; color:#10b981">+${CFG.tpUsdt.toFixed(2)} USDT</span>
    </div>
    <div style="display:flex; justify-content:space-between;">
      <span style="color:#94a3b8">ضرر هدف (SL):</span>
      <span style="font-weight:bold; color:#ef4444">-${CFG.slUsdt.toFixed(2)} USDT</span>
    </div>
    <div style="font-size:10px; color:#64748b; margin-top:4px; text-align:left;">
      * موجودی آزاد: ${available.toFixed(1)} | اهرم: ${CFG.leverage}x
    </div>
  `;
}

function updateLiveInfo() {
  const el = document.getElementById('amiLiveInfo');
  if (!el) return;

  const floatingPnl = calculateFloatingPnL();
  const totalPnl = stats.pnl + floatingPnl;
  const initialWallet = Number(S.wallet) || 1000;
  const equity = initialWallet + totalPnl;

  const color = totalPnl >= 0 ? '#10b981' : '#ef4444';
  const sign = totalPnl >= 0 ? '+' : '';

  el.innerHTML = `
    <div style="display:flex; justify-content:space-between; margin-bottom:4px;">
      <span style="color:#94a3b8">موجودی کل:</span>
      <span style="font-weight:bold; color:#f8fafc">${equity.toFixed(2)} USDT</span>
    </div>
    <div style="display:flex; justify-content:space-between;">
      <span style="color:#94a3b8">سود/ضرر شناور:</span>
      <span style="font-weight:bold; color:${color}">${sign}${floatingPnl.toFixed(2)} USDT</span>
    </div>
    <div style="display:flex; justify-content:space-between; margin-top:2px; padding-top:2px; border-top:1px solid #334155;">
      <span style="color:#94a3b8">سود/ضرر کل:</span>
      <span style="font-weight:bold; color:${totalPnl >= 0 ? '#10b981' : '#ef4444'}">${sign}${totalPnl.toFixed(2)} USDT</span>
    </div>
  `;

  updateTpSlProjection();
}

export async function selectAutoMiniTf(tf) {
  if (!TF_OPTIONS.includes(tf)) return;
  CFG.tf = tf;
  saveCfg();
  const sel = document.getElementById('amiTf');
  if (sel) sel.value = tf;
  if (typeof window.setTF === 'function' && S.tf !== tf) {
    window.setTF(tf);
    await new Promise(resolve => setTimeout(resolve, 350));
  } else {
    S.tf = tf;
  }
  refreshForecast(true);
  log('تایم‌فریم انتخاب شد: ' + tf, true);
  updateUI();
}
function readForm() {
  const lev = Number(document.getElementById('amiLev')?.value);
  if (lev > 0 && lev <= 125) CFG.leverage = lev;
  
  const marginInput = Number(document.getElementById('amiFixedMargin')?.value);
  if (marginInput > 0) CFG.fixedMargin = marginInput;

  const tpInput = Number(document.getElementById('amiTpUsdt')?.value);
  if (tpInput > 0) CFG.tpUsdt = tpInput;

  const slInput = Number(document.getElementById('amiSlUsdt')?.value);
  if (slInput > 0) CFG.slUsdt = slInput;

  saveCfg();
  updateTpSlProjection();
}
function updateUI() {
  const run = document.getElementById('amiRun');
  if (run) { 
    run.textContent = running ? '⏹ توقف کامل' : '▶ اجرا'; 
    run.style.background = running ? 'linear-gradient(135deg, #ef4444, #b91c1c)' : 'linear-gradient(135deg, #10b981, #047857)';
    run.style.boxShadow = running ? '0 4px 15px rgba(239, 68, 68, 0.4)' : '0 4px 15px rgba(16, 185, 129, 0.4)';
  }
  
  const pauseBtn = document.getElementById('amiPause');
  if (pauseBtn) {
    pauseBtn.style.display = running ? 'block' : 'none';
    pauseBtn.textContent = paused ? '▶ ادامه (لغو توقف)' : '⏸ توقف موقت (منتظر بسته شدن پوزیشن‌ها)';
    pauseBtn.style.background = paused ? 'linear-gradient(135deg, #f59e0b, #d97706)' : 'linear-gradient(135deg, #334155, #1e293b)';
  }

  const status = document.getElementById('amiStatus');
  if (status) {
    if (!running) status.textContent = 'غیرفعال';
    else if (paused) status.textContent = '⏸ توقف موقت';
    else status.textContent = 'در حال اجرا · ' + CFG.tf;
  }
  
  const count = document.getElementById('amiPos');
  if (count) count.textContent = String(miniPositions().length);
  
  const mode = document.getElementById('amiMode');
  if (mode) mode.textContent = S.mode === 'live' ? 'لایو' : 'دمو';
  
  const pnlEl = document.getElementById('amiPnl');
  if (pnlEl) {
    pnlEl.textContent = (stats.pnl >= 0 ? '+' : '') + stats.pnl.toFixed(2) + ' USDT';
    pnlEl.style.color = stats.pnl >= 0 ? '#10b981' : '#ef4444';
  }
  const wlEl = document.getElementById('amiWinLoss');
  if (wlEl) wlEl.textContent = stats.wins + ' / ' + stats.losses;

  updateLiveInfo(); 
}

export function startAutoMini() {
  if (running) return;
  readForm();
  if (S.tf !== CFG.tf && typeof window.setTF === 'function') window.setTF(CFG.tf);
  snapshotVetoAndForceAllOn();
  running = true;
  paused = false;
  lastBarTime = null;
  lastEntryBarTime = null;
  refreshForecast(true);
  log('▶ شروع · ' + CFG.tf + ' · پیش‌بینی ۱ کندل · ' + (S.mode === 'live' ? 'LIVE' : 'DEMO'), true);
  toast('Auto Mini شروع شد · VETO 4/4', 'ok');
  updateUI();
  step();
  pollTimer = setInterval(step, CFG.pollMs);
  forecastTimer = setInterval(() => refreshForecast(true), CFG.forecastMs);
}

export async function stopAutoMini() {
  if (!running) return;
  running = false;
  paused = false;
  if (pollTimer) clearInterval(pollTimer);
  if (forecastTimer) clearInterval(forecastTimer);
  pollTimer = forecastTimer = null;
  for (const p of miniPositions().slice()) await closePosition(p, S.last || p.entry, 'توقف کامل Auto Mini');
  reconcileClosedPositions(S.last || 0);
  restoreVeto();
  log('⏹ توقف کامل و بستن پوزیشن‌های Auto Mini', true);
  toast('Auto Mini متوقف شد', 'ok');
  updateUI();
}

export function togglePauseAutoMini() {
  if (!running) return;
  paused = !paused;
  if (paused) {
    log('⏸ توقف موقت فعال شد. تا بسته شدن پوزیشن‌های فعلی، پوزیشن جدید باز نمی‌شود.', true);
    toast('توقف موقت فعال شد', 'ok');
  } else {
    log('▶ توقف موقت لغو شد. ربات به حالت عادی بازگشت.', true);
    toast('توقف موقت لغو شد', 'ok');
  }
  updateUI();
}

export function toggleAutoMini() { return running ? stopAutoMini() : startAutoMini(); }
export function minimizeAutoMiniPanel() {
  const panel = document.getElementById('autoMiniPanel');
  if (!panel) return;
  panel.style.display = 'none';
  minimized = true;
  const btn = document.getElementById('btnAutoMini');
  if (btn) {
    btn.classList.add('on');
    btn.title = 'بازکردن پنل Auto Mini';
  }
  toast('Auto Mini کوچک شد؛ برای بازگشت دوباره AUTO MINI را بزن', 'ok');
}

export function openAutoMiniPanel() {
  let panel = document.getElementById('autoMiniPanel');
  if (!panel) {
    const savedLev = CFG.leverage;
    panel = document.createElement('div');
    panel.id = 'autoMiniPanel';
    
    panel.style.cssText = `
      position: fixed; top: 80px; left: 20px; width: 380px;
      background: linear-gradient(145deg, #0f172a, #1e293b);
      border: 1px solid #334155; border-radius: 16px;
      box-shadow: 0 20px 50px rgba(0,0,0,0.5), inset 0 1px 0 rgba(255,255,255,0.1);
      color: #f8fafc; font-family: 'Segoe UI', Tahoma, sans-serif; direction: rtl;
      z-index: 9999; display: none; flex-direction: column; overflow: hidden;
      backdrop-filter: blur(10px);
    `;

    panel.innerHTML = `
      <div style="display:flex; align-items:center; justify-content:space-between; padding:12px 16px; background:rgba(255,255,255,0.03); border-bottom:1px solid #334155;">
        <div style="display:flex; align-items:center; gap:8px;">
          <span style="font-size:20px;">⚡</span>
          <b style="font-size:15px; letter-spacing:0.5px;">Auto Mini</b>
          <span id="amiMode" style="font-size:10px; background:#334155; padding:2px 8px; border-radius:20px; color:#94a3b8;">دمو</span>
        </div>
        <div style="display:flex; gap:6px;">
          <button id="amiMin" style="background:transparent; border:none; color:#94a3b8; cursor:pointer; font-size:16px;">−</button>
          <button id="amiClose" style="background:transparent; border:none; color:#ef4444; cursor:pointer; font-size:16px;">✕</button>
        </div>
      </div>

      <div style="padding:16px; display:flex; flex-direction:column; gap:14px; overflow-y:auto; max-height:80vh;">
        
        <div style="background:rgba(0,0,0,0.3); padding:12px; border-radius:12px; border:1px solid #334155;">
           <div style="font-size:11px; color:#94a3b8; margin-bottom:8px; display:flex; justify-content:space-between;">
               <span>💼 وضعیت لحظه‌ای حساب</span>
               <span style="color:#10b981; font-size:10px;">● زنده</span>
           </div>
           <div id="amiLiveInfo" style="font-size:13px; line-height:1.8;">
           </div>
        </div>

        <div style="display:grid; grid-template-columns:1fr 1fr; gap:10px;">
          <div style="background:rgba(255,255,255,0.03); padding:10px; border-radius:10px; border:1px solid #334155;">
            <div style="font-size:11px; color:#94a3b8; margin-bottom:4px;">وضعیت</div>
            <b id="amiStatus" style="font-size:13px; color:#38bdf8;">غیرفعال</b>
          </div>
          <div style="background:rgba(255,255,255,0.03); padding:10px; border-radius:10px; border:1px solid #334155;">
            <div style="font-size:11px; color:#94a3b8; margin-bottom:4px;">پوزیشن باز</div>
            <b id="amiPos" style="font-size:13px; color:#38bdf8;">0</b>
          </div>
        </div>

        <div style="display:grid; grid-template-columns:1fr 1fr; gap:10px;">
          <div style="background:rgba(255,255,255,0.03); padding:10px; border-radius:10px; border:1px solid #334155;">
            <div style="font-size:11px; color:#94a3b8; margin-bottom:4px;">سیگنال</div>
            <b id="amiSignal" style="font-size:12px; color:#e2e8f0;">—</b>
          </div>
          <div style="background:rgba(255,255,255,0.03); padding:10px; border-radius:10px; border:1px solid #334155;">
            <div style="font-size:11px; color:#94a3b8; margin-bottom:4px;">قدرت / TP</div>
            <b id="amiConfidence" style="font-size:12px; color:#e2e8f0;">—</b>
            <span style="color:#475569">/</span>
            <b id="amiTarget" style="font-size:12px; color:#e2e8f0;">—</b>
          </div>
        </div>

        <div style="display:grid; grid-template-columns:1fr 1fr; gap:10px;">
          <div style="background:rgba(255,255,255,0.03); padding:10px; border-radius:10px; border:1px solid #334155; position:relative;">
            <div style="font-size:11px; color:#94a3b8; margin-bottom:4px; display:flex; justify-content:space-between; align-items:center;">
              <span>سود/ضرر بسته شده</span>
              <button id="amiResetStats" title="ریست آمار" style="background:transparent; border:none; color:#64748b; cursor:pointer; font-size:12px; padding:0; line-height:1;">🔄</button>
            </div>
            <b id="amiPnl" style="font-size:13px; color:#10b981;">0.00 USDT</b>
          </div>
          <div style="background:rgba(255,255,255,0.03); padding:10px; border-radius:10px; border:1px solid #334155;">
            <div style="font-size:11px; color:#94a3b8; margin-bottom:4px;">برد / باخت</div>
            <b id="amiWinLoss" style="font-size:13px; color:#e2e8f0;">0 / 0</b>
          </div>
        </div>

        <div id="amiNotice" style="font-size:11px; color:#fbbf24; text-align:center; min-height:16px;">—</div>

        <div style="display:flex; flex-direction:column; gap:8px; background:rgba(0,0,0,0.2); padding:12px; border-radius:12px;">
          <label style="display:flex; justify-content:space-between; align-items:center; font-size:12px; color:#cbd5e1;">
            تایم‌فریم
            <select id="amiTf" style="background:#1e293b; color:#f8fafc; border:1px solid #475569; border-radius:6px; padding:4px 8px; font-size:12px; outline:none;">
              <option value="1m">۱ دقیقه</option><option value="3m">۳ دقیقه</option><option value="5m">۵ دقیقه</option><option value="15m">۱۵ دقیقه</option>
            </select>
          </label>
          <label style="display:flex; justify-content:space-between; align-items:center; font-size:12px; color:#cbd5e1;">
            اهرم
            <select id="amiLev" style="background:#1e293b; color:#f8fafc; border:1px solid #475569; border-radius:6px; padding:4px 8px; font-size:12px; outline:none;">
              ${[1,2,3,5,10,15,20,25,50,75,100].map(n => `<option value="${n}">×${n}</option>`).join('')}
            </select>
          </label>
          <label style="display:flex; justify-content:space-between; align-items:center; font-size:12px; color:#cbd5e1;">
            حداکثر پوزیشن
            <select id="amiMaxPos" style="background:#1e293b; color:#f8fafc; border:1px solid #475569; border-radius:6px; padding:4px 8px; font-size:12px; outline:none;">
              ${Array.from({ length: 10 }, (_, i) => i + 1).map(n => `<option value="${n}"${n === CFG.maxPos ? ' selected' : ''}>${n}</option>`).join('')}
            </select>
          </label>
        </div>

        <div style="display:grid; grid-template-columns:1fr 1fr; gap:10px; background:rgba(0,0,0,0.2); padding:12px; border-radius:12px; border:1px solid #334155;">
          <label style="display:flex; flex-direction:column; gap:4px; font-size:11px; color:#cbd5e1;">
            مارجین هر پوزیشن (تتر)
            <input id="amiFixedMargin" type="number" min="1" step="10" value="100" style="background:#1e293b; color:#38bdf8; font-weight:bold; border:1px solid #475569; border-radius:6px; padding:6px; font-size:14px; text-align:center; outline:none;">
          </label>
        </div>

        <div style="display:grid; grid-template-columns:1fr 1fr; gap:10px; background:rgba(0,0,0,0.2); padding:12px; border-radius:12px; border:1px solid #334155;">
          <label style="display:flex; flex-direction:column; gap:4px; font-size:11px; color:#cbd5e1;">
            حد سود (تتر)
            <input id="amiTpUsdt" type="number" min="1" step="1" value="4" style="background:#1e293b; color:#10b981; font-weight:bold; border:1px solid #475569; border-radius:6px; padding:6px; font-size:14px; text-align:center; outline:none;">
          </label>
          <label style="display:flex; flex-direction:column; gap:4px; font-size:11px; color:#cbd5e1;">
            حد ضرر (تتر)
            <input id="amiSlUsdt" type="number" min="1" step="1" value="6" style="background:#1e293b; color:#ef4444; font-weight:bold; border:1px solid #475569; border-radius:6px; padding:6px; font-size:14px; text-align:center; outline:none;">
          </label>
        </div>

        <div style="background:rgba(0,0,0,0.3); padding:10px; border-radius:10px; border:1px solid #334155;">
           <div style="font-size:11px; color:#94a3b8; margin-bottom:6px;">📊 پیش‌بینی سود/ضرر (بر اساس مارجین و اهرم فعلی)</div>
           <div id="amiTpSlProjection" style="font-size:12px; line-height:1.6;">
               <!-- محتوای اینجا توسط JS پر می‌شود -->
           </div>
        </div>

        <div style="display:flex; flex-direction:column; gap:8px; margin-top:4px;">
          <button id="amiRun" style="padding:12px; border:none; border-radius:10px; font-weight:bold; font-size:14px; color:white; cursor:pointer; transition:all 0.2s; background:linear-gradient(135deg, #10b981, #047857); box-shadow:0 4px 15px rgba(16, 185, 129, 0.4);">▶ اجرا</button>
          <button id="amiPause" style="display:none; padding:10px; border:none; border-radius:10px; font-weight:bold; font-size:13px; color:white; cursor:pointer; transition:all 0.2s; background:linear-gradient(135deg, #334155, #1e293b);">⏸ توقف موقت</button>
          
          <button id="amiReport" style="padding:10px; border:1px solid #475569; border-radius:10px; font-weight:bold; font-size:12px; color:#cbd5e1; cursor:pointer; transition:all 0.2s; background:transparent; margin-top:4px;">📄 دریافت گزارش معاملات (Log)</button>
        </div>
        
        <p style="font-size:10px; color:#64748b; text-align:center; margin:0;">VETO 4/4 فعال · فقط یک کندل</p>

        <div id="amiLog" style="background:#020617; border:1px solid #1e293b; border-radius:8px; padding:8px; font-size:10px; color:#94a3b8; max-height:120px; overflow-y:auto; font-family:monospace; line-height:1.6;"></div>
      </div>
    `;
    
    document.body.appendChild(panel);
    
    panel.querySelector('#amiClose').onclick = () => { panel.style.display = 'none'; };
    panel.querySelector('#amiMin').onclick = () => minimizeAutoMiniPanel();
    panel.querySelector('#amiRun').onclick = () => toggleAutoMini();
    panel.querySelector('#amiPause').onclick = () => togglePauseAutoMini();
    panel.querySelector('#amiResetStats').onclick = () => resetStats();
    panel.querySelector('#amiReport').onclick = () => generateReport();
    panel.querySelector('#amiTf').onchange = e => selectAutoMiniTf(e.target.value);
    panel.querySelector('#amiMaxPos').addEventListener('change', e => {
      CFG.maxPos = Math.max(1, Math.min(50, parseInt(e.target.value, 10) || 5));
      saveCfg();
      log('حداکثر پوزیشن Auto Mini: ' + CFG.maxPos, true);
      updateUI();
    });
    ['amiLev', 'amiFixedMargin', 'amiTpUsdt', 'amiSlUsdt'].forEach(id => panel.querySelector('#' + id).addEventListener('change', readForm));
    panel.querySelector('#amiTpUsdt').addEventListener('input', readForm);
    panel.querySelector('#amiSlUsdt').addEventListener('input', readForm);
    
    panel.querySelector('#amiTf').value = CFG.tf;
    panel.querySelector('#amiLev').value = savedLev;
    panel.querySelector('#amiMaxPos').value = String(CFG.maxPos);
    panel.querySelector('#amiFixedMargin').value = CFG.fixedMargin;
    panel.querySelector('#amiTpUsdt').value = CFG.tpUsdt;
    panel.querySelector('#amiSlUsdt').value = CFG.slUsdt;

    updateLiveInfo();
  }
  
  panel.style.display = 'flex';
  minimized = false;
  const btn = document.getElementById('btnAutoMini');
  if (btn) {
    btn.classList.toggle('on', running);
    btn.title = 'ترید کوتاه‌مدت یک کندلی';
  }
  updateUI();
  refreshForecast(true);
}
function bindWindow() {
  window.openAutoMiniPanel = openAutoMiniPanel;
  window.startAutoMini = startAutoMini;
  window.stopAutoMini = stopAutoMini;
  window.toggleAutoMini = toggleAutoMini;
  window.togglePauseAutoMini = togglePauseAutoMini;
  window.minimizeAutoMiniPanel = minimizeAutoMiniPanel;
  window.selectAutoMiniTf = selectAutoMiniTf;
  window.resetAutoMiniStats = resetStats;
  window.generateAutoMiniReport = generateReport;
}
loadCfg();
bindWindow();
console.log('[AUTO-MINI] module loaded');


================================================================================
FILE: js\bots\auto-trader.js
SIZE: 46430
SHA256: B93CEAECE635F10DB44DEF36CE91A6365DD11E7BB4EB84FE170A5F786117AE26
================================================================================
/**
 * js/bots/auto-trader.js · v3
 * ترید اتومات · minimize · PnL · بودجه سهمی · یادگیری
 * 🔧 v3: رفع policy_only_strong کاذب + اعتماد به Precision + لاگ دقیق
 * 🔧 v4: مدیریت ریسک پویا (ATR) + کاهش اهرم در بازار پرنوسان
 */
import { S } from '../core/state.js';
import { fmt, toast } from '../core/utils.js';

const AT_CFG_KEY = 'tabdeal_auto_cfg_v1';
const CFG = {
  intervalMs: 8000,
  minConf: 55,
  balPct: 15,
  budget: 500,
  maxPos: 2,
  rr: 2.0,
  slAtrMult: 1.3,
  cooldownMs: 90000,
  onlyStrong: false,
  smartSafe: true,
  leverage: 10,
  maxLev: 20,
  allowHighLev: false,
  style: 'short',
  scalpMode: true,
  maxSameSide: 1,
  pauseAfterLossMs: 180000,
  minConfHighLev: 55,
  maxDailyLossPct: 8,
  scaleIn: true,
  scaleInMinRoe: 1.2,
  scaleInMaxAdds: 2,
  scaleInPct: 0.5
};

function loadCfg() {
  try {
    const o = JSON.parse(localStorage.getItem(AT_CFG_KEY) || '{}');
    if (!o || typeof o !== 'object') return;
    if (o.minConf != null) CFG.minConf = Math.max(1, Math.min(99, Number(o.minConf)));
    if (o.balPct != null) CFG.balPct = Math.max(1, Math.min(100, Number(o.balPct)));
    if (o.budget != null) CFG.budget = Math.max(0, Number(o.budget) || 0);
    if (o.maxPos != null) CFG.maxPos = Math.max(1, Math.min(50, parseInt(o.maxPos, 10) || 2));
    if (o.rr != null) CFG.rr = Math.max(0.5, Math.min(10, Number(o.rr) || 2));
    if (o.leverage != null) CFG.leverage = Math.max(1, Math.min(100, parseInt(o.leverage, 10) || 10));
    if (o.maxLev != null) CFG.maxLev = Math.max(1, Math.min(100, parseInt(o.maxLev, 10) || 20));
    if (o.intervalMs != null) CFG.intervalMs = Math.max(3000, Number(o.intervalMs) || 8000);
    if (o.cooldownMs != null) CFG.cooldownMs = Math.max(0, Number(o.cooldownMs) || 0);
    if (typeof o.onlyStrong === 'boolean') CFG.onlyStrong = o.onlyStrong;
    if (typeof o.smartSafe === 'boolean') CFG.smartSafe = o.smartSafe;
    if (o.style) CFG.style = o.style === 'long' ? 'long' : 'short';
    console.log('[AUTO] cfg loaded from user', { minConf: CFG.minConf, onlyStrong: CFG.onlyStrong, maxPos: CFG.maxPos, lev: CFG.leverage });
  } catch (e) {}
}
function saveCfg() {
  try {
    localStorage.setItem(AT_CFG_KEY, JSON.stringify({
      minConf: CFG.minConf, balPct: CFG.balPct, budget: CFG.budget,
      maxPos: CFG.maxPos, rr: CFG.rr, leverage: CFG.leverage,
      maxLev: CFG.maxLev, style: CFG.style, onlyStrong: CFG.onlyStrong,
      smartSafe: CFG.smartSafe, intervalMs: CFG.intervalMs
    }));
  } catch (e) {}
}

let running = false;
let timer = null;
let lastEntryAt = 0;
let lastSide = '';
let logLines = [];
let minimized = false;
let lastCapLog = 0;
let lastLossAt = 0;
let consecutiveLosses = 0;
let learn = loadLearn();

function loadLearn() {
  try {
    return JSON.parse(localStorage.getItem('at_learn_v1') || 'null') || {
      wins: 0, losses: 0, pnl: 0, trades: 0,
      sideBias: 0, confBoost: 0,
      sumWin: 0, sumLoss: 0, best: 0, worst: 0,
      dayKey: '', dayPnl: 0, history: []
    };
  } catch (e) {
    return { wins: 0, losses: 0, pnl: 0, trades: 0, sideBias: 0, confBoost: 0, history: [] };
  }
}
function saveLearn() {
  try { localStorage.setItem('at_learn_v1', JSON.stringify(learn)); } catch (e) {}
}

export function resetAutoLearn() {
  learn = {
    wins: 0, losses: 0, pnl: 0, trades: 0,
    sideBias: 0, confBoost: 0,
    sumWin: 0, sumLoss: 0, best: 0, worst: 0,
    dayKey: '', dayPnl: 0, history: []
  };
  consecutiveLosses = 0;
  lastLossAt = 0;
  saveLearn();
  refreshPanelUI();
  console.log('[AUTO] learn reset');
}
window.resetAutoLearn = resetAutoLearn;

function applyStyleProfile(style) {
  CFG.style = style === 'long' ? 'long' : 'short';
  if (CFG.style === 'long') {
    CFG.slAtrMult = 2.2;
    CFG.cooldownMs = 180000;
    CFG.intervalMs = 10000;
    CFG.scalpMode = false;
  } else {
    CFG.slAtrMult = 0.9;
    CFG.cooldownMs = 25000;
    CFG.intervalMs = 5000;
    CFG.scalpMode = true;
  }
}

function availBalance() {
  try {
    if (S.mode === 'live' && S.assets && S.assets.USDT) {
      const x = S.assets.USDT;
      return Math.max(
        Number(x.availableBalance) || 0,
        Number(x.futures) || 0,
        Number(x.free) || 0,
        Number(S.wallet) || 0
      );
    }
    const used = (S.positions || []).reduce((s, p) => {
      return s + Math.abs((p.qty || 0) * (p.entry || 0)) / (p.leverage || CFG.leverage || 10);
    }, 0);
    return Math.max(0, (Number(S.wallet) || 0) - used);
  } catch (e) {
    return Number(S.wallet) || 0;
  }
}

function tradeBudget() {
  const free = availBalance();
  if (CFG.budget > 0) return Math.min(CFG.budget, free);
  return free;
}

function usedMargin() {
  return (S.positions || []).reduce((s, p) => {
    return s + Math.abs((p.qty || 0) * (p.entry || 0)) / (p.leverage || CFG.leverage || 10);
  }, 0);
}

function canOpenByBudget() {
  const budget = tradeBudget() + usedMargin();
  const pct = Math.max(1, Math.min(100, Number(CFG.balPct) || 15));
  const slot = budget * (pct / 100);
  if (!(slot > 0)) return { ok: false, reason: 'no_budget' };
  const openN = (S.positions || []).length;
  const maxPos = Math.max(1, Math.min(50, Number(CFG.maxPos) || 2));
  if (openN >= maxPos) return { ok: false, reason: 'max_pos', openN, maxPos, slot };
  if (availBalance() < slot * 0.9) return { ok: false, reason: 'slot_busy', openN, maxPos, slot };
  return { ok: true, openN, maxPos, slot, budget };
}

function atrApprox() {
  const c = S.candles || [];
  if (c.length < 5) return (S.last || 80000) * 0.004;
  let sum = 0, n = 0;
  for (let i = Math.max(1, c.length - 15); i < c.length; i++) {
    const h = c[i].h ?? c[i].high, l = c[i].l ?? c[i].low;
    const pc = c[i - 1].c ?? c[i - 1].close;
    if (!(h > 0 && l > 0 && pc > 0)) continue;
    sum += Math.max(h - l, Math.abs(h - pc), Math.abs(l - pc));
    n++;
  }
  return n ? sum / n : (S.last || 0) * 0.004;
}

function liqPrice(entry, side, lev) {
  const mmr = 0.004;
  if (side === 'BUY') return entry * (1 - 1 / lev + mmr);
  return entry * (1 + 1 / lev - mmr);
}

function calcQty(price, lev, slotMargin) {
  if (!(price > 0) || !(lev > 0)) return 0;
  const margin = slotMargin > 0 ? slotMargin : tradeBudget() * (CFG.balPct / 100);
  let qty = (margin * lev) / price;
  if (qty >= 1) qty = +qty.toFixed(3);
  else if (qty >= 0.01) qty = +qty.toFixed(4);
  else qty = +qty.toFixed(6);
  return qty;
}

// 🆕 v4: محاسبه حجم و اهرم با مدیریت ریسک ATR
function calcRiskAdjustedQty(price, levCap, baseSlotMargin) {
  if (!(price > 0)) return { qty: 0, lev: levCap };

  const candles = S.candles || [];
  let atr = price * 0.005;
  if (candles.length >= 15) {
    let sum = 0;
    for (let i = candles.length - 14; i < candles.length; i++) {
      sum += Math.max(
        candles[i].high - candles[i].low,
        Math.abs(candles[i].high - candles[i - 1].close),
        Math.abs(candles[i].low - candles[i - 1].close)
      );
    }
    atr = sum / 14;
  }

  const volatilityRatio = atr / price;
  let riskMultiplier = 1.0;
  let dynamicLev = levCap;

  if (volatilityRatio > 0.02) {
    // نوسان خیلی بالا
    riskMultiplier = 0.35;
    dynamicLev = Math.max(1, Math.floor(levCap * 0.3));
  } else if (volatilityRatio > 0.015) {
    // نوسان بالا
    riskMultiplier = 0.5;
    dynamicLev = Math.max(1, Math.floor(levCap * 0.5));
  } else if (volatilityRatio > 0.01) {
    // نوسان متوسط
    riskMultiplier = 0.75;
    dynamicLev = Math.max(1, Math.floor(levCap * 0.8));
  } else if (volatilityRatio < 0.003) {
    // بازار آرام
    riskMultiplier = 1.15;
    // اهرم رو زیاد نمی‌کنیم، فقط حجم رو کمی بالا می‌بریم
  }

  const margin = baseSlotMargin * riskMultiplier;
  let qty = (margin * dynamicLev) / price;

  if (qty >= 1) qty = +qty.toFixed(3);
  else if (qty >= 0.01) qty = +qty.toFixed(4);
  else qty = +qty.toFixed(6);

  console.log(`[RISK] ATR=${(volatilityRatio*100).toFixed(2)}% · mult=${riskMultiplier} · lev=${dynamicLev}x · qty=${qty}`);
  return { qty, lev: dynamicLev };
}

function calcTPSL(entry, side, lev) {
  const atr = atrApprox();
  let slDist = Math.max(atr * CFG.slAtrMult, entry * 0.0015);
  const liq = liqPrice(entry, side, lev);
  const toLiq = Math.abs(entry - liq);
  if (slDist > toLiq * 0.65) slDist = Math.max(toLiq * 0.45, entry * 0.0008);
  const tpDist = slDist * CFG.rr;
  let tp, sl;
  if (side === 'BUY') {
    tp = entry + tpDist;
    sl = Math.max(entry - slDist, liq * 1.001);
  } else {
    tp = entry - tpDist;
    sl = Math.min(entry + slDist, liq * 0.999);
  }
  return { tp: +tp.toFixed(2), sl: +sl.toFixed(2), liq: +liq.toFixed(2) };
}

function totalUnrealizedPnL() {
  const px = S.last || S.mark || 0;
  let u = 0;
  (S.positions || []).forEach(p => {
    const entry = p.entry || p.price || 0;
    const qty = p.qty || 0;
    if (!entry || !qty || !px) return;
    u += (px - entry) * qty;
  });
  return u;
}

function _precisionFresh() {
  try {
    const p = window.Precision && window.Precision.lastFinal;
    if (!p) return null;
    if (p.ts && (Date.now() - p.ts) > 5 * 60 * 1000) return null;
    if (!p.state) return null;
    return p;
  } catch (e) { return null; }
}

function readSignal() {
  // ═══════════════════════════════════════════
  // اولویت مطلق: تنظیمات کاربر (minConf / onlyStrong)
  // Precision/Policy دیگر سیگنال STRONG کاربر را نمی‌کشند
  // ═══════════════════════════════════════════
  const lab = S.labSignal || {};
  const fin = _precisionFresh() || (window.Precision && window.Precision.lastFinal) || lab.precision || null;

  // ═══ Meta + Strict Gate (سخت) ═══
  // اگر Strict روشن باشد و Lab/Meta سیگنال را HOLD/NO_TRADE کرده، ورود ممنوع
  try {
    const strictOn = (typeof window.isStrictOn === 'function' && window.isStrictOn()) ||
                     (window.StrictQuality && window.StrictQuality.enabled);
    const labState = String(lab.state || lab.signal || '').toUpperCase();
    const finState = String((fin && fin.state) || '').toUpperCase();
    const meta = lab.metaEnsemble || (lab.meta && lab.meta.source === 'MetaEnsemble' ? lab.meta : null);
    const metaBlocked = meta && (meta.tradable === false || String(meta.side || '').toUpperCase() === 'NO_TRADE');
    const gateBlocked = fin && fin.meta && (fin.meta.blocked || fin.meta.strict && finState === 'NO_TRADE');
    const holdLike = labState === 'HOLD' || labState === 'NO_TRADE' || finState === 'NO_TRADE' || finState === 'HOLD';

    if (strictOn && (holdLike || metaBlocked || gateBlocked)) {
      return {
        ok: false,
        state: 'NO_TRADE',
        conf: Number(lab.confidence || (fin && fin.confidence) || 40) || 40,
        reason: 'strict_meta_gate · Lab/Meta مسدود کرده',
        side: '',
        userMin: Math.max(1, Math.min(99, Number(CFG.minConf) || 55)),
        needConf: Number(CFG.minConf) || 55,
        strong: false
      };
    }
    // حتی بدون Strict: اگر Meta صریحاً gate کرده، احترام بگذار
    if (metaBlocked && !strictOn) {
      return {
        ok: false,
        state: 'NO_TRADE',
        conf: Number((meta && meta.confidence) || lab.confidence || 40) || 40,
        reason: 'meta_gate · ' + ((meta && meta.gateReason) || 'oos_or_blocked'),
        side: '',
        userMin: Math.max(1, Math.min(99, Number(CFG.minConf) || 55)),
        needConf: Number(CFG.minConf) || 55,
        strong: false
      };
    }
  } catch (eGate) {}

  let conf = Number(lab.confidence || lab.conf || 0) || 0;
  if (fin && (fin.conf != null || fin.confidence != null)) {
    conf = Math.max(conf, Number(fin.conf || fin.confidence || 0) || 0);
  }
  if (conf > 0 && conf <= 1) conf *= 100;

  // کف اطمینان = فقط همان عدد فرم کاربر (بدون بالا بردن اجباری توسط learn/policy)
  const userMin = Math.max(1, Math.min(99, Number(CFG.minConf) || 55));
  // confBoost فقط می‌تواند شرط را آسان‌تر کند (منفی)، سخت‌تر نه
  const softBoost = Math.min(0, Number(learn.confBoost) || 0);
  const needConf = Math.max(1, userMin + softBoost);

  let side = '';
  let state = 'NO_TRADE';
  let reason = '';

  // ۱) اول Lab / بنر UI (STRONG واقعی)
  const labSig0 = String(lab.signal || lab.state || '').toUpperCase();
  if (labSig0 === 'STRONG_BUY' || labSig0 === 'BUY' || labSig0 === 'LONG') {
    side = 'BUY';
    state = labSig0.indexOf('STRONG') >= 0 ? 'STRONG_BUY' : 'BUY';
    reason = 'lab_signal';
  } else if (labSig0 === 'STRONG_SELL' || labSig0 === 'SELL' || labSig0 === 'SHORT') {
    side = 'SELL';
    state = labSig0.indexOf('STRONG') >= 0 ? 'STRONG_SELL' : 'SELL';
    reason = 'lab_signal';
  }

  // ۲) Precision STRONG — تقویت
  if (fin && (fin.state === 'STRONG_BUY' || fin.state === 'STRONG_SELL')) {
    side = fin.state === 'STRONG_BUY' ? 'BUY' : 'SELL';
    state = fin.state;
    reason = 'precision_strong';
    conf = Math.max(conf, Number(fin.conf || fin.confidence || 0) || 0);
    if (conf <= 1) conf *= 100;
  }

  // ۳) اگر هنوز جهت نداریم از dir/ensemble
  // اگر Lab صریحاً HOLD/NO_TRADE گفته، از dir برای ورود استفاده نکن
  const labExplicitHold = ['HOLD', 'NO_TRADE', 'WAIT'].includes(String(lab.signal || lab.state || '').toUpperCase());
  if (!side && !labExplicitHold) {
    const dirStr = String(lab.direction || lab.softDirection || '').toLowerCase();
    let ensDir = Number(lab.ensDir || lab.dir || 0) || 0;
    if (dirStr === 'bullish' && Math.abs(ensDir) >= 0.12) side = 'BUY';
    else if (dirStr === 'bearish' && Math.abs(ensDir) >= 0.12) side = 'SELL';
    else if (ensDir > 0.12) side = 'BUY';
    else if (ensDir < -0.12) side = 'SELL';
    if (side) {
      state = side;
      reason = 'lab_dir';
      if (conf < 40) conf = 50 + Math.min(25, Math.abs(ensDir) * 80);
    }
  }

  // ۴) Precision NO_TRADE دیگر STRONG/Lab را بلاک نمی‌کند
  //    فقط وقتی خود Lab هم جهت ندارد، به‌عنوان توضیح نگه می‌داریم
  if (!side && fin && fin.state === 'NO_TRADE') {
    return {
      ok: false,
      state: 'NO_TRADE',
      conf: conf || Number(fin.confidence || 45),
      reason: 'precision_no_trade · ' + (fin.reason || ''),
      side: '',
      userMin,
      needConf
    };
  }

  // ۵) فقط وقتی کاربر تیک «فقط STRONG» زده
  if (CFG.onlyStrong && side && !String(state).startsWith('STRONG')) {
    return {
      ok: false,
      state,
      conf,
      reason: 'only_strong_user · تیک فقط STRONG فعال است',
      side,
      userMin,
      needConf
    };
  }
  // Policy research دیگر onlyStrong را به زور اعمال نمی‌کند مگر تیک کاربر

  if (!side) {
    return {
      ok: false,
      state: (fin && fin.state) || 'NO_TRADE',
      conf,
      reason: (fin && fin.reason) || 'no_direction',
      side: '',
      userMin,
      needConf
    };
  }

  if (conf < needConf) {
    return {
      ok: false,
      state,
      conf,
      reason: 'low_conf (' + Math.round(conf) + '/' + Math.round(needConf) + ') · minConf شما=' + userMin,
      side,
      userMin,
      needConf: Math.round(needConf)
    };
  }

  // Quality فقط اگر Q روشن باشد و کاربر soft نباشد
  try {
    if (window.qualityGate && window.QualityMode && window.QualityMode.enabled) {
      const q = window.qualityGate({
        confidence: conf,
        state: state,
        signal: state,
        regime: lab.regime,
        engines: lab.engines
      });
      if (!q.ok) {
        return {
          ok: false,
          state,
          conf,
          reason: 'quality:' + (q.reasons || []).join('+'),
          side,
          userMin
        };
      }
    }
  } catch (eQ) {}

  return {
    ok: true,
    state,
    conf,
    side,
    reason: reason || 'ok',
    strong: String(state).startsWith('STRONG'),
    userMin,
    needConf: Math.round(needConf)
  };
}


function log(msg, force) {
  const line = new Date().toLocaleTimeString('fa-IR') + ' · ' + msg;
  if (String(msg).includes('سقف') || String(msg).includes('slot')) {
    const now = Date.now();
    if (!force && now - lastCapLog < 15000) return;
    lastCapLog = now;
  }
  logLines.unshift(line);
  if (logLines.length > 40) logLines.pop();
  const el = document.getElementById('atLog');
  if (el) el.innerHTML = logLines.map(l => '<div>' + l + '</div>').join('');
  console.log('[AUTO]', msg);
}

export function onAutoTradeClosed(pnl, side) {
  learn.trades++;
  const p = Number(pnl) || 0;
  learn.pnl = (learn.pnl || 0) + p;
  const dk = new Date().toISOString().slice(0, 10);
  if (learn.dayKey !== dk) { learn.dayKey = dk; learn.dayPnl = 0; }
  learn.dayPnl = (learn.dayPnl || 0) + p;

  if (p > 0) {
    learn.wins++;
    learn.sumWin = (learn.sumWin || 0) + p;
    learn.best = Math.max(learn.best || 0, p);
    consecutiveLosses = 0;
    if (side === 'BUY') learn.sideBias = Math.min(2, (learn.sideBias || 0) + 0.12);
    if (side === 'SELL') learn.sideBias = Math.max(-2, (learn.sideBias || 0) - 0.12);
    learn.confBoost = Math.max(-3, (learn.confBoost || 0) - 0.3);
  } else {
    learn.losses++;
    learn.sumLoss = (learn.sumLoss || 0) + p;
    learn.worst = Math.min(learn.worst || 0, p);
    consecutiveLosses++;
    lastLossAt = Date.now();
    if (side === 'BUY') learn.sideBias = Math.max(-2, (learn.sideBias || 0) - 0.22);
    if (side === 'SELL') learn.sideBias = Math.min(2, (learn.sideBias || 0) + 0.22);
    learn.confBoost = Math.min(15, (learn.confBoost || 0) + 2);
  }
  learn.history.unshift({ t: Date.now(), pnl: p, side, conf: null });
  if (learn.history.length > 80) learn.history.pop();
  saveLearn();
  try {
    if (typeof window.recordTradeResult === 'function') {
      window.recordTradeResult({ pnl: p, side, source: 'auto', ts: Date.now() });
    }
  } catch (e) {}
  log('آموزش · PnL=' + (pnl >= 0 ? '+' : '') + fmt(pnl, 2) +
    ' · W/L=' + learn.wins + '/' + learn.losses +
    ' · bias=' + (learn.sideBias || 0).toFixed(2), true);
  refreshPanelUI();
}
window.onAutoTradeClosed = onAutoTradeClosed;

function refreshPanelUI() {
  const modeEl = document.getElementById('atMode');
  if (modeEl) {
    const live = S.mode === 'live';
    modeEl.textContent = live ? 'لایو' : 'دمو';
    modeEl.className = 'at-mode ' + (live ? 'live' : 'demo');
    modeEl.style.background = live ? '#0d5c2e' : '#5c4a1a';
    modeEl.style.color = live ? '#7dffa6' : '#ffd666';
  }
  const balEl = document.getElementById('atBal');
  if (balEl) balEl.textContent = fmt(availBalance(), 2) + ' USDT';
  const st = document.getElementById('atStatus');
  if (st) {
    st.textContent = running ? 'در حال اجرا ●' : 'متوقف';
    st.style.color = running ? '#7dffa6' : '#9ab';
  }
  const sigEl = document.getElementById('atSigNow');
  if (sigEl) {
    const s = readSignal();
    sigEl.textContent = (s.state || '—') + ' · ' + Math.round(s.conf || 0) + '%' + (s.ok ? ' ✓' : ' (صبر)');
  }
  const pnlEl = document.getElementById('atPnL');
  if (pnlEl) {
    const u = totalUnrealizedPnL();
    const realized = learn.pnl || 0;
    const tot = u + realized;
    pnlEl.textContent = (tot >= 0 ? '+' : '') + fmt(tot, 2) + ' (U:' + fmt(u, 2) + ' R:' + fmt(realized, 2) + ')';
    pnlEl.style.color = tot >= 0 ? '#7dffa6' : '#ff8a80';
  }
  const learnEl = document.getElementById('atLearn');
  if (learnEl) {
    const wr = learn.trades ? Math.round(100 * learn.wins / learn.trades) : 0;
    const avgW = learn.wins ? (learn.sumWin || 0) / learn.wins : 0;
    const avgL = learn.losses ? (learn.sumLoss || 0) / learn.losses : 0;
    learnEl.textContent = (learn.wins || 0) + 'W/' + (learn.losses || 0) + 'L WR' + wr +
      '% · روز:' + fmt(learn.dayPnl || 0, 1);
    learnEl.title = 'میانگین برد ' + fmt(avgW, 2) + ' · میانگین باخت ' + fmt(avgL, 2);
  }
  const styleLab = document.getElementById('atStyleLabel');
  if (styleLab) {
    const longOn = document.getElementById('atStyleLong')?.checked;
    styleLab.textContent = longOn ? 'بلندمدت (Swing)' : 'کوتاه‌مدت (Scalp)';
  }
  const btn = document.getElementById('atRunBtn');
  if (btn) {
    btn.textContent = running ? '⏹ توقف' : '▶ اجرا';
    btn.style.background = running ? '#b71c1c' : '#1b5e20';
  }
  updateHeaderBtn();
}

function readForm() {
  const pct = parseFloat(document.getElementById('atBalPct')?.value);
  if (!isNaN(pct) && pct > 0 && pct <= 100) CFG.balPct = pct;
  const conf = parseFloat(document.getElementById('atMinConf')?.value);
  if (!isNaN(conf) && conf >= 1 && conf <= 99) CFG.minConf = conf;
  const maxp = parseInt(document.getElementById('atMaxPos')?.value, 10);
  if (!isNaN(maxp) && maxp >= 1 && maxp <= 50) CFG.maxPos = maxp;
  const rr = parseFloat(document.getElementById('atRR')?.value);
  if (!isNaN(rr) && rr >= 0.5 && rr <= 10) CFG.rr = rr;
  const only = document.getElementById('atOnlyStrong');
  if (only) CFG.onlyStrong = !!only.checked;
  const levEl = document.getElementById('atLeverage');
  if (levEl) {
    let lv = parseInt(levEl.value, 10);
    if (isNaN(lv) || lv < 1) lv = 1;
    if (lv > 100) lv = 100;
    CFG.leverage = lv;
    if (lv > (CFG.maxLev || 10)) CFG.allowHighLev = true;
  }
  const bud = parseFloat(document.getElementById('atBudget')?.value);
  CFG.budget = (!isNaN(bud) && bud > 0) ? bud : 0;
  const styleEl = document.querySelector('input[name="atStyle"]:checked');
  if (styleEl) applyStyleProfile(styleEl.value);
  saveCfg();
}

async function doFill(order) {
  if (typeof window.fillFut === 'function') { window.fillFut(order); return; }
  const mod = await import('../trading/positions.js');
  mod.fillFut(order);
}
async function doAttachTPSL(sym, tp, sl, side, qty) {
  if (typeof window.attachTPSL === 'function') {
    window.attachTPSL(sym, tp, sl, side, qty);
    return;
  }
  try {
    const mod = await import('../trading/tpsl.js');
    mod.attachTPSL(sym, tp, sl, side, qty);
  } catch (e) {}
}

async function tryScaleIn() {
  if (!CFG.scaleIn) return false;
  const price = S.last || S.mark;
  if (!(price > 0)) return false;
  const positions = S.positions || [];
  if (!positions.length) return false;

  let best = null;
  let bestRoe = 0;
  positions.forEach(p => {
    const entry = p.entry || p.price || 0;
    const qty = Math.abs(p.qty || 0);
    const lev = p.leverage || CFG.leverage || 5;
    if (!(entry > 0) || !(qty > 0)) return;
    const side = p.side || ((p.qty || 0) > 0 ? 'BUY' : 'SELL');
    const pnl = side === 'BUY' ? (price - entry) * qty : (entry - price) * qty;
    const margin = (qty * entry) / lev;
    const roe = margin > 0 ? (pnl / margin) * 100 : 0;
    if (roe > bestRoe) {
      bestRoe = roe;
      best = { p, side, entry, qty, lev, pnl, roe };
    }
  });

  if (!best || best.roe < (CFG.scaleInMinRoe || 1.2)) return false;

  const same = positions.filter(p => {
    const s = p.side || ((p.qty || 0) > 0 ? 'BUY' : 'SELL');
    return s === best.side;
  }).length;
  if (same > (CFG.scaleInMaxAdds || 2)) return false;

  const sig = readSignal();
  if (!sig.ok || sig.side !== best.side) return false;
  if (sig.conf < CFG.minConf) return false;

  const gate = canOpenByBudget();
  if (!gate.ok) return false;

  const levCap = Math.min(Math.max(1, CFG.leverage || 5), CFG.allowHighLev ? 100 : (CFG.maxLev || 10));
  const slot = (gate.slot || 0) * (CFG.scaleInPct || 0.5);
  const qty = calcQty(price, levCap, slot);
  if (!(qty > 0)) return false;

  const { tp, sl, liq } = calcTPSL(price, best.side, levCap);

  log('📈 Scale-in · ROE ' + best.roe.toFixed(1) + '% · ' + best.side +
    ' conf=' + Math.round(sig.conf) + ' qty=' + qty + ' · سودساز', true);

  try {
    if (S.mode === 'live') {
      log('Scale-in لایو فعلاً دستی');
      return false;
    }
    await doFill({
      id: 'AT-SI' + Date.now(),
      symbol: S.symbol,
      side: best.side,
      type: 'MARKET',
      price,
      qty,
      leverage: levCap,
      tp, sl,
      status: 'FILLED',
      time: Date.now(),
      auto: true,
      scaleIn: true
    });
    await doAttachTPSL(S.symbol, tp, sl, best.side, qty);
    if (typeof window.renderAll === 'function') window.renderAll();
    toast('افزودن روی معامله سودده · ROE ' + best.roe.toFixed(1) + '%', 'ok');
    lastEntryAt = Date.now();
    lastSide = best.side;
    return true;
  } catch (e) {
    log('Scale-in خطا: ' + (e.message || e));
    return false;
  }
}

async function tryEnter() {
  if (!running) return;
  readForm();
  refreshPanelUI();

  if (lastLossAt && Date.now() - lastLossAt < (CFG.pauseAfterLossMs || 120000)) {
    if (Math.random() < 0.08) log('⏸ توقف آموزشی بعد از ضرر · ' + Math.ceil((CFG.pauseAfterLossMs - (Date.now() - lastLossAt)) / 1000) + 's');
    return;
  }
  if (consecutiveLosses >= 3) {
    if (Math.random() < 0.05) log('⚠ سه ضرر پیاپی — سخت‌گیری یادگیری');
  }
  const dk = new Date().toISOString().slice(0, 10);
  if (learn.dayKey !== dk) { learn.dayKey = dk; learn.dayPnl = 0; saveLearn(); }
  const bud = tradeBudget() || 1;
  if ((learn.dayPnl || 0) < -Math.abs(bud) * ((CFG.maxDailyLossPct || 8) / 100)) {
    log('🛑 ضرر روزانه بیش از ' + (CFG.maxDailyLossPct || 8) + '% — AUTO متوقف', true);
    stopAutoTrade();
    toast('AUTO به‌خاطر ضرر روزانه متوقف شد', 'er');
    return;
  }

  if (CFG.leverage > (CFG.maxLev || 20) && !CFG.allowHighLev) {
    CFG.leverage = CFG.maxLev || 20;
  }

  try {
    if (await tryScaleIn()) return;
  } catch (eSi) {}

  const gate = canOpenByBudget();
  if (!gate.ok) {
    if (gate.reason === 'max_pos' || gate.reason === 'slot_busy') {
      log('سقف سهم · باز=' + gate.openN + '/' + gate.maxPos + ' · هر معامله≈' + fmt(gate.slot || 0, 1) + ' USDT');
    }
    return;
  }

  const sig = readSignal();
  if (!sig.ok) {
    if (Math.random() < 0.15) {
      const extra = sig.effectiveNeed != null ? ' (need=' + sig.effectiveNeed + ')' : '';
      const hint = sig.hint ? ' · ' + sig.hint : '';
      log('منتظر · ' + sig.state + ' conf=' + Math.round(sig.conf) + '% · ' + (sig.reason || '') + extra + hint);
    }
    return;
  }

  try {
    if (typeof window.isCurrentTfAcceptable === 'function') {
      const g = window.isCurrentTfAcceptable();
      if (g && g.ok === false && g.bestTf) {
        if (Math.random() < 0.15) log('TF فعلی ضعیف · پیشنهاد ' + g.bestTf + ' (' + Math.round((g.bestAcc || 0) * 100) + '%)');
        if (typeof window.switchToBestTf === 'function') window.switchToBestTf(false);
        return;
      }
    }
  } catch (e) {}

  if (CFG.smartSafe) {
    const lab = S.labSignal || {};
    const regime = String(lab.regime || (lab.precision && lab.precision.regime) || '').toLowerCase();
    if (regime === 'range' && sig.conf < 62 && !sig.strong) {
      if (Math.random() < 0.1) log('smartSafe: range + conf پایین — رد');
      return;
    }
    if (regime === 'dead_market' || regime === 'dead') {
      if (Math.random() < 0.1) log('smartSafe: بازار مرده — رد');
      return;
    }
    const dir = String(lab.direction || '').toLowerCase();
    if (dir === 'bullish' && sig.side === 'SELL' && sig.conf < 70) return;
    if (dir === 'bearish' && sig.side === 'BUY' && sig.conf < 70) return;
  }

  const sameSide = (S.positions || []).filter(p => {
    const ps = (p.side || ((p.qty || 0) > 0 ? 'BUY' : 'SELL'));
    return ps === sig.side || (sig.side === 'BUY' && (p.qty || 0) > 0) || (sig.side === 'SELL' && (p.qty || 0) < 0);
  }).length;
  if (sameSide >= (CFG.maxSameSide || 1)) {
    if (Math.random() < 0.1) log('هم‌جهت باز است (' + sameSide + ') — ورود جدید ممنوع');
    return;
  }

  const uPnL = totalUnrealizedPnL();
  if (uPnL < -Math.max(50, tradeBudget() * 0.08)) {
    if (Math.random() < 0.1) log('شناور منفی سنگین (' + fmt(uPnL, 1) + ') — صبر');
    return;
  }

  if (CFG.leverage >= 15 && sig.conf < (CFG.minConfHighLev || 55)) {
    if (Math.random() < 0.1) log('اهرم ×' + CFG.leverage + ' نیاز conf≥' + (CFG.minConfHighLev || 55));
    return;
  }

  const now = Date.now();
  if (now - lastEntryAt < CFG.cooldownMs && lastSide === sig.side) return;

  const price = S.last || S.mark;
  if (!(price > 0)) { log('قیمت زنده نیست'); return; }

  let levCap = Math.min(Math.max(1, CFG.leverage || 5), CFG.allowHighLev ? 100 : (CFG.maxLev || 20));
  let slotUse = gate.slot;
  if (levCap >= 20) slotUse = slotUse * 0.5;
  if (levCap >= 50) slotUse = slotUse * 0.5;

  // 🆕 v4: استفاده از مدیریت ریسک داینامیک
  const risk = calcRiskAdjustedQty(price, levCap, slotUse);
  const qty = risk.qty;
  levCap = risk.lev;

  if (!(qty > 0)) { log('حجم صفر'); return; }

  const { tp, sl, liq } = calcTPSL(price, sig.side, levCap);

  log((sig.side === 'BUY' ? '🟢 LONG' : '🔴 SHORT') +
    ' conf=' + Math.round(sig.conf) +
    ' qty=' + qty +
    ' @' + fmt(price) +
    ' TP=' + tp + ' SL=' + sl +
    ' · ×' + levCap +
    ' · slot=' + fmt(gate.slot, 1) +
    ' · ' + (S.mode === 'live' ? 'LIVE' : 'DEMO'));

  try {
    if (S.mode === 'live') {
      try {
        const { placeOrder: tdPlace } = await import('../api/tabdeal-order.js');
        const res = await tdPlace({ symbol: S.symbol, side: sig.side, type: 'MARKET', qty, reduceOnly: false });
        const fillPx = parseFloat(res?.avgPrice || res?.price || price) || price;
        const fillQty = parseFloat(res?.executedQty || qty) || qty;
        await doFill({
          id: res?.orderId || ('AT' + Date.now()),
          symbol: S.symbol, side: sig.side, type: 'MARKET',
          price: fillPx, qty: fillQty, leverage: levCap, tp, sl,
          status: 'FILLED', time: Date.now(), auto: true
        });
        await doAttachTPSL(S.symbol, tp, sl, sig.side, fillQty);
        log('Live OK');
      } catch (eLive) {
        log('Live خطا: ' + (eLive.message || eLive));
        toast('AUTO Live: ' + (eLive.message || eLive), 'er');
        return;
      }
    } else {
      await doFill({
        id: 'AT' + Date.now(),
        symbol: S.symbol, side: sig.side, type: 'MARKET',
        price, qty, leverage: levCap, tp, sl,
        status: 'FILLED', time: Date.now(), auto: true
      });
      await doAttachTPSL(S.symbol, tp, sl, sig.side, qty);
      log('Demo باز شد');
    }
    lastEntryAt = now;
    lastSide = sig.side;
    if (typeof window.renderAll === 'function') window.renderAll();
    toast('AUTO ' + sig.side + ' · ' + Math.round(sig.conf) + '%', 'ok');
  } catch (e) {
    log('خطا: ' + (e.message || e));
  }
}

export function startAutoTrade() {
  readForm();
  if (running) return;
  running = true;
  log('▶ شروع · ' + (S.mode === 'live' ? 'لایو' : 'دمو') +
    ' · budget=' + (CFG.budget || 'آزاد') +
    ' · %' + CFG.balPct +
    ' · ×' + CFG.leverage +
    ' · ' + (CFG.style === 'long' ? 'بلندمدت' : 'کوتاه‌مدت'), true);
  toast('ترید اتومات شروع شد', 'ok');
  refreshPanelUI();
  tryEnter();
  timer = setInterval(tryEnter, CFG.intervalMs);
}

export function stopAutoTrade() {
  running = false;
  if (timer) { clearInterval(timer); timer = null; }
  log('⏹ توقف', true);
  toast('ترید اتومات متوقف شد', 'ok');
  refreshPanelUI();
}

export function toggleAutoTrade() {
  if (running) stopAutoTrade();
  else startAutoTrade();
}

export function resetAutoStats() {
  learn = {
    wins: 0, losses: 0, pnl: 0, trades: 0,
    sideBias: 0, confBoost: 0,
    sumWin: 0, sumLoss: 0, best: 0, worst: 0,
    dayKey: '', dayPnl: 0, history: []
  };
  consecutiveLosses = 0;
  lastLossAt = 0;
  try { localStorage.removeItem('at_learn_v1'); } catch (e) {}
  saveLearn();
  refreshPanelUI();
  log('آمار سود/زیان و آموزش صفر شد', true);
  toast('آمار AUTO صفر شد', 'ok');
}

export function resetAutoWallet() {
  if (!confirm('موجودی دمو ۱۰٬۰۰۰ شود، پوزیشن‌ها بسته و آمار AUTO صفر شود؟')) return;
  try { if (typeof window.stopAutoTrade === 'function') window.stopAutoTrade(); } catch (e) {}
  try {
    if (S.mode === 'live') {
      toast('در لایو موجودی از صرافی است — فقط آمار صفر شد', 'er');
      resetAutoStats();
      return;
    }
  } catch (e) {}
  S.wallet = 10000;
  S.positions = [];
  S.orders = [];
  S.history = [];
  S.tpsl = [];
  S.selectedPos = null;
  try {
    localStorage.removeItem('td_demo_state_v1');
    localStorage.removeItem('at_learn_v1');
  } catch (e) {}
  try {
    if (typeof window.saveDemoWallet === 'function') window.saveDemoWallet(10000);
  } catch (e) {
    try {
      import('../core/utils.js').then(m => m.saveDemoWallet && m.saveDemoWallet(10000));
    } catch (e2) {}
  }
  resetAutoStats();
  try { if (typeof window.renderAll === 'function') window.renderAll(); } catch (e) {}
  refreshPanelUI();
  log('موجودی دمو ۱۰٬۰۰۰ · پوزیشن‌ها پاک · آمار صفر', true);
  toast('ریست AUTO کامل · موجودی 10,000', 'ok');
}

export function minimizeAutoTradePanel() {
  const panel = document.getElementById('autoTradePanel');
  if (panel) {
    panel.style.display = 'none';
    panel.style.visibility = 'hidden';
  }
  minimized = true;
  updateHeaderBtn();
  toast('AUTO کوچک شد — برای بازگشت دوباره AUTO را بزن', 'ok');
}

export function openAutoTradePanel() {
  console.log('[AUTO] open panel · v4.1-user');
  let panel = document.getElementById('autoTradePanel');
  if (panel && !panel.dataset.v1071) {
    panel.remove();
    panel = null;
  }
  if (panel && minimized) {
    Object.assign(panel.style, {
      display: 'flex', visibility: 'visible', opacity: '1', zIndex: '2147483646'
    });
    minimized = false;
    updateHeaderBtn();
    refreshPanelUI();
    return;
  }
  if (!panel) {
    let savedCfg = {};
    try { savedCfg = JSON.parse(localStorage.getItem(AT_CFG_KEY) || '{}'); } catch(e) {}
    const savedLev = savedCfg.leverage || 10;

    const levOpts = [1, 2, 3, 5, 10, 15, 20, 25, 50, 75, 100]
      .map(n => {
        const danger = n > 20 ? ' ⚠' : '';
        return '<option value="' + n + '"' + (n === savedLev ? ' selected' : '') + '>' +
          '×' + n + danger + (n > 20 ? ' پرریسک' : '') + '</option>';
      }).join('');

    panel = document.createElement('div');
    panel.id = 'autoTradePanel';
    panel.className = 'at-panel';
    panel.innerHTML = `
      <div style="display:flex;align-items:center;gap:8px;padding:12px 14px;border-bottom:1px solid #243044;background:#121a28;position:sticky;top:0;z-index:2">
        <b style="font-size:15px">🤖 ترید اتومات</b>
        <span id="atMode" style="font-size:12px;font-weight:800;padding:3px 10px;border-radius:999px;background:#5c4a1a;color:#ffd666">دمو</span>
        <button type="button" id="atMinBtn" title="کوچک کردن" style="margin-right:auto;background:#3a4555;color:#fff;border:0;border-radius:6px;padding:4px 12px;cursor:pointer;font-weight:800">−</button>
        <button type="button" id="atCloseBtn" style="background:#333;color:#fff;border:0;border-radius:6px;padding:4px 10px;cursor:pointer">✕</button>
      </div>
      <div style="padding:12px 14px 16px;display:flex;flex-direction:column;gap:9px">
        <div style="display:flex;justify-content:space-between;font-size:13px"><span>موجودی آزاد</span><b id="atBal">—</b></div>
        <div style="display:flex;justify-content:space-between;font-size:13px"><span>سود/زیان کل</span><b id="atPnL">—</b></div>
        <div style="display:flex;justify-content:space-between;font-size:13px"><span>آموزش</span><b id="atLearn">—</b></div>
        <div style="display:flex;justify-content:space-between;font-size:13px"><span>وضعیت</span><b id="atStatus">متوقف</b></div>
        <div style="display:flex;justify-content:space-between;font-size:13px"><span>سیگنال الان</span><b id="atSigNow">—</b></div>
        <label style="display:flex;flex-direction:column;gap:4px;font-size:12px;color:#9ab">بودجه AUTO (USDT) — خالی = کل آزاد
          <input type="number" id="atBudget" min="0" step="10" value="${savedCfg.budget != null ? savedCfg.budget : ''}" placeholder="مثلاً 500" style="background:#0a1018;border:1px solid #2a3a50;color:#e8eef7;border-radius:8px;padding:8px 10px;font-size:14px">
        </label>
        <label style="display:flex;flex-direction:column;gap:4px;font-size:12px;color:#9ab">درصد هر معامله از بودجه
          <input type="number" id="atBalPct" min="5" max="100" step="5" value="${savedCfg.balPct != null ? savedCfg.balPct : 15}" style="background:#0a1018;border:1px solid #2a3a50;color:#e8eef7;border-radius:8px;padding:8px 10px;font-size:14px">
        </label>
        <label style="display:flex;flex-direction:column;gap:4px;font-size:12px;color:#9ab">حداقل اطمینان %
          <input type="number" id="atMinConf" min="1" max="99" step="1" value="${savedCfg.minConf != null ? savedCfg.minConf : 55}" style="background:#0a1018;border:1px solid #2a3a50;color:#e8eef7;border-radius:8px;padding:8px 10px;font-size:14px">
        </label>
        <label style="display:flex;flex-direction:column;gap:4px;font-size:12px;color:#9ab">سقف پوزیشن (آزاد)
          <input type="number" id="atMaxPos" min="1" max="50" step="1" value="${savedCfg.maxPos != null ? savedCfg.maxPos : 2}" style="background:#0a1018;border:1px solid #2a3a50;color:#e8eef7;border-radius:8px;padding:8px 10px;font-size:14px">
        </label>
        <label style="display:flex;flex-direction:column;gap:4px;font-size:12px;color:#9ab">R:R
          <input type="number" id="atRR" min="0.5" max="10" step="0.1" value="${savedCfg.rr != null ? savedCfg.rr : 2}" style="background:#0a1018;border:1px solid #2a3a50;color:#e8eef7;border-radius:8px;padding:8px 10px;font-size:14px">
        </label>
        <label style="display:flex;flex-direction:column;gap:4px;font-size:12px;color:#9ab">اهرم ×1…×100
          <select id="atLeverage" style="background:#0a1018;border:1px solid #2a3a50;color:#e8eef7;border-radius:8px;padding:8px 10px;font-size:14px">${levOpts}</select>
        </label>
        <div style="font-size:12px;color:#9ab">
          <div style="margin-bottom:6px">مدت · <b id="atStyleLabel" style="color:#cde">کوتاه‌مدت</b></div>
          <div style="display:flex;gap:8px">
            <label style="flex:1;text-align:center;padding:10px;border:1px solid #2a3a50;border-radius:8px;cursor:pointer;background:#0a1018">
              <input type="radio" name="atStyle" id="atStyleShort" value="short" ${savedCfg.style !== 'long' ? 'checked' : ''}> کوتاه‌مدت
            </label>
            <label style="flex:1;text-align:center;padding:10px;border:1px solid #2a3a50;border-radius:8px;cursor:pointer;background:#0a1018">
              <input type="radio" name="atStyle" id="atStyleLong" value="long" ${savedCfg.style === 'long' ? 'checked' : ''}> بلندمدت
            </label>
          </div>
        </div>
        <label style="font-size:12px;display:flex;gap:8px;align-items:center"><input type="checkbox" id="atOnlyStrong" ${savedCfg.onlyStrong ? 'checked' : ''}> فقط STRONG</label>
        <p style="font-size:11px;color:#7dffa6;line-height:1.5;margin:0">✅ v4: حجم و اهرم بر اساس نوسان بازار (ATR) تنظیم می‌شود.</p>
        <p style="font-size:11px;color:#ffab91;line-height:1.5;margin:0">⚠ اهرم بالای ۲۰× خطر لیکویید دارد.</p>
        <div style="display:flex;gap:8px">
          <button type="button" id="atResetStats" style="flex:1;background:#3a4555;color:#fff;font-weight:700;padding:10px;border-radius:8px;border:none;cursor:pointer;font-size:12px">ریست آمار PnL</button>
          <button type="button" id="atResetWallet" style="flex:1;background:#5c3a1a;color:#ffd666;font-weight:700;padding:10px;border-radius:8px;border:none;cursor:pointer;font-size:12px">ریست موجودی ۱۰K</button>
        </div>
        <button type="button" id="atRunBtn" style="flex:1;background:#1b5e20;color:#fff;font-weight:800;padding:12px;border-radius:8px;border:none;cursor:pointer;font-size:15px">▶ اجرا</button>
        <div id="atLog" style="max-height:140px;overflow:auto;background:#080c12;border-radius:8px;padding:8px;font-size:11px;color:#9ab;font-family:ui-monospace,monospace"></div>
      </div>`;
    document.body.appendChild(panel);
    panel.dataset.v1071 = '1';
    panel._formReady = true;

    panel.querySelector('#atCloseBtn').onclick = () => closeAutoTradePanel();
    panel.querySelector('#atMinBtn').onclick = () => minimizeAutoTradePanel();
    panel.querySelector('#atRunBtn').onclick = () => toggleAutoTrade();
    const rs = panel.querySelector('#atResetStats');
    if (rs) rs.onclick = () => resetAutoStats();
    const rw = panel.querySelector('#atResetWallet');
    if (rw) rw.onclick = () => resetAutoWallet();
    panel.querySelectorAll('input[name="atStyle"]').forEach(r => {
      r.onchange = () => { applyStyleProfile(r.value); refreshPanelUI(); log('سبک: ' + (r.value === 'long' ? 'بلندمدت' : 'کوتاه‌مدت'), true); saveCfg(); };
    });
    const levSel = panel.querySelector('#atLeverage');
    if (levSel) levSel.onchange = () => {
      let lv = parseInt(levSel.value, 10) || 5;
      CFG.leverage = lv;
      if (lv > 20) {
        CFG.allowHighLev = true;
        toast('⚠ اهرم ×' + lv + ' خطر لیکویید', 'er');
        log('⚠ اهرم پرریسک ×' + lv, true);
      } else {
        CFG.allowHighLev = false;
        log('اهرم ×' + lv, true);
      }
      saveCfg();
    };
    
    function bindField(id, apply) {
      const el = panel.querySelector('#' + id);
      if (!el) return;
      el.disabled = false;
      el.readOnly = false;
      el.removeAttribute('disabled');
      el.removeAttribute('readonly');
      el.style.pointerEvents = 'auto';
      el.style.opacity = '1';
      
      const save = () => {
        apply(el);
        saveCfg();
      };
      
      el.addEventListener('input', save);
      el.addEventListener('change', save);
    }
    
    bindField('atBudget', el => {
      const v = parseFloat(el.value);
      CFG.budget = (!isNaN(v) && v > 0) ? v : 0;
    });
    bindField('atBalPct', el => {
      const v = parseFloat(el.value);
      if (!isNaN(v) && v > 0 && v <= 100) CFG.balPct = v;
    });
    bindField('atMinConf', el => {
      const v = parseFloat(el.value);
      if (!isNaN(v) && v >= 1 && v <= 99) CFG.minConf = v;
    });
    bindField('atMaxPos', el => {
      const v = parseInt(el.value, 10);
      if (!isNaN(v) && v >= 1 && v <= 50) CFG.maxPos = v;
    });
    bindField('atRR', el => {
      const v = parseFloat(el.value);
      if (!isNaN(v) && v >= 0.5 && v <= 10) CFG.rr = v;
    });
  }

  Object.assign(panel.style, {
    display: 'flex', flexDirection: 'column', position: 'fixed',
    top: '60px', left: '50%', transform: 'translateX(-50%)',
    width: 'min(440px, 96vw)', maxHeight: '82vh', overflow: 'auto',
    background: '#0e1520', border: '1px solid #3a5a80', borderRadius: '12px',
    boxShadow: '0 16px 48px rgba(0,0,0,.7)', zIndex: '2147483646',
    color: '#e8eef7', visibility: 'visible', opacity: '1', pointerEvents: 'auto'
  });
  minimized = false;
  refreshPanelUI();
}

export function closeAutoTradePanel() {
  const panel = document.getElementById('autoTradePanel');
  if (panel) {
    panel.style.display = 'none';
    panel.style.visibility = 'hidden';
  }
  minimized = false;
  updateHeaderBtn();
}

function updateHeaderBtn() {
  const b = document.getElementById('btnAutoTrade');
  if (!b) return;
  b.classList.toggle('on', running);
  if (minimized && running) {
    b.style.animation = 'atBlink 1s infinite';
    b.style.background = '#b71c1c';
    b.style.color = '#fff';
  } else if (running) {
    b.style.animation = '';
    b.style.background = '#1b5e20';
    b.style.color = '#fff';
  } else if (minimized) {
    b.style.animation = 'atBlink 1s infinite';
    b.style.background = '#b71c1c';
    b.style.color = '#fff';
  } else {
    b.style.animation = '';
    b.style.background = '';
    b.style.color = '';
  }
}

(function injectBlink() {
  if (document.getElementById('atBlinkStyle')) return;
  const s = document.createElement('style');
  s.id = 'atBlinkStyle';
  s.textContent = '@keyframes atBlink{0%,100%{opacity:1;box-shadow:0 0 0 0 #f4433688}50%{opacity:.55;box-shadow:0 0 12px 2px #f44336}}';
  document.head.appendChild(s);
})();

function bindWindow() {
  window.openAutoTradePanel = openAutoTradePanel;
  window.closeAutoTradePanel = closeAutoTradePanel;
  window.minimizeAutoTradePanel = minimizeAutoTradePanel;
  window.startAutoTrade = startAutoTrade;
  window.stopAutoTrade = stopAutoTrade;
  window.toggleAutoTrade = toggleAutoTrade;
  window.onAutoTradeClosed = onAutoTradeClosed;
  window.resetAutoLearn = resetAutoLearn;
  window.resetAutoStats = resetAutoStats;
  window.resetAutoWallet = resetAutoWallet;
  window.__autoTraderReady = true;
  window.__autoTraderVersion = 'v4.1-user';
}
bindWindow();

function bindHeaderBtn() {
  const b = document.getElementById('btnAutoTrade');
  if (!b) return;
  b.onclick = function (e) {
    e.preventDefault();
    openAutoTradePanel();
  };
}
if (document.readyState === 'loading') document.addEventListener('DOMContentLoaded', bindHeaderBtn);
else bindHeaderBtn();
setTimeout(bindHeaderBtn, 500);
setTimeout(bindHeaderBtn, 2000);

try { loadCfg(); } catch (e) {}
console.log('[AUTO] module loaded · v4.1-user · minConf از فرم شما · openAutoTradePanel ready');
export default { openAutoTradePanel, startAutoTrade, stopAutoTrade };


================================================================================
FILE: js\bots\signal-watch.js
SIZE: 9629
SHA256: 2659066F76AF0988E8C28FBED8FEB98564EE6F1DCE231E0C40C522CC634ADA32
================================================================================
/**
 * js/bots/signal-watch.js
 * Tabdeal Pro Terminal — هشدار تغییر سیگنال
 */

import { S } from '../core/state.js';
import { toast } from '../core/utils.js';

// ═══════════════════════════════════════════
// ─── State Watch ───
// ═══════════════════════════════════════════
const SIGWATCH = {
  lastDir: null,          // 'up' | 'dn' | 'neutral'
  pendingDir: null,
  pendingSince: 0,
  countdownTimer: null,
  intervalTimer: null,
  endsAt: 0,
  armed: false,
  testMode: false,        // ⭐ حالت تست
  WARN_MS: 2 * 60 * 1000, // ۲ دقیقه
  STABLE_MS: 25 * 1000,   // ۲۵ ثانیه پایداری
  POLL_MS: 12000           // هر ۴ ثانیه چک
};

// ═══════════════════════════════════════════
// ─── محاسبه سیگنال از کندل‌ها ───
// ═══════════════════════════════════════════
function sigDirFromCandles() {
  try {
    const data = S.candles;
    if (!data || data.length < 60) return null;

    const closes = data.map(c => c.close);
    const n = closes.length;

    // ─── Slope از ۲۰ کندل آخر ───
    const win = Math.min(20, n);
    const s = closes.slice(-win);
    let sx = 0, sy = 0, sxy = 0, sx2 = 0;
    for (let i = 0; i < win; i++) {
      sx += i; sy += s[i]; sxy += i * s[i]; sx2 += i * i;
    }
    const den = win * sx2 - sx * sx || 1;
    const slope = (win * sxy - sx * sy) / den;
    const slopePct = slope / closes[n - 1];

    // ─── EMA 21 ───
    const k21 = 2 / 22;
    let e21 = closes[0];
    for (let i = 1; i < n; i++) e21 = closes[i] * k21 + e21 * (1 - k21);

    // ─── EMA 55 ───
    const k55 = 2 / 56;
    let e55 = closes[0];
    for (let i = 1; i < n; i++) e55 = closes[i] * k55 + e55 * (1 - k55);

    // ─── RSI 14 ───
    let ag = 0, al = 0;
    for (let i = n - 14; i < n; i++) {
      const ch = closes[i] - closes[i - 1];
      if (ch > 0) ag += ch;
      else al -= ch;
    }
    ag /= 14; al /= 14;
    const rs = al === 0 ? 100 : ag / al;
    const rsi = 100 - 100 / (1 + rs);

    // ─── ترکیب سیگنال ───
    let score = 0;
    score += slopePct > 0.0005 ? 1 : slopePct < -0.0005 ? -1 : 0;
    score += closes[n - 1] > e21 ? 1 : -1;
    score += e21 > e55 ? 1 : -1;
    score += rsi > 55 ? 1 : rsi < 45 ? -1 : 0;

    if (score >= 2) return 'up';
    if (score <= -2) return 'dn';
    return 'neutral';
  } catch (e) {
    console.warn('sigDirFromCandles', e);
    return null;
  }
}

// ═══════════════════════════════════════════
// ─── نمایش هشدار ───
// ═══════════════════════════════════════════
function showSigAlert(from, to, msLeft) {
  const el = document.getElementById('sigAlert');
  if (!el) return;

  el.classList.add('show');
  el.classList.remove('flip-up', 'flip-dn');

  if (to === 'up') el.classList.add('flip-up');
  if (to === 'dn') el.classList.add('flip-dn');

  const label = { up: 'صعودی ▲', dn: 'نزولی ▼', neutral: 'خنثی' }[to] || to;
  const fromL = { up: 'صعودی ▲', dn: 'نزولی ▼', neutral: 'خنثی' }[from] || from;

  const title = document.getElementById('sigAlertTitle');
  const body = document.getElementById('sigAlertBody');
  const cd = document.getElementById('sigAlertCD');

  if (title) title.textContent = '⚠ سیگنال در حال تغییر';
  if (body) body.textContent = fromL + '  →  ' + label;

  const s = Math.max(0, Math.ceil(msLeft / 1000));
  const mm = String(Math.floor(s / 60)).padStart(2, '0');
  const ss = String(s % 60).padStart(2, '0');
  if (cd) cd.textContent = mm + ':' + ss;
}

function hideSigAlert() {
  const el = document.getElementById('sigAlert');
  if (el) el.classList.remove('show');

  if (SIGWATCH.countdownTimer) {
    clearInterval(SIGWATCH.countdownTimer);
    SIGWATCH.countdownTimer = null;
  }

  SIGWATCH.armed = false;
  SIGWATCH.pendingDir = null;
}

// ═══════════════════════════════════════════
// ─── شروع شمارش معکوس ───
// ═══════════════════════════════════════════
function startSigCountdown(from, to) {
  if (SIGWATCH.armed && SIGWATCH.pendingDir === to) return;

  SIGWATCH.armed = true;
  SIGWATCH.pendingDir = to;
  SIGWATCH.endsAt = Date.now() + SIGWATCH.WARN_MS;

  if (SIGWATCH.countdownTimer) clearInterval(SIGWATCH.countdownTimer);

  const dirLabel = to === 'up' ? 'صعودی' : to === 'dn' ? 'نزولی' : 'خنثی';
  toast('⚠ اخطار: سیگنال ممکن است به ' + dirLabel + ' تغییر کند');

  showSigAlert(from, to, SIGWATCH.WARN_MS);

  SIGWATCH.countdownTimer = setInterval(() => {
    const left = SIGWATCH.endsAt - Date.now();

    // ─── زمان تموم شد → تایید تغییر ───
    if (left <= 0) {
      SIGWATCH.lastDir = to;
      SIGWATCH.testMode = false;
      hideSigAlert();

      const finalLabel = to === 'up' ? 'صعودی ▲' : to === 'dn' ? 'نزولی ▼' : 'خنثی';
      toast('🔔 سیگنال تغییر کرد: ' + finalLabel, to === 'up' ? 'ok' : 'er');
      return;
    }

    // ─── چک برگشت فقط در حالت واقعی (نه تست) ───
    if (!SIGWATCH.testMode) {
      const now = sigDirFromCandles();
      if (now && now !== to && now === from) {
        hideSigAlert();
        toast('تغییر سیگنال لغو شد');
        return;
      }
    }

    showSigAlert(from, to, left);
  }, 500);
}

// ═══════════════════════════════════════════
// ─── پولینگ ───
// ═══════════════════════════════════════════
function pollSignalWatch() {
  if (!S.candles || S.candles.length < 60) return;
  if (SIGWATCH.testMode) return;  // در حالت تست، پولینگ نکن

  const d = sigDirFromCandles();
  if (!d) return;

  // ─── اولین اجرا → فقط ثبت ───
  if (SIGWATCH.lastDir === null) {
    SIGWATCH.lastDir = d;
    return;
  }

  // ─── همون جهت → نرمال ───
  if (d === SIGWATCH.lastDir) {
    if (!SIGWATCH.armed) SIGWATCH.pendingDir = null;
    return;
  }

  // ─── neutral رو نادیده بگیر ───
  if (d === 'neutral') return;

  // ─── از neutral → جهت جدید ───
  if (SIGWATCH.lastDir === 'neutral') {
    SIGWATCH.lastDir = d;
    return;
  }

  // ─── جهت مخالف شناسایی شد ───
  if (SIGWATCH.pendingDir !== d) {
    SIGWATCH.pendingDir = d;
    SIGWATCH.pendingSince = Date.now();
    return;
  }

  // ─── همون جهت pending برای مدت کافی → شروع شمارش ───
  if (!SIGWATCH.armed && Date.now() - SIGWATCH.pendingSince >= SIGWATCH.STABLE_MS) {
    startSigCountdown(SIGWATCH.lastDir, d);
  }
}

// ═══════════════════════════════════════════
// ─── شروع / توقف ───
// ═══════════════════════════════════════════
export function startSignalWatch() {
  if (SIGWATCH.intervalTimer) clearInterval(SIGWATCH.intervalTimer);
  SIGWATCH.intervalTimer = setInterval(pollSignalWatch, SIGWATCH.POLL_MS);
  console.log('📡 Signal Watch started (poll every ' + (SIGWATCH.POLL_MS / 1000) + 's)');
}

export function stopSignalWatch() {
  if (SIGWATCH.intervalTimer) {
    clearInterval(SIGWATCH.intervalTimer);
    SIGWATCH.intervalTimer = null;
  }
  if (SIGWATCH.countdownTimer) {
    clearInterval(SIGWATCH.countdownTimer);
    SIGWATCH.countdownTimer = null;
  }
  hideSigAlert();
}

// ═══════════════════════════════════════════
// ─── تست سریع ───
// ═══════════════════════════════════════════
export function testSigAlert() {
  const current = sigDirFromCandles() || 'up';
  const opposite = current === 'up' ? 'dn' : current === 'dn' ? 'up' : 'up';

  // ⭐ فعال کردن حالت تست (بدون چک برگشت + بدون پولینگ)
  SIGWATCH.testMode = true;
  SIGWATCH.lastDir = current;
  SIGWATCH.pendingDir = opposite;

  startSigCountdown(current, opposite);
  console.log('🧪 Test Signal Alert started (testMode = true, no cancel check)');
}

// ═══════════════════════════════════════════
// ─── تزریق به window ───
// ═══════════════════════════════════════════
Object.assign(window, {
  startSignalWatch,
  stopSignalWatch,
  testSigAlert
});


================================================================================
FILE: js\bots\strong-signal-bot.js
SIZE: 3468
SHA256: C4D495778C42630B7D139457283021766CB4361B81B3D162DF4C569CA8D748E8
================================================================================
/**
 * strong-signal-bot.js — وقتی سیگنال قوی است روی چارت هشدار می‌دهد
 */
import { S } from '../core/state.js';
import { toast } from '../core/utils.js';

export const StrongBot = {
  lastKey: '',
  lastAt: 0,
  enabled: true
};

function banner(msg, bull) {
  let el = document.getElementById('strongSigBanner');
  if (!el) {
    el = document.createElement('div');
    el.id = 'strongSigBanner';
    el.style.cssText = 'position:fixed;top:56px;left:50%;transform:translateX(-50%);z-index:9999;' +
      'padding:10px 18px;border-radius:10px;font-weight:800;font-size:14px;direction:rtl;' +
      'box-shadow:0 6px 24px rgba(0,0,0,.45);cursor:pointer;max-width:90vw;';
    el.onclick = function () {
      el.style.display = 'none';
      try {
        if (typeof window.openFocusChart === 'function') window.openFocusChart();
      } catch (e) {}
    };
    document.body.appendChild(el);
  }
  el.style.background = bull
    ? 'linear-gradient(90deg,#0d5c4a,#1b8a7f)'
    : 'linear-gradient(90deg,#7a1f1f,#c62828)';
  el.style.color = '#fff';
  el.textContent = msg + '  ·  کلیک = باز کردن چارت';
  el.style.display = 'block';
  clearTimeout(el._t);
  el._t = setTimeout(function () { el.style.display = 'none'; }, 12000);
}

/**
 * از labSignal / unified فراخوانی شود
 */
export function onLabSignalUpdate(sig) {
  if (!StrongBot.enabled || !sig) return;
  const b = sig.bookt || (sig.unified && sig.unified.bookt) || null;
  const decision = (b && b.decision) || '';
  const isStrong = decision === 'STRONG_LONG' || decision === 'STRONG_SHORT'
    || sig.state === 'STRONG_BUY' || sig.state === 'STRONG_SELL'
    || (sig.confidence >= 72 && (sig.signal === 'BUY' || sig.signal === 'SELL') && sig.state !== 'NO_TRADE');
  if (!isStrong) return;

  const bull = decision === 'STRONG_LONG' || sig.signal === 'BUY';
  const key = (S.symbol || '') + '|' + (S.tf || '') + '|' + decision + '|' + (bull ? 'U' : 'D');
  const now = Date.now();
  if (key === StrongBot.lastKey && now - StrongBot.lastAt < 90000) return;
  StrongBot.lastKey = key;
  StrongBot.lastAt = now;

  const conf = sig.confidence != null ? sig.confidence : (b && b.confidence) || 70;
  const pat = (b && b.pattern) ? (' · ' + b.pattern) : '';
  const msg = bull
    ? ('🚀 سیگنال قوی صعودی · کیفیت ' + conf + '%' + pat + ' · به چارت نگاه کن')
    : ('🔻 سیگنال قوی نزولی · کیفیت ' + conf + '%' + pat + ' · به چارت نگاه کن');

  banner(msg, bull);
  try { toast(msg, bull ? 'ok' : 'err'); } catch (e) {}

  // مارکر روی چارت اصلی اگر ممکن باشد
  try {
    if (S.series && S.candles && S.candles.length) {
      const t = S.candles[S.candles.length - 1].time;
      const markers = (S._strongMarkers || []).filter(m => m.time !== t);
      markers.push({
        time: t,
        position: bull ? 'belowBar' : 'aboveBar',
        color: bull ? '#26a69a' : '#ef5350',
        shape: bull ? 'arrowUp' : 'arrowDown',
        text: bull ? ('صعود ' + conf + '%') : ('نزول ' + conf + '%')
      });
      if (markers.length > 8) markers.splice(0, markers.length - 8);
      S._strongMarkers = markers;
      S.series.setMarkers(markers);
    }
  } catch (e) {}
}

if (typeof window !== 'undefined') {
  window.onLabSignalUpdate = onLabSignalUpdate;
  window.StrongBot = StrongBot;
}

export default { onLabSignalUpdate, StrongBot };



================================================================================
FILE: js\bots\vol-radar.js
SIZE: 9935
SHA256: A829ACB2586627CB6458FB0D969032B9AED7CBCA321AF3E009116DC3D3D70B93
================================================================================
/**
 * js/bots/vol-radar.js
 * Tabdeal Pro Terminal — رادار نوسان بازار
 */

import { S } from '../core/state.js';
import { fetchJson, fmt, toast } from '../core/utils.js';
import { FUT_SYMS, SPOT_SYMS } from '../config/symbols.js';

const VOL = {
  timer: null,
  data: [],
  selected: null,
  threshold: 1.5,
  intervalMs: (typeof window !== "undefined" && window.__TABDEAL_PERF && window.__TABDEAL_PERF.VOL_MS) || 60000
};

// ─── دریافت ticker همه نمادها ───
async function volFetchTickers() {
  const urls = [
    'https://fapi.binance.com/fapi/v1/ticker/24hr',
    'https://data-api.binance.vision/api/v3/ticker/24hr',
    'https://api.binance.com/api/v3/ticker/24hr',
    'https://api.binance.us/api/v3/ticker/24hr',
    'http://127.0.0.1:8787/https://fapi.binance.com/fapi/v1/ticker/24hr'
  ];

  for (const u of urls) {
    try {
      const d = await fetchJson(u, 12000);
      if (Array.isArray(d) && d.length) return d;
    } catch (e) {}
  }
  return [];
}

// ⭐ helper برای آپدیت لامپ دکمه‌ی گرد — چشمک سبز/قرمز بر اساس جهت نوسان
function updateRadarBtnLamp(hasHot, dir, alive) {
  const lamp = document.getElementById('volRadarLamp');
  if (!lamp) return;
  lamp.classList.remove('blink-up', 'blink-dn', 'alive');
  // سبز = رادار آنلاین/اسکن موفق (کاربر سبز می‌خواهد)
  // چشمک فقط شدت داغ بودن — نه قرمز برای «خراب»
  if (alive || hasHot) {
    lamp.style.background = '#26a69a';
    lamp.style.boxShadow = '0 0 12px #26a69a';
    if (hasHot) lamp.classList.add('blink-up');
    else lamp.classList.add('alive');
  } else {
    lamp.style.background = 'var(--tx3)';
    lamp.style.boxShadow = 'none';
  }
}

// ─── اسکن ───
export async function volScanNow() {
  const lamp = document.getElementById('volLamp');
  const badge = document.getElementById('volBadge');
  const meta = document.getElementById('volMeta');
  const sel = document.getElementById('volSelect');

  if (badge) {
    badge.textContent = 'اسکن…';
    badge.className = 'vr-badge';
  }

  try {
    const raw = await volFetchTickers();
    const configured = FUT_SYMS.concat(SPOT_SYMS);
    const available = Array.isArray(window.__TABDEAL_AVAILABLE_SYMBOLS)
      ? window.__TABDEAL_AVAILABLE_SYMBOLS : configured;
    const allow = new Set(available);

    let rows = raw
      .filter(t => {
        const s = (t.symbol || '');
        if (!s.endsWith('USDT')) return false; if (allow.size < 5) return true; return allow.has(s);
      })
      .map(t => {
        const chg = parseFloat(t.priceChangePercent || t.priceChange || 0) || 0;
        const last = parseFloat(t.lastPrice || 0) || 0;
        const vol = parseFloat(t.quoteVolume || t.volume || 0) || 0;
        return {
          symbol: t.symbol,
          chg,
          last,
          vol,
          abs: Math.abs(chg)
        };
      })
      .filter(x => x.last > 0)
      .sort((a, b) => b.abs - a.abs);

    if (!rows.length) {
      rows = raw.filter(t => String(t.symbol||'').endsWith('USDT'))
        .map(t => {
          const chg = parseFloat(t.priceChangePercent || t.priceChange || 0) || 0;
          const last = parseFloat(t.lastPrice || 0) || 0;
          return { symbol: t.symbol, chg, last, vol: 0, abs: Math.abs(chg) };
        }).filter(x => x.last > 0).sort((a,b) => b.abs - a.abs);
    }
    VOL.data = rows.slice(0, 40);
    if (!(window.__volLogN = (window.__volLogN||0)+1) || window.__volLogN % 5 === 1) console.log('[VOL] rows', VOL.data.length, VOL.data[0] && VOL.data[0].symbol);
    try { if (VOL.data.length) updateRadarBtnLamp(false, 0, true); } catch (e) {}

    const hot = VOL.data.filter(x => x.abs >= VOL.threshold);

    // dropdown
    if (sel) {
      sel.innerHTML = VOL.data.map(x => {
        const sign = x.chg >= 0 ? '+' : '';
        const arrow = x.chg >= 0 ? '▲' : '▼';
        return '<option value="' + x.symbol + '">' + arrow + ' ' +
          x.symbol.replace('USDT', '') + ' · ' + sign + x.chg.toFixed(2) + '%</option>';
      }).join('') || '<option>داده‌ای نیست</option>';
    }

    if (hot.length) {
      const top = hot[0];
      const dir = top.chg >= 0 ? 1 : -1;

      if (lamp) {
        lamp.classList.remove('on', 'on-dn');
        lamp.classList.add(dir > 0 ? 'on' : 'on-dn');
      }
      updateRadarBtnLamp(true, dir, true);

      if (badge) {
        badge.textContent = hot.length + ' داغ';
        badge.className = 'vr-badge hot' + (dir < 0 ? ' hot-dn' : '');
      }

      if (meta) {
        meta.innerHTML = '<b style="color:var(--tx)">' + top.symbol.replace('USDT', '') + '</b> نوسان قوی<br>' +
          '<span class="' + (top.chg >= 0 ? 'up' : 'dn') + '">' +
          (top.chg >= 0 ? '▲ +' : '▼ ') + top.chg.toFixed(2) + '% در ۲۴س</span>' +
          ' · قیمت ' + fmt(top.last, top.last > 100 ? 2 : 6);
      }

      VOL.selected = top.symbol;
    } else {
      if (lamp) lamp.classList.remove('on', 'on-dn');
      updateRadarBtnLamp(false, 0, VOL.data && VOL.data.length > 0);

      if (badge) {
        badge.textContent = 'آرام';
        badge.className = 'vr-badge';
      }
      if (meta) {
        meta.textContent = VOL.data.length
          ? ('بیشترین: ' + VOL.data[0].symbol.replace('USDT', '') + ' ' + VOL.data[0].chg.toFixed(2) + '%')
          : 'بازار آرام';
      }
    }

    if (sel && VOL.data[0]) {
      sel.style.borderColor = VOL.data[0].chg >= 0 ? 'var(--gn)' : 'var(--rd)';
    }
  } catch (e) {
    if (meta) meta.textContent = 'خطا در اسکن: ' + (e.message || e);
    if (lamp) lamp.classList.remove('on', 'on-dn');
    updateRadarBtnLamp(false, 0, false);
  }
}

// ─── انتخاب از dropdown ───
export function onVolSelect() {
  const sel = document.getElementById('volSelect');
  if (!sel || !sel.value) return;

  VOL.selected = sel.value;
  const row = VOL.data.find(x => x.symbol === VOL.selected);
  const meta = document.getElementById('volMeta');

  if (row && meta) {
    meta.innerHTML = '<b style="color:var(--tx)">' + row.symbol.replace('USDT', '') + '</b><br>' +
      '<span class="' + (row.chg >= 0 ? 'up' : 'dn') + '">' +
      (row.chg >= 0 ? '▲ +' : '▼ ') + row.chg.toFixed(2) + '%</span>' +
      ' · نوسان: <b class="' + (row.abs >= 5 ? 'up' : row.abs >= 3 ? 'dn' : '') + '">' +
      row.abs.toFixed(1) + '%</b>' +
      '<div style="margin-top:4px;color:var(--ac)">کلیک = معامله ' + row.symbol.replace('USDT', '') + '</div>';
  }

  volTradeSelected();
}

// ─── معامله نماد انتخاب شده ───
export function volTradeSelected() {
  const sel = document.getElementById('volSelect');
  let sym = VOL.selected || (sel && sel.value) || '';
  sym = String(sym || '').toUpperCase().trim();

  if (!sym) {
    toast('نمادی انتخاب نشده', 'er');
    return;
  }

  if (!sym.endsWith('USDT')) sym += 'USDT';
  VOL.selected = sym;

  const available = window.__TABDEAL_AVAILABLE_SYMBOLS;
  if (Array.isArray(available) && available.length && !available.includes(sym)) {
    toast('این نماد در futures تبادل در دسترس نیست', 'er');
    return;
  }

  if (typeof FUT_SYMS !== 'undefined' && !FUT_SYMS.includes(sym)) {
    FUT_SYMS.unshift(sym);
  }
  if (typeof SPOT_SYMS !== 'undefined' && !SPOT_SYMS.includes(sym)) {
    SPOT_SYMS.unshift(sym);
  }

  S.symbol = sym;
  const hidden = document.getElementById('symbolSelect');
  const input = document.getElementById('symbolSearch');

  if (hidden) hidden.value = sym;
  if (input) input.value = sym;

  const dd = document.getElementById('symDropdown');
  if (dd) dd.style.display = 'none';

  try { if (typeof updBtn === 'function') updBtn(); } catch (e) {}

  try {
    if (S.ws) {
      S.ws.onclose = null;
      S.ws.close();
      S.ws = null;
    }
  } catch (e) {}

  if (typeof fetchTicker === 'function') fetchTicker();
  if (typeof loadCandles === 'function') loadCandles();
  if (typeof renderAll === 'function') renderAll();

  setTimeout(() => {
    try {
      if (typeof setPct === 'function') {
        setPct(S.market === 'spot' ? 1 : 0.5);
      }
    } catch (e) {}
  }, 600);

  toast('نماد ' + sym.replace('USDT', '') + ' باز شد');
}

// ─── Toggle نمایش/مخفی ───
export function toggleVolRadar() {
  const el = document.getElementById('volRadar');
  if (!el) return;

  const isHidden = el.style.display === 'none' || !el.style.display;
  if (isHidden) {
    el.style.display = 'block';
  } else {
    el.style.display = 'none';
  }
}

// ─── شروع ───
export function startVolRadar() {
  try { updateRadarBtnLamp(false, 0, true); } catch (e) {}
  volScanNow();
  if (VOL.timer) clearInterval(VOL.timer);
  VOL.timer = setInterval(volScanNow, VOL.intervalMs);
}

// ─── تزریق به window ───
Object.assign(window, {
  volScanNow,
  onVolSelect,
  volTradeSelected,
  toggleVolRadar,
  startVolRadar
});
// bridge نهنگ برای چارت پیش‌بینی
try {
  if (typeof window !== 'undefined') {
    setInterval(function () {
      try {
        if (!window.VolRadar) return;
        const c = (window.S && window.S.candles) || [];
        if (c.length < 25) return;
        const last = c[c.length - 1];
        const v = last.v || last.volume || 0;
        let avg = 0;
        for (let i = c.length - 21; i < c.length - 1; i++) avg += (c[i].v || c[i].volume || 0);
        avg /= 20;
        if (avg > 0 && v > avg * 2.5) {
          const bull = (last.c || last.close) >= (last.o || last.open);
          const alert = { at: Date.now(), side: bull ? 'buy' : 'sell', score: v / avg };
          window.VolRadar.lastAlert = alert;
          if (window.S) window.S.whaleAlert = alert;
        }
      } catch (e) {}
    }, 4000);
  }
} catch (e) {}



================================================================================
FILE: js\bot-stats-dashboard.js
SIZE: 7380
SHA256: 09138AFF77D3FA8E8C1CBDCBBE8698D4399519BB1008DE43650697E9669DE647
================================================================================
/**
 * js/bot-stats-dashboard.js
 * داشبورد آمار و عملکرد ربات
 */

export function openStatsDashboard() {
  // اگر مودال وجود نداره، بسازش
  if (!document.getElementById('statsModal')) {
    const modalHTML = `
      <div class="modal-overlay" id="statsModal" onclick="if(event.target===this)closeStatsDashboard()">
        <div class="modal" onclick="event.stopPropagation()" style="width:min(700px, 94vw);max-height:90vh;overflow:auto;">
          <div class="modal-head">
            <h2>📊 داشبورد عملکرد ربات</h2>
            <button class="modal-close" onclick="closeStatsDashboard()">✕</button>
          </div>
          <div class="modal-body" style="padding:16px">
            
            <div style="display:grid;grid-template-columns:1fr 1fr;gap:12px;">
              <div style="background:rgba(38,166,154,0.1);border:1px solid var(--gn);border-radius:8px;padding:12px;">
                <div style="font-size:12px;color:var(--tx2);margin-bottom:4px">سود/ضرر کل (PnL)</div>
                <div id="statTotalPnl" style="font-size:24px;font-weight:900;color:var(--gn)">$0.00</div>
              </div>
              
              <div style="background:rgba(239,83,80,0.1);border:1px solid var(--rd);border-radius:8px;padding:12px;">
                <div style="font-size:12px;color:var(--tx2);margin-bottom:4px">تعداد معاملات بسته شده</div>
                <div id="statTradeCount" style="font-size:24px;font-weight:900;color:var(--tx)">0</div>
              </div>

              <div style="background:rgba(255,255,255,0.05);border:1px solid var(--bd);border-radius:8px;padding:12px;">
                <div style="font-size:12px;color:var(--tx2);margin-bottom:4px">وین ریت (Win Rate)</div>
                <div id="statWinRate" style="font-size:24px;font-weight:900;color:var(--ac)">—%</div>
              </div>

              <div style="background:rgba(255,255,255,0.05);border:1px solid var(--bd);border-radius:8px;padding:12px;">
                <div style="font-size:12px;color:var(--tx2);margin-bottom:4px">پوزیشن‌های باز</div>
                <div id="statOpenPositions" style="font-size:24px;font-weight:900;color:var(--yl)">0</div>
              </div>
            </div>

            <div style="margin-top:16px;">
              <h3 style="font-size:13px;margin-bottom:8px;font-weight:800">آخرین معاملات</h3>
              <table class="lab-table">
                <thead><tr><th>زمان</th><th>نماد</th><th>جهت</th><th>قیمت ورود</th><th>PnL</th></tr></thead>
                <tbody id="statRecentTrades">
                  <tr><td colspan="5" style="text-align:center;opacity:0.6;">در حال بارگذاری...</td></tr>
                </tbody>
              </table>
            </div>

            <!-- 🆕 دکمه بستن همه پوزیشن‌ها -->
            <div style="margin-top:16px;padding-top:16px;border-top:1px solid var(--bd);">
              <button class="btn btn-rd" id="btnCloseAll" onclick="closeAllPositions()" 
                style="width:100%;padding:12px;font-size:14px;font-weight:800;background:#5c1a1a;color:#ff6666;border:1px solid #ff3333;">
                ⚠️ بستن همه پوزیشن‌ها (Close All)
              </button>
              <div style="font-size:11px;color:var(--tx2);margin-top:6px;text-align:center;">
                این عملیات تمام پوزیشن‌های باز فعلی را با قیمت بازار می‌بندد.
              </div>
            </div>

          </div>
        </div>
      </div>
    `;
    document.body.insertAdjacentHTML('beforeend', modalHTML);
  }

  document.getElementById('statsModal').classList.add('open');
  updateStats();
}

export function closeStatsDashboard() {
  const el = document.getElementById('statsModal');
  if (el) el.classList.remove('open');
}

function updateStats() {
  // خواندن تاریخچه از localStorage
  const history = JSON.parse(localStorage.getItem('btc_trade_history') || '[]');
  // خواندن پوزیشن‌های باز از state اصلی
  const openPositions = (window.S && window.S.positions) ? window.S.positions : [];
  
  let totalPnl = 0;
  let winCount = 0;
  let tradeCount = history.length;

  history.forEach(trade => {
    if (trade.pnl) {
      totalPnl += trade.pnl;
      if (trade.pnl > 0) winCount++;
    }
  });

  const winRate = tradeCount > 0 ? Math.round((winCount / tradeCount) * 100) : 0;

  document.getElementById('statTotalPnl').textContent = '$' + totalPnl.toFixed(2);
  document.getElementById('statTotalPnl').style.color = totalPnl >= 0 ? 'var(--gn)' : 'var(--rd)';
  document.getElementById('statTradeCount').textContent = tradeCount;
  document.getElementById('statWinRate').textContent = winRate + '%';
  document.getElementById('statOpenPositions').textContent = openPositions.length;

  // نمایش آخرین معاملات
  const recentHTML = history.slice(-5).reverse().map(t => `
    <tr>
      <td>${new Date(t.ts).toLocaleTimeString('fa-IR')}</td>
      <td>${t.symbol || 'BTCUSDT'}</td>
      <td style="color:${t.side === 'BUY' ? 'var(--gn)' : 'var(--rd)'}">${t.side}</td>
      <td>${t.entry ? Number(t.entry).toFixed(2) : '—'}</td>
      <td style="color:${(t.pnl || 0) >= 0 ? 'var(--gn)' : 'var(--rd)'}">${t.pnl ? '$' + t.pnl.toFixed(2) : '—'}</td>
    </tr>
  `).join('') || '<tr><td colspan="5" style="text-align:center;opacity:0.6;">هنوز معامله‌ای انجام نشده</td></tr>';

  document.getElementById('statRecentTrades').innerHTML = recentHTML;
}

// 🆕 تابع بستن همه پوزیشن‌ها
export function closeAllPositions() {
  if (!window.S || !window.S.positions || window.S.positions.length === 0) {
    alert('هیچ پوزیشن بازی وجود ندارد!');
    return;
  }
  
  const count = window.S.positions.length;
  if (!confirm(`آیا از بستن ${count} پوزیشن باز مطمئن هستید؟`)) return;
  
  try {
    // استفاده از تابع سراسری بستن پوزیشن
    if (typeof window.closePosition === 'function') {
      // کپی آرایه چون در حین بستن تغییر می‌کند
      const positionsCopy = [...window.S.positions];
      positionsCopy.forEach(p => {
        try {
          window.closePosition(p.symbol || p.sym, p.qty);
        } catch (e) {
          console.warn('closePosition failed for', p, e);
        }
      });
      alert(`✅ ${count} پوزیشن با موفقیت بسته شد!`);
      setTimeout(updateStats, 500);
    } else {
      // اگر تابع مستقیم نبود، شبیه‌سازی بستن
      alert('تابع بستن پوزیشن در دسترس نیست. لطفا از دکمه‌های بستن در جدول پایین استفاده کنید.');
    }
  } catch (e) {
    alert('خطا در بستن پوزیشن‌ها: ' + e.message);
  }
}

if (typeof window !== 'undefined') {
  window.openStatsDashboard = openStatsDashboard;
  window.closeStatsDashboard = closeStatsDashboard;
  window.closeAllPositions = closeAllPositions;
  console.log('[STATS] Dashboard loaded');
}


================================================================================
FILE: js\chart\advanced-ta.js
SIZE: 4673
SHA256: EC755C7626BD555677AA8715E10213AE17E43B39AEC9B5FC0C75A243DA170FEA
================================================================================
/**
 * js/chart/advanced-ta.js
 * Tabdeal Pro Terminal — تحلیل پیشرفته (Pivot, Fibonacci, SR, ADX)
 */

import { fmt } from '../core/utils.js';

// ─── Pivot Points ───
export function pivots(data) {
  if (!data || data.length < 2) return null;
  const c = data[data.length - 2];
  const pp = (c.high + c.low + c.close) / 3;
  return {
    pp,
    r1: 2 * pp - c.low,
    r2: pp + (c.high - c.low),
    r3: c.high + 2 * (pp - c.low),
    s1: 2 * pp - c.high,
    s2: pp - (c.high - c.low),
    s3: c.low - 2 * (c.high - pp)
  };
}

// ─── Fibonacci ───
export function fibLevels(data, lookback = 50) {
  const slice = data.slice(-lookback);
  if (slice.length < 5) return null;
  let hi = -Infinity, lo = Infinity;
  slice.forEach(c => {
    hi = Math.max(hi, c.high);
    lo = Math.min(lo, c.low);
  });
  const diff = hi - lo;
  const levels = [0, 0.236, 0.382, 0.5, 0.618, 0.786, 1].map(r => ({
    r, price: hi - diff * r
  }));
  return {
    hi, lo, levels,
    trend: data[data.length - 1].close > slice[0].close ? 'up' : 'dn'
  };
}

// ─── Support/Resistance ───
export function findSR(data, window = 5) {
  const supports = [];
  const resistances = [];
  for (let i = window; i < data.length - window; i++) {
    let isLow = true, isHigh = true;
    for (let j = i - window; j <= i + window; j++) {
      if (j === i) continue;
      if (data[j].low <= data[i].low) isLow = false;
      if (data[j].high >= data[i].high) isHigh = false;
    }
    if (isLow) supports.push(data[i].low);
    if (isHigh) resistances.push(data[i].high);
  }

  function cluster(arr, tol) {
    if (!arr.length) return [];
    arr = [...arr].sort((a, b) => a - b);
    const out = [];
    let group = [arr[0]];
    for (let i = 1; i < arr.length; i++) {
      if (arr[i] - group[group.length - 1] < tol) group.push(arr[i]);
      else {
        out.push(group.reduce((s, x) => s + x, 0) / group.length);
        group = [arr[i]];
      }
    }
    out.push(group.reduce((s, x) => s + x, 0) / group.length);
    return out.slice(-4);
  }

  const last = data[data.length - 1].close;
  const tol = last * 0.003;
  return {
    supports:    cluster(supports, tol),
    resistances: cluster(resistances, tol)
  };
}

// ─── ADX-like ───
export function adxLike(data, period = 14) {
  if (data.length < period + 2) {
    return { adx: 0, plusDI: 0, minusDI: 0, trend: 'خنثی', strength: 'ضعیف' };
  }
  const plusDM = [], minusDM = [], trArr = [];
  for (let i = 1; i < data.length; i++) {
    const up = data[i].high - data[i - 1].high;
    const dn = data[i - 1].low - data[i].low;
    plusDM.push(up > dn && up > 0 ? up : 0);
    minusDM.push(dn > up && dn > 0 ? dn : 0);
    trArr.push(Math.max(
      data[i].high - data[i].low,
      Math.abs(data[i].high - data[i - 1].close),
      Math.abs(data[i].low - data[i - 1].close)
    ));
  }
  function sm(arr, n) {
    let s = 0;
    for (let i = arr.length - n; i < arr.length; i++) s += arr[i];
    return s / n;
  }
  const n = Math.min(period, plusDM.length);
  const atrS = sm(trArr, n);
  const pd   = sm(plusDM, n);
  const md   = sm(minusDM, n);
  const plusDI  = atrS ? 100 * pd / atrS : 0;
  const minusDI = atrS ? 100 * md / atrS : 0;
  const dx = plusDI + minusDI ? 100 * Math.abs(plusDI - minusDI) / (plusDI + minusDI) : 0;
  return {
    adx: dx,
    plusDI,
    minusDI,
    trend: plusDI > minusDI ? 'صعودی' : 'نزولی',
    strength: dx > 40 ? 'قوی' : dx > 20 ? 'متوسط' : 'ضعیف'
  };
}

// ─── Volume Trend ───
export function volumeTrend(data) {
  if (!data || data.length < 20) return { bias: 'خنثی', ratio: 1 };
  const recent = data.slice(-10);
  const prev = data.slice(-20, -10);
  const rV = recent.reduce((s, c) => s + (c.volume || 0), 0) / 10;
  const pV = prev.reduce((s, c) => s + (c.volume || 0), 0) / 10 || 1;
  const ratio = rV / pV;
  const priceUp = recent[recent.length - 1].close > recent[0].close;
  let bias = 'خنثی';
  if (ratio > 1.2 && priceUp) bias = 'خرید قوی (حجم↑ قیمت↑)';
  else if (ratio > 1.2 && !priceUp) bias = 'فروش قوی (حجم↑ قیمت↓)';
  else if (ratio < 0.8) bias = 'حجم پایین · احتیاط';
  return { bias, ratio };
}

// ─── Build Advanced TA ───
export function buildAdvancedTA(data) {
  return {
    pv: pivots(data),
    fib: fibLevels(data, 50),
    sr: findSR(data, 4),
    adx: adxLike(data, 14),
    vol: volumeTrend(data),
    last: data[data.length - 1]
  };
}


================================================================================
FILE: js\chart\advanced-ta2.js
SIZE: 12707
SHA256: 84A9B83C07BEFCF7CBE3E34C84D8395B0194CA245953BDB696A1DB348160F468
================================================================================
/**
 * js/chart/advanced-ta2.js
 * Tabdeal Pro Terminal — تحلیل‌های پیشرفته نسل ۲
 *
 * ۱. Volume Profile (VPVR) - SR واقعی
 * ۲. Multi-Timeframe Confluence - هم‌راستایی TF ها
 * ۳. Market Regime Detection - تشخیص رژیم
 * ۴. Funding & OI Analysis - احساس بازار
 */

import { S } from '../core/state.js';
import { fmt } from '../core/utils.js';

// ═══════════════════════════════════════════
// ─── ۱. Volume Profile (VPVR) ───
// ═══════════════════════════════════════════
/**
 * Fixed Range Volume Profile
 * @param data candles
 * @param bins number of price bins
 * @param lookback fixed range length (candles). default 100
 */
export function volumeProfile(data, bins = 24, lookback = 100) {
  if (!data || data.length < 20) return null;

  const nBars = Math.max(20, Math.min(data.length, lookback || 100));
  const slice = data.slice(-nBars);
  let hi = -Infinity, lo = Infinity;

  slice.forEach(c => {
    hi = Math.max(hi, c.high);
    lo = Math.min(lo, c.low);
  });

  const range = hi - lo;
  if (range <= 0) return null;

  const binSize = range / bins;
  const volumes = new Array(bins).fill(0);
  const buyVols = new Array(bins).fill(0);
  const sellVols = new Array(bins).fill(0);

  slice.forEach(c => {
    const vol = c.volume || 1;
    const isBull = c.close >= c.open;
    const lowBin = Math.floor((c.low - lo) / binSize);
    const highBin = Math.floor((c.high - lo) / binSize);
    const span = highBin - lowBin + 1;
    const volPerBin = vol / span;

    for (let i = lowBin; i <= highBin && i < bins; i++) {
      if (i < 0) continue;
      volumes[i] += volPerBin;
      if (isBull) buyVols[i] += volPerBin;
      else sellVols[i] += volPerBin;
    }
  });

  // POC = Point of Control (بالاترین حجم)
  let pocIdx = 0;
  for (let i = 1; i < bins; i++) {
    if (volumes[i] > volumes[pocIdx]) pocIdx = i;
  }
  const poc = lo + (pocIdx + 0.5) * binSize;

  // Value Area (70% حجم)
  const totalVol = volumes.reduce((a, b) => a + b, 0);
  const target = totalVol * 0.7;
  let vahIdx = pocIdx, valIdx = pocIdx;
  let acc = volumes[pocIdx];
  let left = pocIdx - 1, right = pocIdx + 1;

  while (acc < target && (left >= 0 || right < bins)) {
    const lv = left >= 0 ? volumes[left] : -1;
    const rv = right < bins ? volumes[right] : -1;

    if (lv > rv) {
      acc += lv;
      valIdx = left;
      left--;
    } else {
      acc += rv;
      vahIdx = right;
      right++;
    }
  }

  const vah = lo + (vahIdx + 0.5) * binSize; // Value Area High
  const val = lo + (valIdx + 0.5) * binSize; // Value Area Low

  // HVN / LVN
  const avgVol = totalVol / bins;
  const hvn = []; // High Volume Nodes (SR قوی)
  const lvn = []; // Low Volume Nodes (مناطق نفوذ)

  for (let i = 0; i < bins; i++) {
    const price = lo + (i + 0.5) * binSize;
    if (volumes[i] > avgVol * 1.5) hvn.push({ price, volume: volumes[i] });
    else if (volumes[i] < avgVol * 0.4) lvn.push({ price, volume: volumes[i] });
  }

  // بایاس حجم
  const totalBuy = buyVols.reduce((a, b) => a + b, 0);
  const totalSell = sellVols.reduce((a, b) => a + b, 0);
  const buySellRatio = totalSell > 0 ? totalBuy / totalSell : 1;

  return {
    poc,
    vah,
    val,
    hi,
    lo,
    hvn: hvn.sort((a, b) => b.volume - a.volume).slice(0, 5),
    lvn: lvn.sort((a, b) => a.volume - b.volume).slice(0, 3),
    buySellRatio,
    volumes,
    binSize,
    lo_base: lo,
    lookback: nBars,
    bars: nBars,
    type: 'fixed-range'
  };
}

/** Alias واضح برای Fixed Range VP */
export function fixedRangeVolumeProfile(data, lookback, bins) {
  return volumeProfile(data, bins || 24, lookback || 100);
}

// ═══════════════════════════════════════════
// ─── ۲. Multi-Timeframe Confluence ───
// ═══════════════════════════════════════════
export function mtfConfluence() {
  // کندل‌های هر تایم‌فریم رو از S.candles نمی‌تونیم بسازیم (داده جدا نیازه)
  // ولی می‌تونیم از خود S.candles با resampling استفاده کنیم

  const base = S.candles;
  if (!base || base.length < 60) return null;

  const tfs = [
    { name: '15m', mul: 1 },
    { name: '1h', mul: 4 },
    { name: '4h', mul: 16 },
    { name: '1d', mul: 96 }
  ];

  const results = [];

  tfs.forEach(tf => {
    const resampled = resample(base, tf.mul);
    if (resampled.length < 20) return;

    const sig = analyzeTF(resampled);
    results.push({
      tf: tf.name,
      sig: sig.dir,
      score: sig.score,
      detail: sig.detail
    });
  });

  if (!results.length) return null;

  // شمارش up/dn
  const ups = results.filter(r => r.sig === 'up').length;
  const dns = results.filter(r => r.sig === 'dn').length;
  const total = results.length;

  const confluence = ups / total - dns / total; // -1 تا +1
  const agreement = Math.max(ups, dns) / total;

  return {
    results,
    confluence,
    agreement,
    verdict: ups > dns ? 'صعودی' : dns > ups ? 'نزولی' : 'خنثی',
    strength: agreement >= 0.75 ? 'قوی' : agreement >= 0.5 ? 'متوسط' : 'ضعیف'
  };
}

function resample(data, mul) {
  if (mul <= 1) return data;

  const out = [];
  for (let i = 0; i < data.length; i += mul) {
    const group = data.slice(i, i + mul);
    if (!group.length) break;
    out.push({
      time: group[0].time,
      open: group[0].open,
      high: Math.max(...group.map(c => c.high)),
      low: Math.min(...group.map(c => c.low)),
      close: group[group.length - 1].close,
      volume: group.reduce((s, c) => s + (c.volume || 0), 0)
    });
  }
  return out;
}

function analyzeTF(data) {
  const closes = data.map(c => c.close);
  const n = closes.length;

  // EMA 9 و EMA 21
  const k9 = 2 / 10, k21 = 2 / 22;
  let e9 = closes[0], e21 = closes[0];
  for (let i = 1; i < n; i++) {
    e9 = closes[i] * k9 + e9 * (1 - k9);
    e21 = closes[i] * k21 + e21 * (1 - k21);
  }

  // RSI
  let ag = 0, al = 0;
  for (let i = n - 14; i < n; i++) {
    const ch = closes[i] - closes[i - 1];
    if (ch > 0) ag += ch;
    else al -= ch;
  }
  ag /= 14; al /= 14;
  const rs = al === 0 ? 100 : ag / al;
  const rsi = 100 - 100 / (1 + rs);

  // MACD slope
  const macdLine = e9 - e21;
  const macdSlope = macdLine / closes[n - 1];

  // Score
  let score = 0;
  if (e9 > e21) score++;
  else score--;
  if (closes[n - 1] > e21) score++;
  else score--;
  if (rsi > 55) score++;
  else if (rsi < 45) score--;
  if (macdSlope > 0.001) score++;
  else if (macdSlope < -0.001) score--;

  const dir = score >= 2 ? 'up' : score <= -2 ? 'dn' : 'neu';
  const detail = `EMA9${e9 > e21 ? '>' : '<'}EMA21 · RSI ${rsi.toFixed(0)}`;

  return { dir, score, detail };
}

// ═══════════════════════════════════════════
// ─── ۳. Market Regime Detection ───
// ═══════════════════════════════════════════
export function marketRegime(data) {
  if (!data || data.length < 50) return null;

  const closes = data.map(c => c.close);
  const n = closes.length;

  // ─── ATR برای نوسان ───
  const trs = [];
  for (let i = 1; i < n; i++) {
    const tr = Math.max(
      data[i].high - data[i].low,
      Math.abs(data[i].high - data[i - 1].close),
      Math.abs(data[i].low - data[i - 1].close)
    );
    trs.push(tr);
  }
  const atr14 = trs.slice(-14).reduce((a, b) => a + b, 0) / 14;
  const atr50 = trs.slice(-50).reduce((a, b) => a + b, 0) / 50;
  const volRatio = atr14 / atr50;

  // ─── Trend Strength (ADX-like) ───
  let plusDM = 0, minusDM = 0;
  for (let i = n - 14; i < n; i++) {
    const up = data[i].high - data[i - 1].high;
    const dn = data[i - 1].low - data[i].low;
    if (up > dn && up > 0) plusDM += up;
    if (dn > up && dn > 0) minusDM += dn;
  }
  const di = (plusDM + minusDM) > 0
    ? Math.abs(plusDM - minusDM) / (plusDM + minusDM) * 100
    : 0;

  // ─── EMA slope برای روند ───
  const k21 = 2 / 22;
  let e21 = closes[0];
  const e21arr = [e21];
  for (let i = 1; i < n; i++) {
    e21 = closes[i] * k21 + e21 * (1 - k21);
    e21arr.push(e21);
  }
  const e21Slope = (e21arr[n - 1] - e21arr[n - 10]) / e21arr[n - 10];

  // ─── Bollinger Width (تنگ شدن = انفجار نزدیک) ───
  const window20 = closes.slice(-20);
  const mean20 = window20.reduce((a, b) => a + b, 0) / 20;
  const variance = window20.reduce((s, c) => s + (c - mean20) ** 2, 0) / 20;
  const sd20 = Math.sqrt(variance);
  const bbWidth = (sd20 * 4) / mean20;

  // ─── تشخیص رژیم ───
  let regime, regimeLabel, color, advice;

  if (di > 25 && Math.abs(e21Slope) > 0.015) {
    regime = e21Slope > 0 ? 'trend_up' : 'trend_down';
    regimeLabel = e21Slope > 0 ? 'روند صعودی' : 'روند نزولی';
    color = e21Slope > 0 ? 'gn' : 'rd';
    advice = 'با روند معامله کن · Trailing Stop';
  } else if (di < 15 && volRatio < 0.9) {
    regime = 'range';
    regimeLabel = 'رنج (Range)';
    color = 'yl';
    advice = 'Buy Low / Sell High · در مرزها معامله';
  } else if (volRatio > 1.5) {
    regime = 'volatile';
    regimeLabel = 'نوسان بالا';
    color = 'rd';
    advice = 'از معامله پرهیز کن · انتظار برای آرام شدن';
  } else if (bbWidth < 0.015) {
    regime = 'squeeze';
    regimeLabel = 'فشردگی (Squeeze)';
    color = 'ac';
    advice = 'انفجار نزدیکه · Breakout بزن';
  } else {
    regime = 'neutral';
    regimeLabel = 'خنثی';
    color = 'tx2';
    advice = 'منتظر سیگنال واضح بمون';
  }

  return {
    regime,
    regimeLabel,
    color,
    advice,
    di: +di.toFixed(1),
    volRatio: +volRatio.toFixed(2),
    e21Slope: +(e21Slope * 100).toFixed(2),
    bbWidth: +(bbWidth * 100).toFixed(2)
  };
}

// ═══════════════════════════════════════════
// ─── ۴. Funding & OI Analysis ───
// ═══════════════════════════════════════════
export function fundingOI(data) {
  // فقط اگه داده موجود باشه
  const fund = S.fund || 0;
  const oi = S.oi || 0;

  if (!fund && !oi) return null;

  // ─── تحلیل Funding ───
  let fundBias = 'خنثی', fundColor = 'tx2';
  if (fund > 0.0005) {
    fundBias = 'Long زیاد · احتمال اصلاح';
    fundColor = 'rd';
  } else if (fund > 0.0001) {
    fundBias = 'Long ملایم';
    fundColor = 'gn';
  } else if (fund < -0.0005) {
    fundBias = 'Short زیاد · احتمال پامپ';
    fundColor = 'gn';
  } else if (fund < -0.0001) {
    fundBias = 'Short ملایم';
    fundColor = 'rd';
  }

  return {
    fund,
    oi,
    fundBias,
    fundColor,
    fundPct: (fund * 100).toFixed(4) + '%',
    oiFmt: oi >= 1e9 ? (oi / 1e9).toFixed(2) + 'B'
          : oi >= 1e6 ? (oi / 1e6).toFixed(2) + 'M'
          : oi >= 1e3 ? (oi / 1e3).toFixed(1) + 'K'
          : oi.toFixed(0)
  };
}

// ═══════════════════════════════════════════
// ─── Build All ───
// ═══════════════════════════════════════════
export function buildAdvancedTA2(data) {
  return {
    vp: volumeProfile(data, 20),
    mtf: mtfConfluence(),
    regime: marketRegime(data),
    fundOi: fundingOI(data)
  };
}

// ═══════════════════════════════════════════
// ─── تزریق به window ───
// ═══════════════════════════════════════════
Object.assign(window, {
  volumeProfile,
  mtfConfluence,
  marketRegime,
  fundingOI,
  buildAdvancedTA2
});
if (typeof window !== 'undefined') {
  window.volumeProfile = volumeProfile;
  window.fixedRangeVolumeProfile = fixedRangeVolumeProfile;
  window.marketRegime = marketRegime;
}


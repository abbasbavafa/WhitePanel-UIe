BIT KING PRO2 - AUDIT BATCH 02
Project: C:\Users\abbas\Desktop\New folder (6)\Bit King pro2
Files found: 37

========== brain\engines.py ==========
# -*- coding: utf-8 -*-
"""ظ…ظˆطھظˆط±ظ‡ط§غŒ طھط­ظ„غŒظ„غŒ ظ…طھط¹ط¯ط¯ â†’ ط±ط£غŒâ€Œع¯غŒط±غŒ ensemble."""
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
    """Higher highs / lower lows ط³ط§ط¯ظ‡."""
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
    score = num / den  # ط­ط¯ظˆط¯ -1..1

    # ط±عکغŒظ…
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

========== brain\lab_engine.py ==========
# -*- coding: utf-8 -*-
"""Lab Analysis â€” ظ¾غŒط´â€Œط¨غŒظ†غŒ ع†ظ†ط¯-ظ…ظˆطھظˆط±ظ‡ ط¯ط± ظ¾ط§غŒطھظˆظ†"""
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

========== brain\meta_gate.py ==========
# -*- coding: utf-8 -*-
"""
meta_gate.py â€” Gate ظ‡ظ…â€Œطھط±ط§ط² ط¨ط§ Meta-Ensemble + Strict Quality ط³ظ…طھ JS

ط±ظˆغŒ ط®ط±ظˆط¬غŒ Brain ط§ط¹ظ…ط§ظ„ ظ…غŒâ€Œط´ظˆط¯ طھط§ ط³غŒع¯ظ†ط§ظ„ ط³ط±ظˆط± ظ‡ظ…ط§ظ† ظپظ„ط³ظپظ‡ fail-closed ط±ط§ ط¯ط§ط´طھظ‡ ط¨ط§ط´ط¯.
"""
from __future__ import annotations
from typing import Any


# ط¢ط³طھط§ظ†ظ‡â€Œظ‡ط§غŒ ط¹ط§ط¯غŒ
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
    payload: ط®ط±ظˆط¬غŒ analyze / multi_tf_analyze / lab-analyze
    strict: ط§ع¯ط± TrueطŒ ط¢ط³طھط§ظ†ظ‡â€Œظ‡ط§غŒ Strict Quality ط§ط¹ظ…ط§ظ„ ظ…غŒâ€Œط´ظˆط¯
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

    # 1) OOS gate (ظ‡ظ…â€Œطھط±ط§ط² Meta JS)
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

    # 3) primary tradable ط§ط² core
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
        sig["reason"] = (prev + f" آ· {gate_tag} blocked: " + "; ".join(reasons)).strip(" آ·")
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

========== js\bots\signal-watch.js ==========
/**
 * js/bots/signal-watch.js
 * Tabdeal Pro Terminal â€” ظ‡ط´ط¯ط§ط± طھط؛غŒغŒط± ط³غŒع¯ظ†ط§ظ„
 */

import { S } from '../core/state.js';
import { toast } from '../core/utils.js';

// â•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گ
// â”€â”€â”€ State Watch â”€â”€â”€
// â•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گ
const SIGWATCH = {
  lastDir: null,          // 'up' | 'dn' | 'neutral'
  pendingDir: null,
  pendingSince: 0,
  countdownTimer: null,
  intervalTimer: null,
  endsAt: 0,
  armed: false,
  testMode: false,        // â­گ ط­ط§ظ„طھ طھط³طھ
  WARN_MS: 2 * 60 * 1000, // غ² ط¯ظ‚غŒظ‚ظ‡
  STABLE_MS: 25 * 1000,   // غ²غµ ط«ط§ظ†غŒظ‡ ظ¾ط§غŒط¯ط§ط±غŒ
  POLL_MS: 12000           // ظ‡ط± غ´ ط«ط§ظ†غŒظ‡ ع†ع©
};

// â•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گ
// â”€â”€â”€ ظ…ط­ط§ط³ط¨ظ‡ ط³غŒع¯ظ†ط§ظ„ ط§ط² ع©ظ†ط¯ظ„â€Œظ‡ط§ â”€â”€â”€
// â•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گ
function sigDirFromCandles() {
  try {
    const data = S.candles;
    if (!data || data.length < 60) return null;

    const closes = data.map(c => c.close);
    const n = closes.length;

    // â”€â”€â”€ Slope ط§ط² غ²غ° ع©ظ†ط¯ظ„ ط¢ط®ط± â”€â”€â”€
    const win = Math.min(20, n);
    const s = closes.slice(-win);
    let sx = 0, sy = 0, sxy = 0, sx2 = 0;
    for (let i = 0; i < win; i++) {
      sx += i; sy += s[i]; sxy += i * s[i]; sx2 += i * i;
    }
    const den = win * sx2 - sx * sx || 1;
    const slope = (win * sxy - sx * sy) / den;
    const slopePct = slope / closes[n - 1];

    // â”€â”€â”€ EMA 21 â”€â”€â”€
    const k21 = 2 / 22;
    let e21 = closes[0];
    for (let i = 1; i < n; i++) e21 = closes[i] * k21 + e21 * (1 - k21);

    // â”€â”€â”€ EMA 55 â”€â”€â”€
    const k55 = 2 / 56;
    let e55 = closes[0];
    for (let i = 1; i < n; i++) e55 = closes[i] * k55 + e55 * (1 - k55);

    // â”€â”€â”€ RSI 14 â”€â”€â”€
    let ag = 0, al = 0;
    for (let i = n - 14; i < n; i++) {
      const ch = closes[i] - closes[i - 1];
      if (ch > 0) ag += ch;
      else al -= ch;
    }
    ag /= 14; al /= 14;
    const rs = al === 0 ? 100 : ag / al;
    const rsi = 100 - 100 / (1 + rs);

    // â”€â”€â”€ طھط±ع©غŒط¨ ط³غŒع¯ظ†ط§ظ„ â”€â”€â”€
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

// â•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گ
// â”€â”€â”€ ظ†ظ…ط§غŒط´ ظ‡ط´ط¯ط§ط± â”€â”€â”€
// â•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گ
function showSigAlert(from, to, msLeft) {
  const el = document.getElementById('sigAlert');
  if (!el) return;

  el.classList.add('show');
  el.classList.remove('flip-up', 'flip-dn');

  if (to === 'up') el.classList.add('flip-up');
  if (to === 'dn') el.classList.add('flip-dn');

  const label = { up: 'طµط¹ظˆط¯غŒ â–²', dn: 'ظ†ط²ظˆظ„غŒ â–¼', neutral: 'ط®ظ†ط«غŒ' }[to] || to;
  const fromL = { up: 'طµط¹ظˆط¯غŒ â–²', dn: 'ظ†ط²ظˆظ„غŒ â–¼', neutral: 'ط®ظ†ط«غŒ' }[from] || from;

  const title = document.getElementById('sigAlertTitle');
  const body = document.getElementById('sigAlertBody');
  const cd = document.getElementById('sigAlertCD');

  if (title) title.textContent = 'âڑ  ط³غŒع¯ظ†ط§ظ„ ط¯ط± ط­ط§ظ„ طھط؛غŒغŒط±';
  if (body) body.textContent = fromL + '  â†’  ' + label;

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

// â•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گ
// â”€â”€â”€ ط´ط±ظˆط¹ ط´ظ…ط§ط±ط´ ظ…ط¹ع©ظˆط³ â”€â”€â”€
// â•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گ
function startSigCountdown(from, to) {
  if (SIGWATCH.armed && SIGWATCH.pendingDir === to) return;

  SIGWATCH.armed = true;
  SIGWATCH.pendingDir = to;
  SIGWATCH.endsAt = Date.now() + SIGWATCH.WARN_MS;

  if (SIGWATCH.countdownTimer) clearInterval(SIGWATCH.countdownTimer);

  const dirLabel = to === 'up' ? 'طµط¹ظˆط¯غŒ' : to === 'dn' ? 'ظ†ط²ظˆظ„غŒ' : 'ط®ظ†ط«غŒ';
  toast('âڑ  ط§ط®ط·ط§ط±: ط³غŒع¯ظ†ط§ظ„ ظ…ظ…ع©ظ† ط§ط³طھ ط¨ظ‡ ' + dirLabel + ' طھط؛غŒغŒط± ع©ظ†ط¯');

  showSigAlert(from, to, SIGWATCH.WARN_MS);

  SIGWATCH.countdownTimer = setInterval(() => {
    const left = SIGWATCH.endsAt - Date.now();

    // â”€â”€â”€ ط²ظ…ط§ظ† طھظ…ظˆظ… ط´ط¯ â†’ طھط§غŒغŒط¯ طھط؛غŒغŒط± â”€â”€â”€
    if (left <= 0) {
      SIGWATCH.lastDir = to;
      SIGWATCH.testMode = false;
      hideSigAlert();

      const finalLabel = to === 'up' ? 'طµط¹ظˆط¯غŒ â–²' : to === 'dn' ? 'ظ†ط²ظˆظ„غŒ â–¼' : 'ط®ظ†ط«غŒ';
      toast('ًں”” ط³غŒع¯ظ†ط§ظ„ طھط؛غŒغŒط± ع©ط±ط¯: ' + finalLabel, to === 'up' ? 'ok' : 'er');
      return;
    }

    // â”€â”€â”€ ع†ع© ط¨ط±ع¯ط´طھ ظپظ‚ط· ط¯ط± ط­ط§ظ„طھ ظˆط§ظ‚ط¹غŒ (ظ†ظ‡ طھط³طھ) â”€â”€â”€
    if (!SIGWATCH.testMode) {
      const now = sigDirFromCandles();
      if (now && now !== to && now === from) {
        hideSigAlert();
        toast('طھط؛غŒغŒط± ط³غŒع¯ظ†ط§ظ„ ظ„ط؛ظˆ ط´ط¯');
        return;
      }
    }

    showSigAlert(from, to, left);
  }, 500);
}

// â•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گ
// â”€â”€â”€ ظ¾ظˆظ„غŒظ†ع¯ â”€â”€â”€
// â•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گ
function pollSignalWatch() {
  if (!S.candles || S.candles.length < 60) return;
  if (SIGWATCH.testMode) return;  // ط¯ط± ط­ط§ظ„طھ طھط³طھطŒ ظ¾ظˆظ„غŒظ†ع¯ ظ†ع©ظ†

  const d = sigDirFromCandles();
  if (!d) return;

  // â”€â”€â”€ ط§ظˆظ„غŒظ† ط§ط¬ط±ط§ â†’ ظپظ‚ط· ط«ط¨طھ â”€â”€â”€
  if (SIGWATCH.lastDir === null) {
    SIGWATCH.lastDir = d;
    return;
  }

  // â”€â”€â”€ ظ‡ظ…ظˆظ† ط¬ظ‡طھ â†’ ظ†ط±ظ…ط§ظ„ â”€â”€â”€
  if (d === SIGWATCH.lastDir) {
    if (!SIGWATCH.armed) SIGWATCH.pendingDir = null;
    return;
  }

  // â”€â”€â”€ neutral ط±ظˆ ظ†ط§ط¯غŒط¯ظ‡ ط¨ع¯غŒط± â”€â”€â”€
  if (d === 'neutral') return;

  // â”€â”€â”€ ط§ط² neutral â†’ ط¬ظ‡طھ ط¬ط¯غŒط¯ â”€â”€â”€
  if (SIGWATCH.lastDir === 'neutral') {
    SIGWATCH.lastDir = d;
    return;
  }

  // â”€â”€â”€ ط¬ظ‡طھ ظ…ط®ط§ظ„ظپ ط´ظ†ط§ط³ط§غŒغŒ ط´ط¯ â”€â”€â”€
  if (SIGWATCH.pendingDir !== d) {
    SIGWATCH.pendingDir = d;
    SIGWATCH.pendingSince = Date.now();
    return;
  }

  // â”€â”€â”€ ظ‡ظ…ظˆظ† ط¬ظ‡طھ pending ط¨ط±ط§غŒ ظ…ط¯طھ ع©ط§ظپغŒ â†’ ط´ط±ظˆط¹ ط´ظ…ط§ط±ط´ â”€â”€â”€
  if (!SIGWATCH.armed && Date.now() - SIGWATCH.pendingSince >= SIGWATCH.STABLE_MS) {
    startSigCountdown(SIGWATCH.lastDir, d);
  }
}

// â•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گ
// â”€â”€â”€ ط´ط±ظˆط¹ / طھظˆظ‚ظپ â”€â”€â”€
// â•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گ
export function startSignalWatch() {
  if (SIGWATCH.intervalTimer) clearInterval(SIGWATCH.intervalTimer);
  SIGWATCH.intervalTimer = setInterval(pollSignalWatch, SIGWATCH.POLL_MS);
  console.log('ًں“، Signal Watch started (poll every ' + (SIGWATCH.POLL_MS / 1000) + 's)');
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

// â•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گ
// â”€â”€â”€ طھط³طھ ط³ط±غŒط¹ â”€â”€â”€
// â•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گ
export function testSigAlert() {
  const current = sigDirFromCandles() || 'up';
  const opposite = current === 'up' ? 'dn' : current === 'dn' ? 'up' : 'up';

  // â­گ ظپط¹ط§ظ„ ع©ط±ط¯ظ† ط­ط§ظ„طھ طھط³طھ (ط¨ط¯ظˆظ† ع†ع© ط¨ط±ع¯ط´طھ + ط¨ط¯ظˆظ† ظ¾ظˆظ„غŒظ†ع¯)
  SIGWATCH.testMode = true;
  SIGWATCH.lastDir = current;
  SIGWATCH.pendingDir = opposite;

  startSigCountdown(current, opposite);
  console.log('ًں§ھ Test Signal Alert started (testMode = true, no cancel check)');
}

// â•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گ
// â”€â”€â”€ طھط²ط±غŒظ‚ ط¨ظ‡ window â”€â”€â”€
// â•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گ
Object.assign(window, {
  startSignalWatch,
  stopSignalWatch,
  testSigAlert
});

========== js\bots\strong-signal-bot.js ==========
/**
 * strong-signal-bot.js â€” ظˆظ‚طھغŒ ط³غŒع¯ظ†ط§ظ„ ظ‚ظˆغŒ ط§ط³طھ ط±ظˆغŒ ع†ط§ط±طھ ظ‡ط´ط¯ط§ط± ظ…غŒâ€Œط¯ظ‡ط¯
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
  el.textContent = msg + '  آ·  ع©ظ„غŒع© = ط¨ط§ط² ع©ط±ط¯ظ† ع†ط§ط±طھ';
  el.style.display = 'block';
  clearTimeout(el._t);
  el._t = setTimeout(function () { el.style.display = 'none'; }, 12000);
}

/**
 * ط§ط² labSignal / unified ظپط±ط§ط®ظˆط§ظ†غŒ ط´ظˆط¯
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
  const pat = (b && b.pattern) ? (' آ· ' + b.pattern) : '';
  const msg = bull
    ? ('ًںڑ€ ط³غŒع¯ظ†ط§ظ„ ظ‚ظˆغŒ طµط¹ظˆط¯غŒ آ· ع©غŒظپغŒطھ ' + conf + '%' + pat + ' آ· ط¨ظ‡ ع†ط§ط±طھ ظ†ع¯ط§ظ‡ ع©ظ†')
    : ('ًں”» ط³غŒع¯ظ†ط§ظ„ ظ‚ظˆغŒ ظ†ط²ظˆظ„غŒ آ· ع©غŒظپغŒطھ ' + conf + '%' + pat + ' آ· ط¨ظ‡ ع†ط§ط±طھ ظ†ع¯ط§ظ‡ ع©ظ†');

  banner(msg, bull);
  try { toast(msg, bull ? 'ok' : 'err'); } catch (e) {}

  // ظ…ط§ط±ع©ط± ط±ظˆغŒ ع†ط§ط±طھ ط§طµظ„غŒ ط§ع¯ط± ظ…ظ…ع©ظ† ط¨ط§ط´ط¯
  try {
    if (S.series && S.candles && S.candles.length) {
      const t = S.candles[S.candles.length - 1].time;
      const markers = (S._strongMarkers || []).filter(m => m.time !== t);
      markers.push({
        time: t,
        position: bull ? 'belowBar' : 'aboveBar',
        color: bull ? '#26a69a' : '#ef5350',
        shape: bull ? 'arrowUp' : 'arrowDown',
        text: bull ? ('طµط¹ظˆط¯ ' + conf + '%') : ('ظ†ط²ظˆظ„ ' + conf + '%')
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

========== js\chart\prediction.js ==========
/**
 * js/chart/prediction.js
 * Tabdeal Pro Terminal â€” ظ…ظˆطھظˆط± ظ¾غŒط´â€Œط¨غŒظ†غŒ ع†ظ†ط¯ط¹ط§ظ…ظ„غŒ
 */

import { S } from '../core/state.js';
import { TF_SEC } from '../config/constants.js';
import { atr, rsi, macdCalc, bollinger, ema } from './indicators.js';
import { fmt } from '../core/utils.js';

// â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€
// ظ‡ط³طھظ‡ ط§ظ…طھغŒط§ط²ط¯ظ‡غŒ ط³غŒع¯ظ†ط§ظ„
// â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€
export function coreSignalScore(data) {
  if (!data || data.length < 40) {
    return { dir: 0, score: 0, atr: 0, rsi: 50, agree: 0, detail: {} };
  }
  const n = data.length;
  const last = data[n - 1];
  const closes = data.map(c => c.close);

  function emaArr(arr, p) {
    const k = 2 / (p + 1);
    const o = [];
    let e = null;
    for (let i = 0; i < arr.length; i++) {
      if (e === null) {
        if (i < p - 1) { o.push(null); continue; }
        let s = 0;
        for (let j = i - p + 1; j <= i; j++) s += arr[j];
        e = s / p;
      } else e = arr[i] * k + e * (1 - k);
      o.push(e);
    }
    return o;
  }

  function linReg(arr, win) {
    const m = Math.min(win, arr.length);
    const s = arr.slice(-m);
    let sx = 0, sy = 0, sxy = 0, sx2 = 0;
    for (let i = 0; i < m; i++) { sx += i; sy += s[i]; sxy += i * s[i]; sx2 += i * i; }
    const den = m * sx2 - sx * sx || 1;
    return { slope: (m * sxy - sx * sy) / den };
  }

  const atrArr = atr(data, 14);
  const lastAtr = atrArr.length ? atrArr[atrArr.length - 1].value : last.close * 0.008;
  const rsiArr = rsi(data, 14);
  const lastRsi = rsiArr.length ? rsiArr[rsiArr.length - 1].value : 50;
  const macd = macdCalc(data);
  const lastMacd = macd.line.length ? macd.line[macd.line.length - 1].value : 0;
  const lastSig  = macd.signal.length ? macd.signal[macd.signal.length - 1].value : 0;

  const e8  = emaArr(closes, 8);
  const e21 = emaArr(closes, 21);
  const e55 = emaArr(closes, 55);
  const le8  = e8[n - 1], le21 = e21[n - 1], le55 = e55[n - 1];

  const bb = bollinger(data, 20, 2);
  const bbMid = bb.mid.length ? bb.mid[bb.mid.length - 1].value : last.close;
  const bbUp  = bb.up.length  ? bb.up[bb.up.length - 1].value  : last.close * 1.01;
  const bbLo  = bb.lo.length  ? bb.lo[bb.lo.length - 1].value  : last.close * 0.99;

  const ret = (k) => {
    const i = n - 1 - k;
    if (i < 0) return 0;
    return (last.close - data[i].close) / data[i].close;
  };
  const mom1 = ret(1), mom3 = ret(3), mom8 = ret(8);
  const lr = linReg(closes, 20);
  const slopePct = lr.slope / (last.close || 1);

  // AR(1)
  const rets = [];
  for (let i = 1; i < n; i++) rets.push((closes[i] - closes[i - 1]) / (closes[i - 1] || 1));
  const rs = rets.slice(-30);
  let mr = 0;
  rs.forEach(r => mr += r);
  mr /= (rs.length || 1);
  let num = 0, den = 0;
  for (let i = 1; i < rs.length; i++) {
    num += (rs[i - 1] - mr) * (rs[i] - mr);
    den += (rs[i - 1] - mr) * (rs[i - 1] - mr);
  }
  const ar1 = den ? Math.max(-0.8, Math.min(0.8, num / den)) : 0;
  const arPred = mr + ar1 * ((rets[rets.length - 1] || 0) - mr);

  let score = 0, wSum = 0;
  function add(w, v) { score += w * v; wSum += w; }
  add(1.6, slopePct > 0.0001 ? 1 : slopePct < -0.0001 ? -1 : 0);
  add(1.4, arPred > 0.00025 ? 1 : arPred < -0.00025 ? -1 : 0);
  add(1.3, mom3 > 0.001 ? 1 : mom3 < -0.001 ? -1 : 0);
  add(1.1, mom8 > 0.003 ? 1 : mom8 < -0.003 ? -1 : 0);
  add(1.4, le8 > le21 ? 1 : -1);
  add(1.1, le21 > le55 ? 1 : -1);
  add(1.0, last.close > le21 ? 1 : -1);
  add(1.1, lastMacd > lastSig ? 1 : -1);
  add(0.9, lastRsi > 55 ? 1 : lastRsi < 45 ? -1 : 0);
  add(0.8, last.close > bbMid ? 1 : -1);
  if (last.close > bbUp || lastRsi > 78) add(1.2, -1);
  if (last.close < bbLo || lastRsi < 22) add(1.2, 1);

  let dirScore = wSum ? score / wSum : 0;
  const h1 = mom1 > 0 ? 1 : mom1 < 0 ? -1 : 0;
  const h3 = mom3 > 0 ? 1 : mom3 < 0 ? -1 : 0;
  const h8 = mom8 > 0 ? 1 : mom8 < 0 ? -1 : 0;
  const agree = ((h1 === h3 ? 1 : 0) + (h3 === h8 ? 1 : 0) + (h1 === h8 ? 1 : 0)) / 3;
  if (agree < 0.34) dirScore *= 0.5;
  else if (agree >= 1) dirScore *= 1.05;
  if (Math.abs(dirScore) < 0.12) dirScore *= 0.4;

  return {
    dir: dirScore > 0.15 ? 1 : dirScore < -0.15 ? -1 : 0,
    score: dirScore,
    atr: lastAtr,
    rsi: lastRsi,
    agree,
    detail: { slopePct, arPred, mom3, mom8, le8, le21, lastMacd, lastSig, bbMid }
  };
}

// â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€
// ظ¾غŒط´â€Œط¨غŒظ†غŒ ظ¾غŒط´ط±ظپطھظ‡
// â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€
export function predictCandlesAdvanced(data, ahead, opts) {
  opts = opts || {};
  if (!data || data.length < 50) {
    return { forecast: [], dir: 'neutral', acc: 50, target: 0, band: [], metrics: {} };
  }
  const last = data[data.length - 1];
  const st = TF_SEC[S.tf] || 900;
  ahead = Math.max(1, Math.min(24, ahead || 8));
  const n = data.length;

  const core = coreSignalScore(data);
  let dirScore = core.score;

  if (opts.forceDir != null) {
    const fd = Number(opts.forceDir);
    if (fd > 0.05) dirScore = Math.max(0.2, Math.abs(dirScore) * 0.35 + Math.min(1, fd) * 0.65);
    else if (fd < -0.05) dirScore = -Math.max(0.2, Math.abs(dirScore) * 0.35 + Math.min(1, -fd) * 0.65);
    else dirScore *= 0.25;
  }
  if (opts.forceScore != null) dirScore = Number(opts.forceScore);

  // ع©ط§ظ„غŒط¨ط±ط§ط³غŒظˆظ† ط§ط² طھط³طھط± (ط§ع¯ط± ظ…ظˆط¬ظˆط¯ ط¨ط§ط´ط¯)
  try {
    const cal = (typeof window !== 'undefined' && (window.__predCal || (window.S && window.S.predCal))) || null;
    if (cal) {
      if (cal.dirBias) dirScore += Number(cal.dirBias) * 8; // طھظ‚ظˆغŒطھ ط§ط«ط± bias ط±ظˆغŒ ط¬ظ‡طھ
      // ط§ع¯ط± ط¯ظ‚طھ طھط§ط±غŒط®غŒ ط¶ط¹غŒظپ ط¨ظˆط¯ظ‡طŒ strength ط±ط§ ع©ظ…غŒ ظ…ط­ط§ظپط¸ظ‡â€Œع©ط§ط± ع©ظ†
      if (cal.samples >= 40 && cal._lastDirAcc != null && cal._lastDirAcc < 0.53) {
        dirScore *= 0.85;
      }
    }
  } catch (eCal) {}
  const dir = dirScore > 0.12 ? 'up' : dirScore < -0.12 ? 'dn' : 'neutral';
  let strength = Math.min(1, Math.abs(dirScore));
  try {
    const cal = (typeof window !== 'undefined' && (window.__predCal || (window.S && window.S.predCal))) || null;
    if (cal && cal.rangeScale != null) {
      // rangeScale ط±ظˆغŒ ATR ظ…ط¤ط«ط± ظ…غŒâ€Œط´ظˆط¯ ظ¾ط§غŒغŒظ†â€Œطھط±
    }
  } catch (e2) {}
  const lastAtr = core.atr || last.close * 0.008;

  // calibration from recent conditional moves
  const sampleRets = [];
  for (let i = 40; i < n - 1; i++) {
    const w = data.slice(0, i + 1);
    const sc = coreSignalScore(w);
    if (Math.abs(sc.score) < 0.12) continue;
    const actual = (data[i + 1].close - data[i].close) / (data[i].close || 1);
    if (sc.score > 0 && actual > 0) sampleRets.push(actual);
    if (sc.score < 0 && actual < 0) sampleRets.push(Math.abs(actual));
  }
  sampleRets.sort((a, b) => a - b);
  const medMove = sampleRets.length
    ? sampleRets[Math.floor(sampleRets.length * 0.5)]
    : lastAtr / last.close * 0.35;

  const stepRet = medMove * strength * 0.55;
  const sign = dir === 'up' ? 1 : dir === 'dn' ? -1 : 0;

  // templates from history
  const rawTemplates = [];
  for (let i = Math.max(1, n - 100); i < n; i++) {
    const c = data[i];
    const tr = c.high - c.low;
    if (tr <= 0) continue;
    rawTemplates.push({
      bull: c.close >= c.open,
      tr,
      body: Math.abs(c.close - c.open),
      up: c.high - Math.max(c.open, c.close),
      dn: Math.min(c.open, c.close) - c.low
    });
  }
  const trs = rawTemplates.map(t => t.tr).sort((a, b) => a - b);
  let medTR0 = trs.length ? trs[Math.floor(trs.length / 2)] : lastAtr;
  try {
    const calR = (typeof window !== 'undefined' && (
      (typeof window.getPredCalibration === 'function' ? window.getPredCalibration() : null)
      || window.__predCal || (window.S && window.S.predCal)
    )) || null;
    if (calR && calR.rangeScale != null && isFinite(+calR.rangeScale)) {
      medTR0 = medTR0 * Math.max(0.55, Math.min(1.45, +calR.rangeScale));
    }
  } catch (eR) {}

  // ظ†ط³ط¨طھ wick ط§ط² ط±عکغŒظ… ط§ط®غŒط± (غ²غ°â€“غ´غ° ع©ظ†ط¯ظ„) + طھظ‚ط§ط±ظ† طھط±ظ†ط¯
  let wickUpMed = 0.35, wickDnMed = 0.35;
  try {
    const win = Math.min(40, Math.max(20, n - 1));
    const ups = [], dns = [];
    let upMoves = 0, dnMoves = 0;
    for (let i = Math.max(1, n - win); i < n; i++) {
      const bar = data[i];
      const bodyTop = Math.max(bar.open, bar.close);
      const bodyBot = Math.min(bar.open, bar.close);
      const rng = Math.max(1e-12, bar.high - bar.low);
      ups.push((bar.high - bodyTop) / rng);
      dns.push((bodyBot - bar.low) / rng);
      if (bar.close >= bar.open) upMoves++; else dnMoves++;
    }
    if (ups.length) {
      ups.sort(function (a, b) { return a - b; });
      dns.sort(function (a, b) { return a - b; });
      wickUpMed = ups[Math.floor(ups.length * 0.5)];
      wickDnMed = dns[Math.floor(dns.length * 0.5)];
      // ط¯ط± طھط±ظ†ط¯ طµط¹ظˆط¯غŒ: wick ظ¾ط§غŒغŒظ† ظ…ط¹ظ…ظˆظ„ط§ظ‹ ع©ظˆطھط§ظ‡â€Œطھط±ط› ظ†ط²ظˆظ„غŒ ط¨ط§ظ„ط¹ع©ط³
      const bullish = upMoves > dnMoves * 1.15;
      const bearish = dnMoves > upMoves * 1.15;
      if (bullish) { wickDnMed *= 0.85; wickUpMed *= 1.05; }
      if (bearish) { wickUpMed *= 0.85; wickDnMed *= 1.05; }
      wickUpMed = Math.max(0.08, Math.min(0.55, wickUpMed));
      wickDnMed = Math.max(0.08, Math.min(0.55, wickDnMed));
    }
  } catch (eW) {}

  let seed = ((last.time || 1) ^ (Math.floor(last.close * 100))) >>> 0;
  function rnd() {
    seed = (seed * 1664525 + 1013904223) >>> 0;
    return seed / 4294967296;
  }

  // ط­ط¬ظ… ظ…غŒط§ظ†ظ‡ ط¨ط±ط§غŒ ظ¾غŒط´â€Œط¨غŒظ†غŒ volume
  let medVol0 = 0;
  try {
    const vols = [];
    for (let i = Math.max(1, n - 40); i < n; i++) {
      const v = data[i].volume != null ? +data[i].volume : (data[i].v != null ? +data[i].v : null);
      if (v != null && v > 0 && isFinite(v)) vols.push(v);
    }
    if (vols.length) {
      vols.sort((a, b) => a - b);
      medVol0 = vols[Math.floor(vols.length / 2)];
    }
    const calV = (typeof window !== 'undefined' && (window.__predCal || (window.S && window.S.predCal))) || null;
    if (calV && calV.volScale != null && isFinite(+calV.volScale)) {
      medVol0 = medVol0 * Math.max(0.4, Math.min(2.2, +calV.volScale));
    }
  } catch (eVol) {}

  const forecast = [];
  const band = [];
  let price = last.close;
  const pAlign = sign === 0 ? 0.5 : (0.58 + 0.28 * strength);

  for (let i = 1; i <= ahead; i++) {
    const wantBull = sign === 0
      ? (rnd() > 0.5)
      : (rnd() < (sign > 0 ? pAlign : (1 - pAlign)));
    let pool = rawTemplates.filter(t => t.bull === wantBull);
    if (pool.length < 2) pool = rawTemplates;
    const tpl = pool[Math.floor(rnd() * pool.length)];

    let tr = tpl.tr;
    if (tr > medTR0 * 2.5) tr = medTR0 * 1.4;
    if (tr < medTR0 * 0.35) tr = medTR0 * 0.7;

    const bodyRatio = tpl.body / tpl.tr;
    const upRatio   = tpl.up / tpl.tr;
    const dnRatio   = tpl.dn / tpl.tr;
    const body = tr * bodyRatio;
    const up   = tr * Math.max(0.08, Math.min(0.70, (typeof wickUpMed === "number" ? wickUpMed * 0.70 + upRatio * 0.30 : upRatio)));
    const dn   = tr * Math.max(0.08, Math.min(0.70, (typeof wickDnMed === "number" ? wickDnMed * 0.70 + dnRatio * 0.30 : dnRatio)));

    const o = price;
    let c = wantBull ? (o + body) : (o - body);

    if (sign !== 0) {
      const bias = sign * medTR0 * 0.08 * strength * Math.exp(-0.04 * (i - 1));
      c += bias;
      if (wantBull && c < o) c = o + body * 0.6;
      if (!wantBull && c > o) c = o - body * 0.6;
    }

    let h = Math.max(o, c) + up;
    let l = Math.min(o, c) - dn;
    try {
      const calHL = (typeof window !== 'undefined' && (
        (typeof window.getPredCalibration === 'function' ? window.getPredCalibration() : null)
        || window.__predCal || (window.S && window.S.predCal)
      )) || null;
      if (calHL) {
        const mid0 = (h + l) / 2;
        const up0 = h - Math.max(o, c);
        const dn0 = Math.min(o, c) - l;
        const hs = Math.max(0.55, Math.min(1.5, +(calHL.highScale || 1)));
        const ls = Math.max(0.55, Math.min(1.5, +(calHL.lowScale || 1)));
        h = Math.max(o, c) + up0 * hs;
        l = Math.min(o, c) - dn0 * ls;
      }
    } catch (eHL) {}
    // FRVP bias: ط§ع¯ط± ط®ط§ط±ط¬ ط§ط² Value Area ط§ط³طھطŒ ع©ظ…غŒ ط¨ظ‡ ط³ظ…طھ POC ط¨ع©ط´
    try {
      const vp = (typeof window !== 'undefined' && window.S && window.S._frvp) ? window.S._frvp : null;
      if (vp && vp.poc > 0 && isFinite(vp.poc)) {
        const poc = +vp.poc;
        const vah = +vp.vah || poc;
        const val = +vp.val || poc;
        if (c > vah) c = c * 0.88 + Math.min(c, vah + (c - vah) * 0.35) * 0.12;
        else if (c < val) c = c * 0.88 + Math.max(c, val - (val - c) * 0.35) * 0.12;
        // ط¬ط°ط¨ ط¶ط¹غŒظپ ط¨ظ‡ POC
        c = c * 0.97 + poc * 0.03;
        // ط¬ظ‡طھ ع©ظ„غŒ ط§ع¯ط± ط¨ط§غŒط§ط³ ط®ط±غŒط¯/ظپط±ظˆط´ ظ‚ظˆغŒ
        if (vp.buySellRatio > 1.15) c = c * 0.995 + Math.max(c, o) * 0.005;
        if (vp.buySellRatio < 0.87) c = c * 0.995 + Math.min(c, o) * 0.005;
      }
    } catch (eFrvp) {}
    h = Math.max(h, o, c);
    l = Math.min(l, o, c);

    if (h - l < medTR0 * 0.4) {
      const mid = (h + l) / 2;
      h = mid + medTR0 * 0.25;
      l = mid - medTR0 * 0.25;
      h = Math.max(h, o, c);
      l = Math.min(l, o, c);
    }

    const t = last.time + i * st;
    // ط­ط¬ظ… ظ¾غŒط´â€Œط¨غŒظ†غŒ: ظ…غŒط§ظ†ظ‡ أ— ط¶ط±غŒط¨ ط¨ط± ط§ط³ط§ط³ ظ‚ط¯ط±طھ ط­ط±ع©طھ ظˆ ظپط§طµظ„ظ‡ ط§ظپظ‚
    let volPred = medVol0 > 0 ? medVol0 * (0.75 + 0.5 * strength) * Math.exp(-0.03 * (i - 1)) : null;
    if (volPred != null) {
      const trRatio = medTR0 > 0 ? (h - l) / medTR0 : 1;
      volPred *= Math.max(0.5, Math.min(1.8, trRatio));
    }
    forecast.push({
      time: t,
      open:  +o.toFixed(8),
      high:  +h.toFixed(8),
      low:   +l.toFixed(8),
      close: +c.toFixed(8),
      volume: volPred != null ? +volPred.toFixed(4) : undefined
    });
    band.push({ time: t, up: h + medTR0 * 0.15, dn: l - medTR0 * 0.15 });
    price = c;
  }

  // Walk-forward accuracy (honest)
  let hits = 0, total = 0;
  const btStart = Math.max(45, n - 90);
  for (let i = btStart; i < n - 1; i++) {
    const sc = coreSignalScore(data.slice(0, i + 1));
    if (Math.abs(sc.score) < 0.14) continue;
    const predUp = sc.score > 0;
    const actual = data[i + 1].close > data[i].close;
    total++;
    if (predUp === actual) hits++;
  }
  const dirAcc = total ? Math.round((hits / total) * 100) : 50;

  let highHits = 0, lowHits = 0, hl = 0;
  for (let i = btStart; i < n - 1; i++) {
    const a = atr(data.slice(0, i + 1), 14);
    const la = a.length ? a[a.length - 1].value : data[i].close * 0.01;
    hl++;
    if (data[i + 1].high <= data[i].close + la * 0.9) highHits++;
    if (data[i + 1].low  >= data[i].close - la * 0.9) lowHits++;
  }
  const highAcc = hl ? Math.round(highHits / hl * 100) : 50;
  const lowAcc  = hl ? Math.round(lowHits  / hl * 100) : 50;
  let acc = Math.round(dirAcc * 0.55 + highAcc * 0.225 + lowAcc * 0.225);
  acc = Math.max(42, Math.min(dirAcc >= 55 ? 72 : 68, acc));

  return {
    forecast, band, dir, acc,
    target: forecast.length ? forecast[forecast.length - 1].close : last.close,
    metrics: {
      dirAcc, highAcc, lowAcc, samples: total,
      atr: lastAtr, rsi: core.rsi,
      dirScore: +dirScore.toFixed(3),
      strength: +strength.toFixed(3),
      agree: +core.agree.toFixed(2),
      medMove: +medMove.toFixed(6),
      stepRet: +stepRet.toFixed(6),
      method: 'signal-first-aligned-v4'
    }
  };
}

// â”€â”€â”€ Wrapper ط¨ط±ط§غŒ ط³ط§ط²ع¯ط§ط±غŒ â”€â”€â”€
export function predictCandles(data, ahead) {
  const r = predictCandlesAdvanced(data, ahead || 12);
  return {
    forecast: r.forecast || [],
    dir: r.dir,
    acc: r.acc,
    slope: r.metrics && r.metrics.dirScore,
    n: (r.forecast || []).length,
    note: r.metrics && r.metrics.method
  };
}
if (typeof window !== 'undefined') {
  window.predictCandlesAdvanced = predictCandlesAdvanced;
}


/**
 * ظ…ظ†ط¨ط¹ ظˆط§ط­ط¯ ظ¾غŒط´â€Œط¨غŒظ†غŒ ط¨ط±ط§غŒ Lab + ظپظˆع©ظˆط³ + طھط³طھط±
 */
export function getSharedForecast(data, ahead, opts) {
  opts = opts || {};
  const n = Math.max(1, Math.min(24, ahead || 12));
  try {
    const r = predictCandlesAdvanced(data, n, opts);
    const fc = (r && Array.isArray(r.forecast)) ? r.forecast : [];
    return {
      forecast: fc.map(function (c) {
        return {
          time: Math.floor(+c.time),
          open: +c.open,
          high: Math.max(+c.high, +c.open, +c.close),
          low: Math.min(+c.low, +c.open, +c.close),
          close: +c.close,
          volume: c.volume != null ? +c.volume : undefined
        };
      }),
      dir: r && r.dir,
      metrics: r && r.metrics
    };
  } catch (e) {
    return { forecast: [], dir: 'neutral', metrics: {} };
  }
}

if (typeof window !== 'undefined') {
  window.getSharedForecast = getSharedForecast;
}

========== js\lab\advanced-veto-engine.js ==========
/**
 * js/lab/advanced-veto-engine.js
 * ظ„ط§غŒظ‡ ظˆطھظˆ ظ¾غŒط´ط±ظپطھظ‡ â€” ط­ط§ظ„طھ HARD ط¨ط±ط§غŒ ظ…ط­ط§ظپط¸طھ ع©ط§ظ…ظ„
 * window.VETO_SOFT = false (HARD) | true ط¨ط±ط§غŒ ط­ط§ظ„طھ ظ†ط±ظ…
 */
import { S } from '../core/state.js';

const API_URL = 'http://127.0.0.1:5001';
const TIMEOUT_MS = 12000;

function softMode() {
  try {
    // ظ¾غŒط´â€Œظپط±ط¶ SOFT طھط§ ط³غŒع¯ظ†ط§ظ„â€Œظ‡ط§ ظ‚ط§ط·غŒ ظˆ conf ط³ظ‚ظˆط· ظ†ع©ظ†ط¯
    // ط¨ط±ط§غŒ HARD: window.VETO_SOFT = false
    if (typeof window !== 'undefined' && window.VETO_SOFT === false) return false;
  } catch (e) {}
  return true;
}

export async function fetchAdvancedMetrics() {
  try {
    const controller = new AbortController();
    const timeoutId = setTimeout(() => controller.abort(), TIMEOUT_MS);
    const url = `${API_URL}/advanced-metrics?symbol=${S.symbol || 'BTCUSDT'}`;
    const response = await fetch(url, { signal: controller.signal });
    clearTimeout(timeoutId);
    if (!response.ok) throw new Error(`HTTP ${response.status}`);
    return await response.json();
  } catch (e) {
    // ط³ط±ظˆط± ط®ط§ظ…ظˆط´ = ط¨ط¯ظˆظ† ظˆطھظˆ (ط³غŒع¯ظ†ط§ظ„ Lab ط³ط§ظ„ظ… ط¨ظ…ط§ظ†ط¯)
    return { ok: false };
  }
}

function isBuySignal(sig) {
  return sig === 'BUY' || sig === 'STRONG_BUY';
}
function isSellSignal(sig) {
  return sig === 'SELL' || sig === 'STRONG_SELL';
}

export function applyVetoRules(signal, metrics) {
  if (!metrics || !metrics.ok) return signal;

  const soft = softMode();
  let modified = { ...signal };
  let vetoReason = [];
  const { regime, correlation_eth, ob_imbalance } = metrics;
  const currentSig = modified.signal || modified.state || 'HOLD';
  const conf0 = +(modified.confidence || 50);

  // غ±) HMM â€” ط¯ط± HARDطŒ ظ‡ط± طھط¹ط§ط±ط¶غŒ ط±ط§ HOLD ع©ظ†
  if (isBuySignal(currentSig) && regime === 'trending_bearish') {
    if (soft) {
      modified.confidence = Math.max(20, conf0 - 18);
      vetoReason.push('HMM soft: bearish regime آ· confâ†“');
    } else {
      modified.signal = 'HOLD';
      modified.state = 'NO_TRADE';
      vetoReason.push('HMM: ط¨ط§ط²ط§ط± ظ†ط²ظˆظ„غŒ ط§ط³طھ');
    }
  } else if (isSellSignal(currentSig) && regime === 'trending_bullish') {
    if (soft) {
      modified.confidence = Math.max(20, conf0 - 18);
      vetoReason.push('HMM soft: bullish regime آ· confâ†“');
    } else {
      modified.signal = 'HOLD';
      modified.state = 'NO_TRADE';
      vetoReason.push('HMM: ط¨ط§ط²ط§ط± طµط¹ظˆط¯غŒ ط§ط³طھ');
    }
  } else if (regime === 'choppy_range' && (isBuySignal(currentSig) || isSellSignal(currentSig))) {
    // ًں†• ط¯ط± HARDطŒ ط±ظ†ط¬ ظ‡ظ… HOLD ظ…غŒâ€Œع©ظ†ط¯
    if (soft) {
      modified.confidence = Math.max(25, (modified.confidence || conf0) - 10);
      vetoReason.push('HMM soft: range آ· confâ†“');
    } else {
      modified.signal = 'HOLD';
      modified.state = 'NO_TRADE';
      vetoReason.push('HMM: ط¨ط§ط²ط§ط± ط±ظ†ط¬ ط§ط³طھ');
    }
  }

  // غ²) ظ‡ظ…ط¨ط³طھع¯غŒ ETH
  if (typeof correlation_eth === 'number' && correlation_eth < -0.5 && isBuySignal(currentSig)) {
    if (soft) {
      modified.confidence = Math.max(0, (modified.confidence || 0) - 12);
      vetoReason.push('ETH corr soft');
    } else {
      modified.confidence = Math.max(0, (modified.confidence || 0) - 15);
      vetoReason.push('ETH corr: ظ‡ظ…ط¨ط³طھع¯غŒ ظ…ظ†ظپغŒ ط´ط¯غŒط¯');
    }
  }

  // غ³) ط§ظˆط±ط¯ط±ط¨ظˆع© â€” ط¯ط± HARDطŒ طھط¹ط§ط±ط¶ ط´ط¯غŒط¯ ط±ط§ HOLD ع©ظ†
  const ob = +(ob_imbalance || 0);
  if (isBuySignal(currentSig) && ob < -0.65) {
    if (soft) {
      modified.confidence = Math.max(15, (modified.confidence || 0) - 20);
      vetoReason.push('OB soft: ظپط´ط§ط± ظپط±ظˆط´');
    } else {
      modified.signal = 'HOLD';
      modified.state = 'NO_TRADE';
      vetoReason.push('ط§ظˆط±ط¯ط±ط¨ظˆع©: ظپط´ط§ط± ظپط±ظˆط´ ط´ط¯غŒط¯');
    }
  } else if (isSellSignal(currentSig) && ob > 0.65) {
    if (soft) {
      modified.confidence = Math.max(15, (modified.confidence || 0) - 20);
      vetoReason.push('OB soft: ظپط´ط§ط± ط®ط±غŒط¯');
    } else {
      modified.signal = 'HOLD';
      modified.state = 'NO_TRADE';
      vetoReason.push('ط§ظˆط±ط¯ط±ط¨ظˆع©: ظپط´ط§ط± ط®ط±غŒط¯ ط´ط¯غŒط¯');
    }
  }

  if (vetoReason.length) {
    modified.vetoed = modified.signal === 'HOLD' || modified.state === 'NO_TRADE';
    modified.vetoSoft = soft;
    modified.vetoReasons = vetoReason;
    modified.reason = (modified.reason || '') + ' | Veto: ' + vetoReason.join(' + ');
    console.log('[VETO] Applied آ· soft=' + soft + ' آ· reasons:', vetoReason);
  }
  return modified;
}

if (typeof window !== 'undefined') {
  window.fetchAdvancedMetrics = fetchAdvancedMetrics;
  window.applyVetoRules = applyVetoRules;
  window.VETO_SOFT = false;  // ًں†• SOFT mode default
  console.log('[VETO] Advanced Veto Engine loaded آ· SOFT mode default');
}

========== js\lab\bayesian-veto-engine.js ==========
/**
 * js/lab/bayesian-veto-engine.js
 * ظˆطھظˆغŒ ط¨غŒط²غŒ ظ†ط±ظ… â€” طھط؛غŒغŒط± ط±عکغŒظ… ط¯غŒع¯ط± ظ‡ظ…غŒط´ظ‡ HOLD ظ†ظ…غŒâ€Œع©ظ†ط¯
 */
import { S } from '../core/state.js';

const API_URL = 'http://127.0.0.1:5001';
const TIMEOUT_MS = 12000;

function softMode() {
  try {
    if (typeof window !== 'undefined' && window.VETO_SOFT === false) return false;
  } catch (e) {}
  return true;
}

export async function fetchBayesianRegime() {
  try {
    const controller = new AbortController();
    const timeoutId = setTimeout(() => controller.abort(), TIMEOUT_MS);
    const response = await fetch(`${API_URL}/bayesian-regime?symbol=${S.symbol || 'BTCUSDT'}`, {
      signal: controller.signal
    });
    clearTimeout(timeoutId);
    if (!response.ok) throw new Error(`HTTP ${response.status}`);
    return await response.json();
  } catch (e) {
    return { ok: false };
  }
}

export function applyBayesianVeto(signal, regimeData) {
  if (!regimeData || !regimeData.ok) return signal;

  const soft = softMode();
  let modified = { ...signal };
  let vetoReasons = [];
  const { regime, uncertainty, change_probability } = regimeData;
  const cp = +(change_probability || 0);
  const unc = +(uncertainty || 0);
  const conf0 = +(modified.confidence || 50);

  // طھط؛غŒغŒط± ط±عکغŒظ… ظ…ط­طھظ…ظ„: ظپظ‚ط· confâ†“ ظ…ع¯ط± ط­ط§ظ„طھ ط³ط®طھ ظˆ cp ط®غŒظ„غŒ ط¨ط§ظ„ط§
  if (cp > 0.75) {
    if (soft) {
      modified.confidence = Math.max(20, conf0 - 15);
      vetoReasons.push('طھط؛غŒغŒط± ط±عکغŒظ… ظ…ط­طھظ…ظ„ آ· confâ†“');
    } else if (cp > 0.85) {
      modified.signal = 'HOLD';
      vetoReasons.push(`ط§ط­طھظ…ط§ظ„ طھط؛غŒغŒط± ط±عکغŒظ… ط¨ط§ظ„ط§ (${(cp * 100).toFixed(0)}%)`);
    }
  }

  if (regime === 'bearish' && (modified.signal === 'BUY' || modified.signal === 'STRONG_BUY')) {
    if (soft) modified.confidence = Math.max(22, (modified.confidence || conf0) - 12);
    else modified.signal = 'HOLD';
    vetoReasons.push(soft ? 'ط±عکغŒظ… ظ†ط²ظˆظ„غŒ soft' : 'ط±عکغŒظ… ظ†ط²ظˆظ„غŒ - ط®ط±غŒط¯ ظ„ط؛ظˆ');
  }
  if (regime === 'bullish' && (modified.signal === 'SELL' || modified.signal === 'STRONG_SELL')) {
    if (soft) modified.confidence = Math.max(22, (modified.confidence || conf0) - 12);
    else modified.signal = 'HOLD';
    vetoReasons.push(soft ? 'ط±عکغŒظ… طµط¹ظˆط¯غŒ soft' : 'ط±عکغŒظ… طµط¹ظˆط¯غŒ - ظپط±ظˆط´ ظ„ط؛ظˆ');
  }

  if (unc > 0.55 && modified.signal !== 'HOLD') {
    modified.confidence = Math.max(0, (modified.confidence || 0) - 8);
    vetoReasons.push('ط¹ط¯ظ… ظ‚ط·ط¹غŒطھ');
  }

  if (vetoReasons.length) {
    modified.bayesianVetoed = !soft && modified.signal === 'HOLD';
    modified.bayesianVetoReasons = vetoReasons;
    modified.reason = (modified.reason || '') + ' | Bayesian: ' + vetoReasons.join(' + ');
  }
  return modified;
}

if (typeof window !== 'undefined') {
  window.fetchBayesianRegime = fetchBayesianRegime;
  window.applyBayesianVeto = applyBayesianVeto;
  console.log('[BAYES] Bayesian Veto Engine loaded آ· SOFT');
}

========== js\lab\bookt-engine.js ==========
/**
 * bookt-engine.js â€” ظ…ظˆطھظˆط± ط¯ظ‚طھâ€Œظ…ط­ظˆط± ط§ط² طھط¬ط±ط¨ظ‡ ظˆط§ظ‚ط¹غŒ ط±ط¨ط§طھ
 * ط§طµظ„: ع©غŒظپغŒطھ > طھط¹ط¯ط§ط¯ | ط³غŒع¯ظ†ط§ظ„ ط²ظˆط¯ ظپظ‚ط· ظˆظ‚طھغŒ ط´ظˆط§ظ‡ط¯ طھط§ط±غŒط®غŒ ظ‚ظˆغŒ ط§ط³طھ
 */
// ResearchWorker ط§ط®طھغŒط§ط±غŒ â€” ط¬ظ„ظˆع¯غŒط±غŒ ط§ط² import ط¯ط§غŒط±ظ‡â€Œط§غŒ

function atr(data, n) {
  n = Math.min(n || 14, data.length - 1);
  if (n < 1) return 0;
  let s = 0;
  for (let i = data.length - n; i < data.length; i++) {
    const c = data[i], p = data[i - 1] || c;
    s += Math.max(c.high - c.low, Math.abs(c.high - p.close), Math.abs(c.low - p.close));
  }
  return s / n;
}

function ema(vals, p) {
  if (!vals.length) return [];
  const k = 2 / (p + 1);
  const out = [vals[0]];
  for (let i = 1; i < vals.length; i++) out.push(vals[i] * k + out[i - 1] * (1 - k));
  return out;
}

function rsi(closes, p) {
  p = p || 14;
  if (closes.length < p + 1) return 50;
  let g = 0, l = 0;
  for (let i = closes.length - p; i < closes.length; i++) {
    const d = closes[i] - closes[i - 1];
    if (d >= 0) g += d; else l -= d;
  }
  if (l < 1e-12) return 100;
  return 100 - 100 / (1 + g / l);
}

function macdHist(closes) {
  if (closes.length < 35) return 0;
  const e12 = ema(closes, 12);
  const e26 = ema(closes, 26);
  const macd = e12.map((v, i) => v - e26[i]);
  const sig = ema(macd, 9);
  return macd[macd.length - 1] - sig[sig.length - 1];
}

function body(x) { return Math.abs(x.close - x.open); }
function range(x) { return Math.max(1e-12, x.high - x.low); }
function isBull(x) { return x.close > x.open; }
function isBear(x) { return x.close < x.open; }

/**
 * طھط´ط®غŒطµ ط§ظ„ع¯ظˆ â€” ع©ط§ظ…ظ„ + ط¯ط± ط­ط§ظ„ ط´ع©ظ„â€Œع¯غŒط±غŒ (ط¨ط±ط§غŒ ط³غŒع¯ظ†ط§ظ„ ط²ظˆط¯طھط± ط¨ط§ ظ‡ظ…ط§ظ† ط¯ظ‚طھ)
 * early=true غŒط¹ظ†غŒ ع©ظ†ط¯ظ„ ط¢ط®ط± ظ‡ظ†ظˆط² ط¨ط³طھظ‡ ظ†ط´ط¯ظ‡ ظˆظ„غŒ ط³ط§ط®طھط§ط± غ¸غ°ظھ ط´ع©ظ„ ع¯ط±ظپطھظ‡
 */
export function detectPattern(data, opts) {
  opts = opts || {};
  if (!data || data.length < 3) return { name: '', strength: 0, early: false };
  const a = data[data.length - 3];
  const b = data[data.length - 2];
  const c = data[data.length - 1];

  // Engulfing ع©ط§ظ…ظ„
  if (isBear(c) && isBull(b) && c.open >= b.close && c.close <= b.open && body(c) > body(b) * 0.95)
    return { name: 'BearEngulf', strength: 0.9, early: false };
  if (isBull(c) && isBear(b) && c.open <= b.close && c.close >= b.open && body(c) > body(b) * 0.95)
    return { name: 'BullEngulf', strength: 0.9, early: false };

  // Engulfing ط²ظˆط¯ (ط¨ط¯ظ†ظ‡ ط§ط² ظ†طµظپ ع¯ط°ط´طھظ‡)
  if (isBull(b) && c.open >= b.close * 0.999 && c.close < b.open && body(c) > body(b) * 0.55)
    return { name: 'BearEngulf', strength: 0.65, early: true };
  if (isBear(b) && c.open <= b.close * 1.001 && c.close > b.open && body(c) > body(b) * 0.55)
    return { name: 'BullEngulf', strength: 0.65, early: true };

  // Morning / Evening Star ع©ط§ظ…ظ„
  if (isBear(a) && body(b) / range(b) < 0.35 && isBull(c) && c.close > (a.open + a.close) / 2)
    return { name: 'MorningStar', strength: 0.95, early: false };
  if (isBull(a) && body(b) / range(b) < 0.35 && isBear(c) && c.close < (a.open + a.close) / 2)
    return { name: 'EveningStar', strength: 0.95, early: false };

  // Star ط²ظˆط¯: ط¨ط¹ط¯ ط§ط² ع©ظ†ط¯ظ„ ظ…غŒط§ظ†غŒ ع©ظˆع†ع©طŒ ع©ظ†ط¯ظ„ ط³ظˆظ… ظ‡ظ…â€Œط¬ظ‡طھ ط´ط±ظˆط¹ ط´ط¯ظ‡
  if (isBear(a) && body(b) / range(b) < 0.35 && isBull(c) && c.close > b.close)
    return { name: 'MorningStar', strength: 0.7, early: true };
  if (isBull(a) && body(b) / range(b) < 0.35 && isBear(c) && c.close < b.close)
    return { name: 'EveningStar', strength: 0.7, early: true };

  // Hammer / ShootingStar
  const upper = c.high - Math.max(c.open, c.close);
  const lower = Math.min(c.open, c.close) - c.low;
  if (lower > body(c) * 2.0 && upper < body(c) * 0.45 && body(c) / range(c) > 0.08)
    return { name: 'Hammer', strength: 0.75, early: false };
  if (upper > body(c) * 2.0 && lower < body(c) * 0.45 && body(c) / range(c) > 0.08)
    return { name: 'ShootingStar', strength: 0.75, early: false };

  if (body(c) / range(c) < 0.22)
    return { name: 'HighWave', strength: 0.4, early: false };

  return { name: '', strength: 0, early: false };
}

export function detectRegime(data) {
  if (!data || data.length < 40) return 'range';
  const closes = data.map(d => d.close);
  const last = closes[closes.length - 1];
  const past = closes[closes.length - 30];
  const drift = Math.abs(last - past) / past;
  const a = atr(data, 14);
  const aLong = atr(data, 40);
  if (a > aLong * 1.45) return 'high_vol';
  if (drift > 0.028) return 'trend';
  return 'range';
}

/** طھط¬ط±ط¨ظ‡ bookt ط§ط² Worker غŒط§ ع©ط´ ط³ط±ط§ط³ط±غŒ */
function getBooktExperience() {
  try {
    if (typeof window !== 'undefined') {
      if (window.ResearchWorker && window.ResearchWorker.bookt) return window.ResearchWorker.bookt;
      if (window.__booktExp) return window.__booktExp;
    }
  } catch (e) {}
  return null;
}

/** ظˆط²ظ† طھط§ط±غŒط®غŒ ط§ظ„ع¯ظˆ ط§ط² bookt-experience (ظ†ظ‡ ط­ط¯ط³) */
function patternHistoricalEdge(patName) {
  const exp = getBooktExperience();
  const fallback = {
    EveningStar: { bias: -1, edge: 0.60, n: 20 },   // 12/20 trade shortish
    MorningStar: { bias: +1, edge: 0.58, n: 19 },
    BearEngulf: { bias: -1, edge: 0.29, n: 7 },
    BullEngulf: { bias: +1, edge: 0.40, n: 5 },
    Hammer: { bias: +1, edge: 0.50, n: 4 },
    ShootingStar: { bias: -1, edge: 0.40, n: 1 },
    HighWave: { bias: 0, edge: 0.25, n: 475 }
  };
  if (exp && exp.patterns && exp.patterns[patName]) {
    const p = exp.patterns[patName];
    const bias = p.hint === 'bullish_bias' ? 1 : p.hint === 'bearish_bias' ? -1 : (p.long_bias || 0);
    const trade = 1 - (p.avoid_pct || 0.5);
    return { bias: Math.sign(bias) || Math.sign(p.long_bias || 0), edge: Math.max(0.2, trade), n: p.n || 0, long_bias: p.long_bias || 0 };
  }
  return fallback[patName] || { bias: 0, edge: 0.3, n: 0 };
}

/**
 * ط§ظ…طھغŒط§ط² ع†ظ†ط¯ط¹ط§ظ…ظ„غŒ â€” ظ‡ظ…â€Œطھط±ط§ط² ط¨ط§ طھظˆط²غŒط¹ ظˆط§ظ‚ط¹غŒ bookt
 * طھط£غŒغŒط¯ ط­ط¬ظ… + ط´طھط§ط¨ ط¨ط±ط§غŒ ط¯ظ‚طھ ط¨ط§ظ„ط§طھط±
 */
export function booktScore(data) {
  if (!data || data.length < 30) {
    return { score: 0, components: {}, pattern: '', patternMeta: null, regime: 'range', confirms: 0 };
  }
  const closes = data.map(d => d.close);
  const vols = data.map(d => +(d.volume || 0));
  const last = data[data.length - 1];
  const a = atr(data, 14) || last.close * 0.005;
  const patMeta = detectPattern(data);
  const pattern = patMeta.name || '';
  const regime = detectRegime(data);

  let score = 0;
  const components = {};
  let confirms = 0; // طھط¹ط¯ط§ط¯ طھط£غŒغŒط¯ ظ…ط³طھظ‚ظ„

  // 1) Momentum ع†ظ†ط¯ ط§ظپظ‚ (ظ‡ظ…â€Œط±ط§ط³طھط§غŒغŒ = ط¯ظ‚طھ)
  const mom3 = (closes[closes.length - 1] - closes[closes.length - 4]) / a;
  const mom8 = (closes[closes.length - 1] - closes[closes.length - 9]) / a;
  const mom15 = (closes[closes.length - 1] - closes[closes.length - 16]) / a;
  let momS = 0;
  if (Math.sign(mom3) === Math.sign(mom8) && Math.sign(mom8) === Math.sign(mom15) && Math.abs(mom8) > 0.15) {
    momS = Math.max(-1.3, Math.min(1.3, mom8 * 0.5 + mom3 * 0.25));
    confirms++;
  } else {
    momS = Math.max(-0.7, Math.min(0.7, mom8 * 0.35));
  }
  score += momS;
  components.mom = +momS.toFixed(3);

  // 2) RSI â€” ط¯ط± range ط¨ط§ط²ع¯ط´طھ ط¨ظ‡ ظ…غŒط§ظ†ع¯غŒظ†ط› ط¯ط± trend ط¯ظ†ط¨ط§ظ„â€Œع©ظ†ظ†ط¯ظ‡ (ط§ط² طھط¬ط±ط¨ظ‡ regime)
  const r = rsi(closes, 14);
  let rsiS = 0;
  if (regime === 'range' || regime === 'high_vol') {
    if (r < 28) { rsiS = 1.0; confirms++; }
    else if (r > 72) { rsiS = -1.0; confirms++; }
    else if (r < 38) rsiS = 0.4;
    else if (r > 62) rsiS = -0.4;
  } else {
    if (r > 58 && mom8 > 0) { rsiS = 0.55; confirms++; }
    else if (r < 42 && mom8 < 0) { rsiS = -0.55; confirms++; }
  }
  score += rsiS;
  components.rsi = +rsiS.toFixed(3);

  // 3) MACD hist + ط´طھط§ط¨ (ط²ظˆط¯طھط± ط§ط² ع©ط±ط§ط³ ع©ط§ظ…ظ„)
  const mh = macdHist(closes);
  const closes2 = closes.slice(0, -1);
  const mhPrev = closes2.length >= 35 ? macdHist(closes2) : 0;
  const accel = mh - mhPrev;
  let mhS = Math.max(-0.95, Math.min(0.95, (mh / a) * 7));
  if (Math.sign(mh) === Math.sign(accel) && Math.abs(accel) > a * 0.02) {
    mhS *= 1.25;
    confirms++;
  }
  score += mhS;
  components.macd = +mhS.toFixed(3);

  // 4) ط§ظ„ع¯ظˆ ط¨ط§ ظˆط²ظ† طھط§ط±غŒط®غŒ ظˆط§ظ‚ط¹غŒ bookt
  let patS = 0;
  if (pattern) {
    const hist = patternHistoricalEdge(pattern);
    const base = hist.bias * (0.7 + hist.edge * 0.9) * (patMeta.strength || 0.7);
    // ظپظ‚ط· ط§ظ„ع¯ظˆظ‡ط§غŒغŒ ط¨ط§ ط³ط§ط¨ظ‚ظ‡ ظ…ط¹ط§ظ…ظ„ظ‡ ظˆط§ظ‚ط¹غŒ ط¯ط± ط¯ط§ط¯ظ‡
    if (hist.n >= 4 && hist.edge >= 0.35) {
      patS = base * (patMeta.early ? 0.85 : 1.0);
      if (hist.edge >= 0.55) confirms++;
    } else if (hist.n >= 4) {
      patS = base * 0.45; // ط¶ط¹غŒظپâ€Œطھط± â€” ط¯ظ‚طھ ظ…ظ‡ظ… ط§ط³طھ
    }
    if (hist.long_bias) patS += hist.long_bias * 0.5;
  }
  score += patS;
  components.pattern = +patS.toFixed(3);

  // 5) ط­ط¬ظ…: طھط£غŒغŒط¯ ط­ط±ع©طھ (ط¨ط¯ظˆظ† ط­ط¬ظ… = ط¯ظ‚طھ ظ¾ط§غŒغŒظ†)
  const volSma = vols.slice(-20).reduce((s, v) => s + v, 0) / 20 || 1;
  const volRatio = vols[vols.length - 1] / volSma;
  let volS = 0;
  if (volRatio > 1.25 && Math.abs(mom3) > 0.1) {
    volS = 0.35 * Math.sign(mom3 || score || 1);
    confirms++;
  } else if (volRatio < 0.7) {
    volS = -0.15 * Math.sign(score || 1); // ط­ط±ع©طھ ع©ظ…â€Œط­ط¬ظ… ظ…ط´ع©ظˆع©
  }
  score += volS;
  components.vol = +volS.toFixed(3);

  // 6) ط±عکغŒظ…
  let regS = 0;
  if (regime === 'range') regS = -0.12 * Math.sign(score || 1);
  if (regime === 'trend') regS = 0.28 * Math.sign(momS || score || 1);
  if (regime === 'high_vol') regS = -0.18;
  score += regS;
  components.regime = +regS.toFixed(3);

  // 7) CLV
  const clv = ((last.close - last.low) - (last.high - last.close)) / range(last);
  score += clv * 0.3;
  components.clv = +(clv * 0.3).toFixed(3);

  // 8) ظ‡ظ…â€Œط±ط§ط³طھط§غŒغŒ EMA
  const e8 = ema(closes.slice(-60), 8);
  const e21 = ema(closes.slice(-80), 21);
  const align = (e8[e8.length - 1] > e21[e21.length - 1]) ? 0.35 : -0.35;
  if (Math.sign(align) === Math.sign(mom8)) confirms++;
  score += align * (Math.sign(align) === Math.sign(mom8) ? 1.1 : 0.5);
  components.ema = +align.toFixed(3);

  return {
    score: +score.toFixed(4),
    components,
    pattern,
    patternMeta: patMeta,
    regime,
    rsi: +r.toFixed(1),
    atr: a,
    confirms,
    volRatio: +volRatio.toFixed(2)
  };
}

/**
 * طھطµظ…غŒظ… ط¯ظ‚طھâ€Œظ…ط­ظˆط± â€” ط¢ط³طھط§ظ†ظ‡â€Œظ‡ط§ ط§ط² طھظˆط²غŒط¹ ظˆط§ظ‚ط¹غŒ STRONG ط¯ط± CSV (|score|>=2)
 * ط³غŒع¯ظ†ط§ظ„ ط²ظˆط¯ ظپظ‚ط· ط¨ط§ confirms>=2 ظˆ ط§ظ„ع¯ظˆغŒ ط¨ط§ edge طھط§ط±غŒط®غŒ
 */
export function booktDecide(data, opts) {
  let _polTrend = 0;
  try {
    const p = (window.getResearchPolicy && window.getResearchPolicy()) || window.__rwPolicy || {};
    _polTrend = p.trendBias || 0;
  } catch (e) {}

  opts = opts || {};
  const tf = String(opts.tf || (typeof window !== 'undefined' && window.S && window.S.tf) || '15m');
  const raw = booktScore(data);
  let score = raw.score;
  const confirms = raw.confirms || 0;

  const a = raw.atr || 1;
  const last = data[data.length - 1];
  const pred_dir = Math.max(-0.012, Math.min(0.012, (score / 3.5) * (a / last.close)));
  const pred_range = Math.max(0.004, Math.min(0.014, (a / last.close) * (1.05 + Math.min(0.3, confirms * 0.05))));

  // ط¢ط³طھط§ظ†ظ‡â€Œظ‡ط§: ظ¾غŒط´â€Œظپط±ط¶ ط§ط² CSVط› ط§ع¯ط± ع©ط§ظ„غŒط¨ط±ط§ط³غŒظˆظ† BTC ط°ط®غŒط±ظ‡ ط´ط¯ظ‡ ط¬ط§غŒع¯ط²غŒظ† ظ…غŒâ€Œط´ظˆط¯
  const cal = (typeof window !== 'undefined' && window.__booktThresholds) || {};
  const thStrong = cal.thStrong != null ? cal.thStrong : 2.0;
  const thNormal = cal.thNormal != null ? cal.thNormal : 1.25;
  const earlyOk = raw.patternMeta && raw.patternMeta.early && raw.patternMeta.strength >= 0.65 && confirms >= 2;

  let decision = 'AVOID';
  let signal = 0;
  let size = 0;
  let reason = 'weak';

  if (score >= thStrong && confirms >= 1) {
    decision = 'STRONG_LONG'; signal = 1;
    size = Math.min(1.5, 0.9 + (score - thStrong) * 0.2 + confirms * 0.05);
    reason = 'strong+confirm';
  } else if (score <= -thStrong && confirms >= 1) {
    decision = 'STRONG_SHORT'; signal = -1;
    size = -Math.min(1.5, 0.9 + (Math.abs(score) - thStrong) * 0.2 + confirms * 0.05);
    reason = 'strong+confirm';
  } else if (score >= thNormal && confirms >= 2) {
    decision = 'LONG'; signal = 0.5;
    size = Math.min(0.8, 0.5 + (score - thNormal) * 0.25);
    reason = 'confluence';
  } else if (score <= -thNormal && confirms >= 2) {
    decision = 'SHORT'; signal = -0.5;
    size = -Math.min(0.8, 0.5 + (Math.abs(score) - thNormal) * 0.25);
    reason = 'confluence';
  } else if (earlyOk && Math.abs(score) >= 1.0) {
    // ط³غŒع¯ظ†ط§ظ„ ط²ظˆط¯طھط± â€” ظپظ‚ط· ط¨ط§ ط§ظ„ع¯ظˆغŒ طھط§ط±غŒط®غŒ ظ‚ظˆغŒ
    const hist = patternHistoricalEdge(raw.pattern);
    if (hist.edge >= 0.50 && hist.n >= 10) {
      if (hist.bias > 0 && score > 0) {
        decision = 'LONG'; signal = 0.5; size = 0.45; reason = 'early_pattern';
      } else if (hist.bias < 0 && score < 0) {
        decision = 'SHORT'; signal = -0.5; size = -0.45; reason = 'early_pattern';
      }
    }
  }

  // HighWave ط¨ط¯ظˆظ† طھط£غŒغŒط¯ ظ‚ظˆغŒ â†’ AVOID (ط§ط² طھط¬ط±ط¨ظ‡ ~غ·غ³ظھ avoid)
  if (raw.pattern === 'HighWave' && confirms < 3 && Math.abs(score) < 2.4) {
    decision = 'AVOID'; signal = 0; size = 0; reason = 'highwave_noise';
  }

  // range ط¨ط¯ظˆظ† طھط£غŒغŒط¯ ع©ط§ظپغŒ
  if (raw.regime === 'range' && decision !== 'AVOID' && confirms < 2 && Math.abs(score) < 2.0) {
    decision = 'AVOID'; signal = 0; size = 0; reason = 'range_no_confirm';
  }

  let labSignal = 'HOLD';
  if (decision === 'STRONG_LONG' || decision === 'LONG') labSignal = 'BUY';
  if (decision === 'STRONG_SHORT' || decision === 'SHORT') labSignal = 'SELL';

  const conf = decision === 'AVOID'
    ? Math.round(38 + Math.min(18, Math.abs(score) * 6))
    : Math.round(58 + Math.min(32, Math.abs(score) * 8 + confirms * 4));

  return {
    ok: true,
    decision,
    score,
    signal,
    size: +size.toFixed(4),
    pred_dir: +pred_dir.toFixed(6),
    pred_range: +pred_range.toFixed(6),
    pattern: raw.pattern,
    patternMeta: raw.patternMeta,
    regime: raw.regime,
    components: raw.components,
    confirms,
    reason,
    rsi: raw.rsi,
    labSignal,
    confidence: conf,
    dir: signal,
    source: 'bookt',
    tf
  };
}

export function engBookt(data, horizon, opts) {
  opts = opts || {};
  const tf = opts.tf || (typeof window !== 'undefined' && window.S && window.S.tf) || '15m';
  const d = booktDecide(data, { tf });
  const dir = d.signal;
  const prob = d.decision === 'AVOID' ? 0.5
    : (d.signal > 0 ? 0.5 + Math.min(0.38, Math.abs(d.score) * 0.09 + d.confirms * 0.02)
                    : 0.5 - Math.min(0.38, Math.abs(d.score) * 0.09 + d.confirms * 0.02));

  const forecast = [];
  if (data && data.length && horizon) {
    let px = data[data.length - 1].close;
    const step = d.pred_dir * px;
    const rng = d.pred_range * px;
    const lastT = data[data.length - 1].time || Math.floor(Date.now() / 1000);
    for (let i = 1; i <= horizon; i++) {
      const o = px;
      const c = px + step * (1 - (i - 1) * 0.07);
      forecast.push({
        time: lastT + i * 60,
        open: o,
        high: Math.max(o, c) + rng * 0.3,
        low: Math.min(o, c) - rng * 0.3,
        close: c
      });
      px = c;
    }
  }

  return {
    name: 'Bookt',
    dir,
    prob,
    valid: d.decision !== 'AVOID',
    decision: d.decision,
    score: d.score,
    size: d.size,
    pattern: d.pattern,
    regime: d.regime,
    confidence: d.confidence,
    confirms: d.confirms,
    reason: d.reason,
    forecast,
    detail: d
  };
}

export function booktToLabSignal(decision) {
  if (!decision || !decision.ok) return null;
  const map = {
    STRONG_LONG: { signal: 'BUY', strength: 'strong' },
    LONG: { signal: 'BUY', strength: 'normal' },
    STRONG_SHORT: { signal: 'SELL', strength: 'strong' },
    SHORT: { signal: 'SELL', strength: 'normal' },
    AVOID: { signal: 'HOLD', strength: 'none' }
  };
  const m = map[decision.decision] || map.AVOID;
  return {
    signal: m.signal,
    reason: 'bookt ' + decision.decision + ' آ· ' + (decision.reason || '') +
      ' آ· score=' + decision.score.toFixed(2) +
      ' آ· confrms=' + decision.confirms +
      (decision.pattern ? ' آ· ' + decision.pattern : ''),
    prob: decision.signal > 0 ? 0.5 + Math.min(0.38, Math.abs(decision.score) * 0.09)
      : decision.signal < 0 ? 0.5 - Math.min(0.38, Math.abs(decision.score) * 0.09) : 0.5,
    agree: decision.decision.indexOf('STRONG') >= 0 ? 0.88 : (decision.decision === 'AVOID' ? 0.35 : 0.7),
    confidence: decision.confidence,
    bookt: decision
  };
}

if (typeof window !== 'undefined') {
  window.booktDecide = booktDecide;
  window.engBookt = engBookt;
  window.detectPattern = detectPattern;
  window.detectRegime = detectRegime;
}

export default { booktDecide, engBookt, detectPattern, detectRegime, booktToLabSignal, booktScore };

try { window.getBooktExperience = getBooktExperience; } catch (e) {}

========== js\lab\brain-bridge.js ==========
/**
 * brain-bridge.js
 * ظ¾ظ„ ط§طھطµط§ظ„ Lab/JS ط¨ظ‡ Brain ظ¾ط§غŒطھظˆظ† (:8791)
 * ط³غŒع¯ظ†ط§ظ„ ط³ط±ظˆط± ط±ط§ ط¨ط§ Meta/Strict ط³ظ…طھ ع©ظ„ط§غŒظ†طھ ظ‡ظ… ظ‡ظ…ط§ظ‡ظ†ع¯ ظ…غŒâ€Œع©ظ†ط¯.
 */

const BRAIN_URL = 'http://127.0.0.1:8791';
const TIMEOUT_MS = 12000;

async function brainFetch(path, params = {}, timeoutMs) {
  const q = new URLSearchParams();
  Object.entries(params).forEach(([k, v]) => {
    if (v != null && v !== '') q.set(k, String(v));
  });
  try {
    if (typeof window !== 'undefined' && window.isStrictOn && window.isStrictOn()) {
      q.set('strict', '1');
    }
  } catch (e) {}

  const url = BRAIN_URL + path + (q.toString() ? '?' + q.toString() : '');
  const ctrl = new AbortController();
  const ms = timeoutMs != null ? timeoutMs : TIMEOUT_MS;
  const t = setTimeout(() => ctrl.abort(), ms);
  try {
    const r = await fetch(url, { signal: ctrl.signal, cache: 'no-store' });
    if (!r.ok) throw new Error('HTTP ' + r.status);
    return await r.json();
  } finally {
    clearTimeout(t);
  }
}

/** ط¨ع©â€Œطھط³طھ ط³ظ†ع¯غŒظ† ط±ظˆغŒ ظ¾ط§غŒطھظˆظ† (ظˆغŒظ†ط¯ظˆط²) */
export async function fetchBrainBtScan(symbol, limit = 500) {
  return brainFetch('/bt-scan', { symbol: symbol || 'BTCUSDT', limit: limit }, 120000);
}

/** عکظ†طھغŒع© ط§ط³طھط±ط§طھعکغŒ ط±ظˆغŒ ظ¾ط§غŒطھظˆظ† */
export async function fetchBrainStratEvo(symbol, generations = 8, pop = 12) {
  return brainFetch('/strat-evo', {
    symbol: symbol || 'BTCUSDT',
    generations: generations,
    pop: pop
  }, 180000);
}

/**
 * ط¯ط±غŒط§ظپطھ ط³غŒع¯ظ†ط§ظ„ ط§ط² Brain + ط§ط¹ظ…ط§ظ„ ظ„ط§غŒظ‡ ع©ظ„ط§غŒظ†طھ Strict ط¯ط± طµظˆط±طھ ظ†غŒط§ط²
 */
export async function fetchBrainSignal(symbol, tf, limit = 800) {
  const data = await brainFetch('/signal', { symbol, tf, limit });
  return postFilterBrainSignal(data);
}

export async function fetchBrainAnalyze(symbol, tf, limit = 800) {
  const data = await brainFetch('/analyze', { symbol, tf, limit });
  return postFilterBrainSignal(data);
}

export async function fetchBrainLabAnalyze(symbol, tf, limit = 500) {
  const data = await brainFetch('/lab-analyze', { symbol, tf, limit });
  return postFilterBrainSignal(data);
}

/**
 * ط§ع¯ط± ط³ط±ظˆط± gate ع©ط±ط¯ظ‡ ع©ظ‡ طھظ…ط§ظ…ط› ط§ع¯ط± ظ†ظ‡ ظˆ Strict ع©ظ„ط§غŒظ†طھ ط±ظˆط´ظ† ط§ط³طھطŒ ط¯ظˆط¨ط§ط±ظ‡ ظپغŒظ„طھط± ع©ظ†
 */
export function postFilterBrainSignal(data) {
  if (!data || typeof data !== 'object') return data;
  const sig = data.signal || {};
  const gate = data.meta_gate || sig.gate || {};

  // ط³ط±ظˆط± ظ‚ط¨ظ„ط§ظ‹ ظ…ط³ط¯ظˆط¯ ع©ط±ط¯ظ‡
  if (gate.blocked || sig.side === 'NO_TRADE') {
    return data;
  }

  // ظ„ط§غŒظ‡ ع©ظ„ط§غŒظ†طھ Strict (ظ‡ظ…â€Œطھط±ط§ط² UI)
  try {
    if (typeof window !== 'undefined' && window.isStrictOn && window.isStrictOn() && window.applyStrictFilter) {
      const wf = data.walkforward || {};
      const res = window.applyStrictFilter({
        side: sig.side || 'NO_TRADE',
        confidence: sig.conf || 0,
        agree: 0.65, // Brain ensemble ط¬ط¯ط§ع¯ط§ظ†ظ‡ agree ط¯ظ‚غŒظ‚ ظ†ط¯ط§ط±ط¯
        dir: sig.score || 0,
        metaTradable: sig.tradable !== false && !gate.blocked,
        booktDecision: '',
        oosAcc: wf.acc,
        oosN: wf.trades || wf.n || 0,
        reason: sig.reason || ''
      });
      if (!res.allow) {
        data = Object.assign({}, data, {
          signal: Object.assign({}, sig, {
            side: 'NO_TRADE',
            tradable: false,
            conf: res.confidence,
            reason: (sig.reason || '') + ' آ· ' + res.reason,
            gate: { blocked: true, strict: true, source: 'client-strict', reasons: [res.reason] }
          }),
          meta_gate: { blocked: true, strict: true, source: 'client-strict' }
        });
      }
    }
  } catch (e) {
    console.warn('[BRAIN-BRIDGE] postFilter', e);
  }
  return data;
}

export async function brainHealth() {
  try {
    const d = await brainFetch('/health');
    return !!(d && (d.ok || d.status === 'ok' || d.status === 'running'));
  } catch (e) {
    return false;
  }
}

if (typeof window !== 'undefined') {
  window.fetchBrainSignal = fetchBrainSignal;
  window.fetchBrainAnalyze = fetchBrainAnalyze;
  window.fetchBrainLabAnalyze = fetchBrainLabAnalyze;
  window.fetchBrainBtScan = fetchBrainBtScan;
  window.fetchBrainStratEvo = fetchBrainStratEvo;
  window.brainHealth = brainHealth;
  window.postFilterBrainSignal = postFilterBrainSignal;
}

========== js\lab\fundamental-veto-engine.js ==========
/**
 * js/lab/fundamental-veto-engine.js
 * ظ…ط§ط´غŒظ† ط¯ط§ط¯ظ‡â€Œظ‡ط§غŒ ط¨ظ†غŒط§ط¯غŒ ظˆ ط§ط­ط³ط§ط³ط§طھ (On-Chain + NLP)
 * â€” ط®ط·ط§غŒ abort ط¯غŒع¯ط± ط§ط³ظ¾ظ… ع©ظ†ط³ظˆظ„ ظ†ظ…غŒâ€Œع©ظ†ط¯
 */
import { S } from '../core/state.js';

const API_URL = 'http://127.0.0.1:5001';
const TIMEOUT_MS = 8000;
let _lastFailAt = 0;
let _failCount = 0;
let _inflight = null;

export async function fetchFundamentalData() {
  // ط§ع¯ط± ط¯ط±ط®ظˆط§ط³طھ ظ‚ط¨ظ„غŒ ط²ظ†ط¯ظ‡ ط§ط³طھطŒ ظ‡ظ…ط§ظ† ط±ط§ ط¨ط±ع¯ط±ط¯ط§ظ† (ط¬ظ„ظˆع¯غŒط±غŒ ط§ط² abort ظ¾ط´طھâ€Œط³ط±ظ‡ظ…)
  if (_inflight) return _inflight;

  _inflight = (async function () {
    try {
      const controller = new AbortController();
      const timeoutId = setTimeout(function () {
        try { controller.abort('timeout'); } catch (e) { controller.abort(); }
      }, TIMEOUT_MS);

      const response = await fetch(API_URL + '/fundamental-data', {
        signal: controller.signal,
        cache: 'no-store'
      });
      clearTimeout(timeoutId);

      if (!response.ok) throw new Error('HTTP ' + response.status);
      _failCount = 0;
      const json = await response.json();
      try { window.__fundLastOk = Date.now(); window.__fundLastError = null; } catch (e) {}
      return json;
    } catch (e) {
      const msg = String((e && e.message) || e || '');
      const isAbort = (e && e.name === 'AbortError') || /abort/i.test(msg);
      _failCount++;
      try {
        window.__fundLastError = isAbort ? 'timeout/abort' : msg;
        window.__fundFailCount = _failCount;
      } catch (e2) {}

      // ظپظ‚ط· ظ‡ط± غ³غ°ط«ط§ظ†غŒظ‡ غŒع©â€Œط¨ط§ط± ظ„ط§ع¯ â€” ظ†ظ‡ ظ‡ط± labRun
      const now = Date.now();
      if (now - _lastFailAt > 30000) {
        _lastFailAt = now;
        if (isAbort) {
          console.warn('[FUND] ط¯ط±ط®ظˆط§ط³طھ ظ‚ط·ط¹/طھط§غŒظ…â€Œط§ظˆطھ (ط³ط±ظˆط± 5001 غŒط§ VPN) â€” ظˆطھظˆغŒ ط¨ظ†غŒط§ط¯غŒ ط؛غŒط±ظپط¹ط§ظ„ ظ…ظˆظ‚طھ');
        } else {
          console.warn('[FUND] Failed to fetch:', msg);
        }
      }
      return { ok: false, soft: true, reason: isAbort ? 'abort' : msg };
    } finally {
      _inflight = null;
    }
  })();

  return _inflight;
}

/**
 * ط§ط¹ظ…ط§ظ„ ظ‚ظˆط§ظ†غŒظ† ظˆطھظˆغŒ ط¨ظ†غŒط§ط¯غŒ ط±ظˆغŒ ط³غŒع¯ظ†ط§ظ„
 */
export function applyFundamentalVeto(signal, data) {
  if (!data || !data.ok) return signal;

  let modified = Object.assign({}, signal);
  let vetoReasons = [];

  const onchain = data.onchain || {};
  const sentiment = data.sentiment || {};

  if (onchain.ok) {
    const fng = onchain.fear_greed || 50;
    if (modified.signal === 'BUY' && fng > 80) {
      modified.signal = 'HOLD';
      vetoReasons.push('FNG ط¨ط§ظ„ط§ (ط·ظ…ط¹ ط´ط¯غŒط¯) - ط®ط±غŒط¯ ظ„ط؛ظˆ ط´ط¯');
    } else if (modified.signal === 'SELL' && fng < 20) {
      modified.signal = 'HOLD';
      vetoReasons.push('FNG ظ¾ط§غŒغŒظ† (طھط±ط³ ط´ط¯غŒط¯) - ظپط±ظˆط´ ظ„ط؛ظˆ ط´ط¯');
    }
  }

  if (sentiment.ok) {
    const sentScore = sentiment.sentiment_score || 0;
    if (modified.signal === 'BUY' && sentScore < -0.5) {
      modified.confidence = Math.max(0, (modified.confidence || 0) - 15);
      vetoReasons.push('ط§ط®ط¨ط§ط± ظ…ظ†ظپغŒ ط´ط¯غŒط¯ - ط§ط·ظ…غŒظ†ط§ظ† ع©ط§ظ‡ط´ غŒط§ظپطھ');
    } else if (modified.signal === 'SELL' && sentScore > 0.5) {
      modified.confidence = Math.max(0, (modified.confidence || 0) - 15);
      vetoReasons.push('ط§ط®ط¨ط§ط± ظ…ط«ط¨طھ ط´ط¯غŒط¯ - ط§ط·ظ…غŒظ†ط§ظ† ع©ط§ظ‡ط´ غŒط§ظپطھ');
    }
  }

  if (vetoReasons.length > 0) {
    modified.fundamentalVetoed = true;
    modified.fundamentalVetoReasons = vetoReasons;
    console.log('[FUND] Applied آ· soft reasons:', vetoReasons);
  }
  return modified;
}

if (typeof window !== 'undefined') {
  window.fetchFundamentalData = fetchFundamentalData;
  window.applyFundamentalVeto = applyFundamentalVeto;
}

console.log('[FUND] Fundamental Veto Engine loaded');

========== js\lab\kronos-engine.js ==========
/**
 * js/lab/kronos-engine.js
 * ظ…ظˆطھظˆط± Kronos â€” ظ¾ظ„ ط§ط±طھط¨ط§ط·غŒ ط¨ط§ ط³ط±ظˆغŒط³ ظ¾ط§غŒطھظˆظ†
 */
import { S } from '../core/state.js';

const KRONOS_URL = 'http://127.0.0.1:5001';
const TIMEOUT_MS = 30000;

const cache = { lastRequest: null, lastResult: null, lastTime: 0 };
const CACHE_TTL_MS = 30000;

export async function engKronos(data) {
  if (!data || data.length < 50) {
    return { name: 'Kronos', valid: false, dir: 0, prob: 0.5, detail: 'ط¯ط§ط¯ظ‡ ظ†ط§ع©ط§ظپغŒ' };
  }

  const dataHash = buildHash(data);
  if (cache.lastResult && cache.lastRequest === dataHash && Date.now() - cache.lastTime < CACHE_TTL_MS) {
    return cache.lastResult;
  }

  const candles = data.slice(-400).map((c) => ({
    time: Math.floor(c.time),
    open: +c.open, high: +c.high, low: +c.low, close: +c.close,
    volume: +(c.volume || 0),
  }));

  try {
    const controller = new AbortController();
    const timeoutId = setTimeout(() => controller.abort(), TIMEOUT_MS);

    const response = await fetch(`${KRONOS_URL}/predict`, {
      method: 'POST',
      headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify({ candles, horizon: 8 }),
      signal: controller.signal,
    });

    clearTimeout(timeoutId);

    if (!response.ok) {
      const errText = await response.text();
      throw new Error(`HTTP ${response.status}: ${errText}`);
    }

    const result = await response.json();
    if (!result.ok || !result.forecast || !result.forecast.length) {
      throw new Error('ظ¾غŒط´â€Œط¨غŒظ†غŒ ط®ط§ظ„غŒ');
    }

    const lastPrice = +(S.last || candles[candles.length - 1].close);
    const lastPredicted = +result.forecast[result.forecast.length - 1].close;
    const change = (lastPredicted - lastPrice) / lastPrice;

    let dir = Math.max(-1, Math.min(1, change * 100));
    const strength = Math.min(1, Math.abs(dir));
    const prob = Math.max(0.35, Math.min(0.80, 0.5 + dir * 0.25 + strength * 0.05));

    const forecast = result.forecast.map((f, i) => ({
      time: result.timestamps[i] || candles[candles.length - 1].time + (i + 1) * 900,
      open: +f.open, high: +f.high, low: +f.low, close: +f.close,
    }));

    const engineResult = {
      name: 'Kronos', valid: true, dir, prob,
      detail: `Kronos آ· ${result.forecast.length} ع©ظ†ط¯ظ„ آ· طھط؛غŒغŒط± ${(change * 100).toFixed(2)}%`,
      forecast, acc: null, source: 'kronos-small',
    };

    cache.lastRequest = dataHash;
    cache.lastResult = engineResult;
    cache.lastTime = Date.now();

    console.log(`[KRONOS] âœ… Prediction OK آ· dir=${dir.toFixed(2)} آ· change=${(change * 100).toFixed(2)}%`);
    return engineResult;
  } catch (e) {
    if (e.name === 'AbortError') {
      return { name: 'Kronos', valid: false, dir: 0, prob: 0.5, detail: 'Timeout' };
    }
    console.log('[KRONOS]', e.message);
    return { name: 'Kronos', valid: false, dir: 0, prob: 0.5, detail: `ط®ط·ط§: ${e.message.slice(0, 50)}` };
  }
}

function buildHash(data) {
  if (!data || !data.length) return 'empty';
  const last = data[data.length - 1];
  return `${data.length}|${last.time}|${last.close.toFixed(2)}`;
}

export async function checkKronosHealth() {
  try {
    const r = await fetch(`${KRONOS_URL}/health`, { signal: AbortSignal.timeout(3000) });
    if (!r.ok) return { ok: false };
    return await r.json();
  } catch (e) {
    return { ok: false, error: e.message };
  }
}

if (typeof window !== 'undefined') {
  window.engKronos = engKronos;
  window.checkKronosHealth = checkKronosHealth;
  console.log('[KRONOS] engine module loaded');
}

========== js\lab\lab-engines.js ==========
/**
 * js/lab/lab-engines.js
 * Tabdeal Pro Terminal â€” ظ…ظˆطھظˆط±ظ‡ط§غŒ ظ¾غŒط´ط±ظپطھظ‡ Lab (ظ†ط³ط®ظ‡ 5.6 ط¯ظ‚غŒظ‚)
 * غ· Kalman  |  غ¸ HMM Regime  |  غ¹ Wavelet  |  غ±غ° GA-Params
 */

// â•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گ
// â”€â”€â”€ ظ…ظˆطھظˆط± غ·: Kalman Filter (ط±ظˆغŒ log-price) â”€â”€â”€
// â•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گ
export function engKalman(data) {
  if (!data || data.length < 40) {
    return { name: 'Kalman', valid: false, dir: 0, prob: 0.5, detail: 'ط¯ط§ط¯ظ‡ ظ†ط§ع©ط§ظپغŒ' };
  }
  const closes = data.map(c => c.close);
  const n = closes.length;
  const logs = closes.map(c => Math.log(Math.max(c, 1e-12)));
  const Q = 1e-5, R = 4e-4;
  let x = logs[0], P = 1.0;
  const smoothed = [], velocity = [];
  for (let i = 0; i < n; i++) {
    const xPred = x;
    const PPred = P + Q;
    const K = PPred / (PPred + R);
    x = xPred + K * (logs[i] - xPred);
    P = (1 - K) * PPred;
    smoothed.push(x);
    if (i > 0) velocity.push(x - smoothed[i - 1]);
  }
  const recentVel = velocity.slice(-12);
  if (!recentVel.length) {
    return { name: 'Kalman', valid: false, dir: 0, prob: 0.5, detail: 'velocity ط®ط§ظ„غŒ' };
  }
  const avgVel = recentVel.reduce((a, b) => a + b, 0) / recentVel.length;
  const velStd = Math.sqrt(recentVel.reduce((s, v) => s + (v - avgVel) ** 2, 0) / recentVel.length) || 1e-12;
  const last = smoothed[n - 1];
  const last12 = smoothed[Math.max(0, n - 12)];
  const slopePct = last - last12;
  const consistency = Math.min(1.5, Math.abs(avgVel) / velStd);
  let dirScore = 0;
  if (Math.abs(slopePct) > 0.001) {
    dirScore = Math.sign(slopePct) * Math.min(1, Math.abs(slopePct) / 0.012) * Math.min(1, consistency);
  }
  const priceGap = logs[n - 1] - last;
  if (priceGap > 0.008) dirScore -= 0.25;
  if (priceGap < -0.008) dirScore += 0.25;
  dirScore = Math.max(-1, Math.min(1, dirScore));
  const prob = Math.max(0.35, Math.min(0.78, 0.5 + dirScore * 0.3));
  return {
    name: 'Kalman', valid: true, dir: dirScore, prob,
    detail: 'slope=' + (slopePct * 100).toFixed(3) + '% آ· cons=' + consistency.toFixed(2) + ' آ· gap=' + (priceGap * 100).toFixed(2) + '%'
  };
}

// â•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گ
// â”€â”€â”€ ظ…ظˆطھظˆط± غ¸: HMM Regime â”€â”€â”€
// â•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گ
export function engHMM(data) {
  if (!data || data.length < 80) {
    return { name: 'HMM Regime', valid: false, dir: 0, prob: 0.5, detail: 'ط¯ط§ط¯ظ‡ ظ†ط§ع©ط§ظپغŒ' };
  }
  const closes = data.map(c => c.close);
  const n = closes.length;
  const returns = [];
  for (let i = 1; i < n; i++) {
    returns.push((closes[i] - closes[i - 1]) / (closes[i - 1] || 1));
  }
  function windowStats(arr) {
    if (!arr.length) return { mean: 0, std: 1e-9, sharpe: 0 };
    const mean = arr.reduce((a, b) => a + b, 0) / arr.length;
    const std = Math.sqrt(arr.reduce((s, r) => s + (r - mean) ** 2, 0) / arr.length) || 1e-9;
    return { mean, std, sharpe: mean / std };
  }
  const w8  = windowStats(returns.slice(-8));
  const w20 = windowStats(returns.slice(-20));
  const w40 = windowStats(returns.slice(-40));
  const wPrev = windowStats(returns.slice(-60, -20));
  const sharpe = 0.45 * w8.sharpe + 0.35 * w20.sharpe + 0.20 * w40.sharpe;
  let regime, regimeDir, confidence;
  if (sharpe > 0.55) { regime = 'bull_strong'; regimeDir = 0.85; confidence = Math.min(1, sharpe / 1.1); }
  else if (sharpe > 0.18) { regime = 'bull_weak'; regimeDir = 0.4; confidence = Math.min(1, sharpe / 0.55); }
  else if (sharpe < -0.55) { regime = 'bear_strong'; regimeDir = -0.85; confidence = Math.min(1, -sharpe / 1.1); }
  else if (sharpe < -0.18) { regime = 'bear_weak'; regimeDir = -0.4; confidence = Math.min(1, -sharpe / 0.55); }
  else { regime = 'range'; regimeDir = 0; confidence = 0.45; }
  const prevSharpe = wPrev.sharpe;
  const flipped = (prevSharpe > 0.2 && sharpe < -0.15) || (prevSharpe < -0.2 && sharpe > 0.15);
  if (flipped) { confidence *= 0.55; regime += '_flip'; }
  if (w20.std > 0.025) confidence *= 0.75;
  const dirScore = Math.max(-1, Math.min(1, regimeDir * confidence * 0.85));
  return {
    name: 'HMM Regime', valid: true, dir: dirScore,
    prob: Math.max(0.35, Math.min(0.78, 0.5 + dirScore * 0.32)),
    detail: regime + ' آ· sh=' + sharpe.toFixed(2) + (flipped ? ' آ· ع†ط±ط®ط´' : '') + ' آ· conf=' + confidence.toFixed(2)
  };
}

// â•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گ
// â”€â”€â”€ ظ…ظˆطھظˆط± غ¹: Wavelet Denoise â”€â”€â”€
// â•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گ
export function engWavelet(data) {
  if (!data || data.length < 64) {
    return { name: 'Wavelet', valid: false, dir: 0, prob: 0.5, detail: 'ط¯ط§ط¯ظ‡ ظ†ط§ع©ط§ظپغŒ' };
  }
  const closes = data.map(c => c.close);
  const base = closes[0] || 1;
  const norm = closes.map(c => c / base);
  function haarForward(arr) {
    const approx = [], details = [];
    const m = arr.length - (arr.length % 2);
    for (let i = 0; i < m; i += 2) {
      approx.push((arr[i] + arr[i + 1]) / Math.SQRT2);
      details.push((arr[i] - arr[i + 1]) / Math.SQRT2);
    }
    return { approx, details };
  }
  function softThresh(details, q) {
    const abs = details.map(Math.abs).sort((a, b) => a - b);
    const thr = abs[Math.floor(abs.length * q)] || 0;
    return details.map(d => {
      if (Math.abs(d) <= thr) return 0;
      return Math.sign(d) * (Math.abs(d) - thr);
    });
  }
  function haarInverse(approx, details) {
    const out = [];
    const m = Math.min(approx.length, details.length);
    for (let i = 0; i < m; i++) {
      out.push((approx[i] + details[i]) / Math.SQRT2);
      out.push((approx[i] - details[i]) / Math.SQRT2);
    }
    return out;
  }
  const l1 = haarForward(norm);
  const d1c = softThresh(l1.details, 0.7);
  const l2 = haarForward(l1.approx);
  const d2c = softThresh(l2.details, 0.7);
  const approx2 = l2.approx;
  const recApprox1 = haarInverse(approx2, d2c);
  const len = Math.min(recApprox1.length, d1c.length);
  const denoised = haarInverse(recApprox1.slice(0, len), d1c.slice(0, len));
  if (denoised.length < 24) {
    return { name: 'Wavelet', valid: false, dir: 0, prob: 0.5, detail: 'ط³ط§ط®طھط§ط± ظ†ط§ظ‚طµ' };
  }
  const k = denoised.length;
  const smoothLast = denoised[k - 1];
  const smooth12 = denoised[Math.max(0, k - 12)];
  const slopePct = (smoothLast - smooth12) / (Math.abs(smooth12) || 1);
  const energyDet = d1c.reduce((s, d) => s + d * d, 0) + d2c.reduce((s, d) => s + d * d, 0);
  const energyApp = approx2.reduce((s, a) => s + a * a, 0);
  const noiseRatio = energyDet / (energyApp || 1);
  let dirScore = Math.max(-1, Math.min(1, slopePct / 0.01));
  if (noiseRatio > 0.45) dirScore *= 0.55;
  else if (noiseRatio < 0.15) dirScore *= 1.1;
  dirScore = Math.max(-1, Math.min(1, dirScore));
  return {
    name: 'Wavelet', valid: true, dir: dirScore,
    prob: Math.max(0.35, Math.min(0.78, 0.5 + dirScore * 0.28)),
    detail: 'noise=' + noiseRatio.toFixed(2) + ' آ· slope=' + (slopePct * 100).toFixed(3) + '%'
  };
}

// â•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گ
// â”€â”€â”€ ظ…ظˆطھظˆط± غ±غ°: GA / Grid Search â”€â”€â”€
// â•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گ
export function engGAOptimized(data) {
  if (!data || data.length < 120) {
    return { name: 'GA-Params', valid: false, dir: 0, prob: 0.5, detail: 'ط¯ط§ط¯ظ‡ ظ†ط§ع©ط§ظپغŒ' };
  }
  const closes = data.map(c => c.close);
  const n = closes.length;
  const configs = [
    { emaFast: 5,  emaSlow: 20, rsiP: 10 },
    { emaFast: 8,  emaSlow: 21, rsiP: 14 },
    { emaFast: 12, emaSlow: 26, rsiP: 14 },
    { emaFast: 9,  emaSlow: 30, rsiP: 7  },
    { emaFast: 10, emaSlow: 40, rsiP: 21 },
    { emaFast: 6,  emaSlow: 18, rsiP: 12 },
    { emaFast: 13, emaSlow: 34, rsiP: 14 }
  ];
  let bestAcc = -1, bestTotal = 0, bestConfig = null, bestDir = 0;
  const trainStart = Math.max(50, n - 100);
  const trainEnd = n - 15;
  configs.forEach(cfg => {
    let hits = 0, total = 0;
    for (let i = trainStart; i < trainEnd; i++) {
      const sig = computeSimpleSignal(closes.slice(0, i + 1), cfg);
      if (Math.abs(sig) < 0.18) continue;
      const predUp = sig > 0;
      const actual = closes[i + 1] > closes[i];
      total++;
      if (predUp === actual) hits++;
    }
    const acc = total >= 8 ? hits / total : 0;
    if (acc > bestAcc || (acc === bestAcc && total > bestTotal)) {
      bestAcc = acc; bestTotal = total; bestConfig = cfg;
      bestDir = computeSimpleSignal(closes, cfg);
    }
  });
  if (!bestConfig || bestTotal < 8) {
    return { name: 'GA-Params', valid: false, dir: 0, prob: 0.5, detail: 'ظ†ظ…ظˆظ†ظ‡ ظ†ط§ع©ط§ظپغŒ' };
  }
  const confMul = Math.max(0.4, Math.min(1.2, (bestAcc - 0.45) / 0.25));
  const dir = Math.max(-1, Math.min(1, bestDir * confMul));
  const prob = Math.max(0.35, Math.min(0.78, 0.5 + dir * 0.3));
  return {
    name: 'GA-Params', valid: true, dir, prob,
    detail: 'EMA' + bestConfig.emaFast + '/' + bestConfig.emaSlow + ' RSI' + bestConfig.rsiP +
            ' آ· WF=' + Math.round(bestAcc * 100) + '% (n=' + bestTotal + ')'
  };
}

function computeSimpleSignal(closes, cfg) {
  const n = closes.length;
  if (n < cfg.emaSlow + cfg.rsiP + 5) return 0;
  const kF = 2 / (cfg.emaFast + 1);
  const kS = 2 / (cfg.emaSlow + 1);
  let eF = closes[0], eS = closes[0];
  for (let i = 1; i < n; i++) {
    eF = closes[i] * kF + eF * (1 - kF);
    eS = closes[i] * kS + eS * (1 - kS);
  }
  const p = cfg.rsiP;
  let ag = 0, al = 0;
  for (let i = 1; i <= p; i++) {
    const ch = closes[i] - closes[i - 1];
    if (ch > 0) ag += ch; else al -= ch;
  }
  ag /= p; al /= p;
  for (let i = p + 1; i < n; i++) {
    const ch = closes[i] - closes[i - 1];
    const g = ch > 0 ? ch : 0;
    const l = ch < 0 ? -ch : 0;
    ag = (ag * (p - 1) + g) / p;
    al = (al * (p - 1) + l) / p;
  }
  const rs = al === 0 ? 100 : ag / al;
  const rsi = 100 - 100 / (1 + rs);
  let score = 0;
  const spread = (eF - eS) / (closes[n - 1] || 1);
  score += Math.max(-0.55, Math.min(0.55, spread / 0.008));
  if (rsi > 70) score -= 0.25;
  else if (rsi < 30) score += 0.25;
  else score += (rsi - 50) / 100;
  score += closes[n - 1] > eS ? 0.2 : -0.2;
  return Math.max(-1, Math.min(1, score));
}

// â•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گ
export const newEngines = [
  engKalman,
  engHMM,
  engWavelet,
  engGAOptimized
];

========== js\lab\lab-engines-v6.js ==========
/**
 * js/lab/lab-engines-v6.js
 * ظ…ظˆطھظˆط±ظ‡ط§غŒ ط­ط±ظپظ‡â€Œط§غŒ v6 â€” ط¯ظ‚طھ ط³غŒع¯ظ†ط§ظ„ ظˆ ظ¾غŒط´â€Œط¨غŒظ†غŒ
 * غ±غ± CVD / Order Flow
 * غ±غ² VWAP Session
 * غ±غ³ Support/Resistance Magnet
 * غ±غ´ MTF Confluence
 * غ±غµ Pattern Similarity Forecast
 * غ±غ¶ Whale Detector
 * غ±غ· Bollinger Bands  ًں†•
 * غ±غ¸ Fibonacci Retracement  ًں†•
 */

// â•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گ
// helpers
// â•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گ
function atrSeries(data, period = 14) {
  const out = [];
  let sum = 0;
  for (let i = 0; i < data.length; i++) {
    const tr = i === 0
      ? data[i].high - data[i].low
      : Math.max(
          data[i].high - data[i].low,
          Math.abs(data[i].high - data[i - 1].close),
          Math.abs(data[i].low - data[i - 1].close)
        );
    if (i < period) {
      sum += tr;
      out.push(null);
      if (i === period - 1) out[i] = sum / period;
    } else {
      out.push((out[i - 1] * (period - 1) + tr) / period);
    }
  }
  return out;
}

function ema(arr, n) {
  const k = 2 / (n + 1);
  const o = [];
  let e = null;
  for (let i = 0; i < arr.length; i++) {
    if (e == null) {
      if (i < n - 1) { o.push(null); continue; }
      let s = 0;
      for (let j = i - n + 1; j <= i; j++) s += arr[j];
      e = s / n;
    } else e = arr[i] * k + e * (1 - k);
    o.push(e);
  }
  return o;
}

// â•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گ
// غ±غ±) CVD â€” Cumulative Volume Delta
// â•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گ
export function engCVD(data) {
  if (!data || data.length < 40) {
    return { name: 'CVD/Flow', valid: false, dir: 0, prob: 0.5, detail: 'ط¯ط§ط¯ظ‡ ظ†ط§ع©ط§ظپغŒ' };
  }
  const hasVol = data.slice(-30).some(c => (c.volume || 0) > 0);
  if (!hasVol) {
    return { name: 'CVD/Flow', valid: false, dir: 0, prob: 0.5, detail: 'ط­ط¬ظ… ظ…ظˆط¬ظˆط¯ ظ†غŒط³طھ' };
  }
  const deltas = data.map(c => {
    const body = c.close - c.open;
    const range = Math.max(c.high - c.low, 1e-12);
    const bodyRatio = body / range;
    return (c.volume || 0) * bodyRatio;
  });
  const cvd = [];
  let acc = 0;
  for (let i = 0; i < deltas.length; i++) { acc += deltas[i]; cvd.push(acc); }
  const n = cvd.length;
  const win = 20;
  const slope = (cvd[n - 1] - cvd[n - 1 - win]) / win;
  const absVol = data.slice(-win).reduce((s, c) => s + (c.volume || 0), 0) / win || 1;
  const normSlope = slope / absVol;
  const priceSlope = (data[n - 1].close - data[n - 1 - win].close) / data[n - 1 - win].close;
  let divergence = 0;
  if (priceSlope > 0.002 && normSlope < -0.05) divergence = -0.35;
  if (priceSlope < -0.002 && normSlope > 0.05) divergence = 0.35;
  let dir = Math.max(-1, Math.min(1, normSlope * 4 + divergence));
  const last = data[n - 1];
  const avgV = absVol;
  if ((last.volume || 0) > avgV * 1.5) {
    const lastDelta = deltas[n - 1] / avgV;
    dir = Math.max(-1, Math.min(1, dir * 0.6 + Math.sign(lastDelta) * Math.min(0.5, Math.abs(lastDelta) * 0.3)));
  }
  return {
    name: 'CVD/Flow', valid: true, dir,
    prob: Math.max(0.35, Math.min(0.78, 0.5 + dir * 0.3)),
    detail: 'خ”cvd=' + normSlope.toFixed(3) +
            (divergence ? (divergence > 0 ? ' آ· ظˆط§ع¯ط±ط§غŒغŒ طµط¹ظˆط¯غŒ' : ' آ· ظˆط§ع¯ط±ط§غŒغŒ ظ†ط²ظˆظ„غŒ') : '')
  };
}

// â•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گ
// غ±غ²) VWAP + ط§ظ†ط­ط±ط§ظپ ظ…ط¹غŒط§ط±
// â•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گ
export function engVWAP(data) {
  if (!data || data.length < 30) {
    return { name: 'VWAP', valid: false, dir: 0, prob: 0.5, detail: 'ط¯ط§ط¯ظ‡ ظ†ط§ع©ط§ظپغŒ' };
  }
  let sumPV = 0, sumV = 0;
  const typical = [];
  for (let i = 0; i < data.length; i++) {
    const tp = (data[i].high + data[i].low + data[i].close) / 3;
    const v = data[i].volume || 1;
    sumPV += tp * v;
    sumV += v;
    typical.push({ tp, vwap: sumV ? sumPV / sumV : tp });
  }
  const vwap = typical[typical.length - 1].vwap;
  const price = data[data.length - 1].close;
  let varSum = 0, wSum = 0;
  for (let i = 0; i < data.length; i++) {
    const v = data[i].volume || 1;
    const d = typical[i].tp - typical[i].vwap;
    varSum += v * d * d;
    wSum += v;
  }
  const std = Math.sqrt(varSum / (wSum || 1)) || price * 0.001;
  const z = (price - vwap) / std;
  let dir = 0;
  if (z > 2.0) dir = -0.55;
  else if (z > 1.0) dir = -0.2;
  else if (z < -2.0) dir = 0.55;
  else if (z < -1.0) dir = 0.2;
  else dir = Math.max(-0.35, Math.min(0.35, -z * 0.15 + (price > vwap ? 0.15 : -0.15)));
  const vwap5 = typical[Math.max(0, typical.length - 6)].vwap;
  const vwapSlope = (vwap - vwap5) / vwap5;
  if (vwapSlope > 0.001) dir = Math.min(1, dir + 0.15);
  if (vwapSlope < -0.001) dir = Math.max(-1, dir - 0.15);
  return {
    name: 'VWAP', valid: true,
    dir: Math.max(-1, Math.min(1, dir)),
    prob: Math.max(0.35, Math.min(0.78, 0.5 + dir * 0.28)),
    detail: 'z=' + z.toFixed(2) + ' آ· دƒ=' + (std / price * 100).toFixed(2) + '%'
  };
}

// â•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گ
// غ±غ³) Support / Resistance Magnet
// â•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گ
export function engSRLevels(data) {
  if (!data || data.length < 50) {
    return { name: 'S/R Levels', valid: false, dir: 0, prob: 0.5, detail: 'ط¯ط§ط¯ظ‡ ظ†ط§ع©ط§ظپغŒ' };
  }
  const n = data.length;
  const price = data[n - 1].close;
  const atr = atrSeries(data, 14);
  const lastAtr = atr[n - 1] || price * 0.01;
  const swing = 3;
  const levels = [];
  for (let i = swing; i < n - swing; i++) {
    let isH = true, isL = true;
    for (let j = i - swing; j <= i + swing; j++) {
      if (j === i) continue;
      if (data[j].high >= data[i].high) isH = false;
      if (data[j].low <= data[i].low) isL = false;
    }
    if (isH) levels.push({ price: data[i].high, type: 'R', i });
    if (isL) levels.push({ price: data[i].low, type: 'S', i });
  }
  levels.sort((a, b) => a.price - b.price);
  const clusters = [];
  for (const lv of levels) {
    const last = clusters[clusters.length - 1];
    if (last && Math.abs(last.price - lv.price) < lastAtr * 0.5) {
      last.price = (last.price * last.n + lv.price) / (last.n + 1);
      last.n++;
      last.type = lv.type;
    } else {
      clusters.push({ price: lv.price, type: lv.type, n: 1 });
    }
  }
  let nearestS = null, nearestR = null;
  for (const c of clusters) {
    if (c.price < price && (!nearestS || c.price > nearestS.price)) nearestS = c;
    if (c.price > price && (!nearestR || c.price < nearestR.price)) nearestR = c;
  }
  let dir = 0;
  let detail = 'ط®ظ†ط«غŒ';
  const distS = nearestS ? (price - nearestS.price) / lastAtr : 99;
  const distR = nearestR ? (nearestR.price - price) / lastAtr : 99;
  if (distS < 0.8 && distS < distR) {
    dir = 0.45 + Math.max(0, 0.3 - distS * 0.3);
    detail = 'ظ†ط²ط¯غŒع© ط­ظ…ط§غŒطھ آ· d=' + distS.toFixed(2) + 'ATR';
  } else if (distR < 0.8 && distR < distS) {
    dir = -(0.45 + Math.max(0, 0.3 - distR * 0.3));
    detail = 'ظ†ط²ط¯غŒع© ظ…ظ‚ط§ظˆظ…طھ آ· d=' + distR.toFixed(2) + 'ATR';
  } else if (distS < distR) {
    dir = 0.15; detail = 'ظپط¶ط§غŒ طھط§ R ط¨غŒط´طھط±';
  } else if (distR < distS) {
    dir = -0.15; detail = 'ظپط¶ط§غŒ طھط§ S ط¨غŒط´طھط±';
  }
  if (nearestR && data[n - 1].close > nearestR.price && data[n - 2].close <= nearestR.price) {
    dir = 0.7; detail = 'ط´ع©ط³طھ ظ…ظ‚ط§ظˆظ…طھ';
  }
  if (nearestS && data[n - 1].close < nearestS.price && data[n - 2].close >= nearestS.price) {
    dir = -0.7; detail = 'ط´ع©ط³طھ ط­ظ…ط§غŒطھ';
  }
  return {
    name: 'S/R Levels', valid: true,
    dir: Math.max(-1, Math.min(1, dir)),
    prob: Math.max(0.35, Math.min(0.78, 0.5 + dir * 0.3)),
    detail, meta: { nearestS, nearestR, atr: lastAtr }
  };
}

// â•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گ
// غ±غ´) MTF Confluence
// â•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گ
export function engMTF(data) {
  if (!data || data.length < 90) {
    return { name: 'MTF Confluence', valid: false, dir: 0, prob: 0.5, detail: 'ط¯ط§ط¯ظ‡ ظ†ط§ع©ط§ظپغŒ' };
  }
  function trendScore(slice) {
    if (!slice || slice.length < 20) return 0;
    const closes = slice.map(c => c.close);
    const e8 = ema(closes, 8);
    const e21 = ema(closes, 21);
    const i = closes.length - 1;
    if (e8[i] == null || e21[i] == null) return 0;
    let s = 0;
    s += e8[i] > e21[i] ? 0.4 : -0.4;
    s += closes[i] > e21[i] ? 0.3 : -0.3;
    const ret = (closes[i] - closes[i - 10]) / closes[i - 10];
    s += Math.max(-0.3, Math.min(0.3, ret / 0.02));
    return Math.max(-1, Math.min(1, s));
  }
  function downsample(arr, factor) {
    const o = [];
    for (let i = 0; i < arr.length; i += factor) {
      const chunk = arr.slice(i, i + factor);
      if (!chunk.length) continue;
      o.push({
        open: chunk[0].open,
        high: Math.max(...chunk.map(c => c.high)),
        low: Math.min(...chunk.map(c => c.low)),
        close: chunk[chunk.length - 1].close,
        volume: chunk.reduce((s, c) => s + (c.volume || 0), 0)
      });
    }
    return o;
  }
  const t1 = trendScore(data);
  const t2 = trendScore(downsample(data, 3));
  const t3 = trendScore(downsample(data, 6));
  const dir = Math.max(-1, Math.min(1, t1 * 0.25 + t2 * 0.35 + t3 * 0.40));
  const agree =
    (Math.sign(t1) === Math.sign(dir) || Math.abs(t1) < 0.1 ? 1 : 0) +
    (Math.sign(t2) === Math.sign(dir) || Math.abs(t2) < 0.1 ? 1 : 0) +
    (Math.sign(t3) === Math.sign(dir) || Math.abs(t3) < 0.1 ? 1 : 0);
  return {
    name: 'MTF Confluence', valid: true, dir,
    prob: Math.max(0.35, Math.min(0.8, 0.5 + dir * 0.28 + (agree - 1.5) * 0.05)),
    detail: 'tf1=' + t1.toFixed(2) + ' tf3=' + t2.toFixed(2) + ' tf6=' + t3.toFixed(2) +
            ' آ· طھظˆط§ظپظ‚ ' + agree + '/3'
  };
}

// â•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گ
// غ±غµ) Pattern Similarity
// â•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گ
export function engPatternSim(data, horizon = 8) {
  if (!data || data.length < 80) {
    return { name: 'PatternSim', valid: false, dir: 0, prob: 0.5, detail: 'ط¯ط§ط¯ظ‡ ظ†ط§ع©ط§ظپغŒ', forecast: [] };
  }
  const n = data.length;
  const lookback = 16;
  const closes = data.map(c => c.close);
  function patternAt(endIdx) {
    const start = endIdx - lookback + 1;
    if (start < 0) return null;
    const slice = closes.slice(start, endIdx + 1);
    const base = slice[0] || 1;
    return slice.map(c => (c - base) / base);
  }
  const current = patternAt(n - 1);
  if (!current) {
    return { name: 'PatternSim', valid: false, dir: 0, prob: 0.5, detail: 'ط§ظ„ع¯ظˆ ظ†ط§ظ‚طµ', forecast: [] };
  }
  const matches = [];
  for (let i = lookback; i < n - horizon - 2; i++) {
    const pat = patternAt(i);
    if (!pat) continue;
    let dist = 0;
    for (let k = 0; k < lookback; k++) {
      const d = pat[k] - current[k];
      dist += d * d;
    }
    dist = Math.sqrt(dist);
    const futureRet = (closes[i + horizon] - closes[i]) / closes[i];
    matches.push({ dist, futureRet, i });
  }
  matches.sort((a, b) => a.dist - b.dist);
  const top = matches.slice(0, Math.min(12, matches.length));
  if (!top.length) {
    return { name: 'PatternSim', valid: false, dir: 0, prob: 0.5, detail: 'ط¨ط¯ظˆظ† طھط·ط¨غŒظ‚', forecast: [] };
  }
  let wSum = 0, retSum = 0;
  top.forEach(m => {
    const w = 1 / (m.dist + 1e-6);
    wSum += w;
    retSum += w * m.futureRet;
  });
  const expRet = retSum / wSum;
  const dir = Math.max(-1, Math.min(1, expRet / 0.015));
  const last = data[n - 1];
  const st = (data[1] && data[0]) ? Math.max(60, data[1].time - data[0].time) : 900;
  const forecast = [];
  let px = last.close;
  for (let h = 1; h <= horizon; h++) {
    let pathSum = 0, pathW = 0;
    top.forEach(m => {
      const idx = m.i + h;
      if (idx < n) {
        const r = (closes[idx] - closes[m.i]) / closes[m.i];
        const w = 1 / (m.dist + 1e-6);
        pathSum += w * r;
        pathW += w;
      }
    });
    const r = pathW ? pathSum / pathW : expRet * (h / horizon);
    const c = last.close * (1 + r);
    const atrVal = Math.abs(c - px) * 0.35 + last.close * 0.0008;
    const o = px;
    const hi = Math.max(o, c) + atrVal * 0.35;
    const lo = Math.min(o, c) - atrVal * 0.35;
    forecast.push({
      time: last.time + h * st,
      open: +o.toFixed(8),
      high: +hi.toFixed(8),
      low: +lo.toFixed(8),
      close: +c.toFixed(8)
    });
    px = c;
  }
  const upHits = top.filter(m => m.futureRet > 0).length;
  const acc = upHits / top.length;
  const confAcc = dir > 0 ? acc : (1 - acc);
  return {
    name: 'PatternSim', valid: true, dir,
    prob: Math.max(0.38, Math.min(0.78, 0.5 + dir * 0.25 + (confAcc - 0.5) * 0.2)),
    detail: 'matches=' + top.length + ' آ· E[r]=' + (expRet * 100).toFixed(2) +
            '% آ· hit=' + Math.round(confAcc * 100) + '%',
    forecast
  };
}

// â•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گ
// غ±غ¶) Whale Detector
// â•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گ
export function engWhale(data) {
  if (!data || data.length < 40) {
    return { name: 'ظ†ظ‡ظ†ع¯ / Whale', valid: false, dir: 0, prob: 0.5, detail: 'ط¯ط§ط¯ظ‡ ظ†ط§ع©ط§ظپغŒ' };
  }
  const n = data.length;
  const look = Math.min(60, n);
  const base = data.slice(n - look);
  const vols = base.map(c => Math.max(0, c.volume || 0));
  const sorted = vols.slice().sort((a, b) => a - b);
  const medVol = sorted[Math.floor(sorted.length / 2)] || 1;
  const meanVol = vols.reduce((a, b) => a + b, 0) / vols.length || 1;
  let varSum = 0;
  for (let i = 0; i < vols.length; i++) {
    const d = vols[i] - meanVol;
    varSum += d * d;
  }
  const stdVol = Math.sqrt(varSum / vols.length) || meanVol * 0.3;
  let atrSum = 0, atrN = 0;
  for (let i = Math.max(1, n - 20); i < n; i++) {
    atrSum += Math.max(
      data[i].high - data[i].low,
      Math.abs(data[i].high - data[i - 1].close),
      Math.abs(data[i].low - data[i - 1].close)
    );
    atrN++;
  }
  const atr = atrN ? atrSum / atrN : data[n - 1].close * 0.005;
  function splitVol(c) {
    const range = Math.max(c.high - c.low, 1e-12);
    const v = c.volume || 0;
    const buyFrac = Math.max(0.05, Math.min(0.95, (c.close - c.low) / range));
    return { buy: v * buyFrac, sell: v * (1 - buyFrac), range, body: c.close - c.open };
  }
  let score = 0;
  let confBoost = 0;
  const events = [];
  const lookback = Math.min(8, n - 1);
  for (let k = 0; k < lookback; k++) {
    const i = n - 1 - k;
    if (i < 1) continue;
    const c = data[i];
    const v = c.volume || 0;
    if (v <= 0) continue;
    const rvol = v / medVol;
    const z = (v - meanVol) / stdVol;
    const ageDecay = Math.exp(-0.22 * k);
    if (z < 1.45 && rvol < 1.85) continue;
    const { buy, sell, range, body } = splitVol(c);
    const bodyAbs = Math.abs(body);
    const bodyRatio = bodyAbs / Math.max(range, 1e-12);
    const atrRatio = range / Math.max(atr, 1e-12);
    const spikeStr = Math.min(1.4, Math.max(0, (z - 1.5) / 3) * 0.6 + Math.max(0, (rvol - 2) / 4) * 0.5);
    if (bodyRatio >= 0.45 && atrRatio >= 0.85) {
      const dirSign = body >= 0 ? 1 : -1;
      const w = spikeStr * (0.7 + bodyRatio * 0.5) * ageDecay;
      score += dirSign * w * 0.55;
      confBoost += w * 0.15;
      if (k <= 2) {
        events.push((dirSign > 0 ? 'ًںں¢ ط¶ط±ط¨ظ‡' : 'ًں”´ ط¶ط±ط¨ظ‡') + ' RVOLأ—' + rvol.toFixed(1) + ' z=' + z.toFixed(1));
      }
    } else if (bodyRatio <= 0.28 && atrRatio >= 0.6) {
      const mid = (c.high + c.low) / 2;
      const absorbDir = c.close >= mid ? 1 : -1;
      const w = spikeStr * 0.7 * ageDecay;
      score += absorbDir * w * 0.4;
      confBoost += w * 0.1;
      if (k <= 2) {
        events.push((absorbDir > 0 ? 'ًںں¢ ط¬ط°ط¨' : 'ًں”´ ط¬ط°ط¨') + ' RVOLأ—' + rvol.toFixed(1));
      }
    } else {
      const delta = buy - sell;
      const dirSign = delta >= 0 ? 1 : -1;
      const w = spikeStr * 0.45 * ageDecay;
      score += dirSign * w * 0.35;
      if (k === 0 && rvol >= 3) {
        events.push((dirSign > 0 ? 'ًںں¢' : 'ًں”´') + ' volأ—' + rvol.toFixed(1));
      }
    }
  }
  let deltaSum = 0, volSum = 0;
  for (let i = n - lookback; i < n; i++) {
    if (i < 0) continue;
    const s = splitVol(data[i]);
    deltaSum += s.buy - s.sell;
    volSum += (data[i].volume || 0);
  }
  if (volSum > 0) {
    const deltaNorm = deltaSum / volSum;
    if (Math.abs(deltaNorm) > 0.18) {
      score += Math.max(-1, Math.min(1, deltaNorm * 1.4)) * 0.25;
      if (Math.abs(deltaNorm) > 0.28) {
        events.push((deltaNorm > 0 ? 'خ”ط®ط±غŒط¯' : 'خ”ظپط±ظˆط´') + ' ' + (deltaNorm * 100).toFixed(0) + '%');
      }
    }
  }
  const last = data[n - 1];
  const lastRvol = (last.volume || 0) / medVol;
  let localHi = last.high, localLo = last.low;
  for (let i = n - 15; i < n; i++) {
    if (i < 0) continue;
    if (data[i].high > localHi) localHi = data[i].high;
    if (data[i].low < localLo) localLo = data[i].low;
  }
  if (lastRvol >= 2.5) {
    const nearHigh = last.high >= localHi * 0.998;
    const nearLow = last.low <= localLo * 1.002;
    if (nearHigh && last.close < last.open) {
      score -= 0.35;
      events.push('âڑ، climax ظپط±ظˆط´ ط³ظ‚ظپ');
      confBoost += 0.12;
    } else if (nearLow && last.close > last.open) {
      score += 0.35;
      events.push('âڑ، climax ط®ط±غŒط¯ ع©ظپ');
      confBoost += 0.12;
    }
  }
  let runBuy = 0, runSell = 0;
  for (let i = n - 1; i >= n - 6 && i >= 0; i--) {
    const s = splitVol(data[i]);
    if ((data[i].volume || 0) < medVol * 0.85) break;
    if (s.buy > s.sell * 1.08) {
      if (runSell > 0) break;
      runBuy++;
    } else if (s.sell > s.buy * 1.08) {
      if (runBuy > 0) break;
      runSell++;
    } else break;
  }
  if (runBuy >= 3) {
    score += Math.min(0.4, runBuy * 0.1);
    events.push('ط§ظ†ط¨ط§ط´طھأ—' + runBuy);
  }
  if (runSell >= 3) {
    score -= Math.min(0.4, runSell * 0.1);
    events.push('طھظˆط²غŒط¹أ—' + runSell);
  }
  const lastRange = last.high - last.low;
  if (lastRange > atr * 1.8 && lastRvol >= 1.6) {
    const shockDir = last.close >= last.open ? 1 : -1;
    const mag = Math.min(0.45, (lastRange / atr - 1.5) * 0.2 + (lastRvol - 1.5) * 0.08);
    score += shockDir * mag;
    events.push('âڑ، ط´ظˆع© ' + (shockDir > 0 ? 'طµط¹ظˆط¯غŒ' : 'ظ†ط²ظˆظ„غŒ') + ' أ—' + (lastRange / atr).toFixed(1) + 'ATR');
    confBoost += 0.1;
  }
  try {
    const Sref = (typeof window !== 'undefined' && window.S) ? window.S : null;
    if (Sref && typeof Sref.obImbalance === 'number' &&
        Sref.obUpdatedAt && (Date.now() - Sref.obUpdatedAt) < 15000) {
      const imb = Sref.obImbalance;
      if (Math.abs(imb) >= 0.22) {
        score += Math.max(-1, Math.min(1, imb * 1.2)) * 0.3;
        events.push((imb > 0 ? 'ًں“ک bidâ†‘' : 'ًں“• askâ†‘') + ' ' + (Math.abs(imb) * 100).toFixed(0) + '%');
        confBoost += 0.08;
      }
    }
  } catch (e) {}
  score = Math.max(-1, Math.min(1, score));
  const active = Math.abs(score) >= 0.16 || events.length >= 1;
  const absScore = Math.abs(score);
  const prob = active
    ? Math.max(0.48, Math.min(0.85, 0.5 + absScore * 0.32 + confBoost * 0.25))
    : 0.5;
  const sideLabel = score > 0.12 ? 'ط®ط±غŒط¯/طµط¹ظˆط¯غŒ' : score < -0.12 ? 'ظپط±ظˆط´/ظ†ط²ظˆظ„غŒ' : 'ط®ظ†ط«غŒ';
  const pctLabel = Math.round(Math.min(99, Math.abs(score) * 100));
  const head = active ? (sideLabel + ' ' + pctLabel + '%') : 'ط¢ط±ط§ظ…';
  return {
    name: 'ظ†ظ‡ظ†ع¯ / Whale', valid: active,
    dir: active ? score : 0, prob,
    detail: active
      ? (head + (events.length ? ' آ· ' + events.slice(0, 3).join(' آ· ') : ''))
      : ('ط¢ط±ط§ظ… آ· medVol=' + (medVol >= 1 ? medVol.toFixed(0) : medVol.toFixed(3))),
    whale: active, whaleScore: score, events,
    metrics: { medVol, meanVol, lastRvol: +lastRvol.toFixed(2), atr: +atr.toFixed(4) }
  };
}

// â•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گ
// غ±غ·) ًں†• Bollinger Bands
// â•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گ
export function engBollinger(data) {
  if (!data || data.length < 30) {
    return { name: 'Bollinger', valid: false, dir: 0, prob: 0.5, detail: 'ط¯ط§ط¯ظ‡ ظ†ط§ع©ط§ظپغŒ' };
  }
  const period = 20, mult = 2.0;
  const closes = data.map(c => c.close);
  const n = closes.length;
  const sma = [], std = [];
  for (let i = 0; i < n; i++) {
    if (i < period - 1) { sma.push(null); std.push(null); continue; }
    let sum = 0;
    for (let j = i - period + 1; j <= i; j++) sum += closes[j];
    const mean = sum / period;
    sma.push(mean);
    let sumSq = 0;
    for (let j = i - period + 1; j <= i; j++) sumSq += (closes[j] - mean) ** 2;
    std.push(Math.sqrt(sumSq / period));
  }
  const i = n - 1;
  if (sma[i] == null || std[i] == null) {
    return { name: 'Bollinger', valid: false, dir: 0, prob: 0.5, detail: 'SMA/Std طµظپط±' };
  }
  const upper = sma[i] + mult * std[i];
  const lower = sma[i] - mult * std[i];
  const price = closes[i];
  const bbPos = (price - lower) / (upper - lower || 1e-9);
  const bandwidth = (upper - lower) / (sma[i] || 1);
  let dir = 0, prob = 0.5, detail = '';
  if (bbPos > 0.95) { dir = -0.45; prob = 0.62; detail = 'ط¨ط§ظ†ط¯ ط¨ط§ظ„ط§ آ· ط§ط­طھظ…ط§ظ„ ط¨ط±ع¯ط´طھ'; }
  else if (bbPos < 0.05) { dir = 0.45; prob = 0.62; detail = 'ط¨ط§ظ†ط¯ ظ¾ط§غŒغŒظ† آ· ط§ط­طھظ…ط§ظ„ ط¨ط±ع¯ط´طھ'; }
  else if (bbPos > 0.75) { dir = -0.20; prob = 0.55; detail = 'ظ†ط²ط¯غŒع© ط¨ط§ظ„ط§'; }
  else if (bbPos < 0.25) { dir = 0.20; prob = 0.55; detail = 'ظ†ط²ط¯غŒع© ظ¾ط§غŒغŒظ†'; }
  else { dir = 0; prob = 0.5; detail = 'ط¯ط§ط®ظ„ ط¨ط§ظ†ط¯ آ· ط®ظ†ط«غŒ'; }
  if (bandwidth < 0.02 && Math.abs(dir) < 0.1) detail += ' آ· Squeeze';
  return {
    name: 'Bollinger', valid: true,
    dir: Math.max(-1, Math.min(1, dir)),
    prob: Math.max(0.35, Math.min(0.75, prob)),
    detail: detail + ' آ· BB%=' + bbPos.toFixed(2) + ' آ· BW=' + (bandwidth * 100).toFixed(1) + '%',
    bbPos, upper, lower, bandwidth
  };
}

// â•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گ
// غ±غ¸) ًں†• Fibonacci Retracement
// â•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گ
export function engFibonacci(data) {
  if (!data || data.length < 60) {
    return { name: 'Fibonacci', valid: false, dir: 0, prob: 0.5, detail: 'ط¯ط§ط¯ظ‡ ظ†ط§ع©ط§ظپغŒ' };
  }
  const n = data.length, swing = 5;
  let lastHigh = null, lastLow = null;
  for (let i = n - 1; i >= Math.max(0, n - 120); i--) {
    let isH = true, isL = true;
    for (let j = i - swing; j <= Math.min(n - 1, i + swing); j++) {
      if (j === i) continue;
      if (data[j].high >= data[i].high) isH = false;
      if (data[j].low <= data[i].low) isL = false;
    }
    if (isH && !lastHigh) lastHigh = { i, price: data[i].high };
    if (isL && !lastLow) lastLow = { i, price: data[i].low };
    if (lastHigh && lastLow) break;
  }
  if (!lastHigh || !lastLow) {
    return { name: 'Fibonacci', valid: false, dir: 0, prob: 0.5, detail: 'swing غŒط§ظپطھ ظ†ط´ط¯' };
  }
  const price = data[n - 1].close;
  const isUpTrend = lastHigh.i > lastLow.i;
  const diff = Math.abs(lastHigh.price - lastLow.price);
  if (diff < 1e-9) {
    return { name: 'Fibonacci', valid: false, dir: 0, prob: 0.5, detail: 'swing طµظپط±' };
  }
  const levels = {};
  const fibLevels = [0, 0.236, 0.382, 0.5, 0.618, 0.786, 1];
  fibLevels.forEach(lvl => {
    levels[lvl] = isUpTrend
      ? lastHigh.price - diff * lvl
      : lastLow.price + diff * lvl;
  });
  let dir = 0, prob = 0.5, detail = '';
  const fibPos = isUpTrend
    ? (lastHigh.price - price) / diff
    : (price - lastLow.price) / diff;
  if (fibPos > 0.2 && fibPos < 0.4) {
    dir = isUpTrend ? 0.65 : -0.65; prob = 0.68; detail = 'ط§طµظ„ط§ط­ 0.382 آ· ظˆط±ظˆط¯ ظ¾ظˆظ„ط¨ع©';
  } else if (fibPos >= 0.4 && fibPos < 0.55) {
    dir = isUpTrend ? 0.55 : -0.55; prob = 0.62; detail = 'ط§طµظ„ط§ط­ 0.5 آ· ظ…غŒط§ظ†â€Œط±ط§ظ‡';
  } else if (fibPos >= 0.55 && fibPos < 0.68) {
    dir = isUpTrend ? 0.70 : -0.70; prob = 0.72; detail = 'ط§طµظ„ط§ط­ 0.618 آ· ط·ظ„ط§غŒغŒ';
  } else if (fibPos >= 0.68 && fibPos < 0.82) {
    dir = isUpTrend ? 0.40 : -0.40; prob = 0.58; detail = 'ط§طµظ„ط§ط­ 0.786 آ· ط¢ط®ط±غŒظ† ظپط±طµطھ';
  } else if (fibPos < 0.1) {
    dir = isUpTrend ? 0.25 : -0.25; prob = 0.55; detail = 'ظ†ط²ط¯غŒع© High آ· ط§ط¯ط§ظ…ظ‡ ط±ظˆظ†ط¯';
  } else {
    dir = 0; prob = 0.5; detail = 'ط®ط§ط±ط¬ ط§ط² ط³ط·ظˆط­ ظپغŒط¨ظˆظ†ط§ع†غŒ';
  }
  return {
    name: 'Fibonacci', valid: true,
    dir: Math.max(-1, Math.min(1, dir)),
    prob: Math.max(0.35, Math.min(0.78, prob)),
    detail: detail + ' آ· fib=' + fibPos.toFixed(2) + ' آ· ' + (isUpTrend ? 'طµط¹ظˆط¯غŒ' : 'ظ†ط²ظˆظ„غŒ'),
    fibPos, levels, isUpTrend
  };
}

// â•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گ
// ًں“¦ Export ظ†ظ‡ط§غŒغŒ
// â•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گâ•گ
export const enginesV6 = [
  engCVD,
  engVWAP,
  engSRLevels,
  engMTF,
  engPatternSim,
  engWhale,
  engBollinger,   // ًں†•
  engFibonacci    // ًں†•
];

========== js\lab\lab-forecast-v6.js ==========
/**
 * js/lab/lab-forecast-v6.js
 * ظ¾غŒط´â€Œط¨غŒظ†غŒ ظˆط§ظ‚ط¹â€Œع¯ط±ط§غŒط§ظ†ظ‡ + ط¨ط§ظ†ط¯ ط§ط·ظ…غŒظ†ط§ظ† + ظˆط²ظ†â€Œط¯ظ‡غŒ walk-forward
 */

/**
 * Walk-forward ع©ظˆطھط§ظ‡ ط¨ط±ط§غŒ ظ‡ط± ظ…ظˆطھظˆط± â†’ ظˆط²ظ† ظ¾ظˆغŒط§
 * acc ظ†ط²ط¯غŒع© 0.5 = ظˆط²ظ† ظ¾ط§غŒظ‡طŒ ط¨ط§ظ„ط§طھط± = ظˆط²ظ† ط¨غŒط´طھط±
 */
export function computeEngineWeights(data, engineFns, opts = {}) {
  const weights = {};
  if (!data || data.length < 80) return weights;

  const horizon = opts.horizon || 1; // ط¬ظ‡طھ ع©ظ†ط¯ظ„ ط¨ط¹ط¯غŒ
  const start = Math.max(50, data.length - 60);
  const minSamples = 8;

  for (const item of engineFns) {
    const name = item.name;
    const fn = item.fn;
    let hits = 0, total = 0;

    for (let i = start; i < data.length - horizon; i++) {
      try {
        const win = data.slice(0, i + 1);
        const r = fn.length > 1 ? fn(win, 8) : fn(win);
        if (!r || !r.valid || Math.abs(r.dir) < 0.12) continue;
        const predUp = r.dir > 0;
        const actual = data[i + horizon].close > data[i].close;
        total++;
        if (predUp === actual) hits++;
      } catch (e) { /* skip */ }
    }

    if (total >= minSamples) {
      const acc = hits / total;
      // ظˆط²ظ†: 0.5 â†’ 0.7 طŒ 0.65 â†’ 1.4 طŒ 0.4 â†’ 0.45
      const w = Math.max(0.4, Math.min(1.6, 0.5 + (acc - 0.5) * 3.5));
      weights[name] = { acc, samples: total, weight: w };
    } else {
      weights[name] = { acc: 0.5, samples: total, weight: 1.0 };
    }
  }

  return weights;
}

/**
 * ط³ط§ط®طھ ط¨ط§ظ†ط¯ ط§ط·ظ…غŒظ†ط§ظ† upper/lower ط§ط² forecast ظ…ط±ع©ط²غŒ
 * ط¹ط±ط¶ ط¨ط§ظ†ط¯ ط¨ط§ ATR ظˆ ط¹ط¯ظ…â€Œظ‚ط·ط¹غŒطھ (1 - confidence) ط±ط´ط¯ ظ…غŒâ€Œع©ظ†ط¯
 */
export function buildConfidenceBands(forecast, data, confidenceScore) {
  if (!forecast || !forecast.length || !data || !data.length) {
    return { upper: [], lower: [], mid: forecast || [] };
  }

  // ATR ط§ط®غŒط±
  let atrSum = 0;
  const n = data.length;
  const atrN = Math.min(14, n - 1);
  for (let i = n - atrN; i < n; i++) {
    if (i < 1) continue;
    atrSum += Math.max(
      data[i].high - data[i].low,
      Math.abs(data[i].high - data[i - 1].close),
      Math.abs(data[i].low - data[i - 1].close)
    );
  }
  const atr = atrSum / atrN || data[n - 1].close * 0.008;

  // conf 0..100 â†’ uncertainty 0.35..1.2
  const conf = Math.max(0, Math.min(100, confidenceScore || 50));
  const uncertainty = 0.35 + (1 - conf / 100) * 0.85;

  const upper = [];
  const lower = [];
  const mid = [];

  for (let i = 0; i < forecast.length; i++) {
    const f = forecast[i];
    // ط¨ط§ظ†ط¯ ط¨ط§ ط§ظپظ‚ ط¨ط§ط² ظ…غŒâ€Œط´ظˆط¯ (âˆڑt)
    const expand = Math.sqrt(i + 1) * uncertainty;
    const half = atr * 0.55 * expand;

    const midClose = f.close;
    upper.push({
      time: f.time,
      value: +(midClose + half).toFixed(8)
    });
    lower.push({
      time: f.time,
      value: +(midClose - half).toFixed(8)
    });
    mid.push({ ...f });
  }

  return { upper, lower, mid, atr, uncertainty };
}

/**
 * ظ¾غŒط´â€Œط¨غŒظ†غŒ ع†ظ†ط¯ظ…ط³غŒط±ظ‡ ظˆط§ظ‚ط¹â€Œع¯ط±ط§غŒط§ظ†ظ‡
 * - ظ…ط³غŒط± ظ…ط±ع©ط²غŒ ط§ط² Lab forecast
 * - غ³ ظ…ط³غŒط± ع©ظ…ع©غŒ ط¨ط§ ظ†ظˆغŒط² ع©ظ†طھط±ظ„â€Œط´ط¯ظ‡ â†’ ظ…غŒط§ظ†ع¯غŒظ†
 * - ط¬ط°ط¨ ط¨ظ‡ S/R ط§ع¯ط± ظ†ط²ط¯غŒع© ط¨ط§ط´ط¯
 * - decay drift ط¨ط§ ط§ظپظ‚
 */
export function refineForecastRealistic(baseForecast, data, opts = {}) {
  // Order Flow soft bias on path direction
  try {
    const of = opts.ofFeatures || (typeof window !== 'undefined' && window.S && window.S.ofFeatures);
    if (of && typeof of.ofBias === 'number' && Math.abs(of.ofBias) > 0.05) {
      const d0 = Number(opts.dir) || 0;
      opts = Object.assign({}, opts, {
        dir: Math.max(-1, Math.min(1, d0 * 0.75 + of.ofBias * 0.25))
      });
    } else if (of && of.ofSignal === 'BUY') {
      opts = Object.assign({}, opts, { dir: Math.max(Number(opts.dir) || 0, 0.15) });
    } else if (of && of.ofSignal === 'SELL') {
      opts = Object.assign({}, opts, { dir: Math.min(Number(opts.dir) || 0, -0.15) });
    }
  } catch (_e) {}

  if (!baseForecast || !baseForecast.length || !data || data.length < 20) {
    return baseForecast || [];
  }

  const last = data[data.length - 1];
  const dir = opts.dir || 0;
  const strength = Math.min(1, Math.abs(dir));
  const conf = opts.confidence || 50;

  // ATR + ط±عکغŒظ… ظ†ظˆط³ط§ظ† (ط¨ط±ط§غŒ ظ†ظˆط³ط§ظ†ط§طھ ط¨ط²ط±ع¯)
  let atrSum = 0;
  for (let i = Math.max(1, data.length - 14); i < data.length; i++) {
    atrSum += Math.max(
      data[i].high - data[i].low,
      Math.abs(data[i].high - data[i - 1].close),
      Math.abs(data[i].low - data[i - 1].close)
    );
  }
  const atr = atrSum / 14 || last.close * 0.008;

  // ATR ع©ظˆطھط§ظ‡ vs ط¨ظ„ظ†ط¯ â†’ ط±عکغŒظ… ظ¾ط±ظ†ظˆط³ط§ظ†
  let atrShort = 0, atrLong = 0, ns = 0, nl = 0;
  for (let i = Math.max(1, data.length - 5); i < data.length; i++) {
    atrShort += Math.max(data[i].high - data[i].low, 1e-12); ns++;
  }
  for (let i = Math.max(1, data.length - 30); i < data.length; i++) {
    atrLong += Math.max(data[i].high - data[i].low, 1e-12); nl++;
  }
  atrShort = ns ? atrShort / ns : atr;
  atrLong = nl ? atrLong / nl : atr;
  const volExpand = atrLong > 0 ? atrShort / atrLong : 1; // >1.3 = ط§ظ†ط¨ط³ط§ط· ظ†ظˆط³ط§ظ†
  const highVol = volExpand >= 1.25 || atr > last.close * 0.012;
  // ط§ط³ظ¾ط§غŒع© ط­ط¬ظ… ط§ط®غŒط±
  const vols = data.slice(-20).map(c => c.volume || 0);
  const avgV = vols.reduce((a, b) => a + b, 0) / (vols.length || 1) || 1;
  const lastVolRatio = (last.volume || 0) / avgV;
  const whaleVol = lastVolRatio >= 2.2;

  // ظ†ط²ط¯غŒع©â€Œطھط±غŒظ† S/R ط³ط§ط¯ظ‡ ط§ط² swing
  let support = null, resist = null;
  const swing = 3;
  for (let i = swing; i < data.length - 1; i++) {
    let isL = true, isH = true;
    for (let j = i - swing; j <= Math.min(data.length - 1, i + swing); j++) {
      if (j === i) continue;
      if (data[j].low <= data[i].low) isL = false;
      if (data[j].high >= data[i].high) isH = false;
    }
    if (isL && data[i].low < last.close) support = data[i].low;
    if (isH && data[i].high > last.close) resist = resist == null ? data[i].high : Math.min(resist, data[i].high);
  }

  // ظ…غŒط§ظ†ع¯غŒظ† ع†ظ†ط¯ ظ…ط³غŒط±: base + ع©ظ…غŒ ظ†ظˆغŒط²
  const paths = 5;
  const pathCloses = baseForecast.map(() => []);

  let seed = ((last.time || 1) ^ Math.floor(last.close * 100) ^ Math.floor(conf)) >>> 0;
  const rnd = () => {
    seed = (seed * 1664525 + 1013904223) >>> 0;
    return seed / 4294967296;
  };

  for (let p = 0; p < paths; p++) {
    let px = last.close;
    for (let i = 0; i < baseForecast.length; i++) {
      const target = baseForecast[i].close;
      const decay = Math.exp(-0.04 * i);
      // pull ط¨ظ‡ ظ…ط³غŒط± ظ¾ط§غŒظ‡ + ظ†ظˆغŒط² ع©ظˆع†ع© ظ…طھظ†ط§ط³ط¨ ط¨ط§ (1-conf)
      const noiseScale = (1 - conf / 100) * 0.35 + 0.08;
      const noise = (rnd() - 0.5) * 2 * atr * noiseScale * decay;
      let c = px * 0.25 + target * 0.75 + noise;

      // ط¢ظ‡ظ†â€Œط±ط¨ط§غŒ S/R
      if (support && Math.abs(c - support) < atr * 0.8 && c < px) {
        c = c * 0.7 + support * 0.3; // ط¨ط±ع¯ط´طھ ط§ط² ط­ظ…ط§غŒطھ
      }
      if (resist && Math.abs(c - resist) < atr * 0.8 && c > px) {
        c = c * 0.7 + resist * 0.3;
      }

      // ظ…ط­ط¯ظˆط¯غŒطھ ط­ط±ع©طھ غŒع© ع©ظ†ط¯ظ„ â€” ط¯ط± ط±عکغŒظ… ظ¾ط±ظ†ظˆط³ط§ظ† / ظ†ظ‡ظ†ع¯ ط¨ط§ط²طھط±
      const volBoost = highVol ? 1.55 : 1;
      const whaleBoost = whaleVol ? 1.35 : 1;
      const maxStep = atr * (0.9 + strength * 0.55) * volBoost * whaleBoost;
      if (c > px + maxStep) c = px + maxStep;
      if (c < px - maxStep) c = px - maxStep;

      pathCloses[i].push(c);
      px = c;
    }
  }

  // â”€â”€ ظ‚ط§ظ„ط¨â€Œظ‡ط§غŒ ظ‡ظ†ط¯ط³غŒ ط§ط² ع©ظ†ط¯ظ„â€Œظ‡ط§غŒ طھط§ط±غŒط®غŒ (ط¨ط¯ظ†ظ‡ + ط³ط§غŒظ‡ ط¨ط§ظ„ط§/ظ¾ط§غŒغŒظ†) â”€â”€
  const templates = [];
  const look = Math.min(60, data.length);
  for (let i = data.length - look; i < data.length; i++) {
    const c = data[i];
    const tr = Math.max(c.high - c.low, atr * 0.15);
    if (tr <= 0) continue;
    const body = Math.abs(c.close - c.open);
    templates.push({
      bull: c.close >= c.open,
      bodyRatio: Math.max(0.12, Math.min(0.85, body / tr)),
      upRatio: Math.max(0.02, (c.high - Math.max(c.open, c.close)) / tr),
      dnRatio: Math.max(0.02, (Math.min(c.open, c.close) - c.low) / tr),
      tr
    });
  }
  if (!templates.length) {
    templates.push({ bull: true, bodyRatio: 0.45, upRatio: 0.25, dnRatio: 0.25, tr: atr });
  }

  const trsSorted = templates.map(t => t.tr).sort((a, b) => a - b);
  const pct = (p) => {
    if (!trsSorted.length) return atr;
    const idx = Math.min(trsSorted.length - 1, Math.max(0, Math.floor(p * (trsSorted.length - 1))));
    return trsSorted[idx] || atr;
  };
  const medTR = pct(0.5);
  const p30TR = pct(0.30);  // ع©ظپ ط·ط¨غŒط¹غŒ ط¯ط§ظ…ظ†ظ‡
  const p70TR = pct(0.70);  // ط¯ط§ظ…ظ†ظ‡ ظ…ط¹ظ…ظˆظ„ ط¨ط§ظ„ط§
  const p90TR = pct(0.90);  // ط¯ط§ظ…ظ†ظ‡ ط¨ط²ط±ع¯ طھط§ط±غŒط®غŒ

  // ط¯ط§ظ…ظ†ظ‡ ط§ط®غŒط± (غµ ع©ظ†ط¯ظ„) â€” ط§ع¯ط± ط´ظˆع© طھط§ط²ظ‡ ط±ط® ط¯ط§ط¯ظ‡طŒ ظ¾غŒط´â€Œط¨غŒظ†غŒ ظ‡ظ… ط¨ط²ط±ع¯ ط¨ط§ط´ط¯
  let recentTR = 0;
  for (let i = Math.max(0, data.length - 5); i < data.length; i++) {
    recentTR = Math.max(recentTR, data[i].high - data[i].low);
  }
  if (recentTR < atr) recentTR = atr;

  // ط³ط§ط®طھ ع©ظ†ط¯ظ„ ظ†ظ‡ط§غŒغŒ â€” OHLC ع©ط§ظ…ظ„ ظˆ ط·ط¨غŒط¹غŒ ظ…ط«ظ„ طھط§ط±غŒط®غŒ
  const out = [];
  let prev = last.close;
  for (let i = 0; i < baseForecast.length; i++) {
    const arr = pathCloses[i].slice().sort((a, b) => a - b);
    const mid = arr[Math.floor(arr.length / 2)];
    const o = prev;
    let c = mid;
    const isBull = c >= o;

    // ط§ظ†طھط®ط§ط¨ ظ‚ط§ظ„ط¨ ظ‡ظ…â€Œط¬ظ‡طھ ط§ط² طھط§ط±غŒط®
    let pool = templates.filter(t => t.bull === isBull);
    if (pool.length < 2) pool = templates;
    const tpl = pool[Math.floor(rnd() * pool.length)];

    // â”€â”€ ط¯ط§ظ…ظ†ظ‡ ظˆط§ظ‚ط¹غŒ: طھط±ع©غŒط¨ ظ…غŒط§ظ†ظ‡ طھط§ط±غŒط®غŒ + ATR + ط´ظˆع© ط§ط®غŒط± â”€â”€
    const regimeScale = highVol ? (1.2 + Math.min(0.85, (volExpand - 1) * 0.9)) : 1;
    const whaleScale = whaleVol ? 1.3 : 1;
    // ظ†ظ…ظˆظ†ظ‡â€Œع¯غŒط±غŒ ط§ط² طھظˆط²غŒط¹ ظˆط§ظ‚ط¹غŒ TR (ظ†ظ‡ ظپظ‚ط· ظ…غŒط§ظ†ظ‡)
    const sampleTR = p30TR + rnd() * (p70TR - p30TR + 1e-12);
    let tr = sampleTR * (0.95 + rnd() * 0.35) * regimeScale * whaleScale;
    // ط§ع¯ط± ط­ط±ع©طھ close ط¨ط²ط±ع¯ ط§ط³طھطŒ ط¯ط§ظ…ظ†ظ‡ ط±ط§ ط­ط¯ط§ظ‚ظ„ ط¨ظ‡ ط§ظ†ط¯ط§ط²ظ‡ ط­ط±ع©طھ ع©ظ†
    const move = Math.abs(c - o);
    if (move > tr * 0.7) tr = Math.max(tr, move / Math.max(0.28, tpl.bodyRatio * 0.9));
    // ط¨ط¹ط¯ ط§ط² ط´ظˆع© ط§ط®غŒط±: ط¯ط§ظ…ظ†ظ‡â€Œظ‡ط§ ظ†ط²ط¯غŒع© ط¨ظ‡ recentTR
    if (recentTR > medTR * 1.4) {
      tr = Math.max(tr, recentTR * (0.55 + rnd() * 0.45));
    }
    // ط¨ط¹ط¶غŒ ع©ظ†ط¯ظ„â€Œظ‡ط§ (â‰ˆغ²غµظھ) ط¯ط§ظ…ظ†ظ‡ p90 ط¯ط§ط±ظ†ط¯ â€” ظ…ط«ظ„ ط¨ط§ط²ط§ط± ظˆط§ظ‚ط¹غŒ
    if (rnd() < 0.25) tr = Math.max(tr, p90TR * (0.85 + rnd() * 0.4));
    if (highVol && rnd() < 0.4) tr *= 1.35 + rnd() * 0.55;

    // ط¨ط¯ظ†ظ‡ ط§ط² ظ†ط³ط¨طھ طھط§ط±غŒط®غŒ â€” ط­ط¯ط§ظ‚ظ„ ظ‚ط§ط¨ظ„â€Œط¯غŒط¯ظ†
    const bodyRatio = Math.max(0.22, Math.min(0.78, tpl.bodyRatio));
    let bodySize = Math.max(move, tr * bodyRatio * (0.75 + rnd() * 0.35));
    // ط¯ط± ط±ظˆظ†ط¯ ظ‚ظˆغŒ ط¨ط¯ظ†ظ‡ ط¨ط²ط±ع¯â€Œطھط±
    if (strength > 0.35) bodySize = Math.max(bodySize, tr * 0.45);
    if (isBull) c = o + bodySize * (0.75 + rnd() * 0.3);
    else c = o - bodySize * (0.75 + rnd() * 0.3);

    // ط³ط§غŒظ‡â€Œظ‡ط§ â€” ط­ط¯ط§ظ‚ظ„ ظˆط§ظ‚ط¹غŒ (ظ†ظ‡ ط®غŒظ„غŒ ع©ظˆع†ع©)
    let upWick = tr * Math.max(0.12, tpl.upRatio) * (0.85 + rnd() * 0.55);
    let dnWick = tr * Math.max(0.12, tpl.dnRatio) * (0.85 + rnd() * 0.55);
    // ط±ظˆظ†ط¯ ظ‚ظˆغŒ: ط³ط§غŒظ‡ ظ…ط®ط§ظ„ظپ ع©ظ…غŒ ع©ظˆع†ع©â€Œطھط± (ظ†ظ‡ ظ†طµظپ)
    if (strength > 0.45 && isBull && dir > 0) dnWick *= 0.72;
    if (strength > 0.45 && !isBull && dir < 0) upWick *= 0.72;
    // طھط¶ظ…غŒظ†: ظ…ط¬ظ…ظˆط¹ ط³ط§غŒظ‡â€Œظ‡ط§ + ط¨ط¯ظ†ظ‡ â‰ˆ tr
    const bodyNow = Math.abs(c - o);
    const wickBudget = Math.max(tr - bodyNow, tr * 0.25);
    if (upWick + dnWick < wickBudget * 0.7) {
      const scale = (wickBudget * 0.85) / Math.max(upWick + dnWick, 1e-12);
      upWick *= scale;
      dnWick *= scale;
    }

    let h = Math.max(o, c) + upWick;
    let l = Math.min(o, c) - dnWick;

    // ط­ط¯ط§ظ‚ظ„ ط¯ط§ظ…ظ†ظ‡ = p30 طھط§ط±غŒط®غŒ (ظ†ظ‡ ط®غŒظ„غŒ ع©ظˆع†ع©)
    const minRange = Math.max(p30TR * 0.9, atr * 0.55, medTR * 0.5);
    if (h - l < minRange) {
      const midP = (h + l) / 2;
      h = midP + minRange / 2;
      l = midP - minRange / 2;
      h = Math.max(h, o, c);
      l = Math.min(l, o, c);
    }

    // ط³ظ‚ظپ ظ…ظ†ط·ظ‚غŒ â‰ˆ 3.5 أ— ATR (ط§ط¬ط§ط²ظ‡ ظ†ظˆط³ط§ظ† ط¨ط²ط±ع¯)
    const maxRange = Math.max(medTR * 3.5, recentTR * 1.6, atr * 3);
    if (h - l > maxRange) {
      const midP = (h + l) / 2;
      h = midP + maxRange / 2;
      l = midP - maxRange / 2;
      h = Math.max(h, o, c);
      l = Math.min(l, o, c);
    }

    out.push({
      time: baseForecast[i].time,
      open: +o.toFixed(8),
      high: +h.toFixed(8),
      low: +l.toFixed(8),
      close: +c.toFixed(8)
    });
    prev = c;
  }

  return out;
}

/**
 * ط¬ظ…ط¹â€Œط¨ظ†ط¯غŒ ظ…طھظ†غŒ ط¨ط±ط§غŒ UI
 */
export function buildSignalSummary(unified, engineWeights) {
  const conf = Math.round(Number(unified.confidence) || 0);
  const dir = Number(unified.dir) || 0;
  const sig = unified.signal || 'HOLD';
  const agree = Math.round((Number(unified.agreement) || 0) * 100);

  const dirTxt = dir > 0.12 ? 'طµط¹ظˆط¯غŒ' : dir < -0.12 ? 'ظ†ط²ظˆظ„غŒ' : 'ط®ظ†ط«غŒ';
  const confPct = conf; // ظ‡ظ…غŒط´ظ‡ طµط­غŒط­

  let topEng = [];
  if (engineWeights) {
    topEng = Object.entries(engineWeights)
      .filter(([, v]) => v.samples >= 8)
      .sort((a, b) => b[1].acc - a[1].acc)
      .slice(0, 3)
      .map(([name, v]) => name + ' ' + Math.round(v.acc * 100) + '%');
  }

  const lines = [
    'ط³غŒع¯ظ†ط§ظ„: ' + sig + ' آ· ط¬ظ‡طھ: ' + dirTxt + ' (dir=' + dir.toFixed(2) + ')',
    'ط§ط·ظ…غŒظ†ط§ظ†: ' + confPct + '/100 آ· طھظˆط§ظپظ‚ ظ…ظˆطھظˆط±ظ‡ط§: ' + agree + '%',
    'ظ‡ط¯ظپ: ' + (unified.target ? Number(unified.target).toFixed(2) : 'â€”') +
      ' آ· ظ‚غŒظ…طھ: ' + (unified.currentPrice ? Number(unified.currentPrice).toFixed(2) : 'â€”')
  ];
  if (topEng.length) lines.push('ط¨ظ‡طھط±غŒظ† OOS ظ…ظˆطھظˆط±: ' + topEng.join(' آ· '));
  if (unified.reason) lines.push(unified.reason);

  return {
    confPct: confPct,
    dirTxt,
    signal: sig,
    agree: agree,
    text: lines.join('\n'),
    html: lines.map(function (l) { return '<div style="margin:2px 0">' + l + '</div>'; }).join('')
  };
}

========== js\lab\liquidation-engine.js ==========
/**
 * js/lab/liquidation-engine.js
 */
import { S } from '../core/state.js';

const LIQ_URL = 'http://127.0.0.1:5001';
const TIMEOUT_MS = 10000;
const CACHE_TTL_MS = 60000;

const cache = { lastResult: null, lastTime: 0 };

export async function fetchLiquidationZones(price, threshold = 1.0) {
  if (cache.lastResult && Date.now() - cache.lastTime < CACHE_TTL_MS) {
    return cache.lastResult;
  }
  try {
    const controller = new AbortController();
    const timeoutId = setTimeout(() => controller.abort(), TIMEOUT_MS);
    const url = `${LIQ_URL}/liquidation-zones?price=${price}&threshold=${threshold}`;
    const response = await fetch(url, { signal: controller.signal });
    clearTimeout(timeoutId);
    if (!response.ok) throw new Error(`HTTP ${response.status}`);
    const result = await response.json();
    cache.lastResult = result;
    cache.lastTime = Date.now();
    return result;
  } catch (e) {
    if (e.name === 'AbortError') { /* silent timeout */ }
    else console.log('[LIQ]', e.message);
    return { ok: false, error: e.message, zones: [] };
  }
}

export async function engLiquidation(data, currentPrice) {
  if (!data || data.length < 50) {
    return { name: 'Liquidation', valid: false, dir: 0, prob: 0.5, detail: 'ط¯ط§ط¯ظ‡ ظ†ط§ع©ط§ظپغŒ' };
  }
  const price = currentPrice || S.last || data[data.length - 1].close;
  if (!(price > 0)) {
    return { name: 'Liquidation', valid: false, dir: 0, prob: 0.5, detail: 'ظ‚غŒظ…طھ ظ†ط§ظ…ط¹طھط¨ط±' };
  }

  const result = await fetchLiquidationZones(price, 1.0);
  if (!result.ok || !result.proximity_zones || result.proximity_zones.length === 0) {
    return { name: 'Liquidation', valid: false, dir: 0, prob: 0.5, detail: 'ظ†ط§ط­غŒظ‡ ظ†ط²ط¯غŒع© ظ†غŒط³طھ' };
  }

  let longLiq = 0, shortLiq = 0, above = 0, below = 0;
  let longStr = 0, shortStr = 0;

  for (const z of result.proximity_zones) {
    if (z.side === 'LONG') {
        longLiq += z.usd;
        longStr += z.strength || 0;
    } else if (z.side === 'SHORT') {
        shortLiq += z.usd;
        shortStr += z.strength || 0;
    }
    if (z.direction === 'above') above++;
    else below++;
  }

  let dir = 0;
  // ًں†• ط§ط³طھظپط§ط¯ظ‡ ط§ط² ظ‚ط¯ط±طھ طھط±ع©غŒط¨غŒ (ط´ط§ظ…ظ„ ظپط§ظ†ط¯غŒظ†ع¯ ظˆ OI)
  if (shortStr > longStr * 1.5) dir = 0.6;
  else if (longStr > shortStr * 1.5) dir = -0.6;
  else if (shortLiq > longLiq * 1.5) dir = 0.45;
  else if (longLiq > shortLiq * 1.5) dir = -0.45;
  else if (above > below) dir = 0.3;
  else if (below > above) dir = -0.3;

  const strength = Math.min(1, (longStr + shortStr) / 1.5);
  const prob = Math.max(0.35, Math.min(0.75, 0.5 + dir * 0.25));

  return {
    name: 'Liquidation', valid: true, dir, prob, strength,
    detail: `${result.proximity_zones.length} ظ†ط§ط­غŒظ‡ آ· LONG=$${(longLiq/1000).toFixed(0)}k آ· SHORT=$${(shortLiq/1000).toFixed(0)}k`,
    source: 'binance-liq',
  };
}

if (typeof window !== 'undefined') {
  window.engLiquidation = engLiquidation;
  window.fetchLiquidationZones = fetchLiquidationZones;
  console.log('[LIQ] engine module loaded');
}

========== js\lab\lstm-engine.js ==========
/**
 * js/lab/lstm-engine.js
 * ظ…ظˆطھظˆط± LSTM â€” ظ¾غŒط´â€Œط¨غŒظ†غŒ ع©ظ†ط¯ظ„ ط¨ط§ ط´ط¨ع©ظ‡ ط¹طµط¨غŒ
 */
import { S } from '../core/state.js';

const API_URL = 'http://127.0.0.1:5001';
const TIMEOUT_MS = 15000;

const cache = { lastRequest: null, lastResult: null, lastTime: 0 };
const CACHE_TTL_MS = 30000;

function buildHash(data) {
  if (!data || !data.length) return 'empty';
  const last = data[data.length - 1];
  return `${data.length}|${last.time}|${last.close.toFixed(2)}`;
}

export async function engLSTM(data) {
  if (!data || data.length < 50) {
    return { name: 'LSTM', valid: false, dir: 0, prob: 0.5, detail: 'ط¯ط§ط¯ظ‡ ظ†ط§ع©ط§ظپغŒ' };
  }

  const dataHash = buildHash(data);
  if (cache.lastResult && cache.lastRequest === dataHash && Date.now() - cache.lastTime < CACHE_TTL_MS) {
    return cache.lastResult;
  }

  const candles = data.slice(-50).map(c => ({
    time: Math.floor(c.time),
    open: +c.open, high: +c.high, low: +c.low, close: +c.close,
    volume: +(c.volume || 0),
  }));

  try {
    const controller = new AbortController();
    const timeoutId = setTimeout(() => controller.abort(), TIMEOUT_MS);

    const response = await fetch(`${API_URL}/predict-lstm`, {
      method: 'POST',
      headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify({ candles, horizon: 1 }),
      signal: controller.signal,
    });
    clearTimeout(timeoutId);

    if (!response.ok) {
      throw new Error(`HTTP ${response.status}`);
    }

    const result = await response.json();
    if (!result.ok || !result.forecast) {
      return { name: 'LSTM', valid: false, dir: 0, prob: 0.5, detail: 'ظ¾غŒط´â€Œط¨غŒظ†غŒ ط®ط§ظ„غŒ / ط³ط±ظˆط± ط®ط§ظ…ظˆط´' };
    }

    const lastPrice = +(S.last || candles[candles.length - 1].close);
    const predictedClose = +result.forecast.close;
    const change = (predictedClose - lastPrice) / lastPrice;

    let dir = Math.max(-1, Math.min(1, change * 100));
    const strength = Math.min(1, Math.abs(dir));
    const prob = Math.max(0.35, Math.min(0.80, 0.5 + dir * 0.25 + strength * 0.05));

    const engineResult = {
      name: 'LSTM', valid: true, dir, prob,
      detail: `LSTM آ· طھط؛غŒغŒط± ${(change * 100).toFixed(2)}%`,
      forecast: [{
        time: candles[candles.length - 1].time + 900,
        open: +result.forecast.open,
        high: +result.forecast.high,
        low: +result.forecast.low,
        close: +result.forecast.close,
      }],
      source: 'lstm',
    };

    cache.lastRequest = dataHash;
    cache.lastResult = engineResult;
    cache.lastTime = Date.now();

    console.log(`[LSTM] âœ… Prediction OK آ· dir=${dir.toFixed(2)} آ· change=${(change * 100).toFixed(2)}%`);
    return engineResult;
  } catch (e) {
    if (e.name === 'AbortError') {
      return { name: 'LSTM', valid: false, dir: 0, prob: 0.5, detail: 'Timeout' };
    }
    console.log('[LSTM] â„¹ï¸ڈ skip آ·', e.message || e, 'آ· (ط³ط±ظˆط± :5001 ط§ط®طھغŒط§ط±غŒ)');
    return { name: 'LSTM', valid: false, dir: 0, prob: 0.5, detail: `ط®ط·ط§: ${e.message.slice(0, 50)}` };
  }
}

if (typeof window !== 'undefined') {
  window.engLSTM = engLSTM;
  console.log('[LSTM] engine module loaded');
}

========== js\lab\meta-ensemble.js ==========
/**
 * meta-ensemble.js
 * Meta-Ensemble ط­ط±ظپظ‡â€Œط§غŒ ط¨ط±ط§غŒ طھط±ع©غŒط¨ ظ‡ظˆط´ظ…ظ†ط¯ ظ…ظˆطھظˆط±ظ‡ط§غŒ Lab
 * 
 * ظ‡ط¯ظپ:
 * - طھط¨ط¯غŒظ„ ط®ط±ظˆط¬غŒâ€Œظ‡ط§غŒ ظ¾ط±ط§ع©ظ†ط¯ظ‡ ظ…ظˆطھظˆط±ظ‡ط§ ط¨ظ‡ غŒع© ط§ط­طھظ…ط§ظ„ ع©ط§ظ„غŒط¨ط±ظ‡â€Œط´ط¯ظ‡
 * - غŒط§ط¯ع¯غŒط±غŒ ط¢ظ†ظ„ط§غŒظ† ط§ط² ظ†طھط§غŒط¬ ظˆط§ظ‚ط¹غŒ
 * - Fail-closed ظ‚ظˆغŒ ط±ظˆغŒ OOS ط¶ط¹غŒظپ
 * 
 * ظ†ط³ط®ظ‡: 1.0.0-expert
 */

import { S } from '../core/state.js';

const STORAGE_KEY = 'bitking_meta_ensemble_v1';
const MIN_SAMPLES_FOR_TRAIN = 40;
const MIN_OOS_SAMPLES = 22;          // ط³ط®طھâ€Œع¯غŒط±ط§ظ†ظ‡â€Œطھط±
const OOS_PRECISION_FLOOR = 0.552;   // ع©ظ…غŒ ط¨ط§ظ„ط§طھط± ط§ط² ظ‚ط¨ظ„
const ONLINE_LR = 0.042;
const WF_OOS_MIN_SAMPLES = 25;
const WF_OOS_MIN_ACC = 0.53;         // ط­ط¯ط§ظ‚ظ„ accuracy ط§ط² Walk-Forward

const FEATURE_NAMES = [
  'bias',                 // 0
  'core_dir',             // 1  ظ…غŒط§ظ†ع¯غŒظ† ظˆط²ظ†â€Œط¯ط§ط± ظ…ظˆطھظˆط±ظ‡ط§غŒ ط§طµظ„غŒ
  'bookt_dir',            // 2
  'kronos_dir',           // 3
  'agree',                // 4
  'regime_bull',          // 5
  'regime_bear',          // 6
  'atr_norm',             // 7  ATR / price
  'ema200_dist',          // 8
  'vol_surge',            // 9
  'structure_dir',        // 10
  'flow_dir',             // 11
  'engine_dispersion',    // 12  ظ¾ط±ط§ع©ظ†ط¯ع¯غŒ ط¢ط±ط§ط،
  'strong_count_norm'     // 13  طھط¹ط¯ط§ط¯ ظ…ظˆطھظˆط±ظ‡ط§غŒ ظ‚ظˆغŒ ظ†ط±ظ…ط§ظ„â€Œط´ط¯ظ‡
];

const DIM = FEATURE_NAMES.length;

// â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€
// State
// â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€
export const MetaEnsemble = {
  weights: null,          // Array(DIM)
  biasHistory: [],
  lastTrainTs: 0,
  lastOOS: null,
  ready: false,
  version: '1.0.0',
  samples: [],            // ط¨ط±ط§غŒ retrain batch
  onlineCount: 0
};

function defaultWeights() {
  // ط´ط±ظˆط¹ ظ…ط¹ظ‚ظˆظ„: bias ع©ظ…غŒ ظ…ط«ط¨طھطŒ core ظˆ bookt ظˆ agree ظˆط²ظ† ط¨ط§ظ„ط§طھط±
  const w = new Array(DIM).fill(0);
  w[0] = -0.15;           // bias
  w[1] = 1.35;            // core_dir
  w[2] = 1.55;            // bookt
  w[3] = 0.85;            // kronos
  w[4] = 1.25;            // agree
  w[5] = 0.35;            // regime_bull
  w[6] = -0.35;           // regime_bear
  w[7] = -0.40;           // atr ط¨ط§ظ„ط§ â†’ ط§ط­طھغŒط§ط·
  w[8] = 0.55;            // ema200_dist
  w[9] = 0.30;            // vol_surge
  w[10] = 0.70;           // structure
  w[11] = 0.60;           // flow
  w[12] = -0.55;          // dispersion ط¨ط§ظ„ط§ ط¨ط¯ ط§ط³طھ
  w[13] = 0.80;           // strong engines
  return w;
}

function loadState() {
  try {
    const raw = localStorage.getItem(STORAGE_KEY);
    if (!raw) {
      MetaEnsemble.weights = defaultWeights();
      return;
    }
    const o = JSON.parse(raw);
    if (o.weights && o.weights.length === DIM) {
      MetaEnsemble.weights = o.weights;
      MetaEnsemble.lastTrainTs = o.lastTrainTs || 0;
      MetaEnsemble.lastOOS = o.lastOOS || null;
      MetaEnsemble.onlineCount = o.onlineCount || 0;
      MetaEnsemble.ready = true;
    } else {
      MetaEnsemble.weights = defaultWeights();
    }
  } catch (e) {
    MetaEnsemble.weights = defaultWeights();
  }
}

function saveState() {
  try {
    localStorage.setItem(STORAGE_KEY, JSON.stringify({
      weights: MetaEnsemble.weights,
      lastTrainTs: MetaEnsemble.lastTrainTs,
      lastOOS: MetaEnsemble.lastOOS,
      onlineCount: MetaEnsemble.onlineCount,
      version: MetaEnsemble.version,
      at: Date.now()
    }));
  } catch (e) {}
}

loadState();

// â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€
// Helpers
// â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€
function sigmoid(z) {
  z = Math.max(-18, Math.min(18, z));
  return 1 / (1 + Math.exp(-z));
}

function clamp(v, a, b) {
  return Math.max(a, Math.min(b, v));
}

function safeDir(v) {
  if (v == null || isNaN(v)) return 0;
  return clamp(Number(v), -1, 1);
}

// â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€
// Feature Engineering
// â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€
/**
 * engines: ط¢ط±ط§غŒظ‡â€Œط§غŒ ط§ط² { name, dir, valid, prob?, strength? }
 * ctx: { regime, atr, price, ema200, volumeRatio, flowDir, agree }
 */
export function buildMetaFeatures(engines, ctx = {}) {
  const valid = (engines || []).filter(e => e && e.valid !== false);
  const byName = {};
  valid.forEach(e => {
    byName[e.name] = e;
  });

  // ظ…ظˆطھظˆط±ظ‡ط§غŒ ط§طµظ„غŒ (ط؛غŒط± ظ†ظˆغŒط²غŒ)
  const coreNames = ['طھع©ظ†غŒع©ط§ظ„', 'ط³ط§ط®طھط§ط± ط¨ط§ط²ط§ط±', 'ط­ط¬ظ…', 'MTF Confluence', 'S/R Levels', 'Bollinger', 'Fibonacci', 'PatternSim'];
  let coreNum = 0, coreDen = 0;
  coreNames.forEach(n => {
    const e = byName[n];
    if (e) {
      const d = safeDir(e.dir);
      const w = 1 + Math.abs(d) * 0.4;
      coreNum += d * w;
      coreDen += w;
    }
  });
  const coreDir = coreDen > 0 ? coreNum / coreDen : 0;

  const bookt = byName['Bookt'] || byName['BooktStrong'] || {};
  const kronos = byName['Kronos'] || {};
  const structure = byName['ط³ط§ط®طھط§ط± ط¨ط§ط²ط§ط±'] || byName['structure'] || {};
  const flow = byName['CVD/Flow'] || byName['ظ…غŒع©ط±ظˆط³ط§ط®طھط§ط±'] || {};

  // ظ¾ط±ط§ع©ظ†ط¯ع¯غŒ ط¢ط±ط§ط،
  const dirs = valid.map(e => safeDir(e.dir)).filter(d => Math.abs(d) > 0.08);
  let dispersion = 0;
  if (dirs.length >= 3) {
    const mean = dirs.reduce((a, b) => a + b, 0) / dirs.length;
    dispersion = Math.sqrt(dirs.reduce((s, d) => s + (d - mean) ** 2, 0) / dirs.length);
  }

  // طھط¹ط¯ط§ط¯ ظ…ظˆطھظˆط±ظ‡ط§غŒ ظ‚ظˆغŒ ظ‡ظ…â€Œط¬ظ‡طھ
  const strongThresh = 0.28;
  let strongBull = 0, strongBear = 0;
  valid.forEach(e => {
    const d = safeDir(e.dir);
    if (d > strongThresh) strongBull++;
    if (d < -strongThresh) strongBear++;
  });
  const strongCountNorm = (strongBull - strongBear) / Math.max(1, valid.length);

  const regime = (ctx.regime || 'range').toLowerCase();
  const price = ctx.price || (S.last || 1);
  const atr = ctx.atr || price * 0.008;
  const atrNorm = clamp(atr / price, 0.001, 0.08);
  const ema200 = ctx.ema200 || price;
  const ema200Dist = clamp((price - ema200) / price, -0.12, 0.12);

  const features = [
    1,                                      // bias
    clamp(coreDir, -1, 1),
    safeDir(bookt.dir),
    safeDir(kronos.dir),
    clamp(ctx.agree != null ? ctx.agree : 0.5, 0, 1),
    regime === 'bull' ? 1 : 0,
    regime === 'bear' ? 1 : 0,
    atrNorm * 20,                           // ظ…ظ‚غŒط§ط³â€Œط´ط¯ظ‡
    ema200Dist * 8,
    clamp(ctx.volumeRatio != null ? (ctx.volumeRatio - 1) : 0, -1.5, 2.5),
    safeDir(structure.dir),
    safeDir(ctx.flowDir != null ? ctx.flowDir : flow.dir),
    clamp(dispersion, 0, 1.2),
    clamp(strongCountNorm, -1, 1)
  ];

  return features;
}

// â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€
// Prediction
// â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€
export function metaPredict(features) {
  if (!MetaEnsemble.weights) loadState();
  const w = MetaEnsemble.weights;
  let z = 0;
  for (let i = 0; i < DIM; i++) {
    z += (w[i] || 0) * (features[i] || 0);
  }
  let pUp = sigmoid(z);
  // ط¨ط§ط²ط®ظˆط±ط¯ طھط³طھط± ع©ظ†ط¯ظ„ â†’ Meta (ط¬ظ‡طھ ظˆ ط§ط¹طھظ…ط§ط¯)
  try {
    const cal = (typeof window !== 'undefined' && (window.__predCal || (window.S && window.S.predCal))) || null;
    if (cal) {
      if (cal.dirBias) {
        pUp = clamp(pUp - Number(cal.dirBias) * 6, 0.02, 0.98);
      }
    }
  } catch (eCalMeta) {}
  let dir = (pUp - 0.5) * 2;
  let confidence = Math.round(clamp(Math.abs(pUp - 0.5) * 180 + 28, 18, 92));
  try {
    const cal = (typeof window !== 'undefined' && (window.__predCal || (window.S && window.S.predCal))) || null;
    if (cal && cal._lastDirAcc != null && cal.samples >= 30) {
      if (cal._lastDirAcc < 0.52) confidence = Math.max(18, confidence - 6);
      else if (cal._lastDirAcc >= 0.56) confidence = Math.min(92, confidence + 3);
    }
  } catch (e2) {}

  // OOS gate (ط³ط®طھâ€Œطھط± ط¯ط± ط­ط§ظ„طھ Strict Quality)
  let tradable = true;
  let gateReason = '';
  let floor = OOS_PRECISION_FLOOR;
  let minN = MIN_OOS_SAMPLES;
  try {
    if (typeof window !== 'undefined' && window.StrictQuality && window.StrictQuality.enabled) {
      floor = Math.max(floor, window.StrictQuality.oosFloor || 0.575);
      minN = Math.max(minN, 28);
    }
  } catch (_sq) {}
  if (MetaEnsemble.lastOOS && MetaEnsemble.lastOOS.valid) {
    if (MetaEnsemble.lastOOS.precision < floor) {
      tradable = false;
      gateReason = 'oos_precision_low';
    }
    if (MetaEnsemble.lastOOS.n < minN) {
      tradable = false;
      gateReason = 'oos_samples_low';
    }
  }

  let side = 'NO_TRADE';
  if (tradable) {
    if (pUp >= 0.58) side = pUp >= 0.68 ? 'STRONG_BUY' : 'BUY';
    else if (pUp <= 0.42) side = pUp <= 0.32 ? 'STRONG_SELL' : 'SELL';
  }

  return {
    pUp: +pUp.toFixed(4),
    dir: +dir.toFixed(4),
    confidence,
    side,
    tradable,
    gateReason,
    z: +z.toFixed(4),
    features,
    oos: MetaEnsemble.lastOOS
  };
}

/**
 * ط±ط§ط¨ط· ط§طµظ„غŒ ع©ظ‡ ط§ط² lab-core طµط¯ط§ ظ…غŒâ€Œط´ظˆط¯
 */
export function runMetaEnsemble(engines, ctx = {}) {
  const features = buildMetaFeatures(engines, ctx);
  const pred = metaPredict(features);

  return {
    name: 'MetaEnsemble',
    valid: true,
    dir: pred.dir,
    prob: pred.pUp,
    confidence: pred.confidence,
    side: pred.side,
    tradable: pred.tradable,
    gateReason: pred.gateReason,
    detail: `Meta آ· p=${(pred.pUp * 100).toFixed(1)}% آ· conf=${pred.confidence}`,
    raw: pred
  };
}

// â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€
// Online Learning (ط§ط² ظ†طھغŒط¬ظ‡ ظˆط§ظ‚ط¹غŒ ظ…ط¹ط§ظ…ظ„ظ‡ غŒط§ ط´ط¨غŒظ‡â€Œط³ط§ط²غŒ)
// â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€
/**
 * outcome: 1 = win (ط¬ظ‡طھ ط¯ط±ط³طھ), 0 = loss
 * features: ظ‡ظ…ط§ظ† ط¨ط±ط¯ط§ط±غŒ ع©ظ‡ ظ…ظˆظ‚ط¹ طھطµظ…غŒظ… ط³ط§ط®طھظ‡ ط´ط¯ظ‡
 */
export function onlineUpdate(features, outcome) {
  if (!features || features.length !== DIM) return;
  if (!MetaEnsemble.weights) MetaEnsemble.weights = defaultWeights();

  const w = MetaEnsemble.weights;
  let z = 0;
  for (let i = 0; i < DIM; i++) z += w[i] * (features[i] || 0);
  const p = sigmoid(z);
  const error = p - outcome;           // gradient of log-loss

  for (let i = 0; i < DIM; i++) {
    w[i] -= ONLINE_LR * error * (features[i] || 0);
    // L2 ط³ط¨ع©
    w[i] *= 0.9997;
  }

  MetaEnsemble.onlineCount++;
  MetaEnsemble.samples.push({ x: features.slice(), y: outcome, ts: Date.now() });
  if (MetaEnsemble.samples.length > 400) {
    MetaEnsemble.samples = MetaEnsemble.samples.slice(-300);
  }

  // ظ‡ط± غ´غ° ظ†ظ…ظˆظ†ظ‡ غŒع© ط¨ط§ط± OOS ط³ط±غŒط¹ ط­ط³ط§ط¨ ع©ظ†
  if (MetaEnsemble.onlineCount % 40 === 0) {
    quickOOSCheck();
  }
  saveState();
}

function quickOOSCheck() {
  const samples = MetaEnsemble.samples;
  if (samples.length < MIN_SAMPLES_FOR_TRAIN) return;

  const mid = Math.floor(samples.length * 0.72);
  const test = samples.slice(mid);
  if (test.length < MIN_OOS_SAMPLES) return;

  let hit = 0, n = 0;
  const w = MetaEnsemble.weights;
  for (const s of test) {
    let z = 0;
    for (let j = 0; j < DIM; j++) z += w[j] * (s.x[j] || 0);
    const p = sigmoid(z);
    if (p >= 0.57 || p <= 0.43) {     // ظپظ‚ط· ط³غŒع¯ظ†ط§ظ„â€Œظ‡ط§غŒ ظ†ط³ط¨طھط§ظ‹ ظ‚ظˆغŒ
      n++;
      const predUp = p >= 0.5 ? 1 : 0;
      if (predUp === s.y) hit++;
    }
  }
  if (n >= MIN_OOS_SAMPLES) {
    MetaEnsemble.lastOOS = {
      precision: hit / n,
      n,
      coverage: n / test.length,
      valid: true,
      at: Date.now()
    };
  }
}

// â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€
// Batch Retrain (ط§ط² طھط§ط±غŒط®ع†ظ‡ ع©ط§ظ…ظ„â€Œطھط±)
// â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€
export function batchRetrain(samples) {
  if (!samples || samples.length < MIN_SAMPLES_FOR_TRAIN) {
    return { ok: false, reason: 'not_enough_samples' };
  }

  // ع©ظ¾غŒ ظˆط²ظ†â€Œظ‡ط§
  let w = MetaEnsemble.weights ? MetaEnsemble.weights.slice() : defaultWeights();
  const lr = 0.07;
  const epochs = 60;

  for (let ep = 0; ep < epochs; ep++) {
    // shuffle ط³ط¨ع©
    for (let i = samples.length - 1; i > 0; i--) {
      const j = Math.floor(Math.random() * (i + 1));
      [samples[i], samples[j]] = [samples[j], samples[i]];
    }
    for (const s of samples) {
      let z = 0;
      for (let j = 0; j < DIM; j++) z += w[j] * (s.x[j] || 0);
      const p = sigmoid(z);
      const g = p - s.y;
      for (let j = 0; j < DIM; j++) {
        w[j] -= lr * g * (s.x[j] || 0);
      }
    }
  }

  MetaEnsemble.weights = w;
  MetaEnsemble.lastTrainTs = Date.now();

  // OOS ظ†ظ‡ط§غŒغŒ
  const mid = Math.floor(samples.length * 0.7);
  const test = samples.slice(mid);
  let hit = 0, n = 0;
  for (const s of test) {
    let z = 0;
    for (let j = 0; j < DIM; j++) z += w[j] * (s.x[j] || 0);
    const p = sigmoid(z);
    if (p >= 0.56 || p <= 0.44) {
      n++;
      if ((p >= 0.5 ? 1 : 0) === s.y) hit++;
    }
  }

  const oos = {
    precision: n > 0 ? hit / n : 0,
    n,
    coverage: n / Math.max(1, test.length),
    valid: n >= MIN_OOS_SAMPLES,
    at: Date.now()
  };
  MetaEnsemble.lastOOS = oos;
  MetaEnsemble.ready = true;
  saveState();

  return { ok: true, oos, weights: w.slice() };
}

// â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€
// Utility ط¨ط±ط§غŒ lab-core
// â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€

/**
 * طھط²ط±غŒظ‚ ظ†طھغŒط¬ظ‡ Walk-Forward ظˆط§ظ‚ط¹غŒ ط¨ظ‡ Gate ظ…طھط§
 * wf: { acc, samples, formalAcc, formalN, edge, net_return?, profit_factor? }
 */
export function ingestWalkForwardOOS(wf, tf) {
  if (!wf) return;
  const acc = (wf.formalAcc != null) ? wf.formalAcc : wf.acc;
  const n = (wf.formalN != null) ? wf.formalN : (wf.samples || wf.n || 0);
  if (acc == null || n < 12) return;

  const precision = Number(acc);
  const valid = n >= WF_OOS_MIN_SAMPLES && precision >= 0.48;

  // طھط±ع©غŒط¨ ط¨ط§ OOS ط¯ط§ط®ظ„غŒ: ط§ع¯ط± WF ظ‚ظˆغŒâ€Œطھط± ط¨ظˆط¯طŒ ط§ط² ط¢ظ† ط§ط³طھظپط§ط¯ظ‡ ع©ظ†
  const current = MetaEnsemble.lastOOS;
  const useWf = !current || !current.valid || (valid && n >= (current.n || 0));

  if (useWf) {
    MetaEnsemble.lastOOS = {
      precision,
      n,
      coverage: null,
      valid: valid && precision >= WF_OOS_MIN_ACC,
      source: 'walkforward',
      tf: tf || null,
      at: Date.now(),
      edge: wf.edge != null ? wf.edge : (wf.edgeVsBaseline != null ? wf.edgeVsBaseline : null)
    };
    // ط§ع¯ط± WF ط®غŒظ„غŒ ط¶ط¹غŒظپ ط§ط³طھطŒ ready ط±ط§ ظ¾ط§غŒغŒظ† ظ†ع¯ظ‡ ظ…غŒâ€Œط¯ط§ط±غŒظ…
    if (MetaEnsemble.lastOOS.valid) {
      MetaEnsemble.ready = true;
    }
    saveState();
    console.log('[META] ingested WF OOS آ· acc=', (precision*100).toFixed(1)+'%', 'n=', n, 'valid=', MetaEnsemble.lastOOS.valid);
  }
}

export function getMetaStatus() {
  return {
    ready: MetaEnsemble.ready,
    onlineCount: MetaEnsemble.onlineCount,
    lastOOS: MetaEnsemble.lastOOS,
    lastTrainTs: MetaEnsemble.lastTrainTs,
    featureNames: FEATURE_NAMES
  };
}

// ط¨ط±ط§غŒ ط¯غŒط¨ط§ع¯
if (typeof window !== 'undefined') {
  window.MetaEnsemble = MetaEnsemble;
  window.runMetaEnsemble = runMetaEnsemble;
  window.getMetaStatus = getMetaStatus;
  window.ingestWalkForwardOOS = ingestWalkForwardOOS;
  window.onlineUpdate = onlineUpdate;
}

========== js\lab\meta-train-hist.js ==========
/**
 * meta-train-hist.js
 * ًں”§ v3.5 (ط¨ظ‡غŒظ†ظ‡â€Œط³ط§ط²غŒ ط¯ظ‚طھ):
 *   - ظ¾ط§ط±ط§ظ…طھط±ظ‡ط§غŒ ط¢ظ…ظˆط²ط´ ط¨ط±ط§غŒ ظ‡ط± TF ط¨ظ‡ طµظˆط±طھ ط§ط®طھطµط§طµغŒ طھظ†ط¸غŒظ… ط´ط¯
 *   - Horizon ط§ط³طھط§ظ†ط¯ط§ط±ط¯=1 ط¨ط±ط§غŒ ظ‡ظ…â€Œط±ط§ط³طھط§غŒغŒ ط¨ط§ ع©ظ†ط¯ظ„ ط¨ط¹ط¯غŒ ظˆ Walk-Forward
 */
import { S } from '../core/state.js';
import { toast } from '../core/utils.js';

const META_KEY = 'tabdeal_meta_model_v2';
const MODEL_VERSION = 2;
const AUX_KEY = 'tabdeal_aux_market_v1';
const HISTORY_KEY = 'tabdeal_meta_hist_v1';

const DEFAULT_LIMIT = 2000;
const MIN_OOS_SAMPLES = 30;
const MIN_TOTAL_SAMPLES = 60;
const OOS_PREDICT_THR = 0.48;          
const OOS_SAMPLE_THR = 0.45;           
const BUSY_TIMEOUT_MS = 120 * 1000;    

export const MetaHist = {
  model: { w: null, n: 0, trainedAt: null, source: '', oos: null, tf: null, valid: false },
  byTf: {},
  aux: { funding: null, oi: null, at: 0 },
  busy: false,
  busySince: 0,
  lastTrain: 0
};

function sigmoid(z) {
  z = Math.max(-20, Math.min(20, z));
  return 1 / (1 + Math.exp(-z));
}

function ema(arr, n) {
  if (!arr.length) return [];
  const k = 2 / (n + 1);
  const out = [arr[0]];
  for (let i = 1; i < arr.length; i++) out.push(arr[i] * k + out[i - 1] * (1 - k));
  return out;
}

function atr(bars, i, n) {
  let s = 0, c = 0;
  for (let j = Math.max(1, i - n + 1); j <= i; j++) {
    const h = bars[j].h, l = bars[j].l, pc = bars[j - 1].c;
    s += Math.max(h - l, Math.abs(h - pc), Math.abs(l - pc));
    c++;
  }
  return c ? s / c : bars[i].c * 0.01;
}

export function buildFeatures(bars, i, side) {
  const closes = bars.map(function (b) { return b.c; });
  const e7 = ema(closes, 7);
  const e25 = ema(closes, 25);
  const e99 = ema(closes, 99);
  const e200 = ema(closes, 200); // ظˆغŒعکع¯غŒ ط¬ط¯غŒط¯
  const mom = i >= 3 && closes[i - 3] ? (closes[i] - closes[i - 3]) / closes[i - 3] : 0;
  let trend = 0;
  if (e7[i] > e25[i] && e25[i] > e99[i]) trend = 1;
  else if (e7[i] < e25[i] && e25[i] < e99[i]) trend = -1;
  const vol = bars[i].v || 0;
  let vma = 0;
  for (let j = Math.max(0, i - 20); j < i; j++) vma += bars[j].v || 0;
  vma = vma / 20 || 1;
  const volR = vol / vma;
  const score = Math.abs(mom) * 80 + Math.abs(trend) * 1.2;
  const agrees = (Math.sign(mom) === trend || trend === 0) ? 0.75 : 0.35;
  const regime = trend > 0 ? 1 : trend < 0 ? -1 : 0;
  const fund = MetaHist.aux.funding != null ? MetaHist.aux.funding : 0;
  
  const ema200_dist = e200[i] > 0 ? (closes[i] - e200[i]) / e200[i] : 0;

  return [
    1,
    Math.min(1.5, score / 4),
    Math.min(1, (Math.abs(mom) > 0.002 ? 0.6 : 0.3) + (trend !== 0 ? 0.4 : 0)),
    Math.sign(mom) * Math.min(1, Math.abs(mom) / 0.005),
    0,
    Math.min(1, Math.max(-1, (volR - 1))),
    agrees,
    Math.min(1, Math.abs(mom) / 0.004),
    regime,
    Math.max(-1, Math.min(1, fund * 200)),
    Math.max(-2, Math.min(2, ema200_dist * 10)), // ظˆغŒعکع¯غŒ ط¬ط¯غŒط¯
    side >= 0 ? 1 : -1 // ط¬ظ‡طھ ظ…ط¹ط§ظ…ظ„ظ‡ط› LONG ظˆ SHORT ط¨ط±ع†ط³ط¨â€Œظ‡ط§غŒ ظ…طھظپط§ظˆطھ ط¯ط§ط±ظ†ط¯
  ];
}

function tripleLabel(bars, i, side, ptMult, slMult, H) {
  const entry = bars[i].c;
  const a = atr(bars, i, 14);
  const feePad = entry * 0.0008;
  const pt = entry + side * (a * ptMult + feePad);
  const sl = entry - side * a * slMult;
  for (let j = i + 1; j <= Math.min(bars.length - 1, i + H); j++) {
    const h = bars[j].h, l = bars[j].l;
    if (side > 0) {
      if (h >= pt) return 1;
      if (l <= sl) return 0;
    } else {
      if (l <= pt) return 1;
      if (h >= sl) return 0;
    }
  }
  const last = bars[Math.min(bars.length - 1, i + H)].c;
  if (side > 0) return last > entry ? 1 : 0;
  return last < entry ? 1 : 0;
}

async function fetchBars(tf, limit) {
  limit = limit || DEFAULT_LIMIT;
  const sym = (S.symbol || 'BTCUSDT').replace(/[^A-Z0-9]/g, '') || 'BTCUSDT';
  const urls = [
    'https://data-api.binance.vision/api/v3/klines?symbol=' + sym + '&interval=' + encodeURIComponent(tf) + '&limit=' + limit,
    'https://fapi.binance.com/fapi/v1/klines?symbol=' + sym + '&interval=' + encodeURIComponent(tf) + '&limit=' + limit
  ];
  for (let u = 0; u < urls.length; u++) {
    try {
      const r = await fetch(urls[u]);
      if (!r.ok) continue;
      const raw = await r.json();
      return raw.map(function (k) {
        return { t: k[0] / 1000, o: +k[1], h: +k[2], l: +k[3], c: +k[4], v: +k[5] };
      });
    } catch (e) {}
  }
  if (S.candles && S.candles.length >= 120) {
    return S.candles.map(function (b) {
      return { t: b.t || b.time, o: b.o || b.open, h: b.h || b.high, l: b.l || b.low, c: b.c || b.close, v: b.v || b.volume || 0 };
    });
  }
  return null;
}

export async function refreshAuxMarket() {
  const sym = (S.symbol || 'BTCUSDT').replace(/[^A-Z0-9]/g, '') || 'BTCUSDT';
  try {
    const r = await fetch('https://fapi.binance.com/fapi/v1/premiumIndex?symbol=' + sym);
    if (r.ok) {
      const j = await r.json();
      MetaHist.aux.funding = parseFloat(j.lastFundingRate || j.fundingRate || 0) || 0;
      MetaHist.aux.mark = parseFloat(j.markPrice || 0) || 0;
    }
  } catch (e) {}
  try {
    const r2 = await fetch('https://fapi.binance.com/fapi/v1/openInterest?symbol=' + sym);
    if (r2.ok) {
      const j2 = await r2.json();
      MetaHist.aux.oi = parseFloat(j2.openInterest || 0) || 0;
    }
  } catch (e) {}
  MetaHist.aux.at = Date.now();
  try { localStorage.setItem(AUX_KEY, JSON.stringify(MetaHist.aux)); } catch (e) {}
  try { S.auxMarket = MetaHist.aux; } catch (e) {}
  return MetaHist.aux;
}

function trainLogistic(samples, dim, tf) {
  let w = Array(dim).fill(0);
  let lr = 0.1;      // ع©ط§ظ‡ط´ lr ط¨ط±ط§غŒ غŒط§ط¯ع¯غŒط±غŒ ظ¾ط§غŒط¯ط§ط±طھط±
  let epochs = 100;  // ط§ظپط²ط§غŒط´ epochs
  
  if (tf === '30m' || tf === '1h') {
    lr = 0.06;      
    epochs = 150;   
  } else if (tf === '15m') {
    lr = 0.08;
    epochs = 120;
  }
  
  for (let ep = 0; ep < epochs; ep++) {
    for (let i = 0; i < samples.length; i++) {
      const x = samples[i].x, y = samples[i].y;
      let z = 0;
      for (let j = 0; j < dim; j++) z += w[j] * (x[j] || 0);
      const p = sigmoid(z);
      const g = p - y;
      for (let j = 0; j < dim; j++) w[j] -= lr * g * (x[j] || 0);
    }
  }
  return w;
}

function oosScore(samples, w) {
  if (!samples.length || !w) return null;
  const mid = Math.floor(samples.length * 0.7);
  const test = samples.slice(mid);
  if (test.length < MIN_OOS_SAMPLES) {
    return {
      precision: null,
      n: test.length,
      coverage: 0,
      note: 'ع©ظ…â€Œظ†ظ…ظˆظ†ظ‡ (test=' + test.length + ' < ' + MIN_OOS_SAMPLES + ')',
      valid: false
    };
  }
  let hit = 0, n = 0;
  for (let i = 0; i < test.length; i++) {
    const x = test[i].x;
    let z = 0;
    for (let j = 0; j < w.length; j++) z += w[j] * (x[j] || 0);
    const p = sigmoid(z);
    if (p >= OOS_SAMPLE_THR) {
      n++;
      if (test[i].y === 1) hit++;
    }
  }
  if (n < MIN_OOS_SAMPLES) {
    return {
      precision: null,
      n: n,
      coverage: n / Math.max(1, test.length),
      note: 'ع©ظ…â€Œظ†ظ…ظˆظ†ظ‡ (n=' + n + ' < ' + MIN_OOS_SAMPLES + ')',
      valid: false
    };
  }
  return {
    precision: hit / n,
    n: n,
    coverage: n / Math.max(1, test.length),
    totalTest: test.length,
    valid: true
  };
}

function acquireBusy() {
  if (MetaHist.busy) {
    const elapsed = Date.now() - MetaHist.busySince;
    if (elapsed < BUSY_TIMEOUT_MS) {
      return false;
    }
    console.warn('[META-HIST] âڑ ï¸ڈ busy timeout â€” force release after ' + Math.round(elapsed / 1000) + 's');
  }
  MetaHist.busy = true;
  MetaHist.busySince = Date.now();
  return true;
}

export async function trainMetaFromHistory(opts) {
  opts = opts || {};
  if (!acquireBusy()) return { ok: false, message: 'busy' };
  try {
    await refreshAuxMarket();
    const tf = opts.tf || S.tf || '30m';
    const limit = opts.limit || DEFAULT_LIMIT;
    const bars = await fetchBars(tf, limit);
    if (!bars || bars.length < 150) {
      return { ok: false, message: 'ع©ظ†ط¯ظ„ ع©ط§ظپغŒ ظ†غŒط³طھ: ' + (bars ? bars.length : 0) };
    }
    const samples = [];
    const H = Math.max(1, parseInt(opts.horizon, 10) || 1);
    const pt = opts.pt || 1.5;
    const sl = opts.sl || 1.0;
    
    for (let i = 100; i < bars.length - H - 1; i += 1) {
      for (const side of [1, -1]) {
        const mom = bars[i - 3] ? (bars[i].c - bars[i - 3].c) / bars[i - 3].c : 0;
        if (side > 0 && mom < 0.0004) continue;
        if (side < 0 && mom > -0.0004) continue;
        const x = buildFeatures(bars, i, side);
        const y = tripleLabel(bars, i, side, pt, sl, H);
        samples.push({ x: x, y: y, side: side, i: i });
      }
    }
    
    if (samples.length < MIN_TOTAL_SAMPLES) {
      console.warn('[META-HIST] âڑ ï¸ڈ ظ†ظ…ظˆظ†ظ‡ ع©ظ…: ' + samples.length + ' < ' + MIN_TOTAL_SAMPLES);
      return { ok: false, message: 'ظ†ظ…ظˆظ†ظ‡ ع©ظ…: ' + samples.length, valid: false };
    }

    const dim = 12; // ظˆغŒعکع¯غŒ ط¯ظˆط§ط²ط¯ظ‡ظ…: ط¬ظ‡طھ ظ…ط¹ط§ظ…ظ„ظ‡
    const w = trainLogistic(samples, dim, tf);
    const oos = oosScore(samples, w);

    const modelEntry = {
      version: MODEL_VERSION,
      w: w,
      n: samples.length,
      trainedAt: Date.now(),
      source: 'triple_barrier_' + tf,
      oos: oos,
      tf: tf,
      limit: limit,
      valid: !!(oos && oos.valid && oos.precision != null)
    };

    MetaHist.byTf[tf] = modelEntry;

    if (tf === (S.tf || '30m')) {
      MetaHist.model = modelEntry;
    }

    MetaHist.lastTrain = Date.now();

    try {
      localStorage.setItem(META_KEY, JSON.stringify({
        main: MetaHist.model,
        byTf: MetaHist.byTf,
        at: Date.now()
      }));
    } catch (e) {}

    try {
      if (window.Advanced) {
        window.Advanced.metaModel = modelEntry;
        window.Advanced.metaByTf = MetaHist.byTf;
      }
    } catch (e) {}

    try {
      const hist = JSON.parse(localStorage.getItem(HISTORY_KEY) || '[]');
      hist.unshift({
        ts: Date.now(),
        tf: tf,
        n: samples.length,
        oosN: oos ? oos.n : 0,
        prec: oos && oos.precision != null ? oos.precision : null,
        valid: modelEntry.valid
      });
      if (hist.length > 100) hist.length = 100;
      localStorage.setItem(HISTORY_KEY, JSON.stringify(hist));
    } catch (e) {}

    let msg = 'Meta آ· n=' + samples.length + ' آ· tf=' + tf + ' آ· limit=' + limit;
    if (modelEntry.valid) {
      const ci = 1.96 * Math.sqrt(oos.precision * (1 - oos.precision) / oos.n);
      msg += ' آ· OOS prec=' + (oos.precision * 100).toFixed(1) + '% آ± ' + (ci * 100).toFixed(1) + '% (n=' + oos.n + ', cov=' + (oos.coverage * 100).toFixed(0) + '%)';
      console.log('[META-HIST] âœ…', msg);
      try { toast('ًں§  ' + msg, 'ok'); } catch (e) {}
    } else {
      msg += ' آ· OOS ظ…ظˆظ‚طھ ط±ط¯ ط´ط¯ (' + (oos ? oos.note : 'no score') + ')';
      if (oos && oos.note && String(oos.note).indexOf('ع©ظ…â€Œظ†ظ…ظˆظ†ظ‡') >= 0) {
        console.log('[META-HIST] â„¹ï¸ڈ', msg, 'آ· ظ†ط§ط¯غŒط¯ظ‡ ع¯ط±ظپطھظ‡ ط´ط¯');
      } else {
        console.warn('[META-HIST] âڑ ï¸ڈ', msg);
      }
    }

    return { ok: true, n: samples.length, oos: oos, tf: tf, valid: modelEntry.valid };
  } catch (e) {
    console.warn('[META-HIST]', e);
    return { ok: false, message: String(e.message || e) };
  } finally {
    MetaHist.busy = false;
  }
}

export function loadMetaHistModel() {
  try {
    const o = JSON.parse(localStorage.getItem(META_KEY) || 'null');
    if (o && o.main && o.main.version === MODEL_VERSION && o.main.w && o.main.w.length === 12) {
      MetaHist.model = o.main;
      MetaHist.byTf = Object.fromEntries(Object.entries(o.byTf || {}).filter(function (kv) {
        return kv[1] && kv[1].version === MODEL_VERSION && Array.isArray(kv[1].w) && kv[1].w.length === 12;
      }));
      if (window.Advanced) {
        window.Advanced.metaModel = o.main;
        window.Advanced.metaByTf = MetaHist.byTf;
      }
    }
  } catch (e) {}
  try {
    const a = JSON.parse(localStorage.getItem(AUX_KEY) || 'null');
    if (a) MetaHist.aux = Object.assign(MetaHist.aux, a);
  } catch (e) {}
}

export function metaPredictHist(ctx) {
  ctx = ctx || {};
  const tf = S.tf || '30m';
  const tfModel = MetaHist.byTf[tf];
  const w = (tfModel && tfModel.version === MODEL_VERSION && tfModel.w && tfModel.w.length === 12 && tfModel.w)
    || (MetaHist.model && MetaHist.model.version === MODEL_VERSION && MetaHist.model.w && MetaHist.model.w.length === 12 && MetaHist.model.w)
    || (window.Advanced && window.Advanced.metaModel && window.Advanced.metaModel.version === MODEL_VERSION && window.Advanced.metaModel.w && window.Advanced.metaModel.w.length === 12 && window.Advanced.metaModel.w);
  if (!w || !w.length) return { p: null, accept: null, trained: false, tf: tf };

  const fund = MetaHist.aux.funding != null ? MetaHist.aux.funding : 0;
  const x = [
    1,
    Math.abs(ctx.score || ctx.booktScore || 0) / 4,
    (ctx.confirms || 0) / 5,
    ctx.flowDir || 0,
    ctx.depthDir || 0,
    ctx.imb5 || 0,
    ctx.agree != null ? ctx.agree : 0.5,
    Math.abs(ctx.ensDir || 0),
    ctx.regime === 'bull' ? 1 : ctx.regime === 'bear' ? -1 : 0,
    Math.max(-1, Math.min(1, fund * 200)),
    Math.max(-2, Math.min(2, (ctx.ema200_dist || 0) * 10)), // ظˆغŒعکع¯غŒ ط¬ط¯غŒط¯
    ctx.side === 'SELL' || ctx.side === -1 || ctx.side < 0 ? -1 : 1
  ];
  let z = 0;
  for (let j = 0; j < w.length; j++) z += w[j] * (x[j] || 0);
  const p = sigmoid(z);
  const thr = OOS_PREDICT_THR;
  const model = tfModel || MetaHist.model;
  return {
    p: p,
    accept: p >= thr,
    trained: true,
    n: model.n || 0,
    threshold: thr,
    source: model.source || 'meta',
    oos: model.oos,
    valid: model.valid || false,
    tf: tf
  };
}

export function initMetaHist() {
  loadMetaHistModel();
  const TFS_TO_TRAIN = ['15m', '30m', '1h'];

  setTimeout(async function () {
    for (const tf of TFS_TO_TRAIN) {
      if (document.hidden) break;
      const r = await trainMetaFromHistory({ tf: tf, limit: DEFAULT_LIMIT });
      console.log('[META-HIST] boot train ' + tf + ' â†’', r);
      await new Promise(r => setTimeout(r, 2000)); 
    }
  }, 15000);

  let cycleTfIdx = 0;
  setInterval(function () {
    if (document.hidden) return;
    const tf = TFS_TO_TRAIN[cycleTfIdx % TFS_TO_TRAIN.length];
    cycleTfIdx++;
    trainMetaFromHistory({ tf: tf, limit: DEFAULT_LIMIT });
  }, 30 * 60 * 1000);

  setInterval(function () {
    if (document.hidden) return;
    refreshAuxMarket();
  }, 5 * 60 * 1000);
  setTimeout(refreshAuxMarket, 5000);

  console.log('[META-HIST] ready آ· v3.6-local (limit=' + DEFAULT_LIMIT + ', horizon=1, minOOS=' + MIN_OOS_SAMPLES + ', thr=' + OOS_PREDICT_THR + ')');
}

try {
  window.MetaHist = MetaHist;
  window.trainMetaFromHistory = trainMetaFromHistory;
  window.metaPredictHist = metaPredictHist;
  window.refreshAuxMarket = refreshAuxMarket;
  const _prev = window.metaPredict;
  window.metaPredict = function (ctx) {
    const h = metaPredictHist(ctx);
    if (h.trained && h.p != null) return h;
    if (typeof _prev === 'function') return _prev(ctx);
    return h;
  };
} catch (e) {}

========== js\lab\model-bridge.js ==========
/**
 * js/lab/model-bridge.js
 * ظ¾ظ„ ط§طھطµط§ظ„ ط¨ظ‡ ظ…ط¯ظ„â€Œظ‡ط§غŒ CandlePredictor (ظپط§غŒظ„â€Œظ‡ط§غŒ .pkl ظ…ط­ظ„غŒ)
 *
 * ظ…ط±ظˆط±ع¯ط± ظ†ظ…غŒâ€Œطھظˆط§ظ†ط¯ pickle ظ¾ط§غŒطھظˆظ† ط±ط§ ط§ط¬ط±ط§ ع©ظ†ط¯.
 * ط§غŒظ† ظ…ط§عکظˆظ„:
 *  1) ظˆط¶ط¹غŒطھ ظˆط¬ظˆط¯ ظ…ط¯ظ„â€Œظ‡ط§ ط±ط§ ط§ط² model-server ظ…ط­ظ„غŒ ظ…غŒâ€Œظ¾ط±ط³ط¯ (ظ¾ظˆط±طھ 8790)
 *  2) ط¯ط± طµظˆط±طھ ظ†ط¨ظˆط¯ ط³ط±ظˆط±طŒ ط§ط² MODEL_BASELINES (ظ†طھط§غŒط¬ offline test.zip) ط§ط³طھظپط§ط¯ظ‡ ظ…غŒâ€Œع©ظ†ط¯
 *  3) ط¯ط±ط®ظˆط§ط³طھ ظ¾غŒط´â€Œط¨غŒظ†غŒ ط±ط§ ط¨ظ‡ ط³ط±ظˆط± Python ظ…غŒâ€Œظپط±ط³طھط¯
 *
 * ظ†طµط¨ ظ…ط¯ظ„â€Œظ‡ط§: unzip models.zip â†’ analysis/models/candle_predictor_{tf}.pkl
 */

import { S } from '../core/state.js';
import { MODEL_BASELINES } from './lab-walkforward.js';

const MODEL_SERVER = 'http://127.0.0.1:8790';
const TFS = ['1m', '3m', '5m', '15m', '30m', '1h', '4h', '1d'];

export const ModelBridge = {
  hasLocal: true,
  ready: false,
  available: {},   // tf -> true/false
  lastError: null,
  lastCheck: 0
};

/** ظˆط¶ط¹غŒطھ ظ…ط¯ظ„â€Œظ‡ط§ ط§ط² ط³ط±ظˆط± ظ…ط­ظ„غŒ */
export async function checkModels() {
  try {
    const r = await fetch(MODEL_SERVER + '/status', { cache: 'no-store' });
    if (!r.ok) throw new Error('HTTP ' + r.status);
    const d = await r.json();
    ModelBridge.ready = !!d.ok;
    ModelBridge.available = d.models || {};
    ModelBridge.lastError = null;
    ModelBridge.lastCheck = Date.now();
    return d;
  } catch (e) {
    ModelBridge.ready = false;
    ModelBridge.available = {};
    ModelBridge.lastError = String(e.message || e); _predictFailAt = Date.now();
    ModelBridge.lastCheck = Date.now();
    return { ok: false, error: ModelBridge.lastError, offline_baselines: true };
  }
}

/**
 * ط¯ط±ط®ظˆط§ط³طھ ظ¾غŒط´â€Œط¨غŒظ†غŒ ط§ط² ظ…ط¯ظ„ .pkl
 * candles: ط¢ط±ط§غŒظ‡ {open,high,low,close,volume,time}
 * returns: { forecast, confidence, dir, source: 'model'|'baseline' }
 */
let _predictFailAt = 0;

/** ظ…ط¯ظ„ logit_*.json ط¢ظ…ظˆط²ط´â€Œط´ط¯ظ‡ ظ…ط­ظ„غŒ (ط¨ط¯ظˆظ† model-server) */
const _logitCache = {};
async function loadLogit(tf) {
  if (_logitCache[tf]) return _logitCache[tf];
  const paths = [
    'analysis/models/logit_' + tf + '.json',
    'data/research/train_million/logit_' + tf + '.json'
  ];
  for (const p of paths) {
    try {
      const r = await fetch(p + '?v=' + Date.now());
      if (!r.ok) continue;
      const j = await r.json();
      if (j && j.w && j.b != null) {
        _logitCache[tf] = j;
        return j;
      }
    } catch (e) {}
  }
  return null;
}

function logitFeatures(candles) {
  const n = candles.length;
  if (n < 35) return null;
  const c = (i) => {
    const x = candles[n - 1 - i];
    return +(x.close ?? x.c ?? 0);
  };
  const o = (i) => {
    const x = candles[n - 1 - i];
    return +(x.open ?? x.o ?? 0);
  };
  const h = (i) => {
    const x = candles[n - 1 - i];
    return +(x.high ?? x.h ?? 0);
  };
  const l = (i) => {
    const x = candles[n - 1 - i];
    return +(x.low ?? x.l ?? 0);
  };
  const v = (i) => {
    const x = candles[n - 1 - i];
    return +(x.volume ?? x.v ?? 0);
  };
  const c0 = c(0);
  if (!(c0 > 0)) return null;
  const r1 = (c0 - c(1)) / c(1);
  const r3 = (c0 - c(3)) / c(3);
  const r8 = (c0 - c(8)) / c(8);
  const r20 = (c0 - c(20)) / c(20);
  let hi = -Infinity, lo = Infinity, v10 = 0, v30 = 0;
  for (let i = 0; i < 30; i++) {
    hi = Math.max(hi, h(i)); lo = Math.min(lo, l(i));
    if (i < 10) v10 += v(i);
    v30 += v(i);
  }
  const rng = (hi - lo) / c0;
  const vr = (v10 / 10) / (v30 / 30 + 1e-12);
  const body = (c0 - o(0)) / c0;
  return [r1, r3, r8, r20, rng, vr, body];
}

function sigmoid(z) {
  z = Math.max(-20, Math.min(20, z));
  return 1 / (1 + Math.exp(-z));
}

export async function predictWithLogit(tf, candles) {
  const model = await loadLogit(tf || '15m');
  if (!model) return null;
  const x = logitFeatures(candles || []);
  if (!x) return null;
  let z = +model.b || 0;
  const w = model.w || [];
  for (let i = 0; i < w.length && i < x.length; i++) z += (+w[i] || 0) * x[i];
  const pUp = sigmoid(z);
  const dir = pUp >= 0.5 ? 1 : -1;
  const conf = Math.round(Math.abs(pUp - 0.5) * 200); // 0..100
  return {
    ok: true,
    source: 'logit_local',
    direction: dir > 0 ? 'up' : 'down',
    dir: dir,
    prob_up: pUp,
    confidence: Math.max(35, Math.min(85, conf + 40)),
    metrics: model.metrics || null
  };
}


export async function predictWithModel(tf, candles, horizon = 1) {
  // ط§ع¯ط± ط³ط±ظˆط± غµغ°غ° ظ…غŒâ€Œط¯ظ‡ط¯طŒ غ¹غ°ط«ط§ظ†غŒظ‡ طµط¨ط± ع©ظ† طھط§ ط§ط³ظ¾ظ… ظ†ط´ظˆط¯
  if (Date.now() - _predictFailAt < 90000) {
    const base = MODEL_BASELINES[tf || S.tf || '15m'] || MODEL_BASELINES._avg || {};
    return { ok: false, source: 'baseline', confidence: base.avg_confidence || 40, direction_accuracy: base.direction_accuracy, note: 'model cooldown after error' };
  }
  const t = tf || S.tf || '15m';
  // ط§ظˆظ„ ظ…ط¯ظ„ logit ظ…ط­ظ„غŒ ط¢ظ…ظˆط²ط´â€Œط¯غŒط¯ظ‡ (ط³ط±غŒط¹طŒ ط¨ط¯ظˆظ† ط³ط±ظˆط±)
  try {
    const loc = await predictWithLogit(t, candles || S.candles || []);
    if (loc && loc.ok) return loc;
  } catch (eL) {}
  try {
    const r = await fetch(MODEL_SERVER + '/predict', {
      method: 'POST',
      headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify({
        tf: t,
        horizon: horizon,
        candles: (candles || S.candles || []).slice(-200).map(c => ({
          open: c.open, high: c.high, low: c.low, close: c.close,
          volume: c.volume || 0, time: c.time
        }))
      })
    });
    if (!r.ok) throw new Error('HTTP ' + r.status);
    const d = await r.json();
    if (d && d.ok) {
      return { ...d, source: 'model' };
    }
    _predictFailAt = Date.now(); throw new Error(d.error || 'predict failed');
  } catch (e) {
    // fallback: ظپظ‚ط· baseline ط¢ظ…ط§ط±غŒ ط§ط² test.zip
    const base = MODEL_BASELINES[t] || MODEL_BASELINES._avg || {};
    return {
      ok: false,
      source: 'baseline',
      error: String(e.message || e),
      confidence: base.avg_confidence || 40,
      direction_accuracy: base.direction_accuracy,
      note: 'ظ…ط¯ظ„ .pkl ط¯ط± ط¯ط³طھط±ط³ ظ†غŒط³طھ â€” ط§ط² baseline offline ط§ط³طھظپط§ط¯ظ‡ ط´ط¯. model-server.py ط±ط§ ط§ط¬ط±ط§ ظˆ models.zip ط±ط§ extract ع©ظ†غŒط¯.'
    };
  }
}

/** ظ…طھظ† ظˆط¶ط¹غŒطھ ط¨ط±ط§غŒ UI */
export function modelStatusText() {
  const av = ModelBridge.available || {};
  let n = 0;
  for (const tf of TFS) {
    const row = av[tf];
    if (row === true || (row && (row.exists || row.type))) n++;
  }
  if (!n && typeof av === 'object') {
    // fallback: count keys marked exists
    for (const k of Object.keys(av)) {
      const row = av[k];
      if (row === true || (row && row.exists)) n++;
    }
  }
  if (ModelBridge.ready && n > 0) {
    return 'ظ…ط¯ظ„â€Œظ‡ط§ ط¢ظ†ظ„ط§غŒظ† آ· ' + n + '/' + TFS.length + ' TF';
  }
  if (ModelBridge.lastError) return 'ظ…ط¯ظ„ ط¢ظپظ„ط§غŒظ† آ· baseline';
  return 'ظ…ط¯ظ„ ط¯ط± ط­ط§ظ„ ط¨ط±ط±ط³غŒâ€¦';
}

export { TFS as MODEL_TFS };

if (typeof window !== 'undefined') {
  Object.assign(window, {
    checkModels,
    predictWithModel,
    modelStatusText,
    ModelBridge
  });
}

try { window.predictWithLogit = predictWithLogit; } catch (e) {}

========== js\lab\orderflow\of-lab-bridge.js ==========
/**
 * of-lab-bridge.js v2.2 â€” export ظ†ط§ظ…â€Œط¯ط§ط± ظ‚ط·ط¹غŒ
 */
export function applyOrderFlowToSignal(sig) {
  try {
    const S = (typeof window !== 'undefined' && window.S) || {};
    let of = S.orderFlow || null;
    let feat = S.ofFeatures || null;

    if ((!of || !of.ok) && typeof window.analyzeOrderFlow === 'function') {
      try {
        const candles = S.candles || S.bars || [];
        if (candles.length >= 20) {
          of = window.analyzeOrderFlow(candles, { obImbalance: S.obImbalance }) || of;
          feat = S.ofFeatures || feat;
        }
      } catch (e) {}
    }

    if (!sig) return sig;
    if (!of && !feat) return sig;

    const out = { ...sig };
    const ofSignal = String((of && of.signal) || (feat && feat.ofSignal) || 'WAIT').toUpperCase();
    const bull = Number(of && of.bullish != null ? of.bullish : 50);
    const bear = Number(of && of.bearish != null ? of.bearish : 50);
    const strength = Number(of && of.strength != null ? of.strength : Math.abs(bull - bear));
    const conflict = !!(of && of.conflict);
    const real = !!(feat && feat.realTrades) || !!(of && of.realTrades);

    let labSide = 'FLAT';
    const st = String(out.state || out.signal || out.side || '').toUpperCase();
    if (st.includes('BUY') || (typeof out.dir === 'number' && out.dir > 0.05)) labSide = 'BUY';
    else if (st.includes('SELL') || (typeof out.dir === 'number' && out.dir < -0.05)) labSide = 'SELL';

    let conf = typeof out.confidence === 'number' ? out.confidence
      : (out.summary && +out.summary.confPct) || 0;
    const notes = [];
    const scale = real ? 1.0 : 0.55;
    const alignBoost = Math.min(10, (4 + strength * 0.08) * scale);
    const conflictCut = Math.min(8, (3 + strength * 0.05) * scale);

    if (ofSignal === 'BUY' && labSide === 'BUY') {
      conf = Math.min(94, conf + alignBoost);
      notes.push('OF ظ‡ظ…â€Œط¬ظ‡طھ ط®ط±غŒط¯');
    } else if (ofSignal === 'SELL' && labSide === 'SELL') {
      conf = Math.min(94, conf + alignBoost);
      notes.push('OF ظ‡ظ…â€Œط¬ظ‡طھ ظپط±ظˆط´');
    } else if (ofSignal === 'BUY' && labSide === 'SELL') {
      conf = Math.max(28, conf - conflictCut);
      notes.push('OF ظ…ط®ط§ظ„ظپ (ط®ط±غŒط¯ vs ظپط±ظˆط´ Lab)');
    } else if (ofSignal === 'SELL' && labSide === 'BUY') {
      conf = Math.max(28, conf - conflictCut);
      notes.push('OF ظ…ط®ط§ظ„ظپ (ظپط±ظˆط´ vs ط®ط±غŒط¯ Lab)');
    } else if (conflict || ofSignal === 'WAIT') {
      conf = Math.max(30, conf - 2 * scale);
      notes.push('OF ظ…ظ†طھط¸ط±/ظ…طھط¹ط§ط±ط¶');
    }

    out.confidence = Math.round(conf);
    if (out.summary && typeof out.summary === 'object') {
      out.summary = { ...out.summary, confPct: Math.round(conf) };
    }
    out.orderFlow = {
      signal: ofSignal,
      bullish: Math.round(bull),
      bearish: Math.round(bear),
      strength: Math.round(strength),
      real,
      notes,
      reasons: (of && of.reasons) || []
    };
    if (notes.length && !(out.reason || '').includes('OF ')) {
      out.reason = ((out.reason || '') + ' آ· ' + notes.join(' آ· ')).replace(/^\s*آ·\s*/, '');
    }
    return out;
  } catch (e) {
    return sig;
  }
}

export function refreshOrderFlowFeatures() {
  try {
    const S = (typeof window !== 'undefined' && window.S) || {};
    const candles = S.candles || S.bars || [];
    if (candles.length < 20 || typeof window.analyzeOrderFlow !== 'function') return null;
    return window.analyzeOrderFlow(candles, { obImbalance: S.obImbalance });
  } catch (e) {
    return null;
  }
}

try {
  if (typeof window !== 'undefined') {
    window.applyOrderFlowToSignal = applyOrderFlowToSignal;
    window.refreshOrderFlowFeatures = refreshOrderFlowFeatures;
  }
} catch (e) {}

========== js\lab\research-worker.js ==========

/** ط§ط¯ط؛ط§ظ… claims ع©طھط§ط¨â€Œظ‡ط§ ط¯ط± policy ظˆ ظˆط²ظ†â€Œظ‡ط§ */

function getPolicy() {
  try {
    if (!ResearchWorker.policy) {
      ResearchWorker.policy = {
        onlyStrongBias: 0.3,
        minScoreBoost: 0.05,
        volumeWeight: 1,
        preferTf: null,
        trendBias: 0
      };
    }
    const raw = localStorage.getItem('tabdeal_rw_policy_v1');
    if (raw) Object.assign(ResearchWorker.policy, JSON.parse(raw));
  } catch (e) {}
  return ResearchWorker.policy;
}
function savePolicy(pol) {
  try {
    ResearchWorker.policy = pol || ResearchWorker.policy || {};
    localStorage.setItem('tabdeal_rw_policy_v1', JSON.stringify(ResearchWorker.policy));
    window.__rwPolicy = ResearchWorker.policy;
  } catch (e) {}
}

export function mergeKnowledgeBaseClaims(kb) {
  if (!kb) return;
  const claims = kb.claims || [];
  const strategies = kb.strategies || [];
  const pol = getPolicy();
  let applied = 0;
  // claims
  (claims || []).forEach(function (c) {
    const text = (c.claim || c.text || '').toLowerCase();
    const imp = (c.implication || '').toLowerCase();
    if (!text && !imp) return;
    // data-snooping / many rules â†’ only_strong
    if (text.indexOf('data-snoop') >= 0 || text.indexOf('false discovery') >= 0 ||
        imp.indexOf('data-snoop') >= 0 || imp.indexOf('false discovery') >= 0) {
      pol.onlyStrongBias = Math.max(pol.onlyStrongBias || 0, 0.55);
      applied++;
    }
    // transaction cost / fees
    if (text.indexOf('transaction cost') >= 0 || text.indexOf('fee') >= 0 ||
        text.indexOf('ظ‡ط²غŒظ†ظ‡') >= 0) {
      pol.minScoreBoost = Math.max(pol.minScoreBoost || 0, 0.12);
      applied++;
    }
    // regime / volatility
    if (text.indexOf('regime') >= 0 || text.indexOf('volatil') >= 0) {
      pol.volumeWeight = Math.max(pol.volumeWeight || 1, 1.15);
      applied++;
    }
    // momentum / trend follow
    if (text.indexOf('momentum') >= 0 || text.indexOf('trend') >= 0) {
      pol.trendBias = Math.max(pol.trendBias || 0, 0.35);
      applied++;
    }
  });
  // strategies from KB
  (strategies || []).forEach(function (s) {
    const a = (s.action || s.name || '').toLowerCase();
    if (a.indexOf('avoid') >= 0 || a.indexOf('strong') >= 0) {
      pol.onlyStrongBias = Math.max(pol.onlyStrongBias || 0, 0.45);
      applied++;
    }
    if (a.indexOf('follow') >= 0 || a.indexOf('momentum') >= 0) {
      pol.trendBias = Math.max(pol.trendBias || 0, 0.3);
      applied++;
    }
  });
  if (applied) {
    ResearchWorker.stats.bookHintsApplied = (ResearchWorker.stats.bookHintsApplied || 0) + applied;
    savePolicy(pol);
    console.log('[RW] KB claims applied to policy آ· n=', applied, pol);
  }
}

/**
 * research-worker.js â€” Research + Continuous Learning Worker (web)
 *
 * ظˆط§ظ‚ط¹غŒطھâ€Œظ‡ط§:
 * - WF / BT SCAN / Lab engines ظˆط§ظ‚ط¹غŒâ€Œط§ظ†ط¯.
 * - KB ط§ط² ظ…ظ‚ط§ظ„ط§طھ ط§ط³طھط®ط±ط§ط¬â€Œط´ط¯ظ‡ ط§ط³طھ (ظ†ظ‡ ط§ط¯ط¹ط§غŒ ط®ظˆط§ظ†ط¯ظ† ع©ط§ظ…ظ„ ظ‡ظ…ظ‡ PDFظ‡ط§).
 * - آ«ط¯ط±طµط¯ غŒط§ط¯ع¯غŒط±غŒآ» = ظ¾غŒط´ط±ظپطھ ط¢ط²ظ…ط§غŒط´â€Œظ‡ط§غŒ ظˆط§ظ‚ط¹غŒ + ظ¾ظˆط´ط´ ظ…ظ†ط§ط¨ط¹/ظپط±ط¶غŒظ‡â€Œظ‡ط§ (ظ†ظ‡ ط¬ط§ط¯ظˆ).
 * - ط§ع¯ط± ظ†طھغŒط¬ظ‡ ط¶ط¹غŒظپ ط¨ط§ط´ط¯طŒ ط§ط² claims ع©طھط§ط¨â€Œظ‡ط§ ظپغŒظ„طھط±/ظ¾غŒط´ظ†ظ‡ط§ط¯ ط³ط®طھâ€Œع¯غŒط±ط§ظ†ظ‡â€Œطھط± ط§ط¹ظ…ط§ظ„ ظ…غŒâ€Œط´ظˆط¯.
 */

import { S } from '../core/state.js';
import { toast } from '../core/utils.js';
import { runWalkForward } from './lab-walkforward.js';
import { booktDecide } from './bookt-engine.js';

const STORAGE_LEARN = 'tabdeal_rw_learn_v1';

export const ResearchWorker = {
  kb: null,
  loaded: false,
  policy: {
    minScoreBoost: 0,      // 0..0.25 ط§ط¶ط§ظپظ‡ ط¨ظ‡ ط¢ط³طھط§ظ†ظ‡
    volumeWeight: 1,       // 0.8..1.4
    preferTf: '15m',       // ظ¾غŒط´ظ†ظ‡ط§ط¯ TF
    onlyStrongBias: 0,     // 0..1 طھظ…ط§غŒظ„ ط¨ظ‡ ظپظ‚ط· STRONG
    maxTradesPerHour: 12,
    lastActions: []        // ط¬ظ„ظˆع¯غŒط±غŒ ط§ط² طھع©ط±ط§ط±
  },
  lastExperiment: null,
  status: 'idle', // idle | loading | ready | running | learning | error
  learning: false,
  learnPct: 0,
  learnTimer: null,
  lessons: [],       // ط¢ظ…ظˆط®طھظ‡â€Œظ‡ط§ ط§ط² ع©طھط§ط¨ + ط¢ط²ظ…ط§غŒط´
  stats: {
    experiments: 0,
    wins: 0,         // ط¢ط²ظ…ط§غŒط´â€Œظ‡ط§غŒغŒ ط¨ط§ OOS > 0.52
    sourcesSeen: 0,
    strategiesTested: 0,
    bookHintsApplied: 0,
    lastOos: null,
    bestOos: null
  }
};

function loadStats() {
  try {
    const raw = localStorage.getItem(STORAGE_LEARN);
    if (raw) {
      const o = JSON.parse(raw);
      if (o.stats) Object.assign(ResearchWorker.stats, o.stats);
      if (o.lessons) ResearchWorker.lessons = o.lessons.slice(0, 50);
      if (typeof o.learnPct === 'number') ResearchWorker.learnPct = o.learnPct;
    }
  } catch (e) {}
}

function loadPolicy() {
  try {
    const raw = localStorage.getItem('tabdeal_rw_policy_v1');
    if (raw) {
      ResearchWorker.policy = Object.assign(ResearchWorker.policy || {}, JSON.parse(raw));
      window.__rwPolicy = ResearchWorker.policy;
    }
  } catch (e) {}
}

function saveStats() {
  try {
    localStorage.setItem(STORAGE_LEARN, JSON.stringify({
      stats: ResearchWorker.stats,
      lessons: ResearchWorker.lessons.slice(0, 50),
      learnPct: ResearchWorker.learnPct,
      at: Date.now()
    }));
  } catch (e) {}
}

/** ط¯ط±طµط¯ غŒط§ط¯ع¯غŒط±غŒ ط§ط² ظ¾غŒط´ط±ظپطھ ظˆط§ظ‚ط¹غŒ â€” ظ†ظ‡ ط¹ط¯ط¯ طھطµط§ط¯ظپغŒ */
export function computeLearnPct() {
  const st = ResearchWorker.stats;
  const kb = ResearchWorker.kb || {};
  const nSrc = (kb.sources || []).length || 1;
  const nStr = (kb.strategies || []).length || 1;
  const srcPart = Math.min(25, (st.sourcesSeen / nSrc) * 25);
  const strPart = Math.min(25, (st.strategiesTested / nStr) * 25);
  const expPart = Math.min(30, st.experiments * 3);
  const winPart = Math.min(15, st.wins * 5);
  const hintPart = Math.min(5, st.bookHintsApplied * 1);
  let pct = Math.round(srcPart + strPart + expPart + winPart + hintPart);
  if (st.bestOos != null && st.bestOos > 0.55) pct = Math.min(99, pct + 5);
  pct = Math.max(0, Math.min(99, pct));
  ResearchWorker.learnPct = pct;
  return pct;
}

export async function loadKnowledgeBase() {
  ResearchWorker.status = 'loading';
  loadStats();
  loadPolicy();
  // غ±) طھط¬ط±ط¨ظ‡ bookt (ط³ط¨ع©طŒ ط§ط² ظ†طھط§غŒط¬ ط±ط¨ط§طھ) â€” ظ…ظ†ط¨ط¹ ط§طµظ„غŒ
  try {
    if (ResearchWorker.bookt && ResearchWorker.loaded) {
      return ResearchWorker.kb;
    }
    const rb = await fetch('data/research/bookt-experience.json', { cache: 'force-cache' });
    if (rb.ok) {
      const exp = await rb.json();
      ResearchWorker.bookt = exp;
      try { window.__booktExp = exp; window.ResearchWorker = ResearchWorker; } catch (e0) {}
      ResearchWorker.kb = {
        sources: [{ id: 'bookt', title: 'bookt ط±ط¨ط§طھ طھط¬ط±ط¨ظ‡', type: 'experience', n: exp.samples }],
        strategies: (exp.rules || []).map(function (r) {
          return { id: r.id, name: r.when, action: r.action, weight: r.weight };
        }),
        claims: (exp.lessons || []).map(function (L, i) {
          return { id: 'L' + i, text: L, from: 'bookt' };
        }),
        patterns: exp.patterns || {},
        regimes: exp.regimes || {},
        distribution: exp.distribution || {}
      };
      ResearchWorker.loaded = true;
      ResearchWorker.status = 'ready';
      ResearchWorker.stats.sourcesSeen = Math.max(ResearchWorker.stats.sourcesSeen, 1);
      ResearchWorker.stats.strategiesTested = Math.max(
        ResearchWorker.stats.strategiesTested,
        (exp.rules || []).length
      );
      computeLearnPct();
      saveStats();
      console.log('[RW] bookt experience loaded آ· samples=', exp.samples, 'rules=', (exp.rules || []).length);
      try {
        const pol = getPolicy();
        (exp.rules || []).forEach(function (rule) {
          if (rule.action === 'avoid' && rule.weight >= 0.8) pol.onlyStrongBias = Math.max(pol.onlyStrongBias || 0, 0.5);
          if (rule.action === 'follow_momentum') pol.trendBias = Math.max(pol.trendBias || 0, 0.4);
          if (rule.action === 'reduce_size') pol.minScoreBoost = Math.max(pol.minScoreBoost || 0, 0.1);
        });
        // patterns HighWave â†’ avoid ط¯ط± bookt-engine ظ‚ط¨ظ„ط§ظ‹ ظ‡ط³طھط› ط§غŒظ†ط¬ط§ policy
        if (exp.patterns && exp.patterns.HighWave && exp.patterns.HighWave.avoid_pct >= 0.9) {
          pol.highWaveAvoid = true;
        }
        savePolicy(pol);
        console.log('[RW] bookt rules â†’ policy', pol);
      } catch (eP) {}
      // bookt lessons merge
      (exp.lessons || []).forEach(function (L) {
        if (!ResearchWorker.lessons.some(function (x) { return x.text === L; })) {
          ResearchWorker.lessons.unshift({ t: Date.now(), text: L, from: 'bookt' });
        }
      });
      ResearchWorker.stats.bookHintsApplied = Math.max(
        ResearchWorker.stats.bookHintsApplied || 0,
        (exp.rules || []).length
      );
      ResearchWorker.lessons = ResearchWorker.lessons.slice(0, 50);
      return ResearchWorker.kb;
    }
  } catch (e1) {
    console.warn('[RW] bookt load fail', e1);
  }
  // غ²) KB ظ‚ط¯غŒظ…غŒ (ط§ط®طھغŒط§ط±غŒ)
  try {
    const r = await fetch('data/research/knowledge_base.json?v=' + Date.now(), { cache: 'no-store' });
    if (!r.ok) throw new Error('HTTP ' + r.status);
    ResearchWorker.kb = await r.json();
      try { mergeKnowledgeBaseClaims(ResearchWorker.kb); } catch (eM) {}
    ResearchWorker.loaded = true;
    ResearchWorker.status = 'ready';
    ResearchWorker.stats.sourcesSeen = Math.max(
      ResearchWorker.stats.sourcesSeen,
      (ResearchWorker.kb.sources || []).length
    );
    computeLearnPct();
    saveStats();
    return ResearchWorker.kb;
  } catch (e) {
    ResearchWorker.status = 'error';
    console.warn('[RW] KB load fail, using embedded', e);
    ResearchWorker.kb = getEmbeddedKb();
    ResearchWorker.loaded = true;
    ResearchWorker.status = 'ready';
    computeLearnPct();
    return ResearchWorker.kb;
  }
}

function getEmbeddedKb() {
  return {
    version: '0.1.1-embedded',
    note: 'KB ط¯ط§ط®ظ„غŒ (ظپط§غŒظ„ JSON ظ„ظˆط¯ ظ†ط´ط¯)',
    sources: [
      {
        id: 'hudson-urquhart-2021',
        title: 'Technical trading and cryptocurrencies',
        authors: ['Hudson', 'Urquhart'],
        year: 2021,
        status: 'partially_processed',
        key_claims: [
          {
            claim: 'Technical rules can show in-sample edge; data-snooping is a major risk.',
            type: 'author_claim',
            implication: 'Use walk-forward + multiple testing caution; prefer fewer high-quality signals.',
            testable: true
          },
          {
            claim: 'Transaction costs erase many apparent profits.',
            type: 'author_claim',
            implication: 'Never claim PnL without fees.',
            testable: true
          }
        ]
      },
      {
        id: 'orderflow-crypto',
        title: 'Order flow and cryptocurrency returns',
        status: 'partially_processed',
        key_claims: [
          {
            claim: 'Order flow has predictive content for crypto returns.',
            type: 'author_claim',
            implication: 'Volume/CVD features should be weighted in weak regimes.',
            testable: true
          }
        ]
      }
    ],
    strategies: [
      {
        id: 'STR-EMA-MTF-001',
        name: 'MTF EMA + ADX Gate',
        hypothesis: 'MTF trend agreement + ADX improves OOS direction vs random.',
        status: 'implemented_in_wf',
        evidence_status: 'continuous_test'
      },
      {
        id: 'STR-PAT-KNN-002',
        name: 'Pattern kNN',
        hypothesis: 'Similar past return patterns help next-bar direction when confident.',
        status: 'implemented_in_wf',
        evidence_status: 'continuous_test'
      }
    ]
  };
}

/** ط¯ط±ط³ ظ‡ظˆط´ظ…ظ†ط¯ â€” طھظ†ظˆط¹ ط§ظ‚ط¯ط§ظ… + ط³ظ‚ظپ طھع©ط±ط§ط± + ط§ط«ط± ظˆط§ظ‚ط¹غŒ ط±ظˆغŒ policy */
export function applyBookLessons(summary) {
  // ط­ط¯ط§ع©ط«ط± غŒع©â€Œط¨ط§ط± ظ‡ط± غ¸ ط¯ظ‚غŒظ‚ظ‡
  if (ResearchWorker._lastBookAt && Date.now() - ResearchWorker._lastBookAt < 480000) return [];
  ResearchWorker._lastBookAt = Date.now();

  if (!ResearchWorker.policy) {
    ResearchWorker.policy = {
      minScoreBoost: 0, volumeWeight: 1, preferTf: '15m',
      onlyStrongBias: 0, maxTradesPerHour: 12, lastActions: []
    };
  }
  const pol = ResearchWorker.policy;
  const lessons = [];
  const oos = summary && summary.direction_accuracy;
  const cov = summary && summary.coverage;
  const samples = summary && summary.samples;

  // PnL ظˆط§ظ‚ط¹غŒ ط¯ظ…ظˆ / auto (ط§ع¯ط± ط¨ط§ط´ط¯)
  let demoWr = null;
  let demoPnl = null;
  try {
    const learn = JSON.parse(localStorage.getItem('at_learn_v1') || 'null');
    if (learn && learn.trades >= 5) {
      demoWr = learn.wins / Math.max(1, learn.trades);
      demoPnl = learn.pnl;
    }
  } catch (e) {}
  try {
    if (window.Precision && window.Precision.weights) {
      /* ط§ط³طھظپط§ط¯ظ‡ ط؛غŒط±ظ…ط³طھظ‚غŒظ… ط¯ط± policy */
    }
  } catch (e) {}

  function alreadyRecent(action, hours) {
    const cut = Date.now() - (hours || 6) * 3600000;
    const list = ResearchWorker.lessons || [];
    let n = 0;
    for (let i = 0; i < Math.min(list.length, 30); i++) {
      if (list[i].action === action && (list[i].t || 0) > cut) n++;
    }
    return n >= 2; // ط¨غŒط´ ط§ط² غ² ط¨ط§ط± ط¯ط± غ¶ ط³ط§ط¹طھ â†’ طھع©ط±ط§ط± ظ…ظ…ظ†ظˆط¹
  }

  function pushLesson(from, text, action, applyFn) {
    if (alreadyRecent(action, 6)) return;
    if (pol.lastActions.filter(function (a) { return a === action; }).length >= 3) return;
    lessons.push({ from: from, text: text, action: action });
    pol.lastActions.unshift(action);
    if (pol.lastActions.length > 12) pol.lastActions.length = 12;
    if (typeof applyFn === 'function') applyFn();
  }

  // --- طھطµظ…غŒظ… ظ…طھظ†ظˆط¹ ط¨ط± ط§ط³ط§ط³ ظˆط¶ط¹غŒطھ ---
  if (oos != null && oos < 0.48) {
    pushLesson('hudson-urquhart-2021',
      'OOS ط®غŒظ„غŒ ط¶ط¹غŒظپ (' + (oos * 100).toFixed(1) + '%) â€” ظپظ‚ط· STRONG + ط¢ط³طھط§ظ†ظ‡ ط¨ط§ظ„ط§طھط±',
      'only_strong',
      function () {
        pol.onlyStrongBias = Math.min(1, (pol.onlyStrongBias || 0) + 0.25);
        pol.minScoreBoost = Math.min(0.22, (pol.minScoreBoost || 0) + 0.04);
        pol.maxTradesPerHour = Math.max(3, (pol.maxTradesPerHour || 12) - 2);
      });
  } else if (oos != null && oos < 0.52) {
    pushLesson('hudson-urquhart-2021',
      'OOS ط²غŒط± غµغ²ظھ â€” ط¢ط³طھط§ظ†ظ‡ ط³غŒع¯ظ†ط§ظ„ ع©ظ…غŒ ط¨ط§ظ„ط§طھط±',
      'raise_threshold',
      function () {
        pol.minScoreBoost = Math.min(0.18, (pol.minScoreBoost || 0) + 0.03);
      });
  } else if (oos != null && oos >= 0.58) {
    pushLesson('bookt',
      'OOS ط®ظˆط¨ (' + (oos * 100).toFixed(1) + '%) â€” ع©ظ…غŒ ط¢ط²ط§ط¯غŒ ط¨غŒط´طھط± ط¨ط±ط§غŒ ط³غŒع¯ظ†ط§ظ„',
      'relax_threshold',
      function () {
        pol.minScoreBoost = Math.max(0, (pol.minScoreBoost || 0) - 0.02);
        pol.onlyStrongBias = Math.max(0, (pol.onlyStrongBias || 0) - 0.1);
      });
  }

  if (cov != null && cov > 0.65) {
    pushLesson('hudson-urquhart-2021',
      'Coverage ط¨ط§ظ„ط§ â€” ط³غŒع¯ظ†ط§ظ„ ع¯ط²غŒط¯ظ‡â€Œطھط±',
      'reduce_coverage',
      function () {
        pol.minScoreBoost = Math.min(0.2, (pol.minScoreBoost || 0) + 0.02);
      });
  }

  if (oos != null && oos < 0.5 && !alreadyRecent('prefer_volume', 12)) {
    pushLesson('orderflow-crypto',
      'ط¶ط¹ظپ ط¬ظ‡طھ â€” ظˆط²ظ† ط­ط¬ظ…/ط¬ط±غŒط§ظ† ط³ظپط§ط±ط´ ع©ظ…غŒ ط¨ط§ظ„ط§',
      'prefer_volume',
      function () {
        pol.volumeWeight = Math.min(1.35, (pol.volumeWeight || 1) + 0.05);
      });
  }

  // ط§ط² BT ط¨ظ‡طھط±غŒظ† TF
  try {
    const best = window.BTScan && window.BTScan.best;
    if (best) {
      let topTf = null, topAcc = 0;
      const STABLE = { '15m': 1, '30m': 1, '1h': 1, '4h': 1, '1d': 1 };
      Object.keys(best).forEach(function (k) {
        if (k.indexOf('|') < 0) return;
        const e = best[k];
        const tfk = e.tf || k.split('|')[1];
        // 1m/3m/5m ط±ط§ ط¨ط±ط§غŒ policy ظ¾غŒط´ظ†ظ‡ط§ط¯ ظ†ع©ظ† (ظ†ظˆغŒط²)
        if (!STABLE[tfk]) return;
        const a = e.accuracy != null ? e.accuracy : 0;
        const sm = e.samples || 0;
        if (sm >= 40 && a > topAcc) { topAcc = a; topTf = tfk; }
      });
      if (topTf && topAcc >= 0.54 && topTf !== pol.preferTf) {
        pushLesson('bt-scan',
          'ط¨ظ‡طھط±غŒظ† TF ظ¾ط§غŒط¯ط§ط±: ' + topTf + ' آ· acc=' + (topAcc * 100).toFixed(1) + '%',
          'prefer_tf_' + topTf,
          function () { pol.preferTf = topTf; });
      }
    }
  } catch (e) {}

  // PnL ط¯ظ…ظˆ ظˆط§ظ‚ط¹غŒ
  if (demoWr != null && demoWr < 0.4 && demoPnl != null && demoPnl < 0) {
    pushLesson('demo-pnl',
      'ط¨ط±ط¯ ط¯ظ…ظˆ ط¶ط¹غŒظپ (WR=' + Math.round(demoWr * 100) + '%) â€” ط³ط§غŒط² ع©ظ…طھط± ظˆ ظپظ‚ط· STRONG',
      'demo_risk_cut',
      function () {
        pol.onlyStrongBias = Math.min(1, (pol.onlyStrongBias || 0) + 0.3);
        pol.maxTradesPerHour = Math.max(2, (pol.maxTradesPerHour || 8) - 3);
      });
  } else if (demoWr != null && demoWr >= 0.55 && demoPnl > 0) {
    pushLesson('demo-pnl',
      'ط¨ط±ط¯ ط¯ظ…ظˆ ظ‚ط§ط¨ظ„ ظ‚ط¨ظˆظ„ â€” ط­ظپط¸ ط³غŒط§ط³طھ ظپط¹ظ„غŒ',
      'demo_hold_policy',
      function () {
        pol.minScoreBoost = Math.max(0, (pol.minScoreBoost || 0) - 0.01);
      });
  }

  // ط±عکغŒظ… range ط§ط² bookt
  try {
    const exp = ResearchWorker.bookt;
    if (exp && exp.regimes && exp.regimes.range && exp.regimes.range.avoid_pct > 0.5) {
      if (oos != null && oos < 0.53) {
        pushLesson('bookt-regime',
          'ط¯ط± range طھط§ط±غŒط®غŒ ط§ط­طھغŒط§ط· â€” ط¨ط§غŒط§ط³ ظپظ‚ط· STRONG',
          'range_caution',
          function () {
            pol.onlyStrongBias = Math.min(1, (pol.onlyStrongBias || 0) + 0.15);
          });
      }
    }
  } catch (e) {}

  if (!lessons.length) {
    // ظ‡غŒع† ط¯ط±ط³ طھع©ط±ط§ط±غŒ ط§ط¶ط§ظپظ‡ ظ†ع©ظ†
    return [];
  }

  lessons.forEach(function (L) {
    ResearchWorker.lessons.unshift({ t: Date.now(), ...L });
  });
  // bookHints ظپظ‚ط· غŒع©â€Œط¨ط§ط± ط¨ظ‡ ط§ط²ط§غŒ ظ‡ط± ط¯ط³طھظ‡ ط¯ط±ط³ ط¬ط¯غŒط¯ (ظ†ظ‡ ط¨ظ‡ ط§ط²ط§غŒ ظ‡ط± طھع©ط±ط§ط±)
  ResearchWorker.stats.bookHintsApplied = (ResearchWorker.stats.bookHintsApplied || 0) + 1;
  if (ResearchWorker.lessons.length > 40) ResearchWorker.lessons.length = 40;

  // ط°ط®غŒط±ظ‡ policy
  try {
    window.__rwPolicy = pol;
    localStorage.setItem('tabdeal_rw_policy_v1', JSON.stringify(pol));
  } catch (e) {}

  saveStats();
  console.log('[RW] lessons applied', lessons.map(function (x) { return x.action; }), 'policy', pol);
  return lessons;
}

export function getResearchPolicy() {
  try {
    if (!ResearchWorker.policy || ResearchWorker.policy.minScoreBoost == null) {
      const raw = localStorage.getItem('tabdeal_rw_policy_v1');
      if (raw) ResearchWorker.policy = Object.assign(ResearchWorker.policy || {}, JSON.parse(raw));
    }
  } catch (e) {}
  return ResearchWorker.policy || {};
}


export function openResearchPanel() {
  const modal = document.getElementById('researchModal');
  if (modal) modal.style.display = 'flex';
  refreshResearchUI();
}

export function closeResearchPanel() {
  const modal = document.getElementById('researchModal');
  if (modal) modal.style.display = 'none';
}

export async function refreshResearchUI() {
  try {
    await loadKnowledgeBase();
  } catch (e) {
    console.warn('[RW] refresh load', e);
  }
  updateWorkerButton();
  const kb = ResearchWorker.kb || {};
  const st = ResearchWorker.stats;
  const statusEl = document.getElementById('rwStatus');
  if (statusEl) {
    statusEl.textContent =
      'ظˆط¶ط¹غŒطھ: ' + (ResearchWorker.learning ? 'ط¯ط± ط­ط§ظ„ غŒط§ط¯ع¯غŒط±غŒ' : (ResearchWorker.status || 'ready')) +
      ' آ· غŒط§ط¯ع¯غŒط±غŒ: ' + ResearchWorker.learnPct + '%' +
      ' آ· ط¢ط²ظ…ط§غŒط´â€Œظ‡ط§: ' + (st.experiments || 0) +
      ' آ· ط¨ظ‡طھط±غŒظ† ط¯ظ‚طھ: ' + pct(st.bestOos) +
      ' آ· ظ…ظ†ط§ط¨ط¹: ' + ((kb.sources || []).length);
  }
  const src = document.getElementById('rwSources');
  if (src) {
    src.innerHTML = (kb.sources || []).map(function (s) {
      return '<div class="rw-card"><b>' + (s.title || s.id) + '</b>' +
        (s.n ? ' آ· n=' + s.n : '') +
        (s.type ? ' آ· ' + s.type : '') + '</div>';
    }).join('') || '<div style="opacity:.7">ظ…ظ†ط¨ط¹غŒ ظ†غŒط³طھ</div>';
  }
  const strat = document.getElementById('rwStrategies');
  if (strat) {
    strat.innerHTML = (kb.strategies || []).map(function (s) {
      return '<div class="rw-card"><b>' + (s.name || s.id) + '</b>' +
        (s.action ? ' آ· ' + s.action : '') +
        '<br><button class="btn" type="button" data-strat="' + s.id + '">ط¢ط²ظ…ط§غŒط´ WF ط±ظˆغŒ ع†ط§ط±طھ</button></div>';
    }).join('') || '<div style="opacity:.7">ظپط±ط¶غŒظ‡â€Œط§غŒ ظ†غŒط³طھ</div>';
    strat.querySelectorAll('button[data-strat]').forEach(function (btn) {
      btn.addEventListener('click', function () {
        runResearchExperiment(btn.getAttribute('data-strat'));
      });
    });
  }
  const exp = document.getElementById('rwExperiment');
  if (exp) {
    let html = '';
    const last = ResearchWorker.lastExperiment;
    if (last) {
      html += '<div class="rw-card"><b>ط¢ط®ط±غŒظ† ط¢ط²ظ…ط§غŒط´:</b> ' + (last.strategyId || '') +
        ' آ· ok=' + !!last.ok +
        ' آ· OOS=' + pct(last.summary && last.summary.direction_accuracy) +
        '<br>' + (last.message || '') + '</div>';
    }
    if (ResearchWorker.lessons && ResearchWorker.lessons.length) {
      html += '<div class="rw-card"><b>ط¯ط±ط³â€Œظ‡ط§غŒ ط§ط®غŒط± (ظ…ظ†ط¨ط¹/ط¢ط²ظ…ط§غŒط´):</b><ul style="margin:6px 0 0 18px;padding:0">' +
        ResearchWorker.lessons.slice(0, 8).map(function (L) {
          return '<li>[' + (L.from || 'exp') + '] ' + (L.text || L) + '</li>';
        }).join('') + '</ul></div>';
    }
    exp.innerHTML = html || '<div style="opacity:.7;font-size:12px">ظ‡ظ†ظˆط² ط¢ط²ظ…ط§غŒط´غŒ ط§ظ†ط¬ط§ظ… ظ†ط´ط¯ظ‡ â€” ط±ظˆغŒ ط¯ع©ظ…ظ‡ ط¢ط²ظ…ط§غŒط´ ط¨ط²ظ†غŒط¯ غŒط§ WORKER ط±ط§ ط±ظˆط´ظ† ع©ظ†غŒط¯</div>';
  }
  try { toast('ع©طھط§ط¨ط®ط§ظ†ظ‡ ط¯ط§ظ†ط´ ط¨ظ‡â€Œط±ظˆط² ط´ط¯ آ· bookt ' + ((ResearchWorker.bookt && ResearchWorker.bookt.samples) || 0) + ' ظ†ظ…ظˆظ†ظ‡', 'ok'); } catch (e) {}
}

function pct(x) {
  if (x == null || !isFinite(x)) return 'â€”';
  return (x * 100).toFixed(1) + '%';
}

export async function runResearchExperiment(strategyId) {
  if (!ResearchWorker.loaded) await loadKnowledgeBase();
  const data = (S.candles || []).slice();
  if (!data || data.length < 80) {
    toast('ع©ظ†ط¯ظ„ ع©ط§ظپغŒ ظ†غŒط³طھ â€” ع†ط§ط±طھ ط±ط§ ظ„ظˆط¯ ع©ظ†غŒط¯', 'err');
    applyBookLessons(null);
    return null;
  }
  ResearchWorker.status = 'running';
  updateWorkerButton();
  try {
    const result = runWalkForward(data, {
      horizon: 1, trainSize: 60, testSize: 12, step: 12, tf: S.tf || '15m'
    });
    ResearchWorker.stats.experiments++;
    ResearchWorker.stats.strategiesTested = Math.min(
      99,
      ResearchWorker.stats.strategiesTested + 1
    );
    const oos = result && result.summary && result.summary.direction_accuracy;
    if (oos != null) {
      ResearchWorker.stats.lastOos = oos;
      if (ResearchWorker.stats.bestOos == null || oos > ResearchWorker.stats.bestOos) {
        ResearchWorker.stats.bestOos = oos;
      }
      if (oos > 0.52) ResearchWorker.stats.wins++;
      if (oos < 0.52) applyBookLessons(result.summary);
    }
    ResearchWorker.lastExperiment = {
      strategyId: strategyId || 'manual',
      ok: !!(result && result.ok),
      summary: result && result.summary,
      message: result && result.message,
      at: Date.now()
    };
    computeLearnPct();
    saveStats();
    ResearchWorker.status = ResearchWorker.learning ? 'learning' : 'ready';
    updateWorkerButton();
    if (result && result.ok) {
      toast('ط¢ط²ظ…ط§غŒط´ ظ¾عکظˆظ‡ط´غŒ آ· ط¯ظ‚طھ ' + pct(oos) + ' آ· غŒط§ط¯ع¯غŒط±غŒ ' + ResearchWorker.learnPct + '%', 'ok');
    }
    refreshResearchUI();
    return result;
  } catch (e) {
    ResearchWorker.status = 'error';
    applyBookLessons(null);
    toast('ط®ط·ط§ ط¯ط± ط¢ط²ظ…ط§غŒط´', 'err');
    updateWorkerButton();
    return null;
  }
}

/** ط­ظ„ظ‚ظ‡ غŒط§ط¯ع¯غŒط±غŒ ظ…ط¯ط§ظˆظ… â€” ط¢ط²ظ…ط§غŒط´ ظˆط§ظ‚ط¹غŒ ط¯ظˆط±ظ‡â€Œط§غŒ */
async function learnTick() {
  if (!ResearchWorker.learning) return;
  ResearchWorker.status = 'learning';
  updateWorkerButton();
  try {
    await runResearchExperiment('AUTO-LEARN');
  } catch (e) {
    console.warn('[RW] learn tick', e);
  }
  if (ResearchWorker.learning) {
    ResearchWorker.learnTimer = setTimeout(learnTick, 120000); // ظ‡ط± غ±غ²غ°ط« â€” ط³ط¨ع©â€Œطھط±
  }
}

export function startWorkerLearning() {
  if (ResearchWorker.learning) return;
  ResearchWorker.learning = true;
  ResearchWorker.status = 'learning';
  updateWorkerButton();
  toast('غŒط§ط¯ع¯غŒط±غŒ ط±ظˆط´ظ† ط´ط¯ آ· ط¢ط²ظ…ط§غŒط´ ط¯ظˆط±ظ‡â€Œط§غŒ + ط¯ط±ط³ ط§ط² ظ…ظ†ط§ط¨ط¹', 'ok');
  learnTick();
}

export function stopWorkerLearning() {
  ResearchWorker.learning = false;
  if (ResearchWorker.learnTimer) {
    clearTimeout(ResearchWorker.learnTimer);
    ResearchWorker.learnTimer = null;
  }
  ResearchWorker.status = 'ready';
  updateWorkerButton();
  toast('غŒط§ط¯ع¯غŒط±غŒ ظ…طھظˆظ‚ظپ ط´ط¯', 'ok');
}

export function toggleWorkerLearning() {
  if (ResearchWorker.learning) stopWorkerLearning();
  else startWorkerLearning();
}

export function updateWorkerButton() {
  const btn = document.getElementById('rwLearnBtn');
  if (!btn) return;
  const pctEl = document.getElementById('rwLearnPct');
  computeLearnPct();
  if (pctEl) pctEl.textContent = ResearchWorker.learnPct + '%';
  btn.classList.toggle('learning', !!ResearchWorker.learning);
  btn.classList.toggle('off', !ResearchWorker.learning);
  btn.title = ResearchWorker.learning
    ? ('غŒط§ط¯ع¯غŒط±غŒ ظپط¹ط§ظ„ آ· ' + ResearchWorker.learnPct + '% آ· ع©ظ„غŒع©=طھظˆظ‚ظپ')
    : ('Worker غŒط§ط¯ع¯غŒط±غŒ آ· ' + ResearchWorker.learnPct + '% آ· ع©ظ„غŒع©=ط´ط±ظˆط¹');
}

if (typeof window !== 'undefined') {
  window.ResearchWorker = ResearchWorker;
  Object.assign(window, {
    openResearchPanel,
    closeResearchPanel,
    refreshResearchUI,
    runResearchExperiment,
    loadKnowledgeBase,
    startWorkerLearning,
    stopWorkerLearning,
    toggleWorkerLearning,
    ResearchWorker,
    computeLearnPct
  });
}


/** ط¨ط§غŒط§ط³ ط§ظ„ع¯ظˆ/ط±عکغŒظ… ط§ط² طھط¬ط±ط¨ظ‡ bookt ط±ظˆغŒ ط§ظ…طھغŒط§ط² ط³غŒع¯ظ†ط§ظ„ */
export function applyBooktBias(score, ctx) {
  ctx = ctx || {};
  const exp = ResearchWorker.bookt;
  if (!exp || !exp.patterns) return score;
  let s = score;
  const pat = ctx.pattern || '';
  const reg = ctx.regime || '';
  const ps = exp.patterns[pat];
  if (ps && ps.hint === 'bullish_bias') s += 0.12;
  if (ps && ps.hint === 'bearish_bias') s -= 0.12;
  if (ps && ps.hint === 'caution_high_noise') s *= 0.85;
  if (reg === 'range' && Math.abs(s) < 0.35) s *= 0.7;
  if (reg === 'trend') s *= 1.08;
  return s;
}

if (typeof window !== 'undefined') {
  window.applyBooktBias = applyBooktBias;
  window.getResearchPolicy = getResearchPolicy;
  window.__rwPolicy = ResearchWorker.policy;
}

========== js\lab\rl-veto-engine.js ==========
/**
 * js/lab/rl-veto-engine.js
 * RL ظˆطھظˆ ظ†ط±ظ… â€” ط¯غŒع¯ط± ط¨ط§ ط§ط·ظ…غŒظ†ط§ظ† ط¬ط¹ظ„غŒ غ±غ°غ°ظھ ط³غŒع¯ظ†ط§ظ„ ط±ط§ ظ†ظ…غŒâ€Œع©ط´ط¯
 */
import { S } from '../core/state.js';

const API_URL = 'http://127.0.0.1:5001';
const TIMEOUT_MS = 12000;

function softMode() {
  try {
    if (typeof window !== 'undefined' && window.VETO_SOFT === false) return false;
  } catch (e) {}
  return true;
}

export async function fetchRLDecision() {
  try {
    const controller = new AbortController();
    const timeoutId = setTimeout(() => controller.abort(), TIMEOUT_MS);
    const response = await fetch(`${API_URL}/rl-decision?symbol=${S.symbol || 'BTCUSDT'}`, {
      signal: controller.signal
    });
    clearTimeout(timeoutId);
    if (!response.ok) throw new Error('HTTP ' + response.status);
    return await response.json();
  } catch (e) {
    return { ok: false };
  }
}

function isBuy(s) {
  return s === 'BUY' || s === 'STRONG_BUY';
}
function isSell(s) {
  return s === 'SELL' || s === 'STRONG_SELL';
}

/**
 * @param {object} signal lab signal
 * @param {object} rl { ok, action: BUY|SELL|HOLD, confidence: 0-1 }
 */
export function applyRLVeto(signal, rl) {
  if (!rl || !rl.ok) return signal;
  const soft = softMode();
  const action = (rl.action || rl.decision || 'HOLD').toUpperCase();
  let conf = +(rl.confidence != null ? rl.confidence : rl.conf != null ? rl.conf : 0.5);
  if (conf > 1) conf = conf / 100;
  conf = Math.max(0, Math.min(1, conf));

  let modified = { ...signal };
  const sig = modified.signal || modified.state || 'HOLD';

  // ظپظ‚ط· ط§ع¯ط± RL ط¨ط§ ط§ط·ظ…غŒظ†ط§ظ† ط®غŒظ„غŒ ط¨ط§ظ„ط§ ظ…ط®ط§ظ„ظپ ط¨ط§ط´ط¯
  const opposeBuy = isBuy(sig) && action === 'SELL' && conf >= 0.85;
  const opposeSell = isSell(sig) && action === 'BUY' && conf >= 0.85;

  if (opposeBuy || opposeSell) {
    if (soft) {
      modified.confidence = Math.max(18, +(modified.confidence || 50) - Math.round(22 * conf));
      modified.reason = (modified.reason || '') + ' | RL soft oppose ' + action;
      console.log('[RL] soft oppose آ· confâ†“ آ· RL=', action, conf.toFixed(2));
    } else {
      modified.signal = 'HOLD';
      modified.state = 'NO_TRADE';
      modified.reason = (modified.reason || '') + ' | RL veto ' + action;
      console.log('[RL] ًں›‘ hard veto آ· RL=', action);
    }
  } else if (action === 'HOLD' && conf >= 0.7 && (isBuy(sig) || isSell(sig))) {
    modified.confidence = Math.max(25, +(modified.confidence || 50) - 8);
  } else {
    // ظ‡ظ…â€Œط¬ظ‡طھ: ع©ظ…غŒ طھظ‚ظˆغŒطھ
    if ((isBuy(sig) && action === 'BUY') || (isSell(sig) && action === 'SELL')) {
      modified.confidence = Math.min(92, +(modified.confidence || 50) + Math.round(6 * conf));
    }
  }
  return modified;
}

if (typeof window !== 'undefined') {
  window.fetchRLDecision = fetchRLDecision;
  window.applyRLVeto = applyRLVeto;
  console.log('[RL] RL Veto Engine loaded آ· SOFT');
}

========== js\lab\signal-discipline.js ==========
/**
 * signal-discipline.js
 * ط§ظ†ط¶ط¨ط§ط· ط³غŒع¯ظ†ط§ظ„ ط³ط¨ع©: ظپظ‚ط· ظˆظ‚طھغŒ TF ظ…ظ†طھط®ط¨ طھط³طھط± + ط±عکغŒظ… + ط¬ظ‡طھ ظ‡ظ…â€Œط®ظˆط§ظ† ط¨ط§ط´ظ†ط¯
 * ط¯ط§ط¯ظ‡ظ” طھط³طھط± ط±ط§ ظپظ‚ط· ظ…غŒâ€Œط®ظˆط§ظ†ط¯ â€” ظ‡غŒع† ظ„ط§ع¯/cal ط±ط§ ظ¾ط§ع© غŒط§ ط¨ط§ط²ظ†ظˆغŒط³غŒ ظ†ظ…غŒâ€Œع©ظ†ط¯
 */
import { S } from '../core/state.js';

/**
 * @returns {{ ok: boolean, side: string|null, reason: string, confAdj: number, meta: object }}
 */
export function applySignalDiscipline(fin, context) {
  context = context || {};
  const out = {
    ok: true,
    side: null,
    reason: '',
    confAdj: 0,
    meta: {}
  };

  try {
    const data = context.data || S.candles || [];
    const curTf = S.tf || '15m';
    const signal = (fin && (fin.signal || fin.state)) || '';
    const isBuy = String(signal).toUpperCase().includes('BUY');
    const isSell = String(signal).toUpperCase().includes('SELL');
    if (!isBuy && !isSell) {
      out.reason = 'no-directional';
      return out;
    }

    // â”€â”€ غ±) ط¨ظ‡طھط±غŒظ† TF ط§ط² طھط³طھط± (ظپظ‚ط· ط®ظˆط§ظ†ط¯ظ†) â”€â”€
    let best = null;
    try {
      if (typeof window.pickBestTfFromTester === 'function') {
        best = window.pickBestTfFromTester(S.symbol || 'BTCUSDT');
      }
    } catch (e) {}
    out.meta.best = best;

    // â”€â”€ غ²) ط±عکغŒظ… ط¨ط§ط²ط§ط± â”€â”€
    let regime = null;
    try {
      if (typeof window.marketRegime === 'function') {
        regime = window.marketRegime(data);
      }
    } catch (e2) {}
    // fallback ط®غŒظ„غŒ ط³ط¨ع©
    if (!regime && data.length >= 30) {
      const c = data.map(function (x) { return +x.close; });
      const last = c[c.length - 1];
      const prev = c[c.length - 15] || c[0];
      const slope = (last - prev) / Math.max(prev, 1);
      regime = {
        regime: Math.abs(slope) > 0.012 ? (slope > 0 ? 'trend_up' : 'trend_down') : 'range',
        regimeLabel: Math.abs(slope) > 0.012 ? (slope > 0 ? 'ط±ظˆظ†ط¯ طµط¹ظˆط¯غŒ' : 'ط±ظˆظ†ط¯ ظ†ط²ظˆظ„غŒ') : 'ط±ظ†ط¬'
      };
    }
    out.meta.regime = regime;

    // â”€â”€ غ³) ظ‚ظˆط§ظ†غŒظ† ظ†ط±ظ… â”€â”€
    let confAdj = 0;
    const reasons = [];

    // 3a) ط§ع¯ط± طھط³طھط± ط¨ط±ط§غŒ TF ظپط¹ظ„غŒ ط¶ط¹غŒظپ ط§ط³طھ ظˆظ„غŒ TF ط¨ظ‡طھط± ط¯ط§ط±ط¯
    if (best && !best.provisional && best.n >= 12) {
      const bestAcc = best.acc || 0;
      // ط§ع¯ط± ط¨ظ‡طھط±غŒظ† TF ظ‡ظ…غŒظ† TF ظپط¹ظ„غŒ ط§ط³طھ ظˆ ط¯ظ‚طھ ط®ظˆط¨ â†’ طھظ‚ظˆغŒطھ ط®ظپغŒظپ
      if (best.tf === curTf && bestAcc >= 55) {
        confAdj += 3;
        reasons.push('TF ظ…ظ†طھط®ط¨ طھط³طھط±=' + best.tf + ' âœ“');
      }
      // ط§ع¯ط± TF ظپط¹ظ„غŒ ط؛غŒط± ط§ط² ط¨ظ‡طھط±غŒظ† ط§ط³طھ ظˆ ط¨ظ‡طھط±غŒظ† ط®غŒظ„غŒ ط¨ظ‡طھط± ط§ط³طھ â†’ طھط¶ط¹غŒظپ / طµط¨ط±
      if (best.tf !== curTf && bestAcc >= 55) {
        confAdj -= 8;
        reasons.push('ط¨ظ‡طھط± ط§ط³طھ ط±ظˆغŒ ' + best.tf + ' (ط¯ظ‚طھ ' + bestAcc.toFixed(0) + '%)');
        // ظپظ‚ط· ط§ع¯ط± ط¯ظ‚طھ TF ظپط¹ظ„غŒ ط±ط§ ظ‡ظ… ط¨طھظˆط§ظ†غŒظ… ط¨ط¨غŒظ†غŒظ…
        try {
          if (typeof window.getPredReport === 'function') {
            const cur = window.getPredReport({ sym: S.symbol || 'BTCUSDT', tf: curTf });
            out.meta.curRep = { n: cur && cur.n, dirAcc: cur && cur.dirAcc, dirAcc50: cur && cur.dirAcc50 };
            if (cur && cur.n >= 12 && (cur.dirAcc50 != null ? cur.dirAcc50 : cur.dirAcc) < 48) {
              // ط³غŒع¯ظ†ط§ظ„ ط¬ظ‡طھâ€Œط¯ط§ط± ط±ظˆغŒ TF ط¶ط¹غŒظپ â†’ ط¨ظ‡ WAIT
              out.ok = false;
              out.reason = 'ط§ظ†ط¶ط¨ط§ط·: TF ظپط¹ظ„غŒ (' + curTf + ') ط¶ط¹غŒظپ آ· ظ…ظ†طھط®ط¨ طھط³طھط± ' + best.tf;
              out.confAdj = confAdj;
              return out;
            }
          }
        } catch (e3) {}
      }
    }

    // 3b) ط±عکغŒظ… ط®ظ„ط§ظپ ط¬ظ‡طھ ط³غŒع¯ظ†ط§ظ„
    if (regime && regime.regime) {
      const r = regime.regime;
      if (isBuy && r === 'trend_down') {
        confAdj -= 10;
        reasons.push('ط±عکغŒظ… ظ†ط²ظˆظ„غŒ ط¹ظ„غŒظ‡ BUY');
      } else if (isSell && r === 'trend_up') {
        confAdj -= 10;
        reasons.push('ط±عکغŒظ… طµط¹ظˆط¯غŒ ط¹ظ„غŒظ‡ SELL');
      } else if (r === 'range' || r === 'squeeze') {
        confAdj -= 4;
        reasons.push('ط±ظ†ط¬/ظپط´ط±ط¯ع¯غŒ آ· conf ع©ظ…طھط±');
      } else if ((isBuy && r === 'trend_up') || (isSell && r === 'trend_down')) {
        confAdj += 4;
        reasons.push('ط±عکغŒظ… ظ‡ظ…â€Œط¬ظ‡طھ');
      }
      // volatile: ظپظ‚ط· ع©ظ…غŒ ع©ظ… ع©ظ†
      if (r === 'volatile') {
        confAdj -= 3;
        reasons.push('ظ†ظˆط³ط§ظ† ط¨ط§ظ„ط§');
      }
    }

    // ط§ع¯ط± ط§ط¹طھظ…ط§ط¯ ط¨ط¹ط¯ ط§ط² طھظ†ط¸غŒظ… ط®غŒظ„غŒ ظ¾ط§غŒغŒظ† ط´ط¯ â†’ block ظ†ط±ظ…
    const baseConf = Number(fin.confidence) || 50;
    const newConf = baseConf + confAdj;
    out.confAdj = confAdj;
    out.meta.reasons = reasons;
    out.meta.newConf = newConf;

    if (newConf < 42 && confAdj <= -8) {
      out.ok = false;
      out.reason = 'ط§ظ†ط¶ط¨ط§ط·: ط§ط¹طھظ…ط§ط¯ ظ¾ط§غŒغŒظ† ط¨ط¹ط¯ ط§ط² ط±عکغŒظ…/TF آ· ' + reasons.join(' آ· ');
      return out;
    }

    out.ok = true;
    out.reason = reasons.length ? reasons.join(' آ· ') : 'discipline-pass';
    return out;
  } catch (e) {
    out.ok = true; // ط¯ط± ط®ط·ط§ ط³غŒع¯ظ†ط§ظ„ ط±ط§ ظ†ط´ع©ظ†
    out.reason = 'discipline-skip';
    return out;
  }
}

if (typeof window !== 'undefined') {
  window.applySignalDiscipline = applySignalDiscipline;
}

========== js\lab\strat-evo-bridge.js ==========
/**
 * strat-evo-bridge.js
 * ط§طھطµط§ظ„ ظ†ط±ظ… ط¨ظ‡طھط±غŒظ† عکظ†ظˆظ… StratEvo ظ‡ط± TF â†’ ظˆط²ظ† Lab ظ‡ظ…ط§ظ† TF
 * ط³ط¨ع© آ· ط¨ط¯ظˆظ† ط±غŒط³طھ طھط³طھط± آ· ط¨ط¯ظˆظ† ع©ط§ط± ط³ظ†ع¯غŒظ† ط¯ط± UI thread ط¨غŒط´ ط§ط² ط­ط¯
 */
import { S } from '../core/state.js';

const APPLY_KEY = 'bitking_strat_lab_bridge_v1';

/** ظ†ع¯ط§ط´طھ ظˆط²ظ† عکظ†ظˆظ… ط¨ظ‡ ظ†ط§ظ… ظ…ظˆطھظˆط±ظ‡ط§غŒ Lab */
const MAP = {
  volW: ['ط­ط¬ظ…', 'CVD/Flow', 'VWAP', 'ظ†ظ‡ظ†ع¯ / Whale', 'Bookt', 'BooktStrong'],
  momW: ['طھع©ظ†غŒع©ط§ظ„', 'ط¢ظ…ط§ط± / ML', 'ظ¾غŒط´â€Œط¨غŒظ†غŒ ع©ظ†ط¯ظ„', 'PatternSim'],
  trendW: ['ط³ط§ط®طھط§ط± ط¨ط§ط²ط§ط±', 'S/R Levels', 'MTF Confluence', 'HMM Regime', 'Fibonacci', 'Bollinger']
};

function loadApplied() {
  try { return JSON.parse(localStorage.getItem(APPLY_KEY) || '{}') || {}; } catch (e) { return {}; }
}
function saveApplied(o) {
  try { localStorage.setItem(APPLY_KEY, JSON.stringify(o)); } catch (e) {}
}

/**
 * ط§ط¹ظ…ط§ظ„ ظ†ط±ظ… عکظ†ظˆظ… ط¨ط±طھط± TF ظپط¹ظ„غŒ ط±ظˆغŒ LAB.engineWeights
 * @returns {object|null}
 */
export function applyBestGenomeToLab(tf, genome) {
  try {
    tf = tf || (S && S.tf) || '15m';
    if (!genome) {
      if (typeof window.getBestStrat === 'function') genome = window.getBestStrat(tf);
      else if (window.StratEvo && window.StratEvo.best) genome = window.StratEvo.best[tf];
    }
    if (!genome || genome.acc == null) return null;
    // ط­ط¯ط§ظ‚ظ„ ع©غŒظپغŒطھ
    if (genome.acc < 0.52) return null;
    if ((genome.samples || 0) < 20 && genome.acc < 0.58) return null;

    const LAB = (typeof window !== 'undefined' && window.LAB) ? window.LAB : null;
    // ط§ع¯ط± LAB.engineWeights ظ†غŒط³طھ ط¨ط³ط§ط²
    if (typeof window !== 'undefined') {
      if (!window.LAB) window.LAB = {};
      if (!window.LAB.engineWeights) window.LAB.engineWeights = {};
    }
    const ew = window.LAB.engineWeights;

    const blend = 0.35; // ظ†ط±ظ… â€” غ³غµظھ عکظ†ظˆظ…طŒ غ¶غµظھ ظ‚ط¨ظ„غŒ
    const touch = function (names, factor) {
      (names || []).forEach(function (name) {
        const prev = ew[name] || { weight: 1, samples: 0, acc: 0.5 };
        const w0 = Number(prev.weight) || 1;
        const w1 = Math.max(0.45, Math.min(1.85, factor));
        const nw = w0 * (1 - blend) + w1 * blend;
        ew[name] = {
          weight: +nw.toFixed(4),
          samples: Math.max(prev.samples || 0, genome.samples || 0),
          acc: genome.acc,
          source: 'strat-evo',
          tf: tf,
          at: Date.now()
        };
      });
    };

    touch(MAP.volW, genome.volW != null ? genome.volW : 1);
    touch(MAP.momW, genome.momW != null ? genome.momW : 1);
    touch(MAP.trendW, genome.trendW != null ? genome.trendW : 1);

    // ط¢ط³طھط§ظ†ظ‡ ط³ط®طھâ€Œع¯غŒط±غŒ ط±ظˆغŒ Lab
    try {
      window.LAB.stratGate = {
        tf: tf,
        minScore: genome.minScore,
        onlyStrong: !!genome.onlyStrong,
        horizon: genome.horizon || 1,
        acc: genome.acc,
        name: genome.name || '',
        at: Date.now()
      };
    } catch (eG) {}

    const rec = loadApplied();
    rec[tf] = {
      acc: genome.acc,
      name: genome.name,
      at: Date.now(),
      volW: genome.volW,
      momW: genome.momW,
      trendW: genome.trendW
    };
    saveApplied(rec);

    console.log('[STRATâ†’LAB] applied', tf, genome.name || '', 'acc=', ((genome.acc || 0) * 100).toFixed(1) + '%', {
      volW: genome.volW, momW: genome.momW, trendW: genome.trendW, minScore: genome.minScore
    });
    return rec[tf];
  } catch (e) {
    console.warn('[STRATâ†’LAB]', e);
    return null;
  }
}

/** ط¨ط±ط§غŒ TF ظپط¹ظ„غŒ ط§ط² best ط°ط®غŒط±ظ‡â€Œط´ط¯ظ‡ */
export function syncCurrentTfGenome() {
  try {
    const tf = (S && S.tf) || '15m';
    return applyBestGenomeToLab(tf, null);
  } catch (e) { return null; }
}

if (typeof window !== 'undefined') {
  window.applyBestGenomeToLab = applyBestGenomeToLab;
  window.syncCurrentTfGenome = syncCurrentTfGenome;
}

========== js\ui\api-panel.js ==========
/* â™› BitKing Pro â€” ظ…ظ†ظˆغŒ API طµط±ط§ظپغŒ طھط¨â€Œط¯غŒظ„ ع©ط§ظ…ظ„ط§ظ‹ ط؛غŒط±ظپط¹ط§ظ„ */
const BITKING_API_DISABLED = true;
function _apiDisabledMsg() {
  try {
    if (typeof toast === 'function') toast('ظ…ظ†ظˆغŒ API ط¯ط± BitKing Pro ط؛غŒط±ظپط¹ط§ظ„ ط§ط³طھ', 'info');
    else console.info('[BitKing] API menu disabled');
  } catch (e) {}
  return false;
}
/**
 * js/ui/api-panel.js
 * Tabdeal Pro Terminal â€” ط§طھطµط§ظ„ ط¨ظ‡ API
 */

import { S } from '../core/state.js';
import { toast, loadDemoWallet } from '../core/utils.js';
import { TD, setKeys, loadKeys, saveKeys, clearKeys, tdPing, tdSigned } from '../api/tabdeal-client-v2.js';
import { loadSymbols } from '../api/tabdeal-market-v2.js';
import { loadAssetsWhitelist, refreshAccount } from '../api/tabdeal-account.js';
import { renderAll } from '../trading/positions.js';
import { startTickerPolling } from '../market/ticker.js';

// â”€â”€â”€ ط§طھطµط§ظ„ â”€â”€â”€
async function connectAPI_DISABLED_ORIG() {
  const keyEl = document.getElementById('apiKey');
  const secEl = document.getElementById('apiSecret');
  const btn = document.getElementById('apiConnectBtn');
  const status = document.getElementById('apiStatus');
  const statusBar = document.getElementById('apiStatusBar');

  if (!keyEl || !secEl) return;

  const key = keyEl.value.trim();
  const secret = secEl.value.trim();

  if (!key || !secret) {
    toast('API Key ظˆ Secret ط±ط§ ظˆط§ط±ط¯ ع©ظ†غŒط¯', 'er');
    return;
  }

  setKeys(key, secret);

  if (btn) { btn.disabled = true; btn.textContent = 'ط§طھطµط§ظ„...'; }
  if (status) { status.textContent = 'ط¯ط± ط­ط§ظ„ ط§طھطµط§ظ„...'; status.style.color = 'var(--yl)'; }

  try {
    // غ±) ping
    const p = await tdPing();
    if (!p.ok) throw new Error(p.error || 'ping fail');

    // غ²) طھط³طھ signed â€” ط·ط¨ظ‚ docs ط±ط³ظ…غŒ: /r/fapi/v3/account ط³ظ¾ط³ balance
    let account = null;
    let lastErr = null;
    const tryPaths = [
      '/r/fapi/v3/account',
      '/r/fapi/v2/account',
      '/r/fapi/v1/account',
      '/r/fapi/v1/balance',
      '/r/fapi/v2/balance',
      '/fapi/v3/account',
      '/fapi/v1/account',
      '/r/api/v1/account',
      '/r/api/v3/account'
    ];
    for (const path of tryPaths) {
      try {
        account = await tdSigned('GET', path, {});
        console.log('[API] signed OK', path);
        lastErr = null;
        break;
      } catch (e) {
        lastErr = e;
        console.warn('[API] signed fail', path, e.message || e);
      }
    }
    if (!account) {
      throw new Error(
        'ط­ط³ط§ط¨ Tabdeal ظ¾ط§ط³ط® ظ†ط¯ط§ط¯. ' +
        (lastErr && lastErr.message ? lastErr.message : '') +
        ' آ· ظ¾ط±ظˆع©ط³غŒ (ظ¾ظˆط±طھ 8787) ظˆ ظپط¹ط§ظ„ ط¨ظˆط¯ظ† ظپغŒظˆع†ط±ط² ط±ظˆغŒ ع©ظ„غŒط¯ ط±ط§ ع†ع© ع©ظ†غŒط¯'
      );
    }

    // â­گ ط°ط®غŒط±ظ‡ ظ…ط¬ظˆط² طھط±غŒط¯
    S.permissions = S.permissions || {};
    if (account) {
      if (account.canTrade != null) S.permissions.canTrade = !!account.canTrade;
      if (account.canDeposit != null) S.permissions.canDeposit = !!account.canDeposit;
      if (account.canWithdraw != null) S.permissions.canWithdraw = !!account.canWithdraw;
      console.log('[API] permissions:', S.permissions, 'canTrade=', S.permissions.canTrade);
    }

    TD.connected = true;
    S.mode = 'live';
    try { setApiStatusUI(true); } catch (eUi) {}

    // ط§ط³طھط®ط±ط§ط¬ ظپظˆط±غŒ ظ…ظˆط¬ظˆط¯غŒ ط§ط² ظ‡ظ…ط§ظ† ظ¾ط§ط³ط® account (docs: assets[])
    try {
      if (!S.assets) S.assets = {};
      const assetsArr = (account && account.assets) || (account && account.balances) || null;
      if (Array.isArray(assetsArr)) {
        assetsArr.forEach(row => {
          if (!row || !row.asset) return;
          const a = String(row.asset).toUpperCase();
          const avail = parseFloat(row.availableBalance ?? row.available ?? row.crossWalletBalance ?? 0) || 0;
          const wallet = parseFloat(row.walletBalance ?? row.balance ?? avail) || 0;
          const margin = parseFloat(row.marginBalance ?? wallet) || 0;
          S.assets[a] = Object.assign(S.assets[a] || {}, {
            free: avail,
            availableBalance: avail,
            walletBalance: wallet,
            marginBalance: margin,
            futures: Math.max(avail, wallet),
            total: Math.max(wallet, avail),
            locked: parseFloat(row.locked || 0) || 0
          });
        });
      }
      // ط§ع¯ط± ط®ظˆط¯ account ط³ط·ط­ ط¨ط§ظ„ط§ ظ…ظˆط¬ظˆط¯غŒ ط¯ط§ط´طھ
      if (account && account.availableBalance != null && !S.assets.USDT) {
        const avail = parseFloat(account.availableBalance) || 0;
        S.assets.USDT = { free: avail, availableBalance: avail, futures: avail, total: avail, walletBalance: avail };
      }
    } catch (eParse) { console.warn('[API] parse account assets', eParse); }

    // ظ‚غŒظ…طھ/ع©ظ†ط¯ظ„ ط¹ظ…ظˆظ…غŒ: Binance WS â€” ط­ط³ط§ط¨ ط§ط² Tabdeal
    console.log('âœ… [API] Live mode آ· market data stays on public WS آ· account via Tabdeal');

    // غ³) ظ†ظ…ط§ط¯ظ‡ط§ (ط®ط·ط§ ظ†ط¨ط§غŒط¯ ط§طھطµط§ظ„ ط±ط§ ط¨ط´ع©ظ†ط¯)
    try { await loadSymbols(); } catch (e) { console.warn('loadSymbols', e); }
    try { await loadAssetsWhitelist(); } catch (e) {}

    // غ´) refresh ع©ط§ظ…ظ„
    try { await refreshAccount(); } catch (eAcc) {
      console.warn('[API] refreshAccount soft fail', eAcc.message || eAcc);
    }

    try {
      const u = S.assets && S.assets.USDT ? S.assets.USDT : {};
      const total = Math.max(
        Number(u.walletBalance) || 0,
        Number(u.marginBalance) || 0,
        Number(u.availableBalance) || 0,
        Number(u.futures) || 0,
        Number(u.free) || 0,
        Number(u.total) || 0
      );
      S.wallet = total;
      console.log('[API] Live balance USDT:', u, 'â†’ wallet=', S.wallet);
    } catch (e) {}

    // غµ) UI â€” ط­طھظ…ط§ظ‹ ط¨ط¬ Live
    const tradeOk = !(S.permissions && S.permissions.canTrade === false);
    if (status) {
      status.textContent = tradeOk
        ? ('ظ…طھطµظ„ âœ“ آ· ' + (Number(S.wallet) || 0).toFixed(2) + ' USDT')
        : 'ظ…طھطµظ„ آ· طھط±غŒط¯ ط؛غŒط±ظپط¹ط§ظ„!';
      status.style.color = tradeOk ? 'var(--gn)' : 'var(--yl)';
    }

    const badge = document.getElementById('modeBadge');
    if (badge) {
      badge.textContent = 'Live';
      badge.style.background = '#00c853';
      badge.style.color = '#fff';
      badge.title = 'ظ…طھطµظ„ ط¨ظ‡ Tabdeal آ· canTrade=' + tradeOk;
    }
    const demoBtn = document.getElementById('btnDemoMode');
    if (demoBtn) demoBtn.style.display = '';

    if (S.permissions && S.permissions.canTrade === false) {
      toast('API ظˆطµظ„ ط´ط¯ ظˆظ„غŒ canTrade=false â€” ط¯ط± ظ¾ظ†ظ„ Tabdeal ط¨ط±ط§غŒ ع©ظ„غŒط¯طŒ ط¯ط³طھط±ط³غŒ Futures/Trade ط±ط§ ظپط¹ط§ظ„ ع©ظ†', 'er');
    } else {
      toast('ط§طھطµط§ظ„ Live ط¨ط±ظ‚ط±ط§ط± آ· canTrade=' + (S.permissions.canTrade != null ? S.permissions.canTrade : 'OK'), 'ok');
    }

    // غ¶) ط¯ع©ظ…ظ‡â€Œظ‡ط§غŒ ط§ط¶ط§ظپغŒ + ظ…ط®ظپغŒâ€Œع©ط±ط¯ظ† ظپغŒظ„ط¯ظ‡ط§غŒ API
    const rfb = document.getElementById('btnRefreshBal');
    if (rfb) rfb.style.display = '';
    const svk = document.getElementById('btnSaveApi');
    if (svk) svk.style.display = '';
    const dm = document.getElementById('btnDemoMode');
    if (dm) dm.style.display = '';

    // ظ…ط®ظپغŒâ€Œط´ط¯ظ† ظپغŒظ„ط¯ظ‡ط§غŒ API ط¨ط¹ط¯ ط§ط² ط§طھطµط§ظ„ ظ…ظˆظپظ‚
    hideApiFields(true); setApiStatusUi(true, 'API: ظ…طھطµظ„');

    saveKeys();

    // ط±غŒط³طھط§ط±طھ polling ط¨ط§ ط¨ط§ط²ظ‡ Live (ط³ط±غŒط¹)
    try { startTickerPolling(); } catch (e) {}

    toast('âœ… ط§طھطµط§ظ„ Live آ· ظ…ظˆط¬ظˆط¯غŒ ط§ط² Tabdeal ط®ظˆط§ظ†ط¯ظ‡ ط´ط¯');

    renderAll();
    return true;
  } catch (e) {
    TD.connected = false;
    const msg = String(e.message || e);
    let hint = msg;
    if (/Failed to fetch|NetworkError|network/i.test(msg)) {
      hint = 'ط´ط¨ع©ظ‡ ط¨ظ„ط§ع© آ· ظ¾ط±ظˆع©ط³غŒ ظ…ط­ظ„غŒ ط±ظˆط´ظ† ع©ظ†';
    } else if (/Invalid|signature|key/i.test(msg)) {
      hint = 'ع©ظ„غŒط¯ ط§ط´طھط¨ط§ظ‡ غŒط§ ط¨ط¯ظˆظ† ط¯ط³طھط±ط³غŒ Futures';
    }
    if (status) { status.textContent = 'ط®ط·ط§'; status.style.color = 'var(--rd)'; }
    toast('ط§طھطµط§ظ„ API: ' + hint, 'er');
    console.warn('[connectAPI]', e);
    return false;
  } finally {
    if (btn) { btn.disabled = false; btn.textContent = 'ط§طھطµط§ظ„ API'; }
  }
}

/** ظ…ط®ظپغŒ/ظ†ظ…ط§غŒط´ ظپغŒظ„ط¯ظ‡ط§غŒ API Key ظˆ Secret ط¨ط¹ط¯ ط§ط² ط§طھطµط§ظ„ */
function setApiStatusUi(connected, msg) {
  const status = document.getElementById('apiStatus');
  const statusBar = document.getElementById('apiStatusBar');
  const text = msg || (connected ? 'API: ظ…طھطµظ„' : 'API: ظ‚ط·ط¹');
  if (status) {
    status.textContent = text;
    status.className = 'api-status-badge ' + (connected ? 'on' : 'off');
  }
  if (statusBar) {
    statusBar.textContent = connected ? 'API ظ…طھطµظ„' : 'API ظ‚ط·ط¹';
    statusBar.className = 'api-status-badge ' + (connected ? 'on' : 'off');
  }
}

function hideApiFields(connected) {
  const keyEl = document.getElementById('apiKey');
  const secEl = document.getElementById('apiSecret');
  const btn = document.getElementById('apiConnectBtn');
  if (connected) {
    if (keyEl) keyEl.style.display = 'none';
    if (secEl) secEl.style.display = 'none';
    if (btn) {
      btn.textContent = 'ًں”‘ ع©ظ„غŒط¯ظ‡ط§';
      btn.title = 'ظ†ظ…ط§غŒط´/ظˆغŒط±ط§غŒط´ ع©ظ„غŒط¯ظ‡ط§';
      btn.onclick = function () {
        // ط§ط¬ط§ط²ظ‡ ظˆغŒط±ط§غŒط´ ط¯ظˆط¨ط§ط±ظ‡
        if (keyEl) keyEl.style.display = '';
        if (secEl) secEl.style.display = '';
        btn.textContent = 'ًں”Œ ط§طھطµط§ظ„';
        btn.title = 'ط§طھطµط§ظ„ ط¨ظ‡ Tabdeal';
        btn.onclick = function () { connectAPI(); };
      };
    }
  } else {
    if (keyEl) keyEl.style.display = '';
    if (secEl) secEl.style.display = '';
    if (btn) {
      btn.textContent = 'ًں”Œ ط§طھطµط§ظ„';
      btn.title = 'ط§طھطµط§ظ„ ط¨ظ‡ Tabdeal';
      btn.onclick = function () { connectAPI(); };
    }
  }
}

// â”€â”€â”€ ظ‚ط·ط¹ ظˆ ط¨ط§ط²ع¯ط´طھ ط¨ظ‡ ط¯ظ…ظˆ â”€â”€â”€
export function switchToDemo() {
  S.mode = 'demo';
  try { setApiStatusUI(false); } catch (eUi) {}
  TD.connected = false;

  const badge = document.getElementById('modeBadge');
  if (badge) {
    badge.textContent = 'ط¯ظ…ظˆ';
    badge.style.background = 'var(--yl)';
  }

  const status = document.getElementById('apiStatus');
  const statusBar = document.getElementById('apiStatusBar');
  if (status) { status.textContent = 'ظ‚ط·ط¹'; status.style.color = 'var(--tx2)'; }

  const rfb = document.getElementById('btnRefreshBal');
  if (rfb) rfb.style.display = 'none';
  const dm = document.getElementById('btnDemoMode');
  if (dm) dm.style.display = 'none';
  const svk = document.getElementById('btnSaveApi');
  if (svk) svk.style.display = 'none';

  // ظ†ظ…ط§غŒط´ ط¯ظˆط¨ط§ط±ظ‡ ظپغŒظ„ط¯ظ‡ط§غŒ API
  hideApiFields(false); setApiStatusUi(false, 'API: ظ‚ط·ط¹');

  // â­گ ط¨ط§ط²غŒط§ط¨غŒ ع©ط§ظ…ظ„ ط­ط§ظپط¸ظ‡ ط¯ظ…ظˆ (ظ…ظˆط¬ظˆط¯غŒ + ظ¾ظˆط²غŒط´ظ†â€Œظ‡ط§غŒ ط¨ط§ط²)
  loadDemoWallet();
  if (!S.baseBal) S.baseBal = {};
  S.assets = { USDT: { free: S.wallet, spot: S.wallet, futures: S.wallet, total: S.wallet } };

  // ط±غŒط³طھط§ط±طھ polling ط¨ط§ ط¨ط§ط²ظ‡ ط¯ظ…ظˆ
  try { startTickerPolling(); } catch (e) {}

  renderAll();
  toast('ط­ط§ظ„طھ ط¯ظ…ظˆ آ· ظ…ظˆط¬ظˆط¯غŒ ' + Number(S.wallet).toLocaleString('en-US') +
    ((S.positions || []).length ? ' آ· ' + S.positions.length + ' ظ¾ظˆط²غŒط´ظ† ط¨ط§ط²' : ''));
}

// â”€â”€â”€ refresh ظ…ظˆط¬ظˆط¯غŒ â”€â”€â”€
export async function refreshTdBalance() {
  if (!TD.connected) {
    toast('ط§ط¨طھط¯ط§ ط§طھطµط§ظ„ API', 'er');
    return;
  }
  try {
    toast('ط¯ط±غŒط§ظپطھ ظ…ظˆط¬ظˆط¯غŒ...');
    await refreshAccount();
    const u = S.assets.USDT || {};
    const total = Math.max(
      Number(u.walletBalance) || 0,
      Number(u.marginBalance) || 0,
      Number(u.futures) || 0,
      Number(u.free) || 0
    );
    if (total > 0) S.wallet = total;
    renderAll();
    toast('USDT آ· ع©ظ„: ' + total.toFixed(2) +
          ' آ· ط¢ط²ط§ط¯: ' + (Number(u.availableBalance) || Number(u.futures) || 0).toFixed(2) +
          ' آ· ط§ط³ظ¾ط§طھ: ' + (Number(u.spot) || 0).toFixed(2));
  } catch (e) {
    toast('ط®ط·ط§: ' + (e.message || e), 'er');
  }
}

// â”€â”€â”€ ط°ط®غŒط±ظ‡ API â”€â”€â”€
function saveApiKeys_DISABLED_ORIG() {
  const keyEl = document.getElementById('apiKey');
  const secEl = document.getElementById('apiSecret');
  if (!keyEl || !secEl) return;
  setKeys(keyEl.value, secEl.value);
  if (saveKeys()) {
    toast('ع©ظ„غŒط¯ظ‡ط§ ط°ط®غŒط±ظ‡ ط´ط¯');
  } else {
    toast('ط®ط·ط§ ط¯ط± ط°ط®غŒط±ظ‡', 'er');
  }
}

// â”€â”€â”€ load ط¯ط± startup â”€â”€â”€
export function initApiPanel() {
  const keys = loadKeys();
  const keyEl = document.getElementById('apiKey');
  const secEl = document.getElementById('apiSecret');
  if (keyEl && keys.key) keyEl.value = keys.key;
  if (secEl && keys.secret) secEl.value = keys.secret;

  if (keys.key && keys.secret) {
    const status = document.getElementById('apiStatus');
    const statusBar = document.getElementById('apiStatusBar');
    if (status) status.textContent = 'ط°ط®غŒط±ظ‡â€Œط´ط¯ظ‡';
  }
}


// â”€â”€â”€ ظ¾ط§غŒط´ ط§طھطµط§ظ„ â”€â”€â”€
let _apiHealthTimer = null;
export function startApiHealthWatch() {
  if (_apiHealthTimer) return;
  _apiHealthTimer = setInterval(async () => {
    if (!TD.connected) {
      setApiStatusUI(false);
      return;
    }
    try {
      const p = await tdPing();
      if (!p.ok) {
        TD.connected = false;
        setApiStatusUI(false);
      } else {
        setApiStatusUI(true);
      }
    } catch (e) {
      setApiStatusUI(false);
    }
  }, 30000);
}

/** ظ¾ظ†ظ„ ط§ط®طھطµط§طµغŒ ط§طھطµط§ظ„ API */
function openApiConnectPanel_DISABLED_ORIG() {
  const m = document.getElementById('apiConnectModal');
  if (!m) {
    console.warn('[API] apiConnectModal missing');
    return;
  }
  try {
    const k = document.getElementById('apiKey');
    const s = document.getElementById('apiSecret');
    const km = document.getElementById('apiKeyModal');
    const sm = document.getElementById('apiSecretModal');
    if (km && k && k.value) km.value = k.value;
    if (sm && s && s.value) sm.value = s.value;
    try {
      const saved = JSON.parse(localStorage.getItem('tabdeal_api_keys_v1') || localStorage.getItem('td_api_keys') || '{}');
      const key = saved.key || saved.apiKey || '';
      const secret = saved.secret || saved.apiSecret || '';
      if (km && key && !km.value) km.value = key;
      if (sm && secret && !sm.value) sm.value = secret;
    } catch (e) {}
  } catch (e) {}
  m.style.display = 'flex';
  const hint = document.getElementById('apiModalHint');
  if (hint) hint.textContent = '';
}

export function closeApiConnectPanel() {
  try {
    const m = document.getElementById('apiConnectModal');
    if (m) { m.style.display = 'none'; m.style.visibility = 'hidden'; }
  } catch (e) {}
}

function syncModalKeysToHidden() {
  const km = document.getElementById('apiKeyModal');
  const sm = document.getElementById('apiSecretModal');
  const k = document.getElementById('apiKey');
  const s = document.getElementById('apiSecret');
  if (km && k) k.value = (km.value || '').trim();
  if (sm && s) s.value = (sm.value || '').trim();
}

function saveApiKeysFromModal_DISABLED_ORIG() {
  syncModalKeysToHidden();
  try { saveApiKeys(); } catch (e) {}
  const hint = document.getElementById('apiModalHint');
  if (hint) hint.textContent = 'âœ… ع©ظ„غŒط¯ ط°ط®غŒط±ظ‡ ط´ط¯';
  try { toast('API ط°ط®غŒط±ظ‡ ط´ط¯', 'ok'); } catch (e) {}
}

async function connectAPIFromModal_DISABLED_ORIG() {
  syncModalKeysToHidden();
  const hint = document.getElementById('apiModalHint');
  if (hint) hint.textContent = 'ط¯ط± ط­ط§ظ„ ط§طھطµط§ظ„â€¦';
  try {
    await connectAPI();
    const live = (typeof S !== 'undefined' && S.mode === 'live') || (TD && TD.connected);
    if (live) {
      setApiStatusUI(true);
      closeApiConnectPanel();
      try { toast('API ظ…طھطµظ„ ط´ط¯', 'ok'); } catch (e) {}
    } else {
      if (hint) hint.textContent = 'ط§طھطµط§ظ„ ع©ط§ظ…ظ„ ظ†ط´ط¯ â€” ظ¾ط±ظˆع©ط³غŒ :8787 ظˆ ع©ظ„غŒط¯ ط±ط§ ع†ع© ع©ظ†';
    }
  } catch (e) {
    if (hint) hint.textContent = 'ط®ط·ط§: ' + (e.message || e);
  }
}

export function setApiStatusUI(connected) {
  const els = [
    document.getElementById('apiStatus'),
    document.getElementById('apiStatusBar')
  ];
  els.forEach(function (el) {
    if (!el) return;
    if (connected) {
      el.classList.add('on');
      el.classList.remove('off');
      el.textContent = 'API ظˆطµظ„';
      el.title = 'API طھط¨â€Œط¯غŒظ„ ظ…طھطµظ„';
    } else {
      el.classList.remove('on');
      el.classList.add('off');
      el.textContent = 'API ظ‚ط·ط¹';
      el.title = 'API ظ‚ط·ط¹';
    }
  });
  const demoBtn = document.getElementById('btnDemoMode');
  if (demoBtn) demoBtn.style.display = connected ? '' : 'none';
  const mode = document.getElementById('modeBadge');
  if (mode) {
    if (connected) {
      mode.textContent = 'ظ„ط§غŒظˆ';
      mode.classList.remove('mode-demo');
      mode.classList.add('mode-live');
      mode.style.background = '#0d5c2e';
      mode.style.color = '#7dffa6';
    } else {
      mode.textContent = 'ط¯ظ…ظˆ';
      mode.classList.remove('mode-live');
      mode.classList.add('mode-demo');
      mode.style.background = '#5c4a1a';
      mode.style.color = '#ffd666';
    }
  }
}

// exports ط¨ط¹ط¯ ط§ط² طھط¹ط±غŒظپ ظ‡ظ…ظ‡ طھظˆط§ط¨ط¹
Object.assign(window, {
  connectAPI,
  openApiConnectPanel,
  closeApiConnectPanel,
  saveApiKeysFromModal,
  connectAPIFromModal,
  setApiStatusUI,
  switchToDemo,
  refreshTdBalance,
  saveApiKeys,
  initApiPanel,
  startApiHealthWatch
});

try { startApiHealthWatch(); } catch (e) {}

export function openApiConnectPanel() { return _apiDisabledMsg(); }
export function connectAPIFromModal() { return _apiDisabledMsg(); }
export async function connectAPI() { return _apiDisabledMsg(); }
export function saveApiKeysFromModal() { return _apiDisabledMsg(); }
export function saveApiKeys() { return _apiDisabledMsg(); }

========== kronos_bridge.py ==========
# kronos_bridge.py
import json
import sys
import pandas as pd
from kronos_finance import load_kronos

def main():
    try:
        # 1. ط®ظˆط§ظ†ط¯ظ† ط¯ط§ط¯ظ‡ ط§ط² ظˆط±ظˆط¯غŒ (JSON)
        input_data = json.loads(sys.stdin.read())
        candles = input_data.get('candles', [])
        
        if len(candles) < 50:
            print(json.dumps({"error": "Not enough candles"}))
            return

        # 2. طھط¨ط¯غŒظ„ ط¨ظ‡ DataFrame
        df = pd.DataFrame(candles)
        # ط§ط·ظ…غŒظ†ط§ظ† ط§ط² ظˆط¬ظˆط¯ ط³طھظˆظ†â€Œظ‡ط§غŒ ظ„ط§ط²ظ…
        df['timestamps'] = pd.to_datetime(df['time'], unit='s')
        
        # 3. ظ„ظˆط¯ ظ…ط¯ظ„ (Kronos-small ط¨ط±ط§غŒ طھط¹ط§ط¯ظ„ ط³ط±ط¹طھ ظˆ ط¯ظ‚طھ)
        # طھظˆط¬ظ‡: ط§ظˆظ„غŒظ† ط¨ط§ط± ط¯ط§ظ†ظ„ظˆط¯ ظ…غŒâ€Œط´ظ‡طŒ ظ…ظ…ع©ظ†ظ‡ ع†ظ†ط¯ ط¯ظ‚غŒظ‚ظ‡ ط·ظˆظ„ ط¨ع©ط´ظ‡
        wrapper = load_kronos(model_id="small")
        
        # 4. ظ¾غŒط´â€Œط¨غŒظ†غŒ 8 ع©ظ†ط¯ظ„ ط¢غŒظ†ط¯ظ‡
        pred_len = 8
        # ط²ظ…ط§ظ†â€Œظ‡ط§غŒ ط¢غŒظ†ط¯ظ‡ (طھظ‚ط±غŒط¨غŒ)
        last_time = df['timestamps'].iloc[-1]
        y_timestamps = pd.date_range(start=last_time, periods=pred_len+1, freq='15min')[1:]
        
        # ط§ط¬ط±ط§غŒ ظ¾غŒط´â€Œط¨غŒظ†غŒ
        pred_df = wrapper.predict(
            df=df[['open', 'high', 'low', 'close', 'volume']].tail(400), # ط­ط¯ط§ع©ط«ط± 400 ع©ظ†ط¯ظ„ ط§ط®غŒط±
            x_timestamp=df['timestamps'].tail(400),
            y_timestamp=y_timestamps,
            pred_len=pred_len,
        )
        
        # 5. ط®ط±ظˆط¬غŒ ط¨ظ‡ طµظˆط±طھ JSON
        result = {
            "forecast": pred_df[['open', 'high', 'low', 'close']].to_dict(orient='records'),
            "timestamps": [int(ts.timestamp()) for ts in pred_df.index]
        }
        print(json.dumps(result))

    except Exception as e:
        print(json.dumps({"error": str(e)}))

if __name__ == "__main__":
    main()

========== Kronos-master\examples\prediction_akshare_2024-2025.py ==========
import pandas as pd
import matplotlib.pyplot as plt
import numpy as np
import sys
import os
from datetime import datetime, timedelta
import warnings

warnings.filterwarnings('ignore')

# و·»هٹ é،¹ç›®è·¯ه¾„ن»¥ن¾؟ه¯¼ه…¥è‡ھه®ڑن¹‰و¨،ه‌—
sys.path.append("../")
from model import Kronos, KronosTokenizer, KronosPredictor

# è®¾ç½®ن¸­و–‡ه­—ن½“
plt.rcParams['font.sans-serif'] = ['SimHei']  # ç”¨و‌¥و­£ه¸¸وک¾ç¤؛ن¸­و–‡و ‡ç­¾
plt.rcParams['axes.unicode_minus'] = False  # ç”¨و‌¥و­£ه¸¸وک¾ç¤؛è´ںهڈ·


def ensure_output_directory(output_dir):
    """ç،®ن؟‌è¾“ه‡؛ç›®ه½•ه­کهœ¨ï¼Œه¦‚و‍œن¸چه­کهœ¨هˆ™هˆ›ه»؛"""
    if not os.path.exists(output_dir):
        os.makedirs(output_dir)
        print(f"âœ… هˆ›ه»؛è¾“ه‡؛ç›®ه½•: {output_dir}")
    return output_dir


def prepare_stock_data(csv_file_path, stock_code):
    """
    ه‡†ه¤‡è‚،ç¥¨و•°وچ®ï¼Œè½¬وچ¢ن¸؛Kronosو¨،ه‍‹éœ€è¦پçڑ„و ¼ه¼ڈ

    هڈ‚و•°:
    csv_file_path: CSVو–‡ن»¶è·¯ه¾„
    stock_code: è‚،ç¥¨ن»£ç پï¼Œç”¨ن؛ژوک¾ç¤؛ن؟،وپ¯

    è؟”ه›‍:
    df: ه¤„çگ†هگژçڑ„DataFrame
    """
    print(f"و­£هœ¨هٹ è½½ه’Œé¢„ه¤„çگ†è‚،ç¥¨ {stock_code} و•°وچ®...")

    # è¯»هڈ–CSVو–‡ن»¶
    df = pd.read_csv(csv_file_path, encoding='utf-8-sig')

    # و£€وں¥و•°وچ®هˆ—هگچه¹¶é‡چه‘½هگچن¸؛و ‡ه‡†و ¼ه¼ڈ
    column_mapping = {
        'و—¥وœں': 'timestamps',
        'ه¼€ç›کن»·': 'open',
        'وœ€é«کن»·': 'high',
        'وœ€ن½ژن»·': 'low',
        'و”¶ç›کن»·': 'close',
        'وˆگن؛¤é‡ڈ': 'volume',
        'وˆگن؛¤é¢‌': 'amount'
    }

    # هڈھé‡چه‘½هگچه­کهœ¨çڑ„هˆ—
    actual_mapping = {k: v for k, v in column_mapping.items() if k in df.columns}
    df = df.rename(columns=actual_mapping)

    # ç،®ن؟‌و—¶é—´وˆ³هˆ—ه­کهœ¨ه¹¶è½¬وچ¢ن¸؛datetimeو ¼ه¼ڈ
    if 'timestamps' not in df.columns:
        # ه¦‚و‍œو•°وچ®وœ‰و—¥وœںç´¢ه¼•ï¼Œé‡چç½®ç´¢ه¼•
        if df.index.name == 'و—¥وœں':
            df = df.reset_index()
            df = df.rename(columns={'و—¥وœں': 'timestamps'})

    df['timestamps'] = pd.to_datetime(df['timestamps'])

    # وŒ‰و—¶é—´وژ’ه؛ڈ
    df = df.sort_values('timestamps').reset_index(drop=True)

    print(f"âœ… و•°وچ®هٹ è½½ه®Œوˆگï¼Œه…± {len(df)} و‌،è®°ه½•")
    print(f"و—¶é—´èŒƒه›´: {df['timestamps'].min()} هˆ° {df['timestamps'].max()}")
    print(f"و•°وچ®هˆ—: {df.columns.tolist()}")

    return df


def calculate_prediction_parameters(df, target_days=100):
    """
    و ¹وچ®ç›®و ‡é¢„وµ‹ه¤©و•°è®،ç®—هگˆé€‚çڑ„هڈ‚و•°

    هڈ‚و•°:
    df: è‚،ç¥¨و•°وچ®DataFrame
    target_days: ç›®و ‡é¢„وµ‹ه¤©و•°ï¼ˆè‡ھç„¶و—¥ï¼‰

    è؟”ه›‍:
    lookback: ه›‍çœ‹وœںو•°
    pred_len: é¢„وµ‹وœںو•°
    """
    # è®،ç®—ه¹³ه‌‡ن؛¤وک“و—¥و•°é‡ڈï¼ˆè€ƒè™‘èٹ‚هپ‡و—¥ï¼‰
    total_days = (df['timestamps'].max() - df['timestamps'].min()).days
    trading_days = len(df)
    trading_ratio = trading_days / total_days if total_days > 0 else 0.7  # ن؛¤وک“و—¥و¯”ن¾‹

    # è®،ç®—ç›®و ‡é¢„وµ‹çڑ„ن؛¤وک“و—¥و•°é‡ڈ
    pred_trading_days = int(target_days * trading_ratio)

    # è®¾ç½®ه›‍çœ‹وœںو•°ن¸؛é¢„وµ‹وœںو•°çڑ„2-3ه€چï¼Œن½†ن¸چè¶…è؟‡و•°وچ®و€»é‡ڈçڑ„70%
    max_lookback = int(len(df) * 0.7)
    lookback = min(pred_trading_days * 2, max_lookback, len(df) - pred_trading_days)
    pred_len = min(pred_trading_days, len(df) - lookback)

    print(f"ًں“ٹ هڈ‚و•°è®،ç®—:")
    print(f"  ç›®و ‡é¢„وµ‹ه¤©و•°: {target_days} ه¤©ï¼ˆè‡ھç„¶و—¥ï¼‰")
    print(f"  é¢„è®،ن؛¤وک“و—¥و•°é‡ڈ: {pred_trading_days} ه¤©")
    print(f"  ه›‍çœ‹وœںو•° (lookback): {lookback}")
    print(f"  é¢„وµ‹وœںو•° (pred_len): {pred_len}")

    return lookback, pred_len


def generate_future_dates_with_holidays(last_date, pred_len):
    """
    ç”ںوˆگوœھو‌¥çڑ„ن؛¤وک“و—¥و—¥وœںï¼Œè€ƒè™‘ن¸­ه›½èٹ‚هپ‡و—¥

    هڈ‚و•°:
    last_date: وœ€هگژن¸€ن¸ھهژ†هڈ²و•°وچ®çڑ„و—¥وœں
    pred_len: é¢„وµ‹وœںو•°

    è؟”ه›‍:
    future_dates: وœھو‌¥çڑ„ن؛¤وک“و—¥و—¥وœںهˆ—è،¨
    """
    # ن¸­ه›½ن¸»è¦پèٹ‚هپ‡و—¥ï¼ˆéœ€è¦پو ¹وچ®ه®‍é™…وƒ…ه†µè°ƒو•´ï¼‰
    holidays_2025 = [
        # 2025ه¹´ه›½ه؛†èٹ‚هپ‡وœںï¼ˆé€ڑه¸¸ن¸؛10وœˆ1و—¥-10وœˆ8و—¥ï¼‰
        datetime(2025, 10, 1), datetime(2025, 10, 2), datetime(2025, 10, 3),
        datetime(2025, 10, 4), datetime(2025, 10, 5), datetime(2025, 10, 6),
        datetime(2025, 10, 7), datetime(2025, 10, 8),  # و·»هٹ 10وœˆ8و—¥
        # ه‘¨وœ«è°ƒن¼‘ç­‰هڈ¯ن»¥و ¹وچ®éœ€è¦پو·»هٹ 
    ]

    future_dates = []
    current_date = last_date + timedelta(days=1)

    while len(future_dates) < pred_len:
        # ه¦‚و‍œوک¯ه·¥ن½œو—¥ï¼ˆه‘¨ن¸€هˆ°ه‘¨ن؛”ï¼‰ن¸”ن¸چوک¯èٹ‚هپ‡و—¥
        if current_date.weekday() < 5 and current_date not in holidays_2025:
            future_dates.append(current_date)
        current_date += timedelta(days=1)

    print(f"ًں“… ç”ںوˆگçڑ„وœھو‌¥ن؛¤وک“و—¥: ه…± {len(future_dates)} ه¤©")
    print(f"   èµ·ه§‹و—¥وœں: {future_dates[0].strftime('%Y-%m-%d')}")
    print(f"   ç»“و‌ںو—¥وœں: {future_dates[-1].strftime('%Y-%m-%d')}")

    # وک¾ç¤؛èٹ‚هپ‡و—¥ن؟،وپ¯
    holiday_count = sum(1 for date in holidays_2025 if date > last_date)
    print(f"   هŒ…هگ«èٹ‚هپ‡و—¥: {holiday_count} ه¤©")

    return future_dates[:pred_len]


def plot_prediction_with_details(kline_df, pred_df, future_dates, stock_code="002354", stock_name="è‚،ç¥¨", pred_len=100,
                                 output_dir="."):
    """
    ç»کهˆ¶è¯¦ç»†çڑ„é¢„وµ‹ç»“و‍œه›¾è،¨ - ن¼کهŒ–ç‰ˆï¼Œه›¾è،¨و›´ه¤§و›´و¸…و™°

    هڈ‚و•°:
    kline_df: هژ†هڈ²Kç؛؟و•°وچ®
    pred_df: é¢„وµ‹و•°وچ®
    future_dates: وœھو‌¥و—¥وœںهˆ—è،¨
    stock_code: è‚،ç¥¨ن»£ç پ
    stock_name: è‚،ç¥¨هگچç§°
    pred_len: é¢„وµ‹وœںو•°
    output_dir: è¾“ه‡؛ç›®ه½•
    """
    # ç،®ن؟‌è¾“ه‡؛ç›®ه½•ه­کهœ¨
    ensure_output_directory(output_dir)

    # ç،®ن؟‌و•°وچ®é•؟ه؛¦ن¸€è‡´
    min_len = min(len(pred_df), len(future_dates))
    pred_df = pred_df.iloc[:min_len]
    future_dates = future_dates[:min_len]

    # è®¾ç½®é¢„وµ‹و•°وچ®çڑ„ç´¢ه¼•ن¸؛وœھو‌¥و—¥وœں
    pred_df.index = future_dates

    # ه‡†ه¤‡ن»·و ¼و•°وچ®
    sr_close = kline_df.set_index('timestamps')['close']
    sr_pred_close = pred_df['close']
    sr_close.name = 'هژ†هڈ²و•°وچ®'
    sr_pred_close.name = "é¢„وµ‹و•°وچ®"

    # ه‡†ه¤‡وˆگن؛¤é‡ڈو•°وچ®
    sr_volume = kline_df.set_index('timestamps')['volume']
    sr_pred_volume = pred_df['volume']
    sr_volume.name = 'هژ†هڈ²و•°وچ®'
    sr_pred_volume.name = "é¢„وµ‹و•°وچ®"

    # هگˆه¹¶و•°وچ®
    close_df = pd.concat([sr_close, sr_pred_close], axis=1)
    volume_df = pd.concat([sr_volume, sr_pred_volume], axis=1)

    # هˆ›ه»؛و›´ه¤§çڑ„ه›¾è،¨
    fig = plt.figure(figsize=(18, 14))

    # ن½؟ç”¨GridSpecهˆ›ه»؛و›´çپµو´»çڑ„ه¸ƒه±€
    gs = plt.GridSpec(3, 1, figure=fig, height_ratios=[3, 1, 1])

    ax1 = fig.add_subplot(gs[0])  # ن»·و ¼ه›¾è،¨
    ax2 = fig.add_subplot(gs[1])  # وˆگن؛¤é‡ڈه›¾è،¨
    ax3 = fig.add_subplot(gs[2])  # ن»·و ¼هڈکهٹ¨ه›¾è،¨

    # 1. ن»·و ¼ه›¾è،¨ - و›´ه¤§و›´و¸…و™°
    # هڈھوک¾ç¤؛وœ€è؟‘200ن¸ھن؛¤وک“و—¥çڑ„هژ†هڈ²و•°وچ®ï¼Œéپ؟ه…چه›¾è،¨è؟‡ن؛ژو‹¥وŒ¤
    recent_history = close_df['هژ†هڈ²و•°وچ®'].iloc[-min(200, len(close_df['هژ†هڈ²و•°وچ®'])):]
    ax1.plot(recent_history.index, recent_history.values, label='هژ†هڈ²ن»·و ¼', color='#1f77b4', linewidth=2.5, alpha=0.9)
    ax1.plot(close_df['é¢„وµ‹و•°وچ®'].index, close_df['é¢„وµ‹و•°وچ®'].values, label='é¢„وµ‹ن»·و ¼',
             color='#ff7f0e', linewidth=2.5, linestyle='-', marker='o', markersize=3)

    # و·»هٹ é¢„وµ‹èµ·ه§‹ç‚¹çڑ„و ‡è®°
    prediction_start_date = close_df['é¢„وµ‹و•°وچ®'].index[0] if len(close_df['é¢„وµ‹و•°وچ®']) > 0 else close_df.index[-1]
    prediction_start_price = close_df['هژ†هڈ²و•°وچ®'].iloc[-1]
    ax1.axvline(x=prediction_start_date, color='red', linestyle='--', alpha=0.7, linewidth=1.5)
    ax1.annotate('é¢„وµ‹èµ·ç‚¹', xy=(prediction_start_date, prediction_start_price),
                 xytext=(10, 10), textcoords='offset points',
                 bbox=dict(boxstyle='round,pad=0.3', facecolor='yellow', alpha=0.7),
                 arrowprops=dict(arrowstyle='->', connectionstyle='arc3,rad=0'))

    ax1.set_ylabel('و”¶ç›کن»· (ه…ƒ)', fontsize=14, fontweight='bold')
    ax1.legend(loc='upper left', fontsize=12)
    ax1.grid(True, alpha=0.3)
    ax1.set_title(f'{stock_name}({stock_code}) è‚،ç¥¨ن»·و ¼é¢„وµ‹ - وœھو‌¥{pred_len}ن¸ھن؛¤وک“و—¥',
                  fontsize=16, fontweight='bold', pad=20)

    # è®¾ç½®xè½´و—¥وœںو ¼ه¼ڈ
    ax1.xaxis.set_major_formatter(plt.matplotlib.dates.DateFormatter('%Y-%m-%d'))
    plt.setp(ax1.xaxis.get_majorticklabels(), rotation=45)

    # è®¾ç½®yè½´و ¼ه¼ڈ
    ax1.yaxis.set_major_formatter(plt.FuncFormatter(lambda x, p: f'{x:.2f}'))

    # 2. وˆگن؛¤é‡ڈه›¾è،¨ - ن¼کهŒ–وک¾ç¤؛
    # هڈھوک¾ç¤؛é¢„وµ‹وœںçڑ„وˆگن؛¤é‡ڈ
    pred_volumes = volume_df['é¢„وµ‹و•°وچ®'].dropna()
    if len(pred_volumes) > 0:
        ax2.bar(pred_volumes.index, pred_volumes.values,
                alpha=0.7, color='#ff7f0e', label='é¢„وµ‹وˆگن؛¤é‡ڈ', width=0.8)

    ax2.set_ylabel('وˆگن؛¤é‡ڈ (و‰‹)', fontsize=14, fontweight='bold')
    ax2.legend(loc='upper left', fontsize=12)
    ax2.grid(True, alpha=0.3)

    # è®¾ç½®xè½´و ‡ç­¾
    if len(pred_volumes) > 0:
        ax2.xaxis.set_major_formatter(plt.matplotlib.dates.DateFormatter('%m-%d'))
        plt.setp(ax2.xaxis.get_majorticklabels(), rotation=45)

    # 3. ن»·و ¼هڈکهٹ¨ه›¾è،¨ - ن¼کهŒ–وک¾ç¤؛
    if len(close_df['é¢„وµ‹و•°وچ®']) > 0:
        price_change = close_df['é¢„وµ‹و•°وچ®'] - close_df['هژ†هڈ²و•°وچ®'].iloc[-1]
        colors = ['green' if x >= 0 else 'red' for x in price_change]

        # و¯ڈ5ن¸ھن؛¤وک“و—¥وک¾ç¤؛ن¸€ن¸ھو ‡ç­¾ï¼Œéپ؟ه…چè؟‡ن؛ژو‹¥وŒ¤
        bars = ax3.bar(range(len(price_change)), price_change, alpha=0.8, color=colors)

        # هœ¨ه…³é”®ç‚¹و·»هٹ و•°ه€¼و ‡ç­¾
        for i, bar in enumerate(bars):
            height = bar.get_height()
            if i % 10 == 0 or i == len(bars) - 1 or abs(height) > price_change.std():  # و¯ڈ10ه¤©وˆ–وœ€هگژن¸€ه¤©وˆ–وک¾è‘—و³¢هٹ¨
                ax3.text(bar.get_x() + bar.get_width() / 2., height,
                         f'{height:+.2f}', ha='center', va='bottom' if height >= 0 else 'top',
                         fontsize=8, fontweight='bold')

        ax3.axhline(y=0, color='black', linestyle='-', alpha=0.5, linewidth=1)

    ax3.set_ylabel('ن»·و ¼هڈکهٹ¨ (ه…ƒ)', fontsize=14, fontweight='bold')
    ax3.set_xlabel('ن؛¤وک“و—¥', fontsize=14, fontweight='bold')
    ax3.grid(True, alpha=0.3)

    # è®¾ç½®xè½´و ‡ç­¾
    if len(price_change) > 0:
        # و¯ڈ10ن¸ھن؛¤وک“و—¥وک¾ç¤؛ن¸€ن¸ھو ‡ç­¾
        xticks_positions = list(range(0, len(price_change), max(1, len(price_change) // 10)))
        if len(price_change) - 1 not in xticks_positions:
            xticks_positions.append(len(price_change) - 1)
        ax3.set_xticks(xticks_positions)
        ax3.set_xticklabels([f'D{i + 1}' for i in xticks_positions])

    # و·»هٹ è¯¦ç»†çڑ„ç»ںè®،ن؟،وپ¯و،†
    if len(close_df['é¢„وµ‹و•°وچ®']) > 0 and not np.isnan(close_df['هژ†هڈ²و•°وچ®'].iloc[-1]):
        pred_stats = {
            'è‚،ç¥¨ن»£ç پ': stock_code,
            'è‚،ç¥¨هگچç§°': stock_name,
            'ه½“ه‰چن»·و ¼': f"{close_df['هژ†هڈ²و•°وچ®'].iloc[-1]:.2f} ه…ƒ",
            'é¢„وµ‹ç»“و‌ںن»·و ¼': f"{close_df['é¢„وµ‹و•°وچ®'].iloc[-1]:.2f} ه…ƒ",
            'é¢„وµ‹و¶¨è·Œه¹…': f"{(close_df['é¢„وµ‹و•°وچ®'].iloc[-1] / close_df['هژ†هڈ²و•°وچ®'].iloc[-1] - 1) * 100:+.2f}%",
            'é¢„وµ‹وœںé—´وœ€é«کن»·': f"{close_df['é¢„وµ‹و•°وچ®'].max():.2f} ه…ƒ",
            'é¢„وµ‹وœںé—´وœ€ن½ژن»·': f"{close_df['é¢„وµ‹و•°وچ®'].min():.2f} ه…ƒ",
            'é¢„وµ‹و³¢هٹ¨çژ‡': f"{close_df['é¢„وµ‹و•°وچ®'].std():.2f} ه…ƒ",
            'é¢„وµ‹èµ·ه§‹و—¥وœں': f"{close_df['é¢„وµ‹و•°وچ®'].index[0].strftime('%Y-%m-%d')}",
            'é¢„وµ‹ç»“و‌ںو—¥وœں': f"{close_df['é¢„وµ‹و•°وچ®'].index[-1].strftime('%Y-%m-%d')}",
            'é¢„وµ‹ن؛¤وک“و—¥و•°': f"{len(close_df['é¢„وµ‹و•°وچ®'])} ه¤©"
        }

        stats_text = "\n".join([f"{k}: {v}" for k, v in pred_stats.items()])
        fig.text(0.02, 0.02, stats_text, fontsize=10,
                 bbox=dict(boxstyle="round,pad=0.5", facecolor="lightblue", alpha=0.8),
                 verticalalignment='bottom')

    plt.tight_layout()

    # ن؟‌ه­کé«کهˆ†è¾¨çژ‡ه›¾ç‰‡هˆ°وŒ‡ه®ڑç›®ه½•
    chart_filename = os.path.join(output_dir, f'{stock_code}_prediction_chart.png')
    plt.savefig(chart_filename, dpi=300, bbox_inches='tight', facecolor='white')
    print(f"ًں“ٹ é¢„وµ‹ه›¾è،¨ه·²ن؟‌ه­ک: {chart_filename}")

    plt.show()

    return close_df, volume_df


def generate_prediction_report(close_df, volume_df, pred_df, future_dates, stock_code="002354", stock_name="è‚،ç¥¨",
                               output_dir="."):
    """
    ç”ںوˆگé¢„وµ‹وٹ¥ه‘ٹ
    """
    # ç،®ن؟‌è¾“ه‡؛ç›®ه½•ه­کهœ¨
    ensure_output_directory(output_dir)

    print(f"\n{'=' * 70}")
    print(f"ًں“ٹ {stock_name}({stock_code}) è‚،ç¥¨é¢„وµ‹وٹ¥ه‘ٹ")
    print(f"{'=' * 70}")

    if len(close_df['é¢„وµ‹و•°وچ®']) == 0 or np.isnan(close_df['هژ†هڈ²و•°وچ®'].iloc[-1]):
        print("â‌Œ و²،وœ‰وœ‰و•ˆçڑ„é¢„وµ‹و•°وچ®هڈ¯ç”ںوˆگوٹ¥ه‘ٹ")
        return

    # ç،®ن؟‌و‰€وœ‰و•°ç»„é•؟ه؛¦ن¸€è‡´
    min_len = min(len(close_df['é¢„وµ‹و•°وچ®']), len(volume_df['é¢„وµ‹و•°وچ®']), len(future_dates))

    # هں؛وœ¬ç»ںè®،
    historical_close = close_df['هژ†هڈ²و•°وچ®'].iloc[-1]
    predicted_close = close_df['é¢„وµ‹و•°وچ®'].iloc[-1]
    price_change_pct = (predicted_close / historical_close - 1) * 100

    print(f"ًں”® é¢„وµ‹و¦‚è§ˆ:")
    print(f"   ه½“ه‰چن»·و ¼: {historical_close:.2f} ه…ƒ")
    print(f"   é¢„وµ‹ç»“و‌ںن»·و ¼: {predicted_close:.2f} ه…ƒ")
    print(f"   é¢„وµ‹و¶¨è·Œه¹…: {price_change_pct:+.2f}%")
    print(f"   é¢„وµ‹وœںé—´: {min_len} ن¸ھن؛¤وک“و—¥")
    print(
        f"   é¢„وµ‹و—¶é—´èŒƒه›´: {future_dates[0].strftime('%Y-%m-%d')} هˆ° {future_dates[min_len - 1].strftime('%Y-%m-%d')}")

    print(f"\nًں“ˆ ن»·و ¼é¢„وµ‹ç»ںè®،:")
    print(f"   é¢„وµ‹وœ€é«کن»·: {close_df['é¢„وµ‹و•°وچ®'].max():.2f} ه…ƒ")
    print(f"   é¢„وµ‹وœ€ن½ژن»·: {close_df['é¢„وµ‹و•°وچ®'].min():.2f} ه…ƒ")
    print(f"   é¢„وµ‹ه¹³ه‌‡ن»·: {close_df['é¢„وµ‹و•°وچ®'].mean():.2f} ه…ƒ")
    print(f"   ن»·و ¼و³¢هٹ¨çژ‡: {close_df['é¢„وµ‹و•°وچ®'].std():.2f} ه…ƒ")

    print(f"\nًں“ٹ وˆگن؛¤é‡ڈé¢„وµ‹ç»ںè®،:")
    print(f"   é¢„وµ‹ه¹³ه‌‡وˆگن؛¤é‡ڈ: {volume_df['é¢„وµ‹و•°وچ®'].mean():,.0f} و‰‹")
    print(f"   é¢„وµ‹وœ€ه¤§وˆگن؛¤é‡ڈ: {volume_df['é¢„وµ‹و•°وچ®'].max():,.0f} و‰‹")
    print(f"   é¢„وµ‹وœ€ه°ڈوˆگن؛¤é‡ڈ: {volume_df['é¢„وµ‹و•°وچ®'].min():,.0f} و‰‹")

    # ن؟‌ه­کè¯¦ç»†é¢„وµ‹و•°وچ®هˆ°وŒ‡ه®ڑç›®ه½• - ç،®ن؟‌و‰€وœ‰و•°ç»„é•؟ه؛¦ن¸€è‡´
    prediction_details = pd.DataFrame({
        'و—¥وœں': future_dates[:min_len],
        'é¢„وµ‹و”¶ç›کن»·': close_df['é¢„وµ‹و•°وچ®'].values[:min_len],
        'é¢„وµ‹وˆگن؛¤é‡ڈ': volume_df['é¢„وµ‹و•°وچ®'].values[:min_len],
        'ن»·و ¼هڈکهٹ¨(ه…ƒ)': (close_df['é¢„وµ‹و•°وچ®'].values[:min_len] - historical_close),
        'ن»·و ¼هڈکهٹ¨(%)': ((close_df['é¢„وµ‹و•°وچ®'].values[:min_len] / historical_close - 1) * 100)
    })

    prediction_file = os.path.join(output_dir, f'{stock_code}_detailed_predictions.csv')
    prediction_details.to_csv(prediction_file, index=False, encoding='utf-8-sig')
    print(f"\nًں’¾ è¯¦ç»†é¢„وµ‹و•°وچ®ه·²ن؟‌ه­ک: {prediction_file}")


def main(stock_code="002354", stock_name="ه¤©ه¨±و•°ç§‘", data_dir="./data", pred_days=100, output_dir="./output"):
    """
    ن¸»ه‡½و•°ï¼ڑو‰§è،Œè‚،ç¥¨ن»·و ¼é¢„وµ‹

    هڈ‚و•°:
    stock_code: è‚،ç¥¨ن»£ç پ
    stock_name: è‚،ç¥¨هگچç§°
    data_dir: و•°وچ®و–‡ن»¶ç›®ه½•
    pred_days: é¢„وµ‹ه¤©و•°ï¼ˆè‡ھç„¶و—¥ï¼‰
    output_dir: è¾“ه‡؛و–‡ن»¶ç›®ه½•
    """
    # و‍„ه»؛و•°وچ®و–‡ن»¶è·¯ه¾„
    csv_file_path = os.path.join(data_dir, f"{stock_code}_stock_data.csv")

    print(f"ًںژ¯ ه¼€ه§‹ {stock_name}({stock_code}) è‚،ç¥¨ن»·و ¼é¢„وµ‹")
    print("=" * 70)
    print(f"و•°وچ®و–‡ن»¶: {csv_file_path}")
    print(f"é¢„وµ‹ه¤©و•°: {pred_days} ه¤©ï¼ˆè‡ھç„¶و—¥ï¼‰")
    print(f"è¾“ه‡؛ç›®ه½•: {output_dir}")

    # و£€وں¥و•°وچ®و–‡ن»¶وک¯هگ¦ه­کهœ¨
    if not os.path.exists(csv_file_path):
        print(f"â‌Œ و•°وچ®و–‡ن»¶ن¸چه­کهœ¨: {csv_file_path}")
        print("è¯·ه…ˆè؟گè،Œو•°وچ®èژ·هڈ–è„ڑوœ¬ç”ںوˆگè‚،ç¥¨و•°وچ®و–‡ن»¶")
        return

    # ç،®ن؟‌è¾“ه‡؛ç›®ه½•ه­کهœ¨
    ensure_output_directory(output_dir)

    try:
        # 1. هٹ è½½و¨،ه‍‹ه’Œهˆ†è¯چه™¨
        print("\nو­¥éھ¤1: هٹ è½½Kronosو¨،ه‍‹ه’Œهˆ†è¯چه™¨...")
        tokenizer = KronosTokenizer.from_pretrained("NeoQuasar/Kronos-Tokenizer-base")
        model = Kronos.from_pretrained("NeoQuasar/Kronos-base")
        print("âœ… و¨،ه‍‹هٹ è½½ه®Œوˆگ")

        # 2. ه®‍ن¾‹هŒ–é¢„وµ‹ه™¨
        print("و­¥éھ¤2: هˆ‌ه§‹هŒ–é¢„وµ‹ه™¨...")
        predictor = KronosPredictor(model, tokenizer, device="cuda:0", max_context=512)
        print("âœ… é¢„وµ‹ه™¨هˆ‌ه§‹هŒ–ه®Œوˆگ")

        # 3. ه‡†ه¤‡و•°وچ®
        print("و­¥éھ¤3: ه‡†ه¤‡è‚،ç¥¨و•°وچ®...")
        df = prepare_stock_data(csv_file_path, stock_code)

        # 4. è®،ç®—é¢„وµ‹هڈ‚و•°
        print("و­¥éھ¤4: è®،ç®—é¢„وµ‹هڈ‚و•°...")
        lookback, pred_len = calculate_prediction_parameters(df, target_days=pred_days)

        if pred_len <= 0:
            print("â‌Œ و•°وچ®é‡ڈن¸چè¶³ï¼Œو— و³•è؟›è،Œé¢„وµ‹")
            return

        print(f"âœ… وœ€ç»ˆهڈ‚و•° - ه›‍çœ‹وœں: {lookback}, é¢„وµ‹وœں: {pred_len}")

        # 5. ه‡†ه¤‡è¾“ه…¥و•°وچ®
        print("و­¥éھ¤5: ه‡†ه¤‡è¾“ه…¥و•°وچ®...")
        # ن½؟ç”¨وœ€و–°çڑ„و•°وچ®ن½œن¸؛è¾“ه…¥
        x_df = df.loc[-lookback:, ['open', 'high', 'low', 'close', 'volume', 'amount']].reset_index(drop=True)
        x_timestamp = df.loc[-lookback:, 'timestamps'].reset_index(drop=True)

        # ç”ںوˆگوœھو‌¥و—¥وœںï¼ˆè€ƒè™‘èٹ‚هپ‡و—¥ï¼‰
        last_historical_date = df['timestamps'].iloc[-1]
        future_dates = generate_future_dates_with_holidays(last_historical_date, pred_len)

        print(f"è¾“ه…¥و•°وچ®ه½¢çٹ¶: {x_df.shape}")
        print(f"هژ†هڈ²و•°وچ®و—¶é—´èŒƒه›´: {x_timestamp.iloc[0]} هˆ° {x_timestamp.iloc[-1]}")
        print(f"é¢„وµ‹و—¶é—´èŒƒه›´: {future_dates[0]} هˆ° {future_dates[-1]}")

        # 6. و‰§è،Œé¢„وµ‹
        print("و­¥éھ¤6: و‰§è،Œن»·و ¼é¢„وµ‹...")
        pred_df = predictor.predict(
            df=x_df,
            x_timestamp=x_timestamp,
            y_timestamp=pd.Series(future_dates),  # ن½؟ç”¨وœھو‌¥و—¥وœںن½œن¸؛é¢„وµ‹و—¶é—´وˆ³
            pred_len=pred_len,
            T=1.0,
            top_p=0.9,
            sample_count=1,
            verbose=True
        )

        print("âœ… é¢„وµ‹ه®Œوˆگ")

        # 7. وک¾ç¤؛é¢„وµ‹ç»“و‍œ
        print("\nو­¥éھ¤7: وک¾ç¤؛é¢„وµ‹ç»“و‍œ...")
        print("é¢„وµ‹و•°وچ®ه‰چ5è،Œ:")
        # ç،®ن؟‌é¢„وµ‹و•°وچ®é•؟ه؛¦ن¸ژوœھو‌¥و—¥وœںن¸€è‡´
        min_len = min(len(pred_df), len(future_dates))
        pred_df = pred_df.iloc[:min_len]
        pred_df.index = future_dates[:min_len]
        print(pred_df.head())

        # 8. هڈ¯è§†هŒ–ç»“و‍œ
        print("و­¥éھ¤8: ç”ںوˆگهڈ¯è§†هŒ–ه›¾è،¨...")
        # ن½؟ç”¨وœ€هگژن¸€éƒ¨هˆ†هژ†هڈ²و•°وچ®ه’Œé¢„وµ‹و•°وچ®
        kline_df = df.loc[-lookback:].reset_index(drop=True)
        close_df, volume_df = plot_prediction_with_details(kline_df, pred_df, future_dates, stock_code, stock_name,
                                                           pred_len, output_dir)

        # 9. ç”ںوˆگé¢„وµ‹وٹ¥ه‘ٹ
        print("و­¥éھ¤9: ç”ںوˆگé¢„وµ‹وٹ¥ه‘ٹ...")
        generate_prediction_report(close_df, volume_df, pred_df, future_dates, stock_code, stock_name, output_dir)

        print(f"\nًںژ‰ {stock_name}({stock_code}) è‚،ç¥¨é¢„وµ‹ه®Œوˆگ!")
        print("ç”ںوˆگçڑ„و–‡ن»¶:")
        print(f"  ًں“ٹ {os.path.join(output_dir, stock_code + '_prediction_chart.png')} - é¢„وµ‹ه›¾è،¨")
        print(f"  ًں“‹ {os.path.join(output_dir, stock_code + '_detailed_predictions.csv')} - è¯¦ç»†é¢„وµ‹و•°وچ®")

        # وک¾ç¤؛é¢„وµ‹و€»ç»“
        if len(close_df['é¢„وµ‹و•°وچ®']) > 0 and not np.isnan(close_df['هژ†هڈ²و•°وچ®'].iloc[-1]):
            print(f"\nًں“ˆ é¢„وµ‹و€»ç»“:")
            historical_price = close_df['هژ†هڈ²و•°وچ®'].iloc[-1]
            predicted_price = close_df['é¢„وµ‹و•°وچ®'].iloc[-1]
            change_pct = (predicted_price / historical_price - 1) * 100

            print(f"  ه½“ه‰چن»·و ¼: {historical_price:.2f} ه…ƒ")
            print(f"  é¢„وµ‹ن»·و ¼: {predicted_price:.2f} ه…ƒ")
            print(f"  é¢„وœںو¶¨è·Œ: {change_pct:+.2f}%")
            print(
                f"  é¢„وµ‹و—¶é—´: {future_dates[0].strftime('%Y-%m-%d')} هˆ° {future_dates[min_len - 1].strftime('%Y-%m-%d')}")

            if change_pct > 10:
                print(f"  ًںڑ€ و¨،ه‍‹é¢„وµ‹وœھو‌¥{pred_len}ن¸ھن؛¤وک“و—¥ه¤§ه¹…çœ‹و¶¨ (+{change_pct:.1f}%)")
            elif change_pct > 5:
                print(f"  ًں“ˆ و¨،ه‍‹é¢„وµ‹وœھو‌¥{pred_len}ن¸ھن؛¤وک“و—¥çœ‹و¶¨ (+{change_pct:.1f}%)")
            elif change_pct > 0:
                print(f"  â†—ï¸ڈ و¨،ه‍‹é¢„وµ‹وœھو‌¥{pred_len}ن¸ھن؛¤وک“و—¥ه¾®و¶¨ (+{change_pct:.1f}%)")
            elif change_pct > -5:
                print(f"  â†کï¸ڈ و¨،ه‍‹é¢„وµ‹وœھو‌¥{pred_len}ن¸ھن؛¤وک“و—¥ه¾®è·Œ ({change_pct:.1f}%)")
            elif change_pct > -10:
                print(f"  ًں“‰ و¨،ه‍‹é¢„وµ‹وœھو‌¥{pred_len}ن¸ھن؛¤وک“و—¥çœ‹è·Œ ({change_pct:.1f}%)")
            else:
                print(f"  ًں”» و¨،ه‍‹é¢„وµ‹وœھو‌¥{pred_len}ن¸ھن؛¤وک“و—¥ه¤§ه¹…çœ‹è·Œ ({change_pct:.1f}%)")

    except Exception as e:
        print(f"â‌Œ é¢„وµ‹è؟‡ç¨‹ن¸­ه‡؛çژ°é”™è¯¯: {e}")
        import traceback
        traceback.print_exc()


# ن½؟ç”¨و–¹و³•è¯´وکژ
if __name__ == "__main__":
    """
    è‚،ç¥¨é¢„وµ‹ه·¥ه…· - و”¯وŒپه¤ڑè‚،ç¥¨é¢„وµ‹

    ن½؟ç”¨و–¹و³•ï¼ڑ
    ن؟®و”¹ن¸‹é‌¢çڑ„ STOCK_CONFIG و‌¥é¢„وµ‹ن¸چهگŒçڑ„è‚،ç¥¨
    """

    # ==================== هœ¨è؟™é‡Œن؟®و”¹è‚،ç¥¨é…چç½® ====================
    STOCK_CONFIG = {
        "stock_code": "300418",  # è‚،ç¥¨ن»£ç پ
        "stock_name": "وک†ن»‘ن¸‡ç»´",  # è‚،ç¥¨هگچç§°
        "data_dir": "./data",  # و•°وچ®و–‡ن»¶ç›®ه½•
        "pred_days": 100,  # é¢„وµ‹100ن¸ھè‡ھç„¶و—¥
        "output_dir": r"D:\lianghuajiaoyi\Kronos\examples\yuce"  # è¾“ه‡؛و–‡ن»¶ç›®ه½•
    }

    # ه…¶ن»–è‚،ç¥¨é…چç½®ç¤؛ن¾‹ï¼ڑ
    # STOCK_CONFIG = {"stock_code": "000001", "stock_name": "ه¹³ه®‰é“¶è،Œ", "data_dir": "./data", "pred_days": 100, "output_dir": r"D:\lianghuajiaoyi\Kronos\examples\yuce"}
    # STOCK_CONFIG = {"stock_code": "600036", "stock_name": "و‹›ه•†é“¶è،Œ", "data_dir": "./data", "pred_days": 100, "output_dir": r"D:\lianghuajiaoyi\Kronos\examples\yuce"}
    # STOCK_CONFIG = {"stock_code": "300750", "stock_name": "ه®په¾·و—¶ن»£", "data_dir": "./data", "pred_days": 100, "output_dir": r"D:\lianghuajiaoyi\Kronos\examples\yuce"}
    # =========================================================

    print("ًں¤– و™؛èƒ½è‚،ç¥¨é¢„وµ‹ه·¥ه…·")
    print("=" * 70)
    print(f"ه½“ه‰چé¢„وµ‹è‚،ç¥¨: {STOCK_CONFIG['stock_name']}({STOCK_CONFIG['stock_code']})")
    print(f"و•°وچ®ç›®ه½•: {STOCK_CONFIG['data_dir']}")
    print(f"é¢„وµ‹ه¤©و•°: {STOCK_CONFIG['pred_days']} ه¤©ï¼ˆè‡ھç„¶و—¥ï¼‰")
    print(f"è¾“ه‡؛ç›®ه½•: {STOCK_CONFIG['output_dir']}")
    print()

    # è؟گè،Œن¸»ç¨‹ه؛ڈ
    main(**STOCK_CONFIG)

    print(f"\nًں’، وڈگç¤؛ï¼ڑè¦پé¢„وµ‹ه…¶ن»–è‚،ç¥¨ï¼Œè¯·ن؟®و”¹ن»£ç پن¸­çڑ„ STOCK_CONFIG هڈکé‡ڈ")

========== Kronos-master\examples\prediction_batch_example.py ==========
import pandas as pd
import matplotlib.pyplot as plt
import sys
sys.path.append("../")
from model import Kronos, KronosTokenizer, KronosPredictor


def plot_prediction(kline_df, pred_df):
    pred_df.index = kline_df.index[-pred_df.shape[0]:]
    sr_close = kline_df['close']
    sr_pred_close = pred_df['close']
    sr_close.name = 'Ground Truth'
    sr_pred_close.name = "Prediction"

    sr_volume = kline_df['volume']
    sr_pred_volume = pred_df['volume']
    sr_volume.name = 'Ground Truth'
    sr_pred_volume.name = "Prediction"

    close_df = pd.concat([sr_close, sr_pred_close], axis=1)
    volume_df = pd.concat([sr_volume, sr_pred_volume], axis=1)

    fig, (ax1, ax2) = plt.subplots(2, 1, figsize=(8, 6), sharex=True)

    ax1.plot(close_df['Ground Truth'], label='Ground Truth', color='blue', linewidth=1.5)
    ax1.plot(close_df['Prediction'], label='Prediction', color='red', linewidth=1.5)
    ax1.set_ylabel('Close Price', fontsize=14)
    ax1.legend(loc='lower left', fontsize=12)
    ax1.grid(True)

    ax2.plot(volume_df['Ground Truth'], label='Ground Truth', color='blue', linewidth=1.5)
    ax2.plot(volume_df['Prediction'], label='Prediction', color='red', linewidth=1.5)
    ax2.set_ylabel('Volume', fontsize=14)
    ax2.legend(loc='upper left', fontsize=12)
    ax2.grid(True)

    plt.tight_layout()
    plt.show()


# 1. Load Model and Tokenizer
tokenizer = KronosTokenizer.from_pretrained('/home/csc/huggingface/Kronos-Tokenizer-base/')
model = Kronos.from_pretrained("/home/csc/huggingface/Kronos-base/")

# 2. Instantiate Predictor
predictor = KronosPredictor(model, tokenizer, device="cuda:0", max_context=512)

# 3. Prepare Data
df = pd.read_csv("./data/XSHG_5min_600977.csv")
df['timestamps'] = pd.to_datetime(df['timestamps'])

lookback = 400
pred_len = 120

dfs = []
xtsp = []
ytsp = []
for i in range(5):
    idf = df.loc[(i*400):(i*400+lookback-1), ['open', 'high', 'low', 'close', 'volume', 'amount']]
    i_x_timestamp = df.loc[(i*400):(i*400+lookback-1), 'timestamps']
    i_y_timestamp = df.loc[(i*400+lookback):(i*400+lookback+pred_len-1), 'timestamps']

    dfs.append(idf)
    xtsp.append(i_x_timestamp)
    ytsp.append(i_y_timestamp)

pred_df = predictor.predict_batch(
    df_list=dfs,
    x_timestamp_list=xtsp,
    y_timestamp_list=ytsp,
    pred_len=pred_len,
)

========== Kronos-master\examples\prediction_cn_markets_day.py ==========
# -*- coding: utf-8 -*-
"""
prediction_cn_markets_day.py

Description:
    Predicts future daily K-line (1D) data for A-share markets using Kronos model and akshare.
    The script automatically downloads the latest historical data, cleans it, and runs model inference.

Usage:
    python prediction_cn_markets_day.py --symbol 000001

Arguments:
    --symbol     Stock code (e.g. 002594 for BYD, 000001 for SSE Index)

Output:
    - Saves the prediction results to ./outputs/pred_<symbol>_data.csv and ./outputs/pred_<symbol>_chart.png
    - Logs and progress are printed to console

Example:
    bash> python prediction_cn_markets_day.py --symbol 000001
    python3 prediction_cn_markets_day.py --symbol 002594
"""

import os
import argparse
import time
import pandas as pd
import akshare as ak
import matplotlib.pyplot as plt
import sys
sys.path.append("../")
from model import Kronos, KronosTokenizer, KronosPredictor

save_dir = "./outputs"
os.makedirs(save_dir, exist_ok=True)

# Setting
TOKENIZER_PRETRAINED = "NeoQuasar/Kronos-Tokenizer-base"
MODEL_PRETRAINED = "NeoQuasar/Kronos-base"
DEVICE = "cpu"  # "cuda:0"
MAX_CONTEXT = 512
LOOKBACK = 400
PRED_LEN = 120
T = 1.0
TOP_P = 0.9
SAMPLE_COUNT = 1

def load_data(symbol: str) -> pd.DataFrame:
    print(f"ًں“¥ Fetching {symbol} daily data from akshare ...")

    max_retries = 3
    df = None

    # Retry mechanism
    for attempt in range(1, max_retries + 1):
        try:
            df = ak.stock_zh_a_hist(symbol=symbol, period="daily", adjust="")
            if df is not None and not df.empty:
                break
        except Exception as e:
            print(f"âڑ ï¸ڈ Attempt {attempt}/{max_retries} failed: {e}")
        time.sleep(1.5)

    # If still empty after retries
    if df is None or df.empty:
        print(f"â‌Œ Failed to fetch data for {symbol} after {max_retries} attempts. Exiting.")
        sys.exit(1)
    
    df.rename(columns={
        "و—¥وœں": "date",
        "ه¼€ç›ک": "open",
        "و”¶ç›ک": "close",
        "وœ€é«ک": "high",
        "وœ€ن½ژ": "low",
        "وˆگن؛¤é‡ڈ": "volume",
        "وˆگن؛¤é¢‌": "amount"
    }, inplace=True)

    df["date"] = pd.to_datetime(df["date"])
    df = df.sort_values("date").reset_index(drop=True)

    # Convert numeric columns
    numeric_cols = ["open", "high", "low", "close", "volume", "amount"]
    for col in numeric_cols:
        df[col] = (
            df[col]
            .astype(str)
            .str.replace(",", "", regex=False)
            .replace({"--": None, "": None})
        )
        df[col] = pd.to_numeric(df[col], errors="coerce")

    # Fix invalid open values
    open_bad = (df["open"] == 0) | (df["open"].isna())
    if open_bad.any():
        print(f"âڑ ï¸ڈ  Fixed {open_bad.sum()} invalid open values.")
        df.loc[open_bad, "open"] = df["close"].shift(1)
        df["open"].fillna(df["close"], inplace=True)

    # Fix missing amount
    if df["amount"].isna().all() or (df["amount"] == 0).all():
        df["amount"] = df["close"] * df["volume"]

    print(f"âœ… Data loaded: {len(df)} rows, range: {df['date'].min()} ~ {df['date'].max()}")

    print("Data Head:")
    print(df.head())

    return df


def prepare_inputs(df):
    x_df = df.iloc[-LOOKBACK:][["open","high","low","close","volume","amount"]]
    x_timestamp = df.iloc[-LOOKBACK:]["date"]
    y_timestamp = pd.bdate_range(start=df["date"].iloc[-1] + pd.Timedelta(days=1), periods=PRED_LEN)
    return x_df, pd.Series(x_timestamp), pd.Series(y_timestamp)

def apply_price_limits(pred_df, last_close, limit_rate=0.1):
    print(f"ًں”’ Applying آ±{limit_rate*100:.0f}% price limit ...")

    # Ensure integer index
    pred_df = pred_df.reset_index(drop=True)

    # Ensure float64 dtype for safe assignment
    cols = ["open", "high", "low", "close"]
    pred_df[cols] = pred_df[cols].astype("float64")

    for i in range(len(pred_df)):
        limit_up = last_close * (1 + limit_rate)
        limit_down = last_close * (1 - limit_rate)

        for col in cols:
            value = pred_df.at[i, col]
            if pd.notna(value):
                clipped = max(min(value, limit_up), limit_down)
                pred_df.at[i, col] = float(clipped)

        last_close = float(pred_df.at[i, "close"])  # ensure float type

    return pred_df


def plot_result(df_hist, df_pred, symbol):
    plt.figure(figsize=(12, 6))
    plt.plot(df_hist["date"], df_hist["close"], label="Historical", color="blue")
    plt.plot(df_pred["date"], df_pred["close"], label="Predicted", color="red", linestyle="--")
    plt.title(f"Kronos Prediction for {symbol}")
    plt.xlabel("Date")
    plt.ylabel("Close Price")
    plt.legend()
    plt.grid(True)
    plt.tight_layout()
    plot_path = os.path.join(save_dir, f"pred_{symbol.replace('.', '_')}_chart.png")
    plt.savefig(plot_path)
    plt.close()
    print(f"ًں“ٹ Chart saved: {plot_path}")


def predict_future(symbol):
    print(f"ًںڑ€ Loading Kronos tokenizer:{TOKENIZER_PRETRAINED} model:{MODEL_PRETRAINED} ...")
    tokenizer = KronosTokenizer.from_pretrained(TOKENIZER_PRETRAINED)
    model = Kronos.from_pretrained(MODEL_PRETRAINED)
    predictor = KronosPredictor(model, tokenizer, device=DEVICE, max_context=MAX_CONTEXT)

    df = load_data(symbol)
    x_df, x_timestamp, y_timestamp = prepare_inputs(df)

    print("ًں”® Generating predictions ...")

    pred_df = predictor.predict(
        df=x_df,
        x_timestamp=x_timestamp,
        y_timestamp=y_timestamp,
        pred_len=PRED_LEN,
        T=T,
        top_p=TOP_P,
        sample_count=SAMPLE_COUNT,
    )

    pred_df["date"] = y_timestamp.values

    # Apply آ±10% price limit
    last_close = df["close"].iloc[-1]
    pred_df = apply_price_limits(pred_df, last_close, limit_rate=0.1)

    # Merge historical and predicted data
    df_out = pd.concat([
        df[["date", "open", "high", "low", "close", "volume", "amount"]],
        pred_df[["date", "open", "high", "low", "close", "volume", "amount"]]
    ]).reset_index(drop=True)

    # Save CSV
    out_file = os.path.join(save_dir, f"pred_{symbol.replace('.', '_')}_data.csv")
    df_out.to_csv(out_file, index=False)
    print(f"âœ… Prediction completed and saved: {out_file}")

    # Plot
    plot_result(df, pred_df, symbol)


if __name__ == "__main__":
    parser = argparse.ArgumentParser(description="Kronos stock prediction script")
    parser.add_argument("--symbol", type=str, default="000001", help="Stock code")
    args = parser.parse_args()

    predict_future(
        symbol=args.symbol,
    )

========== Kronos-master\examples\prediction_example.py ==========
import pandas as pd
import matplotlib.pyplot as plt
import sys
sys.path.append("../")
from model import Kronos, KronosTokenizer, KronosPredictor


def plot_prediction(kline_df, pred_df):
    pred_df.index = kline_df.index[-pred_df.shape[0]:]
    sr_close = kline_df['close']
    sr_pred_close = pred_df['close']
    sr_close.name = 'Ground Truth'
    sr_pred_close.name = "Prediction"

    sr_volume = kline_df['volume']
    sr_pred_volume = pred_df['volume']
    sr_volume.name = 'Ground Truth'
    sr_pred_volume.name = "Prediction"

    close_df = pd.concat([sr_close, sr_pred_close], axis=1)
    volume_df = pd.concat([sr_volume, sr_pred_volume], axis=1)

    fig, (ax1, ax2) = plt.subplots(2, 1, figsize=(8, 6), sharex=True)

    ax1.plot(close_df['Ground Truth'], label='Ground Truth', color='blue', linewidth=1.5)
    ax1.plot(close_df['Prediction'], label='Prediction', color='red', linewidth=1.5)
    ax1.set_ylabel('Close Price', fontsize=14)
    ax1.legend(loc='lower left', fontsize=12)
    ax1.grid(True)

    ax2.plot(volume_df['Ground Truth'], label='Ground Truth', color='blue', linewidth=1.5)
    ax2.plot(volume_df['Prediction'], label='Prediction', color='red', linewidth=1.5)
    ax2.set_ylabel('Volume', fontsize=14)
    ax2.legend(loc='upper left', fontsize=12)
    ax2.grid(True)

    plt.tight_layout()
    plt.show()


# 1. Load Model and Tokenizer
tokenizer = KronosTokenizer.from_pretrained("NeoQuasar/Kronos-Tokenizer-base")
model = Kronos.from_pretrained("NeoQuasar/Kronos-small")

# 2. Instantiate Predictor
predictor = KronosPredictor(model, tokenizer, max_context=512)

# 3. Prepare Data
df = pd.read_csv("./data/XSHG_5min_600977.csv")
df['timestamps'] = pd.to_datetime(df['timestamps'])

lookback = 400
pred_len = 120

x_df = df.loc[:lookback-1, ['open', 'high', 'low', 'close', 'volume', 'amount']]
x_timestamp = df.loc[:lookback-1, 'timestamps']
y_timestamp = df.loc[lookback:lookback+pred_len-1, 'timestamps']

# 4. Make Prediction
pred_df = predictor.predict(
    df=x_df,
    x_timestamp=x_timestamp,
    y_timestamp=y_timestamp,
    pred_len=pred_len,
    T=1.0,
    top_p=0.9,
    sample_count=1,
    verbose=True
)

# 5. Visualize Results
print("Forecasted Data Head:")
print(pred_df.head())

# Combine historical and forecasted data for plotting
kline_df = df.loc[:lookback+pred_len-1]

# visualize
plot_prediction(kline_df, pred_df)


========== Kronos-master\examples\prediction_new.py ==========
import pandas as pd
import matplotlib.pyplot as plt
import numpy as np
import sys
import os
from datetime import datetime, timedelta
import warnings
import requests
import json
import time
import random
import akshare as ak
from typing import Dict, List, Tuple, Optional

warnings.filterwarnings('ignore')

# و·»هٹ é،¹ç›®è·¯ه¾„ن»¥ن¾؟ه¯¼ه…¥è‡ھه®ڑن¹‰و¨،ه‌—
sys.path.append("../")
try:
    from model import Kronos, KronosTokenizer, KronosPredictor
except ImportError:
    print("âڑ ï¸ڈ و— و³•ه¯¼ه…¥Kronosو¨،ه‍‹ï¼Œé¢„وµ‹هٹںèƒ½ه°†ن¸چهڈ¯ç”¨")

# è®¾ç½®ن¸­و–‡ه­—ن½“
plt.rcParams['font.sans-serif'] = ['SimHei']  # ç”¨و‌¥و­£ه¸¸وک¾ç¤؛ن¸­و–‡و ‡ç­¾
plt.rcParams['axes.unicode_minus'] = False  # ç”¨و‌¥و­£ه¸¸وک¾ç¤؛è´ںهڈ·


# ==================== هں؛ç،€و•°وچ®èژ·هڈ–ه‡½و•° ====================
def ensure_output_directory(output_dir):
    """ç،®ن؟‌è¾“ه‡؛ç›®ه½•ه­کهœ¨ï¼Œه¦‚و‍œن¸چه­کهœ¨هˆ™هˆ›ه»؛"""
    if not os.path.exists(output_dir):
        os.makedirs(output_dir)
        print(f"âœ… هˆ›ه»؛è¾“ه‡؛ç›®ه½•: {output_dir}")
    return output_dir


def fetch_real_stock_data(stock_code, period="daily", adjust="qfq"):
    """
    ن½؟ç”¨AKShareèژ·هڈ–çœںه®‍è‚،ç¥¨و•°وچ®
    """
    try:
        print(f"ًں“، و­£هœ¨é€ڑè؟‡AKShareèژ·هڈ– {stock_code} çڑ„çœںه®‍è‚،ç¥¨و•°وچ®...")

        # èژ·هڈ–è‚،ç¥¨و•°وچ®
        df = ak.stock_zh_a_hist(symbol=stock_code, period=period, adjust=adjust)

        if df is None or df.empty:
            print(f"â‌Œ وœھèژ·هڈ–هˆ° {stock_code} çڑ„و•°وچ®")
            return None

        # é‡چه‘½هگچهˆ—ن»¥ç»ںن¸€و ¼ه¼ڈ
        column_mapping = {
            'و—¥وœں': 'timestamps',
            'ه¼€ç›ک': 'open',
            'و”¶ç›ک': 'close',
            'وœ€é«ک': 'high',
            'وœ€ن½ژ': 'low',
            'وˆگن؛¤é‡ڈ': 'volume',
            'وˆگن؛¤é¢‌': 'amount',
            'وŒ¯ه¹…': 'amplitude',
            'و¶¨è·Œه¹…': 'pct_chg',
            'و¶¨è·Œé¢‌': 'change_amount',
            'وچ¢و‰‹çژ‡': 'turnover'
        }

        # هڈھوک ه°„ه­کهœ¨çڑ„هˆ—
        actual_mapping = {k: v for k, v in column_mapping.items() if k in df.columns}
        df = df.rename(columns=actual_mapping)

        # ç،®ن؟‌و—¶é—´وˆ³و ¼ه¼ڈو­£ç،®
        df['timestamps'] = pd.to_datetime(df['timestamps'])
        df = df.sort_values('timestamps').reset_index(drop=True)

        # و·»هٹ è‚،ç¥¨ن»£ç پهˆ—
        df['stock_code'] = stock_code

        print(f"âœ… وˆگهٹںèژ·هڈ– {len(df)} و‌،çœںه®‍و•°وچ®")
        print(f"ًں“ˆ وœ€و–°و”¶ç›کن»·: {df['close'].iloc[-1]:.2f}ه…ƒ, و¶¨è·Œه¹…: {df['pct_chg'].iloc[-1]:.2f}%")
        print(f"ًں“… و—¶é—´èŒƒه›´: {df['timestamps'].min()} هˆ° {df['timestamps'].max()}")

        return df

    except Exception as e:
        print(f"â‌Œ AKShareو•°وچ®èژ·هڈ–ه¤±è´¥: {e}")
        return None


def get_stock_data_with_retry_all_history(stock_code="600580", retry_count=2):
    """
    ن¼کهŒ–çڑ„و•°وچ®èژ·هڈ–ه‡½و•° - ن¼که…ˆن½؟ç”¨çœںه®‍APIو•°وچ®
    """
    print(f"ًں”„ ه°‌è¯•èژ·هڈ–è‚،ç¥¨ {stock_code} çڑ„çœںه®‍هژ†هڈ²و•°وچ®...")

    # ن¼که…ˆن½؟ç”¨AKShareèژ·هڈ–çœںه®‍و•°وچ®
    df = fetch_real_stock_data(stock_code, "daily", "qfq")

    if df is not None:
        return df
    else:
        print("âڑ ï¸ڈ çœںه®‍و•°وچ®èژ·هڈ–ه¤±è´¥ï¼Œن½؟ç”¨هں؛ن؛ژçœںه®‍ن»·و ¼çڑ„و¨،و‹ںو•°وچ®...")
        return create_realistic_fallback_data(stock_code)


def create_realistic_fallback_data(stock_code="600580"):
    """
    هں؛ن؛ژçœںه®‍ن»·و ¼çڑ„ه¤‡ç”¨و•°وچ®ç”ںوˆگه‡½و•°
    """
    # هں؛ن؛ژçœںه®‍ه¸‚هœ؛ن»·و ¼çڑ„هڈ‚è€ƒو•°وچ®
    real_stock_references = {
        '600580': {'name': 'هچ§é¾™ç”µé©±', 'current_price': 15.20, 'range': (12.0, 20.0)},
        '300207': {'name': 'و¬£و—؛è¾¾', 'current_price': 33.79, 'range': (28.0, 38.0)},
        '300418': {'name': 'وک†ن»‘ن¸‡ç»´', 'current_price': 48.59, 'range': (40.0, 55.0)},
        '002354': {'name': 'ه¤©ه¨±و•°ç§‘', 'current_price': 15.20, 'range': (12.0, 20.0)},
        '000001': {'name': 'ه¹³ه®‰é“¶è،Œ', 'current_price': 12.50, 'range': (10.0, 16.0)},
        '600036': {'name': 'و‹›ه•†é“¶è،Œ', 'current_price': 35.80, 'range': (30.0, 42.0)},
    }

    stock_info = real_stock_references.get(stock_code, {
        'name': 'وœھçں¥è‚،ç¥¨',
        'current_price': 20.0,
        'range': (15.0, 25.0)
    })

    # ç”ںوˆگوœ€è؟‘1ه¹´çڑ„ن؛¤وک“و—¥و•°وچ®
    end_date = datetime.now()
    start_date = end_date - timedelta(days=365)
    dates = pd.bdate_range(start=start_date, end=end_date, freq='B')

    # ç”ںوˆگهں؛ن؛ژçœںه®‍ن»·و ¼çڑ„ن»·و ¼ه؛ڈهˆ—
    np.random.seed(42)
    n_points = len(dates)

    # ن»ژه½“ه‰چن»·و ¼هڈچهگ‘ç”ںوˆگهژ†هڈ²ن»·و ¼
    current_price = stock_info['current_price']
    min_price, max_price = stock_info['range']

    # هڈچهگ‘ç”ںوˆگن»·و ¼ه؛ڈهˆ—
    prices = [current_price]
    for i in range(1, n_points):
        volatility = 0.02
        historical_return = np.random.normal(-0.0002, volatility)

        prev_price = prices[0] * (1 + historical_return)
        prev_price = max(min_price * 0.9, min(max_price * 1.1, prev_price))
        prices.insert(0, prev_price)

    # ç”ںوˆگOHLCو•°وچ®
    stock_data = []
    for i, date in enumerate(dates):
        close_price = prices[i]

        daily_volatility = abs(np.random.normal(0, 0.015))
        open_price = close_price * (1 + np.random.normal(0, 0.005))
        high_price = max(open_price, close_price) * (1 + daily_volatility)
        low_price = min(open_price, close_price) * (1 - daily_volatility)

        high_price = max(open_price, close_price, low_price, high_price)
        low_price = min(open_price, close_price, high_price, low_price)

        volume = int(abs(np.random.normal(1500000, 400000)))
        amount = volume * close_price

        if i > 0:
            pct_chg = ((close_price - prices[i - 1]) / prices[i - 1]) * 100
            change_amount = close_price - prices[i - 1]
        else:
            pct_chg = 0
            change_amount = 0

        stock_data.append({
            'timestamps': date,
            'stock_code': stock_code,
            'open': round(open_price, 2),
            'close': round(close_price, 2),
            'high': round(high_price, 2),
            'low': round(low_price, 2),
            'volume': volume,
            'amount': round(amount, 2),
            'amplitude': round(((high_price - low_price) / open_price) * 100, 2),
            'pct_chg': round(pct_chg, 2),
            'change_amount': round(change_amount, 2),
            'turnover': round(np.random.uniform(3.0, 8.0), 2)
        })

    df = pd.DataFrame(stock_data)
    print(f"âœ… ه·²ç”ںوˆگهں؛ن؛ژçœںه®‍ن»·و ¼çڑ„ه¤‡ç”¨و•°وچ® {len(df)} و‌،")
    return df


def save_all_history_stock_data(df, stock_code, save_dir):
    """
    ن؟‌ه­کè‚،ç¥¨و•°وچ®هˆ°وŒ‡ه®ڑç›®ه½•
    """
    if df is not None and not df.empty:
        os.makedirs(save_dir, exist_ok=True)
        csv_file = os.path.join(save_dir, f"{stock_code}_stock_data.csv")
        df_reset = df.reset_index()
        df_reset.to_csv(csv_file, encoding='utf-8-sig', index=False)
        print(f"ًں“پ è‚،ç¥¨و•°وچ®ه·²ن؟‌ه­ک: {csv_file}")
        return True
    return False


def get_stock_data(stock_code, data_dir):
    """
    èژ·هڈ–è‚،ç¥¨و•°وچ®ï¼Œه¦‚و‍œو•°وچ®و–‡ن»¶ن¸چه­کهœ¨هˆ™ن»ژAPIèژ·هڈ–çœںه®‍و•°وچ®
    """
    csv_file_path = os.path.join(data_dir, f"{stock_code}_stock_data.csv")

    if os.path.exists(csv_file_path):
        print(f"ًں“پ ن½؟ç”¨çژ°وœ‰و•°وچ®و–‡ن»¶: {csv_file_path}")
        return True, csv_file_path
    else:
        print(f"ًں“، و•°وچ®و–‡ن»¶ن¸چه­کهœ¨ï¼Œن»ژAPIèژ·هڈ–çœںه®‍و•°وچ®...")
        df = get_stock_data_with_retry_all_history(stock_code)

        if df is not None and not df.empty:
            save_all_history_stock_data(df, stock_code, data_dir)
            return True, csv_file_path
        else:
            print(f"â‌Œ و— و³•èژ·هڈ–è‚،ç¥¨و•°وچ®")
            return False, None


def prepare_stock_data(csv_file_path, stock_code, history_years=1):
    """
    ه‡†ه¤‡è‚،ç¥¨و•°وچ®ï¼Œè½¬وچ¢ن¸؛Kronosو¨،ه‍‹éœ€è¦پçڑ„و ¼ه¼ڈ
    """
    print(f"و­£هœ¨هٹ è½½ه’Œé¢„ه¤„çگ†è‚،ç¥¨ {stock_code} و•°وچ®...")

    # è¯»هڈ–CSVو–‡ن»¶
    df = pd.read_csv(csv_file_path, encoding='utf-8-sig')

    # و ‡ه‡†هŒ–هˆ—هگچ
    column_mapping = {
        'و—¥وœں': 'timestamps',
        'ه¼€ç›کن»·': 'open',
        'وœ€é«کن»·': 'high',
        'وœ€ن½ژن»·': 'low',
        'و”¶ç›کن»·': 'close',
        'وˆگن؛¤é‡ڈ': 'volume',
        'وˆگن؛¤é¢‌': 'amount',
        'ه¼€ç›ک': 'open',
        'و”¶ç›ک': 'close',
        'وœ€é«ک': 'high',
        'وœ€ن½ژ': 'low'
    }

    actual_mapping = {k: v for k, v in column_mapping.items() if k in df.columns}
    df = df.rename(columns=actual_mapping)

    # ç،®ن؟‌و—¶é—´وˆ³هˆ—ه­کهœ¨ه¹¶è½¬وچ¢ن¸؛datetimeو ¼ه¼ڈ
    if 'timestamps' not in df.columns:
        if df.index.name == 'و—¥وœں':
            df = df.reset_index()
            df = df.rename(columns={'و—¥وœں': 'timestamps'})

    df['timestamps'] = pd.to_datetime(df['timestamps'])
    df = df.sort_values('timestamps').reset_index(drop=True)

    # و ¹وچ®هژ†هڈ²ه¹´é™گç­›é€‰و•°وچ®
    if history_years > 0:
        cutoff_date = datetime.now() - timedelta(days=history_years * 365)
        original_count = len(df)
        df = df[df['timestamps'] >= cutoff_date]
        print(f"ًں“… ن½؟ç”¨وœ€è؟‘ {history_years} ه¹´و•°وچ®: {len(df)} و‌،è®°ه½• (ن»ژ {original_count} و‌،ن¸­ç­›é€‰)")

    # و•°وچ®éھŒè¯پ
    print(f"ًں”چ و•°وچ®éھŒè¯پ - وœ€è؟‘5ن¸ھن؛¤وک“و—¥و”¶ç›کن»·:")
    recent_prices = df[['timestamps', 'close']].tail()
    for _, row in recent_prices.iterrows():
        print(f"  {row['timestamps'].strftime('%Y-%m-%d')}: {row['close']:.2f}ه…ƒ")

    current_price = df['close'].iloc[-1]
    print(f"âœ… و•°وچ®هٹ è½½ه®Œوˆگï¼Œه…± {len(df)} و‌،è®°ه½•")
    print(f"و—¶é—´èŒƒه›´: {df['timestamps'].min()} هˆ° {df['timestamps'].max()}")
    print(f"ن»·و ¼èŒƒه›´: {df['close'].min():.2f} - {df['close'].max():.2f}")
    print(f"ه½“ه‰چن»·و ¼: {current_price:.2f}ه…ƒ")

    return df


def calculate_prediction_parameters(df, target_days=60):
    """
    و ¹وچ®ç›®و ‡é¢„وµ‹ه¤©و•°è®،ç®—هگˆé€‚çڑ„هڈ‚و•°
    """
    # è®،ç®—ه¹³ه‌‡ن؛¤وک“و—¥و•°é‡ڈ
    total_days = (df['timestamps'].max() - df['timestamps'].min()).days
    trading_days = len(df)
    trading_ratio = trading_days / total_days if total_days > 0 else 0.7

    # è®،ç®—ç›®و ‡é¢„وµ‹çڑ„ن؛¤وک“و—¥و•°é‡ڈ
    pred_trading_days = int(target_days * trading_ratio)

    # è®¾ç½®ه›‍çœ‹وœںو•°
    max_lookback = int(len(df) * 0.7)
    lookback = min(pred_trading_days * 3, max_lookback, len(df) - pred_trading_days)
    pred_len = min(pred_trading_days, len(df) - lookback)

    # ç،®ن؟‌هڈ‚و•°هœ¨هگˆçگ†èŒƒه›´ه†…
    lookback = max(100, min(lookback, 400))
    pred_len = max(20, min(pred_len, 120))

    print(f"ًں“ٹ هڈ‚و•°è®،ç®—:")
    print(f"  ç›®و ‡é¢„وµ‹ه¤©و•°: {target_days} ه¤©ï¼ˆè‡ھç„¶و—¥ï¼‰")
    print(f"  é¢„è®،ن؛¤وک“و—¥و•°é‡ڈ: {pred_trading_days} ه¤©")
    print(f"  ه›‍çœ‹وœںو•° (lookback): {lookback}")
    print(f"  é¢„وµ‹وœںو•° (pred_len): {pred_len}")

    return lookback, pred_len


def generate_future_dates(last_date, pred_len):
    """
    ç”ںوˆگوœھو‌¥çڑ„ن؛¤وک“و—¥و—¥وœں
    """
    future_dates = []
    current_date = last_date + timedelta(days=1)

    while len(future_dates) < pred_len:
        if current_date.weekday() < 5:
            future_dates.append(current_date)
        current_date += timedelta(days=1)

    print(f"ًں“… ç”ںوˆگçڑ„وœھو‌¥ن؛¤وک“و—¥: ه…± {len(future_dates)} ه¤©")
    print(f"   èµ·ه§‹و—¥وœں: {future_dates[0].strftime('%Y-%m-%d')}")
    print(f"   ç»“و‌ںو—¥وœں: {future_dates[-1].strftime('%Y-%m-%d')}")

    return future_dates[:pred_len]


def calculate_optimal_interval(min_val, max_val):
    """
    è®،ç®—وœ€ن¼کçڑ„Yè½´هˆ»ه؛¦é—´éڑ”
    """
    range_val = max_val - min_val
    if range_val <= 0:
        return 1.0

    if range_val < 1:
        interval = 0.1
    elif range_val < 5:
        interval = 0.5
    elif range_val < 10:
        interval = 1.0
    elif range_val < 20:
        interval = 2.0
    elif range_val < 50:
        interval = 5.0
    elif range_val < 100:
        interval = 10.0
    elif range_val < 200:
        interval = 20.0
    elif range_val < 500:
        interval = 50.0
    else:
        interval = 100.0

    return interval


def get_stock_price_reference(stock_code, current_price):
    """
    و ¹وچ®ه½“ه‰چن»·و ¼و™؛èƒ½è®،ç®—هڈ‚è€ƒن»·و ¼èŒƒه›´
    """
    price_ranges = {
        '600580': (current_price * 0.75, current_price * 1.25),
        '300207': (current_price * 0.75, current_price * 1.25),
        '300418': (current_price * 0.75, current_price * 1.25),
        '002354': (current_price * 0.75, current_price * 1.25),
        '000001': (current_price * 0.75, current_price * 1.25),
        '600036': (current_price * 0.75, current_price * 1.25),
    }

    if stock_code in price_ranges:
        min_price, max_price = price_ranges[stock_code]
        min_price = max(1.0, min_price)
        return {'min': min_price, 'max': max_price}
    else:
        return {'min': max(1.0, current_price * 0.7), 'max': current_price * 1.3}


# ==================== ه¢‍ه¼؛ç‰ˆه¸‚هœ؛ه› ç´ هˆ†و‍گه™¨ ====================
class EnhancedMarketFactorAnalyzer:
    """ه¢‍ه¼؛ç‰ˆه¸‚هœ؛ه› ç´ هˆ†و‍گه™¨ - و•´هگˆو›´ه¤ڑç»´ه؛¦çڑ„ه¸‚هœ؛ه› ç´ """

    def __init__(self):
        self.market_data = {}
        self.sector_data = {}
        self.macro_factors = {}
        self.policy_factors = {}

    def analyze_market_trend(self, index_codes=["000001", "399001"]):
        """
        هˆ†و‍گه¤§ç›کè¶‹هٹ؟ - ه¤ڑوŒ‡و•°ç»¼هگˆهˆ†و‍گ
        """
        try:
            print(f"ًں“ٹ ç»¼هگˆهˆ†و‍گه¤§ç›کè¶‹هٹ؟...")

            market_analysis = {}

            for index_code in index_codes:
                index_name = "ن¸ٹè¯پوŒ‡و•°" if index_code == "000001" else "و·±è¯پوˆگوŒ‡"
                print(f"  هˆ†و‍گ{index_name}({index_code})...")

                # èژ·هڈ–وŒ‡و•°و•°وچ®
                index_df = ak.stock_zh_index_hist(symbol=index_code, period="daily")

                if index_df is None or index_df.empty:
                    print(f"  â‌Œ و— و³•èژ·هڈ–{index_name}و•°وچ®")
                    continue

                # é‡چه‘½هگچهˆ—
                index_df = index_df.rename(columns={
                    'و—¥وœں': 'date', 'و”¶ç›ک': 'close', 'ه¼€ç›ک': 'open',
                    'وœ€é«ک': 'high', 'وœ€ن½ژ': 'low', 'وˆگن؛¤é‡ڈ': 'volume'
                })
                index_df['date'] = pd.to_datetime(index_df['date'])
                index_df = index_df.sort_values('date').reset_index(drop=True)

                # è®،ç®—وٹ€وœ¯وŒ‡و ‡
                index_df['ma5'] = index_df['close'].rolling(5).mean()
                index_df['ma20'] = index_df['close'].rolling(20).mean()
                index_df['ma60'] = index_df['close'].rolling(60).mean()
                index_df['vol_ma5'] = index_df['volume'].rolling(5).mean()

                # وٹ€وœ¯هˆ†و‍گ
                current_data = index_df.iloc[-1]
                prev_data = index_df.iloc[-2]

                # ه‌‡ç؛؟ه¤ڑه¤´وژ’هˆ—هˆ¤و–­
                ma_condition = (current_data['ma5'] > current_data['ma20'] > current_data['ma60'])

                # ن»·و ¼ç«™هœ¨20و—¥ه‌‡ç؛؟ن»¥ن¸ٹ
                price_above_ma20 = current_data['close'] > current_data['ma20']

                # وˆگن؛¤é‡ڈé…چهگˆ
                volume_condition = current_data['volume'] > current_data['vol_ma5'] * 0.8

                # è¶‹هٹ؟ه¼؛ه؛¦
                trend_strength = self._calculate_trend_strength(index_df)

                is_main_uptrend = ma_condition and price_above_ma20 and trend_strength > 0.6

                market_analysis[index_name] = {
                    'is_main_uptrend': is_main_uptrend,
                    'trend_strength': trend_strength,
                    'current_close': current_data['close'],
                    'price_change_pct': ((current_data['close'] - prev_data['close']) / prev_data['close']) * 100,
                    'market_status': 'ن¸»هچ‡وµھ' if is_main_uptrend else 'éœ‡èچ،è°ƒو•´'
                }

            # ç»¼هگˆهˆ¤و–­
            if market_analysis:
                avg_trend_strength = np.mean([data['trend_strength'] for data in market_analysis.values()])
                uptrend_count = sum(1 for data in market_analysis.values() if data['is_main_uptrend'])
                overall_uptrend = uptrend_count >= len(market_analysis) * 0.5

                final_analysis = {
                    'overall_is_main_uptrend': overall_uptrend,
                    'overall_trend_strength': avg_trend_strength,
                    'detailed_analysis': market_analysis,
                    'market_status': 'ن¸»هچ‡وµھ' if overall_uptrend else 'éœ‡èچ،è°ƒو•´'
                }

                print(f"âœ… ه¤§ç›کهˆ†و‍گه®Œوˆگ: {final_analysis['market_status']}, ç»¼هگˆè¶‹هٹ؟ه¼؛ه؛¦: {avg_trend_strength:.2f}")
                return final_analysis

            return self._get_default_market_analysis()

        except Exception as e:
            print(f"â‌Œ ه¤§ç›کهˆ†و‍گé”™è¯¯: {e}")
            return self._get_default_market_analysis()

    def analyze_sector_resonance(self, stock_code):
        """
        هˆ†و‍گو‌؟ه‌—ه…±وŒ¯و•ˆه؛” - ه¢‍ه¼؛ç‰ˆè،Œن¸ڑهˆ†و‍گ
        """
        try:
            print(f"ًں”„ هˆ†و‍گو‌؟ه‌—ه…±وŒ¯و•ˆه؛”...")

            # èژ·هڈ–è‚،ç¥¨و‰€ه±‍è،Œن¸ڑه’Œو¦‚ه؟µ
            industry = "وœھçں¥"
            concepts = []

            try:
                stock_info = ak.stock_individual_info_em(symbol=stock_code)
                if not stock_info.empty and 'value' in stock_info.columns:
                    industry_row = stock_info[stock_info['item'] == 'è،Œن¸ڑ']
                    if not industry_row.empty:
                        industry = industry_row['value'].iloc[0]
            except:
                pass

            # çƒ­é—¨و‌؟ه‌—ه’Œو¦‚ه؟µوک ه°„
            hot_sectors = {
                'وœ؛ه™¨ن؛؛': {'momentum': 0.85, 'limit_up_stocks': 18, 'active': True,
                           'description': 'ن؛؛ه½¢وœ؛ه™¨ن؛؛م€په·¥ن¸ڑè‡ھهٹ¨هŒ–'},
                'هچٹه¯¼ن½“': {'momentum': 0.8, 'limit_up_stocks': 15, 'active': True, 'description': 'èٹ¯ç‰‡ه›½ن؛§و›؟ن»£'},
                'ن؛؛ه·¥و™؛èƒ½': {'momentum': 0.75, 'limit_up_stocks': 12, 'active': True, 'description': 'AIه¤§و¨،ه‍‹م€پç®—هٹ›'},
                'ن½ژç©؛ç»ڈوµژ': {'momentum': 0.7, 'limit_up_stocks': 10, 'active': True, 'description': 'و— ن؛؛وœ؛م€پeVTOL'},
                'و–°èƒ½و؛گ': {'momentum': 0.6, 'limit_up_stocks': 8, 'active': True, 'description': 'ه…‰ن¼ڈم€په‚¨èƒ½'},
                'هŒ»èچ¯': {'momentum': 0.5, 'limit_up_stocks': 5, 'active': False, 'description': 'هˆ›و–°èچ¯'}
            }

            # هˆ¤و–­ه½“ه‰چè‚،ç¥¨و‰€ه±‍çƒ­é—¨و‌؟ه‌—
            matched_sectors = []
            for sector, data in hot_sectors.items():
                if (sector in industry or
                        (stock_code == '600580' and sector in ['وœ؛ه™¨ن؛؛', 'ن½ژç©؛ç»ڈوµژ']) or  # هچ§é¾™ç”µé©±ç‰¹و®ٹه¤„çگ†
                        (stock_code == '300207' and sector in ['و–°èƒ½و؛گ'])):
                    matched_sectors.append({
                        'sector': sector,
                        'momentum': data['momentum'],
                        'limit_up_stocks': data['limit_up_stocks'],
                        'is_active': data['active'],
                        'description': data['description']
                    })

            # è®،ç®—ç»¼هگˆه…±وŒ¯هˆ†و•°
            if matched_sectors:
                resonance_score = np.mean([sector['momentum'] for sector in matched_sectors])
                is_sector_hot = any(sector['is_active'] for sector in matched_sectors)
                main_sector = max(matched_sectors, key=lambda x: x['momentum'])
            else:
                resonance_score = 0.5
                is_sector_hot = False
                main_sector = {'sector': 'ن¼ ç»ںè،Œن¸ڑ', 'momentum': 0.5, 'description': 'و— çƒ­é—¨و¦‚ه؟µ'}

            analysis = {
                'industry': industry,
                'matched_sectors': matched_sectors,
                'main_sector': main_sector,
                'is_sector_hot': is_sector_hot,
                'resonance_score': resonance_score,
                'sector_count': len(matched_sectors)
            }

            print(f"âœ… و‌؟ه‌—هˆ†و‍گه®Œوˆگ: {industry}, هŒ¹é…چ{len(matched_sectors)}ن¸ھçƒ­é—¨و‌؟ه‌—, ه…±وŒ¯هˆ†و•°: {resonance_score:.2f}")
            return analysis

        except Exception as e:
            print(f"â‌Œ و‌؟ه‌—هˆ†و‍گé”™è¯¯: {e}")
            return self._get_default_sector_analysis()

    def analyze_macro_factors(self):
        """
        هˆ†و‍گه®ڈè§‚ه› ç´  - ç»“هگˆه›½ه†…ه¤–و”؟ç­–
        """
        try:
            print(f"ًںŒچ هˆ†و‍گه®ڈè§‚ه› ç´ ...")

            # ç¾ژه›½é™چوپ¯ه‘¨وœںهˆ†و‍گ - هں؛ن؛ژوœ€و–°ن؟،وپ¯
            us_rate_analysis = {
                'current_rate': 4.25,  # èپ”é‚¦هں؛é‡‘هˆ©çژ‡ç›®و ‡هŒ؛é—´4.00%-4.25%:cite[3]
                'trend': 'é™چوپ¯ه‘¨وœں',
                'recent_cut': '2025ه¹´9وœˆé™چوپ¯25ن¸ھهں؛ç‚¹',
                'expected_cuts_2025': 2,  # ه¸‚هœ؛é¢„وœں2025ه¹´è؟کوœ‰ن¸¤و¬،é™چوپ¯:cite[7]
                'expected_cuts_2026': 2,
                'impact_on_emerging_markets': 'positive',
                'usd_index_support': 95.0,  # ç¾ژه…ƒوŒ‡و•°çں­وœںو”¯و’‘ن½چ:cite[7]
                'analysis': 'ç¾ژèپ”ه‚¨ه¼€هگ¯ه®½و‌¾ه‘¨وœںï¼Œهˆ©ه¥½ه…¨çگƒوµپهٹ¨و€§'
            }

            # ه›½ه†…و”؟ç­–ه› ç´  - هں؛ن؛ژوœ€و–°و”؟ç­–
            domestic_policy = {
                'monetary_policy': 'ç¨³هپ¥هپڈو‌¾',
                'fiscal_policy': 'ç§¯و‍پè´¢و”؟',
                'market_liquidity': 'هگˆçگ†ه……è£•',
                'industrial_policy': 'è®¾ه¤‡و›´و–°م€پن»¥و—§وچ¢و–°',  # ه¤§è§„و¨،è®¾ه¤‡و›´و–°و”؟ç­–:cite[5]
                'employment_policy': 'ç¨³ه°±ن¸ڑو”؟ç­–هٹ هٹ›',  # ه›½هٹ،é™¢ç¨³ه°±ن¸ڑو”؟ç­–:cite[8]
                'analysis': 'و”؟ç­–ç»„هگˆو‹³هڈ‘هٹ›ï¼Œç»ڈوµژç¨³ن¸­هگ‘ه¥½'
            }

            # è،Œن¸ڑو”؟ç­–و”¯وŒپ
            industry_policy = {
                'robot_policy': 'وœ؛ه™¨ن؛؛ن؛§ن¸ڑو”؟ç­–و”¯وŒپ',
                'chip_policy': 'ه›½ن؛§و›؟ن»£هٹ é€ںوژ¨è؟›',
                'AI_policy': 'ن؛؛ه·¥و™؛èƒ½هڈ‘ه±•è§„هˆ’',
                'low_altitude': 'ن½ژç©؛ç»ڈوµژهڈ‘ه±•è§„هˆ’'
            }

            macro_analysis = {
                'us_rate_cycle': us_rate_analysis,
                'domestic_policy': domestic_policy,
                'industry_policy': industry_policy,
                'global_liquidity_outlook': 'و”¹ه–„',
                'overall_macro_score': 0.75  # ه®ڈè§‚çژ¯ه¢ƒو•´ن½“هپڈç§¯و‍پ
            }

            print(
                f"âœ… ه®ڈè§‚هˆ†و‍گه®Œوˆگ: ç¾ژه›½{us_rate_analysis['trend']}, ه›½ه†…و”؟ç­–ç§¯و‍پ, ه®ڈè§‚è¯„هˆ†: {macro_analysis['overall_macro_score']:.2f}")
            return macro_analysis

        except Exception as e:
            print(f"â‌Œ ه®ڈè§‚هˆ†و‍گé”™è¯¯: {e}")
            return self._get_default_macro_analysis()

    def analyze_company_fundamentals(self, stock_code):
        """
        هˆ†و‍گه…¬هڈ¸هں؛وœ¬é‌¢ - é’ˆه¯¹ç‰¹ه®ڑè‚،ç¥¨
        """
        try:
            print(f"ًںڈ¢ هˆ†و‍گه…¬هڈ¸هں؛وœ¬é‌¢...")

            # هچ§é¾™ç”µé©±ç‰¹و®ٹهˆ†و‍گ
            if stock_code == '600580':
                fundamentals = {
                    'company_name': 'هچ§é¾™ç”µé©±',
                    'business_areas': ['ه·¥ن¸ڑç”µوœ؛', 'وœ؛ه™¨ن؛؛ه…³é”®éƒ¨ن»¶', 'èˆھç©؛ç”µوœ؛', 'و–°èƒ½و؛گو±½è½¦é©±هٹ¨'],
                    'recent_developments': [
                        'ن¸ژو™؛ه…ƒوœ؛ه™¨ن؛؛ه®‍çژ°هڈŒهگ‘وŒپè‚،ï¼Œوژ¨è؟›ه…·è؛«و™؛èƒ½وœ؛ه™¨ن؛؛وٹ€وœ¯ç ”هڈ‘:cite[5]',
                        'وˆگç«‹وµ™و±ںé¾™é£‍ç”µé©±ï¼Œن¸“و³¨èˆھç©؛ç”µوœ؛ن¸ڑهٹ،:cite[5]',
                        'هڈ‘ه¸ƒAIه¤–éھ¨éھ¼وœ؛ه™¨ن؛؛هڈٹçپµه·§و‰‹:cite[9]',
                        'ه¸ƒه±€é«کçˆ†هڈ‘ه…³èٹ‚و¨،ç»„م€پن¼؛وœچé©±هٹ¨ه™¨ç­‰ن؛؛ه½¢وœ؛ه™¨ن؛؛ه…³é”®éƒ¨ن»¶:cite[5]'
                    ],
                    'growth_drivers': [
                        'è®¾ه¤‡و›´و–°و”؟ç­–وژ¨هٹ¨ه·¥ن¸ڑç”µوœ؛éœ€و±‚:cite[5]',
                        'وœ؛ه™¨ن؛؛ن؛§ن¸ڑه؟«é€ںهڈ‘ه±•',
                        'ن½ژç©؛ç»ڈوµژو”؟ç­–و”¯وŒپ',
                        'ه‡؛وµ·وˆکç•¥هٹ é€ں'
                    ],
                    'risk_factors': [
                        'وœ؛ه™¨ن؛؛ن¸ڑهٹ،èگ¥و”¶هچ و¯”ن»…2.71%ï¼Œهچ و¯”è¾ƒن½ژ:cite[1]',
                        'ه·¥ن¸ڑéœ€و±‚و™¯و°”ه؛¦و³¢هٹ¨',
                        'هژںو–™ن»·و ¼و³¢هٹ¨é£ژé™©'
                    ],
                    'investment_rating': 'ç§¯و‍په…³و³¨',
                    'fundamental_score': 0.7
                }
            else:
                # ه…¶ن»–è‚،ç¥¨çڑ„هں؛ç،€هˆ†و‍گ
                fundamentals = {
                    'company_name': 'وœھçں¥',
                    'business_areas': [],
                    'recent_developments': [],
                    'growth_drivers': [],
                    'risk_factors': [],
                    'investment_rating': 'ن¸­و€§',
                    'fundamental_score': 0.5
                }

            print(f"âœ… هں؛وœ¬é‌¢هˆ†و‍گه®Œوˆگ: {fundamentals['company_name']}, è¯„هˆ†: {fundamentals['fundamental_score']:.2f}")
            return fundamentals

        except Exception as e:
            print(f"â‌Œ هں؛وœ¬é‌¢هˆ†و‍گé”™è¯¯: {e}")
            return self._get_default_fundamental_analysis()

    def _calculate_trend_strength(self, df):
        """è®،ç®—è¶‹هٹ؟ه¼؛ه؛¦"""
        if len(df) < 20:
            return 0.5

        ma_slope = (df['ma5'].iloc[-1] - df['ma5'].iloc[-20]) / df['ma5'].iloc[-20]
        price_slope = (df['close'].iloc[-1] - df['close'].iloc[-20]) / df['close'].iloc[-20]

        volume_trend = df['volume'].iloc[-5:].mean() / df['volume'].iloc[-10:-5].mean()

        strength = (ma_slope * 0.4 + price_slope * 0.4 + min(volume_trend - 1, 0.2) * 0.2)
        return max(0, min(1, strength * 10))

    def _get_default_market_analysis(self):
        return {
            'overall_is_main_uptrend': False,
            'overall_trend_strength': 0.5,
            'market_status': 'وœھçں¥',
            'detailed_analysis': {}
        }

    def _get_default_sector_analysis(self):
        return {
            'industry': 'وœھçں¥',
            'matched_sectors': [],
            'main_sector': {'sector': 'وœھçں¥', 'momentum': 0.5, 'description': ''},
            'is_sector_hot': False,
            'resonance_score': 0.5,
            'sector_count': 0
        }

    def _get_default_macro_analysis(self):
        return {
            'us_rate_cycle': {'trend': 'وœھçں¥', 'expected_cuts_2025': 0},
            'domestic_policy': {'monetary_policy': 'ن¸­و€§'},
            'overall_macro_score': 0.5
        }

    def _get_default_fundamental_analysis(self):
        return {
            'company_name': 'وœھçں¥',
            'business_areas': [],
            'recent_developments': [],
            'growth_drivers': [],
            'risk_factors': [],
            'investment_rating': 'ن¸­و€§',
            'fundamental_score': 0.5
        }


# ==================== ه¢‍ه¼؛é¢„وµ‹ه‡½و•° ====================
def enhance_prediction_with_market_factors(
        historical_df,
        prediction_df,
        stock_code,
        market_analyzer
):
    """
    ن½؟ç”¨ه¸‚هœ؛ه› ç´ ه¢‍ه¼؛é¢„وµ‹ç»“و‍œ - ه¤ڑç»´ه؛¦ç»¼هگˆهˆ†و‍گ
    """
    print("\nًںژ¯ ن½؟ç”¨ه¤ڑç»´ه؛¦ه¸‚هœ؛ه› ç´ ه¢‍ه¼؛é¢„وµ‹...")

    # èژ·هڈ–هگ„ç±»ه¸‚هœ؛هˆ†و‍گ
    market_analysis = market_analyzer.analyze_market_trend()
    sector_analysis = market_analyzer.analyze_sector_resonance(stock_code)
    macro_analysis = market_analyzer.analyze_macro_factors()
    fundamental_analysis = market_analyzer.analyze_company_fundamentals(stock_code)

    # è®،ç®—ç»¼هگˆè°ƒو•´ه› ه­گ
    adjustment_factor = calculate_enhanced_adjustment_factor(
        market_analysis, sector_analysis, macro_analysis, fundamental_analysis
    )

    print(f"ًں“ˆ ç»¼هگˆè°ƒو•´ه› ه­گ: {adjustment_factor:.4f}")

    # ه؛”ç”¨è°ƒو•´هˆ°é¢„وµ‹ç»“و‍œ
    enhanced_prediction = prediction_df.copy()

    # ه¯¹ن»·و ¼é¢„وµ‹è؟›è،Œè°ƒو•´
    price_columns = ['close', 'open', 'high', 'low']
    for col in price_columns:
        if col in enhanced_prediction.columns:
            # ن½؟ç”¨و›´و¸©ه’Œçڑ„è°ƒو•´ï¼Œéپ؟ه…چè؟‡ه؛¦ن¹گè§‚وˆ–و‚²è§‚
            adjusted_value = enhanced_prediction[col] * adjustment_factor
            # é™گهˆ¶هچ•و¬،è°ƒو•´ه¹…ه؛¦هœ¨آ±10%ن»¥ه†…
            change_ratio = adjusted_value / enhanced_prediction[col]
            if change_ratio.max() > 1.1:
                adjusted_value = enhanced_prediction[col] * 1.1
            elif change_ratio.min() < 0.9:
                adjusted_value = enhanced_prediction[col] * 0.9
            enhanced_prediction[col] = adjusted_value

    # ه¯¹وˆگن؛¤é‡ڈè؟›è،Œè°ƒو•´
    if 'volume' in enhanced_prediction.columns:
        volume_adjustment = 1 + (adjustment_factor - 1) * 0.3  # وˆگن؛¤é‡ڈè°ƒو•´و›´و¸©ه’Œ
        enhanced_prediction['volume'] = enhanced_prediction['volume'] * volume_adjustment

    return enhanced_prediction, {
        'market_analysis': market_analysis,
        'sector_analysis': sector_analysis,
        'macro_analysis': macro_analysis,
        'fundamental_analysis': fundamental_analysis,
        'adjustment_factor': adjustment_factor
    }


def calculate_enhanced_adjustment_factor(market_analysis, sector_analysis, macro_analysis, fundamental_analysis):
    """
    è®،ç®—هں؛ن؛ژه¤ڑç»´ه؛¦ه¸‚هœ؛ه› ç´ çڑ„è°ƒو•´ه› ه­گ - و›´ه¹³è،،çڑ„و–¹و³•
    """
    base_factor = 1.0
    factors_log = []

    # 1. ه¤§ç›کè¶‹هٹ؟ه½±ه“چ (و‌ƒé‡چ25%)
    if market_analysis['overall_is_main_uptrend']:
        trend_strength = market_analysis['overall_trend_strength']
        adjustment = 1 + trend_strength * 0.08  # é™چن½ژن¸»هچ‡وµھه½±ه“چه¹…ه؛¦
        base_factor *= adjustment
        factors_log.append(f"ه¤§ç›کن¸»هچ‡وµھ: +{trend_strength * 0.08:.3f}")
    else:
        trend_strength = market_analysis['overall_trend_strength']
        # éœ‡èچ،ه¸‚ن¸چن¸€ه®ڑو‚²è§‚ï¼Œهڈھوک¯ه¢‍ه¹…è¾ƒه°ڈ
        adjustment = 1 + (trend_strength - 0.5) * 0.04
        base_factor *= adjustment
        factors_log.append(f"ه¤§ç›کéœ‡èچ،: {(trend_strength - 0.5) * 0.04:+.3f}")

    # 2. و‌؟ه‌—ه…±وŒ¯ه½±ه“چ (و‌ƒé‡چ25%)
    resonance_score = sector_analysis['resonance_score']
    sector_count = sector_analysis['sector_count']

    if sector_analysis['is_sector_hot']:
        # çƒ­é—¨و‌؟ه‌—ن¸”وœ‰ه¤ڑن¸ھو¦‚ه؟µهڈ هٹ 
        sector_adjustment = 1 + resonance_score * 0.06 + min(sector_count * 0.01, 0.03)
        base_factor *= sector_adjustment
        factors_log.append(
            f"çƒ­é—¨و‌؟ه‌—({sector_count}ن¸ھ): +{resonance_score * 0.06 + min(sector_count * 0.01, 0.03):.3f}")
    else:
        # é‌‍çƒ­é—¨و‌؟ه‌—ن¹ںوœ‰هں؛ç،€و”¯و’‘
        base_factor *= (1 + (resonance_score - 0.5) * 0.02)
        factors_log.append(f"ن¸€èˆ¬و‌؟ه‌—: {(resonance_score - 0.5) * 0.02:+.3f}")

    # 3. ه®ڈè§‚ه› ç´ ه½±ه“چ (و‌ƒé‡چ20%)
    macro_score = macro_analysis['overall_macro_score']
    macro_adjustment = 1 + (macro_score - 0.5) * 0.06
    base_factor *= macro_adjustment
    factors_log.append(f"ه®ڈè§‚çژ¯ه¢ƒ: {(macro_score - 0.5) * 0.06:+.3f}")

    # 4. ç¾ژه›½é™چوپ¯ه‘¨وœںç‰¹و®ٹه½±ه“چ (و‌ƒé‡چ10%)
    us_rate_trend = macro_analysis['us_rate_cycle']['trend']
    if us_rate_trend == 'é™چوپ¯ه‘¨وœں':
        expected_cuts = macro_analysis['us_rate_cycle']['expected_cuts_2025']
        us_adjustment = 1 + expected_cuts * 0.015  # é™چن½ژهچ•و¬،é™چوپ¯ه½±ه“چ
        base_factor *= us_adjustment
        factors_log.append(f"ç¾ژه›½é™چوپ¯: +{expected_cuts * 0.015:.3f}")

    # 5. ه…¬هڈ¸هں؛وœ¬é‌¢ه½±ه“چ (و‌ƒé‡چ20%)
    fundamental_score = fundamental_analysis['fundamental_score']
    fundamental_adjustment = 1 + (fundamental_score - 0.5) * 0.08
    base_factor *= fundamental_adjustment
    factors_log.append(f"هں؛وœ¬é‌¢: {(fundamental_score - 0.5) * 0.08:+.3f}")

    # è¾“ه‡؛è°ƒو•´ه› ه­گè¯¦وƒ…
    print("ًں”چ è°ƒو•´ه› ه­گè¯¦وƒ…:")
    for log in factors_log:
        print(f"   {log}")

    # é™گهˆ¶è°ƒو•´ه¹…ه؛¦هœ¨و›´هگˆçگ†çڑ„èŒƒه›´ه†… (0.85 ~ 1.15)
    final_factor = max(0.85, min(1.15, base_factor))

    if final_factor != base_factor:
        print(f"âڑ ï¸ڈ  è°ƒو•´ه› ه­گن»ژ {base_factor:.3f} é™گهˆ¶هˆ° {final_factor:.3f}")

    return final_factor


def create_comprehensive_market_report(enhancement_info, output_dir, stock_code):
    """
    هˆ›ه»؛ç»¼هگˆه¸‚هœ؛هˆ†و‍گوٹ¥ه‘ٹ
    """
    report = {
        'timestamp': datetime.now().strftime('%Y-%m-%d %H:%M:%S'),
        'stock_code': stock_code,
        'market_analysis': enhancement_info['market_analysis'],
        'sector_analysis': enhancement_info['sector_analysis'],
        'macro_analysis': enhancement_info['macro_analysis'],
        'fundamental_analysis': enhancement_info['fundamental_analysis'],
        'adjustment_factor': enhancement_info['adjustment_factor'],
        'analysis_summary': generate_analysis_summary(enhancement_info)
    }

    # ن؟‌ه­کوٹ¥ه‘ٹ
    report_file = os.path.join(output_dir, f'{stock_code}_comprehensive_analysis_report.json')
    with open(report_file, 'w', encoding='utf-8') as f:
        json.dump(report, f, ensure_ascii=False, indent=2)

    print(f"ًں“‹ ç»¼هگˆهˆ†و‍گوٹ¥ه‘ٹه·²ن؟‌ه­ک: {report_file}")
    return report


def generate_analysis_summary(enhancement_info):
    """
    ç”ںوˆگهˆ†و‍گو€»ç»“
    """
    market = enhancement_info['market_analysis']
    sector = enhancement_info['sector_analysis']
    macro = enhancement_info['macro_analysis']
    fundamental = enhancement_info['fundamental_analysis']

    summary = {
        'overall_sentiment': 'ç§¯و‍پ' if enhancement_info['adjustment_factor'] > 1.0 else 'è°¨و…ژ',
        'key_drivers': [],
        'main_risks': [],
        'investment_suggestion': ''
    }

    # ه…³é”®é©±هٹ¨ه› ç´ 
    if market['overall_trend_strength'] > 0.6:
        summary['key_drivers'].append('ه¤§ç›کè¶‹هٹ؟هگ‘ه¥½')

    if sector['is_sector_hot']:
        summary['key_drivers'].append(f"çƒ­é—¨و‌؟ه‌—:{sector['main_sector']['sector']}")

    if macro['overall_macro_score'] > 0.7:
        summary['key_drivers'].append('ه®ڈè§‚çژ¯ه¢ƒوœ‰هˆ©')

    if fundamental['fundamental_score'] > 0.6:
        summary['key_drivers'].append('هں؛وœ¬é‌¢ç¨³هپ¥')

    # ن¸»è¦پé£ژé™©
    if market['overall_trend_strength'] < 0.4:
        summary['main_risks'].append('ه¤§ç›کè¶‹هٹ؟هپڈه¼±')

    if not sector['is_sector_hot']:
        summary['main_risks'].append('é‌‍çƒ­é—¨و‌؟ه‌—')

    if len(summary['key_drivers']) > len(summary['main_risks']):
        summary['investment_suggestion'] = 'هڈ¯è€ƒè™‘é€¢ن½ژه…³و³¨'
    else:
        summary['investment_suggestion'] = 'ه»؛è®®è°¨و…ژو“چن½œ'

    return summary


# ==================== ه¢‍ه¼؛هڈ¯è§†هŒ–ه‡½و•° ====================
def plot_comprehensive_prediction(
        historical_df,
        prediction_df,
        future_dates,
        stock_code,
        stock_name,
        output_dir,
        enhancement_info=None
):
    """
    ç»کهˆ¶ç»¼هگˆé¢„وµ‹ه›¾è،¨ - هŒ…هگ«و›´ه¤ڑه¸‚هœ؛هˆ†و‍گن؟،وپ¯
    """
    ensure_output_directory(output_dir)

    # è®¾ç½®é…چè‰²
    colors = {
        'historical': '#1f77b4',
        'prediction': '#ff7f0e',
        'enhanced': '#2ca02c',
        'background': '#f8f9fa',
        'grid': '#e9ecef',
        'positive': '#2ecc71',
        'negative': '#e74c3c',
        'neutral': '#95a5a6'
    }

    # هˆ›ه»؛ç»¼هگˆه›¾è،¨
    fig = plt.figure(figsize=(18, 14))
    gs = plt.GridSpec(4, 3, figure=fig, height_ratios=[2, 1, 1, 1])

    # 1. ن¸»ن»·و ¼ه›¾è،¨
    ax1 = fig.add_subplot(gs[0, :])
    ax1.set_facecolor(colors['background'])

    # 2. وˆگن؛¤é‡ڈه›¾è،¨
    ax2 = fig.add_subplot(gs[1, :])
    ax2.set_facecolor(colors['background'])

    # 3. ه¸‚هœ؛هˆ†و‍گه›¾è،¨
    ax3 = fig.add_subplot(gs[2, 0])
    ax3.set_facecolor(colors['background'])

    ax4 = fig.add_subplot(gs[2, 1])
    ax4.set_facecolor(colors['background'])

    ax5 = fig.add_subplot(gs[2, 2])
    ax5.set_facecolor(colors['background'])

    # 4. ه› ç´ هˆ†و‍گه›¾è،¨
    ax6 = fig.add_subplot(gs[3, :])
    ax6.set_facecolor(colors['background'])

    # è®¾ç½®èƒŒو™¯è‰²
    fig.patch.set_facecolor('white')

    # 1. ن»·و ¼ه›¾è،¨
    historical_prices = historical_df.set_index('timestamps')['close']
    prediction_prices = prediction_df.set_index(pd.DatetimeIndex(future_dates))['close']

    # èژ·هڈ–ه½“ه‰چوœ€و–°ن»·و ¼
    current_price = historical_prices.iloc[-1]

    # و™؛èƒ½Yè½´èŒƒه›´è®،ç®—
    all_prices = pd.concat([historical_prices, prediction_prices])
    data_min = all_prices.min()
    data_max = all_prices.max()

    price_range = data_max - data_min
    y_margin = price_range * 0.15

    y_min = max(0, data_min - y_margin)
    y_max = data_max + y_margin

    # è®¾ç½®Yè½´هˆ»ه؛¦
    y_interval = calculate_optimal_interval(y_min, y_max)
    y_ticks = np.arange(round(y_min / y_interval) * y_interval,
                        round(y_max / y_interval) * y_interval + y_interval,
                        y_interval)

    # ç»کهˆ¶هژ†هڈ²ن»·و ¼
    ax1.plot(historical_prices.index, historical_prices.values,
             color=colors['historical'], linewidth=2, label='هژ†هڈ²ن»·و ¼')

    # ç»کهˆ¶é¢„وµ‹ن»·و ¼
    if len(prediction_prices) > 0:
        # è؟‍وژ¥ç‚¹
        last_hist_date = historical_prices.index[-1]
        last_hist_price = historical_prices.iloc[-1]
        first_pred_date = prediction_prices.index[0]

        # ç»کهˆ¶è؟‍وژ¥ç؛؟
        ax1.plot([last_hist_date, first_pred_date],
                 [last_hist_price, prediction_prices.iloc[0]],
                 color=colors['prediction'], linewidth=2.5, linestyle='-')

        # ç»کهˆ¶é¢„وµ‹ç؛؟
        ax1.plot(prediction_prices.index, prediction_prices.values,
                 color=colors['prediction'], linewidth=2.5, label='هں؛ç،€é¢„وµ‹')

        # ç»کهˆ¶ه¢‍ه¼؛é¢„وµ‹ç؛؟
        if enhancement_info and 'enhanced_prediction' in enhancement_info:
            enhanced_prices = enhancement_info['enhanced_prediction'].set_index(pd.DatetimeIndex(future_dates))['close']
            ax1.plot(enhanced_prices.index, enhanced_prices.values,
                     color=colors['enhanced'], linewidth=2.5, linestyle='--', label='ه¢‍ه¼؛é¢„وµ‹')

        # و ‡è®°é¢„وµ‹èµ·ç‚¹
        ax1.axvline(x=last_hist_date, color='red', linestyle='--', alpha=0.7, linewidth=1)
        ax1.annotate('é¢„وµ‹èµ·ç‚¹', xy=(last_hist_date, last_hist_price),
                     xytext=(10, 10), textcoords='offset points',
                     fontsize=10, fontweight='bold',
                     bbox=dict(boxstyle='round,pad=0.3', facecolor='white', alpha=0.8))

    # è®¾ç½®Yè½´èŒƒه›´ه’Œهˆ»ه؛¦
    ax1.set_ylim(y_min, y_max)
    ax1.set_yticks(y_ticks)

    ax1.set_ylabel('و”¶ç›کن»· (ه…ƒ)', fontsize=12, fontweight='bold')
    ax1.legend(loc='upper left', fontsize=11)
    ax1.grid(True, color=colors['grid'], alpha=0.7)

    title = f'{stock_name}({stock_code}) - ç»¼هگˆه› ç´ ن»·و ¼é¢„وµ‹\nه½“ه‰چن»·: {current_price:.2f}ه…ƒ | ه¢‍ه¼؛ه› ه­گ: {enhancement_info["adjustment_factor"]:.3f}' if enhancement_info else f'{stock_name}({stock_code}) - ن»·و ¼é¢„وµ‹\nه½“ه‰چن»·: {current_price:.2f}ه…ƒ'
    ax1.set_title(title, fontsize=14, fontweight='bold', pad=20)

    # è®¾ç½®xè½´و ¼ه¼ڈ
    ax1.xaxis.set_major_formatter(plt.matplotlib.dates.DateFormatter('%Y-%m-%d'))
    plt.setp(ax1.xaxis.get_majorticklabels(), rotation=45)

    # 2. وˆگن؛¤é‡ڈه›¾è،¨
    historical_volume = historical_df.set_index('timestamps')['volume']
    prediction_volume = prediction_df.set_index(pd.DatetimeIndex(future_dates))['volume']

    # è®،ç®—ç›¸ه¯¹وˆگن؛¤é‡ڈï¼ˆو ‡ه‡†هŒ–ï¼‰
    hist_volume_norm = historical_volume / historical_volume.max()
    if len(prediction_volume) > 0:
        pred_volume_norm = prediction_volume / historical_volume.max()

    # ç»کهˆ¶هژ†هڈ²وˆگن؛¤é‡ڈ
    ax2.bar(historical_volume.index, hist_volume_norm.values,
            alpha=0.6, color=colors['historical'], label='هژ†هڈ²وˆگن؛¤é‡ڈ')

    # ç»کهˆ¶é¢„وµ‹وˆگن؛¤é‡ڈ
    if len(prediction_volume) > 0:
        ax2.bar(prediction_volume.index, pred_volume_norm.values,
                alpha=0.6, color=colors['prediction'], label='é¢„وµ‹وˆگن؛¤é‡ڈ')

    ax2.set_ylabel('ç›¸ه¯¹وˆگن؛¤é‡ڈ', fontsize=12, fontweight='bold')
    ax2.legend(loc='upper left', fontsize=11)
    ax2.grid(True, color=colors['grid'], alpha=0.7)
    ax2.set_ylim(0, 1.2)

    # è®¾ç½®xè½´و ¼ه¼ڈ
    ax2.xaxis.set_major_formatter(plt.matplotlib.dates.DateFormatter('%Y-%m-%d'))
    plt.setp(ax2.xaxis.get_majorticklabels(), rotation=45)

    # 3. ه¸‚هœ؛هˆ†و‍گه­گه›¾
    if enhancement_info:
        # ه› ç´ و‌ƒé‡چé¥¼ه›¾
        factors = ['ه¤§ç›کè¶‹هٹ؟', 'و‌؟ه‌—ه…±وŒ¯', 'ه®ڈè§‚çژ¯ه¢ƒ', 'ç¾ژه›½é™چوپ¯', 'هں؛وœ¬é‌¢']
        weights = [25, 25, 20, 10, 20]
        colors_pie = [colors['historical'], colors['prediction'], colors['enhanced'], '#f39c12', '#9b59b6']

        ax3.pie(weights, labels=factors, autopct='%1.0f%%', colors=colors_pie, startangle=90)
        ax3.set_title('ه› ç´ و‌ƒé‡چهˆ†é…چ', fontweight='bold', fontsize=11)

        # ه› ç´ è¯„هˆ†وں±çٹ¶ه›¾
        scores = [
            enhancement_info['market_analysis']['overall_trend_strength'],
            enhancement_info['sector_analysis']['resonance_score'],
            enhancement_info['macro_analysis']['overall_macro_score'],
            0.7 if enhancement_info['macro_analysis']['us_rate_cycle']['trend'] == 'é™چوپ¯ه‘¨وœں' else 0.3,
            enhancement_info['fundamental_analysis']['fundamental_score']
        ]

        x_pos = np.arange(len(factors))
        bars = ax4.bar(x_pos, scores, color=colors_pie, alpha=0.7)
        ax4.set_xticks(x_pos)
        ax4.set_xticklabels(factors, rotation=45, fontsize=9)
        ax4.set_ylim(0, 1)
        ax4.set_ylabel('è¯„هˆ†', fontsize=10)
        ax4.set_title('هگ„ه› ç´ ه½“ه‰چè¯„هˆ†', fontweight='bold', fontsize=11)
        ax4.grid(True, alpha=0.3)

        # هœ¨وں±çٹ¶ه›¾ن¸ٹوک¾ç¤؛و•°ه€¼
        for i, bar in enumerate(bars):
            height = bar.get_height()
            ax4.text(bar.get_x() + bar.get_width() / 2., height + 0.01,
                     f'{height:.2f}', ha='center', va='bottom', fontsize=8)

        # ه¸‚هœ؛çٹ¶و€پو€»ç»“
        market_status = enhancement_info['market_analysis']['market_status']
        sector_status = "çƒ­é—¨" if enhancement_info['sector_analysis']['is_sector_hot'] else "ن¸€èˆ¬"
        macro_status = "وœ‰هˆ©" if enhancement_info['macro_analysis']['overall_macro_score'] > 0.6 else "ن¸چهˆ©"

        summary_text = f"""ه¸‚هœ؛çٹ¶و€پو€»ç»“:

ه¤§ç›کè¶‹هٹ؟: {market_status}
و‌؟ه‌—çƒ­ه؛¦: {sector_status}
ه®ڈè§‚çژ¯ه¢ƒ: {macro_status}
ç¾ژه›½هˆ©çژ‡: {enhancement_info['macro_analysis']['us_rate_cycle']['trend']}
ç»¼هگˆè¯„هˆ†: {enhancement_info['adjustment_factor']:.3f}

وٹ•èµ„ه»؛è®®: {enhancement_info['fundamental_analysis']['investment_rating']}"""

        ax5.text(0.1, 0.9, summary_text, transform=ax5.transAxes, fontsize=10,
                 verticalalignment='top', linespacing=1.5)
        ax5.set_title('ه¸‚هœ؛çٹ¶و€پو€»ç»“', fontweight='bold', fontsize=11)
        ax5.set_xticks([])
        ax5.set_yticks([])
        ax5.spines['top'].set_visible(False)
        ax5.spines['right'].set_visible(False)
        ax5.spines['bottom'].set_visible(False)
        ax5.spines['left'].set_visible(False)

        # 4. è¯¦ç»†ه› ç´ هˆ†و‍گ
        if 'analysis_summary' in enhancement_info:
            summary = enhancement_info['analysis_summary']
            drivers_text = "\n".join([f"â€¢ {driver}" for driver in summary['key_drivers']]) if summary[
                'key_drivers'] else "â€¢ وڑ‚و— وکژوک¾é©±هٹ¨"
            risks_text = "\n".join([f"â€¢ {risk}" for risk in summary['main_risks']]) if summary[
                'main_risks'] else "â€¢ é£ژé™©هڈ¯وژ§"

            detail_text = f"""ه…³é”®é©±هٹ¨ه› ç´ :
{drivers_text}

ن¸»è¦پé£ژé™©وڈگç¤؛:
{risks_text}

و€»ن½“وƒ…ç»ھ: {summary['overall_sentiment']}
ه»؛è®®: {summary['investment_suggestion']}"""

            ax6.text(0.02, 0.95, detail_text, transform=ax6.transAxes, fontsize=9,
                     verticalalignment='top', linespacing=1.3)
            ax6.set_title('è¯¦ç»†ه› ç´ هˆ†و‍گ', fontweight='bold', fontsize=11)
            ax6.set_xticks([])
            ax6.set_yticks([])
            ax6.spines['top'].set_visible(False)
            ax6.spines['right'].set_visible(False)
            ax6.spines['bottom'].set_visible(False)
            ax6.spines['left'].set_visible(False)

    plt.tight_layout()

    # ن؟‌ه­که›¾ç‰‡
    chart_filename = os.path.join(output_dir, f'{stock_code}_comprehensive_prediction.png')
    plt.savefig(chart_filename, dpi=300, bbox_inches='tight', facecolor='white')
    print(f"ًں“ٹ ç»¼هگˆé¢„وµ‹ه›¾è،¨ه·²ن؟‌ه­ک: {chart_filename}")

    plt.show()

    return historical_prices, prediction_prices


# ==================== ن¸»é¢„وµ‹ه‡½و•° ====================
def run_comprehensive_kronos_prediction(stock_code, stock_name, data_dir, pred_days, output_dir, history_years=1):
    """
    è؟گè،Œç»¼هگˆç‰ˆKronosو¨،ه‍‹é¢„وµ‹وµپç¨‹
    """
    print(f"\nًںژ¯ ه¼€ه§‹ {stock_name}({stock_code}) ç»¼هگˆç‰ˆKronosو¨،ه‍‹ن»·و ¼é¢„وµ‹")
    print("=" * 60)

    # هˆ‌ه§‹هŒ–ه¢‍ه¼؛ç‰ˆه¸‚هœ؛هˆ†و‍گه™¨
    market_analyzer = EnhancedMarketFactorAnalyzer()

    try:
        # 1. èژ·هڈ–و•°وچ®
        print("\nو­¥éھ¤1: èژ·هڈ–è‚،ç¥¨و•°وچ®...")
        success, csv_file_path = get_stock_data(stock_code, data_dir)
        if not success:
            print("â‌Œ و— و³•èژ·هڈ–è‚،ç¥¨و•°وچ®ï¼Œé¢„وµ‹ç»ˆو­¢")
            return

        # 2. هٹ è½½و¨،ه‍‹ه’Œهˆ†è¯چه™¨
        print("\nو­¥éھ¤2: هٹ è½½Kronosو¨،ه‍‹ه’Œهˆ†è¯چه™¨...")
        try:
            tokenizer = KronosTokenizer.from_pretrained("NeoQuasar/Kronos-Tokenizer-base")
            model = Kronos.from_pretrained("NeoQuasar/Kronos-base")
            print("âœ… و¨،ه‍‹هٹ è½½ه®Œوˆگ - ن½؟ç”¨Kronos-baseو¨،ه‍‹")
        except Exception as e:
            print(f"â‌Œ و¨،ه‍‹هٹ è½½ه¤±è´¥: {e}")
            print("âڑ ï¸ڈ é¢„وµ‹هٹںèƒ½ن¸چهڈ¯ç”¨ï¼Œè¯·و£€وں¥و¨،ه‍‹ه®‰è£…")
            return

        # 3. ه®‍ن¾‹هŒ–é¢„وµ‹ه™¨
        print("و­¥éھ¤3: هˆ‌ه§‹هŒ–é¢„وµ‹ه™¨...")
        predictor = KronosPredictor(model, tokenizer, device="cuda:0", max_context=512)
        print("âœ… é¢„وµ‹ه™¨هˆ‌ه§‹هŒ–ه®Œوˆگ")

        # 4. ه‡†ه¤‡و•°وچ®
        print("و­¥éھ¤4: ه‡†ه¤‡è‚،ç¥¨و•°وچ®...")
        df = prepare_stock_data(csv_file_path, stock_code, history_years)

        # 5. è®،ç®—é¢„وµ‹هڈ‚و•°
        print("و­¥éھ¤5: è®،ç®—é¢„وµ‹هڈ‚و•°...")
        lookback, pred_len = calculate_prediction_parameters(df, target_days=pred_days)

        if pred_len <= 0:
            print("â‌Œ و•°وچ®é‡ڈن¸چè¶³ï¼Œو— و³•è؟›è،Œé¢„وµ‹")
            return

        print(f"âœ… وœ€ç»ˆهڈ‚و•° - ه›‍çœ‹وœں: {lookback}, é¢„وµ‹وœں: {pred_len}")

        # 6. ه‡†ه¤‡è¾“ه…¥و•°وچ®
        print("و­¥éھ¤6: ه‡†ه¤‡è¾“ه…¥و•°وچ®...")
        x_df = df.loc[-lookback:, ['open', 'high', 'low', 'close', 'volume', 'amount']].reset_index(drop=True)
        x_timestamp = df.loc[-lookback:, 'timestamps'].reset_index(drop=True)

        # ç”ںوˆگوœھو‌¥و—¥وœں
        last_historical_date = df['timestamps'].iloc[-1]
        future_dates = generate_future_dates(last_historical_date, pred_len)

        print(f"è¾“ه…¥و•°وچ®ه½¢çٹ¶: {x_df.shape}")
        print(f"هژ†هڈ²و•°وچ®و—¶é—´èŒƒه›´: {x_timestamp.iloc[0]} هˆ° {x_timestamp.iloc[-1]}")
        print(f"é¢„وµ‹و—¶é—´èŒƒه›´: {future_dates[0]} هˆ° {future_dates[-1]}")

        # 7. و‰§è،Œهں؛ç،€é¢„وµ‹
        print("و­¥éھ¤7: و‰§è،Œهں؛ç،€ن»·و ¼é¢„وµ‹...")
        pred_df = predictor.predict(
            df=x_df,
            x_timestamp=x_timestamp,
            y_timestamp=pd.Series(future_dates),
            pred_len=pred_len,
            T=1.0,
            top_p=0.9,
            sample_count=1,
            verbose=True
        )

        print("âœ… هں؛ç،€é¢„وµ‹ه®Œوˆگ")
        print("é¢„وµ‹و•°وچ®ه‰چ5è،Œ:")
        print(pred_df.head())

        # 8. ن½؟ç”¨ه¤ڑç»´ه؛¦ه¸‚هœ؛ه› ç´ ه¢‍ه¼؛é¢„وµ‹
        print("و­¥éھ¤8: ه؛”ç”¨ه¤ڑç»´ه؛¦ه¸‚هœ؛ه› ç´ ه¢‍ه¼؛é¢„وµ‹...")
        enhanced_pred_df, enhancement_info = enhance_prediction_with_market_factors(
            df.loc[-lookback:].reset_index(drop=True),
            pred_df,
            stock_code,
            market_analyzer
        )

        # ه°†ه¢‍ه¼؛é¢„وµ‹ç»“و‍œو·»هٹ هˆ°ن؟،وپ¯ن¸­
        enhancement_info['enhanced_prediction'] = enhanced_pred_df

        # 9. هˆ›ه»؛ç»¼هگˆه¸‚هœ؛هˆ†و‍گوٹ¥ه‘ٹ
        market_report = create_comprehensive_market_report(enhancement_info, output_dir, stock_code)

        # 10. هڈ¯è§†هŒ–ç»“و‍œ
        print("و­¥éھ¤9: ç”ںوˆگç»¼هگˆç‰ˆهڈ¯è§†هŒ–ه›¾è،¨...")
        historical_df = df.loc[-lookback:].reset_index(drop=True)
        hist_prices, base_pred_prices = plot_comprehensive_prediction(
            historical_df, pred_df, future_dates, stock_code, stock_name, output_dir, enhancement_info
        )

        # 11. ç”ںوˆگç»¼هگˆé¢„وµ‹وٹ¥ه‘ٹ
        print("و­¥éھ¤10: ç”ںوˆگç»¼هگˆé¢„وµ‹وٹ¥ه‘ٹ...")
        if len(enhanced_pred_df) > 0:
            current_price = hist_prices.iloc[-1]
            base_predicted_price = base_pred_prices.iloc[-1] if len(base_pred_prices) > 0 else current_price
            enhanced_predicted_price = enhanced_pred_df.set_index(pd.DatetimeIndex(future_dates))['close'].iloc[-1]

            base_change_pct = (base_predicted_price / current_price - 1) * 100
            enhanced_change_pct = (enhanced_predicted_price / current_price - 1) * 100

            print(f"\nًں“ˆ ç»¼هگˆç‰ˆKronosو¨،ه‍‹é¢„وµ‹وٹ¥ه‘ٹ")
            print("=" * 70)
            print(f"è‚،ç¥¨: {stock_name}({stock_code})")
            print(f"ه½“ه‰چن»·و ¼: {current_price:.2f} ه…ƒ")
            print(f"هں؛ç،€é¢„وµ‹ن»·و ¼: {base_predicted_price:.2f} ه…ƒ ({base_change_pct:+.2f}%)")
            print(f"ه¢‍ه¼؛é¢„وµ‹ن»·و ¼: {enhanced_predicted_price:.2f} ه…ƒ ({enhanced_change_pct:+.2f}%)")
            print(f"ه¸‚هœ؛ه› ç´ è°ƒو•´ه› ه­گ: {enhancement_info['adjustment_factor']:.4f}")
            print(f"ه¤§ç›کçٹ¶و€پ: {enhancement_info['market_analysis']['market_status']}")
            print(
                f"و‌؟ه‌—ه…±وŒ¯: {enhancement_info['sector_analysis']['main_sector']['sector']} (هˆ†و•°: {enhancement_info['sector_analysis']['resonance_score']:.2f})")
            print(f"ه®ڈè§‚çژ¯ه¢ƒ: ç¾ژه›½{enhancement_info['macro_analysis']['us_rate_cycle']['trend']}")
            print(f"ه…¬هڈ¸è¯„ç؛§: {enhancement_info['fundamental_analysis']['investment_rating']}")
            print(f"é¢„وµ‹وœںé—´: {pred_len} ن¸ھن؛¤وک“و—¥")

            # è¾“ه‡؛ه…³é”®ه› ç´ 
            print(f"\nًں”‘ ه…³é”®ه½±ه“چه› ç´ :")
            for driver in enhancement_info['analysis_summary']['key_drivers']:
                print(f"  âœ… {driver}")
            for risk in enhancement_info['analysis_summary']['main_risks']:
                print(f"  âڑ ï¸ڈ  {risk}")
            print(f"  ًں’، وٹ•èµ„ه»؛è®®: {enhancement_info['analysis_summary']['investment_suggestion']}")

            # ن؟‌ه­کè¯¦ç»†é¢„وµ‹و•°وچ®
            prediction_details = pd.DataFrame({
                'و—¥وœں': future_dates,
                'هں؛ç،€é¢„وµ‹و”¶ç›کن»·': base_pred_prices.values if len(base_pred_prices) > 0 else [current_price] * len(
                    future_dates),
                'ه¢‍ه¼؛é¢„وµ‹و”¶ç›کن»·': enhanced_pred_df['close'].values,
                'é¢„وµ‹وˆگن؛¤é‡ڈ': enhanced_pred_df['volume'].values
            })

            prediction_file = os.path.join(output_dir, f'{stock_code}_comprehensive_predictions.csv')
            prediction_details.to_csv(prediction_file, index=False, encoding='utf-8-sig')
            print(f"ًں’¾ è¯¦ç»†é¢„وµ‹و•°وچ®ه·²ن؟‌ه­ک: {prediction_file}")

        print(f"\nًںژ‰ {stock_name}({stock_code}) ç»¼هگˆç‰ˆKronosو¨،ه‍‹é¢„وµ‹ه®Œوˆگ!")

    except Exception as e:
        print(f"â‌Œ é¢„وµ‹è؟‡ç¨‹ن¸­ه‡؛çژ°é”™è¯¯: {e}")
        import traceback
        traceback.print_exc()


# ==================== ن¸»ه‡½و•° ====================
def main():
    """
    ن¸»ه‡½و•°ï¼ڑç»¼هگˆç‰ˆKronosو¨،ه‍‹è‚،ç¥¨é¢„وµ‹ç³»ç»ں
    """
    # ==================== é…چç½®هڈ‚و•° ====================
    STOCK_CONFIG = {
        "stock_code": "603288",
        "stock_name": "وµ·ه¤©ه‘³ن¸ڑ",
        "data_dir": r"D:\lianghuajiaoyi\Kronos\examples\data",
        "pred_days": 60,
        "output_dir": r"D:\lianghuajiaoyi\Kronos\examples\yuce",
        "history_years": 1
    }

    print("ًں¤– ç»¼هگˆç‰ˆKronosو¨،ه‍‹è‚،ç¥¨ن»·و ¼é¢„وµ‹ç³»ç»ں")
    print("=" * 50)
    print("ًں“ٹ و–°ه¢‍هٹںèƒ½: ه¤ڑç»´ه؛¦ه¸‚هœ؛ه› ç´ هˆ†و‍گ")
    print("ًںژ¯ هŒ…هگ«: ه¤§ç›کè¶‹هٹ؟ + و‌؟ه‌—ه…±وŒ¯ + ه®ڈè§‚و”؟ç­– + ه…¬هڈ¸هں؛وœ¬é‌¢")
    print("ًںڑ€ ن½؟ç”¨و¨،ه‍‹: Kronos-base (و›´é€‚هگˆ3070Tiوک¾هچ،)")
    print(f"ه½“ه‰چé¢„وµ‹è‚،ç¥¨: {STOCK_CONFIG['stock_name']}({STOCK_CONFIG['stock_code']})")
    print(f"é¢„وµ‹ه¤©و•°: {STOCK_CONFIG['pred_days']} ه¤©")
    print(f"è¾“ه‡؛ç›®ه½•: {STOCK_CONFIG['output_dir']}")
    print()

    # è؟گè،Œç»¼هگˆç‰ˆKronosو¨،ه‍‹é¢„وµ‹وµپç¨‹
    run_comprehensive_kronos_prediction(**STOCK_CONFIG)

    print(f"\nًں’، وڈگç¤؛ï¼ڑç»¼هگˆç‰ˆو¨،ه‍‹ه·²و•´هگˆه¤ڑç»´ه؛¦ه¸‚هœ؛çژ¯ه¢ƒهˆ†و‍گه› ه­گ")


if __name__ == "__main__":
    main()

========== Kronos-master\examples\prediction_new_GUI.py ==========
import pandas as pd
import matplotlib.pyplot as plt
import numpy as np
import sys
import os
from datetime import datetime, timedelta
import warnings
import requests
import json
import time
import random
import akshare as ak
from typing import Dict, List, Tuple, Optional
import tkinter as tk
from tkinter import ttk, messagebox, filedialog
import threading
from matplotlib.backends.backend_tkagg import FigureCanvasTkAgg
import matplotlib.dates as mdates
import matplotlib.ticker as ticker

warnings.filterwarnings('ignore')

# و·»هٹ é،¹ç›®è·¯ه¾„ن»¥ن¾؟ه¯¼ه…¥è‡ھه®ڑن¹‰و¨،ه‌—
sys.path.append("../")
try:
    from model import Kronos, KronosTokenizer, KronosPredictor
except ImportError:
    print("âڑ ï¸ڈ و— و³•ه¯¼ه…¥Kronosو¨،ه‍‹ï¼Œé¢„وµ‹هٹںèƒ½ه°†ن¸چهڈ¯ç”¨")

# è®¾ç½®ن¸­و–‡ه­—ن½“
plt.rcParams['font.sans-serif'] = ['SimHei']  # ç”¨و‌¥و­£ه¸¸وک¾ç¤؛ن¸­و–‡و ‡ç­¾
plt.rcParams['axes.unicode_minus'] = False  # ç”¨و‌¥و­£ه¸¸وک¾ç¤؛è´ںهڈ·


class StockPredictorGUI:
    """è‚،ç¥¨é¢„وµ‹ه›¾ه½¢ç•Œé‌¢"""

    def __init__(self, root):
        self.root = root
        self.root.title("Kronosè‚،ç¥¨é¢„وµ‹ç³»ç»ں")
        self.root.geometry("800x600")
        self.root.configure(bg='#f0f0f0')

        # هˆ‌ه§‹هŒ–ه¸‚هœ؛هˆ†و‍گه™¨
        self.market_analyzer = EnhancedMarketFactorAnalyzer()

        # هˆ›ه»؛ç•Œé‌¢
        self.create_widgets()

        # é»کè®¤é…چç½®
        self.default_config = {
            "stock_code": "600580",
            "stock_name": "هچ§é¾™ç”µé©±",
            "data_dir": r"D:\lianghuajiaoyi\Kronos\examples\data",
            "output_dir": r"D:\lianghuajiaoyi\Kronos\examples\yuce",
            "pred_days": 60,
            "history_years": 1
        }

    def create_widgets(self):
        """هˆ›ه»؛ç•Œé‌¢ç»„ن»¶"""
        # ن¸»و ‡é¢ک
        title_label = tk.Label(
            self.root,
            text="ًں¤– Kronosè‚،ç¥¨é¢„وµ‹ç³»ç»ں",
            font=("Arial", 16, "bold"),
            bg='#f0f0f0',
            fg='#2c3e50'
        )
        title_label.pack(pady=10)

        # è¯´وکژو ‡ç­¾
        desc_label = tk.Label(
            self.root,
            text="هں؛ن؛ژKronosو¨،ه‍‹çڑ„ه¤ڑç»´ه؛¦è‚،ç¥¨ن»·و ¼é¢„وµ‹ç³»ç»ں",
            font=("Arial", 10),
            bg='#f0f0f0',
            fg='#7f8c8d'
        )
        desc_label.pack(pady=5)

        # هˆ›ه»؛ن¸»و،†و‍¶
        main_frame = tk.Frame(self.root, bg='#f0f0f0')
        main_frame.pack(fill=tk.BOTH, expand=True, padx=20, pady=10)

        # è¾“ه…¥و،†و‍¶
        input_frame = tk.LabelFrame(main_frame, text="è‚،ç¥¨هڈ‚و•°è®¾ç½®", font=("Arial", 11, "bold"),
                                    bg='#f0f0f0', fg='#2c3e50')
        input_frame.pack(fill=tk.X, pady=10)

        # è‚،ç¥¨ن»£ç پè¾“ه…¥
        tk.Label(input_frame, text="è‚،ç¥¨ن»£ç پ:", bg='#f0f0f0', font=("Arial", 10)).grid(row=0, column=0, sticky=tk.W,
                                                                                       padx=5, pady=5)
        self.stock_code_var = tk.StringVar(value="600580")
        stock_code_entry = tk.Entry(input_frame, textvariable=self.stock_code_var, font=("Arial", 10), width=15)
        stock_code_entry.grid(row=0, column=1, padx=5, pady=5)

        # è‚،ç¥¨هگچç§°è¾“ه…¥
        tk.Label(input_frame, text="è‚،ç¥¨هگچç§°:", bg='#f0f0f0', font=("Arial", 10)).grid(row=0, column=2, sticky=tk.W,
                                                                                       padx=5, pady=5)
        self.stock_name_var = tk.StringVar(value="هچ§é¾™ç”µé©±")
        stock_name_entry = tk.Entry(input_frame, textvariable=self.stock_name_var, font=("Arial", 10), width=15)
        stock_name_entry.grid(row=0, column=3, padx=5, pady=5)

        # é¢„وµ‹ه¤©و•°
        tk.Label(input_frame, text="é¢„وµ‹ه¤©و•°:", bg='#f0f0f0', font=("Arial", 10)).grid(row=1, column=0, sticky=tk.W,
                                                                                       padx=5, pady=5)
        self.pred_days_var = tk.StringVar(value="60")
        pred_days_entry = tk.Entry(input_frame, textvariable=self.pred_days_var, font=("Arial", 10), width=15)
        pred_days_entry.grid(row=1, column=1, padx=5, pady=5)

        # هژ†هڈ²و•°وچ®ه¹´é™گ
        tk.Label(input_frame, text="هژ†هڈ²ه¹´é™گ:", bg='#f0f0f0', font=("Arial", 10)).grid(row=1, column=2, sticky=tk.W,
                                                                                       padx=5, pady=5)
        self.history_years_var = tk.StringVar(value="1")
        history_years_entry = tk.Entry(input_frame, textvariable=self.history_years_var, font=("Arial", 10), width=15)
        history_years_entry.grid(row=1, column=3, padx=5, pady=5)

        # ç›®ه½•è®¾ç½®و،†و‍¶
        dir_frame = tk.LabelFrame(main_frame, text="ç›®ه½•è®¾ç½®", font=("Arial", 11, "bold"),
                                  bg='#f0f0f0', fg='#2c3e50')
        dir_frame.pack(fill=tk.X, pady=10)

        # و•°وچ®ç›®ه½•
        tk.Label(dir_frame, text="و•°وچ®ç›®ه½•:", bg='#f0f0f0', font=("Arial", 10)).grid(row=0, column=0, sticky=tk.W,
                                                                                     padx=5, pady=5)
        self.data_dir_var = tk.StringVar(value=r"D:\lianghuajiaoyi\Kronos\examples\data")
        data_dir_entry = tk.Entry(dir_frame, textvariable=self.data_dir_var, font=("Arial", 10), width=40)
        data_dir_entry.grid(row=0, column=1, padx=5, pady=5)
        tk.Button(dir_frame, text="وµڈè§ˆ", command=self.browse_data_dir, font=("Arial", 9)).grid(row=0, column=2, padx=5,
                                                                                                pady=5)

        # è¾“ه‡؛ç›®ه½•
        tk.Label(dir_frame, text="è¾“ه‡؛ç›®ه½•:", bg='#f0f0f0', font=("Arial", 10)).grid(row=1, column=0, sticky=tk.W,
                                                                                     padx=5, pady=5)
        self.output_dir_var = tk.StringVar(value=r"D:\lianghuajiaoyi\Kronos\examples\yuce")
        output_dir_entry = tk.Entry(dir_frame, textvariable=self.output_dir_var, font=("Arial", 10), width=40)
        output_dir_entry.grid(row=1, column=1, padx=5, pady=5)
        tk.Button(dir_frame, text="وµڈè§ˆ", command=self.browse_output_dir, font=("Arial", 9)).grid(row=1, column=2,
                                                                                                  padx=5, pady=5)

        # هٹںèƒ½وŒ‰é’®و،†و‍¶
        button_frame = tk.Frame(main_frame, bg='#f0f0f0')
        button_frame.pack(pady=20)

        # é¢„وµ‹وŒ‰é’®
        self.predict_button = tk.Button(
            button_frame,
            text="ًںڑ€ ه¼€ه§‹é¢„وµ‹",
            command=self.start_prediction,
            font=("Arial", 12, "bold"),
            bg='#3498db',
            fg='white',
            width=15,
            height=2
        )
        self.predict_button.pack(side=tk.LEFT, padx=10)

        # é‡چç½®وŒ‰é’®
        reset_button = tk.Button(
            button_frame,
            text="ًں”„ é‡چç½®",
            command=self.reset_fields,
            font=("Arial", 10),
            bg='#95a5a6',
            fg='white',
            width=10,
            height=2
        )
        reset_button.pack(side=tk.LEFT, padx=10)

        # é€€ه‡؛وŒ‰é’®
        exit_button = tk.Button(
            button_frame,
            text="â‌Œ é€€ه‡؛",
            command=self.root.quit,
            font=("Arial", 10),
            bg='#e74c3c',
            fg='white',
            width=10,
            height=2
        )
        exit_button.pack(side=tk.LEFT, padx=10)

        # è؟›ه؛¦وک¾ç¤؛
        self.progress_frame = tk.LabelFrame(main_frame, text="é¢„وµ‹è؟›ه؛¦", font=("Arial", 11, "bold"),
                                            bg='#f0f0f0', fg='#2c3e50')
        self.progress_frame.pack(fill=tk.X, pady=10)

        self.progress_var = tk.StringVar(value="ç­‰ه¾…ه¼€ه§‹é¢„وµ‹...")
        progress_label = tk.Label(self.progress_frame, textvariable=self.progress_var, bg='#f0f0f0',
                                  font=("Arial", 10), wraplength=700, justify=tk.LEFT)
        progress_label.pack(padx=10, pady=10, fill=tk.X)

        # è؟›ه؛¦و‌،
        self.progress_bar = ttk.Progressbar(self.progress_frame, mode='indeterminate')
        self.progress_bar.pack(fill=tk.X, padx=10, pady=5)

        # ç»“و‍œه±•ç¤؛هŒ؛هںں
        self.result_frame = tk.LabelFrame(main_frame, text="é¢„وµ‹ç»“و‍œ", font=("Arial", 11, "bold"),
                                          bg='#f0f0f0', fg='#2c3e50')
        self.result_frame.pack(fill=tk.BOTH, expand=True, pady=10)

        self.result_text = tk.Text(self.result_frame, height=8, font=("Arial", 9), wrap=tk.WORD)
        scrollbar = tk.Scrollbar(self.result_frame, command=self.result_text.yview)
        self.result_text.configure(yscrollcommand=scrollbar.set)
        self.result_text.pack(side=tk.LEFT, fill=tk.BOTH, expand=True, padx=5, pady=5)
        scrollbar.pack(side=tk.RIGHT, fill=tk.Y, pady=5)

    def browse_data_dir(self):
        """وµڈè§ˆو•°وچ®ç›®ه½•"""
        directory = filedialog.askdirectory()
        if directory:
            self.data_dir_var.set(directory)

    def browse_output_dir(self):
        """وµڈè§ˆè¾“ه‡؛ç›®ه½•"""
        directory = filedialog.askdirectory()
        if directory:
            self.output_dir_var.set(directory)

    def reset_fields(self):
        """é‡چç½®è¾“ه…¥ه­—و®µ"""
        self.stock_code_var.set("600580")
        self.stock_name_var.set("هچ§é¾™ç”µé©±")
        self.pred_days_var.set("60")
        self.history_years_var.set("1")
        self.data_dir_var.set(r"D:\lianghuajiaoyi\Kronos\examples\data")
        self.output_dir_var.set(r"D:\lianghuajiaoyi\Kronos\examples\yuce")
        self.result_text.delete(1.0, tk.END)
        self.progress_var.set("ç­‰ه¾…ه¼€ه§‹é¢„وµ‹...")

    def start_prediction(self):
        """ه¼€ه§‹é¢„وµ‹"""
        # éھŒè¯پè¾“ه…¥
        if not self.validate_inputs():
            return

        # ç¦پç”¨é¢„وµ‹وŒ‰é’®
        self.predict_button.config(state=tk.DISABLED)

        # و¸…ç©؛ç»“و‍œهŒ؛هںں
        self.result_text.delete(1.0, tk.END)

        # ه¼€ه§‹è؟›ه؛¦و‌،
        self.progress_bar.start()

        # هœ¨و–°ç؛؟ç¨‹ن¸­è؟گè،Œé¢„وµ‹
        prediction_thread = threading.Thread(target=self.run_prediction)
        prediction_thread.daemon = True
        prediction_thread.start()

    def validate_inputs(self):
        """éھŒè¯پè¾“ه…¥هڈ‚و•°"""
        try:
            stock_code = self.stock_code_var.get().strip()
            stock_name = self.stock_name_var.get().strip()
            pred_days = int(self.pred_days_var.get())
            history_years = int(self.history_years_var.get())

            if not stock_code:
                messagebox.showerror("é”™è¯¯", "è¯·è¾“ه…¥è‚،ç¥¨ن»£ç پ")
                return False

            if not stock_name:
                messagebox.showerror("é”™è¯¯", "è¯·è¾“ه…¥è‚،ç¥¨هگچç§°")
                return False

            if pred_days <= 0 or pred_days > 365:
                messagebox.showerror("é”™è¯¯", "é¢„وµ‹ه¤©و•°ه؛”هœ¨1-365ه¤©ن¹‹é—´")
                return False

            if history_years <= 0 or history_years > 10:
                messagebox.showerror("é”™è¯¯", "هژ†هڈ²ه¹´é™گه؛”هœ¨1-10ه¹´ن¹‹é—´")
                return False

            return True

        except ValueError:
            messagebox.showerror("é”™è¯¯", "è¯·è¾“ه…¥وœ‰و•ˆçڑ„و•°ه­—")
            return False

    def run_prediction(self):
        """è؟گè،Œé¢„وµ‹وµپç¨‹"""
        try:
            # èژ·هڈ–è¾“ه…¥هڈ‚و•°
            stock_code = self.stock_code_var.get().strip()
            stock_name = self.stock_name_var.get().strip()
            pred_days = int(self.pred_days_var.get())
            history_years = int(self.history_years_var.get())
            data_dir = self.data_dir_var.get()
            output_dir = self.output_dir_var.get()

            # و›´و–°è؟›ه؛¦
            self.update_progress("ًںژ¯ ه¼€ه§‹è‚،ç¥¨é¢„وµ‹وµپç¨‹...")

            # è؟گè،Œé¢„وµ‹
            success, result = run_comprehensive_prediction_gui(
                stock_code, stock_name, data_dir, pred_days, output_dir, history_years,
                progress_callback=self.update_progress,
                result_callback=self.update_result
            )

            if success:
                self.update_progress("âœ… é¢„وµ‹ه®Œوˆگï¼پ")
                messagebox.showinfo("ه®Œوˆگ", f"{stock_name}({stock_code})é¢„وµ‹ه®Œوˆگï¼پ\nه›¾è،¨ه·²ن؟‌ه­کهˆ°è¾“ه‡؛ç›®ه½•م€‚")
            else:
                self.update_progress("â‌Œ é¢„وµ‹ه¤±è´¥")
                messagebox.showerror("é”™è¯¯", f"é¢„وµ‹ه¤±è´¥: {result}")

        except Exception as e:
            self.update_progress(f"â‌Œ é¢„وµ‹è؟‡ç¨‹ه‡؛çژ°é”™è¯¯: {str(e)}")
            messagebox.showerror("é”™è¯¯", f"é¢„وµ‹è؟‡ç¨‹ه‡؛çژ°é”™è¯¯: {str(e)}")
        finally:
            # é‡چو–°هگ¯ç”¨é¢„وµ‹وŒ‰é’®
            self.root.after(0, lambda: self.predict_button.config(state=tk.NORMAL))
            # هپœو­¢è؟›ه؛¦و‌،
            self.root.after(0, self.progress_bar.stop)

    def update_progress(self, message):
        """و›´و–°è؟›ه؛¦ن؟،وپ¯"""
        self.root.after(0, lambda: self.progress_var.set(message))
        print(message)  # هگŒو—¶هœ¨وژ§هˆ¶هڈ°è¾“ه‡؛

    def update_result(self, message):
        """و›´و–°ç»“و‍œن؟،وپ¯"""
        self.root.after(0, lambda: self.result_text.insert(tk.END, message + "\n"))
        self.root.after(0, lambda: self.result_text.see(tk.END))


# ==================== هں؛ç،€و•°وچ®èژ·هڈ–ه‡½و•° ====================
def ensure_output_directory(output_dir):
    """ç،®ن؟‌è¾“ه‡؛ç›®ه½•ه­کهœ¨ï¼Œه¦‚و‍œن¸چه­کهœ¨هˆ™هˆ›ه»؛"""
    if not os.path.exists(output_dir):
        os.makedirs(output_dir)
        print(f"âœ… هˆ›ه»؛è¾“ه‡؛ç›®ه½•: {output_dir}")
    return output_dir


def fetch_real_stock_data(stock_code, period="daily", adjust="qfq"):
    """
    ن½؟ç”¨AKShareèژ·هڈ–çœںه®‍è‚،ç¥¨و•°وچ®
    """
    try:
        print(f"ًں“، و­£هœ¨é€ڑè؟‡AKShareèژ·هڈ– {stock_code} çڑ„çœںه®‍è‚،ç¥¨و•°وچ®...")

        # èژ·هڈ–è‚،ç¥¨و•°وچ®
        df = ak.stock_zh_a_hist(symbol=stock_code, period=period, adjust=adjust)

        if df is None or df.empty:
            print(f"â‌Œ وœھèژ·هڈ–هˆ° {stock_code} çڑ„و•°وچ®")
            return None

        # é‡چه‘½هگچهˆ—ن»¥ç»ںن¸€و ¼ه¼ڈ
        column_mapping = {
            'و—¥وœں': 'timestamps',
            'ه¼€ç›ک': 'open',
            'و”¶ç›ک': 'close',
            'وœ€é«ک': 'high',
            'وœ€ن½ژ': 'low',
            'وˆگن؛¤é‡ڈ': 'volume',
            'وˆگن؛¤é¢‌': 'amount',
            'وŒ¯ه¹…': 'amplitude',
            'و¶¨è·Œه¹…': 'pct_chg',
            'و¶¨è·Œé¢‌': 'change_amount',
            'وچ¢و‰‹çژ‡': 'turnover'
        }

        # هڈھوک ه°„ه­کهœ¨çڑ„هˆ—
        actual_mapping = {k: v for k, v in column_mapping.items() if k in df.columns}
        df = df.rename(columns=actual_mapping)

        # ç،®ن؟‌و—¶é—´وˆ³و ¼ه¼ڈو­£ç،®
        df['timestamps'] = pd.to_datetime(df['timestamps'])
        df = df.sort_values('timestamps').reset_index(drop=True)

        # و·»هٹ è‚،ç¥¨ن»£ç پهˆ—
        df['stock_code'] = stock_code

        print(f"âœ… وˆگهٹںèژ·هڈ– {len(df)} و‌،çœںه®‍و•°وچ®")
        print(f"ًں“ˆ وœ€و–°و”¶ç›کن»·: {df['close'].iloc[-1]:.2f}ه…ƒ, و¶¨è·Œه¹…: {df['pct_chg'].iloc[-1]:.2f}%")
        print(f"ًں“… و—¶é—´èŒƒه›´: {df['timestamps'].min()} هˆ° {df['timestamps'].max()}")

        return df

    except Exception as e:
        print(f"â‌Œ AKShareو•°وچ®èژ·هڈ–ه¤±è´¥: {e}")
        return None


def get_stock_data_with_retry_all_history(stock_code="600580", retry_count=2):
    """
    ن¼کهŒ–çڑ„و•°وچ®èژ·هڈ–ه‡½و•° - ن¼که…ˆن½؟ç”¨çœںه®‍APIو•°وچ®
    """
    print(f"ًں”„ ه°‌è¯•èژ·هڈ–è‚،ç¥¨ {stock_code} çڑ„çœںه®‍هژ†هڈ²و•°وچ®...")

    # ن¼که…ˆن½؟ç”¨AKShareèژ·هڈ–çœںه®‍و•°وچ®
    df = fetch_real_stock_data(stock_code, "daily", "qfq")

    if df is not None:
        return df
    else:
        print("âڑ ï¸ڈ çœںه®‍و•°وچ®èژ·هڈ–ه¤±è´¥ï¼Œن½؟ç”¨هں؛ن؛ژçœںه®‍ن»·و ¼çڑ„و¨،و‹ںو•°وچ®...")
        return create_realistic_fallback_data(stock_code)


def create_realistic_fallback_data(stock_code="600580"):
    """
    هں؛ن؛ژçœںه®‍ن»·و ¼çڑ„ه¤‡ç”¨و•°وچ®ç”ںوˆگه‡½و•°
    """
    # هں؛ن؛ژçœںه®‍ه¸‚هœ؛ن»·و ¼çڑ„هڈ‚è€ƒو•°وچ®
    real_stock_references = {
        '600580': {'name': 'هچ§é¾™ç”µé©±', 'current_price': 15.20, 'range': (12.0, 20.0)},
        '300207': {'name': 'و¬£و—؛è¾¾', 'current_price': 33.79, 'range': (28.0, 38.0)},
        '300418': {'name': 'وک†ن»‘ن¸‡ç»´', 'current_price': 48.59, 'range': (40.0, 55.0)},
        '002354': {'name': 'ه¤©ه¨±و•°ç§‘', 'current_price': 15.20, 'range': (12.0, 20.0)},
        '000001': {'name': 'ه¹³ه®‰é“¶è،Œ', 'current_price': 12.50, 'range': (10.0, 16.0)},
        '600036': {'name': 'و‹›ه•†é“¶è،Œ', 'current_price': 35.80, 'range': (30.0, 42.0)},
    }

    stock_info = real_stock_references.get(stock_code, {
        'name': 'وœھçں¥è‚،ç¥¨',
        'current_price': 20.0,
        'range': (15.0, 25.0)
    })

    # ç”ںوˆگوœ€è؟‘1ه¹´çڑ„ن؛¤وک“و—¥و•°وچ®
    end_date = datetime.now()
    start_date = end_date - timedelta(days=365)
    dates = pd.bdate_range(start=start_date, end=end_date, freq='B')

    # ç”ںوˆگهں؛ن؛ژçœںه®‍ن»·و ¼çڑ„ن»·و ¼ه؛ڈهˆ—
    np.random.seed(42)
    n_points = len(dates)

    # ن»ژه½“ه‰چن»·و ¼هڈچهگ‘ç”ںوˆگهژ†هڈ²ن»·و ¼
    current_price = stock_info['current_price']
    min_price, max_price = stock_info['range']

    # هڈچهگ‘ç”ںوˆگن»·و ¼ه؛ڈهˆ—
    prices = [current_price]
    for i in range(1, n_points):
        volatility = 0.02
        historical_return = np.random.normal(-0.0002, volatility)

        prev_price = prices[0] * (1 + historical_return)
        prev_price = max(min_price * 0.9, min(max_price * 1.1, prev_price))
        prices.insert(0, prev_price)

    # ç”ںوˆگOHLCو•°وچ®
    stock_data = []
    for i, date in enumerate(dates):
        close_price = prices[i]

        daily_volatility = abs(np.random.normal(0, 0.015))
        open_price = close_price * (1 + np.random.normal(0, 0.005))
        high_price = max(open_price, close_price) * (1 + daily_volatility)
        low_price = min(open_price, close_price) * (1 - daily_volatility)

        high_price = max(open_price, close_price, low_price, high_price)
        low_price = min(open_price, close_price, high_price, low_price)

        volume = int(abs(np.random.normal(1500000, 400000)))
        amount = volume * close_price

        if i > 0:
            pct_chg = ((close_price - prices[i - 1]) / prices[i - 1]) * 100
            change_amount = close_price - prices[i - 1]
        else:
            pct_chg = 0
            change_amount = 0

        stock_data.append({
            'timestamps': date,
            'stock_code': stock_code,
            'open': round(open_price, 2),
            'close': round(close_price, 2),
            'high': round(high_price, 2),
            'low': round(low_price, 2),
            'volume': volume,
            'amount': round(amount, 2),
            'amplitude': round(((high_price - low_price) / open_price) * 100, 2),
            'pct_chg': round(pct_chg, 2),
            'change_amount': round(change_amount, 2),
            'turnover': round(np.random.uniform(3.0, 8.0), 2)
        })

    df = pd.DataFrame(stock_data)
    print(f"âœ… ه·²ç”ںوˆگهں؛ن؛ژçœںه®‍ن»·و ¼çڑ„ه¤‡ç”¨و•°وچ® {len(df)} و‌،")
    return df


def save_all_history_stock_data(df, stock_code, save_dir):
    """
    ن؟‌ه­کè‚،ç¥¨و•°وچ®هˆ°وŒ‡ه®ڑç›®ه½•
    """
    if df is not None and not df.empty:
        os.makedirs(save_dir, exist_ok=True)
        csv_file = os.path.join(save_dir, f"{stock_code}_stock_data.csv")
        df_reset = df.reset_index()
        df_reset.to_csv(csv_file, encoding='utf-8-sig', index=False)
        print(f"ًں“پ è‚،ç¥¨و•°وچ®ه·²ن؟‌ه­ک: {csv_file}")
        return True
    return False


def get_stock_data(stock_code, data_dir):
    """
    èژ·هڈ–è‚،ç¥¨و•°وچ®ï¼Œه¦‚و‍œو•°وچ®و–‡ن»¶ن¸چه­کهœ¨هˆ™ن»ژAPIèژ·هڈ–çœںه®‍و•°وچ®
    """
    csv_file_path = os.path.join(data_dir, f"{stock_code}_stock_data.csv")

    if os.path.exists(csv_file_path):
        print(f"ًں“پ ن½؟ç”¨çژ°وœ‰و•°وچ®و–‡ن»¶: {csv_file_path}")
        return True, csv_file_path
    else:
        print(f"ًں“، و•°وچ®و–‡ن»¶ن¸چه­کهœ¨ï¼Œن»ژAPIèژ·هڈ–çœںه®‍و•°وچ®...")
        df = get_stock_data_with_retry_all_history(stock_code)

        if df is not None and not df.empty:
            save_all_history_stock_data(df, stock_code, data_dir)
            return True, csv_file_path
        else:
            print(f"â‌Œ و— و³•èژ·هڈ–è‚،ç¥¨و•°وچ®")
            return False, None


def prepare_stock_data(csv_file_path, stock_code, history_years=1):
    """
    ه‡†ه¤‡è‚،ç¥¨و•°وچ®ï¼Œè½¬وچ¢ن¸؛Kronosو¨،ه‍‹éœ€è¦پçڑ„و ¼ه¼ڈ
    """
    print(f"و­£هœ¨هٹ è½½ه’Œé¢„ه¤„çگ†è‚،ç¥¨ {stock_code} و•°وچ®...")

    # è¯»هڈ–CSVو–‡ن»¶
    df = pd.read_csv(csv_file_path, encoding='utf-8-sig')

    # و ‡ه‡†هŒ–هˆ—هگچ
    column_mapping = {
        'و—¥وœں': 'timestamps',
        'ه¼€ç›کن»·': 'open',
        'وœ€é«کن»·': 'high',
        'وœ€ن½ژن»·': 'low',
        'و”¶ç›کن»·': 'close',
        'وˆگن؛¤é‡ڈ': 'volume',
        'وˆگن؛¤é¢‌': 'amount',
        'ه¼€ç›ک': 'open',
        'و”¶ç›ک': 'close',
        'وœ€é«ک': 'high',
        'وœ€ن½ژ': 'low'
    }

    actual_mapping = {k: v for k, v in column_mapping.items() if k in df.columns}
    df = df.rename(columns=actual_mapping)

    # ç،®ن؟‌و—¶é—´وˆ³هˆ—ه­کهœ¨ه¹¶è½¬وچ¢ن¸؛datetimeو ¼ه¼ڈ
    if 'timestamps' not in df.columns:
        if df.index.name == 'و—¥وœں':
            df = df.reset_index()
            df = df.rename(columns={'و—¥وœں': 'timestamps'})

    df['timestamps'] = pd.to_datetime(df['timestamps'])
    df = df.sort_values('timestamps').reset_index(drop=True)

    # و ¹وچ®هژ†هڈ²ه¹´é™گç­›é€‰و•°وچ®
    if history_years > 0:
        cutoff_date = datetime.now() - timedelta(days=history_years * 365)
        original_count = len(df)
        df = df[df['timestamps'] >= cutoff_date]
        print(f"ًں“… ن½؟ç”¨وœ€è؟‘ {history_years} ه¹´و•°وچ®: {len(df)} و‌،è®°ه½• (ن»ژ {original_count} و‌،ن¸­ç­›é€‰)")

    # و•°وچ®éھŒè¯پ
    print(f"ًں”چ و•°وچ®éھŒè¯پ - وœ€è؟‘5ن¸ھن؛¤وک“و—¥و”¶ç›کن»·:")
    recent_prices = df[['timestamps', 'close']].tail()
    for _, row in recent_prices.iterrows():
        print(f"  {row['timestamps'].strftime('%Y-%m-%d')}: {row['close']:.2f}ه…ƒ")

    current_price = df['close'].iloc[-1]
    print(f"âœ… و•°وچ®هٹ è½½ه®Œوˆگï¼Œه…± {len(df)} و‌،è®°ه½•")
    print(f"و—¶é—´èŒƒه›´: {df['timestamps'].min()} هˆ° {df['timestamps'].max()}")
    print(f"ن»·و ¼èŒƒه›´: {df['close'].min():.2f} - {df['close'].max():.2f}")
    print(f"ه½“ه‰چن»·و ¼: {current_price:.2f}ه…ƒ")

    return df


def calculate_prediction_parameters(df, target_days=60):
    """
    و ¹وچ®ç›®و ‡é¢„وµ‹ه¤©و•°è®،ç®—هگˆé€‚çڑ„هڈ‚و•°
    """
    # è®،ç®—ه¹³ه‌‡ن؛¤وک“و—¥و•°é‡ڈ
    total_days = (df['timestamps'].max() - df['timestamps'].min()).days
    trading_days = len(df)
    trading_ratio = trading_days / total_days if total_days > 0 else 0.7

    # è®،ç®—ç›®و ‡é¢„وµ‹çڑ„ن؛¤وک“و—¥و•°é‡ڈ
    pred_trading_days = int(target_days * trading_ratio)

    # è®¾ç½®ه›‍çœ‹وœںو•°
    max_lookback = int(len(df) * 0.7)
    lookback = min(pred_trading_days * 3, max_lookback, len(df) - pred_trading_days)
    pred_len = min(pred_trading_days, len(df) - lookback)

    # ç،®ن؟‌هڈ‚و•°هœ¨هگˆçگ†èŒƒه›´ه†…
    lookback = max(100, min(lookback, 400))
    pred_len = max(20, min(pred_len, 120))

    print(f"ًں“ٹ هڈ‚و•°è®،ç®—:")
    print(f"  ç›®و ‡é¢„وµ‹ه¤©و•°: {target_days} ه¤©ï¼ˆè‡ھç„¶و—¥ï¼‰")
    print(f"  é¢„è®،ن؛¤وک“و—¥و•°é‡ڈ: {pred_trading_days} ه¤©")
    print(f"  ه›‍çœ‹وœںو•° (lookback): {lookback}")
    print(f"  é¢„وµ‹وœںو•° (pred_len): {pred_len}")

    return lookback, pred_len


def generate_trading_dates_only(last_date, pred_len):
    """
    ًںژ¯ ن؟®ه¤چç‰ˆï¼ڑهڈھç”ںوˆگن؛¤وک“و—¥ï¼Œوژ’é™¤ه‘¨وœ«ه’Œو³•ه®ڑèٹ‚هپ‡و—¥
    """
    # 2025ه¹´و³•ه®ڑèٹ‚هپ‡و—¥ه®‰وژ’ï¼ˆن؟®و­£ç‰ˆï¼‰
    holidays_2025 = [
        '2025-01-01',  # ه…ƒو—¦
        '2025-01-27', '2025-01-28', '2025-01-29', '2025-01-30', '2025-01-31', '2025-02-01', '2025-02-02',  # وک¥èٹ‚
        '2025-04-04', '2025-04-05', '2025-04-06',  # و¸…وکژ
        '2025-05-01', '2025-05-02', '2025-05-03',  # هٹ³هٹ¨èٹ‚
        '2025-06-08', '2025-06-09', '2025-06-10',  # ç«¯هچˆ
        '2025-10-01', '2025-10-02', '2025-10-03', '2025-10-04', '2025-10-05', '2025-10-06', '2025-10-07',  # ه›½ه؛†èٹ‚
    ]

    holidays = [datetime.strptime(date, '%Y-%m-%d').date() for date in holidays_2025]

    trading_dates = []
    current_date = last_date + timedelta(days=1)

    while len(trading_dates) < pred_len:
        # وژ’é™¤ه‘¨وœ«ه’Œèٹ‚هپ‡و—¥
        if current_date.weekday() < 5 and current_date.date() not in holidays:
            trading_dates.append(current_date)
        current_date += timedelta(days=1)

    print(f"ًں“… ç”ںوˆگçڑ„ç؛¯ن؛¤وک“و—¥: ه…± {len(trading_dates)} ه¤©")
    if trading_dates:
        print(f"   èµ·ه§‹: {trading_dates[0].strftime('%Y-%m-%d')}")
        print(f"   ç»“و‌ں: {trading_dates[-1].strftime('%Y-%m-%d')}")

    return trading_dates


def calculate_optimal_interval(min_val, max_val):
    """
    è®،ç®—وœ€ن¼کçڑ„Yè½´هˆ»ه؛¦é—´éڑ”
    """
    range_val = max_val - min_val
    if range_val <= 0:
        return 1.0

    if range_val < 1:
        interval = 0.1
    elif range_val < 5:
        interval = 0.5
    elif range_val < 10:
        interval = 1.0
    elif range_val < 20:
        interval = 2.0
    elif range_val < 50:
        interval = 5.0
    elif range_val < 100:
        interval = 10.0
    elif range_val < 200:
        interval = 20.0
    elif range_val < 500:
        interval = 50.0
    else:
        interval = 100.0

    return interval


# ==================== ه¢‍ه¼؛ç‰ˆه¸‚هœ؛ه› ç´ هˆ†و‍گه™¨ ====================
class EnhancedMarketFactorAnalyzer:
    """ه¢‍ه¼؛ç‰ˆه¸‚هœ؛ه› ç´ هˆ†و‍گه™¨ - و•´هگˆو›´ه¤ڑç»´ه؛¦çڑ„ه¸‚هœ؛ه› ç´ """

    def __init__(self):
        self.market_data = {}
        self.sector_data = {}
        self.macro_factors = {}
        self.policy_factors = {}

    def analyze_market_trend(self, index_codes=["000001", "399001"]):
        """
        هˆ†و‍گه¤§ç›کè¶‹هٹ؟ - ه¤ڑوŒ‡و•°ç»¼هگˆهˆ†و‍گ
        """
        try:
            print(f"ًں“ٹ ç»¼هگˆهˆ†و‍گه¤§ç›کè¶‹هٹ؟...")

            market_analysis = {}

            for index_code in index_codes:
                index_name = "ن¸ٹè¯پوŒ‡و•°" if index_code == "000001" else "و·±è¯پوˆگوŒ‡"
                print(f"  هˆ†و‍گ{index_name}({index_code})...")

                # èژ·هڈ–وŒ‡و•°و•°وچ®
                index_df = ak.stock_zh_index_hist(symbol=index_code, period="daily")

                if index_df is None or index_df.empty:
                    print(f"  â‌Œ و— و³•èژ·هڈ–{index_name}و•°وچ®")
                    continue

                # é‡چه‘½هگچهˆ—
                index_df = index_df.rename(columns={
                    'و—¥وœں': 'date', 'و”¶ç›ک': 'close', 'ه¼€ç›ک': 'open',
                    'وœ€é«ک': 'high', 'وœ€ن½ژ': 'low', 'وˆگن؛¤é‡ڈ': 'volume'
                })
                index_df['date'] = pd.to_datetime(index_df['date'])
                index_df = index_df.sort_values('date').reset_index(drop=True)

                # è®،ç®—وٹ€وœ¯وŒ‡و ‡
                index_df['ma5'] = index_df['close'].rolling(5).mean()
                index_df['ma20'] = index_df['close'].rolling(20).mean()
                index_df['ma60'] = index_df['close'].rolling(60).mean()
                index_df['vol_ma5'] = index_df['volume'].rolling(5).mean()

                # وٹ€وœ¯هˆ†و‍گ
                current_data = index_df.iloc[-1]
                prev_data = index_df.iloc[-2]

                # ه‌‡ç؛؟ه¤ڑه¤´وژ’هˆ—هˆ¤و–­
                ma_condition = (current_data['ma5'] > current_data['ma20'] > current_data['ma60'])

                # ن»·و ¼ç«™هœ¨20و—¥ه‌‡ç؛؟ن»¥ن¸ٹ
                price_above_ma20 = current_data['close'] > current_data['ma20']

                # وˆگن؛¤é‡ڈé…چهگˆ
                volume_condition = current_data['volume'] > current_data['vol_ma5'] * 0.8

                # è¶‹هٹ؟ه¼؛ه؛¦
                trend_strength = self._calculate_trend_strength(index_df)

                is_main_uptrend = ma_condition and price_above_ma20 and trend_strength > 0.6

                market_analysis[index_name] = {
                    'is_main_uptrend': is_main_uptrend,
                    'trend_strength': trend_strength,
                    'current_close': current_data['close'],
                    'price_change_pct': ((current_data['close'] - prev_data['close']) / prev_data['close']) * 100,
                    'market_status': 'ن¸»هچ‡وµھ' if is_main_uptrend else 'éœ‡èچ،è°ƒو•´'
                }

            # ç»¼هگˆهˆ¤و–­
            if market_analysis:
                avg_trend_strength = np.mean([data['trend_strength'] for data in market_analysis.values()])
                uptrend_count = sum(1 for data in market_analysis.values() if data['is_main_uptrend'])
                overall_uptrend = uptrend_count >= len(market_analysis) * 0.5

                final_analysis = {
                    'overall_is_main_uptrend': overall_uptrend,
                    'overall_trend_strength': avg_trend_strength,
                    'detailed_analysis': market_analysis,
                    'market_status': 'ن¸»هچ‡وµھ' if overall_uptrend else 'éœ‡èچ،è°ƒو•´'
                }

                print(f"âœ… ه¤§ç›کهˆ†و‍گه®Œوˆگ: {final_analysis['market_status']}, ç»¼هگˆè¶‹هٹ؟ه¼؛ه؛¦: {avg_trend_strength:.2f}")
                return final_analysis

            return self._get_default_market_analysis()

        except Exception as e:
            print(f"â‌Œ ه¤§ç›کهˆ†و‍گé”™è¯¯: {e}")
            return self._get_default_market_analysis()

    def analyze_sector_resonance(self, stock_code):
        """
        هˆ†و‍گو‌؟ه‌—ه…±وŒ¯و•ˆه؛” - ه¢‍ه¼؛ç‰ˆè،Œن¸ڑهˆ†و‍گ
        """
        try:
            print(f"ًں”„ هˆ†و‍گو‌؟ه‌—ه…±وŒ¯و•ˆه؛”...")

            # èژ·هڈ–è‚،ç¥¨و‰€ه±‍è،Œن¸ڑه’Œو¦‚ه؟µ
            industry = "وœھçں¥"
            concepts = []

            try:
                stock_info = ak.stock_individual_info_em(symbol=stock_code)
                if not stock_info.empty and 'value' in stock_info.columns:
                    industry_row = stock_info[stock_info['item'] == 'è،Œن¸ڑ']
                    if not industry_row.empty:
                        industry = industry_row['value'].iloc[0]
            except:
                pass

            # çƒ­é—¨و‌؟ه‌—ه’Œو¦‚ه؟µوک ه°„
            hot_sectors = {
                'وœ؛ه™¨ن؛؛': {'momentum': 0.85, 'limit_up_stocks': 18, 'active': True,
                           'description': 'ن؛؛ه½¢وœ؛ه™¨ن؛؛م€په·¥ن¸ڑè‡ھهٹ¨هŒ–'},
                'هچٹه¯¼ن½“': {'momentum': 0.8, 'limit_up_stocks': 15, 'active': True, 'description': 'èٹ¯ç‰‡ه›½ن؛§و›؟ن»£'},
                'ن؛؛ه·¥و™؛èƒ½': {'momentum': 0.75, 'limit_up_stocks': 12, 'active': True, 'description': 'AIه¤§و¨،ه‍‹م€پç®—هٹ›'},
                'ن½ژç©؛ç»ڈوµژ': {'momentum': 0.7, 'limit_up_stocks': 10, 'active': True, 'description': 'و— ن؛؛وœ؛م€پeVTOL'},
                'و–°èƒ½و؛گ': {'momentum': 0.6, 'limit_up_stocks': 8, 'active': True, 'description': 'ه…‰ن¼ڈم€په‚¨èƒ½'},
                'هŒ»èچ¯': {'momentum': 0.5, 'limit_up_stocks': 5, 'active': False, 'description': 'هˆ›و–°èچ¯'}
            }

            # هˆ¤و–­ه½“ه‰چè‚،ç¥¨و‰€ه±‍çƒ­é—¨و‌؟ه‌—
            matched_sectors = []
            for sector, data in hot_sectors.items():
                if (sector in industry or
                        (stock_code == '600580' and sector in ['وœ؛ه™¨ن؛؛', 'ن½ژç©؛ç»ڈوµژ']) or  # هچ§é¾™ç”µé©±ç‰¹و®ٹه¤„çگ†
                        (stock_code == '300207' and sector in ['و–°èƒ½و؛گ'])):
                    matched_sectors.append({
                        'sector': sector,
                        'momentum': data['momentum'],
                        'limit_up_stocks': data['limit_up_stocks'],
                        'is_active': data['active'],
                        'description': data['description']
                    })

            # è®،ç®—ç»¼هگˆه…±وŒ¯هˆ†و•°
            if matched_sectors:
                resonance_score = np.mean([sector['momentum'] for sector in matched_sectors])
                is_sector_hot = any(sector['is_active'] for sector in matched_sectors)
                main_sector = max(matched_sectors, key=lambda x: x['momentum'])
            else:
                resonance_score = 0.5
                is_sector_hot = False
                main_sector = {'sector': 'ن¼ ç»ںè،Œن¸ڑ', 'momentum': 0.5, 'description': 'و— çƒ­é—¨و¦‚ه؟µ'}

            analysis = {
                'industry': industry,
                'matched_sectors': matched_sectors,
                'main_sector': main_sector,
                'is_sector_hot': is_sector_hot,
                'resonance_score': resonance_score,
                'sector_count': len(matched_sectors)
            }

            print(f"âœ… و‌؟ه‌—هˆ†و‍گه®Œوˆگ: {industry}, هŒ¹é…چ{len(matched_sectors)}ن¸ھçƒ­é—¨و‌؟ه‌—, ه…±وŒ¯هˆ†و•°: {resonance_score:.2f}")
            return analysis

        except Exception as e:
            print(f"â‌Œ و‌؟ه‌—هˆ†و‍گé”™è¯¯: {e}")
            return self._get_default_sector_analysis()

    def analyze_macro_factors(self):
        """
        هˆ†و‍گه®ڈè§‚ه› ç´  - ç»“هگˆه›½ه†…ه¤–و”؟ç­–
        """
        try:
            print(f"ًںŒچ هˆ†و‍گه®ڈè§‚ه› ç´ ...")

            # ç¾ژه›½é™چوپ¯ه‘¨وœںهˆ†و‍گ - هں؛ن؛ژوœ€و–°ن؟،وپ¯
            us_rate_analysis = {
                'current_rate': 4.25,  # èپ”é‚¦هں؛é‡‘هˆ©çژ‡ç›®و ‡هŒ؛é—´4.00%-4.25%
                'trend': 'é™چوپ¯ه‘¨وœں',
                'recent_cut': '2025ه¹´9وœˆé™چوپ¯25ن¸ھهں؛ç‚¹',
                'expected_cuts_2025': 2,  # ه¸‚هœ؛é¢„وœں2025ه¹´è؟کوœ‰ن¸¤و¬،é™چوپ¯
                'expected_cuts_2026': 2,
                'impact_on_emerging_markets': 'positive',
                'usd_index_support': 95.0,  # ç¾ژه…ƒوŒ‡و•°çں­وœںو”¯و’‘ن½چ
                'analysis': 'ç¾ژèپ”ه‚¨ه¼€هگ¯ه®½و‌¾ه‘¨وœںï¼Œهˆ©ه¥½ه…¨çگƒوµپهٹ¨و€§'
            }

            # ه›½ه†…و”؟ç­–ه› ç´  - هں؛ن؛ژوœ€و–°و”؟ç­–
            domestic_policy = {
                'monetary_policy': 'ç¨³هپ¥هپڈو‌¾',
                'fiscal_policy': 'ç§¯و‍پè´¢و”؟',
                'market_liquidity': 'هگˆçگ†ه……è£•',
                'industrial_policy': 'è®¾ه¤‡و›´و–°م€پن»¥و—§وچ¢و–°',  # ه¤§è§„و¨،è®¾ه¤‡و›´و–°و”؟ç­–
                'employment_policy': 'ç¨³ه°±ن¸ڑو”؟ç­–هٹ هٹ›',  # ه›½هٹ،é™¢ç¨³ه°±ن¸ڑو”؟ç­–
                'analysis': 'و”؟ç­–ç»„هگˆو‹³هڈ‘هٹ›ï¼Œç»ڈوµژç¨³ن¸­هگ‘ه¥½'
            }

            # è،Œن¸ڑو”؟ç­–و”¯وŒپ
            industry_policy = {
                'robot_policy': 'وœ؛ه™¨ن؛؛ن؛§ن¸ڑو”؟ç­–و”¯وŒپ',
                'chip_policy': 'ه›½ن؛§و›؟ن»£هٹ é€ںوژ¨è؟›',
                'AI_policy': 'ن؛؛ه·¥و™؛èƒ½هڈ‘ه±•è§„هˆ’',
                'low_altitude': 'ن½ژç©؛ç»ڈوµژهڈ‘ه±•è§„هˆ’'
            }

            macro_analysis = {
                'us_rate_cycle': us_rate_analysis,
                'domestic_policy': domestic_policy,
                'industry_policy': industry_policy,
                'global_liquidity_outlook': 'و”¹ه–„',
                'overall_macro_score': 0.75  # ه®ڈè§‚çژ¯ه¢ƒو•´ن½“هپڈç§¯و‍پ
            }

            print(
                f"âœ… ه®ڈè§‚هˆ†و‍گه®Œوˆگ: ç¾ژه›½{us_rate_analysis['trend']}, ه›½ه†…و”؟ç­–ç§¯و‍پ, ه®ڈè§‚è¯„هˆ†: {macro_analysis['overall_macro_score']:.2f}")
            return macro_analysis

        except Exception as e:
            print(f"â‌Œ ه®ڈè§‚هˆ†و‍گé”™è¯¯: {e}")
            return self._get_default_macro_analysis()

    def analyze_company_fundamentals(self, stock_code):
        """
        هˆ†و‍گه…¬هڈ¸هں؛وœ¬é‌¢ - é’ˆه¯¹ç‰¹ه®ڑè‚،ç¥¨
        """
        try:
            print(f"ًںڈ¢ هˆ†و‍گه…¬هڈ¸هں؛وœ¬é‌¢...")

            # هچ§é¾™ç”µé©±ç‰¹و®ٹهˆ†و‍گ
            if stock_code == '600580':
                fundamentals = {
                    'company_name': 'هچ§é¾™ç”µé©±',
                    'business_areas': ['ه·¥ن¸ڑç”µوœ؛', 'وœ؛ه™¨ن؛؛ه…³é”®éƒ¨ن»¶', 'èˆھç©؛ç”µوœ؛', 'و–°èƒ½و؛گو±½è½¦é©±هٹ¨'],
                    'recent_developments': [
                        'ن¸ژو™؛ه…ƒوœ؛ه™¨ن؛؛ه®‍çژ°هڈŒهگ‘وŒپè‚،ï¼Œوژ¨è؟›ه…·è؛«و™؛èƒ½وœ؛ه™¨ن؛؛وٹ€وœ¯ç ”هڈ‘',
                        'وˆگç«‹وµ™و±ںé¾™é£‍ç”µé©±ï¼Œن¸“و³¨èˆھç©؛ç”µوœ؛ن¸ڑهٹ،',
                        'هڈ‘ه¸ƒAIه¤–éھ¨éھ¼وœ؛ه™¨ن؛؛هڈٹçپµه·§و‰‹',
                        'ه¸ƒه±€é«کçˆ†هڈ‘ه…³èٹ‚و¨،ç»„م€پن¼؛وœچé©±هٹ¨ه™¨ç­‰ن؛؛ه½¢وœ؛ه™¨ن؛؛ه…³é”®éƒ¨ن»¶'
                    ],
                    'growth_drivers': [
                        'è®¾ه¤‡و›´و–°و”؟ç­–وژ¨هٹ¨ه·¥ن¸ڑç”µوœ؛éœ€و±‚',
                        'وœ؛ه™¨ن؛؛ن؛§ن¸ڑه؟«é€ںهڈ‘ه±•',
                        'ن½ژç©؛ç»ڈوµژو”؟ç­–و”¯وŒپ',
                        'ه‡؛وµ·وˆکç•¥هٹ é€ں'
                    ],
                    'risk_factors': [
                        'وœ؛ه™¨ن؛؛ن¸ڑهٹ،èگ¥و”¶هچ و¯”ن»…2.71%ï¼Œهچ و¯”è¾ƒن½ژ',
                        'ه·¥ن¸ڑéœ€و±‚و™¯و°”ه؛¦و³¢هٹ¨',
                        'هژںو–™ن»·و ¼و³¢هٹ¨é£ژé™©'
                    ],
                    'investment_rating': 'ç§¯و‍په…³و³¨',
                    'fundamental_score': 0.7
                }
            else:
                # ه…¶ن»–è‚،ç¥¨çڑ„هں؛ç،€هˆ†و‍گ
                fundamentals = {
                    'company_name': 'وœھçں¥',
                    'business_areas': [],
                    'recent_developments': [],
                    'growth_drivers': [],
                    'risk_factors': [],
                    'investment_rating': 'ن¸­و€§',
                    'fundamental_score': 0.5
                }

            print(f"âœ… هں؛وœ¬é‌¢هˆ†و‍گه®Œوˆگ: {fundamentals['company_name']}, è¯„هˆ†: {fundamentals['fundamental_score']:.2f}")
            return fundamentals

        except Exception as e:
            print(f"â‌Œ هں؛وœ¬é‌¢هˆ†و‍گé”™è¯¯: {e}")
            return self._get_default_fundamental_analysis()

    def _calculate_trend_strength(self, df):
        """è®،ç®—è¶‹هٹ؟ه¼؛ه؛¦"""
        if len(df) < 20:
            return 0.5

        ma_slope = (df['ma5'].iloc[-1] - df['ma5'].iloc[-20]) / df['ma5'].iloc[-20]
        price_slope = (df['close'].iloc[-1] - df['close'].iloc[-20]) / df['close'].iloc[-20]

        volume_trend = df['volume'].iloc[-5:].mean() / df['volume'].iloc[-10:-5].mean()

        strength = (ma_slope * 0.4 + price_slope * 0.4 + min(volume_trend - 1, 0.2) * 0.2)
        return max(0, min(1, strength * 10))

    def _get_default_market_analysis(self):
        return {
            'overall_is_main_uptrend': False,
            'overall_trend_strength': 0.5,
            'market_status': 'وœھçں¥',
            'detailed_analysis': {}
        }

    def _get_default_sector_analysis(self):
        return {
            'industry': 'وœھçں¥',
            'matched_sectors': [],
            'main_sector': {'sector': 'وœھçں¥', 'momentum': 0.5, 'description': ''},
            'is_sector_hot': False,
            'resonance_score': 0.5,
            'sector_count': 0
        }

    def _get_default_macro_analysis(self):
        return {
            'us_rate_cycle': {'trend': 'وœھçں¥', 'expected_cuts_2025': 0},
            'domestic_policy': {'monetary_policy': 'ن¸­و€§'},
            'overall_macro_score': 0.5
        }

    def _get_default_fundamental_analysis(self):
        return {
            'company_name': 'وœھçں¥',
            'business_areas': [],
            'recent_developments': [],
            'growth_drivers': [],
            'risk_factors': [],
            'investment_rating': 'ن¸­و€§',
            'fundamental_score': 0.5
        }


# ==================== ن¼کهŒ–çڑ„é¢„وµ‹ه¹³و»‘ه‡½و•° ====================
def smooth_prediction_results(prediction_df, historical_df, smooth_factor=0.3):
    """
    ًںژ¯ ن¼کهŒ–é¢„وµ‹ç»“و‍œçڑ„ه¹³و»‘ه¤„çگ†ï¼Œéپ؟ه…چه‰§çƒˆو³¢هٹ¨
    """
    print("ًں”„ ه؛”ç”¨é¢„وµ‹ç»“و‍œه¹³و»‘ه¤„çگ†...")

    smoothed_df = prediction_df.copy()

    # èژ·هڈ–هژ†هڈ²و•°وچ®çڑ„è¶‹هٹ؟
    recent_trend = calculate_recent_trend(historical_df)

    # ه¯¹ن»·و ¼ه؛ڈهˆ—è؟›è،Œه¹³و»‘
    price_columns = ['close', 'open', 'high', 'low']
    for col in price_columns:
        if col in smoothed_df.columns:
            original_values = smoothed_df[col].values

            # ه؛”ç”¨ç§»هٹ¨ه¹³ه‌‡ه¹³و»‘
            window_size = max(3, min(7, len(original_values) // 5))
            smoothed_values = pd.Series(original_values).rolling(
                window=window_size, center=True, min_periods=1
            ).mean()

            # ç»“هگˆهژ†هڈ²è¶‹هٹ؟è؟›è،Œه¾®è°ƒ
            trend_adjusted = smoothed_values * (1 + recent_trend * smooth_factor)

            smoothed_df[col] = trend_adjusted.values

    # ه¯¹وˆگن؛¤é‡ڈè؟›è،Œهگˆçگ†è°ƒو•´
    if 'volume' in smoothed_df.columns:
        hist_volume_mean = historical_df['volume'].tail(20).mean()
        current_volume = smoothed_df['volume'].values

        # ن؟‌وŒپوˆگن؛¤é‡ڈهœ¨هگˆçگ†èŒƒه›´ه†…
        volume_factor = 0.8 + 0.4 * np.random.random(len(current_volume))
        adjusted_volume = current_volume * volume_factor

        # ç،®ن؟‌وˆگن؛¤é‡ڈن¸چن¼ڑه¼‚ه¸¸و³¢هٹ¨
        volume_std = historical_df['volume'].tail(50).std()
        volume_min = hist_volume_mean * 0.3
        volume_max = hist_volume_mean * 3.0

        smoothed_df['volume'] = np.clip(adjusted_volume, volume_min, volume_max)

    print("âœ… é¢„وµ‹ç»“و‍œه¹³و»‘ه®Œوˆگ")
    return smoothed_df


def calculate_recent_trend(historical_df, lookback_days=20):
    """
    è®،ç®—è؟‘وœںن»·و ¼è¶‹هٹ؟
    """
    if len(historical_df) < lookback_days:
        lookback_days = len(historical_df)

    recent_prices = historical_df['close'].tail(lookback_days).values
    if len(recent_prices) < 2:
        return 0

    # è®،ç®—ç؛؟و€§ه›‍ه½’و–œçژ‡ن½œن¸؛è¶‹هٹ؟
    x = np.arange(len(recent_prices))
    slope = np.polyfit(x, recent_prices, 1)[0]

    # ه½’ن¸€هŒ–ن¸؛è¶‹هٹ؟ه¼؛ه؛¦ (-1 هˆ° 1)
    price_range = np.ptp(recent_prices)
    if price_range > 0:
        trend_strength = slope / price_range * len(recent_prices)
    else:
        trend_strength = 0

    return np.clip(trend_strength, -0.1, 0.1)  # é™گهˆ¶è¶‹هٹ؟ه¼؛ه؛¦


def apply_post_holiday_adjustment(prediction_df, future_dates, holiday_periods):
    """
    ًںژ¯ ن؟®ه¤چç‰ˆï¼ڑه؛”ç”¨èٹ‚هگژè°ƒو•´ï¼Œéپ؟ه…چه›½ه؛†هگژه¼‚ه¸¸ن¸‹è·Œ
    """
    print("ًں”„ ه؛”ç”¨èٹ‚هگژو—¥هژ†و•ˆه؛”è°ƒو•´...")

    adjusted_df = prediction_df.copy()

    for holiday in holiday_periods:
        holiday_start = pd.Timestamp(holiday['start'])
        holiday_end = pd.Timestamp(holiday['end'])
        adjustment_days = holiday['adjustment_days']
        effect_strength = holiday['effect_strength']

        # è®،ç®—è°ƒو•´وœںç»“و‌ںو—¥وœں
        adjustment_end = holiday_end + timedelta(days=adjustment_days)

        # و‰¾هˆ°هœ¨èٹ‚هگژè°ƒو•´وœںه†…çڑ„و—¥وœںç´¢ه¼•
        post_holiday_indices = []
        for i, date in enumerate(future_dates):
            if holiday_end <= date < adjustment_end:
                post_holiday_indices.append(i)

        # ه؛”ç”¨èٹ‚هگژو•ˆه؛”è°ƒو•´
        if post_holiday_indices:
            for col in ['close', 'open', 'high', 'low']:
                if col in adjusted_df.columns:
                    for idx in post_holiday_indices:
                        adjusted_df.iloc[idx][col] = adjusted_df.iloc[idx][col] * (1 + effect_strength)

    print("âœ… èٹ‚هگژè°ƒو•´ه®Œوˆگ")
    return adjusted_df


# ==================== ن»·و ¼هگˆçگ†و€§و£€وں¥ه‡½و•° ====================
def validate_prediction_results(historical_df, prediction_df, max_price_change=0.3):
    """
    ًںژ¯ éھŒè¯پé¢„وµ‹ç»“و‍œçڑ„هگˆçگ†و€§ï¼Œéپ؟ه…چه¼‚ه¸¸ن»·و ¼و³¢هٹ¨
    """
    print("ًں”چ éھŒè¯پé¢„وµ‹ç»“و‍œهگˆçگ†و€§...")

    validated_df = prediction_df.copy()
    current_price = historical_df['close'].iloc[-1]

    # و£€وں¥ن»·و ¼هˆ—çڑ„هگˆçگ†و€§
    price_columns = ['close', 'open', 'high', 'low']

    for col in price_columns:
        if col in validated_df.columns:
            # è®،ç®—وœ€ه¤§ه…پè®¸çڑ„ن»·و ¼هڈکهŒ–èŒƒه›´
            max_allowed_change = current_price * max_price_change

            # و£€وں¥و¯ڈن¸ھé¢„وµ‹ن»·و ¼
            for i in range(len(validated_df)):
                predicted_price = validated_df[col].iloc[i]

                # ه¦‚و‍œé¢„وµ‹ن»·و ¼è¶…ه‡؛هگˆçگ†èŒƒه›´ï¼Œè؟›è،Œن؟®و­£
                if abs(predicted_price - current_price) > max_allowed_change:
                    # هں؛ن؛ژهژ†هڈ²و³¢هٹ¨çژ‡è؟›è،Œن؟®و­£
                    correction_factor = 0.8 + 0.4 * np.random.random()
                    corrected_price = current_price * (1 + (predicted_price / current_price - 1) * correction_factor)
                    validated_df.iloc[i][col] = corrected_price

                    print(f"âڑ ï¸ڈ  ن؟®و­£ه¼‚ه¸¸{col}ن»·و ¼: {predicted_price:.2f} -> {corrected_price:.2f}")

    print("âœ… é¢„وµ‹ç»“و‍œéھŒè¯په®Œوˆگ")
    return validated_df


# ==================== GUIç‰ˆوœ¬é¢„وµ‹ه‡½و•° ====================
def run_comprehensive_prediction_gui(stock_code, stock_name, data_dir, pred_days, output_dir, history_years=1,
                                     progress_callback=None, result_callback=None):
    """
    GUIç‰ˆوœ¬çڑ„é¢„وµ‹ه‡½و•°
    """

    def update_progress(message):
        if progress_callback:
            progress_callback(message)
        print(message)

    def update_result(message):
        if result_callback:
            result_callback(message)
        print(message)

    try:
        # هˆ‌ه§‹هŒ–ه¸‚هœ؛هˆ†و‍گه™¨
        market_analyzer = EnhancedMarketFactorAnalyzer()

        update_progress(f"ًںژ¯ ه¼€ه§‹ {stock_name}({stock_code}) é¢„وµ‹وµپç¨‹")
        update_progress("=" * 50)

        # 1. èژ·هڈ–و•°وچ®
        update_progress("\nو­¥éھ¤1: èژ·هڈ–è‚،ç¥¨و•°وچ®...")
        success, csv_file_path = get_stock_data(stock_code, data_dir)
        if not success:
            update_result("â‌Œ و— و³•èژ·هڈ–è‚،ç¥¨و•°وچ®ï¼Œé¢„وµ‹ç»ˆو­¢")
            return False, "و— و³•èژ·هڈ–è‚،ç¥¨و•°وچ®"

        # 2. هٹ è½½و¨،ه‍‹ه’Œهˆ†è¯چه™¨
        update_progress("\nو­¥éھ¤2: هٹ è½½Kronosو¨،ه‍‹ه’Œهˆ†è¯چه™¨...")
        try:
            tokenizer = KronosTokenizer.from_pretrained("NeoQuasar/Kronos-Tokenizer-base")
            model = Kronos.from_pretrained("NeoQuasar/Kronos-base")
            update_progress("âœ… و¨،ه‍‹هٹ è½½ه®Œوˆگ - ن½؟ç”¨Kronos-baseو¨،ه‍‹")
        except Exception as e:
            error_msg = f"â‌Œ و¨،ه‍‹هٹ è½½ه¤±è´¥: {e}"
            update_result(error_msg)
            update_progress("âڑ ï¸ڈ é¢„وµ‹هٹںèƒ½ن¸چهڈ¯ç”¨ï¼Œè¯·و£€وں¥و¨،ه‍‹ه®‰è£…")
            return False, error_msg

        # 3. ه®‍ن¾‹هŒ–é¢„وµ‹ه™¨
        update_progress("و­¥éھ¤3: هˆ‌ه§‹هŒ–é¢„وµ‹ه™¨...")
        predictor = KronosPredictor(model, tokenizer, device="cuda:0", max_context=512)
        update_progress("âœ… é¢„وµ‹ه™¨هˆ‌ه§‹هŒ–ه®Œوˆگ")

        # 4. ه‡†ه¤‡و•°وچ®
        update_progress("و­¥éھ¤4: ه‡†ه¤‡è‚،ç¥¨و•°وچ®...")
        df = prepare_stock_data(csv_file_path, stock_code, history_years)

        # 5. è®،ç®—é¢„وµ‹هڈ‚و•°
        update_progress("و­¥éھ¤5: è®،ç®—é¢„وµ‹هڈ‚و•°...")
        lookback, pred_len = calculate_prediction_parameters(df, target_days=pred_days)

        if pred_len <= 0:
            update_result("â‌Œ و•°وچ®é‡ڈن¸چè¶³ï¼Œو— و³•è؟›è،Œé¢„وµ‹")
            return False, "و•°وچ®é‡ڈن¸چè¶³"

        update_progress(f"âœ… وœ€ç»ˆهڈ‚و•° - ه›‍çœ‹وœں: {lookback}, é¢„وµ‹وœں: {pred_len}")

        # 6. ه‡†ه¤‡è¾“ه…¥و•°وچ®
        update_progress("و­¥éھ¤6: ه‡†ه¤‡è¾“ه…¥و•°وچ®...")
        x_df = df.loc[-lookback:, ['open', 'high', 'low', 'close', 'volume', 'amount']].reset_index(drop=True)
        x_timestamp = df.loc[-lookback:, 'timestamps'].reset_index(drop=True)

        # ç”ںوˆگوœھو‌¥و—¥وœں - ًںژ¯ ن؟®ه¤چï¼ڑهڈھç”ںوˆگن؛¤وک“و—¥
        last_historical_date = df['timestamps'].iloc[-1]
        future_dates = generate_trading_dates_only(last_historical_date, pred_len)

        if len(future_dates) < pred_len:
            update_progress(f"âڑ ï¸ڈ è­¦ه‘ٹï¼ڑهڈھç”ںوˆگن؛† {len(future_dates)} ن¸ھن؛¤وک“و—¥ï¼Œه°‘ن؛ژè¯·و±‚çڑ„ {pred_len} ه¤©")
            pred_len = len(future_dates)

        update_progress(f"è¾“ه…¥و•°وچ®ه½¢çٹ¶: {x_df.shape}")
        update_progress(f"هژ†هڈ²و•°وچ®و—¶é—´èŒƒه›´: {x_timestamp.iloc[0]} هˆ° {x_timestamp.iloc[-1]}")
        if future_dates:
            update_progress(f"é¢„وµ‹و—¶é—´èŒƒه›´: {future_dates[0]} هˆ° {future_dates[-1]}")

        # 7. و‰§è،Œهں؛ç،€é¢„وµ‹
        update_progress("و­¥éھ¤7: و‰§è،Œهں؛ç،€ن»·و ¼é¢„وµ‹...")
        pred_df = predictor.predict(
            df=x_df,
            x_timestamp=x_timestamp,
            y_timestamp=pd.Series(future_dates),
            pred_len=pred_len,
            T=1.0,
            top_p=0.9,
            sample_count=1,
            verbose=True
        )

        update_progress("âœ… هں؛ç،€é¢„وµ‹ه®Œوˆگ")

        # ًںژ¯ و–°ه¢‍ï¼ڑه¯¹هں؛ç،€é¢„وµ‹è؟›è،Œهگˆçگ†و€§و£€وں¥
        update_progress("و­¥éھ¤7.2: éھŒè¯پé¢„وµ‹ç»“و‍œهگˆçگ†و€§...")
        historical_df_for_validation = df.loc[-lookback:].reset_index(drop=True)
        validated_pred_df = validate_prediction_results(historical_df_for_validation, pred_df)

        # ًںژ¯ و–°ه¢‍ï¼ڑه¯¹هں؛ç،€é¢„وµ‹è؟›è،Œه¹³و»‘ه¤„çگ†
        update_progress("و­¥éھ¤7.5: ه¯¹é¢„وµ‹ç»“و‍œè؟›è،Œه¹³و»‘ن¼کهŒ–...")
        smoothed_pred_df = smooth_prediction_results(validated_pred_df, historical_df_for_validation)

        # ًںژ¯ ن؟®ه¤چï¼ڑه؛”ç”¨èٹ‚هگژè°ƒو•´ï¼ˆç‰¹هˆ«وک¯ه›½ه؛†èٹ‚هگژï¼‰
        holiday_periods = [
            {
                'start': '2025-10-01',
                'end': '2025-10-09',  # ه›½ه؛†هگژç¬¬ن¸€ن¸ھن؛¤وک“و—¥ï¼ˆ10وœˆ9و—¥ه‘¨ه››ï¼‰
                'adjustment_days': 5,
                'effect_strength': 0.03  # èٹ‚هگژé€ڑه¸¸وœ‰و­£é‌¢و•ˆه؛”
            }
        ]

        adjusted_pred_df = apply_post_holiday_adjustment(smoothed_pred_df, future_dates, holiday_periods)

        # 8. ن½؟ç”¨ه¤ڑç»´ه؛¦ه¸‚هœ؛ه› ç´ ه¢‍ه¼؛é¢„وµ‹
        update_progress("و­¥éھ¤8: ه؛”ç”¨ه¤ڑç»´ه؛¦ه¸‚هœ؛ه› ç´ ه¢‍ه¼؛é¢„وµ‹...")
        enhanced_pred_df, enhancement_info = enhance_prediction_with_market_factors(
            df.loc[-lookback:].reset_index(drop=True),
            adjusted_pred_df,  # ن½؟ç”¨ه¹³و»‘è°ƒو•´هگژçڑ„é¢„وµ‹ç»“و‍œ
            stock_code,
            market_analyzer
        )

        # ه°†ه¢‍ه¼؛é¢„وµ‹ç»“و‍œو·»هٹ هˆ°ن؟،وپ¯ن¸­
        enhancement_info['enhanced_prediction'] = enhanced_pred_df

        # 9. هˆ›ه»؛ç»¼هگˆه¸‚هœ؛هˆ†و‍گوٹ¥ه‘ٹ
        update_progress("و­¥éھ¤9: هˆ›ه»؛ه¸‚هœ؛هˆ†و‍گوٹ¥ه‘ٹ...")
        market_report = create_comprehensive_market_report(enhancement_info, output_dir, stock_code)

        # 10. ç”ںوˆگé¢„وµ‹ه›¾è،¨
        update_progress("و­¥éھ¤10: ç”ںوˆگé¢„وµ‹ه›¾è،¨...")
        historical_df = df.loc[-lookback:].reset_index(drop=True)
        chart_path = plot_optimized_prediction_gui(
            historical_df, adjusted_pred_df, enhanced_pred_df, future_dates,
            stock_code, stock_name, output_dir, enhancement_info
        )

        # 11. ç”ںوˆگé¢„وµ‹وٹ¥ه‘ٹ
        update_progress("و­¥éھ¤11: ç”ںوˆگé¢„وµ‹وٹ¥ه‘ٹ...")
        if len(enhanced_pred_df) > 0:
            current_price = historical_df['close'].iloc[-1]
            base_predicted_price = adjusted_pred_df['close'].iloc[-1] if len(adjusted_pred_df) > 0 else current_price
            enhanced_predicted_price = enhanced_pred_df['close'].iloc[-1]

            base_change_pct = (base_predicted_price / current_price - 1) * 100
            enhanced_change_pct = (enhanced_predicted_price / current_price - 1) * 100

            # è¾“ه‡؛é¢„وµ‹ç»“و‍œ
            update_result(f"\nًں“ˆ {stock_name}({stock_code}) é¢„وµ‹وٹ¥ه‘ٹ")
            update_result("=" * 50)
            update_result(f"ه½“ه‰چن»·و ¼: {current_price:.2f} ه…ƒ")
            update_result(f"ه¹³و»‘é¢„وµ‹ن»·و ¼: {base_predicted_price:.2f} ه…ƒ ({base_change_pct:+.2f}%)")
            update_result(f"ه¢‍ه¼؛é¢„وµ‹ن»·و ¼: {enhanced_predicted_price:.2f} ه…ƒ ({enhanced_change_pct:+.2f}%)")
            update_result(f"ه¸‚هœ؛ه› ç´ è°ƒو•´ه› ه­گ: {enhancement_info['adjustment_factor']:.4f}")
            update_result(f"ه¤§ç›کçٹ¶و€پ: {enhancement_info['market_analysis']['market_status']}")
            update_result(f"و‌؟ه‌—ه…±وŒ¯: {enhancement_info['sector_analysis']['main_sector']['sector']}")
            update_result(f"ه®ڈè§‚çژ¯ه¢ƒ: ç¾ژه›½{enhancement_info['macro_analysis']['us_rate_cycle']['trend']}")
            update_result(f"ه…¬هڈ¸è¯„ç؛§: {enhancement_info['fundamental_analysis']['investment_rating']}")

            # ن؟‌ه­کè¯¦ç»†é¢„وµ‹و•°وچ®
            prediction_details = pd.DataFrame({
                'و—¥وœں': future_dates,
                'ه¹³و»‘é¢„وµ‹و”¶ç›کن»·': adjusted_pred_df['close'].values if len(
                    adjusted_pred_df) > 0 else [current_price] * len(future_dates),
                'ه¢‍ه¼؛é¢„وµ‹و”¶ç›کن»·': enhanced_pred_df['close'].values,
                'é¢„وµ‹وˆگن؛¤é‡ڈ': enhanced_pred_df['volume'].values
            })

            prediction_file = os.path.join(output_dir, f'{stock_code}_comprehensive_predictions.csv')
            prediction_details.to_csv(prediction_file, index=False, encoding='utf-8-sig')
            update_progress(f"ًں’¾ è¯¦ç»†é¢„وµ‹و•°وچ®ه·²ن؟‌ه­ک: {prediction_file}")

        update_progress(f"\nًںژ‰ {stock_name}({stock_code}) é¢„وµ‹ه®Œوˆگ!")
        update_progress(f"ًں“ٹ é¢„وµ‹ه›¾è،¨: {chart_path}")

        return True, "é¢„وµ‹ه®Œوˆگ"

    except Exception as e:
        error_msg = f"â‌Œ é¢„وµ‹è؟‡ç¨‹ن¸­ه‡؛çژ°é”™è¯¯: {e}"
        update_result(error_msg)
        import traceback
        traceback.print_exc()
        return False, error_msg


def enhance_prediction_with_market_factors(historical_df, prediction_df, stock_code, market_analyzer):
    """
    ن½؟ç”¨ه¸‚هœ؛ه› ç´ ه¢‍ه¼؛é¢„وµ‹ç»“و‍œ
    """
    print("\nًںژ¯ ن½؟ç”¨ه¸‚هœ؛ه› ç´ ه¢‍ه¼؛é¢„وµ‹...")

    # èژ·هڈ–هگ„ç±»ه¸‚هœ؛هˆ†و‍گ
    market_analysis = market_analyzer.analyze_market_trend()
    sector_analysis = market_analyzer.analyze_sector_resonance(stock_code)
    macro_analysis = market_analyzer.analyze_macro_factors()
    fundamental_analysis = market_analyzer.analyze_company_fundamentals(stock_code)

    # è®،ç®—ç»¼هگˆè°ƒو•´ه› ه­گ
    adjustment_factor = calculate_enhanced_adjustment_factor(
        market_analysis, sector_analysis, macro_analysis, fundamental_analysis
    )

    print(f"ًں“ˆ ç»¼هگˆè°ƒو•´ه› ه­گ: {adjustment_factor:.4f}")

    # ه؛”ç”¨è°ƒو•´هˆ°é¢„وµ‹ç»“و‍œ
    enhanced_prediction = prediction_df.copy()

    # ه¯¹ن»·و ¼é¢„وµ‹è؟›è،Œè°ƒو•´
    price_columns = ['close', 'open', 'high', 'low']
    for col in price_columns:
        if col in enhanced_prediction.columns:
            enhanced_prediction[col] = enhanced_prediction[col] * adjustment_factor

    # ه¯¹وˆگن؛¤é‡ڈè؟›è،Œè°ƒو•´
    if 'volume' in enhanced_prediction.columns:
        volume_adjustment = 1 + (adjustment_factor - 1) * 0.3
        enhanced_prediction['volume'] = enhanced_prediction['volume'] * volume_adjustment

    return enhanced_prediction, {
        'market_analysis': market_analysis,
        'sector_analysis': sector_analysis,
        'macro_analysis': macro_analysis,
        'fundamental_analysis': fundamental_analysis,
        'adjustment_factor': adjustment_factor
    }


def calculate_enhanced_adjustment_factor(market_analysis, sector_analysis, macro_analysis, fundamental_analysis):
    """
    è®،ç®—هں؛ن؛ژه¤ڑç»´ه؛¦ه¸‚هœ؛ه› ç´ çڑ„è°ƒو•´ه› ه­گ
    """
    base_factor = 1.0

    # 1. ه¤§ç›کè¶‹هٹ؟ه½±ه“چ (و‌ƒé‡چ25%)
    if market_analysis['overall_is_main_uptrend']:
        trend_strength = market_analysis['overall_trend_strength']
        base_factor *= (1 + trend_strength * 0.08)
    else:
        trend_strength = market_analysis['overall_trend_strength']
        base_factor *= (1 + (trend_strength - 0.5) * 0.04)

    # 2. و‌؟ه‌—ه…±وŒ¯ه½±ه“چ (و‌ƒé‡چ25%)
    resonance_score = sector_analysis['resonance_score']
    sector_count = sector_analysis['sector_count']

    if sector_analysis['is_sector_hot']:
        base_factor *= (1 + resonance_score * 0.06 + min(sector_count * 0.01, 0.03))
    else:
        base_factor *= (1 + (resonance_score - 0.5) * 0.02)

    # 3. ه®ڈè§‚ه› ç´ ه½±ه“چ (و‌ƒé‡چ20%)
    macro_score = macro_analysis['overall_macro_score']
    base_factor *= (1 + (macro_score - 0.5) * 0.06)

    # 4. ç¾ژه›½é™چوپ¯ه‘¨وœںç‰¹و®ٹه½±ه“چ (و‌ƒé‡چ10%)
    us_rate_trend = macro_analysis['us_rate_cycle']['trend']
    if us_rate_trend == 'é™چوپ¯ه‘¨وœں':
        expected_cuts = macro_analysis['us_rate_cycle']['expected_cuts_2025']
        base_factor *= (1 + expected_cuts * 0.015)

    # 5. ه…¬هڈ¸هں؛وœ¬é‌¢ه½±ه“چ (و‌ƒé‡چ20%)
    fundamental_score = fundamental_analysis['fundamental_score']
    base_factor *= (1 + (fundamental_score - 0.5) * 0.08)

    # ًںژ¯ é™گهˆ¶è°ƒو•´ه¹…ه؛¦هœ¨و›´هگˆçگ†èŒƒه›´ه†… (0.9 ~ 1.1)ï¼Œéپ؟ه…چè؟‡ه؛¦è°ƒو•´
    return max(0.9, min(1.1, base_factor))


def create_comprehensive_market_report(enhancement_info, output_dir, stock_code):
    """
    هˆ›ه»؛ç»¼هگˆه¸‚هœ؛هˆ†و‍گوٹ¥ه‘ٹ
    """
    report = {
        'timestamp': datetime.now().strftime('%Y-%m-%d %H:%M:%S'),
        'stock_code': stock_code,
        'market_analysis': enhancement_info['market_analysis'],
        'sector_analysis': enhancement_info['sector_analysis'],
        'macro_analysis': enhancement_info['macro_analysis'],
        'fundamental_analysis': enhancement_info['fundamental_analysis'],
        'adjustment_factor': enhancement_info['adjustment_factor']
    }

    # ن؟‌ه­کوٹ¥ه‘ٹ
    report_file = os.path.join(output_dir, f'{stock_code}_comprehensive_analysis_report.json')
    with open(report_file, 'w', encoding='utf-8') as f:
        json.dump(report, f, ensure_ascii=False, indent=2)

    print(f"ًں“‹ ç»¼هگˆهˆ†و‍گوٹ¥ه‘ٹه·²ن؟‌ه­ک: {report_file}")
    return report


def plot_optimized_prediction_gui(historical_df, base_pred_df, enhanced_pred_df, future_trading_dates,
                                  stock_code, stock_name, output_dir, enhancement_info=None):
    """
    ًںژ¯ ن¼کهŒ–ç‰ˆï¼ڑو¸…و™°وک¾ç¤؛و¯ڈن¸ھن؛¤وک“و—¥çڑ„é¢„وµ‹ه›¾è،¨
    """
    ensure_output_directory(output_dir)

    # è®¾ç½®é…چè‰²
    colors = {
        'historical': '#1f77b4',
        'prediction': '#ff7f0e',
        'enhanced': '#2ca02c',
        'background': '#f8f9fa',
        'grid': '#e9ecef'
    }

    # هˆ›ه»؛ه›¾è،¨
    fig, ((ax1, ax2), (ax3, ax4)) = plt.subplots(2, 2, figsize=(16, 12))
    fig.suptitle(f'{stock_name}({stock_code}) - ن¼کهŒ–ç‰ˆن؛¤وک“و—¥é¢„وµ‹ه›¾è،¨', fontsize=16, fontweight='bold')

    # è®¾ç½®èƒŒو™¯è‰²
    fig.patch.set_facecolor('white')
    for ax in [ax1, ax2, ax3, ax4]:
        ax.set_facecolor(colors['background'])

    # ًںژ¯ ن¼کهŒ–1: ن½؟ç”¨ه®‍é™…و—¥وœںن½œن¸؛xè½´ï¼Œن½†هڈھوک¾ç¤؛ن؛¤وک“و—¥
    all_dates = list(historical_df['timestamps']) + future_trading_dates

    # 1. ن¸»ن»·و ¼ه›¾è،¨
    current_price = historical_df['close'].iloc[-1]

    # ç»کهˆ¶هژ†هڈ²ن»·و ¼
    ax1.plot(historical_df['timestamps'], historical_df['close'],
             color=colors['historical'], linewidth=2.5, label='هژ†هڈ²ن»·و ¼')

    # ç»کهˆ¶é¢„وµ‹ن»·و ¼
    if len(future_trading_dates) > 0:
        # ç»کهˆ¶هں؛ç،€é¢„وµ‹
        ax1.plot(future_trading_dates, base_pred_df['close'],
                 color=colors['prediction'], linewidth=2, label='ه¹³و»‘é¢„وµ‹', linestyle='--')

        # ç»کهˆ¶ه¢‍ه¼؛é¢„وµ‹
        ax1.plot(future_trading_dates, enhanced_pred_df['close'],
                 color=colors['enhanced'], linewidth=2.5, label='ه¢‍ه¼؛é¢„وµ‹')

        # ًںژ¯ ن؟®ه¤چï¼ڑن½؟ç”¨و›´ه®‰ه…¨çڑ„ه…³é”®و—¥وœںو ‡è®°
        mark_key_dates_safe(ax1, future_trading_dates, enhanced_pred_df)

    ax1.set_ylabel('و”¶ç›کن»· (ه…ƒ)', fontsize=12, fontweight='bold')
    ax1.legend(loc='upper left', fontsize=10)
    ax1.grid(True, color=colors['grid'], alpha=0.7)
    ax1.set_title(f'ن»·و ¼èµ°هٹ؟é¢„وµ‹ - ه½“ه‰چن»·: {current_price:.2f}ه…ƒ', fontweight='bold', fontsize=13)

    # ًںژ¯ ن¼کهŒ–2: ن½؟ç”¨و¯ڈه‘¨و ‡è®°ï¼Œéپ؟ه…چè؟‡ن؛ژه¯†é›†
    ax1.xaxis.set_major_formatter(mdates.DateFormatter('%m-%d'))
    ax1.xaxis.set_major_locator(mdates.WeekdayLocator(byweekday=mdates.MO, interval=2))  # و¯ڈن¸¤ه‘¨ن¸€ن¸ھو ‡è®°
    plt.setp(ax1.xaxis.get_majorticklabels(), rotation=45, fontsize=9)

    # 2. وˆگن؛¤é‡ڈه›¾è،¨
    ax2.bar(historical_df['timestamps'], historical_df['volume'],
            alpha=0.6, color=colors['historical'], label='هژ†هڈ²وˆگن؛¤é‡ڈ')

    if len(future_trading_dates) > 0:
        ax2.bar(future_trading_dates, enhanced_pred_df['volume'],
                alpha=0.6, color=colors['enhanced'], label='é¢„وµ‹وˆگن؛¤é‡ڈ')

    ax2.set_ylabel('وˆگن؛¤é‡ڈ', fontsize=12, fontweight='bold')
    ax2.legend(loc='upper left', fontsize=10)
    ax2.grid(True, color=colors['grid'], alpha=0.7)
    ax2.set_title('وˆگن؛¤é‡ڈé¢„وµ‹', fontweight='bold', fontsize=13)
    ax2.xaxis.set_major_formatter(mdates.DateFormatter('%m-%d'))
    ax2.xaxis.set_major_locator(mdates.WeekdayLocator(byweekday=mdates.MO, interval=2))
    plt.setp(ax2.xaxis.get_majorticklabels(), rotation=45, fontsize=9)

    # 3. ن»·و ¼هڈکهŒ–çژ‡ه›¾è،¨
    ax3.plot(historical_df['timestamps'], historical_df['close'].pct_change() * 100,
             color=colors['historical'], linewidth=1.5, label='هژ†هڈ²و¶¨è·Œه¹…', alpha=0.7)

    if len(future_trading_dates) > 0:
        pred_returns = enhanced_pred_df['close'].pct_change() * 100
        ax3.plot(future_trading_dates, pred_returns,
                 color=colors['enhanced'], linewidth=2, label='é¢„وµ‹و¶¨è·Œه¹…')

        # و·»هٹ é›¶ç؛؟هڈ‚è€ƒ
        ax3.axhline(y=0, color='red', linestyle='-', alpha=0.3, linewidth=1)

    ax3.set_ylabel('و—¥و¶¨è·Œه¹… (%)', fontsize=12, fontweight='bold')
    ax3.legend(loc='upper left', fontsize=10)
    ax3.grid(True, color=colors['grid'], alpha=0.7)
    ax3.set_title('ن»·و ¼هڈکهŒ–çژ‡هˆ†و‍گ', fontweight='bold', fontsize=13)
    ax3.xaxis.set_major_formatter(mdates.DateFormatter('%m-%d'))
    ax3.xaxis.set_major_locator(mdates.WeekdayLocator(byweekday=mdates.MO, interval=2))
    plt.setp(ax3.xaxis.get_majorticklabels(), rotation=45, fontsize=9)

    # 4. ه¸‚هœ؛ه› ç´ هˆ†و‍گ
    if enhancement_info:
        factors = ['ه¤§ç›کè¶‹هٹ؟', 'و‌؟ه‌—ه…±وŒ¯', 'ه®ڈè§‚çژ¯ه¢ƒ', 'ç¾ژه›½é™چوپ¯', 'هں؛وœ¬é‌¢']
        scores = [
            enhancement_info['market_analysis']['overall_trend_strength'],
            enhancement_info['sector_analysis']['resonance_score'],
            enhancement_info['macro_analysis']['overall_macro_score'],
            0.7 if enhancement_info['macro_analysis']['us_rate_cycle']['trend'] == 'é™چوپ¯ه‘¨وœں' else 0.3,
            enhancement_info['fundamental_analysis']['fundamental_score']
        ]

        colors_bars = [colors['historical'], colors['prediction'], colors['enhanced'], '#f39c12', '#9b59b6']

        bars = ax4.bar(factors, scores, color=colors_bars, alpha=0.8, edgecolor='black', linewidth=1)
        ax4.set_ylim(0, 1)
        ax4.set_ylabel('è¯„هˆ†', fontsize=12, fontweight='bold')
        ax4.set_title('ه¸‚هœ؛ه› ç´ è¯„هˆ†هˆ†و‍گ', fontweight='bold', fontsize=13)
        ax4.grid(True, alpha=0.3, axis='y')

        # هœ¨وں±çٹ¶ه›¾ن¸ٹوک¾ç¤؛ه…·ن½“و•°ه€¼
        for i, (bar, score) in enumerate(zip(bars, scores)):
            height = bar.get_height()
            ax4.text(bar.get_x() + bar.get_width() / 2., height + 0.02,
                     f'{score:.2f}', ha='center', va='bottom', fontsize=10, fontweight='bold')

        # و·»هٹ ه¹³ه‌‡ç؛؟
        avg_score = np.mean(scores)
        ax4.axhline(y=avg_score, color='red', linestyle='--', alpha=0.7,
                    label=f'ه¹³ه‌‡هˆ†: {avg_score:.2f}')
        ax4.legend(loc='upper right', fontsize=9)

    plt.tight_layout()

    # ن؟‌ه­که›¾ç‰‡
    chart_filename = os.path.join(output_dir, f'{stock_code}_optimized_prediction.png')
    plt.savefig(chart_filename, dpi=300, bbox_inches='tight', facecolor='white')
    plt.close()

    print(f"ًں“ٹ ن¼کهŒ–ç‰ˆé¢„وµ‹ه›¾è،¨ه·²ن؟‌ه­ک: {chart_filename}")
    return chart_filename


def mark_key_dates_safe(ax, future_dates, pred_df):
    """
    ًںژ¯ ه®‰ه…¨ç‰ˆï¼ڑو ‡è®°ه…³é”®و—¥وœںه’Œن»·و ¼ç‚¹ï¼Œéپ؟ه…چç±»ه‍‹é”™è¯¯
    """
    if len(future_dates) == 0 or len(pred_df) == 0:
        return

    try:
        # é‡چç½®ç´¢ه¼•ç،®ن؟‌ن½؟ç”¨و•´و•°ç´¢ه¼•
        pred_df_reset = pred_df.reset_index(drop=True)

        # èژ·هڈ–وœ€é«کç‚¹ه’Œوœ€ن½ژç‚¹çڑ„و•´و•°ç´¢ه¼•
        if hasattr(pred_df_reset['close'], 'idxmax'):
            max_idx = pred_df_reset['close'].idxmax()
            min_idx = pred_df_reset['close'].idxmin()
        else:
            # ه¤‡ç”¨و–¹و³•
            max_idx = np.argmax(pred_df_reset['close'].values)
            min_idx = np.argmin(pred_df_reset['close'].values)

        # ç،®ن؟‌ç´¢ه¼•هœ¨وœ‰و•ˆèŒƒه›´ه†…
        max_idx = min(int(max_idx), len(future_dates) - 1)
        min_idx = min(int(min_idx), len(future_dates) - 1)

        # و ‡è®°وœ€é«کç‚¹
        if 0 <= max_idx < len(future_dates):
            max_price = pred_df_reset['close'].iloc[max_idx]
            ax.plot(future_dates[max_idx], max_price,
                    'v', color='red', markersize=8, label=f'وœ€é«کç‚¹: {max_price:.2f}')

        # و ‡è®°وœ€ن½ژç‚¹
        if 0 <= min_idx < len(future_dates):
            min_price = pred_df_reset['close'].iloc[min_idx]
            ax.plot(future_dates[min_idx], min_price,
                    '^', color='green', markersize=8, label=f'وœ€ن½ژç‚¹: {min_price:.2f}')

        # و ‡è®°é¢„وµ‹ç»“و‌ںç‚¹
        if len(future_dates) > 0:
            final_price = pred_df_reset['close'].iloc[-1]
            ax.plot(future_dates[-1], final_price,
                    's', color='blue', markersize=6, label=f'وœ€ç»ˆé¢„وµ‹: {final_price:.2f}')

    except Exception as e:
        print(f"âڑ ï¸ڈ و ‡è®°ه…³é”®و—¥وœںو—¶ه‡؛çژ°é”™è¯¯: {e}")
        # ه¦‚و‍œه‡؛é”™ï¼Œè·³è؟‡و ‡è®°ن½†ن¸چه½±ه“چو•´ن½“وµپç¨‹


# ==================== ن¸»ه‡½و•° ====================
def main():
    """ن¸»ه‡½و•°ï¼ڑهگ¯هٹ¨GUIç•Œé‌¢"""
    root = tk.Tk()
    app = StockPredictorGUI(root)
    root.mainloop()


if __name__ == "__main__":
    main()

========== Kronos-master\examples\prediction_wo_vol_example.py ==========
import pandas as pd
import matplotlib.pyplot as plt
import sys
sys.path.append("../")
from model import Kronos, KronosTokenizer, KronosPredictor


def plot_prediction(kline_df, pred_df):
    pred_df.index = kline_df.index[-pred_df.shape[0]:]
    sr_close = kline_df['close']
    sr_pred_close = pred_df['close']
    sr_close.name = 'Ground Truth'
    sr_pred_close.name = "Prediction"

    close_df = pd.concat([sr_close, sr_pred_close], axis=1)

    fig, ax = plt.subplots(1, 1, figsize=(8, 4))

    ax.plot(close_df['Ground Truth'], label='Ground Truth', color='blue', linewidth=1.5)
    ax.plot(close_df['Prediction'], label='Prediction', color='red', linewidth=1.5)
    ax.set_ylabel('Close Price', fontsize=14)
    ax.legend(loc='lower left', fontsize=12)
    ax.grid(True)

    plt.tight_layout()
    plt.show()


# 1. Load Model and Tokenizer
tokenizer = KronosTokenizer.from_pretrained("NeoQuasar/Kronos-Tokenizer-base")
model = Kronos.from_pretrained("NeoQuasar/Kronos-small")

# 2. Instantiate Predictor
predictor = KronosPredictor(model, tokenizer, device="cuda:0", max_context=512)

# 3. Prepare Data
df = pd.read_csv("./data/XSHG_5min_600977.csv")
df['timestamps'] = pd.to_datetime(df['timestamps'])

lookback = 400
pred_len = 120

x_df = df.loc[:lookback-1, ['open', 'high', 'low', 'close']]
x_timestamp = df.loc[:lookback-1, 'timestamps']
y_timestamp = df.loc[lookback:lookback+pred_len-1, 'timestamps']

# 4. Make Prediction
pred_df = predictor.predict(
    df=x_df,
    x_timestamp=x_timestamp,
    y_timestamp=y_timestamp,
    pred_len=pred_len,
    T=1.0,
    top_p=0.9,
    sample_count=1,
    verbose=True
)

# 5. Visualize Results
print("Forecasted Data Head:")
print(pred_df.head())

# Combine historical and forecasted data for plotting
kline_df = df.loc[:lookback+pred_len-1]

# visualize
plot_prediction(kline_df, pred_df)


========== Kronos-master\finetune\train_predictor.py ==========
import os
import sys
import json
import time
from time import gmtime, strftime
import torch.distributed as dist
import torch
from torch.utils.data import DataLoader
from torch.utils.data.distributed import DistributedSampler
from torch.nn.parallel import DistributedDataParallel as DDP

import comet_ml

# Ensure project root is in path
sys.path.append('../')
from config import Config
from dataset import QlibDataset
from model.kronos import KronosTokenizer, Kronos
# Import shared utilities
from utils.training_utils import (
    setup_ddp,
    cleanup_ddp,
    set_seed,
    get_model_size,
    format_time
)


def create_dataloaders(config: dict, rank: int, world_size: int):
    """
    Creates and returns distributed dataloaders for training and validation.

    Args:
        config (dict): A dictionary of configuration parameters.
        rank (int): The global rank of the current process.
        world_size (int): The total number of processes.

    Returns:
        tuple: (train_loader, val_loader, train_dataset, valid_dataset).
    """
    print(f"[Rank {rank}] Creating distributed dataloaders...")
    train_dataset = QlibDataset('train')
    valid_dataset = QlibDataset('val')
    print(f"[Rank {rank}] Train dataset size: {len(train_dataset)}, Validation dataset size: {len(valid_dataset)}")

    train_sampler = DistributedSampler(train_dataset, num_replicas=world_size, rank=rank, shuffle=True)
    val_sampler = DistributedSampler(valid_dataset, num_replicas=world_size, rank=rank, shuffle=False)

    train_loader = DataLoader(
        train_dataset, batch_size=config['batch_size'], sampler=train_sampler,
        num_workers=config.get('num_workers', 2), pin_memory=True, drop_last=True
    )
    val_loader = DataLoader(
        valid_dataset, batch_size=config['batch_size'], sampler=val_sampler,
        num_workers=config.get('num_workers', 2), pin_memory=True, drop_last=False
    )
    return train_loader, val_loader, train_dataset, valid_dataset


def train_model(model, tokenizer, device, config, save_dir, logger, rank, world_size):
    """
    The main training and validation loop for the predictor.
    """
    start_time = time.time()
    if rank == 0:
        effective_bs = config['batch_size'] * world_size
        print(f"Effective BATCHSIZE per GPU: {config['batch_size']}, Total: {effective_bs}")

    train_loader, val_loader, train_dataset, valid_dataset = create_dataloaders(config, rank, world_size)

    optimizer = torch.optim.AdamW(
        model.parameters(),
        lr=config['predictor_learning_rate'],
        betas=(config['adam_beta1'], config['adam_beta2']),
        weight_decay=config['adam_weight_decay']
    )
    scheduler = torch.optim.lr_scheduler.OneCycleLR(
        optimizer, max_lr=config['predictor_learning_rate'],
        steps_per_epoch=len(train_loader), epochs=config['epochs'],
        pct_start=0.03, div_factor=10
    )

    best_val_loss = float('inf')
    dt_result = {}
    batch_idx_global = 0

    for epoch_idx in range(config['epochs']):
        epoch_start_time = time.time()
        model.train()
        train_loader.sampler.set_epoch(epoch_idx)

        train_dataset.set_epoch_seed(epoch_idx * 10000 + rank)
        valid_dataset.set_epoch_seed(0)

        for i, (batch_x, batch_x_stamp) in enumerate(train_loader):
            batch_x = batch_x.to(device, non_blocking=True)
            batch_x_stamp = batch_x_stamp.to(device, non_blocking=True)

            # Tokenize input data on-the-fly
            with torch.no_grad():
                token_seq_0, token_seq_1 = tokenizer.encode(batch_x, half=True)

            # Prepare inputs and targets for the language model
            token_in = [token_seq_0[:, :-1], token_seq_1[:, :-1]]
            token_out = [token_seq_0[:, 1:], token_seq_1[:, 1:]]

            # Forward pass and loss calculation
            logits = model(token_in[0], token_in[1], batch_x_stamp[:, :-1, :])
            loss, s1_loss, s2_loss = model.module.head.compute_loss(logits[0], logits[1], token_out[0], token_out[1])

            # Backward pass and optimization
            optimizer.zero_grad()
            loss.backward()
            torch.nn.utils.clip_grad_norm_(model.parameters(), max_norm=3.0)
            optimizer.step()
            scheduler.step()

            # Logging (Master Process Only)
            if rank == 0 and (batch_idx_global + 1) % config['log_interval'] == 0:
                lr = optimizer.param_groups[0]['lr']
                print(
                    f"[Rank {rank}, Epoch {epoch_idx + 1}/{config['epochs']}, Step {i + 1}/{len(train_loader)}] "
                    f"LR {lr:.6f}, Loss: {loss.item():.4f}"
                )
            if rank == 0 and logger:
                lr = optimizer.param_groups[0]['lr']
                logger.log_metric('train_predictor_loss_batch', loss.item(), step=batch_idx_global)
                logger.log_metric('train_S1_loss_each_batch', s1_loss.item(), step=batch_idx_global)
                logger.log_metric('train_S2_loss_each_batch', s2_loss.item(), step=batch_idx_global)
                logger.log_metric('predictor_learning_rate', lr, step=batch_idx_global)

            batch_idx_global += 1

        # --- Validation Loop ---
        model.eval()
        tot_val_loss_sum_rank = 0.0
        val_batches_processed_rank = 0
        with torch.no_grad():
            for batch_x, batch_x_stamp in val_loader:
                batch_x = batch_x.to(device, non_blocking=True)
                batch_x_stamp = batch_x_stamp.to(device, non_blocking=True)

                token_seq_0, token_seq_1 = tokenizer.encode(batch_x, half=True)
                token_in = [token_seq_0[:, :-1], token_seq_1[:, :-1]]
                token_out = [token_seq_0[:, 1:], token_seq_1[:, 1:]]

                logits = model(token_in[0], token_in[1], batch_x_stamp[:, :-1, :])
                val_loss, _, _ = model.module.head.compute_loss(logits[0], logits[1], token_out[0], token_out[1])

                tot_val_loss_sum_rank += val_loss.item()
                val_batches_processed_rank += 1

        # Reduce validation metrics
        val_loss_sum_tensor = torch.tensor(tot_val_loss_sum_rank, device=device)
        val_batches_tensor = torch.tensor(val_batches_processed_rank, device=device)
        dist.all_reduce(val_loss_sum_tensor, op=dist.ReduceOp.SUM)
        dist.all_reduce(val_batches_tensor, op=dist.ReduceOp.SUM)

        avg_val_loss = val_loss_sum_tensor.item() / val_batches_tensor.item() if val_batches_tensor.item() > 0 else 0

        # --- End of Epoch Summary & Checkpointing (Master Process Only) ---
        if rank == 0:
            print(f"\n--- Epoch {epoch_idx + 1}/{config['epochs']} Summary ---")
            print(f"Validation Loss: {avg_val_loss:.4f}")
            print(f"Time This Epoch: {format_time(time.time() - epoch_start_time)}")
            print(f"Total Time Elapsed: {format_time(time.time() - start_time)}\n")
            if logger:
                logger.log_metric('val_predictor_loss_epoch', avg_val_loss, epoch=epoch_idx)

            if avg_val_loss < best_val_loss:
                best_val_loss = avg_val_loss
                save_path = f"{save_dir}/checkpoints/best_model"
                model.module.save_pretrained(save_path)
                print(f"Best model saved to {save_path} (Val Loss: {best_val_loss:.4f})")

        dist.barrier()

    dt_result['best_val_loss'] = best_val_loss
    return dt_result


def main(config: dict):
    """Main function to orchestrate the DDP training process."""
    rank, world_size, local_rank = setup_ddp()
    device = torch.device(f"cuda:{local_rank}")
    set_seed(config['seed'], rank)

    save_dir = os.path.join(config['save_path'], config['predictor_save_folder_name'])

    # Logger and summary setup (master process only)
    comet_logger, master_summary = None, {}
    if rank == 0:
        os.makedirs(os.path.join(save_dir, 'checkpoints'), exist_ok=True)
        master_summary = {
            'start_time': strftime("%Y-%m-%dT%H-%M-%S", gmtime()),
            'save_directory': save_dir,
            'world_size': world_size,
        }
        if config['use_comet']:
            comet_logger = comet_ml.Experiment(
                api_key=config['comet_config']['api_key'],
                project_name=config['comet_config']['project_name'],
                workspace=config['comet_config']['workspace'],
            )
            comet_logger.add_tag(config['comet_tag'])
            comet_logger.set_name(config['comet_name'])
            comet_logger.log_parameters(config)
            print("Comet Logger Initialized.")

    dist.barrier()

    # Model Initialization
    tokenizer = KronosTokenizer.from_pretrained(config['finetuned_tokenizer_path'])
    tokenizer.eval().to(device)

    model = Kronos.from_pretrained(config['pretrained_predictor_path'])
    model.to(device)
    model = DDP(model, device_ids=[local_rank], find_unused_parameters=False)

    if rank == 0:
        print(f"Predictor Model Size: {get_model_size(model.module)}")

    # Start Training
    dt_result = train_model(
        model, tokenizer, device, config, save_dir, comet_logger, rank, world_size
    )

    if rank == 0:
        master_summary['final_result'] = dt_result
        with open(os.path.join(save_dir, 'summary.json'), 'w') as f:
            json.dump(master_summary, f, indent=4)
        print('Training finished. Summary file saved.')
        if comet_logger: comet_logger.end()

    cleanup_ddp()


if __name__ == '__main__':
    # Usage: torchrun --standalone --nproc_per_node=NUM_GPUS train_predictor.py
    if "WORLD_SIZE" not in os.environ:
        raise RuntimeError("This script must be launched with `torchrun`.")

    config_instance = Config()
    main(config_instance.__dict__)

========== lstm_forecaster.py ==========
# lstm_forecaster.py
"""LSTM OHLC forecaster with leakage-safe chronological training and safe checkpoints."""
import json
import os
import urllib.request

import numpy as np
import torch
import torch.nn as nn
from torch.utils.data import DataLoader, TensorDataset


class LSTMPredictor(nn.Module):
    def __init__(self, input_size=5, hidden_size=64, num_layers=2, output_size=4):
        super().__init__()
        self.lstm = nn.LSTM(input_size, hidden_size, num_layers, batch_first=True, dropout=0.2)
        self.fc = nn.Linear(hidden_size, output_size)

    def forward(self, x):
        out, _ = self.lstm(x)
        return self.fc(out[:, -1, :])


BASE_DIR = os.path.dirname(os.path.abspath(__file__))
MODEL_PATH = os.path.join(BASE_DIR, "lstm_model.pth")
SEQ_LEN = 30
DEVICE = torch.device("cuda" if torch.cuda.is_available() else "cpu")


def fetch_training_data(symbol="BTCUSDT", limit=1000):
    """Fetch public 15m futures candles. No exchange account credentials are used."""
    try:
        url = f"https://fapi.binance.com/fapi/v1/klines?symbol={symbol}&interval=15m&limit={limit}"
        req = urllib.request.Request(url, headers={"User-Agent": "BitKingPro/1.0"})
        with urllib.request.urlopen(req, timeout=15) as response:
            data = json.loads(response.read().decode())
        return [{"open": float(k[1]), "high": float(k[2]), "low": float(k[3]),
                 "close": float(k[4]), "volume": float(k[5])} for k in data]
    except Exception as exc:
        print(f"[LSTM] Training-data fetch failed: {exc}", flush=True)
        return []


def _price_matrix(candles):
    required = ("open", "high", "low", "close", "volume")
    rows = []
    for candle in candles:
        row = [float(candle[k]) for k in required]
        if not np.all(np.isfinite(row)):
            raise ValueError("Non-finite OHLCV value in training data")
        if row[1] < max(row[0], row[3]) or row[2] > min(row[0], row[3]) or row[1] < row[2]:
            raise ValueError("Invalid OHLC candle geometry in training data")
        rows.append(row)
    return np.asarray(rows, dtype=np.float64)


def _fit_norm(prices):
    min_val = prices.min(axis=0)
    max_val = prices.max(axis=0)
    range_val = max_val - min_val
    range_val[range_val == 0] = 1.0
    return (min_val, max_val, range_val)


def _make_windows(prices, seq_len, norm):
    min_val, _max_val, range_val = norm
    normalized = (prices - min_val) / range_val
    X, y = [], []
    for target_idx in range(seq_len, len(normalized)):
        X.append(normalized[target_idx-seq_len:target_idx])
        y.append(normalized[target_idx, :4])
    if not X:
        return None, None
    return np.asarray(X, dtype=np.float32), np.asarray(y, dtype=np.float32)


def prepare_data(candles, seq_len=SEQ_LEN):
    """Compatibility helper; fits a scaler on the supplied dataset.

    Training code below deliberately does NOT use this full-dataset fit for its
    test split. It fits on the training period only.
    """
    if len(candles) < seq_len + 1:
        return None, None, None
    prices = _price_matrix(candles)
    norm = _fit_norm(prices)
    X, y = _make_windows(prices, seq_len, norm)
    return X, y, norm


def _prepare_chronological_split(candles, seq_len=SEQ_LEN, train_fraction=0.8):
    """Fit normalization only on the training period; test labels start after split."""
    prices = _price_matrix(candles)
    split_idx = int(len(prices) * train_fraction)
    if split_idx <= seq_len or len(prices) - split_idx < 1:
        raise ValueError("Insufficient candles for chronological train/test split")
    train_prices = prices[:split_idx]
    norm = _fit_norm(train_prices)
    X_train, y_train = _make_windows(train_prices, seq_len, norm)
    # Prior training candles are valid historical context for the first test target.
    test_context = prices[split_idx-seq_len:]
    X_test, y_test = _make_windows(test_context, seq_len, norm)
    if X_train is None or X_test is None or len(X_train) < 1 or len(X_test) < 1:
        raise ValueError("Could not construct train/test windows")
    return X_train, y_train, X_test, y_test, norm, split_idx


def train_model():
    print("[LSTM] Fetching 15m training data...", flush=True)
    candles = fetch_training_data()
    if len(candles) < SEQ_LEN + 150:
        print(f"[LSTM] Insufficient training candles: {len(candles)}", flush=True)
        return False
    try:
        X_train, y_train, X_test, y_test, norm, split_idx = _prepare_chronological_split(candles)
    except Exception as exc:
        print(f"[LSTM] Data preparation failed: {exc}", flush=True)
        return False

    print(f"[LSTM] Train windows={len(X_train)}, test windows={len(X_test)}, raw split={split_idx}/{len(candles)}", flush=True)
    train_loader = DataLoader(TensorDataset(torch.from_numpy(X_train), torch.from_numpy(y_train)), batch_size=32, shuffle=True)
    test_loader = DataLoader(TensorDataset(torch.from_numpy(X_test), torch.from_numpy(y_test)), batch_size=32, shuffle=False)

    model = LSTMPredictor().to(DEVICE)
    criterion = nn.MSELoss()
    optimizer = torch.optim.Adam(model.parameters(), lr=0.001)
    best_loss = float("inf")
    for epoch in range(20):
        model.train()
        for xb, yb in train_loader:
            xb, yb = xb.to(DEVICE), yb.to(DEVICE)
            optimizer.zero_grad(set_to_none=True)
            loss = criterion(model(xb), yb)
            loss.backward()
            torch.nn.utils.clip_grad_norm_(model.parameters(), max_norm=1.0)
            optimizer.step()

        model.eval()
        losses = []
        with torch.no_grad():
            for xb, yb in test_loader:
                losses.append(criterion(model(xb.to(DEVICE)), yb.to(DEVICE)).item())
        val_loss = float(np.mean(losses)) if losses else float("inf")
        if (epoch + 1) % 5 == 0:
            print(f"[LSTM] Epoch {epoch+1}/20 آ· chronological test loss={val_loss:.6f}", flush=True)
        if np.isfinite(val_loss) and val_loss < best_loss:
            best_loss = val_loss
            # Store normalization as primitive lists, avoiding NumPy pickle globals.
            temp_path = MODEL_PATH + ".tmp"
            torch.save({
                "model_state": model.state_dict(),
                "norm": [np.asarray(v, dtype=np.float64).tolist() for v in norm],
                "seq_len": SEQ_LEN,
                "checkpoint_version": 2,
                "train_cutoff_index": split_idx,
                "validation_loss": best_loss,
            }, temp_path)
            os.replace(temp_path, MODEL_PATH)
    print(f"[LSTM] Model saved: {MODEL_PATH}", flush=True)
    return os.path.exists(MODEL_PATH)


def _safe_torch_load(path):
    """Load legacy NumPy-containing checkpoints without disabling weights_only."""
    # New checkpoints contain only tensors and primitive lists. Older supplied
    # checkpoints contain NumPy arrays; allowlist only the exact NumPy globals
    # needed to reconstruct ndarray/dtype values. Never fall back to unsafe pickle.
    if not hasattr(torch, "serialization") or not hasattr(torch.serialization, "safe_globals"):
        raise RuntimeError("This PyTorch version lacks safe_globals; upgrade PyTorch to >=2.6")
    multiarray = getattr(getattr(np, "_core", None), "multiarray", None)
    if multiarray is None:
        multiarray = np.core.multiarray
    safe = [multiarray._reconstruct, np.ndarray, np.dtype, type(np.dtype(np.float64)), type(np.dtype(np.float32))]
    with torch.serialization.safe_globals(safe):
        return torch.load(path, map_location=DEVICE, weights_only=True)


def _normalize_checkpoint_norm(norm):
    if not isinstance(norm, (tuple, list)) or len(norm) != 3:
        raise ValueError("Checkpoint normalization metadata is malformed")
    arrays = tuple(np.asarray(v, dtype=np.float64) for v in norm)
    if any(a.shape != (5,) or not np.all(np.isfinite(a)) for a in arrays):
        raise ValueError("Checkpoint normalization metadata has invalid shape or values")
    if np.any(arrays[2] <= 0):
        raise ValueError("Checkpoint normalization ranges must be positive")
    return arrays


def load_model():
    if not os.path.exists(MODEL_PATH):
        print(f"[LSTM] Checkpoint not found: {MODEL_PATH}; training required", flush=True)
        if not train_model():
            return None
    try:
        checkpoint = _safe_torch_load(MODEL_PATH)
        if not isinstance(checkpoint, dict) or "model_state" not in checkpoint:
            raise ValueError("Checkpoint is missing model_state")
        seq_len = int(checkpoint.get("seq_len", SEQ_LEN))
        if seq_len != SEQ_LEN:
            raise ValueError(f"Checkpoint seq_len={seq_len} does not match runtime seq_len={SEQ_LEN}")
        norm = _normalize_checkpoint_norm(checkpoint.get("norm"))
        model = LSTMPredictor().to(DEVICE)
        model.load_state_dict(checkpoint["model_state"], strict=True)
        model.eval()
        print(f"[LSTM] Checkpoint loaded safely (version={checkpoint.get('checkpoint_version', 'legacy')})", flush=True)
        return model, norm, seq_len
    except Exception as exc:
        print(f"[LSTM] Safe checkpoint load failed: {exc}", flush=True)
        return None


def predict_with_lstm(candles):
    loaded = load_model()
    if loaded is None:
        return {"ok": False, "status": "unavailable", "error": "model_not_loaded"}
    model, norm, seq_len = loaded
    if len(candles) < seq_len:
        return {"ok": False, "status": "unavailable", "error": "not_enough_candles"}
    try:
        prices = _price_matrix(candles[-seq_len:])
        min_val, _max_val, range_val = norm
        normalized = (prices - min_val) / range_val
        # Refuse extrapolation far outside the checkpoint's training domain.
        # The supplied legacy weights were trained around 75k-81k BTC, while
        # the included current cache is around 60k; returning that forecast as
        # valid would be materially misleading.
        price_domain = normalized[:, :4]
        if np.any(price_domain < -0.05) or np.any(price_domain > 1.05):
            return {
                "ok": False,
                "status": "out_of_training_domain",
                "error": "input_prices_outside_checkpoint_training_range",
                "training_price_range": {
                    "low": float(min_val[2]),
                    "high": float(_max_val[1]),
                },
                "observed_price_range": {
                    "low": float(np.min(prices[:, 2])),
                    "high": float(np.max(prices[:, 1])),
                },
                "action": "retrain_and_validate_lstm_on_recent_15m_data",
            }
        x = torch.from_numpy(normalized.astype(np.float32)).reshape(1, seq_len, 5).to(DEVICE)
        with torch.no_grad():
            output = model(x).cpu().numpy()[0]
        predicted = output * range_val[:4] + min_val[:4]
        o, h, low, c = map(float, predicted)
        # Preserve valid OHLC geometry in the returned candle.
        h = max(h, o, c)
        low = min(low, o, c)
        if not np.all(np.isfinite([o, h, low, c])) or low <= 0:
            raise ValueError("Model produced invalid OHLC values")
        return {"ok": True, "status": "ok", "forecast": {"open": o, "high": h, "low": low, "close": c}, "source": "lstm"}
    except Exception as exc:
        return {"ok": False, "status": "error", "error": str(exc)}


if __name__ == "__main__":
    result = predict_with_lstm(fetch_training_data(limit=100))
    print(json.dumps(result, indent=2, ensure_ascii=False))

========== tests\test_phase3_signal_integrity.py ==========
from pathlib import Path
import unittest

ROOT = Path(__file__).resolve().parents[1]

class Phase3SignalIntegrityTests(unittest.TestCase):
    def test_strict_requires_valid_oos_evidence(self):
        src = (ROOT / "js/lab/strict-quality.js").read_text(encoding="utf-8")
        self.assertIn("oosAcc == null || !Number.isFinite(oosAcc)", src)
        self.assertIn("oosN < 18", src)

    def test_strict_block_cannot_be_rescued(self):
        src = (ROOT / "js/lab/lab-core.js").read_text(encoding="utf-8")
        self.assertIn("let strictBlocked = false", src)
        self.assertIn("const oosAcc = wfOosAcc != null ? wfOosAcc", src)
        self.assertIn("strictBlocked = true", src)
        self.assertIn("if (!strictBlocked && !(isStrictOn && isStrictOn())", src)
        self.assertIn("if (strictBlocked) {", src)
        self.assertIn("Strict آ· filter execution error; fail-closed", src)
        self.assertIn("unifiedSignal.signal = 'HOLD'", src)

    def test_walkforward_error_uses_residual(self):
        src = (ROOT / "js/lab/lab-walkforward.js").read_text(encoding="utf-8")
        self.assertIn("const residualPct = (actualRet - predRet) * 100", src)
        self.assertIn("totalMae += errPct", src)
        self.assertIn("totalRmse += residualPct * residualPct", src)
        self.assertNotIn("totalMae += Math.abs(actualRet) * 100", src)
        self.assertIn("external_pipeline_provenance", src)
        self.assertIn("tradeability_status: 'NOT_EVALUATED'", src)
        self.assertIn("heuristicProxyMaeRet: mae", src)

if __name__ == "__main__":
    unittest.main()
# WhitePanel-UIe

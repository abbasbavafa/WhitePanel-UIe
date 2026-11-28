

================================================================================
FILE: js\lab\lab-forecast-v6.js
SIZE: 14428
SHA256: 7A721D9FB22DFC6F8A448330731C66FF758FABE67BEDEF671CBDCA284D8F1B2C
================================================================================
/**
 * js/lab/lab-forecast-v6.js
 * پیش‌بینی واقع‌گرایانه + باند اطمینان + وزن‌دهی walk-forward
 */

/**
 * Walk-forward کوتاه برای هر موتور → وزن پویا
 * acc نزدیک 0.5 = وزن پایه، بالاتر = وزن بیشتر
 */
export function computeEngineWeights(data, engineFns, opts = {}) {
  const weights = {};
  if (!data || data.length < 80) return weights;

  const horizon = opts.horizon || 1; // جهت کندل بعدی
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
      // وزن: 0.5 → 0.7 ، 0.65 → 1.4 ، 0.4 → 0.45
      const w = Math.max(0.4, Math.min(1.6, 0.5 + (acc - 0.5) * 3.5));
      weights[name] = { acc, samples: total, weight: w };
    } else {
      weights[name] = { acc: 0.5, samples: total, weight: 1.0 };
    }
  }

  return weights;
}

/**
 * ساخت باند اطمینان upper/lower از forecast مرکزی
 * عرض باند با ATR و عدم‌قطعیت (1 - confidence) رشد می‌کند
 */
export function buildConfidenceBands(forecast, data, confidenceScore) {
  if (!forecast || !forecast.length || !data || !data.length) {
    return { upper: [], lower: [], mid: forecast || [] };
  }

  // ATR اخیر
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

  // conf 0..100 → uncertainty 0.35..1.2
  const conf = Math.max(0, Math.min(100, confidenceScore || 50));
  const uncertainty = 0.35 + (1 - conf / 100) * 0.85;

  const upper = [];
  const lower = [];
  const mid = [];

  for (let i = 0; i < forecast.length; i++) {
    const f = forecast[i];
    // باند با افق باز می‌شود (√t)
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
 * پیش‌بینی چندمسیره واقع‌گرایانه
 * - مسیر مرکزی از Lab forecast
 * - ۳ مسیر کمکی با نویز کنترل‌شده → میانگین
 * - جذب به S/R اگر نزدیک باشد
 * - decay drift با افق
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

  // ATR + رژیم نوسان (برای نوسانات بزرگ)
  let atrSum = 0;
  for (let i = Math.max(1, data.length - 14); i < data.length; i++) {
    atrSum += Math.max(
      data[i].high - data[i].low,
      Math.abs(data[i].high - data[i - 1].close),
      Math.abs(data[i].low - data[i - 1].close)
    );
  }
  const atr = atrSum / 14 || last.close * 0.008;

  // ATR کوتاه vs بلند → رژیم پرنوسان
  let atrShort = 0, atrLong = 0, ns = 0, nl = 0;
  for (let i = Math.max(1, data.length - 5); i < data.length; i++) {
    atrShort += Math.max(data[i].high - data[i].low, 1e-12); ns++;
  }
  for (let i = Math.max(1, data.length - 30); i < data.length; i++) {
    atrLong += Math.max(data[i].high - data[i].low, 1e-12); nl++;
  }
  atrShort = ns ? atrShort / ns : atr;
  atrLong = nl ? atrLong / nl : atr;
  const volExpand = atrLong > 0 ? atrShort / atrLong : 1; // >1.3 = انبساط نوسان
  const highVol = volExpand >= 1.25 || atr > last.close * 0.012;
  // اسپایک حجم اخیر
  const vols = data.slice(-20).map(c => c.volume || 0);
  const avgV = vols.reduce((a, b) => a + b, 0) / (vols.length || 1) || 1;
  const lastVolRatio = (last.volume || 0) / avgV;
  const whaleVol = lastVolRatio >= 2.2;

  // نزدیک‌ترین S/R ساده از swing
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

  // میانگین چند مسیر: base + کمی نویز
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
      // pull به مسیر پایه + نویز کوچک متناسب با (1-conf)
      const noiseScale = (1 - conf / 100) * 0.35 + 0.08;
      const noise = (rnd() - 0.5) * 2 * atr * noiseScale * decay;
      let c = px * 0.25 + target * 0.75 + noise;

      // آهن‌ربای S/R
      if (support && Math.abs(c - support) < atr * 0.8 && c < px) {
        c = c * 0.7 + support * 0.3; // برگشت از حمایت
      }
      if (resist && Math.abs(c - resist) < atr * 0.8 && c > px) {
        c = c * 0.7 + resist * 0.3;
      }

      // محدودیت حرکت یک کندل — در رژیم پرنوسان / نهنگ بازتر
      const volBoost = highVol ? 1.55 : 1;
      const whaleBoost = whaleVol ? 1.35 : 1;
      const maxStep = atr * (0.9 + strength * 0.55) * volBoost * whaleBoost;
      if (c > px + maxStep) c = px + maxStep;
      if (c < px - maxStep) c = px - maxStep;

      pathCloses[i].push(c);
      px = c;
    }
  }

  // ── قالب‌های هندسی از کندل‌های تاریخی (بدنه + سایه بالا/پایین) ──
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
  const p30TR = pct(0.30);  // کف طبیعی دامنه
  const p70TR = pct(0.70);  // دامنه معمول بالا
  const p90TR = pct(0.90);  // دامنه بزرگ تاریخی

  // دامنه اخیر (۵ کندل) — اگر شوک تازه رخ داده، پیش‌بینی هم بزرگ باشد
  let recentTR = 0;
  for (let i = Math.max(0, data.length - 5); i < data.length; i++) {
    recentTR = Math.max(recentTR, data[i].high - data[i].low);
  }
  if (recentTR < atr) recentTR = atr;

  // ساخت کندل نهایی — OHLC کامل و طبیعی مثل تاریخی
  const out = [];
  let prev = last.close;
  for (let i = 0; i < baseForecast.length; i++) {
    const arr = pathCloses[i].slice().sort((a, b) => a - b);
    const mid = arr[Math.floor(arr.length / 2)];
    const o = prev;
    let c = mid;
    const isBull = c >= o;

    // انتخاب قالب هم‌جهت از تاریخ
    let pool = templates.filter(t => t.bull === isBull);
    if (pool.length < 2) pool = templates;
    const tpl = pool[Math.floor(rnd() * pool.length)];

    // ── دامنه واقعی: ترکیب میانه تاریخی + ATR + شوک اخیر ──
    const regimeScale = highVol ? (1.2 + Math.min(0.85, (volExpand - 1) * 0.9)) : 1;
    const whaleScale = whaleVol ? 1.3 : 1;
    // نمونه‌گیری از توزیع واقعی TR (نه فقط میانه)
    const sampleTR = p30TR + rnd() * (p70TR - p30TR + 1e-12);
    let tr = sampleTR * (0.95 + rnd() * 0.35) * regimeScale * whaleScale;
    // اگر حرکت close بزرگ است، دامنه را حداقل به اندازه حرکت کن
    const move = Math.abs(c - o);
    if (move > tr * 0.7) tr = Math.max(tr, move / Math.max(0.28, tpl.bodyRatio * 0.9));
    // بعد از شوک اخیر: دامنه‌ها نزدیک به recentTR
    if (recentTR > medTR * 1.4) {
      tr = Math.max(tr, recentTR * (0.55 + rnd() * 0.45));
    }
    // بعضی کندل‌ها (≈۲۵٪) دامنه p90 دارند — مثل بازار واقعی
    if (rnd() < 0.25) tr = Math.max(tr, p90TR * (0.85 + rnd() * 0.4));
    if (highVol && rnd() < 0.4) tr *= 1.35 + rnd() * 0.55;

    // بدنه از نسبت تاریخی — حداقل قابل‌دیدن
    const bodyRatio = Math.max(0.22, Math.min(0.78, tpl.bodyRatio));
    let bodySize = Math.max(move, tr * bodyRatio * (0.75 + rnd() * 0.35));
    // در روند قوی بدنه بزرگ‌تر
    if (strength > 0.35) bodySize = Math.max(bodySize, tr * 0.45);
    if (isBull) c = o + bodySize * (0.75 + rnd() * 0.3);
    else c = o - bodySize * (0.75 + rnd() * 0.3);

    // سایه‌ها — حداقل واقعی (نه خیلی کوچک)
    let upWick = tr * Math.max(0.12, tpl.upRatio) * (0.85 + rnd() * 0.55);
    let dnWick = tr * Math.max(0.12, tpl.dnRatio) * (0.85 + rnd() * 0.55);
    // روند قوی: سایه مخالف کمی کوچک‌تر (نه نصف)
    if (strength > 0.45 && isBull && dir > 0) dnWick *= 0.72;
    if (strength > 0.45 && !isBull && dir < 0) upWick *= 0.72;
    // تضمین: مجموع سایه‌ها + بدنه ≈ tr
    const bodyNow = Math.abs(c - o);
    const wickBudget = Math.max(tr - bodyNow, tr * 0.25);
    if (upWick + dnWick < wickBudget * 0.7) {
      const scale = (wickBudget * 0.85) / Math.max(upWick + dnWick, 1e-12);
      upWick *= scale;
      dnWick *= scale;
    }

    let h = Math.max(o, c) + upWick;
    let l = Math.min(o, c) - dnWick;

    // حداقل دامنه = p30 تاریخی (نه خیلی کوچک)
    const minRange = Math.max(p30TR * 0.9, atr * 0.55, medTR * 0.5);
    if (h - l < minRange) {
      const midP = (h + l) / 2;
      h = midP + minRange / 2;
      l = midP - minRange / 2;
      h = Math.max(h, o, c);
      l = Math.min(l, o, c);
    }

    // سقف منطقی ≈ 3.5 × ATR (اجازه نوسان بزرگ)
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
 * جمع‌بندی متنی برای UI
 */
export function buildSignalSummary(unified, engineWeights) {
  const conf = Math.round(Number(unified.confidence) || 0);
  const dir = Number(unified.dir) || 0;
  const sig = unified.signal || 'HOLD';
  const agree = Math.round((Number(unified.agreement) || 0) * 100);

  const dirTxt = dir > 0.12 ? 'صعودی' : dir < -0.12 ? 'نزولی' : 'خنثی';
  const confPct = conf; // همیشه صحیح

  let topEng = [];
  if (engineWeights) {
    topEng = Object.entries(engineWeights)
      .filter(([, v]) => v.samples >= 8)
      .sort((a, b) => b[1].acc - a[1].acc)
      .slice(0, 3)
      .map(([name, v]) => name + ' ' + Math.round(v.acc * 100) + '%');
  }

  const lines = [
    'سیگنال: ' + sig + ' · جهت: ' + dirTxt + ' (dir=' + dir.toFixed(2) + ')',
    'اطمینان: ' + confPct + '/100 · توافق موتورها: ' + agree + '%',
    'هدف: ' + (unified.target ? Number(unified.target).toFixed(2) : '—') +
      ' · قیمت: ' + (unified.currentPrice ? Number(unified.currentPrice).toFixed(2) : '—')
  ];
  if (topEng.length) lines.push('بهترین OOS موتور: ' + topEng.join(' · '));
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



================================================================================
FILE: js\lab\lab-precision.js
SIZE: 30917
SHA256: 4CA960C22B87A1E40EBC3849969740FCB72698B40BE8E98DB64769DC4267949A
================================================================================
/**
 * lab-precision.js — لایه دقت حرفه‌ای
 * 🔧 v4: وقتی bookt STRONG است، meta نمی‌تواند reject کند
 * 🔧 v5-signalboost: آستانه‌های Q-off نرم‌تر + ensemble lean فعال + قدرت سیگنال بالاتر
 */
import { S } from '../core/state.js';
import { toast } from '../core/utils.js';

const LEARN_KEY = 'tabdeal_learning_log_v2';
const WEIGHT_KEY = 'tabdeal_signal_weights_v1';
const FEE_RT = 0.0008;
const MIN_RR = 1.5;

export const Precision = {
  regime: 'unknown',
  regimeProb: { bull: 0.33, bear: 0.33, range: 0.34 },
  regimeAllowTrade: true,
  pending: null,
  weights: { bookt: 1, flow: 1, meta: 1, ensemble: 1 },
  lastMeta: null,
  lastFlow: null,
  lastFinal: null,
  lastLockTf: null
};

export function loadLearning() {
  try {
    const raw = localStorage.getItem(LEARN_KEY);
    if (raw) {
      const o = JSON.parse(raw);
      if (o.weights) Object.assign(Precision.weights, o.weights);
    }
  } catch (e) {}
  try {
    const w = localStorage.getItem(WEIGHT_KEY);
    if (w) Object.assign(Precision.weights, JSON.parse(w));
  } catch (e) {}
}

export function getLearningLog() {
  try {
    return JSON.parse(localStorage.getItem(LEARN_KEY) || '{"trades":[],"weights":{}}');
  } catch (e) {
    return { trades: [], weights: {} };
  }
}

export function recordTradeResult(trade) {
  const log = getLearningLog();
  log.trades = log.trades || [];
  if (!trade.features) {
    try {
      const fund = (window.MetaHist && window.MetaHist.aux && window.MetaHist.aux.funding) || 0;
      trade.features = [
        1, Math.abs(trade.score || 0) / 4, (trade.confirms || 0) / 5,
        trade.flowDir || 0, trade.depthDir || 0, trade.imb5 || 0,
        trade.agree || 0.5, Math.abs(trade.ensDir || 0),
        trade.regime === 'bull' ? 1 : trade.regime === 'bear' ? -1 : 0,
        Math.max(-1, Math.min(1, fund * 200))
      ];
    } catch (eF) {}
  }
  log.trades.unshift({
    ...trade,
    ts: trade.ts || Date.now(),
    win: (trade.pnl || 0) > 0
  });
  if (log.trades.length > 300) log.trades.length = 300;
  const recent = log.trades.slice(0, 40);
  if (recent.length >= 8) {
    const wins = recent.filter(t => t.win).length;
    const wr = wins / recent.length;
    if (wr < 0.45) {
      Precision.weights.meta = Math.min(1.6, (Precision.weights.meta || 1) * 1.08);
      Precision.weights.bookt = Math.max(0.7, (Precision.weights.bookt || 1) * 0.96);
    } else if (wr > 0.58) {
      Precision.weights.bookt = Math.min(1.5, (Precision.weights.bookt || 1) * 1.05);
      Precision.weights.ensemble = Math.min(1.3, (Precision.weights.ensemble || 1) * 1.03);
    }
    const byReg = {};
    recent.forEach(t => {
      const r = t.regime || 'unknown';
      if (!byReg[r]) byReg[r] = { w: 0, n: 0 };
      byReg[r].n++;
      if (t.win) byReg[r].w++;
    });
    log.regimeStats = byReg;
    try {
      if (log.trades.length >= 12 && log.trades.length % 5 === 0 && window.trainMetaFromOutcomes) {
        window.trainMetaFromOutcomes();
      }
    } catch (eT) {}
  }
  log.weights = { ...Precision.weights };
  log.updatedAt = Date.now();
  try {
    localStorage.setItem(LEARN_KEY, JSON.stringify(log));
    localStorage.setItem(WEIGHT_KEY, JSON.stringify(Precision.weights));
  } catch (e) {}

  // ═══ یادگیری Meta-Ensemble از نتیجه واقعی ═══
  try {
    let features = trade._metaFeatures || trade.metaFeatures || null;
    // fallback به آخرین سیگنال Lab
    if ((!features || !Array.isArray(features)) && window.S && window.S._lastMetaFeatures) {
      features = window.S._lastMetaFeatures;
    }
    if (features && Array.isArray(features) && features.length >= 10) {
      const outcome = (trade.pnl || 0) > 0 ? 1 : 0;
      if (typeof window.onlineUpdate === 'function') {
        window.onlineUpdate(features, outcome);
        console.log('[META-LEARN] onlineUpdate · outcome=', outcome, 'pnl=', trade.pnl);
      }
    }
  } catch (eMetaLearn) {
    console.warn('[META-LEARN] failed', eMetaLearn);
  }

  console.log('[LEARN] trade recorded · pnl=', trade.pnl, 'weights=', Precision.weights);
  return log;
}

export function updateMarkovRegime(data) {
  if (!data || data.length < 40) {
    Precision.regime = 'range';
    Precision.regimeAllowTrade = true;
    return Precision;
  }
  const closes = data.map(d => d.close);
  const n = closes.length;
  const ret = [];
  for (let i = n - 30; i < n; i++) {
    ret.push((closes[i] - closes[i - 1]) / closes[i - 1]);
  }
  const mean = ret.reduce((a, b) => a + b, 0) / ret.length;
  const vol = Math.sqrt(ret.reduce((s, r) => s + (r - mean) ** 2, 0) / ret.length);
  const drift = (closes[n - 1] - closes[n - 25]) / closes[n - 25];

  let pBull = 0.33, pBear = 0.33, pRange = 0.34;
  let maBear = false, maBull = false;
  try {
    const e7 = closes.slice(-7).reduce((a,b)=>a+b,0)/7;
    const e25 = closes.slice(-25).reduce((a,b)=>a+b,0)/25;
    maBear = closes[n-1] < e7 && e7 < e25 && drift < -0.006;
    maBull = closes[n-1] > e7 && e7 > e25 && drift > 0.006;
  } catch (e) {}
  if ((drift < -0.010 && mean < -0.0005) || maBear) {
    pBull = 0.10; pBear = 0.62; pRange = 0.28;
  } else if ((drift > 0.010 && mean > 0.0005) || maBull) {
    pBull = 0.62; pBear = 0.10; pRange = 0.28;
  } else if (Math.abs(drift) > 0.004) {
    if (drift > 0) { pBull = 0.42; pBear = 0.24; pRange = 0.34; }
    else { pBull = 0.24; pBear = 0.42; pRange = 0.34; }
  } else if (vol < 0.002) {
    pBull = 0.22; pBear = 0.22; pRange = 0.56;
  } else if (vol > 0.015) {
    pBull = 0.32; pBear = 0.32; pRange = 0.36;
  }

  const prev = Precision.regimeProb;
  Precision.regimeProb = {
    bull: prev.bull * 0.35 + pBull * 0.65,
    bear: prev.bear * 0.35 + pBear * 0.65,
    range: prev.range * 0.35 + pRange * 0.65
  };
  const rp = Precision.regimeProb;
  let regime = 'range';
  if (rp.bull >= rp.bear && rp.bull >= rp.range) regime = 'bull';
  else if (rp.bear >= rp.bull && rp.bear >= rp.range) regime = 'bear';
  Precision.regime = regime;

  const dead = vol < 0.0004 && Math.abs(drift) < 0.0005;
  Precision.regimeAllowTrade = !dead;
  Precision.regimeSoftPenalty = (regime === 'range' && !dead);
  Precision.regimeVol = vol;
  Precision.regimeDrift = drift;
  return Precision;
}

export function computeOrderFlow(data) {
  // ── جریان سفارش تاریخی کامل‌تر (CVD + واگرایی + depth زنده) ──
  try {
    if (typeof window.histFlowSummary === 'function') {
      const h = window.histFlowSummary(data || S.candles);
      if (h && h.valid) {
        // live aggTrades اگر تازه باشد
        try {
          const live = window.OrderFlowHist && window.OrderFlowHist.lastLive;
          if (live && live.at && Date.now() - live.at < 20000) {
            h.imbalance = 0.5 * h.imbalance + 0.5 * (live.imbalance || 0);
            h.score = h.imbalance * 0.4 + (h.delta || 0) * 0.35 + (h.divergence || 0) * 0.25;
            h.dir = Math.max(-1, Math.min(1, h.score));
            h.source = 'aggTrades+candle';
            h.detail = h.detail + ' · live';
          }
        } catch (eL) {}
        Precision.lastFlow = h;
        return h;
      }
    }
  } catch (eH) {}
  const out = { dir: 0, score: 0, imbalance: 0, delta: 0, valid: false, detail: '', source: 'fallback' };
  let imb = 0;
  if (typeof S.obImbalance === 'number' && S.obUpdatedAt && Date.now() - S.obUpdatedAt < 15000) {
    imb = Math.max(-1, Math.min(1, S.obImbalance));
    out.imbalance = imb;
    out.valid = true;
  }
  if (data && data.length >= 20) {
    let delta = 0, absD = 0;
    const slice = data.slice(-48);
    slice.forEach(c => {
      const body = c.close - c.open;
      const rng = Math.max(1e-12, c.high - c.low);
      const v = c.volume || 0;
      const d = v * (body / rng);
      delta += d;
      absD += Math.abs(d);
    });
    out.delta = absD > 0 ? delta / absD : 0;
    out.valid = true;
    const pxUp = data[data.length - 1].close > data[data.length - 10].close;
    if (pxUp && out.delta < -0.15) out.score -= 0.35;
    if (!pxUp && out.delta > 0.15) out.score += 0.35;
  }
  out.score += imb * 0.55 + out.delta * 0.45;
  out.dir = Math.max(-1, Math.min(1, out.score));
  out.detail = 'imb=' + out.imbalance.toFixed(2) + ' δ=' + out.delta.toFixed(2);
  Precision.lastFlow = out;
  return out;
}

export function metaLabel(baseSignal, ctx) {
  ctx = ctx || {};
  const flow = ctx.flow || Precision.lastFlow || { dir: 0 };
  const regimeOk = Precision.regimeAllowTrade;
  let score = 0;
  const reasons = [];

  if (!baseSignal || baseSignal === 'HOLD' || baseSignal === 'WAIT' || baseSignal === 'NO_TRADE') {
    Precision.lastMeta = { accept: false, score: 0, reason: 'no base signal' };
    return Precision.lastMeta;
  }

  const bull = baseSignal === 'BUY' || baseSignal === 'STRONG_BUY';
  const bookt = ctx.bookt || {};
  const absScore = Math.abs(bookt.score || ctx.dir || 0);
  const confirms = bookt.confirms || 0;
  const agree = ctx.agree || 0;

  if (absScore >= 2.0) { score += 0.35; reasons.push('strong_score'); }
  else if (absScore >= 1.25) { score += 0.18; reasons.push('mid_score'); }

  if (confirms >= 3) { score += 0.25; reasons.push('confirms3'); }
  else if (confirms >= 2) { score += 0.15; reasons.push('confirms2'); }

  if ((bull && flow.dir > 0.1) || (!bull && flow.dir < -0.1)) {
    score += 0.2 * (Precision.weights.flow || 1);
    reasons.push('flow_align');
  } else if ((bull && flow.dir < -0.2) || (!bull && flow.dir > 0.2)) {
    score -= 0.25;
    reasons.push('flow_against');
  }

  if (regimeOk) { score += 0.12; reasons.push('regime_ok'); }
  else { score -= 0.4; reasons.push('regime_block'); }

  if (bull && Precision.regime === 'bear') { score -= 0.2; reasons.push('bull_in_bear'); }
  if (!bull && Precision.regime === 'bull') { score -= 0.2; reasons.push('bear_in_bull'); }

  if (agree >= 0.55) { score += 0.14; reasons.push('agree'); }
  else if (agree >= 0.45) { score += 0.06; reasons.push('agree_soft'); }

  score *= (Precision.weights.meta || 1);

  // v5: آستانه meta کمی نرم‌تر (0.48 به جای 0.55)
  const accept = score >= 0.48;
  Precision.lastMeta = {
    accept,
    score: +score.toFixed(3),
    reason: reasons.join(','),
    threshold: (function(){ try { const p = window.getResearchPolicy && window.getResearchPolicy(); return 0.48 + (p && p.minScoreBoost ? p.minScoreBoost : 0); } catch(e){ return 0.48; } })()
  };
  return Precision.lastMeta;
}

export function passesCostAndRR(entry, side, atr, opts) {
  opts = opts || {};
  const minRR = opts.minRR != null ? opts.minRR : MIN_RR;
  const fee = opts.fee != null ? opts.fee : FEE_RT;
  if (!(entry > 0)) return { ok: false, stopDist: 0, tpDist: 0, netRR: 0, fee, minRR };
  const stopDist = Math.max((atr || 0) * 1.2, entry * 0.003);
  const tpDist = stopDist * minRR;
  const stopPct = stopDist / entry;
  const tpPct = tpDist / entry;
  const grossRR = stopDist > 0 ? tpDist / stopDist : 0;
  const netExpect = tpPct * 0.55 - stopPct * 0.45 - fee;
  const netRR = (stopPct + fee) > 0 ? (tpPct - fee) / (stopPct + fee) : 0;
  const ok = grossRR >= minRR * 0.98 && tpPct >= fee * 3;
  return { ok, stopDist, tpDist, netRR: +netRR.toFixed(3), grossRR: +grossRR.toFixed(3), fee, minRR, netExpect: +netExpect.toFixed(5) };
}

export function queueDelayedEntry(finalSignal) {
  if (!finalSignal || finalSignal.state === 'NO_TRADE') {
    Precision.pending = null;
    return null;
  }
  const barTime = (S.candles && S.candles.length) ? S.candles[S.candles.length - 1].time : 0;
  Precision.pending = {
    state: finalSignal.state,
    side: finalSignal.state === 'STRONG_BUY' ? 'BUY' : 'SELL',
    signalBarTime: barTime,
    conf: finalSignal.confidence,
    queuedAt: Date.now(),
    bookt: finalSignal.bookt || null,
    rr: finalSignal.rr || null
  };
  return Precision.pending;
}

export function consumeDelayedEntry(newBarTime) {
  const p = Precision.pending;
  if (!p) return null;
  if (p.signalBarTime && newBarTime && newBarTime <= p.signalBarTime) return null;
  const entry = { ...p, entryBarTime: newBarTime, status: 'READY_FOR_ENTRY' };
  Precision.pending = null;
  try {
    toast(
      'ورود تأخیری آماده · ' + entry.side + ' · conf ' + (entry.conf || '') + '%',
      entry.side === 'BUY' ? 'ok' : 'err'
    );
  } catch (e) {}
  try {
    if (typeof window.onDelayedEntryReady === 'function') window.onDelayedEntryReady(entry);
    else if (typeof window.applyMandatoryTPSL === 'function') window.applyMandatoryTPSL(entry);
  } catch (e2) {}
  return entry;
}

export function finalizePrecisionSignal(ctx) {
  ctx = ctx || {};
  updateMarkovRegime(ctx.data || S.candles);
  const flow = computeOrderFlow(ctx.data || S.candles);
  const bookt = ctx.bookt || null;
  const ensDir = ctx.ensDir || 0;
  const agree = ctx.agree || 0;
  const baseSig = ctx.baseSignal || 'HOLD';

  const regime = Precision.regime;
  const bullOk = regime === 'bull' || regime === 'range';
  const bearOk = regime === 'bear' || regime === 'range';
  const regimeAligned = (d) => {
    if (regime === 'bull' && d < -0.15) return false;
    if (regime === 'bear' && d > 0.15) return false;
    return true;
  };

  if (!Precision.regimeAllowTrade) {
    const fin = {
      state: 'NO_TRADE',
      signal: 'HOLD',
      reason: 'regime_dead_market · ' + Precision.regime,
      confidence: 35,
      regime: Precision.regime,
      flow,
      meta: { accept: false, reason: 'dead_market' }
    };
    if (fin.confidence != null) fin.confidence = Math.round(Number(fin.confidence) || 0);
    Precision.lastFinal = fin; try { updatePrecisionBadge(fin); } catch (e) {}
    queueDelayedEntry(fin);
    return fin;
  }

  let candidate = 'NO_TRADE';
  let conf = 50;
  let reason = '';

  const qOn = !!(window.QualityMode && window.QualityMode.enabled);
  const stratOnly = !!(window.__stratEvoParams && window.__stratEvoParams.active && window.__stratEvoParams.onlyStrong);
  const bConf = (bookt && bookt.confirms) || 0;
  const bScore = bookt ? Math.abs(bookt.score || 0) : 0;
  const strongOk = bConf >= 2 || (bConf >= 1 && bScore >= 2.1) || (bScore >= 2.6);
  const flowDir = (Precision.lastFlow && Precision.lastFlow.dir) || 0;

  if (bookt && bookt.decision === 'STRONG_LONG' && strongOk) {
    if (regime === 'bear' && ensDir < -0.05) {
      reason = 'bookt STRONG_LONG blocked by bear regime';
    } else if (ensDir < -0.18) {
      reason = 'bookt STRONG_LONG blocked · ens strongly against (' + ensDir.toFixed(2) + ')';
    } else {
      candidate = 'STRONG_BUY';
      conf = Math.round(Math.max(68, Math.min(82, (bookt.confidence || 68) + (bConf >= 3 ? 4 : 0) + (ensDir > 0.05 ? 3 : 0))));
      reason = 'bookt STRONG_LONG' + (ensDir > 0.05 ? ' · ens_align' : '');
    }
  } else if (bookt && bookt.decision === 'STRONG_SHORT' && strongOk) {
    if (regime === 'bull' && ensDir > 0.05) {
      reason = 'bookt STRONG_SHORT blocked by bull regime';
    } else if (ensDir > 0.18) {
      reason = 'bookt STRONG_SHORT blocked · ens strongly against (' + ensDir.toFixed(2) + ')';
    } else {
      candidate = 'STRONG_SELL';
      conf = Math.round(Math.max(68, Math.min(82, (bookt.confidence || 68) + (bConf >= 3 ? 4 : 0) + (ensDir < -0.05 ? 3 : 0))));
      reason = 'bookt STRONG_SHORT' + (ensDir < -0.05 ? ' · ens_align' : '');
    }
  } else if (bookt && (bookt.decision === 'LONG' || bookt.decision === 'SHORT') && !qOn && bScore >= 0.45) {
    // v5.1: bookt معمولی راحت‌تر STRONG می‌شود (Quality خاموش)
    const wantBull = bookt.decision === 'LONG';
    const ensAgree = wantBull ? ensDir >= 0.015 : ensDir <= -0.015;
    const ensNotAgainst = wantBull ? ensDir > -0.18 : ensDir < 0.18;
    const flowOk = wantBull ? flowDir >= -0.40 : flowDir <= 0.40;
    if (((wantBull && bullOk) || (!wantBull && bearOk)) && ensNotAgainst && (ensAgree || bScore >= 1.25) && flowOk) {
      candidate = wantBull ? 'STRONG_BUY' : 'STRONG_SELL';
      conf = Math.round(Math.max(54, Math.min(76, (bookt.confidence || 55) + (ensAgree ? 9 : 3) + (bScore >= 1.7 ? 5 : 0))));
      reason = 'bookt ' + bookt.decision + ' · Qoff' + (ensAgree ? ' · ens_align' : ' · soft');
    } else {
      reason = 'bookt ' + bookt.decision + ' blocked · ensDir=' + ensDir.toFixed(2) + ' flow=' + flowDir.toFixed(2);
    }
  } else if (!qOn) {
    const ed = Math.abs(ensDir);
    const ag = agree || 0;
    // v5.1: پرتعدادتر ولی واقعی — ed>=0.09 / ag>=0.38 + lean آسان‌تر
    if ((baseSig === 'BUY' || ensDir > 0.07) && ed >= 0.09 && ag >= 0.38 && bullOk && flowDir >= -0.32) {
      candidate = 'STRONG_BUY';
      conf = Math.round(50 + ed * 52 + ag * 22);
      reason = 'ensemble_Qoff_buy';
      if (bookt && bookt.decision === 'AVOID') conf = Math.max(44, conf - 5);
      if (bookt && bookt.decision === 'SHORT' && bScore >= 1.3) {
        candidate = 'NO_TRADE'; reason = 'ens_buy_bookt_short_conflict';
      }
    } else if ((baseSig === 'SELL' || ensDir < -0.07) && ed >= 0.09 && ag >= 0.38 && bearOk && flowDir <= 0.32) {
      candidate = 'STRONG_SELL';
      conf = Math.round(50 + ed * 52 + ag * 22);
      reason = 'ensemble_Qoff_sell';
      if (bookt && bookt.decision === 'AVOID') conf = Math.max(44, conf - 5);
      if (bookt && bookt.decision === 'LONG' && bScore >= 1.3) {
        candidate = 'NO_TRADE'; reason = 'ens_sell_bookt_long_conflict';
      }
    } else if (ed >= 0.07 && ag >= 0.36 && ((ensDir > 0 && bullOk) || (ensDir < 0 && bearOk))) {
      // lean path — پرتعدادتر با conf کمی پایین‌تر
      candidate = ensDir > 0 ? 'STRONG_BUY' : 'STRONG_SELL';
      conf = Math.round(44 + ed * 42 + ag * 16);
      reason = 'ensemble_lean_Qoff';
      if (bookt && ((ensDir > 0 && bookt.decision === 'SHORT') || (ensDir < 0 && bookt.decision === 'LONG'))) {
        if (bScore >= 1.4) { candidate = 'NO_TRADE'; reason = 'lean_bookt_conflict'; }
        else conf = Math.max(42, conf - 4);
      }
    }
  } else if (
    !bookt || bookt.decision === 'AVOID' || !bookt.decision
  ) {
    // Quality ON: همچنان سخت‌گیرانه ولی کمی نرم‌تر از قبل
    if (baseSig === 'BUY' && Math.abs(ensDir) >= 0.22 && agree >= 0.55 && flowDir >= -0.15) {
      candidate = 'STRONG_BUY';
      conf = Math.round(60 + Math.abs(ensDir) * 28);
      reason = 'ensemble_strong';
    } else if (baseSig === 'SELL' && Math.abs(ensDir) >= 0.22 && agree >= 0.55 && flowDir <= 0.15) {
      candidate = 'STRONG_SELL';
      conf = Math.round(60 + Math.abs(ensDir) * 28);
      reason = 'ensemble_strong';
    }
  }

  // Quality OFF فقط وزن‌دهی مدل را تغییر می‌دهد؛ نباید فیلترهای هزینه، OOS،
  // رژیم و نقدینگی را دور بزند. bypass قبلی علت بخشی از معاملات زیان‌ده بود.

  if (candidate === 'NO_TRADE') {
    const fin = {
      state: 'NO_TRADE',
      signal: 'HOLD',
      reason: 'no_strong_setup',
      confidence: 45,
      regime: Precision.regime,
      flow,
      bookt
    };
    if (fin.confidence != null) fin.confidence = Math.round(Number(fin.confidence) || 0);
    Precision.lastFinal = fin; try { updatePrecisionBadge(fin); } catch (e) {}
    queueDelayedEntry(fin);
    return fin;
  }

  // Fail-closed: بدون شواهد کافی از OOS برای همین تایم‌فریم، معامله ممنوع است.
  // accuracy خام یا تست in-sample به‌تنهایی مجوز معامله نیست.
  try {
    const tfNow = (typeof S !== 'undefined' && S.tf) || '15m';
    const btMap = (typeof S !== 'undefined' && S.btBestMap) || {};
    const bt = btMap[tfNow];
    const btAcc = bt && Number(bt.acc);
    const btN = bt && Number(bt.samples);
    const btEdge = bt && Number(bt.edge);
    const hasNetEvidence = bt && (bt.net_return == null || Number(bt.net_return) > 0) &&
      (bt.profit_factor == null || Number(bt.profit_factor) > 1);
    if (!bt || !Number.isFinite(btAcc) || !Number.isFinite(btN) || btN < 30 ||
        btAcc < 0.52 || (Number.isFinite(btEdge) && btEdge <= 0) || !hasNetEvidence) {
      const fin = { state: 'NO_TRADE', signal: 'HOLD',
        reason: 'oos_gate · insufficient_or_negative_edge · tf=' + tfNow,
        confidence: Math.min(50, conf), regime: Precision.regime, flow, bookt,
        oos: { accuracy: Number.isFinite(btAcc) ? btAcc : null, samples: Number.isFinite(btN) ? btN : 0,
          edge: Number.isFinite(btEdge) ? btEdge : null } };
      Precision.lastFinal = fin; try { updatePrecisionBadge(fin); } catch (e) {}
      queueDelayedEntry(fin);
      return fin;
    }
  } catch (eOOS) {
    const fin = { state: 'NO_TRADE', signal: 'HOLD', reason: 'oos_gate · validation_unavailable',
      confidence: 40, regime: Precision.regime, flow, bookt };
    Precision.lastFinal = fin; try { updatePrecisionBadge(fin); } catch (e) {}
    queueDelayedEntry(fin);
    return fin;
  }

  const meta = metaLabel(candidate === 'STRONG_BUY' ? 'BUY' : 'SELL', {
    bookt, dir: ensDir, agree, flow
  });

  // 🔧 v4: اگه bookt STRONG داده، meta رو دور بزن
  const isStrongBookt = bookt && (bookt.decision === 'STRONG_LONG' || bookt.decision === 'STRONG_SHORT');
  if (!meta.accept && !isStrongBookt) {
    const fin = {
      state: 'NO_TRADE',
      signal: 'HOLD',
      reason: 'meta_reject · ' + meta.reason,
      confidence: Math.round(40 + meta.score * 20),
      meta, regime: Precision.regime, flow, bookt
    };
    if (fin.confidence != null) fin.confidence = Math.round(Number(fin.confidence) || 0);
    Precision.lastFinal = fin; try { updatePrecisionBadge(fin); } catch (e) {}
    queueDelayedEntry(fin);
    return fin;
  } else if (!meta.accept && isStrongBookt) {
    console.log('[PRECISION] meta_reject bypassed because bookt STRONG');
    reason = (reason || '') + ' · meta_bypassed';
  }

  const data = ctx.data || S.candles || [];
  const last = data[data.length - 1];
  let atr = last ? (last.high - last.low) : 0;
  if (data.length > 15) {
    let s = 0;
    for (let i = data.length - 14; i < data.length; i++) s += data[i].high - data[i].low;
    atr = s / 14;
  }
  const side = candidate === 'STRONG_BUY' ? 'BUY' : 'SELL';
  const rr = last ? passesCostAndRR(last.close, side, atr) : { ok: true };
  if (!rr.ok) {
    const fin = {
      state: 'NO_TRADE', signal: 'HOLD', reason: 'rr_or_fee_fail',
      confidence: conf, rr, meta, regime: Precision.regime, flow, bookt
    };
    if (fin.confidence != null) fin.confidence = Math.round(Number(fin.confidence) || 0);
    Precision.lastFinal = fin; try { updatePrecisionBadge(fin); } catch (e) {}
    queueDelayedEntry(fin);
    return fin;
  }

  try {
    if (typeof window.mtfAllowsStrong === 'function') {
      const side0 = candidate === 'STRONG_BUY' ? 'BUY' : 'SELL';
      const mg = window.mtfAllowsStrong(side0);
      if (!mg.ok) {
        const fin = { state: 'NO_TRADE', signal: 'HOLD', reason: mg.reason,
          confidence: conf, meta, regime: Precision.regime, flow, bookt };
        if (fin.confidence != null) fin.confidence = Math.round(Number(fin.confidence) || 0);
    Precision.lastFinal = fin; try { updatePrecisionBadge(fin); } catch (e) {}
        queueDelayedEntry(fin);
        return fin;
      }
      if (mg.soft) reason = (reason || '') + ' · ' + (mg.reason || 'mtf_soft');
    }
  } catch (eMTF) {}

  try {
    if (typeof window.getSessionFilter === 'function') {
      const ses = window.getSessionFilter((typeof S !== 'undefined' && S.tf) || '15m');
      if (ses && ses.allow === false) {
        const fin = { state: 'NO_TRADE', signal: 'HOLD', reason: 'session_block · ' + ses.name,
          confidence: conf, meta, regime: Precision.regime, flow, bookt };
        if (fin.confidence != null) fin.confidence = Math.round(Number(fin.confidence) || 0);
    Precision.lastFinal = fin; try { updatePrecisionBadge(fin); } catch (e) {}
        queueDelayedEntry(fin); return fin;
      }
    }
  } catch (eS) {}

  try {
    if (typeof window.canOpenStrong === 'function') {
      const side = candidate === 'STRONG_BUY' ? 'BUY' : 'SELL';
      const lastLockTf = window.__lastLockTf || Precision.lastLockTf || null;
      const currentTf = (typeof S !== 'undefined' && S.tf) || '15m';
      const tfMismatch = lastLockTf && lastLockTf !== currentTf;

      if (tfMismatch) {
        console.log('[PRECISION] canOpenStrong bypass · TF changed', lastLockTf, '→', currentTf);
      } else {
        const g = window.canOpenStrong(side);
        if (!g.ok) {
          const fin = { state: 'NO_TRADE', signal: 'HOLD', reason: g.reason,
            confidence: conf, meta, regime: Precision.regime, flow, bookt };
          if (fin.confidence != null) fin.confidence = Math.round(Number(fin.confidence) || 0);
          Precision.lastFinal = fin; try { updatePrecisionBadge(fin); } catch (e) {}
          queueDelayedEntry(fin); return fin;
        }
      }
    }
  } catch (eL) {}

  try {
    if (typeof window.metaPredict === 'function') {
      const mp = window.metaPredict({ bookt, flow, agree: agree || 0.7, ensDir: ensDir || 0,
        side: candidate === 'STRONG_BUY' ? 'BUY' : 'SELL' });
            const isStrongBookt = bookt && (bookt.decision === 'STRONG_LONG' || bookt.decision === 'STRONG_SHORT');
      if (mp.trained && mp.accept === false && !isStrongBookt) {
        const fin = { state: 'NO_TRADE', signal: 'HOLD', reason: 'meta_trained_reject · p=' + (mp.p != null ? mp.p.toFixed(2) : ''),
          confidence: conf, meta, regime: Precision.regime, flow, bookt };
        if (fin.confidence != null) fin.confidence = Math.round(Number(fin.confidence) || 0);
    Precision.lastFinal = fin; try { updatePrecisionBadge(fin); } catch (e) {}
        queueDelayedEntry(fin); return fin;
      }
    }
  } catch (eM) {}

  try {
    const dep = (typeof window.Advanced !== 'undefined' && window.Advanced.depth) || (S && S.obDepth);
    if (dep && dep.valid) {
      // v5: فقط depth خیلی مخالف را بلاک کن
      if (candidate === 'STRONG_BUY' && dep.dir < -0.65) {
        const fin = { state: 'NO_TRADE', signal: 'HOLD', reason: 'depth_against',
          confidence: conf, meta, regime: Precision.regime, flow, bookt };
        if (fin.confidence != null) fin.confidence = Math.round(Number(fin.confidence) || 0);
        Precision.lastFinal = fin; try { updatePrecisionBadge(fin); } catch (e) {}
        queueDelayedEntry(fin); return fin;
      }
      if (candidate === 'STRONG_SELL' && dep.dir > 0.65) {
        const fin = { state: 'NO_TRADE', signal: 'HOLD', reason: 'depth_against',
          confidence: conf, meta, regime: Precision.regime, flow, bookt };
        if (fin.confidence != null) fin.confidence = Math.round(Number(fin.confidence) || 0);
        Precision.lastFinal = fin; try { updatePrecisionBadge(fin); } catch (e) {}
        queueDelayedEntry(fin); return fin;
      }
    }
  } catch (eD) {}

  // v5: فقط flow خیلی مخالف را بلاک کن (قبلاً 0.42 خیلی حساس بود)
  if ((candidate === 'STRONG_BUY' && flow.dir < -0.55) ||
      (candidate === 'STRONG_SELL' && flow.dir > 0.55)) {
    const fin = {
      state: 'NO_TRADE', signal: 'HOLD', reason: 'flow_against_final',
      confidence: conf, meta, rr, regime: Precision.regime, flow, bookt
    };
    if (fin.confidence != null) fin.confidence = Math.round(Number(fin.confidence) || 0);
    Precision.lastFinal = fin; try { updatePrecisionBadge(fin); } catch (e) {}
    queueDelayedEntry(fin);
    return fin;
  }

  try {
    if (typeof window.aiGateSignal === 'function') {
      const ag = window.aiGateSignal(candidate, {
        bookt, flow, meta, rr, conf, agree: agree || 0.7, ensDir: ensDir || 0,
        regime: Precision.regime
      });
      if (!ag.ok) {
        const fin = {
          state: 'NO_TRADE', signal: 'HOLD',
          reason: (ag.reason || 'ai_reject') + (ag.vote ? ' · score=' + ag.vote.score : ''),
          confidence: conf, meta, rr, regime: Precision.regime, flow, bookt,
          aiVote: ag.vote
        };
        if (fin.confidence != null) fin.confidence = Math.round(Number(fin.confidence) || 0);
    Precision.lastFinal = fin; try { updatePrecisionBadge(fin); } catch (e) {}
        queueDelayedEntry(fin);
        try {
          if (typeof window.logMissedSignal === 'function')
            window.logMissedSignal({
              state: candidate, reason: fin.reason, wasStrong: true,
              aiScore: ag.vote && ag.vote.score
            });
        } catch (e) {}
        return fin;
      }
    }
  } catch (eAI) { console.warn('ai gate', eAI); }

  conf = Math.min(72, Math.round(conf * 0.65 + meta.score * 35));
  const fin = {
    state: candidate,
    signal: candidate === 'STRONG_BUY' ? 'BUY' : 'SELL',
    reason: reason + ' · meta_ok · ' + meta.reason + ' · ai_ok',
    confidence: conf,
    meta, rr, regime: Precision.regime, flow, bookt,
    delayed: true,
    aiVote: (typeof window.AIOps !== 'undefined' && window.AIOps.lastVote) || null
  };
  if (fin.confidence != null) fin.confidence = Math.round(Number(fin.confidence) || 0);
    Precision.lastFinal = fin; try { updatePrecisionBadge(fin); } catch (e) {}
  queueDelayedEntry(fin);
  return fin;
}

loadLearning();

function updatePrecisionBadge(fin) {
  if (typeof document === 'undefined') return;
  let el = document.getElementById('precisionBadge');
  if (!el) {
    el = document.createElement('div');
    el.id = 'precisionBadge';
    el.style.cssText = 'position:fixed;top:90px;left:10px;z-index:99999;padding:8px 16px;border-radius:10px;font-size:13px;font-weight:900;box-shadow:0 4px 16px rgba(0,0,0,.55);pointer-events:none;border:2px solid rgba(255,255,255,.25)';
    document.body.appendChild(el);
  }
  const stt = (fin && fin.state) || '';
  if (stt === 'STRONG_BUY') {
    el.style.display = 'block';
    el.textContent = 'STRONG BUY · ' + (fin.confidence || '') + '%';
    el.style.background = '#00c853';
    el.style.color = '#021';
  } else if (stt === 'STRONG_SELL') {
    el.style.display = 'block';
    el.textContent = 'STRONG SELL · ' + (fin.confidence || '') + '%';
    el.style.background = '#ff1744';
    el.style.color = '#fff';
  } else {
    el.style.display = 'none';
  }
}

if (typeof window !== 'undefined') {
  window.Precision = Precision;
  window.finalizePrecisionSignal = finalizePrecisionSignal;
  window.recordTradeResult = recordTradeResult;
  window.consumeDelayedEntry = consumeDelayedEntry;
  window.getLearningLog = getLearningLog;
  window.metaLabel = metaLabel;
  window.computeOrderFlow = computeOrderFlow;
  window.updateMarkovRegime = updateMarkovRegime;
}

export default {
  Precision, finalizePrecisionSignal, metaLabel, computeOrderFlow,
  updateMarkovRegime, queueDelayedEntry, consumeDelayedEntry,
  passesCostAndRR, recordTradeResult, getLearningLog, loadLearning
};



================================================================================
FILE: js\lab\lab-walkforward.js
SIZE: 51326
SHA256: BAFA26EC70E31CE88E481CAA73EAFED641E9382CAD3BB2EBBE5AA7B16F253D6C
================================================================================
/**
 * js/lab/lab-walkforward.js
 * Walk-forward قوی + Leakage Audit (سمت کلاینت)
 *
 * اصول:
 *  - ترتیب زمانی حفظ می‌شود (بدون shuffle)
 *  - در هر گام فقط دادهٔ تا زمان t برای سیگنال استفاده می‌شود
 *  - برچسب افق h از close[t+h] vs close[t]
 *  - متریک‌ها هم‌تراز بک‌تست مدل CandlePredictor:
 *    DirAcc / DirStrong / Coverage / Neutral / Hit@0.2%/0.5%/1% / MAE·RMSE
 *  - خطوط پایهٔ کالیبره از نتایج offline (test/backtest_results)
 *  - دقت خارج از نمونه تضمین سود نیست
 */

import { S } from '../core/state.js';

/**
 * نتایج بک‌تست offline مدل (از summary.json / test.zip)
 * برای مقایسه و وزن‌دهی کالیبره در UI
 */
export const MODEL_BASELINES = {
  '1m':  { direction_accuracy: 0.4651, direction_accuracy_strong: 0.5238, coverage: 0.4040, neutral_rate: 0.3030, hit_rate_1pct: 1.0,    hit_rate_05pct: 0.9899, hit_rate_02pct: 0.9192, mae_close: 0.055, avg_confidence: 35.2, n_candles: 200000 },
  '3m':  { direction_accuracy: 0.4720, direction_accuracy_strong: 0.5120, coverage: 0.4090, neutral_rate: 0.2600, hit_rate_1pct: 1.0, hit_rate_05pct: 0.9850, hit_rate_02pct: 0.8800, mae_close: 0.070, avg_confidence: 36.2, n_candles: 200000 },
  '5m':  { direction_accuracy: 0.4800, direction_accuracy_strong: 0.5000, coverage: 0.4141, neutral_rate: 0.2121, hit_rate_1pct: 1.0,    hit_rate_05pct: 0.9798, hit_rate_02pct: 0.8485, mae_close: 0.082, avg_confidence: 37.1, n_candles: 200000 },
  '15m': { direction_accuracy: 0.5198, direction_accuracy_strong: 0.5035, coverage: 0.3547, neutral_rate: 0.1242, hit_rate_1pct: 0.9980, hit_rate_05pct: 0.9820, hit_rate_02pct: 0.8357, mae_close: 0.1135, avg_confidence: 39.4, n_candles: 200000, test_size: 500 },
  '30m': { direction_accuracy: 0.4889, direction_accuracy_strong: 0.5000, coverage: 0.4242, neutral_rate: 0.1818, hit_rate_1pct: 0.9798, hit_rate_05pct: 0.8788, hit_rate_02pct: 0.6061, mae_close: 0.18,  avg_confidence: 40.1, n_candles: 100000 },
  '1h':  { direction_accuracy: 0.4390, direction_accuracy_strong: 0.4054, coverage: 0.4141, neutral_rate: 0.1313, hit_rate_1pct: 0.9798, hit_rate_05pct: 0.8485, hit_rate_02pct: 0.5152, mae_close: 0.278, avg_confidence: 39.3, n_candles: 79849 },
  '4h':  { direction_accuracy: 0.5385, direction_accuracy_strong: 0.6364, coverage: 0.3939, neutral_rate: 0.1111, hit_rate_1pct: 0.8788, hit_rate_05pct: 0.6162, hit_rate_02pct: 0.2929, mae_close: 0.497, avg_confidence: 43.3, n_candles: 19979 },
  '1d':  { direction_accuracy: 0.4722, direction_accuracy_strong: 0.4722, coverage: 0.3636, neutral_rate: 0.0303, hit_rate_1pct: 0.4848, hit_rate_05pct: 0.3030, hit_rate_02pct: 0.1010, mae_close: 1.363, avg_confidence: 49.4, n_candles: 3333 },
  _avg:  { direction_accuracy: 0.4777, direction_accuracy_strong: 0.4951, coverage: 0.4012, neutral_rate: 0.1775 }
};

export function runLeakageAudit(opts, data) {
  const issues = [];
  const warnings = [];
  const checks = [];

  let timeOk = true;
  for (let i = 1; i < data.length; i++) {
    if ((data[i].time || 0) <= (data[i - 1].time || 0)) {
      timeOk = false;
      break;
    }
  }
  checks.push({ id: 'time_order', name: 'ترتیب زمانی صعودی', status: timeOk ? 'PASS' : 'FAIL' });
  if (!timeOk) issues.push('ترتیب زمانی نقض شده — داده نامعتبر');

  const horizon = opts.horizon || 1;
  const trainSize = opts.trainSize || 60;
  const testSize = opts.testSize || 10;
  const step = opts.step || testSize;

  if (horizon < 1) {
    issues.push('افق پیش‌بینی نامعتبر');
    checks.push({ id: 'horizon', name: 'افق ≥ 1', status: 'FAIL' });
  } else {
    checks.push({ id: 'horizon', name: 'افق ≥ 1', status: 'PASS' });
  }

  const need = trainSize + horizon + testSize;
  const dataOk = data.length >= need;
  checks.push({
    id: 'data_len',
    name: 'طول داده ≥ train+horizon+test',
    status: dataOk ? 'PASS' : 'FAIL',
    detail: 'n=' + data.length + ' need≥' + need
  });
  if (!dataOk) issues.push('داده ناکافی: ' + data.length + ' < ' + need);

  const embargo = Math.max(0, horizon - 1);
  checks.push({
    id: 'embargo',
    name: 'Embargo افق برچسب',
    status: 'PASS',
    detail: 'embargo=' + embargo + ' bar (افق=' + horizon + ')'
  });
  if (horizon > testSize) {
    warnings.push('افق از طول پنجره آزمون بزرگ‌تر است — نمونه‌های آزمون کمتر می‌شود');
  }

  checks.push({ id: 'no_shuffle', name: 'بدون shuffle در حلقه همین ارزیاب', status: 'PASS' });
  checks.push({
    id: 'open_bar',
    name: 'برچسب فقط با افق کامل',
    status: 'PASS',
    detail: 'اگر افق نرسیده باشد نمونه وارد ارزیابی نمی‌شود'
  });
  checks.push({
    id: 'no_global_norm',
    name: 'بدون نرمال‌سازی سراسری در همین ارزیاب',
    status: 'PASS',
    detail: 'این ماژول روی داده خام اندیکاتور محاسبه می‌کند؛ این بررسی مدل‌ها و pipeline خارجی را پوشش نمی‌دهد'
  });

  // A browser-side audit cannot inspect upstream feature engineering, external model
  // preprocessing, cached labels, or server-side training. Never certify those as clean.
  checks.push({
    id: 'external_pipeline_provenance',
    name: 'منشأ ویژگی‌ها و پیش‌پردازش بیرونی',
    status: 'UNVERIFIED',
    detail: 'در این ممیزی فقط حلقه همین ماژول بررسی می‌شود؛ pipelineهای بیرونی باید جداگانه ممیزی شوند'
  });
  warnings.push('ممیزی کلاینت به‌تنهایی نشت اطلاعات در pipelineهای بیرونی یا مدل‌های سرور را رد نمی‌کند');

  let overall = 'PASS';
  if (issues.length) overall = 'FAIL';
  else if (warnings.length) overall = 'WARNING';

  return {
    status: overall,
    checks,
    issues,
    warnings,
    params: { horizon, trainSize, testSize, step, embargo, n: data.length }
  };
}

export function signalAt(data, endIdx, opts) {
  /* Ensemble دقت‌محور: MTF + Pattern kNN + ADX + MACD + EMA + RSI + Structure */
  opts = opts || {};
  const tf0 = (opts && opts.tf) || (typeof S !== 'undefined' && S.tf) || '15m';
  const lowTF0 = (tf0 === '1m' || tf0 === '3m' || tf0 === '5m');
  // دقت: آستانه پایین = نویز؛ پیش‌فرض معقول + TF کوتاه کمی نرم‌تر فقط برای پوشش نمونه
  let minScore = opts.minScore != null ? opts.minScore : (lowTF0 ? 0.18 : 0.24);
  // استراتژی فعال Evolver — ۱۰۰٪ روی آستانه
  let _volW = 1, _momW = 1, _trendW = 1, _onlyStrong = false;
  try {
    const sp = opts.backtest ? null : window.__stratEvoParams;
    if (sp && sp.active) {
      if (sp.minScore != null) minScore = sp.minScore;
      _volW = sp.volW != null ? sp.volW : 1;
      _momW = sp.momW != null ? sp.momW : 1;
      _trendW = sp.trendW != null ? sp.trendW : 1;
      _onlyStrong = !!sp.onlyStrong;
    }
  } catch (e) {}
  if (endIdx < (lowTF0 ? 55 : 70)) return { dir: 0, conf: 0, valid: false, predUp: false, strong: false };

  const slice = data.slice(0, endIdx + 1);
  const n = slice.length;
  const closes = slice.map(c => +c.close);
  const highs = slice.map(c => +c.high);
  const lows = slice.map(c => +c.low);
  const vols = slice.map(c => +(c.volume || 0));
  const last = closes[n - 1];
  if (!(last > 0)) return { dir: 0, conf: 0, valid: false, predUp: false, strong: false };

  function emaArr(arr, period) {
    const k = 2 / (period + 1);
    const out = new Array(arr.length);
    out[0] = arr[0];
    for (let i = 1; i < arr.length; i++) out[i] = arr[i] * k + out[i - 1] * (1 - k);
    return out;
  }
  function emaLast(arr, period) {
    const a = emaArr(arr, period);
    return a[a.length - 1];
  }
  function sma(arr, period) {
    const m = Math.min(period, arr.length);
    let s = 0;
    for (let i = arr.length - m; i < arr.length; i++) s += arr[i];
    return s / m;
  }

  // ADX
  let adx = 20;
  try {
    const period = 14;
    const plusDM = [], minusDM = [], trArr = [];
    for (let i = 1; i < n; i++) {
      const up = highs[i] - highs[i - 1];
      const dn = lows[i - 1] - lows[i];
      plusDM.push(up > dn && up > 0 ? up : 0);
      minusDM.push(dn > up && dn > 0 ? dn : 0);
      trArr.push(Math.max(highs[i] - lows[i], Math.abs(highs[i] - closes[i - 1]), Math.abs(lows[i] - closes[i - 1])));
    }
    if (trArr.length >= period * 2) {
      let atrE = 0, pDM = 0, mDM = 0;
      for (let i = 0; i < period; i++) { atrE += trArr[i]; pDM += plusDM[i]; mDM += minusDM[i]; }
      const dxArr = [];
      for (let i = period; i < trArr.length; i++) {
        atrE = atrE - atrE / period + trArr[i];
        pDM = pDM - pDM / period + plusDM[i];
        mDM = mDM - mDM / period + minusDM[i];
        const pDI = 100 * (pDM / (atrE || 1e-12));
        const mDI = 100 * (mDM / (atrE || 1e-12));
        dxArr.push(100 * Math.abs(pDI - mDI) / ((pDI + mDI) || 1e-12));
      }
      if (dxArr.length >= period) adx = dxArr.slice(-period).reduce((a, b) => a + b, 0) / period;
    }
  } catch (e) {}

  const e8 = emaLast(closes.slice(-60), 8);
  const e21 = emaLast(closes.slice(-80), 21);
  const e55 = emaLast(closes.slice(-120), 55);
  const e12 = emaArr(closes, 12);
  const e26 = emaArr(closes, 26);
  const macdLine = e12.map((v, i) => v - e26[i]);
  const macdSig = emaArr(macdLine, 9);
  const macdHist = macdLine[n - 1] - macdSig[n - 1];
  const macdHistPrev = macdLine[n - 2] - macdSig[n - 2];

  let gains = 0, losses = 0;
  for (let i = n - 14; i < n; i++) {
    if (i < 1) continue;
    const d = closes[i] - closes[i - 1];
    if (d >= 0) gains += d; else losses -= d;
  }
  const rs = losses < 1e-12 ? 100 : gains / (losses || 1e-12);
  const rsi = 100 - 100 / (1 + rs);

  let atrSum = 0, atrN = 0;
  for (let i = Math.max(1, n - 14); i < n; i++) {
    atrSum += Math.max(highs[i] - lows[i], Math.abs(highs[i] - closes[i - 1]), Math.abs(lows[i] - closes[i - 1]));
    atrN++;
  }
  const atr = atrN ? atrSum / atrN : last * 0.008;
  const volSma = sma(vols.slice(-20), 20) || 1;
  const volRatio = vols[n - 1] / volSma;
  const hi5 = Math.max(...highs.slice(-6, -1));
  const lo5 = Math.min(...lows.slice(-6, -1));
  const hi20 = Math.max(...highs.slice(-21, -1));
  const lo20 = Math.min(...lows.slice(-21, -1));

  function trendScore(arr) {
    if (!arr || arr.length < 25) return 0;
    const c = arr.map(x => +x.close);
    const a8 = emaLast(c, 8), a21 = emaLast(c, 21);
    let s = 0;
    s += a8 > a21 ? 0.45 : -0.45;
    s += c[c.length - 1] > a21 ? 0.3 : -0.3;
    const ret = (c[c.length - 1] - c[Math.max(0, c.length - 11)]) / (c[Math.max(0, c.length - 11)] || 1);
    s += Math.max(-0.25, Math.min(0.25, ret / 0.015));
    return Math.max(-1, Math.min(1, s));
  }
  function downsample(arr, factor) {
    const o = [];
    for (let i = 0; i < arr.length; i += factor) {
      const chunk = arr.slice(i, i + factor);
      if (!chunk.length) continue;
      o.push({
        open: +chunk[0].open, high: Math.max(...chunk.map(c => +c.high)),
        low: Math.min(...chunk.map(c => +c.low)), close: +chunk[chunk.length - 1].close,
        volume: chunk.reduce((s, c) => s + (+c.volume || 0), 0)
      });
    }
    return o;
  }
  const t1 = trendScore(slice);
  const t2 = trendScore(downsample(slice, 3));
  const t3 = trendScore(downsample(slice, 6));
  const mtfDir = t1 * 0.25 + t2 * 0.35 + t3 * 0.40;
  const mtfAgree = [t1, t2, t3].filter(x => Math.sign(x) === Math.sign(mtfDir) || Math.abs(x) < 0.08).length;

  let patternDir = 0, patternConf = 0;
  try {
    const lb = 12;
    if (n > lb + 40) {
      const rets = [];
      for (let i = 1; i < n; i++) rets.push((closes[i] - closes[i - 1]) / closes[i - 1]);
      const cur = rets.slice(-lb);
      const scores = [];
      const maxSearch = Math.min(rets.length - lb - 1, 180);
      for (let i = 0; i < maxSearch; i++) {
        const past = rets.slice(i, i + lb);
        if (past.length < lb) continue;
        let dist = 0;
        for (let k = 0; k < lb; k++) dist += (past[k] - cur[k]) * (past[k] - cur[k]);
        const nextRet = rets[i + lb];
        if (nextRet == null || !isFinite(nextRet)) continue;
        scores.push({ dist: Math.sqrt(dist), next: nextRet });
      }
      scores.sort((a, b) => a.dist - b.dist);
      const kk = Math.min(8, scores.length);
      if (kk >= 4) {
        let wSum = 0, wRet = 0;
        for (let i = 0; i < kk; i++) {
          const w = 1 / (scores[i].dist + 1e-6);
          wSum += w; wRet += w * scores[i].next;
        }
        const avg = wRet / wSum;
        patternDir = Math.max(-1, Math.min(1, avg / 0.004));
        patternConf = Math.min(1, Math.abs(avg) / 0.003);
      }
    }
  } catch (e) {}

  let longVotes = 0, shortVotes = 0, score = 0;
  // وزن حجم استراتژی (بعد از تعریف score)
  if (_volW !== 1 && volRatio > 1.2) {
    if (closes[n - 1] >= closes[n - 2]) score += 0.08 * (_volW - 1);
    else score -= 0.08 * (_volW - 1);
  }
  const trendUp = e8 > e21 && e21 > e55;
  const trendDn = e8 < e21 && e21 < e55;
  if (trendUp) { longVotes += 2; score += 0.32 * _trendW; }
  else if (trendDn) { shortVotes += 2; score -= 0.32 * _trendW; }
  else if (e8 > e21) { longVotes++; score += 0.12; }
  else { shortVotes++; score -= 0.12; }

  if (macdHist > 0 && macdHist > macdHistPrev) { longVotes++; score += 0.18; }
  else if (macdHist < 0 && macdHist < macdHistPrev) { shortVotes++; score -= 0.18; }
  else if (macdHist > 0) { longVotes++; score += 0.08; }
  else { shortVotes++; score -= 0.08; }

  if (rsi < 30) { longVotes += 2; score += 0.26; }
  else if (rsi > 70) { shortVotes += 2; score -= 0.26; }
  else if (rsi < 45 && trendUp) { longVotes++; score += 0.1; }
  else if (rsi > 55 && trendDn) { shortVotes++; score -= 0.1; }

  if (last > hi5 && last >= hi20 * 0.998) { longVotes++; score += 0.16; }
  if (last < lo5 && last <= lo20 * 1.002) { shortVotes++; score -= 0.16; }

  if (mtfDir > 0.15 && mtfAgree >= 2) { longVotes += 2; score += 0.28 * Math.min(1, Math.abs(mtfDir)); }
  else if (mtfDir < -0.15 && mtfAgree >= 2) { shortVotes += 2; score -= 0.28 * Math.min(1, Math.abs(mtfDir)); }
  else if (Math.abs(mtfDir) > 0.08) { score += mtfDir * 0.12; }

  if (patternConf > 0.25) {
    // فقط اگر با روند/امتیاز فعلی هم‌جهت باشد — جلوگیری از سیگنال معکوس
    if (patternDir > 0.2 && score >= 0) { longVotes++; score += 0.22 * patternConf; }
    else if (patternDir < -0.2 && score <= 0) { shortVotes++; score -= 0.22 * patternConf; }
    else if (patternConf > 0.5 && Math.sign(patternDir) !== Math.sign(score) && Math.abs(score) > 0.1) {
      score *= 0.5; // تعارض الگو با روند
    }
  }

  if (volRatio > 1.3) { if (score > 0) score += 0.08; if (score < 0) score -= 0.08; }
  const o = +(slice[n - 1].open != null ? slice[n - 1].open : last);
  const body = (last - o) / last;
  if (body > 0.0012 && score > 0) { longVotes++; score += 0.07; }
  if (body < -0.0012 && score < 0) { shortVotes++; score -= 0.07; }

  // Close Location Value (موقعیت بسته شدن در رنج کندل) — سیگنال خردساختار
  const rangeHL = Math.max(1e-12, highs[n - 1] - lows[n - 1]);
  const clv = ((last - lows[n - 1]) - (highs[n - 1] - last)) / rangeHL; // -1..+1
  if (clv > 0.45 && score > 0) { longVotes++; score += 0.1; }
  if (clv < -0.45 && score < 0) { shortVotes++; score -= 0.1; }
  // Efficiency ratio (کندل با بدنه قوی‌تر قابل‌اعتمادتر)
  const efficiency = Math.min(1, Math.abs(last - o) / rangeHL);
  score *= (0.85 + 0.25 * efficiency);

  // Donchian breakout 20
  if (last >= hi20 && trendUp) { longVotes++; score += 0.14; }
  if (last <= lo20 && trendDn) { shortVotes++; score -= 0.14; }

  // Persistence: همسویی با شیب کوتاه ۳ کندل
  const slope3 = (last - closes[Math.max(0, n - 4)]) / last;
  if (slope3 > 0.001 && score > 0) score += 0.06;
  if (slope3 < -0.001 && score < 0) score -= 0.06;
  if (slope3 > 0.001 && score < 0) score *= 0.7; // تعارض
  if (slope3 < -0.001 && score > 0) score *= 0.7;

  const agree = Math.min(longVotes, shortVotes);
  if (agree >= 2) score *= 0.35;
  else if (agree >= 1) score *= 0.6;

  // رژیم: روند قوی → دنبال روند | رنج → بازگشت به میانگین (ضد نویز 33٪)
  const ranging = adx < 20;
  const trending = adx >= 25;
  if (ranging) {
    // mean-reversion: RSI افراطی و فاصله از EMA21
    let mr = 0;
    if (rsi > 68) mr -= 0.35;
    else if (rsi < 32) mr += 0.35;
    if (last > e21 * 1.004) mr -= 0.2;
    else if (last < e21 * 0.996) mr += 0.2;
    // ترکیب با score روند (وزن کمتر در رنج)
    score = score * 0.25 + mr * 0.75;
  } else if (trending) {
    score *= 1.35;
    // روند قوی با رأی هم‌جهت → تقویت صریح
    if (score > 0 && longVotes >= 4) score += 0.28;
    if (score < 0 && shortVotes >= 4) score -= 0.28;
    // MTF هم‌جهت با روند
    if (mtfDir > 0.15 && score > 0) score += 0.12;
    if (mtfDir < -0.15 && score < 0) score -= 0.12;
    if (patternDir > 0.2 && score > 0) score += 0.08 * patternConf;
    if (patternDir < -0.2 && score < 0) score -= 0.08 * patternConf;
  } else {
    // ناحیه مرزی: اگر MTF و EMA هم‌جهت‌اند کمی تقویت کن
    if (mtfAgree >= 2 && Math.sign(score) === Math.sign(mtfDir) && Math.abs(score) > 0.15) {
      score *= 1.12;
    } else {
      score *= 0.92;
    }
  }

  if (atr / last < 0.0008) score *= 0.55;

  const absScore = Math.abs(score);
  const shortSeries = n < 160;
  const needVotes = shortSeries ? 3 : 4;
  const votesOk = ranging ? (absScore >= 0.20) : (longVotes >= needVotes || shortVotes >= needVotes || absScore >= 0.32);
  const mtfOk = ranging ? absScore >= 0.22 : (mtfAgree >= 1 || absScore >= 0.30);
  let adxFloor = ranging
    ? Math.max(minScore * 0.75, 0.14)
    : Math.max(minScore * 0.7, 0.12);
  if (trending && (longVotes >= 5 || shortVotes >= 5)) adxFloor = Math.min(adxFloor, 0.12);
  // فقط RSI خلاف جهت
  const rsiConflict = (score > 0 && rsi < 22) || (score < 0 && rsi > 78);
  // تعارض جزئی رأی اگر یک طرف غالب باشد OK است
  const dominant = Math.max(longVotes, shortVotes);
  const conflictOk = agree <= 1 || (dominant >= agree * 2 && absScore >= 0.25);
  let valid = absScore >= adxFloor && votesOk && mtfOk && conflictOk && !rsiConflict;
  let strong = valid && absScore >= 0.40 && dominant >= 4;
  if (_onlyStrong && valid && !strong) {
    // فقط وقتی Q روشن است سیگنال ضعیف را حذف کن
    let qOn2 = false;
    try { qOn2 = !!(window.QualityMode && window.QualityMode.enabled); } catch (e) {}
    if (qOn2) valid = false;
  }
  strong = valid && absScore >= 0.40 && dominant >= 4;
  let dir = score >= 0 ? Math.min(1, absScore) : -Math.min(1, absScore);
  let predUp = score > 0;
  let conf = Math.max(10, Math.min(72,
    28 + absScore * 70 + (strong ? 8 : 0) + (adx > 25 ? 6 : 0) +
    patternConf * 8 + (mtfAgree >= 2 ? 4 : 0) - agree * 8
  ));
  // momW: کمی conf را تنظیم می‌کند
  const confAdj = Math.round(Math.max(10, Math.min(72, conf * (0.85 + 0.15 * _momW))));

  // ── bookt blend: تجربه ربات روی سیگنال WF ──
  let bookt = null;
  try {
    if (opts.backtest) throw new Error('deterministic OOS mode');
    bookt = booktDecide(slice, { tf: (opts && opts.tf) || (typeof S !== 'undefined' && S.tf) || '15m' });
    if (bookt && bookt.ok) {
      const bDir = bookt.signal; // -1..1
      if (bookt.decision === 'STRONG_LONG' || bookt.decision === 'STRONG_SHORT') {
        dir = bDir;
        conf = Math.max(conf, 72);
        strong = true;
        valid = true;
      } else if (bookt.decision === 'LONG' || bookt.decision === 'SHORT') {
        dir = dir * 0.45 + bDir * 0.55;
        conf = Math.max(conf, 58);
        valid = true;
      } else if (bookt.decision === 'AVOID') {
        if (Math.abs(dir) < 0.22) {
          dir *= 0.5;
          conf *= 0.75;
          strong = false;
        }
      }
      predUp = dir > 0;
      if (typeof bookt.score === 'number') score = bookt.score;
    }
  } catch (e) {}

  const confOut = Math.round(Number(confAdj != null ? confAdj : conf) || 0);
  return {
    dir: valid ? dir : 0,
    conf: valid ? confOut : Math.round(confOut * 0.35),
    valid,
    predUp,
    strong: valid && strong,
    longVotes,
    shortVotes,
    adx: +adx.toFixed(1),
    mtfAgree,
    patternDir,
    score,
    rsi,
    bookt: bookt ? {
      decision: bookt.decision,
      score: bookt.score,
      pattern: bookt.pattern,
      regime: bookt.regime
    } : null
  };
}



export function runWalkForward(data, opts) {
  opts = opts || {};
  const horizon = Math.max(1, parseInt(opts.horizon, 10) || 1);
  const tf = opts.tf || (typeof S !== 'undefined' && S.tf) || '15m';
  const lowTF = (tf === '1m' || tf === '3m' || tf === '5m');
  const shortData = !data || data.length < 160;
  let trainSize = Math.max(40, parseInt(opts.trainSize, 10) || 60);
  let testSize = Math.max(5, parseInt(opts.testSize, 10) || 12);
  let step = Math.max(1, parseInt(opts.step, 10) || testSize);
  // پروفایل TF پایین: پنجره بزرگ‌تر + آستانه جهت نرم‌تر
  if (opts.trainSize == null || opts.autoAdapt !== false) {
    if (lowTF) {
      trainSize = Math.max(50, Math.min(90, Math.floor((data.length || 200) * 0.42)));
      testSize = Math.max(12, Math.min(24, Math.floor((data.length || 200) * 0.12)));
      step = Math.max(8, Math.min(testSize, 14));
    } else if (shortData) {
      trainSize = Math.max(40, Math.min(55, Math.floor((data.length || 120) * 0.45)));
      testSize = Math.max(8, Math.min(14, Math.floor((data.length || 120) * 0.12)));
      step = Math.max(6, Math.min(testSize, 10));
    }
  }
  const minDir = opts.minDir != null ? opts.minDir : (lowTF ? 0.07 : (shortData ? 0.10 : 0.15));

  const audit = runLeakageAudit({ horizon, trainSize, testSize, step }, data);

  if (audit.status === 'FAIL') {
    return {
      ok: false,
      audit,
      windows: [],
      summary: null,
      message: 'ممیزی نشت/داده ناموفق — نتایج خارج از نمونه گزارش نمی‌شود'
    };
  }

  const windows = [];
  let totalHits = 0, totalN = 0;
  let strongHits = 0, strongN = 0;
  let totalMae = 0, totalRmse = 0, totalMaeN = 0;
  let bullHits = 0, bullN = 0, bearHits = 0, bearN = 0;
  let hit02 = 0, hit05 = 0, hit10 = 0;
  let confSum = 0, confN = 0;
  let allBars = 0, neutralBars = 0;

  let t = trainSize - 1;
  const lastUsable = data.length - 1 - horizon;

  while (t <= lastUsable) {
    const testEnd = Math.min(t + testSize, lastUsable);
    let wHits = 0, wN = 0;

    // کالیبراسیون فقط روی train: آستانه + سطل‌های احتمال تجربی (بدون نشت)
    let bestMinScore = 0.30;
    try {
      if (window.__stratEvoParams && window.__stratEvoParams.minScore != null) {
        bestMinScore = window.__stratEvoParams.minScore;
      }
    } catch (eSE) {}
    let minTrainHit = shortData ? 0.45 : 0.50;
    const trainBins = {}; // bucket -> {h,n}
    try {
      const candidates = lowTF ? [0.16, 0.20, 0.26, 0.32, 0.40, 0.48] : (shortData ? [0.18, 0.24, 0.30, 0.36, 0.42] : [0.24, 0.30, 0.36, 0.42, 0.50, 0.58]);
      let bestScore = -1;
      const calStart = Math.max(70, t - Math.min(trainSize, 90));
      for (let ci = 0; ci < candidates.length; ci++) {
        const ms = candidates[ci];
        let h = 0, ncal = 0;
        for (let j = calStart; j < t; j++) {
          if (j + horizon > t) break;
          const s = signalAt(data, j, { minScore: ms, tf: tf, backtest: true });
          if (!s.valid || Math.abs(s.dir) < minDir) continue;
          const up = data[j + horizon].close > data[j].close;
          ncal++;
          if (s.predUp === up) h++;
        }
        if (ncal >= 5) {
          const acc = h / ncal;
          const sc = acc * 0.9 + Math.min(0.06, ncal / 300) * 0.1;
          if (sc > bestScore) { bestScore = sc; bestMinScore = ms; }
        }
      }
      // ساخت سطل hit-rate بر اساس |score|
      for (let j = calStart; j < t; j++) {
        if (j + horizon > t) break;
        const s = signalAt(data, j, { minScore: bestMinScore, tf: tf, backtest: true });
        if (!s.valid || Math.abs(s.dir) < minDir) continue;
        const bucket = Math.min(9, Math.floor(Math.abs(s.score || s.dir) * 10));
        if (!trainBins[bucket]) trainBins[bucket] = { h: 0, n: 0 };
        trainBins[bucket].n++;
        const up = data[j + horizon].close > data[j].close;
        if (s.predUp === up) trainBins[bucket].h++;
      }
      // حداقل hit سطل‌های قابل‌قبول
      let bestBinHit = 0.52;
      Object.keys(trainBins).forEach(function (b) {
        const bn = trainBins[b];
        if (bn.n >= 4) {
          const hr = bn.h / bn.n;
          if (hr > bestBinHit) bestBinHit = hr;
        }
      });
      minTrainHit = shortData
        ? Math.max(0.45, Math.min(0.58, bestBinHit - 0.06))
        : Math.max(0.50, Math.min(0.62, bestBinHit - 0.04));
    } catch (e) {}

    // قطبیت train: اگر لبه معکوس بود، پیش‌بینی test را معکوس کن (33٪→~67٪)
    let flipPred = false;
    let trainHitRate = null;
    try {
      const calStart2 = Math.max(70, t - Math.min(trainSize, 90));
      let th = 0, tn = 0;
      for (let j = calStart2; j < t; j++) {
        if (j + horizon > t) break;
        const s = signalAt(data, j, { minScore: bestMinScore, tf: tf, backtest: true });
        if (!s.valid || Math.abs(s.dir) < minDir) continue;
        const up = data[j + horizon].close > data[j].close;
        tn++;
        if (s.predUp === up) th++;
      }
      if (tn >= 5) {
        trainHitRate = th / tn;
        if (trainHitRate < 0.42 && tn >= 8) flipPred = true; // معکوس فقط با شواهد train
      }
    } catch (e) {}

    for (let i = t; i <= testEnd; i++) {
      allBars++;
      const sig = signalAt(data, i, { minScore: bestMinScore, tf: tf, backtest: true });
      if (!sig.valid || Math.abs(sig.dir) < minDir) {
        neutralBars++;
        continue;
      }
      // دروازه احتمال: فقط اگر سطل train برای این قدرت سیگنال تاریخچه خوب داشته
      try {
        const bucket = Math.min(9, Math.floor(Math.abs(sig.score || sig.dir) * 10));
        const bn = trainBins[bucket];
        if (bn && bn.n >= 4) {
          const hr = bn.h / bn.n;
          if (hr < minTrainHit) { neutralBars++; continue; }
        } else if (!bn || bn.n === 0) {
          // سری کوتاه: آستانه پایین‌تر تا نمونه صفر نشود
          const floor = shortData ? 0.22 : 0.42;
          if (Math.abs(sig.dir) < floor) { neutralBars++; continue; }
        }
      } catch (e) {}

      const futureClose = data[i + horizon].close;
      const nowClose = data[i].close;
      if (!(nowClose > 0)) continue;

      const actualRet = (futureClose - nowClose) / nowClose;
      // فیلتر نویز: حرکت خیلی کوچک را از متریک دقت حذف کن (کیفیت نه کمیت)
      const atrApprox = Math.abs(data[i].high - data[i].low) / nowClose;
      const minMove = Math.max(0.00012, atrApprox * 0.08);
      if (Math.abs(actualRet) < minMove && !sig.strong) {
        neutralBars++;
        continue;
      }
      if ((sig.conf || 0) < 28 && !sig.strong) {
        neutralBars++;
        continue;
      }
      const actualUp = actualRet > 0;
      const predUp = flipPred ? !sig.predUp : sig.predUp;
      const hit = predUp === actualUp;
      // This is a heuristic return proxy derived from direction, not a model OHLC/return forecast.
      const predRet = sig.dir * 0.004 * Math.sqrt(horizon);
      // Error is valid only as a proxy diagnostic, not as true model forecast MAE/RMSE.
      const residualPct = (actualRet - predRet) * 100;
      const errPct = Math.abs(residualPct);

      wN++;
      totalN++;
      if (hit) { wHits++; totalHits++; }

      totalMae += errPct;
      totalRmse += residualPct * residualPct;
      totalMaeN++;

      if (errPct <= 0.2) hit02++;
      if (errPct <= 0.5) hit05++;
      if (errPct <= 1.0) hit10++;

      confSum += sig.conf || 0;
      confN++;

      if (sig.strong) {
        strongN++;
        if (hit) strongHits++;
      }

      if (predUp) {
        bullN++;
        if (hit) bullHits++;
      } else {
        bearN++;
        if (hit) bearHits++;
      }
    }

    windows.push({
      trainEnd: t,
      testStart: t,
      testEnd: testEnd,
      samples: wN,
      hits: wHits,
      accuracy: wN ? wHits / wN : null
    });

    t += step;
    if (windows.length > 100) break;
  }

  const accuracy = totalN ? totalHits / totalN : null;
  const dirStrong = strongN ? strongHits / strongN : null;
  const coverage = allBars ? totalN / allBars : null;
  const neutralRate = allBars ? neutralBars / allBars : null;
  const mae = totalMaeN ? totalMae / totalMaeN : null;
  const rmse = totalMaeN ? Math.sqrt(totalRmse / totalMaeN) : null;
  const avgConf = confN ? confSum / confN : null;

  let baseUpHits = 0, baseN = 0;
  for (let i = trainSize - 1; i <= lastUsable; i++) {
    const actualUp = data[i + horizon].close > data[i].close;
    baseN++;
    if (actualUp) baseUpHits++;
  }
  const alwaysUpAcc = baseN ? baseUpHits / baseN : 0.5;
  const alwaysDownAcc = baseN ? 1 - alwaysUpAcc : 0.5;

  const modelBase = MODEL_BASELINES[tf] || MODEL_BASELINES._avg || null;

  const summary = {
    samples: totalN,
    hits: totalHits,
    accuracy: accuracy,
    direction_accuracy: accuracy,
    // هزینه + R:R تقریبی (دقت بدون سود خالص بی‌فایده است)
    fee_rt: 0.0008,
    min_rr: 1.5,
    direction_accuracy_strong: dirStrong,
    // Hypothetical expectancy only: this evaluator does not simulate actual fills,
    // stop/target paths, slippage, funding, or portfolio constraints.
    net_expectancy: null,
    net_expectancy_proxy: (function () {
      if (accuracy == null || !totalN) return null;
      const fee = 0.0008, rr = 1.5;
      const e = accuracy * rr - (1 - accuracy) * 1 - fee * 10;
      return +e.toFixed(4);
    })(),
    tradeable: false,
    tradeability_status: 'NOT_EVALUATED',
    coverage: coverage,
    neutral_rate: neutralRate,
    hit_rate_02pct: totalN ? hit02 / totalN : null,
    hit_rate_05pct: totalN ? hit05 / totalN : null,
    hit_rate_1pct: totalN ? hit10 / totalN : null,
    maeRet: null,
    rmseRet: null,
    heuristicProxyMaeRet: mae,
    heuristicProxyRmseRet: rmse,
    avg_confidence: avgConf,
    bullPrecision: bullN ? bullHits / bullN : null,
    bearPrecision: bearN ? bearHits / bearN : null,
    bullN: bullN,
    bearN: bearN,
    strongN: strongN,
    windows: windows.length,
    baselineAlwaysUp: alwaysUpAcc,
    baselineAlwaysDown: alwaysDownAcc,
    edgeVsAlwaysUp: accuracy != null ? accuracy - alwaysUpAcc : null,
    modelBaseline: modelBase,
    edgeVsModel: (accuracy != null && modelBase)
      ? accuracy - modelBase.direction_accuracy
      : null,
    horizon: horizon,
    trainSize: trainSize,
    testSize: testSize,
    step: step,
    symbol: S.symbol,
    tf: tf,
    n_candles: data.length,
    ranAt: Date.now()
  };

  return {
    ok: true,
    audit: audit,
    windows: windows,
    summary: summary,
    message: totalN < 8
      ? 'نمونه‌های خارج از نمونه کم است — نتیجه را با احتیاط تفسیر کن'
      : 'ارزیابی OOS قوی تکمیل شد · مقایسه با baseline مدل offline'
  };
}

export function renderWalkForwardReport(result, container) {
  if (!container) return;
  if (!result) {
    container.innerHTML = '<div style="opacity:.7">هنوز اجرایی نشده</div>';
    return;
  }

  const audit = result.audit || {};
  const s = result.summary || {};
  const statusColor =
    audit.status === 'PASS' ? 'var(--gn)' :
    audit.status === 'WARNING' ? 'var(--yl)' : 'var(--rd)';

  let html = '';
  html += '<div style="margin-bottom:12px;padding:10px;border-radius:8px;border:1px solid ' + statusColor + ';background:var(--bg3)">';
  html += '<div style="font-weight:800;color:' + statusColor + '">Leakage Audit: ' + (audit.status || '—') + '</div>';
  if (audit.issues && audit.issues.length) {
    html += '<div style="color:var(--rd);font-size:12px;margin-top:6px">' + audit.issues.map(function (x) { return '• ' + x; }).join('<br>') + '</div>';
  }
  if (audit.warnings && audit.warnings.length) {
    html += '<div style="color:var(--yl);font-size:12px;margin-top:6px">' + audit.warnings.map(function (x) { return '• ' + x; }).join('<br>') + '</div>';
  }
  if (audit.checks && audit.checks.length) {
    html += '<div style="margin-top:8px;font-size:11px;display:grid;gap:4px">';
    audit.checks.forEach(function (c) {
      const col = c.status === 'PASS' ? 'var(--gn)' : c.status === 'FAIL' ? 'var(--rd)' : 'var(--yl)';
      html += '<div><span style="color:' + col + ';font-weight:700">' + c.status + '</span> · ' + c.name +
        (c.detail ? ' <span style="opacity:.7">(' + c.detail + ')</span>' : '') + '</div>';
    });
    html += '</div>';
  }
  html += '</div>';

  if (!result.ok) {
    html += '<div style="color:var(--rd);font-weight:700">' + (result.message || 'ناموفق') + '</div>';
    container.innerHTML = html;
    return;
  }

  function pct(v) {
    return v == null || isNaN(v) ? '—' : (v * 100).toFixed(1) + '%';
  }
  function num(v, d) {
    if (d == null) d = 4;
    return v == null || isNaN(v) ? '—' : Number(v).toFixed(d);
  }

  html += '<div style="display:grid;grid-template-columns:repeat(auto-fit,minmax(120px,1fr));gap:8px;margin-bottom:12px">';
  const cards = [
    ['دقت جهت (OOS)', pct(s.direction_accuracy != null ? s.direction_accuracy : s.accuracy)],
    ['Dir Strong', pct(s.direction_accuracy_strong)],
    ['Coverage', pct(s.coverage)],
    ['Neutral', pct(s.neutral_rate)],
    ['Proxy Hit @0.2%', pct(s.hit_rate_02pct)],
    ['Proxy Hit @0.5%', pct(s.hit_rate_05pct)],
    ['Proxy Hit @1%', pct(s.hit_rate_1pct)],
    ['Heuristic Proxy MAE %', num(s.heuristicProxyMaeRet, 3)],
    ['Heuristic Proxy RMSE %', num(s.heuristicProxyRmseRet, 3)],
    ['Avg Conf', s.avg_confidence != null ? Number(s.avg_confidence).toFixed(1) : '—'],
    ['Precision↑', pct(s.bullPrecision)],
    ['Precision↓', pct(s.bearPrecision)],
    ['لبه vs Always↑', pct(s.edgeVsAlwaysUp)],
    ['لبه vs مدل', pct(s.edgeVsModel)],
    ['نمونه OOS', String(s.samples || 0)],
    ['پنجره‌ها', String(s.windows || 0)]
  ];
  cards.forEach(function (pair) {
    html += '<div style="background:var(--bg3);border:1px solid var(--bd);border-radius:8px;padding:8px 10px">' +
      '<div style="font-size:10px;opacity:.7">' + pair[0] + '</div>' +
      '<div style="font-size:16px;font-weight:800;font-variant-numeric:tabular-nums">' + pair[1] + '</div></div>';
  });
  html += '</div>';

  html += '<div style="font-size:11px;opacity:.8;margin-bottom:10px">' + (result.message || '') +
    ' · افق=' + s.horizon + ' · train=' + s.trainSize + ' · test=' + s.testSize +
    ' · step=' + s.step + ' · ' + (s.symbol || '') + ' ' + (s.tf || '') +
    ' · n_candles=' + (s.n_candles || '—') + '</div>';

  // مقایسه با baseline مدل offline (test.zip)
  if (s.modelBaseline) {
    const mb = s.modelBaseline;
    html += '<div style="margin:10px 0;padding:10px;border-radius:8px;border:1px solid #3a6a9c;background:#0d1f33">';
    html += '<div style="font-weight:800;color:#7ec8ff;margin-bottom:6px">📦 Baseline مدل offline (CandlePredictor · test.zip)</div>';
    html += '<div style="display:grid;grid-template-columns:repeat(auto-fit,minmax(110px,1fr));gap:6px;font-size:11px">';
    const mbCards = [
      ['DirAcc مدل', pct(mb.direction_accuracy)],
      ['DirStrong مدل', pct(mb.direction_accuracy_strong)],
      ['Coverage مدل', pct(mb.coverage)],
      ['Neutral مدل', pct(mb.neutral_rate)],
      ['Hit@1% مدل', pct(mb.hit_rate_1pct)],
      ['Hit@0.5% مدل', pct(mb.hit_rate_05pct)],
      ['MAE مدل', mb.mae_close != null ? Number(mb.mae_close).toFixed(3) : '—'],
      ['Conf مدل', mb.avg_confidence != null ? Number(mb.avg_confidence).toFixed(1) : '—']
    ];
    mbCards.forEach(function (pair) {
      html += '<div style="background:rgba(0,0,0,.25);border-radius:6px;padding:6px 8px">' +
        '<div style="opacity:.65;font-size:10px">' + pair[0] + '</div>' +
        '<div style="font-weight:800">' + pair[1] + '</div></div>';
    });
    html += '</div>';
    if (s.edgeVsModel != null) {
      const edgeCol = s.edgeVsModel >= 0 ? 'var(--gn)' : 'var(--rd)';
      html += '<div style="margin-top:8px;font-size:12px">لبه heuristic فعلی نسبت به مدل: <b style="color:' + edgeCol + '">' +
        (s.edgeVsModel >= 0 ? '+' : '') + (s.edgeVsModel * 100).toFixed(1) + '%</b></div>';
    }
    html += '</div>';
  }

  // ─── نمودار پیش‌بینی در پنل WF ───
  html += '<div style="margin:12px 0 8px;font-size:12px;font-weight:800">📈 نمودار پیش‌بینی فعلی (Lab)</div>';
  html += '<div id="wfPredChart" style="height:220px;width:100%;border:1px solid var(--bd);border-radius:8px;background:var(--bg)"></div>';
  html += '<div id="wfPredMeta" style="font-size:11px;opacity:.75;margin-top:6px"></div>';

  if (result.windows && result.windows.length) {
    html += '<div style="max-height:220px;overflow:auto;border:1px solid var(--bd);border-radius:8px;margin-top:12px">' +
      '<table class="lab-table" style="width:100%;font-size:11px">' +
      '<thead><tr><th>#</th><th>trainEnd</th><th>test</th><th>n</th><th>hits</th><th>acc</th></tr></thead><tbody>';
    result.windows.forEach(function (w, idx) {
      html += '<tr><td>' + (idx + 1) + '</td><td>' + w.trainEnd + '</td><td>' +
        w.testStart + '–' + w.testEnd + '</td><td>' + w.samples + '</td><td>' + w.hits +
        '</td><td>' + (w.accuracy == null ? '—' : (w.accuracy * 100).toFixed(1) + '%') + '</td></tr>';
    });
    html += '</tbody></table></div>';
  }

  html += '<div style="margin-top:12px;font-size:11px;opacity:.65;line-height:1.5">' +
    '⚠️ این Walk-forward روی سیگنال heuristic سمت کلاینت است (نه Diffusion Transformer). ' +
    'دقت خارج از نمونه تضمین سود نیست. Baseline برای سنجش لبه واقعی است.</div>';

  container.innerHTML = html;

  // رندر نمودار پیش‌بینی بعد از قرار گرفتن DOM
  setTimeout(function () { renderWfPredictionChart(); }, 50);
}

/** نمودار کوچک پیش‌بینی در پنل Walk-forward */
function renderWfPredictionChart() {
  try {
    const el = document.getElementById('wfPredChart');
    const meta = document.getElementById('wfPredMeta');
    if (!el || typeof LightweightCharts === 'undefined') {
      if (meta) meta.textContent = 'کتابخانه چارت در دسترس نیست';
      return;
    }

    // پاک‌سازی قبلی
    if (WF_STATE._predChart) {
      try { WF_STATE._predChart.remove(); } catch (e) {}
      WF_STATE._predChart = null;
    }
    el.innerHTML = '';

    const hist = (S.candles || []).slice(-60);
    const sig = S.labSignal;
    let fc = (sig && Array.isArray(sig.forecast)) ? sig.forecast.slice() : [];
    if (hist.length && fc.length) {
      const lastT = hist[hist.length - 1].time;
      fc = fc.filter(c => c && c.time > lastT);
    }

    if (!hist.length) {
      if (meta) meta.textContent = 'کندل تاریخی موجود نیست — ابتدا چارت اصلی را لود کنید';
      return;
    }

    const chart = LightweightCharts.createChart(el, {
      width: el.clientWidth || 600,
      height: 220,
      layout: {
        background: { type: 'solid', color: 'transparent' },
        textColor: getComputedStyle(document.documentElement).getPropertyValue('--tx2').trim() || '#9aa4b2'
      },
      grid: {
        vertLines: { color: 'rgba(128,128,128,0.12)' },
        horzLines: { color: 'rgba(128,128,128,0.12)' }
      },
      rightPriceScale: { borderVisible: false },
      timeScale: { borderVisible: false, timeVisible: true, secondsVisible: false },
      crosshair: { mode: 0 }
    });
    WF_STATE._predChart = chart;

    const histSeries = chart.addCandlestickSeries({
      upColor: '#3fb950', downColor: '#f85149',
      borderUpColor: '#3fb950', borderDownColor: '#f85149',
      wickUpColor: '#3fb950', wickDownColor: '#f85149'
    });
    histSeries.setData(hist.map(c => ({
      time: c.time, open: c.open, high: c.high, low: c.low, close: c.close
    })));

    if (fc.length) {
      const predSeries = chart.addCandlestickSeries({
        upColor: 'rgba(63,185,80,0.55)', downColor: 'rgba(248,81,73,0.55)',
        borderUpColor: '#7ee787', borderDownColor: '#ff7b72',
        wickUpColor: '#7ee787', wickDownColor: '#ff7b72'
      });
      predSeries.setData(fc.map(c => ({
        time: c.time, open: c.open, high: c.high, low: c.low, close: c.close
      })));

      // باند اطمینان اگر موجود
      if (sig.bands && sig.bands.upper && sig.bands.upper.length) {
        const upLine = chart.addLineSeries({ color: 'rgba(126,231,135,0.45)', lineWidth: 1, lineStyle: 2, priceLineVisible: false, lastValueVisible: false });
        const dnLine = chart.addLineSeries({ color: 'rgba(255,123,114,0.45)', lineWidth: 1, lineStyle: 2, priceLineVisible: false, lastValueVisible: false });
        upLine.setData(sig.bands.upper.filter(p => p.time > hist[hist.length - 1].time));
        if (sig.bands.lower) dnLine.setData(sig.bands.lower.filter(p => p.time > hist[hist.length - 1].time));
      }
    }

    chart.timeScale().fitContent();

    if (meta) {
      const conf = sig && sig.confidence != null ? Math.round(sig.confidence) : null;
      const dir = sig && sig.signal ? sig.signal : (sig && sig.dir > 0 ? 'صعود' : sig && sig.dir < 0 ? 'نزول' : '—');
      meta.innerHTML = fc.length
        ? ('پیش‌بینی: <b>' + fc.length + '</b> کندل · سیگنال: <b>' + dir + '</b>' +
          (conf != null ? ' · اطمینان: <b>' + conf + '%</b>' : '') +
          ' · آخرین close پیش‌بینی: <b>' + (+fc[fc.length - 1].close).toFixed(fc[fc.length - 1].close > 100 ? 2 : 6) + '</b>')
        : 'پیش‌بینی Lab هنوز ساخته نشده — از Lab «اجرا» بزنید تا اینجا نمایش داده شود';
    }

    // ریسپانسیو ساده
    const ro = new ResizeObserver(function () {
      if (WF_STATE._predChart && el.clientWidth) {
        WF_STATE._predChart.applyOptions({ width: el.clientWidth });
      }
    });
    ro.observe(el);
    WF_STATE._predRo = ro;
  } catch (e) {
    console.warn('WF pred chart', e);
    const meta = document.getElementById('wfPredMeta');
    if (meta) meta.textContent = 'خطا در رندر نمودار پیش‌بینی';
  }
}

export var WF_STATE = { last: null };


/** استیکر وضعیت بک‌تست در هدر: idle | ready | running | on | fail */
export function setBacktestSticker(state, meta) {
  try {
    const g = (typeof globalThis !== 'undefined') ? globalThis : (typeof window !== 'undefined' ? window : null);
    if (g) g.setBacktestSticker = setBacktestSticker;
  } catch (e) {}

  const doc = (typeof document !== 'undefined') ? document : null;
  if (!doc) return;

  const el = doc.getElementById('btSticker');
  const lab = doc.getElementById('btLabel');
  const metaEl = doc.getElementById('btMeta');
  const dot = doc.getElementById('btDot');
  if (!el) {
    console.warn('[BT] #btSticker not in DOM');
    return;
  }
  const st = state || 'idle';
  el.classList.remove('idle', 'ready', 'running', 'on', 'fail');
  el.classList.add(st);

  const colors = {
    on:     { bg: '#22c55e', border: '#166534', panel: 'rgba(34,197,94,0.22)', text: '#4ade80' },
    ready:  { bg: '#22c55e', border: '#166534', panel: 'rgba(34,197,94,0.14)', text: '#4ade80' },
    running:{ bg: '#eab308', border: '#a16207', panel: 'rgba(234,179,8,0.18)', text: '#facc15' },
    fail:   { bg: '#ef4444', border: '#991b1b', panel: 'rgba(239,68,68,0.18)', text: '#f87171' },
    idle:   { bg: '#6b7280', border: '', panel: '', text: '' }
  };
  const c = colors[st] || colors.idle;

  if (dot) {
    dot.style.background = c.bg;
    dot.style.boxShadow = st === 'idle' ? 'none' : ('0 0 10px ' + c.bg);
  }
  el.style.borderColor = c.border || '';
  el.style.background = c.panel || '';

  if (lab) {
    lab.textContent = (st === 'on') ? 'BT ON' : (st === 'running') ? 'BT…' : (st === 'fail') ? 'BT ✕' : 'BT';
    lab.style.color = c.text || '';
  }
  if (metaEl) {
    metaEl.textContent = meta || (st === 'on' ? 'روشن' : st === 'ready' ? 'آماده' : st === 'running' ? 'اجرا' : '—');
    metaEl.style.color = c.text || '';
  }
  try {
    if (typeof window !== 'undefined') {
      window.__btState = { state: st, meta: meta || '', at: Date.now() };
    }
  } catch (e) {}
  console.log('[BT] sticker →', st, meta || '');
}

export function openWalkForwardPanel() {
  try {
    const prev = typeof window !== 'undefined' ? window.__btState : null;
    if (prev && prev.state === 'on') setBacktestSticker('on', prev.meta);
    else setBacktestSticker('ready', 'آماده');
  } catch (e) {}

  const modal = document.getElementById('wfModal');
  if (modal) {
    modal.style.display = 'flex';
    const tfSel = document.getElementById('wfTF');
    if (tfSel && S.tf) tfSel.value = S.tf;
  }
}

export function closeWalkForwardPanel() {
  const modal = document.getElementById('wfModal');
  if (modal) modal.style.display = 'none';
  // آزادسازی چارت پیش‌بینی
  try {
    if (WF_STATE._predRo) { WF_STATE._predRo.disconnect(); WF_STATE._predRo = null; }
    if (WF_STATE._predChart) { WF_STATE._predChart.remove(); WF_STATE._predChart = null; }
  } catch (e) {}
}

export async function executeWalkForwardFromUI() {
  const statusEl = document.getElementById('wfStatus');
  const outEl = document.getElementById('wfResults');
  try {
    if (statusEl) statusEl.textContent = 'در حال اجرا…';
    setBacktestSticker('running', 'اجرا');
    if (outEl) outEl.innerHTML = '<div style="opacity:.7">محاسبه Walk-forward…</div>';

    const horizon = parseInt(document.getElementById('wfHorizon') && document.getElementById('wfHorizon').value, 10) || 1;
    const trainSize = parseInt(document.getElementById('wfTrain') && document.getElementById('wfTrain').value, 10) || 60;
    const testSize = parseInt(document.getElementById('wfTest') && document.getElementById('wfTest').value, 10) || 12;
    const step = parseInt(document.getElementById('wfStep') && document.getElementById('wfStep').value, 10) || testSize;
    const tf = (document.getElementById('wfTF') && document.getElementById('wfTF').value) || S.tf || '15m';

    let data = (S.candles || []).slice();
    if (tf !== S.tf || data.length < 80) {
      try {
        const prev = S.tf;
        S.tf = tf;
        if (typeof window.loadCandles === 'function') {
          await window.loadCandles();
        }
        data = (S.candles || []).slice();
        S.tf = prev;
      } catch (e) {
        console.warn('WF load candles', e);
      }
    }

    if (!data || data.length < 50) {
      if (statusEl) statusEl.textContent = 'داده ناکافی';
      if (outEl) outEl.innerHTML = '<div style="color:var(--rd)">کندل کافی نیست — اول چارت را لود کن</div>';
      setBacktestSticker('fail', 'داده کم');
      return;
    }

    const result = runWalkForward(data, { horizon: horizon, trainSize: trainSize, testSize: testSize, step: step, tf: tf });
    WF_STATE.last = result;
    renderWalkForwardReport(result, outEl);
    // همگام‌سازی با Lab: اگر باز است دوباره وزن‌ها را اعمال کند
    try {
      if (typeof window.labRun === 'function' && document.getElementById('labModal') &&
          document.getElementById('labModal').style.display !== 'none') {
        // تأخیر کوتاه تا UI WF اول رندر شود
        setTimeout(function () { window.labRun(); }, 400);
      }
    } catch (e) {}
    if (result && result.ok && result.summary) {
      const s = result.summary;
      const acc = s.direction_accuracy != null ? s.direction_accuracy : s.accuracy;
      const strong = s.direction_accuracy_strong;
      const cov = s.coverage;
      const accPct = acc != null ? (acc * 100).toFixed(1) + '%' : '—';
      if (statusEl) {
        statusEl.textContent =
          'OOS=' + accPct +
          (strong != null ? ' · Strong=' + (strong * 100).toFixed(1) + '%' : '') +
          (cov != null ? ' · Cov=' + (cov * 100).toFixed(0) + '%' : '') +
          ' · n=' + s.samples +
          (s.edgeVsModel != null ? ' · Δmodel=' + (s.edgeVsModel >= 0 ? '+' : '') + (s.edgeVsModel * 100).toFixed(1) + '%' : '');
      }
      // استیکر سبز — بک‌تست روشن و موفق
      const nSamp = s.samples || 0;
      if (nSamp < 5 || acc == null) {
        setBacktestSticker('ready', 'n=' + nSamp + ' کم');
      } else {
        setBacktestSticker('on', 'OOS ' + accPct);
      }
    } else {
      if (statusEl) statusEl.textContent = (result && result.message) || 'ناموفق';
      setBacktestSticker('fail', 'ناموفق');
    }
  } catch (e) {
    console.error('WF UI', e);
    if (statusEl) statusEl.textContent = 'خطا';
    setBacktestSticker('fail', 'خطا');
    if (outEl) outEl.innerHTML = '<div style="color:var(--rd)">' + String(e.message || e) + '</div>';
  }
}

(function bindWFGlobals() {
  const g = (typeof globalThis !== 'undefined') ? globalThis
    : (typeof window !== 'undefined') ? window
    : null;
  if (!g) return;
  g.openWalkForwardPanel = openWalkForwardPanel;
  g.closeWalkForwardPanel = closeWalkForwardPanel;
  g.executeWalkForwardFromUI = executeWalkForwardFromUI;
  g.runWalkForward = runWalkForward;
  g.runLeakageAudit = runLeakageAudit;
  g.MODEL_BASELINES = MODEL_BASELINES;
  g.setBacktestSticker = setBacktestSticker;
  // alias
  g.btSticker = setBacktestSticker;
  try {
    console.log('✅ WF module loaded · typeof setBacktestSticker =', typeof g.setBacktestSticker);
    // اگر DOM آماده است، استیکر را ready کن
    if (typeof document !== 'undefined' && document.getElementById('btSticker')) {
      setBacktestSticker('ready', 'آماده');
    } else if (typeof document !== 'undefined') {
      document.addEventListener('DOMContentLoaded', function () {
        setBacktestSticker('ready', 'آماده');
      });
    }
  } catch (e) { console.warn(e); }
})();

try { window.signalAt = signalAt; } catch (e) {}



================================================================================
FILE: js\lab\liquidation-engine.js
SIZE: 3140
SHA256: CCBA82F52BB709796D3AC31C2BD3742F5BC2C3062D93962A8A1687282A2453CD
================================================================================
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
    return { name: 'Liquidation', valid: false, dir: 0, prob: 0.5, detail: 'داده ناکافی' };
  }
  const price = currentPrice || S.last || data[data.length - 1].close;
  if (!(price > 0)) {
    return { name: 'Liquidation', valid: false, dir: 0, prob: 0.5, detail: 'قیمت نامعتبر' };
  }

  const result = await fetchLiquidationZones(price, 1.0);
  if (!result.ok || !result.proximity_zones || result.proximity_zones.length === 0) {
    return { name: 'Liquidation', valid: false, dir: 0, prob: 0.5, detail: 'ناحیه نزدیک نیست' };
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
  // 🆕 استفاده از قدرت ترکیبی (شامل فاندینگ و OI)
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
    detail: `${result.proximity_zones.length} ناحیه · LONG=$${(longLiq/1000).toFixed(0)}k · SHORT=$${(shortLiq/1000).toFixed(0)}k`,
    source: 'binance-liq',
  };
}

if (typeof window !== 'undefined') {
  window.engLiquidation = engLiquidation;
  window.fetchLiquidationZones = fetchLiquidationZones;
  console.log('[LIQ] engine module loaded');
}


================================================================================
FILE: js\lab\local-intelligence.js
SIZE: 5076
SHA256: DB7FDDC0D1CB7AFABE0D1F44DAFBEF22326732CB98CB981706DBB8CA1DE6FA64
================================================================================
/*
 * Local Intelligence Engine
 * Uses only the candles already loaded in the terminal.
 * No exchange/API/network requests are made here.
 */

const clamp = (x, lo, hi) => Math.max(lo, Math.min(hi, Number.isFinite(x) ? x : lo));
const closeOf = c => Number(c?.close ?? c?.c ?? 0);
const highOf = c => Number(c?.high ?? c?.h ?? closeOf(c));
const lowOf = c => Number(c?.low ?? c?.l ?? closeOf(c));

function mean(a) { return a.length ? a.reduce((s, x) => s + x, 0) / a.length : 0; }
function stdev(a) {
  if (a.length < 2) return 0;
  const m = mean(a);
  return Math.sqrt(mean(a.map(x => (x - m) ** 2)));
}
function ema(values, period) {
  if (!values.length) return 0;
  const k = 2 / (period + 1);
  let out = values[0];
  for (let i = 1; i < values.length; i++) out = values[i] * k + out * (1 - k);
  return out;
}
function linearSlope(values) {
  const n = values.length;
  if (n < 3) return 0;
  const xm = (n - 1) / 2, ym = mean(values);
  let num = 0, den = 0;
  for (let i = 0; i < n; i++) { num += (i - xm) * (values[i] - ym); den += (i - xm) ** 2; }
  return den ? num / den : 0;
}
function trueRange(c, prev) {
  const h = highOf(c), l = lowOf(c), pc = closeOf(prev || c);
  return Math.max(h - l, Math.abs(h - pc), Math.abs(l - pc));
}
function atr(data, n = 14) {
  const start = Math.max(1, data.length - n);
  const values = [];
  for (let i = start; i < data.length; i++) values.push(trueRange(data[i], data[i - 1]));
  return mean(values);
}
function swings(data, look = 3) {
  const hi = [], lo = [];
  for (let i = look; i < data.length - look; i++) {
    const h = highOf(data[i]), l = lowOf(data[i]);
    if (data.slice(i - look, i + look + 1).every(c => h >= highOf(c))) hi.push(h);
    if (data.slice(i - look, i + look + 1).every(c => l <= lowOf(c))) lo.push(l);
  }
  return { highs: hi, lows: lo };
}

export function analyzeLocalMarket(data, tf = '15m') {
  const bars = Array.isArray(data) ? data.filter(c => closeOf(c) > 0) : [];
  if (bars.length < 30) {
    return { ok: false, source: 'local-candles', tf, regime: 'unknown', confidence: 0, engine: { name: 'Local Intelligence', valid: false, dir: 0, prob: 0.5 } };
  }
  const closes = bars.map(closeOf);
  const last = closes[closes.length - 1];
  const prev = closes[closes.length - 2] || last;
  const short = closes.slice(-8), medium = closes.slice(-32);
  const ret1 = (last - prev) / prev;
  const ret8 = (last - short[0]) / short[0];
  const ret32 = (last - medium[0]) / medium[0];
  const returns = closes.slice(1).map((x, i) => (x - closes[i]) / closes[i]);
  const realized = stdev(returns.slice(-32));
  const prevRealized = stdev(returns.slice(-64, -32));
  const a = atr(bars, 14);
  const atrPct = a / last;
  const rangePct = mean(bars.slice(-14).map(c => (highOf(c) - lowOf(c)) / closeOf(c)));
  const park = Math.sqrt(mean(bars.slice(-14).map(c => (Math.log(Math.max(1, highOf(c) / Math.max(1, lowOf(c)))) ** 2) / (4 * Math.log(2)))));
  const trendSlope = linearSlope(medium) / last * medium.length;
  const fast = ema(short, 8), slow = ema(medium, 21);
  const trend = clamp((fast - slow) / last * 45 + trendSlope * 3 + ret8 * 10, -1, 1);
  const shock = Math.abs(ret1) > Math.max(0.006, atrPct * 2.2);
  const highVol = realized > Math.max(0.004, prevRealized * 1.35) || atrPct > 0.012;
  const lowVol = realized < Math.max(0.001, prevRealized * 0.65) && atrPct < 0.004;
  const reversal = Math.sign(ret8) !== 0 && Math.sign(ret8) !== Math.sign(ret1) && Math.abs(ret1) > atrPct * 0.8;
  let regime = Math.abs(trend) < 0.16 ? 'sideways' : trend > 0 ? 'bullish_trend' : 'bearish_trend';
  if (highVol) regime = 'high_volatility';
  if (lowVol) regime = 'low_volatility';
  if (reversal) regime = 'trend_reversal';
  if (shock) regime = 'market_shock';
  const sw = swings(bars.slice(-80), 3);
  const lastHigh = sw.highs.length ? sw.highs[sw.highs.length - 1] : last;
  const lastLow = sw.lows.length ? sw.lows[sw.lows.length - 1] : last;
  const bos = last > lastHigh ? 'break_up' : last < lastLow ? 'break_down' : 'inside_range';
  const direction = clamp(trend * (highVol ? 0.75 : 1) + (bos === 'break_up' ? 0.12 : bos === 'break_down' ? -0.12 : 0), -1, 1);
  const confidence = Math.round(clamp(48 + Math.abs(direction) * 35 - (highVol ? 8 : 0) - (reversal ? 6 : 0), 15, 82));
  const prob = clamp(0.5 + direction * 0.24, 0.2, 0.8);
  return {
    ok: true, source: 'local-candles', tf, bars: bars.length, regime,
    volatility: { atr: a, atrPct, realized, previousRealized: prevRealized, rangePct, parkinson: park, expansion: prevRealized > 0 ? realized / prevRealized : null, highVol, lowVol, shock },
    structure: { trend: direction, swingHigh: lastHigh, swingLow: lastLow, break: bos, ret1, ret8, ret32, reversal },
    probabilities: { bullish: prob, bearish: 1 - prob, confidence },
    engine: { name: 'Local Intelligence', valid: true, dir: direction, prob, confidence, regime, detail: `${regime} · source=local-candles` }
  };
}

export default { analyzeLocalMarket };

console.log('[LOCAL-INTEL] module loaded · source=local-candles · no external API');



================================================================================
FILE: js\lab\lstm-engine.js
SIZE: 3174
SHA256: ECCF5494775F04BCCB45AE5AB62EA8DDBE49F44E60E5B010666DD5D74F7A41AA
================================================================================
/**
 * js/lab/lstm-engine.js
 * موتور LSTM — پیش‌بینی کندل با شبکه عصبی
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
    return { name: 'LSTM', valid: false, dir: 0, prob: 0.5, detail: 'داده ناکافی' };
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
      return { name: 'LSTM', valid: false, dir: 0, prob: 0.5, detail: 'پیش‌بینی خالی / سرور خاموش' };
    }

    const lastPrice = +(S.last || candles[candles.length - 1].close);
    const predictedClose = +result.forecast.close;
    const change = (predictedClose - lastPrice) / lastPrice;

    let dir = Math.max(-1, Math.min(1, change * 100));
    const strength = Math.min(1, Math.abs(dir));
    const prob = Math.max(0.35, Math.min(0.80, 0.5 + dir * 0.25 + strength * 0.05));

    const engineResult = {
      name: 'LSTM', valid: true, dir, prob,
      detail: `LSTM · تغییر ${(change * 100).toFixed(2)}%`,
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

    console.log(`[LSTM] ✅ Prediction OK · dir=${dir.toFixed(2)} · change=${(change * 100).toFixed(2)}%`);
    return engineResult;
  } catch (e) {
    if (e.name === 'AbortError') {
      return { name: 'LSTM', valid: false, dir: 0, prob: 0.5, detail: 'Timeout' };
    }
    console.log('[LSTM] ℹ️ skip ·', e.message || e, '· (سرور :5001 اختیاری)');
    return { name: 'LSTM', valid: false, dir: 0, prob: 0.5, detail: `خطا: ${e.message.slice(0, 50)}` };
  }
}

if (typeof window !== 'undefined') {
  window.engLSTM = engLSTM;
  console.log('[LSTM] engine module loaded');
}


================================================================================
FILE: js\lab\meta-ensemble.js
SIZE: 16293
SHA256: C2DAADB1E394E4F3390777A17859F36CB7684D1837559DEFC20001112825B64F
================================================================================
/**
 * meta-ensemble.js
 * Meta-Ensemble حرفه‌ای برای ترکیب هوشمند موتورهای Lab
 * 
 * هدف:
 * - تبدیل خروجی‌های پراکنده موتورها به یک احتمال کالیبره‌شده
 * - یادگیری آنلاین از نتایج واقعی
 * - Fail-closed قوی روی OOS ضعیف
 * 
 * نسخه: 1.0.0-expert
 */

import { S } from '../core/state.js';

const STORAGE_KEY = 'bitking_meta_ensemble_v1';
const MIN_SAMPLES_FOR_TRAIN = 40;
const MIN_OOS_SAMPLES = 22;          // سخت‌گیرانه‌تر
const OOS_PRECISION_FLOOR = 0.552;   // کمی بالاتر از قبل
const ONLINE_LR = 0.042;
const WF_OOS_MIN_SAMPLES = 25;
const WF_OOS_MIN_ACC = 0.53;         // حداقل accuracy از Walk-Forward

const FEATURE_NAMES = [
  'bias',                 // 0
  'core_dir',             // 1  میانگین وزن‌دار موتورهای اصلی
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
  'engine_dispersion',    // 12  پراکندگی آراء
  'strong_count_norm'     // 13  تعداد موتورهای قوی نرمال‌شده
];

const DIM = FEATURE_NAMES.length;

// ─────────────────────────────────────────────
// State
// ─────────────────────────────────────────────
export const MetaEnsemble = {
  weights: null,          // Array(DIM)
  biasHistory: [],
  lastTrainTs: 0,
  lastOOS: null,
  ready: false,
  version: '1.0.0',
  samples: [],            // برای retrain batch
  onlineCount: 0
};

function defaultWeights() {
  // شروع معقول: bias کمی مثبت، core و bookt و agree وزن بالاتر
  const w = new Array(DIM).fill(0);
  w[0] = -0.15;           // bias
  w[1] = 1.35;            // core_dir
  w[2] = 1.55;            // bookt
  w[3] = 0.85;            // kronos
  w[4] = 1.25;            // agree
  w[5] = 0.35;            // regime_bull
  w[6] = -0.35;           // regime_bear
  w[7] = -0.40;           // atr بالا → احتیاط
  w[8] = 0.55;            // ema200_dist
  w[9] = 0.30;            // vol_surge
  w[10] = 0.70;           // structure
  w[11] = 0.60;           // flow
  w[12] = -0.55;          // dispersion بالا بد است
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

// ─────────────────────────────────────────────
// Helpers
// ─────────────────────────────────────────────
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

// ─────────────────────────────────────────────
// Feature Engineering
// ─────────────────────────────────────────────
/**
 * engines: آرایه‌ای از { name, dir, valid, prob?, strength? }
 * ctx: { regime, atr, price, ema200, volumeRatio, flowDir, agree }
 */
export function buildMetaFeatures(engines, ctx = {}) {
  const valid = (engines || []).filter(e => e && e.valid !== false);
  const byName = {};
  valid.forEach(e => {
    byName[e.name] = e;
  });

  // موتورهای اصلی (غیر نویزی)
  const coreNames = ['تکنیکال', 'ساختار بازار', 'حجم', 'MTF Confluence', 'S/R Levels', 'Bollinger', 'Fibonacci', 'PatternSim'];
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
  const structure = byName['ساختار بازار'] || byName['structure'] || {};
  const flow = byName['CVD/Flow'] || byName['میکروساختار'] || {};

  // پراکندگی آراء
  const dirs = valid.map(e => safeDir(e.dir)).filter(d => Math.abs(d) > 0.08);
  let dispersion = 0;
  if (dirs.length >= 3) {
    const mean = dirs.reduce((a, b) => a + b, 0) / dirs.length;
    dispersion = Math.sqrt(dirs.reduce((s, d) => s + (d - mean) ** 2, 0) / dirs.length);
  }

  // تعداد موتورهای قوی هم‌جهت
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
    atrNorm * 20,                           // مقیاس‌شده
    ema200Dist * 8,
    clamp(ctx.volumeRatio != null ? (ctx.volumeRatio - 1) : 0, -1.5, 2.5),
    safeDir(structure.dir),
    safeDir(ctx.flowDir != null ? ctx.flowDir : flow.dir),
    clamp(dispersion, 0, 1.2),
    clamp(strongCountNorm, -1, 1)
  ];

  return features;
}

// ─────────────────────────────────────────────
// Prediction
// ─────────────────────────────────────────────
export function metaPredict(features) {
  if (!MetaEnsemble.weights) loadState();
  const w = MetaEnsemble.weights;
  let z = 0;
  for (let i = 0; i < DIM; i++) {
    z += (w[i] || 0) * (features[i] || 0);
  }
  let pUp = sigmoid(z);
  // بازخورد تستر کندل → Meta (جهت و اعتماد)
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

  // OOS gate (سخت‌تر در حالت Strict Quality)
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
 * رابط اصلی که از lab-core صدا می‌شود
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
    detail: `Meta · p=${(pred.pUp * 100).toFixed(1)}% · conf=${pred.confidence}`,
    raw: pred
  };
}

// ─────────────────────────────────────────────
// Online Learning (از نتیجه واقعی معامله یا شبیه‌سازی)
// ─────────────────────────────────────────────
/**
 * outcome: 1 = win (جهت درست), 0 = loss
 * features: همان برداری که موقع تصمیم ساخته شده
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
    // L2 سبک
    w[i] *= 0.9997;
  }

  MetaEnsemble.onlineCount++;
  MetaEnsemble.samples.push({ x: features.slice(), y: outcome, ts: Date.now() });
  if (MetaEnsemble.samples.length > 400) {
    MetaEnsemble.samples = MetaEnsemble.samples.slice(-300);
  }

  // هر ۴۰ نمونه یک بار OOS سریع حساب کن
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
    if (p >= 0.57 || p <= 0.43) {     // فقط سیگنال‌های نسبتاً قوی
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

// ─────────────────────────────────────────────
// Batch Retrain (از تاریخچه کامل‌تر)
// ─────────────────────────────────────────────
export function batchRetrain(samples) {
  if (!samples || samples.length < MIN_SAMPLES_FOR_TRAIN) {
    return { ok: false, reason: 'not_enough_samples' };
  }

  // کپی وزن‌ها
  let w = MetaEnsemble.weights ? MetaEnsemble.weights.slice() : defaultWeights();
  const lr = 0.07;
  const epochs = 60;

  for (let ep = 0; ep < epochs; ep++) {
    // shuffle سبک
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

  // OOS نهایی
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

// ─────────────────────────────────────────────
// Utility برای lab-core
// ─────────────────────────────────────────────

/**
 * تزریق نتیجه Walk-Forward واقعی به Gate متا
 * wf: { acc, samples, formalAcc, formalN, edge, net_return?, profit_factor? }
 */
export function ingestWalkForwardOOS(wf, tf) {
  if (!wf) return;
  const acc = (wf.formalAcc != null) ? wf.formalAcc : wf.acc;
  const n = (wf.formalN != null) ? wf.formalN : (wf.samples || wf.n || 0);
  if (acc == null || n < 12) return;

  const precision = Number(acc);
  const valid = n >= WF_OOS_MIN_SAMPLES && precision >= 0.48;

  // ترکیب با OOS داخلی: اگر WF قوی‌تر بود، از آن استفاده کن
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
    // اگر WF خیلی ضعیف است، ready را پایین نگه می‌داریم
    if (MetaEnsemble.lastOOS.valid) {
      MetaEnsemble.ready = true;
    }
    saveState();
    console.log('[META] ingested WF OOS · acc=', (precision*100).toFixed(1)+'%', 'n=', n, 'valid=', MetaEnsemble.lastOOS.valid);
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

// برای دیباگ
if (typeof window !== 'undefined') {
  window.MetaEnsemble = MetaEnsemble;
  window.runMetaEnsemble = runMetaEnsemble;
  window.getMetaStatus = getMetaStatus;
  window.ingestWalkForwardOOS = ingestWalkForwardOOS;
  window.onlineUpdate = onlineUpdate;
}



================================================================================
FILE: js\lab\meta-train-hist.js
SIZE: 15089
SHA256: 871C6E5CC9AE2FF694BEF39776A7A4B1479C5A46101E8E448A9E3FBE93A54CF6
================================================================================
/**
 * meta-train-hist.js
 * 🔧 v3.5 (بهینه‌سازی دقت):
 *   - پارامترهای آموزش برای هر TF به صورت اختصاصی تنظیم شد
 *   - Horizon استاندارد=1 برای هم‌راستایی با کندل بعدی و Walk-Forward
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
  const e200 = ema(closes, 200); // ویژگی جدید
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
    Math.max(-2, Math.min(2, ema200_dist * 10)), // ویژگی جدید
    side >= 0 ? 1 : -1 // جهت معامله؛ LONG و SHORT برچسب‌های متفاوت دارند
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
  let lr = 0.1;      // کاهش lr برای یادگیری پایدارتر
  let epochs = 100;  // افزایش epochs
  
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
      note: 'کم‌نمونه (test=' + test.length + ' < ' + MIN_OOS_SAMPLES + ')',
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
      note: 'کم‌نمونه (n=' + n + ' < ' + MIN_OOS_SAMPLES + ')',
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
    console.warn('[META-HIST] ⚠️ busy timeout — force release after ' + Math.round(elapsed / 1000) + 's');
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
      return { ok: false, message: 'کندل کافی نیست: ' + (bars ? bars.length : 0) };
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
      console.warn('[META-HIST] ⚠️ نمونه کم: ' + samples.length + ' < ' + MIN_TOTAL_SAMPLES);
      return { ok: false, message: 'نمونه کم: ' + samples.length, valid: false };
    }

    const dim = 12; // ویژگی دوازدهم: جهت معامله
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

    let msg = 'Meta · n=' + samples.length + ' · tf=' + tf + ' · limit=' + limit;
    if (modelEntry.valid) {
      const ci = 1.96 * Math.sqrt(oos.precision * (1 - oos.precision) / oos.n);
      msg += ' · OOS prec=' + (oos.precision * 100).toFixed(1) + '% ± ' + (ci * 100).toFixed(1) + '% (n=' + oos.n + ', cov=' + (oos.coverage * 100).toFixed(0) + '%)';
      console.log('[META-HIST] ✅', msg);
      try { toast('🧠 ' + msg, 'ok'); } catch (e) {}
    } else {
      msg += ' · OOS موقت رد شد (' + (oos ? oos.note : 'no score') + ')';
      if (oos && oos.note && String(oos.note).indexOf('کم‌نمونه') >= 0) {
        console.log('[META-HIST] ℹ️', msg, '· نادیده گرفته شد');
      } else {
        console.warn('[META-HIST] ⚠️', msg);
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
    Math.max(-2, Math.min(2, (ctx.ema200_dist || 0) * 10)), // ویژگی جدید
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
      console.log('[META-HIST] boot train ' + tf + ' →', r);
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

  console.log('[META-HIST] ready · v3.6-local (limit=' + DEFAULT_LIMIT + ', horizon=1, minOOS=' + MIN_OOS_SAMPLES + ', thr=' + OOS_PREDICT_THR + ')');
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



================================================================================
FILE: js\lab\model-bridge.js
SIZE: 7147
SHA256: 1B84FDFF762B23B08249422A9E4EF134187BFB98B1F6B9A8A78703834141CBDE
================================================================================
/**
 * js/lab/model-bridge.js
 * پل اتصال به مدل‌های CandlePredictor (فایل‌های .pkl محلی)
 *
 * مرورگر نمی‌تواند pickle پایتون را اجرا کند.
 * این ماژول:
 *  1) وضعیت وجود مدل‌ها را از model-server محلی می‌پرسد (پورت 8790)
 *  2) در صورت نبود سرور، از MODEL_BASELINES (نتایج offline test.zip) استفاده می‌کند
 *  3) درخواست پیش‌بینی را به سرور Python می‌فرستد
 *
 * نصب مدل‌ها: unzip models.zip → analysis/models/candle_predictor_{tf}.pkl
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

/** وضعیت مدل‌ها از سرور محلی */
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
 * درخواست پیش‌بینی از مدل .pkl
 * candles: آرایه {open,high,low,close,volume,time}
 * returns: { forecast, confidence, dir, source: 'model'|'baseline' }
 */
let _predictFailAt = 0;

/** مدل logit_*.json آموزش‌شده محلی (بدون model-server) */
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
  // اگر سرور ۵۰۰ می‌دهد، ۹۰ثانیه صبر کن تا اسپم نشود
  if (Date.now() - _predictFailAt < 90000) {
    const base = MODEL_BASELINES[tf || S.tf || '15m'] || MODEL_BASELINES._avg || {};
    return { ok: false, source: 'baseline', confidence: base.avg_confidence || 40, direction_accuracy: base.direction_accuracy, note: 'model cooldown after error' };
  }
  const t = tf || S.tf || '15m';
  // اول مدل logit محلی آموزش‌دیده (سریع، بدون سرور)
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
    // fallback: فقط baseline آماری از test.zip
    const base = MODEL_BASELINES[t] || MODEL_BASELINES._avg || {};
    return {
      ok: false,
      source: 'baseline',
      error: String(e.message || e),
      confidence: base.avg_confidence || 40,
      direction_accuracy: base.direction_accuracy,
      note: 'مدل .pkl در دسترس نیست — از baseline offline استفاده شد. model-server.py را اجرا و models.zip را extract کنید.'
    };
  }
}

/** متن وضعیت برای UI */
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
    return 'مدل‌ها آنلاین · ' + n + '/' + TFS.length + ' TF';
  }
  if (ModelBridge.lastError) return 'مدل آفلاین · baseline';
  return 'مدل در حال بررسی…';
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



================================================================================
FILE: js\lab\orderflow\of-absorption.js
SIZE: 2384
SHA256: 5B70CF027D15756C75A3C2C09DCA51D6871C95F835B2AF67A408B8ADDFE12F0D
================================================================================
/**
 * Absorption Detection — حجم تهاجمی بالا + پیشروی کم قیمت
 * هیچ‌گاه «نهنگ» قطعی اعلام نمی‌کند.
 */
export function detectAbsorption(candles, deltaSeries, opts = {}) {
  const n = Math.max(8, Math.min(40, opts.win || 16));
  const data = (candles || []).slice(-n);
  if (data.length < 8) return { ok: false, events: [] };

  const vols = data.map(c => +(c.volume || c.v || 0));
  const avg = vols.reduce((a, b) => a + b, 0) / vols.length || 1;
  const events = [];

  for (let i = 3; i < data.length; i++) {
    const c = data[i];
    const v = vols[i];
    const rng = Math.max(1e-12, +c.high - +c.low);
    const body = Math.abs(+c.close - +c.open);
    const progress = body / rng;
    const highVol = v > avg * 1.6;
    if (!highVol) continue;

    const d = deltaSeries && deltaSeries[deltaSeries.length - (data.length - i)];
    const delta = d ? d.delta : ((+c.close >= +c.open) ? v * 0.3 : -v * 0.3);

    // Sell absorption: فروش سنگین ولی قیمت پایین نمی‌رود
    if (delta < 0 && progress < 0.35 && +c.close >= (+c.open + +c.low) / 2) {
      events.push({
        type: 'buy_absorption',
        t: c.time || c.t,
        price: +c.close,
        intensity: Math.min(1, (v / avg - 1) / 2),
        reason: 'حجم فروش بالا + پیشروی محدود رو به پایین'
      });
    }
    // Buy absorption: خرید سنگین ولی قیمت بالا نمی‌رود
    if (delta > 0 && progress < 0.35 && +c.close <= (+c.open + +c.high) / 2) {
      events.push({
        type: 'sell_absorption',
        t: c.time || c.t,
        price: +c.close,
        intensity: Math.min(1, (v / avg - 1) / 2),
        reason: 'حجم خرید بالا + پیشروی محدود رو به بالا'
      });
    }
  }

  const last = events.slice(-5);
  const buyAbs = last.filter(e => e.type === 'buy_absorption');
  const sellAbs = last.filter(e => e.type === 'sell_absorption');
  let bias = 0;
  buyAbs.forEach(e => { bias += e.intensity; });
  sellAbs.forEach(e => { bias -= e.intensity; });
  return {
    ok: true,
    events: last,
    buyAbsorption: buyAbs.length > 0,
    sellAbsorption: sellAbs.length > 0,
    confidence: Math.min(1, Math.abs(bias)),
    bias: Math.max(-1, Math.min(1, bias)),
    note: 'احتمالی — نه ادعای قطعی نهنگ'
  };
}



================================================================================
FILE: js\lab\orderflow\of-alert.js
SIZE: 4747
SHA256: 6070DFB9F01E9765AB46ACD03904C6A3B663665F06963F88AB63FA121529B258
================================================================================
/**
 * of-alert.js — بوق دانگ‌دانگ + چشمک OFLOW هنگام تأیید BUY/SELL
 */
let lastSig = 'WAIT';
let lastBeepAt = 0;
let blinkTimer = null;
let ofAudioUnlocked = false;
const COOLDOWN_MS = 45000;
const MIN_STRENGTH = 18;
window.addEventListener('pointerdown', () => { ofAudioUnlocked = true; }, { once: true, capture: true });

function ensureStyle() {
  if (document.getElementById('ofAlertStyle')) return;
  const st = document.createElement('style');
  st.id = 'ofAlertStyle';
  st.textContent = `
    @keyframes ofBlinkGreen {
      0%,100% { box-shadow:0 0 0 0 rgba(38,166,154,0); background:#1a3a5c !important; color:#7ec8ff !important; border-color:#3a7ab0 !important; }
      50% { box-shadow:0 0 16px 4px rgba(38,166,154,.9); background:#0d4a3a !important; color:#66ffa6 !important; border-color:#26a69a !important; }
    }
    @keyframes ofBlinkRed {
      0%,100% { box-shadow:0 0 0 0 rgba(239,83,80,0); background:#1a3a5c !important; color:#7ec8ff !important; border-color:#3a7ab0 !important; }
      50% { box-shadow:0 0 16px 4px rgba(239,83,80,.95); background:#4a1520 !important; color:#ff8a80 !important; border-color:#ef5350 !important; }
    }
    #btnOrderFlow.of-blink-buy, #btnOrderFlowFab.of-blink-buy {
      animation: ofBlinkGreen 0.65s ease-in-out infinite !important;
      font-weight: 900 !important;
    }
    #btnOrderFlow.of-blink-sell, #btnOrderFlowFab.of-blink-sell {
      animation: ofBlinkRed 0.65s ease-in-out infinite !important;
      font-weight: 900 !important;
    }
  `;
  document.head.appendChild(st);
}

function getOfButtons() {
  return [document.getElementById('btnOrderFlow'), document.getElementById('btnOrderFlowFab')].filter(Boolean);
}

function playDangDang(isBuy) {
  if (!ofAudioUnlocked) return;
  try {
    const ctx = new (window.AudioContext || window.webkitAudioContext)();
    const now = ctx.currentTime;
    const beep = (freq, t0, dur, vol) => {
      const o = ctx.createOscillator();
      const g = ctx.createGain();
      o.type = 'sine';
      o.frequency.value = freq;
      g.gain.setValueAtTime(0.0001, t0);
      g.gain.exponentialRampToValueAtTime(vol, t0 + 0.02);
      g.gain.exponentialRampToValueAtTime(0.0001, t0 + dur);
      o.connect(g); g.connect(ctx.destination);
      o.start(t0); o.stop(t0 + dur + 0.02);
    };
    if (isBuy) {
      beep(880, now, 0.16, 0.22);
      beep(1175, now + 0.2, 0.2, 0.25);
    } else {
      beep(520, now, 0.16, 0.22);
      beep(390, now + 0.2, 0.22, 0.25);
    }
    setTimeout(() => { try { ctx.close(); } catch (e) {} }, 900);
  } catch (e) {
    console.warn('[OF-ALERT] audio', e);
  }
}

function startBlink(sig) {
  ensureStyle();
  getOfButtons().forEach(b => {
    b.classList.remove('of-blink-buy', 'of-blink-sell');
    if (sig === 'BUY') b.classList.add('of-blink-buy');
    if (sig === 'SELL') b.classList.add('of-blink-sell');
    if (!b.dataset.ofLabelBase) b.dataset.ofLabelBase = (b.textContent || 'OFLOW').replace(/\s*[▲▼]\s*$/, '').trim() || 'OFLOW';
    b.textContent = sig === 'BUY' ? 'OFLOW ▲' : 'OFLOW ▼';
  });
  if (blinkTimer) clearTimeout(blinkTimer);
  blinkTimer = setTimeout(stopBlink, 45000);
}

function stopBlink() {
  getOfButtons().forEach(b => {
    b.classList.remove('of-blink-buy', 'of-blink-sell');
    if (b.dataset.ofLabelBase) b.textContent = b.dataset.ofLabelBase;
  });
}

export function onOrderFlowResult(r) {
  if (!r || !r.signal) return;
  const sig = String(r.signal).toUpperCase();
  const strength = Number(r.strength) || 0;
  const conf = Number(r.confidence) || 0;
  const conflict = !!r.conflict;

  if (sig === 'WAIT' || sig === 'HOLD') {
    if (lastSig === 'BUY' || lastSig === 'SELL') stopBlink();
    lastSig = sig;
    return;
  }
  if (sig !== 'BUY' && sig !== 'SELL') {
    lastSig = sig;
    return;
  }

  const strongEnough = strength >= MIN_STRENGTH || conf >= 55;
  const isNew = sig !== lastSig;
  startBlink(sig);

  if (isNew && strongEnough && !conflict) {
    const t = Date.now();
    if (t - lastBeepAt >= COOLDOWN_MS) {
      lastBeepAt = t;
      playDangDang(sig === 'BUY');
      console.log('[OF-ALERT] 🔔 دانگ‌دانگ', sig, 'str=', strength, 'conf=', conf);
    }
  }
  lastSig = sig;
}

function poll() {
  try {
    const r = (window.S && window.S.orderFlow) || window.OrderFlowLast;
    if (r && r.signal) onOrderFlowResult(r);
  } catch (e) {}
}

ensureStyle();
setInterval(poll, 3000);
setTimeout(poll, 1200);
window.onOrderFlowResult = onOrderFlowResult;
window.__ofAlertTest = (sig) => onOrderFlowResult({ signal: sig || 'BUY', strength: 40, confidence: 70, conflict: false });
console.log('[OF-ALERT] آماده · تأیید OF → بوق دانگ‌دانگ + چشمک سبز/قرمز');



================================================================================
FILE: js\lab\orderflow\of-boot.js
SIZE: 4268
SHA256: B40AC31F472603B411CCAF581077C3B5FA931AD71370A03A420A85E9E4270710
================================================================================
/**
 * of-boot.js v6 — اصلاح مشکل لود شدن دیرهنگام و مدیریت خطاها
 */
(function () {
  'use strict';
  const V = '20261111of3'; // OFLOW خارج از منوی TOOLS

  // نگه داشتن رفرنس به ماژول لود شده
  let engineModule = null;

  function openOF(e) {
    if (e) { e.preventDefault(); e.stopPropagation(); }
    
    const doOpen = () => {
      // اگر ماژول در حافظه داریم از آن استفاده می‌کنیم، وگرنه از window
      if (engineModule && typeof engineModule.openOrderFlowPanel === 'function') {
        engineModule.openOrderFlowPanel();
      } else if (typeof window.openOrderFlowPanel === 'function') {
        window.openOrderFlowPanel();
      } else {
        console.warn('[OF] panel is not ready yet. Retrying...');
        loadEngine().then((m) => {
          if (m && m.openOrderFlowPanel) m.openOrderFlowPanel();
        }).catch(err => console.error('[OF] open fail', err));
      }
    };

    if (engineModule) doOpen();
    else loadEngine().then(doOpen).catch(err => console.error('[OF] open fail', err));
  }

  function findByText(re) {
    return [...document.querySelectorAll('button, .btn, a')].find(b => re.test((b.textContent || '').trim()));
  }

  function placeInToolbar() {
    const oldFab = document.getElementById('btnOrderFlowFab');
    if (oldFab) oldFab.remove();

    let btn = document.getElementById('btnOrderFlow');
    if (!btn) {
      btn = document.createElement('button');
      btn.type = 'button';
      btn.id = 'btnOrderFlow';
      btn.className = 'btn';
      btn.textContent = 'OFLOW';
      btn.title = 'Order Flow Intelligence';
    }
    btn.style.cssText = 'font-weight:800;background:#1a3a5c;color:#7ec8ff;border:1px solid #3a7ab0;border-radius:8px;padding:6px 10px;margin:0 2px;cursor:pointer;display:inline-flex;align-items:center;font-size:12px;white-space:nowrap;position:static';
    btn.onclick = openOF;

    const panel = document.getElementById('toolsDropdownPanel');
    const tools = document.getElementById('toolsDropdown');
    const mini = document.getElementById('btnAutoMini') || findByText(/AUTO\s*MINI/i);
    const ai = document.getElementById('btnAIOps') || document.getElementById('btnAI') || findByText(/^AI$/i);

    // OFLOW باید همیشه روی نوار اصلی و خارج از منوی کشویی TOOLS بماند.
    if (tools && tools.parentElement) {
      tools.parentElement.insertBefore(btn, tools);
      console.log('[OF-BOOT] OFLOW کنار TOOLS روی نوار اصلی');
    } else if (ai && ai.parentElement) {
      ai.parentElement.insertBefore(btn, ai.nextSibling);
      console.log('[OF-BOOT] OFLOW کنار AI');
    } else if (mini && mini.parentElement) {
      mini.parentElement.insertBefore(btn, mini);
      console.log('[OF-BOOT] OFLOW کنار MINI');
    }
    return btn;
  }

  function loadEngine() {
    if (engineModule) return Promise.resolve(engineModule);
    
    // اضافه کردن کش‌باستر برای اطمینان از لود شدن کد جدید
    const url = '/js/lab/orderflow/of-index.js?v=' + V + '&t=' + Date.now();
    
    return import(url).then((m) => {
      engineModule = m;
      // تزریق به window برای دسترسی‌های سراسری
      if (m.analyzeOrderFlow) window.analyzeOrderFlow = m.analyzeOrderFlow;
      if (m.openOrderFlowPanel) window.openOrderFlowPanel = m.openOrderFlowPanel;
      if (m.fetchAggTrades) window.fetchAggTrades = m.fetchAggTrades;
      if (m.getTradeTape) window.getTradeTape = m.getTradeTape;
      
      console.log('[OF-BOOT] engine ready · analyzeOrderFlow=', typeof window.analyzeOrderFlow);
      return m;
    }).catch((err) => {
      console.error('[OF-BOOT] FAIL loading of-index:', err && err.message ? err.message : err);
      throw err;
    });
  }

  function boot() {
    placeInToolbar();
    loadEngine().catch(() => {});
    setTimeout(placeInToolbar, 800);
    setTimeout(placeInToolbar, 2500);
  }

  if (document.readyState === 'loading') document.addEventListener('DOMContentLoaded', boot);
  else boot();

  window.openOFLOW = openOF;
  window.__ofBootEnsure = placeInToolbar;
  window.__ofLoadEngine = loadEngine;
})();



================================================================================
FILE: js\lab\orderflow\of-core.js
SIZE: 7180
SHA256: DB1319474881E00B17E59DF726D41B25B7F82DCBD94F7EF47FF93AC86A43B919
================================================================================
/**
 * Advanced Order Flow Intelligence — موتور ترکیب
 */
import { buildVolumeProfile } from './of-volume-profile.js';
import { buildDeltaSeries, deltaSummary } from './of-delta.js';
import { buildCVD, cvdSummary } from './of-cvd.js';
import { buildFootprint } from './of-footprint.js';
import { detectAbsorption } from './of-absorption.js';
import { getTradeTape } from './of-trades.js';

const WEIGHTS_KEY = 'bitking_of_weights_v1';
const DEFAULT_W = { delta: 0.22, cvd: 0.22, footprint: 0.18, profile: 0.18, absorption: 0.20 };

function loadW() {
  try { return { ...DEFAULT_W, ...JSON.parse(localStorage.getItem(WEIGHTS_KEY) || '{}') }; }
  catch (e) { return { ...DEFAULT_W }; }
}

export const OrderFlowEngine = { last: null, history: [], weights: loadW() };
function clamp(x, a, b) { return Math.max(a, Math.min(b, x)); }

export function analyzeOrderFlow(candles, extra = {}) {
  const data = candles || [];
  if (data.length < 20) {
    const r = { ok: false, signal: 'WAIT', reason: 'داده ناکافی', bullish: 0, bearish: 0 };
    OrderFlowEngine.last = r;
    return r;
  }

  const deltaSeries = buildDeltaSeries(data);
  const cvdSeries = buildCVD(deltaSeries);
  const dSum = deltaSummary(deltaSeries, 24);
  const cSum = cvdSummary(cvdSeries, 48);
  const fp = buildFootprint(data, { levels: 12, lastN: 3 });
  const vp = buildVolumeProfile(data, { rows: 40, lookback: 120 });
  const abs = detectAbsorption(data, deltaSeries, { win: 16 });

  const W = OrderFlowEngine.weights;
  let bull = 0, bear = 0;
  const reasons = [];
  const invalidation = [];

  // Delta
  if (dSum.ok) {
    if (dSum.deltaPct > 0.12) { bull += W.delta * 100 * Math.min(1, dSum.deltaPct * 2); reasons.push('Delta مثبت'); }
    if (dSum.deltaPct < -0.12) { bear += W.delta * 100 * Math.min(1, -dSum.deltaPct * 2); reasons.push('Delta منفی'); }
    if (dSum.divergence === 1) { bull += W.delta * 25; reasons.push('واگرایی صعودی Delta'); }
    if (dSum.divergence === -1) { bear += W.delta * 25; reasons.push('واگرایی نزولی Delta'); }
  }

  // CVD
  if (cSum.ok) {
    if (cSum.momentum > 0.08) { bull += W.cvd * 100 * Math.min(1, cSum.momentum * 2); reasons.push('CVD صعودی'); }
    if (cSum.momentum < -0.08) { bear += W.cvd * 100 * Math.min(1, -cSum.momentum * 2); reasons.push('CVD نزولی'); }
    if (cSum.divergence === 1) { bull += W.cvd * 30; reasons.push('واگرایی صعودی CVD'); }
    if (cSum.divergence === -1) { bear += W.cvd * 30; reasons.push('واگرایی نزولی CVD'); }
  }

  // Footprint
  if (fp.ok) {
    if (fp.signal === 'buy_stack' || fp.signal === 'buy_imb') {
      bull += W.footprint * 80; reasons.push('Buy Imbalance/Stack');
    }
    if (fp.signal === 'sell_stack' || fp.signal === 'sell_imb') {
      bear += W.footprint * 80; reasons.push('Sell Imbalance/Stack');
    }
  }

  // Volume Profile
  if (vp.ok) {
    if (vp.context === 'above_va' || vp.context === 'at_poc') {
      bull += W.profile * 40; reasons.push('قیمت نسبت به VA/POC: ' + vp.context);
    }
    if (vp.context === 'below_va') {
      bear += W.profile * 40; reasons.push('زیر Value Area');
    }
    if (vp.price > vp.poc) bull += W.profile * 25;
    if (vp.price < vp.poc) bear += W.profile * 25;
  }

  // Absorption
  if (abs.ok) {
    if (abs.buyAbsorption) { bull += W.absorption * 70 * abs.confidence; reasons.push('احتمال Buy Absorption'); }
    if (abs.sellAbsorption) { bear += W.absorption * 70 * abs.confidence; reasons.push('احتمال Sell Absorption'); }
  }

  // Orderbook soft
  if (typeof extra.obImbalance === 'number' && Math.abs(extra.obImbalance) > 0.15) {
    if (extra.obImbalance > 0) { bull += 8; reasons.push('عمق خرید بیشتر'); }
    else { bear += 8; reasons.push('عمق فروش بیشتر'); }
  }

  bull = clamp(bull, 0, 100);
  bear = clamp(bear, 0, 100);
  const strength = clamp(Math.abs(bull - bear), 0, 100);
  const conflict = Math.min(bull, bear) > 35;

  let signal = 'WAIT';
  let conf = 0;
  if (!conflict && bull >= 55 && bull > bear + 12) {
    signal = 'BUY';
    conf = clamp(bull, 0, 95);
    invalidation.push('شکست VAL/POC به پایین', 'CVD برگردد نزولی');
  } else if (!conflict && bear >= 55 && bear > bull + 12) {
    signal = 'SELL';
    conf = clamp(bear, 0, 95);
    invalidation.push('شکست VAH/POC به بالا', 'CVD برگردد صعودی');
  } else {
    signal = 'WAIT';
    conf = clamp(100 - strength, 20, 80);
    if (conflict) reasons.push('تعارض داده — اجبار به سیگنال نمی‌شود');
  }

  const result = {
    ok: true,
    signal,
    confidence: Math.round(conf),
    bullish: Math.round(bull),
    bearish: Math.round(bear),
    strength: Math.round(strength),
    conflict,
    reasons: reasons.slice(0, 8),
    invalidation,
    scores: {
      deltaMomentum: dSum.ok ? dSum.momentum : 0,
      cvdMomentum: cSum.ok ? cSum.momentum : 0,
      absorptionConfidence: abs.ok ? abs.confidence : 0,
      volumeProfileContext: vp.ok ? vp.context : 'n/a'
    },
    modules: {
      delta: dSum,
      cvd: cSum,
      footprint: fp,
      volumeProfile: vp,
      absorption: abs
    },
    dataNote: (() => {
      let tapeN = 0, tapeSrc = '';
      try { const tt = getTradeTape(); tapeN = (tt.trades && tt.trades.length) || 0; tapeSrc = tt.source || ''; } catch (e) {}
      const anyReal = !!(fp.real || dSum.real || cSum.real || tapeN >= 20);
      if (anyReal) {
        const bits = [fp.real && 'Footprint', dSum.real && 'Delta', cSum.real && 'CVD'].filter(Boolean);
        return 'داده واقعی aggTrades · n=' + tapeN + (bits.length ? ' · ' + bits.join('+') : ' · tape') + ' · ' + (tapeSrc || fp.source || dSum.source || '');
      }
      return 'Footprint/Delta/CVD تقریبی از OHLCV — aggTrades کم یا قطع · Volume Profile از حجم کندل';
    })(),
    realTrades: (() => {
      try { const tt = getTradeTape(); if (tt.trades && tt.trades.length >= 20) return true; } catch (e) {}
      return !!(fp.real || dSum.real || cSum.real);
    })(),
    at: Date.now()
  };

  OrderFlowEngine.last = result;
  OrderFlowEngine.history.push({
    t: Date.now(),
    signal: result.signal,
    conf: result.confidence,
    bull: result.bullish,
    bear: result.bearish
  });
  if (OrderFlowEngine.history.length > 100) OrderFlowEngine.history.shift();

  // برای Lab / Auto
  try {
    if (typeof window !== 'undefined') {
      window.OrderFlowLast = result;
      window.S = window.S || {};
      window.S.orderFlow = result;
      // feature برای پیش‌بینی
      window.S.ofFeatures = {
        deltaMom: result.scores.deltaMomentum,
        cvdMom: result.scores.cvdMomentum,
        absConf: result.scores.absorptionConfidence,
        ofBias: (result.bullish - result.bearish) / 100,
        ofSignal: result.signal,
        realTrades: !!result.realTrades,
        ofSource: result.modules && result.modules.delta && result.modules.delta.source,
        _at: Date.now()
      };
    }
  } catch (e) {}

  return result;
}

export function getOrderFlowLast() {
  return OrderFlowEngine.last;
}


================================================================================
FILE: js\lab\orderflow\of-cvd.js
SIZE: 2002
SHA256: EC7D41DD023A3BB690B139F6754DE8E19DDD6848F08522AF18F06C2A0B01C050
================================================================================
/**
 * CVD — API سازگار با of-core + aggTrades
 */
import { getTradeTape } from './of-trades.js';

export function buildCVD(deltaSeries) {
  const out = [];
  if (!deltaSeries || !deltaSeries.length) return out;
  let cvd = 0;
  for (const x of deltaSeries) {
    cvd += x.delta || 0;
    out.push({
      t: x.t,
      cvd,
      price: x.close,
      delta: x.delta,
      real: !!x.real
    });
  }
  out._source = deltaSeries._source;
  out._real = !!deltaSeries._real;
  return out;
}

export function cvdSummary(cvdSeries, win = 48) {
  if (!cvdSeries || cvdSeries.length < 5) return { ok: false, real: false };
  const w = cvdSeries.slice(-Math.max(8, win));
  const a = w[0], b = w[w.length - 1];
  const scale = Math.max(1e-12, Math.abs(b.cvd) + Math.abs(a.cvd));
  const momentum = (b.cvd - a.cvd) / scale;
  let divergence = 0;
  if (w.length >= 12) {
    const pUp = b.price > a.price * 1.002;
    const cUp = b.cvd > a.cvd;
    if (pUp && !cUp) divergence = -1;
    else if (!pUp && cUp) divergence = 1;
  }
  let real = !!(cvdSeries._real || w.some(x => x.real));
  let source = cvdSeries._source || 'ohlcv_proxy';
  try {
    const tt = getTradeTape();
    if (tt.trades && tt.trades.length >= 20) {
      real = true;
      source = tt.source || source || 'aggTrades';
    }
  } catch (e) {}
  return {
    ok: true,
    real,
    source,
    cvd: b.cvd,
    momentum: Math.max(-1, Math.min(1, momentum)),
    divergence,
    dataNote: real ? 'CVD از دلتا/tape' : 'CVD تقریبی OHLCV'
  };
}

export function computeCVD(candles) {
  // برای UI قدیمی: از proxy ساده
  if (!candles || candles.length < 5) return { ok: false };
  let cvd = 0;
  const series = [];
  candles.forEach(c => {
    const body = (+c.close) - (+c.open);
    const rng = Math.max(1e-12, (+c.high) - (+c.low));
    const v = +(c.volume || c.v || 0);
    cvd += v * (body / rng);
    series.push({ t: c.time ?? c.t, cvd, price: +c.close });
  });
  return cvdSummary(series, 48);
}


================================================================================
FILE: js\lab\orderflow\of-delta.js
SIZE: 2941
SHA256: E48DC4AB9B68C0952BB192D9EC35712FE188724582ADA0D23E2BD28B7A0EBC05
================================================================================
/**
 * Volume Delta — API سازگار با of-core + aggTrades واقعی
 */
import { deltaFromTrades, getTradeTape } from './of-trades.js';

/** سری دلتا برای هر کندل */
export function buildDeltaSeries(candles) {
  const data = candles || [];
  const tape = getTradeTape();
  const series = [];

  if (tape.trades && tape.trades.length >= 20) {
    // واقعی: دلتا در بازه هر کندل
    for (let i = 0; i < data.length; i++) {
      const c = data[i];
      let t0 = +(c.time ?? c.t ?? 0);
      if (t0 > 0 && t0 < 1e12) t0 *= 1000;
      let t1 = t0;
      if (i + 1 < data.length) {
        t1 = +(data[i + 1].time ?? data[i + 1].t ?? 0);
        if (t1 > 0 && t1 < 1e12) t1 *= 1000;
      } else {
        // آخرین کندل: تا الان
        t1 = Date.now();
      }
      // اگر time خراب: proxy برای آن کندل
      let d, buy = 0, sell = 0, real = false;
      if (t0 > 1e11) {
        const dd = deltaFromTrades(t0, t1 > t0 ? t1 : t0 + 15 * 60 * 1000);
        d = dd.delta; buy = dd.buy; sell = dd.sell; real = dd.real && dd.n > 0;
      }
      if (!real) {
        const body = (+c.close) - (+c.open);
        const rng = Math.max(1e-12, (+c.high) - (+c.low));
        const v = +(c.volume || c.v || 0);
        d = v * (body / rng);
      }
      series.push({
        t: c.time ?? c.t,
        delta: d,
        close: +c.close,
        buy, sell,
        real
      });
    }
    series._source = tape.source || 'aggTrades';
    series._real = series.some(x => x.real);
    return series;
  }

  // proxy OHLCV
  data.forEach(c => {
    const body = (+c.close) - (+c.open);
    const rng = Math.max(1e-12, (+c.high) - (+c.low));
    const v = +(c.volume || c.v || 0);
    series.push({
      t: c.time ?? c.t,
      delta: v * (body / rng),
      close: +c.close,
      real: false
    });
  });
  series._source = 'ohlcv_proxy';
  series._real = false;
  return series;
}

export function deltaSummary(series, win = 24) {
  if (!series || series.length < 5) return { ok: false, real: false };
  const w = series.slice(-Math.max(5, win));
  let sum = 0, abs = 0;
  w.forEach(x => { sum += x.delta; abs += Math.abs(x.delta); });
  const deltaPct = abs > 0 ? sum / abs : 0;
  let divergence = 0;
  if (w.length >= 12) {
    const pUp = w[w.length - 1].close > w[0].close * 1.001;
    if (pUp && sum < 0) divergence = -1;
    else if (!pUp && sum > 0) divergence = 1;
  }
  const real = !!(series._real || w.some(x => x.real));
  return {
    ok: true,
    real,
    source: series._source || (real ? 'aggTrades' : 'ohlcv_proxy'),
    delta: sum,
    deltaPct,
    momentum: deltaPct,
    divergence,
    dataNote: real ? 'Delta از aggTrades' : 'Delta تقریبی OHLCV'
  };
}

/** سازگاری با UI جدید */
export function computeDelta(candles, opts = {}) {
  const series = buildDeltaSeries(candles);
  return deltaSummary(series, opts.win || 24);
}



================================================================================
FILE: js\lab\orderflow\of-footprint.js
SIZE: 2820
SHA256: A42F6C4BAC94F247EBAA92303F93A996570B23491CB844D0BB3E365D97F9FFE5
================================================================================
/**
 * Footprint — ترجیح: aggTrades واقعی · fallback: OHLCV proxy
 */
import { footprintFromTrades, getTradeTape } from './of-trades.js';

export function buildFootprint(candles, opts = {}) {
  // 1) real trades
  try {
    const real = footprintFromTrades(candles, opts);
    if (real && real.ok && real.real) {
      return {
        ok: true,
        real: true,
        source: real.source,
        signal: real.signal,
        buyImbalance: real.buyImbalance,
        sellImbalance: real.sellImbalance,
        stackedBuy: real.stackedBuy,
        stackedSell: real.stackedSell,
        levels: real.levels,
        tradeCount: real.tradeCount,
        dataNote: 'Footprint از aggTrades واقعی'
      };
    }
  } catch (e) {}

  // 2) proxy OHLCV
  const levels = Math.max(6, Math.min(24, opts.levels || 12));
  const lastN = Math.max(1, Math.min(8, opts.lastN || 3));
  const data = (candles || []).slice(-lastN);
  if (!data.length) return { ok: false, real: false, reason: 'no_candles', imbalance: 0, stacked: null };

  const allLevels = [];
  let buyImb = 0, sellImb = 0, stackedBuy = 0, stackedSell = 0;

  data.forEach(c => {
    const lo = +c.low, hi = +c.high;
    const rng = Math.max(1e-12, hi - lo);
    const v = +(c.volume || c.v || 0);
    const body = (+c.close) - (+c.open);
    const ratio = Math.max(-1, Math.min(1, body / rng));
    const step = rng / levels;
    let runB = 0, runS = 0;
    for (let i = 0; i < levels; i++) {
      const mid = lo + (i + 0.5) * step;
      // وزن بیشتر به سمت close
      const pos = (mid - lo) / rng;
      let buyShare = 0.5 + ratio * 0.35;
      if (body >= 0) buyShare = 0.5 + pos * 0.2 + ratio * 0.25;
      else buyShare = 0.5 - (1 - pos) * 0.2 + ratio * 0.25;
      buyShare = Math.max(0.15, Math.min(0.85, buyShare));
      const buy = v * buyShare / levels;
      const sell = v * (1 - buyShare) / levels;
      const imb = (buy - sell) / (buy + sell || 1);
      allLevels.push({ price: mid, buy, sell, imb });
      if (imb > 0.4) { buyImb++; runB++; runS = 0; }
      else if (imb < -0.4) { sellImb++; runS++; runB = 0; }
      else { runB = 0; runS = 0; }
      if (runB >= 3) stackedBuy++;
      if (runS >= 3) stackedSell++;
    }
  });

  let signal = 'neutral';
  if (stackedBuy > stackedSell && buyImb > sellImb) signal = 'buy_stack';
  else if (stackedSell > stackedBuy && sellImb > buyImb) signal = 'sell_stack';
  else if (buyImb > sellImb + 2) signal = 'buy_imb';
  else if (sellImb > buyImb + 2) signal = 'sell_imb';

  return {
    ok: true,
    real: false,
    source: 'ohlcv_proxy',
    signal,
    buyImbalance: buyImb,
    sellImbalance: sellImb,
    stackedBuy,
    stackedSell,
    levels: allLevels,
    dataNote: 'Footprint تقریبی از OHLCV — aggTrades در دسترس نیست'
  };
}



================================================================================
FILE: js\lab\orderflow\of-index.js
SIZE: 1882
SHA256: 45066F031C0CA76D46096301F3EDD9303C115B531F7BBCB57B6DF2637B53DC86
================================================================================
/** نقطه ورود Order Flow · v=20261111-of3 — مقاوم به export قدیمی */
import { startOrderFlowEngine, openOrderFlowPanel } from './of-ui.js';
import { analyzeOrderFlow, getOrderFlowLast, OrderFlowEngine } from './of-core.js';
import { startTradePoll, fetchAggTrades, getTradeTape, TradeTape } from './of-trades.js';
import './of-alert.js';

// bridge: side-effect + named (اگر نسخه قدیمی بود named را skip می‌کنیم با try dynamic)
let applyOrderFlowToSignal = function (sig) { return sig; };
let refreshOrderFlowFeatures = function () { return null; };

try {
  const bridge = await import('./of-lab-bridge.js');
  if (typeof bridge.applyOrderFlowToSignal === 'function') {
    applyOrderFlowToSignal = bridge.applyOrderFlowToSignal;
  }
  if (typeof bridge.refreshOrderFlowFeatures === 'function') {
    refreshOrderFlowFeatures = bridge.refreshOrderFlowFeatures;
  }
} catch (e) {
  console.warn('[OF] of-lab-bridge load:', e && e.message ? e.message : e);
}

export {
  startOrderFlowEngine,
  openOrderFlowPanel,
  analyzeOrderFlow,
  getOrderFlowLast,
  OrderFlowEngine,
  fetchAggTrades,
  getTradeTape,
  applyOrderFlowToSignal,
  refreshOrderFlowFeatures
};

try {
  window.analyzeOrderFlow = analyzeOrderFlow;
  window.openOrderFlowPanel = openOrderFlowPanel;
  window.getOrderFlowLast = getOrderFlowLast;
  window.fetchAggTrades = fetchAggTrades;
  window.getTradeTape = getTradeTape;
  window.TradeTape = TradeTape;
  window.OrderFlowEngine = OrderFlowEngine;
  window.applyOrderFlowToSignal = applyOrderFlowToSignal;
  window.refreshOrderFlowFeatures = refreshOrderFlowFeatures;
} catch (e) {
  console.error('[OF] window assign', e);
}

startTradePoll(8000);
startOrderFlowEngine();
console.log(
  '[OF] v-of3 · analyzeOrderFlow=', typeof window.analyzeOrderFlow,
  '· applyOF=', typeof window.applyOrderFlowToSignal
);



================================================================================
FILE: js\lab\orderflow\of-lab-bridge.js
SIZE: 3715
SHA256: BD216EB60CE9DFAEE53D40FAF4FFB670627D4462BB71ACA2E79BFED784FE98BB
================================================================================
/**
 * of-lab-bridge.js v2.2 — export نام‌دار قطعی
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
      notes.push('OF هم‌جهت خرید');
    } else if (ofSignal === 'SELL' && labSide === 'SELL') {
      conf = Math.min(94, conf + alignBoost);
      notes.push('OF هم‌جهت فروش');
    } else if (ofSignal === 'BUY' && labSide === 'SELL') {
      conf = Math.max(28, conf - conflictCut);
      notes.push('OF مخالف (خرید vs فروش Lab)');
    } else if (ofSignal === 'SELL' && labSide === 'BUY') {
      conf = Math.max(28, conf - conflictCut);
      notes.push('OF مخالف (فروش vs خرید Lab)');
    } else if (conflict || ofSignal === 'WAIT') {
      conf = Math.max(30, conf - 2 * scale);
      notes.push('OF منتظر/متعارض');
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
      out.reason = ((out.reason || '') + ' · ' + notes.join(' · ')).replace(/^\s*·\s*/, '');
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



================================================================================
FILE: js\lab\orderflow\of-trades.js
SIZE: 10546
SHA256: 15BA7A8480F1305B492FBCD8703145D1622754B503B8D029AE0AA2FCACF77E70
================================================================================
/**
 * of-trades.js — نوار معاملات واقعی (aggTrades)
 * نسخه اصلاح‌شده برای رفع خطای export
 */
const TradeTape = {
  trades: [],
  lastFetch: 0,
  source: 'none',
  error: null,
  cvd: 0,
  buyVol: 0,
  sellVol: 0
};

const MAX_TRADES = 2500;

function parseAgg(arr) {
  const out = [];
  if (!Array.isArray(arr)) return out;
  for (const t of arr) {
    const price = parseFloat(t.p ?? t.price ?? 0);
    const qty = parseFloat(t.q ?? t.qty ?? t.quantity ?? 0);
    const ts = +(t.T ?? t.time ?? t.timestamp ?? Date.now());
    if (!(price > 0) || !(qty > 0)) continue;
    let side = 'buy';
    if (typeof t.m === 'boolean') side = t.m ? 'sell' : 'buy';
    else if (t.isBuyerMaker != null) side = t.isBuyerMaker ? 'sell' : 'buy';
    else if (t.side) side = String(t.side).toLowerCase().startsWith('s') ? 'sell' : 'buy';
    out.push({ t: ts, price, qty, side, id: t.a ?? t.id ?? `${ts}-${price}` });
  }
  return out;
}

function mergeTrades(incoming) {
  if (!incoming.length) return;
  const map = new Map();
  for (const x of TradeTape.trades) map.set(String(x.id), x);
  for (const x of incoming) map.set(String(x.id), x);
  const all = [...map.values()].sort((a, b) => a.t - b.t);
  TradeTape.trades = all.slice(-MAX_TRADES);
  let buy = 0, sell = 0, cvd = 0;
  for (const x of TradeTape.trades) {
    if (x.side === 'buy') { buy += x.qty; cvd += x.qty; }
    else { sell += x.qty; cvd -= x.qty; }
  }
  TradeTape.buyVol = buy;
  TradeTape.sellVol = sell;
  TradeTape.cvd = cvd;
}

async function tryFetch(url) {
  const r = await fetch(url, { cache: 'no-store' });
  if (!r.ok) throw new Error('HTTP ' + r.status);
  return r.json();
}

export async function fetchAggTrades(symbol = 'BTCUSDT', limit = 500) {
  symbol = String(symbol || 'BTCUSDT').toUpperCase().replace(/[^A-Z0-9]/g, '');
  limit = Math.max(50, Math.min(1000, limit | 0));
  // اولویت ۱: brain محلی (بدون CORS، سرور-ساید)
  const urls = [
    `http://127.0.0.1:8791/aggTrades?symbol=${symbol}&limit=${limit}`,
    `https://fapi.binance.com/fapi/v1/aggTrades?symbol=${symbol}&limit=${limit}`,
    `https://api.binance.com/api/v3/aggTrades?symbol=${symbol}&limit=${limit}`
  ];
  for (const url of urls) {
    try {
      let data = await tryFetch(url);
      // brain ممکن است {ok, trades:[...]} برگرداند
      if (data && !Array.isArray(data) && Array.isArray(data.trades)) data = data.trades;
      if (data && !Array.isArray(data) && Array.isArray(data.data)) data = data.data;
      const trades = parseAgg(data);
      if (trades.length < 5) continue;
      mergeTrades(trades);
      TradeTape.lastFetch = Date.now();
      TradeTape.source = url.includes('8787') ? 'proxy-aggTrades'
        : url.includes('8791') ? 'brain-aggTrades'
        : url.includes('fapi') ? 'binance-fapi-aggTrades'
        : 'binance-spot-aggTrades';
      TradeTape.error = null;
      try {
        window.S = window.S || {};
        window.S.ofTrades = {
          n: TradeTape.trades.length,
          source: TradeTape.source,
          buyVol: TradeTape.buyVol,
          sellVol: TradeTape.sellVol,
          cvd: TradeTape.cvd,
          at: TradeTape.lastFetch
        };
      } catch (e) {}
      return { ok: true, n: trades.length, source: TradeTape.source, trades: TradeTape.trades };
    } catch (e) {
      TradeTape.error = String(e && e.message || e);
    }
  }
  return { ok: false, error: TradeTape.error || 'all sources failed', source: TradeTape.source };
}

export function getTradeTape() {
  return TradeTape;
}

export function deltaFromTrades(fromMs, toMs) {
  let buy = 0, sell = 0;
  for (const x of TradeTape.trades) {
    if (fromMs != null && x.t < fromMs) continue;
    if (toMs != null && x.t > toMs) continue;
    if (x.side === 'buy') buy += x.qty;
    else sell += x.qty;
  }
  const tot = buy + sell || 1;
  return {
    buy, sell,
    delta: buy - sell,
    deltaPct: (buy - sell) / tot,
    imbalance: (buy - sell) / tot,
    n: buy + sell > 0 ? TradeTape.trades.filter(x => (fromMs == null || x.t >= fromMs) && (toMs == null || x.t <= toMs)).length : 0,
    real: TradeTape.trades.length > 0 && TradeTape.source !== 'none'
  };
}

export function footprintFromTrades(candles, opts = {}) {
  const levels = Math.max(6, Math.min(30, opts.levels || 14));
  const lastN = Math.max(1, Math.min(6, opts.lastN || 2));
  const data = (candles || []).slice(-lastN);
  const tape = TradeTape.trades;
  if (!data.length || tape.length < 10) {
    return { ok: false, real: false, reason: 'no_trades_or_candles' };
  }

  const tfMs = opts.tfMs || guessTfMs(candles);
  const rows = [];
  let buyImb = 0, sellImb = 0, stackedBuy = 0, stackedSell = 0;
  let matched = 0;

  data.forEach((c, ci) => {
    const lo = +c.low, hi = +c.high;
    const rng = Math.max(1e-12, hi - lo);
    const step = rng / levels;
    const buckets = Array.from({ length: levels }, () => ({ buy: 0, sell: 0 }));

    let tOpen = +(c.time ?? c.t ?? 0);
    if (tOpen > 0 && tOpen < 1e12) tOpen *= 1000;
    let tClose = tOpen + tfMs;
    const useAllRecent = !(tOpen > 1e11) || ci === data.length - 1;
    const recentCut = Date.now() - Math.max(tfMs * 2, 15 * 60 * 1000);

    for (const tr of tape) {
      if (useAllRecent && ci === data.length - 1) {
        if (tr.t < recentCut) continue;
      } else if (tOpen > 1e11) {
        if (tr.t < tOpen || tr.t > tClose + 5000) continue;
      }
      if (tr.price < lo - rng * 0.01 || tr.price > hi + rng * 0.01) continue;
      let idx = Math.floor((tr.price - lo) / step);
      if (idx >= levels) idx = levels - 1;
      if (idx < 0) idx = 0;
      if (tr.side === 'buy') buckets[idx].buy += tr.qty;
      else buckets[idx].sell += tr.qty;
      matched++;
    }

    let runB = 0, runS = 0;
    for (let i = 0; i < levels; i++) {
      const b = buckets[i].buy, s = buckets[i].sell;
      const tot = b + s || 1;
      const imb = (b - s) / tot;
      rows.push({ price: lo + (i + 0.5) * step, buy: b, sell: s, imb });
      if (b + s < 1e-12) { runB = 0; runS = 0; continue; }
      if (imb > 0.28 && b > s * 1.25) { buyImb++; runB++; runS = 0; }
      else if (imb < -0.28 && s > b * 1.25) { sellImb++; runS++; runB = 0; }
      else { runB = 0; runS = 0; }
      if (runB >= 3) stackedBuy++;
      if (runS >= 3) stackedSell++;
    }
  });

  if (matched < 5) {
    return { ok: false, real: false, reason: 'few_matched_trades', matched };
  }

  let signal = 'neutral';
  if (stackedBuy > stackedSell && buyImb > sellImb) signal = 'buy_stack';
  else if (stackedSell > stackedBuy && sellImb > buyImb) signal = 'sell_stack';
  else if (buyImb > sellImb + 2) signal = 'buy_imb';
  else if (sellImb > buyImb + 2) signal = 'sell_imb';

  return {
    ok: true,
    real: true,
    source: TradeTape.source || 'aggTrades',
    signal,
    buyImbalance: buyImb,
    sellImbalance: sellImb,
    stackedBuy,
    stackedSell,
    levels: rows,
    tradeCount: tape.length,
    matched,
    dataNote: 'Footprint از aggTrades واقعی · matched=' + matched
  };
}

function guessTfMs(candles) {
  if (!candles || candles.length < 2) return 15 * 60 * 1000;
  let t0 = +(candles[candles.length - 2].time ?? candles[candles.length - 2].t);
  let t1 = +(candles[candles.length - 1].time ?? candles[candles.length - 1].t);
  if (t0 < 1e12) t0 *= 1000;
  if (t1 < 1e12) t1 *= 1000;
  const d = Math.abs(t1 - t0);
  return d > 1000 ? d : 15 * 60 * 1000;
}

export function cvdFromTrades() {
  if (TradeTape.trades.length < 5) return { ok: false, real: false };
  const series = [];
  let cvd = 0;
  const step = Math.max(1, Math.floor(TradeTape.trades.length / 80));
  for (let i = 0; i < TradeTape.trades.length; i++) {
    const tr = TradeTape.trades[i];
    cvd += tr.side === 'buy' ? tr.qty : -tr.qty;
    if (i % step === 0 || i === TradeTape.trades.length - 1) {
      series.push({ t: tr.t, cvd, price: tr.price });
    }
  }
  let divergence = 0;
  if (series.length >= 10) {
    const a = series[0], b = series[series.length - 1];
    const pUp = b.price > a.price * 1.0005;
    const cUp = b.cvd > a.cvd;
    if (pUp && !cUp) divergence = -1;
    else if (!pUp && cUp) divergence = 1;
  }
  const recent = TradeTape.trades.slice(-80);
  let rb = 0, rs = 0;
  recent.forEach(x => { if (x.side === 'buy') rb += x.qty; else rs += x.qty; });
  const mom = (rb - rs) / (rb + rs || 1);
  return {
    ok: true,
    real: true,
    source: TradeTape.source,
    cvd: TradeTape.cvd,
    momentum: mom,
    divergence,
    series,
    buyVol: TradeTape.buyVol,
    sellVol: TradeTape.sellVol
  };
}

let pollTimer = null;
let _ofLogAt = 0;
let _ofLogSrc = '';
let _ofFailAt = 0;
export function startTradePoll(intervalMs = 12000) {
  if (pollTimer) return;
  const tick = () => {
    try {
      const sym = (window.S && (window.S.symbol || window.S.pair)) || 'BTCUSDT';
      fetchAggTrades(sym, 500).then(r => {
        if (r.ok) {
          const now = Date.now();
          // لاگ فقط وقتی منبع عوض شد یا هر ۶۰ثانیه یک‌بار
          if (r.source !== _ofLogSrc || now - _ofLogAt > 60000) {
            _ofLogSrc = r.source;
            _ofLogAt = now;
            console.log('[OF-TRADES]', r.source, 'n=', r.n);
          }
          try {
            const candles = (window.S && (window.S.candles || window.S.bars)) || [];
            if (candles.length >= 20 && typeof window.analyzeOrderFlow === 'function') {
              const rr = window.analyzeOrderFlow(candles, { obImbalance: window.S && window.S.obImbalance });
              if (window.onOrderFlowResult) window.onOrderFlowResult(rr);
            }
          } catch (e2) {}
        } else {
          const now = Date.now();
          if (now - _ofFailAt > 30000) {
            _ofFailAt = now;
            console.warn('[OF-TRADES] fail', r.error || r);
          }
        }
      }).catch((e) => {
        const now = Date.now();
        if (now - _ofFailAt > 30000) {
          _ofFailAt = now;
          console.warn('[OF-TRADES]', e);
        }
      });
    } catch (e) {}
  };
  tick();
  pollTimer = setInterval(tick, intervalMs);
  console.log('[OF-TRADES] poll started ·', intervalMs, 'ms');
}

// Export نهایی برای استفاده در سایر ماژول‌ها
export { TradeTape };

// تخصیص به window برای دسترسی از کنسول
try {
  window.fetchAggTrades = fetchAggTrades;
  window.getTradeTape = getTradeTape;
  window.startTradePoll = startTradePoll;
  window.TradeTape = TradeTape;
} catch (e) {}



================================================================================
FILE: js\lab\orderflow\of-ui.js
SIZE: 8250
SHA256: 7BC6E316565741077FCC3B9FFF22DE723C6C11E5253CCE9512D167D6F6882497
================================================================================
/**
 * UI — Advanced Order Flow Intelligence
 * دکمه OFLOW در نوار — پنل شیشه‌ای بدون خراب کردن UI اصلی
 */
import { analyzeOrderFlow, OrderFlowEngine, getOrderFlowLast } from './of-core.js';
import { getTradeTape } from './of-trades.js';

let panel = null;
let timer = null;

function $(id) { return document.getElementById(id); }

function getCandles() {
  const S = window.S || {};
  return S.candles || S.bars || [];
}

function colorSig(sig) {
  if (sig === 'BUY') return '#26a69a';
  if (sig === 'SELL') return '#ef5350';
  return '#9ab';
}

function renderPanel() {
  if (!panel) return;
  const candles = getCandles();
  const S = window.S || {};
  const extra = {
    obImbalance: typeof S.obImbalance === 'number' ? S.obImbalance : null
  };
  const r = analyzeOrderFlow(candles, extra);
  try { if (window.onOrderFlowResult) window.onOrderFlowResult(r); } catch(e) {}
  const body = $('ofBody');
  if (!body) return;

  if (!r.ok) {
    body.innerHTML = '<div style="color:#f88;padding:12px">داده ناکافی برای Order Flow</div>';
    return;
  }

  const vp = r.modules.volumeProfile || {};
  const fp = r.modules.footprint || {};
  const abs = r.modules.absorption || {};
  const d = r.modules.delta || {};
  const c = r.modules.cvd || {};
  const ds = document.getElementById('ofDataSource');
  if (ds) {
    let tapeN = 0, tapeSrc = '';
    try { const tt = getTradeTape(); tapeN = (tt.trades && tt.trades.length) || 0; tapeSrc = tt.source || ''; } catch(e) {}
    const real = !!(r.realTrades || tapeN >= 20);
    ds.innerHTML = real
      ? ('✅ <b>داده واقعی aggTrades</b> · n=' + tapeN + ' · ' + tapeSrc + '<br><span style="opacity:.85">' + (r.dataNote || '') + '</span>')
      : ('⚠ proxy OHLCV · n_trades=' + tapeN + ' · ' + (r.dataNote || ''));
    ds.style.color = real ? '#66ffa6' : '#c9a227';
  }

  const bar = (label, val, max = 100) => {
    const pct = Math.max(0, Math.min(100, (Math.abs(val) / max) * 100));
    const col = val >= 0 ? '#26a69a' : '#ef5350';
    return `<div style="margin:4px 0"><div style="display:flex;justify-content:space-between;font-size:11px;color:#9ab"><span>${label}</span><span>${typeof val === 'number' ? val.toFixed ? val.toFixed(2) : val : val}</span></div>
      <div style="height:6px;background:#1a2535;border-radius:3px;overflow:hidden"><div style="width:${pct}%;height:100%;background:${col}"></div></div></div>`;
  };

  body.innerHTML = `
    <div style="display:grid;grid-template-columns:1fr 1fr;gap:8px;margin-bottom:10px">
      <div style="background:#0a1814;border-radius:10px;padding:10px;text-align:center;border:1px solid #1a4a3a">
        <div style="font-size:10px;color:#6a8">Bullish</div>
        <div style="font-size:22px;font-weight:800;color:#26a69a">${r.bullish}</div>
      </div>
      <div style="background:#1a1014;border-radius:10px;padding:10px;text-align:center;border:1px solid #4a1a2a">
        <div style="font-size:10px;color:#6a8">Bearish</div>
        <div style="font-size:22px;font-weight:800;color:#ef5350">${r.bearish}</div>
      </div>
    </div>
    <div style="text-align:center;padding:10px;border-radius:10px;background:#0d1520;border:1px solid #2a4a6a;margin-bottom:10px">
      <div style="font-size:11px;color:#6a8">سیگنال Order Flow</div>
      <div style="font-size:26px;font-weight:900;color:${colorSig(r.signal)}">${r.signal}</div>
      <div style="font-size:12px;color:#9ab">اطمینان نمایشی: ${r.confidence} · قدرت: ${r.strength}${r.conflict ? ' · ⚠ تعارض' : ''}</div>
    </div>
    <div style="font-size:12px;color:#cde;margin-bottom:8px"><b>دلایل:</b><br>${(r.reasons || []).map(x => '• ' + x).join('<br>') || '—'}</div>
    <div style="font-size:11px;color:#8a6;margin-bottom:10px"><b>ابطال:</b> ${(r.invalidation || []).join(' · ') || '—'}</div>

    <div style="border-top:1px solid #1a2a3a;padding-top:8px;margin-top:4px">
      <div style="font-weight:700;color:#8cf;margin-bottom:6px">ماژول‌ها</div>
      ${bar('Delta momentum', (d.momentum || 0) * 100)}
      ${bar('CVD momentum', (c.momentum || 0) * 100)}
      <div style="font-size:11px;color:#9ab;margin:6px 0">Footprint: <b style="color:#cde">${fp.signal || '—'}</b>
        · BuyImb=${fp.buyImbalance || 0} SellImb=${fp.sellImbalance || 0}
        · Stack B/S=${fp.stackedBuy || 0}/${fp.stackedSell || 0}</div>
      <div style="font-size:11px;color:#9ab;margin:6px 0">Volume Profile:
        POC <b>${vp.poc ?? '—'}</b> · VAH <b>${vp.vah ?? '—'}</b> · VAL <b>${vp.val ?? '—'}</b>
        · <span style="color:#8cf">${vp.context || ''}</span></div>
      <div style="font-size:11px;color:#ca8;margin:6px 0">Absorption:
        ${abs.buyAbsorption ? '🟢 BuyAbs' : ''} ${abs.sellAbsorption ? '🔴 SellAbs' : ''}
        ${!abs.buyAbsorption && !abs.sellAbsorption ? 'خنثی' : ''}
        · conf=${((abs.confidence || 0) * 100).toFixed(0)}%</div>
    </div>
    <div style="margin-top:10px;font-size:10px;color:#678;line-height:1.4;background:#080e16;padding:8px;border-radius:8px">
      ${(r.realTrades || (getTradeTape().trades||[]).length>=20) ? '✅ ' : '⚠ '}${r.dataNote || ''}<br>
      این امتیاز کالیبره‌شده OOS قطعی نیست — برای تصمیم با Lab/VETO ترکیب شود.
    </div>
    <div style="margin-top:8px;font-size:11px;color:#6a8">تاریخچه سیگنال: ${(OrderFlowEngine.history || []).slice(-6).map(h => h.signal + '(' + h.conf + ')').join(' → ') || '—'}</div>
  `;

  // badge on button
  const btn = $('btnOrderFlow');
  if (btn) {
    btn.style.borderColor = colorSig(r.signal);
    btn.title = 'OF ' + r.signal + ' · ' + r.confidence;
  }
}

export function openOrderFlowPanel() {
  if (panel) {
    panel.style.display = panel.style.display === 'none' ? 'flex' : 'none';
    if (panel.style.display !== 'none') renderPanel();
    return;
  }
  panel = document.createElement('div');
  panel.id = 'orderFlowPanel';
  Object.assign(panel.style, {
    position: 'fixed', top: '70px', right: '16px', zIndex: 10001,
    width: '380px', maxHeight: '86vh', overflow: 'auto', direction: 'rtl',
    background: 'linear-gradient(165deg, rgba(10,16,28,.97), rgba(14,22,36,.96))',
    backdropFilter: 'blur(14px)',
    border: '1px solid #2a5a8a', borderRadius: '14px', padding: '12px 14px',
    color: '#e8eef7', boxShadow: '0 16px 48px rgba(0,0,0,.55)',
    display: 'flex', flexDirection: 'column', gap: '8px',
    fontFamily: 'inherit'
  });
  panel.innerHTML = `
    <div style="display:flex;justify-content:space-between;align-items:center">
      <b style="color:#7ec8ff;font-size:14px">◈ Advanced Order Flow</b>
      <span>
        <button id="ofRefresh" style="background:#1a3048;border:none;color:#9cf;border-radius:6px;padding:4px 10px;cursor:pointer;margin-left:4px">↻</button>
        <button id="ofClose" style="background:#3a1520;border:none;color:#f88;border-radius:6px;padding:4px 10px;cursor:pointer">✕</button>
      </span>
    </div>
    <div style="font-size:11px;color:#6a8">Footprint · Delta · CVD · Volume Profile · Absorption</div>
    <div id="ofDataSource" style="font-size:10px;color:#8ab;margin-top:2px"></div>
    <div id="ofBody">در حال محاسبه…</div>
  `;
  document.body.appendChild(panel);
  $('ofClose').onclick = () => { panel.style.display = 'none'; };
  $('ofRefresh').onclick = () => renderPanel();
  renderPanel();
  if (timer) clearInterval(timer);
  timer = setInterval(() => {
    if (panel && panel.style.display !== 'none') renderPanel();
  }, 4000);
}

export function startOrderFlowEngine() {
  // حلقه سبک پس‌زمینه برای S.orderFlow
  setInterval(() => {
    try {
      const c = getCandles();
      if (c && c.length >= 20) {
        const rr = analyzeOrderFlow(c, {
          obImbalance: window.S && window.S.obImbalance
        });
        try { if (window.onOrderFlowResult) window.onOrderFlowResult(rr); } catch (e) {}
      }
    } catch (e) {}
  }, 8000);
  console.log('[OF] Advanced Order Flow Intelligence ready');
}

window.openOrderFlowPanel = openOrderFlowPanel;
window.analyzeOrderFlow = analyzeOrderFlow;
window.getOrderFlowLast = getOrderFlowLast;



================================================================================
FILE: js\lab\orderflow\of-volume-profile.js
SIZE: 2628
SHA256: FBC4D8BF953089F5E7D32D050561236B6DEDD5A52E9191B016B4846A9A1718BD
================================================================================
/**
 * Volume Profile — POC / VAH / VAL / HVN / LVN
 * از OHLC+Volume (معتبر برای پروفایل کلاسیک)
 */
export function buildVolumeProfile(candles, opts = {}) {
  const rows = Math.max(12, Math.min(80, opts.rows || 40));
  const lookback = Math.max(30, Math.min(500, opts.lookback || 120));
  const data = (candles || []).slice(-lookback);
  if (data.length < 10) {
    return { ok: false, reason: 'candles_short', poc: null, vah: null, val: null, bins: [] };
  }
  let lo = Infinity, hi = -Infinity;
  data.forEach(c => {
    lo = Math.min(lo, +c.low);
    hi = Math.max(hi, +c.high);
  });
  if (!(hi > lo)) return { ok: false, reason: 'range0', bins: [] };
  const step = (hi - lo) / rows;
  const bins = Array.from({ length: rows }, (_, i) => ({
    i,
    low: lo + i * step,
    high: lo + (i + 1) * step,
    mid: lo + (i + 0.5) * step,
    vol: 0
  }));
  data.forEach(c => {
    const v = +(c.volume || c.v || 0);
    if (v <= 0) return;
    const cLo = +c.low, cHi = +c.high;
    // توزیع یکنواخت حجم روی سطوح داخل کندل
    let touched = 0;
    for (let i = 0; i < rows; i++) {
      if (bins[i].high >= cLo && bins[i].low <= cHi) touched++;
    }
    if (touched < 1) touched = 1;
    const share = v / touched;
    for (let i = 0; i < rows; i++) {
      if (bins[i].high >= cLo && bins[i].low <= cHi) bins[i].vol += share;
    }
  });
  const total = bins.reduce((s, b) => s + b.vol, 0) || 1;
  let pocIdx = 0;
  bins.forEach((b, i) => { if (b.vol > bins[pocIdx].vol) pocIdx = i; });
  // Value Area ~70%
  const target = total * 0.7;
  let acc = bins[pocIdx].vol;
  let L = pocIdx, R = pocIdx;
  while (acc < target && (L > 0 || R < rows - 1)) {
    const leftV = L > 0 ? bins[L - 1].vol : -1;
    const rightV = R < rows - 1 ? bins[R + 1].vol : -1;
    if (rightV >= leftV) { R++; acc += bins[R].vol; }
    else { L--; acc += bins[L].vol; }
  }
  const mean = total / rows;
  const hvn = bins.filter(b => b.vol >= mean * 1.35).map(b => b.mid);
  const lvn = bins.filter(b => b.vol > 0 && b.vol <= mean * 0.45).map(b => b.mid);
  const price = +data[data.length - 1].close;
  const poc = bins[pocIdx].mid;
  const val = bins[L].low;
  const vah = bins[R].high;
  let context = 'inside_va';
  if (price > vah) context = 'above_va';
  else if (price < val) context = 'below_va';
  else if (Math.abs(price - poc) / poc < 0.0015) context = 'at_poc';
  return {
    ok: true,
    poc: +poc.toFixed(2),
    vah: +vah.toFixed(2),
    val: +val.toFixed(2),
    hvn, lvn,
    bins,
    totalVol: total,
    context,
    price,
    lookback: data.length,
    rows
  };
}



================================================================================
FILE: js\lab\order-flow-hist.js
SIZE: 4281
SHA256: 950A050AF44B0721FEF919EB6AF27ED0E1639C1474CC106FA82850F4C52BFC7D
================================================================================
/**
 * order-flow-hist.js
 * جریان سفارش تاریخی از کندل (CVD تقریبی) + اختیاری aggTrades زنده Binance
 * جایگزین کامل footprint صرافی نیست؛ ولی سری تاریخی معتبر برای Lab/Precision می‌دهد.
 */
import { S } from '../core/state.js';

export const OrderFlowHist = {
  series: [],      // { t, delta, cvd, imb }
  lastLive: null,
  source: 'candle_proxy',
  ready: false
};

/** delta کندلی: حجم × جهت بدنه / دامنه */
export function barDelta(c) {
  if (!c) return 0;
  const body = (+c.close) - (+c.open);
  const rng = Math.max(1e-12, (+c.high) - (+c.low));
  const v = +(c.volume || c.v || 0);
  return v * (body / rng);
}

/** ساخت سری CVD از کل تاریخچه کندل */
export function buildHistoricalFlow(data) {
  const out = [];
  if (!Array.isArray(data) || data.length < 5) {
    OrderFlowHist.series = [];
    OrderFlowHist.ready = false;
    return out;
  }
  let cvd = 0;
  const n = data.length;
  for (let i = 0; i < n; i++) {
    const c = data[i];
    const d = barDelta(c);
    cvd += d;
    const t = c.time != null ? c.time : c.t;
    out.push({ t: t, delta: d, cvd: cvd, close: +c.close });
  }
  // نرمال‌سازی پنجره آخر
  const win = out.slice(-48);
  let abs = 0, sum = 0;
  win.forEach(function (x) { sum += x.delta; abs += Math.abs(x.delta); });
  const deltaN = abs > 0 ? sum / abs : 0;
  // واگرایی قیمت vs CVD
  let div = 0;
  if (win.length >= 20) {
    const p0 = win[0].close, p1 = win[win.length - 1].close;
    const c0 = win[0].cvd, c1 = win[win.length - 1].cvd;
    const pUp = p1 > p0 * 1.001;
    const cUp = c1 > c0;
    if (pUp && !cUp) div = -0.4;
    else if (!pUp && cUp) div = 0.4;
  }
  OrderFlowHist.series = out;
  OrderFlowHist.ready = true;
  OrderFlowHist.source = 'candle_proxy_cvd';
  OrderFlowHist.lastSummary = {
    delta: deltaN,
    cvd: cvd,
    divergence: div,
    bars: out.length,
    source: OrderFlowHist.source
  };
  return out;
}

/** خلاصه برای Precision */
export function histFlowSummary(data) {
  buildHistoricalFlow(data || S.candles || []);
  const s = OrderFlowHist.lastSummary || { delta: 0, divergence: 0 };
  let imb = 0;
  try {
    if (typeof S.obImbalance === 'number' && S.obUpdatedAt && Date.now() - S.obUpdatedAt < 15000)
      imb = Math.max(-1, Math.min(1, S.obImbalance));
  } catch (e) {}
  const score = imb * 0.4 + (s.delta || 0) * 0.4 + (s.divergence || 0) * 0.35;
  return {
    dir: Math.max(-1, Math.min(1, score)),
    score: score,
    imbalance: imb,
    delta: s.delta || 0,
    cvd: s.cvd,
    divergence: s.divergence || 0,
    valid: !!(OrderFlowHist.ready || imb),
    bars: s.bars || 0,
    source: OrderFlowHist.source,
    detail: 'δ=' + (s.delta || 0).toFixed(2) + ' div=' + (s.divergence || 0).toFixed(2) + ' imb=' + imb.toFixed(2) + ' · ' + OrderFlowHist.source
  };
}

/** تلاش برای trades واقعی (اختیاری — CORS ممکن است بلاک کند) */
export async function enrichWithAggTrades(symbol) {
  symbol = symbol || S.symbol || 'BTCUSDT';
  const urls = [
    'https://fapi.binance.com/fapi/v1/aggTrades?symbol=' + symbol + '&limit=200',
    'https://api.binance.com/api/v3/aggTrades?symbol=' + symbol + '&limit=200'
  ];
  for (let i = 0; i < urls.length; i++) {
    try {
      const r = await fetch(urls[i], { cache: 'no-store' });
      if (!r.ok) continue;
      const arr = await r.json();
      if (!Array.isArray(arr) || !arr.length) continue;
      let buy = 0, sell = 0;
      arr.forEach(function (t) {
        const q = parseFloat(t.q || t.qty || 0);
        // m=true → buyer is maker → sell aggressor
        if (t.m) sell += q; else buy += q;
      });
      const tot = buy + sell || 1;
      OrderFlowHist.lastLive = {
        buy, sell,
        imbalance: (buy - sell) / tot,
        n: arr.length,
        at: Date.now()
      };
      OrderFlowHist.source = 'aggTrades+candle';
      return OrderFlowHist.lastLive;
    } catch (e) {}
  }
  return null;
}

try {
  window.OrderFlowHist = OrderFlowHist;
  window.buildHistoricalFlow = buildHistoricalFlow;
  window.histFlowSummary = histFlowSummary;
  window.enrichWithAggTrades = enrichWithAggTrades;
} catch (e) {}



================================================================================
FILE: js\lab\quality-mode.js
SIZE: 4870
SHA256: B63DD6092E28F9D5C76853542D934963D372254C0B37709007704827FE9CA5A9
================================================================================
/**
 * quality-mode.js — فیلتر کیفیت (پویا و هوشمند)
 */
import { S } from '../core/state.js';
import { toast } from '../core/utils.js';

const KEY = 'tabdeal_quality_mode_v1';

export const QualityMode = {
  enabled: false,
  minConf: 60,
  requireMTF: true,
  requireStrong: true,
  blockRange: true,
  minEnginesAgree: 2,
  label: 'QUALITY'
};

function load() {
  try {
    const o = JSON.parse(localStorage.getItem(KEY) || '{}');
    if (typeof o.enabled === 'boolean') QualityMode.enabled = o.enabled;
    if (o.minConf != null) QualityMode.minConf = o.minConf;
  } catch (e) {}
  try { S.qualityOn = !!QualityMode.enabled; } catch (e) {}
}

function save() {
  try {
    localStorage.setItem(KEY, JSON.stringify({
      enabled: !!QualityMode.enabled,
      minConf: QualityMode.minConf
    }));
  } catch (e) {}
  try { S.qualityOn = !!QualityMode.enabled; } catch (e) {}
}

export function qualityGate(signal) {
  if (!QualityMode.enabled) {
    return { ok: true, mode: 'off', reasons: ['quality_off'] };
  }
  signal = signal || {};
  const reasons = [];
  let conf = Number(signal.confidence || signal.conf || 0) || 0;
  if (conf > 0 && conf <= 1) conf *= 100;
  conf = Math.round(conf);
  const state = String(signal.state || signal.signal || '').toUpperCase();
  const regime = String(signal.regime || '').toLowerCase();

  // 🆕 فیلتر پویا بر اساس دقت OOS
  let dynamicMinConf = QualityMode.minConf;
  try {
    const mh = window.MetaHist;
    const tf = (window.S && window.S.tf) || '15m';
    const metaEntry = mh && mh.byTf && mh.byTf[tf];
    if (metaEntry && metaEntry.oos && metaEntry.oos.valid) {
      const oos = metaEntry.oos.precision;
      if (oos >= 0.55) dynamicMinConf = 60;
      else if (oos >= 0.52) dynamicMinConf = 64;
      else dynamicMinConf = 70; // اگر ضعیف بود، سخت‌گیرتر شو
    }
  } catch(e) {}

  if (QualityMode.requireStrong && state.indexOf('STRONG') < 0 && state !== 'BUY' && state !== 'SELL') {
    reasons.push('need_STRONG');
  }
  if (conf < dynamicMinConf) reasons.push('conf<' + dynamicMinConf);
  
  if (QualityMode.blockRange && (regime === 'range' || regime === 'ranging')) {
    let strongTrend = false;
    try {
      const d = (window.Precision && window.Precision.regimeDrift) || 0;
      if (Math.abs(d) >= 0.0035) strongTrend = true;
      if (window.Precision && (window.Precision.regime === 'bear' || window.Precision.regime === 'bull')) strongTrend = true;
    } catch (e) {}
    if (!strongTrend) reasons.push('range_block');
  }
  const ok = reasons.length === 0;
  return { ok: ok, mode: 'quality', reasons: reasons, conf: conf, state: state };
}

export function toggleQualityMode() {
  QualityMode.enabled = !QualityMode.enabled;
  save();
  updateQualityBadge();
  const msg = QualityMode.enabled
    ? '🎯 Q ON — فیلتر سخت'
    : 'Q OFF — فیلتر نرم';
  try { toast(msg, 'ok'); } catch (e) {}
  console.log('[QUALITY]', QualityMode.enabled ? 'ON' : 'OFF', QualityMode);
  try {
    const el = document.getElementById('qualityBadge');
    if (el) el.textContent = QualityMode.enabled ? '🎯 Q ON' : 'Q off';
  } catch (e) {}
  setTimeout(function () {
    try {
      if (typeof window.labRun === 'function') {
        window.labRun();
        console.log('[QUALITY] labRun OK');
      } else {
        console.warn('[QUALITY] labRun missing on window');
      }
    } catch (e) { console.warn('[QUALITY] labRun err', e); }
  }, 50);
  return QualityMode.enabled;
}

export function updateQualityBadge() {
  const el = document.getElementById('qualityBadge');
  if (!el) return;
  if (QualityMode.enabled) {
    el.textContent = '🎯 Q ON';
    el.classList.add('on');
    el.classList.remove('off');
    el.title = 'کیفیت روشن — کلیک=خاموش';
  } else {
    el.textContent = 'Q off';
    el.classList.add('off');
    el.classList.remove('on');
    el.title = 'کیفیت خاموش — کلیک=روشن';
  }
}

export function initQualityMode() {
  load();
  updateQualityBadge();
  const el = document.getElementById('qualityBadge');
  if (el) {
    el.style.cursor = 'pointer';
    el.onclick = function (ev) {
      ev.preventDefault();
      ev.stopPropagation();
      toggleQualityMode();
    };
  }
  try {
    window.addEventListener('keydown', function (ev) {
      if (ev.key === 'q' || ev.key === 'Q') {
        if (ev.target && (ev.target.tagName === 'INPUT' || ev.target.tagName === 'TEXTAREA')) return;
        toggleQualityMode();
      }
    });
  } catch (e) {}
  console.log('[QUALITY] init', QualityMode.enabled ? 'ON' : 'OFF');
}

try {
  window.QualityMode = QualityMode;
  window.qualityGate = qualityGate;
  window.toggleQualityMode = toggleQualityMode;
  window.initQualityMode = initQualityMode;
  window.updateQualityBadge = updateQualityBadge;
} catch (e) {}


================================================================================
FILE: js\lab\research-worker.js
SIZE: 26874
SHA256: DBAC69A9C61AD49CF8D7D7BCDCD6C430345E6A171FDF155805D0AB12ED16720C
================================================================================

/** ادغام claims کتاب‌ها در policy و وزن‌ها */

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
    // data-snooping / many rules → only_strong
    if (text.indexOf('data-snoop') >= 0 || text.indexOf('false discovery') >= 0 ||
        imp.indexOf('data-snoop') >= 0 || imp.indexOf('false discovery') >= 0) {
      pol.onlyStrongBias = Math.max(pol.onlyStrongBias || 0, 0.55);
      applied++;
    }
    // transaction cost / fees
    if (text.indexOf('transaction cost') >= 0 || text.indexOf('fee') >= 0 ||
        text.indexOf('هزینه') >= 0) {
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
    console.log('[RW] KB claims applied to policy · n=', applied, pol);
  }
}

/**
 * research-worker.js — Research + Continuous Learning Worker (web)
 *
 * واقعیت‌ها:
 * - WF / BT SCAN / Lab engines واقعی‌اند.
 * - KB از مقالات استخراج‌شده است (نه ادعای خواندن کامل همه PDFها).
 * - «درصد یادگیری» = پیشرفت آزمایش‌های واقعی + پوشش منابع/فرضیه‌ها (نه جادو).
 * - اگر نتیجه ضعیف باشد، از claims کتاب‌ها فیلتر/پیشنهاد سخت‌گیرانه‌تر اعمال می‌شود.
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
    minScoreBoost: 0,      // 0..0.25 اضافه به آستانه
    volumeWeight: 1,       // 0.8..1.4
    preferTf: '15m',       // پیشنهاد TF
    onlyStrongBias: 0,     // 0..1 تمایل به فقط STRONG
    maxTradesPerHour: 12,
    lastActions: []        // جلوگیری از تکرار
  },
  lastExperiment: null,
  status: 'idle', // idle | loading | ready | running | learning | error
  learning: false,
  learnPct: 0,
  learnTimer: null,
  lessons: [],       // آموخته‌ها از کتاب + آزمایش
  stats: {
    experiments: 0,
    wins: 0,         // آزمایش‌هایی با OOS > 0.52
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

/** درصد یادگیری از پیشرفت واقعی — نه عدد تصادفی */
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
  // ۱) تجربه bookt (سبک، از نتایج ربات) — منبع اصلی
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
        sources: [{ id: 'bookt', title: 'bookt ربات تجربه', type: 'experience', n: exp.samples }],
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
      console.log('[RW] bookt experience loaded · samples=', exp.samples, 'rules=', (exp.rules || []).length);
      try {
        const pol = getPolicy();
        (exp.rules || []).forEach(function (rule) {
          if (rule.action === 'avoid' && rule.weight >= 0.8) pol.onlyStrongBias = Math.max(pol.onlyStrongBias || 0, 0.5);
          if (rule.action === 'follow_momentum') pol.trendBias = Math.max(pol.trendBias || 0, 0.4);
          if (rule.action === 'reduce_size') pol.minScoreBoost = Math.max(pol.minScoreBoost || 0, 0.1);
        });
        // patterns HighWave → avoid در bookt-engine قبلاً هست؛ اینجا policy
        if (exp.patterns && exp.patterns.HighWave && exp.patterns.HighWave.avoid_pct >= 0.9) {
          pol.highWaveAvoid = true;
        }
        savePolicy(pol);
        console.log('[RW] bookt rules → policy', pol);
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
  // ۲) KB قدیمی (اختیاری)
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
    note: 'KB داخلی (فایل JSON لود نشد)',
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

/** درس هوشمند — تنوع اقدام + سقف تکرار + اثر واقعی روی policy */
export function applyBookLessons(summary) {
  // حداکثر یک‌بار هر ۸ دقیقه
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

  // PnL واقعی دمو / auto (اگر باشد)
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
      /* استفاده غیرمستقیم در policy */
    }
  } catch (e) {}

  function alreadyRecent(action, hours) {
    const cut = Date.now() - (hours || 6) * 3600000;
    const list = ResearchWorker.lessons || [];
    let n = 0;
    for (let i = 0; i < Math.min(list.length, 30); i++) {
      if (list[i].action === action && (list[i].t || 0) > cut) n++;
    }
    return n >= 2; // بیش از ۲ بار در ۶ ساعت → تکرار ممنوع
  }

  function pushLesson(from, text, action, applyFn) {
    if (alreadyRecent(action, 6)) return;
    if (pol.lastActions.filter(function (a) { return a === action; }).length >= 3) return;
    lessons.push({ from: from, text: text, action: action });
    pol.lastActions.unshift(action);
    if (pol.lastActions.length > 12) pol.lastActions.length = 12;
    if (typeof applyFn === 'function') applyFn();
  }

  // --- تصمیم متنوع بر اساس وضعیت ---
  if (oos != null && oos < 0.48) {
    pushLesson('hudson-urquhart-2021',
      'OOS خیلی ضعیف (' + (oos * 100).toFixed(1) + '%) — فقط STRONG + آستانه بالاتر',
      'only_strong',
      function () {
        pol.onlyStrongBias = Math.min(1, (pol.onlyStrongBias || 0) + 0.25);
        pol.minScoreBoost = Math.min(0.22, (pol.minScoreBoost || 0) + 0.04);
        pol.maxTradesPerHour = Math.max(3, (pol.maxTradesPerHour || 12) - 2);
      });
  } else if (oos != null && oos < 0.52) {
    pushLesson('hudson-urquhart-2021',
      'OOS زیر ۵۲٪ — آستانه سیگنال کمی بالاتر',
      'raise_threshold',
      function () {
        pol.minScoreBoost = Math.min(0.18, (pol.minScoreBoost || 0) + 0.03);
      });
  } else if (oos != null && oos >= 0.58) {
    pushLesson('bookt',
      'OOS خوب (' + (oos * 100).toFixed(1) + '%) — کمی آزادی بیشتر برای سیگنال',
      'relax_threshold',
      function () {
        pol.minScoreBoost = Math.max(0, (pol.minScoreBoost || 0) - 0.02);
        pol.onlyStrongBias = Math.max(0, (pol.onlyStrongBias || 0) - 0.1);
      });
  }

  if (cov != null && cov > 0.65) {
    pushLesson('hudson-urquhart-2021',
      'Coverage بالا — سیگنال گزیده‌تر',
      'reduce_coverage',
      function () {
        pol.minScoreBoost = Math.min(0.2, (pol.minScoreBoost || 0) + 0.02);
      });
  }

  if (oos != null && oos < 0.5 && !alreadyRecent('prefer_volume', 12)) {
    pushLesson('orderflow-crypto',
      'ضعف جهت — وزن حجم/جریان سفارش کمی بالا',
      'prefer_volume',
      function () {
        pol.volumeWeight = Math.min(1.35, (pol.volumeWeight || 1) + 0.05);
      });
  }

  // از BT بهترین TF
  try {
    const best = window.BTScan && window.BTScan.best;
    if (best) {
      let topTf = null, topAcc = 0;
      const STABLE = { '15m': 1, '30m': 1, '1h': 1, '4h': 1, '1d': 1 };
      Object.keys(best).forEach(function (k) {
        if (k.indexOf('|') < 0) return;
        const e = best[k];
        const tfk = e.tf || k.split('|')[1];
        // 1m/3m/5m را برای policy پیشنهاد نکن (نویز)
        if (!STABLE[tfk]) return;
        const a = e.accuracy != null ? e.accuracy : 0;
        const sm = e.samples || 0;
        if (sm >= 40 && a > topAcc) { topAcc = a; topTf = tfk; }
      });
      if (topTf && topAcc >= 0.54 && topTf !== pol.preferTf) {
        pushLesson('bt-scan',
          'بهترین TF پایدار: ' + topTf + ' · acc=' + (topAcc * 100).toFixed(1) + '%',
          'prefer_tf_' + topTf,
          function () { pol.preferTf = topTf; });
      }
    }
  } catch (e) {}

  // PnL دمو واقعی
  if (demoWr != null && demoWr < 0.4 && demoPnl != null && demoPnl < 0) {
    pushLesson('demo-pnl',
      'برد دمو ضعیف (WR=' + Math.round(demoWr * 100) + '%) — سایز کمتر و فقط STRONG',
      'demo_risk_cut',
      function () {
        pol.onlyStrongBias = Math.min(1, (pol.onlyStrongBias || 0) + 0.3);
        pol.maxTradesPerHour = Math.max(2, (pol.maxTradesPerHour || 8) - 3);
      });
  } else if (demoWr != null && demoWr >= 0.55 && demoPnl > 0) {
    pushLesson('demo-pnl',
      'برد دمو قابل قبول — حفظ سیاست فعلی',
      'demo_hold_policy',
      function () {
        pol.minScoreBoost = Math.max(0, (pol.minScoreBoost || 0) - 0.01);
      });
  }

  // رژیم range از bookt
  try {
    const exp = ResearchWorker.bookt;
    if (exp && exp.regimes && exp.regimes.range && exp.regimes.range.avoid_pct > 0.5) {
      if (oos != null && oos < 0.53) {
        pushLesson('bookt-regime',
          'در range تاریخی احتیاط — بایاس فقط STRONG',
          'range_caution',
          function () {
            pol.onlyStrongBias = Math.min(1, (pol.onlyStrongBias || 0) + 0.15);
          });
      }
    }
  } catch (e) {}

  if (!lessons.length) {
    // هیچ درس تکراری اضافه نکن
    return [];
  }

  lessons.forEach(function (L) {
    ResearchWorker.lessons.unshift({ t: Date.now(), ...L });
  });
  // bookHints فقط یک‌بار به ازای هر دسته درس جدید (نه به ازای هر تکرار)
  ResearchWorker.stats.bookHintsApplied = (ResearchWorker.stats.bookHintsApplied || 0) + 1;
  if (ResearchWorker.lessons.length > 40) ResearchWorker.lessons.length = 40;

  // ذخیره policy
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
      'وضعیت: ' + (ResearchWorker.learning ? 'در حال یادگیری' : (ResearchWorker.status || 'ready')) +
      ' · یادگیری: ' + ResearchWorker.learnPct + '%' +
      ' · آزمایش‌ها: ' + (st.experiments || 0) +
      ' · بهترین دقت: ' + pct(st.bestOos) +
      ' · منابع: ' + ((kb.sources || []).length);
  }
  const src = document.getElementById('rwSources');
  if (src) {
    src.innerHTML = (kb.sources || []).map(function (s) {
      return '<div class="rw-card"><b>' + (s.title || s.id) + '</b>' +
        (s.n ? ' · n=' + s.n : '') +
        (s.type ? ' · ' + s.type : '') + '</div>';
    }).join('') || '<div style="opacity:.7">منبعی نیست</div>';
  }
  const strat = document.getElementById('rwStrategies');
  if (strat) {
    strat.innerHTML = (kb.strategies || []).map(function (s) {
      return '<div class="rw-card"><b>' + (s.name || s.id) + '</b>' +
        (s.action ? ' · ' + s.action : '') +
        '<br><button class="btn" type="button" data-strat="' + s.id + '">آزمایش WF روی چارت</button></div>';
    }).join('') || '<div style="opacity:.7">فرضیه‌ای نیست</div>';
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
      html += '<div class="rw-card"><b>آخرین آزمایش:</b> ' + (last.strategyId || '') +
        ' · ok=' + !!last.ok +
        ' · OOS=' + pct(last.summary && last.summary.direction_accuracy) +
        '<br>' + (last.message || '') + '</div>';
    }
    if (ResearchWorker.lessons && ResearchWorker.lessons.length) {
      html += '<div class="rw-card"><b>درس‌های اخیر (منبع/آزمایش):</b><ul style="margin:6px 0 0 18px;padding:0">' +
        ResearchWorker.lessons.slice(0, 8).map(function (L) {
          return '<li>[' + (L.from || 'exp') + '] ' + (L.text || L) + '</li>';
        }).join('') + '</ul></div>';
    }
    exp.innerHTML = html || '<div style="opacity:.7;font-size:12px">هنوز آزمایشی انجام نشده — روی دکمه آزمایش بزنید یا WORKER را روشن کنید</div>';
  }
  try { toast('کتابخانه دانش به‌روز شد · bookt ' + ((ResearchWorker.bookt && ResearchWorker.bookt.samples) || 0) + ' نمونه', 'ok'); } catch (e) {}
}

function pct(x) {
  if (x == null || !isFinite(x)) return '—';
  return (x * 100).toFixed(1) + '%';
}

export async function runResearchExperiment(strategyId) {
  if (!ResearchWorker.loaded) await loadKnowledgeBase();
  const data = (S.candles || []).slice();
  if (!data || data.length < 80) {
    toast('کندل کافی نیست — چارت را لود کنید', 'err');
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
      toast('آزمایش پژوهشی · دقت ' + pct(oos) + ' · یادگیری ' + ResearchWorker.learnPct + '%', 'ok');
    }
    refreshResearchUI();
    return result;
  } catch (e) {
    ResearchWorker.status = 'error';
    applyBookLessons(null);
    toast('خطا در آزمایش', 'err');
    updateWorkerButton();
    return null;
  }
}

/** حلقه یادگیری مداوم — آزمایش واقعی دوره‌ای */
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
    ResearchWorker.learnTimer = setTimeout(learnTick, 120000); // هر ۱۲۰ث — سبک‌تر
  }
}

export function startWorkerLearning() {
  if (ResearchWorker.learning) return;
  ResearchWorker.learning = true;
  ResearchWorker.status = 'learning';
  updateWorkerButton();
  toast('یادگیری روشن شد · آزمایش دوره‌ای + درس از منابع', 'ok');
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
  toast('یادگیری متوقف شد', 'ok');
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
    ? ('یادگیری فعال · ' + ResearchWorker.learnPct + '% · کلیک=توقف')
    : ('Worker یادگیری · ' + ResearchWorker.learnPct + '% · کلیک=شروع');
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


/** بایاس الگو/رژیم از تجربه bookt روی امتیاز سیگنال */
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



================================================================================
FILE: js\lab\rl-veto-engine.js
SIZE: 2888
SHA256: 1C0A955A964CF502036EC3CCDC629602B02D2A4BEEFE738ADC4C3A1120BBDCC5
================================================================================
/**
 * js/lab/rl-veto-engine.js
 * RL وتو نرم — دیگر با اطمینان جعلی ۱۰۰٪ سیگنال را نمی‌کشد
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

  // فقط اگر RL با اطمینان خیلی بالا مخالف باشد
  const opposeBuy = isBuy(sig) && action === 'SELL' && conf >= 0.85;
  const opposeSell = isSell(sig) && action === 'BUY' && conf >= 0.85;

  if (opposeBuy || opposeSell) {
    if (soft) {
      modified.confidence = Math.max(18, +(modified.confidence || 50) - Math.round(22 * conf));
      modified.reason = (modified.reason || '') + ' | RL soft oppose ' + action;
      console.log('[RL] soft oppose · conf↓ · RL=', action, conf.toFixed(2));
    } else {
      modified.signal = 'HOLD';
      modified.state = 'NO_TRADE';
      modified.reason = (modified.reason || '') + ' | RL veto ' + action;
      console.log('[RL] 🛑 hard veto · RL=', action);
    }
  } else if (action === 'HOLD' && conf >= 0.7 && (isBuy(sig) || isSell(sig))) {
    modified.confidence = Math.max(25, +(modified.confidence || 50) - 8);
  } else {
    // هم‌جهت: کمی تقویت
    if ((isBuy(sig) && action === 'BUY') || (isSell(sig) && action === 'SELL')) {
      modified.confidence = Math.min(92, +(modified.confidence || 50) + Math.round(6 * conf));
    }
  }
  return modified;
}

if (typeof window !== 'undefined') {
  window.fetchRLDecision = fetchRLDecision;
  window.applyRLVeto = applyRLVeto;
  console.log('[RL] RL Veto Engine loaded · SOFT');
}



================================================================================
FILE: js\lab\signal-discipline.js
SIZE: 5267
SHA256: 731C4185D1AB7AADFF966B02D281F2C808F078DDA67A7E9545B138FBCD07B77D
================================================================================
/**
 * signal-discipline.js
 * انضباط سیگنال سبک: فقط وقتی TF منتخب تستر + رژیم + جهت هم‌خوان باشند
 * دادهٔ تستر را فقط می‌خواند — هیچ لاگ/cal را پاک یا بازنویسی نمی‌کند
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

    // ── ۱) بهترین TF از تستر (فقط خواندن) ──
    let best = null;
    try {
      if (typeof window.pickBestTfFromTester === 'function') {
        best = window.pickBestTfFromTester(S.symbol || 'BTCUSDT');
      }
    } catch (e) {}
    out.meta.best = best;

    // ── ۲) رژیم بازار ──
    let regime = null;
    try {
      if (typeof window.marketRegime === 'function') {
        regime = window.marketRegime(data);
      }
    } catch (e2) {}
    // fallback خیلی سبک
    if (!regime && data.length >= 30) {
      const c = data.map(function (x) { return +x.close; });
      const last = c[c.length - 1];
      const prev = c[c.length - 15] || c[0];
      const slope = (last - prev) / Math.max(prev, 1);
      regime = {
        regime: Math.abs(slope) > 0.012 ? (slope > 0 ? 'trend_up' : 'trend_down') : 'range',
        regimeLabel: Math.abs(slope) > 0.012 ? (slope > 0 ? 'روند صعودی' : 'روند نزولی') : 'رنج'
      };
    }
    out.meta.regime = regime;

    // ── ۳) قوانین نرم ──
    let confAdj = 0;
    const reasons = [];

    // 3a) اگر تستر برای TF فعلی ضعیف است ولی TF بهتر دارد
    if (best && !best.provisional && best.n >= 12) {
      const bestAcc = best.acc || 0;
      // اگر بهترین TF همین TF فعلی است و دقت خوب → تقویت خفیف
      if (best.tf === curTf && bestAcc >= 55) {
        confAdj += 3;
        reasons.push('TF منتخب تستر=' + best.tf + ' ✓');
      }
      // اگر TF فعلی غیر از بهترین است و بهترین خیلی بهتر است → تضعیف / صبر
      if (best.tf !== curTf && bestAcc >= 55) {
        confAdj -= 8;
        reasons.push('بهتر است روی ' + best.tf + ' (دقت ' + bestAcc.toFixed(0) + '%)');
        // فقط اگر دقت TF فعلی را هم بتوانیم ببینیم
        try {
          if (typeof window.getPredReport === 'function') {
            const cur = window.getPredReport({ sym: S.symbol || 'BTCUSDT', tf: curTf });
            out.meta.curRep = { n: cur && cur.n, dirAcc: cur && cur.dirAcc, dirAcc50: cur && cur.dirAcc50 };
            if (cur && cur.n >= 12 && (cur.dirAcc50 != null ? cur.dirAcc50 : cur.dirAcc) < 48) {
              // سیگنال جهت‌دار روی TF ضعیف → به WAIT
              out.ok = false;
              out.reason = 'انضباط: TF فعلی (' + curTf + ') ضعیف · منتخب تستر ' + best.tf;
              out.confAdj = confAdj;
              return out;
            }
          }
        } catch (e3) {}
      }
    }

    // 3b) رژیم خلاف جهت سیگنال
    if (regime && regime.regime) {
      const r = regime.regime;
      if (isBuy && r === 'trend_down') {
        confAdj -= 10;
        reasons.push('رژیم نزولی علیه BUY');
      } else if (isSell && r === 'trend_up') {
        confAdj -= 10;
        reasons.push('رژیم صعودی علیه SELL');
      } else if (r === 'range' || r === 'squeeze') {
        confAdj -= 4;
        reasons.push('رنج/فشردگی · conf کمتر');
      } else if ((isBuy && r === 'trend_up') || (isSell && r === 'trend_down')) {
        confAdj += 4;
        reasons.push('رژیم هم‌جهت');
      }
      // volatile: فقط کمی کم کن
      if (r === 'volatile') {
        confAdj -= 3;
        reasons.push('نوسان بالا');
      }
    }

    // اگر اعتماد بعد از تنظیم خیلی پایین شد → block نرم
    const baseConf = Number(fin.confidence) || 50;
    const newConf = baseConf + confAdj;
    out.confAdj = confAdj;
    out.meta.reasons = reasons;
    out.meta.newConf = newConf;

    if (newConf < 42 && confAdj <= -8) {
      out.ok = false;
      out.reason = 'انضباط: اعتماد پایین بعد از رژیم/TF · ' + reasons.join(' · ');
      return out;
    }

    out.ok = true;
    out.reason = reasons.length ? reasons.join(' · ') : 'discipline-pass';
    return out;
  } catch (e) {
    out.ok = true; // در خطا سیگنال را نشکن
    out.reason = 'discipline-skip';
    return out;
  }
}

if (typeof window !== 'undefined') {
  window.applySignalDiscipline = applySignalDiscipline;
}



================================================================================
FILE: js\lab\smart-bootstrap.js
SIZE: 10688
SHA256: 98014FCD239803D06E6505BE2B0FE4FEEAC4DE325C086AC04D7F1F4075CD43F3
================================================================================
/**
 * smart-bootstrap.js — یک‌کلیک برای روشن کردن منوهای دقت‌محور
 * 🔧 v1.0
 * - BT SCAN / SmartBT / بهترین TF (auto) / Worker (اختیاری)
 * - VETO را هرگز لمس نمی‌کند
 * - دکمه‌های دستی را غیرفعال نمی‌کند
 */
import { S } from '../core/state.js';
import { toast } from '../core/utils.js';

const KEY = 'tabdeal_smart_boot_v1';

const SmartBoot = {
  lastRun: 0,
  running: false,
  preferWorker: true
};

function loadPref() {
  try {
    const o = JSON.parse(localStorage.getItem(KEY) || '{}');
    if (typeof o.preferWorker === 'boolean') SmartBoot.preferWorker = o.preferWorker;
  } catch (e) {}
}

function savePref() {
  try {
    localStorage.setItem(KEY, JSON.stringify({
      preferWorker: !!SmartBoot.preferWorker,
      lastRun: SmartBoot.lastRun
    }));
  } catch (e) {}
}

function safeCall(fn, label) {
  try {
    if (typeof fn === 'function') {
      fn();
      return { ok: true, label };
    }
    return { ok: false, label, reason: 'missing' };
  } catch (e) {
    console.warn('[SMART-BOOT]', label, e);
    return { ok: false, label, reason: String(e && e.message || e) };
  }
}

function isBtScanRunning() {
  try {
    if (window.BTScan && window.BTScan.running) return true;
    const btn = document.getElementById('btScanBtn');
    if (btn && !btn.classList.contains('off')) return true;
  } catch (e) {}
  return false;
}

function isSmartBtRunning() {
  try {
    if (window.SmartBT && window.SmartBT.running) return true;
    if (typeof window.getSmartStats === 'function') {
      const st = window.getSmartStats();
      if (st && st.running) return true;
    }
  } catch (e) {}
  return false;
}

function enableBestTfAuto() {
  // حالت کامل: enabled + autoSwitch + !userLocked
  try {
    const st = window.SmartTF;
    if (!st) {
      if (typeof window.toggleSmartTf === 'function') {
        // تلاش برای رسیدن به حالت auto با چند toggle امن نیست؛ مستقیم state را ست می‌کنیم
      }
      return { ok: false, label: 'SmartTF', reason: 'missing' };
    }
    st.enabled = true;
    st.autoSwitch = true;
    st.userLocked = false;
    try { localStorage.setItem('tabdeal_tf_lock_v1', 'auto'); } catch (e) {}
    if (typeof st.saveState === 'function') st.saveState();
    // fallback: ذخیره داخلی smart-tf
    try {
      const raw = localStorage.getItem('tabdeal_smart_tf_v1');
      const o = raw ? JSON.parse(raw) : {};
      o.enabled = true;
      o.autoSwitch = true;
      o.userLocked = false;
      localStorage.setItem('tabdeal_smart_tf_v1', JSON.stringify(o));
    } catch (e) {}
    if (typeof window.updateSmartTfBadge === 'function') window.updateSmartTfBadge();
    return { ok: true, label: 'بهترین TF (auto)' };
  } catch (e) {
    return { ok: false, label: 'SmartTF', reason: String(e && e.message || e) };
  }
}

function enableWorkerIfNeeded() {
  if (!SmartBoot.preferWorker) return { ok: false, label: 'WORKER', reason: 'skipped' };
  try {
    const btn = document.getElementById('rwLearnBtn');
    const isOff = btn && btn.classList.contains('off');
    // اگر خاموش است روشن کن
    if (isOff && typeof window.toggleWorkerLearning === 'function') {
      window.toggleWorkerLearning();
      return { ok: true, label: 'WORKER' };
    }
    if (!isOff) return { ok: true, label: 'WORKER', reason: 'already' };
  } catch (e) {}
  return { ok: false, label: 'WORKER', reason: 'missing' };
}

/**
 * هسته: روشن کردن ماژول‌های دقت بدون دست زدن به VETO و بدون قفل دکمه‌های دستی
 */
export async function runSmartBootstrap(opts) {
  opts = opts || {};
  if (SmartBoot.running) {
    toast('SMART در حال اجراست…', 'ok');
    return { ok: false, reason: 'busy' };
  }
  SmartBoot.running = true;
  SmartBoot.lastRun = Date.now();
  savePref();
  updateBootButton(true);

  const done = [];
  const skipped = [];

  try {
    // 1) BT SCAN
    if (isBtScanRunning()) {
      skipped.push('BT SCAN (قبلاً روشن)');
    } else if (typeof window.startBTScan === 'function') {
      safeCall(window.startBTScan, 'BT SCAN');
      done.push('BT SCAN');
    } else if (typeof window.toggleBTScan === 'function') {
      safeCall(window.toggleBTScan, 'BT SCAN');
      done.push('BT SCAN');
    } else {
      skipped.push('BT SCAN (یافت نشد)');
    }

    // 2) Smart BT
    if (isSmartBtRunning()) {
      skipped.push('SmartBT (قبلاً روشن)');
    } else if (typeof window.startSmartBT === 'function') {
      try { await window.startSmartBT(); done.push('SmartBT'); }
      catch (e) { skipped.push('SmartBT'); }
    } else {
      skipped.push('SmartBT (یافت نشد)');
    }

    // 3) بهترین TF با سوییچ خودکار
    const tfRes = enableBestTfAuto();
    if (tfRes.ok) done.push(tfRes.label);
    else skipped.push('بهترین TF');

    // 4) Scheduler بک‌تست Lab (اگر موجود)
    if (typeof window.startBtScheduler === 'function') {
      safeCall(window.startBtScheduler, 'BT Scheduler');
      done.push('BT Scheduler');
    }

    // 4b) Walk-forward / استیکر BT (نه فقط «آماده»)
    try {
      if (typeof window.runWalkForward === 'function') {
        Promise.resolve(window.runWalkForward()).catch(function () {});
        done.push('Walk-forward');
      } else if (typeof window.setBacktestSticker === 'function') {
        window.setBacktestSticker('running', 'اجرا');
        done.push('BT sticker');
      }
    } catch (eWf) {
      skipped.push('Walk-forward');
    }

    // 5) Worker یادگیری (اختیاری — به دقت کمک می‌کند)
    const w = enableWorkerIfNeeded();
    if (w.ok && w.reason !== 'already') done.push('WORKER');
    else if (w.ok) skipped.push('WORKER (قبلاً روشن)');

    // 6) دیگر TF را عوض نکن — پیش‌فرض کاربر 15m می‌ماند
    setTimeout(() => {
      try {
        if (typeof window.lockUserTf === 'function') window.lockUserTf();
        if (typeof window.updateSmartTfBadge === 'function') window.updateSmartTfBadge();
        console.log('[SMART-BOOT] TF قفل شد · بدون پرش به 1h');
      } catch (e) {}
    }, 400);

    // 7) اگر Lab باز است یک بار labRun
    setTimeout(() => {
      try {
        const modal = document.getElementById('labModal');
        if (modal && modal.classList.contains('open') && typeof window.labRun === 'function') {
          window.labRun();
        }
      } catch (e) {}
    }, 1800);

    const msg = '⚡ SMART: ' + (done.length ? done.join(' · ') : 'موردی روشن نشد');
    try { toast(msg, 'ok'); } catch (e) {}
    console.log('[SMART-BOOT] ✅', { done, skipped, note: 'VETO untouched · manual buttons intact' });
    try {
      if (typeof window.setVetoAIAuto === 'function') window.setVetoAIAuto(true);
      if (typeof window.startVetoAI === 'function') window.startVetoAI();
      if (window.VETO_AI && typeof window.VETO_AI.apply === 'function') window.VETO_AI.apply();
      console.log('[SMART-BOOT] VETO-AI auto فعال شد');
    } catch (eV) {}

    updateBootButton(false, true);
    return { ok: true, done, skipped };
  } catch (e) {
    console.warn('[SMART-BOOT] failed', e);
    try { toast('SMART خطا: ' + (e.message || e), 'er'); } catch (e2) {}
    updateBootButton(false, false);
    return { ok: false, error: String(e && e.message || e) };
  } finally {
    SmartBoot.running = false;
  }
}

function updateBootButton(busy, ok) {
  const btn = document.getElementById('btnSmartBoot');
  if (!btn) return;
  if (busy) {
    btn.classList.add('busy');
    btn.innerHTML = '⚡ …';
    return;
  }
  btn.classList.remove('busy');
  if (ok) {
    btn.classList.add('on');
    btn.innerHTML = '⚡ SMART';
    btn.title = 'منوی هوشمند فعال شد · دوباره بزن = اعمال مجدد · VETO دستی می‌ماند';
  } else {
    btn.innerHTML = '⚡ SMART';
  }
}

function injectButton() {
  if (document.getElementById('btnSmartBoot')) return;

  const btn = document.createElement('button');
  btn.type = 'button';
  btn.id = 'btnSmartBoot';
  btn.className = 'btn smart-boot-btn';
  btn.innerHTML = '⚡ SMART';
  btn.title = 'یک‌کلیک: BT SCAN + SmartBT + بهترین TF (auto) + Worker — بدون دست زدن به VETO';
  btn.style.cssText = [
    'font-weight:900',
    'background:linear-gradient(135deg,#1a4a3a,#2a6a4a)',
    'color:#9ff5c8',
    'border:1px solid #3a9a6a',
    'padding:4px 10px',
    'border-radius:8px',
    'cursor:pointer',
    'letter-spacing:.3px'
  ].join(';');

  btn.addEventListener('click', function (e) {
    e.preventDefault();
    runSmartBootstrap();
  });

  // کنار BT SCAN یا smartTfBadge
  const scan = document.getElementById('btScanBtn');
  const stf = document.getElementById('smartTfBadge');
  const host = (scan && scan.parentElement) || (stf && stf.parentElement) || document.querySelector('.hdr-status');
  if (scan && scan.parentElement) {
    scan.parentElement.insertBefore(btn, scan.nextSibling);
  } else if (stf && stf.parentElement) {
    stf.parentElement.insertBefore(btn, stf);
  } else if (host) {
    host.appendChild(btn);
  } else {
    document.body.appendChild(btn);
  }

  // استایل کوچک
  if (!document.getElementById('smartBootStyle')) {
    const st = document.createElement('style');
    st.id = 'smartBootStyle';
    st.textContent = `
      .smart-boot-btn.on { box-shadow: 0 0 0 1px #3a9a6a, 0 0 12px rgba(80,200,140,.35); }
      .smart-boot-btn.busy { opacity: .75; pointer-events: none; }
      .smart-boot-btn:hover { filter: brightness(1.08); }
    `;
    document.head.appendChild(st);
  }
}

export function initSmartBootstrap() {
  loadPref();
  const tryInject = () => {
    if (document.getElementById('btScanBtn') || document.getElementById('smartTfBadge') || document.querySelector('.hdr-status')) {
      injectButton();
      return true;
    }
    return false;
  };
  if (!tryInject()) {
    setTimeout(tryInject, 600);
    setTimeout(tryInject, 2000);
  }
  window.runSmartBootstrap = runSmartBootstrap;
  window.SmartBoot = SmartBoot;
  console.log('[SMART-BOOT] ready · ⚡ SMART · شامل VETO-AI auto');
}

// auto-init
if (typeof window !== 'undefined') {
  if (document.readyState === 'loading') {
    document.addEventListener('DOMContentLoaded', () => setTimeout(initSmartBootstrap, 400));
  } else {
    setTimeout(initSmartBootstrap, 400);
  }
}

export default { SmartBoot, runSmartBootstrap, initSmartBootstrap };



================================================================================
FILE: js\lab\smart-bt-scanner.js
SIZE: 13427
SHA256: 7AEEB520583DD1F706A6F890490975A46FBE544138B0AE3E81D4713E8755BE9B
================================================================================
/**
 * smart-bt-scanner.js — اسکنر هوشمند بک‌تست با حافظه تاریخی
 * 🔧 v1.0 (Smart & Non-Downgrade):
 *   - Continuous scanning (همیشه فعال)
 *   - Hysteresis: فقط اگر ≥3 بار متوالی بهتر بود، TF عوض می‌شه
 *   - Margin: باید حداقل 1.5% بهتر از TF فعلی باشه
 *   - Bookt Integration: داده‌های کتابخانه رو مستقیم می‌خونه
 *   - History: بهترین نتیجه تاریخچه ذخیره می‌شه
 * 🔧 v1.1-quality: کف دقت مطلق + interval بالاتر (کاهش هنگ) + جلوگیری از promote acc ضعیف
 */
import { S } from '../core/state.js';
import { toast } from '../core/utils.js';
import { runWalkForward } from './lab-walkforward.js';

const STORAGE_KEY = 'tabdeal_smart_bt_v1';
const HISTORY_KEY = 'tabdeal_smart_bt_history_v1';

// تنظیمات هوشمندی (v1.1)
const CFG = {
  scanIntervalMs: 45000,       // v1.1: از 20s به 45s — کاهش هنگ
  requiredWins: 3,
  minMargin: 0.015,
  minSamples: 40,
  maxAcc: 0.80,
  // v1.1: کف دقت مطلق — زیر این مقدار هرگز promote نشود
  minAccAbsolute: 0.52,
  minAccByTf: {
    '1m': 0.53, '5m': 0.53, '15m': 0.52,
    '30m': 0.52, '1h': 0.52, '4h': 0.52, '1d': 0.52
  },
  blacklistTfs: ['3m', '4h'],
  allTfs: ['1m', '5m', '15m', '30m', '1h', '4h', '1d'],
  booktRequired: true
};

export const SmartBT = {
  running: false,
  timer: null,
  idx: 0,
  busy: false,
  best: {},
  history: [],
  booktData: null,
  consecutiveWins: {},
  lastEval: {},
  stats: { rounds: 0, promotes: 0, rejects: 0, lastRun: 0 }
};

function loadState() {
  try {
    const raw = localStorage.getItem(STORAGE_KEY);
    if (!raw) return;
    const o = JSON.parse(raw);
    if (o && typeof o === 'object') {
      SmartBT.best = o.best || {};
      SmartBT.consecutiveWins = o.consecutiveWins || {};
      SmartBT.stats = o.stats || SmartBT.stats;
    }
  } catch (e) {}
  try {
    const h = localStorage.getItem(HISTORY_KEY);
    if (h) SmartBT.history = JSON.parse(h) || [];
  } catch (e) {}
}

function saveState() {
  try {
    localStorage.setItem(STORAGE_KEY, JSON.stringify({
      best: SmartBT.best,
      consecutiveWins: SmartBT.consecutiveWins,
      stats: SmartBT.stats,
      at: Date.now()
    }));
    localStorage.setItem(HISTORY_KEY, JSON.stringify(SmartBT.history.slice(0, 200)));
  } catch (e) {}
}

function pushHistory(entry) {
  SmartBT.history.unshift(entry);
  if (SmartBT.history.length > 200) SmartBT.history.length = 200;
}

async function loadBooktData() {
  if (SmartBT.booktData) return SmartBT.booktData;
  try {
    if (window.ResearchWorker && window.ResearchWorker.bookt) {
      SmartBT.booktData = window.ResearchWorker.bookt;
      return SmartBT.booktData;
    }
    const r = await fetch('data/research/bookt-experience.json?v=' + Date.now(), { cache: 'no-store' });
    if (r.ok) {
      SmartBT.booktData = await r.json();
      console.log('[SMART-BT] Bookt loaded · bars=' + SmartBT.booktData.bars_total + ' · samples=' + SmartBT.booktData.samples);
      return SmartBT.booktData;
    }
  } catch (e) {
    console.warn('[SMART-BT] Bookt load failed:', e);
  }
  return null;
}

function booktScoreForTf(tf) {
  const b = SmartBT.booktData;
  if (!b) return 0.5;
  let score = 0.5;
  if (b.train_report && b.train_report[tf]) {
    const r = b.train_report[tf];
    if (r.rf_test_acc != null) score = r.rf_test_acc;
    else if (r.logit_test_acc != null) score = r.logit_test_acc;
  }
  if (b.regimes && b.regimes.trend) {
    score += (b.regimes.trend.trade_pct || 0) * 0.1;
  }
  return Math.max(0, Math.min(1, score));
}

async function fetchCandles(tf, limit) {
  limit = limit || 280;
  const sym = S.symbol || 'BTCUSDT';
  const urls = [
    `https://fapi.binance.com/fapi/v1/klines?symbol=${sym}&interval=${tf}&limit=${limit}`,
    `https://data-api.binance.vision/api/v3/klines?symbol=${sym}&interval=${tf}&limit=${limit}`,
    `https://api.binance.com/api/v3/klines?symbol=${sym}&interval=${tf}&limit=${limit}`
  ];
  for (const u of urls) {
    try {
      const r = await fetch(u, { cache: 'no-store' });
      if (!r.ok) continue;
      const raw = await r.json();
      if (!Array.isArray(raw) || raw.length < 60) continue;
      return raw.map(k => ({
        time: Math.floor(k[0] / 1000),
        open: +k[1], high: +k[2], low: +k[3], close: +k[4], volume: +k[5]
      }));
    } catch (e) {}
  }
  return null;
}

function minSamplesForTf(tf) {
  if (tf === '1m') return 80;
  if (tf === '5m') return 50;
  if (tf === '15m' || tf === '30m') return 40;
  return 30;
}

function wfParams(tf) {
  if (tf === '15m') return { horizon: 1, trainSize: 100, testSize: 20, step: 10 };
  if (tf === '5m')  return { horizon: 1, trainSize: 100, testSize: 20, step: 14 };
  if (tf === '1m')  return { horizon: 1, trainSize: 90,  testSize: 20, step: 18 };
  if (tf === '30m' || tf === '1h') return { horizon: 1, trainSize: 80, testSize: 16, step: 10 };
  return { horizon: 1, trainSize: 60, testSize: 12, step: 10 };
}

async function evaluateTf(tf) {
  if (CFG.blacklistTfs.includes(tf)) return null;
  const candles = await fetchCandles(tf);
  if (!candles || candles.length < 100) return null;

  const p = wfParams(tf);
  let result = null;
  try {
    result = runWalkForward(candles, Object.assign({ tf: tf }, p));
  } catch (e) {
    console.warn('[SMART-BT] WF fail ' + tf, e);
    return null;
  }
  if (!result || !result.ok || !result.summary) return null;

  const acc = result.summary.direction_accuracy != null
    ? result.summary.direction_accuracy
    : result.summary.accuracy;
  const samples = result.summary.samples || 0;
  const strong = result.summary.direction_accuracy_strong || acc;

  if (samples < minSamplesForTf(tf)) return null;
  if (acc > CFG.maxAcc) {
    console.warn('[SMART-BT] Overfit suspected ' + tf + ' acc=' + (acc*100).toFixed(1) + '%');
    return null;
  }

  const booktScore = booktScoreForTf(tf);
  const finalScore = (acc * 0.5 + strong * 0.3 + booktScore * 0.2) *
                     Math.min(1.2, Math.sqrt(samples / 60));

  return {
    tf, acc, strong, samples,
    booktScore,
    finalScore,
    summary: result.summary,
    at: Date.now()
  };
}

function shouldPromote(tf, result) {
  const prev = SmartBT.best[tf];
  const prevAcc = prev ? prev.acc : 0;
  const prevScore = prev ? prev.finalScore : 0;

  // v1.1: کف دقت مطلق — اجازه promote به acc ضعیف نده
  const floor = (CFG.minAccByTf && CFG.minAccByTf[tf]) != null
    ? CFG.minAccByTf[tf]
    : (CFG.minAccAbsolute || 0.48);
  if (result.acc < floor) {
    return {
      promote: false,
      reason: `acc ${(result.acc*100).toFixed(1)}% < کف مطلق ${(floor*100).toFixed(0)}%`
    };
  }

  if (prevAcc > 0 && result.acc < prevAcc + CFG.minMargin) {
    return { promote: false, reason: `acc ${(result.acc*100).toFixed(1)}% < prev ${(prevAcc*100).toFixed(1)}% + ${(CFG.minMargin*100).toFixed(1)}%` };
  }
  if (prevScore > 0 && result.finalScore < prevScore + 0.005) {
    return { promote: false, reason: `score ${result.finalScore.toFixed(3)} < prev ${prevScore.toFixed(3)} + 0.005` };
  }
  return { promote: true, reason: 'better' };
}

function updateConsecutiveWins(tf, isBetter) {
  if (isBetter) {
    SmartBT.consecutiveWins[tf] = (SmartBT.consecutiveWins[tf] || 0) + 1;
  } else {
    SmartBT.consecutiveWins[tf] = 0;
  }
  return SmartBT.consecutiveWins[tf] || 0;
}

async function scanOne(tf) {
  if (SmartBT.busy) return;
  SmartBT.busy = true;
  const t0 = performance.now();
  try {
    const result = await evaluateTf(tf);
    if (!result) {
      pushHistory({ ts: Date.now(), tf, action: 'skip', reason: 'no_valid_result' });
      return;
    }

    const decision = shouldPromote(tf, result);
    const prev = SmartBT.best[tf];

    if (decision.promote) {
      const wins = updateConsecutiveWins(tf, true);
      SmartBT.consecutiveWins[tf] = wins;
      
      if (wins >= CFG.requiredWins) {
        SmartBT.best[tf] = result;
        SmartBT.stats.promotes++;
        SmartBT.consecutiveWins[tf] = 0;
        
        pushHistory({
          ts: Date.now(), tf, action: 'promote',
          acc: result.acc, score: result.finalScore,
          samples: result.samples, prevAcc: prev ? prev.acc : null
        });
        
        try {
          toast(`🚀 ${tf} · acc=${(result.acc*100).toFixed(1)}% (بهبود)`, 'ok');
          console.log(`[SMART-BT] ✅ PROMOTE ${tf} · acc=${(result.acc*100).toFixed(1)}% · wins=${wins}`);
        } catch (e) {}

        if (typeof window.onBtBestUpdated === 'function') {
          try { window.onBtBestUpdated(); } catch (e) {}
        }
      } else {
        pushHistory({
          ts: Date.now(), tf, action: 'pending', wins,
          acc: result.acc, score: result.finalScore
        });
        console.log(`[SMART-BT] ⏳ ${tf} better (win ${wins}/${CFG.requiredWins}) acc=${(result.acc*100).toFixed(1)}%`);
      }
    } else {
      updateConsecutiveWins(tf, false);
      SmartBT.stats.rejects++;
      pushHistory({
        ts: Date.now(), tf, action: 'reject',
        acc: result.acc, score: result.finalScore, reason: decision.reason
      });
    }

    SmartBT.lastEval[tf] = result;
    SmartBT.stats.lastRun = Date.now();
  } catch (e) {
    console.warn('[SMART-BT] scanOne error ' + tf, e);
  } finally {
    SmartBT.busy = false;
    SmartBT.lastEval[tf + '_ms'] = Math.round(performance.now() - t0);
  }
}

async function loop() {
  if (!SmartBT.running) return;
  const tfs = CFG.allTfs.filter(t => !CFG.blacklistTfs.includes(t));
  const tf = tfs[SmartBT.idx % tfs.length];
  SmartBT.idx++;
  if (SmartBT.idx % tfs.length === 0) {
    SmartBT.stats.rounds++;
    console.log(`[SMART-BT] ✅ دور ${SmartBT.stats.rounds} کامل شد · promotes=${SmartBT.stats.promotes} rejects=${SmartBT.stats.rejects}`);
  }
  await scanOne(tf);
  if (SmartBT.running) {
    SmartBT.timer = setTimeout(loop, CFG.scanIntervalMs);
  }
}

export async function startSmartBT() {
  if (SmartBT.running) return;
  loadState();
  await loadBooktData();
  
  SmartBT.running = true;
  SmartBT.idx = 0;
  console.log(`[SMART-BT] v1.2-local-quality started · interval=${CFG.scanIntervalMs}ms · wins=${CFG.requiredWins} · margin=${(CFG.minMargin*100).toFixed(1)}% · minAcc=${((CFG.minAccAbsolute||0.52)*100).toFixed(0)}%`);
  console.log(`[SMART-BT] 🔒 محافظت از تنزل: هرگز acc جدید < acc قبلی + ${(CFG.minMargin*100).toFixed(1)}% جایگزین نمی‌شود`);
  
  try { toast('🧠 Smart BT روشن شد', 'ok'); } catch (e) {}
  loop();
}

export function stopSmartBT() {
  SmartBT.running = false;
  if (SmartBT.timer) {
    clearTimeout(SmartBT.timer);
    SmartBT.timer = null;
  }
  saveState();
  try { toast('Smart BT متوقف شد', 'ok'); } catch (e) {}
  console.log('[SMART-BT] stopped');
}

export function toggleSmartBT() {
  if (SmartBT.running) stopSmartBT();
  else startSmartBT();
}

export function getSmartBest(tf) { return SmartBT.best[tf] || null; }
export function getAllSmartBest() { return { ...SmartBT.best }; }
export function getSmartHistory() { return SmartBT.history.slice(0, 50); }

export function getSmartStats() {
  return {
    running: SmartBT.running,
    rounds: SmartBT.stats.rounds,
    promotes: SmartBT.stats.promotes,
    rejects: SmartBT.stats.rejects,
    lastRun: SmartBT.stats.lastRun,
    best: { ...SmartBT.best },
    consecutiveWins: { ...SmartBT.consecutiveWins }
  };
}

export function compareBestWithCurrent() {
  const currentTf = S.tf;
  const currentBest = SmartBT.best[currentTf];
  let overallBest = null;
  let overallBestScore = 0;
  
  Object.keys(SmartBT.best).forEach(tf => {
    const b = SmartBT.best[tf];
    if (b && b.finalScore > overallBestScore) {
      overallBest = b;
      overallBestScore = b.finalScore;
    }
  });

  return {
    currentTf,
    currentAcc: currentBest ? currentBest.acc : null,
    overallBest: overallBest ? overallBest.tf : null,
    overallAcc: overallBest ? overallBest.acc : null,
    shouldSwitch: overallBest && overallBest.tf !== currentTf &&
                   overallBest.acc > (currentBest ? currentBest.acc : 0) + CFG.minMargin
  };
}

if (typeof window !== 'undefined') {
  window.SmartBT = SmartBT;
  window.startSmartBT = startSmartBT;
  window.stopSmartBT = stopSmartBT;
  window.toggleSmartBT = toggleSmartBT;
  window.getSmartBest = getSmartBest;
  window.getAllSmartBest = getAllSmartBest;
  window.getSmartHistory = getSmartHistory;
  window.getSmartStats = getSmartStats;
  window.compareBestWithCurrent = compareBestWithCurrent;
  
  setTimeout(() => {
    try { startSmartBT(); } catch (e) { console.warn('[SMART-BT] auto-start failed', e); }
  }, 5000);
  
  console.log('[SMART-BT] module loaded');
}

export default {
  SmartBT, startSmartBT, stopSmartBT, toggleSmartBT,
  getSmartBest, getAllSmartBest, getSmartHistory, getSmartStats,
  compareBestWithCurrent
};



================================================================================
FILE: js\lab\smart-tf.js
SIZE: 13054
SHA256: 3993DC92DD928667928D7A549543144441D2FDAAA8507F98BB668D70B6A1FEAC
================================================================================
/**
 * js/lab/smart-tf.js
 * انتخاب هوشمند بهترین تایم‌فریم + نمایش در هدر
 * 🔧 v2: ادغام StratEvo + TF_WEIGHT متعادل
 */
import { S } from '../core/state.js';
import { toast } from '../core/utils.js';

const STORAGE = 'tabdeal_smart_tf_v1';

export const SmartTF = {
  enabled: true,
  autoSwitch: false,
  userLocked: true,
  minAcc: 0.52,
  minMargin: 0.05,
  preferHigherTf: true,
  bestTf: null,
  bestAcc: 0,
  bestSource: null,
  ranks: [],
  lastSwitchAt: 0,
  switchCooldownMs: 120000
};

// 🔧 TF_WEIGHT متعادل — 15m و 30m هم‌ارز، 1h کمی بالاتر
const TF_WEIGHT = {
  '1m': 0.55, '3m': 0.65, '5m': 0.78,
  '15m': 1.12, '30m': 1.0,
  '1h': 0.98, '4h': 1.08, '1d': 1.02
};

// 🔧 MIN_SAMPLES به‌روزشده — آستانه‌ی بالاتر برای TFهای پایین
const MIN_SAMPLES = {
  '1m': 40, '3m': 30, '5m': 25,
  '15m': 20, '30m': 20, '1h': 15, '4h': 12, '1d': 10
};

function loadState() {
  try {
    const o = JSON.parse(localStorage.getItem(STORAGE) || '{}');
    if (typeof o.enabled === 'boolean') SmartTF.enabled = o.enabled;
    if (typeof o.autoSwitch === 'boolean') SmartTF.autoSwitch = o.autoSwitch;
    else SmartTF.autoSwitch = false;
    if (typeof o.userLocked === 'boolean') SmartTF.userLocked = o.userLocked;
    else SmartTF.userLocked = true;
  } catch (e) {}
}

function saveState() {
  try {
    localStorage.setItem(STORAGE, JSON.stringify({
      enabled: SmartTF.enabled,
      autoSwitch: SmartTF.autoSwitch,
      userLocked: SmartTF.userLocked
    }));
  } catch (e) {}
}

function accOf(entry) {
  if (!entry) return 0;
  let a = entry.accuracy;
  if (a == null && entry.summary) {
    a = entry.summary.direction_accuracy != null
      ? entry.summary.direction_accuracy
      : entry.summary.accuracy;
  }
  if (a == null && entry.direction_accuracy != null) a = entry.direction_accuracy;
  a = Number(a) || 0;
  if (a > 1.5) a = a / 100;
  return a;
}

function fmtPct(a) {
  if (!(a > 0)) return '—';
  const p = a <= 1 ? a * 100 : a;
  return p.toFixed(1) + '%';
}

/** 🔧 شایستگی: acc × tf_weight × sample_penalty */
function scoreEntry(tf, acc, samples) {
  const weight = TF_WEIGHT[tf] || 1;
  const minS = MIN_SAMPLES[tf] || 20;
  let score = acc * weight;
  // جریمه نمونه کم
  if (samples > 0 && samples < minS) {
    score *= 0.5 + 0.5 * (samples / minS);
  }
  // جریمه TF خیلی کوتاه با acc بالا و نمونه کم
  if ((tf === '1m' || tf === '3m') && acc > 0.62 && samples < 60) {
    score *= 0.6;
  }
  // جریمه TF کوتاه با acc پایین
  if ((tf === '1m' || tf === '3m' || tf === '5m') && acc < 0.55) {
    score *= 0.7;
  }
  return score;
}

/** جمع‌آوری دقت همه TFها — 🔧 StratEvo هم اضافه شد */
export function collectTfScores() {
  const map = {};

  // ─── منبع ۱: BTScan live ───
  try {
    const best = (window.BTScan && window.BTScan.best) || {};
    Object.keys(best).forEach(function (k) {
      const e = best[k];
      if (!e || !e.tf) return;
      const tf = e.tf;
      const a = accOf(e);
      if (!map[tf] || a > map[tf].acc) {
        map[tf] = {
          tf: tf,
          acc: a,
          source: 'bt-scan',
          samples: e.samples || (e.summary && e.summary.samples) || 0,
          booktScore: e.booktScore || 0
        };
      }
    });
  } catch (e) {}

  // ─── منبع ۲: offline summary ───
  try {
    const off = window.__offlineBtSummary;
    if (off && off.by_tf) {
      Object.keys(off.by_tf).forEach(function (tf) {
        const e = off.by_tf[tf];
        const a = Number(e.direction_accuracy_strong || e.direction_accuracy) || 0;
        if (!map[tf] || a > map[tf].acc) {
          map[tf] = {
            tf: tf,
            acc: a,
            source: 'offline',
            samples: e.n_predictions || 0
          };
        }
      });
    }
  } catch (e) {}

  // ─── 🔧 منبع ۳: StratEvo (ژنتیک) ───
  try {
    const se = window.StratEvo && window.StratEvo.best;
    if (se && typeof se === 'object') {
      Object.keys(se).forEach(function (tf) {
        const b = se[tf];
        if (!b || b.acc == null || b.acc < 0.50) return;
        const a = Number(b.acc) || 0;
        const cur = map[tf];
        // StratEvo منبع قوی‌تری است — همیشه اولویت داره
        if (!cur || a >= cur.acc - 0.005) {
          map[tf] = {
            tf: tf,
            acc: a,
            source: 'strat-evo',
            samples: b.samples || 100,
            stratEvoName: b.name || '',
            stratEvoFit: b.fitness,
            booktScore: 0
          };
        }
      });
    }
  } catch (e) {}

  // ─── رتبه‌بندی ───
  const ranks = Object.values(map)
    .filter(function (x) { return x.acc > 0; })
    .map(function (x) {
      const samples = Number(x.samples) || 0;
      const minS = MIN_SAMPLES[x.tf] || 20;
      let score = scoreEntry(x.tf, x.acc, samples);
      if (x.booktScore > 0) score = score * 0.55 + x.booktScore * 0.45;
      return Object.assign({}, x, { score: score, samples: samples, minS: minS });
    })
    .sort(function (a, b) { return b.score - a.score; });

  // ─── بایاس Worker policy.preferTf (کم‌تر از قبل) ───
  try {
    const pol = (window.getResearchPolicy && window.getResearchPolicy()) || window.__rwPolicy || {};
    const pref = pol.preferTf;
    if (pref) {
      ranks.forEach(function (r) {
        if (r.tf === pref) {
          r.score = (r.score || 0) * 1.08 + 0.01;  // 🔧 1.12 → 1.08
          r.workerPref = true;
        }
      });
      ranks.sort(function (a, b) { return b.score - a.score; });
    }
  } catch (e) {}

  SmartTF.ranks = ranks;
  if (ranks.length) {
    SmartTF.bestTf = ranks[0].tf;
    SmartTF.bestAcc = ranks[0].acc;
    SmartTF.bestSource = ranks[0].source;
  } else {
    SmartTF.bestTf = null;
    SmartTF.bestAcc = 0;
    SmartTF.bestSource = null;
  }
  return ranks;
}

export function getBestTf() {
  collectTfScores();
  return {
    tf: SmartTF.bestTf,
    acc: SmartTF.bestAcc,
    source: SmartTF.bestSource,
    ranks: SmartTF.ranks
  };
}

export function updateSmartTfBadge() {
  const el = document.getElementById('smartTfBadge');
  if (!el) return;
  const info = getBestTf();
  const tf = info.tf;
  const acc = info.acc;
  const ranks = info.ranks || [];
  const cur = S.tf || '—';

  if (!tf) {
    el.innerHTML = '<span class="stf-lab">بهترین TF</span><span class="stf-val">—</span>';
    el.title = 'هنوز داده بک‌تست کافی نیست · BT SCAN را روشن کن';
    el.classList.remove('good', 'mid', 'bad', 'active');
    return;
  }

  const good = acc >= 0.60;
  const mid = acc >= 0.52;
  el.classList.remove('good', 'mid', 'bad', 'active');
  el.classList.add(good ? 'good' : mid ? 'mid' : 'bad');
  if (SmartTF.enabled && cur === tf) el.classList.add('active');

  el.innerHTML =
    '<span class="stf-lab">بهترین TF</span>' +
    '<span class="stf-val">' + tf + ' · ' + fmtPct(acc) + '</span>';

  const top = ranks.slice(0, 5).map(function (r) {
    const src = r.source === 'strat-evo' ? '🧬' : r.source === 'bt-scan' ? '📊' : '📁';
    return src + ' ' + r.tf + ' ' + fmtPct(r.acc);
  }).join(' | ');
  el.title = (SmartTF.enabled ? 'هوشمند روشن' : 'هوشمند خاموش') +
    ' · فعلی: ' + cur +
    '\nمنبع بهترین: ' + (info.source || '—') +
    '\nرتبه: ' + top +
    '\nکلیک: سوئیچ به بهترین · راست‌کلیک: روشن/خاموش';
}

export function isCurrentTfAcceptable() {
  if (!SmartTF.enabled) return { ok: true, reason: 'smart_off' };
  const info = getBestTf();
  const tf = info.tf;
  const acc = info.acc;
  const cur = S.tf;
  if (!tf) return { ok: true, reason: 'no_data' };
  const curEntry = SmartTF.ranks.find(function (r) { return r.tf === cur; });
  const curAcc = curEntry ? curEntry.acc : 0;

  if (acc >= SmartTF.minAcc && acc - curAcc >= SmartTF.minMargin && cur !== tf) {
    return { ok: false, reason: 'better_exists', bestTf: tf, bestAcc: acc, curAcc: curAcc };
  }
  if (curAcc > 0 && curAcc < 0.48 && acc >= SmartTF.minAcc) {
    return { ok: false, reason: 'current_weak', bestTf: tf, bestAcc: acc, curAcc: curAcc };
  }
  return { ok: true, reason: 'ok', bestTf: tf, bestAcc: acc, curAcc: curAcc };
}

export function switchToBestTf(force) {
  if (!force && (SmartTF.userLocked || !SmartTF.autoSwitch)) {
    const info0 = getBestTf();
    if (info0.tf) toast('پیشنهاد TF: ' + info0.tf + ' · ' + fmtPct(info0.acc) + ' (خودکار خاموش)', 'ok');
    return false;
  }
  const info = getBestTf();
  let tf = info.tf;
  let acc = info.acc;
  const ranks = info.ranks || [];

  if (!tf) {
    toast('هنوز بهترین TF مشخص نیست', 'er');
    return false;
  }

  if (!force && (tf === '1m' || tf === '3m' || tf === '5m')) {
    const alt = ranks.find(function (r) {
      return ['15m', '30m', '1h', '4h'].indexOf(r.tf) >= 0 &&
        r.acc >= 0.52 && (acc - r.acc) < 0.12;
    });
    if (alt) {
      console.log('[SMART-TF] prefer higher TF', tf, '→', alt.tf);
      tf = alt.tf;
      acc = alt.acc;
    }
  }

  // اگر الان 15m هستیم و اختلاف دقت کم است، نپر
  if (S.tf === '15m' && tf !== '15m' && (acc - (info.ranks.find(function(r){return r.tf==='15m'})||{}).acc || 0) < 0.04) {
    toast('15m حفظ شد (اختلاف کم با ' + tf + ')', 'ok');
    updateSmartTfBadge();
    return true;
  }
  if (S.tf === tf) {
    toast('روی TF مناسب هستی: ' + tf, 'ok');
    updateSmartTfBadge();
    return true;
  }

  if (!force && Date.now() - SmartTF.lastSwitchAt < SmartTF.switchCooldownMs) {
    return false;
  }

  try {
    if (typeof window.setTF === 'function') {
      window.setTF(tf);
      SmartTF.lastSwitchAt = Date.now();
      SmartTF.userLocked = true;
      saveState();
      toast('TF → ' + tf + ' · ' + fmtPct(acc), 'ok');
      console.log('[SMART-TF] switch →', tf, acc);
      updateSmartTfBadge();
      return true;
    }
  } catch (e) {
    console.warn('[SMART-TF]', e);
  }
  return false;
}

export function maybeAutoSwitch() {
  if (SmartTF.userLocked || !SmartTF.autoSwitch || !SmartTF.enabled) return;
  const gate = isCurrentTfAcceptable();
  if (!gate.ok && gate.bestTf) {
    switchToBestTf(false);
  }
}

export function lockUserTf() {
  SmartTF.userLocked = true;
  SmartTF.autoSwitch = false;
  saveState();
}

export function toggleSmartTf() {
  if (SmartTF.enabled && !SmartTF.autoSwitch) {
    SmartTF.autoSwitch = true;
    SmartTF.userLocked = false;
    toast('سوییچ خودکار TF روشن شد (می‌تواند TF را عوض کند)', 'ok');
  } else if (SmartTF.enabled && SmartTF.autoSwitch) {
    SmartTF.enabled = false;
    SmartTF.autoSwitch = false;
    SmartTF.userLocked = true;
    toast('TF هوشمند خاموش', 'ok');
  } else {
    SmartTF.enabled = true;
    SmartTF.autoSwitch = false;
    SmartTF.userLocked = true;
    toast('نمایش بهترین TF · سوییچ خودکار خاموش', 'ok');
  }
  saveState();
  updateSmartTfBadge();
}

export function onBtBestUpdated() {
  updateSmartTfBadge();
  maybeAutoSwitch();
}

export function initSmartTf() {
  loadState();
  if (localStorage.getItem('tabdeal_tf_lock_v1') !== 'auto') {
    SmartTF.autoSwitch = false;
    SmartTF.userLocked = true;
    saveState();
  }
  fetch('data/backtest_results/summary.json')
    .then(function (r) { return r.ok ? r.json() : null; })
    .then(function (j) {
      if (j) {
        window.__offlineBtSummary = j;
        updateSmartTfBadge();
      }
    })
    .catch(function () {});

  setTimeout(function () {
    updateSmartTfBadge();
    maybeAutoSwitch();
  }, 2500);

  // 🔧 هر ۶۰ ثانیه (قبلاً ۹۰) — تا StratEvo سریع‌تر منعکس بشه
  setInterval(function () {
    updateSmartTfBadge();
    maybeAutoSwitch();
  }, 60000);

  setTimeout(function () {
    const el = document.getElementById('smartTfBadge');
    if (!el) return;
    el.onclick = function (e) {
      e.preventDefault();
      switchToBestTf(true);
    };
    el.oncontextmenu = function (e) {
      e.preventDefault();
      toggleSmartTf();
    };
  }, 800);

  // 🔧 گوش دادن به آپدیت StratEvo
  try {
    if (typeof window.addEventListener === 'function') {
      window.addEventListener('STRAT_EVO_UPDATE', function() {
        updateSmartTfBadge();
      });
    }
  } catch (e) {}

  console.log('[SMART-TF] ready · v2 (StratEvo integrated)');
}

Object.assign(window, {
  SmartTF: SmartTF,
  getBestTf: getBestTf,
  updateSmartTfBadge: updateSmartTfBadge,
  switchToBestTf: switchToBestTf,
  toggleSmartTf: toggleSmartTf,
  isCurrentTfAcceptable: isCurrentTfAcceptable,
  onBtBestUpdated: onBtBestUpdated,
  initSmartTf: initSmartTf,
  lockUserTf: lockUserTf
});

export default SmartTF;


================================================================================
FILE: js\lab\strategy-evolver.js
SIZE: 22969
SHA256: 1DEC78C6893FE767753841A801A5C09A4CBA821BCC701727AFDB3CCA03A8CFC0
================================================================================
/**
 * strategy-evolver.js · v3.1
 * 🔧 v3:
 *   - GAP_MS از 42000 به 1000 (42× سریع‌تر)
 *   - POP_SIZE از 10 به 20 (تنوع بیشتر)
 *   - trainSize/testSize/step نصف شده (ارزیابی سریع‌تر)
 *   - 🆕 محافظت از افت دقت: اگه acc جدید < acc قبلی، جایگزین نکن
 *   - 🆕 ذخیره‌ی تاریخچه‌ی promote/reject برای دیباگ
 * 🛠️ v3.1 (Refinement):
 *   - POP_SIZE از 6 → 12 (رفع local min)
 *   - GAP_MS از 15000 → 10000 (چرخه‌ی سریع‌تر)
 *   - eliteCount=2 + crossoverRate=0.7 (elite retention)
 *   - evaluate: trainSize=40, testSize=10, step=8 (کمی بزرگ‌تر برای نویز کمتر)
 *   - mutationRate implicit بالاتر (احتمال‌های mutate)
 */
import { S } from '../core/state.js';
import { toast } from '../core/utils.js';
import { runWalkForward } from './lab-walkforward.js';

const STORAGE = 'tabdeal_strat_best_v2';
const POP_KEY = 'tabdeal_strat_pop_v2';
const HISTORY_KEY = 'tabdeal_strat_history_v1';

const ALL_TFS = ['15m', '30m', '1h', '5m', '4h', '3m', '1d', '1m'];
const GAP_MS = (typeof window !== "undefined" && window.__TABDEAL_PERF && window.__TABDEAL_PERF.GAP_MS) || 10000;
const GAP_HIDDEN_MS = (typeof window !== "undefined" && window.__TABDEAL_PERF && window.__TABDEAL_PERF.GAP_HIDDEN_MS) || 60000;
const GAP_AFTER_PROMOTE_MS = 8000;
const POP_SIZE = (typeof window !== "undefined" && window.__TABDEAL_PERF && window.__TABDEAL_PERF.POP_SIZE) || 12;
const ELITE_COUNT = 2;
const CROSSOVER_RATE = 0.7;
const MIN_IMPROVEMENT = 0.001; // 0.5% بهبود حداقل

export const StratEvo = {
  running: false,
  timer: null,
  busy: false,
  tfIdx: 0,
  lastMsg: '',
  best: {},
  pop: {},
  gen: 0,
  promotes: 0,
  rejects: 0,
  lastEvalMs: 0
};

function rnd(a, b) { return a + Math.random() * (b - a); }
function ri(a, b) { return a + Math.floor(Math.random() * (b - a + 1)); }
function pick(arr) { return arr[Math.floor(Math.random() * arr.length)]; }

function makeIndividual(partial) {
  partial = partial || {};
  return {
    id: partial.id || ('g' + Date.now().toString(36) + ri(10, 99)),
    name: partial.name || '',
    minScore: partial.minScore != null ? partial.minScore : +rnd(0.22, 0.48).toFixed(3),
    onlyStrong: partial.onlyStrong != null ? partial.onlyStrong : Math.random() < 0.35,
    volW: partial.volW != null ? partial.volW : +rnd(0.85, 1.35).toFixed(3),
    momW: partial.momW != null ? partial.momW : +rnd(0.7, 1.3).toFixed(3),
    trendW: partial.trendW != null ? partial.trendW : +rnd(0.7, 1.3).toFixed(3),
    horizon: partial.horizon != null ? partial.horizon : pick([1, 1, 1, 2]),
    trainSize: partial.trainSize != null ? partial.trainSize : ri(50, 100),
    testSize: partial.testSize != null ? partial.testSize : ri(10, 20),
    rrBias: partial.rrBias != null ? partial.rrBias : +rnd(1.5, 2.8).toFixed(2),
    acc: partial.acc != null ? partial.acc : null,
    samples: partial.samples != null ? partial.samples : 0,
    fitness: partial.fitness != null ? partial.fitness : -1,
    isElite: !!partial.isElite,
    at: partial.at || 0
  };
}

function labelOf(ind) {
  if (ind.name) return ind.name;
  const bits = [];
  if (ind.onlyStrong) bits.push('STRONG');
  if (ind.minScore >= 0.4) bits.push('سخت');
  else if (ind.minScore <= 0.28) bits.push('آزاد');
  else bits.push('میانه');
  if (ind.volW >= 1.15) bits.push('حجم↑');
  if (ind.trendW >= 1.15) bits.push('روند↑');
  if (ind.momW >= 1.15) bits.push('موم↑');
  if (ind.horizon > 1) bits.push('H' + ind.horizon);
  return bits.join('+') || 'ژن';
}

function seedPop(tf) {
  const base = [
    makeIndividual({ name: 'کلاسیک', minScore: 0.28, onlyStrong: false, volW: 1, momW: 1, trendW: 1, trainSize: 60, testSize: 14 }),
    makeIndividual({ name: 'سخت‌گیر', minScore: 0.40, onlyStrong: false, volW: 1, momW: 1.05, trendW: 1.1, trainSize: 70, testSize: 12 }),
    makeIndividual({ name: 'فقط-STRONG', minScore: 0.33, onlyStrong: true, volW: 1.05, momW: 1, trendW: 1.1, trainSize: 65, testSize: 14 }),
    makeIndividual({ name: 'حجم‌محور', minScore: 0.30, onlyStrong: false, volW: 1.28, momW: 0.9, trendW: 1, trainSize: 55, testSize: 16 }),
    makeIndividual({ name: 'روندمحور', minScore: 0.32, onlyStrong: false, volW: 0.95, momW: 1.0, trendW: 1.3, trainSize: 80, testSize: 12 }),
    makeIndividual({ name: 'مومنتوم', minScore: 0.30, onlyStrong: false, volW: 1.05, momW: 1.3, trendW: 0.9, trainSize: 50, testSize: 16 }),
    makeIndividual({ name: 'متعادل-۱', minScore: 0.35, onlyStrong: true, volW: 1.1, momW: 1.1, trendW: 1.1, trainSize: 65, testSize: 14 }),
    makeIndividual({ name: 'متعادل-۲', minScore: 0.30, onlyStrong: false, volW: 1.15, momW: 1.15, trendW: 0.95, trainSize: 60, testSize: 15 })
  ];
  while (base.length < POP_SIZE) base.push(makeIndividual({}));
  if (tf === '1m' || tf === '3m') {
    base.forEach(function (ind) {
      ind.minScore = Math.max(ind.minScore, 0.34);
      ind.onlyStrong = true;
    });
  }
  return base.slice(0, POP_SIZE);
}

function loadAll() {
  try {
    const b = JSON.parse(localStorage.getItem(STORAGE) || '{}');
    if (b && typeof b === 'object') StratEvo.best = b;
  } catch (e) {}
  try {
    const p = JSON.parse(localStorage.getItem(POP_KEY) || '{}');
    if (p && typeof p === 'object') StratEvo.pop = p;
  } catch (e) {}
}

function saveAll() {
  try {
    localStorage.setItem(STORAGE, JSON.stringify(StratEvo.best));
    localStorage.setItem(POP_KEY, JSON.stringify(StratEvo.pop));
  } catch (e) {}
}

function saveHistory(tf, entry, decision, reason) {
  try {
    const hist = JSON.parse(localStorage.getItem(HISTORY_KEY) || '[]');
    hist.unshift({
      ts: Date.now(),
      tf,
      decision,
      reason,
      acc: entry.acc,
      samples: entry.samples,
      fitness: entry.fitness,
      minScore: entry.minScore,
      onlyStrong: entry.onlyStrong,
      volW: entry.volW,
      momW: entry.momW,
      trendW: entry.trendW,
      gen: StratEvo.gen
    });
    if (hist.length > 200) hist.length = 200;
    localStorage.setItem(HISTORY_KEY, JSON.stringify(hist));
  } catch (e) {}
}

function ensurePop(tf) {
  if (!StratEvo.pop[tf] || !StratEvo.pop[tf].length) {
    StratEvo.pop[tf] = seedPop(tf);
  }
  return StratEvo.pop[tf];
}

function fitness(acc, samples, tf) {
  if (acc == null || !isFinite(acc)) return -1;
  const minS = (tf === '1m') ? 40 : (tf === '3m') ? 30 : (tf === '5m') ? 25 : (tf === '15m' || tf === '30m') ? 20 : 15;
  if (samples < minS) return -1;
  if (acc >= 0.78) return -1;
  if (acc >= 0.72 && samples < 60) return -1;
  if (acc >= 0.68 && samples < 40) return -1;
  if (acc >= 0.64 && samples < 30) return -1;
  let f = acc * Math.min(1.15, Math.sqrt(samples / (minS * 1.5)));
  if (tf === '1m') f *= 0.80;
  else if (tf === '3m') f *= 0.86;
  else if (tf === '5m') f *= 0.92;
  else if (tf === '15m') f *= 1.02;
  else if (tf === '30m') f *= 1.04;
  else if (tf === '1h') f *= 1.05;
  return f;
}

function mutate(parent) {
  const c = makeIndividual(parent);
  c.id = 'm' + Date.now().toString(36) + ri(10, 99);
  c.name = '';
  c.acc = null;
  c.fitness = -1;
  c.isElite = false;
  const p = Math.random();
  if (p < 0.2) c.minScore = +Math.max(0.18, Math.min(0.52, c.minScore + rnd(-0.06, 0.06))).toFixed(3);
  if (p < 0.35) c.onlyStrong = Math.random() < 0.5 ? c.onlyStrong : !c.onlyStrong;
  if (p < 0.5) c.volW = +Math.max(0.7, Math.min(1.45, c.volW + rnd(-0.12, 0.12))).toFixed(3);
  if (p < 0.65) c.momW = +Math.max(0.6, Math.min(1.45, c.momW + rnd(-0.12, 0.12))).toFixed(3);
  if (p < 0.8) c.trendW = +Math.max(0.6, Math.min(1.45, c.trendW + rnd(-0.12, 0.12))).toFixed(3);
  if (Math.random() < 0.25) c.horizon = pick([1, 1, 2]);
  if (Math.random() < 0.3) c.trainSize = ri(48, 110);
  if (Math.random() < 0.3) c.testSize = ri(10, 22);
  if (Math.random() < 0.2) c.rrBias = +rnd(1.4, 3.0).toFixed(2);
  return c;
}

function crossover(a, b) {
  if (Math.random() > CROSSOVER_RATE) return makeIndividual(a);
  return makeIndividual({
    minScore: Math.random() < 0.5 ? a.minScore : b.minScore,
    onlyStrong: Math.random() < 0.5 ? a.onlyStrong : b.onlyStrong,
    volW: +((a.volW + b.volW) / 2 + rnd(-0.05, 0.05)).toFixed(3),
    momW: Math.random() < 0.5 ? a.momW : b.momW,
    trendW: Math.random() < 0.5 ? a.trendW : b.trendW,
    horizon: Math.random() < 0.5 ? a.horizon : b.horizon,
    trainSize: Math.round((a.trainSize + b.trainSize) / 2),
    testSize: Math.round((a.testSize + b.testSize) / 2),
    rrBias: +((a.rrBias + b.rrBias) / 2).toFixed(2)
  });
}

function fmtPct(x) {
  if (x == null || !isFinite(x)) return '—';
  return (x * 100).toFixed(1) + '%';
}

async function fetchCandles(tf) {
  if (S.candles && S.tf === tf && S.candles.length >= 80) return S.candles;
  try {
    const url = 'https://fapi.binance.com/fapi/v1/klines?symbol=' +
      encodeURIComponent(S.symbol || 'BTCUSDT') +
      '&interval=' + encodeURIComponent(tf) + '&limit=220';
    const r = await fetch(url);
    if (!r.ok) return null;
    const raw = await r.json();
    return raw.map(function (k) {
      return {
        t: k[0] / 1000, o: +k[1], h: +k[2], l: +k[3], c: +k[4], close: +k[4],
        v: +k[5], volume: +k[5]
      };
    });
  } catch (e) {
    return null;
  }
}

async function evaluate(tf, ind) {
  const candles = await fetchCandles(tf);
  if (!candles || candles.length < 80) return null;

  const prev = window.__stratEvoParams;
  window.__stratEvoParams = {
    minScore: ind.minScore,
    onlyStrong: ind.onlyStrong,
    volW: ind.volW,
    momW: ind.momW,
    trendW: ind.trendW,
    id: ind.id
  };

  let result = null;
  const t0 = performance.now();
  try {
    // 🛠️ v3.1: trainSize/testSize/step کمی بزرگ‌تر برای نویز کمتر
    result = runWalkForward(candles, {
      horizon: ind.horizon || 1,
      trainSize: 40,
      testSize: 10,
      step: 8,
      tf: tf
    });
  } catch (e) {
    console.warn('[STRAT-EVO] WF', e);
  }
  StratEvo.lastEvalMs = Math.round(performance.now() - t0);
  window.__stratEvoParams = prev;

  if (!result || !result.ok || !result.summary) return null;
  const acc = result.summary.direction_accuracy != null
    ? result.summary.direction_accuracy : result.summary.accuracy;
  const samples = result.summary.samples || 0;
  const fit = fitness(acc, samples, tf);
  ind.acc = acc;
  ind.samples = samples;
  ind.fitness = fit;
  ind.at = Date.now();
  ind.name = labelOf(ind);
  ind.evalMs = StratEvo.lastEvalMs;
  return ind;
}

function announce(tf, entry, prevAcc) {
  const msg = tf + ' · «' + entry.name + '» · ' + fmtPct(entry.acc) +
    (prevAcc != null ? ' (قبلی ' + fmtPct(prevAcc) + ')' : '') +
    ' · gen ' + StratEvo.gen;
  StratEvo.lastMsg = msg;
  try { toast('🧬 ' + msg, 'ok'); } catch (e) {}
  console.log('[STRAT-EVO]', msg, entry);

  let bar = document.getElementById('stratEvoBanner');
  if (!bar) {
    bar = document.createElement('div');
    bar.id = 'stratEvoBanner';
    bar.style.cssText = 'position:fixed;top:52px;left:50%;transform:translateX(-50%);z-index:9999;' +
      'background:#1a3a2a;color:#9fdfb0;border:1px solid #3d8b5f;padding:8px 16px;border-radius:10px;' +
      'font-size:12px;font-weight:700;box-shadow:0 4px 20px rgba(0,0,0,.4);max-width:92%;text-align:center';
    document.body.appendChild(bar);
  }
  bar.textContent = '🧬 ' + msg;
  bar.style.display = 'block';
  clearTimeout(bar._hide);
  bar._hide = setTimeout(function () { bar.style.display = 'none'; }, 14000);

  const el = document.getElementById('stratEvoBadge');
  if (el) {
    el.textContent = tf + ' · ' + entry.name + ' · ' + fmtPct(entry.acc);
    el.title = msg;
    el.style.display = '';
  }
}

function promoteIfBetter(tf, ind) {
  if (!ind || ind.fitness < 0) {
    saveHistory(tf, ind || {}, 'reject', 'fitness<0');
    return false;
  }

  const prev = StratEvo.best[tf];
  const prevAcc = prev && prev.acc != null ? prev.acc : null;
  const prevFit = prev && prev.fitness != null ? prev.fitness : null;

  if (ind.acc >= 0.80) {
    saveHistory(tf, ind, 'reject', 'acc>=0.80 (overfit)');
    StratEvo.rejects++;
    return false;
  }
  if (ind.acc >= 0.72 && ind.samples < 50) {
    saveHistory(tf, ind, 'reject', 'acc>=0.72 samples<50');
    StratEvo.rejects++;
    return false;
  }

  if (prev && prevAcc != null) {
    if (ind.acc < prevAcc + MIN_IMPROVEMENT) {
      saveHistory(tf, ind, 'reject',
        'acc ' + fmtPct(ind.acc) + ' < قبلی ' + fmtPct(prevAcc) + ' + ' + (MIN_IMPROVEMENT * 100).toFixed(1) + '%');
      StratEvo.rejects++;
      return false;
    }
    if (prevFit != null && ind.fitness < prevFit + 0.003) {
      saveHistory(tf, ind, 'reject',
        'fitness ' + ind.fitness.toFixed(3) + ' < قبلی ' + prevFit.toFixed(3) + ' + 0.003');
      StratEvo.rejects++;
      return false;
    }
  }

  StratEvo.best[tf] = Object.assign({}, ind, { tf: tf });
  try {
    if (typeof window.applyBestGenomeToLab === 'function') {
      window.applyBestGenomeToLab(tf, StratEvo.best[tf]);
    }
  } catch (eBr) {}
  StratEvo.promotes++;
  saveAll();
  saveHistory(tf, ind, 'promote', 'better');
  announce(tf, StratEvo.best[tf], prevAcc);

  try {
    const pol = (window.getResearchPolicy && window.getResearchPolicy()) || window.__rwPolicy || {};
    if (ind.acc >= 0.55 && (tf === '15m' || tf === '30m' || tf === '1h' || tf === '4h' || !pol.preferTf)) {
      pol.preferTf = tf;
    }
    if (ind.onlyStrong) pol.onlyStrongBias = Math.max(pol.onlyStrongBias || 0, 0.55);
    if (ind.minScore > 0.34) pol.minScoreBoost = Math.max(pol.minScoreBoost || 0, +(ind.minScore - 0.28).toFixed(3));
    if (ind.volW > 1.1) pol.volumeWeight = ind.volW;
    window.__rwPolicy = pol;
    localStorage.setItem('tabdeal_rw_policy_v1', JSON.stringify(pol));
  } catch (e) {}

  return true;
}

async function tickOnce() {
  if (StratEvo.busy) return;
  if (typeof document !== 'undefined' && document.hidden) return;
  StratEvo.busy = true;
  try {
    const tf = ALL_TFS[StratEvo.tfIdx % ALL_TFS.length];
    StratEvo.tfIdx++;
    const pop = ensurePop(tf);

    const evaluated = pop.filter(function (x) { return x.fitness >= 0 && !x.isElite; });
    const uneval = pop.filter(function (x) { return x.fitness < 0; });
    const elites = pop.filter(function (x) { return x.isElite; });

    let candidate;
    const r = Math.random();

    if (uneval.length && r < 0.30) {
      candidate = uneval[0];
    } else if (evaluated.length >= 2 && r < 0.60) {
      evaluated.sort(function (a, b) { return b.fitness - a.fitness; });
      candidate = crossover(evaluated[0], evaluated[1]);
    } else if (evaluated.length && r < 0.90) {
      evaluated.sort(function (a, b) { return b.fitness - a.fitness; });
      candidate = mutate(evaluated[0]);
    } else {
      candidate = makeIndividual({});
    }

    const done = await evaluate(tf, candidate);
    if (!done) return;

    // 🛠️ elite retention: نگه‌داشتن ELITE_COUNT بهترین
    const combined = [...elites, ...evaluated, ...uneval, done];
    combined.sort(function (a, b) { return (b.fitness || -1) - (a.fitness || -1); });

    const top = combined.slice(0, POP_SIZE);
    const newElites = top.slice(0, ELITE_COUNT).map(function (x) {
      return Object.assign({}, x, { isElite: true });
    });
    const rest = top.slice(ELITE_COUNT).map(function (x) {
      return Object.assign({}, x, { isElite: false });
    });
    StratEvo.pop[tf] = [...newElites, ...rest];
    StratEvo.gen++;
    promoteIfBetter(tf, done);
    saveAll();

    if (StratEvo.gen % 50 === 0) {
      console.log('[STRAT-EVO] 📊 gen=' + StratEvo.gen +
        ' · promotes=' + StratEvo.promotes +
        ' · rejects=' + StratEvo.rejects +
        ' · lastEvalMs=' + StratEvo.lastEvalMs + 'ms' +
        ' · pop=' + StratEvo.pop[tf].length);
    }
  } catch (e) {
    console.warn('[STRAT-EVO]', e);
  } finally {
    StratEvo.busy = false;
  }
}

async function tickBrainOffload() {
  // کار سنگین روی Brain پایتون (ویندوز) — مرورگر فقط نتیجه را اعمال می‌کند
  if (StratEvo.busy) return false;
  StratEvo.busy = true;
  try {
    const fn = (typeof window.fetchBrainStratEvo === 'function')
      ? window.fetchBrainStratEvo
      : null;
    if (!fn) return false;
    const sym = (S && S.symbol) || 'BTCUSDT';
    const data = await fn(sym, 8, 12);
    if (!data || !data.ok) return false;
    const bestMap = data.best || data.results || {};
    let applied = 0;
    Object.keys(bestMap).forEach(function (tf) {
      const g = bestMap[tf];
      if (!g) return;
      const acc = g.accuracy != null ? g.accuracy : (g.acc != null ? g.acc : g.score);
      if (acc == null || !isFinite(+acc)) return;
      const ind = {
        name: g.name || ('brain-' + tf),
        minScore: g.minScore,
        onlyStrong: g.onlyStrong,
        volW: g.volW,
        momW: g.momW,
        trendW: g.trendW,
        acc: +acc > 1 ? +acc / 100 : +acc,
        samples: g.n || g.samples || 0,
        fitness: g.score != null ? g.score : +acc,
        source: 'brain',
        tf: tf,
        at: Date.now()
      };
      const prev = StratEvo.best[tf];
      const prevAcc = prev && prev.acc != null ? prev.acc : null;
      if (prevAcc != null && ind.acc < prevAcc + MIN_IMPROVEMENT) {
        StratEvo.rejects++;
        return;
      }
      if (ind.acc >= 0.80) return; // overfit guard
      StratEvo.best[tf] = ind;
      StratEvo.promotes++;
      applied++;
      try {
        if (typeof window.applyBestGenomeToLab === 'function') {
          window.applyBestGenomeToLab(tf, ind);
        }
      } catch (eA) {}
    });
    saveAll();
    StratEvo.gen++;
    StratEvo.lastMsg = 'brain-offload · applied=' + applied;
    console.log('[STRAT-EVO] 🧠 brain-offload · applied=', applied, 'gen=', StratEvo.gen);
    return applied > 0 || data.ok;
  } catch (e) {
    console.warn('[STRAT-EVO] brain-offload fail → fallback local', e && e.message);
    return false;
  } finally {
    StratEvo.busy = false;
  }
}

export function startStratEvo() {
  loadAll();
  if (StratEvo.running) return;
  StratEvo.running = true;
  const loop = async function () {
    if (!StratEvo.running) return;
    const before = StratEvo.lastMsg;
    // اول پایتون؛ اگر Brain پایین بود همان مسیر محلی سبک
    let usedBrain = false;
    try { usedBrain = await tickBrainOffload(); } catch (e0) { usedBrain = false; }
    if (!usedBrain) await tickOnce();
    let gap = usedBrain ? Math.max(GAP_MS, 35000) : GAP_MS;
    if (typeof document !== 'undefined' && document.hidden) gap = Math.max(GAP_HIDDEN_MS, 90000);
    else if (StratEvo.lastMsg && StratEvo.lastMsg !== before) gap = GAP_AFTER_PROMOTE_MS;
    try {
      if (S.tf && ALL_TFS.indexOf(S.tf) >= 0 && StratEvo.tfIdx % 3 === 0) {
        StratEvo.tfIdx = ALL_TFS.indexOf(S.tf);
      }
    } catch (e) {}
    StratEvo.timer = setTimeout(loop, gap);
  };
  StratEvo.timer = setTimeout(loop, 4000);
  console.log('[STRAT-EVO] v3.1 GENETIC FAST · TFs=', ALL_TFS.join(','),
    'pop=', POP_SIZE, '· elite=', ELITE_COUNT, '· GAP=' + GAP_MS + 'ms');
  console.log('[STRAT-EVO] 🔒 محافظت از افت دقت: هرگز acc جدید < acc قبلی + ' + (MIN_IMPROVEMENT * 100).toFixed(1) + '% جایگزین نمی‌شود');
  setTimeout(function () {
    const el = document.getElementById('stratEvoBadge');
    if (!el) return;
    el.style.display = 'inline-block';
    el.onclick = function () {
      const all = getAllBestStrats();
      const keys = Object.keys(all);
      if (!keys.length) {
        toast('هنوز استراتژی برتری کشف نشده — صبر کن', 'ok');
        return;
      }
      const lines = keys.map(function (k) {
        const e = all[k];
        return k + ' · ' + (e.name || '') + ' · ' + fmtPct(e.acc);
      });
      toast('🧬 ' + lines.slice(0, 4).join(' | '), 'ok');
      console.log('[STRAT-EVO] best', all);
    };
  }, 1500);
}

export function stopStratEvo() {
  StratEvo.running = false;
  if (StratEvo.timer) clearTimeout(StratEvo.timer);
  StratEvo.timer = null;
}

export function getBestStrat(tf) {
  loadAll();
  return StratEvo.best[tf] || null;
}

export function getAllBestStrats() {
  loadAll();
  return Object.assign({}, StratEvo.best);
}

export function getStratPopulation(tf) {
  loadAll();
  return (StratEvo.pop && StratEvo.pop[tf]) || [];
}

export function getStratHistory() {
  try {
    return JSON.parse(localStorage.getItem(HISTORY_KEY) || '[]');
  } catch (e) { return []; }
}

export function getStratStats() {
  return {
    gen: StratEvo.gen,
    promotes: StratEvo.promotes,
    rejects: StratEvo.rejects,
    lastEvalMs: StratEvo.lastEvalMs,
    best: getAllBestStrats()
  };
}

try {
  window.StratEvo = StratEvo;
  window.startStratEvo = startStratEvo;
  window.stopStratEvo = stopStratEvo;
  window.getBestStrat = getBestStrat;
  window.getAllBestStrats = getAllBestStrats;
  window.getStratPopulation = getStratPopulation;
  window.getStratHistory = getStratHistory;
  window.getStratStats = getStratStats;
} catch (e) {}

export function applyActiveStrategy(tf) {
  tf = tf || (typeof S !== 'undefined' && S.tf) || '15m';
  loadAll();
  const best = StratEvo.best[tf];
  if (!best || best.acc == null || best.acc < 0.50) {
    const order = ['15m', '30m', '1h', '5m', '4h', '3m', '1d', '1m'];
    let fallback = null;
    let fallbackTf = null;
    for (let i = 0; i < order.length; i++) {
      const b = StratEvo.best[order[i]];
      if (b && b.acc != null && b.acc >= 0.52) {
        fallback = b;
        fallbackTf = order[i];
        break;
      }
    }
    if (!fallback) {
      window.__stratEvoParams = null;
      window.__stratEvoActive = null;
      return null;
    }
    window.__stratEvoParams = {
      minScore: fallback.minScore,
      onlyStrong: !!fallback.onlyStrong,
      volW: fallback.volW,
      momW: fallback.momW,
      trendW: fallback.trendW,
      rrBias: fallback.rrBias,
      horizon: fallback.horizon,
      id: fallback.id,
      tf: fallbackTf,
      acc: fallback.acc,
      name: fallback.name,
      active: true,
      source: 'fallback:' + fallbackTf
    };
    window.__stratEvoActive = window.__stratEvoParams;
    return window.__stratEvoParams;
  }
  window.__stratEvoParams = {
    minScore: best.minScore,
    onlyStrong: !!best.onlyStrong,
    volW: best.volW,
    momW: best.momW,
    trendW: best.trendW,
    rrBias: best.rrBias,
    horizon: best.horizon,
    id: best.id,
    tf: tf,
    acc: best.acc,
    name: best.name,
    samples: best.samples,
    active: true,
    source: 'best:' + tf
  };
  window.__stratEvoActive = window.__stratEvoParams;
  return window.__stratEvoParams;
}

try {
  window.StratEvo = StratEvo;
  window.applyActiveStrategy = applyActiveStrategy;
} catch (e) {}


================================================================================
FILE: js\lab\strat-evo-bridge.js
SIZE: 3906
SHA256: 7145654DAFE43F83753278C6D1A4AFB1247681C9E9811947098108C9121E92C4
================================================================================
/**
 * strat-evo-bridge.js
 * اتصال نرم بهترین ژنوم StratEvo هر TF → وزن Lab همان TF
 * سبک · بدون ریست تستر · بدون کار سنگین در UI thread بیش از حد
 */
import { S } from '../core/state.js';

const APPLY_KEY = 'bitking_strat_lab_bridge_v1';

/** نگاشت وزن ژنوم به نام موتورهای Lab */
const MAP = {
  volW: ['حجم', 'CVD/Flow', 'VWAP', 'نهنگ / Whale', 'Bookt', 'BooktStrong'],
  momW: ['تکنیکال', 'آمار / ML', 'پیش‌بینی کندل', 'PatternSim'],
  trendW: ['ساختار بازار', 'S/R Levels', 'MTF Confluence', 'HMM Regime', 'Fibonacci', 'Bollinger']
};

function loadApplied() {
  try { return JSON.parse(localStorage.getItem(APPLY_KEY) || '{}') || {}; } catch (e) { return {}; }
}
function saveApplied(o) {
  try { localStorage.setItem(APPLY_KEY, JSON.stringify(o)); } catch (e) {}
}

/**
 * اعمال نرم ژنوم برتر TF فعلی روی LAB.engineWeights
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
    // حداقل کیفیت
    if (genome.acc < 0.52) return null;
    if ((genome.samples || 0) < 20 && genome.acc < 0.58) return null;

    const LAB = (typeof window !== 'undefined' && window.LAB) ? window.LAB : null;
    // اگر LAB.engineWeights نیست بساز
    if (typeof window !== 'undefined') {
      if (!window.LAB) window.LAB = {};
      if (!window.LAB.engineWeights) window.LAB.engineWeights = {};
    }
    const ew = window.LAB.engineWeights;

    const blend = 0.35; // نرم — ۳۵٪ ژنوم، ۶۵٪ قبلی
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

    // آستانه سخت‌گیری روی Lab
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

    console.log('[STRAT→LAB] applied', tf, genome.name || '', 'acc=', ((genome.acc || 0) * 100).toFixed(1) + '%', {
      volW: genome.volW, momW: genome.momW, trendW: genome.trendW, minScore: genome.minScore
    });
    return rec[tf];
  } catch (e) {
    console.warn('[STRAT→LAB]', e);
    return null;
  }
}

/** برای TF فعلی از best ذخیره‌شده */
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



================================================================================
FILE: js\lab\strict-quality.js
SIZE: 6756
SHA256: 5F986C0C4BAEC566ADED68829379027AEA3545B12016D1CEB8209ACA13DF27C2
================================================================================
/**
 * strict-quality.js
 * حالت Strict Quality — فیلتر سخت‌گیرانه روی سیگنال نهایی
 *
 * وقتی فعال باشد:
 * - OOS floor بالاتر
 * - حداقل توافق موتورها بالاتر
 * - confidence حداقل بالاتر
 * - فقط سیگنال‌های با تأیید چندلایه عبور می‌کنند
 * - Meta و Precision هر دو سخت‌تر می‌شوند
 */

const STORAGE_KEY = 'bitking_strict_quality_v1';

export const StrictQuality = {
  enabled: false,
  // آستانه‌های سخت
  oosFloor: 0.575,          // بالاتر از حالت عادی (0.552)
  minAgree: 0.62,           // توافق حداقل
  minConfidence: 58,        // conf حداقل برای اجازه معامله
  minStrongConf: 68,        // برای STRONG
  minAbsDir: 0.18,          // |dir| حداقل
  requireMetaTradable: true,
  requireBooktNotAvoid: true,
  maxDispersion: 0.55,      // پراکندگی آراء نباید خیلی زیاد باشد
  version: '1.0.0'
};

function load() {
  try {
    const raw = localStorage.getItem(STORAGE_KEY);
    if (!raw) return;
    const o = JSON.parse(raw);
    if (typeof o.enabled === 'boolean') StrictQuality.enabled = o.enabled;
  } catch (e) {}
}

function save() {
  try {
    localStorage.setItem(STORAGE_KEY, JSON.stringify({
      enabled: StrictQuality.enabled,
      at: Date.now()
    }));
  } catch (e) {}
}

load();

export function setStrictQuality(on) {
  StrictQuality.enabled = !!on;
  save();
  try {
    if (typeof window !== 'undefined') {
      window.__strictQuality = StrictQuality.enabled;
      const btn = document.getElementById('strictQualityBtn');
      if (btn) {
        btn.textContent = StrictQuality.enabled ? '🔒 Strict ON' : 'Strict OFF';
        btn.style.background = StrictQuality.enabled ? '#5c1a2a' : '';
        btn.style.borderColor = StrictQuality.enabled ? '#e85a5a' : '';
        btn.style.color = StrictQuality.enabled ? '#ffb4b4' : '';
      }
      const badge = document.getElementById('strictQualityBadge');
      if (badge) {
        badge.style.display = StrictQuality.enabled ? 'inline-block' : 'none';
      }
    }
  } catch (e) {}
  console.log('[STRICT] mode =', StrictQuality.enabled ? 'ON' : 'OFF');
  return StrictQuality.enabled;
}

export function toggleStrictQuality() {
  return setStrictQuality(!StrictQuality.enabled);
}

export function isStrictOn() {
  return !!StrictQuality.enabled;
}

/**
 * فیلتر نهایی روی سیگنال (بعد از Meta و Precision)
 * ctx: {
 *   side, confidence, agree, dir, metaTradable, metaP,
 *   booktDecision, oosAcc, oosN, dispersion, regime
 * }
 * خروجی: { allow, side, confidence, reason, strictApplied }
 */
export function applyStrictFilter(ctx) {
  if (!StrictQuality.enabled) {
    return {
      allow: true,
      side: ctx.side,
      confidence: ctx.confidence,
      reason: ctx.reason || '',
      strictApplied: false
    };
  }

  const side = String(ctx.side || 'NO_TRADE').toUpperCase();
  const conf = Number(ctx.confidence) || 0;
  const agree = Number(ctx.agree) || 0;
  const dir = Number(ctx.dir) || 0;
  const absDir = Math.abs(dir);
  const oosAcc = ctx.oosAcc != null ? Number(ctx.oosAcc) : null;
  const oosN = ctx.oosN != null ? Number(ctx.oosN) : 0;
  const dispersion = ctx.dispersion != null ? Number(ctx.dispersion) : 0;
  const bookt = String(ctx.booktDecision || '').toUpperCase();
  const metaTradable = ctx.metaTradable !== false;

  const reasons = [];

  // 1) Meta باید tradable باشد
  if (StrictQuality.requireMetaTradable && !metaTradable) {
    return {
      allow: false,
      side: 'NO_TRADE',
      confidence: Math.min(conf, 40),
      reason: 'Strict · Meta gate blocked',
      strictApplied: true
    };
  }

  // 2) OOS — fail closed: Strict must never pass without sufficient, valid evidence.
  if (oosAcc == null || !Number.isFinite(oosAcc) || oosAcc < 0 || oosAcc > 1 || oosN < 18) {
    return {
      allow: false,
      side: 'NO_TRADE',
      confidence: Math.min(conf, 38),
      reason: `Strict · OOS evidence insufficient/invalid (n=${oosN})`,
      strictApplied: true
    };
  }
  if (oosAcc < StrictQuality.oosFloor) {
    return {
      allow: false,
      side: 'NO_TRADE',
      confidence: Math.min(conf, 42),
      reason: `Strict · OOS ${(oosAcc * 100).toFixed(1)}% < ${(StrictQuality.oosFloor * 100).toFixed(1)}%`,
      strictApplied: true
    };
  }

  // 3) توافق
  if (agree < StrictQuality.minAgree) {
    return {
      allow: false,
      side: 'NO_TRADE',
      confidence: Math.min(conf, 45),
      reason: `Strict · agree ${(agree * 100).toFixed(0)}% < ${(StrictQuality.minAgree * 100).toFixed(0)}%`,
      strictApplied: true
    };
  }

  // 4) قدرت جهت
  if (absDir < StrictQuality.minAbsDir && !side.includes('STRONG')) {
    return {
      allow: false,
      side: 'NO_TRADE',
      confidence: Math.min(conf, 46),
      reason: `Strict · |dir| ${absDir.toFixed(2)} ضعیف`,
      strictApplied: true
    };
  }

  // 5) confidence
  const needConf = side.includes('STRONG') ? StrictQuality.minStrongConf : StrictQuality.minConfidence;
  if (conf < needConf) {
    return {
      allow: false,
      side: 'NO_TRADE',
      confidence: conf,
      reason: `Strict · conf ${conf} < ${needConf}`,
      strictApplied: true
    };
  }

  // 6) BookT AVOID
  if (StrictQuality.requireBooktNotAvoid && bookt.includes('AVOID')) {
    return {
      allow: false,
      side: 'NO_TRADE',
      confidence: Math.min(conf, 44),
      reason: 'Strict · BookT AVOID',
      strictApplied: true
    };
  }

  // 7) پراکندگی بالا
  if (dispersion > StrictQuality.maxDispersion) {
    return {
      allow: false,
      side: 'NO_TRADE',
      confidence: Math.min(conf, 48),
      reason: `Strict · dispersion ${dispersion.toFixed(2)} بالا`,
      strictApplied: true
    };
  }

  // 8) اگر به اینجا رسید، اجازه بده ولی در حالت Strict کمی conf را محافظه‌کارانه نگه دار
  let finalConf = conf;
  if (side.includes('STRONG') && conf < 72) {
    finalConf = Math.min(conf, 70);
  }

  return {
    allow: true,
    side,
    confidence: finalConf,
    reason: (ctx.reason || '') + ' · Strict OK',
    strictApplied: true
  };
}

// UI helper
export function initStrictQualityUI() {
  try {
    setStrictQuality(StrictQuality.enabled); // sync button state
  } catch (e) {}
}

if (typeof window !== 'undefined') {
  window.StrictQuality = StrictQuality;
  window.setStrictQuality = setStrictQuality;
  window.toggleStrictQuality = toggleStrictQuality;
  window.isStrictOn = isStrictOn;
  window.applyStrictFilter = applyStrictFilter;
}



================================================================================
FILE: js\lab\system-detective.js
SIZE: 12116
SHA256: 4AA581F4980D03C181AA341DCC8AEEFB9BECA020CF7215D3DC1166B39D3C968D
================================================================================
/**
 * system-detective.js — کارآگاه سیستم
 * مسئول نظارت بر کل ترمینال: یادگیری، بک‌تست، داده، نشت کیفیت
 * چراغ: سبز = سالم | زرد = نقص | قرمز = بحرانی
 */

import { S } from '../core/state.js';
import { toast } from '../core/utils.js';

const STORAGE_DET = 'tabdeal_detective_v1';
const STORAGE_LEARN = 'tabdeal_rw_learn_v1';
const STORAGE_BT = 'tabdeal_bt_best_v1';

export const Detective = {
  issues: [],       // { id, level, area, title, detail, at, fixed? }
  status: 'green',  // green | yellow | red
  timer: null,
  running: false,
  lastAuditAt: 0
};

function loadIssues() {
  try {
    const raw = localStorage.getItem(STORAGE_DET);
    if (raw) {
      const o = JSON.parse(raw);
      if (Array.isArray(o.issues)) Detective.issues = o.issues.slice(0, 80);
      if (o.status) Detective.status = o.status;
    }
  } catch (e) {}
}

function saveIssues() {
  try {
    localStorage.setItem(STORAGE_DET, JSON.stringify({
      issues: Detective.issues.slice(0, 80),
      status: Detective.status,
      at: Date.now()
    }));
  } catch (e) {}
}

function addIssue(level, area, title, detail) {
  const id = area + ':' + title;
  // جلوگیری از تکراری پشت‌سرهم
  const exists = Detective.issues.find(function (x) {
    return x.id === id && (Date.now() - x.at) < 120000;
  });
  if (exists) return;
  Detective.issues.unshift({
    id: id,
    level: level, // warn | crit | info
    area: area,
    title: title,
    detail: detail || '',
    at: Date.now()
  });
  if (Detective.issues.length > 80) Detective.issues.length = 80;
  saveIssues();
}

function clearStale() {
  // مسائل قدیمی‌تر از ۶ ساعت را کم‌رنگ نگه می‌داریم ولی پاک نمی‌کنیم همه را
  const day = 24 * 3600 * 1000;
  Detective.issues = Detective.issues.filter(function (x) {
    return (Date.now() - x.at) < day;
  });
}

/** ممیزی کامل */
export function runDetectiveAudit() {
  clearStale();
  const found = [];

  // 1) داده کندل
  const candles = (S && S.candles) || [];
  if (candles.length < 60) {
    found.push({ level: 'crit', area: 'داده', title: 'کندل ناکافی', detail: 'تعداد کندل=' + candles.length + ' — بک‌تست/یادگیری ضعیف می‌شود' });
  } else if (candles.length < 100) {
    found.push({ level: 'warn', area: 'داده', title: 'کندل کم', detail: 'تعداد=' + candles.length + ' — برای WF پایدارتر ۳۰۰ کندل بهتر است' });
  }

  // 2) قیمت زنده
  if (!(S && S.last > 0)) {
    found.push({ level: 'crit', area: 'بازار', title: 'قیمت زنده نیست', detail: 'S.last نامعتبر — تیکر/وب‌سوکت را چک کنید' });
  }

  // 3) یادگیری Worker — فقط هشدار واقعی، بدون اسپم «به کتابخانه مراجعه کنید»
  let learn = null;
  try {
    const raw = localStorage.getItem(STORAGE_LEARN);
    if (raw) learn = JSON.parse(raw);
  } catch (e) {}
  if (!learn || !learn.stats) {
    // فقط info، نه warn زرد دائمی
    found.push({ level: 'info', area: 'یادگیری', title: 'آموزش هنوز شروع نشده', detail: 'اختیاری: WORKER را روشن کنید' });
  } else {
    const st = learn.stats;
    const last = st.lastOos;
    const best = st.bestOos;
    // اگر بهترین تاریخچه خوب است، یک OOS بد اخیر فقط اطلاع است نه زرد دائمی
    if (last != null && last < 0.40 && (st.experiments || 0) >= 8) {
      if (best != null && best >= 0.55) {
        found.push({ level: 'info', area: 'یادگیری', title: 'آخرین OOS ضعیف (مقطعی)', detail: 'آخرین=' + (last * 100).toFixed(1) + '% · بهترین=' + (best * 100).toFixed(1) + '% — سیستم بهترین را نگه می‌دارد' });
      } else if (best == null || best < 0.48) {
        found.push({ level: 'warn', area: 'یادگیری', title: 'OOS ضعیف پایدار', detail: 'آخرین=' + (last * 100).toFixed(1) + '% · بهترین=' + (best != null ? (best * 100).toFixed(1) + '%' : '—') });
      }
    }
  }

  // 4) BT بهترین‌ها — پاکسازی خودکار نتایج ضعیف (نه فقط هشدار)
  let best = {};
  try {
    const raw = localStorage.getItem(STORAGE_BT);
    if (raw) best = JSON.parse(raw) || {};
  } catch (e) {}
  let purged = 0;
  Object.keys(best).forEach(function (k) {
    const e = best[k];
    if (!e || typeof e !== 'object') return;
    const acc = e.accuracy != null ? e.accuracy : (e.summary && e.summary.direction_accuracy);
    const n = e.samples || (e.summary && e.summary.samples) || 0;
    if (acc != null && acc < 0.40) {
      delete best[k];
      purged++;
    } else if (n > 0 && n < 5 && acc != null && acc > 0.90) {
      found.push({ level: 'info', area: 'بک‌تست', title: 'دقت بالا با نمونه کم: ' + (e.tf || k), detail: 'n=' + n + ' — ناپایدار ممکن است' });
    }
  });
  if (purged > 0) {
    try { localStorage.setItem(STORAGE_BT, JSON.stringify(best)); } catch (e) {}
    found.push({ level: 'info', area: 'بک‌تست', title: 'پاکسازی خودکار', detail: purged + ' نتیجه ضعیف از حافظه حذف شد' });
  }

  // 5) توابع حیاتی
  const need = ['runWalkForward', 'setBacktestSticker', 'toggleBTScan', 'toggleWorkerLearning'];
  need.forEach(function (fn) {
    if (typeof window[fn] !== 'function') {
      found.push({ level: 'crit', area: 'سیستم', title: 'تابع موجود نیست: ' + fn, detail: 'ماژول لود نشده — Hard Refresh کنید' });
    }
  });

  // 6) KB — فقط اگر واقعاً بعد از بوت هنوز لود نشده
  try {
    const rw = window.ResearchWorker;
    const kbOk = rw && (rw.loaded === true || (rw.kb && rw.kb.sources && rw.kb.sources.length));
    if (rw && !kbOk && Date.now() - (window.__detBootAt || Date.now()) > 8000) {
      found.push({ level: 'info', area: 'دانش', title: 'KB در انتظار', detail: 'اگر RW باز شد و منابع دیدید، مشکلی نیست' });
    }
  } catch (e) {}

  // هر ممیزی: لیست را از نو می‌سازیم (هشدارهای قدیمی منقضی حذف می‌شوند)
  Detective.issues = found.map(function (f) {
    return {
      id: f.area + ':' + f.title,
      level: f.level,
      area: f.area,
      title: f.title,
      detail: f.detail || '',
      at: Date.now()
    };
  });

  const active = Detective.issues.filter(function (x) {
    return x.level === 'crit' || x.level === 'warn';
  });
  const hasCrit = active.some(function (x) { return x.level === 'crit'; });
  const hasWarn = active.some(function (x) { return x.level === 'warn'; });
  Detective.status = hasCrit ? 'red' : (hasWarn ? 'yellow' : 'green');
  Detective.lastAuditAt = Date.now();
  saveIssues();
  updateDetectiveLight();
  return { status: Detective.status, issues: Detective.issues, all: Detective.issues };
}

export function updateDetectiveLight() {
  const el = document.getElementById('detLight');
  if (!el) return;
  el.classList.remove('green', 'yellow', 'red');
  el.classList.add(Detective.status || 'green');
  const lab = document.getElementById('detLightLabel');
  if (lab) {
    lab.textContent = Detective.status === 'green' ? 'سالم' :
      Detective.status === 'yellow' ? 'هشدار' : 'نقص';
  }
  const meta = document.getElementById('detLightMeta');
  if (meta) {
    const n = Detective.issues.filter(function (x) {
      return (Date.now() - x.at) < 30 * 60 * 1000;
    }).length;
    meta.textContent = n ? (n + ' مورد') : '';
  }
}

export function openDetectivePanel() {
  runDetectiveAudit();
  const modal = document.getElementById('detectiveModal');
  if (modal) modal.style.display = 'flex';
  renderDetectivePanel();
}

export function closeDetectivePanel() {
  const modal = document.getElementById('detectiveModal');
  if (modal) modal.style.display = 'none';
}

export function renderDetectivePanel() {
  const box = document.getElementById('detIssues');
  const st = document.getElementById('detStatusLine');
  if (st) {
    const map = { green: 'سبز — سیستم سالم', yellow: 'زرد — نقص/هشدار', red: 'قرمز — مشکل جدی' };
    st.textContent = 'وضعیت کارآگاه: ' + (map[Detective.status] || Detective.status) +
      ' · آخرین ممیزی: ' + (Detective.lastAuditAt ? new Date(Detective.lastAuditAt).toLocaleTimeString('fa-IR') : '—');
  }
  if (!box) return;
  if (!Detective.issues.length) {
    box.innerHTML = '<div class="rw-card" style="border-color:#166534">نقایصی ثبت نشده — سیستم از نظر کارآگاه سالم است.</div>';
    return;
  }
  box.innerHTML = Detective.issues.slice(0, 40).map(function (x) {
    const col = x.level === 'crit' ? '#ef4444' : (x.level === 'warn' ? '#eab308' : '#60a5fa');
    const lvl = x.level === 'crit' ? 'بحرانی' : (x.level === 'warn' ? 'هشدار' : 'اطلاع');
    return '<div class="rw-card" style="border-color:' + col + '">' +
      '<div class="rw-title" style="color:' + col + '">[' + lvl + '] ' + x.area + ' — ' + x.title + '</div>' +
      '<div class="rw-meta">' + (x.detail || '') + '</div>' +
      '<div class="rw-meta">' + new Date(x.at).toLocaleString('fa-IR') + '</div></div>';
  }).join('');
}

export function clearDetectiveIssues() {
  Detective.issues = [];
  Detective.status = 'green';
  saveIssues();
  updateDetectiveLight();
  renderDetectivePanel();
  toast('گزارش کارآگاه پاک شد', 'ok');
}

export function startDetective() {
  if (Detective.running) return;
  Detective.running = true;
  window.__detBootAt = Date.now();
  // پاک کردن هشدارهای قدیمی نسخه قبل (کتابخانه / OOS اسپم)
  try {
    const raw = localStorage.getItem(STORAGE_DET);
    if (raw) {
      const o = JSON.parse(raw);
      if (o && Array.isArray(o.issues)) {
        o.issues = o.issues.filter(function (x) {
          const title = (x && x.title) || '';
          if (title.indexOf('Knowledge Base') >= 0) return false;
          if (title.indexOf('آخرین OOS ضعیف') >= 0) return false;
          if (title.indexOf('کتاب') >= 0) return false;
          if (title.indexOf('آموزش کافی') >= 0) return false;
          return true;
        });
        localStorage.setItem(STORAGE_DET, JSON.stringify(o));
      }
    }
  } catch (e) {}
  loadIssues();
  // اول لیست را خالی کن تا زردهای کهنه نماند
  Detective.issues = [];
  runDetectiveAudit();
  Detective.timer = setInterval(function () {
    try { runDetectiveAudit(); } catch (e) { console.warn('[Detective]', e); }
  }, 90000);
  console.log('[Detective] started');
}

export function stopDetective() {
  Detective.running = false;
  if (Detective.timer) { clearInterval(Detective.timer); Detective.timer = null; }
}

export function exportLearningLog() {
  let learn = {};
  let det = {};
  try { learn = JSON.parse(localStorage.getItem(STORAGE_LEARN) || '{}'); } catch (e) {}
  try { det = JSON.parse(localStorage.getItem(STORAGE_DET) || '{}'); } catch (e) {}
  const payload = {
    exportedAt: new Date().toISOString(),
    learning: learn,
    detective: det,
    note: 'آموزش‌ها در localStorage مرورگر ذخیره می‌شوند (tabdeal_rw_learn_v1)'
  };
  const blob = new Blob([JSON.stringify(payload, null, 2)], { type: 'application/json' });
  const a = document.createElement('a');
  a.href = URL.createObjectURL(blob);
  a.download = 'tabdeal-learning-log.json';
  a.click();
  toast('فایل آموزش/کارآگاه دانلود شد', 'ok');
}

if (typeof window !== 'undefined') {
  Object.assign(window, {
    Detective,
    runDetectiveAudit,
    openDetectivePanel,
    closeDetectivePanel,
    clearDetectiveIssues,
    startDetective,
    stopDetective,
    exportLearningLog,
    updateDetectiveLight
  });
}



================================================================================
FILE: js\lab\system-integrity.js
SIZE: 27403
SHA256: 1590818E5DB092A6070DC701E75A923178CE94F60A44D9C21A9B41C862AC9007
================================================================================
/**
 * system-integrity.js — ممیزی کامل + خروجی TXT گزارش سلامت سیستم
 */
import { S } from '../core/state.js';
import { toast } from '../core/utils.js';

function pct(x) {
  if (x == null || !isFinite(x)) return '—';
  return (x <= 1 ? x * 100 : x).toFixed(1) + '%';
}

export async function runIntegrityCheck() {
  const report = {
    at: Date.now(),
    bookt: { loaded: false, samples: 0, bars: 0, version: '', source: '', rules: 0 },
    worker: { ready: false, learning: false, learnPct: 0 },
    ai: { modelOnline: false, hasVote: false, brain: null, server: false },
    logit: { tfs: [] },
    bt: { bestCount: 0, best: {} },
    engines: { booktInLab: false, labSignal: false, precision: false },
    runtime: { symbol: '', tf: '', mode: '', candles: 0, price: 0 },
    detective: { status: '', issues: 0 },
    strat: { running: false, gen: 0, bestCount: 0, best: {}, lastMsg: '' },
    smartTf: { enabled: false, bestTf: '', bestAcc: 0 },
    policy: {},
    auto: { learnTrades: 0, learnPnl: 0, wins: 0, losses: 0 },
    scores: {},
    overall: { score: 0, level: 'unknown', title: '', summary: '' },
    gaps: [],
    strengths: []
  };

  // bookt
  try {
    let exp = (window.ResearchWorker && window.ResearchWorker.bookt) || window.__booktExp;
    if (!exp) {
      const r = await fetch('data/research/bookt-experience.json?v=' + Date.now());
      if (r.ok) {
        exp = await r.json();
        window.__booktExp = exp;
      }
    }
    if (exp) {
      report.bookt.loaded = true;
      report.bookt.samples = exp.samples || 0;
      report.bookt.bars = exp.bars_total || 0;
      report.bookt.version = String(exp.version || '');
      report.bookt.source = exp.source || '';
      report.bookt.rules = (exp.rules || []).length;
      if (window.ResearchWorker) window.ResearchWorker.bookt = exp;
    }
  } catch (e) {
    report.gaps.push('بارگذاری bookt-experience ناموفق: ' + (e.message || e));
  }

  // worker
  try {
    const RW = window.ResearchWorker;
    report.worker.ready = !!(RW && (RW.loaded || RW.bookt));
    report.worker.learning = !!(RW && RW.learning);
    report.worker.learnPct = (RW && RW.learnPct) || 0;
  } catch (e) {}

  // AI / model server
  try {
    report.ai.modelOnline = !!(window.ModelBridge && window.ModelBridge.ready);
    report.ai.hasVote = !!(window.AIOps && window.AIOps.lastVote);
    report.ai.brain = (window.AIOps && window.AIOps.brain) || null;
    try {
      const r = await fetch('http://127.0.0.1:8790/health', { signal: AbortSignal.timeout ? AbortSignal.timeout(2000) : undefined });
      report.ai.server = r.ok;
    } catch (e) {
      try {
        const r2 = await fetch('http://127.0.0.1:8790/models', { signal: AbortSignal.timeout ? AbortSignal.timeout(2000) : undefined });
        report.ai.server = r2.ok;
      } catch (e2) {
        report.ai.server = false;
      }
    }
  } catch (e) {}

  // logit local models
  const tfs = ['1m', '3m', '5m', '15m', '30m', '1h', '4h', '1d'];
  for (const tf of tfs) {
    try {
      const r = await fetch('analysis/models/logit_' + tf + '.json');
      if (r.ok) report.logit.tfs.push(tf);
    } catch (e) {}
  }

  // BT
  try {
    const b = (window.BTScan && window.BTScan.best) || {};
    report.bt.bestCount = Object.keys(b).length;
    Object.keys(b).forEach(function (k) {
      const e = b[k];
      report.bt.best[k] = {
        acc: e.accuracy != null ? e.accuracy : (e.summary && e.summary.direction_accuracy),
        samples: e.samples,
        booktScore: e.booktScore
      };
    });
  } catch (e) {}

  // engines
  report.engines.booktInLab = typeof window.getBooktExperience === 'function' ||
    !!(window.ResearchWorker && window.ResearchWorker.bookt) || !!window.__booktExp;
  report.engines.labSignal = !!(S.labSignal && (S.labSignal.signal || S.labSignal.direction || S.labSignal.state));
  report.engines.precision = !!(window.Precision);

  // runtime
  report.runtime.symbol = S.symbol || '—';
  report.runtime.tf = S.tf || '—';
  report.runtime.mode = S.mode || 'demo';
  report.runtime.candles = (S.candles && S.candles.length) || 0;
  report.runtime.price = S.last || S.mark || 0;

  // detective
  try {
    report.detective.status = (window.Detective && window.Detective.status) || '—';
    report.detective.issues = (window.Detective && window.Detective.issues)
      ? window.Detective.issues.filter(function (x) { return !x.cleared; }).length : 0;
  } catch (e) {}

  // Strategy Evolver
  try {
    const SE = window.StratEvo;
    if (SE) {
      report.strat.running = !!SE.running;
      report.strat.gen = SE.gen || 0;
      report.strat.lastMsg = SE.lastMsg || '';
      const best = SE.best || {};
      report.strat.best = best;
      report.strat.bestCount = Object.keys(best).filter(function (k) {
        return best[k] && best[k].acc != null;
      }).length;
    }
  } catch (e) {}

  // Smart TF
  try {
    const ST = window.SmartTF || {};
    report.smartTf.enabled = ST.enabled !== false;
    report.smartTf.bestTf = ST.bestTf || '';
    report.smartTf.bestAcc = ST.bestAcc || 0;
  } catch (e) {}

  // Worker policy
  try {
    report.policy = (window.getResearchPolicy && window.getResearchPolicy()) || window.__rwPolicy || {};
  } catch (e) {}

  // AUTO learn
  try {
    const al = JSON.parse(localStorage.getItem('at_learn_v1') || 'null');
    if (al) {
      report.auto.learnTrades = al.trades || 0;
      report.auto.learnPnl = al.pnl || 0;
      report.auto.wins = al.wins || 0;
      report.auto.losses = al.losses || 0;
    }
  } catch (e) {}

  // Runtime warnings (FUND / Strict / Meta / Pred / RW learn)
  report.warnings = report.warnings || [];
  try {
    if (window.__fundLastError) {
      report.warnings.push('FUND: ' + window.__fundLastError + ' (سرور 5001/VPN)');
      report.gaps.push('وتوی بنیادی قطع است: ' + window.__fundLastError + ' — Kronos :5001 یا VPN را چک کنید');
    } else if (window.__fundFailCount >= 3) {
      report.warnings.push('FUND چندبار ناموفق');
      report.gaps.push('Fundamental Veto چند بار timeout/abort شده');
    }
  } catch (e) {}
  try {
    const st = window.getMetaStatus && window.getMetaStatus();
    if (st && st.lastOOS && st.lastOOS.valid) {
      report.meta = { oos: st.lastOOS.precision, n: st.lastOOS.n, ready: st.ready };
      if (st.lastOOS.precision < 0.52) {
        report.gaps.push('Meta OOS ضعیف: ' + (st.lastOOS.precision * 100).toFixed(1) + '% — Strict سیگنال را محدود می‌کند');
      }
    }
  } catch (e) {}
  try {
    const strictOn = window.isStrictOn && window.isStrictOn();
    report.strictOn = !!strictOn;
    if (strictOn && report.meta && report.meta.oos != null && report.meta.oos < 0.575) {
      report.gaps.push('Strict ON و OOS < 57.5٪ — اکثر سیگنال‌ها block می‌شوند (عمدی)');
    }
  } catch (e) {}
  try {
    const pr = window.getPredReport && window.getPredReport();
    if (pr && pr.n > 0) {
      report.pred = { n: pr.n, dirAcc: pr.dirAcc, samples: pr.cal && pr.cal.samples };
      if (pr.dirAcc < 55) report.gaps.push('تستر پیش‌بینی: دقت جهت ' + pr.dirAcc.toFixed(1) + '% پایین است');
      else report.strengths.push('تستر پیش‌بینی: دقت جهت ' + pr.dirAcc.toFixed(1) + '% · n=' + pr.n);
    }
  } catch (e) {}
  try {
    const raw = localStorage.getItem('tabdeal_rw_learn_v1');
    if (raw) {
      const L = JSON.parse(raw);
      const lastOos = L && L.stats && L.stats.lastOos;
      const bestOos = L && L.stats && L.stats.bestOos;
      report.rwLearn = {
        experiments: L && L.stats && L.stats.experiments,
        wins: L && L.stats && L.stats.wins,
        lastOos: lastOos,
        bestOos: bestOos,
        learnPct: L && L.learnPct
      };
      if (lastOos != null && lastOos < 0.52) {
        report.gaps.push('یادگیری RW: lastOOS=' + (lastOos * 100).toFixed(1) + '% ضعیف — سیاست only_strong/آستانه بالاتر فعال است');
      }
      if ((L && L.stats && L.stats.experiments) > 100 && (L.stats.wins || 0) / L.stats.experiments < 0.35) {
        report.gaps.push('نسبت برد آزمایش‌های RW پایین است (' + L.stats.wins + '/' + L.stats.experiments + ')');
      }
    }
  } catch (e) {}
  try {
    if (report.auto && report.auto.learnTrades === 0) {
      report.gaps.push('AUTO یادگیری: هنوز معامله‌ای ثبت نشده (دمو/اتو را اجرا کنید تا onlineUpdate کار کند)');
    }
  } catch (e) {}

  // scoring 0-100 — logit محلی جایگزین عادلانه model-server است
  let score = 0;
  if (report.bookt.loaded) score += 16;
  if (report.bookt.samples >= 40000) score += 12;
  else if (report.bookt.samples >= 10000) score += 9;
  else if (report.bookt.samples >= 800) score += 5;
  if (report.bookt.bars >= 40000) score += 8;
  else if (report.bookt.bars >= 1000) score += 4;
  if (report.worker.ready) score += 8;
  if (report.worker.learning) score += 4;
  if (report.logit.tfs.length >= 7) score += 14;
  else if (report.logit.tfs.length >= 5) score += 11;
  else if (report.logit.tfs.length >= 1) score += 6;
  // AI: سرور pkl یا logit+ModelBridge هر دو امتیاز کامل می‌گیرند
  if (report.ai.server) score += 10;
  else if (report.logit.tfs.length >= 5 && report.ai.modelOnline) score += 10;
  else if (report.logit.tfs.length) score += 6;
  if (report.ai.modelOnline) score += 4;
  if (report.ai.hasVote) score += 3;
  if (report.bt.bestCount >= 4) score += 8;
  else if (report.bt.bestCount >= 2) score += 6;
  else if (report.bt.bestCount >= 1) score += 3;
  if (report.runtime.candles >= 100) score += 5;
  if (report.engines.labSignal) score += 3;
  if (report.engines.booktInLab) score += 2;
  if (report.detective.status === 'green') score += 4;
  else if (report.detective.status === 'yellow') score += 1;
  if (report.bookt.rules >= 4) score += 2;
  if (report.strat && report.strat.running) score += 3;
  if (report.strat && report.strat.bestCount >= 1) score += 3;
  if (report.smartTf && report.smartTf.bestTf) score += 2;
  if (report.policy && report.policy.preferTf) score += 1;
  // کسر بابت هشدارهای واقعی
  try {
    if (window.__fundLastError) score -= 4;
    if (report.meta && report.meta.oos != null && report.meta.oos < 0.50) score -= 5;
    else if (report.meta && report.meta.oos != null && report.meta.oos < 0.55) score -= 2;
    if (report.pred && report.pred.dirAcc != null && report.pred.dirAcc < 52) score -= 3;
    if (report.rwLearn && report.rwLearn.lastOos != null && report.rwLearn.lastOos < 0.48) score -= 3;
  } catch (ePen) {}
  score = Math.max(0, Math.min(100, score));
  report.overall.score = score;

  if (score >= 80) {
    report.overall.level = 'full';
    report.overall.title = 'سیستم در حالت کامل / خوب';
  } else if (score >= 55) {
    report.overall.level = 'partial';
    report.overall.title = 'سیستم نیمه‌کاره / قابل استفاده';
  } else if (score >= 30) {
    report.overall.level = 'weak';
    report.overall.title = 'سیستم ضعیف / ناقص';
  } else {
    report.overall.level = 'broken';
    report.overall.title = 'سیستم ناقص جدی';
  }

  // strengths / gaps
  if (report.bookt.loaded) {
    report.strengths.push('تجربه bookt لود شده · samples=' + report.bookt.samples + ' · bars=' + report.bookt.bars);
  } else {
    report.gaps.push('bookt-experience لود نشده — پیش‌بینی تجربه محور ضعیف است');
  }
  if (report.bookt.bars > 0 && report.bookt.bars < 40000) {
    report.gaps.push('داده آموزش کم است (≈ ' + report.bookt.bars + ') — py train_million.py --target 1000000');
  } else if (report.bookt.bars > 0 && report.bookt.bars < 1000000) {
    report.strengths.push('داده آموزش کافی برای کار روزمره (≈ ' + report.bookt.bars + ' کندل) · ارتقا تا 1M اختیاری');
  }
  if (report.logit.tfs.length) {
    report.strengths.push('مدل logit محلی برای TF: ' + report.logit.tfs.join(', '));
  } else {
    report.gaps.push('فایل logit_*.json در analysis/models نیست');
  }
  if (report.ai.server) {
    report.strengths.push('model-server روی :8790 پاسخ می‌دهد');
  } else if (report.logit.tfs.length >= 5) {
    report.strengths.push('AI با logit محلی فعال (model-server اختیاری برای .pkl)');
  } else {
    report.gaps.push('model-server خاموش است و logit هم کامل نیست');
  }
  if (report.worker.ready) report.strengths.push('Research Worker آماده است');
  else report.gaps.push('Worker دانش را لود نکرده');
  if (!report.worker.learning) report.gaps.push('یادگیری Worker خاموش است (اختیاری — از منوی WORKER روشن کن)');
  if (report.bt.bestCount === 0) report.gaps.push('BT SCAN هنوز بهترین نتیجه ذخیره نکرده — یک دور BT SCAN روشن کن');
  else report.strengths.push('BT SCAN دارای ' + report.bt.bestCount + ' نتیجه TF');
  if (report.strat && report.strat.running) report.strengths.push('Strategy Evolver روشن · gen=' + report.strat.gen + ' · best=' + report.strat.bestCount);
  else if (report.strat) report.gaps.push('Strategy Evolver خاموش — startStratEvo');
  if (report.strat && report.strat.bestCount > 0) report.strengths.push('استراتژی برتر کشف‌شده برای ' + report.strat.bestCount + ' TF');
  if (report.smartTf && report.smartTf.bestTf) report.strengths.push('Smart TF: ' + report.smartTf.bestTf + ' · ' + pct(report.smartTf.bestAcc));
  if (report.policy && report.policy.preferTf) report.strengths.push('Policy TF: ' + report.policy.preferTf + (report.policy.onlyStrongBias >= 0.5 ? ' · onlySTRONG' : ''));

  if (report.runtime.candles < 60) report.gaps.push('کندل کافی برای تحلیل نیست');
  if (report.detective.issues > 0) report.gaps.push('کارآگاه ' + report.detective.issues + ' مورد باز دارد');

  report.overall.summary =
    report.overall.title + ' · امتیاز سلامت ' + score + '/100 · ' +
    (report.gaps.length ? (report.gaps.length + ' نقص') : 'نقص بحرانی ثبت نشد');

  console.log('[INTEGRITY]', report.overall.summary, report);
  try { window.__lastIntegrity = report; } catch (e) {}
  return report;
}

/** متن گزارش کامل فارسی */
export function formatIntegrityReport(report) {
  if (!report) report = window.__lastIntegrity;
  if (!report) return 'گزارشی موجود نیست — اول ممیزی را اجرا کن.';
  const lines = [];
  const d = new Date(report.at || Date.now());
  lines.push('══════════════════════════════════════════════════════');
  lines.push('  گزارش سلامت سیستم · ♛ BitKing Pro');
  lines.push('  تاریخ: ' + d.toLocaleString('fa-IR'));
  lines.push('══════════════════════════════════════════════════════');
  lines.push('');
  lines.push('【 جمع‌بندی 】');
  lines.push('  سطح: ' + report.overall.title);
  lines.push('  امتیاز: ' + report.overall.score + ' از 100');
  lines.push('  خلاصه: ' + report.overall.summary);
  lines.push('');
  lines.push('【 وضعیت کلی 】');
  if (report.overall.level === 'full') {
    lines.push('  سیستم در محدوده خوب کار می‌کند. لایه‌های داده، موتور و پایش فعال‌اند.');
  } else if (report.overall.level === 'partial') {
    lines.push('  سیستم نیمه‌کاره است: بخش‌هایی کار می‌کنند ولی AI کامل یا داده بزرگ یا BT هنوز کامل نیست.');
  } else if (report.overall.level === 'weak') {
    lines.push('  سیستم ضعیف است؛ بسیاری از لایه‌ها لود نشده یا سرورها خاموش‌اند.');
  } else {
    lines.push('  اتصال/داده بحرانی است؛ قبل از ترید واقعی باید رفع نقص شود.');
  }
  lines.push('');
  lines.push('【 داده و تجربه (bookt) 】');
  lines.push('  لود شده: ' + (report.bookt.loaded ? 'بله' : 'خیر'));
  lines.push('  samples: ' + report.bookt.samples);
  lines.push('  bars_total: ' + report.bookt.bars);
  lines.push('  rules: ' + report.bookt.rules);
  lines.push('  source: ' + (report.bookt.source || '—'));
  lines.push('  نکته: اگر bars << 1000000 هنوز آموزش کامل ۱M نیست.');
  lines.push('');
  lines.push('【 Research Worker 】');
  lines.push('  آماده: ' + (report.worker.ready ? 'بله' : 'خیر'));
  lines.push('  یادگیری فعال: ' + (report.worker.learning ? 'بله' : 'خیر'));
  lines.push('  درصد یادگیری UI: ' + (report.worker.learnPct || 0) + '%');
  lines.push('');
  lines.push('【 AI 】');
  lines.push('  model-server :8790: ' + (report.ai.server ? 'روشن' : 'خاموش'));
  lines.push('  ModelBridge آنلاین: ' + (report.ai.modelOnline ? 'بله' : 'خیر'));
  lines.push('  رأی اخیر AI: ' + (report.ai.hasVote ? 'دارد' : 'ندارد'));
  if (report.ai.brain) {
    lines.push('  brain reviews=' + (report.ai.brain.reviews || 0) +
      ' approves=' + (report.ai.brain.approves || 0) +
      ' rejects=' + (report.ai.brain.rejects || 0));
  }
  lines.push('  توضیح: بدون model-server، AI با bookt + logit محلی نیمه‌فعال است.');
  lines.push('');
  lines.push('【 مدل logit محلی 】');
  lines.push('  TFهای موجود: ' + (report.logit.tfs.join(', ') || 'هیچ'));
  lines.push('');
  lines.push('【 BT / BT SCAN 】');
  lines.push('  تعداد TF با بهترین نتیجه: ' + report.bt.bestCount);
  Object.keys(report.bt.best || {}).forEach(function (tf) {
    const e = report.bt.best[tf];
    lines.push('    - ' + tf + ' · acc=' + pct(e.acc) + ' · samples=' + (e.samples || '—'));
  });
  lines.push('');
  lines.push('【 Strategy Evolver · ژنتیک 】');
  lines.push('  روشن: ' + ((report.strat && report.strat.running) ? 'بله' : 'خیر'));
  lines.push('  نسل (gen): ' + ((report.strat && report.strat.gen) || 0));
  lines.push('  تعداد TF با استراتژی برتر: ' + ((report.strat && report.strat.bestCount) || 0));
  if (report.strat && report.strat.lastMsg) lines.push('  آخرین پیام: ' + report.strat.lastMsg);
  Object.keys((report.strat && report.strat.best) || {}).forEach(function (tf) {
    const e = report.strat.best[tf];
    if (!e) return;
    lines.push('    - ' + tf + ' · ' + (e.name || e.id || '—') + ' · acc=' + pct(e.acc) +
      ' · samples=' + (e.samples || '—') +
      ' · minScore=' + (e.minScore != null ? e.minScore : (e.params && e.params.minScore) || '—') +
      (e.onlyStrong || (e.params && e.params.onlyStrong) ? ' · STRONG' : ''));
  });
  lines.push('');
  lines.push('【 Smart TF / Policy 】');
  lines.push('  Smart TF: ' + ((report.smartTf && report.smartTf.bestTf) || '—') +
    ' · acc=' + pct(report.smartTf && report.smartTf.bestAcc) +
    ' · enabled=' + (report.smartTf && report.smartTf.enabled !== false ? 'بله' : 'خیر'));
  lines.push('  Policy preferTf: ' + ((report.policy && report.policy.preferTf) || '—'));
  lines.push('  onlyStrongBias: ' + ((report.policy && report.policy.onlyStrongBias) != null ? report.policy.onlyStrongBias : '—'));
  lines.push('  minScoreBoost: ' + ((report.policy && report.policy.minScoreBoost) != null ? report.policy.minScoreBoost : '—'));
  lines.push('  volumeWeight: ' + ((report.policy && report.policy.volumeWeight) != null ? report.policy.volumeWeight : '—'));
  lines.push('');
  lines.push('【 AUTO یادگیری 】');
  lines.push('  معاملات ثبت‌شده: ' + ((report.auto && report.auto.learnTrades) || 0) +
    ' · برد: ' + ((report.auto && report.auto.wins) || 0) +
    ' · باخت: ' + ((report.auto && report.auto.losses) || 0));
  lines.push('  PnL یادگیری: ' + ((report.auto && report.auto.learnPnl) != null ? Number(report.auto.learnPnl).toFixed(2) : '—'));
  lines.push('');
  lines.push('【 حالت کیفیت 】');
  try {
    const q = window.QualityMode || {};
    lines.push('  روشن: ' + (q.enabled ? 'بله' : 'خیر') + ' · minConf=' + (q.minConf || '—') +
      ' · STRONG=' + !!q.requireStrong + ' · MTF=' + !!q.requireMTF + ' · blockRange=' + !!q.blockRange);
  } catch (e) { lines.push('  —'); }
  lines.push('');
  lines.push('【 تغذیه FeedBoost 】');
  try {
    const f = window.FeedBoost || {};
    lines.push('  آماده: ' + !!f.ready + ' · rulesApplied=' + (f.rulesApplied || 0));
    if (f.last) lines.push('  Meta best TF: ' + (f.last.bestTf || '—') + ' · prec=' + (f.last.bestP != null && f.last.bestP >= 0 ? (f.last.bestP * 100).toFixed(1) + '%' : '—'));
  } catch (e) { lines.push('  —'); }
  lines.push('');
  lines.push('【 Meta-label تاریخچه 】');
  try {
    const m = (window.MetaHist && window.MetaHist.model) || {};
    const aux = (window.MetaHist && window.MetaHist.aux) || {};
    lines.push('  مدل: ' + (m.w ? 'آموزش‌دیده' : 'نیست') + ' · n=' + (m.n || 0) + ' · source=' + (m.source || '—'));
    if (m.oos && m.oos.precision != null) lines.push('  OOS precision (قبول‌شده‌ها): ' + (m.oos.precision * 100).toFixed(1) + '% · n=' + m.oos.n);
    lines.push('  Funding: ' + (aux.funding != null ? aux.funding : '—') + ' · OI: ' + (aux.oi != null ? aux.oi : '—'));
  } catch (e) { lines.push('  —'); }

  lines.push('');
  lines.push('【 موتورها / Runtime 】');
  lines.push('  نماد: ' + report.runtime.symbol + ' · TF: ' + report.runtime.tf + ' · حالت: ' + report.runtime.mode);
  lines.push('  کندل‌ها: ' + report.runtime.candles + ' · قیمت: ' + report.runtime.price);
  lines.push('  bookt در Lab: ' + (report.engines.booktInLab ? 'بله' : 'خیر'));
  lines.push('  سیگنال Lab: ' + (report.engines.labSignal ? 'فعال' : 'خالی'));
  lines.push('  Precision: ' + (report.engines.precision ? 'لود شده' : 'نیست'));
  lines.push('');
  lines.push('【 کارآگاه 】');
  lines.push('  وضعیت چراغ: ' + report.detective.status + ' · موارد باز: ' + report.detective.issues);
  lines.push('');
  lines.push('【 هشدارهای Runtime 】');
  if (report.warnings && report.warnings.length) {
    report.warnings.forEach(function (w) { lines.push('  ⚠ ' + w); });
  } else {
    lines.push('  — مورد فوری در حافظه runtime نیست');
  }
  lines.push('  FUND last: ' + (window.__fundLastError || 'OK'));
  lines.push('  Strict: ' + (report.strictOn ? 'ON' : 'OFF'));
  if (report.meta) lines.push('  Meta OOS: ' + ((report.meta.oos || 0) * 100).toFixed(1) + '% · n=' + (report.meta.n || 0));
  if (report.pred) lines.push('  Pred tester dirAcc: ' + (report.pred.dirAcc != null ? report.pred.dirAcc.toFixed(1) + '%' : '—') + ' · n=' + (report.pred.n || 0));
  if (report.rwLearn) {
    lines.push('  RW learn: exp=' + (report.rwLearn.experiments || 0) + ' wins=' + (report.rwLearn.wins || 0) +
      ' lastOOS=' + (report.rwLearn.lastOos != null ? (report.rwLearn.lastOos * 100).toFixed(1) + '%' : '—') +
      ' bestOOS=' + (report.rwLearn.bestOos != null ? (report.rwLearn.bestOos * 100).toFixed(1) + '%' : '—'));
  }
  lines.push('');
  lines.push('【 نقاط قوت 】');
  (report.strengths || []).forEach(function (s, i) { lines.push('  ' + (i + 1) + '. ' + s); });
  if (!(report.strengths || []).length) lines.push('  —');
  lines.push('');
  lines.push('【 نواقص و کارهای باقی‌مانده 】');
  (report.gaps || []).forEach(function (s, i) { lines.push('  ' + (i + 1) + '. ' + s); });
  if (!(report.gaps || []).length) lines.push('  نقص ثبت‌شده‌ای نیست.');
  lines.push('');
  lines.push('【 محدودیت‌های صادقانه 】');
  lines.push('  - دانش کتاب‌ها: structured claims + bookt CSV (PDF خام اختیاری با tools/ingest_books.py)');
  lines.push('  - بدون models.zip/pkl مدل عمیق محدود به logit است');
  lines.push('  - order flow: CVD تاریخی از کندل + depth زنده + aggTrades اختیاری (نه footprint کامل صرافی)');
  lines.push('  - دقت پایدار >70٪ روی BTC تضمین نمی‌شود');
  lines.push('');
  lines.push('【 توصیه عملی 】');
  lines.push('  1) py main.py  (UI + proxy + در صورت وجود model-server)');
  lines.push('  2) در صورت نیاز: py model-server.py و models.zip در analysis/models');
  lines.push('  3) برای داده بزرگ‌تر: py train_million.py --target 1000000');
  lines.push('  4) BT SCAN یک دور کامل');
  lines.push('  5) WORKER → یادگیری در صورت تمایل');
  lines.push('  6) Strat Evo خودکار است — getAllBestStrats() در Console');
  lines.push('  7) Smart TF badge برای سوییچ به بهترین TF');
  lines.push('');
  lines.push('══════════════════════════════════════════════════════');
  lines.push('پایان گزارش');
  lines.push('══════════════════════════════════════════════════════');
  return lines.join('\n');
}

export async function downloadIntegrityReport() {
  try {
    toast('در حال تهیه گزارش سلامت…', 'ok');
    const report = await runIntegrityCheck();
    const text = formatIntegrityReport(report);
    const blob = new Blob([text], { type: 'text/plain;charset=utf-8' });
    const a = document.createElement('a');
    const name = 'BitKing-System-Report-' + new Date().toISOString().slice(0, 19).replace(/[:T]/g, '-') + '.txt';
    a.href = URL.createObjectURL(blob);
    a.download = name;
    document.body.appendChild(a);
    a.click();
    setTimeout(function () {
      URL.revokeObjectURL(a.href);
      a.remove();
    }, 2000);
    toast('گزارش TXT دانلود شد · امتیاز ' + report.overall.score + '/100', 'ok');
    console.log(text);
    return report;
  } catch (e) {
    console.error(e);
    toast('خطا در گزارش: ' + (e.message || e), 'er');
    return null;
  }
}

try {
  window.runIntegrityCheck = runIntegrityCheck;
  window.formatIntegrityReport = formatIntegrityReport;
  window.downloadIntegrityReport = downloadIntegrityReport;
  setTimeout(function () {
    runIntegrityCheck().then(function (r) {
      if (r && r.bookt.loaded) {
        console.log('[INTEGRITY] score=', r.overall.score, 'samples=', r.bookt.samples, 'bars=', r.bookt.bars, 'logit=', r.logit.tfs.join(','));
      } else {
        console.warn('[INTEGRITY] bookt experience NOT loaded');
      }
    });
  }, 4000);
} catch (e) {}

export default { runIntegrityCheck, formatIntegrityReport, downloadIntegrityReport };



================================================================================
FILE: js\lab\system-selftest.js
SIZE: 2152
SHA256: 7E81A7841478C5FFFEF7221D7A4F3467B832347357CD5AB43908BDFDF7722F93
================================================================================
/**
 * system-selftest.js — تست سلامت pipeline در بوت
 */
import { booktDecide } from './bookt-engine.js';
import { finalizePrecisionSignal, passesCostAndRR, Precision } from './lab-precision.js';

function makeTrend(n, trend) {
  const out = [];
  let p = 80000;
  for (let i = 0; i < n; i++) {
    const o = p;
    p = p * (1 + trend);
    out.push({
      time: 1700000000 + i * 900,
      open: o,
      high: Math.max(o, p) * 1.001,
      low: Math.min(o, p) * 0.999,
      close: p,
      volume: 150
    });
  }
  return out;
}

export function runSystemSelfTest() {
  const report = { ok: true, checks: [] };
  function check(name, pass, detail) {
    report.checks.push({ name, pass: !!pass, detail: detail || '' });
    if (!pass) report.ok = false;
  }

  try {
    check('booktDecide', typeof booktDecide === 'function');
    check('finalizePrecisionSignal', typeof finalizePrecisionSignal === 'function');
    check('passesCostAndRR', typeof passesCostAndRR === 'function');

    const up = makeTrend(120, 0.0012);
    const dUp = booktDecide(up, { tf: '15m' });
    check('bookt trend up decides', dUp && dUp.ok && dUp.score > 0, dUp && dUp.decision);

    const dn = makeTrend(120, -0.0012);
    const dDn = booktDecide(dn, { tf: '15m' });
    check('bookt trend down decides', dDn && dDn.ok && dDn.score < 0, dDn && dDn.decision);

    const rr = passesCostAndRR(80000, 'BUY', 120);
    check('RR gate sane', rr && rr.ok === true, JSON.stringify(rr));

    const fin = finalizePrecisionSignal({
      data: up,
      bookt: dUp,
      ensDir: 0.5,
      agree: 0.85,
      baseSignal: 'BUY'
    });
    check('precision returns state', fin && fin.state, fin && fin.state);

    check('Precision object', !!Precision);
  } catch (e) {
    report.ok = false;
    report.error = String(e && e.message || e);
    check('exception', false, report.error);
  }

  report.at = Date.now();
  console.log(report.ok ? '✅ System self-test PASS' : '❌ System self-test FAIL', report);
  return report;
}

if (typeof window !== 'undefined') {
  window.runSystemSelfTest = runSystemSelfTest;
}

export default { runSystemSelfTest };



================================================================================
FILE: js\lab\veto-ai.js
SIZE: 6511
SHA256: 7A95A62C9240E65181900E9C1B19D03275C1402680382C0E19D6B42C2C739046
================================================================================
/**
 * js/lab/veto-ai.js
 * 🧠 VETO هوشمند واقعی: بر اساس برد/باخت لایه‌ها را روشن/خاموش می‌کند
 * - hysteresis تا هی خاموش/روشن نشود
 * - حداقل نمونه قبل از تصمیم
 * - کاربر می‌تواند از منوی VETO دستی override کند
 */
import { S } from '../core/state.js';
import { VETO_SWITCHES, saveSwitches, setSwitch } from './veto-switches.js';

const SCORE_KEY = 'bitking_veto_ai_scores_v2';
const MODE_KEY = 'bitking_veto_ai_auto_v1';

const DEFAULT_SCORES = {
  advanced: { wins: 0, losses: 0, score: 55 },
  fundamental: { wins: 0, losses: 0, score: 55 },
  bayesian: { wins: 0, losses: 0, score: 55 },
  rl: { wins: 0, losses: 0, score: 55 }
};

function loadScores() {
  try {
    const raw = localStorage.getItem(SCORE_KEY);
    if (!raw) return JSON.parse(JSON.stringify(DEFAULT_SCORES));
    return Object.assign({}, DEFAULT_SCORES, JSON.parse(raw));
  } catch (e) {
    return JSON.parse(JSON.stringify(DEFAULT_SCORES));
  }
}

const VETO_SCORES = loadScores();

function saveScores() {
  try { localStorage.setItem(SCORE_KEY, JSON.stringify(VETO_SCORES)); } catch (e) {}
}

/** auto mode پیش‌فرض روشن */
function isAutoOn() {
  try {
    const v = localStorage.getItem(MODE_KEY);
    if (v === null) return true;
    return v === '1' || v === 'true';
  } catch (e) { return true; }
}

export function setVetoAIAuto(on) {
  try { localStorage.setItem(MODE_KEY, on ? '1' : '0'); } catch (e) {}
  console.log('[VETO-AI] auto =', !!on);
}

export function getVetoAIAuto() { return isAutoOn(); }

let lastSignalRecord = null;
let lastApplyTs = 0;
const APPLY_COOLDOWN_MS = 4 * 60 * 1000; // حداکثر هر ۴ دقیقه یک‌بار تغییر سوییچ
const MIN_SAMPLES = 4; // حداقل برد+باخت قبل از تصمیم
const OFF_SCORE = 32;
const ON_SCORE = 62;

function samples(id) {
  const s = VETO_SCORES[id];
  return (s.wins || 0) + (s.losses || 0);
}

/**
 * اعمال هوشمند سوییچ‌ها — فقط اگر auto روشن باشد
 */
function applySmartSwitches() {
  if (!isAutoOn()) {
    console.log('[VETO-AI] auto خاموش · فقط امتیاز به‌روز شد');
    return;
  }
  // اگر کاربر دستی فیلتر را عوض کرده، AI حق تغییر ندارد
  try {
    const locked = (typeof window.isVetoUserLocked === 'function' && window.isVetoUserLocked()) ||
                   (window.__vetoUserLocked === true);
    if (locked) {
      console.log('[VETO-AI] user-lock فعال · تغییر خودکار متوقف');
      return;
    }
  } catch (e) {}
  const now = Date.now();
  if (now - lastApplyTs < APPLY_COOLDOWN_MS) return;

  let changed = [];
  ['advanced', 'fundamental', 'bayesian', 'rl'].forEach(function (id) {
    if (samples(id) < MIN_SAMPLES) return;
    const sc = VETO_SCORES[id].score;
    const on = !!VETO_SWITCHES[id];
    if (on && sc <= OFF_SCORE) {
      const activeCount = ['advanced', 'fundamental', 'bayesian', 'rl'].filter(function (k) { return !!VETO_SWITCHES[k]; }).length;
      // Keep at least one protection layer alive; 0/4 makes Smart Veto ineffective.
      if (activeCount <= 1) return;
      try { setSwitch(id, false); } catch (e) { VETO_SWITCHES[id] = false; try { saveSwitches(); } catch (e2) {} }
      changed.push(id + '→OFF score=' + sc);
    } else if (!on && sc >= ON_SCORE) {
      try { setSwitch(id, true); } catch (e) { VETO_SWITCHES[id] = true; try { saveSwitches(); } catch (e2) {} }
      changed.push(id + '→ON score=' + sc);
    }
  });
  if (changed.length) {
    lastApplyTs = now;
    console.log('[VETO-AI] 🔧 هوشمند اعمال شد:', changed.join(' · '));
    try {
      if (typeof window.updateVetoMenuUI === 'function') window.updateVetoMenuUI();
    } catch (e) {}
    try {
      if (typeof window.labRun === 'function') setTimeout(function () { window.labRun(); }, 400);
    } catch (e) {}
  }
}

export function evaluateVetoPerformance() {
  if (!S.labSignal || !S.labSignal.signal) return;

  const currentSignal = String(S.labSignal.signal || '').toUpperCase();
  // HOLD را برای ارزیابی جهت نادیده بگیر
  if (currentSignal === 'HOLD' || currentSignal === 'WAIT' || currentSignal === 'NO_TRADE') {
    return;
  }
  const currentPrice = S.last;
  const currentTs = Date.now();

  if (lastSignalRecord && lastSignalRecord.price > 0 && (currentTs - lastSignalRecord.ts) >= 45000) {
    let isWin = null;
    if (lastSignalRecord.signal === 'BUY' || lastSignalRecord.signal === 'STRONG_BUY') {
      isWin = currentPrice > lastSignalRecord.price * 1.0003;
    } else if (lastSignalRecord.signal === 'SELL' || lastSignalRecord.signal === 'STRONG_SELL') {
      isWin = currentPrice < lastSignalRecord.price * 0.9997;
    }
    if (isWin !== null && lastSignalRecord.activeVetos && lastSignalRecord.activeVetos.length) {
      lastSignalRecord.activeVetos.forEach(function (vetoId) {
        if (!VETO_SCORES[vetoId]) return;
        if (isWin) {
          VETO_SCORES[vetoId].wins++;
          VETO_SCORES[vetoId].score = Math.min(100, VETO_SCORES[vetoId].score + 4);
        } else {
          VETO_SCORES[vetoId].losses++;
          VETO_SCORES[vetoId].score = Math.max(0, VETO_SCORES[vetoId].score - 5);
        }
      });
      saveScores();
      console.log('[VETO-AI] 📊', lastSignalRecord.signal, isWin ? 'برد ✅' : 'باخت ❌', VETO_SCORES);
      applySmartSwitches();
    }
  }

  const activeVetos = Object.keys(VETO_SWITCHES).filter(function (k) { return !!VETO_SWITCHES[k]; });
  lastSignalRecord = {
    signal: currentSignal.indexOf('BUY') >= 0 ? 'BUY' : currentSignal.indexOf('SELL') >= 0 ? 'SELL' : currentSignal,
    price: currentPrice,
    ts: currentTs,
    activeVetos: activeVetos
  };
}

let _timer = null;
export function startVetoAI() {
  if (_timer) return;
  console.log('[VETO-AI] 🧠 هوشمند روشن · auto=' + isAutoOn() + ' · hysteresis ON');
  evaluateVetoPerformance();
  _timer = setInterval(evaluateVetoPerformance, 90000);
  window.VETO_AI = {
    scores: VETO_SCORES,
    evaluate: evaluateVetoPerformance,
    setAuto: setVetoAIAuto,
    getAuto: getVetoAIAuto,
    apply: applySmartSwitches
  };
}

export function stopVetoAI() {
  if (_timer) clearInterval(_timer);
  _timer = null;
}

if (typeof window !== 'undefined') {
  window.startVetoAI = startVetoAI;
  window.setVetoAIAuto = setVetoAIAuto;
  window.getVetoAIAuto = getVetoAIAuto;
}



================================================================================
FILE: js\lab\veto-filter.js
SIZE: 7549
SHA256: F47801158E8245B68E30DC3058D2B207267293A9D7C1563C70677B3DF64E0E92
================================================================================
/**
 * js/lab/veto-filter.js
 * منوی FILTER · روشن/خاموش چهار لایه وتو
 * پیش‌فرض همه خاموش (قرمز) تا سیگنال هسته بدون نویز بماند
 */
const KEY = 'bitking_veto_filter_v1';

const DEFAULTS = {
  advanced: false,   // HMM + Cross-Asset + OB
  fundamental: false,
  bayesian: false,
  rl: false
};

function load() {
  try {
    const o = JSON.parse(localStorage.getItem(KEY) || '{}');
    return { ...DEFAULTS, ...o };
  } catch (e) {
    return { ...DEFAULTS };
  }
}

function save(cfg) {
  try { localStorage.setItem(KEY, JSON.stringify(cfg)); } catch (e) {}
}

export const VetoFilter = {
  cfg: load(),
  isOn(name) {
    return !!(this.cfg && this.cfg[name]);
  },
  set(name, on) {
    this.cfg[name] = !!on;
    save(this.cfg);
    this._paint();
    try {
      window.dispatchEvent(new CustomEvent('VETO_FILTER_CHANGE', { detail: { ...this.cfg } }));
    } catch (e) {}
  },
  toggle(name) {
    this.set(name, !this.isOn(name));
  },
  allOff() {
    Object.keys(DEFAULTS).forEach(k => { this.cfg[k] = false; });
    save(this.cfg);
    this._paint();
  },
  _paint() {
    const map = {
      advanced: 'vfAdv',
      fundamental: 'vfFund',
      bayesian: 'vfBayes',
      rl: 'vfRl'
    };
    let any = false;
    Object.keys(map).forEach(k => {
      const el = document.getElementById(map[k]);
      if (!el) return;
      const on = this.isOn(k);
      if (on) any = true;
      el.classList.toggle('on', on);
      el.classList.toggle('off', !on);
      const lamp = el.querySelector('.vf-lamp');
      if (lamp) lamp.style.background = on ? '#00e676' : '#ff1744';
      const st = el.querySelector('.vf-state');
      if (st) st.textContent = on ? 'روشن' : 'خاموش';
    });
    const badge = document.getElementById('btnVetoFilter');
    if (badge) {
      badge.classList.toggle('filter-active', any);
      const meta = document.getElementById('vfBadgeMeta');
      if (meta) {
        const n = Object.keys(DEFAULTS).filter(k => this.isOn(k)).length;
        meta.textContent = n ? (n + '/4') : 'OFF';
      }
    }
  }
};

export function openVetoFilterPanel() {
  let el = document.getElementById('vetoFilterPanel');
  if (!el) {
    el = document.createElement('div');
    el.id = 'vetoFilterPanel';
    el.className = 'vf-panel';
    el.innerHTML = `
      <div class="vf-glass" onclick="event.stopPropagation()">
        <div class="vf-head">
          <span class="vf-title">🕹 FILTER · لایه‌های وتو</span>
          <button type="button" class="vf-x" id="vfClose">✕</button>
        </div>
        <p class="vf-hint">پیش‌فرض همه <b>خاموش</b> است. فقط لایه‌هایی که می‌خواهی روی سیگنال اثر بگذارند را روشن کن.</p>
        <div class="vf-list">
          <button type="button" class="vf-row off" id="vfAdv" data-key="advanced">
            <span class="vf-lamp"></span>
            <span class="vf-txt"><b>Advanced</b><small>HMM · همبستگی · اردربوک</small></span>
            <span class="vf-state">خاموش</span>
          </button>
          <button type="button" class="vf-row off" id="vfFund" data-key="fundamental">
            <span class="vf-lamp"></span>
            <span class="vf-txt"><b>Fundamental</b><small>On-Chain · احساسات</small></span>
            <span class="vf-state">خاموش</span>
          </button>
          <button type="button" class="vf-row off" id="vfBayes" data-key="bayesian">
            <span class="vf-lamp"></span>
            <span class="vf-txt"><b>Bayesian</b><small>رژیم بیزی</small></span>
            <span class="vf-state">خاموش</span>
          </button>
          <button type="button" class="vf-row off" id="vfRl" data-key="rl">
            <span class="vf-lamp"></span>
            <span class="vf-txt"><b>RL</b><small>Reinforcement Learning</small></span>
            <span class="vf-state">خاموش</span>
          </button>
        </div>
        <div class="vf-foot">
          <button type="button" class="vf-alloff" id="vfAllOff">همه خاموش</button>
        </div>
      </div>`;
    document.body.appendChild(el);
    el.addEventListener('click', (e) => {
      if (e.target === el) closeVetoFilterPanel();
    });
    el.querySelector('#vfClose').onclick = closeVetoFilterPanel;
    el.querySelector('#vfAllOff').onclick = () => VetoFilter.allOff();
    el.querySelectorAll('.vf-row').forEach(btn => {
      btn.addEventListener('click', () => {
        const k = btn.getAttribute('data-key');
        VetoFilter.toggle(k);
      });
    });
    if (!document.getElementById('vfStyle')) {
      const st = document.createElement('style');
      st.id = 'vfStyle';
      st.textContent = `
.vf-panel{position:fixed;inset:0;z-index:9200;display:flex;align-items:flex-start;justify-content:center;padding-top:72px;background:rgba(0,8,20,.45);backdrop-filter:blur(4px)}
.vf-glass{width:min(380px,94vw);background:rgba(12,20,36,.82);border:1px solid rgba(120,180,255,.25);border-radius:16px;box-shadow:0 12px 40px rgba(0,0,0,.5);padding:14px 16px;color:#e8eef7;backdrop-filter:blur(18px)}
.vf-head{display:flex;align-items:center;justify-content:space-between;margin-bottom:8px}
.vf-title{font-weight:900;font-size:14px;letter-spacing:.3px}
.vf-x{background:transparent;border:none;color:#9ab;font-size:18px;cursor:pointer}
.vf-hint{font-size:11px;opacity:.8;line-height:1.5;margin:0 0 12px}
.vf-list{display:flex;flex-direction:column;gap:8px}
.vf-row{display:flex;align-items:center;gap:10px;width:100%;text-align:right;padding:10px 12px;border-radius:12px;border:1px solid rgba(255,255,255,.1);background:rgba(255,255,255,.04);color:inherit;cursor:pointer;font-family:inherit}
.vf-row:hover{background:rgba(255,255,255,.08)}
.vf-row.on{border-color:rgba(0,230,118,.45);background:rgba(0,230,118,.08)}
.vf-row.off{border-color:rgba(255,23,68,.35)}
.vf-lamp{width:12px;height:12px;border-radius:50%;flex-shrink:0;box-shadow:0 0 8px currentColor;background:#ff1744}
.vf-txt{flex:1;display:flex;flex-direction:column;gap:2px}
.vf-txt b{font-size:13px}
.vf-txt small{font-size:10px;opacity:.7}
.vf-state{font-size:11px;font-weight:800;min-width:42px}
.vf-row.on .vf-state{color:#69f0ae}
.vf-row.off .vf-state{color:#ff8a80}
.vf-foot{margin-top:12px;display:flex;justify-content:flex-end}
.vf-alloff{background:#5c1a1a;color:#ffcdd2;border:1px solid #a33;border-radius:8px;padding:8px 12px;font-weight:800;cursor:pointer;font-family:inherit;font-size:12px}
#btnVetoFilter.filter-active{background:#1a3a2a!important;color:#69f0ae!important;border-color:#2a7a4a!important}
`;
      document.head.appendChild(st);
    }
  }
  el.style.display = 'flex';
  VetoFilter._paint();
}

export function closeVetoFilterPanel() {
  const el = document.getElementById('vetoFilterPanel');
  if (el) el.style.display = 'none';
}

export function toggleVetoFilterPanel() {
  const el = document.getElementById('vetoFilterPanel');
  if (el && el.style.display === 'flex') closeVetoFilterPanel();
  else openVetoFilterPanel();
}

if (typeof window !== 'undefined') {
  window.VetoFilter = VetoFilter;
  window.openVetoFilterPanel = openVetoFilterPanel;
  window.closeVetoFilterPanel = closeVetoFilterPanel;
  window.toggleVetoFilterPanel = toggleVetoFilterPanel;
  // paint badge after DOM
  if (document.readyState === 'loading') {
    document.addEventListener('DOMContentLoaded', () => VetoFilter._paint());
  } else {
    setTimeout(() => VetoFilter._paint(), 100);
  }
}



================================================================================
FILE: js\lab\veto-switches.js
SIZE: 4651
SHA256: F0C209BF28A49D0D8468826EA4CD5A1907E2B6E367BE602FE908B93A544559C8
================================================================================
/**
 * js/lab/veto-switches.js
 * وضعیت روشن/خاموش ۴ موتور وتو
 * اگر همه خاموش ذخیره شده باشند → بازیابی پیش‌فرض معقول
 */
const KEY = 'bk_veto_switches_v1';
const KEY_OLD = 'bitking_veto_switches_v1';

export const VETO_DEFS = [
  { id: 'advanced',    title: 'وتوی پیشرفته',  sub: 'HMM + Cross-Asset + Order Book' },
  { id: 'fundamental', title: 'وتوی بنیادی',   sub: 'On-Chain + NLP / احساسات' },
  { id: 'bayesian',    title: 'وتوی بیزی',      sub: 'Bayesian Regime' },
  { id: 'rl',          title: 'وتوی RL',        sub: 'Reinforcement Learning (SOFT)' }
];

/** پیش‌فرض توصیه‌شده: fundamental اغلب نویز دارد → خاموش */
const DEFAULTS = { advanced: true, fundamental: false, bayesian: true, rl: true };

function load() {
  try {
    let raw = localStorage.getItem(KEY);
    if (!raw) raw = localStorage.getItem(KEY_OLD);
    if (!raw) return Object.assign({}, DEFAULTS);
    const o = JSON.parse(raw);
    const merged = Object.assign({}, DEFAULTS, o);
    // اگر هر ۴ تا false باشد (حالت خراب/اشتباه) → بازیابی
    const n = ['advanced', 'fundamental', 'bayesian', 'rl'].filter(function (k) { return !!merged[k]; }).length;
    if (n === 0) {
      console.warn('[VETO-SWITCHES] همه خاموش بود → بازیابی پیش‌فرض advanced+bayesian+rl');
      return Object.assign({}, DEFAULTS);
    }
    return merged;
  } catch (e) {
    return Object.assign({}, DEFAULTS);
  }
}

export const VETO_SWITCHES = load();

export function saveSwitches() {
  try {
    localStorage.setItem(KEY, JSON.stringify(VETO_SWITCHES));
    localStorage.setItem(KEY_OLD, JSON.stringify(VETO_SWITCHES));
  } catch (e) {}
  try {
    window.dispatchEvent(new CustomEvent('VETO_SWITCH_CHANGED', { detail: Object.assign({}, VETO_SWITCHES) }));
  } catch (e) {}
  try { if (typeof window.updateVetoMenuUI === 'function') window.updateVetoMenuUI(); } catch (e) {}
}

const USER_LOCK_KEY = 'bitking_veto_user_lock_v1';

export function isVetoUserLocked() {
  try {
    const raw = localStorage.getItem(USER_LOCK_KEY);
    if (!raw) return false;
    return !!JSON.parse(raw).locked;
  } catch (e) { return false; }
}

export function setVetoUserLock(locked, reason) {
  try {
    localStorage.setItem(USER_LOCK_KEY, JSON.stringify({ locked: !!locked, reason: reason || '', at: Date.now() }));
  } catch (e) {}
  try { window.__vetoUserLocked = !!locked; } catch (e2) {}
}

export function setSwitch(id, on, opts) {
  if (!(id in VETO_SWITCHES)) return;
  opts = opts || {};
  VETO_SWITCHES[id] = !!on;
  saveSwitches();
  if (opts.fromUser) setVetoUserLock(true, 'manual:' + id);
  try {
    window.dispatchEvent(new CustomEvent('VETO_SWITCH_CHANGED', { detail: { id: id, on: !!on } }));
  } catch (e) {}
}

export function toggleSwitch(id) {
  setSwitch(id, !VETO_SWITCHES[id], { fromUser: true });
  console.log('[VETO] manual lock ON ·', id, '=', VETO_SWITCHES[id]);
  return VETO_SWITCHES[id];
}

export function enabledCount() {
  return VETO_DEFS.reduce(function (n, d) { return n + (VETO_SWITCHES[d.id] ? 1 : 0); }, 0);
}

export function setAll(on, opts) {
  opts = opts || {};
  VETO_DEFS.forEach(function (d) { VETO_SWITCHES[d.id] = !!on; });
  saveSwitches();
  if (opts.fromUser !== false) setVetoUserLock(true, on ? 'all_on' : 'all_off');
}

export function restoreDefaults() {
  Object.keys(DEFAULTS).forEach(function (k) { VETO_SWITCHES[k] = DEFAULTS[k]; });
  saveSwitches();
  console.log('[VETO-SWITCHES] restoreDefaults', Object.assign({}, VETO_SWITCHES));
}

export function getSwitches() { return Object.assign({}, VETO_SWITCHES); }

export function vetoAllOn() { setAll(true); }
export function vetoAllOff() { setAll(false); }
export function countOn() { return enabledCount(); }

// ذخیره وضعیت سالم بعد از load (اگر بازیابی شد)
try { saveSwitches(); } catch (e) {}

if (typeof window !== 'undefined') {
  window.VETO_SWITCHES = VETO_SWITCHES;
  window.VETO_DEFS = VETO_DEFS;
  window.setVetoSwitch = setSwitch;
  window.toggleVetoSwitch = toggleSwitch;
  window.saveVetoSwitches = saveSwitches;
  window.enabledVetoCount = enabledCount;
  window.setAllVetoSwitches = setAll;
  window.restoreVetoDefaults = restoreDefaults;
  window.vetoAllOn = vetoAllOn;
  window.vetoAllOff = vetoAllOff;
  window.isVetoUserLocked = isVetoUserLocked;
  window.setVetoUserLock = setVetoUserLock;

  const enabled = enabledCount();
  console.log('[VETO-SWITCHES] ✅ enabled: ' + enabled + '/4', Object.assign({}, VETO_SWITCHES));
}



================================================================================
FILE: js\lab\veto-ui.js
SIZE: 8262
SHA256: 1E6E9CFEAC6989C2A1F5D056EBB2074EC3E57A89C0E8C47CFAB5E27F2C5733EA
================================================================================
/**
 * js/lab/veto-ui.js
 * منوی شیشه‌ای فیلترهای وتو + پروفایل هوشمند جامع (Full Auto)
 */
import { VETO_DEFS, VETO_SWITCHES, toggleSwitch, setAll, enabledCount } from './veto-switches.js';

let _open = false;

function applySmartVetoSwitchProfile(profile) {
  try { if (window.setVetoUserLock) window.setVetoUserLock(false, 'smart_profile'); } catch (e) {}
  Object.keys(profile).forEach(function (id) { VETO_SWITCHES[id] = !!profile[id]; });
  console.log('[SMART-VETO] پروفایل اعمال شد · VETO ' + enabledCount() + '/4 فعال');
  return true;
}

function positionMenu() {
  const menu = document.getElementById('vetoMenu');
  const btn = document.getElementById('btnVetoMenu');
  if (!menu || !btn) return;
  const r = btn.getBoundingClientRect();
  menu.style.top = (r.bottom + 8) + 'px';
  menu.style.right = Math.max(8, window.innerWidth - r.right) + 'px';
  menu.style.left = 'auto';
}

function renderBody() {
  const body = document.getElementById('vetoMenuBody');
  if (!body) return;
  
  // 🆕 دکمه پروفایل هوشمند
  const smartBtnHTML = `
    <button type="button" class="veto-smart-btn" id="btnSmartVeto" onclick="window.applySmartVetoProfile && window.applySmartVetoProfile()">
      🧠 پروفایل هوشمند (بهینه‌سازی کامل)
    </button>
  `;

  body.innerHTML = smartBtnHTML + VETO_DEFS.map(d => {
    const on = !!VETO_SWITCHES[d.id];
    return `
      <div class="veto-row" data-id="${d.id}">
        <div class="info">
          <div class="title">${d.title}</div>
          <div class="sub">${d.sub}</div>
        </div>
        <button type="button"
          class="veto-switch ${on ? 'on' : ''}"
          data-id="${d.id}"
          title="${on ? 'خاموش کن' : 'روشن کن'}"
          aria-pressed="${on}"></button>
      </div>`;
  }).join('');

  body.querySelectorAll('.veto-switch').forEach(btn => {
    btn.addEventListener('click', (e) => {
      e.stopPropagation();
      const id = btn.getAttribute('data-id');
      toggleSwitch(id); // locks user
      renderBody();
      updateBadge();
      try { if (typeof window.labRun === 'function') window.labRun(); } catch (e) {}
    });
  });
}

function updateBadge() {
  const el = document.getElementById('vetoCount');
  if (el) el.textContent = '(' + enabledCount() + '/4)';
}

export function openVetoMenu(ev) {
  const menu = document.getElementById('vetoMenu');
  if (!menu) return;
  _open = true;
  renderBody();
  updateBadge();
  positionMenu();
  menu.style.display = 'block';
}

export function closeVetoMenu() {
  const menu = document.getElementById('vetoMenu');
  if (menu) menu.style.display = 'none';
  _open = false;
}

export function toggleVetoMenu(ev) {
  if (_open) closeVetoMenu();
  else openVetoMenu(ev);
}

export function vetoAllOn()  { setAll(true, { fromUser: true });  renderBody(); updateBadge(); try { window.labRun && window.labRun(); } catch(e){} }
export function vetoAllOff() { setAll(false, { fromUser: true }); renderBody(); updateBadge(); try { window.labRun && window.labRun(); } catch(e){} }

// 🆕 پروفایل هوشمند جامع
window.applySmartVetoProfile = function() {
  try {
    const data = window.S && window.S.candles;
    if (!data || data.length < 50) {
      console.warn('[SMART-VETO] داده کافی نیست');
      return;
    }

    // محاسبه ADX
    const period = 14;
    let smoothTR = 0, smoothPlus = 0, smoothMinus = 0;
    const dxArr = [];
    for (let i = 1; i < data.length; i++) {
      const tr = Math.max(
        data[i].high - data[i].low,
        Math.abs(data[i].high - data[i - 1].close),
        Math.abs(data[i].low - data[i - 1].close)
      );
      const upMove = data[i].high - data[i - 1].high;
      const dnMove = data[i - 1].low - data[i].low;
      const plusDM = (upMove > dnMove && upMove > 0) ? upMove : 0;
      const minusDM = (dnMove > upMove && dnMove > 0) ? dnMove : 0;
      if (i <= period) {
        smoothTR += tr; smoothPlus += plusDM; smoothMinus += minusDM;
        if (i === period) {
          const pdi = smoothTR ? (100 * smoothPlus / smoothTR) : 0;
          const mdi = smoothTR ? (100 * smoothMinus / smoothTR) : 0;
          const sum = pdi + mdi;
          dxArr.push(sum ? 100 * Math.abs(pdi - mdi) / sum : 0);
        }
      } else {
        smoothTR = smoothTR - smoothTR / period + tr;
        smoothPlus = smoothPlus - smoothPlus / period + plusDM;
        smoothMinus = smoothMinus - smoothMinus / period + minusDM;
        const pdi = smoothTR ? (100 * smoothPlus / smoothTR) : 0;
        const mdi = smoothTR ? (100 * smoothMinus / smoothTR) : 0;
        const sum = pdi + mdi;
        dxArr.push(sum ? 100 * Math.abs(pdi - mdi) / sum : 0);
      }
    }
    let adx = 0;
    if (dxArr.length >= period) {
      const slice = dxArr.slice(-period);
      adx = slice.reduce((a, b) => a + b, 0) / period;
    } else if (dxArr.length) {
      adx = dxArr.reduce((a, b) => a + b, 0) / dxArr.length;
    }

    let regime = 'range';
    if (adx >= 25) regime = 'trend';
    else if (adx >= 18) regime = 'weak_trend';

    console.log(`[SMART-VETO] ADX=${adx.toFixed(1)} → رژیم: ${regime}`);

    // تنظیم فیلترها و آستانه‌ها
    if (regime === 'trend') {
      applySmartVetoSwitchProfile({ advanced: true, fundamental: false, bayesian: true, rl: true });
      try {
        const a = document.getElementById('labMinAgree');
        const p = document.getElementById('labMinProb');
        if (a) a.value = "0.45";
        if (p) p.value = "0.50";
      } catch (e) {}
      console.log('[SMART-VETO] ✅ بازار رونددار → آستانه‌ها کاهش یافت (سیگنال‌های قوی بیشتر)');
    } else if (regime === 'weak_trend') {
      applySmartVetoSwitchProfile({ advanced: true, fundamental: false, bayesian: true, rl: false });
      try {
        const a = document.getElementById('labMinAgree');
        const p = document.getElementById('labMinProb');
        if (a) a.value = "0.50";
        if (p) p.value = "0.52";
      } catch (e) {}
      console.log('[SMART-VETO] ⚠️ روند ضعیف → آستانه‌ها متعادل شد');
    } else {
      // رنج: آستانه‌ها سخت‌تر؛ اگر VETO-AI روشن است سوییچ‌ها را دستکاری نکن.
      applySmartVetoSwitchProfile({ advanced: true, fundamental: false, bayesian: true, rl: true });
      try {
        const a = document.getElementById('labMinAgree');
        const p = document.getElementById('labMinProb');
        if (a) a.value = "0.55";
        if (p) p.value = "0.55";
      } catch (e) {}
      console.log('[SMART-VETO] 🔄 بازار رنج → آستانه سخت‌تر · VETO ' + enabledCount() + '/4 فعال');
    }

    try {
      if (typeof window.saveVetoSwitches === 'function') window.saveVetoSwitches();
      else localStorage.setItem('bk_veto_switches_v1', JSON.stringify(VETO_SWITCHES));
    } catch (e) {
      localStorage.setItem('bk_veto_switches_v1', JSON.stringify(VETO_SWITCHES));
    }
    renderBody();
    updateBadge();
    
    try {
      if (typeof window.toast === 'function') {
        window.toast(`پروفایل هوشمند: ${regime === 'trend' ? 'رونددار (تهاجمی)' : regime === 'weak_trend' ? 'روند ضعیف (متعادل)' : 'رنج (محافظه‌کار)'}`, 'ok');
      }
    } catch (e) {}

    try { if (typeof window.labRun === 'function') window.labRun(); } catch (e) {}

  } catch (err) {
    console.warn('[SMART-VETO] خطا:', err);
  }
};

window.toggleVetoMenu = toggleVetoMenu;
window.closeVetoMenu  = closeVetoMenu;
window.vetoAllOn      = vetoAllOn;
window.vetoAllOff     = vetoAllOff;

document.addEventListener('click', (e) => {
  const menu = document.getElementById('vetoMenu');
  const btn = document.getElementById('btnVetoMenu');
  if (!menu || menu.style.display === 'none') return;
  if (menu.contains(e.target) || (btn && btn.contains(e.target))) return;
  closeVetoMenu();
});

window.addEventListener('VETO_SWITCH_CHANGED', updateBadge);
window.addEventListener('resize', () => { if (_open) positionMenu(); });
document.addEventListener('DOMContentLoaded', updateBadge);



================================================================================
FILE: js\lab\whale-danger.js
SIZE: 6507
SHA256: 4DFF854333759BD308D26E95420A0F69E0E2AB3968AAC588950C16A007C612C9
================================================================================
/**
 * whale-danger.js — هشدار نهنگ + لیکوییدیتی خطرناک
 * نمایش واضح: خرید/صعودی ▲ سبز  یا  فروش/نزولی ▼ قرمز + درصد
 */
import { S } from '../core/state.js';

let _lastAlertAt = 0;
const COOLDOWN = 40000;

function showWhaleGlass(html, level, side) {
  let el = document.getElementById('whaleDangerGlass');
  if (!el) {
    el = document.createElement('div');
    el.id = 'whaleDangerGlass';
    el.style.cssText = 'position:fixed;top:70px;left:50%;transform:translateX(-50%);z-index:9998;min-width:300px;max-width:94vw;padding:14px 20px;border-radius:14px;backdrop-filter:blur(12px);font-weight:800;font-size:15px;text-align:center;pointer-events:none;display:none;box-shadow:0 12px 40px rgba(0,0,0,.45);line-height:1.45';
    document.body.appendChild(el);
  }
  const isBuy = side === 'BUY';
  const isSell = side === 'SELL';
  const isHigh = level === 'high';

  if (isBuy) {
    el.style.background = isHigh ? 'rgba(6,78,59,.92)' : 'rgba(6,95,70,.88)';
    el.style.border = '2px solid #22c55e';
    el.style.color = '#bbf7d0';
  } else if (isSell) {
    el.style.background = isHigh ? 'rgba(127,29,29,.92)' : 'rgba(127,29,29,.85)';
    el.style.border = '2px solid #ef4444';
    el.style.color = '#fecaca';
  } else {
    el.style.background = isHigh ? 'rgba(127,29,29,.88)' : 'rgba(120,53,15,.88)';
    el.style.border = isHigh ? '2px solid #ef4444' : '2px solid #f59e0b';
    el.style.color = isHigh ? '#fecaca' : '#fde68a';
  }

  el.style.display = 'block';
  el.style.animation = 'whaleBlink 0.7s ease-in-out infinite';
  el.innerHTML = html;

  if (!document.getElementById('whaleBlinkStyle')) {
    const st = document.createElement('style');
    st.id = 'whaleBlinkStyle';
    st.textContent = '@keyframes whaleBlink{0%,100%{opacity:1}50%{opacity:.55}}';
    document.head.appendChild(st);
  }
  clearTimeout(showWhaleGlass._t);
  showWhaleGlass._t = setTimeout(function () { el.style.display = 'none'; }, 9000);
}

function pctFromWhale(whale, score) {
  // درصد قدرت 0–100
  let p = Math.round(Math.min(99, Math.max(1, Math.abs(+score || 0) * 100)));
  // اگر در detail درصد orderbook هست همان را ترجیح بده
  try {
    const d = String((whale && whale.detail) || '');
    const m = d.match(/(\d{1,3})\s*%/);
    if (m) {
      const v = +m[1];
      if (v >= 1 && v <= 100) p = v;
    }
  } catch (e) {}
  return p;
}

function buildWhaleMsg(whale, score, whaleSide, posAgainst, nearLiq) {
  const pct = pctFromWhale(whale, score);
  const isBuy = whaleSide === 'BUY';
  const isSell = whaleSide === 'SELL';

  let arrow = isBuy ? '▲' : isSell ? '▼' : '◆';
  let arrowColor = isBuy ? '#4ade80' : isSell ? '#f87171' : '#fbbf24';
  let title = isBuy
    ? 'فعالیت نهنگ خرید · صعودی'
    : isSell
      ? 'فعالیت نهنگ فروش · نزولی'
      : 'فعالیت نهنگ';

  let extra = '';
  if (posAgainst) extra = '<div style="margin-top:6px;font-size:13px">🚨 خلاف پوزیشن باز شما</div>';
  else if (nearLiq) extra = '<div style="margin-top:6px;font-size:13px">⚠ نزدیک ناحیه لیکویید</div>';

  const detail = (whale && whale.detail) ? String(whale.detail) : '';
  const detailLine = detail
    ? '<div style="margin-top:4px;font-size:12px;font-weight:600;opacity:.9">' + detail + '</div>'
    : '';

  const html =
    '<div style="display:flex;align-items:center;justify-content:center;gap:10px;flex-wrap:wrap">' +
      '<span style="font-size:22px;color:' + arrowColor + '">' + arrow + '</span>' +
      '<span>🐋 ' + title + '</span>' +
      '<span style="font-size:20px;color:' + arrowColor + '">' + pct + '%</span>' +
      '<span style="font-size:22px;color:' + arrowColor + '">' + arrow + '</span>' +
    '</div>' +
    detailLine + extra;

  const plain =
    (isBuy ? '▲ ' : isSell ? '▼ ' : '') +
    '🐋 ' + title + ' ' + pct + '%' +
    (posAgainst ? ' · خلاف پوزیشن' : '') +
    (nearLiq ? ' · نزدیک لیکویید' : '');

  return { html: html, plain: plain, pct: pct };
}

export function checkWhaleDanger(engines, signal) {
  try {
    const now = Date.now();
    if (now - _lastAlertAt < COOLDOWN) return;
    const whale = (engines || []).find(function (e) {
      return e && (e.whale || (e.name && String(e.name).indexOf('نهنگ') >= 0) || (e.name && String(e.name).toLowerCase().indexOf('whale') >= 0));
    });
    const rawScore = whale ? (+whale.dir || +whale.whaleScore || 0) : 0;
    const score = Math.abs(rawScore);
    const active = whale && (whale.valid || whale.whale || score >= 0.18);
    if (!active && score < 0.15) return;

    const wDir = rawScore;
    let whaleSide = wDir > 0.12 ? 'BUY' : wDir < -0.12 ? 'SELL' : '';
    // اگر detail بگوید ask↑ یا bid↑
    try {
      const d = String((whale && whale.detail) || '');
      if (!whaleSide) {
        if (/ask↑|توزیع|فروش|نزولی/i.test(d)) whaleSide = 'SELL';
        else if (/bid↑|انباشت|خرید|صعودی/i.test(d)) whaleSide = 'BUY';
      }
    } catch (e) {}

    const pos = (S.positions || []).find(function (p) { return p.symbol === (S.symbol || 'BTCUSDT'); });
    let posAgainst = false;
    if (pos && whaleSide) {
      const posSide = pos.qty > 0 ? 'BUY' : 'SELL';
      posAgainst = posSide !== whaleSide;
    }

    const zones = (signal && signal.liquidationZones) || [];
    const nearLiq = zones.some(function (z) { return z && (+z.proximity < 0.008 || +z.distancePct < 0.8); });

    let level = 'mid';
    if (posAgainst || nearLiq || score >= 0.45) level = 'high';

    const built = buildWhaleMsg(whale, score, whaleSide, posAgainst, nearLiq);
    _lastAlertAt = now;
    showWhaleGlass(built.html, level, whaleSide);

    try {
      if (typeof window.toast === 'function') {
        window.toast(built.plain, level === 'high' ? 'er' : (whaleSide === 'BUY' ? 'ok' : 'er'));
      }
    } catch (e) {}

    try {
      window.__lastWhaleDanger = {
        at: Date.now(),
        score: score,
        side: whaleSide,
        pct: built.pct,
        posAgainst: posAgainst,
        nearLiq: nearLiq
      };
    } catch (eW) {}

    console.warn('[WHALE-DANGER]', built.plain, { score: score, whaleSide: whaleSide, pct: built.pct, posAgainst: posAgainst, nearLiq: nearLiq });
  } catch (e) {
    console.warn('[WHALE-DANGER]', e);
  }
}

if (typeof window !== 'undefined') {
  window.checkWhaleDanger = checkWhaleDanger;
}



================================================================================
FILE: js\main.js
SIZE: 30405
SHA256: F5262709B769E0EB208E9CAABC5CCFDF2D0ED1B99D2195337AE8980929AD8E07
================================================================================
import { runIntegrityCheck, downloadIntegrityReport, formatIntegrityReport } from './lab/system-integrity.js';
// js/main.js
import { S } from './core/state.js';
import './core/offline-guard.js';
import './lab/whale-danger.js';
import './lab/brain-bridge.js';
import { initTheme, toggleTheme } from './core/theme.js';
import { loadDemoWallet, saveDemoWallet, toast, fmt, applyHourlyFunding } from './core/utils.js';
import { CFG } from './config/constants.js';
import { FUT_SYMS } from './config/symbols.js';

// Market
import { fetchTicker, updTick, startTickerPolling } from './market/ticker.js';
import { setP } from './market/orderbook.js';
import { loadCandles } from './market/candles.js';

// Chart
import { initChart, setTF as originalSetTF, zoomChart, resetZoom } from './chart/main-chart.js';
import { applyIndicators, toggleInd } from './chart/indicators.js';

// Trading
import { placeOrder, cancelOrder } from './trading/orders.js';
import {
  fillFut, fillSpotLimit, renderAll,
  openPosDrawer, closeDrawer, applyDrawerTPSL, closePosFromDrawer,
  partialClose, closePos, showTab
} from './trading/positions.js';
import { checkStops, attachTPSL, cancelTPSL } from './trading/tpsl.js';
import './trading/position-alerts.js';
import { riskCheckOrder } from './trading/risk.js';

// UI - Order Form
import {
  setSide, setType, setMargin, setPosMode, setLev, updLev,
  setPct, updBtn, updNotional
} from './ui/order-form.js';

// UI - Analysis Modal
import { openAnalysis, closeAnalysis } from './ui/analysis-modal.js';
import './ui/trend-alert.js';

// Chart - Focus
import {
  openFocusChart, closeFocusChart,
  fcZoom, fcReset, fcTogglePred, fcToggleInd, fcSetTF
} from './chart/focus-chart.js';
import { refreshAllPositionLines, schedulePositionLinesRefresh } from './chart/position-lines.js';
import './chart/pred-tester.js';

// Lab
import { openLab, closeLab, labRun } from './lab/lab-core.js?v=1204-of2';
import {
  openWalkForwardPanel,
  closeWalkForwardPanel,
  executeWalkForwardFromUI,
  runWalkForward,
  runLeakageAudit,
  setBacktestSticker
} from './lab/lab-walkforward.js';
import { checkModels, modelStatusText, ModelBridge } from './lab/model-bridge.js';
import { startBTScan, stopBTScan, toggleBTScan, BTScan, SCAN_TFS, getBtHistory, getBtStats } from './lab/bt-scanner.js';
import './lab/smart-bt-scanner.js?v=1204-local';
import('./lab/smart-bt-scanner.js?v=1204-local').then(m => {
  if (m) {
    window.startSmartBT = m.startSmartBT;
    window.stopSmartBT = m.stopSmartBT;
    window.toggleSmartBT = m.toggleSmartBT;
    window.getSmartStats = m.getSmartStats;
    window.getAllSmartBest = m.getAllSmartBest;
    window.compareBestWithCurrent = m.compareBestWithCurrent;
    window.getSmartHistory = m.getSmartHistory;
    console.log('[SMART-BT] linked to window');
  }
}).catch(e => console.warn('[SMART-BT] link failed', e));
import { initSmartTf, updateSmartTfBadge, isCurrentTfAcceptable, switchToBestTf, SmartTF } from './lab/smart-tf.js';
import { startStratEvo, StratEvo, getStratHistory, getStratStats } from './lab/strategy-evolver.js';
import { applyActiveStrategy } from './lab/strategy-evolver.js';
import { initQualityMode, QualityMode, qualityGate } from './lab/quality-mode.js';
import { initMetaHist, trainMetaFromHistory, MetaHist } from './lab/meta-train-hist.js?v=1204-local';
import { initFeedBoost, FeedBoost } from './lab/feed-boost.js';
import { startBooktTrainer, getBooktHistory, getBooktStats, BooktTrainer } from './lab/bookt-trainer.js';
import { initSmartBootstrap, runSmartBootstrap } from './lab/smart-bootstrap.js';
import { initUiZoom, uiZoomStep, uiZoomReset } from './ui/ui-zoom.js';
import { openResearchPanel, closeResearchPanel, loadKnowledgeBase, runResearchExperiment, startWorkerLearning, stopWorkerLearning, toggleWorkerLearning, updateWorkerButton, refreshResearchUI } from './lab/research-worker.js';
import { startDetective, openDetectivePanel, closeDetectivePanel, runDetectiveAudit, clearDetectiveIssues, exportLearningLog, renderDetectivePanel } from './lab/system-detective.js';
import { newEngines } from './lab/lab-engines.js';
import { enginesV6 } from './lab/lab-engines-v6.js';
import { startVetoAI } from './lab/veto-ai.js';
import {
  initSymSearch, fillSymbols, changeSymbol,
  pickSymbol, renderSymDropdown
} from './ui/symbol-search.js';
import {
  startVolRadar, volScanNow, onVolSelect,
  volTradeSelected, toggleVolRadar as _toggleVolRadar
} from './bots/vol-radar.js';
import {
  startSignalWatch, stopSignalWatch, testSigAlert
} from './bots/signal-watch.js';
import { onLabSignalUpdate, StrongBot } from './bots/strong-signal-bot.js';
import { calibrateBTC, BooktCal, loadCalibration } from './lab/bookt-calibrate.js';
import { finalizePrecisionSignal, recordTradeResult, Precision, getLearningLog, loadLearning } from './lab/lab-precision.js';
import { buildHistoricalFlow, histFlowSummary, enrichWithAggTrades, OrderFlowHist } from './lab/order-flow-hist.js';
import { runSystemSelfTest } from './lab/system-selftest.js';
import { runCandleAutoTest, openAdvancedPanel, updateAdvUI, startForwardTest, trainMetaFromOutcomes, Advanced, recordForwardOutcome } from './lab/lab-advanced.js';
import { connectAI, generateWeeklyReport, openAIOpsPanel, startAIOpsSchedulers, exportLearningBackup, checkMTFAlignment, AIOps, aiReviewCurrent, aiVoteOnSetup, aiGateSignal } from './lab/lab-ai-ops.js';
import {
  connectAPI, switchToDemo, refreshTdBalance, saveApiKeys, initApiPanel, openApiConnectPanel, closeApiConnectPanel, saveApiKeysFromModal, connectAPIFromModal, setApiStatusUI
} from './ui/api-panel.js';
import { EV, on } from './core/events.js';
import './bots/auto-trader.js';
import './bots/auto-mini.js';

console.log('🚀 ♛ BitKing Pro booting...');

const setTF = function(...args) {
  if (typeof originalSetTF === 'function') {
    originalSetTF(...args);
  }
  setTimeout(() => {
    if (window.__currentSignal && typeof window.updateNextCandlePrediction === 'function') {
      window.updateNextCandlePrediction(window.__currentSignal);
    }
  }, 100);
};

// 🆕 همگام‌سازی وضعیت دکمه‌های اندیکاتور با S.inds
function syncIndicatorButtons() {
  document.querySelectorAll('.ind-bar button[data-ind]').forEach(btn => {
    const indName = btn.getAttribute('data-ind');
    if (indName && S.inds[indName] !== undefined) {
      btn.classList.toggle('on', S.inds[indName]);
      btn.setAttribute('aria-pressed', String(!!S.inds[indName]));
    }
  });
}

document.addEventListener('visibilitychange', function () {
  if (document.hidden) {
    try { if (window.BTScan && window.BTScan.running && typeof window.stopBTScan === 'function') {} } catch (e) {}
  }
});

window.toggleVolRadar = function () {
  const el = document.getElementById('volRadar');
  if (!el) return;
  const isHidden = el.style.display === 'none' || !el.style.display;
  if (isHidden) {
    el.style.display = 'block';
    el.classList.remove('collapsed');
  } else {
    el.style.display = 'none';
  }
};

console.log('✅ toggleVolRadar force-bound');

initTheme();
loadDemoWallet();
window.newEngines = [...(newEngines || []), ...(enginesV6 || [])];
window.enginesV6 = enginesV6;

const themeBtn = document.getElementById('themeBtn');
if (themeBtn) {
  themeBtn.textContent = document.documentElement.getAttribute('data-theme') === 'dark' ? '🌙' : '☀️';
}

window.setMarket = function (m) {
  S.market = m;
  document.body.classList.remove('mode-futures', 'mode-spot');
  document.body.classList.add(m === 'futures' ? 'mode-futures' : 'mode-spot');

  const btnFut = document.getElementById('btnFut');
  const btnSpot = document.getElementById('btnSpot');
  if (btnFut)  btnFut.className  = m === 'futures' ? 'on' : '';
  if (btnSpot) btnSpot.className = m === 'spot'    ? 'on' : '';

  const badge = document.getElementById('modeBadgeLabel');
  if (badge) {
    badge.textContent = m === 'futures' ? 'فیوچرز' : 'اسپات';
    badge.className = 'badge ' + (m === 'futures' ? 'fut' : 'spt');
  }

  const title = document.getElementById('accTitle');
  if (title) title.textContent = m === 'futures' ? 'ثبت سفارش فیوچرز' : 'ثبت سفارش اسپات';

  if (typeof updBtn === 'function') updBtn();
  if (typeof updNotional === 'function') updNotional();

  if (typeof fillSymbols === 'function') {
    try { fillSymbols(); } catch (e) {}
  }

  if (m === 'spot') {
    const ordBtn = document.querySelectorAll('.tabs button')[1];
    if (typeof showTab === 'function') showTab('ord', ordBtn);
  } else {
    const posBtn = document.getElementById('tabPosBtn');
    if (typeof showTab === 'function') showTab('pos', posBtn);
  }

  toast('بازار: ' + (m === 'futures' ? 'فیوچرز' : 'اسپات'));
};

window.resetDemo = function () {
  if (!confirm('ریست کامل دمو؟ موجودی، پوزیشن‌ها، تاریخچه و آمار سود/زیان AUTO پاک می‌شود.')) return;

  try { if (typeof window.stopAutoTrade === 'function') window.stopAutoTrade(); } catch (e) {}

  S.wallet = 10000;
  S.baseBal = {};
  S.positions = [];
  S.orders = [];
  S.history = [];
  S.tpsl = [];
  S.assets = {};
  S.selectedPos = null;
  S.oid = 1000;

  try {
    localStorage.removeItem('td_demo_state_v1');
    localStorage.removeItem('td_demo_wallet');
    localStorage.removeItem('at_learn_v1');
  } catch (e) {}
  saveDemoWallet(10000);

  try {
    if (typeof window.resetAutoStats === 'function') window.resetAutoStats();
    else if (typeof window.resetAutoLearn === 'function') window.resetAutoLearn();
  } catch (e) {}

  if (typeof renderAll === 'function') renderAll();
  if (typeof closeDrawer === 'function') {
    try { closeDrawer(); } catch (e) {}
  }

  window.setMarket(S.market);
  toast('ریست دمو · موجودی 10,000 · PnL/آموزش صفر شد');
};

window.openBalanceModal = function () {
  if (S.mode !== 'demo') { toast('در حالت Live موجودی از صرافی میاد', 'er'); return; }
  const modal = document.getElementById('balanceModal');
  if (!modal) return;
  const input = document.getElementById('balInput');
  const cur = document.getElementById('balCurrent');
  if (input) {
    input.value = S.wallet;
    setTimeout(() => { input.focus(); input.select(); }, 60);
  }
  if (cur) {
    cur.textContent = Number(S.wallet).toLocaleString('en-US', { minimumFractionDigits: 2, maximumFractionDigits: 2 });
  }
  modal.classList.add('open');
};

window.closeBalanceModal = function () {
  const modal = document.getElementById('balanceModal');
  if (modal) modal.classList.remove('open');
};

window.setBalPreset = function (val) {
  const input = document.getElementById('balInput');
  if (input) { input.value = val; input.focus(); }
};

window.adjustBal = function (delta) {
  const input = document.getElementById('balInput');
  if (!input) return;
  const cur = parseFloat(input.value) || 0;
  const next = Math.max(0, cur + delta);
  input.value = next;
  input.focus();
};

window.applyBalanceModal = function () {
  const input = document.getElementById('balInput');
  if (!input) return;
  const n = parseFloat(input.value);
  if (isNaN(n) || n < 0) { toast('عدد نامعتبر', 'er'); return; }
  S.wallet = n;
  saveDemoWallet(n);
  if (typeof renderAll === 'function') renderAll();
  toast('💰 موجودی دمو: ' + n.toLocaleString('en-US') + ' USDT');
  closeBalanceModal();
};

window.toggleDebugPanel = function () {
  const panel = document.getElementById('debugPanel');
  if (!panel) return;
  if (panel.style.display === 'none' || !panel.style.display) {
    panel.style.display = 'block';
    refreshDebug();
  } else {
    panel.style.display = 'none';
  }
};

window.refreshDebug = function () {
  const el = document.getElementById('debugContent');
  if (!el) return;

  const upnl = (S.positions || []).reduce((sum, p) => {
    const mark = (p.symbol === S.symbol ? S.mark : S.last) || p.entry;
    return sum + p.qty * (mark - p.entry);
  }, 0);

  const used = (S.positions || []).reduce((sum, p) => {
    return sum + Math.abs(p.qty * p.entry) / p.leverage;
  }, 0);

  const row = (label, value, color) =>
    '<div style="display:flex;justify-content:space-between;padding:3px 0;border-bottom:1px dashed var(--bd)">' +
      '<span style="color:var(--tx2)">' + label + '</span>' +
      '<b style="color:' + (color || 'var(--tx)') + '">' + value + '</b>' +
    '</div>';

  let html = '';

  html += '<div style="color:var(--ac);font-weight:800;margin-bottom:6px">💰 حساب</div>';
  html += row('موجودی', fmt(S.wallet, 4), 'var(--ac)');
  html += row('PnL باز', (upnl >= 0 ? '+' : '') + fmt(upnl, 4), upnl >= 0 ? 'var(--gn)' : 'var(--rd)');
  html += row('مارجین', fmt(used, 4), 'var(--yl)');

  html += '<div style="color:var(--ac);font-weight:800;margin:10px 0 6px">📊 معاملات</div>';
  html += row('پوزیشن‌ها', (S.positions || []).length, S.positions.length > 0 ? 'var(--gn)' : 'var(--tx2)');
  html += row('سفارشات باز', (S.orders || []).length, S.orders.length > 0 ? 'var(--yl)' : 'var(--tx2)');
  html += row('تاریخچه', (S.history || []).length, 'var(--tx)');
  html += row('TP/SL فعال', (S.tpsl || []).filter(t => t.status === 'ACTIVE').length, 'var(--tx)');

  html += '<div style="color:var(--ac);font-weight:800;margin:10px 0 6px">🌐 بازار</div>';
  html += row('نماد', typeof S.symbol === 'string' ? S.symbol : (S.symbol?.symbol || String(S.symbol)), 'var(--tx)');
  html += row('قیمت', fmt(S.last, S.last < 10 ? 4 : 2), 'var(--gn)');
  html += row('منبع قیمت', S.mode === 'live' ? 'Live' : 'Binance', S.mode === 'live' ? 'var(--gn)' : 'var(--tx)');
  html += row('بازار', S.market === 'futures' ? 'فیوچرز' : 'اسپات', 'var(--tx)');
  html += row('حالت', S.mode === 'demo' ? 'دمو' : 'Live', S.mode === 'demo' ? 'var(--yl)' : 'var(--gn)');

  html += '<div style="color:var(--tx3);font-weight:800;margin:10px 0 6px">🔌 API غیرفعال (BitKing Pro)</div>';
  const statusEl = document.getElementById('apiStatus');
  html += row('وضعیت', statusEl ? statusEl.textContent : '—',
    statusEl && statusEl.textContent.includes('متصل') ? 'var(--gn)' : 'var(--tx2)');
  html += row('اتصال', window.TD && window.TD.connected ? '✅' : '❌',
    window.TD && window.TD.connected ? 'var(--gn)' : 'var(--rd)');
  html += row('Base فعال', window.TD && window.TD.activeBase ? window.TD.activeBase.replace('https://','') : '—', 'var(--tx)');

  html += '<div style="color:var(--ac);font-weight:800;margin:10px 0 6px">🔔 Signal Watch</div>';
  html += row('وضعیت', 'فعال', 'var(--gn)');

  html += '<div style="color:var(--ac);font-weight:800;margin:10px 0 6px">🔬 Lab Engines</div>';
  const engCount = Array.isArray(window.newEngines) ? window.newEngines.length : 0;
  html += row('newEngines', engCount > 0 ? '✅ ' + engCount + ' موتور' : '❌ undefined',
    engCount > 0 ? 'var(--gn)' : 'var(--rd)');

  try {
    const btStats = window.getBtStats ? window.getBtStats() : null;
    if (btStats) {
      html += '<div style="color:var(--ac);font-weight:800;margin:10px 0 6px">📊 BT-SCAN</div>';
      html += row('وضعیت', btStats.running ? 'روشن' : 'خاموش', btStats.running ? 'var(--gn)' : 'var(--tx2)');
      html += row('دورها', btStats.rounds, 'var(--tx)');
      html += row('Promotes', btStats.promotes, 'var(--gn)');
      html += row('Rejects', btStats.rejects, 'var(--rd)');
    }
  } catch (e) {}

  try {
    const seStats = window.getStratStats ? window.getStratStats() : null;
    if (seStats) {
      html += '<div style="color:var(--ac);font-weight:800;margin:10px 0 6px">🧬 STRAT-EVO</div>';
      html += row('Gen', seStats.gen, 'var(--tx)');
      html += row('Promotes', seStats.promotes, 'var(--gn)');
      html += row('Rejects', seStats.rejects, 'var(--rd)');
      html += row('Last Eval', (seStats.lastEvalMs || 0) + 'ms', 'var(--tx)');
    }
  } catch (e) {}

  try {
    const btStats2 = window.getBooktStats ? window.getBooktStats() : null;
    if (btStats2) {
      html += '<div style="color:var(--ac);font-weight:800;margin:10px 0 6px">🧠 BOOKT-TRAINER</div>';
      html += row('آخرین آموزش', btStats2.lastTrain ? new Date(btStats2.lastTrain).toLocaleTimeString('fa-IR') : '—', 'var(--tx)');
      html += row('آخرین دقت', btStats2.lastAcc != null ? (btStats2.lastAcc * 100).toFixed(1) + '%' : '—', 'var(--gn)');
    }
  } catch (e) {}

  if (S._lastError) {
    html += '<div style="color:var(--ac);font-weight:800;margin:10px 0 6px">⚠️ آخرین خطا</div>';
    html += '<div style="padding:6px 8px;background:var(--rdb);border-radius:5px;color:var(--rd);font-size:10px">' + S._lastError + '</div>';
  }

  el.innerHTML = html;
};

window.debugClearAll = function () {
  if (!confirm('همه پوزیشن‌ها، سفارشات و تاریخچه پاک شود؟ (موجودی حفظ می‌شود)')) return;
  S.positions = []; S.orders = []; S.history = []; S.tpsl = [];
  saveDemoWallet();
  if (typeof renderAll === 'function') renderAll();
  refreshDebug();
  toast('همه معاملات پاک شد · موجودی: ' + fmt(S.wallet, 2));
};

window.debugQuickTest = async function () {
  const qtyEl = document.getElementById('orderQty');
  const oldQty = qtyEl ? qtyEl.value : null;
  if (qtyEl) qtyEl.value = '0.001';
  const oldSide = S.side;
  const oldType = S.type;
  S.side = 'BUY';
  S.type = 'MARKET';
  try {
    if (typeof placeOrder === 'function') {
      await placeOrder();
      toast('⚡ سفارش تست Market اجرا شد');
    }
  } catch (e) {
    console.warn(e);
    toast('خطا در تست: ' + (e.message || e), 'er');
  }
  S.side = oldSide;
  S.type = oldType;
  if (qtyEl && oldQty !== null) qtyEl.value = oldQty;
  refreshDebug();
};

Object.assign(window, {
  toggleTheme,
  updTick, setP,
  applyIndicators, toggleInd, 
  setTF,
  zoomChart, resetZoom,
  placeOrder, cancelOrder, checkStops, renderAll,
  openPosDrawer, closeDrawer, applyDrawerTPSL, closePosFromDrawer,
  partialClose, closePos, showTab, cancelTPSL,
  attachTPSL, riskCheckOrder, fillFut, fillSpotLimit,
  setSide, setType, setMargin, setPosMode, setLev, updLev,
  setPct, updBtn, updNotional,
  openAnalysis, closeAnalysis,
  openFocusChart, closeFocusChart,
  fcZoom, fcReset, fcTogglePred, fcToggleInd, fcSetTF,
  openLab, closeLab, labRun, loadCandles,
  openWalkForwardPanel, closeWalkForwardPanel, executeWalkForwardFromUI,
  setBacktestSticker,
  startBTScan, stopBTScan, toggleBTScan, BTScan, getBtHistory, getBtStats,
  openResearchPanel, closeResearchPanel, runResearchExperiment, refreshResearchUI, loadKnowledgeBase, toggleWorkerLearning,
  onLabSignalUpdate, calibrateBTC, BooktCal, finalizePrecisionSignal, recordTradeResult, Precision, getLearningLog, runSystemSelfTest, runCandleAutoTest, openAdvancedPanel, updateAdvUI, startForwardTest, trainMetaFromOutcomes, Advanced, recordForwardOutcome, connectAI, generateWeeklyReport, openAIOpsPanel, startAIOpsSchedulers, exportLearningBackup, checkMTFAlignment, AIOps, aiReviewCurrent, aiVoteOnSetup, aiGateSignal,
  checkModels, modelStatusText, ModelBridge,
  runWalkForward, runLeakageAudit,
  initSymSearch, fillSymbols, changeSymbol,
  pickSymbol, renderSymDropdown,
  startVolRadar, volScanNow, onVolSelect, volTradeSelected,
  startSignalWatch, stopSignalWatch, testSigAlert,
  openBalanceModal: window.openBalanceModal,
  closeBalanceModal: window.closeBalanceModal,
  setBalPreset: window.setBalPreset,
  adjustBal: window.adjustBal,
  applyBalanceModal: window.applyBalanceModal,
  toggleDebugPanel: window.toggleDebugPanel,
  refreshDebug: window.refreshDebug,
  debugClearAll: window.debugClearAll,
  debugQuickTest: window.debugQuickTest,
  getStratHistory, getStratStats,
  startBooktTrainer, getBooktHistory, getBooktStats, BooktTrainer,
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
  S
});

window.toggleUiOnMenu = function(ev) {
  const menu = document.getElementById('uiOnMenu');
  if (!menu) return;
  if (menu.style.display === 'block') { menu.style.display = 'none'; return; }
  
  const tMenu = document.getElementById('testNoMenu');
  if (tMenu) tMenu.style.display = 'none';

  const r = document.getElementById('btnUiOnMenu').getBoundingClientRect();
  menu.style.top = (r.bottom + 8) + 'px';
  menu.style.right = Math.max(8, window.innerWidth - r.right) + 'px';
  menu.style.display = 'block';
};

window.toggleTestNoMenu = function(ev) {
  const menu = document.getElementById('testNoMenu');
  if (!menu) return;
  if (menu.style.display === 'block') { menu.style.display = 'none'; return; }

  const uMenu = document.getElementById('uiOnMenu');
  if (uMenu) uMenu.style.display = 'none';

  const r = document.getElementById('btnTestNoMenu').getBoundingClientRect();
  menu.style.top = (r.bottom + 8) + 'px';
  menu.style.right = Math.max(8, window.innerWidth - r.right) + 'px';
  menu.style.display = 'block';
};

document.addEventListener('click', (e) => {
  const uMenu = document.getElementById('uiOnMenu');
  const tMenu = document.getElementById('testNoMenu');
  const uBtn = document.getElementById('btnUiOnMenu');
  const tBtn = document.getElementById('btnTestNoMenu');
  
  if (uMenu && uMenu.style.display === 'block' && !uMenu.contains(e.target) && (!uBtn || !uBtn.contains(e.target))) {
    uMenu.style.display = 'none';
  }
  if (tMenu && tMenu.style.display === 'block' && !tMenu.contains(e.target) && (!tBtn || !tBtn.contains(e.target))) {
    tMenu.style.display = 'none';
  }
});

on(EV.TICKER_UPDATE, () => {
  try { checkStops(); } catch (e) { console.warn('checkStops', e); }
  try { renderAll(); } catch (e) { console.warn('renderAll', e); }
  try { updNotional(); } catch (e) {}
});

document.addEventListener('DOMContentLoaded', () => {
  const qtyEl = document.getElementById('orderQty');
  const priceEl = document.getElementById('orderPrice');
  if (qtyEl)   qtyEl.addEventListener('input', updNotional);
  if (priceEl) priceEl.addEventListener('input', () => {
    priceEl.dataset.auto = '0';
    updNotional();
  });
});

document.addEventListener('keydown', (e) => {
  const modal = document.getElementById('balanceModal');
  const modalOpen = modal && modal.classList.contains('open');

  if (e.ctrlKey && e.shiftKey && (e.key === 'M' || e.key === 'm')) {
    e.preventDefault();
    if (modalOpen) window.closeBalanceModal();
    else window.openBalanceModal();
    return;
  }
  if (e.ctrlKey && e.shiftKey && (e.key === 'A' || e.key === 'a')) {
    e.preventDefault();
    if (typeof openAnalysis === 'function') openAnalysis();
    return;
  }
  if (e.ctrlKey && e.shiftKey && (e.key === 'L' || e.key === 'l')) {
    e.preventDefault();
    if (typeof openLab === 'function') openLab();
    return;
  }
  if (e.key === 'F9') { e.preventDefault(); window.toggleDebugPanel(); return; }
  if (e.key === 'F10') { e.preventDefault(); if (typeof window.toggleVolRadar === 'function') window.toggleVolRadar(); return; }
  if (modalOpen && e.key === 'Escape') { window.closeBalanceModal(); return; }
  if (modalOpen && e.key === 'Enter') {
    const input = document.getElementById('balInput');
    if (document.activeElement === input) { e.preventDefault(); window.applyBalanceModal(); }
  }
});

setInterval(() => {
  const panel = document.getElementById('debugPanel');
  if (panel && panel.style.display === 'block') {
    try { window.refreshDebug(); } catch (e) {}
  }
}, 1000);

window.addEventListener('error', (e) => {
  S._lastError = (e.message || String(e.error)) + ' @ ' + (e.filename || '').split('/').pop() + ':' + e.lineno;
});
window.addEventListener('unhandledrejection', (e) => {
  S._lastError = 'Promise: ' + (e.reason && e.reason.message ? e.reason.message : String(e.reason));
});

(async function boot() {
  console.log('✅ symbols:', FUT_SYMS.length);

  try {
    initApiPanel();
    console.log('🔌 API panel ready');
  } catch (e) { console.warn('initApiPanel', e); }

  initChart();
  try { schedulePositionLinesRefresh(); } catch (e) {}

  console.log('📡 fetching BTCUSDT ticker...');
  await fetchTicker();
  console.log('💰 price:', S.last);

  console.log('🕯️ loading candles...');
  await loadCandles();
  console.log('🕯️ candles:', S.candles.length);

  try {
    initSymSearch();
    fillSymbols();
    console.log('🔍 Symbol search ready');
  } catch (e) { console.warn('initSymSearch', e); }

  // 🆕 همگام‌سازی اولیه دکمه‌های اندیکاتور
  syncIndicatorButtons();
  console.log('🎨 Indicator buttons synced');

  startTickerPolling();
  renderAll();
  try { setBacktestSticker('ready', 'آماده'); } catch (e) {}
  try { loadKnowledgeBase().then(function(){ console.log('[RW] knowledge base ready'); try { updateWorkerButton(); } catch (e2) {} });
  try {
    setTimeout(function(){ try { runSystemSelfTest(); } catch(e){} try { runCandleAutoTest(); updateAdvUI(); } catch(e2){} try { startAIOpsSchedulers(); } catch(e3){} }, 3000);
    loadCalibration();
    setTimeout(function () {
      if (S.candles && S.candles.length >= 100) {
        calibrateBTC(S.tf || '15m').then(function (r) {
          if (r && r.ok) console.log('[CAL] auto', r);
        });
      }
    }, 8000);
  } catch (eCal) { console.warn('cal', eCal); } } catch (e) {}
  try { startDetective(); } catch (e) { console.warn('detective', e); }
  try { initSmartTf(); } catch (e) { console.warn('smart-tf', e); }
  try { initSmartBootstrap(); window.runSmartBootstrap = runSmartBootstrap; } catch (e) { console.warn('smart-boot', e); }
  
  try {
    window.__TABDEAL_PERF = window.__TABDEAL_PERF || {};
    // سبک‌سازی مرورگر: کار سنگین‌تر با فاصله بیشتر
    if (!window.__TABDEAL_PERF.POP_SIZE) window.__TABDEAL_PERF.POP_SIZE = 6;
    if (!window.__TABDEAL_PERF.GAP_MS) window.__TABDEAL_PERF.GAP_MS = 28000;
    if (!window.__TABDEAL_PERF.GAP_HIDDEN_MS) window.__TABDEAL_PERF.GAP_HIDDEN_MS = 90000;
    if (!window.__TABDEAL_PERF.SCAN_GAP_MS) window.__TABDEAL_PERF.SCAN_GAP_MS = 22000;
    if (!window.__TABDEAL_PERF.ROUND_PAUSE_MS) window.__TABDEAL_PERF.ROUND_PAUSE_MS = 45000;

    try { import('./lab/strat-evo-bridge.js').catch(function(){}); } catch (eBr0) {}
    startStratEvo();
    console.log('[PERF] StratEvo GAP=', window.__TABDEAL_PERF.GAP_MS, 'pop=', window.__TABDEAL_PERF.POP_SIZE, '· browser-light');
  } catch (e) { console.warn('strat-evo', e); }

  try { window.labRun = labRun; window.applyActiveStrategy = applyActiveStrategy; window.StratEvo = StratEvo; } catch (e0) {}
  try { initQualityMode(); } catch (e) { console.warn('quality', e); }
  try { initUiZoom(); } catch (e) { console.warn('ui-zoom', e); }
  try { initMetaHist(); } catch (e) { console.warn('meta-hist', e); }
  try { initFeedBoost(); } catch (e) { console.warn('feed', e); }
  try { startBooktTrainer(); console.log('🧠 bookt-trainer started'); } catch (e) { console.warn('bookt-trainer', e); }
  try { startVetoAI(); } catch (e) { console.warn('veto-ai', e); }

  try {
    window.downloadIntegrityReport = downloadIntegrityReport;
    window.formatIntegrityReport = formatIntegrityReport;
    window.runIntegrityCheck = runIntegrityCheck;
    setTimeout(function(){ runIntegrityCheck(); }, 3500);
  } catch (e) {}

  try {
    checkModels().then(function (st) {
      console.log('🧠 Models:', modelStatusText(), st);
      if (st && st.ok) toast('مدل‌ها آنلاین · ' + modelStatusText());
      else console.log('🧠 Models offline — baseline test.zip فعال است.');
    }).catch(function () {});
  } catch (e) {}

  window.setMarket('futures');

  try { startVolRadar(); console.log('📡 Vol radar ready'); } catch (e) {}
  try {
    buildHistoricalFlow(S.candles || []);
    window.OrderFlowHist = OrderFlowHist;
    window.histFlowSummary = histFlowSummary;
    enrichWithAggTrades(S.symbol || 'BTCUSDT').then(function (x) {
      if (x) console.log('[OF] aggTrades live', x.imbalance);
    }).catch(function () {});
    setInterval(function () {
      try {
        if (S.candles && S.candles.length) buildHistoricalFlow(S.candles);
        enrichWithAggTrades(S.symbol || 'BTCUSDT');
      } catch (e) {}
    }, 60000);
    console.log('[OF] historical flow ready · bars=', (OrderFlowHist.series || []).length);
  } catch (eOf) { console.warn('order-flow', eOf); }
  try { startSignalWatch(); console.log('🔔 Signal watch ready'); } catch (e) {}

  console.log('🔬 Lab Engines:', window.newEngines ? window.newEngines.length + ' engines' : 'NOT loaded');

  const priceEl = document.getElementById('orderPrice');
  if (priceEl && S.last) {
    priceEl.value = S.last.toFixed(S.last < 10 ? 4 : 2);
    priceEl.dataset.auto = '1';
  }
  updNotional();

  const openPos = (S.positions || []).length;
  const openOrd = (S.orders || []).length;
  if (openPos || openOrd) {
    console.log('📂 Restored open positions:', openPos, 'orders:', openOrd, 'wallet:', S.wallet);
    try { checkStops(); } catch (e) {}
    toast('📂 ' + openPos + ' پوزیشن باز بازیابی شد · موجودی ' +
      Number(S.wallet).toLocaleString('en-US', { maximumFractionDigits: 2 }) + ' USDT');
  } else {
    console.log('💰 Demo wallet:', S.wallet);
  }

  setInterval(() => {
    try { if (S.mode === 'demo') saveDemoWallet(); } catch (e) {}
  }, 30000);

  const fundMs = (CFG && CFG.FUNDING_INTERVAL_MS) || (60 * 60 * 1000);
  setInterval(() => {
    try {
      if (S.mode !== 'demo') return;
      if (!(S.positions || []).length) return;
      const paid = applyHourlyFunding();
      if (Math.abs(paid) > 1e-8) {
        try { renderAll(); } catch (e) {}
        toast('💸 فاندینگ ساعتی: ' + (paid > 0 ? '−' : '+') + Math.abs(paid).toFixed(4) + ' USDT');
      }
    } catch (e) { console.warn('funding', e); }
  }, fundMs);

  window.addEventListener('beforeunload', () => {
    try { if (S.mode === 'demo') saveDemoWallet(); } catch (e) {}
  });

  console.log('🎉 Phase 8 OK — API ready · Demo persistence ON');
  console.log('💡 میانبرها: F9 دیباگ | F10 رادار | Ctrl+Shift+M موجودی | Ctrl+Shift+A تحلیل | Ctrl+Shift+L Lab');
})();



================================================================================
FILE: js\market\candles.js
SIZE: 18821
SHA256: 5B01A9E60B41BD71EB68C1C68FE84BD2D8A9D79A05D287A9654878CF77FEE669
================================================================================
function sanitizeBar(c){
  if(!c)return null;
  let time=null;
  const t=c.time;
  if(typeof t==='number'&&isFinite(t)) time=Math.floor(t);
  else if(typeof t==='string'&&t!==''&&isFinite(+t)) time=Math.floor(+t);
  else if(t&&typeof t==='object'){
    if(t.time!=null&&isFinite(+t.time)) time=Math.floor(+t.time);
    else if(t.year!=null) time=Math.floor(Date.UTC(t.year,(t.month||1)-1,t.day||1)/1000);
  } else if(t!=null&&isFinite(+t)) time=Math.floor(+t);
  const o=+c.open,h=+c.high,l=+c.low,cl=+c.close;
  if(time==null||!isFinite(time)||![o,h,l,cl].every(x=>isFinite(x)))return null;
  return{time,open:o,high:Math.max(h,o,cl),low:Math.min(l,o,cl),close:cl};
}

function normalizedBars(candles) {
  const byTime = new Map();
  for (const c of (candles || [])) {
    const b = sanitizeBar(c);
    if (b) byTime.set(b.time, b);
  }
  return Array.from(byTime.values()).sort((a, b) => a.time - b.time);
}

function focusChartReady() {
  const modal = typeof document !== 'undefined' && document.getElementById('focusModal');
  return !!(S.focusChart && modal && modal.classList.contains('open'));
}

/**
 * js/market/candles-v2.js
 * Tabdeal Pro Terminal — دریافت و مدیریت کندل‌ها
 */

import { S } from '../core/state.js';
import { API, TF_SEC, CFG } from '../config/constants.js';
import { fetchJson } from '../core/utils.js';
import { openWs, closeWs } from './websocket.js';
import { applyIndicators } from '../chart/indicators.js';
import { TD } from '../api/tabdeal-client-v2.js';

// ⭐ چک کن Live هستیم
function isLive() {
  return (TD && TD.connected) || (S && S.mode === 'live');
}

function klineUrls(symbol, interval, limit) {
  const q = 'symbol=' + symbol + '&interval=' + interval + '&limit=' + limit;
  const urls = API.BINANCE_KLINE.map(u => u + '?' + q);
  if (S.market === 'futures') {
    urls.unshift('https://fapi.binance.com/fapi/v1/klines?' + q);
  }
  return urls;
}

export async function loadCandles() {
  const loading = document.getElementById('chartLoading');
  if (loading) loading.style.display = 'flex';

  const status = document.getElementById('chartStatus');
  if (status) status.textContent = 'بارگذاری...';

  closeWs();

  try {
    const limit = CFG.KLINE_LIMIT;
    let d = null;
    let src = '';

    const urls = klineUrls(S.symbol, S.tf, limit);
    for (const u of urls) {
      try {
        const r = await fetchJson(u, 10000);
        if (Array.isArray(r) && r.length) {
          d = r;
          src = u;
          break;
        }
      } catch (e) {}
    }

    if (!d || !d.length) throw new Error('no klines');

    S.candles = d.map(k => ({
      time:   Math.floor(k[0] / 1000),
      open:   +k[1],
      high:   +k[2],
      low:    +k[3],
      close:  +k[4],
      volume: +k[5]
    }));
        // ⭐ تنظیم کندل‌های Binance با offset Tabdeal
    if (S.last > 0 && S.candles.length > 0) {
      const lastCandle = S.candles[S.candles.length - 1];
      const offset = S.last - lastCandle.close;
      
      if (Math.abs(offset) > 0.5) {
        console.log(`📊 [candles] offset تنظیم: ${offset.toFixed(2)} دلار`);
        
        S.candles = S.candles.map(c => ({
          time: c.time,
          open:   c.open   + offset,
          high:   c.high   + offset,
          low:    c.low    + offset,
          close:  c.close  + offset,
          volume: c.volume
        }));
      }
    }

    if (S.series) {
      try {
        const bars = (S.candles||[]).map(sanitizeBar).filter(Boolean);
        if (bars.length) S.series.setData(bars);
      } catch (e) { console.warn('[candles] setData', e); }
      const visible = Math.min(70, S.candles.length);
      if (S.candles.length > visible) {
        S.chart.timeScale().setVisibleLogicalRange({
          from: S.candles.length - visible,
          to:   S.candles.length + 2
        });
      } else {
        S.chart.timeScale().fitContent();
      }
    }

    if (S.candles.length && (!S.last || S.last === 67000)) {
      const c = S.candles[S.candles.length - 1];
      S.last = c.close;
      S.mark = c.close;
      if (window.updTick) window.updTick();
    }

    const tag =
      src.includes('binance.vision') ? 'vision' :
      src.includes('fapi')           ? 'fapi'   :
      src.includes('binance')        ? 'binance' : 'live';
    
    if (status) {
      status.textContent = S.candles.length + ' کندل · ' + S.tf + ' · ' + tag;
    }
    if (loading) loading.style.display = 'none';

    try { applyIndicators(); } catch (e) { console.warn('indicators', e); }

    // ⭐ اتصال WebSocket فقط در دمو
    if (isLive()) {
      console.log('🚫 [candles-v2] WebSocket skipped (Live mode)');
    } else {
      openWs();
    }
  } catch (e) {
    console.warn('loadCandles', e);
    if (status) status.textContent = 'آفلاین · mock';
    if (loading) loading.style.display = 'none';
    mockCandles();
  }
}

export function mockCandles() {
  S.candles = [];
  let p = S.last || 83000;
  const now = Math.floor(Date.now() / 1000);
  const st = TF_SEC[S.tf] || 900;

  for (let i = 100; i >= 0; i--) {
    const o = p;
    const ch = (Math.random() - 0.5) * p * 0.004;
    const c = o + ch;
    const h = Math.max(o, c) * (1 + Math.random() * 0.0015);
    const l = Math.min(o, c) * (1 - Math.random() * 0.0015);
    S.candles.push({ time: now - i * st, open: o, high: h, low: l, close: c });
    p = c;
  }

  if (S.series) {
    try {
      const bars = (S.candles||[]).map(sanitizeBar).filter(Boolean);
      if (bars.length) S.series.setData(bars);
    } catch (e) { console.warn('[candles] setData', e); }
    S.chart.timeScale().setVisibleLogicalRange({
      from: S.candles.length - 60,
      to:   S.candles.length + 2
    });
  }
  
  const status = document.getElementById('chartStatus');
  if (status) status.textContent = 'mock · ' + S.tf;
  
  try { applyIndicators(); } catch (e) {}
}

/**
 * وقتی کندل زنده بسته شد و کندل جدید شروع شد:
 * ۱) اولین کندل(های) پیش‌بینی که time ≤ آخرین کندل واقعی دارند حذف می‌شوند (جای‌گزینی با واقعیت)
 * ۲) open اولین پیش‌بینی باقی‌مانده به close واقعی هم‌تراز می‌شود (پیوستگی بصری)
 * ۳) باندها و سری‌های Focus/Lab به‌روز می‌شوند
 * سبک و سریع — سرعت تیک را کم نمی‌کند
 */
function sanitizeCandle(c) {
  if (!c || c.time == null || c.time === '') return null;
  const time = Math.floor(Number(c.time));
  const o = Number(c.open);
  const h = Number(c.high);
  const l = Number(c.low);
  const cl = Number(c.close);
  if (![time, o, h, l, cl].every(Number.isFinite)) return null;
  const high = Math.max(o, h, cl);
  const low = Math.min(o, l, cl);
  return { time, open: o, high, low, close: cl };
}

/**
 * وقتی کندل زنده بسته شد:
 * - اولین کندل پیش‌بینی مصرف می‌شود (حذف)
 * - بقیه یک پله جلو می‌آیند و timeها دوباره روی bucket بعدی هم‌تراز می‌شوند
 * - open اولین باقی‌مانده به close واقعی وصل می‌شود
 */
function shiftPredictionOnNewBar(lastTime, st) {
  try {
    // اجرای تأخیری + تست کندل
    try {
      if (typeof window.onNewBarOpened === 'function') window.onNewBarOpened(Math.floor(Number(lastTime)));
      else if (typeof window.consumeDelayedEntry === 'function') window.consumeDelayedEntry(Math.floor(Number(lastTime)));
    } catch (eD) {}
    try {
      if (typeof window.runCandleAutoTest === 'function') window.runCandleAutoTest();
    } catch (eT) {}

    const sig = S.labSignal;
    if (!sig || !Array.isArray(sig.forecast) || !sig.forecast.length) return;

    const step = Math.max(1, Math.floor(Number(st) || 900));
    const barT = Math.floor(Number(lastTime));
    const before = sig.forecast.length;

    // مرتب‌سازی پیش‌بینی‌ها
    let all = sig.forecast
      .map(sanitizeCandle)
      .filter(Boolean)
      .sort((a, b) => a.time - b.time);

    // حذف هر پیش‌بینی که time آن <= کندل واقعی جدید است
    let kept = all.filter(c => c.time > barT);

    // اگر timeها هم‌تراز نبودند و چیزی حذف نشد → اجباری اولین را بردار
    if (kept.length === all.length && all.length > 0) {
      kept = all.slice(1);
    }
    if (kept.length && kept[0].time <= barT) {
      kept = kept.filter(c => c.time > barT);
    }

    if (!kept.length) {
      /* keep residual forecast if any */ if (!sig.forecast) sig.forecast = [];
      if (sig.bands) { sig.bands.upper = []; sig.bands.lower = []; }
      try { if (focusChartReady() && S.focusPredSeries) S.focusPredSeries.setData([]); } catch (e) {}
      try { if (window.__labPredSeries) window.__labPredSeries.setData([]); } catch (e) {}
      try { if (focusChartReady() && S._focusQualityLine) S._focusQualityLine.setData([]); } catch (e) {}
      console.log('🔄 pred shift · cleared · lastBar=', barT);
      sig._shiftedAt = Date.now();
      sig._shiftBar = barT;
      return;
    }

    // وصل open به close واقعی آخرین کندل + زمان‌بندی دوباره
    const realLast = (S.candles && S.candles.length) ? S.candles[S.candles.length - 1] : null;
    let prevClose = realLast && Number.isFinite(+realLast.close) ? +realLast.close : +kept[0].open;

    const retimed = [];
    for (let i = 0; i < kept.length; i++) {
      const src = kept[i];
      const body = (+src.close) - (+src.open);
      const upWick = Math.max(0, (+src.high) - Math.max(+src.open, +src.close));
      const dnWick = Math.max(0, Math.min(+src.open, +src.close) - (+src.low));
      const open = prevClose;
      const close = open + body;
      const high = Math.max(open, close) + upWick;
      const low = Math.min(open, close) - dnWick;
      const candle = sanitizeCandle({
        time: barT + (i + 1) * step,
        open, high, low, close
      });
      if (candle) {
        retimed.push(candle);
        prevClose = candle.close;
      }
    }

    sig.forecast = retimed;
    sig._shiftedAt = Date.now();
    sig._shiftBar = barT;

    // باندها را هم شیفت بده
    if (sig.bands) {
      const shiftBand = (arr) => {
        if (!Array.isArray(arr) || !arr.length) return [];
        const sorted = arr.filter(p => p && p.time != null).sort((a, b) => a.time - b.time);
        let rest = sorted.filter(p => Math.floor(+p.time) > barT);
        if (rest.length === sorted.length && sorted.length) rest = sorted.slice(1);
        return rest.map((p, i) => ({
          time: barT + (i + 1) * step,
          value: +p.value
        })).filter(p => Number.isFinite(p.value));
      };
      if (sig.bands.upper) sig.bands.upper = shiftBand(sig.bands.upper);
      if (sig.bands.lower) sig.bands.lower = shiftBand(sig.bands.lower);
    }

    const safeData = retimed.slice();
    try { if (focusChartReady() && S.focusPredSeries) S.focusPredSeries.setData(safeData); } catch (e) { }
    try {
      if (typeof window.updateFocusDividerBoundary === 'function') window.updateFocusDividerBoundary();
      else if (S.focusDivider && S.candles && S.candles.length) {
        const lastT = Math.floor(+S.candles[S.candles.length - 1].time);
        const last = S.candles[S.candles.length - 1];
        const v = +last.close;
        S.focusDivider.setData([
          { time: lastT, value: v * 0.97 },
          { time: lastT, value: v * 1.03 }
        ]);
      }
    } catch (eDiv) {}
    // تستر: ارزیابی + ثبت پیش‌بینی باقی‌مانده حتی اگر فوکوس بسته باشد
    try {
      if (typeof window.evaluateClosedPredictions === 'function') window.evaluateClosedPredictions();
      if (typeof window.recordPredictionSnapshot === 'function' && sig.forecast && sig.forecast.length) {
        window.recordPredictionSnapshot(sig.forecast, { source: 'shift', strong: false });
      }
    } catch (ePT) {}
    try {
      if (focusChartReady() && S._focusBandUp && sig.bands && sig.bands.upper) S._focusBandUp.setData((sig.bands.upper||[]).filter(p => p && p.time != null && isFinite(+p.value)));
      if (focusChartReady() && S._focusBandDn && sig.bands && sig.bands.lower) S._focusBandDn.setData((sig.bands.lower||[]).filter(p => p && p.time != null && isFinite(+p.value)));
    } catch (e) {}
    try {
      if (window.__labPredSeries && window.__labChartActive) window.__labPredSeries.setData(safeData);
    } catch (e) {}
    // کیفیت خط موج‌دار
    try {
      if (focusChartReady() && S._focusQualityLine && safeData.length >= 2) {
        const amp = Math.max(1e-8, (Math.max(...safeData.map(c => c.high)) - Math.min(...safeData.map(c => c.low))) * 0.08);
        const confQ = sig.confidence || 60;
        S._focusQualityLine.setData(safeData.map((c, i) => ({
          time: c.time,
          value: c.close + Math.sin(i * 1.15) * amp * (0.6 + 0.4 * (confQ / 100))
        })));
      }
    } catch (e) {}

    if (window.__DEBUG_PRED) console.log('🔄 pred shift · removed', before - safeData.length, '· left=', safeData.length, '· lastBar=', barT,
      '· firstPred=', safeData[0] && safeData[0].time);
  } catch (e) {
    console.warn('pred shift error', e);
  }
}
if (typeof window !== 'undefined') window.shiftPredictionOnNewBar = shiftPredictionOnNewBar;



export function updateLiveCandle(price) {
  if (!price || !S.candles || !S.candles.length) return;
  price = +price;
  if (!Number.isFinite(price)) return;

  const st = TF_SEC[S.tf] || 900;
  const now = Math.floor(Date.now() / 1000);
  const bucket = Math.floor(now / st) * st;

  // time باید عدد یونیکس باشد — نه Object (رفع Cannot update oldest data)
  function asUnix(t) {
    if (t == null) return null;
    if (typeof t === 'number' && Number.isFinite(t)) return Math.floor(t);
    if (typeof t === 'string' && t !== '' && Number.isFinite(+t)) return Math.floor(+t);
    if (typeof t === 'object') {
      if (t.time != null) return asUnix(t.time);
      if (t.year != null) return Math.floor(Date.UTC(t.year, (t.month || 1) - 1, t.day || 1) / 1000);
    }
    const n = Number(t);
    return Number.isFinite(n) ? Math.floor(n) : null;
  }

  let last = S.candles[S.candles.length - 1];
  let lastT = asUnix(last && last.time);
  if (lastT == null) return;
  if (last.time !== lastT) {
    last = Object.assign({}, last, { time: lastT });
    S.candles[S.candles.length - 1] = last;
  }

  let candle;
  let newBar = false;

  if (lastT === bucket) {
    candle = {
      time: lastT,
      open: +last.open,
      high: Math.max(+last.high, price),
      low: Math.min(+last.low, price),
      close: price
    };
    S.candles[S.candles.length - 1] = candle;
  } else if (bucket > lastT) {
    // کندل قبلی بسته شد — کندل جدید شروع شد
    newBar = true;
    candle = {
      time: bucket,
      open: Number.isFinite(+last.close) ? +last.close : price,
      high: price,
      low: price,
      close: price
    };
    S.candles.push(candle);
    if (S.candles.length > 200) {
      S.candles.shift();
      try {
        const bars = (S.candles || []).map(sanitizeBar).filter(Boolean);
        if (bars.length && S.series) S.series.setData(bars);
      } catch (e) { console.warn('[candles] setData', e); }
      try {
        if (focusChartReady() && S.focusSeries) {
          const bars = (S.candles || []).map(sanitizeBar).filter(Boolean);
          if (bars.length) S.focusSeries.setData(bars);
        }
      } catch (e) {}
    }
  } else {
    candle = {
      time: lastT,
      open: +last.open,
      high: Math.max(+last.high, price),
      low: Math.min(+last.low, price),
      close: price
    };
    S.candles[S.candles.length - 1] = candle;
  }

  if (newBar) {
    shiftPredictionOnNewBar(candle.time, st);
    try {
      if (typeof window.updateFocusDividerBoundary === 'function') window.updateFocusDividerBoundary();
    } catch (e) {}
    try {
      if (typeof window.evaluateClosedPredictions === 'function') window.evaluateClosedPredictions();
    } catch (e2) {}
  }

  if (!candle || typeof candle.time !== 'number' || !Number.isFinite(candle.time)) return;
  if (![candle.open, candle.high, candle.low, candle.close].every(Number.isFinite)) return;

  const bar = {
    time: Math.floor(candle.time),
    open: +candle.open,
    high: +candle.high,
    low: +candle.low,
    close: +candle.close
  };

  // ✅ محافظت از چارت اصلی وقتی Lab باز است
  function safeUpdate(series, name) {
    if (!series) return;
    if (series === S.focusSeries && !focusChartReady()) return;
    if (window.__labChartActive) {
      // Lab باز است → چارت اصلی را آپدیت نکن تا از خطای Value is null جلوگیری شود
      return;
    }
    try {
      series.update(bar);
    } catch (e) {
      const nowMs = Date.now();
      if (!S._lastChartUpdateErr || nowMs - S._lastChartUpdateErr > 8000) {
        S._lastChartUpdateErr = nowMs;
        console.warn('[candles]', name + '.update', e && e.message);
      }
      const msg = String((e && e.message) || e || '');
      // lightweight-charts objects become invalid after Lab/chart teardown.
      // Do not call setData on a disposed object; wait for the next chart init.
      if (/disposed|Value is null/i.test(msg)) {
        if (series === S.series) S.series = null;
        if (series === S.focusSeries) S.focusSeries = null;
        return;
      }
      try {
        const bars = normalizedBars(S.candles);
        if (bars.length) series.setData(bars);
      } catch (e2) {
        if (/disposed|Value is null/i.test(String((e2 && e2.message) || e2 || ''))) {
          if (series === S.series) S.series = null;
          if (series === S.focusSeries) S.focusSeries = null;
        }
      }
    }
  }

  safeUpdate(S.series, 'series');
  safeUpdate(S.focusSeries, 'focusSeries');

  if (Number.isFinite(price)) S.last = price;
  S._lastTickAt = Date.now();

  try {
    if (typeof window.checkBigTrendThrottled === 'function') {
      window.checkBigTrendThrottled(price);
    }
  } catch (e) {}
}


/** اجرای تأخیری: وقتی کندل جدید باز شد */
export function onNewBarOpened(barTime) {
  try {
    if (typeof window.consumeDelayedEntry === 'function') {
      const entry = window.consumeDelayedEntry(barTime);
      if (entry) {
        S.pendingEntry = entry;
        console.log('[DELAYED-ENTRY]', entry.side, entry.conf);
      }
    }
  } catch (e) { console.warn('delayed entry', e); }
}
if (typeof window !== 'undefined') window.onNewBarOpened = onNewBarOpened;



================================================================================
FILE: js\market\orderbook.js
SIZE: 2444
SHA256: 382F600C7775045CC0B4B887D5744BED4AB40934E19150088F070859C553052E
================================================================================
/**
 * js/market/orderbook.js
 * Tabdeal Pro Terminal — رندر اردربوک
 */

import { S } from '../core/state.js';
import { fmt } from '../core/utils.js';

/**
 * رندر اردربوک از داده depth
 * @param {{bids:Array, asks:Array}} d
 */
export function renderOB(d) {
  if (!d || !d.asks || !d.bids) return;

  const asks = d.asks.slice(0, 12).reverse();
  const bids = d.bids.slice(0, 12);

  let ca = 0, cb = 0;
  const ad = asks.map(a => {
    ca += +a[1];
    return { p: +a[0], q: +a[1], c: ca };
  });
  const bd = bids.map(b => {
    cb += +b[1];
    return { p: +b[0], q: +b[1], c: cb };
  });

  // ⭐ ذخیره عدم‌تعادل برای موتور نهنگ
  // imbalance > 0 → فشار خرید (bid سنگین), < 0 → فروش
  const total = ca + cb || 1;
  S.obImbalance = (cb - ca) / total;
  S.obBidQty = cb;
  S.obAskQty = ca;
  S.obUpdatedAt = Date.now();
  // عمق چندسطحی برای Precision/Advanced
  S.obBids = d.bids.map(x => [+x[0], +x[1]]);
  S.obAsks = d.asks.map(x => [+x[0], +x[1]]);
  S.lastOb = { bids: S.obBids, asks: S.obAsks };
  try {
    if (typeof window.computeDepthFeatures === 'function') {
      window.computeDepthFeatures({ bids: S.obBids, asks: S.obAsks });
    }
  } catch (e) {}

  const mx = Math.max(ca, cb, 0.001);
  const dec = S.last < 10 ? 4 : 2;

  const asksEl = document.getElementById('asks');
  if (asksEl) {
    asksEl.innerHTML = ad.map(a => `
      <div class="ob-r ask" onclick="setP(${a.p})">
        <div class="bar" style="width:${(a.c / mx) * 100}%"></div>
        <span class="pr">${fmt(a.p, dec)}</span>
        <span>${a.q.toFixed(4)}</span>
        <span>${a.c.toFixed(3)}</span>
      </div>
    `).join('');
  }

  const bidsEl = document.getElementById('bids');
  if (bidsEl) {
    bidsEl.innerHTML = bd.map(b => `
      <div class="ob-r bid" onclick="setP(${b.p})">
        <div class="bar" style="width:${(b.c / mx) * 100}%"></div>
        <span class="pr">${fmt(b.p, dec)}</span>
        <span>${b.q.toFixed(4)}</span>
        <span>${b.c.toFixed(3)}</span>
      </div>
    `).join('');
  }
}

/**
 * کلیک روی قیمت اردربوک → پر کردن input قیمت
 */
export function setP(p) {
  const el = document.getElementById('orderPrice');
  if (!el) return;
  el.value = p;
  el.dataset.auto = '0';
  
  // اطلاع به order-form برای آپدیت notional
  if (window.updNotional) window.updNotional();
}


================================================================================
FILE: js\market\ticker.js
SIZE: 14080
SHA256: DE4A3A2A7DEBD088EDDAEEC1EA100C46E0264FCBC7ABADB0761FCDC93C874C89
================================================================================
/**
 * js/market/ticker.js
 * Tabdeal Pro Terminal — دریافت قیمت + اردربوک
 * 
 * ⭐ Live → Tabdeal HTTP Bridge (پورت 8788) برای قیمت + depth
 * ⭐ دمو → Binance
 */

import { S } from '../core/state.js';
import { API, CFG } from '../config/constants.js';
import { fmt, fmtV, fetchJson, fetchFirst } from '../core/utils.js';
import { EV, emit } from '../core/events.js';
import { renderOB } from './orderbook.js';
import { updateLiveCandle } from './candles.js';
import { TD } from '../api/tabdeal-client-v2.js';

// ⭐ آدرس HTTP Bridge
const BRIDGE_BASE = 'http://127.0.0.1:8788';

// ─── Binance URLs ───
function tickerUrls(symbol, futures) {
  const q = '?symbol=' + symbol;
  const base = futures ? API.BINANCE_TICKER_FUT : API.BINANCE_TICKER;
  return base.map(u => u + q);
}

function depthUrls(symbol, futures) {
  const q = '?symbol=' + symbol + '&limit=20';
  const base = futures ? API.BINANCE_DEPTH_FUT : API.BINANCE_DEPTH;
  return base.map(u => u + q);
}

// ─── دریافت قیمت از HTTP Bridge (timeout کوتاه تا لایو کند نشود) ───
async function fetchBridgePrice(symbol, market) {
  const ctrl = typeof AbortController !== 'undefined' ? new AbortController() : null;
  const ms = CFG.BRIDGE_TIMEOUT_MS || 120;
  const to = setTimeout(() => { try { ctrl && ctrl.abort(); } catch (e) {} }, ms);
  try {
    const url = BRIDGE_BASE + '/price?symbol=' + encodeURIComponent(symbol) + '&market=' + market;
    const r = await fetch(url, { cache: 'no-store', signal: ctrl ? ctrl.signal : undefined });
    if (!r.ok) return null;
    const d = await r.json();
    if (!d || d.error || !d.mid) return null;
    return {
      last: d.mid,
      bid: d.bid,
      ask: d.ask,
      ts: d.ts
    };
  } catch (e) {
    return null;
  } finally {
    clearTimeout(to);
  }
}

// ─── دریافت depth از HTTP Bridge ───
async function fetchBridgeDepth(symbol, market) {
  const ctrl = typeof AbortController !== 'undefined' ? new AbortController() : null;
  const to = setTimeout(() => { try { ctrl && ctrl.abort(); } catch (e) {} }, 400);
  try {
    const url = BRIDGE_BASE + '/depth?symbol=' + encodeURIComponent(symbol) + '&market=' + market;
    const r = await fetch(url, { cache: 'no-store', signal: ctrl ? ctrl.signal : undefined });
    if (!r.ok) return null;
    const d = await r.json();
    if (!d || d.error || !d.bids || !d.asks) return null;
    return d;
  } catch (e) {
    return null;
  } finally {
    clearTimeout(to);
  }
}

// ─── Binance ticker ───
export async function fetchTickerAny(symbol, futures) {
  try {
    const { data } = await fetchFirst(tickerUrls(symbol, futures));
    return {
      last: +(data.lastPrice || data.price || 0),
      chg:  +(data.priceChangePercent || 0),
      hi:   +(data.highPrice || 0),
      lo:   +(data.lowPrice || 0),
      vol:  +(data.quoteVolume || data.volume || 0),
      src:  'binance'
    };
  } catch (e) {}
  try {
    const dp = await fetchDepthAny(symbol, futures);
    const bid = dp.bids?.[0]?.[0] ? +dp.bids[0][0] : 0;
    const ask = dp.asks?.[0]?.[0] ? +dp.asks[0][0] : 0;
    const mid = bid && ask ? (bid + ask) / 2 : (bid || ask);
    if (mid > 0) return { last: mid, chg: 0, hi: mid, lo: mid, vol: 0, src: 'depth', depth: dp };
  } catch (e) {}
  const err = new Error('ticker unavailable');
  err.soft = true;
  throw err;
}

export async function fetchDepthAny(symbol, futures) {
  const urls = depthUrls(symbol, futures);
  const { data } = await fetchFirst(urls);
  return data;
}

// ─── تابع اصلی (سنگین: ۲۴س / فاندینگ / اردربوک) — نه در مسیر داغ قیمت ───
export async function fetchTicker() {
  if (window.isOffline && window.isOffline()) {
    return; // آفلاین — اسپم نکن
  }
  const fut = S.market === 'futures';
  // ⭐ محافظت: اگر S.symbol آبجکت شد (باگ قبلی fillFut)، رشته را استخراج کن
  let sym = S.symbol;
  if (typeof sym === 'object' && sym !== null) {
    sym = sym.symbol || 'BTCUSDT';
    S.symbol = sym;
    console.warn('[ticker] S.symbol was object, fixed to:', sym);
  }
  if (typeof sym !== 'string' || !sym) {
    sym = 'BTCUSDT';
    S.symbol = sym;
  }

  // Live: فقط متادیتا/depth اینجا — قیمت از quick-tick می‌آید
  if (TD.connected || S.mode === 'live') {
    try {
      const mkt = S.market === 'futures' ? 'futures' : 'spot';
      // depth جدا (timeout کوتاه) — قیمت را بلاک نکن
      try {
        const dp = await fetchBridgeDepth(sym, mkt);
        if (dp && dp.bids && dp.asks) {
          renderOB(dp);
          S._obLastUpdate = Date.now();
          setStatus('ob', 'on', 'Tabdeal');
        }
      } catch (e) {}

      // اگر قیمت هنوز نیامده، یک بار سریع بگیر
      if (!(S.last > 0) || !S._lastTickAt || Date.now() - S._lastTickAt > 2000) {
        const bridge = await fetchBridgePrice(sym, mkt);
        if (bridge && bridge.last > 0) {
          applyPrice(bridge.last, bridge.bid, bridge.ask, true);
          setStatus('price', 'on', 'Tabdeal · ' + (mkt === 'futures' ? 'فیوچرز' : 'اسپات'));
          return;
        }
      } else {
        setStatus('price', 'on', 'Tabdeal · ' + (mkt === 'futures' ? 'فیوچرز' : 'اسپات'));
        return;
      }
    } catch (e) {
      console.warn('Bridge fail:', e);
    }
    // اگه Bridge کار نکرد، fallback به Binance
  }

  // ─── Binance (دمو یا fallback) ───
  try {
    let tk = null;
    let dp = null;

    try { tk = await fetchTickerAny(sym, fut); } catch (e) { console.warn('ticker', e); }
    try { dp = tk?.depth || await fetchDepthAny(sym, fut); } catch (e) { console.warn('depth', e); }

    if (tk && tk.last > 0) {
      S.last = tk.last;
      S.chg  = tk.chg;
      S.hi   = tk.hi || tk.last;
      S.lo   = tk.lo || tk.last;
      S.vol  = tk.vol || 0;
      S.mark = tk.last;
    }

    if (fut) {
      try {
        const pr = await fetchJson('https://fapi.binance.com/fapi/v1/premiumIndex?symbol=' + sym);
        if (pr) {
          S.mark = +pr.markPrice || S.mark;
          S.fund = +pr.lastFundingRate || 0;
        }
      } catch (e) {}
      try {
        const oi = await fetchJson('https://fapi.binance.com/fapi/v1/openInterest?symbol=' + sym);
        S.oi = +(oi?.openInterest) || 0;
      } catch (e) {}
    } else {
      S.fund = 0;
      S.oi = 0;
    }

    if (dp) renderOB(dp);

    if (S.last > 0) {
      S._lastTickAt = Date.now();
      updTick();
      updateLiveCandle(S.last);
      setStatus('price', 'on', S.mode === 'live' ? 'Binance (fallback)' : 'زنده');
      setStatus('ob', 'on', 'زنده');
    } else {
      throw new Error('no price');
    }
  } catch (e) {
    console.warn('fetchTicker failed:', e);
    setStatus('price', 'off', 'آفلاین');
    if (!S.last) {
      const fallback = { BTCUSDT: 83000, ETHUSDT: 3400, BNBUSDT: 580, SOLUSDT: 145, XRPUSDT: 0.55, DOGEUSDT: 0.12, ADAUSDT: 0.45, AVAXUSDT: 28, LINKUSDT: 14, DOTUSDT: 6 };
      S.last = fallback[S.symbol] || 100;
      S.mark = S.last;
    }
    updTick();
  }
}

/** اعمال قیمت روی state + کندل + UI — مسیر داغ سبک */
function applyPrice(price, bid, ask, isLive) {
  if (!(price > 0)) return;
  S.last = price;
  S.mark = price;
  if (bid != null) S._lastBid = bid;
  if (ask != null) S._lastAsk = ask;
  S._lastTickAt = Date.now();

  if (isLive) {
    if (S._liveStartPrice && S._liveStartPrice > 0) {
      S.chg = ((price - S._liveStartPrice) / S._liveStartPrice) * 100;
    } else {
      S._liveStartPrice = price;
      S.chg = S.chg || 0;
    }
  }

  S.hi = Math.max(S.hi || price, price);
  S.lo = (S.lo && S.lo > 0) ? Math.min(S.lo, price) : price;

  updTick();
  updateLiveCandle(price);
}

// ─── آپدیت UI قیمت ───
export function updTick() {
  const el = document.getElementById('lastPrice');
  if (el) {
    el.textContent = fmt(S.last, S.last < 10 ? 4 : 2);
    el.className = 'price ' + (S.chg >= 0 ? 'up' : 'dn');
  }
  const c = document.getElementById('priceChg');
  if (c) {
    c.textContent = (S.chg >= 0 ? '+' : '') + fmt(S.chg, 2) + '%';
    c.className = 'chg ' + (S.chg >= 0 ? 'up' : 'dn');
  }
  setText('markPrice', fmt(S.mark, S.mark < 10 ? 4 : 2));
  setText('high24', fmt(S.hi, 2));
  setText('low24', fmt(S.lo, 2));
  setText('vol24', fmtV(S.vol));
  setText('funding', (S.fund * 100).toFixed(4) + '%');
  setText('oi', fmtV(S.oi));
  setText('obMid', fmt(S.last, S.last < 10 ? 4 : 2));

  const pi = document.getElementById('orderPrice');
  if (pi && (!pi.value || pi.dataset.auto !== '0')) {
    pi.value = S.last.toFixed(S.last < 10 ? 4 : 2);
    pi.dataset.auto = '1';
  }

  emit(EV.TICKER_UPDATE, { last: S.last, chg: S.chg, mark: S.mark, hi: S.hi, lo: S.lo, vol: S.vol });
}

function setText(id, val) {
  const el = document.getElementById(id);
  if (el) el.textContent = val;
}

function setStatus(which, state, text) {
  const dotMap = { price: 'priceDot' };
  const statusMap = { price: 'priceStatus', ob: 'obStatus' };
  if (dotMap[which]) {
    const dot = document.getElementById(dotMap[which]);
    if (dot) dot.className = 'dot ' + (state === 'on' ? 'on' : 'off');
  }
  if (statusMap[which]) {
    const s = document.getElementById(statusMap[which]);
    if (s) s.textContent = text;
  }
}

// ─── Polling ───
let _tickerTimer = null;
let _quickTimer = null;
let _obTimer = null;

// قیمت سریع از Binance (timeout کوتاه — مسیر اصلی سرعت)
async function fetchFastPrice() {
  const ctrl = typeof AbortController !== 'undefined' ? new AbortController() : null;
  const to = setTimeout(() => { try { ctrl && ctrl.abort(); } catch (e) {} }, 400);
  const urls = S.market === 'futures'
    ? [
        'https://fapi.binance.com/fapi/v1/ticker/price?symbol=' + S.symbol,
        'https://data-api.binance.vision/api/v3/ticker/price?symbol=' + S.symbol
      ]
    : [
        'https://data-api.binance.vision/api/v3/ticker/price?symbol=' + S.symbol,
        'https://api.binance.com/api/v3/ticker/price?symbol=' + S.symbol
      ];
  try {
    const result = await Promise.any(urls.map(async (u) => {
      const r = await fetch(u, { cache: 'no-store', signal: ctrl ? ctrl.signal : undefined });
      if (!r.ok) throw new Error('bad');
      const d = await r.json();
      const p = +(d.price || d.lastPrice || 0);
      if (!(p > 0)) throw new Error('zero');
      return p;
    }));
    return result;
  } catch (e) {
    return 0;
  } finally {
    clearTimeout(to);
  }
}

export function startTickerPolling() {
  stopTickerPolling();

  const tickerMs = CFG.TICKER_INTERVAL_MS || 2000;
  const quickMs = CFG.DEMO_PRICE_MS || CFG.PRICE_MS || 90;
  const liveMs   = CFG.LIVE_BRIDGE_MS || 60;
  const obMs     = CFG.ORDERBOOK_MS || 900;
  const isLiveNow = () => !!(TD.connected || S.mode === 'live');
  const tickMs = () => (isLiveNow() ? liveMs : quickMs);

  // هدر/۲۴س/فاندینگ — سنگین، کم‌تکرار
  _tickerTimer = setInterval(fetchTicker, tickerMs);
  // یک بار فوری
  try { fetchTicker(); } catch (e) {}

  // جلوگیری از همپوشانی درخواست‌های قیمت
  let _quickBusy = false;

  async function quickTick() {
    if (!S.symbol || document.hidden || _quickBusy) return;
    _quickBusy = true;
    try {
      const live = isLiveNow();
      let price = 0;
      let bid, ask;

      if (live) {
        // حداکثر سرعت: اول فقط Binance (سریع) → فوری کندل را آپدیت کن
        // Bridge در پس‌زمینه؛ اگر زودتر/همزمان آمد قیمت Tabdeal جایگزین می‌شود
        const mkt = S.market === 'futures' ? 'futures' : 'spot';
        price = await fetchFastPrice();
        if (price > 0) {
          applyPrice(price, null, null, true);
          setStatus('price', 'on', 'Binance (live-fast)');
        }
        // bridge بدون بلاک کردن تیک بعدی
        fetchBridgePrice(S.symbol, mkt).then(b => {
          if (b && b.last > 0) {
            applyPrice(b.last, b.bid, b.ask, true);
            setStatus('price', 'on', 'Tabdeal');
          }
        }).catch(() => {});
      } else {
        // دمو → فقط Binance سریع
        price = await fetchFastPrice();
        if (price > 0) {
          applyPrice(price, null, null, false);
          setStatus('price', 'on', 'زنده');
        }
      }
    } finally {
      _quickBusy = false;
    }
  }

  // interval ثابت کوتاه؛ داخل تابع mode چک می‌شود
  // برای لایو ~60ms و دمو ~80ms — از min استفاده می‌کنیم و خودمان throttle می‌کنیم
  const baseMs = Math.min(liveMs, quickMs);
  let _lastQuickAt = 0;
  _quickTimer = setInterval(() => {
    const need = tickMs();
    if (Date.now() - _lastQuickAt < Math.max(15, need - 8)) return;
    _lastQuickAt = Date.now();
    quickTick();
  }, baseMs);

  // اردربوک جدا — مسیر قیمت را مسدود نمی‌کند
  _obTimer = setInterval(async () => {
    if (!S.symbol || document.hidden) return;
    if (!isLiveNow()) return;
    if (S._obLastUpdate && Date.now() - S._obLastUpdate < obMs) return;
    S._obLastUpdate = Date.now();
    try {
      const mkt = S.market === 'futures' ? 'futures' : 'spot';
      const dp = await fetchBridgeDepth(S.symbol, mkt);
      if (dp && dp.bids && dp.asks) {
        renderOB(dp);
        setStatus('ob', 'on', 'Tabdeal');
      }
    } catch (e) {}
  }, obMs);

  console.log('⚡ Ticker polling ON · header=' + tickerMs + 'ms · price≈' + tickMs() + 'ms · ob=' + obMs + 'ms');
}

export function stopTickerPolling() {
  if (_tickerTimer) clearInterval(_tickerTimer);
  if (_quickTimer)  clearInterval(_quickTimer);
  if (_obTimer)     clearInterval(_obTimer);
  _tickerTimer = null;
  _quickTimer  = null;
  _obTimer     = null;
}

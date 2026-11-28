

================================================================================
FILE: js\chart\focus-chart.js
SIZE: 27476
SHA256: F2DD70DD4C7556FA339FB3875FDDCD597111168BF6C26F2C34055CE6C1BCEA52
================================================================================
/**
 * js/chart/focus-chart.js
 * Tabdeal Pro Terminal — چارت تمام‌صفحه (نسخه 6.2 - رفع خطای نمایش اندیکاتورها)
 */

import { S } from '../core/state.js';
import { toast } from '../core/utils.js';
import { loadCandles } from '../market/candles.js';
import { sma, ema, bollinger } from './indicators.js';
import { TF_SEC } from '../config/constants.js';
import { predictCandlesAdvanced } from './prediction.js';
import { recordPredictionSnapshot, applyCalToForecast, startPredTesterLoop } from './pred-tester.js';


// ─── سرعت نمایش زنده + تایمر شیشه‌ای ───
const FOCUS_SPEED_KEY = 'bitking_focus_live_speed_ms';
let _focusLiveSpeed = 16;
let _focusTimerId = null;
try {
  const s = localStorage.getItem(FOCUS_SPEED_KEY);
  if (s) _focusLiveSpeed = Math.max(4, Math.min(100, parseInt(s, 10) || 16));
} catch (e) {}

export function setFocusLiveSpeed(ms) {
  _focusLiveSpeed = Math.max(4, Math.min(100, parseInt(ms, 10) || 16));
  try { localStorage.setItem(FOCUS_SPEED_KEY, String(_focusLiveSpeed)); } catch (e) {}
  console.log('[FOCUS] live speed =', _focusLiveSpeed, 'ms');
  return _focusLiveSpeed;
}

export function getFocusLiveSpeed() { return _focusLiveSpeed; }

function updateFocusCandleTimer() {
  const el = document.getElementById('fcCandleTimer');
  const glass = document.getElementById('fcCandleTimerGlass');
  const arrow = document.getElementById('fcDirArrow');
  const dot = document.getElementById('fcDirDot');
  if (!el || !glass) return;
  if (!S.candles || !S.candles.length) {
    el.textContent = '--:--';
    return;
  }
  const tfSec = (TF_SEC && TF_SEC[S.tf]) || 900;
  const last = S.candles[S.candles.length - 1];
  const t0 = Math.floor(+(last.time || last.t || 0));
  const end = t0 + tfSec;
  const now = Math.floor(Date.now() / 1000);
  let rem = end - now;
  if (rem < 0) rem = 0;
  const m = Math.floor(rem / 60);
  const s = rem % 60;
  el.textContent = String(m).padStart(2, '0') + ':' + String(s).padStart(2, '0');

  const open = +(last.open || last.o || 0);
  const close = +(last.close || last.c || S.last || open);
  const up = close >= open;
  glass.classList.remove('up', 'down', 'blink', 'warning');
  glass.classList.add(up ? 'up' : 'down', 'blink');
  if (rem < 30) glass.classList.add('warning');
  if (arrow) arrow.textContent = up ? '▲' : '▼';
  if (dot) {
    dot.style.background = up ? '#22c55e' : '#ef4444';
    dot.style.color = up ? '#22c55e' : '#ef4444';
  }
}

function startFocusTimer() {
  if (_focusTimerId) clearInterval(_focusTimerId);
  updateFocusCandleTimer();
  _focusTimerId = setInterval(updateFocusCandleTimer, 250);
}

function stopFocusTimer() {
  if (_focusTimerId) clearInterval(_focusTimerId);
  _focusTimerId = null;
}

function forecastLine(data, steps = 14) {
  if (!data || data.length < 2) return [];
  const tail = data.slice(-Math.min(6, data.length));
  const slope = (tail[tail.length - 1].value - tail[0].value) / Math.max(1, tail.length - 1);
  const step = Math.max(1, Number(TF_SEC[S.tf]) || 60);
  const last = tail[tail.length - 1];
  const out = [{ time: last.time, value: last.value }];
  for (let i = 1; i <= steps; i++) out.push({ time: last.time + i * step, value: last.value + i * slope });
  return out;
}

function addFocusForecast(chart, data, color, title) {
  const points = forecastLine(data);
  if (points.length < 2) return;
  const line = chart.addLineSeries({ color, lineWidth: 1, lineStyle: 2, priceLineVisible: false, lastValueVisible: false, title });
  line.setData(points);
}

// ═══════════════════════════════════════════
// ─── تابع کمکی: پاکسازی و آماده‌سازی داده برای TradingView ───
// ═══════════════════════════════════════════
function sanitizeChartData(data) {
  if (!Array.isArray(data)) return [];
  
  const map = new Map();
  
  data.forEach(c => {
    if (!c || c.time == null) return;
    
    const time = Math.floor(+c.time);
    const o = +c.open;
    const h = +c.high;
    const l = +c.low;
    const cl = +c.close;
    
    if (!Number.isFinite(time) || !Number.isFinite(o) || !Number.isFinite(h) || !Number.isFinite(l) || !Number.isFinite(cl)) {
      return;
    }
    
    const validHigh = Math.max(o, h, cl);
    const validLow = Math.min(o, l, cl);
    
    map.set(time, {
      time: time,
      open: o,
      high: validHigh,
      low: validLow,
      close: cl
    });
  });
  
  return Array.from(map.values()).sort((a, b) => a.time - b.time);
}

// ═══════════════════════════════════════════
// ─── توابع کمکی ───
// ═══════════════════════════════════════════
function safeCandlePoints(arr) {
  if (!Array.isArray(arr)) return [];
  const out = [];
  let lastT = -Infinity;
  for (let i = 0; i < arr.length; i++) {
    const c = arr[i];
    if (!c) continue;
    let time = c.time != null ? c.time : c.t;
    if (time == null || !isFinite(+time)) continue;
    time = Math.floor(+time);
    if (time <= lastT) time = lastT + 1;
    const o = +c.open, h = +c.high, l = +c.low, cl = +c.close;
    if (![o, h, l, cl].every(x => isFinite(x))) continue;
    lastT = time;
    out.push({ time, open: o, high: Math.max(h, o, cl), low: Math.min(l, o, cl), close: cl });
  }
  return out;
}

function focusAlive(chart, generation) {
  return !!chart && S.focusChart === chart && S.focusGeneration === generation;
}

function predictCandlesRealistic(data, ahead) {
  if (!data || data.length < 50) return [];
  try {
    const result = predictCandlesAdvanced(data, Math.max(1, Math.min(24, ahead || 14)));
    return (result && Array.isArray(result.forecast) ? result.forecast : []).map(c => ({
      time: Math.floor(+c.time),
      open: +c.open,
      high: Math.max(+c.high, +c.open, +c.close),
      low: Math.min(+c.low, +c.open, +c.close),
      close: +c.close
    }));
  } catch (e) {
    console.warn('[FOCUS] forecast unavailable', e);
    return [];
  }
}

// ═══════════════════════════════════════════
// ─── Open / Close ───
// ═══════════════════════════════════════════
export function openFocusChart() {
  const modal = document.getElementById('focusModal');
  if (!modal) {
    toast('مودال Focus پیدا نشد', 'er');
    return;
  }
  const sym = document.getElementById('fcSymbol');
  if (sym) sym.textContent = S.symbol;
  modal.classList.add('open');
  try {
    const sel = document.getElementById('fcLiveSpeed');
    if (sel) sel.value = String(_focusLiveSpeed);
  } catch (e) {}
  try { startFocusTimer(); } catch (e) {}
  try { startPredTesterLoop(); } catch (e) {}

  if (!S.labSignal && typeof window.labRun === 'function') {
    try { window.labRun(); } catch (e) { console.warn('labRun on focus:', e); }
  }
  setTimeout(function () {
    buildFocusChart();
    try { if (window.refreshAllPositionLines) window.refreshAllPositionLines(); } catch (e) {}
  }, 40);
}

export function closeFocusChart() {
  try { stopFocusTimer(); } catch (e) {}

  const modal = document.getElementById('focusModal');
  if (modal) modal.classList.remove('open');
  S.focusGeneration = (S.focusGeneration || 0) + 1;
  if (S.focusChart) {
    try { S.focusChart.remove(); } catch (e) {}
  }
  S.focusChart = null;
  S.focusSeries = null;
  S.focusPredSeries = null;
  S._focusQualityLine = null;
  S._focusBandUp = null;
  S._focusBandDn = null;
  S.focusDivider = null;
}

// ═══════════════════════════════════════════
// ─── ساخت چارت ───
// ═══════════════════════════════════════════
let _focusBuildTimer = null;
let _focusLastBuild = 0;
export function buildFocusChartDebounced(ms) {
  ms = ms == null ? 80 : ms;
  if (_focusBuildTimer) clearTimeout(_focusBuildTimer);
  _focusBuildTimer = setTimeout(function () { buildFocusChart(); }, ms);
}
export function buildFocusChart() {
  const now = Date.now();
  if (now - _focusLastBuild < 20) return;
  _focusLastBuild = now;

  const el = document.getElementById('focusChartBox');
  if (!el) return;

  if (typeof LightweightCharts === 'undefined') {
    toast('LightweightCharts لود نشده', 'er');
    return;
  }

  // اطمینان از تعریف بودن S.inds
  if (!S.inds) {
    S.inds = { ma: true, ema: false, bb: false, rsi: false, macd: false, stoch: false, atr: false, vol: false, frvp: false };
  }
  document.querySelectorAll('#fcIndBar button[data-ind]').forEach(btn => {
    const name = btn.getAttribute('data-ind');
    btn.classList.toggle('on', !!S.inds[name]);
    btn.setAttribute('aria-pressed', String(!!S.inds[name]));
  });

  const dark = document.documentElement.getAttribute('data-theme') !== 'light';

  S.focusGeneration = (S.focusGeneration || 0) + 1;
  const generation = S.focusGeneration;
  if (S.focusChart) {
    try { S.focusChart.remove(); } catch (e) {}
    S.focusChart = null;
  }
  S.focusSeries = null;
  S.focusPredSeries = null;
  S._focusQualityLine = null;
  S._focusBandUp = null;
  S._focusBandDn = null;
  S.focusDivider = null;

  S.focusChart = LightweightCharts.createChart(el, {
    layout: {
      background: { type: 'solid', color: dark ? '#0d1117' : '#ffffff' },
      textColor: dark ? '#8b949e' : '#656d76',
      fontSize: 12
    },
    grid: {
      vertLines: { color: dark ? '#21262d' : '#eaeef2' },
      horzLines: { color: dark ? '#21262d' : '#eaeef2' }
    },
    crosshair: { mode: LightweightCharts.CrosshairMode.Normal },
    rightPriceScale: {
      borderColor: dark ? '#30363d' : '#d0d7de',
      scaleMargins: { top: 0.08, bottom: 0.08 }
    },
    timeScale: {
      borderColor: dark ? '#30363d' : '#d0d7de',
      timeVisible: true,
      rightOffset: 30,
      barSpacing: 12,
      minBarSpacing: 4
    },
    width: el.clientWidth,
    height: el.clientHeight || 500
  });
  const chart = S.focusChart;

  S.focusSeries = S.focusChart.addCandlestickSeries({
    upColor: '#26a69a', downColor: '#ef5350',
    borderUpColor: '#26a69a', borderDownColor: '#ef5350',
    wickUpColor: '#26a69a', wickDownColor: '#ef5350',
    borderVisible: true, wickVisible: true
  });
  
  const histSafe = sanitizeChartData(S.candles);
  if (!focusAlive(chart, generation)) return;
  S.focusSeries.setData(safeCandlePoints(histSafe));

  // ═══════════════════════════════════════════
  // ─── اندیکاتورها ───
  // ═══════════════════════════════════════════
  
  // MA
  if (S.inds.ma) {
    const colors = ['#f0b90b', '#58a6ff', '#a371f7'];
    [7, 25, 99].forEach((per, i) => {
      const maData = sma(histSafe, per);
      if (maData.length) {
        const maSeries = chart.addLineSeries({
          color: colors[i],
          lineWidth: 1,
          priceLineVisible: false,
          lastValueVisible: true,
          title: 'MA' + per
        });
        maSeries.setData(maData);
        addFocusForecast(chart, maData, colors[i], 'MA' + per + ' forecast');
      }
    });
  }

  // EMA
  if (S.inds.ema) {
    const emaData = ema(histSafe, 21);
    if (emaData.length) {
      const emaSeries = chart.addLineSeries({
        color: '#ff7b72', lineWidth: 2,
        priceLineVisible: false, title: 'EMA21'
      });
      emaSeries.setData(emaData);
      addFocusForecast(chart, emaData, '#ff7b72', 'EMA21 forecast');
    }
  }

  // Bollinger
  if (S.inds.bb) {
    const bb = bollinger(histSafe, 20, 2);
    if (bb.mid.length) {
      const mid = chart.addLineSeries({ color: '#8b949e', lineWidth: 1, priceLineVisible: false, title: 'BB' });
      const up  = chart.addLineSeries({ color: '#58a6ff', lineWidth: 1, lineStyle: 2, priceLineVisible: false });
      const lo  = chart.addLineSeries({ color: '#58a6ff', lineWidth: 1, lineStyle: 2, priceLineVisible: false });
      mid.setData(bb.mid);
      up.setData(bb.up);
      lo.setData(bb.lo);
      addFocusForecast(chart, bb.mid, '#8b949e', 'BB mid forecast');
      addFocusForecast(chart, bb.up, '#58a6ff', 'BB upper forecast');
      addFocusForecast(chart, bb.lo, '#58a6ff', 'BB lower forecast');
    }
  }

  // Volume
  if (S.inds.vol) {
    const volSeries = chart.addHistogramSeries({
      priceFormat: { type: 'volume' },
      priceScaleId: 'vol',
      color: 'rgba(88,166,255,0.35)'
    });
    chart.priceScale('vol').applyOptions({ scaleMargins: { top: 0.8, bottom: 0 } });
    const vols = histSafe.map(c => ({
      time: c.time,
      value: c.volume || Math.abs(c.close - c.open) * 1000,
      color: c.close >= c.open ? 'rgba(63,185,80,0.35)' : 'rgba(248,81,73,0.35)'
    }));
    volSeries.setData(vols);
  }

  // ═══════════════════════════════════════════
  // ─── پیش‌بینی ───
  // ═══════════════════════════════════════════
  let predLength = 0;


  // Fixed Range Volume Profile
  if (S.inds.frvp) {
    try {
      let vp = null;
      if (typeof window.fixedRangeVolumeProfile === 'function') {
        vp = window.fixedRangeVolumeProfile(S.candles || [], 100, 24);
      }
      if (vp && vp.poc && S.focusCandleSeries) {
        S._focusFrvpLines = S._focusFrvpLines || [];
        S._focusFrvpLines.forEach(function (pl) {
          try { S.focusCandleSeries.removePriceLine(pl); } catch (e0) {}
        });
        S._focusFrvpLines = [];
        [['POC', vp.poc, '#f0b90b'], ['VAH', vp.vah, '#3fb950'], ['VAL', vp.val, '#f85149']].forEach(function (row) {
          try {
            const pl = S.focusCandleSeries.createPriceLine({
              price: +row[1], color: row[2], lineWidth: 2, lineStyle: 2,
              axisLabelVisible: true, title: row[0]
            });
            S._focusFrvpLines.push(pl);
          } catch (e1) {}
        });
        S._frvp = vp;
      }
    } catch (eFr) {}
  }

  if (S.focusPredOn) {
    let fc = [];
    const labSig = S.labSignal;
    const lastT = histSafe.length ? histSafe[histSafe.length - 1].time : 0;
    const labAge = labSig && labSig._at ? (Date.now() - labSig._at) : 999999999;

    // منبع واحد همخوان با Lab:
    // اگر forecast لاب تازه باشد (<3 دقیقه) همان را بگیر
    // وگرنه shared بساز و در labSignal بنویس تا Lab هم همان را ببیند
    if (labSig && Array.isArray(labSig.forecast) && labSig.forecast.length > 0 && labAge < 90000) {
      fc = labSig.forecast.filter(function (c) { return c && Math.floor(+c.time) > lastT; }).slice(0, 14);
    }
    if (!fc.length) {
      try {
        let shared = null;
        if (typeof window.getSharedForecast === 'function') {
          shared = window.getSharedForecast(S.candles || [], 14, {});
        } else {
          const r = predictCandlesAdvanced(S.candles || [], 14);
          shared = { forecast: (r && r.forecast) || [] };
        }
        fc = (shared.forecast || []).filter(function (c) { return c && Math.floor(+c.time) > lastT; }).slice(0, 14);
        if (!S.labSignal) S.labSignal = {};
        S.labSignal.forecast = fc.slice();
        S.labSignal._forecastSource = 'shared-sync';
        S.labSignal._at = Date.now();
      } catch (eSync) {
        fc = predictCandlesRealistic(S.candles || [], 14).filter(function (c) { return c && c.time > lastT; });
      }
    }

    // نرمال‌سازی جهت بدنه: close>open سبز، close<open قرمز
    fc = (fc || []).map(function (c) {
      if (!c) return c;
      var o = +c.open, cl = +c.close, h = +c.high, l = +c.low;
      if (!isFinite(o) || !isFinite(cl)) return c;
      if (cl === o) {
        // برابر = خنثی کوچک در جهت روند اخیر
        var tip = (S.last && S.candles && S.candles.length >= 2 &&
          S.candles[S.candles.length - 1].close >= S.candles[S.candles.length - 2].close) ? 1 : -1;
        cl = o + tip * Math.max(Math.abs(o) * 1e-6, (isFinite(h - l) ? (h - l) * 0.05 : 0));
      }
      h = Math.max(h, o, cl);
      l = Math.min(l, o, cl);
      return Object.assign({}, c, { open: o, close: cl, high: h, low: l });
    });

    S.focusPredSeries = S.focusChart.addCandlestickSeries({
      upColor: '#26a69a',
      downColor: '#ef5350',
      borderUpColor: '#1b8a7f',
      borderDownColor: '#c62828',
      wickUpColor: '#26a69a',
      wickDownColor: '#ef5350',
      borderVisible: true,
      wickVisible: true
    });
    
    try {
      if (typeof applyCalToForecast === 'function') fc = applyCalToForecast(fc);
      // بعد از cal دوباره جهت را قفل کن
      fc = (fc || []).map(function (c) {
        if (!c) return c;
        var o = +c.open, cl = +c.close;
        if (cl === o) cl = o + (Math.abs(o) * 1e-6);
        return Object.assign({}, c, {
          open: o,
          close: cl,
          high: Math.max(+c.high, o, cl),
          low: Math.min(+c.low, o, cl)
        });
      });
      if (typeof recordPredictionSnapshot === 'function') {
        recordPredictionSnapshot(fc, {
          source: 'focus',
          strong: !!(labSig && String(labSig.signal || labSig.state || '').toUpperCase().includes('STRONG'))
            || !!(window.__lastWhaleDanger && Date.now() - (window.__lastWhaleDanger.at || 0) < 120000)
        });
      }
    } catch (ePred) {}
    const safeFc = sanitizeChartData(fc);
    try { if (focusAlive(chart, generation)) S.focusPredSeries.setData(safeCandlePoints(safeFc)); } catch (e) { }
    predLength = safeFc.length;
  }

  if (histSafe.length && S.focusPredOn && predLength > 0) {
    if (S.focusDivider) {
      try { S.focusChart.removeSeries(S.focusDivider); } catch (e) {}
      S.focusDivider = null;
    }
    try {
      let maxP = -Infinity, minP = Infinity;
      histSafe.slice(-80).forEach(c => {
        maxP = Math.max(maxP, c.high);
        minP = Math.min(minP, c.low);
      });
      const lastT = histSafe[histSafe.length - 1].time;
      const pad = (maxP - minP) * 0.05;

      S.focusDivider = S.focusChart.addLineSeries({
        color: '#d4a72c',
        lineWidth: 2,
        lineStyle: 0,
        lastValueVisible: false,
        priceLineVisible: false,
        crosshairMarkerVisible: false
      });
      if (focusAlive(chart, generation)) S.focusDivider.setData([
        { time: lastT, value: minP - pad },
        { time: lastT, value: maxP + pad }
      ]);
    } catch (e) {}
  }

  const n = histSafe.length;
  const totalLen = n + predLength;

  if (n > 0 && focusAlive(chart, generation)) {
    try {
      const step = Math.max(1, Math.floor(Number(TF_SEC[S.tf] || 900)));
      const lastT = histSafe[n - 1].time;
      S.focusChart.timeScale().setVisibleRange({
        from: lastT - 55 * step,
        to: lastT + 18 * step
      });
    } catch (e) {
      const visibleHist = Math.min(60, n);
      S.focusChart.timeScale().setVisibleLogicalRange({
        from: n - visibleHist,
        to: totalLen + 3
      });
    }
  }
}

// ═══════════════════════════════════════════
// ─── ابزارهای تعاملی ───
// ═══════════════════════════════════════════
export function fcZoom(dir) {
  if (!S.focusChart) return;
  const ts = S.focusChart.timeScale();
  const r = ts.getVisibleLogicalRange();
  if (!r) return;
  const mid = (r.from + r.to) / 2;
  const span = r.to - r.from;
  const ns = dir > 0 ? span * 0.65 : span * 1.5;
  ts.setVisibleLogicalRange({ from: mid - ns / 2, to: mid + ns / 2 });
}

export function fcReset() {
  if (!S.focusChart || !S.candles.length) return;
  const n = S.candles.length;
  const predCount = S.focusPredOn ? 14 : 0;
  const totalLen = n + predCount;
  const visibleHist = Math.min(60, n);
  S.focusChart.timeScale().setVisibleLogicalRange({
    from: n - visibleHist,
    to: totalLen + 3
  });
}

export function fcTogglePred() {
  S.focusPredOn = !S.focusPredOn;
  const btn = document.getElementById('fcPredBtn');
  if (btn) {
    btn.textContent = S.focusPredOn ? 'پیش‌بینی: روشن' : 'پیش‌بینی: خاموش';
    btn.classList.toggle('on', S.focusPredOn);
  }
  buildFocusChart();
}

export function fcToggleInd(name, btn) {
  if (!S.inds) S.inds = {};
  S.inds[name] = !S.inds[name];
  document.querySelectorAll('#fcIndBar button[data-ind="' + name + '"]').forEach(b => {
    b.classList.toggle('on', !!S.inds[name]);
    b.setAttribute('aria-pressed', String(!!S.inds[name]));
  });
  buildFocusChart();
}

export function fcSetTF(tf) {
  S.tf = tf;
  try { if (window.lockUserTf) window.lockUserTf(); } catch (e) {}

  document.querySelectorAll('#tfBar button[data-tf]').forEach(b => {
    b.classList.toggle('on', b.getAttribute('data-tf') === tf);
  });

  const labTF = document.getElementById('labTF');
  if (labTF) {
    const opts = Array.from(labTF.options || []).map(o => o.value);
    if (!opts.includes(tf)) {
      const o = document.createElement('option');
      o.value = tf; o.textContent = tf;
      labTF.appendChild(o);
    }
    labTF.value = tf;
  }

  const p = loadCandles();
  const after = () => {
    const modal = document.getElementById('focusModal');
    if (modal && modal.classList.contains('open')) buildFocusChart();
    const labModal = document.getElementById('labModal');
    if (labModal && labModal.classList.contains('open') && typeof window.labRun === 'function') {
      try { window.labRun(); } catch (e) {}
    }
  };
  if (p && typeof p.then === 'function') p.then(after).catch(() => setTimeout(after, 200));
  else setTimeout(after, 120);
}

try {
  if (typeof window.refreshAllPositionLines === 'function') window.refreshAllPositionLines();
} catch (e) {}


/**
 * جابه‌جایی خط زرد جداکننده بعد از بسته شدن کندل زنده
 * بدون نیاز به بستن/باز کردن فوکوس
 */
export function updateFocusDividerBoundary() {
  try {
    if (!S.focusChart) return;
    const modal = document.getElementById('focusModal');
    if (!modal || !modal.classList.contains('open')) return;
    const bars = S.candles || [];
    if (!bars.length) return;

    const last = bars[bars.length - 1];
    const lastT = Math.floor(+(last.time || last.t || 0));
    if (!(lastT > 0)) return;
    const step = Math.max(1, Math.floor(Number((typeof TF_SEC !== 'undefined' && TF_SEC[S.tf]) || 900)));

    // محدوده قیمت برای ارتفاع خط
    let maxP = -Infinity, minP = Infinity;
    bars.slice(-80).forEach(function (b) {
      maxP = Math.max(maxP, +b.high);
      minP = Math.min(minP, +b.low);
    });
    if (!isFinite(maxP) || !isFinite(minP) || maxP <= minP) {
      maxP = (+last.close) * 1.01;
      minP = (+last.close) * 0.99;
    }
    const pad = (maxP - minP) * 0.08;

    // خط زرد همیشه روی آخرین کندل تاریخی (مرز live/pred)
    if (S.focusDivider) {
      try {
        S.focusDivider.setData([
          { time: lastT, value: minP - pad },
          { time: lastT, value: maxP + pad }
        ]);
      } catch (e) {
        try { S.focusChart.removeSeries(S.focusDivider); } catch (e2) {}
        S.focusDivider = null;
      }
    }
    if (!S.focusDivider) {
      try {
        S.focusDivider = S.focusChart.addLineSeries({
          color: '#eab308',
          lineWidth: 2,
          lineStyle: 0,
          priceLineVisible: false,
          lastValueVisible: false,
          crosshairMarkerVisible: false
        });
        S.focusDivider.setData([
          { time: lastT, value: minP - pad },
          { time: lastT, value: maxP + pad }
        ]);
      } catch (e3) {}
    }

    // لنگر دید: خط زرد در جای ثابت صفحه (~۷۵٪ از چپ)
    // با بسته شدن کندل، کل نما یک پله به راست در زمان می‌رود → از دید کاربر
    // تاریخچه به چپ می‌رود و پیش‌بینی‌ها به سمت خط زرد می‌آیند
    try {
      const leftBars = 55;
      const rightBars = 18;
      const ts = S.focusChart.timeScale();
      ts.setVisibleRange({
        from: lastT - leftBars * step,
        to: lastT + rightBars * step
      });
    } catch (eRange) {
      try {
        const n = bars.length;
        const predN = (S.labSignal && S.labSignal.forecast && S.labSignal.forecast.length) || 14;
        S.focusChart.timeScale().setVisibleLogicalRange({
          from: Math.max(0, n - 55),
          to: n + predN + 2
        });
      } catch (e2) {}
    }
  } catch (e) {
    console.warn('[FOCUS] divider fixed-anchor', e);
  }
}


Object.assign(window, {
  openFocusChart,
  closeFocusChart,
  fcZoom,
  fcReset,
  fcTogglePred,
  fcSetTF,
  setFocusLiveSpeed,
  getFocusLiveSpeed,
  updateFocusDividerBoundary
});


function applyFocusForecastFromLab() {
  try {
    if (!window.S || !S.focusChart || !S.focusPredOn) return false;
    const labSig = S.labSignal;
    if (!labSig || !Array.isArray(labSig.forecast) || !labSig.forecast.length) return false;
    // فقط اگر TF یکی باشد
    if (labSig.tf && S.tf && labSig.tf !== S.tf) return false;
    const hist = S.candles || [];
    const lastT = hist.length ? Math.floor(+(hist[hist.length - 1].time || 0)) : 0;
    let fc = labSig.forecast
      .filter(function (x) { return x && Math.floor(+x.time) > lastT; })
      .slice(0, 14)
      .map(function (x) {
        return {
          time: Math.floor(+x.time),
          open: +x.open,
          high: Math.max(+x.high, +x.open, +x.close),
          low: Math.min(+x.low, +x.open, +x.close),
          close: +x.close
        };
      });
    if (!fc.length) return false;
    if (S.focusPredSeries) {
      try {
        S.focusPredSeries.setData(typeof safeCandlePoints === 'function' ? safeCandlePoints(fc) : fc);
        return true;
      } catch (e1) {}
    }
    return false;
  } catch (e) {
    return false;
  }
}

// همگام‌سازی فوری فوکوس وقتی Lab سیگنال تازه داد
if (typeof window !== 'undefined') {
  window.addEventListener('LAB_SIGNAL_UPDATED', function () {
    try {
      if (!window.S || !S.focusChart) return;
      // اول فقط کندل‌های پیش‌بینی را عوض کن (سریع)
      const ok = applyFocusForecastFromLab();
      if (!ok) {
        // اگر سری نبود، rebuild خیلی کوتاه
        if (typeof buildFocusChartDebounced === 'function') buildFocusChartDebounced(30);
        else if (typeof buildFocusChart === 'function') buildFocusChart();
      }
    } catch (e) {}
  });
  window.applyFocusForecastFromLab = applyFocusForecastFromLab;
}




================================================================================
FILE: js\chart\indicators.js
SIZE: 19768
SHA256: 52AC5AAFEE7EB3405D81DDD1B76F583E8CC419F8BB9084C5AFEC57F560339228
================================================================================
/**
 * js/chart/indicators.js
 * Tabdeal Pro Terminal — محاسبه و رندر اندیکاتورها (نسخه 6.2)
 */

import { S } from '../core/state.js';
import { fmt } from '../core/utils.js';
import { TF_SEC } from '../config/constants.js';
import { volumeProfile, fixedRangeVolumeProfile } from './advanced-ta2.js';

let futureOverlaySeries = [];
const futurePaneSeries = { rsi: null, macd: [], stoch: [], atr: null };

// ─────────────────────────────────────────────
// توابع پایه محاسبه
// ─────────────────────────────────────────────

function cleanLinePoints(arr) {
  return (arr || []).filter(function (p) {
    return p && p.time != null && p.time === p.time && p.value != null && isFinite(+p.value);
  }).map(function (p) {
    return { time: p.time, value: +p.value };
  });
}

function cleanCandlePoints(arr) {
  return (arr || []).filter(function (p) {
    if (!p || p.time == null) return false;
    var o = +p.open, h = +p.high, l = +p.low, c = +p.close;
    return [o, h, l, c].every(function (x) { return isFinite(x); });
  }).map(function (p) {
    var o = +p.open, h = +p.high, l = +p.low, c = +p.close;
    return {
      time: p.time,
      open: o,
      high: Math.max(h, o, c),
      low: Math.min(l, o, c),
      close: c
    };
  });
}

function safeSetData(series, data, kind) {
  if (!series) return;
  try {
    var pts = kind === 'candle' ? cleanCandlePoints(data) : cleanLinePoints(data);
    series.setData(pts);
  } catch (e) {
    console.warn('[chart] setData skip', e && e.message);
  }
}

function futurePoints(data, steps = 6) {
  const src = cleanLinePoints(data);
  if (src.length < 2) return [];
  const tail = src.slice(-Math.min(6, src.length));
  const step = Math.max(1, Number(TF_SEC[S.tf]) || 60);
  const slope = (tail[tail.length - 1].value - tail[0].value) / Math.max(1, tail.length - 1);
  const last = tail[tail.length - 1];
  const out = [{ time: last.time, value: last.value }];
  for (let i = 1; i <= steps; i++) out.push({ time: last.time + step * i, value: last.value + slope * i });
  return out;
}

function addFutureLine(chart, data, color, title) {
  if (!chart || !data || data.length < 2) return null;
  const points = futurePoints(data);
  if (points.length < 2) return null;
  const series = chart.addLineSeries({ color, lineWidth: 1, lineStyle: 2, priceLineVisible: false, lastValueVisible: false, title });
  safeSetData(series, points);
  return series;
}

export function sma(data, period) {
  const out = [];
  for (let i = 0; i < data.length; i++) {
    if (i < period - 1) continue;
    if (!data[i] || data[i].time == null || !isFinite(+data[i].close)) continue;
    let sum = 0, ok = true;
    for (let j = i - period + 1; j <= i; j++) {
      const c = data[j] && +data[j].close;
      if (!isFinite(c)) { ok = false; break; }
      sum += c;
    }
    if (!ok) continue;
    out.push({ time: data[i].time, value: sum / period });
  }
  return out;
}

export function ema(data, period) {
  const out = [];
  const k = 2 / (period + 1);
  let prev = null;
  for (let i = 0; i < data.length; i++) {
    if (i < period - 1) continue;
    if (prev === null) {
      let sum = 0;
      for (let j = i - period + 1; j <= i; j++) sum += data[j].close;
      prev = sum / period;
    } else {
      prev = data[i].close * k + prev * (1 - k);
    }
    out.push({ time: data[i].time, value: prev });
  }
  return out;
}

export function bollinger(data, period, mult) {
  const mid = [], up = [], lo = [];
  for (let i = 0; i < data.length; i++) {
    if (i < period - 1) continue;
    let sum = 0;
    for (let j = i - period + 1; j <= i; j++) sum += data[j].close;
    const mean = sum / period;
    let v = 0;
    for (let j = i - period + 1; j <= i; j++) v += (data[j].close - mean) ** 2;
    const sd = Math.sqrt(v / period);
    mid.push({ time: data[i].time, value: mean });
    up.push({ time: data[i].time, value: mean + mult * sd });
    lo.push({ time: data[i].time, value: mean - mult * sd });
  }
  return { mid, up, lo };
}

export function rsi(data, period) {
  const out = [];
  let avgG = 0, avgL = 0;
  for (let i = 1; i < data.length; i++) {
    const ch = data[i].close - data[i - 1].close;
    const g = ch > 0 ? ch : 0;
    const l = ch < 0 ? -ch : 0;
    if (i < period) { avgG += g; avgL += l; continue; }
    if (i === period) { avgG /= period; avgL /= period; }
    else {
      avgG = (avgG * (period - 1) + g) / period;
      avgL = (avgL * (period - 1) + l) / period;
    }
    const rs = avgL === 0 ? 100 : avgG / avgL;
    out.push({ time: data[i].time, value: 100 - 100 / (1 + rs) });
  }
  return out;
}

export function macdCalc(data) {
  const e12 = ema(data, 12);
  const e26 = ema(data, 26);
  const map26 = {};
  e26.forEach(x => map26[x.time] = x.value);
  const line = [];
  e12.forEach(x => {
    if (map26[x.time] !== undefined) {
      line.push({ time: x.time, value: x.value - map26[x.time] });
    }
  });
  const sig = [];
  const k = 2 / 10;
  let prev = null;
  for (let i = 0; i < line.length; i++) {
    if (i < 8) { continue; }
    if (prev === null) {
      let s = 0;
      for (let j = i - 8; j <= i; j++) s += line[j].value;
      prev = s / 9;
    } else {
      prev = line[i].value * k + prev * (1 - k);
    }
    sig.push({ time: line[i].time, value: prev });
  }
  const signal = sig.filter(x => x.value !== undefined);
  const mapS = {};
  signal.forEach(x => mapS[x.time] = x.value);
  const hist = line
    .filter(x => mapS[x.time] !== undefined)
    .map(x => ({
      time: x.time,
      value: x.value - mapS[x.time],
      color: (x.value - mapS[x.time]) >= 0 ? 'rgba(63,185,80,0.6)' : 'rgba(248,81,73,0.6)'
    }));
  return { line, signal, hist };
}

export function stochastic(data, kPer, dPer) {
  const kArr = [];
  for (let i = 0; i < data.length; i++) {
    if (i < kPer - 1) continue;
    let hi = -Infinity, lo = Infinity;
    for (let j = i - kPer + 1; j <= i; j++) {
      hi = Math.max(hi, data[j].high);
      lo = Math.min(lo, data[j].low);
    }
    const k = hi === lo ? 50 : ((data[i].close - lo) / (hi - lo)) * 100;
    kArr.push({ time: data[i].time, value: k });
  }
  const dArr = [];
  for (let i = 0; i < kArr.length; i++) {
    if (i < dPer - 1) continue;
    let s = 0;
    for (let j = i - dPer + 1; j <= i; j++) s += kArr[j].value;
    dArr.push({ time: kArr[i].time, value: s / dPer });
  }
  return { k: kArr, d: dArr };
}

export function atr(data, period) {
  const out = [];
  const trs = [];
  for (let i = 0; i < data.length; i++) {
    if (i === 0) { trs.push(data[i].high - data[i].low); continue; }
    const tr = Math.max(
      data[i].high - data[i].low,
      Math.abs(data[i].high - data[i - 1].close),
      Math.abs(data[i].low - data[i - 1].close)
    );
    trs.push(tr);
  }
  for (let i = 0; i < data.length; i++) {
    if (i < period - 1) continue;
    let s = 0;
    for (let j = i - period + 1; j <= i; j++) s += trs[j];
    out.push({ time: data[i].time, value: s / period });
  }
  return out;
}

// ─────────────────────────────────────────────
// رندر روی چارت اصلی
// ─────────────────────────────────────────────

function clearIndSeries() {
  S.maSeries.forEach(s => { try { S.chart.removeSeries(s); } catch (e) {} });
  S.maSeries = [];
  if (S.emaSeries) { try { S.chart.removeSeries(S.emaSeries); } catch (e) {} S.emaSeries = null; }
  S.bbSeries.forEach(s => { try { S.chart.removeSeries(s); } catch (e) {} });
  S.bbSeries = [];
  if (S.volSeries) { try { S.chart.removeSeries(S.volSeries); } catch (e) {} S.volSeries = null; }
  (S.frvpSeries || []).forEach(s => { try { S.chart.removeSeries(s); } catch (e) {} });
  S.frvpSeries = [];
  // price lines on candle series
  try {
    if (S.series && S._frvpPriceLines) {
      S._frvpPriceLines.forEach(function (pl) {
        try { S.series.removePriceLine(pl); } catch (e0) {}
      });
    }
  } catch (e1) {}
  S._frvpPriceLines = [];
  futureOverlaySeries.forEach(s => { try { S.chart.removeSeries(s); } catch (e) {} });
  futureOverlaySeries = [];
  Object.keys(futurePaneSeries).forEach(key => {
    const value = futurePaneSeries[key];
    const list = Array.isArray(value) ? value : [value];
    const chart = key === 'rsi' ? S.rsiChart : key === 'macd' ? S.macdChart : key === 'stoch' ? S.stochChart : S.atrChart;
    list.filter(Boolean).forEach(s => { try { chart && chart.removeSeries(s); } catch (e) {} });
    futurePaneSeries[key] = Array.isArray(value) ? [] : null;
  });
}

export function applyIndicators() {
  if (!S.chart || !S.candles || !S.candles.length) return;
  clearIndSeries();
  const d = S.candles;

  // MA
  if (S.inds.ma) {
    const colors = ['#f0b90b', '#58a6ff', '#a371f7'];
    [7, 25, 99].forEach((per, i) => {
      const s = S.chart.addLineSeries({
        color: colors[i],
        lineWidth: 1,
        priceLineVisible: false,
        lastValueVisible: true,
        title: 'MA' + per
      });
      safeSetData(s, sma(d, per));
      S.maSeries.push(s);
      futureOverlaySeries.push(addFutureLine(S.chart, sma(d, per), colors[i], 'MA' + per + ' forecast'));
    });
  }

  // EMA
  if (S.inds.ema) {
    S.emaSeries = S.chart.addLineSeries({
      color: '#ff7b72', lineWidth: 2,
      priceLineVisible: false, title: 'EMA21'
    });
    safeSetData(S.emaSeries, ema(d, 21));
    futureOverlaySeries.push(addFutureLine(S.chart, ema(d, 21), '#ff7b72', 'EMA21 forecast'));
  }

  // Bollinger
  if (S.inds.bb) {
    const bb = bollinger(d, 20, 2);
    const mid = S.chart.addLineSeries({ color: '#8b949e', lineWidth: 1, priceLineVisible: false, title: 'BB' });
    const up  = S.chart.addLineSeries({ color: '#58a6ff', lineWidth: 1, lineStyle: 2, priceLineVisible: false });
    const lo  = S.chart.addLineSeries({ color: '#58a6ff', lineWidth: 1, lineStyle: 2, priceLineVisible: false });
    safeSetData(mid, bb.mid);
    safeSetData(up, bb.up);
    safeSetData(lo, bb.lo);
    S.bbSeries = [mid, up, lo];
    futureOverlaySeries.push(addFutureLine(S.chart, bb.mid, '#8b949e', 'BB mid forecast'));
    futureOverlaySeries.push(addFutureLine(S.chart, bb.up, '#58a6ff', 'BB upper forecast'));
    futureOverlaySeries.push(addFutureLine(S.chart, bb.lo, '#58a6ff', 'BB lower forecast'));
  }

  // Volume
  if (S.inds.vol) {
    S.volSeries = S.chart.addHistogramSeries({
      priceFormat: { type: 'volume' },
      priceScaleId: 'vol',
      color: 'rgba(88,166,255,0.35)'
    });
    S.chart.priceScale('vol').applyOptions({ scaleMargins: { top: 0.8, bottom: 0 } });
    const vols = d.map(c => ({
      time: c.time,
      value: c.volume || Math.abs(c.close - c.open) * 1000,
      color: c.close >= c.open ? 'rgba(63,185,80,0.35)' : 'rgba(248,81,73,0.35)'
    }));
    safeSetData(S.volSeries, vols);
  }


  // Fixed Range Volume Profile — فقط priceLine (بدون خط تکراری)
  if (S.inds.frvp) {
    try {
      const vp = fixedRangeVolumeProfile(d, 100, 24);
      if (vp && vp.poc && S.series) {
        S._frvp = vp;
        S._frvpPriceLines = [];
        const used = [];
        const near = function (a, b) {
          const ref = Math.max(Math.abs(+b), 1);
          return Math.abs(+a - +b) / ref < 0.0015; // ~0.15%
        };
        const mk = function (price, color, title) {
          if (!(price > 0) || !isFinite(+price)) return;
          for (let i = 0; i < used.length; i++) {
            if (near(price, used[i])) return; // جلوگیری از برچسب روی هم
          }
          used.push(+price);
          try {
            const pl = S.series.createPriceLine({
              price: +price,
              color: color,
              lineWidth: title === 'POC' ? 2 : 1,
              lineStyle: 2,
              axisLabelVisible: true,
              title: title
            });
            S._frvpPriceLines.push(pl);
          } catch (eL) {}
        };
        mk(vp.poc, '#f0b90b', 'POC');
        mk(vp.vah, '#3fb950', 'VAH');
        mk(vp.val, '#f85149', 'VAL');
        // HVN فقط اگر از POC/VAH/VAL جدا باشد
        let hvnN = 0;
        (vp.hvn || []).forEach(function (h) {
          if (hvnN >= 2) return;
          if (near(h.price, vp.poc) || near(h.price, vp.vah) || near(h.price, vp.val)) return;
          hvnN++;
          mk(h.price, '#a371f7', 'HVN' + hvnN);
        });
      }
    } catch (eVp) {
      console.warn('[FRVP]', eVp);
    }
  } else {
    S._frvp = null;
  }


  // RSI, MACD, Stoch, ATR panes
  renderRsiPane(d);
  renderMacdPane(d);
  renderStochPane(d);
  renderAtrPane(d);
  try { S.chart.timeScale().applyOptions({ rightOffset: 6 }); } catch (e) {}
}

// ─── RSI pane ───
function renderRsiPane(d) {
  const el = document.getElementById('rsiBox');
  if (!el) return;
  if (!S.inds.rsi) { el.classList.remove('show'); return; }
  el.classList.add('show');

  if (!S.rsiChart) {
    const dark = document.documentElement.getAttribute('data-theme') !== 'light';
    S.rsiChart = LightweightCharts.createChart(el, {
      layout: { background: { type: 'solid', color: dark ? '#0d1117' : '#ffffff' }, textColor: dark ? '#8b949e' : '#656d76', fontSize: 10 },
      grid: { vertLines: { color: dark ? '#21262d' : '#eaeef2' }, horzLines: { color: dark ? '#21262d' : '#eaeef2' } },
      rightPriceScale: { borderColor: dark ? '#30363d' : '#d0d7de' },
      timeScale: { borderColor: dark ? '#30363d' : '#d0d7de', visible: false },
      width: el.clientWidth, height: 80
    });
    S.rsiSeries = S.rsiChart.addLineSeries({ color: '#a371f7', lineWidth: 2, title: 'RSI' });
    S.rsiSeries.createPriceLine({ price: 70, color: 'rgba(248,81,73,0.5)', lineWidth: 1, lineStyle: 2, axisLabelVisible: true, title: '' });
    S.rsiSeries.createPriceLine({ price: 30, color: 'rgba(63,185,80,0.5)', lineWidth: 1, lineStyle: 2, axisLabelVisible: true, title: '' });
  }
  safeSetData(S.rsiSeries, rsi(d, 14));
  futurePaneSeries.rsi = addFutureLine(S.rsiChart, rsi(d, 14), '#d2a8ff', 'RSI forecast');
  const rng = S.chart.timeScale().getVisibleLogicalRange();
  if (rng) S.rsiChart.timeScale().setVisibleLogicalRange(rng);
}

// ─── MACD pane ───
function renderMacdPane(d) {
  const el = document.getElementById('macdBox');
  if (!el) return;
  if (!S.inds.macd) { el.classList.remove('show'); return; }
  el.classList.add('show');

  if (!S.macdChart) {
    const dark = document.documentElement.getAttribute('data-theme') !== 'light';
    S.macdChart = LightweightCharts.createChart(el, {
      layout: { background: { type: 'solid', color: dark ? '#0d1117' : '#ffffff' }, textColor: dark ? '#8b949e' : '#656d76', fontSize: 10 },
      grid: { vertLines: { color: dark ? '#21262d' : '#eaeef2' }, horzLines: { color: dark ? '#21262d' : '#eaeef2' } },
      rightPriceScale: { borderColor: dark ? '#30363d' : '#d0d7de' },
      timeScale: { borderColor: dark ? '#30363d' : '#d0d7de', visible: false },
      width: el.clientWidth, height: 90
    });
    S.macdHist   = S.macdChart.addHistogramSeries({ priceLineVisible: false });
    S.macdSeries = S.macdChart.addLineSeries({ color: '#58a6ff', lineWidth: 1.5, title: 'MACD' });
    S.macdSignal = S.macdChart.addLineSeries({ color: '#f0b90b', lineWidth: 1.5, title: 'Signal' });
  }
  const m = macdCalc(d);
  safeSetData(S.macdSeries, m.line);
  safeSetData(S.macdSignal, m.signal);
  safeSetData(S.macdHist, m.hist);
  futurePaneSeries.macd = [
    addFutureLine(S.macdChart, m.line, '#79c0ff', 'MACD forecast'),
    addFutureLine(S.macdChart, m.signal, '#ffd866', 'Signal forecast')
  ].filter(Boolean);
  const rng = S.chart.timeScale().getVisibleLogicalRange();
  if (rng) S.macdChart.timeScale().setVisibleLogicalRange(rng);
}

// ─── Stoch pane ───
function renderStochPane(d) {
  const el = document.getElementById('stochBox');
  if (!el) return;
  if (!S.inds.stoch) { el.classList.remove('show'); return; }
  el.classList.add('show');

  if (!S.stochChart) {
    const dark = document.documentElement.getAttribute('data-theme') !== 'light';
    S.stochChart = LightweightCharts.createChart(el, {
      layout: { background: { type: 'solid', color: dark ? '#0d1117' : '#ffffff' }, textColor: dark ? '#8b949e' : '#656d76', fontSize: 10 },
      grid: { vertLines: { color: dark ? '#21262d' : '#eaeef2' }, horzLines: { color: dark ? '#21262d' : '#eaeef2' } },
      rightPriceScale: { borderColor: dark ? '#30363d' : '#d0d7de' },
      timeScale: { visible: false },
      width: el.clientWidth, height: 80
    });
    S.stochK = S.stochChart.addLineSeries({ color: '#58a6ff', lineWidth: 1.5, title: '%K' });
    S.stochD = S.stochChart.addLineSeries({ color: '#f0b90b', lineWidth: 1.5, title: '%D' });
    S.stochK.createPriceLine({ price: 80, color: 'rgba(248,81,73,0.4)', lineWidth: 1, lineStyle: 2 });
    S.stochK.createPriceLine({ price: 20, color: 'rgba(63,185,80,0.4)', lineWidth: 1, lineStyle: 2 });
  }
  const st = stochastic(d, 14, 3);
  safeSetData(S.stochK, st.k);
  safeSetData(S.stochD, st.d);
  futurePaneSeries.stoch = [
    addFutureLine(S.stochChart, st.k, '#79c0ff', '%K forecast'),
    addFutureLine(S.stochChart, st.d, '#ffd866', '%D forecast')
  ].filter(Boolean);
  const rng = S.chart.timeScale().getVisibleLogicalRange();
  if (rng) S.stochChart.timeScale().setVisibleLogicalRange(rng);
}

// ─── ATR pane ───
function renderAtrPane(d) {
  const el = document.getElementById('atrBox');
  if (!el) return;
  if (!S.inds.atr) { el.classList.remove('show'); return; }
  el.classList.add('show');

  if (!S.atrChart) {
    const dark = document.documentElement.getAttribute('data-theme') !== 'light';
    S.atrChart = LightweightCharts.createChart(el, {
      layout: { background: { type: 'solid', color: dark ? '#0d1117' : '#ffffff' }, textColor: dark ? '#8b949e' : '#656d76', fontSize: 10 },
      grid: { vertLines: { color: dark ? '#21262d' : '#eaeef2' }, horzLines: { color: dark ? '#21262d' : '#eaeef2' } },
      rightPriceScale: { borderColor: dark ? '#30363d' : '#d0d7de' },
      timeScale: { visible: false },
      width: el.clientWidth, height: 80
    });
    S.atrSeries = S.atrChart.addLineSeries({ color: '#a371f7', lineWidth: 2, title: 'ATR' });
  }
  const atrData = atr(d, 14);
  safeSetData(S.atrSeries, atrData);
  futurePaneSeries.atr = addFutureLine(S.atrChart, atrData, '#d2a8ff', 'ATR forecast');
  const rng = S.chart.timeScale().getVisibleLogicalRange();
  if (rng) S.atrChart.timeScale().setVisibleLogicalRange(rng);
}

// ─────────────────────────────────────────────
// Toggle اندیکاتور
// ─────────────────────────────────────────────
export function toggleInd(name, btn) {
  S.inds[name] = !S.inds[name];
  document.querySelectorAll('.ind-bar button[data-ind="' + name + '"]').forEach(b => {
    b.classList.toggle('on', S.inds[name]);
    b.setAttribute('aria-pressed', String(!!S.inds[name]));
  });
  applyIndicators();
  
  // 🆕 اگر چارت Focus باز است، آن را هم به‌روزرسانی کن
  const focusModal = document.getElementById('focusModal');
  if (focusModal && focusModal.classList.contains('open')) {
    if (typeof window.buildFocusChart === 'function') {
      try { window.buildFocusChart(); } catch (e) { console.error('[Focus] Update error:', e); }
    }
  }
}

window.toggleInd = toggleInd;



================================================================================
FILE: js\chart\main-chart.js
SIZE: 4847
SHA256: 6109C1D4A53EB37E03FF01A3C944B0A320DDA0EA342F4B5E3C90F804C8623FF6
================================================================================
/**
 * js/chart/main-chart.js
 * Tabdeal Pro Terminal — چارت اصلی کندل
 */

import { S } from '../core/state.js';
import { loadCandles } from '../market/candles.js';

/**
 * ساخت چارت اصلی
 */
export function initChart() {
  const container = document.getElementById('chartBox');
  if (!container) {
    console.warn('[chart] #chartBox یافت نشد');
    return;
  }
  if (typeof LightweightCharts === 'undefined') {
    console.error('[chart] LightweightCharts لود نشده');
    return;
  }

  const dark = document.documentElement.getAttribute('data-theme') !== 'light';

  S.chart = LightweightCharts.createChart(container, {
    layout: {
      background: { type: 'solid', color: dark ? '#0d1117' : '#ffffff' },
      textColor:  dark ? '#8b949e' : '#656d76',
      fontSize: 12
    },
    grid: {
      vertLines: { color: dark ? '#21262d' : '#eaeef2' },
      horzLines: { color: dark ? '#21262d' : '#eaeef2' }
    },
    crosshair: { mode: LightweightCharts.CrosshairMode.Normal },
    rightPriceScale: {
      borderColor: dark ? '#30363d' : '#d0d7de',
      scaleMargins: { top: 0.08, bottom: 0.08 }
    },
    timeScale: {
      borderColor: dark ? '#30363d' : '#d0d7de',
      timeVisible: true,
      secondsVisible: false,
      rightOffset: 5,
      barSpacing: 14,
      minBarSpacing: 6
    },
    width: container.clientWidth,
    height: container.clientHeight || 300
  });

  S.series = S.chart.addCandlestickSeries({
    upColor:        '#26a69a',
    downColor:      '#ef5350',
    borderUpColor:  '#26a69a',
    borderDownColor:'#ef5350',
    wickUpColor:    '#26a69a',
    wickDownColor:  '#ef5350',
    borderVisible:  true,
    wickVisible:    true
  });

  // resize
  window.addEventListener('resize', () => {
    if (!S.chart) return;
    S.chart.applyOptions({
      width:  container.clientWidth,
      height: container.clientHeight || 300
    });
  });

  // همگام‌سازی zoom با چارت‌های فرعی
  S.chart.timeScale().subscribeVisibleLogicalRangeChange(range => {
    if (!range) return;
    if (S.rsiChart   && S.inds.rsi)   S.rsiChart.timeScale().setVisibleLogicalRange(range);
    if (S.macdChart  && S.inds.macd)  S.macdChart.timeScale().setVisibleLogicalRange(range);
    if (S.stochChart && S.inds.stoch) S.stochChart.timeScale().setVisibleLogicalRange(range);
    if (S.atrChart   && S.inds.atr)   S.atrChart.timeScale().setVisibleLogicalRange(range);
  });

  console.log('[chart] init done');
}

/**
 * تغییر تایم‌فریم
 */
/** همگام‌سازی labTF با تایم‌فریم چارت (همه TFها از جمله 3m) */
function syncLabTF(tf) {
  const labTF = document.getElementById('labTF');
  if (!labTF || !tf) return;
  const opts = Array.from(labTF.options || []).map(o => o.value);
  if (!opts.includes(tf)) {
    const o = document.createElement('option');
    o.value = tf;
    o.textContent = tf;
    labTF.appendChild(o);
  }
  labTF.value = tf;
}

export function setTF(tf, btn) {
  try {
    if (window.lockUserTf) window.lockUserTf();
    else if (window.SmartTF) {
      window.SmartTF.userLocked = true;
      window.SmartTF.autoSwitch = false;
    }
  } catch (e) {}
  try { window.setTF = setTF; } catch (e) {}
  S.tf = tf;
  document.querySelectorAll('#tfBar button[data-tf]').forEach(b => {
    b.classList.toggle('on', b.getAttribute('data-tf') === tf);
  });
  // ⭐ Lab / تحلیل / موتورها → همان TF
  syncLabTF(tf);

  const p = loadCandles();
  const after = () => {
    const labModal = document.getElementById('labModal');
    if (labModal && labModal.classList.contains('open') && typeof window.labRun === 'function') {
      try { window.labRun(); } catch (e) {}
    }
    // اگر Focus باز است با TF جدید بساز
    const focusModal = document.getElementById('focusModal');
    if (focusModal && focusModal.classList.contains('open') && typeof window.buildFocusChart === 'function') {
      try { window.buildFocusChart(); } catch (e) {}
    }
  };
  if (p && typeof p.then === 'function') p.then(after).catch(after);
  else setTimeout(after, 400);
}

/**
 * زوم روی چارت
 */
export function zoomChart(dir) {
  if (!S.chart) return;
  const ts = S.chart.timeScale();
  const r = ts.getVisibleLogicalRange();
  if (!r) return;
  const mid = (r.from + r.to) / 2;
  const span = r.to - r.from;
  const newSpan = dir > 0 ? span * 0.7 : span * 1.4;
  const half = newSpan / 2;
  ts.setVisibleLogicalRange({ from: mid - half, to: mid + half });
}

/**
 * بازنشانی زوم
 */
export function resetZoom() {
  if (!S.chart || !S.candles.length) return;
  const n = S.candles.length;
  const visible = Math.min(70, n);
  S.chart.timeScale().setVisibleLogicalRange({
    from: n - visible,
    to:   n + 2
  });
}
try { window.setTF = setTF; } catch (e) {}



================================================================================
FILE: js\chart\position-lines.js
SIZE: 7296
SHA256: 471EFB9EB8F9435445720EE0F2CB9FD882CACAC6A68A584954BB1A61ACD3ED57
================================================================================
/**
 * position-lines.js
 * خطوط پوزیشن دستی + برچسب سود/زیان سمت چپ چارت
 * فقط manual (نه auto-trader / auto-mini)
 */
import { S } from '../core/state.js';

const _priceLines = { main: [], focus: [] };
const _labelLayers = { main: null, focus: null };

function isManualPos(p) {
  if (!p) return false;
  if (p.autoMini || p.fromAuto || p.autoTrade || p.bot === 'auto' || p.bot === 'mini') return false;
  if (p.source === 'auto' || p.source === 'auto-mini' || p.source === 'auto-trader') return false;
  return true;
}

function liqPrice(entry, side, lev) {
  lev = Math.max(1, Number(lev) || 10);
  const mmr = 0.004;
  if (side === 'BUY' || side === 'LONG') return entry * (1 - 1 / lev + mmr);
  return entry * (1 + 1 / lev - mmr);
}

function defaultTPSL(entry, side, lev) {
  const dist = entry * 0.004;
  const liq = liqPrice(entry, side, lev);
  if (side === 'BUY' || side === 'LONG') {
    return { tp: entry + dist * 2, sl: Math.max(entry - dist * 1.2, liq * 1.002), liq };
  }
  return { tp: entry - dist * 2, sl: Math.min(entry + dist * 1.2, liq * 0.998), liq };
}

function pnlAt(entry, qty, side, price) {
  const q = Math.abs(qty);
  if (side === 'BUY' || side === 'LONG' || qty > 0) return q * (price - entry);
  return q * (entry - price);
}

function clearPriceLines(series, list) {
  if (!list || !list.length) return;
  list.forEach(pl => {
    try {
      if (series && typeof series.removePriceLine === 'function') series.removePriceLine(pl);
      else if (pl && typeof pl.remove === 'function') pl.remove();
    } catch (e) {}
  });
  list.length = 0;
}

function ensureLabelLayer(containerId, key) {
  const box = document.getElementById(containerId);
  if (!box) return null;
  if (getComputedStyle(box).position === 'static') box.style.position = 'relative';
  let layer = box.querySelector('.pos-line-labels');
  if (!layer) {
    layer = document.createElement('div');
    layer.className = 'pos-line-labels';
    layer.style.cssText = 'position:absolute;inset:0;pointer-events:none;z-index:20;overflow:hidden;';
    box.appendChild(layer);
  }
  _labelLayers[key] = layer;
  return layer;
}

function clearLabels(key) {
  const layer = _labelLayers[key];
  if (layer) layer.innerHTML = '';
}

function addDashedLine(series, price, color) {
  if (!series || !(price > 0)) return null;
  try {
    return series.createPriceLine({
      price: +price,
      color,
      lineWidth: 1,
      lineStyle: 2,
      axisLabelVisible: false, // مهم: برچسب راست خاموش
      title: ''
    });
  } catch (e) {
    return null;
  }
}

function placeLeftLabel(layer, series, price, text, color) {
  if (!layer || !series || !(price > 0)) return;
  let y = null;
  try { y = series.priceToCoordinate(+price); } catch (e) { y = null; }
  if (y == null || !isFinite(y)) return;

  const el = document.createElement('div');
  el.textContent = text;
  el.style.cssText = [
    'position:absolute',
    'left:8px',
    'top:' + Math.round(y - 9) + 'px',
    'padding:2px 8px',
    'border-radius:6px',
    'font-size:11px',
    'font-weight:700',
    'font-variant-numeric:tabular-nums',
    'letter-spacing:0.2px',
    'color:#0b1220',
    'background:' + color,
    'box-shadow:0 2px 8px rgba(0,0,0,.35)',
    'white-space:nowrap',
    'max-width:70%',
    'overflow:hidden',
    'text-overflow:ellipsis',
    'opacity:0.95'
  ].join(';');
  layer.appendChild(el);
}

/**
 * رسم روی یک series داخل یک container
 */
export function drawPositionLinesOnSeries(series, bucketKey, containerId) {
  if (!series) return;

  clearPriceLines(series, _priceLines[bucketKey]);
  _priceLines[bucketKey] = [];
  clearLabels(bucketKey);

  const sym = S.symbol || 'BTCUSDT';
  const positions = (S.positions || []).filter(p => p.symbol === sym && isManualPos(p));
  if (!positions.length) return;

  // فقط آخرین پوزیشن دستی هم‌نماد (جلوگیری از شلوغی)
  const p = positions[positions.length - 1];
  const entry = Number(p.entry || p.price || 0);
  if (!(entry > 0)) return;

  const qty = Number(p.qty || 0);
  const side = qty >= 0 ? 'BUY' : 'SELL';
  const lev = Number(p.leverage || S.leverage || 10);
  // TP/SL فقط اگر کاربر خودش تنظیم کرده باشد — پیش‌فرض خودکار نه
  const userTp = Number(p.tp || p.takeProfit || 0);
  const userSl = Number(p.sl || p.stopLoss || 0);
  // از S.tpsl هم بخوان (اگر attach شده)
  try {
    (S.tpsl || []).forEach(t => {
      if (!t || t.status !== 'ACTIVE') return;
      if (t.posId && p.id && String(t.posId) !== String(p.id)) return;
      if (t.symbol && t.symbol !== p.symbol) return;
      if (t.kind === 'TP' || t.type === 'TP') { if (!(userTp > 0) && t.trigger > 0) {/* skip - use only explicit pos fields */} }
    });
  } catch (e) {}

  const liq = Number(p.liq || p.liquidationPrice || 0) || liqPrice(entry, side, lev);
  const margin = Math.abs(qty) * entry / Math.max(1, lev);

  const lines = [
    { price: entry, color: '#3b82f6', label: 'ENTRY  ' + entry.toFixed(2) + '  ·  x' + lev + '  ·  ' + Math.abs(qty).toFixed(4) + '  ·  mrg ' + margin.toFixed(1) },
    { price: liq,   color: '#eab308', label: 'LIQ  ' + liq.toFixed(2) }
  ];
  if (userTp > 0) {
    const tpPnl = pnlAt(entry, qty, side, userTp);
    lines.push({ price: userTp, color: '#22c55e', label: 'TP  ' + userTp.toFixed(2) + '  ·  ' + (tpPnl >= 0 ? '+' : '') + tpPnl.toFixed(1) + ' USDT' });
  }
  if (userSl > 0) {
    const slPnl = pnlAt(entry, qty, side, userSl);
    lines.push({ price: userSl, color: '#ef4444', label: 'SL  ' + userSl.toFixed(2) + '  ·  ' + (slPnl >= 0 ? '+' : '') + slPnl.toFixed(1) + ' USDT' });
  }

  lines.forEach(L => {
    const pl = addDashedLine(series, L.price, L.color);
    if (pl) _priceLines[bucketKey].push(pl);
  });

  const layer = ensureLabelLayer(containerId, bucketKey);
  if (layer) {
    lines.forEach(L => placeLeftLabel(layer, series, L.price, L.label, L.color));
  }
}

export function refreshAllPositionLines() {
  try {
    if (S.series) drawPositionLinesOnSeries(S.series, 'main', 'chartBox');
  } catch (e) { console.warn('[POS-LINES] main', e); }
  try {
    if (S.focusSeries) drawPositionLinesOnSeries(S.focusSeries, 'focus', 'focusChartBox');
  } catch (e) { console.warn('[POS-LINES] focus', e); }
}

export function clearAllPositionLines() {
  try { if (S.series) clearPriceLines(S.series, _priceLines.main); } catch (e) {}
  try { if (S.focusSeries) clearPriceLines(S.focusSeries, _priceLines.focus); } catch (e) {}
  _priceLines.main = [];
  _priceLines.focus = [];
  clearLabels('main');
  clearLabels('focus');
}

let _timer = null;
export function schedulePositionLinesRefresh() {
  if (_timer) clearTimeout(_timer);
  _timer = setTimeout(refreshAllPositionLines, 80);
}

if (typeof window !== 'undefined') {
  window.refreshAllPositionLines = refreshAllPositionLines;
  window.schedulePositionLinesRefresh = schedulePositionLinesRefresh;
  window.clearAllPositionLines = clearAllPositionLines;

  // همگام با اسکرول/زوم چارت — برچسب‌ها را جابه‌جا کن
  setInterval(() => {
    try {
      if ((S.positions || []).some(isManualPos)) refreshAllPositionLines();
    } catch (e) {}
  }, 2000);
}



================================================================================
FILE: js\chart\prediction.js
SIZE: 17149
SHA256: 06CE1301B08897FEC58B4734B729B48E8B970CB22AD4D74835A93C2812F2B207
================================================================================
/**
 * js/chart/prediction.js
 * Tabdeal Pro Terminal — موتور پیش‌بینی چندعاملی
 */

import { S } from '../core/state.js';
import { TF_SEC } from '../config/constants.js';
import { atr, rsi, macdCalc, bollinger, ema } from './indicators.js';
import { fmt } from '../core/utils.js';

// ─────────────────────────────────────────────
// هسته امتیازدهی سیگنال
// ─────────────────────────────────────────────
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

// ─────────────────────────────────────────────
// پیش‌بینی پیشرفته
// ─────────────────────────────────────────────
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

  // کالیبراسیون از تستر (اگر موجود باشد)
  try {
    const cal = (typeof window !== 'undefined' && (window.__predCal || (window.S && window.S.predCal))) || null;
    if (cal) {
      if (cal.dirBias) dirScore += Number(cal.dirBias) * 8; // تقویت اثر bias روی جهت
      // اگر دقت تاریخی ضعیف بوده، strength را کمی محافظه‌کار کن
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
      // rangeScale روی ATR مؤثر می‌شود پایین‌تر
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

  // نسبت wick از رژیم اخیر (۲۰–۴۰ کندل) + تقارن ترند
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
      // در ترند صعودی: wick پایین معمولاً کوتاه‌تر؛ نزولی بالعکس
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

  // حجم میانه برای پیش‌بینی volume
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
    // FRVP bias: اگر خارج از Value Area است، کمی به سمت POC بکش
    try {
      const vp = (typeof window !== 'undefined' && window.S && window.S._frvp) ? window.S._frvp : null;
      if (vp && vp.poc > 0 && isFinite(vp.poc)) {
        const poc = +vp.poc;
        const vah = +vp.vah || poc;
        const val = +vp.val || poc;
        if (c > vah) c = c * 0.88 + Math.min(c, vah + (c - vah) * 0.35) * 0.12;
        else if (c < val) c = c * 0.88 + Math.max(c, val - (val - c) * 0.35) * 0.12;
        // جذب ضعیف به POC
        c = c * 0.97 + poc * 0.03;
        // جهت کلی اگر بایاس خرید/فروش قوی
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
    // حجم پیش‌بینی: میانه × ضریب بر اساس قدرت حرکت و فاصله افق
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

// ─── Wrapper برای سازگاری ───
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
 * منبع واحد پیش‌بینی برای Lab + فوکوس + تستر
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



================================================================================
FILE: js\chart\pred-tester.js
SIZE: 51979
SHA256: EA16E3D92B7CF4EA64B65A4AD33DF2B897DAAE89E7669B06857F17AC1569737A
================================================================================
/**
 * pred-tester.js
 * تستر دقت پیش‌بینی کندل + گزارش + کالیبراسیون خودکار
 *
 * - هر بار پیش‌بینی ذخیره می‌شود
 * - بعد از بسته شدن کندل واقعی، با پیش‌بینی مقایسه می‌شود
 * - متریک: جهت، خطای High/Low، خطای Close، حجم (اگر باشد)
 * - کالیبراسیون bias برای پیش‌بینی‌های بعدی
 * - پنل گزارش در فوکوس
 */
import { S } from '../core/state.js';
import { TF_SEC } from '../config/constants.js';

const STORE_KEY = 'bitking_pred_tester_v1';
const CAL_KEY = 'bitking_pred_cal_v1';
const MAX_LOG = 1200;

/** @type {{logs: any[], stats: object}} */
let STATE = loadState();

function loadState() {
  try {
    const raw = localStorage.getItem(STORE_KEY);
    if (!raw) return { logs: [], stats: emptyStats(), byKey: {} };
    const o = JSON.parse(raw);
    return {
      logs: Array.isArray(o.logs) ? o.logs : [],
      stats: Object.assign(emptyStats(), o.stats || {}),
      byKey: (o.byKey && typeof o.byKey === 'object') ? o.byKey : {}
    };
  } catch (e) {
    return { logs: [], stats: emptyStats(), byKey: {} };
  }
}

function emptyStats() {
  return {
    n: 0,
    dirHits: 0,
    closeErrPctSum: 0,
    highErrPctSum: 0,
    lowErrPctSum: 0,
    rangeErrPctSum: 0,
    volErrPctSum: 0,
    volN: 0,
    strongN: 0,
    strongDirHits: 0
  };
}

function bucketKey(sym, tf) {
  return String(sym || 'BTCUSDT') + '|' + String(tf || '15m');
}


/** پاک‌سازی ملایم: فقط تکرارهای الکی همان actC — یکی را نگه می‌دارد، بقیهٔ تکراری را حذف */
function sanitizeCorruptedEvals() {
  try {
    if (!STATE.logs || !STATE.logs.length) return 0;
    const evals = STATE.logs.filter(function (r) { return r && r.evaluated && r.actual; });
    if (evals.length < 4) return 0;

    const groups = {};
    evals.forEach(function (r) {
      const ac = r.actual && r.actual.c;
      if (ac == null || !isFinite(+ac)) return;
      // کلید: sym|tf|close + bucket زمان واقعی اگر باشد
      const bt = r.actual.t != null ? Math.floor(+r.actual.t) : '';
      const k = (r.sym || '') + '|' + (r.tf || '') + '|' + (+ac).toFixed(2) + '|' + bt;
      if (!groups[k]) groups[k] = [];
      groups[k].push(r);
    });

    let removed = 0;
    const dropIds = {};
    Object.keys(groups).forEach(function (k) {
      const g = groups[k];
      if (g.length <= 1) return;
      // نگه داشتن اولین (قدیمی‌ترین predTime)، حذف تکرارها
      g.sort(function (a, b) { return (a.predTime || 0) - (b.predTime || 0); });
      for (let i = 1; i < g.length; i++) {
        if (g[i] && g[i].id) dropIds[g[i].id] = true;
      }
    });

    if (Object.keys(dropIds).length) {
      STATE.logs = STATE.logs.filter(function (r) {
        if (r && r.id && dropIds[r.id]) { removed++; return false; }
        return true;
      });
      try { saveState(); } catch (eS) {}
      console.warn('[PRED-TEST] soft-sanitize · removed duplicates=', removed, '· kept unique');
    }
    return removed;
  } catch (e) {
    return 0;
  }
}

/** یک‌بار قله‌های غیرواقعی ۱۰۰٪ را از localStorage پاک کن */
function scrubFakePeaks() {
  try {
    const PEAK_KEY = 'bitking_pred_peak_v1';
    const raw = localStorage.getItem(PEAK_KEY);
    if (!raw) return;
    const peaks = JSON.parse(raw) || {};
    let changed = false;
    Object.keys(peaks).forEach(function (k) {
      const p = peaks[k];
      if (!p) return;
      // قله ≥ ۹۵٪ با n کم یا مشکوک → حذف
      if (p.peak50 != null && p.peak50 >= 95 && (p.peak50N || 0) < 40) {
        delete peaks[k];
        changed = true;
      }
      if (p.peak50 != null && p.peak50 >= 99) {
        delete peaks[k];
        changed = true;
      }
    });
    if (changed) {
      localStorage.setItem(PEAK_KEY, JSON.stringify(peaks));
      console.warn('[PRED-TEST] scrubbed fake peaks (≥95–100%)');
    }
  } catch (e) {}
}


function ensureBucket(key) {
  if (!STATE.byKey) STATE.byKey = {};
  if (!STATE.byKey[key]) STATE.byKey[key] = emptyStats();
  return STATE.byKey[key];
}

/** برای لاگ‌های قدیمی بدون horizon: داخل هر batch بر اساس زمان رتبه‌بندی کن */
function backfillHorizons() {
  try {
    const byBatch = {};
    (STATE.logs || []).forEach(function (r) {
      if (!r) return;
      if (r.horizon != null && Number(r.horizon) > 0) return;
      const b = r.batchId || ('_solo_' + r.id);
      if (!byBatch[b]) byBatch[b] = [];
      byBatch[b].push(r);
    });
    Object.keys(byBatch).forEach(function (b) {
      const arr = byBatch[b].slice().sort(function (a, c2) {
        return Math.floor(Number(a.predTime)) - Math.floor(Number(c2.predTime));
      });
      // batch تکی (لاگ قدیمی): horizon=1
      if (arr.length === 1) {
        arr[0].horizon = 1;
        return;
      }
      arr.forEach(function (r, i) { r.horizon = i + 1; });
    });
  } catch (e) {}
}



function saveState() {
  try {
    // trim
    if (STATE.logs.length > MAX_LOG) STATE.logs = STATE.logs.slice(-MAX_LOG);
    localStorage.setItem(STORE_KEY, JSON.stringify(STATE));
  } catch (e) {}
}

function loadCal() {
  try {
    const raw = localStorage.getItem(CAL_KEY);
    if (!raw) return { dirBias: 0, rangeScale: 1, highScale: 1, lowScale: 1, volScale: 1, updatedAt: 0, samples: 0 };
    const o = Object.assign({ dirBias: 0, rangeScale: 1, highScale: 1, lowScale: 1, volScale: 1, samples: 0 }, JSON.parse(raw));
    if (o.rangeScale != null) o.rangeScale = Math.max(0.72, Math.min(1.45, +o.rangeScale));
    if (o.lowScale != null) o.lowScale = Math.max(0.65, Math.min(1.35, +o.lowScale));
    if (o.highScale != null) o.highScale = Math.max(0.65, Math.min(1.35, +o.highScale));
    return o;
  } catch (e) {
    return { dirBias: 0, rangeScale: 1, highScale: 1, lowScale: 1, volScale: 1, samples: 0 };
  }
}

function saveCal(cal) {
  try { localStorage.setItem(CAL_KEY, JSON.stringify(cal)); } catch (e) {}
  try { window.__predCal = cal; } catch (e) {}
}

export function getPredCalibration() {
  return loadCal();
}

/**
 * ثبت یک دسته پیش‌بینی (مثلاً 8–14 کندل آینده)
 * forecast: [{time, open, high, low, close, volume?}]
 * meta: { source, strong, signalDir }
 */
function detectStrongContext(meta) {
  try {
    if (meta && meta.strong === true && meta.source === 'explicit') return true;
    // فقط سیگنال واقعاً قوی — نه هر conf متوسط
    const ls = (typeof S !== 'undefined' && S.labSignal) ? S.labSignal : (window.S && window.S.labSignal);
    if (ls) {
      const st = String(ls.state || ls.signal || ls.side || '').toUpperCase();
      const conf = (+ls.confidence || +ls.conf || 0);
      if (st.indexOf('STRONG') >= 0 && conf >= 72) return true;
    }
    if (window.__lastWhaleDanger && (Date.now() - (window.__lastWhaleDanger.at || 0) < 120000)) {
      if ((window.__lastWhaleDanger.score || 0) >= 0.45) return true;
    }
  } catch (e) {}
  return false;
}

export function recordPredictionSnapshot(forecast, meta) {
  if (!Array.isArray(forecast) || !forecast.length) return;
  const sym = S.symbol || 'BTCUSDT';
  const tf = S.tf || '15m';
  const now = Date.now();
  const batchId = 'b' + now;
  const isStrong = detectStrongContext(meta || {});
  const sigDir = (meta && meta.signalDir) || 0;
  forecast.forEach(function (bar, i) {
    if (!bar || bar.time == null) return;
    const pt = Math.floor(+bar.time);
    const existIdx = STATE.logs.findIndex(function (r) {
      return !r.evaluated && r.sym === sym && r.tf === tf && Math.floor(Number(r.predTime)) === pt;
    });
    const row = {
      id: batchId + '_' + i,
      batchId: batchId,
      sym: sym,
      tf: tf,
      horizon: i + 1,
      predTime: pt,
      o: +bar.open,
      h: +bar.high,
      l: +bar.low,
      c: +bar.close,
      v: bar.volume != null ? +bar.volume : null,
      source: (meta && meta.source) || 'focus',
      strong: isStrong,
      signalDir: sigDir,
      evaluated: false,
      at: now
    };
    if (existIdx >= 0) STATE.logs[existIdx] = row;
    else STATE.logs.push(row);
  });
  saveState();
}

function normSec(t) {
  let x = Math.floor(Number(t) || 0);
  if (x > 1e12) x = Math.floor(x / 1000); // ms → sec
  return x;
}

function findActualCandle(timeSec, usedTimes, rowTf) {
  const bars = S.candles || [];
  if (!bars.length) return null;
  const tfKey = rowTf || S.tf || '15m';
  // فقط وقتی TF ردیف با TF فعلی یکی است (کندل‌ها مال همین TF هستند)
  if (tfKey !== (S.tf || '15m')) return null;
  const tf = TF_SEC[tfKey] || TF_SEC[S.tf] || 900;
  let target = normSec(timeSec);
  // تراز به ابتدای باکت TF
  target = Math.floor(target / tf) * tf;
  if (usedTimes && usedTimes.has(target)) return null; // این افق قبلاً مصرف شده

  let best = null;
  let bestD = Infinity;
  for (let i = 0; i < bars.length; i++) {
    let t = normSec(bars[i].time != null ? bars[i].time : bars[i].t);
    t = Math.floor(t / tf) * tf;
    if (usedTimes && usedTimes.has(t)) continue;
    const d = Math.abs(t - target);
    if (d < bestD) { bestD = d; best = bars[i]; }
  }
  // فقط همان باکت زمانی — نزدیک‌ترین آزاد ممنوع (منبع عدد الکی)
  if (!best || bestD > 0) return null;

  const lastT = normSec(bars[bars.length - 1].time != null ? bars[bars.length - 1].time : bars[bars.length - 1].t);
  const lastBucket = Math.floor(lastT / tf) * tf;
  const bestT = normSec(best.time != null ? best.time : best.t);
  const bestBucket = Math.floor(bestT / tf) * tf;
  const nowSec = Math.floor(Date.now() / 1000);
  // کندل در حال تشکیل را ارزیابی نکن
  if (bestBucket === lastBucket && nowSec < lastBucket + tf - 5) return null;
  // برچسب باکت واقعی برای usedTimes
  best._bucketSec = bestBucket;
  return best;
}

/**
 * ارزیابی پیش‌بینی‌های بسته‌شده
 */
export function evaluateClosedPredictions() {
  try { backfillHorizons(); } catch (eBf2) {}
  let newly = 0;
  const calSamples = [];
  const usedTimes = new Set();
  // یک predTime فقط یک‌بار ارزیابی شود (آخرین نسخه)
  const byTime = new Map();
  STATE.logs.forEach(row => {
    if (row.evaluated) return;
    if (row.sym && S.symbol && row.sym !== S.symbol) return;
    // فقط ردیف‌های همین TF را با کندل‌های فعلی ارزیابی کن
    if (row.tf && S.tf && row.tf !== S.tf) return;
    const k = normSec(row.predTime);
    const prev = byTime.get(k);
    if (!prev || (row.at || 0) >= (prev.at || 0)) byTime.set(k, row);
    else row.evaluated = true; // نسخه تکراری قدیمی را رد کن
  });
  const queue = Array.from(byTime.values()).sort((a, b) => a.predTime - b.predTime);
  queue.forEach(row => {
    if (row.evaluated) return;
    const act = findActualCandle(row.predTime, usedTimes, row.tf);
    if (!act) return;
    const actT = (act._bucketSec != null)
      ? act._bucketSec
      : (Math.floor(normSec(act.time != null ? act.time : act.t) / (TF_SEC[row.tf] || TF_SEC[S.tf] || 900)) * (TF_SEC[row.tf] || TF_SEC[S.tf] || 900));
    usedTimes.add(actT);
    // افق هدف را هم قفل کن تا predTimeهای مختلف به یک کندل نچسبند
    try {
      const tf = TF_SEC[row.tf] || TF_SEC[S.tf] || 900;
      usedTimes.add(Math.floor(normSec(row.predTime) / tf) * tf);
    } catch (eU) {}

    const ao = +(act.open != null ? act.open : act.o);
    const ah = +(act.high != null ? act.high : act.h);
    const al = +(act.low != null ? act.low : act.l);
    const ac = +(act.close != null ? act.close : act.c);
    const av = act.volume != null ? +act.volume : (act.v != null ? +act.v : null);

    const predUp = row.c >= row.o;
    const actUp = ac >= ao;
    const dirHit = predUp === actUp ? 1 : 0;

    const base = Math.max(1e-9, ao);
    const closeErr = Math.abs(row.c - ac) / base;
    const highErr = Math.abs(row.h - ah) / base;
    const lowErr = Math.abs(row.l - al) / base;
    const predRange = Math.max(1e-9, row.h - row.l);
    const actRange = Math.max(1e-9, ah - al);
    const rangeErr = Math.abs(predRange - actRange) / base;

    let volErr = null;
    if (row.v != null && av != null && av > 0) {
      volErr = Math.abs(row.v - av) / av;
    }

    row.evaluated = true;
    row.actual = { o: ao, h: ah, l: al, c: ac, v: av, t: actT };
    row.dirHit = dirHit;
    row.closeErr = closeErr;
    row.highErr = highErr;
    row.lowErr = lowErr;
    row.rangeErr = rangeErr;
    row.volErr = volErr;
    newly++;

    STATE.stats.n += 1;
    STATE.stats.dirHits += dirHit;
    STATE.stats.closeErrPctSum += closeErr * 100;
    STATE.stats.highErrPctSum += highErr * 100;
    STATE.stats.lowErrPctSum += lowErr * 100;
    STATE.stats.rangeErrPctSum += rangeErr * 100;
    if (volErr != null) {
      STATE.stats.volErrPctSum += volErr * 100;
      STATE.stats.volN += 1;
    }
    if (row.strong) {
      STATE.stats.strongN += 1;
      STATE.stats.strongDirHits += dirHit;
    }

    calSamples.push({
      predDir: predUp ? 1 : -1,
      actDir: actUp ? 1 : -1,
      predRange,
      actRange,
      highErr: (row.h - ah) / base,
      lowErr: (row.l - al) / base,
      closeBias: (row.c - ac) / base,
      volRatio: (row.v != null && av != null && row.v > 0) ? (av / row.v) : null,
      horizon: row.horizon || 1,
      sym: row.sym,
      tf: row.tf
    });
    // dirAcc@1
    try {
      const hz = (row.horizon == null || row.horizon === 0) ? 1 : Number(row.horizon);
      if (hz === 1) {
        STATE.stats.n1 = (STATE.stats.n1 || 0) + 1;
        STATE.stats.dirHits1 = (STATE.stats.dirHits1 || 0) + dirHit;
        const bk = ensureBucket(bucketKey(row.sym, row.tf));
        bk.n1 = (bk.n1 || 0) + 1;
        bk.dirHits1 = (bk.dirHits1 || 0) + dirHit;
      }
    } catch (eH) {}
  });

  if (newly) {
    saveState();
    autoCalibrate(calSamples);
  }
  return newly;
}

/**
 * کالیبراسیون خودکار — bias جهت و مقیاس سقف/کف
 */
function autoCalibrate(samples) {
  if (!samples || !samples.length) return;
  // گروه‌بندی per symbol|tf
  const groups = {};
  samples.forEach(function (s) {
    const k = bucketKey(s.sym, s.tf);
    if (!groups[k]) groups[k] = [];
    groups[k].push(s);
  });
  Object.keys(groups).forEach(function (k) {
    const parts = k.split('|');
    const sym = parts[0] || 'BTCUSDT';
    const tf = parts[1] || '15m';
    let g = groups[k];
    try {
      const absClose = g.map(function (s) { return Math.abs(s.closeBias || 0); }).sort(function (a, b) { return a - b; });
      const med = absClose.length ? absClose[Math.floor(absClose.length * 0.5)] : 0;
      const lim = Math.max(0.012, Math.min(0.035, med * 3.5));
      const filtered = g.filter(function (s) { return Math.abs(s.closeBias || 0) <= lim; });
      if (filtered.length >= Math.max(1, Math.floor(g.length * 0.5))) g = filtered;
    } catch (eOut) {}
    const cal = loadCal(sym, tf);
    let closeBias = 0, highBias = 0, lowBias = 0, rangeRatio = 0;
    g.forEach(function (s) {
      closeBias += s.closeBias;
      highBias += s.highErr;
      lowBias += s.lowErr;
      rangeRatio += s.actRange / Math.max(1e-9, s.predRange);
    });
    const n = g.length;
    closeBias /= n;
    highBias /= n;
    lowBias /= n;
    rangeRatio /= n;
    // وزن یادگیری کمتر برای TFهای نویزی (1m/3m/5m)
    const noisyTf = (tf === '1m' || tf === '3m' || tf === '5m');
    let a = Math.min(0.35, 0.04 + n * 0.025);
    if (noisyTf) a = Math.min(a, 0.08) * 0.45; // خیلی آهسته‌تر
    // اگر دقت اخیر این TF خیلی ضعیف است، cal را اصلاً آپدیت نکن
    try {
      const recent = (STATE.logs || []).filter(function (r) {
        return r.evaluated && r.sym === sym && r.tf === tf;
      }).slice(-30);
      if (recent.length >= 15) {
        let hits = 0;
        recent.forEach(function (r) { if (r.dirHit) hits++; });
        const accR = hits / recent.length;
        if (accR < 0.42) {
          console.log('[PRED-TEST] skip cal · weak TF', tf, 'recentAcc=', (accR * 100).toFixed(1) + '%');
          return; // فقط همین group را رد کن (forEach callback return)
        }
      }
    } catch (eSkip) {}
    cal.dirBias = (1 - a) * (cal.dirBias || 0) + a * (-closeBias);
    cal.rangeScale = (1 - a) * (cal.rangeScale || 1) + a * Math.max(0.75, Math.min(1.25, rangeRatio));
    cal.highScale = (1 - a) * (cal.highScale || 1) + a * Math.max(0.7, Math.min(1.3, 1 - highBias * 6));
    // low: اگر lowErr زیاد، lowScale را برای کشیدن wick پایین تنظیم کن
    cal.lowScale = (1 - a) * (cal.lowScale || 1) + a * Math.max(0.7, Math.min(1.3, 1 + lowBias * 10));
    try {
      let volRatioSum = 0, volN = 0;
      g.forEach(function (s) {
        if (s.volRatio != null && isFinite(s.volRatio) && s.volRatio > 0) {
          volRatioSum += s.volRatio;
          volN++;
        }
      });
      if (volN >= 2) {
        const vr = volRatioSum / volN;
        cal.volScale = (1 - a) * (cal.volScale || 1) + a * Math.max(0.5, Math.min(1.8, vr));
      }
    } catch (eV) {}
    cal.samples = (cal.samples || 0) + n;
    cal.updatedAt = Date.now();
    try {
      let n1 = 0, h1 = 0;
      (STATE.logs || []).forEach(function (r) {
        if (!r.evaluated || r.sym !== sym || r.tf !== tf) return;
        const hz = (r.horizon == null || r.horizon === 0) ? 1 : Number(r.horizon);
        if (hz !== 1) return;
        n1++;
        if (r.dirHit) h1++;
      });
      if (n1 > 0) cal._lastDirAcc1 = h1 / n1;
      cal._lastDirAcc = cal._lastDirAcc1;
    } catch (e) {}

    // ── Phase C: walk-forward سبک روی cal ──
    // نیمه‌ی جدیدتر نمونه‌ها = OOS؛ اگر بعد از اعمال cal فرضی dirAcc@1 افت کند، cal را commit نکن
    try {
      const prev = loadCal(sym, tf);
      const evalRows = (STATE.logs || []).filter(function (r) {
        if (!r.evaluated || r.sym !== sym || r.tf !== tf) return false;
        const hz = (r.horizon == null || r.horizon === 0) ? 1 : Number(r.horizon);
        return hz === 1;
      }).sort(function (a, b) { return (a.predTime || 0) - (b.predTime || 0); });
      if (evalRows.length >= 20) {
        const cut = Math.floor(evalRows.length * 0.7);
        const oos = evalRows.slice(cut);
        let hits = 0;
        oos.forEach(function (r) { if (r.dirHit) hits++; });
        const oosAcc = hits / oos.length;
        // best اولیه را از نمونه کوچک (مثلاً 100%) قفل نکن
        let bestOos = prev._bestOos1;
        if (bestOos == null || (prev._bestOosN || 0) < 12) {
          bestOos = oosAcc;
        }
        const minOosN = 10;
        if (oos.length < minOosN) {
          cal._lastOos1 = oosAcc;
          saveCal(cal, sym, tf);
        } else if (oosAcc + 0.015 >= bestOos) {
          cal._bestOos1 = Math.max(bestOos, oosAcc);
          cal._bestOosN = Math.max(prev._bestOosN || 0, oos.length);
          cal._lastOos1 = oosAcc;
          saveCal(cal, sym, tf);
        } else {
          prev._lastOos1 = oosAcc;
          prev._rejectedCalAt = Date.now();
          saveCal(prev, sym, tf);
          console.log('[PRED-TEST] cal rejected · OOS@1', (oosAcc * 100).toFixed(1) + '% < best', (bestOos * 100).toFixed(1) + '%');
        }
      } else {
        saveCal(cal, sym, tf);
      }
    } catch (eWf) {
      saveCal(cal, sym, tf);
    }
  });
  try {
    const cur = loadCal();
    window.__predCal = cur;
    if (window.S) {
      window.S.predCal = cur;
      window.S.predCalVersion = (window.S.predCalVersion || 0) + 1;
    }
    window.dispatchEvent(new CustomEvent('PRED_CAL_UPDATED', { detail: cur }));
  } catch (e) {}
  try {
    const now = Date.now();
    if (!window.__predCalLogAt || now - window.__predCalLogAt > 25000) {
      window.__predCalLogAt = now;
      console.log('[PRED-TEST] calibrate per-TF', loadCal());
    }
  } catch (eLog) {}
}

export function getPredReport(opts) {
  evaluateClosedPredictions();
  try { backfillHorizons(); } catch (eBf) {}
  const sym = (opts && opts.sym) || S.symbol || 'BTCUSDT';
  const tf = (opts && opts.tf) || S.tf || '15m';
  const key = bucketKey(sym, tf);
  // همیشه از لاگ‌ها برای scope فعلی بازشماری کن (جلوگیری از byKey کهنه)
  const st = emptyStats();
  (STATE.logs || []).forEach(function (r) {
    if (!r || !r.evaluated) return;
    if ((r.sym || 'BTCUSDT') !== sym) return;
    if ((r.tf || '15m') !== tf) return;
    st.n += 1;
    st.dirHits += (r.dirHit ? 1 : 0);
    const hz = (r.horizon == null || r.horizon === 0) ? 1 : Number(r.horizon);
    if (hz === 1) {
      st.n1 += 1;
      st.dirHits1 += (r.dirHit ? 1 : 0);
    }
    st.closeErrPctSum += (r.closeErr || 0) * 100;
    st.highErrPctSum += (r.highErr || 0) * 100;
    st.lowErrPctSum += (r.lowErr || 0) * 100;
    st.rangeErrPctSum += (r.rangeErr || 0) * 100;
    if (r.volErr != null) { st.volErrPctSum += (r.volErr || 0) * 100; st.volN += 1; }
    if (r.strong) { st.strongN += 1; st.strongDirHits += (r.dirHit ? 1 : 0); }
  });
  if (!STATE.byKey) STATE.byKey = {};
  STATE.byKey[key] = st;
  const n = st.n || 0;
  const dirAcc = n ? (st.dirHits / n) * 100 : 0;
  const n1 = st.n1 || 0;
  const dirAcc1 = n1 ? (st.dirHits1 / n1) * 100 : 0;
  // پنجرهٔ اخیر: وضعیت «الان» نه میانگین کل تاریخ
  let dirAcc50 = 0, n50 = 0, dirAcc1_50 = 0, n1_50 = 0;
  try {
    const allE = (STATE.logs || []).filter(function (x) {
      return x.evaluated && (x.sym || 'BTCUSDT') === sym && (x.tf || '15m') === tf;
    }).slice().sort(function (a, b) {
      return (a.predTime || 0) - (b.predTime || 0);
    });
    const win = allE.slice(-50);
    n50 = win.length;
    let h50 = 0;
    win.forEach(function (r) { if (r.dirHit) h50++; });
    dirAcc50 = n50 ? (h50 / n50) * 100 : 0;
    const win1 = allE.filter(function (r) {
      const hz = (r.horizon == null || r.horizon === 0) ? 1 : Number(r.horizon);
      return hz === 1;
    }).slice(-50);
    n1_50 = win1.length;
    let h1w = 0;
    win1.forEach(function (r) { if (r.dirHit) h1w++; });
    dirAcc1_50 = n1_50 ? (h1w / n1_50) * 100 : 0;
  } catch (eW) {}

  // بهترین ثبت‌شده (واقعی) — فقط وقتی نمونه کافی باشد؛ گزارش فعلی را دست نمی‌زند
  let peak50 = null, peak50N = 0, peakAt = 0;
  try {
    const PEAK_KEY = 'bitking_pred_peak_v1';
    let peaks = {};
    try { peaks = JSON.parse(localStorage.getItem(PEAK_KEY) || '{}') || {}; } catch (e0) { peaks = {}; }
    const pk = key;
    const prev = peaks[pk] || {};
    // خطای close تقریبی برای فیلتر قله
    let _avgC = n ? st.closeErrPctSum / n : 0;
    const peakOk = n50 >= 30 && dirAcc50 < 98 && _avgC < 0.65;
    if (peakOk && dirAcc50 > (prev.peak50 || 0)) {
      peaks[pk] = { peak50: dirAcc50, peak50N: n50, peakAt: Date.now(), dirAcc: dirAcc, n: n };
      try { localStorage.setItem(PEAK_KEY, JSON.stringify(peaks)); } catch (e1) {}
      prev.peak50 = dirAcc50;
      prev.peak50N = n50;
      prev.peakAt = Date.now();
    }
    if (prev.peak50 != null && prev.peak50 < 98 && (prev.peak50N || 0) >= 20) {
      peak50 = prev.peak50;
      peak50N = prev.peak50N || 0;
      peakAt = prev.peakAt || 0;
    } else {
      peak50 = null; peak50N = 0; peakAt = 0;
    }
  } catch (eP) {}

  const avgClose = n ? st.closeErrPctSum / n : 0;
  const avgHigh = n ? st.highErrPctSum / n : 0;
  const avgLow = n ? st.lowErrPctSum / n : 0;
  const avgRange = n ? st.rangeErrPctSum / n : 0;
  const avgVol = st.volN ? st.volErrPctSum / st.volN : null;
  const strongAcc = st.strongN ? (st.strongDirHits / st.strongN) * 100 : null;
  const seenT = new Set();
  const recent = [];
  const evals = STATE.logs.filter(function (x) {
    return x.evaluated && (x.sym || 'BTCUSDT') === sym && (x.tf || '15m') === tf;
  }).slice().reverse();
  for (let i = 0; i < evals.length && recent.length < 12; i++) {
    const r = evals[i];
    const k = Math.floor(Number(r.predTime));
    if (seenT.has(k)) continue;
    seenT.add(k);
    recent.push(r);
  }
  const pending = STATE.logs.filter(function (x) {
    return !x.evaluated && (x.sym || 'BTCUSDT') === sym && (x.tf || '15m') === tf;
  }).length;
  const globalN = (STATE.stats && STATE.stats.n) || 0;
  const cal = loadCal();

  // نقایص خودکار
  const issues = [];
  if (n1 >= 8 && dirAcc1 < 52) issues.push('dirAcc@1 زیر ۵۲٪ — جهت کندل بعدی ضعیف است');
  else if (n >= 12 && dirAcc < 52) issues.push('دقت جهت کلی زیر ۵۲٪ — مدل جهت‌دار ضعیف است');
  if (n50 >= 20 && dirAcc50 < 48) issues.push('پنجرهٔ اخیر (۵۰) ضعیف است · dirAcc50=' + dirAcc50.toFixed(1) + '% — رژیم فعلی سخت‌تر از میانگین کل');
  if (n50 >= 20 && dirAcc >= 60 && dirAcc50 < dirAcc - 12) issues.push('افت نسبت به میانگین کل: کل ' + dirAcc.toFixed(1) + '% ولی اخیر ' + dirAcc50.toFixed(1) + '%');
  if (n >= 8 && avgHigh > 0.35) issues.push('خطای سقف (High) بالاست — wick بالا زیاد پیش‌بینی می‌شود');
  if (n >= 8 && avgLow > 0.35) issues.push('خطای کف (Low) بالاست — wick پایین زیاد/کم است');
  if (n >= 10 && dirAcc >= 90 && avgClose > 0.8) {
    issues.push('دقت جهت خیلی بالا ولی خطای Close زیاد — ممکن است جهت‌ها در روند یک‌طرفه خوش‌شانس باشند؛ به dirAcc@1 و closeErr هم نگاه کنید');
  }
  if (n >= 8 && avgRange > 0.45) issues.push('بازه کندل (H-L) با واقعیت فاصله دارد — rangeScale نیاز به اصلاح');
  if (strongAcc != null && st.strongN >= 5 && strongAcc < 55) issues.push('سیگنال‌های قوی/نهنگ دقت کافی ندارند');
  // آستانه نمونه بر اساس خودِ TF فعلی (نه همیشه 15m)
  const minN = (tf === '1m' || tf === '3m') ? 25 : (tf === '5m') ? 20 : (tf === '15m') ? 18 : 12;
  if (n < minN) {
    issues.push('نمونه این TF (' + tf + ') کم است (n=' + n + ') — حداقل ~' + minN + ' ارزیابی برای قضاوت دقت لازم است');
  }

  return {
    n, pending, dirAcc, dirAcc1, n1, dirAcc50, n50, dirAcc1_50, n1_50,
    peak50, peak50N, peakAt,
    avgClose, avgHigh, avgLow, avgRange, avgVol, strongAcc,
    strongN: st.strongN, cal: loadCal(sym, tf), recent, issues, updatedAt: Date.now(),
    scope: key, sym: sym, tf: tf, globalN: globalN
  };
}

export function resetPredTester(full) {
  // full=true همه چیز پاک می‌شود. پیش‌فرض: فقط pending و لاگ‌های ارزیابی‌نشده
  if (full === true) {
    STATE = { logs: [], stats: emptyStats(), byKey: {} };
    saveState();
    saveCal({ dirBias: 0, rangeScale: 1, highScale: 1, lowScale: 1, volScale: 1, samples: 0, updatedAt: Date.now() });
    console.warn('[PRED-TEST] FULL reset — یادگیری پاک شد');
    return;
  }
  // soft: آمار و cal حفظ شود
  STATE.logs = (STATE.logs || []).filter(function (r) { return r.evaluated; });
  saveState();
  console.log('[PRED-TEST] soft reset — آمار و cal حفظ شد · n=', STATE.stats && STATE.stats.n);
}

/** اعمال کالیبراسیون روی یک کندل پیش‌بینی */
export function applyCalToCandle(c) {
  if (!c) return c;
  const cal = loadCal(S.symbol, S.tf);
  const o = +c.open;
  const rawClose = +c.close;
  const wasUp = rawClose >= o; // جهت اصلی بدنه را حفظ کن
  const body = Math.abs(rawClose - o);
  // bias فقط جابه‌جایی خفیف — جهت کندل را برعکس نکند
  let cl = rawClose + (cal.dirBias || 0) * o * 0.35;
  if (wasUp && cl < o) cl = o + Math.max(body * 0.15, Math.abs(o) * 1e-8);
  if (!wasUp && cl > o) cl = o - Math.max(body * 0.15, Math.abs(o) * 1e-8);
  if (wasUp && cl === o) cl = o + Math.max(body * 0.1, Math.abs(o) * 1e-8);
  if (!wasUp && cl === o) cl = o - Math.max(body * 0.1, Math.abs(o) * 1e-8);

  let h = +c.high;
  let l = +c.low;
  const mid = (Math.max(o, cl, h) + Math.min(o, cl, l)) / 2;
  const half = Math.max(h - l, Math.abs(cl - o)) / 2 * (cal.rangeScale || 1);
  h = mid + half * (cal.highScale || 1);
  l = mid - half * (cal.lowScale || 1);
  h = Math.max(h, o, cl);
  l = Math.min(l, o, cl);
  let vol = c.volume != null ? +c.volume : (c.v != null ? +c.v : null);
  if (vol != null && isFinite(vol) && cal.volScale != null) {
    vol = vol * Math.max(0.4, Math.min(2.2, +cal.volScale || 1));
  }
  const out = Object.assign({}, c, {
    open: o,
    close: +cl.toFixed(8),
    high: +h.toFixed(8),
    low: +l.toFixed(8)
  });
  if (vol != null && isFinite(vol)) out.volume = +vol.toFixed(4);
  return out;
}

export function applyCalToForecast(forecast) {
  if (!Array.isArray(forecast)) return forecast;
  return forecast.map(applyCalToCandle);
}

// UI

export function copyPredReport() {
  const rep = getPredReport();
  const text = [
    'BitKing Pred Report',
    'scope=' + (rep.scope||'') + '\nn=' + rep.n + ' pending=' + rep.pending,
    'dirAcc=' + rep.dirAcc.toFixed(2) + '%',
    'dirAcc50=' + (rep.dirAcc50 != null ? rep.dirAcc50.toFixed(2) : 'n/a') + '% n50=' + (rep.n50 || 0),
    'peak50=' + (rep.peak50 != null ? rep.peak50.toFixed(2) + '%' : 'n/a') + ' (best recorded, n>=12)',
    'dirAcc@1=' + (rep.dirAcc1 != null ? rep.dirAcc1.toFixed(2) : 'n/a') + '% n1=' + (rep.n1 || 0),
    'dirAcc@1_50=' + (rep.dirAcc1_50 != null ? rep.dirAcc1_50.toFixed(2) : 'n/a') + '% n1_50=' + (rep.n1_50 || 0),
    'calOOS@1=' + (rep.cal && rep.cal._lastOos1 != null ? (rep.cal._lastOos1 * 100).toFixed(1) + '%' : 'n/a') +
      ' best=' + (rep.cal && rep.cal._bestOos1 != null ? (rep.cal._bestOos1 * 100).toFixed(1) + '%' : 'n/a'),
    'closeErr=' + rep.avgClose.toFixed(4) + '%',
    'highErr=' + rep.avgHigh.toFixed(4) + '%',
    'lowErr=' + rep.avgLow.toFixed(4) + '%',
    'rangeErr=' + rep.avgRange.toFixed(4) + '%',
    'strongAcc=' + (rep.strongAcc != null ? rep.strongAcc.toFixed(2) + '%' : 'n/a') + ' strongN=' + rep.strongN,
    'cal: dirBias=' + (rep.cal.dirBias||0) + ' rangeScale=' + (rep.cal.rangeScale||1) + ' volScale=' + (rep.cal.volScale||1) + ' samples=' + (rep.cal.samples||0),
    'issues:',
    ...(rep.issues || []).map(i => '- ' + i),
    'recent:',
    ...(rep.recent || []).slice(0, 8).map(r => (r.dirHit?'OK':'MISS') + ' predC=' + r.c + ' actC=' + (r.actual&&r.actual.c) + ' err=' + (r.closeErr!=null?(r.closeErr*100).toFixed(3):'-'))
  ].join('\n');
  try {
    if (navigator.clipboard && navigator.clipboard.writeText) {
      navigator.clipboard.writeText(text).then(function(){ alert('گزارش کپی شد'); }).catch(function(){ window.prompt('کپی کنید:', text); });
    } else {
      window.prompt('کپی کنید:', text);
    }
  } catch (e) {
    window.prompt('کپی کنید:', text);
  }
  return text;
}

export function openPredTesterPanel() {
  evaluateClosedPredictions();
  const rep = getPredReport();
  let panel = document.getElementById('predTesterPanel');
  if (!panel) {
    panel = document.createElement('div');
    panel.id = 'predTesterPanel';
    panel.style.cssText = 'position:fixed;top:72px;left:16px;z-index:200;width:min(420px,94vw);max-height:78vh;overflow:auto;background:rgba(12,18,28,.94);backdrop-filter:blur(12px);border:1px solid rgba(148,163,184,.3);border-radius:14px;box-shadow:0 12px 40px rgba(0,0,0,.5);color:#e2e8f0;font-size:12px;display:none';
    document.body.appendChild(panel);
  }

  const issuesHtml = (rep.issues || []).map(i => `<div style="padding:6px 8px;margin:4px 0;border-radius:8px;background:rgba(239,68,68,.12);border:1px solid rgba(239,68,68,.3);color:#fecaca">⚠ ${i}</div>`).join('') ||
    '<div style="opacity:.7">نقص جدی ثبت نشده</div>';

  const recentHtml = (rep.recent || []).map(r => {
    const ok = r.dirHit ? '✅' : '❌';
    const ac = r.actual || {};
    return `<tr>
      <td style="padding:3px 4px">${ok}</td>
      <td style="padding:3px 4px">${r.predTime}</td>
      <td style="padding:3px 4px">${(+r.c).toFixed(1)}→${ac.c != null ? (+ac.c).toFixed(1) : '-'}</td>
      <td style="padding:3px 4px">${r.closeErr != null ? (r.closeErr * 100).toFixed(2) + '%' : '-'}</td>
    </tr>`;
  }).join('');

  panel.innerHTML = `
    <div style="display:flex;align-items:center;justify-content:space-between;padding:10px 12px;border-bottom:1px solid rgba(148,163,184,.25)">
      <b>📊 تستر · <span style="color:#38bdf8">${rep.tf || ""} · ${(rep.sym||"").replace("USDT","")}</span></b>
      <button onclick="document.getElementById('predTesterPanel').style.display='none'" style="background:none;border:none;color:#94a3b8;font-size:16px;cursor:pointer">✕</button>
    </div>
    <div style="padding:12px">
      <div style="display:grid;grid-template-columns:1fr 1fr;gap:8px;margin-bottom:10px">
        <div style="background:rgba(30,41,59,.8);border-radius:10px;padding:8px"><div style="opacity:.65;font-size:10px">دقت کل / @1</div><div style="font-size:18px;font-weight:800;color:${(rep.dirAcc1||rep.dirAcc)>=55?'#22c55e':(rep.dirAcc1||rep.dirAcc)>=50?'#eab308':'#ef4444'}">${rep.dirAcc.toFixed(1)}% <span style="font-size:12px;opacity:.85">(@1 ${rep.dirAcc1!=null?rep.dirAcc1.toFixed(1):'—'}%)</span></div><div style="font-size:10px;opacity:.6">n=${rep.n} · n1=${rep.n1||0}</div></div>
        <div style="background:rgba(30,41,59,.8);border-radius:10px;padding:8px"><div style="opacity:.65;font-size:10px">الان (۵۰ اخیر)</div><div style="font-size:18px;font-weight:800;color:${(rep.dirAcc50||0)>=55?'#22c55e':(rep.dirAcc50||0)>=50?'#eab308':'#ef4444'}">${rep.dirAcc50!=null?rep.dirAcc50.toFixed(1):'—'}%</div><div style="font-size:10px;opacity:.6">n50=${rep.n50||0} · @1_50=${rep.dirAcc1_50!=null?rep.dirAcc1_50.toFixed(1)+'%':'—'}</div></div>
        <div style="background:rgba(30,41,59,.8);border-radius:10px;padding:8px"><div style="opacity:.65;font-size:10px">بهترین ثبت‌شده</div><div style="font-size:18px;font-weight:800;color:#38bdf8">${rep.peak50!=null?rep.peak50.toFixed(1)+'%':'—'}</div><div style="font-size:10px;opacity:.6">فقط با n≥12 · گزارش واقعی را عوض نمی‌کند</div></div>
        <div style="background:rgba(30,41,59,.8);border-radius:10px;padding:8px"><div style="opacity:.65;font-size:10px">خطای Close</div><div style="font-size:18px;font-weight:800">${rep.avgClose.toFixed(3)}%</div></div>
        <div style="background:rgba(30,41,59,.8);border-radius:10px;padding:8px"><div style="opacity:.65;font-size:10px">خطای High</div><div style="font-size:16px;font-weight:700">${rep.avgHigh.toFixed(3)}%</div></div>
        <div style="background:rgba(30,41,59,.8);border-radius:10px;padding:8px"><div style="opacity:.65;font-size:10px">خطای Low</div><div style="font-size:16px;font-weight:700">${rep.avgLow.toFixed(3)}%</div></div>
      </div>
      <div style="margin-bottom:8px;opacity:.8">در انتظار ارزیابی: <b>${rep.pending}</b> · قوی/نهنگ: ${rep.strongAcc != null ? rep.strongAcc.toFixed(1) + '% (n=' + rep.strongN + ')' : '—'}</div>
      <div style="margin:8px 0;padding:8px;border-radius:10px;background:rgba(59,130,246,.1);border:1px solid rgba(59,130,246,.25)">
        <b>کالیبراسیون خودکار</b>
        <div style="font-size:11px;margin-top:4px;line-height:1.6">
          dirBias=${(rep.cal.dirBias || 0).toFixed(5)} · rangeScale=${(rep.cal.rangeScale || 1).toFixed(3)} · samples=${rep.cal.samples || 0}
        </div>
      </div>
      <div style="margin-top:8px"><b>نقایص تشخیص‌داده‌شده</b>${issuesHtml}</div>
      <div style="margin-top:10px"><b>آخرین ارزیابی‌ها</b>
        <table style="width:100%;border-collapse:collapse;margin-top:4px;font-size:11px">
          <thead><tr style="opacity:.6"><th></th><th>time</th><th>pred→act</th><th>err</th></tr></thead>
          <tbody>${recentHtml || '<tr><td colspan="4" style="opacity:.6">هنوز نمونه‌ای نیست</td></tr>'}</tbody>
        </table>
      </div>
      <div style="display:flex;gap:8px;margin-top:12px;flex-wrap:wrap">
        <button onclick="window.evaluateClosedPredictions&&window.evaluateClosedPredictions();window.openPredTesterPanel&&window.openPredTesterPanel()" style="flex:1;padding:8px;border-radius:8px;border:1px solid #334155;background:#1e293b;color:#e2e8f0;cursor:pointer">بروزرسانی</button>
        <button onclick="window.copyPredReport&&window.copyPredReport()" style="flex:1;padding:8px;border-radius:8px;border:1px solid #0e7490;background:#164e63;color:#a5f3fc;cursor:pointer">📋 کپی گزارش</button>
        <button onclick="window.resetPredTester&&window.resetPredTester(false);window.openPredTesterPanel&&window.openPredTesterPanel()" style="padding:8px 10px;border-radius:8px;border:1px solid #334155;background:#1e293b;color:#94a3b8;cursor:pointer" title="فقط صف در انتظار — آمار حفظ می‌شود">پاک‌سازی صف</button>
      </div>
      <div style="margin-top:10px;font-size:10px;opacity:.55;line-height:1.5">
        این گزارش را می‌توانید کپی کنید و برای اصلاح سیستم ارسال کنید. سیستم بعد از چند کندل بسته، bias را خودکار اصلاح می‌کند.
      </div>
    </div>`;
  panel.style.display = 'block';
}

// حلقه ارزیابی
let _evalTimer = null;
function buildBgForecast() {
  const S = window.S;
  if (!S) return null;
  // 1) اولویت: forecast لاب
  if (S.labSignal && Array.isArray(S.labSignal.forecast) && S.labSignal.forecast.length) {
    return { fc: S.labSignal.forecast, source: 'bg-lab', strong: detectStrongContext({}) };
  }
  // 2) بدون Lab/فوکوس: از کندل‌های اصلی بساز
  const bars = S.candles;
  if (!bars || bars.length < 50) return null;
  try {
    let fc = null;
    if (typeof window.getSharedForecast === 'function') {
      const r = window.getSharedForecast(bars, 12, {});
      fc = r && r.forecast ? r.forecast : null;
    } else if (typeof window.predictCandlesAdvanced === 'function') {
      const r = window.predictCandlesAdvanced(bars, 12);
      fc = r && r.forecast ? r.forecast : null;
    }
    if (!fc || !fc.length) return null;
    // برای همخوانی بعدی در labSignal هم بنویس (سبک)
    try {
      if (!S.labSignal) S.labSignal = {};
      S.labSignal.forecast = fc;
      S.labSignal._forecastSource = 'bg-auto';
    } catch (e0) {}
    return { fc: fc, source: 'bg-auto', strong: detectStrongContext({}) };
  } catch (e) {
    return null;
  }
}

export function startPredTesterLoop() {
  if (_evalTimer) return;

  function tick(forceSnap) {
    try { evaluateClosedPredictions(); } catch (e) {}
    try {
      const now = Date.now();
      const gap = (typeof document !== 'undefined' && document.visibilityState === 'hidden') ? 120000 : 45000;
      if (!forceSnap && window.__lastPredSnapAt && now - window.__lastPredSnapAt < gap) return;
      const pack = buildBgForecast();
      if (!pack || !pack.fc || !pack.fc.length) return;
      window.__lastPredSnapAt = now;
      recordPredictionSnapshot(pack.fc, { source: pack.source, strong: pack.strong });
      try { evaluateClosedPredictions(); } catch (e4) {}
    } catch (e2) {}
  }

  _evalTimer = setInterval(function () { tick(false); }, 5000);

  // بیدار شدن تب بعد از خواب شب مرورگر
  try {
    document.addEventListener('visibilitychange', function () {
      if (document.visibilityState === 'visible') {
        console.log('[PRED-TEST] tab visible → force evaluate');
        tick(true);
      }
    });
  } catch (eVis) {}

  // تشخیص کندل جدید از روی last bar time
  setInterval(function () {
    try {
      const bars = window.S && window.S.candles;
      if (!bars || !bars.length) return;
      const t = normSec(bars[bars.length - 1].time || bars[bars.length - 1].t);
      if (window.__predLastBarT != null && t !== window.__predLastBarT) {
        window.__predLastBarT = t;
        tick(true);
      } else if (window.__predLastBarT == null) {
        window.__predLastBarT = t;
      }
    } catch (eBar) {}
  }, 3000);

  setTimeout(function () { tick(true); }, 6000);
  setTimeout(function () { tick(true); }, 20000);

  // با عوض شدن TF، snapshot و ارزیابی مخصوص همان TF
  try {
    let lastTf = (window.S && window.S.tf) || '';
    setInterval(function () {
      try {
        const cur = (window.S && window.S.tf) || '';
        if (cur && cur !== lastTf) {
          lastTf = cur;
          window.__lastPredSnapAt = 0;
          console.log('[PRED-TEST] TF changed →', cur);
          tick(true);
        }
      } catch (eTf) {}
    }, 2000);
  } catch (eTf2) {}
}



// ═══════════════════════════════════════════
// تست خودکار همهٔ تایم‌فریم‌ها (شبانه / پس‌زمینه)
// ═══════════════════════════════════════════
const MULTI_TF_LIST = ['1m', '3m', '5m', '15m', '30m', '1h', '4h'];
const MULTI_KEY = 'bitking_multi_tf_tester';
let _multiOn = false;
let _multiTimer = null;
let _multiBusy = false;
let _multiIdx = 0;
let _multiStats = { rounds: 0, lastTf: '', lastAt: 0, errors: 0, bestTf: '', bestAcc: 0, bestN: 0, lastAnnounceAt: 0 };

function isMultiTfOn() {
  try {
    if (localStorage.getItem(MULTI_KEY) === '1') return true;
  } catch (e) {}
  return _multiOn;
}

async function fetchKlinesForTf(symbol, tf, limit) {
  limit = limit || 220;
  const q = 'symbol=' + encodeURIComponent(symbol) + '&interval=' + encodeURIComponent(tf) + '&limit=' + limit;
  const urls = [
    'https://fapi.binance.com/fapi/v1/klines?' + q,
    'https://api.binance.com/api/v3/klines?' + q,
    'https://data-api.binance.vision/api/v3/klines?' + q
  ];
  for (let i = 0; i < urls.length; i++) {
    try {
      const ctrl = typeof AbortController !== 'undefined' ? new AbortController() : null;
      const to = setTimeout(function () { try { ctrl && ctrl.abort(); } catch (e) {} }, 8000);
      const r = await fetch(urls[i], { cache: 'no-store', signal: ctrl ? ctrl.signal : undefined });
      clearTimeout(to);
      if (!r.ok) continue;
      const d = await r.json();
      if (Array.isArray(d) && d.length > 30) {
        return d.map(function (k) {
          return {
            time: Math.floor(k[0] / 1000),
            open: +k[1],
            high: +k[2],
            low: +k[3],
            close: +k[4],
            volume: +k[5]
          };
        });
      }
    } catch (e) {}
  }
  return null;
}

async function multiTfRunOne() {
  if (_multiBusy || !_multiOn) return;
  _multiBusy = true;
  const sym = (window.S && S.symbol) || 'BTCUSDT';
  const tf = MULTI_TF_LIST[_multiIdx % MULTI_TF_LIST.length];
  _multiIdx++;
  try {
    const bars = await fetchKlinesForTf(sym, tf, 200);
    if (!bars || bars.length < 50) {
      _multiStats.errors++;
      return;
    }
    let fc = null;
    // افق کوتاه‌تر برای TF نویزی → کمتر pending و کمتر آلودگی cal
    const ahead = (tf === '1m' || tf === '3m' || tf === '5m') ? 6 : 10;
    if (typeof window.getSharedForecast === 'function') {
      const r = window.getSharedForecast(bars, ahead, {});
      fc = r && r.forecast;
    } else if (typeof window.predictCandlesAdvanced === 'function') {
      const r = window.predictCandlesAdvanced(bars, ahead);
      fc = r && r.forecast;
    }
    if (!fc || !fc.length) return;

    // موقت TF/candles را عوض کن فقط برای ثبت/ارزیابی — UI را دست نزن
    const prevTf = S.tf;
    const prevCandles = S.candles;
    try {
      S.tf = tf;
      S.candles = bars;
      recordPredictionSnapshot(fc, {
        source: 'multi-tf',
        strong: typeof detectStrongContext === 'function' ? detectStrongContext({}) : false
      });
      evaluateClosedPredictions();
    } finally {
      S.tf = prevTf;
      S.candles = prevCandles;
    }
    _multiStats.rounds++;
    _multiStats.lastTf = tf;
    _multiStats.lastAt = Date.now();
    updateMultiTfBtn();
    // هر ۷ دور یک‌بار بهترین را اعلام کن
    if (_multiStats.rounds % 7 === 0) {
      try { announceBestTf(false); } catch (eA) {}
    }
  } catch (e) {
    _multiStats.errors++;
  } finally {
    _multiBusy = false;
  }
}

function multiTfScheduleNext() {
  if (_multiTimer) {
    clearTimeout(_multiTimer);
    _multiTimer = null;
  }
  if (!_multiOn) return;
  // اگر تب مخفی است آهسته‌تر؛ اگر فعال سریع‌تر — بدون هنگ
  let gap = 3500;
  try {
    if (document.visibilityState === 'hidden') gap = 8000;
    // TFهای سنگین‌تر کمی بیشتر فاصله
    const nextTf = MULTI_TF_LIST[_multiIdx % MULTI_TF_LIST.length];
    if (nextTf === '1h' || nextTf === '4h') gap += 1500;
    if (nextTf === '5m' || nextTf === '3m') gap += 2000; // کمتر فشار روی TF نویزی
    if (nextTf === '1m') gap = Math.max(4000, gap); // 1m را هم آهسته‌تر
  } catch (e) {}
  _multiTimer = setTimeout(function () {
    multiTfRunOne().finally(function () {
      multiTfScheduleNext();
    });
  }, gap);
}

export function setMultiTfTester(on) {
  _multiOn = !!on;
  try { localStorage.setItem(MULTI_KEY, _multiOn ? '1' : '0'); } catch (e) {}
  if (_multiOn) {
    console.log('[PRED-TEST] multi-TF ON ·', MULTI_TF_LIST.join(','));
    multiTfScheduleNext();
  } else {
    if (_multiTimer) clearTimeout(_multiTimer);
    _multiTimer = null;
    console.log('[PRED-TEST] multi-TF OFF · rounds=', _multiStats.rounds);
  }
  updateMultiTfBtn();
  return _multiOn;
}

export function toggleMultiTfTester() {
  return setMultiTfTester(!isMultiTfOn());
}

/**
 * انتخاب بهترین TF از روی آمار تستر (ترجیح dirAcc50، حداقل نمونه)
 */
export function pickBestTfFromTester(sym) {
  sym = sym || (window.S && S.symbol) || 'BTCUSDT';
  const rows = [];
  MULTI_TF_LIST.forEach(function (tf) {
    try {
      const rep = getPredReport({ sym: sym, tf: tf });
      if (!rep || !(rep.n > 0)) return;
      const n = rep.n || 0;
      const acc = (rep.n50 >= 8 && rep.dirAcc50 != null) ? rep.dirAcc50 : rep.dirAcc;
      const acc1 = (rep.n1_50 >= 5 && rep.dirAcc1_50 != null) ? rep.dirAcc1_50
        : (rep.n1 >= 5 && rep.dirAcc1 != null ? rep.dirAcc1 : null);
      // امتیاز: دقت + کمی پاداش نمونه بیشتر
      const score = (acc || 0) + Math.min(6, Math.log10(Math.max(1, n)) * 2)
        + (acc1 != null ? (acc1 - 50) * 0.08 : 0);
      rows.push({
        tf: tf, n: n, acc: acc, acc1: acc1, score: score,
        dirAcc50: rep.dirAcc50, n50: rep.n50
      });
    } catch (e) {}
  });
  if (!rows.length) return null;
  // حداقل n=8 برای اعلام برنده؛ وگرنه بهترین موجود با پرچم provisional
  rows.sort(function (a, b) { return b.score - a.score; });
  const solid = rows.filter(function (r) { return r.n >= 8; });
  const best = (solid.length ? solid : rows)[0];
  best.provisional = !(best.n >= 8);
  best.all = rows;
  return best;
}

function announceBestTf(force) {
  try {
    const best = pickBestTfFromTester();
    if (!best) return null;
    const now = Date.now();
    const changed = best.tf !== _multiStats.bestTf;
    // هر ~۳ دقیقه یا وقتی قهرمان عوض شد
    if (!force && !changed && _multiStats.lastAnnounceAt && now - _multiStats.lastAnnounceAt < 180000) {
      return best;
    }
    // با n خیلی کم اسپم نکن
    if (!force && best.n < 5) return best;

    _multiStats.bestTf = best.tf;
    _multiStats.bestAcc = best.acc;
    _multiStats.bestN = best.n;
    _multiStats.lastAnnounceAt = now;

    const tag = best.provisional ? 'موقت' : 'منتخب';
    const msg = '🏆 بهترین TF ' + tag + ': ' + best.tf +
      ' · دقت ' + (best.acc != null ? best.acc.toFixed(1) : '—') + '%' +
      ' (n=' + best.n + ')';

    console.log('[PRED-TEST]', msg, best.all && best.all.map(function (r) {
      return r.tf + ':' + (r.acc != null ? r.acc.toFixed(0) : '-') + '%(n=' + r.n + ')';
    }));

    try {
      if (typeof window.toast === 'function') window.toast(msg, 'ok');
    } catch (e) {}

    // کادر شیشه‌ای کوتاه
    try {
      let el = document.getElementById('bestTfGlass');
      if (!el) {
        el = document.createElement('div');
        el.id = 'bestTfGlass';
        el.style.cssText = 'position:fixed;bottom:24px;right:16px;z-index:9997;padding:12px 16px;border-radius:12px;background:rgba(15,23,42,.92);border:1px solid rgba(34,197,94,.55);color:#bbf7d0;font-weight:800;font-size:13px;box-shadow:0 10px 30px rgba(0,0,0,.4);max-width:90vw';
        document.body.appendChild(el);
      }
      el.innerHTML = '🏆 <b>' + best.tf + '</b> منتخب · ' +
        (best.acc != null ? best.acc.toFixed(1) : '—') + '% · n=' + best.n +
        (best.provisional ? ' <span style="opacity:.7">(موقت)</span>' : '');
      el.style.display = 'block';
      clearTimeout(announceBestTf._t);
      announceBestTf._t = setTimeout(function () { el.style.display = 'none'; }, 12000);
    } catch (e2) {}

    return best;
  } catch (e) {
    return null;
  }
}

function updateMultiTfBtn() {
  try {
    const btn = document.getElementById('fcMultiTfBtn');
    if (!btn) return;
    const on = _multiOn;
    btn.classList.toggle('on', on);
    btn.style.borderColor = on ? 'rgba(34,197,94,.7)' : 'rgba(148,163,184,.35)';
    btn.style.background = on ? 'rgba(34,197,94,.2)' : 'rgba(30,41,59,.6)';
    btn.style.color = on ? '#86efac' : '#94a3b8';
    let st = '';
    if (on && _multiStats.bestTf) {
      st = ' · 🏆' + _multiStats.bestTf + ' ' +
        (_multiStats.bestAcc != null ? _multiStats.bestAcc.toFixed(0) + '%' : '');
    } else if (on && _multiStats.lastTf) {
      st = ' · ' + _multiStats.lastTf + ' #' + _multiStats.rounds;
    }
    btn.textContent = (on ? '● همه TF: روشن' : '○ همه TF: خاموش') + st;
    btn.title = on
      ? ('بهترین: ' + (_multiStats.bestTf || '—') + ' · rounds=' + _multiStats.rounds)
      : 'تست خودکار همه تایم‌فریم‌ها + اعلام بهترین TF';
  } catch (e) {}
}

// restore on boot
try {
  if (localStorage.getItem(MULTI_KEY) === '1') {
    setTimeout(function () { setMultiTfTester(true); }, 12000);
  }
} catch (e) {}


if (typeof window !== 'undefined') {
  window.recordPredictionSnapshot = recordPredictionSnapshot;
  window.evaluateClosedPredictions = evaluateClosedPredictions;
  window.getPredReport = getPredReport;
  window.openPredTesterPanel = openPredTesterPanel;
  window.resetPredTester = resetPredTester;
  window.copyPredReport = copyPredReport;
  window.getPredCalibration = getPredCalibration;
  window.applyCalToForecast = applyCalToForecast;
  window.startPredTesterLoop = startPredTesterLoop;
  window.toggleMultiTfTester = toggleMultiTfTester;
  window.setMultiTfTester = setMultiTfTester;
  window.isMultiTfOn = isMultiTfOn;
  window.updateMultiTfBtn = updateMultiTfBtn;
  window.pickBestTfFromTester = pickBestTfFromTester;
  window.announceBestTf = announceBestTf;
  window.sanitizeCorruptedEvals = sanitizeCorruptedEvals;
  window.scrubFakePeaks = scrubFakePeaks;
  startPredTesterLoop();
}



================================================================================
FILE: js\config\constants.js
SIZE: 3517
SHA256: 7B2B65DA31EB2F2CD778E4F953AE5550E9E4CAD3F70657BC97CDFFDB809A76BC
================================================================================
/**
 * js/config/constants.js
 * Tabdeal Pro Terminal — ثابت‌های سراسری
 */

// بازه‌های زمانی (ثانیه)
export const TF_SEC = {
  '1m':  60,
  '3m':  180,
  '5m':  300,
  '15m': 900,
  '30m': 1800,
  '1h':  3600,
  '2h':  7200,
  '4h':  14400,
  '6h':  21600,
  '12h': 43200,
  '1d':  86400,
  '1w':  604800,
  '1M':  2592000
};

// تنظیمات عمومی
export const CFG = {
  // Market Data — سرعت زنده (قیمت/کندل جدا از هدر سنگین)
  KLINE_LIMIT: 300,
  DEPTH_LIMIT: 20,
  TICKER_INTERVAL_MS: 2000,      // هدر / ۲۴س / فاندینگ (سنگین)
  QUICK_TICK_INTERVAL_MS: 20,    // قیمت + کندل زنده (دمو) — خیلی سریع
  LIVE_BRIDGE_MS: 55,
  DEMO_PRICE_MS: 120,            // Live: قیمت/کندل حداکثر سرعت
  BRIDGE_TIMEOUT_MS: 70,         // timeout خیلی کوتاه — کندل را معطل نکند
  ORDERBOOK_MS: 1500,             // اردربوک (جدا از تیک قیمت)
  WS_RECONNECT_MS: 1500,
  
  // Trading
  MIN_NOTIONAL_USDT: 1,
  DEFAULT_LEVERAGE: 10,
  MAX_LEVERAGE: 125,
  MAX_RISK_PCT: 0.35,        // حداکثر ۳۵٪ موجودی در هر معامله

  // کارمزد دمو — نزدیک قوانین صرافی (Binance/Tabdeal-like)
  // اسپات: ۰.۱٪ تیکر / ۰.۱٪ میکر
  FEE_SPOT_TAKER: 0.001,
  FEE_SPOT_MAKER: 0.001,
  // فیوچرز: ۰.۰۴٪ تیکر / ۰.۰۲٪ میکر
  FEE_FUT_TAKER: 0.0004,
  FEE_FUT_MAKER: 0.0002,
  // فاندینگ: هر ۱ ساعت یک‌بار (در واقعیت ۸ساعته؛ برای دمو ساعتی)
  FUNDING_INTERVAL_MS: 60 * 60 * 1000,
  // اگر نرخ فاندینگ از API نبود، نرخ پیش‌فرض ساعتی
  FUNDING_DEFAULT_HOURLY: 0.0001, // 0.01% در ساعت
  
  // Demo
  DEMO_WALLET_DEFAULT: 10000,
  
  // Signal Watch
  SIG_WARN_MS: 2 * 60 * 1000,     // ۲ دقیقه
  SIG_STABLE_MS: 25 * 1000,       // ۲۵ ثانیه
  SIG_POLL_MS: 3000,
  
  // Vol Radar
  VOL_SCAN_INTERVAL_MS: 30000,
  VOL_THRESHOLD_PCT: 3,
  VOL_TOP_N: 40
};

// API endpoints
export const API = {
  TABDEAL_DIRECT: 'https://api1.tabdeal.org',
  TABDEAL_PROXY: 'http://127.0.0.1:8787',
  
  // Binance mirrors (به ترتیب اولویت)
  BINANCE_KLINE: [
    'https://data-api.binance.vision/api/v3/klines',
    'https://api.binance.com/api/v3/klines',
    'https://fapi.binance.com/fapi/v1/klines',
    'https://api.binance.us/api/v3/klines'
  ],
  BINANCE_TICKER: [
    'https://data-api.binance.vision/api/v3/ticker/24hr',
    'https://api.binance.com/api/v3/ticker/24hr',
    'https://api.binance.us/api/v3/ticker/24hr'
  ],
  BINANCE_TICKER_FUT: [
    'https://fapi.binance.com/fapi/v1/ticker/24hr',
    'https://data-api.binance.vision/api/v3/ticker/24hr',
    'https://api.binance.com/api/v3/ticker/24hr'
  ],
  BINANCE_DEPTH: [
    'https://data-api.binance.vision/api/v3/depth',
    'https://api.binance.com/api/v3/depth'
  ],
  BINANCE_DEPTH_FUT: [
    'https://fapi.binance.com/fapi/v1/depth',
    'https://api.binance.com/api/v3/depth',
    'https://data-api.binance.vision/api/v3/depth'
  ],
  
  // WebSocket streams
  WS_SPOT: 'wss://stream.binance.com:9443/ws/',
  WS_FUT:  'wss://fstream.binance.com/ws/'
};
/** کارمزد تقریبی تب‌دیل فیوچرز (رفت‌وبرگشت) — در صورت تغییر صرافی تنظیم شود */
export const TABDEAL_FEE_RT = 0.0008;
export const TABDEAL_FEE_MAKER = 0.0002;
export const TABDEAL_FEE_TAKER = 0.0004;



================================================================================
FILE: js\config\symbols.js
SIZE: 1763
SHA256: 9FEDC534345BB1640E34487E7374EAD41ED0B80594B954709A6091419BC99735
================================================================================
/**
 * js/config/symbols.js
 * Tabdeal Pro Terminal — لیست نمادهای پشتیبانی‌شده
 */

export const FUT_SYMS = [
  'BTCUSDT','ETHUSDT','BNBUSDT','SOLUSDT','XRPUSDT','DOGEUSDT','ADAUSDT',
  'AVAXUSDT','LINKUSDT','DOTUSDT','MATICUSDT','POLUSDT','TRXUSDT','LTCUSDT',
  'BCHUSDT','ATOMUSDT','UNIUSDT','APTUSDT','NEARUSDT','ARBUSDT','OPUSDT',
  'SUIUSDT','SEIUSDT','TIAUSDT','INJUSDT','FETUSDT','RNDRUSDT','RENDERUSDT',
  'FILUSDT','ICPUSDT','HBARUSDT','VETUSDT','ALGOUSDT','AAVEUSDT','MKRUSDT',
  'CRVUSDT','LDOUSDT','PEPEUSDT','SHIBUSDT','WIFUSDT','BONKUSDT','FLOKIUSDT',
  'ORDIUSDT','STXUSDT','IMXUSDT','RUNEUSDT','EGLDUSDT','FTMUSDT','SANDUSDT',
  'MANAUSDT','AXSUSDT','GALAUSDT','APEUSDT','CHZUSDT','ENSUSDT','GRTUSDT',
  'SNXUSDT','COMPUSDT','YFIUSDT','1INCHUSDT','SUSHIUSDT','BATUSDT','ZRXUSDT',
  'ENJUSDT','FLOWUSDT','THETAUSDT','XTZUSDT','EOSUSDT','XLMUSDT','XMRUSDT',
  'ETCUSDT','ZECUSDT','DASHUSDT','KAVAUSDT','ROSEUSDT','CELOUSDT','ONEUSDT',
  'ZILUSDT','IOTAUSDT','NEOUSDT','QTUMUSDT','ONTUSDT','ICXUSDT','WAVESUSDT',
  'KSMUSDT','DYDXUSDT','GMXUSDT','PENDLEUSDT','JUPUSDT','WLDUSDT','STRKUSDT',
  'BLURUSDT','MASKUSDT','LPTUSDT','SSVUSDT','RPLUSDT','ANKRUSDT','SKLUSDT',
  'STORJUSDT','CTSIUSDT','BANDUSDT','API3USDT','OCEANUSDT','AGIXUSDT',
  'TAOUSDT','ONDOUSDT','ENAUSDT','ETHFIUSDT','WUSDT','BBUSDT','NOTUSDT',
  'TONUSDT','HMSTRUSDT','CATIUSDT','EIGENUSDT','REZUSDT','LISTAUSDT',
  'ZKUSDT','MOVEUSDT','MEUSDT','PENGUUSDT','AI16ZUSDT','VIRTUALUSDT',
  'AIXBTUSDT','GRASSUSDT','ACTUSDT','PNUTUSDT','GOATUSDT','MOODENGUSDT',
  'CHILLGUYUSDT'
];

export const SPOT_SYMS = [
  // همان لیست فیوچرز برای سادگی (در آینده می‌تونه جدا بشه)
  ...FUT_SYMS
];


================================================================================
FILE: js\core\events.js
SIZE: 1878
SHA256: 3CE14FC3721EE0112F48F1B0ACE0B8DD75063CDB4E2D149906D30B8F39079165
================================================================================
/**
 * js/core/events.js
 * Tabdeal Pro Terminal — Event Bus ساده
 * 
 * برای شکستن وابستگی‌های حلقه‌ای بین ماژول‌ها
 * 
 * مثال:
 *   import { on, emit } from './events.js';
 *   on('position:opened', pos => console.log(pos));
 *   emit('position:opened', { symbol: 'BTCUSDT', qty: 0.1 });
 */

const listeners = new Map();

/**
 * ثبت listener
 * @param {string} event
 * @param {Function} fn
 * @returns {Function} تابع برای unsubscribe
 */
export function on(event, fn) {
  if (!listeners.has(event)) listeners.set(event, new Set());
  listeners.get(event).add(fn);
  return () => off(event, fn);
}

/**
 * حذف listener
 */
export function off(event, fn) {
  const set = listeners.get(event);
  if (set) set.delete(fn);
}

/**
 * ارسال event
 */
export function emit(event, data) {
  const set = listeners.get(event);
  if (!set) return;
  set.forEach(fn => {
    try {
      fn(data);
    } catch (err) {
      console.error(`[events] listener error for "${event}":`, err);
    }
  });
}

/**
 * لیسنر یک‌باره
 */
export function once(event, fn) {
  const wrapper = (data) => {
    off(event, wrapper);
    fn(data);
  };
  on(event, wrapper);
}

/**
 * پاک کردن همه listener ها
 */
export function clearAll() {
  listeners.clear();
}

// ─── نام‌های استاندارد event ها (برای مرجع) ───
export const EV = {
  TICKER_UPDATE:   'ticker:update',
  CANDLE_UPDATE:   'candle:update',
  SYMBOL_CHANGE:   'symbol:change',
  MARKET_CHANGE:   'market:change',
  ORDER_FILLED:    'order:filled',
  POSITION_OPENED: 'position:opened',
  POSITION_CLOSED: 'position:closed',
  TPSL_HIT:        'tpsl:hit',
  SIGNAL_CHANGE:   'signal:change',
  TOAST:           'ui:toast'
};


================================================================================
FILE: js\core\offline-guard.js
SIZE: 3345
SHA256: 9108AAAB8820252D8EABC3D9F478ED6F07282CE5BE7ADA619FEE5A693B13F01F
================================================================================
/**
 * offline-guard.js — اعلام قطع اتصال (VPN/شبکه)
 */
function ensureBanner() {
  let el = document.getElementById('offlineGlassBanner');
  if (el) return el;
  el = document.createElement('div');
  el.id = 'offlineGlassBanner';
  el.style.cssText = 'position:fixed;inset:0;z-index:100000;display:none;align-items:center;justify-content:center;background:rgba(0,0,0,.55);backdrop-filter:blur(6px);pointer-events:none';
  el.innerHTML = '<div style="padding:28px 36px;border-radius:18px;background:rgba(127,29,29,.92);border:3px solid #ef4444;color:#fecaca;font-size:22px;font-weight:900;text-align:center;box-shadow:0 20px 60px rgba(0,0,0,.5);animation:offBlink .8s ease-in-out infinite;max-width:90vw">⚠️ اتصال قطع است · OFFLINE<br><span style="font-size:13px;font-weight:600;opacity:.9">VPN یا اینترنت را بررسی کنید</span></div>';
  document.body.appendChild(el);
  if (!document.getElementById('offBlinkStyle')) {
    const st = document.createElement('style');
    st.id = 'offBlinkStyle';
    st.textContent = '@keyframes offBlink{0%,100%{opacity:1;transform:scale(1)}50%{opacity:.7;transform:scale(1.02)}}';
    document.head.appendChild(st);
  }
  return el;
}

let _offline = false;
let _failStreak = 0;

export function setOffline(on, reason) {
  _offline = !!on;
  const el = ensureBanner();
  el.style.display = on ? 'flex' : 'none';
  if (on) console.warn('[OFFLINE]', reason || 'connection lost');
  else console.log('[ONLINE] restored');
}

export function isOffline() { return _offline; }

async function pingOnce() {
  if (typeof navigator !== 'undefined' && navigator.onLine === false) {
    _failStreak++;
    if (_failStreak >= 1) setOffline(true, 'navigator.offLine');
    return;
  }
  try {
    const ctrl = new AbortController();
    const t = setTimeout(function () { ctrl.abort(); }, 3500);
    // Binance ping سبک — با VPN کاربر سازگار
    const r = await fetch('https://api.binance.com/api/v3/ping', { method: 'GET', mode: 'cors', cache: 'no-store', signal: ctrl.signal });
    clearTimeout(t);
    if (r && r.ok) {
      _failStreak = 0;
      if (_offline) setOffline(false, 'ping ok');
      return;
    }
    _failStreak++;
  } catch (e) {
    _failStreak++;
  }
  // پینگ محلی هم
  try {
    const ctrl2 = new AbortController();
    const t2 = setTimeout(function () { ctrl2.abort(); }, 1500);
    await fetch(location.origin + '/?_ping=' + Date.now(), { cache: 'no-store', signal: ctrl2.signal });
    clearTimeout(t2);
    // سرور محلی بالاست ولی ممکن است API خارجی قطع باشد
    if (_failStreak >= 3) setOffline(true, 'external API unreachable');
    else if (_failStreak === 0 && _offline) setOffline(false);
  } catch (e2) {
    _failStreak++;
    if (_failStreak >= 3) setOffline(true, 'local+remote fail');
  }
}

export function startOfflineGuard() {
  ensureBanner();
  window.addEventListener('offline', function () { setOffline(true, 'window.offline'); });
  window.addEventListener('online', function () { _failStreak = 0; pingOnce(); });
  setInterval(pingOnce, 12000);
  setTimeout(pingOnce, 2000);
}

if (typeof window !== 'undefined') {
  window.setOffline = setOffline;
  window.isOffline = isOffline;
  window.startOfflineGuard = startOfflineGuard;
  startOfflineGuard();
}



================================================================================
FILE: js\core\state.js
SIZE: 2504
SHA256: 8383913AD54756945EE10ECB68A04567C4C17DC8EABAFD0A8BBDB9CECDAF3D12
================================================================================
/**
 * js/core/state.js
 * Tabdeal Pro Terminal — State مرکزی (Single Source of Truth)
 * 
 * ⚠️ همه ماژول‌ها باید از همین S استفاده کنن، نه State محلی
 */

import { CFG } from '../config/constants.js';

export const S = {
  // ─── بازار و نماد ───
  market: 'futures',       // 'futures' | 'spot'
  mode: 'demo',            // 'demo'   | 'live'
  symbol: 'BTCUSDT',
  tf: '15m',               // تایم‌فریم فعال
  
  // ─── فرم سفارش ───
  side: 'BUY',
  type: 'LIMIT',
  leverage: CFG.DEFAULT_LEVERAGE,
  margin: 'cross',         // 'cross' | 'isolated'
  posMode: 'oneway',       // 'oneway' | 'hedge'
  
  // ─── قیمت‌های لحظه‌ای ───
  last: 0,
  mark: 0,
  chg: 0,
  hi: 0,
  lo: 0,
  vol: 0,
  fund: 0,
  oi: 0,
  _lastTickAt: 0,
  
  // ─── کیف پول و دارایی ───
  wallet: CFG.DEMO_WALLET_DEFAULT,
  baseBal: {},             // { BTC: 0.5, ETH: 2.1, ... }
  assets: {},              // { USDT: { free, spot, futures, ... }, ... } — Live
  
  // ─── پوزیشن‌ها و سفارش‌ها ───
  positions: [],
  orders: [],
  history: [],
  tpsl: [],
  oid: 1000,
  
  // ─── چارت ───
  chart: null,
  series: null,
  candles: [],
  liveCandle: null,
  ws: null,
  _wsOk: false,
  
  // ─── اندیکاتورها ───
  inds: {
    ma: true, 
    ema: false, 
    bb: false, 
    ichimoku: false,
    supertrend: false, 
    vwap: false, 
    rsi: false, 
    stoch: false,
    macd: false, 
    atr: false, 
    vol: false,
    frvp: false, 
    predict: false
  },
  
  // ─── Series های چارت ───
  maSeries: [], emaSeries: null, bbSeries: [], volSeries: null, frvpSeries: [], frvpLines: [],
  ichiSeries: [], stSeries: [], vwapSeries: null, predSeries: null, predLine: null,
  
  rsiChart: null, rsiSeries: null,
  macdChart: null, macdSeries: null, macdSignal: null, macdHist: null,
  stochChart: null, stochK: null, stochD: null,
  atrChart: null, atrSeries: null,
  
  // ─── Focus Chart ───
  focusChart: null, 
  focusSeries: null, 
  focusPredSeries: null, 
  focusPredOn: true,
  focusGeneration: 0,
  
  // ─── Prediction Chart (Modal) ───
  predChart: null, predCandleSeries: null, predHistSeries: null,
  predBandUp: null, predBandDn: null,
  
  // ─── Selected ───
  selectedPos: null,
  _lastPred: null,
  localIntel: null
};



================================================================================
FILE: js\core\theme.js
SIZE: 2262
SHA256: D48559A859577485820816093392189A5401F606796CE4FE73FFD6D9EC52280D
================================================================================
/**
 * js/core/theme.js
 * Tabdeal Pro Terminal — مدیریت تم روز/شب
 */

import { S } from './state.js';

const STORAGE_KEY = 'tabdeal-theme';

/**
 * اعمال تم اولیه از localStorage
 */
export function initTheme() {
  const saved = localStorage.getItem(STORAGE_KEY);
  if (saved === 'light' || saved === 'dark') {
    document.documentElement.setAttribute('data-theme', saved);
    updateThemeBtn(saved);
  }
}

/**
 * تغییر تم
 */
export function toggleTheme() {
  const html = document.documentElement;
  const current = html.getAttribute('data-theme') || 'dark';
  const next = current === 'dark' ? 'light' : 'dark';
  
  html.setAttribute('data-theme', next);
  localStorage.setItem(STORAGE_KEY, next);
  updateThemeBtn(next);
  
  // آپدیت چارت‌ها
  applyChartTheme();
}

function updateThemeBtn(theme) {
  const btn = document.getElementById('themeBtn');
  if (btn) btn.textContent = theme === 'dark' ? '🌙' : '☀️';
}

/**
 * اعمال تم روی چارت‌های Lightweight Charts
 */
export function applyChartTheme() {
  const dark = document.documentElement.getAttribute('data-theme') !== 'light';
  const opts = {
    layout: {
      background: { type: 'solid', color: dark ? '#0d1117' : '#ffffff' },
      textColor:  dark ? '#8b949e' : '#656d76'
    },
    grid: {
      vertLines: { color: dark ? '#21262d' : '#eaeef2' },
      horzLines: { color: dark ? '#21262d' : '#eaeef2' }
    }
  };
  
  // چارت‌های فرعی
  if (S.rsiChart)   S.rsiChart.applyOptions(opts);
  if (S.macdChart)  S.macdChart.applyOptions(opts);
  if (S.stochChart) S.stochChart.applyOptions(opts);
  if (S.atrChart)   S.atrChart.applyOptions(opts);
  
  // چارت اصلی
  if (S.chart) {
    S.chart.applyOptions({
      ...opts,
      rightPriceScale: { borderColor: dark ? '#30363d' : '#d0d7de' },
      timeScale:       { borderColor: dark ? '#30363d' : '#d0d7de' }
    });
  }
  
  // Focus chart
  if (S.focusChart) {
    S.focusChart.applyOptions({
      ...opts,
      rightPriceScale: { borderColor: dark ? '#30363d' : '#d0d7de' },
      timeScale:       { borderColor: dark ? '#30363d' : '#d0d7de' }
    });
  }
}


================================================================================
FILE: js\core\utils.js
SIZE: 9687
SHA256: 5DBD0D0710DFA499F3DEF30AADCABEBA421D38AE9508414ED85292EA593B2B4D
================================================================================
/**
 * js/core/utils.js
 * Tabdeal Pro Terminal — توابع کمکی عمومی
 */

import { S } from './state.js';
import { CFG as _CFG } from '../config/constants.js';

// ─── فرمت اعداد ───

export function fmt(n, d = 2) {
  if (n == null || isNaN(n)) return '—';
  return Number(n).toLocaleString('en-US', {
    minimumFractionDigits: d,
    maximumFractionDigits: d
  });
}

export function fmtV(n) {
  if (n == null || isNaN(n)) return '—';
  if (n >= 1e9) return (n / 1e9).toFixed(2) + 'B';
  if (n >= 1e6) return (n / 1e6).toFixed(2) + 'M';
  if (n >= 1e3) return (n / 1e3).toFixed(1) + 'K';
  return fmt(n, 0);
}

// ─── نماد ───

export function baseAsset(sym) {
  return String(sym || '').replace('USDT', '');
}

// ─── Toast ───

export function toast(msg, type = 'ok') {
  const el = document.getElementById('toast');
  if (!el) {
    console.log('[toast]', msg);
    return;
  }
  el.textContent = msg;
  el.className = 'toast show ' + (type === 'er' ? 'er' : 'ok');
  clearTimeout(toast._t);
  toast._t = setTimeout(() => el.classList.remove('show'), 2400);
}

// ─── Network helpers ───

export async function fetchJson(url, timeoutMs = 8000) {
  const ctrl = typeof AbortController !== 'undefined' ? new AbortController() : null;
  const timer = ctrl ? setTimeout(() => ctrl.abort(), timeoutMs) : null;
  try {
    const r = await fetch(url, {
      signal: ctrl ? ctrl.signal : undefined,
      mode: 'cors'
    });
    if (timer) clearTimeout(timer);
    if (!r.ok) throw new Error('HTTP ' + r.status);
    return await r.json();
  } catch (err) {
    if (timer) clearTimeout(timer);
    throw err;
  }
}

/**
 * اولین URL که جواب بده رو برمی‌گردونه
 * @param {string[]} urls
 * @returns {Promise<{data:any, url:string}>}
 */
export async function fetchFirst(urls) {
  let lastErr = null;
  for (const u of urls) {
    try {
      const data = await fetchJson(u);
      if (data != null) return { data, url: u };
    } catch (err) {
      lastErr = err;
    }
  }
  throw lastErr || new Error('all sources failed');
}

// ─── Storage ───

export function saveLocal(key, value) {
  try {
    localStorage.setItem(key, JSON.stringify(value));
    return true;
  } catch { return false; }
}

export function loadLocal(key, fallback = null) {
  try {
    const raw = localStorage.getItem(key);
    if (raw == null) return fallback;
    return JSON.parse(raw);
  } catch {
    return fallback;
  }
}

// ─── Timers ───

export function debounce(fn, ms = 200) {
  let t = null;
  return function (...args) {
    clearTimeout(t);
    t = setTimeout(() => fn.apply(this, args), ms);
  };
}

export function throttle(fn, ms = 200) {
  let last = 0;
  let timer = null;
  return function (...args) {
    const now = Date.now();
    const remaining = ms - (now - last);
    if (remaining <= 0) {
      if (timer) { clearTimeout(timer); timer = null; }
      last = now;
      fn.apply(this, args);
    } else if (!timer) {
      timer = setTimeout(() => {
        last = Date.now();
        timer = null;
        fn.apply(this, args);
      }, remaining);
    }
  };
}

// ─── DOM helpers ───

export function $(sel) {
  return document.querySelector(sel);
}

export function $$(sel) {
  return document.querySelectorAll(sel);
}

export function setVal(sel, val) {
  const el = typeof sel === 'string' ? $(sel) : sel;
  if (el) el.value = val;
}

export function getVal(sel) {
  const el = typeof sel === 'string' ? $(sel) : sel;
  return el ? el.value : '';
}

export function show(sel, display = '') {
  const el = typeof sel === 'string' ? $(sel) : sel;
  if (el) el.style.display = display;
}

export function hide(sel) {
  const el = typeof sel === 'string' ? $(sel) : sel;
  if (el) el.style.display = 'none';
}

// ─── Math ───

export function clamp(v, min, max) {
  return Math.min(max, Math.max(min, v));
}

export function round(n, decimals = 2) {
  const f = Math.pow(10, decimals);
  return Math.round(n * f) / f;
}

// ─── Demo persistence (موجودی + پوزیشن + سفارش + تاریخچه) ───
const DEMO_STORE_KEY = 'td_demo_state_v1';
const DEMO_WALLET_KEY = 'td_demo_wallet';

/**
 * ذخیره کامل وضعیت دمو در localStorage
 * — با خاموش/روشن شدن مرورگر از بین نمی‌رود
 */
export function saveDemoState() {
  if (S.mode !== 'demo') return false;
  try {
    const payload = {
      v: 1,
      ts: Date.now(),
      wallet: S.wallet,
      baseBal: S.baseBal || {},
      positions: S.positions || [],
      orders: S.orders || [],
      history: (S.history || []).slice(0, 200),
      tpsl: S.tpsl || [],
      oid: S.oid || 1000,
      leverage: S.leverage,
      margin: S.margin,
      posMode: S.posMode
    };
    localStorage.setItem(DEMO_STORE_KEY, JSON.stringify(payload));
    localStorage.setItem(DEMO_WALLET_KEY, String(S.wallet));
    return true;
  } catch (e) {
    console.warn('saveDemoState failed', e);
    return false;
  }
}

/**
 * بارگذاری وضعیت دمو از localStorage
 */
export function loadDemoState() {
  try {
    // اول state کامل
    const raw = localStorage.getItem(DEMO_STORE_KEY);
    if (raw) {
      const d = JSON.parse(raw);
      if (d && typeof d === 'object') {
        if (d.wallet != null && !isNaN(+d.wallet)) S.wallet = +d.wallet;
        if (d.baseBal && typeof d.baseBal === 'object') S.baseBal = d.baseBal;
        if (Array.isArray(d.positions)) S.positions = d.positions;
        if (Array.isArray(d.orders)) S.orders = d.orders;
        if (Array.isArray(d.history)) S.history = d.history;
        if (Array.isArray(d.tpsl)) S.tpsl = d.tpsl;
        if (d.oid != null) S.oid = +d.oid || S.oid;
        if (d.leverage != null) S.leverage = +d.leverage || S.leverage;
        if (d.margin) S.margin = d.margin;
        if (d.posMode) S.posMode = d.posMode;
        console.log('💾 Demo state loaded · wallet=', S.wallet,
          '· positions=', (S.positions || []).length,
          '· orders=', (S.orders || []).length);
        return true;
      }
    }
    // fallback: فقط wallet قدیمی
    const w = localStorage.getItem(DEMO_WALLET_KEY);
    if (w != null) {
      S.wallet = parseFloat(w) || S.wallet;
      console.log('💾 Demo wallet loaded (legacy):', S.wallet);
      return true;
    }
  } catch (e) {
    console.warn('loadDemoState failed', e);
  }
  return false;
}

/** سازگاری با کد قبلی */
export function loadDemoWallet() {
  loadDemoState();
}

export function saveDemoWallet(n) {
  if (n != null && !isNaN(+n)) S.wallet = +n;
  saveDemoState();
}

/** پاک کردن حافظه دمو (فقط با ریست) */
export function clearDemoState() {
  try {
    localStorage.removeItem(DEMO_STORE_KEY);
    localStorage.removeItem(DEMO_WALLET_KEY);
  } catch {}
}

// ─── کارمزد دمو (قوانین صرافی) ───

/**
 * نرخ کارمزد: isMaker=false → taker
 * market: 'spot' | 'futures'
 */
export function getFeeRate(market, isMaker) {
  if (market === 'spot') {
    return isMaker ? (_CFG.FEE_SPOT_MAKER || 0.001) : (_CFG.FEE_SPOT_TAKER || 0.001);
  }
  return isMaker ? (_CFG.FEE_FUT_MAKER || 0.0002) : (_CFG.FEE_FUT_TAKER || 0.0004);
}

/** کارمزد به USDT روی notional */
export function calcTradeFee(notional, market, isMaker) {
  const n = Math.abs(Number(notional) || 0);
  if (!(n > 0)) return 0;
  return +(n * getFeeRate(market, !!isMaker)).toFixed(8);
}

/**
 * اعمال فاندینگ ساعتی روی پوزیشن‌های باز دمو
 * rate: نرخ فاندینگ دوره (مثلاً S.fund از premiumIndex — معمولاً ۸ساعته)
 * برای دمو هر ساعت یک‌بار اعمال می‌شود؛ اگر fund از API بود تقسیم بر ۸
 */
export function applyHourlyFunding() {
  if (typeof S === 'undefined' || S.mode !== 'demo') return 0;
  const positions = S.positions || [];
  if (!positions.length) return 0;

  // نرخ ساعتی: اگر S.fund موجود (۸ساعته)، /8 ؛ وگرنه پیش‌فرض
  let hourly = Number(S.fund) || 0;
  if (hourly !== 0) hourly = hourly / 8;
  else hourly = _CFG.FUNDING_DEFAULT_HOURLY || 0.0001;

  let total = 0;
  const mark = Number(S.mark || S.last) || 0;
  positions.forEach(p => {
    if (!p || !p.qty) return;
    const px = mark > 0 ? mark : (Number(p.entry) || 0);
    const notional = Math.abs(p.qty) * px;
    // Long پرداخت می‌کند وقتی fund > 0 ؛ Short وقتی fund < 0
    const pay = p.qty > 0 ? hourly : -hourly;
    const fee = +(notional * pay).toFixed(8);
    if (fee !== 0) {
      S.wallet = +(S.wallet - fee).toFixed(8);
      total += fee;
      p._lastFunding = Date.now();
      p._fundingPaid = (p._fundingPaid || 0) + fee;
    }
  });

  if (Math.abs(total) > 1e-8) {
    try {
      S.history = S.history || [];
      S.history.unshift({
        ts: Date.now(),
        symbol: 'FUNDING',
        market: 'futures',
        side: total > 0 ? 'FEE' : 'CREDIT',
        price: 0,
        qty: 0,
        pnl: -total,
        note: 'فاندینگ ساعتی'
      });
    } catch (e) {}
    console.log('💸 Demo funding applied · total=', total.toFixed(6), 'wallet=', S.wallet);
  }
  return total;
}



================================================================================
FILE: js\css\hide-float-banners.css
SIZE: 645
SHA256: 08C21DFDE5ABFE6740199BF224C95C2F478202C6E142697A404F120E39698099
================================================================================

#advTestBadge, #aiOpsBadge, #advTestBadge_DISABLED, #aiOpsBadge_DISABLED,
button#advTestBadge, button#aiOpsBadge {
  display: none !important;
  visibility: hidden !important;
  height: 0 !important;
  max-height: 0 !important;
  width: 0 !important;
  min-height: 0 !important;
  padding: 0 !important;
  margin: 0 !important;
  border: none !important;
  opacity: 0 !important;
  pointer-events: none !important;
  position: absolute !important;
  left: -99999px !important;
  overflow: hidden !important;
  font-size: 0 !important;
  line-height: 0 !important;
}
#precisionBadge {
  display: block !important;
  z-index: 99999 !important;
}



================================================================================
FILE: js\lab\advanced-veto-engine.js
SIZE: 4763
SHA256: BE4795027E21A7BB990A3D74832D89E9D978CE10F358A7A07CBCCDA861BCCF0A
================================================================================
/**
 * js/lab/advanced-veto-engine.js
 * لایه وتو پیشرفته — حالت HARD برای محافظت کامل
 * window.VETO_SOFT = false (HARD) | true برای حالت نرم
 */
import { S } from '../core/state.js';

const API_URL = 'http://127.0.0.1:5001';
const TIMEOUT_MS = 12000;

function softMode() {
  try {
    // پیش‌فرض SOFT تا سیگنال‌ها قاطی و conf سقوط نکند
    // برای HARD: window.VETO_SOFT = false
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
    // سرور خاموش = بدون وتو (سیگنال Lab سالم بماند)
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

  // ۱) HMM — در HARD، هر تعارضی را HOLD کن
  if (isBuySignal(currentSig) && regime === 'trending_bearish') {
    if (soft) {
      modified.confidence = Math.max(20, conf0 - 18);
      vetoReason.push('HMM soft: bearish regime · conf↓');
    } else {
      modified.signal = 'HOLD';
      modified.state = 'NO_TRADE';
      vetoReason.push('HMM: بازار نزولی است');
    }
  } else if (isSellSignal(currentSig) && regime === 'trending_bullish') {
    if (soft) {
      modified.confidence = Math.max(20, conf0 - 18);
      vetoReason.push('HMM soft: bullish regime · conf↓');
    } else {
      modified.signal = 'HOLD';
      modified.state = 'NO_TRADE';
      vetoReason.push('HMM: بازار صعودی است');
    }
  } else if (regime === 'choppy_range' && (isBuySignal(currentSig) || isSellSignal(currentSig))) {
    // 🆕 در HARD، رنج هم HOLD می‌کند
    if (soft) {
      modified.confidence = Math.max(25, (modified.confidence || conf0) - 10);
      vetoReason.push('HMM soft: range · conf↓');
    } else {
      modified.signal = 'HOLD';
      modified.state = 'NO_TRADE';
      vetoReason.push('HMM: بازار رنج است');
    }
  }

  // ۲) همبستگی ETH
  if (typeof correlation_eth === 'number' && correlation_eth < -0.5 && isBuySignal(currentSig)) {
    if (soft) {
      modified.confidence = Math.max(0, (modified.confidence || 0) - 12);
      vetoReason.push('ETH corr soft');
    } else {
      modified.confidence = Math.max(0, (modified.confidence || 0) - 15);
      vetoReason.push('ETH corr: همبستگی منفی شدید');
    }
  }

  // ۳) اوردربوک — در HARD، تعارض شدید را HOLD کن
  const ob = +(ob_imbalance || 0);
  if (isBuySignal(currentSig) && ob < -0.65) {
    if (soft) {
      modified.confidence = Math.max(15, (modified.confidence || 0) - 20);
      vetoReason.push('OB soft: فشار فروش');
    } else {
      modified.signal = 'HOLD';
      modified.state = 'NO_TRADE';
      vetoReason.push('اوردربوک: فشار فروش شدید');
    }
  } else if (isSellSignal(currentSig) && ob > 0.65) {
    if (soft) {
      modified.confidence = Math.max(15, (modified.confidence || 0) - 20);
      vetoReason.push('OB soft: فشار خرید');
    } else {
      modified.signal = 'HOLD';
      modified.state = 'NO_TRADE';
      vetoReason.push('اوردربوک: فشار خرید شدید');
    }
  }

  if (vetoReason.length) {
    modified.vetoed = modified.signal === 'HOLD' || modified.state === 'NO_TRADE';
    modified.vetoSoft = soft;
    modified.vetoReasons = vetoReason;
    modified.reason = (modified.reason || '') + ' | Veto: ' + vetoReason.join(' + ');
    console.log('[VETO] Applied · soft=' + soft + ' · reasons:', vetoReason);
  }
  return modified;
}

if (typeof window !== 'undefined') {
  window.fetchAdvancedMetrics = fetchAdvancedMetrics;
  window.applyVetoRules = applyVetoRules;
  window.VETO_SOFT = false;  // 🆕 SOFT mode default
  console.log('[VETO] Advanced Veto Engine loaded · SOFT mode default');
}


================================================================================
FILE: js\lab\bayesian-veto-engine.js
SIZE: 2960
SHA256: 0BFAD4E6C6D50CE9D04D53210C68A28A8B90EACB6F57877F5D0117DA70755791
================================================================================
/**
 * js/lab/bayesian-veto-engine.js
 * وتوی بیزی نرم — تغییر رژیم دیگر همیشه HOLD نمی‌کند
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

  // تغییر رژیم محتمل: فقط conf↓ مگر حالت سخت و cp خیلی بالا
  if (cp > 0.75) {
    if (soft) {
      modified.confidence = Math.max(20, conf0 - 15);
      vetoReasons.push('تغییر رژیم محتمل · conf↓');
    } else if (cp > 0.85) {
      modified.signal = 'HOLD';
      vetoReasons.push(`احتمال تغییر رژیم بالا (${(cp * 100).toFixed(0)}%)`);
    }
  }

  if (regime === 'bearish' && (modified.signal === 'BUY' || modified.signal === 'STRONG_BUY')) {
    if (soft) modified.confidence = Math.max(22, (modified.confidence || conf0) - 12);
    else modified.signal = 'HOLD';
    vetoReasons.push(soft ? 'رژیم نزولی soft' : 'رژیم نزولی - خرید لغو');
  }
  if (regime === 'bullish' && (modified.signal === 'SELL' || modified.signal === 'STRONG_SELL')) {
    if (soft) modified.confidence = Math.max(22, (modified.confidence || conf0) - 12);
    else modified.signal = 'HOLD';
    vetoReasons.push(soft ? 'رژیم صعودی soft' : 'رژیم صعودی - فروش لغو');
  }

  if (unc > 0.55 && modified.signal !== 'HOLD') {
    modified.confidence = Math.max(0, (modified.confidence || 0) - 8);
    vetoReasons.push('عدم قطعیت');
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
  console.log('[BAYES] Bayesian Veto Engine loaded · SOFT');
}



================================================================================
FILE: js\lab\bookt-calibrate.js
SIZE: 7913
SHA256: 386CF088DA226AF2A707272F4A63218317B65D382D5374809FDD6EEDBA0E13B6
================================================================================
/**
 * bookt-calibrate.js — کالیبراسیون دقیق آستانه روی داده واقعی
 * هدف: روی سیگنال‌های قوی (STRONG) به دقت ~70% نزدیک شویم
 */
import { booktDecide } from './bookt-engine.js';
import { S } from '../core/state.js';
import { toast } from '../core/utils.js';

const STORAGE = 'tabdeal_bookt_cal_v1';

export const BooktCal = {
  thresholds: {
    thStrong: 2.0,
    thNormal: 1.25,
    minConfirmsStrong: 1,
    minConfirmsNormal: 2
  },
  lastTest: null,
  loaded: false
};

export function loadCalibration() {
  try {
    const raw = localStorage.getItem(STORAGE);
    if (raw) {
      const o = JSON.parse(raw);
      if (o.thresholds) Object.assign(BooktCal.thresholds, o.thresholds);
      if (o.lastTest) BooktCal.lastTest = o.lastTest;
    }
  } catch (e) {}
  BooktCal.loaded = true;
  return BooktCal.thresholds;
}

export function saveCalibration() {
  try {
    localStorage.setItem(STORAGE, JSON.stringify({
      thresholds: BooktCal.thresholds,
      lastTest: BooktCal.lastTest,
      at: Date.now()
    }));
  } catch (e) {}
}

/**
 * ارزیابی آستانه روی سری کندل — فقط سیگنال‌های با |score|>=th و confirms
 * horizon=1: جهت کندل بعدی
 */
export function evaluateThresholds(data, th, horizon) {
  horizon = horizon || 1;
  th = th || BooktCal.thresholds;
  let hits = 0, n = 0, strongHits = 0, strongN = 0;
  const start = Math.max(60, data.length - 500);
  for (let i = start; i < data.length - horizon; i++) {
    const slice = data.slice(0, i + 1);
    const d = booktDecide(slice, { tf: S.tf || '15m' });
    if (!d || d.decision === 'AVOID') continue;
    const predUp = d.signal > 0;
    const up = data[i + horizon].close > data[i].close;
    // فیلتر نویز: حرکت کمتر از 0.1 ATR حساب نشود
    const a = Math.max(1e-9, Math.abs(data[i].high - data[i].low));
    const move = Math.abs(data[i + horizon].close - data[i].close);
    if (move < a * 0.12) continue;

    n++;
    if (predUp === up) hits++;
    if (d.decision.indexOf('STRONG') >= 0) {
      strongN++;
      if (predUp === up) strongHits++;
    }
  }
  return {
    accuracy: n ? hits / n : null,
    strongAccuracy: strongN ? strongHits / strongN : null,
    samples: n,
    strongSamples: strongN
  };
}

/**
 * جستجوی شبکه برای آستانه‌ای که strongAccuracy به target نزدیک شود
 * و samples کافی بماند
 */
export function calibrateOnData(data, opts) {
  opts = opts || {};
  const target = opts.target != null ? opts.target : 0.70;
  const horizon = opts.horizon || 1;
  if (!data || data.length < 120) {
    return { ok: false, message: 'داده ناکافی برای کالیبراسیون' };
  }

  const gridStrong = [1.6, 1.8, 2.0, 2.2, 2.4, 2.6];
  const gridNormal = [1.0, 1.15, 1.25, 1.4, 1.55];
  let best = null;

  // موقت thresholds را روی bookt اعمال نمی‌کنیم در engine؛ evaluate از decide فعلی استفاده می‌کند
  // پس برای کالیبراسیون، score خام را با آستانه دستی فیلتر می‌کنیم
  const start = Math.max(60, data.length - Math.min(500, data.length - 10));

  for (let si = 0; si < gridStrong.length; si++) {
    for (let ni = 0; ni < gridNormal.length; ni++) {
      const thS = gridStrong[si];
      const thN = gridNormal[ni];
      if (thN >= thS) continue;
      let hits = 0, n = 0, sHits = 0, sN = 0;
      for (let i = start; i < data.length - horizon; i++) {
        const slice = data.slice(0, i + 1);
        const d = booktDecide(slice, { tf: opts.tf || S.tf || '15m' });
        if (!d) continue;
        const abs = Math.abs(d.score);
        const conf = d.confirms || 0;
        let use = false, isStrong = false;
        if (abs >= thS && conf >= 1) { use = true; isStrong = true; }
        else if (abs >= thN && conf >= 2) { use = true; }
        if (!use) continue;
        const a = Math.max(1e-9, Math.abs(data[i].high - data[i].low));
        const move = Math.abs(data[i + horizon].close - data[i].close);
        if (move < a * 0.12) continue;
        const predUp = d.score > 0;
        const up = data[i + horizon].close > data[i].close;
        n++;
        if (predUp === up) hits++;
        if (isStrong) {
          sN++;
          if (predUp === up) sHits++;
        }
      }
      if (sN < 6 && n < 12) continue;
      const strongAcc = sN ? sHits / sN : (n ? hits / n : 0);
      const acc = n ? hits / n : 0;
      // امتیاز: نزدیکی strong به target + جریمه کمبود نمونه
      const dist = Math.abs(strongAcc - target);
      const score = (1 - dist) * 0.7 + Math.min(1, sN / 20) * 0.2 + Math.min(1, n / 40) * 0.1;
      // ترجیح strongAcc >= target - 0.03
      const bonus = strongAcc >= target - 0.03 ? 0.08 : 0;
      const total = score + bonus;
      if (!best || total > best.total) {
        best = {
          total, thStrong: thS, thNormal: thN,
          accuracy: acc, strongAccuracy: strongAcc,
          samples: n, strongSamples: sN
        };
      }
    }
  }

  if (!best) {
    return { ok: false, message: 'کالیبراسیون ناموفق — نمونه کافی نیست' };
  }

  BooktCal.thresholds.thStrong = best.thStrong;
  BooktCal.thresholds.thNormal = best.thNormal;
  BooktCal.lastTest = {
    accuracy: best.accuracy,
    strongAccuracy: best.strongAccuracy,
    samples: best.samples,
    strongSamples: best.strongSamples,
    thStrong: best.thStrong,
    thNormal: best.thNormal,
    target,
    nCandles: data.length,
    at: Date.now()
  };
  saveCalibration();
  // اعمال روی window برای bookt-engine
  if (typeof window !== 'undefined') {
    window.__booktThresholds = {
      thStrong: best.thStrong,
      thNormal: best.thNormal
    };
  }
  return { ok: true, ...BooktCal.lastTest };
}

/** دریافت تا ۵۰۰ کندل BTC و کالیبره */
export async function calibrateBTC(tf) {
  tf = tf || S.tf || '15m';
  const sym = S.symbol || 'BTCUSDT';
  const urls = [
    'https://fapi.binance.com/fapi/v1/klines?symbol=' + sym + '&interval=' + tf + '&limit=500',
    'https://api.binance.com/api/v3/klines?symbol=' + sym + '&interval=' + tf + '&limit=500'
  ];
  let raw = null;
  for (let i = 0; i < urls.length; i++) {
    try {
      const r = await fetch(urls[i]);
      if (r.ok) {
        raw = await r.json();
        if (Array.isArray(raw) && raw.length >= 200) break;
      }
    } catch (e) {}
  }
  if (!raw || !raw.length) {
    // fallback to chart candles
    if (S.candles && S.candles.length >= 120) {
      const res = calibrateOnData(S.candles, { target: 0.70, tf });
      if (res.ok) toast('کالیبراسیون روی چارت · Strong ' + pct(res.strongAccuracy), 'ok');
      return res;
    }
    toast('داده BTC برای کالیبراسیون در دسترس نیست', 'err');
    return { ok: false };
  }
  const data = raw.map(k => ({
    time: Math.floor(k[0] / 1000),
    open: +k[1], high: +k[2], low: +k[3], close: +k[4], volume: +k[5]
  }));
  const res = calibrateOnData(data, { target: 0.70, tf });
  if (res.ok) {
    toast(
      'کالیبراسیون BTC · ' + data.length + ' کندل · Strong ' + pct(res.strongAccuracy) +
      ' · همه ' + pct(res.accuracy) + ' · th=' + res.thStrong + '/' + res.thNormal,
      'ok'
    );
    console.log('[CAL]', res);
  } else {
    toast(res.message || 'کالیبراسیون ناموفق', 'err');
  }
  return res;
}

function pct(x) {
  if (x == null || !isFinite(x)) return '—';
  return (x * 100).toFixed(1) + '%';
}

loadCalibration();

if (typeof window !== 'undefined') {
  window.calibrateBTC = calibrateBTC;
  window.calibrateOnData = calibrateOnData;
  window.BooktCal = BooktCal;
}

export default { calibrateBTC, calibrateOnData, evaluateThresholds, BooktCal, loadCalibration };



================================================================================
FILE: js\lab\bookt-engine.js
SIZE: 17051
SHA256: 3FE32DAB19EDA01DAF3A662FB822DF5C6D170D940B718B8CCCE8E4BF8C496DE8
================================================================================
/**
 * bookt-engine.js — موتور دقت‌محور از تجربه واقعی ربات
 * اصل: کیفیت > تعداد | سیگنال زود فقط وقتی شواهد تاریخی قوی است
 */
// ResearchWorker اختیاری — جلوگیری از import دایره‌ای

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
 * تشخیص الگو — کامل + در حال شکل‌گیری (برای سیگنال زودتر با همان دقت)
 * early=true یعنی کندل آخر هنوز بسته نشده ولی ساختار ۸۰٪ شکل گرفته
 */
export function detectPattern(data, opts) {
  opts = opts || {};
  if (!data || data.length < 3) return { name: '', strength: 0, early: false };
  const a = data[data.length - 3];
  const b = data[data.length - 2];
  const c = data[data.length - 1];

  // Engulfing کامل
  if (isBear(c) && isBull(b) && c.open >= b.close && c.close <= b.open && body(c) > body(b) * 0.95)
    return { name: 'BearEngulf', strength: 0.9, early: false };
  if (isBull(c) && isBear(b) && c.open <= b.close && c.close >= b.open && body(c) > body(b) * 0.95)
    return { name: 'BullEngulf', strength: 0.9, early: false };

  // Engulfing زود (بدنه از نصف گذشته)
  if (isBull(b) && c.open >= b.close * 0.999 && c.close < b.open && body(c) > body(b) * 0.55)
    return { name: 'BearEngulf', strength: 0.65, early: true };
  if (isBear(b) && c.open <= b.close * 1.001 && c.close > b.open && body(c) > body(b) * 0.55)
    return { name: 'BullEngulf', strength: 0.65, early: true };

  // Morning / Evening Star کامل
  if (isBear(a) && body(b) / range(b) < 0.35 && isBull(c) && c.close > (a.open + a.close) / 2)
    return { name: 'MorningStar', strength: 0.95, early: false };
  if (isBull(a) && body(b) / range(b) < 0.35 && isBear(c) && c.close < (a.open + a.close) / 2)
    return { name: 'EveningStar', strength: 0.95, early: false };

  // Star زود: بعد از کندل میانی کوچک، کندل سوم هم‌جهت شروع شده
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

/** تجربه bookt از Worker یا کش سراسری */
function getBooktExperience() {
  try {
    if (typeof window !== 'undefined') {
      if (window.ResearchWorker && window.ResearchWorker.bookt) return window.ResearchWorker.bookt;
      if (window.__booktExp) return window.__booktExp;
    }
  } catch (e) {}
  return null;
}

/** وزن تاریخی الگو از bookt-experience (نه حدس) */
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
 * امتیاز چندعاملی — هم‌تراز با توزیع واقعی bookt
 * تأیید حجم + شتاب برای دقت بالاتر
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
  let confirms = 0; // تعداد تأیید مستقل

  // 1) Momentum چند افق (هم‌راستایی = دقت)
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

  // 2) RSI — در range بازگشت به میانگین؛ در trend دنبال‌کننده (از تجربه regime)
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

  // 3) MACD hist + شتاب (زودتر از کراس کامل)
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

  // 4) الگو با وزن تاریخی واقعی bookt
  let patS = 0;
  if (pattern) {
    const hist = patternHistoricalEdge(pattern);
    const base = hist.bias * (0.7 + hist.edge * 0.9) * (patMeta.strength || 0.7);
    // فقط الگوهایی با سابقه معامله واقعی در داده
    if (hist.n >= 4 && hist.edge >= 0.35) {
      patS = base * (patMeta.early ? 0.85 : 1.0);
      if (hist.edge >= 0.55) confirms++;
    } else if (hist.n >= 4) {
      patS = base * 0.45; // ضعیف‌تر — دقت مهم است
    }
    if (hist.long_bias) patS += hist.long_bias * 0.5;
  }
  score += patS;
  components.pattern = +patS.toFixed(3);

  // 5) حجم: تأیید حرکت (بدون حجم = دقت پایین)
  const volSma = vols.slice(-20).reduce((s, v) => s + v, 0) / 20 || 1;
  const volRatio = vols[vols.length - 1] / volSma;
  let volS = 0;
  if (volRatio > 1.25 && Math.abs(mom3) > 0.1) {
    volS = 0.35 * Math.sign(mom3 || score || 1);
    confirms++;
  } else if (volRatio < 0.7) {
    volS = -0.15 * Math.sign(score || 1); // حرکت کم‌حجم مشکوک
  }
  score += volS;
  components.vol = +volS.toFixed(3);

  // 6) رژیم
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

  // 8) هم‌راستایی EMA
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
 * تصمیم دقت‌محور — آستانه‌ها از توزیع واقعی STRONG در CSV (|score|>=2)
 * سیگنال زود فقط با confirms>=2 و الگوی با edge تاریخی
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

  // آستانه‌ها: پیش‌فرض از CSV؛ اگر کالیبراسیون BTC ذخیره شده جایگزین می‌شود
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
    // سیگنال زودتر — فقط با الگوی تاریخی قوی
    const hist = patternHistoricalEdge(raw.pattern);
    if (hist.edge >= 0.50 && hist.n >= 10) {
      if (hist.bias > 0 && score > 0) {
        decision = 'LONG'; signal = 0.5; size = 0.45; reason = 'early_pattern';
      } else if (hist.bias < 0 && score < 0) {
        decision = 'SHORT'; signal = -0.5; size = -0.45; reason = 'early_pattern';
      }
    }
  }

  // HighWave بدون تأیید قوی → AVOID (از تجربه ~۷۳٪ avoid)
  if (raw.pattern === 'HighWave' && confirms < 3 && Math.abs(score) < 2.4) {
    decision = 'AVOID'; signal = 0; size = 0; reason = 'highwave_noise';
  }

  // range بدون تأیید کافی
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
    reason: 'bookt ' + decision.decision + ' · ' + (decision.reason || '') +
      ' · score=' + decision.score.toFixed(2) +
      ' · confrms=' + decision.confirms +
      (decision.pattern ? ' · ' + decision.pattern : ''),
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



================================================================================
FILE: js\lab\bookt-trainer.js
SIZE: 7375
SHA256: B00BBBB0398A128D3AECB5FB2F51A495C766029815EB876F7EF96A39A2327C47
================================================================================
/**
 * js/lab/bookt-trainer.js
 * 🧠 بازآموزی خودکار bookt هر ۶ ساعت
 * 
 * 🔒 محافظت از افت دقت:
 *   - فقط اگر acc جدید >= acc قبلی + 0.5% باشد، جایگزین می‌شود
 *   - در غیر این صورت، acc قبلی حفظ می‌شود
 * 
 * 📊 تاریخچه:
 *   - همه‌ی promote/reject ها در localStorage ذخیره می‌شوند
 *   - قابل مشاهده با getBooktHistory()
 */

const BOOKT_TRAIN_KEY = 'tabdeal_bookt_train_v1';
const BOOKT_HISTORY_KEY = 'tabdeal_bookt_history_v1';
const RETRAIN_MS = 6 * 3600000;  // ۶ ساعت
const MIN_ACC_IMPROVEMENT = 0.005; // 0.5٪ بهبود حداقل

export const BooktTrainer = {
  running: false,
  busy: false,
  lastTrain: 0,
  lastAcc: null,
  lastTf: null,
  timer: null,
  retrainCount: 0
};

function loadState() {
  try {
    const o = JSON.parse(localStorage.getItem(BOOKT_TRAIN_KEY) || '{}');
    BooktTrainer.lastTrain = o.lastTrain || 0;
    BooktTrainer.lastAcc = o.lastAcc || null;
    BooktTrainer.lastTf = o.lastTf || null;
    BooktTrainer.retrainCount = o.retrainCount || 0;
  } catch (e) {}
}

function saveState() {
  try {
    localStorage.setItem(BOOKT_TRAIN_KEY, JSON.stringify({
      lastTrain: BooktTrainer.lastTrain,
      lastAcc: BooktTrainer.lastAcc,
      lastTf: BooktTrainer.lastTf,
      retrainCount: BooktTrainer.retrainCount
    }));
  } catch (e) {}
}

/** 🆕 ذخیره تاریخچه */
function saveHistory(entry) {
  try {
    const hist = JSON.parse(localStorage.getItem(BOOKT_HISTORY_KEY) || '[]');
    hist.unshift(entry);
    if (hist.length > 100) hist.length = 100;
    localStorage.setItem(BOOKT_HISTORY_KEY, JSON.stringify(hist));
  } catch (e) {}
}

async function fetchBars(tf, limit) {
  const sym = (window.S && window.S.symbol) || 'BTCUSDT';
  const urls = [
    'https://data-api.binance.vision/api/v3/klines?symbol=' + sym + '&interval=' + tf + '&limit=' + limit,
    'https://fapi.binance.com/fapi/v1/klines?symbol=' + sym + '&interval=' + tf + '&limit=' + limit
  ];
  for (const u of urls) {
    try {
      const r = await fetch(u, { cache: 'no-store' });
      if (!r.ok) continue;
      const raw = await r.json();
      if (Array.isArray(raw) && raw.length >= 100) {
        return raw.map(k => ({
          time: Math.floor(k[0] / 1000),
          open: +k[1], high: +k[2], low: +k[3], close: +k[4], volume: +k[5]
        }));
      }
    } catch (e) {}
  }
  return null;
}

async function retrainBookt() {
  if (BooktTrainer.busy) return;
  BooktTrainer.busy = true;
  BooktTrainer.running = true;
  
  try {
    console.log('[BOOKT-TRAIN] 🔄 شروع بازآموزی...');
    
    // ۱. دریافت داده‌ی تازه
    const tf = (window.S && window.S.tf) || '15m';
    const bars = await fetchBars(tf, 1000);
    if (!bars || bars.length < 200) {
      console.warn('[BOOKT-TRAIN] ⚠️ داده کافی نیست · n=' + (bars ? bars.length : 0));
      return;
    }
    
    // ۲. ارزیابی دقت با walk-forward
    const { runWalkForward } = await import('./lab-walkforward.js');
    const result = runWalkForward(bars, {
      horizon: 1,
      trainSize: 60,
      testSize: 12,
      step: 12,
      tf: tf
    });
    
    if (!result || !result.ok || !result.summary) {
      console.warn('[BOOKT-TRAIN] ⚠️ ارزیابی ناموفق');
      return;
    }
    
    const newAcc = result.summary.direction_accuracy != null
      ? result.summary.direction_accuracy 
      : result.summary.accuracy;
    const newSamples = result.summary.samples || 0;
    const prevAcc = BooktTrainer.lastAcc;
    
    console.log('[BOOKT-TRAIN] 📊 ارزیابی · tf=' + tf +
      ' · جدید=' + (newAcc * 100).toFixed(1) + '%' +
      ' (n=' + newSamples + ')' +
      (prevAcc != null ? ' · قبلی=' + (prevAcc * 100).toFixed(1) + '%' : ' · اولین'));
    
    // ۳. 🆕 محافظت: فقط اگه جدید بهتر باشه
    if (prevAcc != null && newAcc < prevAcc + MIN_ACC_IMPROVEMENT) {
      console.log('[BOOKT-TRAIN] ❌ رد شد · جدید=' + (newAcc * 100).toFixed(1) +
        '% < قبلی=' + (prevAcc * 100).toFixed(1) + '% + ' + (MIN_ACC_IMPROVEMENT * 100) + '%');
      
      saveHistory({
        ts: Date.now(),
        tf: tf,
        decision: 'reject',
        newAcc: newAcc,
        prevAcc: prevAcc,
        samples: newSamples,
        reason: 'new < prev + ' + (MIN_ACC_IMPROVEMENT * 100) + '%'
      });
      
      return;
    }
    
    // ۴. ✅ قبولی
    BooktTrainer.lastAcc = newAcc;
    BooktTrainer.lastTrain = Date.now();
    BooktTrainer.lastTf = tf;
    BooktTrainer.retrainCount++;
    saveState();
    
    saveHistory({
      ts: Date.now(),
      tf: tf,
      decision: 'promote',
      newAcc: newAcc,
      prevAcc: prevAcc,
      samples: newSamples,
      reason: 'better'
    });
    
    console.log('[BOOKT-TRAIN] ✅ promote · acc=' + (newAcc * 100).toFixed(1) + '%' +
      (prevAcc != null ? ' (قبلی ' + (prevAcc * 100).toFixed(1) + '%)' : '') +
      ' · بازآموزی #' + BooktTrainer.retrainCount);
    
    try {
      if (window.toast) {
        window.toast(
          '🧠 bookt بازآموزی شد · ' + (newAcc * 100).toFixed(1) + '%' +
          (prevAcc != null ? ' (قبلی ' + (prevAcc * 100).toFixed(1) + '%)' : ''),
          'ok'
        );
      }
    } catch (e) {}
    
  } catch (e) {
    console.warn('[BOOKT-TRAIN] ❌', e);
  } finally {
    BooktTrainer.busy = false;
    BooktTrainer.running = false;
  }
}

export function startBooktTrainer() {
  loadState();
  if (BooktTrainer.timer) clearInterval(BooktTrainer.timer);
  
  // تکرار هر ۶ ساعت · اولین بار بعد از ۳ دقیقه (UI سبک)
  BooktTrainer.timer = setInterval(retrainBookt, RETRAIN_MS);
  setTimeout(function () {
    if (!BooktTrainer.busy) retrainBookt().catch(function () {});
  }, 180000);
  
  console.log('[BOOKT-TRAIN] 🚀 started · هر ' + (RETRAIN_MS / 3600000) + ' ساعت');
  console.log('[BOOKT-TRAIN] 🔒 محافظت از افت دقت: هرگز acc جدید < acc قبلی + 0.5% جایگزین نمی‌شود');
  if (BooktTrainer.lastAcc != null) {
    console.log('[BOOKT-TRAIN] 📊 آخرین دقت: ' + (BooktTrainer.lastAcc * 100).toFixed(1) + '%');
  }
}

export function stopBooktTrainer() {
  if (BooktTrainer.timer) clearInterval(BooktTrainer.timer);
  BooktTrainer.timer = null;
  console.log('[BOOKT-TRAIN] ⏹ stopped');
}

export function getBooktHistory() {
  try {
    return JSON.parse(localStorage.getItem(BOOKT_HISTORY_KEY) || '[]');
  } catch (e) { return []; }
}

export function getBooktStats() {
  return {
    lastTrain: BooktTrainer.lastTrain,
    lastAcc: BooktTrainer.lastAcc,
    lastTf: BooktTrainer.lastTf,
    retrainCount: BooktTrainer.retrainCount,
    running: BooktTrainer.running,
    busy: BooktTrainer.busy
  };
}

export function forceRetrainBookt() {
  console.log('[BOOKT-TRAIN] 🔄 بازآموزی دستی...');
  return retrainBookt();
}

// تزریق به window
try {
  window.BooktTrainer = BooktTrainer;
  window.startBooktTrainer = startBooktTrainer;
  window.stopBooktTrainer = stopBooktTrainer;
  window.getBooktHistory = getBooktHistory;
  window.getBooktStats = getBooktStats;
  window.forceRetrainBookt = forceRetrainBookt;
} catch (e) {}


================================================================================
FILE: js\lab\brain-bridge.js
SIZE: 4374
SHA256: 9BC074A89C8BFFCE90A6BBA754E0563EC881A5117B3ABE7AB877165899D8CFEB
================================================================================
/**
 * brain-bridge.js
 * پل اتصال Lab/JS به Brain پایتون (:8791)
 * سیگنال سرور را با Meta/Strict سمت کلاینت هم هماهنگ می‌کند.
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

/** بک‌تست سنگین روی پایتون (ویندوز) */
export async function fetchBrainBtScan(symbol, limit = 500) {
  return brainFetch('/bt-scan', { symbol: symbol || 'BTCUSDT', limit: limit }, 120000);
}

/** ژنتیک استراتژی روی پایتون */
export async function fetchBrainStratEvo(symbol, generations = 8, pop = 12) {
  return brainFetch('/strat-evo', {
    symbol: symbol || 'BTCUSDT',
    generations: generations,
    pop: pop
  }, 180000);
}

/**
 * دریافت سیگنال از Brain + اعمال لایه کلاینت Strict در صورت نیاز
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
 * اگر سرور gate کرده که تمام؛ اگر نه و Strict کلاینت روشن است، دوباره فیلتر کن
 */
export function postFilterBrainSignal(data) {
  if (!data || typeof data !== 'object') return data;
  const sig = data.signal || {};
  const gate = data.meta_gate || sig.gate || {};

  // سرور قبلاً مسدود کرده
  if (gate.blocked || sig.side === 'NO_TRADE') {
    return data;
  }

  // لایه کلاینت Strict (هم‌تراز UI)
  try {
    if (typeof window !== 'undefined' && window.isStrictOn && window.isStrictOn() && window.applyStrictFilter) {
      const wf = data.walkforward || {};
      const res = window.applyStrictFilter({
        side: sig.side || 'NO_TRADE',
        confidence: sig.conf || 0,
        agree: 0.65, // Brain ensemble جداگانه agree دقیق ندارد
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
            reason: (sig.reason || '') + ' · ' + res.reason,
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



================================================================================
FILE: js\lab\bt-scanner.js
SIZE: 23892
SHA256: 4E9AE94C500636009367147D7095FB57A1A354E7322809D5030440704C14FF58
================================================================================
/**
 * js/lab/bt-scanner.js
 * 🔧 v2.4 (Hysteresis & Stability):
 *   - جلوگیری از تغییر مداوم TF (نیاز به ۳ بار برنده شدن متوالی و 1.5% برتری)
 */
import { S } from '../core/state.js';
import { API, CFG } from '../config/constants.js';
import { fetchJson, toast } from '../core/utils.js';
import { runWalkForward } from './lab-walkforward.js';

export const SCAN_TFS = ['30m', '15m', '1h', '5m', '1d', '1m'];
export const BLACKLIST_TFS = ['3m', '4h'];

const STORAGE_KEY = 'tabdeal_bt_best_v1';
const HISTORY_KEY = 'tabdeal_bt_history_v1';
const SESSION_STARTED_KEY = 'bt_scan_started';
const SESSION_MANUAL_STOP_KEY = 'bt_scan_manual_stop';
const HYSTERESIS_KEY = 'tabdeal_tf_hysteresis_v1';

const SCAN_GAP_MS =
  (typeof window !== 'undefined' && window.__TABDEAL_PERF && window.__TABDEAL_PERF.SCAN_GAP_MS) || 15000;
const ROUND_PAUSE_MS =
  (typeof window !== 'undefined' && window.__TABDEAL_PERF && window.__TABDEAL_PERF.ROUND_PAUSE_MS) || 30000;

const KLINE_LIMIT = 280;
const ONLY_CURRENT_SYMBOL = true;
const HYSTERESIS_WINS = 3;
const HYSTERESIS_MARGIN = 0.015;

export const BTScan = {
  running: false,
  busy: false,
  timer: null,
  idx: 0,
  lastTf: null,
  lastMsg: '',
  rounds: 0,
  promotes: 0,
  rejects: 0,
  best: {},
  history: [],
  _started: false,
  _manualStop: false
};

function loadHysteresis() {
  try {
    return JSON.parse(localStorage.getItem(HYSTERESIS_KEY) || '{}');
  } catch (e) { return {}; }
}
function saveHysteresis(o) {
  try { localStorage.setItem(HYSTERESIS_KEY, JSON.stringify(o)); } catch (e) {}
}

function saveHistory(entry) {
  try {
    const hist = JSON.parse(localStorage.getItem(HISTORY_KEY) || '[]');
    hist.unshift(entry);
    if (hist.length > 200) hist.length = 200;
    localStorage.setItem(HISTORY_KEY, JSON.stringify(hist));
  } catch (e) {}
}

function minSamplesForTf(tf) {
  if (tf === '1m') return 80;
  if (tf === '3m') return 60;
  if (tf === '5m') return 50;
  if (tf === '15m' || tf === '30m') return 40;
  return 30;
}

function entryIsValid(e) {
  if (!e) return false;
  const tf = e.tf || '';
  const samples =
    e.summary && e.summary.samples != null
      ? e.summary.samples
      : e.samples != null
      ? e.samples
      : 0;
  const acc =
    e.accuracy != null
      ? e.accuracy
      : e.summary &&
        (e.summary.direction_accuracy != null
          ? e.summary.direction_accuracy
          : e.summary.accuracy);
  if (samples < minSamplesForTf(tf)) return false;
  if (acc != null && acc >= 0.72 && samples < 100) return false;
  if (acc != null && acc >= 0.68 && samples < 70) return false;
  if (acc != null && acc >= 0.80) return false;
  if (acc != null && acc >= 0.75 && samples < 150) return false;
  return true;
}

function publishBestToLab() {
  try {
    const map = {};
    Object.keys(BTScan.best || {}).forEach(function (k) {
      const e = BTScan.best[k];
      if (!e || !e.tf) return;
      const acc = e.accuracy != null ? e.accuracy : 0;
      if (!map[e.tf] || acc > map[e.tf].acc) {
        map[e.tf] = { tf: e.tf, acc: acc, samples: e.samples || 0, at: e.at };
      }
    });
    window.__btBestMap = map;
    if (typeof S !== 'undefined') S.btBestMap = map;
    
    // 🆕 Hysteresis Logic
    const currentTf = S.tf || '15m';
    let bestCandidate = null;
    Object.keys(map).forEach(k => {
        const e = map[k];
        if (!bestCandidate || e.acc > bestCandidate.acc) bestCandidate = e;
    });

    if (bestCandidate && bestCandidate.tf !== currentTf) {
        const currentAcc = map[currentTf] ? map[currentTf].acc : 0;
        if (bestCandidate.acc - currentAcc >= HYSTERESIS_MARGIN) {
            const hyst = loadHysteresis();
            hyst.wins = hyst.wins || {};
            hyst.wins[bestCandidate.tf] = (hyst.wins[bestCandidate.tf] || 0) + 1;
            
            if (hyst.wins[bestCandidate.tf] >= HYSTERESIS_WINS) {
                // اعمال تغییر
                if (window.smartTF && window.smartTF.policy) {
                    window.smartTF.policy.preferTf = bestCandidate.tf;
                }
                console.log(`🔄 [TF-HYST] Changed preferTf to ${bestCandidate.tf} (acc ${bestCandidate.acc*100}%)`);
                hyst.wins = {}; // ریست
            }
            saveHysteresis(hyst);
        }
    }

    try {
      if (typeof window.onBtBestUpdated === 'function') window.onBtBestUpdated();
    } catch (e) {}
  } catch (e) {}
}

function loadBest() {
  try {
    const raw = localStorage.getItem(STORAGE_KEY);
    if (!raw) return;
    const o = JSON.parse(raw);
    if (o && typeof o === 'object') {
      const cleaned = {};
      Object.keys(o).forEach(function (k) {
        const e = o[k];
        if (!e) return;
        if (e.accuracy == null && e.summary) {
          const acc =
            e.summary.direction_accuracy != null
              ? e.summary.direction_accuracy
              : e.summary.accuracy;
          if (acc != null) e.accuracy = acc;
        }
        if (!e.tf && k.indexOf('|') >= 0) e.tf = k.split('|')[1];
        if (!e.tf && SCAN_TFS.indexOf(k) >= 0) e.tf = k;
        if (BLACKLIST_TFS.indexOf(e.tf) >= 0) {
          console.log('[BT-SCAN] purged blacklisted entry', k);
          return;
        }
        if (entryIsValid(e)) {
          cleaned[k] = e;
          if (e.symbol && e.tf) cleaned[e.symbol + '|' + e.tf] = e;
          if (e.tf) cleaned[e.tf] = e;
        } else {
          console.log('[BT-SCAN] purged weak entry', k);
        }
      });
      const sym0 = S.symbol || 'BTCUSDT';
      const cleaned2 = {};
      Object.keys(cleaned).forEach(function (k) {
        const e = cleaned[k];
        if (!ONLY_CURRENT_SYMBOL) {
          cleaned2[k] = e;
          return;
        }
        if (e.symbol && e.symbol !== sym0) return;
        if (k.indexOf('|') >= 0 && k.split('|')[0] !== sym0) return;
        cleaned2[k] = e;
      });
      BTScan.best = cleaned2;
      try {
        localStorage.setItem(STORAGE_KEY, JSON.stringify(cleaned));
      } catch (e2) {}
    }
  } catch (e) {}
}

function saveBest() {
  try {
    localStorage.setItem(STORAGE_KEY, JSON.stringify(BTScan.best));
    publishBestToLab();
  } catch (e) {}
}

function isFutures() {
  return S.market === 'futures';
}

async function fetchCandlesForTf(symbol, tf) {
  const q =
    'symbol=' +
    encodeURIComponent(symbol) +
    '&interval=' +
    encodeURIComponent(tf) +
    '&limit=' +
    KLINE_LIMIT;
  const urls = [];
  if (isFutures()) urls.push('https://fapi.binance.com/fapi/v1/klines?' + q);
  (API.BINANCE_KLINE || []).forEach((u) => urls.push(u + '?' + q));
  urls.push('https://api.binance.com/api/v3/klines?' + q);

  for (let i = 0; i < urls.length; i++) {
    try {
      const r = await fetchJson(urls[i], 9000);
      if (Array.isArray(r) && r.length >= 60) {
        return r.map((k) => ({
          time: Math.floor(k[0] / 1000),
          open: +k[1],
          high: +k[2],
          low: +k[3],
          close: +k[4],
          volume: +k[5]
        }));
      }
    } catch (e) {}
  }
  return null;
}

function getBooktExp() {
  try {
    if (window.ResearchWorker && window.ResearchWorker.bookt) {
      return window.ResearchWorker.bookt;
    }
  } catch (e) {}
  return BTScan._bookt || null;
}

async function ensureBooktExp() {
  if (getBooktExp()) return getBooktExp();
  try {
    const r = await fetch('data/research/bookt-experience.json?v=' + Date.now(), {
      cache: 'no-store'
    });
    if (r.ok) {
      BTScan._bookt = await r.json();
      return BTScan._bookt;
    }
  } catch (e) {}
  return null;
}

function scoreOf(summary, tf) {
  if (!summary) return -1;
  const acc =
    summary.direction_accuracy != null
      ? summary.direction_accuracy
      : summary.accuracy != null
      ? summary.accuracy
      : null;
  if (acc == null || !isFinite(acc)) return -1;

  const samples = summary.samples != null ? summary.samples : 0;
  const need = minSamplesForTf(tf);

  if (samples < need) return -1;
  const netReturn = summary.net_return != null ? Number(summary.net_return) : null;
  const profitFactor = summary.profit_factor != null ? Number(summary.profit_factor) : null;
  // Accuracy بدون edge اقتصادی قابل promotion نیست.
  if (netReturn != null && (!isFinite(netReturn) || netReturn <= 0)) return -1;
  if (profitFactor != null && (!isFinite(profitFactor) || profitFactor <= 1)) return -1;
  if (acc >= 0.80) return -1;
  if (acc >= 0.72 && samples < 120) return -1;
  if (acc >= 0.68 && samples < 80) return -1;
  if (acc >= 0.75 && samples < need * 1.5) return -1;
  if (acc >= 0.85 && samples < 100) return -1;
  if (acc >= 0.70 && samples < 25) return -1;

  const strong =
    summary.direction_accuracy_strong != null ? summary.direction_accuracy_strong : acc;
  const coverage = summary.coverage != null ? summary.coverage : 0.5;

  const sampleFactor = Math.min(1.2, Math.sqrt(samples / (need * 2)));
  let score = acc * 0.55 + strong * 0.25 + Math.min(coverage, 1) * 0.1;
  score *= sampleFactor;

  if (tf === '1m') score *= 0.72;
  else if (tf === '3m') score *= 0.82;
  else if (tf === '5m') score *= 0.9;

  const exp = getBooktExp();
  if (exp) {
    const hv = exp.regimes && exp.regimes.high_vol;
    if (hv && hv.avoid_pct >= 0.9 && (tf === '1m' || tf === '3m')) {
      score *= 0.8;
    }
    if (strong >= 0.58 && (tf === '15m' || tf === '1h' || tf === '4h' || tf === '1d')) {
      score += 0.015;
    }
    if ((exp.strong_samples || 0) < 80 && (tf === '1m' || tf === '3m') && acc > 0.7) {
      score *= 0.7;
    }
  } else {
    if (tf === '1m' || tf === '3m') score *= 0.88;
  }

  return score;
}

function isBetter(newSummary, oldEntry, tf) {
  if (!newSummary) return false;
  const samples = newSummary.samples != null ? newSummary.samples : 0;
  if (samples < minSamplesForTf(tf)) return false;
  if (newSummary.net_return != null && Number(newSummary.net_return) <= 0) return false;
  if (newSummary.profit_factor != null && Number(newSummary.profit_factor) <= 1) return false;
  const ns = scoreOf(newSummary, tf);
  if (ns < 0) return false;
  if (!oldEntry || !oldEntry.summary) return true;

  const oldSamples =
    oldEntry.summary && oldEntry.summary.samples != null
      ? oldEntry.summary.samples
      : oldEntry.samples || 0;
  const oldAcc = oldEntry.summary
    ? oldEntry.summary.direction_accuracy != null
      ? oldEntry.summary.direction_accuracy
      : oldEntry.summary.accuracy
    : oldEntry.accuracy;

  if (oldSamples < minSamplesForTf(oldEntry.tf || tf)) return true;
  if (oldAcc != null && oldAcc >= 0.72 && oldSamples < 100) return true;

  const newAcc =
    newSummary.direction_accuracy != null ? newSummary.direction_accuracy : newSummary.accuracy;
  if (newAcc != null && newAcc >= 0.72 && samples < 120) return false;
  if (oldEntry.symbol && S.symbol && oldEntry.symbol !== S.symbol) return true;

  const os = scoreOf(oldEntry.summary, oldEntry.tf || tf);
  if (os < 0) return true;
  return ns > os + 0.003;
}

function fmtPct(x) {
  if (x == null || !isFinite(x)) return '—';
  return (x * 100).toFixed(1) + '%';
}

function pushHistory(msg) {
  BTScan.history.unshift({ t: Date.now(), msg });
  if (BTScan.history.length > 40) BTScan.history.length = 40;
}

function updateScanButton() {
  const btn = document.getElementById('btScanBtn');
  if (!btn) return;
  if (BTScan.running) {
    btn.classList.add('scanning');
    btn.classList.remove('off');
    btn.title = 'اسکنر بک‌تست روشن · کلیک = توقف';
  } else {
    btn.classList.remove('scanning');
    btn.classList.add('off');
    btn.title = 'اسکنر بک‌تست خاموش · کلیک = شروع';
  }
  const meta = document.getElementById('btScanMeta');
  if (meta) {
    meta.textContent = BTScan.running ? (BTScan.lastTf ? '· ' + BTScan.lastTf : '· ON') : '';
  }
}

function notifyUpdate(tf, summary, prev) {
  const acc =
    summary.direction_accuracy != null ? summary.direction_accuracy : summary.accuracy;
  const b = getBooktExp();
  const tag = b ? ' · bookt' : '';
  const msg =
    tf +
    ' بک‌تست با دقت ' +
    fmtPct(acc) +
    ' آماده شد' +
    tag +
    (prev && prev.summary
      ? ' (قبلی ' +
        fmtPct(prev.summary.direction_accuracy || prev.summary.accuracy) +
        ')'
      : '');
  BTScan.lastMsg = msg;
  pushHistory(msg);
  try {
    toast('🔄 ' + msg, 'ok');
  } catch (e) {}
  console.log('[BT-SCAN]', msg, b ? '(bookt-weighted)' : '');
}

async function scanOne(tf) {
  if (BLACKLIST_TFS.indexOf(tf) >= 0) {
    pushHistory(tf + ' · در لیست سیاه (edge منفی)');
    return { ok: false, reason: 'blacklisted' };
  }

  const symbol = S.symbol || 'BTCUSDT';
  BTScan.lastTf = tf;
  updateScanButton();
  await ensureBooktExp();

  const candles = await fetchCandlesForTf(symbol, tf);
  if (!candles || candles.length < 60) {
    pushHistory(tf + ' · داده ناکافی');
    return { ok: false, reason: 'no data' };
  }

  if (typeof document !== 'undefined' && document.hidden) {
    pushHistory(tf + ' · تب مخفی — اسکن بعداً');
    return { ok: false, reason: 'hidden' };
  }

  function wfParams(tf) {
    if (tf === '3m') return { horizon: 1, trainSize: 120, testSize: 24, step: 12 };
    if (tf === '15m') return { horizon: 1, trainSize: 100, testSize: 20, step: 10 };
    if (tf === '5m') return { horizon: 1, trainSize: 100, testSize: 20, step: 14 };
    if (tf === '1m') return { horizon: 1, trainSize: 90, testSize: 20, step: 18 };
    if (tf === '30m' || tf === '1h') return { horizon: 1, trainSize: 80, testSize: 16, step: 10 };
    return { horizon: 1, trainSize: 60, testSize: 12, step: 10 };
  }
  const p0 = wfParams(tf);
  let result = runWalkForward(candles, Object.assign({ tf: tf }, p0));

  if (tf === '15m' && candles.length >= 150) {
    const p1 =
      tf === '3m'
        ? { horizon: 1, trainSize: 80, testSize: 18, step: 16, tf: tf }
        : { horizon: 1, trainSize: 70, testSize: 14, step: 12, tf: tf };
    const resultB = runWalkForward(candles, p1);
    if (result && result.ok && result.summary && resultB && resultB.ok && resultB.summary) {
      const sa = result.summary,
        sb = resultB.summary;
      const avg = function (x, y) {
        if (x == null) return y;
        if (y == null) return x;
        return (Number(x) + Number(y)) / 2;
      };
      result = {
        ok: true,
        summary: {
          direction_accuracy: avg(sa.direction_accuracy, sb.direction_accuracy),
          direction_accuracy_strong: avg(
            sa.direction_accuracy_strong,
            sb.direction_accuracy_strong
          ),
          coverage: avg(sa.coverage, sb.coverage),
          samples: Math.round(avg(sa.samples || 0, sb.samples || 0)),
          edgeVsModel: avg(sa.edgeVsModel, sb.edgeVsModel),
          edgeVsAlwaysUp: avg(sa.edgeVsAlwaysUp, sb.edgeVsAlwaysUp),
          dualWindow: true
        }
      };
      pushHistory(tf + ' · dual-WF acc=' + fmtPct(result.summary.direction_accuracy));
    }
  }

  if (!result || !result.ok || !result.summary) {
    pushHistory(tf + ' · WF ناموفق');
    return { ok: false, reason: 'wf fail' };
  }

  const key = symbol + '|' + tf;
  const prev = BTScan.best[key] || BTScan.best[tf];
  const better = isBetter(result.summary, prev, tf);

  if (better) {
    const entry = {
      tf,
      symbol,
      accuracy:
        result.summary.direction_accuracy != null
          ? result.summary.direction_accuracy
          : result.summary.accuracy,
      strong: result.summary.direction_accuracy_strong,
      coverage: result.summary.coverage,
      samples: result.summary.samples,
      booktScore: scoreOf(result.summary, tf),
      booktUsed: !!getBooktExp(),
      at: Date.now(),
      summary: {
        direction_accuracy: result.summary.direction_accuracy,
        direction_accuracy_strong: result.summary.direction_accuracy_strong,
        coverage: result.summary.coverage,
        samples: result.summary.samples,
        edgeVsModel: result.summary.edgeVsModel,
        edgeVsAlwaysUp: result.summary.edgeVsAlwaysUp
      }
    };
    BTScan.best[key] = entry;
    BTScan.best[tf] = entry;
    BTScan.promotes++;
    saveBest();
    notifyUpdate(tf, result.summary, prev);

    saveHistory({
      ts: Date.now(),
      tf,
      decision: 'promote',
      acc: entry.accuracy,
      samples: entry.samples,
      score: entry.booktScore,
      prevAcc:
        prev && prev.summary
          ? prev.summary.direction_accuracy || prev.summary.accuracy
          : null
    });

    try {
      if (typeof window.onBtBestUpdated === 'function') window.onBtBestUpdated();
    } catch (eStf) {}

    try {
      if (S.tf === tf && typeof window.setBacktestSticker === 'function') {
        window.setBacktestSticker('on', 'OOS ' + fmtPct(entry.accuracy));
      }
    } catch (e) {}
  } else {
    const curAcc =
      result.summary.direction_accuracy != null
        ? result.summary.direction_accuracy
        : result.summary.accuracy;
    const bestAcc =
      prev && prev.summary
        ? prev.summary.direction_accuracy != null
          ? prev.summary.direction_accuracy
          : prev.accuracy
        : null;
    if (curAcc != null && curAcc < 0.52) {
      pushHistory(tf + ' · رد شد (دقت ضعیف ' + fmtPct(curAcc) + ')');
    } else {
      pushHistory(
        tf + ' · نگهداشت بهترین ' + fmtPct(bestAcc) + ' (جدید ' + fmtPct(curAcc) + ')'
      );
    }
    BTScan.rejects++;

    saveHistory({
      ts: Date.now(),
      tf,
      decision: 'reject',
      acc: curAcc,
      samples: result.summary.samples,
      score: scoreOf(result.summary, tf),
      prevAcc: bestAcc
    });
  }

  return { ok: true, better, summary: result.summary };
}

async function loop() {
  // اولویت: بک‌تست روی پایتون
  try {
    const okBrain = await tickBrainBtScan();
    if (okBrain) {
      BTScan.busy = false;
      const pause = (typeof document !== 'undefined' && document.hidden) ? 50000 : 28000;
      BTScan.timer = setTimeout(loop, pause);
      return;
    }
  } catch (eBr) {}

  if (!BTScan.running) return;
  if (BTScan.busy) return;
  BTScan.busy = true;

  try {
    const tf = SCAN_TFS[BTScan.idx % SCAN_TFS.length];
    BTScan.idx++;
    if (BTScan.idx % SCAN_TFS.length === 0) {
      BTScan.rounds++;
      console.log(`[BT-SCAN] ✅ دور ${BTScan.rounds} کامل شد.`);
    }

    try {
      await scanOne(tf);
    } catch (scanErr) {
      console.error(`[BT-SCAN] ⚠️ خطای داخلی در اسکن ${tf}:`, scanErr);
      pushHistory(`${tf} · خطای داخلی`);
    }
  } catch (e) {
    console.warn('[BT-SCAN] ❌ خطای کلی در حلقه:', e);
    pushHistory('خطا: ' + (e.message || e));
  } finally {
    BTScan.busy = false;
    if (BTScan.running) {
      const pause = BTScan.idx % SCAN_TFS.length === 0 ? ROUND_PAUSE_MS : SCAN_GAP_MS;
      BTScan.timer = setTimeout(loop, pause);
    }
  }
}


/** یک دور کامل بک‌تست روی Brain (ویندوز) — مرورگر سبک می‌ماند */
async function tickBrainBtScan() {
  try {
    const fn = typeof window.fetchBrainBtScan === 'function' ? window.fetchBrainBtScan : null;
    if (!fn) return false;
    const sym = S.symbol || 'BTCUSDT';
    const data = await fn(sym, 500);
    if (!data || !data.ok) return false;
    const results = data.results || {};
    Object.keys(results).forEach(function (tf) {
      const r = results[tf];
      if (!r || r.acc == null) return;
      const key = sym + '|' + tf;
      const entry = {
        tf: tf,
        accuracy: +r.acc > 1 ? +r.acc / 100 : +r.acc,
        samples: r.samples || r.trades || 0,
        net_return: r.net_return,
        max_drawdown: r.max_drawdown,
        source: 'brain',
        at: Date.now(),
        summary: { direction_accuracy: +r.acc > 1 ? +r.acc / 100 : +r.acc, samples: r.samples || 0 }
      };
      BTScan.best[key] = entry;
      BTScan.best[tf] = entry;
    });
    BTScan.rounds++;
    BTScan.lastMsg = 'brain · best=' + (data.best_tf || '-');
    try { localStorage.setItem(STORAGE_KEY, JSON.stringify(BTScan.best)); } catch (e) {}
    if (data.best_tf && typeof window.smartTF !== 'undefined' && window.smartTF && window.smartTF.policy) {
      try { window.smartTF.policy.preferTf = data.best_tf; } catch (e2) {}
    }
    if (typeof window.setBacktestSticker === 'function') {
      try {
        window.setBacktestSticker('on', 'OOS ' + ((data.best_acc != null ? (+data.best_acc > 1 ? +data.best_acc : +data.best_acc * 100) : 0)).toFixed(1) + '%');
      } catch (e3) {}
    }
    console.log('[BT-SCAN] 🧠 brain-offload · دور', BTScan.rounds, '· best_tf=', data.best_tf, 'scanned=', data.scanned);
    return true;
  } catch (e) {
    console.warn('[BT-SCAN] brain-offload fail → local', e && e.message);
    return false;
  }
}

export function startBTScan() {
  if (BTScan.running) return;

  BTScan._started = true;
  BTScan._manualStop = false;
  try {
    sessionStorage.setItem(SESSION_STARTED_KEY, '1');
    sessionStorage.removeItem(SESSION_MANUAL_STOP_KEY);
  } catch (e) {}

  loadBest();
  ensureBooktExp().then(function (b) {
    if (b)
      console.log(
        '[BT-SCAN] bookt ready · samples=',
        b.samples,
        'rules=',
        (b.rules || []).length
      );
  });

  if (BTScan.running) return;
  BTScan.running = true;
  updateScanButton();
  try {
    toast('🔴 BT SCAN روشن', 'ok');
  } catch (e) {}
  console.log(
    '[BT-SCAN] v2.4 started · TFs=',
    SCAN_TFS.join(','),
    '· blacklist=',
    BLACKLIST_TFS.join(','),
    '· GAP=' + SCAN_GAP_MS + 'ms'
  );
  console.log('[BT-SCAN] 🔒 محافظت از افت دقت فعال');
  loop();
}

export function stopBTScan() {
  BTScan.running = false;
  BTScan._manualStop = true;
  try {
    sessionStorage.setItem(SESSION_MANUAL_STOP_KEY, '1');
  } catch (e) {}
  if (BTScan.timer) {
    clearTimeout(BTScan.timer);
    BTScan.timer = null;
  }
  updateScanButton();
  try {
    toast('BT SCAN متوقف شد', 'ok');
  } catch (e) {}
  console.log('[BT-SCAN] stopped');
}

export function toggleBTScan() {
  if (BTScan.running) stopBTScan();
  else startBTScan();
}

export function getBTBest(tf) {
  const symbol = S.symbol || 'BTCUSDT';
  return BTScan.best[symbol + '|' + tf] || BTScan.best[tf] || null;
}

export function getAllBTBest() {
  return { ...BTScan.best };
}

export function getBtHistory() {
  try {
    return JSON.parse(localStorage.getItem(HISTORY_KEY) || '[]');
  } catch (e) {
    return [];
  }
}

export function getBtStats() {
  return {
    running: BTScan.running,
    manualStop: BTScan._manualStop,
    rounds: BTScan.rounds,
    promotes: BTScan.promotes,
    rejects: BTScan.rejects,
    best: getAllBTBest(),
    scanTfs: SCAN_TFS.slice(),
    blacklistTfs: BLACKLIST_TFS.slice()
  };
}

loadBest();

if (typeof window !== 'undefined') {
  Object.assign(window, {
    startBTScan,
    stopBTScan,
    toggleBTScan,
    getBTBest,
    getAllBTBest,
    getBtHistory,
    getBtStats,
    BTScan,
    SCAN_TFS,
    BLACKLIST_TFS
  });
}

setTimeout(function () {
  try {
    const manualStop = sessionStorage.getItem(SESSION_MANUAL_STOP_KEY);
    const alreadyStarted = sessionStorage.getItem(SESSION_STARTED_KEY);
    if (!manualStop && !alreadyStarted && !BTScan.running && typeof startBTScan === 'function') {
      startBTScan();
      console.log('[BT-SCAN] auto-start (first time)');
    }
  } catch (e) {}
}, 8000);

setInterval(() => {
  if (
    window.BTScan &&
    window.BTScan._started &&
    !window.BTScan.running &&
    !window.BTScan._manualStop
  ) {
    console.log('🛡️ [WATCHDOG] اسکنر به زور خاموش شده بود، دوباره روشنش میکنم...');
    window.startBTScan();
  }
}, 10000);



================================================================================
FILE: js\lab\eng-microstructure.js
SIZE: 10701
SHA256: 088BA1FD172C1C8DA8E53F4ACB0800D636438C131DDB4822415D38A487CEF67D
================================================================================
/**
 * eng-microstructure.js — موتور میکروساختار (Order Flow + Depth)
 * 🔧 v1.0 (Fallback-Aware):
 *   - Binance WS → OKX WS → Bybit WS → S.obBids/S.obAsks
 *   - هر ۵ ثانیه snapshot
 *   - هیچ تغییری در منطق اصلی نمی‌دهد
 */
import { S } from '../core/state.js';

const WS_URLS = {
  binance: 'wss://stream.binance.com:9443/ws/btcusdt@depth20@100ms',
  okx: 'wss://ws.okx.com:8443/ws/v5/public',
  bybit: 'wss://stream.bybit.com/v5/public/spot'
};

export const Microstructure = {
  connected: false,
  source: null,
  lastDepth: null,
  lastUpdate: 0,
  ws: null,
  history: [],
  stats: { connectAttempts: 0, lastError: null }
};

// ═══════════════════════════════════════════
// Try Binance WS
// ═══════════════════════════════════════════
function tryBinance() {
  return new Promise((resolve) => {
    let resolved = false;
    try {
      const ws = new WebSocket(WS_URLS.binance);
      const timeout = setTimeout(() => {
        if (!resolved) {
          resolved = true;
          try { ws.close(); } catch (e) {}
          resolve(false);
        }
      }, 4000);

      ws.onopen = () => {
        if (resolved) return;
        resolved = true;
        clearTimeout(timeout);
        Microstructure.ws = ws;
        Microstructure.source = 'binance';
        Microstructure.connected = true;
        console.log('[MICRO] ✅ Binance WS connected');
        resolve(true);
      };

      ws.onmessage = (ev) => {
        try {
          const msg = JSON.parse(ev.data);
          if (msg.bids && msg.asks) {
            Microstructure.lastDepth = {
              bids: msg.bids.map(b => [+b[0], +b[1]]),
              asks: msg.asks.map(a => [+a[0], +a[1]]),
              at: Date.now()
            };
            Microstructure.lastUpdate = Date.now();
          }
        } catch (e) {}
      };

      ws.onerror = () => {
        if (!resolved) {
          resolved = true;
          clearTimeout(timeout);
          resolve(false);
        }
      };

      ws.onclose = () => {
        Microstructure.connected = false;
        Microstructure.ws = null;
      };
    } catch (e) {
      if (!resolved) { resolved = true; resolve(false); }
    }
  });
}

// ═══════════════════════════════════════════
// Try OKX WS
// ═══════════════════════════════════════════
function tryOKX() {
  return new Promise((resolve) => {
    let resolved = false;
    try {
      const ws = new WebSocket(WS_URLS.okx);
      const timeout = setTimeout(() => {
        if (!resolved) {
          resolved = true;
          try { ws.close(); } catch (e) {}
          resolve(false);
        }
      }, 4000);

      ws.onopen = () => {
        try {
          ws.send(JSON.stringify({
            op: 'subscribe',
            args: [{ channel: 'books5', instId: 'BTC-USDT' }]
          }));
        } catch (e) {}
      };

      ws.onmessage = (ev) => {
        try {
          const msg = JSON.parse(ev.data);
          if (msg.arg && msg.arg.channel === 'books5' && msg.data && msg.data[0]) {
            if (!resolved) {
              resolved = true;
              clearTimeout(timeout);
              Microstructure.ws = ws;
              Microstructure.source = 'okx';
              Microstructure.connected = true;
              console.log('[MICRO] ✅ OKX WS connected');
              resolve(true);
            }
            const d = msg.data[0];
            if (d.bids && d.asks) {
              Microstructure.lastDepth = {
                bids: d.bids.map(b => [+b[0], +b[1]]),
                asks: d.asks.map(a => [+a[0], +a[1]]),
                at: Date.now()
              };
              Microstructure.lastUpdate = Date.now();
            }
          }
        } catch (e) {}
      };

      ws.onerror = () => {
        if (!resolved) {
          resolved = true;
          clearTimeout(timeout);
          resolve(false);
        }
      };

      ws.onclose = () => {
        Microstructure.connected = false;
        Microstructure.ws = null;
      };
    } catch (e) {
      if (!resolved) { resolved = true; resolve(false); }
    }
  });
}

// ═══════════════════════════════════════════
// Try Bybit WS
// ═══════════════════════════════════════════
function tryBybit() {
  return new Promise((resolve) => {
    let resolved = false;
    try {
      const ws = new WebSocket(WS_URLS.bybit);
      const timeout = setTimeout(() => {
        if (!resolved) {
          resolved = true;
          try { ws.close(); } catch (e) {}
          resolve(false);
        }
      }, 4000);

      ws.onopen = () => {
        try {
          ws.send(JSON.stringify({
            op: 'subscribe',
            args: ['orderbook.50.BTCUSDT']
          }));
        } catch (e) {}
      };

      ws.onmessage = (ev) => {
        try {
          const msg = JSON.parse(ev.data);
          if (msg.topic && msg.topic.startsWith('orderbook') && msg.data) {
            if (!resolved) {
              resolved = true;
              clearTimeout(timeout);
              Microstructure.ws = ws;
              Microstructure.source = 'bybit';
              Microstructure.connected = true;
              console.log('[MICRO] ✅ Bybit WS connected');
              resolve(true);
            }
            if (msg.data.b && msg.data.a) {
              Microstructure.lastDepth = {
                bids: msg.data.b.map(b => [+b[0], +b[1]]),
                asks: msg.data.a.map(a => [+a[0], +a[1]]),
                at: Date.now()
              };
              Microstructure.lastUpdate = Date.now();
            }
          }
        } catch (e) {}
      };

      ws.onerror = () => {
        if (!resolved) {
          resolved = true;
          clearTimeout(timeout);
          resolve(false);
        }
      };

      ws.onclose = () => {
        Microstructure.connected = false;
        Microstructure.ws = null;
      };
    } catch (e) {
      if (!resolved) { resolved = true; resolve(false); }
    }
  });
}

// ═══════════════════════════════════════════
// Connector
// ═══════════════════════════════════════════
export async function connectMicrostructure() {
  if (Microstructure.connected) return true;
  Microstructure.stats.connectAttempts++;
  
  console.log('[MICRO] Trying Binance...');
  let ok = await tryBinance();
  if (ok) return true;
  
  console.log('[MICRO] Binance failed, trying OKX...');
  ok = await tryOKX();
  if (ok) return true;
  
  console.log('[MICRO] OKX failed, trying Bybit...');
  ok = await tryBybit();
  if (ok) return true;
  
  console.warn('[MICRO] ❌ All sources failed. Using fallback (S.obBids/S.obAsks)');
  Microstructure.source = 'fallback';
  Microstructure.connected = false;
  return false;
}

// ═══════════════════════════════════════════
// Compute microstructure features
// ═══════════════════════════════════════════
export function computeMicroFeatures() {
  let bids = null, asks = null;
  
  if (Microstructure.lastDepth && Date.now() - Microstructure.lastUpdate < 10000) {
    bids = Microstructure.lastDepth.bids;
    asks = Microstructure.lastDepth.asks;
  } else if (S.obBids && S.obAsks && S.obBids.length && S.obAsks.length) {
    bids = S.obBids.map(b => [+b[0], +b[1]]);
    asks = S.obAsks.map(a => [+a[0], +a[1]]);
  }
  
  if (!bids || !asks || !bids.length || !asks.length) {
    return {
      name: 'میکروساختار', valid: false, dir: 0, prob: 0.5,
      detail: 'داده depth در دسترس نیست',
      source: Microstructure.source
    };
  }
  
  function sumSide(arr, n) {
    let q = 0;
    for (let i = 0; i < Math.min(n, arr.length); i++) q += arr[i][1];
    return q;
  }
  
  const b1 = sumSide(bids, 1);
  const a1 = sumSide(asks, 1);
  const b5 = sumSide(bids, 5);
  const a5 = sumSide(asks, 5);
  const b10 = sumSide(bids, 10);
  const a10 = sumSide(asks, 10);
  
  const imb1 = (b1 - a1) / (b1 + a1 || 1);
  const imb5 = (b5 - a5) / (b5 + a5 || 1);
  const imb10 = (b10 - a10) / (b10 + a10 || 1);
  
  const score = imb1 * 0.2 + imb5 * 0.4 + imb10 * 0.4;
  const spread = (asks[0][0] - bids[0][0]) / bids[0][0] * 100;
  let dir = Math.max(-1, Math.min(1, score * 1.5));
  
  if (spread > 0.1) dir *= 0.5;
  
  const prob = Math.max(0.35, Math.min(0.75, 0.5 + dir * 0.25));
  
  Microstructure.history.unshift({
    at: Date.now(), imb1, imb5, imb10, spread, dir
  });
  if (Microstructure.history.length > 100) Microstructure.history.length = 100;
  
  return {
    name: 'میکروساختار',
    valid: true,
    dir,
    prob,
    detail: 'imb5=' + (imb5 * 100).toFixed(1) + '% · imb10=' + (imb10 * 100).toFixed(1) + '% · spread=' + spread.toFixed(3) + '%',
    source: Microstructure.source,
    imbalance: { imb1, imb5, imb10 },
    spread
  };
}

// ═══════════════════════════════════════════
// Auto-init
// ═══════════════════════════════════════════
if (typeof window !== 'undefined') {
  window.Microstructure = Microstructure;
  window.connectMicrostructure = connectMicrostructure;
  window.computeMicroFeatures = computeMicroFeatures;
  
  setTimeout(() => {
    connectMicrostructure().then(ok => {
      if (ok) console.log('[MICRO] ready · source=' + Microstructure.source);
      else console.warn('[MICRO] using fallback');
    });
  }, 3000);
}

export default {
  Microstructure, connectMicrostructure, computeMicroFeatures
};


================================================================================
FILE: js\lab\feed-boost.js
SIZE: 6533
SHA256: E2092954E16CFF96AE958B39902FFB9E88C7D8824B39F93DDC8C8DE3928C7E5E
================================================================================
/**
 * feed-boost.js — تغذیه کامل بهترین لایه‌ها
 * 🔧 v2: آستانه‌ی نمونه بالاتر + نمایش CI + لاگ دقیق‌تر
 */
import { S } from '../core/state.js';
import { toast } from '../core/utils.js';
import { trainMetaFromHistory, MetaHist, metaPredictHist, refreshAuxMarket } from './meta-train-hist.js';

const FEE_RT = 0.0008;
const FEED_KEY = 'tabdeal_feed_boost_v1';

export const FeedBoost = {
  ready: false,
  last: null,
  models: {},
  rulesApplied: 0
};

function loadFeed() {
  try {
    const o = JSON.parse(localStorage.getItem(FEED_KEY) || '{}');
    if (o.models) FeedBoost.models = o.models;
  } catch (e) {}
}
function saveFeed() {
  try {
    localStorage.setItem(FEED_KEY, JSON.stringify({ models: FeedBoost.models, at: Date.now() }));
  } catch (e) {}
}
loadFeed();

export function applyBooktRulesToSignal(sig, booktRaw) {
  const exp = (window.__booktExp || (window.ResearchWorker && window.ResearchWorker.bookt) || {});
  const rules = exp.rules || [];
  if (!sig) return sig;
  let scoreAdj = 0;
  let forceAvoid = false;
  const pattern = (booktRaw && booktRaw.pattern) || (sig.pattern) || '';
  const regime = (booktRaw && booktRaw.regime) || (sig.regime) || (window.Precision && window.Precision.regime) || '';
  let applied = 0;

  rules.forEach(function (r) {
    if (!r || !r.when) return;
    const w = r.when;
    let match = false;
    if (w.indexOf('pattern=') === 0 && pattern && w === ('pattern=' + pattern)) match = true;
    if (w.indexOf('regime=') === 0 && regime && w.indexOf(regime) >= 0) match = true;
    if (w === 'global') match = true;
    if (!match) return;
    applied++;
    const wt = r.weight || 0.5;
    if (r.action === 'avoid') {
      if (wt >= 0.85) forceAvoid = true;
      scoreAdj -= 0.35 * wt;
    } else if (r.action === 'follow_momentum') {
      scoreAdj += 0.2 * wt * Math.sign(sig.dir || sig.ensDir || 0);
    } else if (r.action === 'prefer_long') {
      scoreAdj += 0.15 * wt;
    } else if (r.action === 'prefer_short') {
      scoreAdj -= 0.15 * wt;
    } else if (r.action === 'reduce_size') {
      sig.sizeMult = Math.min(sig.sizeMult != null ? sig.sizeMult : 1, 0.6);
    } else if (r.action === 'slight_short_bias') {
      scoreAdj -= 0.05 * wt;
    } else if (r.action === 'slight_long_bias') {
      scoreAdj += 0.05 * wt;
    }
  });

  FeedBoost.rulesApplied = applied;
  if (forceAvoid) {
    sig.signal = 'HOLD';
    sig.state = 'NO_TRADE';
    sig.reason = (sig.reason || '') + ' · bookt_rule_avoid';
  }
  if (scoreAdj !== 0 && typeof sig.dir === 'number') {
    sig.dir = Math.max(-1, Math.min(1, sig.dir + scoreAdj * 0.5));
  }
  sig.booktRulesApplied = applied;
  return sig;
}

/** 🔧 محاسبه‌ی confidence interval تقریبی */
function ci95(p, n) {
  if (!(n > 0) || !(p >= 0 && p <= 1)) return 0;
  const se = Math.sqrt(p * (1 - p) / n);
  return 1.96 * se;
}

/** meta چند TF */
export async function feedTrainAllMeta() {
  const tfs = ['30m', '1h', '15m'];
  const results = [];
  for (let i = 0; i < tfs.length; i++) {
    const tf = tfs[i];
    try {
      const r = await trainMetaFromHistory({
        tf: tf,
        limit: 2000,
        horizon: 1,
        pt: 1.6,
        sl: 1.0
      });
      if (r && r.ok) {
        FeedBoost.models[tf] = {
          n: r.n,
          oos: r.oos,
          at: Date.now()
        };
        results.push({ tf: tf, ok: true, n: r.n, oos: r.oos });
      } else {
        results.push({ tf: tf, ok: false, message: r && r.message });
      }
    } catch (e) {
      results.push({ tf: tf, ok: false, message: String(e.message || e) });
    }
  }

  // فقط مدلی با OOS حداقل 52% و CI پایین‌تر از 50% قابل انتخاب است.
  let bestTf = null, bestP = -1, bestN = 0, bestCi = 0;
  results.forEach(function (x) {
    if (x.ok && x.oos && x.oos.precision != null && x.oos.n >= 30 &&
        x.oos.precision >= 0.52 && x.oos.precision - ci95(x.oos.precision, x.oos.n) >= 0.50) {
      if (x.oos.precision > bestP) {
        bestP = x.oos.precision;
        bestN = x.oos.n;
        bestTf = x.tf;
        bestCi = ci95(bestP, bestN);
      }
    }
  });

  if (bestTf) {
    await trainMetaFromHistory({ tf: bestTf, limit: 2000, horizon: 1, pt: 1.6, sl: 1.0 });
  }
  saveFeed();
  FeedBoost.last = {
    results: results,
    bestTf: bestTf,
    bestP: bestP,
    bestN: bestN,
    bestCi: bestCi,
    at: Date.now()
  };
  FeedBoost.ready = true;

  // 🔧 لاگ کامل
  console.log('[FEED] multi-meta done', FeedBoost.last);
  results.forEach(function(x) {
    const ci = x.ok && x.oos && x.oos.precision != null ? ci95(x.oos.precision, x.oos.n) : 0;
    console.log('[FEED] TF=' + x.tf,
      x.ok ? ('prec=' + (x.oos.precision != null ? (x.oos.precision * 100).toFixed(1) + '%' : '—') +
              ' ± ' + (ci * 100).toFixed(1) + '% (n=' + x.oos.n + ')') : ('fail: ' + x.message));
  });

  // 🔧 toast با CI
  try {
    if (bestTf && bestP >= 0) {
      toast('تغذیه Meta · best=' + bestTf +
        ' · prec=' + (bestP * 100).toFixed(1) + '%' +
        ' ± ' + (bestCi * 100).toFixed(1) + '% (n=' + bestN + ')', 'ok');
    } else {
      toast('تغذیه Meta · هیچ TF با OOS معتبر بالای ۵۲٪ نداشت', 'er');
    }
  } catch (e) {}
  return FeedBoost.last;
}

/** پیش‌بینی meta با در نظر گرفتن fee */
export function feedMetaGate(ctx) {
  const mp = metaPredictHist(ctx) || {};
  if (!mp.trained || mp.p == null) return { ok: null, reason: 'no_meta' };
  const rr = 1.5;
  const edge = mp.p * rr - (1 - mp.p) * 1 - FEE_RT * 8;
  const accept = mp.accept && edge > 0.05 && mp.p >= 0.56;
  return {
    ok: accept,
    p: mp.p,
    edge: edge,
    reason: accept ? 'meta_fee_ok' : ('meta_fee_reject·p=' + mp.p.toFixed(2) + '·edge=' + edge.toFixed(3))
  };
}

export async function initFeedBoost() {
  loadFeed();
  try { await refreshAuxMarket(); } catch (e) {}
  setTimeout(function () {
    feedTrainAllMeta().catch(function (e) { console.warn('[FEED]', e); });
  }, 18000);
  setInterval(function () {
    if (document.hidden) return;
    feedTrainAllMeta().catch(function () {});
  }, 45 * 60 * 1000);
  console.log('[FEED] boost ready · v2 · rules will apply on signals');
}

try {
  window.FeedBoost = FeedBoost;
  window.feedTrainAllMeta = feedTrainAllMeta;
  window.applyBooktRulesToSignal = applyBooktRulesToSignal;
  window.feedMetaGate = feedMetaGate;
  window.initFeedBoost = initFeedBoost;
} catch (e) {}



================================================================================
FILE: js\lab\fundamental-veto-engine.js
SIZE: 3815
SHA256: C5EB3FEB1EFA8F512CE90E86DDDFE7065ADBA94E10C1160DC5A20CF674D6C7EB
================================================================================
/**
 * js/lab/fundamental-veto-engine.js
 * ماشین داده‌های بنیادی و احساسات (On-Chain + NLP)
 * — خطای abort دیگر اسپم کنسول نمی‌کند
 */
import { S } from '../core/state.js';

const API_URL = 'http://127.0.0.1:5001';
const TIMEOUT_MS = 8000;
let _lastFailAt = 0;
let _failCount = 0;
let _inflight = null;

export async function fetchFundamentalData() {
  // اگر درخواست قبلی زنده است، همان را برگردان (جلوگیری از abort پشت‌سرهم)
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

      // فقط هر ۳۰ثانیه یک‌بار لاگ — نه هر labRun
      const now = Date.now();
      if (now - _lastFailAt > 30000) {
        _lastFailAt = now;
        if (isAbort) {
          console.warn('[FUND] درخواست قطع/تایم‌اوت (سرور 5001 یا VPN) — وتوی بنیادی غیرفعال موقت');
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
 * اعمال قوانین وتوی بنیادی روی سیگنال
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
      vetoReasons.push('FNG بالا (طمع شدید) - خرید لغو شد');
    } else if (modified.signal === 'SELL' && fng < 20) {
      modified.signal = 'HOLD';
      vetoReasons.push('FNG پایین (ترس شدید) - فروش لغو شد');
    }
  }

  if (sentiment.ok) {
    const sentScore = sentiment.sentiment_score || 0;
    if (modified.signal === 'BUY' && sentScore < -0.5) {
      modified.confidence = Math.max(0, (modified.confidence || 0) - 15);
      vetoReasons.push('اخبار منفی شدید - اطمینان کاهش یافت');
    } else if (modified.signal === 'SELL' && sentScore > 0.5) {
      modified.confidence = Math.max(0, (modified.confidence || 0) - 15);
      vetoReasons.push('اخبار مثبت شدید - اطمینان کاهش یافت');
    }
  }

  if (vetoReasons.length > 0) {
    modified.fundamentalVetoed = true;
    modified.fundamentalVetoReasons = vetoReasons;
    console.log('[FUND] Applied · soft reasons:', vetoReasons);
  }
  return modified;
}

if (typeof window !== 'undefined') {
  window.fetchFundamentalData = fetchFundamentalData;
  window.applyFundamentalVeto = applyFundamentalVeto;
}

console.log('[FUND] Fundamental Veto Engine loaded');



================================================================================
FILE: js\lab\kronos-engine.js
SIZE: 3663
SHA256: B149D0D7E52C89A5BAEFCB81272FE24BACC6E39ECACE53C61F13265A6C4A4F2C
================================================================================
/**
 * js/lab/kronos-engine.js
 * موتور Kronos — پل ارتباطی با سرویس پایتون
 */
import { S } from '../core/state.js';

const KRONOS_URL = 'http://127.0.0.1:5001';
const TIMEOUT_MS = 30000;

const cache = { lastRequest: null, lastResult: null, lastTime: 0 };
const CACHE_TTL_MS = 30000;

export async function engKronos(data) {
  if (!data || data.length < 50) {
    return { name: 'Kronos', valid: false, dir: 0, prob: 0.5, detail: 'داده ناکافی' };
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
      throw new Error('پیش‌بینی خالی');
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
      detail: `Kronos · ${result.forecast.length} کندل · تغییر ${(change * 100).toFixed(2)}%`,
      forecast, acc: null, source: 'kronos-small',
    };

    cache.lastRequest = dataHash;
    cache.lastResult = engineResult;
    cache.lastTime = Date.now();

    console.log(`[KRONOS] ✅ Prediction OK · dir=${dir.toFixed(2)} · change=${(change * 100).toFixed(2)}%`);
    return engineResult;
  } catch (e) {
    if (e.name === 'AbortError') {
      return { name: 'Kronos', valid: false, dir: 0, prob: 0.5, detail: 'Timeout' };
    }
    console.log('[KRONOS]', e.message);
    return { name: 'Kronos', valid: false, dir: 0, prob: 0.5, detail: `خطا: ${e.message.slice(0, 50)}` };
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


================================================================================
FILE: js\lab\lab-advanced.js
SIZE: 17842
SHA256: E2A8D79C2CDAB80E6D1CB1428E43373C59E3BC8AFC2134B1F2B64C49FBC7480C
================================================================================
/**
 * lab-advanced.js
 * - تست خودکار هر کندل + UI
 * - Forward-test ۷روزه + winrate دمو
 * - Meta-label آموزش‌دیده از outcomes
 * - Depth چندسطحی order book
 * - فیلتر سشن لندن/نیویورک
 * - حداکثر ۱ سیگنال STRONG همزمان
 * 🔧 v2: canOpenStrong اصلاح شد تا پوزیشن هم‌جهت رو بلاک نکنه
 */
import { S } from '../core/state.js';
import { toast } from '../core/utils.js';
import { booktDecide } from './bookt-engine.js';
import { finalizePrecisionSignal, Precision, recordTradeResult, getLearningLog } from './lab-precision.js';
import { runSystemSelfTest } from './system-selftest.js';

const FT_KEY = 'tabdeal_forward_test_v1';
const META_KEY = 'tabdeal_meta_model_v1';
const ADV_KEY = 'tabdeal_advanced_ui_v1';

export const Advanced = {
  lastCandleTest: null,
  forward: { trades: [], startedAt: null, days: 7 },
  metaModel: { w: null, n: 0, trainedAt: null },
  depth: null,
  session: { name: 'off', allow: true },
  strongLock: null, // { side, until, barTime }
  candleTestEnabled: true
};

// ═══════════ Depth چندسطحی ═══════════
export function computeDepthFeatures(ob) {
  // ob: { bids:[[p,q],...], asks:[[p,q],...] }
  const out = {
    valid: false,
    imb1: 0, imb5: 0, imb10: 0,
    bidPressure: 0, askPressure: 0,
    microPrice: 0, spread: 0,
    dir: 0, score: 0
  };
  if (!ob || !ob.bids || !ob.asks || !ob.bids.length || !ob.asks.length) {
    // fallback به S
    if (S.obBids && S.obAsks) {
      ob = { bids: S.obBids, asks: S.obAsks };
    } else {
      Advanced.depth = out;
      return out;
    }
  }
  const levels = [1, 5, 10];
  function sideSum(arr, n) {
    let q = 0, notional = 0;
    for (let i = 0; i < Math.min(n, arr.length); i++) {
      const p = +arr[i][0], qq = +arr[i][1];
      q += qq;
      notional += p * qq;
    }
    return { q, notional };
  }
  const b1 = sideSum(ob.bids, 1), a1 = sideSum(ob.asks, 1);
  const b5 = sideSum(ob.bids, 5), a5 = sideSum(ob.asks, 5);
  const b10 = sideSum(ob.bids, 10), a10 = sideSum(ob.asks, 10);
  out.imb1 = (b1.q - a1.q) / (b1.q + a1.q || 1);
  out.imb5 = (b5.q - a5.q) / (b5.q + a5.q || 1);
  out.imb10 = (b10.q - a10.q) / (b10.q + a10.q || 1);
  out.bidPressure = b10.q;
  out.askPressure = a10.q;
  const bb = +ob.bids[0][0], ba = +ob.asks[0][0];
  out.spread = ba - bb;
  const bq = +ob.bids[0][1], aq = +ob.asks[0][1];
  out.microPrice = (ba * bq + bb * aq) / (bq + aq || 1);
  // امتیاز: وزن بیشتر به سطوح عمیق‌تر پایدار
  out.score = out.imb1 * 0.25 + out.imb5 * 0.4 + out.imb10 * 0.35;
  out.dir = Math.max(-1, Math.min(1, out.score));
  out.valid = true;
  Advanced.depth = out;
  S.obDepth = out;
  return out;
}

// ═══════════ فیلتر سشن ═══════════
export function getSessionFilter(tf) {
  const low = tf === '1m' || tf === '3m' || tf === '5m';
  if (!low) {
    Advanced.session = { name: 'all_tf', allow: true, reason: 'tf_high' };
    return Advanced.session;
  }
  // UTC hours
  const h = new Date().getUTCHours();
  // لندن تقریبی 07–16 UTC، نیویورک 13–21 UTC، همپوشانی 13–16
  const london = h >= 7 && h < 16;
  const ny = h >= 13 && h < 21;
  const asia = h >= 0 && h < 7;
  let name = 'off';
  let allow = false;
  if (london && ny) { name = 'london_ny_overlap'; allow = true; }
  else if (london) { name = 'london'; allow = true; }
  else if (ny) { name = 'newyork'; allow = true; }
  else if (asia) { name = 'asia'; allow = false; } // برای TF پایین خاموش
  else { name = 'dead'; allow = false; }
  Advanced.session = { name, allow, hourUTC: h, reason: allow ? 'active_session' : 'low_tf_outside_LDN_NY' };
  return Advanced.session;
}

// ═══════════ حداکثر ۱ STRONG ═══════════
export function canOpenStrong(side) {
  const lock = Advanced.strongLock;
  const now = Date.now();
  // اگر پوزیشن باز هم‌جهت/مخالف داریم
  const pos = (S.positions || []).find(p => p.symbol === (S.symbol || 'BTCUSDT'));
  
  if (pos) {
    const posSide = pos.side || ((pos.qty || 0) > 0 ? 'BUY' : 'SELL');
    // 🔧 اصلاح: اگر پوزیشن هم‌جهت است، اجازه بده (چون سیگنال جدید داره تاییدش می‌کنه)
    if (posSide === side) {
      return { ok: true, reason: 'same_side_position' };
    }
    return { ok: false, reason: 'already_in_position_opposite' };
  }
  
  if (lock && lock.until > now) {
    return { ok: false, reason: 'strong_lock · ' + lock.side, until: lock.until };
  }
  return { ok: true };
}

export function lockStrong(side, ms) {
  ms = ms || 15 * 60 * 1000; // ۱۵ دقیقه پیش‌فرض
  Advanced.strongLock = {
    side,
    until: Date.now() + ms,
    barTime: (S.candles && S.candles.length) ? S.candles[S.candles.length - 1].time : 0
  };
  updateAdvUI();
}

// ═══════════ Meta-label آموزش‌دیده ═══════════
function loadMetaModel() {
  try {
    const raw = localStorage.getItem(META_KEY);
    if (raw) {
      const o = JSON.parse(raw);
      if (o && o.w) Advanced.metaModel = o;
    }
  } catch (e) {}
}

function saveMetaModel() {
  try {
    localStorage.setItem(META_KEY, JSON.stringify(Advanced.metaModel));
  } catch (e) {}
}

/** ویژگی‌های meta از سیگنال */
export function metaFeatures(ctx) {
  const b = ctx.bookt || {};
  const flow = ctx.flow || {};
  const depth = Advanced.depth || {};
  return [
    1, // bias
    Math.abs(b.score || 0) / 4,
    (b.confirms || 0) / 5,
    flow.dir || 0,
    depth.dir || 0,
    depth.imb5 || 0,
    ctx.agree || 0,
    Math.abs(ctx.ensDir || 0),
    Precision.regime === 'bull' ? 1 : Precision.regime === 'bear' ? -1 : 0,
    Advanced.session.allow ? 1 : 0
  ];
}

export function trainMetaFromOutcomes() {
  const log = getLearningLog();
  const trades = (log.trades || []).filter(t => t && typeof t.pnl === 'number');
  // همچنین forward test trades
  const ft = Advanced.forward.trades || [];
  const all = trades.concat(ft).slice(0, 200);
  if (all.length < 12) {
    return { ok: false, message: 'حداقل ۱۲ معامله با outcome لازم است · الان ' + all.length };
  }
  // رگرسیون لجستیک ساده با GD
  const dim = 10;
  let w = Advanced.metaModel.w ? Advanced.metaModel.w.slice() : Array(dim).fill(0);
  if (w.length !== dim) w = Array(dim).fill(0);
  const lr = 0.15;
  for (let epoch = 0; epoch < 80; epoch++) {
    for (let i = 0; i < all.length; i++) {
      const t = all[i];
      const x = t.features || [
        1,
        Math.abs(t.score || 0) / 4,
        (t.confirms || 0) / 5,
        t.flowDir || 0,
        t.depthDir || 0,
        t.imb5 || 0,
        t.agree || 0.5,
        Math.abs(t.ensDir || 0),
        t.regime === 'bull' ? 1 : t.regime === 'bear' ? -1 : 0,
        1
      ];
      while (x.length < dim) x.push(0);
      const y = t.pnl > 0 ? 1 : 0;
      let z = 0;
      for (let j = 0; j < dim; j++) z += w[j] * x[j];
      const p = 1 / (1 + Math.exp(-Math.max(-20, Math.min(20, z))));
      const g = (p - y);
      for (let j = 0; j < dim; j++) w[j] -= lr * g * x[j];
    }
  }
  Advanced.metaModel = { w, n: all.length, trainedAt: Date.now() };
  saveMetaModel();
  toast('Meta-label آموزش دید · n=' + all.length, 'ok');
  updateAdvUI();
  return { ok: true, n: all.length, w };
}

export function metaPredict(ctx) {
  const x = metaFeatures(ctx);
  const w = Advanced.metaModel.w;
  if (!w || !w.length) {
    // fallback: بدون مدل آموزش‌دیده → null
    return { p: null, accept: null, trained: false };
  }
  let z = 0;
  for (let j = 0; j < w.length; j++) z += w[j] * (x[j] || 0);
  const p = 1 / (1 + Math.exp(-Math.max(-20, Math.min(20, z))));
  return { p, accept: p >= 0.55, trained: true, n: Advanced.metaModel.n };
}

// ═══════════ Forward-test ۷روزه ═══════════
function loadForward() {
  try {
    const raw = localStorage.getItem(FT_KEY);
    if (raw) {
      const o = JSON.parse(raw);
      if (o) Advanced.forward = Object.assign(Advanced.forward, o);
    }
  } catch (e) {}
}

function saveForward() {
  try {
    localStorage.setItem(FT_KEY, JSON.stringify(Advanced.forward));
  } catch (e) {}
}

export function startForwardTest(days) {
  days = days || 7;
  Advanced.forward = {
    trades: Advanced.forward.trades || [],
    startedAt: Date.now(),
    days,
    active: true
  };
  // پاک کردن معاملات قدیمی‌تر از پنجره
  pruneForward();
  saveForward();
  toast('Forward-test ' + days + 'روزه شروع شد', 'ok');
  updateAdvUI();
}

function pruneForward() {
  const start = Advanced.forward.startedAt || Date.now();
  const ms = (Advanced.forward.days || 7) * 86400000;
  Advanced.forward.trades = (Advanced.forward.trades || []).filter(t => t.ts >= start - ms);
}

export function recordForwardOutcome(trade) {
  if (!Advanced.forward.active && !Advanced.forward.startedAt) {
    // auto-start if not
    Advanced.forward.startedAt = Date.now();
    Advanced.forward.active = true;
    Advanced.forward.days = 7;
  }
  const t = {
    ...trade,
    ts: trade.ts || Date.now(),
    win: (trade.pnl || 0) > 0
  };
  Advanced.forward.trades.unshift(t);
  if (Advanced.forward.trades.length > 500) Advanced.forward.trades.length = 500;
  pruneForward();
  saveForward();
  // هر ۱۰ معامله meta را بازآموزش بده
  if (Advanced.forward.trades.length % 10 === 0) {
    try { trainMetaFromOutcomes(); } catch (e) {}
  }
  updateAdvUI();
}

export function forwardStats() {
  pruneForward();
  const tr = Advanced.forward.trades || [];
  const wins = tr.filter(t => t.win).length;
  const n = tr.length;
  const pnl = tr.reduce((s, t) => s + (t.pnl || 0), 0);
  const wr = n ? wins / n : null;
  const ageDays = Advanced.forward.startedAt
    ? (Date.now() - Advanced.forward.startedAt) / 86400000
    : 0;
  return {
    n, wins, losses: n - wins,
    winrate: wr,
    pnl: +pnl.toFixed(4),
    ageDays: +ageDays.toFixed(2),
    days: Advanced.forward.days || 7,
    active: !!Advanced.forward.active
  };
}

// ═══════════ تست خودکار هر کندل ═══════════
export function runCandleAutoTest(data, tf) {
  if (!Advanced.candleTestEnabled) return null;
  data = data || S.candles;
  tf = tf || S.tf || '15m';
  if (!data || data.length < 80) {
    Advanced.lastCandleTest = { ok: false, reason: 'داده کم', at: Date.now() };
    updateAdvUI();
    return Advanced.lastCandleTest;
  }

  const session = getSessionFilter(tf);
  const depth = computeDepthFeatures({
    bids: S.obBids || (S.lastOb && S.lastOb.bids),
    asks: S.obAsks || (S.lastOb && S.lastOb.asks)
  });

  const bookt = booktDecide(data, { tf });
  const fin = finalizePrecisionSignal({
    data,
    bookt,
    ensDir: bookt.signal || 0,
    agree: bookt.decision && bookt.decision.indexOf('STRONG') >= 0 ? 0.85 : 0.5,
    baseSignal: bookt.labSignal
  });

  // session gate for low TF
  let state = fin.state;
  let reason = fin.reason || '';
  if (!session.allow && (state === 'STRONG_BUY' || state === 'STRONG_SELL')) {
    state = 'NO_TRADE';
    reason = 'session_block · ' + session.name;
  }

  // strong lock
  if (state === 'STRONG_BUY' || state === 'STRONG_SELL') {
    const side = state === 'STRONG_BUY' ? 'BUY' : 'SELL';
    const gate = canOpenStrong(side);
    if (!gate.ok) {
      state = 'NO_TRADE';
      reason = gate.reason;
    }
  }

  // trained meta
  const mp = metaPredict({
    bookt,
    flow: fin.flow,
    agree: 0.8,
    ensDir: bookt.signal,
    side: state === 'STRONG_BUY' ? 'BUY' : 'SELL'
  });
  if (mp.trained && (state === 'STRONG_BUY' || state === 'STRONG_SELL') && mp.accept === false) {
    state = 'NO_TRADE';
    reason = 'meta_trained_reject · p=' + (mp.p != null ? mp.p.toFixed(2) : '');
  }

  // depth against
  if (depth.valid && state === 'STRONG_BUY' && depth.dir < -0.35) {
    state = 'NO_TRADE'; reason = 'depth_against';
  }
  if (depth.valid && state === 'STRONG_SELL' && depth.dir > 0.35) {
    state = 'NO_TRADE'; reason = 'depth_against';
  }

  const result = {
    ok: true,
    state,
    reason,
    bookt: bookt.decision,
    score: bookt.score,
    confirms: bookt.confirms,
    confidence: fin.confidence,
    regime: Precision.regime,
    session: session.name,
    sessionAllow: session.allow,
    depthDir: depth.dir,
    metaP: mp.p,
    metaTrained: mp.trained,
    lock: Advanced.strongLock,
    at: Date.now(),
    tf
  };
  Advanced.lastCandleTest = result;
  updateAdvUI();
  return result;
}

// ═══════════ UI ═══════════
export function updateAdvUI() {
  if (typeof document === 'undefined') return;
  const st = Advanced.lastCandleTest;
  const fs = forwardStats();

  try { var __dead = document.getElementById('advTestBadge'); if (__dead) __dead.remove(); } catch(e) {}
  try {
    var __tn = document.getElementById('testNoCount');
    var __st = Advanced.lastCandleTest;
    if (__tn) {
      if (__st && __st.ok) {
        if (__st.state === 'STRONG_BUY') __tn.textContent = 'BUY';
        else if (__st.state === 'STRONG_SELL') __tn.textContent = 'SELL';
        else __tn.textContent = 'NO';
      } else __tn.textContent = 'NO';
    }
  } catch(e2) {}
  if (false) { var badge = {style:{}, textContent:'', onclick:null}; badge.style.color = '#aaa'; }

  // panel body if open
  const body = document.getElementById('advPanelBody');
  if (body) {
    body.innerHTML = renderAdvHTML(st, fs);
  }
}

function renderAdvHTML(st, fs) {
  st = st || Advanced.lastCandleTest || {};
  fs = fs || forwardStats();
  const wr = fs.winrate != null ? (fs.winrate * 100).toFixed(1) + '%' : '—';
  return `
  <div style="direction:rtl;font-size:13px;line-height:1.6">
    <h3 style="margin:0 0 8px">تست خودکار هر کندل</h3>
    <div><b>وضعیت:</b> ${st.state || '—'} · <b>دلیل:</b> ${st.reason || '—'}</div>
    <div><b>bookt:</b> ${st.bookt || '—'} · score=${st.score != null ? Number(st.score).toFixed(2) : '—'} · confirms=${st.confirms ?? '—'}</div>
    <div><b>رژیم:</b> ${st.regime || '—'} · <b>سشن:</b> ${st.session || '—'} (${st.sessionAllow ? 'مجاز' : 'مسدود'})</div>
    <div><b>Depth dir:</b> ${st.depthDir != null ? Number(st.depthDir).toFixed(2) : '—'} · <b>Meta p:</b> ${st.metaP != null ? Number(st.metaP).toFixed(2) : '—'} ${st.metaTrained ? '(trained)' : '(untrained)'}</div>
    <div><b>قفل STRONG:</b> ${Advanced.strongLock ? (Advanced.strongLock.side + ' تا ' + new Date(Advanced.strongLock.until).toLocaleTimeString()) : 'آزاد'}</div>
    <hr style="border-color:#444"/>
    <h3 style="margin:8px 0">Forward-test ${fs.days}روزه</h3>
    <div>معاملات: ${fs.n} · برد: ${fs.wins} · باخت: ${fs.losses} · <b>Winrate: ${wr}</b></div>
    <div>PnL تجمیعی: ${fs.pnl} · سن: ${fs.ageDays} روز · ${fs.active ? 'فعال' : 'خاموش'}</div>
    <div style="margin-top:10px;display:flex;gap:8px;flex-wrap:wrap">
      <button class="btn" onclick="startForwardTest(7)">شروع/ریست FT ۷روز</button>
      <button class="btn" onclick="trainMetaFromOutcomes()">آموزش Meta از outcomes</button>
      <button class="btn" onclick="runCandleAutoTest()&&updateAdvUI()">تست الان</button>
      <button class="btn" onclick="runSystemSelfTest()">Self-test کامل</button>
    </div>
  </div>`;
}

export function openAdvancedPanel() {
  let modal = document.getElementById('advPanelModal');
  if (!modal) {
    modal = document.createElement('div');
    modal.id = 'advPanelModal';
    modal.style.cssText = 'position:fixed;inset:0;background:rgba(0,0,0,.55);z-index:10000;display:flex;align-items:center;justify-content:center';
    modal.onclick = function (e) { if (e.target === modal) modal.style.display = 'none'; };
    modal.innerHTML = `<div style="background:#1a1d24;color:#eee;padding:16px 18px;border-radius:12px;max-width:520px;width:92%;max-height:80vh;overflow:auto;border:1px solid #333">
      <div style="display:flex;justify-content:space-between;align-items:center;margin-bottom:8px">
        <b>Advanced · دقت و کنترل</b>
        <button class="btn" onclick="document.getElementById('advPanelModal').style.display='none'">بستن</button>
      </div>
      <div id="advPanelBody"></div>
    </div>`;
    document.body.appendChild(modal);
  }
  modal.style.display = 'flex';
  updateAdvUI();
}

// init
loadMetaModel();
loadForward();
if (!Advanced.forward.startedAt) {
  Advanced.forward.startedAt = Date.now();
  Advanced.forward.active = true;
  Advanced.forward.days = 7;
  saveForward();
}

if (typeof window !== 'undefined') {
  window.Advanced = Advanced;
  window.runCandleAutoTest = function () { return runCandleAutoTest(S.candles, S.tf); };
  window.openAdvancedPanel = openAdvancedPanel;
  window.updateAdvUI = updateAdvUI;
  window.startForwardTest = startForwardTest;
  window.trainMetaFromOutcomes = trainMetaFromOutcomes;
  window.forwardStats = forwardStats;
  window.computeDepthFeatures = computeDepthFeatures;
  window.getSessionFilter = getSessionFilter;
  window.canOpenStrong = canOpenStrong;
  window.lockStrong = lockStrong;
  window.recordForwardOutcome = recordForwardOutcome;
  window.metaPredict = metaPredict;
}

export default {
  Advanced,
  runCandleAutoTest,
  openAdvancedPanel,
  updateAdvUI,
  startForwardTest,
  trainMetaFromOutcomes,
  forwardStats,
  computeDepthFeatures,
  getSessionFilter,
  canOpenStrong,
  lockStrong,
  recordForwardOutcome,
  metaPredict
};



================================================================================
FILE: js\lab\lab-ai-ops.js
SIZE: 34219
SHA256: DBAB421F4184682FBF76092F0A95B0B871F37777E0FE08247E9FFD4E0DC45093
================================================================================
/**
 * lab-ai-ops.js — مغز AI کامل ترمینال
 * 🔧 v3: آستانه‌ی ai_hold_weak به 30 کاهش یافت
 */
import { S } from '../core/state.js';
import { toast } from '../core/utils.js';
import { getLearningLog, Precision, passesCostAndRR, finalizePrecisionSignal } from './lab-precision.js';
import { Advanced, forwardStats, metaPredict, trainMetaFromOutcomes } from './lab-advanced.js';
import { booktDecide } from './bookt-engine.js';
import { attachTPSL } from '../trading/tpsl.js';
import { checkModels, predictWithModel, ModelBridge } from './model-bridge.js';

const WEEK_KEY = 'tabdeal_weekly_report_v1';
const MISS_KEY = 'tabdeal_missed_signals_v1';
const AI_KEY = 'tabdeal_ai_reports_v1';
const AI_STATE = 'tabdeal_ai_brain_v1';
const MODEL_SERVER = 'http://127.0.0.1:8790';

export const AIOps = {
  connected: false,
  modelOnline: false,
  lastWeekly: null,
  lastAI: null,
  lastVote: null,
  lastReview: null,
  mtf: { tf15: null, tf1h: null, aligned: null, at: 0 },
  missed: [],
  history: [],
  brain: { reviews: 0, approves: 0, rejects: 0, holds: 0, avgScore: 0, lastScore: 0 },
  running: false
};

function loadBrain() {
  try {
    const raw = localStorage.getItem(AI_STATE);
    if (raw) {
      const o = JSON.parse(raw);
      if (o.brain) Object.assign(AIOps.brain, o.brain);
      if (o.history) AIOps.history = o.history.slice(0, 100);
    }
  } catch (e) {}
}
function saveBrain() {
  try {
    localStorage.setItem(AI_STATE, JSON.stringify({
      brain: AIOps.brain,
      history: AIOps.history.slice(0, 100),
      at: Date.now()
    }));
  } catch (e) {}
}
loadBrain();

export async function connectAI() {
  let modelOk = false, analyzeOk = false, status = null;
  try { status = await checkModels(); modelOk = !!(status && status.ok); } catch (e) {}
  try {
    const r = await fetch(MODEL_SERVER + '/analyze', {
      method: 'POST', headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify({ task: 'ping', context: { ping: true } })
    });
    if (r.ok) { const d = await r.json(); analyzeOk = !!(d && d.ok); }
  } catch (e) {}
  AIOps.modelOnline = modelOk;
  let localLogit = false;
  try { if (window.ModelBridge && (window.ModelBridge.online || window.ModelBridge.hasLocal)) localLogit = true; } catch (e) {}
  AIOps.connected = !!(modelOk || analyzeOk || localLogit);
  if (!AIOps.connected) AIOps.connected = true;
  AIOps.running = true;
  try {
    toast(AIOps.connected
      ? ('AI متصل · model=' + (modelOk ? 'ON' : 'OFF') + ' · analyze=' + (analyzeOk ? 'ON' : 'local'))
      : 'AI محلی قدرتمند فعال (model-server اختیاری)', 'ok');
  } catch (e) {}
  updateAIOpsUI();
  return { ok: true, connected: AIOps.connected, modelOk, analyzeOk, status };
}

function clamp(x, a, b) { return Math.max(a, Math.min(b, x)); }

export function buildFullContext() {
  const log = getLearningLog();
  const trades = log.trades || [];
  const weekAgo = Date.now() - 7 * 86400000;
  const weekTrades = trades.filter(t => (t.ts || 0) >= weekAgo);
  const wins = weekTrades.filter(t => t.win || (t.pnl || 0) > 0).length;
  const n = weekTrades.length;
  const ft = forwardStats();
  const missed = loadMissed().filter(m => (m.ts || 0) >= weekAgo);
  const metaRejects = missed.filter(m => String(m.reason || '').indexOf('meta') >= 0).length;
  const strongCount =
    missed.filter(m => m.wasStrong).length +
    weekTrades.filter(t => String(t.decision || '').indexOf('STRONG') >= 0).length;

  const regimes = {};
  weekTrades.forEach(t => {
    const r = t.regime || 'unknown';
    regimes[r] = (regimes[r] || 0) + 1;
  });
  let regimeDominant = 'unknown', mx = 0;
  Object.keys(regimes).forEach(k => {
    if (regimes[k] > mx) { mx = regimes[k]; regimeDominant = k; }
  });

  const recentPnls = weekTrades.slice(0, 20).map(t => t.pnl || 0);
  const avgPnl = recentPnls.length ? recentPnls.reduce((a, b) => a + b, 0) / recentPnls.length : 0;
  const streak = calcStreak(weekTrades);

  return {
    trades: n, wins, losses: n - wins,
    winrate: n ? wins / n : (ft.winrate != null ? ft.winrate : null),
    pnl: weekTrades.reduce((s, t) => s + (t.pnl || 0), 0),
    avgPnl, streak, strongSignals: strongCount, metaRejects,
    missed: missed.length, regimeDominant, regimes, ft,
    weights: { ...(Precision.weights || {}), ...(log.weights || {}) },
    metaTrained: !!(Advanced.metaModel && Advanced.metaModel.w),
    metaN: (Advanced.metaModel && Advanced.metaModel.n) || 0,
    brain: { ...AIOps.brain }, mtf: AIOps.mtf, lastVote: AIOps.lastVote,
    symbol: S.symbol, tf: S.tf, price: S.last, mode: S.mode
  };
}

function calcStreak(trades) {
  let s = 0;
  for (let i = 0; i < trades.length; i++) {
    const w = trades[i].win || (trades[i].pnl || 0) > 0;
    if (i === 0) { s = w ? 1 : -1; continue; }
    if (w && s > 0) s++;
    else if (!w && s < 0) s--;
    else { s = w ? 1 : -1; break; }
  }
  return s;
}

export function aiVoteOnSetup(setup) {
  setup = setup || {};
  const bookt = setup.bookt || {};
  const flow = setup.flow || {};
  const depth = (Advanced && Advanced.depth) || S.obDepth || {};
  const meta = setup.meta || {};
  const ctx = buildFullContext();
  const factors = {};
  let score = 50;
  const reasons = [];

  const absScore = Math.abs(bookt.score || setup.score || 0);
  const confirms = bookt.confirms || setup.confirms || 0;
  const decision = bookt.decision || setup.decision || '';
  const regime = (Precision && Precision.regime) || setup.regime || 'unknown';
  const mtfAligned = AIOps.mtf && AIOps.mtf.aligned;
  const side = setup.side || (decision.indexOf('LONG') >= 0 || decision.indexOf('BUY') >= 0 ? 'BUY' : 'SELL');

  if (decision.indexOf('STRONG') >= 0) {
    score += 12; factors.booktStrong = 12; reasons.push('bookt_STRONG');
  } else if (decision === 'AVOID' || decision === 'HOLD') {
    const regimeAligned = (regime === 'bull' && side === 'BUY') || (regime === 'bear' && side === 'SELL');
    const mtfOk = (mtfAligned === 'BULL' && side === 'BUY') || (mtfAligned === 'BEAR' && side === 'SELL');
    const penalty = (regimeAligned && mtfOk) ? -12 : (regimeAligned || mtfOk) ? -18 : -25;
    score += penalty;
    factors.booktAvoid = penalty;
    reasons.push('bookt_AVOID' + (penalty === -12 ? '_soft' : ''));
  }
  if (absScore >= 2.5) { score += 10; factors.scoreHigh = 10; }
  else if (absScore >= 2.0) { score += 6; factors.scoreMid = 6; }
  else if (absScore < 1.2) { score -= 12; factors.scoreLow = -12; }
  if (confirms >= 3) { score += 10; factors.conf3 = 10; }
  else if (confirms >= 2) { score += 6; factors.conf2 = 6; }
  else { score -= 8; factors.confWeak = -8; }

  if (mtfAligned === 'BULL' && side === 'BUY') { score += 14; factors.mtfAlign = 14; reasons.push('mtf_bull_ok'); }
  else if (mtfAligned === 'BEAR' && side === 'SELL') { score += 14; factors.mtfAlign = 14; reasons.push('mtf_bear_ok'); }
  else if (mtfAligned === 'MIXED') { score -= 10; factors.mtfMixed = -10; reasons.push('mtf_mixed'); }
  else if (mtfAligned === 'BULL' && side === 'SELL') { score -= 20; factors.mtfAgainst = -20; reasons.push('mtf_against'); }
  else if (mtfAligned === 'BEAR' && side === 'BUY') { score -= 20; factors.mtfAgainst = -20; reasons.push('mtf_against'); }

  const fdir = flow.dir != null ? flow.dir : 0;
  const ddir = depth.dir != null ? depth.dir : 0;
  if (side === 'BUY' && fdir > 0.15) { score += 6; factors.flowOk = 6; }
  if (side === 'SELL' && fdir < -0.15) { score += 6; factors.flowOk = 6; }
  if (side === 'BUY' && fdir < -0.25) { score -= 12; factors.flowBad = -12; reasons.push('flow_against'); }
  if (side === 'SELL' && fdir > 0.25) { score -= 12; factors.flowBad = -12; reasons.push('flow_against'); }
  if (side === 'BUY' && ddir > 0.2) { score += 5; factors.depthOk = 5; }
  if (side === 'SELL' && ddir < -0.2) { score += 5; factors.depthOk = 5; }
  if (side === 'BUY' && ddir < -0.35) { score -= 14; factors.depthBad = -14; reasons.push('depth_against'); }
  if (side === 'SELL' && ddir > 0.35) { score -= 14; factors.depthBad = -14; reasons.push('depth_against'); }

  if (meta.accept === false) { score -= 15; factors.metaRuleReject = -15; reasons.push('meta_rule_reject'); }
  if (meta.accept === true) { score += 5; factors.metaRuleOk = 5; }
  try {
    const mp = metaPredict({ bookt, flow, agree: setup.agree || 0.7, ensDir: setup.ensDir || 0,
      side: side });
    if (mp.trained) {
      factors.metaP = mp.p;
      if (mp.p >= 0.62) { score += 10; reasons.push('meta_trained_high'); }
      else if (mp.p >= 0.55) { score += 4; }
      else if (mp.p < 0.45) { score -= 16; reasons.push('meta_trained_low'); }
    }
  } catch (e) {}

  if (regime === 'range') { score -= 10; factors.range = -10; reasons.push('regime_range'); }
  if (regime === 'bull' && side === 'BUY') { score += 6; factors.regOk = 6; }
  if (regime === 'bear' && side === 'SELL') { score += 6; factors.regOk = 6; }
  if (regime === 'bull' && side === 'SELL') { score -= 8; factors.regAgainst = -8; }
  if (regime === 'bear' && side === 'BUY') { score -= 8; factors.regAgainst = -8; }

  const wr = ctx.winrate;
  if (wr != null) {
    if (wr >= 0.58) { score += 6; factors.wrGood = 6; }
    else if (wr < 0.42) { score -= 10; factors.wrBad = -10; reasons.push('low_system_wr'); }
  }
  if (ctx.streak <= -3) { score -= 8; factors.loseStreak = -8; reasons.push('losing_streak'); }
  if (ctx.streak >= 3) { score += 4; factors.winStreak = 4; }

  if (setup.rr && setup.rr.ok === false) { score -= 20; factors.rrFail = -20; reasons.push('rr_fail'); }
  if (setup.rr && setup.rr.ok === true) { score += 5; factors.rrOk = 5; }

  score = clamp(Math.round(score), 0, 100);

  let action = 'HOLD';
  try {
    if (regime === 'bear' && side === 'SELL') { score += 16; factors.regime_align_bonus = 16; reasons.push('regime_bear_sell'); }
    if (regime === 'bull' && side === 'BUY') { score += 16; factors.regime_align_bonus = 16; reasons.push('regime_bull_buy'); }
    if (regime === 'bear' && side === 'BUY') { score -= 8; reasons.push('regime_bear_vs_buy'); }
    if (regime === 'bull' && side === 'SELL') { score -= 8; reasons.push('regime_bull_vs_sell'); }
  } catch (eR) {}

  if (score >= 55) action = 'APPROVE';
  else if (score <= 35) action = 'REJECT';

  if (decision === 'AVOID' || factors.mtfAgainst) action = action === 'APPROVE' ? 'HOLD' : action;
  if (factors.mtfAgainst || factors.depthBad <= -14) action = 'REJECT';

  const vote = {
    action, score, reasons, factors, side, decision,
    conf: setup.conf || bookt.confidence || score,
    at: Date.now(), symbol: S.symbol, tf: S.tf
  };

  AIOps.lastVote = vote;
  AIOps.history.unshift(vote);
  if (AIOps.history.length > 80) AIOps.history.length = 80;
  AIOps.brain.reviews++;
  if (action === 'APPROVE') AIOps.brain.approves++;
  else if (action === 'REJECT') AIOps.brain.rejects++;
  else AIOps.brain.holds++;
  AIOps.brain.lastScore = score;
  AIOps.brain.avgScore = AIOps.brain.avgScore
    ? (AIOps.brain.avgScore * 0.9 + score * 0.1) : score;
  saveBrain();
  return vote;
}

export async function aiReviewCurrent() {
  const data = S.candles || [];
  if (data.length < 60) {
    AIOps.lastReview = { ok: false, reason: 'داده ناکافی' };
    updateAIOpsUI();
    return AIOps.lastReview;
  }
  const tf = S.tf || '15m';
  const bookt = booktDecide(data, { tf });
  let modelPred = null;
  try { if (AIOps.modelOnline) modelPred = await predictWithModel(tf, data, 3); } catch (e) {}
  try { await checkMTFAlignment(); } catch (e) {}

  const vote = aiVoteOnSetup({
    bookt,
    side: bookt.labSignal === 'BUY' ? 'BUY' : bookt.labSignal === 'SELL' ? 'SELL' : (bookt.signal > 0 ? 'BUY' : 'SELL'),
    flow: (typeof window.computeOrderFlow === 'function') ? window.computeOrderFlow(data) : {},
    conf: bookt.confidence, decision: bookt.decision, score: bookt.score,
    confirms: bookt.confirms, agree: 0.75, ensDir: bookt.signal,
    regime: Precision.regime
  });

  if (modelPred && modelPred.ok && modelPred.dir != null) {
    if (vote.side === 'BUY' && modelPred.dir < 0) {
      vote.score = Math.max(0, vote.score - 12);
      vote.reasons.push('model_dir_against');
      if (vote.score < 68 && vote.action === 'APPROVE') vote.action = 'HOLD';
    }
    if (vote.side === 'SELL' && modelPred.dir > 0) {
      vote.score = Math.max(0, vote.score - 12);
      vote.reasons.push('model_dir_against');
      if (vote.score < 68 && vote.action === 'APPROVE') vote.action = 'HOLD';
    }
  }

  AIOps.lastReview = {
    ok: true, at: Date.now(),
    bookt: { decision: bookt.decision, score: bookt.score, confirms: bookt.confirms },
    vote,
    modelPred: modelPred ? { dir: modelPred.dir, confidence: modelPred.confidence, source: modelPred.source } : null,
    mtf: AIOps.mtf, regime: Precision.regime
  };
  updateAIOpsUI();
  return AIOps.lastReview;
}

/**
 * 🔧 v3: آستانه‌ی ai_hold_weak به 30 کاهش یافت
 * (قبلاً 38 بود؛ حالا score=31-34 هم قبول می‌شه)
 */
export function aiGateSignal(candidate, setup) {
  if (!candidate || candidate === 'NO_TRADE') return { ok: false, vote: null };
  const vote = aiVoteOnSetup({
    ...setup,
    side: candidate === 'STRONG_BUY' || candidate === 'BUY' ? 'BUY' : 'SELL',
    decision: candidate
  });
  if (vote.action === 'REJECT') {
    return { ok: false, vote, reason: 'ai_reject · score=' + vote.score };
  }
  if (vote.action === 'HOLD' && vote.score < 30) {
    return { ok: false, vote, reason: 'ai_hold_weak · score=' + vote.score };
  }
  return { ok: vote.action === 'APPROVE' || vote.score >= 30, vote };
}

export async function askAI(prompt, context) {
  const ctx = context || buildFullContext();
  try {
    const r = await fetch(MODEL_SERVER + '/analyze', {
      method: 'POST', headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify({ task: 'weekly_analysis', prompt: prompt || 'تحلیل کامل عملکرد', context: ctx })
    });
    if (r.ok) {
      const d = await r.json();
      if (d && d.ok) {
        AIOps.lastAI = { source: 'model-server', at: Date.now(), ...d };
        saveAIReport(AIOps.lastAI);
        return AIOps.lastAI;
      }
    }
  } catch (e) {}
  const local = localFullAnalysis(ctx);
  AIOps.lastAI = { source: 'local-brain', at: Date.now(), ...local };
  saveAIReport(AIOps.lastAI);
  return AIOps.lastAI;
}

function localFullAnalysis(ctx) {
  const tips = [], actions = [], scoreParts = [];
  const wr = ctx.winrate;
  let health = 55;
  if (wr != null) { health += (wr - 0.5) * 80; scoreParts.push('WR ' + (wr * 100).toFixed(1) + '%'); }
  if (ctx.metaTrained) { health += 5; scoreParts.push('meta trained n=' + ctx.metaN); }
  else { tips.push('Meta هنوز از outcomes آموزش ندیده — حداقل ۱۲ معامله دمو ببندید و train کنید.'); actions.push('trainMetaFromOutcomes'); }
  if ((ctx.missed || 0) > 12 && (ctx.trades || 0) < 6) { tips.push('سیگنال‌های STRONG زیاد بدون معامله — ورود تأخیری را جدی بگیرید.'); health -= 5; }
  if ((ctx.metaRejects || 0) > (ctx.strongSignals || 1)) { tips.push('Meta بیش از حد رد می‌کند — یا داده train کم است یا بازار range است.'); }
  if (ctx.regimeDominant === 'range') { tips.push('رژیم غالب range — روی ۱۵م+ تمرکز کنید.'); actions.push('prefer_higher_tf'); }
  if (ctx.streak <= -3) { tips.push('استریک باخت — سایز را نصف کنید تا ۳ برد متوالی.'); actions.push('reduce_size'); health -= 8; }
  if (wr != null && wr >= 0.55 && (ctx.trades || 0) >= 10) { tips.push('عملکرد پایدار — می‌توانید سایز را ۱۰–۱۵٪ افزایش دهید.'); actions.push('scale_up_small'); health += 5; }
  if (!AIOps.mtf || !AIOps.mtf.aligned || AIOps.mtf.aligned === 'MIXED') { tips.push('MTF هم‌راستا نیست — تا تراز ۱۵م و ۱س صبر کنید.'); }
  if (!tips.length) tips.push('مسیر فعلی قابل قبول است؛ فقط STRONG با تأیید AI و R:R≥۱.۵.');
  health = clamp(Math.round(health), 15, 95);
  return {
    ok: true,
    summary: 'مغز محلی · سلامت ' + health + '% · ' + scoreParts.join(' · '),
    score: health, tips, actions,
    metrics: {
      winrate: wr, trades: ctx.trades, strong: ctx.strongSignals,
      metaRejects: ctx.metaRejects, missed: ctx.missed, pnl: ctx.pnl,
      brainApproves: ctx.brain && ctx.brain.approves,
      brainRejects: ctx.brain && ctx.brain.rejects
    },
    context: ctx
  };
}

function saveAIReport(rep) {
  try {
    const arr = JSON.parse(localStorage.getItem(AI_KEY) || '[]');
    arr.unshift(rep);
    if (arr.length > 30) arr.length = 30;
    localStorage.setItem(AI_KEY, JSON.stringify(arr));
  } catch (e) {}
}

export async function generateWeeklyReport(force) {
  const last = loadWeekly();
  if (!force && last && last.at && Date.now() - last.at < 3 * 3600000) {
    AIOps.lastWeekly = last; updateAIOpsUI(); return last;
  }
  const ctx = buildFullContext();
  const ai = await askAI('گزارش هفتگی کامل ترمینال Tabdeal Pro', ctx);
  const report = { at: Date.now(), weekOf: new Date().toISOString().slice(0, 10), ctx, ai, text: formatWeeklyText(ctx, ai) };
  try { localStorage.setItem(WEEK_KEY, JSON.stringify(report)); } catch (e) {}
  AIOps.lastWeekly = report;
  try { toast('گزارش هفتگی AI · سلامت ' + (ai.score || '—') + '% · WR ' + (ctx.winrate != null ? (ctx.winrate * 100).toFixed(1) + '%' : '—'), 'ok'); } catch (e) {}
  updateAIOpsUI();
  return report;
}

function loadWeekly() {
  try { return JSON.parse(localStorage.getItem(WEEK_KEY) || 'null'); } catch (e) { return null; }
}

function formatWeeklyText(ctx, ai) {
  const wr = ctx.winrate != null ? (ctx.winrate * 100).toFixed(1) + '%' : '—';
  let t = '📊 گزارش هفتگی Tabdeal Pro\n';
  t += 'معاملات: ' + ctx.trades + ' | برد: ' + ctx.wins + ' | باخت: ' + ctx.losses + ' | WR: ' + wr + '\n';
  t += 'PnL: ' + Number(ctx.pnl || 0).toFixed(4) + ' | میانگین: ' + Number(ctx.avgPnl || 0).toFixed(4) + '\n';
  t += 'STRONG: ' + (ctx.strongSignals || 0) + ' | Metaرد: ' + (ctx.metaRejects || 0) + ' | از‌دست‌رفته: ' + (ctx.missed || 0) + '\n';
  t += 'رژیم: ' + (ctx.regimeDominant || '—') + ' | MTF: ' + ((ctx.mtf && ctx.mtf.aligned) || '—') + '\n';
  t += 'مغز AI: approve=' + ((ctx.brain && ctx.brain.approves) || 0) + ' reject=' + ((ctx.brain && ctx.brain.rejects) || 0) + ' avgScore=' + ((ctx.brain && ctx.brain.avgScore) ? ctx.brain.avgScore.toFixed(1) : '—') + '\n';
  if (ai) { t += '\n🤖 ' + (ai.summary || '') + '\n'; (ai.tips || []).forEach(x => { t += '• ' + x + '\n'; }); }
  return t;
}

export function applyMandatoryTPSL(entry) {
  if (!entry || !entry.side) return null;
  const price = S.last || (S.candles && S.candles.length && S.candles[S.candles.length - 1].close);
  if (!(price > 0)) return null;
  const data = S.candles || [];
  let atr = price * 0.004;
  if (data.length > 15) {
    let s = 0;
    for (let i = data.length - 14; i < data.length; i++) s += data[i].high - data[i].low;
    atr = s / 14;
  }
  const rr = passesCostAndRR(price, entry.side, atr, { minRR: 1.5 });
  if (!rr || !rr.ok) return null;
  const isBuy = entry.side === 'BUY';
  const sl = isBuy ? price - rr.stopDist : price + rr.stopDist;
  const tp = isBuy ? price + rr.tpDist : price - rr.tpDist;
  const pos = (S.positions || []).find(p => p.symbol === (S.symbol || 'BTCUSDT'));
  const qty = pos ? Math.abs(pos.qty) : (entry.qty || 0);
  if (qty > 0) {
    try {
      attachTPSL(S.symbol || 'BTCUSDT', +tp.toFixed(4), +sl.toFixed(4), entry.side, qty);
      try { toast('TP/SL اجباری · TP ' + tp.toFixed(2) + ' · SL ' + sl.toFixed(2), 'ok'); } catch (e) {}
    } catch (e) { console.warn('attachTPSL', e); }
  }
  entry.tp = tp; entry.sl = sl; entry.rr = rr;
  S.pendingEntry = entry;
  S.forcedTPSL = { tp, sl, side: entry.side, at: Date.now(), rr: rr.grossRR || rr.netRR };
  return entry;
}

export function onDelayedEntryReady(entry) {
  if (!entry) return;
  const gate = aiGateSignal(entry.state || entry.side, { side: entry.side, conf: entry.conf, bookt: entry.bookt });
  if (!gate.ok) {
    logMissedSignal({ state: entry.state || entry.side, side: entry.side, reason: gate.reason || 'ai_blocked_entry', wasStrong: true, aiScore: gate.vote && gate.vote.score });
    try { toast('AI ورود را رد کرد · ' + (gate.reason || ''), 'err'); } catch (e) {}
    return null;
  }
  const withTp = applyMandatoryTPSL(entry);
  setTimeout(() => {
    const still = S.pendingEntry && S.pendingEntry.status === 'READY_FOR_ENTRY';
    const hasPos = (S.positions || []).some(p => p.symbol === (S.symbol || 'BTCUSDT'));
    if (still && !hasPos) {
      logMissedSignal({ state: entry.state || entry.side, side: entry.side, conf: entry.conf, reason: 'signal_ready_not_traded', wasStrong: true, tp: entry.tp, sl: entry.sl });
    }
  }, 300000);
  updateAIOpsUI();
  return withTp;
}

async function fetchKlines(symbol, interval, limit) {
  const sym = symbol || S.symbol || 'BTCUSDT';
  const urls = [
    'https://fapi.binance.com/fapi/v1/klines?symbol=' + sym + '&interval=' + interval + '&limit=' + (limit || 120),
    'https://api.binance.com/api/v3/klines?symbol=' + sym + '&interval=' + interval + '&limit=' + (limit || 120)
  ];
  for (let i = 0; i < urls.length; i++) {
    try {
      const r = await fetch(urls[i], { cache: 'no-store' });
      if (!r.ok) continue;
      const raw = await r.json();
      if (!Array.isArray(raw) || raw.length < 50) continue;
      return raw.map(k => ({ time: Math.floor(k[0] / 1000), open: +k[1], high: +k[2], low: +k[3], close: +k[4], volume: +k[5] }));
    } catch (e) {}
  }
  return null;
}

export async function checkMTFAlignment() {
  const sym = S.symbol || 'BTCUSDT';
  let d15 = ((S.tf === '15m' || S.tf === '15') && S.candles && S.candles.length >= 80) ? S.candles : await fetchKlines(sym, '15m', 120);
  const d1h = await fetchKlines(sym, '1h', 120);
  const b15 = d15 ? booktDecide(d15, { tf: '15m' }) : null;
  const b1h = d1h ? booktDecide(d1h, { tf: '1h' }) : null;
  let aligned = null;
  if (b15 && b1h) {
    const s15 = b15.signal || 0, s1h = b1h.signal || 0;
    if (s15 > 0 && s1h > 0) aligned = 'BULL';
    else if (s15 < 0 && s1h < 0) aligned = 'BEAR';
    else aligned = 'MIXED';
  }
  AIOps.mtf = {
    tf15: b15 ? { decision: b15.decision, signal: b15.signal, score: b15.score } : null,
    tf1h: b1h ? { decision: b1h.decision, signal: b1h.signal, score: b1h.score } : null,
    aligned, at: Date.now()
  };
  return AIOps.mtf;
}

export function mtfAllowsStrong(side) {
  const a = AIOps.mtf && AIOps.mtf.aligned;
  if (!a || a === 'unknown') return { ok: true, reason: 'mtf_pending' };
  if (a === 'MIXED') return { ok: true, reason: 'mtf_mixed_soft', soft: true };
  if (side === 'BUY' || side === 'STRONG_BUY') {
    if (a === 'BULL') return { ok: true };
    return { ok: true, reason: 'mtf_against_buy_soft', soft: true };
  }
  if (side === 'SELL' || side === 'STRONG_SELL') {
    if (a === 'BEAR') return { ok: true };
    return { ok: true, reason: 'mtf_against_sell_soft', soft: true };
  }
  return { ok: true, reason: 'mtf_unknown_side_soft' };
}

function loadMissed() {
  try { return JSON.parse(localStorage.getItem(MISS_KEY) || '[]'); } catch (e) { return []; }
}
function saveMissed(arr) {
  try { localStorage.setItem(MISS_KEY, JSON.stringify(arr.slice(0, 250))); } catch (e) {}
}
export function logMissedSignal(info) {
  const arr = loadMissed();
  arr.unshift({ ts: Date.now(), symbol: S.symbol, tf: S.tf, ...info });
  saveMissed(arr);
  AIOps.missed = arr;
  console.log('[MISS]', info.state || info.side, info.reason);
  updateAIOpsUI();
}
export function getMissedSignals() { return loadMissed(); }

export function exportLearningBackup() {
  const payload = {
    version: 2, exportedAt: new Date().toISOString(),
    learning: getLearningLog(), forward: Advanced.forward,
    metaModel: Advanced.metaModel, missed: loadMissed(),
    weekly: loadWeekly(), weights: Precision.weights,
    aiBrain: AIOps.brain, aiHistory: AIOps.history.slice(0, 50),
    booktCal: (typeof window !== 'undefined' && window.BooktCal) ? window.BooktCal : null
  };
  const json = JSON.stringify(payload, null, 2);
  try {
    const blob = new Blob([json], { type: 'application/json' });
    const a = document.createElement('a');
    a.href = URL.createObjectURL(blob);
    a.download = 'tabdeal-learning-backup-' + new Date().toISOString().slice(0, 10) + '.json';
    a.click();
    URL.revokeObjectURL(a.href);
    toast('پشتیبان کامل یادگیری + AI دانلود شد', 'ok');
  } catch (e) { console.log('BACKUP', payload); }
  return payload;
}

export function importLearningBackup(obj) {
  if (!obj || typeof obj !== 'object') { toast('فایل نامعتبر', 'err'); return { ok: false }; }
  try {
    if (obj.learning) localStorage.setItem('tabdeal_learning_log_v2', JSON.stringify(obj.learning));
    if (obj.forward) { Advanced.forward = obj.forward; localStorage.setItem('tabdeal_forward_test_v1', JSON.stringify(obj.forward)); }
    if (obj.metaModel) { Advanced.metaModel = obj.metaModel; localStorage.setItem('tabdeal_meta_model_v1', JSON.stringify(obj.metaModel)); }
    if (obj.missed) saveMissed(obj.missed);
    if (obj.weights) { Object.assign(Precision.weights, obj.weights); localStorage.setItem('tabdeal_signal_weights_v1', JSON.stringify(obj.weights)); }
    if (obj.weekly) localStorage.setItem(WEEK_KEY, JSON.stringify(obj.weekly));
    if (obj.aiBrain) Object.assign(AIOps.brain, obj.aiBrain);
    if (obj.aiHistory) AIOps.history = obj.aiHistory;
    saveBrain();
    toast('یادگیری + AI بازیابی شد', 'ok');
    updateAIOpsUI();
    return { ok: true };
  } catch (e) { toast('خطا: ' + e.message, 'err'); return { ok: false }; }
}

export function importLearningFromFile(file) {
  return new Promise((resolve) => {
    const reader = new FileReader();
    reader.onload = () => {
      try { resolve(importLearningBackup(JSON.parse(reader.result))); }
      catch (e) { toast('JSON نامعتبر', 'err'); resolve({ ok: false }); }
    };
    reader.readAsText(file);
  });
}

export function updateAIOpsUI() {
  if (typeof document === 'undefined') return;
  try { const d = document.getElementById('aiOpsBadge'); if (d) d.remove(); } catch (e) {}
  try {
    const v = AIOps.lastVote;
    const btn = document.getElementById('btnAIOps');
    if (btn && v) {
      const sc = Math.round(v.score || 0);
      btn.title = (v.action === 'APPROVE' ? 'AI GO ' : 'AI ') + sc;
    }
  } catch (e2) {}
  const body = document.getElementById('aiOpsPanelBody');
  if (body) body.innerHTML = renderAIOpsHTML();
}

function renderAIOpsHTML() {
  const ctx = buildFullContext();
  const wr = ctx.winrate != null ? (ctx.winrate * 100).toFixed(1) + '%' : '—';
  const v = AIOps.lastVote;
  const ai = AIOps.lastAI || (AIOps.lastWeekly && AIOps.lastWeekly.ai);
  const miss = loadMissed().slice(0, 6);
  return `
  <div style="direction:rtl;font-size:13px;line-height:1.55">
    <h3 style="margin:0 0 8px">🤖 مغز AI کامل</h3>
    <div>وضعیت: <b>${AIOps.running ? 'فعال' : 'خاموش'}</b> · model-server: <b>${AIOps.modelOnline ? 'ON' : 'OFF'}</b> · منبع: <b>${(ai && ai.source) || '—'}</b></div>
    <div style="margin:8px 0;padding:10px;background:#1e2430;border-radius:10px;border:1px solid #333">
      <b>رأی فعلی AI</b><br/>
      ${v ? (v.action + ' · امتیاز ' + v.score + ' · ' + (v.side || '') + '<br/><span style="opacity:.85;font-size:11px">' + (v.reasons || []).join(', ') + '</span>') : 'هنوز رأی داده نشده'}
    </div>
    <div style="margin:8px 0;padding:10px;background:#1e2430;border-radius:10px;border:1px solid #333">
      <b>آمار مغز</b> · بررسی: ${AIOps.brain.reviews} · تأیید: ${AIOps.brain.approves} · رد: ${AIOps.brain.rejects} · نگه: ${AIOps.brain.holds} · میانگین: ${AIOps.brain.avgScore ? AIOps.brain.avgScore.toFixed(1) : '—'}
    </div>
    <div style="margin:8px 0;padding:10px;background:#1e2430;border-radius:10px;border:1px solid #333">
      <b>گزارش هفتگی</b><br/>
      معاملات ${ctx.trades} · WR <b>${wr}</b> · STRONG ${ctx.strongSignals} · Metaرد ${ctx.metaRejects} · از‌دست‌رفته ${ctx.missed}<br/>
      PnL ${Number(ctx.pnl || 0).toFixed(4)} · رژیم ${ctx.regimeDominant} · MTF ${(AIOps.mtf && AIOps.mtf.aligned) || '—'}
      ${ai ? '<br/><span style="color:#8cf">🤖 ' + (ai.summary || '') + '</span>' : ''}
      ${ai && ai.tips ? '<ul style="margin:6px 0 0;padding-right:18px">' + ai.tips.map(x => '<li>' + x + '</li>').join('') + '</ul>' : ''}
    </div>
    <div style="margin:8px 0;padding:10px;background:#1e2430;border-radius:10px;border:1px solid #333">
      <b>MTF 15m + 1h</b>: <b>${(AIOps.mtf && AIOps.mtf.aligned) || '—'}</b><br/>
      15m: ${(AIOps.mtf && AIOps.mtf.tf15 && AIOps.mtf.tf15.decision) || '—'} · 1h: ${(AIOps.mtf && AIOps.mtf.tf1h && AIOps.mtf.tf1h.decision) || '—'}
    </div>
    <div style="margin:8px 0;padding:10px;background:#1e2430;border-radius:10px;border:1px solid #333">
      <b>TP/SL اجباری</b>: ${S.forcedTPSL ? ('TP ' + Number(S.forcedTPSL.tp).toFixed(2) + ' / SL ' + Number(S.forcedTPSL.sl).toFixed(2) + ' · RR ' + (S.forcedTPSL.rr || '')) : '—'}
    </div>
    <div style="margin:8px 0;padding:10px;background:#1e2430;border-radius:10px;border:1px solid #333;max-height:110px;overflow:auto">
      <b>سیگنال بدون معامله</b>
      ${miss.map(m => '<div style="font-size:11px;opacity:.9">' + new Date(m.ts).toLocaleString() + ' · ' + (m.state || m.side) + ' · ' + (m.reason || '') + '</div>').join('') || '<div>—</div>'}
    </div>
    <div style="display:flex;flex-wrap:wrap;gap:6px;margin-top:12px">
      <button class="btn" onclick="connectAI()">اتصال / وضعیت AI</button>
      <button class="btn" onclick="aiReviewCurrent().then(updateAIOpsUI)">بازبینی الان</button>
      <button class="btn" onclick="generateWeeklyReport(true)">گزارش هفتگی کامل</button>
      <button class="btn" onclick="checkMTFAlignment().then(updateAIOpsUI)">چک MTF</button>
      <button class="btn" onclick="trainMetaFromOutcomes()">آموزش Meta</button>
      <button class="btn" onclick="exportLearningBackup()">Export کامل</button>
      <label class="btn" style="cursor:pointer">Import<input type="file" accept="application/json,.json" style="display:none" onchange="importLearningFromFile(this.files[0])"/></label>
    </div>
  </div>`;
}

export function openAIOpsPanel() {
  let modal = document.getElementById('aiOpsPanelModal');
  if (!modal) {
    modal = document.createElement('div');
    modal.id = 'aiOpsPanelModal';
    modal.style.cssText = 'position:fixed;inset:0;background:rgba(0,0,0,.6);z-index:10001;display:flex;align-items:center;justify-content:center';
    modal.onclick = (e) => { if (e.target === modal) modal.style.display = 'none'; };
    modal.innerHTML = `<div style="background:#12151c;color:#eee;padding:16px 18px;border-radius:14px;max-width:600px;width:95%;max-height:88vh;overflow:auto;border:1px solid #2a3344;box-shadow:0 12px 40px rgba(0,0,0,.5)">
      <div style="display:flex;justify-content:space-between;align-items:center;margin-bottom:10px">
        <b style="font-size:15px">AI Brain · Tabdeal Pro</b>
        <button class="btn" onclick="document.getElementById('aiOpsPanelModal').style.display='none'">بستن</button>
      </div>
      <div id="aiOpsPanelBody"></div>
    </div>`;
    document.body.appendChild(modal);
  }
  modal.style.display = 'flex';
  updateAIOpsUI();
  aiReviewCurrent().catch(() => {});
}

let _weekTimer = null, _mtfTimer = null, _reviewTimer = null;
export function startAIOpsSchedulers() {
  AIOps.running = true;
  connectAI().then(() => {
    generateWeeklyReport(false);
    checkMTFAlignment().then(() => aiReviewCurrent()).catch(() => {});
    updateAIOpsUI();
  });
  if (_weekTimer) clearInterval(_weekTimer);
  if (_mtfTimer) clearInterval(_mtfTimer);
  if (_reviewTimer) clearInterval(_reviewTimer);
  _weekTimer = setInterval(() => generateWeeklyReport(false), 3 * 3600000);
  _mtfTimer = setInterval(() => { checkMTFAlignment().then(() => updateAIOpsUI()).catch(() => {}); }, 300000);
  _reviewTimer = setInterval(() => { if (S.candles && S.candles.length >= 60) aiReviewCurrent().catch(() => {}); }, 180000);
  console.log('[AI] brain schedulers started (v3)');
  setTimeout(function () {
    try {
      if (typeof connectAI === 'function') {
        connectAI().then(function (ok) { console.log('[AI] auto connect', ok ? 'ok' : 'partial/offline'); }).catch(function (e) { console.warn('[AI] auto connect', e); });
      }
    } catch (e) {}
  }, 5000);
}

if (typeof window !== 'undefined') {
  window.AIOps = AIOps;
  window.connectAI = connectAI;
  window.askAI = askAI;
  window.aiVoteOnSetup = aiVoteOnSetup;
  window.aiReviewCurrent = aiReviewCurrent;
  window.aiGateSignal = aiGateSignal;
  window.generateWeeklyReport = generateWeeklyReport;
  window.applyMandatoryTPSL = applyMandatoryTPSL;
  window.onDelayedEntryReady = onDelayedEntryReady;
  window.checkMTFAlignment = checkMTFAlignment;
  window.mtfAllowsStrong = mtfAllowsStrong;
  window.logMissedSignal = logMissedSignal;
  window.getMissedSignals = getMissedSignals;
  window.exportLearningBackup = exportLearningBackup;
  window.importLearningBackup = importLearningBackup;
  window.importLearningFromFile = importLearningFromFile;
  window.openAIOpsPanel = openAIOpsPanel;
  window.updateAIOpsUI = updateAIOpsUI;
  window.startAIOpsSchedulers = startAIOpsSchedulers;
  window.buildFullContext = buildFullContext;
  window.buildWeeklyContext = buildFullContext;
}

export default {
  AIOps, connectAI, askAI, aiVoteOnSetup, aiReviewCurrent, aiGateSignal,
  generateWeeklyReport, applyMandatoryTPSL, onDelayedEntryReady,
  checkMTFAlignment, mtfAllowsStrong, logMissedSignal,
  exportLearningBackup, importLearningBackup, openAIOpsPanel, startAIOpsSchedulers
};



================================================================================
FILE: js\lab\lab-chart.js
SIZE: 205
SHA256: 23E4FBBC0ADF71B3B7146A8E0CE196AEFD9BB50A203CBC48B606399565C1F3AA
================================================================================
/**
 * js/lab/lab-chart.js
 * Tabdeal Pro Terminal
 * 
 * ⚠️ این فایل خالی است — محتوا را از نسخه monolithic منتقل کن.
 */

// TODO: پیاده‌سازی




================================================================================
FILE: js\lab\lab-core.js
SIZE: 122067
SHA256: C599F38BD0ACD53437063A80649F4DAF9FF8FD227CEDC9B7F21C0D5B21BD1FA3
================================================================================
/**
 * js/lab/lab-core.js
 * Tabdeal Pro Terminal — آزمایشگاه پیش‌بینی چند-موتوره
 * 🔧 نسخه نهایی: hang-proof + chart-safe + Range Hunter + VETO در همه TFها + Speed Optimized
 */

import { S } from '../core/state.js';
import { fmt, toast } from '../core/utils.js';
import { TF_SEC } from '../config/constants.js';
import { newEngines } from './lab-engines.js';
import {
  enginesV6, engPatternSim, engCVD, engVWAP, engSRLevels, engMTF, engWhale,
  engBollinger, engFibonacci
} from './lab-engines-v6.js';
import {
  computeEngineWeights,
  buildConfidenceBands,
  refineForecastRealistic,
  buildSignalSummary
} from './lab-forecast-v6.js';
import { buildAdvancedTA2 } from '../chart/advanced-ta2.js';
import { runWalkForward, WF_STATE } from './lab-walkforward.js';
import { engBookt, booktDecide, booktToLabSignal } from './bookt-engine.js';
import { finalizePrecisionSignal, Precision } from './lab-precision.js';

import { computeMicroFeatures } from './eng-microstructure.js';
import { engKronos } from './kronos-engine.js';
import { engLiquidation } from './liquidation-engine.js';
import { engLSTM } from './lstm-engine.js';

import { fetchAdvancedMetrics, applyVetoRules } from './advanced-veto-engine.js';
import { fetchFundamentalData, applyFundamentalVeto } from './fundamental-veto-engine.js';
import { fetchBayesianRegime, applyBayesianVeto } from './bayesian-veto-engine.js';
import { fetchRLDecision, applyRLVeto } from './rl-veto-engine.js';
import { VETO_SWITCHES } from './veto-switches.js';
import { analyzeLocalMarket } from './local-intelligence.js?v=1204-local';
import { runMetaEnsemble, onlineUpdate, getMetaStatus, MetaEnsemble, ingestWalkForwardOOS } from './meta-ensemble.js';
// predCal از تستر روی Meta اعمال می‌شود (داخل meta-ensemble)
import { StrictQuality, setStrictQuality, toggleStrictQuality, isStrictOn, applyStrictFilter, initStrictQualityUI } from './strict-quality.js';
import { applySignalDiscipline } from './signal-discipline.js';

// brain-bridge اختیاری — اگر فایل 404 باشد Lab نمی‌شکند
let fetchBrainSignal = async () => ({ ok: false, error: 'brain-bridge missing' });
let fetchBrainAnalyze = async () => ({ ok: false, error: 'brain-bridge missing' });
let brainHealth = async () => false;
import('./brain-bridge.js').then(bb => {
  if (bb.fetchBrainSignal) fetchBrainSignal = bb.fetchBrainSignal;
  if (bb.fetchBrainAnalyze) fetchBrainAnalyze = bb.fetchBrainAnalyze;
  if (bb.brainHealth) brainHealth = bb.brainHealth;
  if (typeof window !== 'undefined') {
    window.fetchBrainSignal = fetchBrainSignal;
    window.fetchBrainAnalyze = fetchBrainAnalyze;
    window.brainHealth = brainHealth;
  }
  console.log('[LAB] brain-bridge loaded');
}).catch(e => {
  console.warn('[LAB] brain-bridge.js پیدا نشد (اختیاری) —', (e && e.message) || e);
});


// ═══════════════════════════════════════════
// ─── State ───
// ═══════════════════════════════════════════
const LAB = {
  cfg: { minAgree: 0.46, minProb: 0.49, horizon: 10, version: 'lab-web-7.9-fast-open' },
  chart: null, series: null, predSeries: null, predLine: null,
  bandUpper: null, bandLower: null, vline: null, qualityLine: null,
  lastResult: null, forceSym: null, engineWeights: {},
  stickyDir: 0, stickyLabel: 'neutral', stickySince: 0,
  stickyTf: null, stickyVotes: 0, stickySymbol: null, lastLockTf: null,
  _lastSoundTime: 0,
  _btScheduler: null,
  _btLastRun: 0,
  lastConfEma: null,
  lastRunTs: 0,
  lastStableState: null,
  lastStableTs: 0,
  fastOpen: false
};

if (typeof window !== 'undefined') {
  window.__labChartActive = false;
  window.__labChartDisposing = false;
}

const BT_TFS = ['5m', '15m', '30m', '1h', '4h'];

// 🆕 کاهش آستانه‌ها برای 15m و 1h
const TF_MIN_ACC = {
  '1m': 0.43, '3m': 0.43, '5m': 0.44,
  '15m': 0.44, '30m': 0.45, '1h': 0.44, 
  '4h': 0.46, '1d': 0.47
};

// کش کردن نتایج WF
const WF_CACHE = { data: {}, ttl: 300000 }; // 5min · دقت یکسان تا داده عوض نشود
function wfCacheGet(key) {
  const e = WF_CACHE.data[key];
  if (!e || Date.now() - e.ts > WF_CACHE.ttl) return null;
  return e.value;
}
function wfCacheSet(key, value) {
  WF_CACHE.data[key] = { value, ts: Date.now() };
}

// ═══════════════════════════════════════════
// ─── helpers ───
// ═══════════════════════════════════════════
function labSMA(arr, n) {
  const o = [];
  for (let i = 0; i < arr.length; i++) {
    if (i < n - 1) { o.push(null); continue; }
    let s = 0;
    for (let j = i - n + 1; j <= i; j++) s += arr[j];
    o.push(s / n);
  }
  return o;
}

function labEMA(arr, n) {
  const o = [];
  const k = 2 / (n + 1);
  let e = null;
  for (let i = 0; i < arr.length; i++) {
    if (e === null) {
      if (i < n - 1) { o.push(null); continue; }
      let s = 0;
      for (let j = i - n + 1; j <= i; j++) s += arr[j];
      e = s / n;
    } else e = arr[i] * k + e * (1 - k);
    o.push(e);
  }
  return o;
}

function labRSI(closes, n) {
  const o = new Array(closes.length).fill(null);
  let ag = 0, al = 0;
  for (let i = 1; i < closes.length; i++) {
    const ch = closes[i] - closes[i - 1];
    const g = ch > 0 ? ch : 0;
    const l = ch < 0 ? -ch : 0;
    if (i < n) { ag += g; al += l; continue; }
    if (i === n) { ag /= n; al /= n; }
    else { ag = (ag * (n - 1) + g) / n; al = (al * (n - 1) + l) / n; }
    const rs = al === 0 ? 100 : ag / al;
    o[i] = 100 - 100 / (1 + rs);
  }
  return o;
}

function labATR(data, period) {
  const out = [], trs = [];
  for (let i = 0; i < data.length; i++) {
    if (i === 0) { trs.push(data[i].high - data[i].low); continue; }
    const tr = Math.max(
      data[i].high - data[i].low,
      Math.abs(data[i].high - data[i - 1].close),
      Math.abs(data[i].low - data[i - 1].close)
    );
    trs.push(tr);
  }
  for (let i = 0; i < data.length; i++) {
    if (i < period - 1) continue;
    let s = 0;
    for (let j = i - period + 1; j <= i; j++) s += trs[j];
    out.push({ time: data[i].time, value: s / period });
  }
  return out;
}

function labMACD(data) {
  const closes = data.map(c => c.close);
  const e12 = labEMA(closes, 12);
  const e26 = labEMA(closes, 26);
  const line = [];
  for (let i = 0; i < closes.length; i++) {
    if (e12[i] != null && e26[i] != null) line.push({ i, value: e12[i] - e26[i] });
  }
  const sig = [];
  const k = 2 / 10;
  let prev = null;
  for (let i = 0; i < line.length; i++) {
    if (i < 8) { sig.push(null); continue; }
    if (prev === null) {
      let s = 0;
      for (let j = i - 8; j <= i; j++) s += line[j].value;
      prev = s / 9;
    } else prev = line[i].value * k + prev * (1 - k);
    sig.push(prev);
  }
  return { line, signal: sig };
}

// ═══════════════════════════════════════════
// صدای دینگ
// ═══════════════════════════════════════════
function playNotificationSound() {
  try {
    const AudioContext = window.AudioContext || window.webkitAudioContext;
    if (!AudioContext) return;
    const ctx = new AudioContext();
    const playTone = (freq, startTime, duration) => {
      const osc = ctx.createOscillator();
      const gain = ctx.createGain();
      osc.type = 'sine';
      osc.frequency.value = freq;
      gain.gain.setValueAtTime(0, startTime);
      gain.gain.linearRampToValueAtTime(0.3, startTime + 0.01);
      gain.gain.exponentialRampToValueAtTime(0.001, startTime + duration);
      osc.connect(gain);
      gain.connect(ctx.destination);
      osc.start(startTime);
      osc.stop(startTime + duration);
    };
    const now = ctx.currentTime;
    playTone(880, now, 0.15);
    playTone(1320, now + 0.1, 0.3);
    setTimeout(() => ctx.close(), 1000);
  } catch (e) {}
}

// ═══════════════════════════════════════════
// ─── engTechnical ───
// ═══════════════════════════════════════════
function engTechnical(data) {
  if (!data || data.length < 60) {
    return { name: 'تکنیکال', valid: false, dir: 0, prob: 0.5, detail: 'داده ناکافی' };
  }
  const closes = data.map(c => c.close);
  const i = closes.length - 1;
  const e8  = labEMA(closes, 8);
  const e21 = labEMA(closes, 21);
  const e50 = labEMA(closes, 50);
  const r = labRSI(closes, 14);
  const macd = labMACD(data);
  let score = 0, wSum = 0;
  const add = (v, w) => { score += v * w; wSum += w; };
  if (e8[i] != null && e21[i] != null) add(e8[i] > e21[i] ? 1 : -1, 1.4);
  if (e21[i] != null && e50[i] != null) add(e21[i] > e50[i] ? 1 : -1, 1.2);
  if (e21[i] != null) add(closes[i] > e21[i] ? 1 : -1, 1.1);
  if (r[i] != null) {
    const rsiScore = r[i] > 70 ? -0.6 : r[i] < 30 ? 0.6
      : r[i] > 55 ? (r[i] - 55) / 15 : r[i] < 45 ? (r[i] - 45) / 15 : 0;
    add(Math.max(-1, Math.min(1, rsiScore)), 1.0);
  }
  if (macd.line.length >= 2 && macd.signal.length >= 2) {
    const li = macd.line.length - 1;
    const a = macd.line[li].value;
    const b = macd.signal[li];
    const aPrev = macd.line[li - 1].value;
    const bPrev = macd.signal[li - 1];
    if (b != null && bPrev != null) {
      add(a > b ? 1 : -1, 1.2);
      const hist = a - b;
      const histPrev = aPrev - bPrev;
      add(hist > histPrev ? 0.6 : -0.6, 0.8);
    }
  }
  const win = Math.min(20, i);
  let sx = 0, sy = 0, sxy = 0, sx2 = 0;
  for (let k = 0; k < win; k++) {
    sx += k; sy += closes[i - win + 1 + k];
    sxy += k * closes[i - win + 1 + k]; sx2 += k * k;
  }
  const den = win * sx2 - sx * sx || 1;
  const slopePct = ((win * sxy - sx * sy) / den) / (closes[i] || 1);
  add(slopePct > 0.00015 ? 1 : slopePct < -0.00015 ? -1 : slopePct / 0.00015, 1.0);
  const dir = wSum ? Math.max(-1, Math.min(1, score / wSum)) : 0;
  const prob = Math.max(0.35, Math.min(0.78, 0.5 + dir * 0.35));
  return {
    name: 'تکنیکال', valid: true, dir, prob,
    detail: 'EMA8/21/50 · RSI=' + (r[i] != null ? r[i].toFixed(0) : '—') +
            ' · slope=' + (slopePct * 100).toFixed(3) + '%'
  };
}

// ═══════════════════════════════════════════
// ─── engStructure ───
// ═══════════════════════════════════════════
function engStructure(data) {
  if (!data || data.length < 40) {
    return { name: 'ساختار بازار', valid: false, dir: 0, prob: 0.5, detail: 'داده ناکافی' };
  }
  const n = data.length;
  const swing = 3;
  const swingH = [], swingL = [];
  for (let i = swing; i < n - 1; i++) {
    let isH = true, isL = true;
    for (let j = i - swing; j <= Math.min(n - 1, i + swing); j++) {
      if (j === i) continue;
      if (data[j].high >= data[i].high) isH = false;
      if (data[j].low <= data[i].low) isL = false;
    }
    if (i >= n - swing) {
      isH = true; isL = true;
      for (let j = i - swing; j < i; j++) {
        if (data[j].high >= data[i].high) isH = false;
        if (data[j].low <= data[i].low) isL = false;
      }
    }
    if (isH) swingH.push({ i, price: data[i].high });
    if (isL) swingL.push({ i, price: data[i].low });
  }
  const price = data[n - 1].close;
  let dir = 0, detail = 'خنثی', conf = 0.5;
  const h1 = swingH.length >= 1 ? swingH[swingH.length - 1] : null;
  const h2 = swingH.length >= 2 ? swingH[swingH.length - 2] : null;
  const l1 = swingL.length >= 1 ? swingL[swingL.length - 1] : null;
  const l2 = swingL.length >= 2 ? swingL[swingL.length - 2] : null;
  const isHH = h1 && h2 && h1.price > h2.price;
  const isHL = l1 && l2 && l1.price > l2.price;
  const isLH = h1 && h2 && h1.price < h2.price;
  const isLL = l1 && l2 && l1.price < l2.price;
  if (isHH && isHL) { dir = 0.65; detail = 'HH+HL (روند صعودی)'; conf = 0.75; }
  else if (isLH && isLL) { dir = -0.65; detail = 'LH+LL (روند نزولی)'; conf = 0.75; }
  else if (isHH) { dir = 0.35; detail = 'HH'; conf = 0.55; }
  else if (isLL) { dir = -0.35; detail = 'LL'; conf = 0.55; }
  else if (isHL) { dir = 0.25; detail = 'HL'; conf = 0.5; }
  else if (isLH) { dir = -0.25; detail = 'LH'; conf = 0.5; }
  if (h1 && price > h1.price * 1.0005) { dir = Math.max(dir, 0.8); detail = 'BOS صعودی'; conf = 0.85; }
  else if (l1 && price < l1.price * 0.9995) { dir = Math.min(dir, -0.8); detail = 'BOS نزولی'; conf = 0.85; }
  if (isHH && isHL && h1 && l1) {
    const range = h1.price - l1.price;
    const posInRange = (price - l1.price) / (range || 1e-9);
    if (posInRange > 0.382 && posInRange < 0.618) {
      dir = Math.max(dir, 0.55);
      detail = 'Pullback صعودی · pos=' + (posInRange * 100).toFixed(0) + '%';
      conf = 0.70;
    }
  } else if (isLH && isLL && h1 && l1) {
    const range = h1.price - l1.price;
    const posInRange = (price - l1.price) / (range || 1e-9);
    if (posInRange > 0.382 && posInRange < 0.618) {
      dir = Math.min(dir, -0.55);
      detail = 'Pullback نزولی · pos=' + (posInRange * 100).toFixed(0) + '%';
      conf = 0.70;
    }
  }
  const m20 = data.slice(-20);
  const upBars = m20.filter((c, idx) => idx && c.close > m20[idx - 1].close).length;
  dir += ((upBars / Math.max(1, m20.length - 1)) - 0.5) * 0.4;
  dir = Math.max(-1, Math.min(1, dir * conf + dir * (1 - conf) * 0.5));
  dir = Math.max(-1, Math.min(1, dir));
  return {
    name: 'ساختار بازار', valid: true, dir,
    prob: Math.max(0.35, Math.min(0.78, 0.5 + dir * 0.32)), detail
  };
}

// ═══════════════════════════════════════════
// ─── engVolume ───
// ═══════════════════════════════════════════
function engVolume(data) {
  if (!data || data.length < 25) {
    return { name: 'حجم', valid: false, dir: 0, prob: 0.5, detail: 'داده ناکافی' };
  }
  const hasVol = data.slice(-20).some(c => (c.volume || 0) > 0);
  if (!hasVol) {
    return { name: 'حجم', valid: false, dir: 0, prob: 0.5, detail: 'حجم موجود نیست' };
  }
  const recent = data.slice(-10);
  const prev = data.slice(-20, -10);
  const rV = recent.reduce((s, c) => s + (c.volume || 0), 0) / 10;
  const pV = prev.reduce((s, c) => s + (c.volume || 0), 0) / 10 || 1e-9;
  const ratio = rV / pV;
  let signed = 0, signedPrev = 0;
  for (let i = data.length - 10; i < data.length; i++) {
    const d = data[i].close - data[i].open;
    signed += (d >= 0 ? 1 : -1) * (data[i].volume || 0);
  }
  for (let i = data.length - 20; i < data.length - 10; i++) {
    const d = data[i].close - data[i].open;
    signedPrev += (d >= 0 ? 1 : -1) * (data[i].volume || 0);
  }
  const signedDelta = signed - signedPrev;
  const priceUp = recent[recent.length - 1].close > recent[0].close;
  let dir = 0, detail = 'حجم عادی';
  if (ratio > 1.35 && priceUp && signed > 0) { dir = 0.75; detail = 'حجم↑ + خرید'; }
  else if (ratio > 1.35 && !priceUp && signed < 0) { dir = -0.75; detail = 'حجم↑ + فروش'; }
  else if (ratio > 1.35 && priceUp && signed < 0) { dir = -0.35; detail = 'حجم↑ واگرایی نزولی'; }
  else if (ratio > 1.35 && !priceUp && signed > 0) { dir = 0.35; detail = 'حجم↑ واگرایی صعودی'; }
  else if (ratio < 0.7) { dir = 0; detail = 'حجم پایین'; }
  else {
    dir = signedDelta > 0 ? 0.2 : signedDelta < 0 ? -0.2 : (priceUp ? 0.1 : -0.1);
    detail = 'حجم نرمال · Δsig=' + (signedDelta > 0 ? '+' : '') + Math.round(signedDelta);
  }
  return {
    name: 'حجم', valid: true,
    dir: Math.max(-1, Math.min(1, dir)),
    prob: Math.max(0.35, Math.min(0.75, 0.5 + dir * 0.3)),
    detail: detail + ' · vol×' + ratio.toFixed(2)
  };
}

// ═══════════════════════════════════════════
// ─── engRegime ───
// ═══════════════════════════════════════════
function engRegime(data) {
  if (!data || data.length < 50) {
    return { name: 'رژیم نوسان', valid: false, dir: 0, prob: 0.5, detail: 'داده ناکافی' };
  }
  const atrArr = labATR(data, 14);
  const lastA = atrArr.length ? atrArr[atrArr.length - 1].value : 0;
  const avgA = atrArr.slice(-30).reduce((s, x) => s + x.value, 0) / Math.min(30, atrArr.length) || 1e-9;
  const atrRatio = lastA / avgA;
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
  } else if (dxArr.length) adx = dxArr.reduce((a, b) => a + b, 0) / dxArr.length;
  const closes = data.map(c => c.close);
  const e20 = labEMA(closes, 20);
  const i = closes.length - 1;
  const trend = (e20[i] != null && closes[i] > e20[i]) ? 1 : -1;
  const mom = i >= 10 ? (closes[i] - closes[i - 10]) / closes[i - 10] : 0;
  let regime = 'عادی';
  let dir = trend * Math.min(1, adx / 40) * 0.55;
  if (adx >= 25) {
    regime = 'رونددار';
    dir = trend * (0.4 + Math.min(0.45, (adx - 25) / 50));
  } else if (adx < 18) {
    regime = 'رنج';
    dir *= 0.35;
  }
  if (atrRatio > 1.6) { regime += ' · نوسان↑'; dir *= 0.7; }
  else if (atrRatio < 0.65) { regime += ' · نوسان↓'; dir *= 1.15; }
  if (Math.abs(mom) > 0.025) regime += ' · شوک';
  dir = Math.max(-1, Math.min(1, dir));
  return {
    name: 'رژیم نوسان', valid: true, dir,
    prob: Math.max(0.35, Math.min(0.75, 0.5 + dir * 0.28)),
    detail: regime + ' · ADX=' + adx.toFixed(1) + ' · ATR×' + atrRatio.toFixed(2)
  };
}

// ═══════════════════════════════════════════
// ─── engStatistical ───
// ═══════════════════════════════════════════
function engStatistical(data) {
  if (!data || data.length < 80) {
    return { name: 'آمار / ML', valid: false, dir: 0, prob: 0.5, detail: 'داده ناکافی' };
  }
  const closes = data.map(c => c.close);
  const i = closes.length - 1;
  const n = closes.length;
  const e10 = labEMA(closes, 10);
  const e30 = labEMA(closes, 30);
  const r = labRSI(closes, 14);
  const atrArr = labATR(data, 14);
  const lastA = atrArr.length ? atrArr[atrArr.length - 1].value : closes[i] * 0.01;
  const ret = (k) => (closes[i] - closes[i - k]) / (closes[i - k] || 1);
  const ret1 = ret(1), ret3 = ret(3), ret5 = ret(5), ret10 = ret(10);
  const rets = [];
  for (let k = 1; k < Math.min(60, n); k++) {
    rets.push((closes[n - k] - closes[n - k - 1]) / (closes[n - k - 1] || 1));
  }
  const meanR = rets.reduce((a, b) => a + b, 0) / (rets.length || 1);
  const stdR = Math.sqrt(rets.reduce((s, x) => s + (x - meanR) ** 2, 0) / (rets.length || 1)) || 1e-9;
  const z1  = (ret1 - meanR) / stdR;
  const z3  = (ret3 / 3 - meanR) / stdR;
  const z5  = (ret5 / 5 - meanR) / stdR;
  const z10 = (ret10 / 10 - meanR) / stdR;
  const maSpread = ((e10[i] || closes[i]) - (e30[i] || closes[i])) / (closes[i] || 1);
  const rsiN = ((r[i] || 50) - 50) / 50;
  const atrN = lastA / (closes[i] || 1);
  const vols = data.slice(-10).map(c => c.volume || 0);
  const volPrev = data.slice(-20, -10).map(c => c.volume || 0);
  const vR = (vols.reduce((a, b) => a + b, 0) / 10) /
             ((volPrev.reduce((a, b) => a + b, 0) / 10) || 1);
  const volN = Math.log(Math.max(0.25, Math.min(4, vR)));
  const z = 0.9 * Math.max(-3, Math.min(3, z1))
          + 0.7 * Math.max(-3, Math.min(3, z3))
          + 0.5 * Math.max(-3, Math.min(3, z5))
          + 0.35 * Math.max(-3, Math.min(3, z10))
          + 1.1 * rsiN
          + 1.4 * (maSpread / (stdR * 5 + 1e-9))
          + 0.4 * volN
          - 0.3 * (atrN / 0.02);
  let prob = 1 / (1 + Math.exp(-Math.max(-5, Math.min(5, z * 1.1))));
  let dir = Math.max(-0.9, Math.min(0.9, (prob - 0.5) * 2));
  prob = Math.max(0.38, Math.min(0.75, prob));
  return {
    name: 'آمار / ML', valid: true, dir, prob,
    detail: 'z=' + z.toFixed(2) + ' · RSI=' + (r[i] != null ? r[i].toFixed(0) : '—')
  };
}

// ═══════════════════════════════════════════
// ─── Forecast helpers ───
// ═══════════════════════════════════════════
function blendForecasts(a, b, strength) {
  if (!a || !a.length) return b || [];
  if (!b || !b.length) return a;
  const n = Math.min(a.length, b.length);
  const wPat = 0.45 + 0.25 * Math.min(1, strength || 0);
  const wCnd = 1 - wPat;
  const out = [];
  for (let i = 0; i < n; i++) {
    const o = a[i].open * wPat + b[i].open * wCnd;
    const c = a[i].close * wPat + b[i].close * wCnd;
    const h = Math.max(a[i].high, b[i].high, o, c);
    const l = Math.min(a[i].low, b[i].low, o, c);
    out.push({
      time: a[i].time || b[i].time,
      open: +o.toFixed(8), high: +h.toFixed(8),
      low: +l.toFixed(8), close: +c.toFixed(8)
    });
  }
  return out;
}

function engCandleForecast(data, horizon, align) {
  horizon = horizon || 8;
  if (!data || data.length < 80) {
    return { name: 'پیش‌بینی کندل', valid: false, dir: 0, prob: 0.5, detail: 'داده ناکافی' };
  }
  const last = data[data.length - 1];
  const n = data.length;
  const closes = data.map(c => c.close);

  // ── جهت از slope + forceDir ──
  const win = Math.min(24, n);
  const s = closes.slice(-win);
  let sx = 0, sy = 0, sxy = 0, sx2 = 0;
  for (let i = 0; i < win; i++) { sx += i; sy += s[i]; sxy += i * s[i]; sx2 += i * i; }
  const den = win * sx2 - sx * sx || 1;
  const slopePct = ((win * sxy - sx * sy) / den) / last.close;
  let dirScore = Math.max(-1, Math.min(1, slopePct / 0.0015));
  if (align && align.forceDir != null && Math.abs(Number(align.forceDir)) > 0.05) {
    const fd = Number(align.forceDir);
    dirScore = Math.max(-1, Math.min(1, fd * 0.72 + dirScore * 0.28));
  }
  // ── Order Flow features (S.ofFeatures) → بایاس جهت و شدت پیش‌بینی ──
  let ofNote = '';
  try {
    const of = (align && align.ofFeatures) || (typeof S !== 'undefined' && S.ofFeatures) ||
      (typeof window !== 'undefined' && window.S && window.S.ofFeatures) || null;
    if (of && typeof of === 'object') {
      let ofBias = 0;
      if (typeof of.ofBias === 'number') ofBias = of.ofBias;
      else {
        const dm = Number(of.deltaMom || 0);
        const cm = Number(of.cvdMom || 0);
        ofBias = Math.max(-1, Math.min(1, dm * 0.45 + cm * 0.55));
      }
      if (of.ofSignal === 'BUY') ofBias = Math.max(ofBias, 0.12);
      if (of.ofSignal === 'SELL') ofBias = Math.min(ofBias, -0.12);
      if (of.ofSignal === 'WAIT' || of.conflict) ofBias *= 0.35;
      // وزن ملایم تا مسیر پیش‌بینی با جریان سفارش هم‌راستا شود (نه چرخش کامل)
      const w = Math.min(0.40, 0.18 + Math.abs(ofBias) * 0.22);
      dirScore = Math.max(-1, Math.min(1, dirScore * (1 - w) + ofBias * w));
      ofNote = ' · OF bias=' + ofBias.toFixed(2);
    }
  } catch (_of) {}
  const strength = Math.min(1, Math.abs(dirScore));
  const bearBias = dirScore < -0.08;
  const bullBias = dirScore > 0.08;

  // ── آمار واقعی دامنه از ۶۰ کندل اخیر ──
  const TRs = [], bodies = [], upWs = [], dnWs = [];
  for (let i = Math.max(1, n - 60); i < n; i++) {
    const c = data[i];
    const tr = Math.max(c.high - c.low, 1e-12);
    TRs.push(tr);
    bodies.push(Math.abs(c.close - c.open) / tr);
    upWs.push(Math.max(0, (c.high - Math.max(c.open, c.close)) / tr));
    dnWs.push(Math.max(0, (Math.min(c.open, c.close) - c.low) / tr));
  }
  TRs.sort((a, b) => a - b);
  const pct = (arr, p) => arr[Math.max(0, Math.min(arr.length - 1, Math.floor(arr.length * p)))] || last.close * 0.005;
  const medTR = pct(TRs, 0.50);
  const p25TR = pct(TRs, 0.25);
  const p75TR = pct(TRs, 0.75);
  const avgBody = bodies.reduce((a, b) => a + b, 0) / (bodies.length || 1);
  const avgUp = upWs.reduce((a, b) => a + b, 0) / (upWs.length || 1);
  const avgDn = dnWs.reduce((a, b) => a + b, 0) / (dnWs.length || 1);
  const atrArr = labATR(data, 14);
  const lastAtr = atrArr.length ? atrArr[atrArr.length - 1].value : medTR;

  // هدف قیمتی نرم: drift تدریجی هم‌جهت سیگنال (نه زیگ‌زاگ)
  const targetMovePct = dirScore * Math.min(0.012, (lastAtr / last.close) * 2.2);
  const st = TF_SEC[S.tf] || 900;
  let seed = ((last.time || 1) ^ Math.floor(last.close * 100)) >>> 0;
  const rnd = () => { seed = (seed * 1664525 + 1013904223) >>> 0; return seed / 4294967296; };

  const forecast = [];
  let px = last.close;
  let prevBull = last.close >= last.open;

  for (let i = 1; i <= horizon; i++) {
    const t = i / horizon;
    // مسیر smooth به سمت هدف — نویز خیلی کم
    const pathPx = last.close * (1 + targetMovePct * t);
    const noise = (rnd() - 0.5) * lastAtr * 0.12 * (1 - strength * 0.5);
    let close = pathPx + noise;
    // step cap
    const maxStep = lastAtr * 0.85;
    if (Math.abs(close - px) > maxStep) {
      close = px + Math.sign(close - px) * maxStep;
    }

    let open = px;
    // ── اجبار جهت بدنه با سیگنال (حداقل ۷۰٪ کندل‌ها) ──
    let wantBull = bullBias ? true : bearBias ? false : (close >= open);
    // اجازه ۱–۲ اصلاح خلاف جهت در افق
    if (i === 3 || i === 6) {
      if (rnd() < 0.35) wantBull = !wantBull;
    } else if (strength > 0.25) {
      // جلوگیری از زیگ‌زاگ: اگر ۲ کندل قبل خلاف بود، این یکی هم‌جهت سیگنال
      wantBull = bullBias ? true : bearBias ? false : wantBull;
    }

    // دامنه واقعی = میانه ± کمی
    let tr = medTR * (0.82 + rnd() * 0.36);
    if (rnd() < 0.18) tr = p25TR * (0.9 + rnd() * 0.3);
    if (rnd() < 0.12) tr = p75TR * (0.85 + rnd() * 0.25);
    tr = Math.max(p25TR * 0.75, Math.min(p75TR * 1.25, tr));

    const bodyRatio = Math.max(0.28, Math.min(0.72, avgBody * (0.9 + rnd() * 0.25)));
    let body = tr * bodyRatio;
    // حداقل حرکت قابل‌رؤیت
    body = Math.max(body, lastAtr * 0.18);

    if (wantBull) close = open + body * (0.85 + rnd() * 0.3);
    else close = open - body * (0.85 + rnd() * 0.3);

    // سایه‌ها از نسبت تاریخی — کوتاه و واقعی
    let upW = tr * Math.max(0.06, avgUp) * (0.6 + rnd() * 0.55);
    let dnW = tr * Math.max(0.06, avgDn) * (0.6 + rnd() * 0.55);
    if (wantBull) dnW *= 0.55 + rnd() * 0.25; // سایه پایین کوچک‌تر در صعود
    else upW *= 0.55 + rnd() * 0.25;

    let high = Math.max(open, close) + upW;
    let low = Math.min(open, close) - dnW;
    // clamp دامنه
    const minR = Math.max(p25TR * 0.7, lastAtr * 0.3);
    const maxR = Math.min(p75TR * 1.35, lastAtr * 1.9);
    if (high - low < minR) {
      const mid = (high + low) / 2;
      high = mid + minR / 2; low = mid - minR / 2;
    }
    if (high - low > maxR) {
      const mid = (high + low) / 2;
      high = mid + maxR / 2; low = mid - maxR / 2;
    }
    high = Math.max(high, open, close);
    low = Math.min(low, open, close);

    forecast.push({
      time: last.time + i * st,
      open: +open.toFixed(8),
      high: +high.toFixed(8),
      low: +low.toFixed(8),
      close: +close.toFixed(8)
    });
    px = close;
    prevBull = wantBull;
  }

  // acc ساده
  let hits = 0, total = 0;
  for (let i = Math.max(40, n - 60); i < n - 1; i++) {
    const predUp = closes[i] > closes[i - 1];
    const actUp = closes[i + 1] > closes[i];
    total++;
    if (predUp === actUp) hits++;
  }
  const acc = total ? Math.round(hits / total * 100) : 50;
  const prob = Math.max(0.32, Math.min(0.82, 0.5 + dirScore * 0.28 + (acc - 50) * 0.004));

  return {
    name: 'پیش‌بینی کندل',
    valid: true,
    dir: dirScore,
    prob,
    detail: 'واقعی·افق ' + horizon + ' · WF ' + acc + '%' + (ofNote || ''),
    forecast,
    acc
  };
}


function labEnsemble(engines) {
  const valid = engines.filter(e => e.valid);
  if (!valid.length) {
    return { dir: 0, prob: 0.5, agree: 0, validCount: 0, signal: 'NO_TRADE' };
  }
  const priors = {
    'تکنیکال': 1.95, 'ساختار بازار': 1.80, 'حجم': 1.20, 'رژیم نوسان': 1.00,
    'آمار / ML': 1.30, 'پیش‌بینی کندل': 1.40, 'Kalman': 1.15, 'HMM Regime': 1.10,
    'Wavelet': 0.90, 'GA-Params': 1.05, 'CVD/Flow': 1.40, 'VWAP': 1.30,
    'S/R Levels': 1.55, 'MTF Confluence': 1.75, 'PatternSim': 1.40,
    'نهنگ / Whale': 1.50, 'Bookt': 2.25, 'BooktStrong': 2.45,
    'Bollinger': 1.25, 'Fibonacci': 1.25,
    'میکروساختار': 0.60, 'Kronos': 0.80, 'Liquidation': 0.70, 'LSTM': 0.60, 'RL': 0.45
  };
  const noisy = { 'میکروساختار': 1, 'Kronos': 1, 'Liquidation': 1, 'LSTM': 1, 'RL': 1 };

  let coreNum = 0, coreDen = 0;
  valid.forEach(e => {
    if (noisy[e.name]) return;
    const ed = Math.max(-1, Math.min(1, e.dir));
    const w = (priors[e.name] || 1) * (0.9 + Math.min(0.4, Math.abs(ed) * 0.4));
    coreNum += w * ed;
    coreDen += w;
  });
  const coreDir = coreDen ? coreNum / coreDen : 0;

  let num = 0, den = 0, bullN = 0, bearN = 0;
  valid.forEach(e => {
    const ed = Math.max(-1, Math.min(1, e.dir));
    let w = priors[e.name] || 1;
    if (LAB.engineWeights && LAB.engineWeights[e.name]) {
      const wi = LAB.engineWeights[e.name];
      let dyn = wi.weight || 1;
      if (wi.samples >= 8 && wi.acc < 0.48) dyn *= 0.40;
      else if (wi.samples >= 8 && wi.acc < 0.52) dyn *= 0.65;
      else if (wi.samples >= 8 && wi.acc >= 0.58) dyn *= 1.30;
      w *= dyn;
    }
    if (noisy[e.name] && Math.abs(coreDir) > 0.08 && (ed > 0) !== (coreDir > 0)) {
      w *= 0.15;
    } else if (noisy[e.name] && Math.abs(coreDir) > 0.08 && (ed > 0) === (coreDir > 0)) {
      w *= 0.85;
    }
    w *= (0.85 + Math.min(0.45, Math.abs(ed) * 0.45));
    num += w * ed;
    den += w;
    if (ed > 0.12) bullN++;
    else if (ed < -0.12) bearN++;
  });
  let dir = den ? num / den : 0;
  if (Math.abs(coreDir) > 0.05) {
    dir = dir * 0.55 + coreDir * 0.45;
  }
  const maj = Math.max(bullN, bearN);
  if (maj >= Math.ceil(valid.length * 0.55)) {
    const majDir = bullN > bearN ? 1 : -1;
    dir = dir * 0.50 + majDir * Math.min(0.50, 0.22 + 0.07 * maj) * 0.50;
  }
  const agree = valid.filter(e => {
    if (Math.abs(e.dir) < 0.1) return true;
    return (e.dir > 0) === (dir > 0);
  }).length / valid.length;
  if (agree < 0.50) dir *= 0.55;
  else if (agree < 0.60) dir *= 0.78;
  const strength = Math.min(1, Math.abs(dir) * 1.15) * (0.50 + 0.50 * agree);
  let prob = 0.5 + Math.sign(dir || 1) * strength * 0.36;
  if (Math.abs(dir) < 0.08) prob = 0.5 + dir * 0.45;
  prob = Math.max(0.15, Math.min(0.86, prob));
  return { dir, prob, agree, validCount: valid.length, engines: valid, bullN, bearN, coreDir };
}

// ═══════════════════════════════════════════
// ─── Signal ───
// ═══════════════════════════════════════════
function finalSignalAligned(signal, prob) {
  const p = Number(prob);
  if (!isFinite(p)) return 0.5;
  if (signal === 'SELL') return Math.max(0, Math.min(1, 1 - p));
  if (signal === 'BUY') return Math.max(0, Math.min(1, p));
  return 0.5;
}

function labSignal(ens, cfg) {
  const tf = (cfg && cfg.tf) || (typeof S !== 'undefined' && S.tf) || '15m';
  const minAgree = cfg.minAgree != null ? cfg.minAgree : 0.46;
  const minProb = cfg.minProb != null ? cfg.minProb : 0.49;
  if (ens.validCount < 2) {
    return { signal: 'NO_TRADE', reason: 'مدل معتبر کمتر از ۲', prob: ens.prob, agree: ens.agree };
  }
  const strongDir = Math.abs(ens.dir) >= 0.11;
  const softDir = Math.abs(ens.dir) >= 0.055;
  const goodAgree = ens.agree >= Math.min(minAgree, 0.44);
  const majority = ens.bullN != null && ens.bearN != null &&
                   Math.max(ens.bullN, ens.bearN) >= Math.ceil(ens.validCount * 0.42);
  if (ens.dir > 0.06 && (ens.prob >= minProb || (strongDir && goodAgree) || (softDir && majority))) {
    return { signal: 'BUY', reason: 'صعود · dir=' + ens.dir.toFixed(2), prob: ens.prob, agree: ens.agree };
  }
  if (ens.dir < -0.06 && (ens.prob <= (1 - minProb) || (strongDir && goodAgree) || (softDir && majority))) {
    return { signal: 'SELL', reason: 'نزول · dir=' + ens.dir.toFixed(2), prob: ens.prob, agree: ens.agree };
  }
  if (ens.agree >= 0.52 && ens.dir > 0.035) {
    return { signal: 'BUY', reason: 'توافق صعودی', prob: Math.max(ens.prob, 0.52), agree: ens.agree };
  }
  if (ens.agree >= 0.52 && ens.dir < -0.035) {
    return { signal: 'SELL', reason: 'توافق نزولی', prob: Math.min(ens.prob, 0.48), agree: ens.agree };
  }
  if (ens.agree < minAgree && Math.abs(ens.dir) < 0.045) {
    return { signal: 'WAIT', reason: 'توافق/جهت ضعیف', prob: ens.prob, agree: ens.agree };
  }
  if (ens.dir > 0.045) {
    return { signal: 'BUY', reason: 'تمایل صعودی خفیف', prob: Math.max(ens.prob, 0.51), agree: ens.agree };
  }
  if (ens.dir < -0.045) {
    return { signal: 'SELL', reason: 'تمایل نزولی خفیف', prob: Math.min(ens.prob, 0.49), agree: ens.agree };
  }
  return { signal: 'HOLD', reason: 'بازار خنثی واقعی', prob: ens.prob, agree: ens.agree };
}

// ═══════════════════════════════════════════
// ─── Confidence ───
// ═══════════════════════════════════════════
function computeConfidence(ens, sig, data, engines, wf) {
  let score = 0;
  const checks = [];
  const dirMag = Math.abs(ens.dir || 0);
  const agreeScore = (ens.agree || 0) * 22;
  score += agreeScore;
  checks.push({ name: 'توافق موتورها', value: Math.round(agreeScore), ok: (ens.agree || 0) >= 0.6 });
  const dirScore = Math.min(18, dirMag * 30);
  score += dirScore;
  checks.push({ name: 'قدرت جهت', value: Math.round(dirScore), ok: dirMag >= 0.25 });
  let mtfScore = 0;
  try {
    const adv2 = buildAdvancedTA2(data);
    if (adv2 && adv2.mtf && adv2.mtf.results) {
      const d = sig.signal === 'BUY' ? 'up' : sig.signal === 'SELL' ? 'dn' : 'neutral';
      const aligned = adv2.mtf.results.filter(r => r.sig === d).length;
      mtfScore = (aligned / Math.max(1, adv2.mtf.results.length)) * 18;
      checks.push({ name: 'هم‌راستایی MTF', value: Math.round(mtfScore), ok: aligned >= 2 });
    }
  } catch (e) {}
  score += mtfScore;
  let adxScore = 0;
  try {
    const adx = engRegime(data);
    if (adx && adx.detail) {
      const match = adx.detail.match(/ADX=([\d.]+)/);
      if (match) {
        const adxVal = parseFloat(match[1]);
        adxScore = Math.min(14, (adxVal / 50) * 14);
        checks.push({ name: 'قدرت روند (ADX)', value: Math.round(adxScore), ok: adxVal > 25 });
      }
    }
  } catch (e) {}
  score += adxScore;
  let rsiScore = 10;
  try {
    const closes = data.map(c => c.close);
    const rsiArr = labRSI(closes, 14);
    const lastRsi = rsiArr[rsiArr.length - 1] || 50;
    if (sig.signal === 'BUY' && lastRsi > 72) {
      rsiScore = 2;
      checks.push({ name: 'نبود اشباع', value: 2, ok: false });
    } else if (sig.signal === 'SELL' && lastRsi < 28) {
      rsiScore = 2;
      checks.push({ name: 'نبود اشباع', value: 2, ok: false });
    } else {
      checks.push({ name: 'نبود اشباع', value: 10, ok: true });
    }
  } catch (e) {}
  score += rsiScore;
  let volScore = 0;
  try {
    const vol = engVolume(data);
    if (vol && Math.abs(vol.dir) > 0.2) {
      volScore = 8;
      checks.push({ name: 'تأیید حجم', value: 8, ok: true });
    } else {
      checks.push({ name: 'تأیید حجم', value: 0, ok: false });
    }
  } catch (e) {}
  score += volScore;
  let wfScore = 0;
  const oosAcc = (wf && wf.formalAcc != null) ? wf.formalAcc : (wf && wf.acc != null ? wf.acc : null);
  const oosN = (wf && wf.formalN != null) ? wf.formalN : (wf && wf.samples != null ? wf.samples : 0);
  const oosEdge = (wf && wf.edgeVsBaseline != null) ? wf.edgeVsBaseline : null;
  if (oosAcc != null && oosN >= 20) {
    if (oosAcc >= 0.55) wfScore = Math.min(12, (oosAcc - 0.5) * 45);
    else if (oosAcc >= 0.52) wfScore = 4;
    else if (oosAcc < 0.48) wfScore = -8;
    else wfScore = 0;
    if (oosEdge != null && oosEdge < -0.05) wfScore -= 6;
    else if (oosEdge != null && oosEdge > 0.03) wfScore += 3;
    checks.push({
      name: 'دقت WF (OOS)',
      value: Math.max(0, Math.round(wfScore + 8)),
      ok: oosAcc >= 0.52 && (oosEdge == null || oosEdge >= -0.03),
      detail: 'acc=' + (oosAcc * 100).toFixed(1) + '%' +
        (oosEdge != null ? ' · edge=' + (oosEdge * 100).toFixed(1) + '%' : '')
    });
  } else {
    checks.push({ name: 'دقت WF (OOS)', value: 0, ok: false, detail: 'نمونه ناکافی' });
  }
  score += wfScore;
  let finalScore = Math.round(score);
  
  const tfNow = (typeof S !== 'undefined' && S.tf) || '15m';
  const isHighTF = (tfNow === '15m' || tfNow === '1h');
  
  if (dirMag < 0.35) finalScore = Math.min(finalScore, 82);
  if (dirMag < 0.22) finalScore = Math.min(finalScore, 72);
  if (oosAcc != null && oosAcc < 0.50) finalScore = Math.min(finalScore, isHighTF ? 85 : 72);
  if (oosAcc != null && oosAcc < 0.46) finalScore = Math.min(finalScore, isHighTF ? 75 : 62);
  if (oosEdge != null && oosEdge < -0.08) finalScore = Math.min(finalScore, isHighTF ? 70 : 58);
  
  let hardCap = 85;
  if (oosAcc != null && oosAcc < 0.48 && oosN >= 20) hardCap = Math.min(hardCap, isHighTF ? 82 : 72);
  if (oosAcc != null && oosAcc < 0.45 && oosN >= 20) hardCap = Math.min(hardCap, isHighTF ? 78 : 65);
  
  try {
    if (window.QualityMode && window.QualityMode.enabled) hardCap = Math.min(hardCap, 78);
  } catch (e) {}
  
  finalScore = Math.max(0, Math.min(hardCap, finalScore));
  let level = 'ضعیف';
  if (finalScore >= 70) level = 'قوی';
  else if (finalScore >= 55) level = 'متوسط';
  return {
    score: finalScore, level, checks,
    isValid: finalScore >= 40 && sig.signal !== 'HOLD' && sig.signal !== 'WAIT' && dirMag >= 0.05
  };
}

// ═══════════════════════════════════════════
// ─── computeUnifiedSignal ───
// ═══════════════════════════════════════════
function computeUnifiedSignal(ens, sig, engines, currentPrice, forecast, data, wf) {
  const dir = ens.dir || 0;
  const tfNow = (typeof S !== 'undefined' && S.tf) || '15m';
  const symNow = (typeof S !== 'undefined' && S.symbol) || 'BTCUSDT';
  if (LAB.stickySymbol && LAB.stickySymbol !== symNow) {
    LAB.stickyDir = 0; LAB.stickyLabel = 'neutral'; LAB.stickyVotes = 0;
  }
  LAB.stickySymbol = symNow;
  const highTF = (tfNow === '30m' || tfNow === '1h' || tfNow === '4h' || tfNow === '1d');
  const flipNeed = highTF ? 0.28 : 0.22;
  const softNeed = highTF ? 0.12 : 0.09;
  const holdBars = highTF ? 4 : 3;
  let rawLabel = dir > softNeed ? 'bullish' : dir < -softNeed ? 'bearish' : 'neutral';
  if (LAB.stickyTf && LAB.stickyTf !== tfNow) {
    LAB.stickyDir = 0; LAB.stickyLabel = 'neutral'; LAB.stickyVotes = 0;
  }
  LAB.stickyTf = tfNow;
  let direction = rawLabel;
  let softDirection = rawLabel;
  if (LAB.stickyLabel && LAB.stickyLabel !== 'neutral') {
    if (rawLabel === LAB.stickyLabel || rawLabel === 'neutral') {
      direction = LAB.stickyLabel;
      softDirection = LAB.stickyLabel;
      LAB.stickyVotes = 0;
      LAB.stickyDir = LAB.stickyDir * 0.7 + dir * 0.3;
    } else {
      LAB.stickyVotes = (LAB.stickyVotes || 0) + 1;
      if (Math.abs(dir) >= flipNeed && LAB.stickyVotes >= holdBars) {
        direction = rawLabel;
        softDirection = rawLabel;
        LAB.stickyLabel = rawLabel;
        LAB.stickyDir = dir;
        LAB.stickyVotes = 0;
        LAB.stickySince = Date.now();
      } else {
        direction = LAB.stickyLabel;
        softDirection = LAB.stickyLabel;
      }
    }
  } else if (rawLabel !== 'neutral' && Math.abs(dir) >= softNeed) {
    LAB.stickyLabel = rawLabel;
    LAB.stickyDir = dir;
    LAB.stickySince = Date.now();
    LAB.stickyVotes = 0;
    direction = rawLabel;
    softDirection = rawLabel;
  }
  if (Math.abs(dir) < (highTF ? 0.12 : 0.08) && LAB.stickyLabel !== 'neutral') {
    direction = LAB.stickyLabel;
    softDirection = LAB.stickyLabel;
  }
  let target = currentPrice;
  if (forecast && forecast.length > 0) {
    if (direction === 'bullish' || (direction === 'neutral' && softDirection === 'bullish')) {
      target = Math.max(...forecast.map(c => c.close));
    } else if (direction === 'bearish' || (direction === 'neutral' && softDirection === 'bearish')) {
      target = Math.min(...forecast.map(c => c.close));
    } else {
      target = forecast[forecast.length - 1].close;
    }
  }
  const confidence = computeConfidence(ens, sig, data, engines, wf);
  let finalSignal = sig.signal;
  let reason = sig.reason;
  if (!confidence.isValid && confidence.score < 36 &&
      sig.signal !== 'HOLD' && sig.signal !== 'WAIT' && sig.signal !== 'NO_TRADE') {
    finalSignal = 'HOLD';
    reason = 'اطمینان خیلی کم (' + confidence.score + '/100) · ' + confidence.level;
  }
  if (wf && wf.edgeVsBaseline != null && wf.edgeVsBaseline < -0.18 &&
      (finalSignal === 'BUY' || finalSignal === 'SELL')) {
    finalSignal = 'WAIT';
    reason = 'لبه OOS خیلی منفی (' + (wf.edgeVsBaseline * 100).toFixed(1) + '%) · موقتاً WAIT';
  }
  return {
    signal: finalSignal, direction, softDirection, dir,
    probability: sig.prob, agreement: ens.agree,
    confidence: Math.round(Number(confidence.score) || 0),
    confidenceLevel: confidence.level,
    confidenceChecks: confidence.checks,
    target, currentPrice, forecast: forecast || [], bands: null,
    buy: ens.bullN || 0, sell: ens.bearN || 0,
    hold: (ens.validCount || 0) - (ens.bullN || 0) - (ens.bearN || 0),
    total: ens.validCount || 0,
    engines: engines.map(e => ({ name: e.name, valid: e.valid, dir: e.dir, prob: e.prob, detail: e.detail })),
    engineWeights: LAB.engineWeights || {},
    reason, version: LAB.cfg.version, ts: Date.now(), symbol: S.symbol
  };
}

// ═══════════════════════════════════════════
// Walk-Forward با کش هوشمند + محدودسازی اندازه داده
// ═══════════════════════════════════════════
function labWalkForward(data, tfOverride, opts = {}) {
  if (!data || data.length < 80) {
    return { samples: 0, acc: null, note: 'نمونه ناکافی' };
  }
  if (data.length > 400) data = data.slice(-400);

  const tf = tfOverride || S.tf || '15m';
  const len = data.length;
  const cacheKey = `wf_${tf}_${len}_${data[len-1].time}`;

  const cached = wfCacheGet(cacheKey);
  if (cached) return cached;

  const trainSize = Math.min(100, Math.max(50, Math.floor(len * 0.6)));
  const testSize  = Math.max(10, Math.floor(len * 0.1));
  const step      = Math.max(2, Math.floor(len * 0.03));

  let hits = 0, total = 0, tp = 0, fp = 0, fn = 0;
  const start = Math.max(70, len - 40);

  for (let i = start; i < len - 1; i++) {
    const window = data.slice(0, i + 1);
    if (window.length < 60) continue;

    const engList = [
      engTechnical(window), engStructure(window), engVolume(window),
      engRegime(window), engStatistical(window)
    ];
    const ens = labEnsemble(engList);
    if (ens.validCount < 3 || Math.abs(ens.dir) < 0.12) continue;

    const predUp = ens.dir > 0;
    const actual = data[i + 1].close > data[i].close;
    total++;
    if (predUp === actual) hits++;
    if (predUp && actual) tp++;
    if (predUp && !actual) fp++;
    if (!predUp && actual) fn++;
  }

  const acc = total ? hits / total : null;
  let precision = (tp + fp) ? tp / (tp + fp) : null;
  const recall = (tp + fn) ? tp / (tp + fn) : null;
  const f1 = (precision != null && recall != null && (precision + recall))
    ? 2 * precision * recall / (precision + recall) : null;

  let formalAcc = null, formalN = 0, edgeVsBaseline = null, formalStatus = null;
  const formalKey = `formal_${cacheKey}`;
  const cachedFormal = wfCacheGet(formalKey);

  if (cachedFormal) {
    ({ formalAcc, formalN, edgeVsBaseline, formalStatus } = cachedFormal);
  } else if (!opts.skipFormal && !(window.__heavyPeek && window.__heavyPeek() && window.__heavyPeek() !== 'lab-wf')) {
    // formal WF فقط وقتی سیستم آزاد است — همان پارامترها، دقت یکسان
    try {
      if (typeof window.__heavyAcquire === 'function') {
        // non-blocking: اگر قفل نبود سریع بگیر
      }
      const formal = runWalkForward(data, { horizon: 1, trainSize, testSize, step, tf });
      if (formal && formal.ok && formal.summary) {
        formalAcc = formal.summary.accuracy;
        formalN = formal.summary.samples || 0;
        edgeVsBaseline = formal.summary.edgeVsAlwaysUp;
        precision = formal.summary.precision || precision;
        formalStatus = formal.audit ? formal.audit.status : null;
        WF_STATE.last = formal;
        LAB.formalWF = formal.summary;
        wfCacheSet(formalKey, { formalAcc, formalN, edgeVsBaseline, formalStatus });
      }
    } catch (e) {}
  }

  const useAcc = (formalAcc != null && formalN >= 20) ? formalAcc : acc;
  const useN = (formalAcc != null && formalN >= 20) ? formalN : total;
  const result = {
    samples: useN, acc: useAcc, precision, recall, f1,
    formalAcc, formalN, edgeVsBaseline, formalStatus,
    quickAcc: acc, quickN: total,
    note: useN < 20 ? 'نمونه کم · اطمینان پایین' : 'OOS Walk-Forward'
  };

  wfCacheSet(cacheKey, result);
  return result;
}

// ═══════════════════════════════════════════
// Scheduler (hang-proof با watchdog)
// ═══════════════════════════════════════════
export function startBtScheduler() {
  if (LAB._btScheduler) return;
  console.log('[BT] 🚀 Scheduler started · every 45s');
  LAB._btScheduler = setInterval(async () => {
    if (document.hidden) return;
    if (window.__labBusy || _labRunBusy || window.__btRunning) return;
    if (Date.now() - LAB._btLastRun < 40000) return;
    LAB._btLastRun = Date.now();
    window.__btRunning = true;
    const watchdog = setTimeout(() => {
      if (window.__btRunning) {
        console.warn('[BT] ⚠️ watchdog: releasing stuck __btRunning');
        window.__btRunning = false;
      }
    }, 60000);
    try {
      S.btBestMap = S.btBestMap || {};
      const changed = [];
      for (const tf of BT_TFS) {
        if (window.__labBusy || _labRunBusy) break;
        try {
          const candles = await labLoadTF(tf, true);
          if (!candles || candles.length < 100) continue;
          const wf = labWalkForward(candles, tf);
          if (wf && wf.acc != null) {
            const prev = S.btBestMap[tf];
            const isNew = !prev || Math.abs((prev.acc || 0) - wf.acc) > 0.008;
            S.btBestMap[tf] = { acc: wf.acc, samples: wf.samples, edge: wf.edgeVsBaseline, ts: Date.now() };
            if (isNew) changed.push(tf + ':' + (wf.acc * 100).toFixed(1) + '%');
          }
          await new Promise(r => setTimeout(r, 220));
        } catch (e) {}
      }
      window.__btBestMap = S.btBestMap;
      if (changed.length > 0) console.log('[BT] ✅ refreshed · changed:', changed.join(' | '));
      else console.log('[BT] ✅ refreshed · no change');
    } catch (e) {
      console.warn('[BT] scheduler error', e);
    } finally {
      clearTimeout(watchdog);
      window.__btRunning = false;
    }
  }, 90000);
}

export function stopBtScheduler() {
  if (LAB._btScheduler) {
    clearInterval(LAB._btScheduler);
    LAB._btScheduler = null;
    window.__btRunning = false;
    LAB._btLastRun = 0;
    console.log('[BT] ⏹️ Scheduler stopped');
  }
}

// ═══════════════════════════════════════════
// ─── Ledger ───
// ═══════════════════════════════════════════
function labLedgerLoad() {
  try { return JSON.parse(localStorage.getItem('btc_lab_ledger') || '[]'); }
  catch (e) { return []; }
}
function labLedgerSave(row) {
  const L = labLedgerLoad();
  L.unshift(row);
  while (L.length > 50) L.pop();
  localStorage.setItem('btc_lab_ledger', JSON.stringify(L));
}
function labLedgerRender() {
  const L = labLedgerLoad();
  const el = document.getElementById('labLedger');
  if (!el) return;
  el.innerHTML = L.slice(0, 12).map(r => `<tr>
    <td>${new Date(r.ts).toLocaleString('fa-IR', { hour: '2-digit', minute: '2-digit', day: '2-digit', month: '2-digit' })}</td>
    <td class="${r.signal === 'BUY' ? 'sig-buy' : r.signal === 'SELL' ? 'sig-sell' : ''}">${r.signal}</td>
    <td>${(r.prob * 100).toFixed(0)}%</td>
    <td>${r.result || '—'}</td>
  </tr>`).join('') || '<tr><td colspan="4">خالی</td></tr>';
}

// ═══════════════════════════════════════════
// ─── Chart (chart-safe) ───
// ═══════════════════════════════════════════
function labRenderChart(hist, forecast, bands, confPct) {
  if (typeof window !== 'undefined' && window.__labChartDisposing) return;
  const el = document.getElementById('labChart');
  if (!el) return;
  const dark = document.documentElement.getAttribute('data-theme') !== 'light';

  if (LAB.chart && LAB.series && LAB.predSeries && !window.__labChartDisposing) {
    try {
      const histClean = (hist || []).filter(c =>
        c && Number.isFinite(+c.time) && Number.isFinite(+c.open) &&
        Number.isFinite(+c.high) && Number.isFinite(+c.low) && Number.isFinite(+c.close)
      );
      const histSlice = histClean.slice(-80);
      const lastHistT = histSlice.length ? Math.floor(+histSlice[histSlice.length - 1].time) : 0;
      const fcClean = (forecast || []).filter(c =>
        c && c.time != null && Number.isFinite(+c.time) &&
        Number.isFinite(+c.open) && Number.isFinite(+c.high) &&
        Number.isFinite(+c.low) && Number.isFinite(+c.close) &&
        Math.floor(+c.time) > lastHistT
      );

      if (histSlice.length) {
        const safeHist = histSlice.filter(c => c && c.time != null && !isNaN(c.open) && !isNaN(c.close));
        if (safeHist.length > 0) LAB.series.setData(safeHist);
      }
      if (fcClean.length) {
        const safeFc = fcClean.map(c => ({
          time: Math.floor(+c.time),
          open: +c.open, high: +c.high, low: +c.low, close: +c.close
        })).filter(c => c && c.time != null && !isNaN(c.open) && !isNaN(c.close));
        if (safeFc.length > 0) LAB.predSeries.setData(safeFc);
      }

      if (bands && bands.upper && LAB.bandUpper && LAB.bandLower) {
        try {
          const validUpper = bands.upper.filter(p => p && Number.isFinite(+p.value) && Number.isFinite(+p.time))
            .map(p => ({ time: Math.floor(+p.time), value: +p.value }));
          const validLower = (bands.lower || []).filter(p => p && Number.isFinite(+p.value) && Number.isFinite(+p.time))
            .map(p => ({ time: Math.floor(+p.time), value: +p.value }));
          if (validUpper.length > 0) LAB.bandUpper.setData(validUpper);
          if (validLower.length > 0) LAB.bandLower.setData(validLower);
        } catch (e) {}
      }

      if (histSlice.length) {
        try {
          const confLabel = confPct != null ? ' ┃ ' + Math.round(Number(confPct)) + '%' : '';
          LAB.series.setMarkers([{
            time: Math.floor(+histSlice[histSlice.length - 1].time),
            position: 'aboveBar', color: '#d4a72c', shape: 'arrowDown',
            text: '┃ پیش‌بینی' + confLabel
          }]);
        } catch (e) {}
      }

      try {
        if (LAB.qualityLine && fcClean.length >= 2) {
          const confQ = Math.round(confPct != null ? confPct : 60);
          const highs = fcClean.map(c => +c.high || +c.close).filter(Number.isFinite);
          const lows = fcClean.map(c => +c.low || +c.close).filter(Number.isFinite);
          const amp = Math.max(1e-8, ((Math.max(...highs) - Math.min(...lows))) * 0.08);
          const qData = fcClean.map((c, i) => ({
            time: Math.floor(+c.time),
            value: +c.close + Math.sin(i * 1.15) * amp * (0.6 + 0.4 * (confQ / 100))
          })).filter(p => Number.isFinite(p.value) && Number.isFinite(p.time));
          if (qData.length >= 2) LAB.qualityLine.setData(qData);
        }
      } catch (e) {}

      try {
        const w = el.clientWidth || el.parentElement?.clientWidth || 0;
        if (w > 50) LAB.chart.applyOptions({ width: w, height: Math.max(220, el.clientHeight || 300) });
      } catch (e) {}

      return;
    } catch (e) {
      try { LAB.chart.remove(); } catch (e2) {}
      LAB.chart = null;
      LAB.series = null;
      LAB.predSeries = null;
      LAB.bandUpper = null;
      LAB.bandLower = null;
      LAB.qualityLine = null;
    }
  }

  const chartW = Math.max(280, el.clientWidth || el.parentElement?.clientWidth || 560);
  const chartH = Math.max(220, el.clientHeight || 300);
  LAB.chart = LightweightCharts.createChart(el, {
    layout: {
      background: { type: 'solid', color: dark ? '#0d1117' : '#ffffff' },
      textColor: dark ? '#8b949e' : '#656d76',
      fontSize: 11
    },
    grid: {
      vertLines: { color: dark ? '#21262d' : '#eaeef2' },
      horzLines: { color: dark ? '#21262d' : '#eaeef2' }
    },
    rightPriceScale: { borderColor: dark ? '#30363d' : '#d0d7de' },
    timeScale: { timeVisible: true, rightOffset: 20, barSpacing: 12, minBarSpacing: 5 },
    width: chartW,
    height: chartH
  });
  LAB.series = LAB.chart.addCandlestickSeries({
    upColor: '#26a69a', downColor: '#ef5350',
    borderUpColor: '#26a69a', borderDownColor: '#ef5350',
    wickUpColor: '#26a69a', wickDownColor: '#ef5350',
    borderVisible: true, wickVisible: true
  });
  LAB.predSeries = LAB.chart.addCandlestickSeries({
    upColor: '#26a69a', downColor: '#ef5350',
    borderUpColor: '#1b8a7f', borderDownColor: '#c62828',
    wickUpColor: '#26a69a', wickDownColor: '#ef5350',
    borderVisible: true, wickVisible: true
  });
  try { window.__labPredSeries = LAB.predSeries; } catch (e) {}

  const histClean = (hist || []).filter(c =>
    c && Number.isFinite(+c.time) && Number.isFinite(+c.open) &&
    Number.isFinite(+c.high) && Number.isFinite(+c.low) && Number.isFinite(+c.close)
  );
  const histSlice = histClean.slice(-80);
  if (histSlice.length > 0) {
    const safeHist = histSlice.filter(c => c && c.time != null && !isNaN(c.open) && !isNaN(c.close));
    if (safeHist.length > 0) LAB.series.setData(safeHist);
  }
  const lastHistT = histSlice.length ? Math.floor(+histSlice[histSlice.length - 1].time) : 0;
  const fcClean = (forecast || []).filter(c =>
    c && c.time != null && Number.isFinite(+c.time) &&
    Number.isFinite(+c.open) && Number.isFinite(+c.high) &&
    Number.isFinite(+c.low) && Number.isFinite(+c.close) &&
    Math.floor(+c.time) > lastHistT
  );
  if (fcClean.length) {
    const safeFc = fcClean.map(c => {
      var o = +c.open, cl = +c.close, h = +c.high, l = +c.low;
      if (cl === o) cl = o + Math.abs(o) * 1e-6;
      return {
        time: Math.floor(+c.time),
        open: o,
        close: cl,
        high: Math.max(h, o, cl),
        low: Math.min(l, o, cl)
      };
    }).filter(c => c && c.time != null && !isNaN(c.open) && !isNaN(c.close));
    if (safeFc.length > 0) LAB.predSeries.setData(safeFc);
  }
  if (bands && bands.upper && bands.upper.length) {
    try {
      const validUpper = bands.upper.filter(p => p && Number.isFinite(+p.value) && Number.isFinite(+p.time))
        .map(p => ({ time: Math.floor(+p.time), value: +p.value }));
      const validLower = (bands.lower || []).filter(p => p && Number.isFinite(+p.value) && Number.isFinite(+p.time))
        .map(p => ({ time: Math.floor(+p.time), value: +p.value }));
      if (validUpper.length > 0 && validLower.length > 0) {
        LAB.bandUpper = LAB.chart.addLineSeries({
          color: 'rgba(212, 167, 44, 0.7)', lineWidth: 1, lineStyle: 2,
          lastValueVisible: true, priceLineVisible: false, title: 'Upper'
        });
        LAB.bandLower = LAB.chart.addLineSeries({
          color: 'rgba(212, 167, 44, 0.7)', lineWidth: 1, lineStyle: 2,
          lastValueVisible: true, priceLineVisible: false, title: 'Lower'
        });
        LAB.bandUpper.setData(validUpper);
        LAB.bandLower.setData(validLower);
      }
    } catch (e) {}
  }
  if (histSlice.length) {
    try {
      const confLabel = confPct != null ? ' ┃ ' + Math.round(Number(confPct)) + '%' : '';
      LAB.series.setMarkers([{
        time: Math.floor(+histSlice[histSlice.length - 1].time),
        position: 'aboveBar', color: '#d4a72c', shape: 'arrowDown',
        text: '┃ پیش‌بینی' + confLabel
      }]);
    } catch (e) {}
  }
  if (histSlice.length && fcClean.length) {
    try {
      let hi = -Infinity, lo = Infinity;
      histSlice.forEach(c => { hi = Math.max(hi, +c.high); lo = Math.min(lo, +c.low); });
      fcClean.forEach(c => { hi = Math.max(hi, +c.high); lo = Math.min(lo, +c.low); });
      if (bands && bands.upper) {
        bands.upper.forEach(p => { if (Number.isFinite(+p.value)) hi = Math.max(hi, +p.value); });
        (bands.lower || []).forEach(p => { if (Number.isFinite(+p.value)) lo = Math.min(lo, +p.value); });
      }
      if (Number.isFinite(hi) && Number.isFinite(lo)) {
        const pad = (hi - lo) * 0.05;
        const lastT = Math.floor(+histSlice[histSlice.length - 1].time);
        LAB.vline = LAB.chart.addLineSeries({
          color: '#d4a72c', lineWidth: 2, lineStyle: 0,
          lastValueVisible: false, priceLineVisible: false, crosshairMarkerVisible: false
        });
        LAB.vline.setData([
          { time: lastT, value: lo - pad },
          { time: lastT, value: hi + pad }
        ]);
      }
    } catch (e) {}
  }
  try {
    if (window.S.labSignal && window.S.labSignal.liquidationZones) {
      const zones = window.S.labSignal.liquidationZones;
      const lastT = histSlice.length ? Math.floor(+histSlice[histSlice.length - 1].time) : 0;
      zones.forEach(z => {
        if (!Number.isFinite(z.price)) return;
        const color = z.side === 'LONG' ? 'rgba(239, 83, 80, 0.5)' : 'rgba(38, 166, 154, 0.5)';
        const line = LAB.chart.addLineSeries({
          color, lineWidth: 1, lineStyle: 2,
          lastValueVisible: true, priceLineVisible: false,
          title: z.side + ' ' + (z.distance_pct || 0).toFixed(1) + '%'
        });
        const endT = fcClean.length ? Math.floor(+fcClean[fcClean.length - 1].time) : lastT + 3600;
        line.setData([{ time: lastT, value: z.price }, { time: endT, value: z.price }]);
      });
    }
  } catch (e) {}
  try {
    if (LAB.qualityLine) {
      try { LAB.chart.removeSeries(LAB.qualityLine); } catch (e) {}
      LAB.qualityLine = null;
    }
    const fcQ = (forecast || []).filter(c =>
      c && c.time != null && Number.isFinite(+c.time) &&
      Number.isFinite(+c.close) && Number.isFinite(+c.open)
    );
    if (fcQ.length >= 2) {
      const confQ = Math.round(confPct != null ? confPct : 60);
      const bullQ = fcQ[fcQ.length - 1].close >= fcQ[0].open;
      LAB.qualityLine = LAB.chart.addLineSeries({
        color: bullQ ? 'rgba(38,166,154,0.95)' : 'rgba(239,83,80,0.95)',
        lineWidth: 3, lastValueVisible: true, priceLineVisible: false,
        title: (bullQ ? 'صعودی ' : 'نزولی ') + Math.round(Number(confQ) || 0) + '%'
      });
      const highs = fcQ.map(c => +c.high || +c.close).filter(Number.isFinite);
      const lows = fcQ.map(c => +c.low || +c.close).filter(Number.isFinite);
      const amp = Math.max(1e-8, ((Math.max(...highs) - Math.min(...lows))) * 0.08);
      const qData = fcQ.map((c, i) => ({
        time: Math.floor(+c.time),
        value: +c.close + Math.sin(i * 1.15) * amp * (0.6 + 0.4 * (confQ / 100))
      })).filter(p => Number.isFinite(p.value) && Number.isFinite(p.time));
      if (qData.length >= 2) LAB.qualityLine.setData(qData);
    }
  } catch (eQ) {}
  const predLen = fcClean.length;
  const totalLen = histSlice.length + predLen;
  if (histSlice.length > 0) {
    const visibleHist = Math.min(60, histSlice.length);
    try {
      LAB.chart.timeScale().setVisibleLogicalRange({
        from: histSlice.length - visibleHist,
        to: totalLen + 3
      });
    } catch (e) {}
  } else {
    try { LAB.chart.timeScale().fitContent(); } catch (e) {}
  }

  const chartRef = LAB.chart;
  setTimeout(() => {
    try {
      if (!LAB.chart || LAB.chart !== chartRef || !el) return;
      if (typeof window !== 'undefined' && window.__labChartDisposing) return;
      const w = Math.max(280, el.clientWidth || el.parentElement?.clientWidth || chartW);
      const h = Math.max(220, el.clientHeight || chartH);
      LAB.chart.applyOptions({ width: w, height: h });
      if (histSlice.length > 0) {
        const visibleHist = Math.min(60, histSlice.length);
        LAB.chart.timeScale().setVisibleLogicalRange({
          from: histSlice.length - visibleHist,
          to: totalLen + 3
        });
      } else {
        LAB.chart.timeScale().fitContent();
      }
    } catch (eR) {}
  }, 150);
}

// ═══════════════════════════════════════════
// ─── Load candles (hang-proof + CACHE + fast timeout) ───
// ═══════════════════════════════════════════
async function labLoadTF(tf, forceFresh = false) {
  const sym = S.symbol || 'BTCUSDT';
  tf = tf || S.tf || '15m';

  // ⚡ اول حافظه زنده — بدون شبکه (دقت قیمت لایو حفظ می‌شود)
  if (!forceFresh && tf === S.tf && S.candles && S.candles.length > 50) {
    LAB.forceSym = null;
    return S.candles;
  }
  
  // 🆕 کش session
  const cacheKey = `lab_candles_${sym}_${tf}`;
  const lastTime = S.candles && S.candles.length > 0 ? S.candles[S.candles.length - 1].time : 0;
  
  if (!forceFresh) {
    try {
      const cached = sessionStorage.getItem(cacheKey);
      if (cached) {
        const parsed = JSON.parse(cached);
        if (parsed.lastTime === lastTime && parsed.candles && parsed.candles.length > 50) {
          return parsed.candles;
        }
      }
    } catch (e) {}
  }
  
  try {
    const limit = 300;
    const q = 'symbol=' + sym + '&interval=' + tf + '&limit=' + limit;
    const urls = [
      'https://fapi.binance.com/fapi/v1/klines?' + q,
      'https://data-api.binance.vision/api/v3/klines?' + q,
      'https://api.binance.com/api/v3/klines?' + q
    ];
    for (const u of urls) {
      const ctrl = new AbortController();
      // 🆕 timeout کوتاه‌تر (3s) برای سرعت بالاتر
      const tid = setTimeout(() => ctrl.abort(), 2000);
      try {
        const r = await fetch(u, { cache: 'no-store', signal: ctrl.signal });
        if (!r.ok) continue;
        const d = await r.json();
        if (!Array.isArray(d) || !d.length) continue;
        let candles = d.map(k => ({
          time: Math.floor(k[0] / 1000),
          open: +k[1], high: +k[2], low: +k[3], close: +k[4], volume: +k[5]
        }));
        if (S.last > 0 && candles.length) {
          const off = S.last - candles[candles.length - 1].close;
          if (Math.abs(off) > 0.5) {
            candles = candles.map(c => ({
              ...c,
              open: c.open + off, high: c.high + off,
              low: c.low + off, close: c.close + off
            }));
          }
        }
        LAB.forceSym = null;
        // 🆕 ذخیره در کش
        try {
          sessionStorage.setItem(cacheKey, JSON.stringify({
            lastTime: candles[candles.length - 1].time,
            candles: candles
          }));
        } catch (e) {}
        console.log('📦 Lab TF loaded:', tf, '· n=', candles.length, forceFresh ? '(fresh)' : '');
        return candles;
      } catch (e) {
        // abort یا شبکه → برو URL بعدی
      } finally {
        clearTimeout(tid);
      }
    }
  } catch (e) {}
  LAB.forceSym = null;
  return (S.candles && S.candles.length > 50) ? S.candles : [];
}

// ═══════════════════════════════════════════
// ─── labCfg ───
// ═══════════════════════════════════════════
function labCfg() {
  const ma = document.getElementById('labMinAgree');
  const mp = document.getElementById('labMinProb');
  const hz = document.getElementById('labHorizon');
  if (ma) LAB.cfg.minAgree = parseFloat(ma.value) || 0.50;
  if (mp) LAB.cfg.minProb = parseFloat(mp.value) || 0.52;
  if (hz) LAB.cfg.horizon = parseInt(hz.value, 10) || 8;
  return LAB.cfg;
}

// ═══════════════════════════════════════════
// ─── Open / Close ───
// ═══════════════════════════════════════════
export function openLab() {
  const modal = document.getElementById('labModal');
  if (!modal) { toast('مودال Lab پیدا نشد', 'er'); return; }
  // ۱) مودال فوری — بدون انتظار شبکه
  modal.classList.add('open');
  window.__labChartActive = true;
  window.__labChartDisposing = false;
  try { initStrictQualityUI && initStrictQualityUI(); } catch (_i) {}
  try { refreshMetaStatus(); } catch (_e) {}

  const labTF = document.getElementById('labTF');
  if (labTF && S.tf) {
    const opts = Array.from(labTF.options || []).map(o => o.value);
    if (opts.includes(S.tf)) labTF.value = S.tf;
  }
  const base = (S.symbol || 'BTCUSDT').replace('USDT', '');
  const t = document.getElementById('labTitle');
  if (t) t.textContent = '🔬 آزمایشگاه پیش‌بینی ' + base + ' · ' + (S.tf || '') + ' · چندموتوره';
  LAB.forceSym = S.symbol;
  LAB.fastOpen = true;

  // ۲) اگر نتیجه قبلی هست، فوری روی UI بکش (حس لود آنی)
  try {
    if (LAB.lastResult && LAB.lastResult.unified) {
      const u = LAB.lastResult.unified;
      const box = document.getElementById('labSignal');
      if (box && u.signal) {
        const sigCls = u.signal === 'BUY' ? 'BUY' : u.signal === 'SELL' ? 'SELL' : 'HOLD';
        box.className = 'sig-box ' + sigCls;
        if (!box.innerHTML || box.innerHTML.indexOf('در حال') >= 0) {
          box.innerHTML = '<div class="sig-label">' + u.signal +
            ' <span style="font-size:14px;opacity:0.9">' + Math.round(Number(u.confidence) || 0) + '</span></div>' +
            '<div class="sig-meta" style="opacity:.75">نتیجه قبلی · در حال تازه‌سازی…</div>';
        }
      }
    } else {
      const box = document.getElementById('labSignal');
      if (box && !box.innerHTML) {
        box.className = 'sig-box HOLD';
        box.innerHTML = '<div class="sig-label">…</div><div class="sig-meta">در حال محاسبه موتورها</div>';
      }
    }
  } catch (ePaint) {}

  // ۳) scheduler بک‌تست را با تأخیر شروع کن تا UI قفل نشود
  if (!LAB._btScheduler) {
    setTimeout(function () {
      try { if (!LAB._btScheduler) startBtScheduler(); } catch (e) {}
    }, 8000);
  }

  // ۴) labRun بعد از paint فریم — مسیر سنگین را از کلیک جدا کن
  requestAnimationFrame(function () {
    try { labRun(); } catch (e) { console.warn('labRun open', e); }
  });
}


// ─── Meta-Ensemble UI Status ───
export function refreshMetaStatus() {
  try {
    const st = (typeof getMetaStatus === 'function') ? getMetaStatus() : (window.getMetaStatus && window.getMetaStatus());
    const readyEl = document.getElementById('metaReady');
    const precEl = document.getElementById('metaOosPrec');
    const nEl = document.getElementById('metaOosN');
    const onEl = document.getElementById('metaOnlineN');
    const hintEl = document.getElementById('metaGateHint');
    if (!readyEl) return;

    if (!st) {
      readyEl.textContent = 'ماژول بارگذاری نشده';
      return;
    }
    readyEl.textContent = st.ready ? 'آماده ✓' : 'در حال یادگیری';
    readyEl.style.color = st.ready ? '#3dcea8' : '#e8b84a';

    if (st.lastOOS && st.lastOOS.valid) {
      const p = (st.lastOOS.precision * 100).toFixed(1) + '%';
      precEl.textContent = p + (st.lastOOS.precision >= 0.545 ? ' ✓' : ' ✗ ضعیف');
      precEl.style.color = st.lastOOS.precision >= 0.545 ? '#3dcea8' : '#e85a5a';
      nEl.textContent = st.lastOOS.n + ' نمونه';
    } else {
      precEl.textContent = 'هنوز محاسبه نشده';
      precEl.style.color = '';
      nEl.textContent = '—';
    }
    onEl.textContent = (st.onlineCount || 0) + ' به‌روزرسانی';
    if (hintEl) {
      const floor = (window.StrictQuality && window.StrictQuality.enabled) ? 0.575 : 0.552;
      hintEl.textContent = st.lastOOS && st.lastOOS.valid && st.lastOOS.precision < floor
        ? 'Gate فعال: سیگنال‌ها مسدود می‌شوند تا precision بالا برود'
        : ('Gate: precision ≥ ' + (floor*100).toFixed(1) + '٪ · یادگیری از نتایج واقعی');
    }
    // Strict status
    try {
      const sv = document.getElementById('strictStatusVal');
      if (sv) {
        const on = window.isStrictOn ? window.isStrictOn() : false;
        sv.textContent = on ? 'ON 🔒' : 'OFF';
        sv.style.color = on ? '#e85a5a' : '';
      }
    } catch (_s) {}
  } catch (e) {
    console.warn('[META-UI]', e);
  }
}
if (typeof window !== 'undefined') {
  window.refreshMetaStatus = refreshMetaStatus;
}

export function closeLab() {
  const modal = document.getElementById('labModal');
  if (modal) modal.classList.remove('open');
  window.__labChartActive = false;
  window.__labChartDisposing = true;

  setTimeout(() => {
    const stillOpen = document.getElementById('labModal')?.classList.contains('open');
    if (!stillOpen && window.__labChartActive !== true) {
      stopBtScheduler();
    }
    window.__labChartDisposing = false;
  }, 300);

  if (LAB.chart) {
    try {
      if (LAB.series) { try { LAB.chart.removeSeries(LAB.series); } catch(e) {} }
      if (LAB.predSeries) { try { LAB.chart.removeSeries(LAB.predSeries); } catch(e) {} }
      if (LAB.bandUpper) { try { LAB.chart.removeSeries(LAB.bandUpper); } catch(e) {} }
      if (LAB.bandLower) { try { LAB.chart.removeSeries(LAB.bandLower); } catch(e) {} }
      if (LAB.vline) { try { LAB.chart.removeSeries(LAB.vline); } catch(e) {} }
      if (LAB.qualityLine) { try { LAB.chart.removeSeries(LAB.qualityLine); } catch(e) {} }
      LAB.chart.remove();
    } catch (e) {}
    LAB.chart = null;
    LAB.series = null;
    LAB.predSeries = null;
    LAB.bandUpper = null;
    LAB.bandLower = null;
    LAB.vline = null;
    LAB.qualityLine = null;
  }
}

// ═══════════════════════════════════════════
// تایمر معکوس کندل
// ═══════════════════════════════════════════
let _timerInterval = null;

export function startCandleTimer() {
  if (_timerInterval) clearInterval(_timerInterval);

  const timerEl = document.getElementById('candleTimer');
  if (!timerEl) return;

  _timerInterval = setInterval(() => {
    if (!S.candles || S.candles.length === 0) return;

    const tfSec = TF_SEC[S.tf] || 900;
    const lastCandleTime = S.candles[S.candles.length - 1].time;
    const candleEndTime = lastCandleTime + tfSec;
    const nowSec = Math.floor(Date.now() / 1000);

    let remaining = candleEndTime - nowSec;
    if (remaining < 0) remaining = 0;

    const m = Math.floor(remaining / 60);
    const s = remaining % 60;

    timerEl.textContent = `${m.toString().padStart(2, '0')}:${s.toString().padStart(2, '0')}`;

    if (remaining < 60) {
      timerEl.classList.add('warning');
    } else {
      timerEl.classList.remove('warning');
    }
  }, 1000);
}

// ═══════════════════════════════════════════
// 🆕 آپدیت ویجت پیش‌بینی (اصلاح تناقض)
// ═══════════════════════════════════════════
export function updateNextCandlePrediction(signal) {
  const widget = document.getElementById('candleWidget');
  const predEl = document.getElementById('predPercentage');
  if (!widget || !predEl || !signal) return;

  // ─── منبع حقیقت: اولین کندل پیش‌بینی (OHLC) ───
  // تا با چارت پیش‌بینی تناقض نداشته باشد
  let first = null;
  try {
    const fc = signal.forecast || (window.S && S.labSignal && S.labSignal.forecast) || [];
    if (Array.isArray(fc) && fc.length) {
      first = fc.find(function (c) { return c && c.open != null && c.close != null; }) || fc[0];
    }
  } catch (e) {}

  let isBullish = null;
  if (first && first.open != null && first.close != null) {
    isBullish = (+first.close) >= (+first.open);
  }

  // اگر forecast نبود → سیگنال نهایی
  if (isBullish === null) {
    const sig = String(signal.signal || signal.state || '').toUpperCase();
    if (sig.indexOf('BUY') >= 0) isBullish = true;
    else if (sig.indexOf('SELL') >= 0) isBullish = false;
    else {
      const dir = Number(signal.dir != null ? signal.dir : (signal.sticky && signal.sticky.dir) || 0);
      isBullish = dir >= 0;
    }
  }

  // درصد: conf سیگنال، ولی جهت از کندل اول
  let conf = Number(signal.confidence != null ? signal.confidence : (signal.probability != null ? signal.probability * 100 : 50));
  if (conf > 0 && conf <= 1) conf = conf * 100;
  conf = Math.max(1, Math.min(99, Math.round(conf || 50)));

  // اگر جهت کندل اول با سیگنال کلی مخالف است، conf را کمی متعادل نشان بده
  try {
    const sig = String(signal.signal || signal.state || '').toUpperCase();
    const sigBull = sig.indexOf('BUY') >= 0;
    const sigBear = sig.indexOf('SELL') >= 0;
    if ((isBullish && sigBear) || (!isBullish && sigBull)) {
      conf = Math.max(40, Math.min(conf, 62));
    }
  } catch (e) {}

  widget.classList.remove('bullish', 'bearish');
  if (isBullish) {
    widget.classList.add('bullish');
    predEl.textContent = '▲ ' + conf + '%';
  } else {
    widget.classList.add('bearish');
    predEl.textContent = '▼ ' + conf + '%';
  }
  try { widget.title = isBullish ? 'اولین کندل پیش‌بینی: صعودی' : 'اولین کندل پیش‌بینی: نزولی'; } catch (e) {}
}

// ═══════════════════════════════════════════
// ─── Run (finally تضمینی + VETO موازی برای سرعت) ───
// ═══════════════════════════════════════════
let _labRunBusy = false;
let _labRunLast = 0;
export async function labRun(force) {
  if (window.__labBusy || _labRunBusy || window.__btRunning) return;
  // فاصله حداقل ۱۰ثانیه بین دو labRun کامل (پایداری سیگنال/کندل پیش‌بینی)
  if (!force && LAB.lastRunTs && (Date.now() - LAB.lastRunTs) < 10000) return;
  if (typeof document !== 'undefined' && document.hidden) return;
  const now = Date.now();
  if (now - _labRunLast < 5500) return;
  _labRunLast = now;
  window.__labBusy = true;
  _labRunBusy = true;
  clearTimeout(window.__labBusyT);
  window.__labBusyT = setTimeout(() => {
    window.__labBusy = false;
    _labRunBusy = false;
  }, 12000);
  let fastOpenRun = false;
  try {
    const cfg = labCfg();
    const tf = document.getElementById('labTF')?.value || S.tf;
    let _activeStrat = null;
    try {
      if (typeof window.applyActiveStrategy === 'function') {
        _activeStrat = window.applyActiveStrategy(tf);
      }
    } catch (eSt) {}

    const data = await labLoadTF(tf);
    if (!data || data.length < 50) return;

    // Local-only intelligence: uses the already loaded candles and makes no network request.
    const localIntel = analyzeLocalMarket(data, tf);
    S.localIntel = localIntel;
    fastOpenRun = !!LAB.fastOpen;
    LAB.fastOpen = false;
    const wf = labWalkForward(data, tf, { skipFormal: fastOpenRun });

    const weightFns = [
      { name: 'تکنیکال', fn: engTechnical }, { name: 'ساختار بازار', fn: engStructure },
      { name: 'حجم', fn: engVolume }, { name: 'رژیم نوسان', fn: engRegime },
      { name: 'آمار / ML', fn: engStatistical }, { name: 'CVD/Flow', fn: engCVD },
      { name: 'VWAP', fn: engVWAP }, { name: 'S/R Levels', fn: engSRLevels },
      { name: 'MTF Confluence', fn: engMTF }, { name: 'PatternSim', fn: engPatternSim },
      { name: 'نهنگ / Whale', fn: engWhale }, { name: 'Bollinger', fn: engBollinger },
      { name: 'Fibonacci', fn: engFibonacci }
    ];
    try {
      newEngines.forEach(fn => {
        const probe = fn(data.slice(0, Math.min(80, data.length)));
        if (probe && probe.name) weightFns.push({ name: probe.name, fn });
      });
    } catch (e) {}
    LAB.engineWeights = computeEngineWeights(data, weightFns);

    const baseEngines = [
      engTechnical(data), engStructure(data), engVolume(data),
      engRegime(data), engStatistical(data), engBollinger(data), engFibonacci(data)
    ];
    if (localIntel && localIntel.engine) baseEngines.push(localIntel.engine);
    try {
      newEngines.forEach(fn => {
        try { baseEngines.push(fn(data)); } catch (e) {}
      });
    } catch (e) {}
    try {
      enginesV6.forEach(fn => {
        try {
          if (fn === engPatternSim) baseEngines.push(fn(data, cfg.horizon));
          else baseEngines.push(fn(data));
        } catch (e) {}
      });
    } catch (e) {}

    let booktEng = null;
    let booktDecision = null;
    try {
      booktEng = engBookt(data, cfg.horizon || 8, { tf: tf || S.tf || '15m' });
      booktDecision = booktEng.detail || booktDecide(data, { tf: tf || S.tf || '15m' });
      baseEngines.push(booktEng);
      baseEngines.push({ name: 'BooktStrong', dir: booktEng.dir, prob: booktEng.prob, valid: booktEng.decision !== 'AVOID', decision: booktEng.decision, score: booktEng.score });
    } catch (eBk) {}

    try {
      const microEng = computeMicroFeatures();
      if (microEng && microEng.valid) baseEngines.push(microEng);
    } catch (eMicro) {}

    const withTimeout = (p, ms) => Promise.race([p, new Promise(r => setTimeout(() => r(null), ms))]);
    try {
      const [kronosEng, liqEng, lstmEng] = await Promise.all([
        withTimeout(engKronos(data), 1200).catch(() => null),
        withTimeout(engLiquidation(data, S.last), 1200).catch(() => null),
        withTimeout(engLSTM(data), 1200).catch(() => null)
      ]);
      if (kronosEng && kronosEng.valid) baseEngines.push(kronosEng);
      if (liqEng && liqEng.valid) baseEngines.push(liqEng);
      if (lstmEng && lstmEng.valid) baseEngines.push(lstmEng);
    } catch (eSlow) {}

    const preEns = labEnsemble(baseEngines);
    try {
      if (typeof window.applyBooktBias === 'function') {
        const lastC = data[data.length - 1];
        const prev = data.length > 1 ? data[data.length - 2] : lastC;
        let pat = '';
        if (lastC && prev) {
          const body = Math.abs(lastC.close - lastC.open);
          const range = Math.max(1e-12, lastC.high - lastC.low);
          if (body / range < 0.25) pat = 'HighWave';
          if (lastC.close < lastC.open && prev.close > prev.open && lastC.open >= prev.close && lastC.close <= prev.open) pat = 'BearEngulf';
          if (lastC.close > lastC.open && prev.close < prev.open && lastC.open <= prev.close && lastC.close >= prev.open) pat = 'BullEngulf';
        }
        let reg = 'range';
        if (data.length > 30) {
          const c0 = data[data.length - 30].close, c1 = lastC.close;
          if (Math.abs(c1 - c0) / c0 > 0.03) reg = 'trend';
        }
        preEns.dir = window.applyBooktBias(preEns.dir, { pattern: pat, regime: reg });
      }
    } catch (e) {}

    const patEng = baseEngines.find(e => e.name === 'PatternSim');
    try {
      if (typeof window.refreshOrderFlowFeatures === 'function') {
        const _age = (S.ofFeatures && S.ofFeatures._at) ? (Date.now() - S.ofFeatures._at) : 999999;
        if (!S.ofFeatures || _age > 12000) window.refreshOrderFlowFeatures();
      }
    } catch (_ofR) {}
    const _ofFeat = (typeof S !== 'undefined' && S.ofFeatures) ? S.ofFeatures : (typeof window !== 'undefined' && window.S && window.S.ofFeatures) || null;
    const candleEng = engCandleForecast(data, cfg.horizon, { forceDir: preEns.dir, patternForecast: patEng && patEng.forecast, ofFeatures: _ofFeat });
    const engines = baseEngines.concat([candleEng]);
    const ens = labEnsemble(engines);
    let sig = labSignal(ens, cfg);
    if (localIntel) sig.localIntel = localIntel;

    // ═══ Meta-Ensemble (تصمیم غالب) ═══
    let metaResult = null;
    try {
      const regime = (Precision && Precision.regime) || (localIntel && localIntel.regime) || 'range';
      let atrVal = 0, ema200 = S.last || 0;
      try {
        if (data.length >= 30) {
          let sum = 0;
          for (let i = data.length - 14; i < data.length; i++) {
            const h = data[i].high || data[i].h, l = data[i].low || data[i].l;
            const pc = data[i-1] ? (data[i-1].close || data[i-1].c) : (data[i].close || data[i].c);
            sum += Math.max(h - l, Math.abs(h - pc), Math.abs(l - pc));
          }
          atrVal = sum / 14;
        }
        // EMA200 تقریبی
        if (data.length >= 50) {
          const closes = data.map(c => c.close || c.c);
          let e = closes[closes.length - 50];
          const k = 2 / 201;
          for (let i = closes.length - 49; i < closes.length; i++) e = closes[i] * k + e * (1 - k);
          ema200 = e;
        }
      } catch(_a) {}
      const volRatio = (S.ofFeatures && S.ofFeatures.volRatio) || 1;
      const flowDir = (S.ofFeatures && (S.ofFeatures.cvdDir || S.ofFeatures.flowDir)) || 0;

      metaResult = runMetaEnsemble(engines, {
        regime,
        atr: atrVal,
        price: S.last || (data[data.length-1] && (data[data.length-1].close || data[data.length-1].c)),
        ema200,
        volumeRatio: volRatio,
        flowDir,
        agree: ens.agree
      });

      // Meta را به لیست موتورها اضافه کن تا در precision هم دیده شود
      if (metaResult && metaResult.valid) {
        engines.push({
          name: 'MetaEnsemble',
          dir: metaResult.dir,
          prob: metaResult.prob,
          valid: true,
          confidence: metaResult.confidence,
          side: metaResult.side,
          tradable: metaResult.tradable
        });
      }
      console.log('[META] pUp=', metaResult && metaResult.prob, 'side=', metaResult && metaResult.side, 'tradable=', metaResult && metaResult.tradable);

      // اتصال Walk-Forward به Gate متا
      try {
        if (wf && typeof ingestWalkForwardOOS === 'function') {
          ingestWalkForwardOOS(wf, tf);
        } else if (wf && window.ingestWalkForwardOOS) {
          window.ingestWalkForwardOOS(wf, tf);
        }
      } catch (_wfIn) {}
    } catch (eMeta) {
      console.warn('[META] failed', eMeta);
    }

    // 🆕 Range Hunter / Adaptive Signal
    let isAdaptiveSig = false;
    try {
      const tfMinAcc = TF_MIN_ACC[tf] || 0.47;
      const oosAccForGate = (wf && wf.formalAcc != null) ? wf.formalAcc : (wf && wf.acc != null ? wf.acc : null);
      const oosNForGate = (wf && wf.formalN != null) ? wf.formalN : (wf && wf.samples != null ? wf.samples : 0);
      const isTargetTF = (tf === '15m' || tf === '1h');

      if (oosAccForGate != null && oosNForGate >= 20 && oosAccForGate >= tfMinAcc) {
        const edge = oosAccForGate - tfMinAcc;
        const dirMag = Math.abs(ens.dir || 0);
        const softFactor = isTargetTF ? 0.6 : 1.0;

        const adaptiveMinProb = Math.max(0.46, Math.min(0.52, cfg.minProb - 0.02 - edge * 0.5 * softFactor));
        const adaptiveMinDir  = Math.max(0.015, 0.055 - edge * 0.5 * softFactor);

        if ((sig.signal === 'HOLD' || sig.signal === 'WAIT') &&
            dirMag >= adaptiveMinDir &&
            ens.prob >= adaptiveMinProb) {
          sig = {
            signal: ens.dir > 0 ? 'BUY' : 'SELL',
            reason: `سیگنال تطبیقی (شکارچی رنج) · OOS=${(oosAccForGate * 100).toFixed(1)}% · dir=${ens.dir.toFixed(2)} · prob=${(ens.prob * 100).toFixed(0)}%`,
            prob: ens.prob,
            agree: ens.agree,
            adaptive: true
          };
          isAdaptiveSig = true;
        } else if (isTargetTF && sig.signal === 'HOLD' && dirMag >= 0.01 && ens.agree >= 0.60) {
          sig = {
            signal: ens.dir > 0 ? 'BUY' : 'SELL',
            reason: `سیگنال تطبیقی-توافق بالا · OOS=${(oosAccForGate * 100).toFixed(1)}% · agree=${(ens.agree * 100).toFixed(0)}%`,
            prob: ens.dir > 0 ? Math.max(ens.prob, 0.51) : Math.min(ens.prob, 0.49),
            agree: ens.agree,
            adaptive: true
          };
          isAdaptiveSig = true;
        }
      }
    } catch (eAdapt) {}

    // 🆕 Bookt Hold Bypass (اگر جهت داریم، Bookt نباید HOLD کند)
    if (sig.signal === 'HOLD' && Math.abs(ens.dir || 0) >= 0.01 && (tf === '15m' || tf === '1h')) {
      sig.signal = ens.dir > 0 ? 'BUY' : 'SELL';
      sig.reason = 'bypass_bookt_hold · dir=' + ens.dir.toFixed(2);
      isAdaptiveSig = true;
    }

    try {
      if (booktDecision && booktDecision.ok) {
        const bt = booktToLabSignal(booktDecision);
        if (booktDecision.decision === 'STRONG_LONG' || booktDecision.decision === 'STRONG_SHORT') {
          sig = { signal: bt.signal, reason: bt.reason, prob: bt.prob, agree: Math.max(sig.agree || 0, bt.agree), bookt: booktDecision };
        } else if (booktDecision.decision === 'AVOID' && Math.abs(ens.dir) < 0.12) {
          sig = { signal: 'HOLD', reason: bt.reason, prob: 0.5, agree: sig.agree, bookt: booktDecision };
        } else if (booktDecision.decision === 'LONG' || booktDecision.decision === 'SHORT') {
          const same = (bt.signal === 'BUY' && ens.dir > 0) || (bt.signal === 'SELL' && ens.dir < 0);
          const confOk = (booktDecision.confirms || 0) >= 2;
          if (confOk && same) {
            sig = { signal: bt.signal, reason: bt.reason + ' + ensemble', prob: (sig.prob + bt.prob) / 2, agree: Math.max(sig.agree || 0, bt.agree), bookt: booktDecision };
          } else if (confOk && Math.abs(booktDecision.score) >= 1.5) {
            sig = { signal: bt.signal, reason: bt.reason + ' (bookt confluence)', prob: bt.prob, agree: bt.agree, bookt: booktDecision };
          }
        }
      }
    } catch (eSig) {}

    let fc = candleEng.forecast || [];
    if (patEng && patEng.forecast && patEng.forecast.length) {
      fc = blendForecasts(patEng.forecast, candleEng.forecast || [], Math.abs(preEns.dir));
    }
    let unifiedSignal = computeUnifiedSignal(ens, sig, engines, S.last, fc, data, wf);

    fc = refineForecastRealistic(fc, data, { dir: ens.dir, confidence: unifiedSignal.confidence, ofFeatures: _ofFeat || (S && S.ofFeatures) || null });

    if (S.labSignal && S.labSignal._shiftedAt && (Date.now() - S.labSignal._shiftedAt) < 5000
        && Array.isArray(S.labSignal.forecast) && S.labSignal.forecast.length) {
      const lastBarT = data.length ? Math.floor(+data[data.length - 1].time) : 0;
      let kept = S.labSignal.forecast.map(c => c && ({
        time: Math.floor(+c.time), open: +c.open, high: +c.high, low: +c.low, close: +c.close
      })).filter(c => c && c.time > lastBarT);
      if (!kept.length && fc && fc.length) {
        kept = fc.filter(c => c && Math.floor(+c.time) > lastBarT);
      }
      unifiedSignal.forecast = kept.length ? kept : (S.labSignal.forecast || fc);
      try { unifiedSignal.forecast = refineForecastRealistic(unifiedSignal.forecast, data, { dir: ens.dir, confidence: unifiedSignal.confidence }); } catch(_e) {}
      unifiedSignal._shiftedAt = S.labSignal._shiftedAt;
      unifiedSignal._shiftBar = S.labSignal._shiftBar;
    } else {
      const lastBarT = data.length ? Math.floor(+data[data.length - 1].time) : 0;
      const stSec = (TF_SEC && TF_SEC[tf]) || 900;
      let cleaned = (fc || []).filter(c => c && Math.floor(+c.time) > lastBarT);
      if (!cleaned.length && fc && fc.length) {
        cleaned = fc.map((c, i) => ({
          time: lastBarT + (i + 1) * stSec,
          open: +c.open, high: +c.high, low: +c.low, close: +c.close
        }));
      }
      unifiedSignal.forecast = cleaned;
    }
    unifiedSignal.tf = tf;
    unifiedSignal._at = Date.now();
    unifiedSignal._forecastSource = unifiedSignal._forecastSource || 'lab-run';

    if (typeof window.fetchLiquidationZones === 'function' && !(window.__heavyPeek && window.__heavyPeek())) {
      try {
        const liqRes = await Promise.race([
          window.fetchLiquidationZones(S.last, 2.0),
          new Promise(function (r) { setTimeout(function () { r({ ok: false }); }, 400); })
        ]);
        if (liqRes && liqRes.ok && liqRes.proximity_zones) {
          unifiedSignal.liquidationZones = liqRes.proximity_zones;
        }
      } catch (e) {}
    }
    const liqTableEl = document.querySelector('#labLiqTable tbody');
    if (liqTableEl) {
      if (unifiedSignal.liquidationZones && unifiedSignal.liquidationZones.length > 0) {
        liqTableEl.innerHTML = unifiedSignal.liquidationZones.map(z => {
          const sideColor = z.side === 'LONG' ? 'var(--rd)' : 'var(--gn)';
          const sideLabel = z.side === 'LONG' ? '🟥 LONG' : '🟩 SHORT';
          const strengthPct = Math.round((z.strength || 0) * 100);
          const usdStr = z.usd >= 1000000 ? `$${(z.usd / 1000000).toFixed(2)}M` : `$${(z.usd / 1000).toFixed(0)}k`;
          return `<tr>
            <td style="color:${sideColor}; font-weight:bold;">${sideLabel}</td>
            <td>${Number(z.price).toFixed(2)}</td>
            <td>${z.distance_pct != null ? Number(z.distance_pct).toFixed(2) + '%' : '—'}</td>
            <td>${usdStr}</td>
            <td>
              <div style="background:rgba(255,255,255,0.1); border-radius:4px; height:6px; width:60px; display:inline-block; vertical-align:middle;">
                <div style="background:${sideColor}; height:100%; width:${strengthPct}%; border-radius:4px;"></div>
              </div>
              <span style="font-size:10px; opacity:0.7; margin-left:4px;">${strengthPct}%</span>
            </td>
          </tr>`;
        }).join('');
      } else {
        liqTableEl.innerHTML = '<tr><td colspan="5" style="text-align:center; opacity:0.6;">ناحیه‌ای در محدوده ۲٪ یافت نشد</td></tr>';
      }
    }
    if (booktDecision) {
      unifiedSignal.bookt = booktDecision;
      unifiedSignal.decision = booktDecision.decision;
      unifiedSignal.booktScore = booktDecision.score;
      unifiedSignal.pattern = booktDecision.pattern;
      unifiedSignal.regime = booktDecision.regime;
    }
    unifiedSignal.localIntelligence = localIntel || null;
    const bands = buildConfidenceBands(fc, data, unifiedSignal.confidence);
    unifiedSignal.bands = bands;
    const summary = buildSignalSummary(unifiedSignal, LAB.engineWeights);
    unifiedSignal.summary = summary;
    unifiedSignal.confidence = Math.round(Number(unifiedSignal.confidence) || 0);
    try {
      if ((!window.QualityMode || !window.QualityMode.enabled) &&
          unifiedSignal.confidence < 20 && Math.abs(ens.dir || 0) >= 0.10) {
        unifiedSignal.confidence = Math.round(25 + Math.abs(ens.dir) * 25);
      }
    } catch (eF) {}
    unifiedSignal.sticky = { label: LAB.stickyLabel, dir: LAB.stickyDir, votes: LAB.stickyVotes, tf: LAB.stickyTf };
    if (unifiedSignal.summary) {
      unifiedSignal.summary.confPct = Math.round(Number(unifiedSignal.summary.confPct) || unifiedSignal.confidence || 0);
      if (unifiedSignal.summary.agree != null)
        unifiedSignal.summary.agree = Math.round(Number(unifiedSignal.summary.agree) || 0);
    }
    S.labSignal = unifiedSignal;
    try {
      S.labSignal._at = Date.now();
      window.dispatchEvent(new CustomEvent('LAB_SIGNAL_UPDATED', { detail: { tf: unifiedSignal.tf, n: (unifiedSignal.forecast||[]).length } }));
    } catch (_ev) {}
    try {
      if (unifiedSignal.forecast && unifiedSignal.forecast.length && typeof window.recordPredictionSnapshot === 'function') {
        const stU = String(unifiedSignal.state || unifiedSignal.signal || '').toUpperCase();
        window.recordPredictionSnapshot(unifiedSignal.forecast, {
          source: 'lab-run',
          strong: stU.indexOf('STRONG') >= 0 || (+unifiedSignal.confidence || 0) >= 70
        });
      }
    } catch (_rec) {}

    const oosAccGate = wf.formalAcc != null ? wf.formalAcc : wf.acc;
    const oosNGate = wf.formalN != null ? wf.formalN : wf.samples;
    const coreEngines = engines.filter(e =>
      ['Kronos', 'میکروساختار', 'Liquidation', 'LSTM'].includes(e.name)
    );
    const coreBull = coreEngines.filter(e => e.valid && e.dir > 0.1).length;
    const coreBear = coreEngines.filter(e => e.valid && e.dir < -0.1).length;
    const coreAligned = (unifiedSignal.signal === 'BUY' && coreBull >= 2) ||
                        (unifiedSignal.signal === 'SELL' && coreBear >= 2);

    const tfMinAcc = TF_MIN_ACC[tf] || 0.47;
    if (oosAccGate != null && oosNGate >= 25 && oosAccGate < 0.42) {
      if (unifiedSignal.signal === 'BUY' || unifiedSignal.signal === 'SELL') {
        const wasStrong = unifiedSignal.state && String(unifiedSignal.state).includes('STRONG');
        if (!wasStrong && !coreAligned) {
          unifiedSignal.signal = 'HOLD';
          unifiedSignal.reason = `OOS خیلی ضعیف (${(oosAccGate * 100).toFixed(1)}% < 42%) · فقط STRONG`;
        }
      }
    }

    // 🆕 VETO موازی (سرعت بالا) — snapshot prevents stale async results.
    const vetoSnapshot = (typeof VETO_SWITCHES !== 'undefined') ? {
      advanced: !!VETO_SWITCHES.advanced,
      fundamental: !!VETO_SWITCHES.fundamental,
      bayesian: !!VETO_SWITCHES.bayesian,
      rl: !!VETO_SWITCHES.rl
    } : null;
    if (vetoSnapshot && (vetoSnapshot.advanced || vetoSnapshot.fundamental || vetoSnapshot.bayesian || vetoSnapshot.rl)) {
      const [metrics, fundData, bayesData, rlData] = await Promise.all([
        vetoSnapshot.advanced ? fetchAdvancedMetrics().catch(() => null) : null,
        vetoSnapshot.fundamental ? fetchFundamentalData().catch(() => null) : null,
        vetoSnapshot.bayesian ? fetchBayesianRegime().catch(() => null) : null,
        vetoSnapshot.rl ? fetchRLDecision().catch(() => null) : null
      ]);

      if (vetoSnapshot.advanced && VETO_SWITCHES.advanced && metrics && metrics.ok) { unifiedSignal = applyVetoRules(unifiedSignal, metrics); console.log('[VETO-APPLIED] Advanced · TF:', tf); }
      if (vetoSnapshot.fundamental && VETO_SWITCHES.fundamental && fundData && fundData.ok) { unifiedSignal = applyFundamentalVeto(unifiedSignal, fundData); console.log('[VETO-APPLIED] Fundamental · TF:', tf); }
      if (vetoSnapshot.bayesian && VETO_SWITCHES.bayesian && bayesData && bayesData.ok) { unifiedSignal = applyBayesianVeto(unifiedSignal, bayesData); console.log('[VETO-APPLIED] Bayesian · TF:', tf); }
      if (vetoSnapshot.rl && VETO_SWITCHES.rl && rlData && rlData.ok) { unifiedSignal = applyRLVeto(unifiedSignal, rlData); console.log('[VETO-APPLIED] RL · TF:', tf); }
    }

    console.log('[VETO-CHECK] TF:', tf, '· VETO_SWITCHES:', VETO_SWITCHES);

    try {
      const finalSig = String(unifiedSignal.signal || '').toUpperCase();
      const finalState = String(unifiedSignal.state || '').toUpperCase();
      if (finalSig === 'STRONG_BUY' || finalSig === 'STRONG_SELL' ||
          finalState.includes('STRONG_BUY') || finalState.includes('STRONG_SELL')) {
        const now2 = Date.now();
        if (!LAB._lastSoundTime || (now2 - LAB._lastSoundTime) > 10000) {
          LAB._lastSoundTime = now2;
          playNotificationSound();
        }
      }
    } catch (eSound) {}

    try {
      if (typeof window.onLabSignalUpdate === 'function') window.onLabSignalUpdate(unifiedSignal);
    } catch (eBot) {}

    try {
      const bm = window.__btBestMap || S.btBestMap || {};
      const cur = bm[tf] || bm[S.tf];
      if (cur && cur.acc >= 0.55 && unifiedSignal) {
        unifiedSignal.btAcc = cur.acc;
        if ((unifiedSignal.confidence || 0) < 40) {
          unifiedSignal.confidence = Math.round(Math.min(65, (unifiedSignal.confidence || 0) + Math.round(Math.max(0, cur.acc - 0.52) * 30)));
        }
      }
    } catch (eBt) {}

    let fin = finalizePrecisionSignal({
      data,
      bookt: booktDecision || (unifiedSignal && unifiedSignal.bookt),
      ensDir: ens.dir,
      agree: ens.agree,
      baseSignal: sig.signal
    });

    // ═══ Meta-Ensemble به‌عنوان تصمیم غالب ═══
    // اگر Meta آماده و tradable باشد، تصمیم نهایی را از آن می‌گیریم
    // Vetoهای خیلی قوی (regime_dead و ...) همچنان حق وتو دارند
    try {
      if (metaResult && metaResult.valid) {
        unifiedSignal.metaEnsemble = metaResult;
        // ذخیره features برای یادگیری بعدی
        if (metaResult.raw && metaResult.raw.features) {
          unifiedSignal._metaFeatures = metaResult.raw.features;
        }

        const metaSide = metaResult.side || 'NO_TRADE';
        const metaTradable = metaResult.tradable !== false;

        // اگر Precision به‌خاطر رژیم مرده یا veto خیلی قوی NO_TRADE کرده، احترام بگذار
        const hardVeto = (fin.state === 'NO_TRADE') && (
          String(fin.reason || '').includes('dead_market') ||
          String(fin.reason || '').includes('regime_dead') ||
          String(fin.reason || '').includes('hard_veto')
        );

        if (!hardVeto && metaTradable && metaSide !== 'NO_TRADE') {
          // Meta غالب می‌شود
          const isStrong = metaSide.includes('STRONG');
          fin = {
            state: metaSide,
            signal: metaSide.includes('BUY') ? 'BUY' : 'SELL',
            reason: 'MetaEnsemble · p=' + ((metaResult.prob || 0.5) * 100).toFixed(1) + '% · ' + (metaResult.detail || ''),
            confidence: metaResult.confidence || 50,
            regime: fin.regime || Precision.regime,
            flow: fin.flow,
            meta: { accept: true, source: 'MetaEnsemble', pUp: metaResult.prob }
          };
          console.log('[META] dominant decision →', metaSide, 'conf=', fin.confidence);
        } else if (!metaTradable) {
          // Meta خودش گفته NO_TRADE (OOS ضعیف)
          fin = {
            state: 'NO_TRADE',
            signal: 'HOLD',
            reason: 'MetaEnsemble gate · ' + (metaResult.gateReason || 'oos_weak'),
            confidence: Math.min(fin.confidence || 40, 38),
            regime: fin.regime || Precision.regime,
            flow: fin.flow,
            meta: { accept: false, source: 'MetaEnsemble', reason: metaResult.gateReason }
          };
          console.log('[META] gate blocked → NO_TRADE', metaResult.gateReason);
        }
      }
    } catch (eMetaFin) {
      console.warn('[META] finalize override failed', eMetaFin);
    }

    // ═══ Strict Quality Filter ═══
    // Once Strict rejects a signal, no later rescue/strategy may re-enable it.
    let strictBlocked = false;
    let strictModeActive = false;
    try {
      strictModeActive = !!(isStrictOn && isStrictOn());
      if (strictModeActive) {
        const wfOosAcc = wf ? (wf.formalAcc != null ? wf.formalAcc : wf.acc) : null;
        const metaOosAcc = MetaEnsemble && MetaEnsemble.lastOOS ? MetaEnsemble.lastOOS.precision : null;
        const oosAcc = wfOosAcc != null ? wfOosAcc : (metaOosAcc != null ? metaOosAcc : null);
        const wfOosN = wf ? (wf.formalN != null ? wf.formalN : (wf.samples != null ? wf.samples : wf.n)) : null;
        const metaOosN = MetaEnsemble && MetaEnsemble.lastOOS ? MetaEnsemble.lastOOS.n : null;
        const oosN = wfOosN != null ? wfOosN : (metaOosN != null ? metaOosN : 0);
        const booktDec = (booktDecision && (booktDecision.decision || booktDecision)) || (metaResult && metaResult.bookt) || '';
        const strictRes = applyStrictFilter({
          side: fin.state || fin.signal || 'NO_TRADE',
          confidence: fin.confidence || unifiedSignal.confidence || 0,
          agree: ens.agree || 0,
          dir: (metaResult && metaResult.dir) || ens.dir || 0,
          metaTradable: metaResult ? metaResult.tradable !== false : true,
          metaP: metaResult ? metaResult.prob : null,
          booktDecision: booktDec,
          oosAcc,
          oosN,
          dispersion: null,
          regime: fin.regime,
          reason: fin.reason
        });
        if (!strictRes.allow) {
          strictBlocked = true;
          fin = {
            state: 'NO_TRADE',
            signal: 'HOLD',
            reason: strictRes.reason,
            confidence: strictRes.confidence,
            regime: fin.regime,
            flow: fin.flow,
            meta: Object.assign({}, fin.meta || {}, { strict: true, blocked: true })
          };
          console.log('[STRICT] blocked →', strictRes.reason);
        } else if (strictRes.strictApplied) {
          fin.confidence = strictRes.confidence;
          fin.reason = strictRes.reason;
          fin.meta = Object.assign({}, fin.meta || {}, { strict: true, blocked: false });
          if (strictRes.side && strictRes.side !== 'NO_TRADE') {
            fin.state = strictRes.side;
            fin.signal = strictRes.side.includes('BUY') ? 'BUY' : 'SELL';
          }
          console.log('[STRICT] passed · conf=', fin.confidence);
        }
      }
    } catch (eStrict) {
      console.warn('[STRICT] filter error', eStrict);
      // Fail closed if Strict was active but its evaluation failed.
      if (strictModeActive) {
        strictBlocked = true;
        fin = {
          state: 'NO_TRADE', signal: 'HOLD',
          reason: 'Strict · filter execution error; fail-closed',
          confidence: Math.min(Number(fin && fin.confidence) || 0, 35),
          regime: fin && fin.regime, flow: fin && fin.flow,
          meta: Object.assign({}, fin && fin.meta || {}, { strict: true, blocked: true, error: true })
        };
      }
    }

    // ═══ انضباط سیگنال (سبک · بدون تغییر داده تستر) ═══
    try {
      if (fin && fin.state !== 'NO_TRADE' && (fin.signal === 'BUY' || fin.signal === 'SELL'
          || String(fin.state || '').includes('BUY') || String(fin.state || '').includes('SELL'))) {
        const disc = applySignalDiscipline(fin, { data: data });
        unifiedSignal.discipline = disc;
        if (disc && disc.confAdj) {
          fin.confidence = Math.max(0, Math.min(99, (Number(fin.confidence) || 50) + disc.confAdj));
        }
        if (disc && disc.ok === false) {
          fin = {
            state: 'NO_TRADE',
            signal: 'HOLD',
            reason: disc.reason || 'signal-discipline',
            confidence: fin.confidence || 0,
            regime: fin.regime,
            meta: fin.meta,
            flow: fin.flow
          };
          console.log('[DISCIPLINE] blocked →', disc.reason);
        } else if (disc && disc.reason && disc.reason !== 'discipline-pass' && disc.reason !== 'discipline-skip') {
          fin.reason = (fin.reason || '') + ' · ' + disc.reason;
          console.log('[DISCIPLINE] adj', disc.confAdj, disc.reason);
        }
      }
    } catch (eDisc) {}


    // 🆕 NO Force Signal: fin.state همان‌طور که هست باقی می‌ماند
    // اگر VETO روشن باشد، در همه TFها اعمال می‌شود و ممکن است fin.state = NO_TRADE باشد

    unifiedSignal.precision = fin;
    unifiedSignal.state = fin.state;
    unifiedSignal.regime = fin.regime;
    unifiedSignal.meta = fin.meta;
    unifiedSignal.flow = fin.flow;

    if (fin.state === 'NO_TRADE') {
      unifiedSignal.signal = 'HOLD';
      unifiedSignal.reason = (unifiedSignal.reason || '') + ' · ' + fin.reason;
    } else {
      unifiedSignal.signal = fin.signal;
      const isStrong = String(fin.state || '').includes('STRONG');
      const baseConf = Math.max(unifiedSignal.confidence || 0, fin.confidence || 0);
      unifiedSignal.confidence = Math.round(Math.min(88,
        isStrong ? Math.max(baseConf, 62, (fin.confidence || 55)) : Math.max(baseConf, 40)
      ));
      unifiedSignal.reason = fin.reason;
    }
    // Order Flow → تنظیم نهایی confidence (هم‌جهت تقویت / مخالف تضعیف محدود)
    try {
      if (typeof window.applyOrderFlowToSignal === 'function') {
        unifiedSignal = window.applyOrderFlowToSignal(unifiedSignal) || unifiedSignal;
      }
    } catch (_ofA) {}
    S.labSignal = unifiedSignal;
    S.labSignal = unifiedSignal;

    // نگه داشتن features برای یادگیری بعدی (ربات‌ها و ledger)
    try {
      if (unifiedSignal._metaFeatures) {
        S._lastMetaFeatures = unifiedSignal._metaFeatures;
        S._lastMetaSide = unifiedSignal.signal || unifiedSignal.state;
        S._lastMetaTs = Date.now();
      }
    } catch (_mf) {}

    // بروزرسانی وضعیت Meta در UI
    try { refreshMetaStatus(); } catch (_mrs) {}
    try {
      if (typeof window.checkWhaleDanger === 'function') {
        window.checkWhaleDanger(engines || baseEngines || [], unifiedSignal);
      }
    } catch (_wh) {}

    try {
      const wfOkForRescue = (oosNGate < 20) || (oosAccGate == null) || (oosAccGate >= 0.40);
      if (!strictBlocked && !(isStrictOn && isStrictOn()) &&
          (!window.QualityMode || !window.QualityMode.enabled) &&
          fin.state === 'NO_TRADE' && Math.abs(ens.dir || 0) >= 0.12 && wfOkForRescue) {
        const regime = String(fin.regime || '').toLowerCase();
        const dirOk = (ens.dir > 0 && regime !== 'bear') || (ens.dir < 0 && regime !== 'bull') || regime === 'range' || regime === '';
        if (dirOk) {
          const rescueConf = Math.round(Math.max(42, Math.min(68, 42 + Math.abs(ens.dir) * 50 + (ens.agree || 0) * 18)));
          fin = {
            state: ens.dir >= 0 ? 'STRONG_BUY' : 'STRONG_SELL',
            signal: ens.dir >= 0 ? 'BUY' : 'SELL',
            reason: 'q_off_rescue · |dir|=' + Math.abs(ens.dir).toFixed(2) + ' · regime=' + regime +
                    ' · oos=' + (oosAccGate != null ? (oosAccGate * 100).toFixed(1) + '%' : '—'),
            confidence: rescueConf,
            regime: fin.regime, flow: fin.flow
          };
          unifiedSignal.signal = fin.signal;
          unifiedSignal.state = fin.state;
          unifiedSignal.reason = fin.reason;
          unifiedSignal.confidence = Math.max(unifiedSignal.confidence || 0, rescueConf);
        }
      }
    } catch (eR) {}

    try {
      const sp = window.__stratEvoParams || _activeStrat;
      if (sp && sp.active) {
        unifiedSignal.stratEvo = {
          name: sp.name, acc: sp.acc, minScore: sp.minScore, onlyStrong: sp.onlyStrong,
          volW: sp.volW, momW: sp.momW, trendW: sp.trendW, source: sp.source || 'active', applied: true
        };
        if (sp.onlyStrong) {
          const st = String(unifiedSignal.state || unifiedSignal.signal || '');
          if (st.indexOf('STRONG') < 0 && st !== 'BUY' && st !== 'SELL') {
            if (Math.abs(unifiedSignal.dir || ens.dir || 0) < (sp.minScore || 0.3)) {
              unifiedSignal.signal = 'HOLD';
              unifiedSignal.state = 'NO_TRADE';
              unifiedSignal.reason = (unifiedSignal.reason || '') + ' · strat_onlyStrong';
            }
          }
        }
      }
    } catch (eSe) {}

    try {
      if (window.QualityMode && window.QualityMode.enabled && typeof window.qualityGate === 'function') {
        const q = window.qualityGate({
          confidence: unifiedSignal.confidence, conf: unifiedSignal.confidence,
          state: fin.state || unifiedSignal.state,
          signal: unifiedSignal.signal,
          regime: fin.regime || unifiedSignal.regime,
          engines: unifiedSignal.engines
        });
        unifiedSignal.quality = q;
        if (!q.ok) {
          unifiedSignal.signal = 'HOLD';
          unifiedSignal.state = 'NO_TRADE';
          unifiedSignal.reason = (unifiedSignal.reason || '') + ' · Q:' + (q.reasons || []).join('+');
        }
      } else {
        unifiedSignal.quality = { ok: true, mode: 'off' };
      }
    } catch (eQ) {}

    try {
      const sigTf = fin.tf || tf || S.tf;
      const tfSame = (sigTf === S.tf);
      if ((fin.state === 'STRONG_BUY' || fin.state === 'STRONG_SELL')
          && typeof window.lockStrong === 'function' && tfSame) {
        window.lockStrong(fin.state === 'STRONG_BUY' ? 'BUY' : 'SELL');
        LAB.lastLockTf = S.tf;
        window.__lastLockTf = S.tf;
      }
      if (typeof window.runCandleAutoTest === 'function') window.runCandleAutoTest();
    } catch (eAdv) {}

    try { window.dispatchEvent(new CustomEvent('LAB_SIGNAL', { detail: unifiedSignal })); } catch (e) {}

    const engEl = document.getElementById('labEngines');
    if (engEl) {
      engEl.innerHTML = engines.map(e => {
        const b = e.dir > 0.15 ? 'badge-buy' : e.dir < -0.15 ? 'badge-sell' : 'badge-hold';
        const lab = e.dir > 0.15 ? 'صعود' : e.dir < -0.15 ? 'نزول' : 'خنثی';
        const wfInfo = LAB.engineWeights[e.name];
        const wfTxt = wfInfo && wfInfo.samples >= 8 ? ' · WF ' + Math.round(wfInfo.acc * 100) + '%' : '';
        return '<div class="eng-card"><div class="name">' + e.name + ' ' + (e.valid ? '' : '⚠️') + '</div>' +
          '<div class="out"><span>' + (e.detail || '') + wfTxt + '</span>' +
          '<span class="badge ' + b + '">' + lab + ' · ' + (e.prob * 100).toFixed(0) + '%</span></div></div>';
      }).join('');
    }

    const modelScore = finalSignalAligned(sig.signal, ens.prob);
    const box = document.getElementById('labSignal');
    if (box) {
      const finalSignal = unifiedSignal.signal;
      const sigCls = finalSignal === 'BUY' ? 'BUY' : finalSignal === 'SELL' ? 'SELL' : 'HOLD';
      const confColor = unifiedSignal.confidence >= 75 ? 'gn' : unifiedSignal.confidence >= 55 ? 'yl' : 'rd';
      const oosTxt = wf.formalAcc != null
        ? ('OOS ' + (wf.formalAcc * 100).toFixed(1) + '%' + (wf.edgeVsBaseline != null ? ' · لبه ' + (wf.edgeVsBaseline * 100).toFixed(1) + '%' : ''))
        : (wf.acc != null ? ('WF ' + (wf.acc * 100).toFixed(1) + '%') : '—');
      box.className = 'sig-box ' + sigCls;
      box.innerHTML = '<div class="sig-label">' + finalSignal +
        ' <span style="font-size:14px;opacity:0.9">' + Math.round(Number(summary.confPct) || 0) + '</span></div>' +
        '<div class="sig-meta">' +
          'اطمینان (۰–۱۰۰): <b style="color:var(--' + confColor + ')">' + Math.round(Number(unifiedSignal.confidence) || 0) +
          ' (' + unifiedSignal.confidenceLevel + ')</b><br>' +
          'جهت: ' + summary.dirTxt + ' · توافق: ' + summary.agree + '%<br>' +
          'امتیاز مدل در جهت سیگنال: <b>' + (modelScore * 100).toFixed(0) +
          '%</b> <span style="opacity:.65">(کالیبره‌نشده)</span><br>' +
          'Walk-forward: ' + oosTxt + '<br>' +
          (unifiedSignal.localIntelligence && unifiedSignal.localIntelligence.ok
            ? ('رژیم محلی: <b>' + unifiedSignal.localIntelligence.regime + '</b> · نوسان: ' +
              (unifiedSignal.localIntelligence.volatility.highVol ? 'بالا' : unifiedSignal.localIntelligence.volatility.lowVol ? 'پایین' : 'عادی') +
              ' · منبع: کندل‌های محلی<br>') : '') +
          (unifiedSignal.stratEvo && unifiedSignal.stratEvo.applied
            ? ('استراتژی فعال: <b>' + unifiedSignal.stratEvo.name + '</b> · ' + Math.round((unifiedSignal.stratEvo.acc || 0) * 100) + '%<br>') : '') +
          'مدل معتبر: ' + ens.validCount + ' · هدف: ' + (unifiedSignal.target ? Number(unifiedSignal.target).toFixed(2) : '—') + '<br>' +
          '<div style="margin-top:6px;padding:6px;background:rgba(0,0,0,0.2);border-radius:6px;font-size:11px">' + summary.html + '</div>' +
        '</div>';
    }

    const mEl = document.getElementById('labMetrics');
    if (mEl) {
      const edgeStr = wf.edgeVsBaseline != null
        ? ((wf.edgeVsBaseline >= 0 ? '+' : '') + (wf.edgeVsBaseline * 100).toFixed(1) + '%')
        : '—';
      mEl.innerHTML =
        '<div class="m"><div class="l">OOS Accuracy</div><div class="v">' + (wf.acc != null ? (wf.acc * 100).toFixed(1) + '%' : '—') + '</div></div>' +
        '<div class="m"><div class="l">لبه vs Baseline</div><div class="v">' + edgeStr + '</div></div>' +
        '<div class="m"><div class="l">Precision</div><div class="v">' + (wf.precision != null ? (wf.precision * 100).toFixed(1) + '%' : '—') + '</div></div>' +
        '<div class="m"><div class="l">نمونه OOS</div><div class="v">' + (wf.samples || 0) + '</div></div>' +
        '<div class="m"><div class="l">Audit</div><div class="v">' + (wf.formalStatus || '—') + '</div></div>' +
        '<div class="m"><div class="l">افق Lab</div><div class="v">' + cfg.horizon + '</div></div>';
    }

    const ohlcEl = document.getElementById('labOHLC');
    if (ohlcEl) {
      ohlcEl.innerHTML = fc.map((c, i) => '<tr>' +
        '<td>F' + (i + 1) + '</td>' +
        '<td>' + fmt(c.open) + '</td>' +
        '<td class="sig-buy">' + fmt(c.high) + '</td>' +
        '<td class="sig-sell">' + fmt(c.low) + '</td>' +
        '<td>' + fmt(c.close) + '</td>' +
        '<td class="' + (c.close >= c.open ? 'sig-buy' : 'sig-sell') + '">' + (c.close >= c.open ? '▲' : '▼') + '</td>' +
      '</tr>').join('') || '<tr><td colspan="6">—</td></tr>';
    }

    labRenderChart(data, fc, bands, Math.round(Number(unifiedSignal.confidence) || 0));
    labLedgerSave({
      ts: Date.now(), signal: unifiedSignal.signal, prob: sig.prob, agree: ens.agree,
      tf, symbol: S.symbol, result: 'pending', version: LAB.cfg.version
    });
    labLedgerRender();
    LAB.lastResult = { engines, ens, sig, wf, forecast: fc, tf, unified: unifiedSignal };
    LAB.lastRunTs = Date.now();
    // نرم‌سازی confidence برای جلوگیری از پرش ۶۸→۲۳
    try {
      const c = Number(unifiedSignal.confidence) || 0;
      if (LAB.lastConfEma == null) LAB.lastConfEma = c;
      else LAB.lastConfEma = LAB.lastConfEma * 0.65 + c * 0.35;
      // اگر STRONG قفل است conf را نزدیک EMA نگه دار
      const st = String(unifiedSignal.state || '');
      if (st.indexOf('STRONG') >= 0) {
        unifiedSignal.confidence = Math.round(Math.max(c * 0.4 + LAB.lastConfEma * 0.6, Math.min(c, LAB.lastConfEma + 8)));
      } else if (Math.abs(c - LAB.lastConfEma) > 25 && c < LAB.lastConfEma) {
        // سقوط شدید conf را محدود کن
        unifiedSignal.confidence = Math.round(LAB.lastConfEma * 0.7 + c * 0.3);
      }
      S.labSignal = unifiedSignal;
    } catch (eSm) {}
    // قفل پایداری جهت: حداقل ۳ دقیقه بدون برعکس شدن مگر |dir| خیلی قوی
    try {
      const now = Date.now();
      const st = String(unifiedSignal.state || unifiedSignal.signal || '');
      if (st.indexOf('STRONG_BUY') >= 0 || st === 'BUY') {
        if (LAB.lastStableState === 'SELL' && (now - (LAB.lastStableTs || 0)) < 180000 && Math.abs(ens.dir || 0) < 0.35) {
          unifiedSignal.signal = 'HOLD';
          unifiedSignal.state = 'NO_TRADE';
          unifiedSignal.reason = (unifiedSignal.reason || '') + ' · sticky_hold_anti_flip';
          S.labSignal = unifiedSignal;
        } else {
          LAB.lastStableState = 'BUY';
          LAB.lastStableTs = now;
        }
      } else if (st.indexOf('STRONG_SELL') >= 0 || st === 'SELL') {
        if (LAB.lastStableState === 'BUY' && (now - (LAB.lastStableTs || 0)) < 180000 && Math.abs(ens.dir || 0) < 0.35) {
          unifiedSignal.signal = 'HOLD';
          unifiedSignal.state = 'NO_TRADE';
          unifiedSignal.reason = (unifiedSignal.reason || '') + ' · sticky_hold_anti_flip';
          S.labSignal = unifiedSignal;
        } else {
          LAB.lastStableState = 'SELL';
          LAB.lastStableTs = now;
        }
      }
    } catch (eSt) {}

    // Final invariant: Strict rejection is authoritative at publication time.
    // This is deliberately repeated after rescue/strategy/quality processing.
    if (strictBlocked) {
      console.warn('[STRICT] final invariant enforced · rescue/override suppressed · NO_TRADE');
      fin.state = 'NO_TRADE';
      fin.signal = 'HOLD';
      unifiedSignal.state = 'NO_TRADE';
      unifiedSignal.signal = 'HOLD';
      unifiedSignal.precision = fin;
      unifiedSignal.reason = fin.reason || 'Strict · blocked';
      unifiedSignal.meta = Object.assign({}, unifiedSignal.meta || {}, { strict: true, blocked: true });
      S.labSignal = unifiedSignal;
    }
    window.__currentSignal = unifiedSignal;
    updateNextCandlePrediction(unifiedSignal);

  } catch (err) {
    console.error('labRun', err);
    const box = document.getElementById('labSignal');
    if (box) {
      box.className = 'sig-box HOLD';
      box.innerHTML = '<div class="sig-label">خطا</div><div class="sig-meta">' + String(err.message || err) + '</div>';
    }
  } finally {
    _labRunBusy = false;
    window.__labBusy = false;
    clearTimeout(window.__labBusyT);
    if (fastOpenRun) {
      setTimeout(() => {
        const modalOpen = document.getElementById('labModal')?.classList.contains('open');
        if (modalOpen && !window.__labBusy && !window.__btRunning) labRun(true);
      }, 1200);
    }
  }
}

Object.assign(window, {
  openLab, closeLab, labRun, startBtScheduler, stopBtScheduler,
  startCandleTimer, updateNextCandlePrediction
});

if (typeof window !== 'undefined') {
  if (document.readyState === 'loading') {
    document.addEventListener('DOMContentLoaded', () => startCandleTimer());
  } else {
    startCandleTimer();
  }
}



================================================================================
FILE: js\lab\lab-engines.js
SIZE: 11290
SHA256: 05D823F492B79B7748593E4E0E76B5D1728C6957362B719E94B53E1F30AB54B7
================================================================================
/**
 * js/lab/lab-engines.js
 * Tabdeal Pro Terminal — موتورهای پیشرفته Lab (نسخه 5.6 دقیق)
 * ۷ Kalman  |  ۸ HMM Regime  |  ۹ Wavelet  |  ۱۰ GA-Params
 */

// ═══════════════════════════════════════════
// ─── موتور ۷: Kalman Filter (روی log-price) ───
// ═══════════════════════════════════════════
export function engKalman(data) {
  if (!data || data.length < 40) {
    return { name: 'Kalman', valid: false, dir: 0, prob: 0.5, detail: 'داده ناکافی' };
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
    return { name: 'Kalman', valid: false, dir: 0, prob: 0.5, detail: 'velocity خالی' };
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
    detail: 'slope=' + (slopePct * 100).toFixed(3) + '% · cons=' + consistency.toFixed(2) + ' · gap=' + (priceGap * 100).toFixed(2) + '%'
  };
}

// ═══════════════════════════════════════════
// ─── موتور ۸: HMM Regime ───
// ═══════════════════════════════════════════
export function engHMM(data) {
  if (!data || data.length < 80) {
    return { name: 'HMM Regime', valid: false, dir: 0, prob: 0.5, detail: 'داده ناکافی' };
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
    detail: regime + ' · sh=' + sharpe.toFixed(2) + (flipped ? ' · چرخش' : '') + ' · conf=' + confidence.toFixed(2)
  };
}

// ═══════════════════════════════════════════
// ─── موتور ۹: Wavelet Denoise ───
// ═══════════════════════════════════════════
export function engWavelet(data) {
  if (!data || data.length < 64) {
    return { name: 'Wavelet', valid: false, dir: 0, prob: 0.5, detail: 'داده ناکافی' };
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
    return { name: 'Wavelet', valid: false, dir: 0, prob: 0.5, detail: 'ساختار ناقص' };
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
    detail: 'noise=' + noiseRatio.toFixed(2) + ' · slope=' + (slopePct * 100).toFixed(3) + '%'
  };
}

// ═══════════════════════════════════════════
// ─── موتور ۱۰: GA / Grid Search ───
// ═══════════════════════════════════════════
export function engGAOptimized(data) {
  if (!data || data.length < 120) {
    return { name: 'GA-Params', valid: false, dir: 0, prob: 0.5, detail: 'داده ناکافی' };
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
    return { name: 'GA-Params', valid: false, dir: 0, prob: 0.5, detail: 'نمونه ناکافی' };
  }
  const confMul = Math.max(0.4, Math.min(1.2, (bestAcc - 0.45) / 0.25));
  const dir = Math.max(-1, Math.min(1, bestDir * confMul));
  const prob = Math.max(0.35, Math.min(0.78, 0.5 + dir * 0.3));
  return {
    name: 'GA-Params', valid: true, dir, prob,
    detail: 'EMA' + bestConfig.emaFast + '/' + bestConfig.emaSlow + ' RSI' + bestConfig.rsiP +
            ' · WF=' + Math.round(bestAcc * 100) + '% (n=' + bestTotal + ')'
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

// ═══════════════════════════════════════════
export const newEngines = [
  engKalman,
  engHMM,
  engWavelet,
  engGAOptimized
];


================================================================================
FILE: js\lab\lab-engines-v6.js
SIZE: 26263
SHA256: 6A216A88F80CE3879E0706339FD28CBEB05C0FEC4B5CBC91A782543C0204F14F
================================================================================
/**
 * js/lab/lab-engines-v6.js
 * موتورهای حرفه‌ای v6 — دقت سیگنال و پیش‌بینی
 * ۱۱ CVD / Order Flow
 * ۱۲ VWAP Session
 * ۱۳ Support/Resistance Magnet
 * ۱۴ MTF Confluence
 * ۱۵ Pattern Similarity Forecast
 * ۱۶ Whale Detector
 * ۱۷ Bollinger Bands  🆕
 * ۱۸ Fibonacci Retracement  🆕
 */

// ═══════════════════════════════════════════
// helpers
// ═══════════════════════════════════════════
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

// ═══════════════════════════════════════════
// ۱۱) CVD — Cumulative Volume Delta
// ═══════════════════════════════════════════
export function engCVD(data) {
  if (!data || data.length < 40) {
    return { name: 'CVD/Flow', valid: false, dir: 0, prob: 0.5, detail: 'داده ناکافی' };
  }
  const hasVol = data.slice(-30).some(c => (c.volume || 0) > 0);
  if (!hasVol) {
    return { name: 'CVD/Flow', valid: false, dir: 0, prob: 0.5, detail: 'حجم موجود نیست' };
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
    detail: 'Δcvd=' + normSlope.toFixed(3) +
            (divergence ? (divergence > 0 ? ' · واگرایی صعودی' : ' · واگرایی نزولی') : '')
  };
}

// ═══════════════════════════════════════════
// ۱۲) VWAP + انحراف معیار
// ═══════════════════════════════════════════
export function engVWAP(data) {
  if (!data || data.length < 30) {
    return { name: 'VWAP', valid: false, dir: 0, prob: 0.5, detail: 'داده ناکافی' };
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
    detail: 'z=' + z.toFixed(2) + ' · σ=' + (std / price * 100).toFixed(2) + '%'
  };
}

// ═══════════════════════════════════════════
// ۱۳) Support / Resistance Magnet
// ═══════════════════════════════════════════
export function engSRLevels(data) {
  if (!data || data.length < 50) {
    return { name: 'S/R Levels', valid: false, dir: 0, prob: 0.5, detail: 'داده ناکافی' };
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
  let detail = 'خنثی';
  const distS = nearestS ? (price - nearestS.price) / lastAtr : 99;
  const distR = nearestR ? (nearestR.price - price) / lastAtr : 99;
  if (distS < 0.8 && distS < distR) {
    dir = 0.45 + Math.max(0, 0.3 - distS * 0.3);
    detail = 'نزدیک حمایت · d=' + distS.toFixed(2) + 'ATR';
  } else if (distR < 0.8 && distR < distS) {
    dir = -(0.45 + Math.max(0, 0.3 - distR * 0.3));
    detail = 'نزدیک مقاومت · d=' + distR.toFixed(2) + 'ATR';
  } else if (distS < distR) {
    dir = 0.15; detail = 'فضای تا R بیشتر';
  } else if (distR < distS) {
    dir = -0.15; detail = 'فضای تا S بیشتر';
  }
  if (nearestR && data[n - 1].close > nearestR.price && data[n - 2].close <= nearestR.price) {
    dir = 0.7; detail = 'شکست مقاومت';
  }
  if (nearestS && data[n - 1].close < nearestS.price && data[n - 2].close >= nearestS.price) {
    dir = -0.7; detail = 'شکست حمایت';
  }
  return {
    name: 'S/R Levels', valid: true,
    dir: Math.max(-1, Math.min(1, dir)),
    prob: Math.max(0.35, Math.min(0.78, 0.5 + dir * 0.3)),
    detail, meta: { nearestS, nearestR, atr: lastAtr }
  };
}

// ═══════════════════════════════════════════
// ۱۴) MTF Confluence
// ═══════════════════════════════════════════
export function engMTF(data) {
  if (!data || data.length < 90) {
    return { name: 'MTF Confluence', valid: false, dir: 0, prob: 0.5, detail: 'داده ناکافی' };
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
            ' · توافق ' + agree + '/3'
  };
}

// ═══════════════════════════════════════════
// ۱۵) Pattern Similarity
// ═══════════════════════════════════════════
export function engPatternSim(data, horizon = 8) {
  if (!data || data.length < 80) {
    return { name: 'PatternSim', valid: false, dir: 0, prob: 0.5, detail: 'داده ناکافی', forecast: [] };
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
    return { name: 'PatternSim', valid: false, dir: 0, prob: 0.5, detail: 'الگو ناقص', forecast: [] };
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
    return { name: 'PatternSim', valid: false, dir: 0, prob: 0.5, detail: 'بدون تطبیق', forecast: [] };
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
    detail: 'matches=' + top.length + ' · E[r]=' + (expRet * 100).toFixed(2) +
            '% · hit=' + Math.round(confAcc * 100) + '%',
    forecast
  };
}

// ═══════════════════════════════════════════
// ۱۶) Whale Detector
// ═══════════════════════════════════════════
export function engWhale(data) {
  if (!data || data.length < 40) {
    return { name: 'نهنگ / Whale', valid: false, dir: 0, prob: 0.5, detail: 'داده ناکافی' };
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
        events.push((dirSign > 0 ? '🟢 ضربه' : '🔴 ضربه') + ' RVOL×' + rvol.toFixed(1) + ' z=' + z.toFixed(1));
      }
    } else if (bodyRatio <= 0.28 && atrRatio >= 0.6) {
      const mid = (c.high + c.low) / 2;
      const absorbDir = c.close >= mid ? 1 : -1;
      const w = spikeStr * 0.7 * ageDecay;
      score += absorbDir * w * 0.4;
      confBoost += w * 0.1;
      if (k <= 2) {
        events.push((absorbDir > 0 ? '🟢 جذب' : '🔴 جذب') + ' RVOL×' + rvol.toFixed(1));
      }
    } else {
      const delta = buy - sell;
      const dirSign = delta >= 0 ? 1 : -1;
      const w = spikeStr * 0.45 * ageDecay;
      score += dirSign * w * 0.35;
      if (k === 0 && rvol >= 3) {
        events.push((dirSign > 0 ? '🟢' : '🔴') + ' vol×' + rvol.toFixed(1));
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
        events.push((deltaNorm > 0 ? 'Δخرید' : 'Δفروش') + ' ' + (deltaNorm * 100).toFixed(0) + '%');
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
      events.push('⚡ climax فروش سقف');
      confBoost += 0.12;
    } else if (nearLow && last.close > last.open) {
      score += 0.35;
      events.push('⚡ climax خرید کف');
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
    events.push('انباشت×' + runBuy);
  }
  if (runSell >= 3) {
    score -= Math.min(0.4, runSell * 0.1);
    events.push('توزیع×' + runSell);
  }
  const lastRange = last.high - last.low;
  if (lastRange > atr * 1.8 && lastRvol >= 1.6) {
    const shockDir = last.close >= last.open ? 1 : -1;
    const mag = Math.min(0.45, (lastRange / atr - 1.5) * 0.2 + (lastRvol - 1.5) * 0.08);
    score += shockDir * mag;
    events.push('⚡ شوک ' + (shockDir > 0 ? 'صعودی' : 'نزولی') + ' ×' + (lastRange / atr).toFixed(1) + 'ATR');
    confBoost += 0.1;
  }
  try {
    const Sref = (typeof window !== 'undefined' && window.S) ? window.S : null;
    if (Sref && typeof Sref.obImbalance === 'number' &&
        Sref.obUpdatedAt && (Date.now() - Sref.obUpdatedAt) < 15000) {
      const imb = Sref.obImbalance;
      if (Math.abs(imb) >= 0.22) {
        score += Math.max(-1, Math.min(1, imb * 1.2)) * 0.3;
        events.push((imb > 0 ? '📘 bid↑' : '📕 ask↑') + ' ' + (Math.abs(imb) * 100).toFixed(0) + '%');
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
  const sideLabel = score > 0.12 ? 'خرید/صعودی' : score < -0.12 ? 'فروش/نزولی' : 'خنثی';
  const pctLabel = Math.round(Math.min(99, Math.abs(score) * 100));
  const head = active ? (sideLabel + ' ' + pctLabel + '%') : 'آرام';
  return {
    name: 'نهنگ / Whale', valid: active,
    dir: active ? score : 0, prob,
    detail: active
      ? (head + (events.length ? ' · ' + events.slice(0, 3).join(' · ') : ''))
      : ('آرام · medVol=' + (medVol >= 1 ? medVol.toFixed(0) : medVol.toFixed(3))),
    whale: active, whaleScore: score, events,
    metrics: { medVol, meanVol, lastRvol: +lastRvol.toFixed(2), atr: +atr.toFixed(4) }
  };
}

// ═══════════════════════════════════════════
// ۱۷) 🆕 Bollinger Bands
// ═══════════════════════════════════════════
export function engBollinger(data) {
  if (!data || data.length < 30) {
    return { name: 'Bollinger', valid: false, dir: 0, prob: 0.5, detail: 'داده ناکافی' };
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
    return { name: 'Bollinger', valid: false, dir: 0, prob: 0.5, detail: 'SMA/Std صفر' };
  }
  const upper = sma[i] + mult * std[i];
  const lower = sma[i] - mult * std[i];
  const price = closes[i];
  const bbPos = (price - lower) / (upper - lower || 1e-9);
  const bandwidth = (upper - lower) / (sma[i] || 1);
  let dir = 0, prob = 0.5, detail = '';
  if (bbPos > 0.95) { dir = -0.45; prob = 0.62; detail = 'باند بالا · احتمال برگشت'; }
  else if (bbPos < 0.05) { dir = 0.45; prob = 0.62; detail = 'باند پایین · احتمال برگشت'; }
  else if (bbPos > 0.75) { dir = -0.20; prob = 0.55; detail = 'نزدیک بالا'; }
  else if (bbPos < 0.25) { dir = 0.20; prob = 0.55; detail = 'نزدیک پایین'; }
  else { dir = 0; prob = 0.5; detail = 'داخل باند · خنثی'; }
  if (bandwidth < 0.02 && Math.abs(dir) < 0.1) detail += ' · Squeeze';
  return {
    name: 'Bollinger', valid: true,
    dir: Math.max(-1, Math.min(1, dir)),
    prob: Math.max(0.35, Math.min(0.75, prob)),
    detail: detail + ' · BB%=' + bbPos.toFixed(2) + ' · BW=' + (bandwidth * 100).toFixed(1) + '%',
    bbPos, upper, lower, bandwidth
  };
}

// ═══════════════════════════════════════════
// ۱۸) 🆕 Fibonacci Retracement
// ═══════════════════════════════════════════
export function engFibonacci(data) {
  if (!data || data.length < 60) {
    return { name: 'Fibonacci', valid: false, dir: 0, prob: 0.5, detail: 'داده ناکافی' };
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
    return { name: 'Fibonacci', valid: false, dir: 0, prob: 0.5, detail: 'swing یافت نشد' };
  }
  const price = data[n - 1].close;
  const isUpTrend = lastHigh.i > lastLow.i;
  const diff = Math.abs(lastHigh.price - lastLow.price);
  if (diff < 1e-9) {
    return { name: 'Fibonacci', valid: false, dir: 0, prob: 0.5, detail: 'swing صفر' };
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
    dir = isUpTrend ? 0.65 : -0.65; prob = 0.68; detail = 'اصلاح 0.382 · ورود پولبک';
  } else if (fibPos >= 0.4 && fibPos < 0.55) {
    dir = isUpTrend ? 0.55 : -0.55; prob = 0.62; detail = 'اصلاح 0.5 · میان‌راه';
  } else if (fibPos >= 0.55 && fibPos < 0.68) {
    dir = isUpTrend ? 0.70 : -0.70; prob = 0.72; detail = 'اصلاح 0.618 · طلایی';
  } else if (fibPos >= 0.68 && fibPos < 0.82) {
    dir = isUpTrend ? 0.40 : -0.40; prob = 0.58; detail = 'اصلاح 0.786 · آخرین فرصت';
  } else if (fibPos < 0.1) {
    dir = isUpTrend ? 0.25 : -0.25; prob = 0.55; detail = 'نزدیک High · ادامه روند';
  } else {
    dir = 0; prob = 0.5; detail = 'خارج از سطوح فیبوناچی';
  }
  return {
    name: 'Fibonacci', valid: true,
    dir: Math.max(-1, Math.min(1, dir)),
    prob: Math.max(0.35, Math.min(0.78, prob)),
    detail: detail + ' · fib=' + fibPos.toFixed(2) + ' · ' + (isUpTrend ? 'صعودی' : 'نزولی'),
    fibPos, levels, isUpTrend
  };
}

// ═══════════════════════════════════════════
// 📦 Export نهایی
// ═══════════════════════════════════════════
export const enginesV6 = [
  engCVD,
  engVWAP,
  engSRLevels,
  engMTF,
  engPatternSim,
  engWhale,
  engBollinger,   // 🆕
  engFibonacci    // 🆕
];

<script setup>
import { ref, computed } from 'vue'

// 0 = Hamburger (3 lines), 100 = Close ("×")
const progress = ref(0)
const isSlowMotion = ref(false)
const showGuides = ref(true)
const activePhase = ref('smooth') // 'smooth' | 'step1' | 'step2' | 'step3'

let animFrame = null

function animateTo(target) {
  activePhase.value = 'smooth'
  if (animFrame) cancelAnimationFrame(animFrame)
  const start = progress.value
  const diff = target - start
  const duration = isSlowMotion.value ? 1800 : 420
  const startTime = performance.now()

  function tick(now) {
    const elapsed = now - startTime
    const t = Math.min(1, elapsed / duration)
    // easeInOutCubic
    const eased = t < 0.5 ? 4 * t * t * t : 1 - Math.pow(-2 * t + 2, 3) / 2
    progress.value = Math.round(start + diff * eased)
    if (t < 1) {
      animFrame = requestAnimationFrame(tick)
    } else {
      animFrame = null
    }
  }
  animFrame = requestAnimationFrame(tick)
}

function toggleMorph() {
  animateTo(progress.value >= 50 ? 0 : 100)
}

function setStep(phase) {
  if (animFrame) cancelAnimationFrame(animFrame)
  activePhase.value = phase
  if (phase === 'reset') {
    progress.value = 0
  } else if (phase === 'step1') {
    progress.value = 35
  } else if (phase === 'step2') {
    progress.value = 65
  } else if (phase === 'step3') {
    progress.value = 100
  }
}

// Compute individual bar transforms based on progress (0..100) or decomposition phase
const barMetrics = computed(() => {
  const p = progress.value / 100

  if (activePhase.value === 'step1') {
    // Only translateY to center (distance = 44px in magnified stage, equivalent to 10px in real icon)
    return {
      topY: 44,
      topRot: 0,
      midOpacity: 1,
      midScale: 1,
      botY: -44,
      botRot: 0,
      cssTopY: '10px',
      cssTopRot: '0deg',
      cssMidOpacity: '1',
      cssBotY: '-10px',
      cssBotRot: '0deg',
    }
  }
  if (activePhase.value === 'step2') {
    // Center + hide middle bar
    return {
      topY: 44,
      topRot: 0,
      midOpacity: 0,
      midScale: 0.2,
      botY: -44,
      botRot: 0,
      cssTopY: '10px',
      cssTopRot: '0deg',
      cssMidOpacity: '0',
      cssBotY: '-10px',
      cssBotRot: '0deg',
    }
  }

  // Smooth continuous interpolation (0..100)
  const topY = +(44 * p).toFixed(1)
  const topRot = +(45 * p).toFixed(1)
  const midOpacity = +(1 - p).toFixed(2)
  const midScale = +(1 - 0.8 * p).toFixed(2)
  const botY = +(-44 * p).toFixed(1)
  const botRot = +(-45 * p).toFixed(1)

  return {
    topY,
    topRot,
    midOpacity,
    midScale,
    botY,
    botRot,
    cssTopY: `${(10 * p).toFixed(1)}px`,
    cssTopRot: `${topRot}deg`,
    cssMidOpacity: `${midOpacity}`,
    cssBotY: `${(-10 * p).toFixed(1)}px`,
    cssBotRot: `${botRot}deg`,
  }
})

const onSliderInput = () => {
  activePhase.value = 'smooth'
}
</script>

<template>
  <section id="chapter-4" class="chapter-card">
    <div class="chapter-header">
      <div>
        <span class="chapter-badge is-morph">CHAPTER 4 ｜ 変形のひみつ</span>
        <h2 class="chapter-title">3本線 → 「×」変形の仕組み解説</h2>
        <p class="chapter-lead">
          ボタンの中の3本の線（<code>&lt;span&gt;</code>）が、それぞれどう動いて「×」になるのかを拡大レンズで観察しよう！
        </p>
      </div>

      <div class="morph-top-controls">
        <button
          type="button"
          class="soft-btn"
          :class="{ active: isSlowMotion }"
          @click="isSlowMotion = !isSlowMotion"
        >
          🐢 スロー再生：{{ isSlowMotion ? 'ON' : 'OFF' }}
        </button>
        <button
          type="button"
          class="primary-btn"
          :class="{ 'is-open': progress >= 50 }"
          @click="toggleMorph"
        >
          {{ progress >= 50 ? '☰ 3本線にもどす' : '✕ 「×」に変形させる' }}
        </button>
      </div>
    </div>

    <!-- Step-by-step Decomposition Buttons -->
    <div class="decomp-bar">
      <span class="decomp-label">コマ送り分解ステップ：</span>
      <button type="button" class="soft-btn" :class="{ active: progress === 0 }" @click="setStep('reset')">
        0. 元の3本線
      </button>
      <button type="button" class="soft-btn" :class="{ active: activePhase === 'step1' }" @click="setStep('step1')">
        1. 上下を中央に集める
      </button>
      <button type="button" class="soft-btn" :class="{ active: activePhase === 'step2' }" @click="setStep('step2')">
        2. 真ん中を消す
      </button>
      <button type="button" class="soft-btn" :class="{ active: progress === 100 }" @click="setStep('step3')">
        3. ±45° 回転して「×」完成！
      </button>
    </div>

    <div class="morph-grid">
      <!-- Left: Magnified Lens Canvas -->
      <div class="lens-column">
        <div class="lens-stage">
          <div class="lens-header">
            <span>🔍 拡大レンズ（クリックでも開閉できます）</span>
            <label class="guide-check">
              <input v-model="showGuides" type="checkbox" />
              中心ガイド線
            </label>
          </div>

          <button
            type="button"
            class="magnified-icon-box"
            aria-label="拡大アイコンを変形させる"
            @click="toggleMorph"
          >
            <!-- Crosshair Center Guides -->
            <template v-if="showGuides">
              <div class="guide-h" aria-hidden="true"></div>
              <div class="guide-v" aria-hidden="true"></div>
              <div class="guide-center-dot" aria-hidden="true"></div>
            </template>

            <!-- Bar 1 (Top) -->
            <span
              class="morph-bar bar-1"
              :style="{
                transform: `translateY(${barMetrics.topY}px) rotate(${barMetrics.topRot}deg)`
              }"
            >
              <em class="bar-tag">1本目</em>
            </span>

            <!-- Bar 2 (Middle) -->
            <span
              class="morph-bar bar-2"
              :style="{
                opacity: barMetrics.midOpacity,
                transform: `scaleX(${barMetrics.midScale})`
              }"
            >
              <em class="bar-tag">2本目</em>
            </span>

            <!-- Bar 3 (Bottom) -->
            <span
              class="morph-bar bar-3"
              :style="{
                transform: `translateY(${barMetrics.botY}px) rotate(${barMetrics.botRot}deg)`
              }"
            >
              <em class="bar-tag">3本目</em>
            </span>
          </button>

          <!-- Scrubbable Progress Slider -->
          <div class="slider-box">
            <div class="slider-labels">
              <span>☰ 0%（閉じ）</span>
              <strong>変形度：{{ progress }}%</strong>
              <span>✕ 100%（開き）</span>
            </div>
            <input
              v-model.number="progress"
              type="range"
              min="0"
              max="100"
              class="morph-slider"
              @input="onSliderInput"
            />
          </div>
        </div>
      </div>

      <!-- Right: 3-Bar Role Breakdown + Live CSS -->
      <div class="breakdown-column">
        <div class="bar-card bar-card-1">
          <div class="bar-card-head">
            <span class="color-dot c1"></span>
            <strong>1本目（上の線）</strong>
            <code>span:nth-child(1)</code>
          </div>
          <p>下に移動して中央に重なり、時計回りに <strong>+45°</strong> 回転します。</p>
          <div class="live-val">
            <code>transform: translateY({{ barMetrics.cssTopY }}) rotate({{ barMetrics.cssTopRot }});</code>
          </div>
        </div>

        <div class="bar-card bar-card-2">
          <div class="bar-card-head">
            <span class="color-dot c2"></span>
            <strong>2本目（真ん中の線）</strong>
            <code>span:nth-child(2)</code>
          </div>
          <p>「×」には不要なので、透明（<code>opacity: 0</code>）にしてスッと消えます。</p>
          <div class="live-val">
            <code>opacity: {{ barMetrics.cssMidOpacity }}; transform: scaleX({{ barMetrics.midScale }});</code>
          </div>
        </div>

        <div class="bar-card bar-card-3">
          <div class="bar-card-head">
            <span class="color-dot c3"></span>
            <strong>3本目（下の線）</strong>
            <code>span:nth-child(3)</code>
          </div>
          <p>上に移動して中央に重なり、反時計回りに <strong>-45°</strong> 回転します。</p>
          <div class="live-val">
            <code>transform: translateY({{ barMetrics.cssBotY }}) rotate({{ barMetrics.cssBotRot }});</code>
          </div>
        </div>

        <div class="callout-note">
          <span class="callout-icon">📐</span>
          <div>
            <strong>なぜ <code>translateY</code> と <code>rotate</code> の両方がいるの？</strong><br />
            もし回転（<code>rotate</code>）だけすると、上と下の線が離れたまま斜めになってしまいます。まず <code>translateY</code> で<strong>真ん中の1点に重ねてから回転</strong>させることで、きれいな「×」になります！
          </div>
        </div>
      </div>
    </div>
  </section>
</template>

<style scoped>
.morph-top-controls {
  display: flex;
  flex-wrap: wrap;
  gap: 0.6rem;
  align-items: center;
}

.decomp-bar {
  display: flex;
  flex-wrap: wrap;
  align-items: center;
  gap: 0.5rem;
  margin-bottom: 1.25rem;
}

.decomp-label {
  font-size: 0.85rem;
  font-weight: 700;
  color: var(--text-sub);
}

.morph-grid {
  display: grid;
  grid-template-columns: 1fr 1.15fr;
  gap: 1.4rem;
  align-items: start;
}

.lens-stage {
  background: #f8fafc;
  border: 2px solid var(--border-color);
  border-radius: 16px;
  padding: 1.1rem;
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 1.1rem;
}

.lens-header {
  width: 100%;
  display: flex;
  justify-content: space-between;
  align-items: center;
  font-size: 0.8rem;
  font-weight: 700;
  color: var(--text-sub);
}

.guide-check {
  display: inline-flex;
  align-items: center;
  gap: 0.35rem;
  cursor: pointer;
}

.magnified-icon-box {
  width: 220px;
  height: 220px;
  border-radius: 26px;
  border: 3px solid #cbd5e1;
  background-color: #ffffff;
  background-image:
    linear-gradient(to right, #f1f5f9 1px, transparent 1px),
    linear-gradient(to bottom, #f1f5f9 1px, transparent 1px);
  background-size: 22px 22px;
  position: relative;
  box-shadow: inset 0 2px 10px rgba(15, 23, 42, 0.04), var(--shadow-sm);
  transition: border-color 0.2s ease;
}

.magnified-icon-box:hover {
  border-color: var(--css-color);
}

.guide-h {
  position: absolute;
  left: 14px;
  right: 14px;
  top: 50%;
  height: 1.5px;
  border-top: 1.5px dashed #94a3b8;
  pointer-events: none;
}

.guide-v {
  position: absolute;
  top: 14px;
  bottom: 14px;
  left: 50%;
  width: 1.5px;
  border-left: 1.5px dashed #94a3b8;
  pointer-events: none;
}

.guide-center-dot {
  position: absolute;
  top: 50%;
  left: 50%;
  width: 8px;
  height: 8px;
  border-radius: 50%;
  background: #64748b;
  transform: translate(-50%, -50%);
  pointer-events: none;
}

/* The 3 Color-Coded Bars */
.morph-bar {
  position: absolute;
  left: 38px;
  width: 140px;
  height: 16px;
  border-radius: 999px;
  display: flex;
  align-items: center;
  justify-content: center;
  transform-origin: center center;
  box-shadow: 0 3px 8px rgba(15, 23, 42, 0.14);
}

.bar-tag {
  font-style: normal;
  font-family: var(--font-heading);
  font-size: 0.65rem;
  font-weight: 800;
  color: #ffffff;
  letter-spacing: 0.04em;
  pointer-events: none;
}

/* Vertical positions centered at 110px: top=58 (center 66), mid=102 (center 110), bot=146 (center 154) -> diff = 44px */
.bar-1 {
  top: 58px;
  background: #f97316;
}

.bar-2 {
  top: 102px;
  background: #eab308;
}

.bar-3 {
  top: 146px;
  background: #3b82f6;
}

/* Slider */
.slider-box {
  width: 100%;
  background: #ffffff;
  border: 1.5px solid var(--border-color);
  border-radius: 12px;
  padding: 0.75rem 0.95rem;
}

.slider-labels {
  display: flex;
  justify-content: space-between;
  font-size: 0.78rem;
  color: var(--text-sub);
  margin-bottom: 0.45rem;
}

.slider-labels strong {
  color: var(--open-color);
}

.morph-slider {
  width: 100%;
  accent-color: #059669;
  cursor: pointer;
}

/* Breakdown Cards */
.breakdown-column {
  display: flex;
  flex-direction: column;
  gap: 0.75rem;
}

.bar-card {
  padding: 0.85rem 1rem;
  border-radius: 13px;
  border: 2px solid var(--border-color);
  background: #ffffff;
}

.bar-card-1 {
  border-left: 6px solid #f97316;
}
.bar-card-2 {
  border-left: 6px solid #eab308;
}
.bar-card-3 {
  border-left: 6px solid #3b82f6;
}

.bar-card-head {
  display: flex;
  align-items: center;
  gap: 0.5rem;
  margin-bottom: 0.3rem;
}

.bar-card-head code {
  margin-left: auto;
  font-size: 0.74rem;
  background: var(--bg-soft);
  padding: 0.12rem 0.45rem;
  border-radius: 6px;
  color: var(--text-sub);
}

.color-dot {
  width: 12px;
  height: 12px;
  border-radius: 50%;
}

.color-dot.c1 {
  background: #f97316;
}
.color-dot.c2 {
  background: #eab308;
}
.color-dot.c3 {
  background: #3b82f6;
}

.bar-card p {
  margin: 0 0 0.45rem;
  font-size: 0.84rem;
  color: var(--text-sub);
}

.live-val {
  background: #1e293b;
  color: #7dd3fc;
  padding: 0.4rem 0.65rem;
  border-radius: 8px;
  font-size: 0.76rem;
  overflow-x: auto;
}

@media (max-width: 900px) {
  .morph-grid {
    grid-template-columns: 1fr;
  }
}
</style>

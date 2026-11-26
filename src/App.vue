<script setup>
import PositionPrepSection from './components/PositionPrepSection.vue'
import StepFlowSection from './components/StepFlowSection.vue'
import XrayViewportSection from './components/XrayViewportSection.vue'
import CssLabSection from './components/CssLabSection.vue'
import IconMorphSection from './components/IconMorphSection.vue'

const chapters = [
  { id: 'chapter-0', num: '00', label: '配置と重なり' },
  { id: 'chapter-1', num: '01', label: '3ステップ構造' },
  { id: 'chapter-2', num: '02', label: 'X線可視化ビュー' },
  { id: 'chapter-3', num: '03', label: 'CSS実験ラボ' },
  { id: 'chapter-4', num: '04', label: '3本線→×変形' },
]
</script>

<template>
  <div class="app-shell">
    <!-- Hero Header -->
    <header class="hero-banner">
      <div class="container hero-inner">
        <div class="hero-text">
          <div class="hero-kicker">📘 見て・さわってわかる Web制作ビジュアル教材</div>
          <h1 class="hero-title">
            <span class="hero-emoji" aria-hidden="true">🍔</span>
            ハンバーガーメニューのしくみ図鑑
          </h1>
          <p class="hero-subtitle">
            「どうやって隠れて、どうやって出てくるの？」を分解して理解しよう。<br />
            HTML・JavaScript・CSSの役割から、画面外の透視ビュー、3本線→「×」の変形まで実際に動かしながら学べます。
          </p>
        </div>

        <div class="hero-legend-card">
          <div class="legend-title">この教材の色わけルール</div>
          <div class="legend-rows">
            <div class="legend-row">
              <span class="tech-pill html">HTML</span>
              <span>ボタンとメニューの「部品」</span>
            </div>
            <div class="legend-row">
              <span class="tech-pill js">JS</span>
              <span>クラスを付け外しする「スイッチ」</span>
            </div>
            <div class="legend-row">
              <span class="tech-pill css">CSS</span>
              <span>位置・動き・変形を作る「見た目」</span>
            </div>
          </div>
        </div>
      </div>
    </header>

    <!-- Sticky Chapter Navigation -->
    <nav class="sticky-nav" aria-label="学習チャプター移動">
      <div class="container nav-inner">
        <a
          v-for="ch in chapters"
          :key="ch.id"
          :href="`#${ch.id}`"
          class="nav-pill"
        >
          <span class="nav-num">{{ ch.num }}</span>
          <span>{{ ch.label }}</span>
        </a>
      </div>
    </nav>

    <!-- Main Content -->
    <main class="container main-content">
      <PositionPrepSection />
      <StepFlowSection />
      <XrayViewportSection />
      <CssLabSection />
      <IconMorphSection />

      <!-- Summary Card -->
      <section class="summary-card">
        <h2>🎓 おさらい：ハンバーガーメニューの3大ポイント</h2>
        <div class="summary-grid">
          <div class="summary-item">
            <div class="sum-num">1</div>
            <h3>JSはクラスを付け外しするだけ</h3>
            <p>
              <code>classList.toggle('is-open')</code> がスイッチの役割。アニメーション本体はCSSに任せます。
            </p>
          </div>
          <div class="summary-item">
            <div class="sum-num">2</div>
            <h3>待機中は「画面の枠外」にいる</h3>
            <p>
              <code>transform: translateX(100%)</code> で外に待機させ、<code>overflow: hidden</code> と <code>visibility: hidden</code> で安全に隠します。
            </p>
          </div>
          <div class="summary-item">
            <div class="sum-num">3</div>
            <h3>「×」は3本の線を重ねて回転</h3>
            <p>
              上下の線を <code>translateY</code> で中央に集め、真ん中を消して <code>±45deg</code> 回転させます。
            </p>
          </div>
        </div>
      </section>
    </main>

    <footer class="app-footer">
      <div class="container">
        ハンバーガーメニューのしくみ図鑑 — Vite + Vue 3 Interactive Learning Lab
      </div>
    </footer>
  </div>
</template>

<style scoped>
.container {
  max-width: 1080px;
  margin: 0 auto;
  padding: 0 1.25rem;
}

/* Hero Banner */
.hero-banner {
  background: linear-gradient(135deg, #ffffff 0%, #eff6ff 55%, #fff7ed 100%);
  border-bottom: 2px solid var(--border-color);
  padding: 2.4rem 0 2rem;
}

.hero-inner {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 1.75rem;
  flex-wrap: wrap;
}

.hero-text {
  flex: 1 1 480px;
}

.hero-kicker {
  display: inline-block;
  font-family: var(--font-heading);
  font-size: 0.82rem;
  font-weight: 800;
  color: var(--css-color);
  background: #ffffff;
  border: 1.5px solid var(--css-border);
  padding: 0.25rem 0.8rem;
  border-radius: 999px;
  margin-bottom: 0.75rem;
}

.hero-title {
  font-size: 2.1rem;
  font-weight: 800;
  color: var(--text-main);
  display: flex;
  align-items: center;
  gap: 0.5rem;
  flex-wrap: wrap;
}

.hero-emoji {
  font-size: 2.2rem;
}

.hero-subtitle {
  margin: 0.75rem 0 0;
  color: var(--text-sub);
  font-size: 0.98rem;
}

.hero-legend-card {
  flex: 0 1 300px;
  background: #ffffff;
  border: 2px solid var(--border-color);
  border-radius: 16px;
  padding: 1rem 1.15rem;
  box-shadow: var(--shadow-sm);
}

.legend-title {
  font-family: var(--font-heading);
  font-size: 0.84rem;
  font-weight: 800;
  color: var(--text-muted);
  margin-bottom: 0.65rem;
}

.legend-rows {
  display: flex;
  flex-direction: column;
  gap: 0.45rem;
}

.legend-row {
  display: flex;
  align-items: center;
  gap: 0.6rem;
  font-size: 0.84rem;
  font-weight: 600;
  color: var(--text-main);
}

/* Chapter Nav (scrolls naturally to maximize viewport height) */
.sticky-nav {
  background: #ffffff;
  border-bottom: 1.5px solid var(--border-color);
  padding: 0.65rem 0;
}

.nav-inner {
  display: flex;
  align-items: center;
  gap: 0.6rem;
  overflow-x: auto;
}

.nav-pill {
  display: inline-flex;
  align-items: center;
  gap: 0.45rem;
  text-decoration: none;
  color: var(--text-main);
  background: #f8fafc;
  border: 1.5px solid var(--border-color);
  padding: 0.4rem 0.9rem;
  border-radius: 999px;
  font-family: var(--font-heading);
  font-size: 0.86rem;
  font-weight: 700;
  white-space: nowrap;
  transition: all 0.15s ease;
}

.nav-pill:hover {
  background: var(--css-bg);
  border-color: var(--css-color);
  color: var(--css-color);
}

.nav-num {
  font-family: var(--font-mono);
  font-size: 0.74rem;
  font-weight: 800;
  background: var(--css-color);
  color: #ffffff;
  padding: 0.08rem 0.42rem;
  border-radius: 999px;
}

/* Main */
.main-content {
  padding-top: 2rem;
  padding-bottom: 2.5rem;
}

/* Summary Card */
.summary-card {
  background: linear-gradient(135deg, #ecfdf5 0%, #eff6ff 100%);
  border: 2px solid var(--open-border);
  border-radius: var(--radius-lg);
  padding: 1.75rem 2rem;
  box-shadow: var(--shadow-sm);
}

.summary-card h2 {
  font-size: 1.35rem;
  font-weight: 800;
  margin-bottom: 1.15rem;
  color: #065f46;
}

.summary-grid {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 1rem;
}

.summary-item {
  background: #ffffff;
  border: 1.5px solid var(--border-color);
  border-radius: 14px;
  padding: 1rem 1.1rem;
}

.sum-num {
  width: 28px;
  height: 28px;
  border-radius: 50%;
  background: var(--open-color);
  color: #ffffff;
  font-family: var(--font-heading);
  font-weight: 800;
  font-size: 0.9rem;
  display: flex;
  align-items: center;
  justify-content: center;
  margin-bottom: 0.5rem;
}

.summary-item h3 {
  font-size: 0.96rem;
  margin-bottom: 0.35rem;
}

.summary-item p {
  margin: 0;
  font-size: 0.83rem;
  color: var(--text-sub);
}

.app-footer {
  border-top: 1.5px solid var(--border-color);
  background: #ffffff;
  padding: 1.25rem 0;
  text-align: center;
  font-size: 0.82rem;
  color: var(--text-muted);
}

@media (max-width: 768px) {
  .hero-title {
    font-size: 1.65rem;
  }
  .summary-grid {
    grid-template-columns: 1fr;
  }
}
</style>

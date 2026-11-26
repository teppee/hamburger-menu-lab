<script setup>
import { ref } from 'vue'

const isOpen = ref(false)
const activeStep = ref(1)
const pulseJs = ref(false)

function toggleDemo() {
  isOpen.value = !isOpen.value
  pulseJs.value = true
  setTimeout(() => {
    pulseJs.value = false
  }, 600)
}
</script>

<template>
  <section id="chapter-1" class="chapter-card">
    <div class="chapter-header">
      <div>
        <span class="chapter-badge is-html">CHAPTER 1 ｜ 全体像をつかもう</span>
        <h2 class="chapter-title">3ステップ構造解説：HTML → JS → CSS のリレー</h2>
        <p class="chapter-lead">
          ハンバーガーメニューは「難しい魔法」ではありません。たった<strong>3つの役割分担</strong>で動いています。
        </p>
      </div>
      <button
        type="button"
        class="primary-btn"
        :class="{ 'is-open': isOpen }"
        @click="toggleDemo"
      >
        <span>{{ isOpen ? '✕ メニューを閉じる' : '☰ クリックしてリレーを体験' }}</span>
      </button>
    </div>

    <!-- Live Synchronized Mini Preview + Key Takeaway (Top for immediate visibility) -->
    <div class="relay-preview-bar">
      <div class="relay-preview-left">
        <div class="mini-screen">
          <div class="mini-header">
            <span class="mini-brand">MySite</span>
            <button
              type="button"
              class="mini-burger"
              :class="{ 'is-open': isOpen }"
              aria-label="ミニプレビューのメニューを開閉"
              @click="toggleDemo"
            >
              <span></span>
              <span></span>
              <span></span>
            </button>
          </div>
          <div class="mini-body">
            <div class="skeleton-line w-70"></div>
            <div class="skeleton-line w-100"></div>
            <div class="skeleton-line w-50"></div>
          </div>
          <nav class="mini-drawer" :class="{ 'is-open': isOpen }">
            <div class="mini-drawer-title">MENU</div>
            <div>ホーム</div>
            <div>特徴</div>
            <div>お問い合わせ</div>
          </nav>
        </div>
      </div>

      <div class="relay-preview-right">
        <div class="callout-note">
          <span class="callout-icon">💡</span>
          <div>
            <strong>結論：JSはアニメーションを直接書いていない！</strong><br />
            JSは「スイッチ（<code>is-open</code>クラス）」を押すだけ。実際にメニューを動かしたり、3本線を「×」に変形させたりするのは、すべて<strong>CSSの仕事</strong>です。
          </div>
        </div>
      </div>
    </div>

    <!-- 3-Step Visual Diagram Cards -->
    <div class="steps-grid">
      <!-- STEP 1: HTML -->
      <article
        class="step-box step-html"
        :class="{ 'is-selected': activeStep === 1 }"
        @click="activeStep = 1"
      >
        <div class="step-top">
          <span class="step-num html">STEP 1</span>
          <span class="tech-pill html">HTML</span>
        </div>
        <h3>2つのHTML部品を用意</h3>
        <p class="step-desc">
          画面に置くのは<strong>「①ボタン」</strong>と<strong>「②メニュー本体」</strong>の2つだけ！
        </p>

        <div class="mini-parts">
          <div class="part-chip">
            <span class="part-icon">🍔</span>
            <div class="part-text">
              <strong>ボタン</strong>
              <code>&lt;button class="menu-btn"&gt;</code>
            </div>
          </div>
          <div class="part-chip" :class="{ 'has-open-class': isOpen }">
            <span class="part-icon">📋</span>
            <div class="part-text">
              <strong>メニュー本体</strong>
              <code>
                &lt;nav class="menu<span v-if="isOpen" class="live-class-badge"> is-open</span>"&gt;
              </code>
            </div>
          </div>
        </div>
      </article>

      <div class="step-arrow" aria-hidden="true">
        <span>クリック</span>
        <div class="arrow-icon">➔</div>
      </div>

      <!-- STEP 2: JS -->
      <article
        class="step-box step-js"
        :class="{ 'is-selected': activeStep === 2, 'is-pulsing': pulseJs }"
        @click="activeStep = 2"
      >
        <div class="step-top">
          <span class="step-num js">STEP 2</span>
          <span class="tech-pill js">JavaScript</span>
        </div>
        <h3>クラスを付け外しするだけ</h3>
        <p class="step-desc">
          ボタンが押されたら<code>is-open</code>クラスを付け外しします。
        </p>

        <pre class="code-box compact-code"><code><span class="tok-kw">btn</span>.addEventListener(<span class="tok-str">'click'</span>, () =&gt; {
  menu.classList.<span class="tok-kw">toggle</span>(<span class="tok-str">'is-open'</span>);
});</code></pre>

        <div class="js-status-pill" :class="{ active: isOpen }">
          <span class="dot"></span>
          現在：<code>{{ isOpen ? 'class="menu is-open"' : 'class="menu"' }}</code>
        </div>
      </article>

      <div class="step-arrow" aria-hidden="true">
        <span>変化！</span>
        <div class="arrow-icon">➔</div>
      </div>

      <!-- STEP 3: CSS -->
      <article
        class="step-box step-css"
        :class="{ 'is-selected': activeStep === 3 }"
        @click="activeStep = 3"
      >
        <div class="step-top">
          <span class="step-num css">STEP 3</span>
          <span class="tech-pill css">CSS</span>
        </div>
        <h3>クラスの有無で見た目を変える</h3>
        <p class="step-desc">
          通常時（待機）と<code>.is-open</code>時（表示）のスタイルを切り替えます。
        </p>

        <div class="css-state-compare">
          <div class="css-rule-card" :class="{ 'is-active-rule': !isOpen }">
            <div class="rule-header">
              <span>閉じている時</span>
              <code>.menu</code>
            </div>
            <ul>
              <li><code>transform: translateX(100%);</code></li>
              <li><code>opacity: 0;</code></li>
            </ul>
          </div>
          <div class="css-rule-card" :class="{ 'is-active-rule open': isOpen }">
            <div class="rule-header">
              <span>開いている時</span>
              <code>.menu.is-open</code>
            </div>
            <ul>
              <li><code>transform: translateX(0);</code></li>
              <li><code>opacity: 1;</code></li>
            </ul>
          </div>
        </div>
      </article>
    </div>
  </section>
</template>

<style scoped>
.steps-grid {
  display: grid;
  grid-template-columns: minmax(0, 0.95fr) auto minmax(0, 1fr) auto minmax(0, 1.15fr);
  gap: 0.55rem;
  align-items: stretch;
}

.step-box {
  min-width: 0;
  border-radius: var(--radius-md);
  padding: 0.95rem 1rem;
  border: 2px solid var(--border-color);
  background: #ffffff;
  transition: transform 0.2s ease, box-shadow 0.2s ease, border-color 0.2s ease;
  cursor: pointer;
  display: flex;
  flex-direction: column;
  gap: 0.5rem;
}

.step-box:hover {
  transform: translateY(-2px);
  box-shadow: var(--shadow-md);
}

.step-box.step-html.is-selected {
  border-color: var(--html-color);
  background: #fffaf5;
}
.step-box.step-js.is-selected {
  border-color: var(--js-color);
  background: #fefdf2;
}
.step-box.step-css.is-selected {
  border-color: var(--css-color);
  background: #f5f9ff;
}

.step-box.is-pulsing {
  animation: jsPulse 0.55s ease;
}

@keyframes jsPulse {
  0% {
    box-shadow: 0 0 0 0 rgba(234, 179, 8, 0.55);
  }
  100% {
    box-shadow: 0 0 0 14px rgba(234, 179, 8, 0);
  }
}

.step-top {
  display: flex;
  align-items: center;
  justify-content: space-between;
}

.step-num {
  font-family: var(--font-heading);
  font-size: 0.8rem;
  font-weight: 800;
  padding: 0.2rem 0.6rem;
  border-radius: 8px;
  color: #ffffff;
}

.step-num.html {
  background: var(--html-color);
}
.step-num.js {
  background: var(--js-color);
}
.step-num.css {
  background: var(--css-color);
}

.step-box h3 {
  font-size: 1.05rem;
  font-weight: 800;
}

.step-desc {
  margin: 0;
  font-size: 0.86rem;
  color: var(--text-sub);
}

.step-arrow {
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  color: var(--text-muted);
  font-size: 0.72rem;
  font-weight: 700;
  gap: 0.2rem;
  padding: 0 0.1rem;
}

.arrow-icon {
  font-size: 1.35rem;
  color: #94a3b8;
  line-height: 1;
}

/* Step 1 parts */
.mini-parts {
  display: flex;
  flex-direction: column;
  gap: 0.55rem;
  margin-top: auto;
}

.part-chip {
  display: flex;
  align-items: center;
  gap: 0.6rem;
  padding: 0.6rem 0.7rem;
  border-radius: 10px;
  background: #ffffff;
  border: 1.5px solid var(--html-border);
  transition: all 0.25s ease;
}

.part-chip.has-open-class {
  border-color: var(--open-color);
  background: var(--open-bg);
}

.part-icon {
  font-size: 1.35rem;
}

.part-chip strong {
  display: block;
  font-size: 0.82rem;
  line-height: 1.25;
}

.part-chip code {
  font-size: 0.73rem;
  color: var(--text-sub);
  word-break: break-all;
}

.live-class-badge {
  background: var(--open-color);
  color: #ffffff;
  padding: 0.05rem 0.3rem;
  border-radius: 4px;
  font-weight: 700;
}

/* Step 2 JS */
.compact-code {
  padding: 0.7rem 0.8rem;
  font-size: 0.74rem;
  margin-top: auto;
}

.js-status-pill {
  display: flex;
  align-items: center;
  gap: 0.45rem;
  font-size: 0.76rem;
  padding: 0.45rem 0.65rem;
  border-radius: 8px;
  background: #f1f5f9;
  border: 1px solid var(--border-strong);
  color: var(--text-sub);
  font-weight: 700;
}

.js-status-pill .dot {
  width: 9px;
  height: 9px;
  border-radius: 50%;
  background: #94a3b8;
  flex-shrink: 0;
}

.js-status-pill.active {
  background: var(--open-bg);
  border-color: var(--open-color);
  color: var(--open-color);
}

.js-status-pill.active .dot {
  background: var(--open-color);
}

/* Step 3 CSS */
.css-state-compare {
  display: flex;
  flex-direction: column;
  gap: 0.5rem;
  margin-top: auto;
}

.css-rule-card {
  padding: 0.55rem 0.7rem;
  border-radius: 10px;
  border: 1.5px solid var(--border-color);
  background: #f8fafc;
  opacity: 0.62;
  transition: all 0.25s ease;
}

.css-rule-card.is-active-rule {
  opacity: 1;
  background: #ffffff;
  border-color: var(--css-color);
  box-shadow: 0 3px 10px rgba(37, 99, 235, 0.12);
}

.css-rule-card.is-active-rule.open {
  border-color: var(--open-color);
  box-shadow: 0 3px 10px rgba(5, 150, 105, 0.14);
}

.rule-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  gap: 0.35rem;
  font-size: 0.74rem;
  font-weight: 700;
  margin-bottom: 0.2rem;
  white-space: nowrap;
}

.rule-header code {
  background: #e2e8f0;
  padding: 0.08rem 0.38rem;
  border-radius: 5px;
  font-size: 0.7rem;
  white-space: nowrap;
}

.css-rule-card ul {
  list-style: none;
  margin: 0;
  padding: 0;
  font-size: 0.71rem;
  color: var(--text-sub);
  white-space: nowrap;
  overflow-x: auto;
}

/* Top Preview Bar */
.relay-preview-bar {
  margin-bottom: 1.15rem;
  padding-bottom: 1.1rem;
  border-bottom: 1.5px solid var(--border-color);
  display: flex;
  align-items: center;
  gap: 1.25rem;
  flex-wrap: wrap;
}

.relay-preview-left {
  flex: 0 0 auto;
}

.relay-preview-right {
  flex: 1 1 280px;
}

.mini-screen {
  width: 210px;
  height: 122px;
  border-radius: 14px;
  border: 3px solid #334155;
  background: #ffffff;
  position: relative;
  overflow: hidden;
  box-shadow: var(--shadow-sm);
}

.mini-header {
  height: 34px;
  padding: 0 10px;
  background: #f8fafc;
  border-bottom: 1px solid var(--border-color);
  display: flex;
  align-items: center;
  justify-content: space-between;
}

.mini-brand {
  font-family: var(--font-heading);
  font-weight: 800;
  font-size: 0.78rem;
  color: var(--css-color);
}

.mini-burger {
  width: 24px;
  height: 22px;
  border: none;
  background: transparent;
  padding: 0;
  position: relative;
  z-index: 3;
}

.mini-burger span {
  position: absolute;
  left: 3px;
  width: 18px;
  height: 2.5px;
  border-radius: 2px;
  background: #1e293b;
  transition: transform 0.3s ease, opacity 0.25s ease;
}

.mini-burger span:nth-child(1) {
  top: 4px;
}
.mini-burger span:nth-child(2) {
  top: 10px;
}
.mini-burger span:nth-child(3) {
  top: 16px;
}

.mini-burger.is-open span:nth-child(1) {
  transform: translateY(6px) rotate(45deg);
}
.mini-burger.is-open span:nth-child(2) {
  opacity: 0;
}
.mini-burger.is-open span:nth-child(3) {
  transform: translateY(-6px) rotate(-45deg);
}

.mini-body {
  padding: 12px;
  display: flex;
  flex-direction: column;
  gap: 8px;
}

.skeleton-line {
  height: 9px;
  border-radius: 99px;
  background: #e2e8f0;
}

.skeleton-line.w-70 {
  width: 70%;
}
.skeleton-line.w-100 {
  width: 100%;
}
.skeleton-line.w-50 {
  width: 50%;
}

.mini-drawer {
  position: absolute;
  top: 34px;
  right: 0;
  width: 112px;
  bottom: 0;
  background: #2563eb;
  color: #ffffff;
  padding: 8px 10px;
  font-size: 0.72rem;
  font-weight: 700;
  display: flex;
  flex-direction: column;
  gap: 4px;
  transform: translateX(100%);
  opacity: 0;
  visibility: hidden;
  transition: transform 0.35s ease, opacity 0.35s ease, visibility 0.35s ease;
}

.mini-drawer.is-open {
  transform: translateX(0);
  opacity: 1;
  visibility: visible;
}

.mini-drawer-title {
  font-size: 0.65rem;
  letter-spacing: 0.08em;
  opacity: 0.75;
}

@media (max-width: 960px) {
  .steps-grid {
    grid-template-columns: 1fr;
  }
  .step-arrow {
    flex-direction: row;
    padding: 0.15rem 0;
  }
  .arrow-icon {
    transform: rotate(90deg);
  }
}
</style>

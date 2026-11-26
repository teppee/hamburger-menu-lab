<script setup>
import { ref, computed } from 'vue'

const isOpen = ref(false)
const xrayMode = ref(true)
const direction = ref('right') // 'right' | 'left' | 'top'

const directionOptions = [
  { id: 'right', label: '右からスライド', closedTransform: 'translateX(100%)' },
  { id: 'left', label: '左からスライド', closedTransform: 'translateX(-100%)' },
  { id: 'top', label: '上からスライド', closedTransform: 'translateY(-100%)' },
]

const currentDirectionInfo = computed(() =>
  directionOptions.find((d) => d.id === direction.value)
)

const currentTransformText = computed(() =>
  isOpen.value ? 'translate(0, 0)' : currentDirectionInfo.value.closedTransform
)
</script>

<template>
  <section id="chapter-2" class="chapter-card">
    <div class="chapter-header">
      <div>
        <span class="chapter-badge is-xray">CHAPTER 2 ｜ X線透視ビュー</span>
        <h2 class="chapter-title">画面外（X線）可視化ビュー：待機中のメニューはどこにいる？</h2>
        <p class="chapter-lead">
          閉じている時、メニューは消滅しているわけではありません。<strong>スマホ画面のすぐ外側</strong>で出番を待っています！
        </p>
      </div>

      <div class="xray-controls-top">
        <button
          type="button"
          class="soft-btn"
          :class="{ active: xrayMode }"
          @click="xrayMode = !xrayMode"
        >
          <span>{{ xrayMode ? '🩻 X線透視：ON（枠外が見える）' : '🙈 X線透視：OFF（通常の見え方）' }}</span>
        </button>

        <button
          type="button"
          class="primary-btn"
          :class="{ 'is-open': isOpen }"
          @click="isOpen = !isOpen"
        >
          {{ isOpen ? '✕ メニューを閉じる' : '☰ メニューを開く' }}
        </button>
      </div>
    </div>

    <!-- Direction Selector -->
    <div class="direction-bar">
      <span class="bar-label">待機する場所（スライド方向）：</span>
      <div class="direction-tabs">
        <button
          v-for="opt in directionOptions"
          :key="opt.id"
          type="button"
          class="soft-btn"
          :class="{ active: direction === opt.id }"
          @click="direction = opt.id"
        >
          {{ opt.label }}
        </button>
      </div>
    </div>

    <!-- X-Ray Stage -->
    <div class="xray-stage" :class="{ 'xray-enabled': xrayMode, [`dir-${direction}`]: true }">
      <div class="stage-legend-top">
        <span class="legend-chip offscreen">
          <span class="swatch-stripe"></span>
          画面の枠外エリア（ふだんは <code>overflow: hidden</code> で見えない）
        </span>
      </div>

      <!-- The Viewport Frame Wrapper (keeps label visible even when overflow: hidden is active) -->
      <div class="viewport-wrapper">
        <div class="viewport-shell" :class="{ 'clip-overflow': !xrayMode }">
          <!-- Top Browser / Phone Bar -->
          <div class="phone-header">
            <div class="phone-logo">
              <span class="logo-dot"></span>
              学習サイト
            </div>
            <button
              type="button"
              class="phone-burger"
              :class="{ 'is-open': isOpen }"
              aria-label="メニューを開く"
              @click="isOpen = !isOpen"
            >
              <span></span>
              <span></span>
              <span></span>
            </button>
          </div>

          <!-- Page Content inside Viewport -->
          <div class="phone-content">
            <div class="hero-card-mock">
              <div class="mock-pill">WELCOME</div>
              <div class="mock-title">ここはスマホ画面の中</div>
              <div class="mock-lines">
                <span></span>
                <span></span>
                <span></span>
              </div>
            </div>
            <div class="mock-grid">
              <div class="mock-tile">記事 A</div>
              <div class="mock-tile">記事 B</div>
            </div>

            <!-- Backdrop inside viewport -->
            <div
              class="phone-backdrop"
              :class="{ 'is-open': isOpen }"
              @click="isOpen = false"
            ></div>
          </div>

          <!-- The Drawer Menu (moves from outside to inside!) -->
          <nav
            class="xray-drawer"
            :class="[
              `from-${direction}`,
              { 'is-open': isOpen, 'xray-ghost': xrayMode && !isOpen }
            ]"
          >
            <div class="drawer-badge-tag">
              {{ isOpen ? '表示中 (.is-open)' : '枠外で待機中…' }}
            </div>
            <div class="drawer-heading">MENU</div>
            <ul class="drawer-list">
              <li>🏠 ホーム</li>
              <li>📘 しくみを学ぶ</li>
              <li>🧪 CSS実験ラボ</li>
              <li>✉️ お問い合わせ</li>
            </ul>
            <div class="drawer-transform-pill">
              <code>{{ currentTransformText }}</code>
            </div>
          </nav>
        </div>

        <!-- Viewport Boundary Frame Overlay (outside overflow:hidden so label never clips) -->
        <div class="viewport-border-overlay" aria-hidden="true">
          <span class="viewport-label">📱 見える画面の枠（Viewport）</span>
        </div>
      </div>

      <!-- Live Inspector Strip -->
      <div class="xray-inspector">
        <div class="inspector-item">
          <span class="inspector-label">現在の状態</span>
          <strong :class="isOpen ? 'text-open' : 'text-closed'">
            {{ isOpen ? 'OPEN（画面内にスライドイン）' : 'CLOSED（画面の枠外で待機中）' }}
          </strong>
        </div>
        <div class="inspector-item">
          <span class="inspector-label">メニューの transform</span>
          <code>transform: {{ currentTransformText }};</code>
        </div>
        <div class="inspector-item">
          <span class="inspector-label">親要素の切り抜き</span>
          <code>overflow: {{ xrayMode ? 'visible (X線透視中)' : 'hidden (通常)' }};</code>
        </div>
      </div>
    </div>
  </section>
</template>

<style scoped>
.xray-controls-top {
  display: flex;
  flex-wrap: wrap;
  gap: 0.65rem;
  align-items: center;
}

.direction-bar {
  display: flex;
  flex-wrap: wrap;
  align-items: center;
  gap: 0.65rem;
  margin-bottom: 1.15rem;
}

.bar-label {
  font-size: 0.88rem;
  font-weight: 700;
  color: var(--text-sub);
}

.direction-tabs {
  display: flex;
  flex-wrap: wrap;
  gap: 0.5rem;
}

/* Stage background (X-ray off-screen grid) */
.xray-stage {
  border-radius: var(--radius-md);
  border: 2px dashed #a5b4fc;
  background-color: #eef2ff;
  background-image: repeating-linear-gradient(
    -45deg,
    rgba(99, 102, 241, 0.06),
    rgba(99, 102, 241, 0.06) 10px,
    transparent 10px,
    transparent 20px
  );
  padding: 1.25rem 1rem 1.25rem;
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 1.25rem;
  overflow: hidden;
  transition: background-color 0.25s ease, border-color 0.25s ease;
}

.xray-stage:not(.xray-enabled) {
  background-color: #f1f5f9;
  background-image: none;
  border-color: var(--border-strong);
  border-style: solid;
}

.xray-stage.dir-top {
  padding-top: 2.2rem;
}

.stage-legend-top {
  display: flex;
  flex-wrap: wrap;
  justify-content: center;
  gap: 1rem;
  font-size: 0.8rem;
  color: var(--text-sub);
  font-weight: 600;
}

.legend-chip {
  display: inline-flex;
  align-items: center;
  gap: 0.4rem;
}

.swatch-stripe {
  width: 16px;
  height: 16px;
  border-radius: 4px;
  border: 1.5px dashed #6366f1;
  background: repeating-linear-gradient(
    -45deg,
    #c7d2fe,
    #c7d2fe 4px,
    #eef2ff 4px,
    #eef2ff 8px
  );
}

.swatch-white {
  width: 16px;
  height: 16px;
  border-radius: 4px;
  border: 2px solid #1e293b;
  background: #ffffff;
}

/* Viewport Wrapper & Shell */
.viewport-wrapper {
  position: relative;
  width: 260px;
  height: 310px;
  margin: 0.9rem 0 0.75rem;
}

.xray-stage.dir-top .viewport-wrapper {
  margin-top: 120px;
}

.viewport-shell {
  position: relative;
  width: 100%;
  height: 100%;
  background: #ffffff;
  border-radius: 18px;
  box-shadow: var(--shadow-lg);
}

.viewport-shell.clip-overflow {
  overflow: hidden;
}

.viewport-border-overlay {
  position: absolute;
  inset: 0;
  border: 3.5px solid #1e293b;
  border-radius: 18px;
  pointer-events: none;
  z-index: 20;
}

.viewport-label {
  position: absolute;
  top: -14px;
  left: 50%;
  transform: translateX(-50%);
  background: #1e293b;
  color: #ffffff;
  font-size: 0.68rem;
  font-weight: 700;
  padding: 0.12rem 0.6rem;
  border-radius: 999px;
  white-space: nowrap;
}

.phone-header {
  position: relative;
  z-index: 15;
  height: 48px;
  padding: 0 14px;
  background: #f8fafc;
  border-bottom: 1.5px solid var(--border-color);
  border-radius: 15px 15px 0 0;
  display: flex;
  align-items: center;
  justify-content: space-between;
}

.phone-logo {
  display: flex;
  align-items: center;
  gap: 6px;
  font-family: var(--font-heading);
  font-weight: 800;
  font-size: 0.9rem;
  color: var(--text-main);
}

.logo-dot {
  width: 10px;
  height: 10px;
  border-radius: 50%;
  background: var(--css-color);
}

.phone-burger {
  width: 32px;
  height: 28px;
  border: none;
  background: #ffffff;
  border-radius: 8px;
  border: 1px solid var(--border-color);
  position: relative;
  z-index: 25;
}

.phone-burger span {
  position: absolute;
  left: 6px;
  width: 18px;
  height: 2.5px;
  border-radius: 2px;
  background: #1e293b;
  transition: transform 0.35s ease, opacity 0.25s ease;
}

.phone-burger span:nth-child(1) {
  top: 6px;
}
.phone-burger span:nth-child(2) {
  top: 12px;
}
.phone-burger span:nth-child(3) {
  top: 18px;
}

.phone-burger.is-open span:nth-child(1) {
  transform: translateY(6px) rotate(45deg);
}
.phone-burger.is-open span:nth-child(2) {
  opacity: 0;
}
.phone-burger.is-open span:nth-child(3) {
  transform: translateY(-6px) rotate(-45deg);
}

.phone-content {
  position: relative;
  height: calc(100% - 48px);
  padding: 14px;
  overflow: hidden;
  border-radius: 0 0 15px 15px;
}

.hero-card-mock {
  background: linear-gradient(135deg, #eff6ff, #dbeafe);
  border-radius: 12px;
  padding: 12px;
  margin-bottom: 12px;
}

.mock-pill {
  display: inline-block;
  font-size: 0.62rem;
  font-weight: 800;
  color: var(--css-color);
  background: #ffffff;
  padding: 2px 7px;
  border-radius: 99px;
  margin-bottom: 6px;
}

.mock-title {
  font-family: var(--font-heading);
  font-weight: 800;
  font-size: 0.88rem;
  color: #1e3a8a;
  margin-bottom: 8px;
}

.mock-lines {
  display: flex;
  flex-direction: column;
  gap: 5px;
}

.mock-lines span {
  height: 7px;
  border-radius: 99px;
  background: rgba(37, 99, 235, 0.2);
}

.mock-lines span:nth-child(2) {
  width: 80%;
}
.mock-lines span:nth-child(3) {
  width: 55%;
}

.mock-grid {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 10px;
}

.mock-tile {
  background: #f8fafc;
  border: 1.5px solid var(--border-color);
  border-radius: 10px;
  height: 78px;
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: 0.78rem;
  font-weight: 700;
  color: var(--text-muted);
}

.phone-backdrop {
  position: absolute;
  inset: 0;
  background: rgba(15, 23, 42, 0.35);
  opacity: 0;
  pointer-events: none;
  transition: opacity 0.35s ease;
  z-index: 8;
}

.phone-backdrop.is-open {
  opacity: 1;
  pointer-events: auto;
}

/* The X-Ray Drawer */
.xray-drawer {
  position: absolute;
  z-index: 12;
  background: linear-gradient(160deg, #2563eb, #1d4ed8);
  color: #ffffff;
  padding: 14px;
  display: flex;
  flex-direction: column;
  gap: 8px;
  box-shadow: 0 8px 24px rgba(37, 99, 235, 0.28);
  transition: transform 0.55s cubic-bezier(0.22, 1, 0.36, 1),
    opacity 0.4s ease,
    border-color 0.3s ease;
}

/* Slide from right */
.xray-drawer.from-right {
  top: 48px;
  right: 0;
  width: 175px;
  bottom: 0;
  border-radius: 0 0 14px 0;
  transform: translateX(100%);
}

/* Slide from left */
.xray-drawer.from-left {
  top: 48px;
  left: 0;
  width: 175px;
  bottom: 0;
  border-radius: 0 0 0 14px;
  transform: translateX(-100%);
}

/* Slide from top */
.xray-drawer.from-top {
  top: 48px;
  left: 0;
  right: 0;
  height: 175px;
  border-radius: 0 0 14px 14px;
  transform: translateY(-100%);
  z-index: 11;
}

.xray-drawer.is-open {
  transform: translate(0, 0);
  opacity: 1;
}

/* When X-Ray is ON and closed, make it clearly visible as a translucent blueprint outside! */
.xray-drawer.xray-ghost {
  opacity: 0.78;
  border: 2.5px dashed #4f46e5;
  background: linear-gradient(160deg, rgba(99, 102, 241, 0.85), rgba(79, 70, 229, 0.85));
}

.drawer-badge-tag {
  display: inline-block;
  align-self: flex-start;
  font-size: 0.66rem;
  font-weight: 800;
  background: rgba(255, 255, 255, 0.22);
  padding: 2px 7px;
  border-radius: 6px;
}

.drawer-heading {
  font-family: var(--font-heading);
  font-size: 0.75rem;
  letter-spacing: 0.1em;
  opacity: 0.85;
}

.drawer-list {
  list-style: none;
  margin: 0;
  padding: 0;
  display: flex;
  flex-direction: column;
  gap: 6px;
  font-size: 0.8rem;
  font-weight: 700;
}

.xray-drawer.from-top .drawer-list {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 6px;
}

.drawer-transform-pill {
  margin-top: auto;
  background: rgba(15, 23, 42, 0.45);
  border-radius: 7px;
  padding: 4px 7px;
  font-size: 0.68rem;
  text-align: center;
}

/* Inspector Strip */
.xray-inspector {
  width: 100%;
  background: #ffffff;
  border: 1.5px solid var(--border-color);
  border-radius: 12px;
  padding: 0.85rem 1.1rem;
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 0.75rem;
}

.inspector-item {
  display: flex;
  flex-direction: column;
  gap: 0.2rem;
}

.inspector-label {
  font-size: 0.74rem;
  font-weight: 700;
  color: var(--text-muted);
}

.inspector-item code {
  font-size: 0.8rem;
  color: var(--css-color);
  font-weight: 700;
}

.text-open {
  color: var(--open-color);
  font-size: 0.84rem;
}

.text-closed {
  color: var(--xray-accent);
  font-size: 0.84rem;
}

@media (max-width: 768px) {
  .xray-inspector {
    grid-template-columns: 1fr;
  }
}
</style>

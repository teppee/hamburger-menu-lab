<script setup>
import { reactive, computed } from 'vue'

const state = reactive({
  parentRelative: false,
  drawerAbsolute: false,
  buttonOnTop: false,
})

function setAll(val) {
  state.parentRelative = val
  state.drawerAbsolute = val
  state.buttonOnTop = val
}

const currentMessage = computed(() => {
  if (!state.drawerAbsolute) {
    return 'いまは素のHTMLの状態。メニューが通常どおり「本文の下」に縦並びで配置されています。まずは②をONにして浮かせてみよう！'
  }
  if (!state.parentRelative) {
    return '⚠️ 親に position: relative が無いので、メニューがスマホ枠を無視して外側のエリア基準に飛び出してしまいました！①をONにしよう。'
  }
  if (!state.buttonOnTop) {
    return '⚠️ メニューが定位置に来ましたが、ボタン（☰）の上に覆いかぶさって隠れてしまいました！③で重ね順（z-index）を上げよう。'
  }
  return '✅ 準備完了！スマホ枠の右側にメニューが重なり、ボタンも最前面にいます。この「ゴール位置」から transform で外へずらすのが次のステップです！'
})

const isReady = computed(
  () => state.parentRelative && state.drawerAbsolute && state.buttonOnTop
)
</script>

<template>
  <section id="chapter-0" class="chapter-card">
    <div class="chapter-header">
      <div>
        <span class="chapter-badge is-prep">CHAPTER 0 ｜ 動きをつける前の準備</span>
        <h2 class="chapter-title">配置と重なりのしくみ（position・z-index）</h2>
        <p class="chapter-lead">
          アニメーションをつける前に、まずはメニューを<strong>「開いたときのゴール位置」</strong>に重ねて配置します。スイッチを順にONにしてみよう！
        </p>
      </div>
      <div class="prep-top-btns">
        <button type="button" class="soft-btn" @click="setAll(false)">
          ↺ 素のHTMLに戻す
        </button>
        <button type="button" class="primary-btn" :class="{ 'is-open': isReady }" @click="setAll(true)">
          ✨ 準備の完成形にする
        </button>
      </div>
    </div>

    <div class="prep-grid">
      <!-- Left: 3 Step Switches + Live Explanation -->
      <div class="prep-controls">
        <label class="prep-switch-card" :class="{ 'is-on': state.parentRelative }">
          <div class="prep-card-row">
            <div>
              <span class="step-pill">① 親の基準</span>
              <code>.viewport { position: relative; }</code>
            </div>
            <div class="switch-wrap">
              <input v-model="state.parentRelative" type="checkbox" class="switch-input" />
              <span class="switch-track"><span class="switch-thumb"></span></span>
              <span class="switch-text">{{ state.parentRelative ? 'ON' : 'OFF' }}</span>
            </div>
          </div>
          <p class="prep-desc">
            メニューの基準点を「このスマホ枠」に固定します。（実サイト全体ならメニューに <code>position: fixed</code> を使うのが定番）
          </p>
        </label>

        <label class="prep-switch-card" :class="{ 'is-on': state.drawerAbsolute }">
          <div class="prep-card-row">
            <div>
              <span class="step-pill">② メニューを浮かせる</span>
              <code>.drawer { position: absolute; top: 0; right: 0; bottom: 0; }</code>
            </div>
            <div class="switch-wrap">
              <input v-model="state.drawerAbsolute" type="checkbox" class="switch-input" />
              <span class="switch-track"><span class="switch-thumb"></span></span>
              <span class="switch-text">{{ state.drawerAbsolute ? 'ON' : 'OFF' }}</span>
            </div>
          </div>
          <p class="prep-desc">
            通常の縦並びから浮かせて、右端の「開いたときの定位置」にピタッと重ねます（全画面なら <code>inset: 0</code>）。
          </p>
        </label>

        <label class="prep-switch-card" :class="{ 'is-on': state.buttonOnTop }">
          <div class="prep-card-row">
            <div>
              <span class="step-pill">③ 重ね順（z-index）</span>
              <code>.btn { z-index: 20; } &gt; .drawer { z-index: 10; }</code>
            </div>
            <div class="switch-wrap">
              <input v-model="state.buttonOnTop" type="checkbox" class="switch-input" />
              <span class="switch-track"><span class="switch-thumb"></span></span>
              <span class="switch-text">{{ state.buttonOnTop ? 'ON' : 'OFF' }}</span>
            </div>
          </div>
          <p class="prep-desc">
            ボタンをメニューより手前に配置して、開いた状態でも「×」を押して閉じられるようにします。
          </p>
        </label>

        <div class="prep-status-box" :class="{ ready: isReady }">
          {{ currentMessage }}
        </div>
      </div>

      <!-- Right: Visual Sandbox + Live CSS -->
      <div class="prep-stage-col">
        <!-- Outer Reference Container (shows what happens when .viewport lacks position: relative!) -->
        <div class="outer-ancestor-box">
          <span class="outer-tag">外側の要素（position: relative なし時の基準）</span>

          <div class="prep-viewport" :class="{ 'is-relative': state.parentRelative }">
            <div class="prep-vp-header">
              <span class="prep-vp-logo">MySite</span>
              <div
                class="prep-vp-btn"
                :class="{ 'is-on-top': state.buttonOnTop }"
                title="ハンバーガーボタン"
              >
                <span></span>
                <span></span>
                <span></span>
                <em v-if="state.drawerAbsolute && state.parentRelative && !state.buttonOnTop" class="buried-hint">
                  隠れた!
                </em>
              </div>
            </div>

            <div class="prep-vp-body">
              <div class="vp-mock-line w-60"></div>
              <div class="vp-mock-line w-90"></div>
              <div class="vp-mock-line w-45"></div>
            </div>

            <!-- The Drawer Element -->
            <nav
              class="prep-drawer"
              :class="{ 'is-absolute': state.drawerAbsolute }"
            >
              <div class="prep-drawer-badge">
                {{ state.drawerAbsolute ? 'position: absolute' : '通常配置 (static)' }}
              </div>
              <div class="prep-drawer-item">🏠 ホーム</div>
              <div class="prep-drawer-item">📘 特徴</div>
              <div class="prep-drawer-item">✉️ お問い合わせ</div>
            </nav>
          </div>
        </div>

        <pre class="code-box prep-code"><code><span class="tok-kw">.viewport</span> { <span :class="{ 'code-off': !state.parentRelative }"><span class="tok-prop">position</span>: <span class="tok-val">relative</span>;</span> }
<span class="tok-kw">.drawer</span> {
  <span :class="{ 'code-off': !state.drawerAbsolute }"><span class="tok-prop">position</span>: <span class="tok-val">absolute</span>; <span class="tok-prop">top</span>: <span class="tok-val">0</span>; <span class="tok-prop">right</span>: <span class="tok-val">0</span>; <span class="tok-prop">bottom</span>: <span class="tok-val">0</span>;</span>
  <span class="tok-prop">z-index</span>: <span class="tok-val">10</span>; <span class="tok-comment">/* ここから translateX(100%) で外へずらす！ */</span>
}
<span class="tok-kw">.menu-btn</span> { <span :class="{ 'code-off': !state.buttonOnTop }"><span class="tok-prop">position</span>: <span class="tok-val">relative</span>; <span class="tok-prop">z-index</span>: <span class="tok-val">20</span>;</span> }</code></pre>
      </div>
    </div>
  </section>
</template>

<style scoped>
.prep-top-btns {
  display: flex;
  flex-wrap: wrap;
  gap: 0.55rem;
}

.prep-grid {
  display: grid;
  grid-template-columns: 1.08fr 1fr;
  gap: 1.25rem;
  align-items: start;
}

.prep-controls {
  display: flex;
  flex-direction: column;
  gap: 0.6rem;
}

.prep-switch-card {
  display: block;
  padding: 0.7rem 0.9rem;
  border-radius: 12px;
  border: 2px solid var(--border-color);
  background: #f8fafc;
  cursor: pointer;
  transition: all 0.2s ease;
}

.prep-switch-card:hover {
  border-color: #94a3b8;
}

.prep-switch-card.is-on {
  border-color: #8b5cf6;
  background: #f5f3ff;
}

.prep-card-row {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 0.65rem;
}

.step-pill {
  display: inline-block;
  font-family: var(--font-heading);
  font-size: 0.72rem;
  font-weight: 800;
  color: #ffffff;
  background: #7c3aed;
  padding: 0.1rem 0.48rem;
  border-radius: 6px;
  margin-right: 0.4rem;
  vertical-align: middle;
}

.prep-card-row code {
  font-size: 0.76rem;
  color: var(--text-main);
  font-weight: 700;
}

.prep-desc {
  margin: 0.35rem 0 0;
  font-size: 0.79rem;
  color: var(--text-sub);
  line-height: 1.45;
}

/* Switch */
.switch-wrap {
  display: inline-flex;
  align-items: center;
  gap: 0.4rem;
  flex-shrink: 0;
}

.switch-input {
  position: absolute;
  opacity: 0;
  width: 0;
  height: 0;
}

.switch-track {
  width: 42px;
  height: 22px;
  border-radius: 999px;
  background: #cbd5e1;
  position: relative;
  transition: background 0.2s ease;
}

.switch-thumb {
  position: absolute;
  top: 3px;
  left: 3px;
  width: 16px;
  height: 16px;
  border-radius: 50%;
  background: #ffffff;
  box-shadow: 0 1px 3px rgba(0, 0, 0, 0.2);
  transition: transform 0.2s ease;
}

.switch-input:checked + .switch-track {
  background: #7c3aed;
}

.switch-input:checked + .switch-track .switch-thumb {
  transform: translateX(20px);
}

.switch-text {
  font-family: var(--font-mono);
  font-size: 0.74rem;
  font-weight: 700;
  min-width: 24px;
}

.prep-status-box {
  padding: 0.7rem 0.9rem;
  border-radius: 11px;
  background: #fefce8;
  border: 1.5px solid #fde047;
  color: #713f12;
  font-size: 0.81rem;
  font-weight: 700;
  line-height: 1.5;
}

.prep-status-box.ready {
  background: var(--open-bg);
  border-color: var(--open-border);
  color: #065f46;
}

/* Right Column Stage */
.prep-stage-col {
  display: flex;
  flex-direction: column;
  gap: 0.75rem;
}

.outer-ancestor-box {
  position: relative;
  border: 2px dashed #c4b5fd;
  background: #f5f3ff;
  border-radius: 14px;
  padding: 1.55rem 1rem 0.9rem;
  display: flex;
  justify-content: center;
  min-height: 205px;
  overflow: hidden;
}

.outer-tag {
  position: absolute;
  top: 6px;
  left: 10px;
  font-size: 0.68rem;
  font-weight: 700;
  color: #6d28d9;
}

.prep-viewport {
  width: 225px;
  min-height: 168px;
  background: #ffffff;
  border: 3px solid #334155;
  border-radius: 14px;
  box-shadow: var(--shadow-sm);
  display: flex;
  flex-direction: column;
  transition: border-color 0.2s ease;
}

.prep-viewport.is-relative {
  position: relative;
  border-color: #7c3aed;
}

.prep-vp-header {
  height: 38px;
  padding: 0 10px;
  background: #f8fafc;
  border-bottom: 1px solid var(--border-color);
  border-radius: 11px 11px 0 0;
  display: flex;
  align-items: center;
  justify-content: space-between;
  flex-shrink: 0;
}

.prep-vp-logo {
  font-family: var(--font-heading);
  font-weight: 800;
  font-size: 0.8rem;
  color: var(--css-color);
}

.prep-vp-btn {
  width: 28px;
  height: 24px;
  border-radius: 6px;
  border: 1.5px solid #cbd5e1;
  background: #ffffff;
  position: relative;
  z-index: 1;
  transition: transform 0.2s ease, border-color 0.2s ease, box-shadow 0.2s ease;
}

.prep-vp-btn.is-on-top {
  z-index: 20;
  border-color: #7c3aed;
  box-shadow: 0 0 0 3px rgba(124, 58, 237, 0.22);
}

.prep-vp-btn span {
  position: absolute;
  left: 5px;
  width: 15px;
  height: 2px;
  border-radius: 2px;
  background: #1e293b;
}

.prep-vp-btn span:nth-child(1) {
  top: 5px;
}
.prep-vp-btn span:nth-child(2) {
  top: 10px;
}
.prep-vp-btn span:nth-child(3) {
  top: 15px;
}

.buried-hint {
  position: absolute;
  top: -18px;
  right: 0;
  font-style: normal;
  font-size: 0.6rem;
  font-weight: 800;
  background: var(--danger-color);
  color: #ffffff;
  padding: 1px 4px;
  border-radius: 4px;
  white-space: nowrap;
}

.prep-vp-body {
  padding: 12px;
  display: flex;
  flex-direction: column;
  gap: 7px;
  flex: 1;
}

.vp-mock-line {
  height: 8px;
  border-radius: 99px;
  background: #e2e8f0;
}
.vp-mock-line.w-60 {
  width: 60%;
}
.vp-mock-line.w-90 {
  width: 90%;
}
.vp-mock-line.w-45 {
  width: 45%;
}

/* The Drawer (Static -> Absolute) */
.prep-drawer {
  background: linear-gradient(160deg, #2563eb, #1d4ed8);
  color: #ffffff;
  padding: 8px 10px;
  font-size: 0.72rem;
  font-weight: 700;
  display: flex;
  flex-direction: column;
  gap: 4px;
  border-radius: 0 0 11px 11px;
  z-index: 10;
  transition: all 0.25s ease;
}

.prep-drawer.is-absolute {
  position: absolute;
  top: 0;
  right: 0;
  bottom: 0;
  width: 122px;
  border-radius: 0 11px 11px 0;
  box-shadow: -4px 0 14px rgba(15, 23, 42, 0.2);
  padding-top: 38px;
}

.prep-drawer-badge {
  font-size: 0.6rem;
  background: rgba(255, 255, 255, 0.22);
  padding: 1px 5px;
  border-radius: 4px;
  align-self: flex-start;
  margin-bottom: 2px;
}

.prep-drawer-item {
  background: rgba(255, 255, 255, 0.14);
  padding: 3px 6px;
  border-radius: 5px;
}

.prep-code {
  padding: 0.75rem 0.9rem;
  font-size: 0.76rem;
  line-height: 1.55;
}

.code-off {
  opacity: 0.35;
  text-decoration: line-through;
}

@media (max-width: 900px) {
  .prep-grid {
    grid-template-columns: 1fr;
  }
}
</style>

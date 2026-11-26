<script setup>
import { ref, reactive, computed } from 'vue'

const isOpen = ref(false)
const ghostClickCount = ref(0)
const lastGhostAlert = ref('')

const propsState = reactive({
  transform: true,
  transition: true,
  opacity: true,
  visibility: true,
  overflowHidden: true,
})

const propDefinitions = [
  {
    key: 'transform',
    name: 'transform',
    values: 'translateX(100%) ⇄ translateX(0)',
    role: 'メニューを画面の枠外へ移動させておく',
    offImpact: '画面の外に待避できず、最初から画面の中に居座ります！',
  },
  {
    key: 'transition',
    name: 'transition',
    values: '0.4s ease',
    role: '変化をなめらかなアニメーションにする',
    offImpact: '動きの途中経過がなくなり、パッと瞬間移動（ワープ）します！',
  },
  {
    key: 'opacity',
    name: 'opacity',
    values: '0 ⇄ 1',
    role: '開閉に合わせてふわっと透明⇔不透明にする',
    offImpact: 'フェード演出がなくなり、常にクッキリ表示されたままになります。',
  },
  {
    key: 'visibility',
    name: 'visibility',
    values: 'hidden ⇄ visible',
    role: '閉じている間はクリックやフォーカスを無効化',
    offImpact: '見た目上は透明（opacity:0）でも、そこにボタンが残っていて誤クリックできます！',
  },
  {
    key: 'overflowHidden',
    name: 'overflow: hidden',
    values: '親画面（Viewport）に設定',
    role: '画面の枠からはみ出た部分を切り抜いて隠す',
    offImpact: '枠外で待機中のメニューが画面の横にはみ出して見えてしまいます！',
  },
]

const drawerStyle = computed(() => {
  const open = isOpen.value
  return {
    transform: propsState.transform
      ? open
        ? 'translateX(0)'
        : 'translateX(100%)'
      : 'translateX(0)',
    opacity: propsState.opacity ? (open ? 1 : 0) : 1,
    visibility: propsState.visibility ? (open ? 'visible' : 'hidden') : 'visible',
    transition: propsState.transition
      ? 'transform 0.45s cubic-bezier(0.22, 1, 0.36, 1), opacity 0.4s ease, visibility 0.4s ease'
      : 'none',
  }
})

function handleMenuItemClick(label) {
  if (!isOpen.value && !propsState.visibility) {
    ghostClickCount.value++
    lastGhostAlert.value = `👻 幽霊クリック発生！閉じているのに「${label}」が押されてしまいました（visibility: hidden が無いため）`
  } else if (isOpen.value) {
    lastGhostAlert.value = `✅ メニューが開いている状態で「${label}」をクリックしました。`
  }
}

const liveDiagnostics = computed(() => {
  const notes = []
  if (!propsState.transform && !propsState.opacity && !propsState.visibility) {
    notes.push('transform・opacity・visibility がすべてOFFのため、メニューが常に画面を覆ったままになり閉じられません！')
  } else {
    if (!propsState.transform) {
      notes.push('transform がOFF：スライド移動せず、その場に留まっています。')
    }
    if (!propsState.transition) {
      notes.push('transition がOFF：アニメーションなしで一瞬で切り替わります。')
    }
    if (!propsState.opacity) {
      notes.push('opacity がOFF：透明度が変化せず、フェードイン／アウトしません。')
    }
    if (!propsState.visibility) {
      notes.push('visibility がOFF：閉じている時も要素の当たり判定が残ります。画面右側のメニュー領域をクリックしてみてください！')
    }
    if (!propsState.overflowHidden) {
      notes.push('overflow: hidden がOFF：親枠の切り抜きが外れ、枠外のメニューがはみ出します。')
    }
  }
  if (notes.length === 0) {
    notes.push('すべてのプロパティがON！なめらかにスライド＆フェードし、閉じている時は安全に操作無効になる理想的な状態です。')
  }
  return notes
})
</script>

<template>
  <section id="chapter-3" class="chapter-card">
    <div class="chapter-header">
      <div>
        <span class="chapter-badge is-css">CHAPTER 3 ｜ 実験ラボ</span>
        <h2 class="chapter-title">CSSプロパティの ON / OFF 実験ラボ</h2>
        <p class="chapter-lead">
          それぞれのCSSプロパティを<strong>1つずつOFFにして</strong>、「なぜそのプロパティが必要なのか」を体感しよう！
        </p>
      </div>
      <button
        type="button"
        class="primary-btn"
        :class="{ 'is-open': isOpen }"
        @click="isOpen = !isOpen"
      >
        {{ isOpen ? '✕ メニューを閉じる' : '☰ メニューを開く' }}
      </button>
    </div>

    <div class="lab-grid">
      <!-- Left: Toggle Switches -->
      <div class="lab-controls">
        <label
          v-for="item in propDefinitions"
          :key="item.key"
          class="prop-toggle-card"
          :class="{ 'is-off': !propsState[item.key] }"
        >
          <div class="prop-card-top">
            <div>
              <code class="prop-name">{{ item.name }}</code>
              <span class="prop-values">{{ item.values }}</span>
            </div>
            <div class="switch-wrap">
              <input v-model="propsState[item.key]" type="checkbox" class="switch-input" />
              <span class="switch-track">
                <span class="switch-thumb"></span>
              </span>
              <span class="switch-text">{{ propsState[item.key] ? 'ON' : 'OFF' }}</span>
            </div>
          </div>
          <p class="prop-desc">
            <template v-if="propsState[item.key]">
              ✅ {{ item.role }}
            </template>
            <template v-else>
              ⚠️ {{ item.offImpact }}
            </template>
          </p>
        </label>

        <!-- Dynamic Diagnostics (placed on left to balance column heights) -->
        <div class="diagnostics-box">
          <div class="diag-title">🔍 いま何が起きている？</div>
          <ul>
            <li v-for="(note, idx) in liveDiagnostics" :key="idx">{{ note }}</li>
          </ul>
        </div>
      </div>

      <!-- Right: Live Preview + Live CSS -->
      <div class="lab-stage-col">
        <div class="lab-preview-stage">
          <div class="lab-stage-caption">
            プレビュー画面（ボタンや画面内をクリックして実験しよう）
          </div>

          <div
            class="lab-phone"
            :class="{ 'has-overflow-hidden': propsState.overflowHidden }"
          >
            <div class="lab-phone-header">
              <span class="lab-phone-title">CSS Lab</span>
              <button
                type="button"
                class="lab-burger"
                :class="{ 'is-open': isOpen }"
                aria-label="実験ラボのメニューを開閉"
                @click="isOpen = !isOpen"
              >
                <span></span>
                <span></span>
                <span></span>
              </button>
            </div>

            <div class="lab-phone-body">
              <p class="lab-page-text">
                ここはメインページ。<br />
                閉じた状態で右半分をクリックしてみよう！
              </p>
              <button
                type="button"
                class="page-sample-btn"
                @click="lastGhostAlert = '📄 ページ内の通常ボタンが押されました！'"
              >
                ページ内のボタン
              </button>
            </div>

            <!-- Live CSS Drawer -->
            <nav class="lab-drawer" :style="drawerStyle">
              <div class="lab-drawer-head">DRAWER MENU</div>
              <button type="button" class="lab-menu-link" @click="handleMenuItemClick('ホーム')">
                🏠 ホーム
              </button>
              <button type="button" class="lab-menu-link" @click="handleMenuItemClick('コース一覧')">
                📚 コース一覧
              </button>
              <button type="button" class="lab-menu-link" @click="handleMenuItemClick('設定')">
                ⚙️ 設定
              </button>
            </nav>

            <!-- Frame border on top -->
            <div class="lab-phone-border" aria-hidden="true"></div>
          </div>

          <!-- Ghost Click Feedback -->
          <div v-if="lastGhostAlert" class="ghost-alert" :class="{ danger: lastGhostAlert.includes('幽霊') }">
            {{ lastGhostAlert }}
          </div>
        </div>

        <!-- Live CSS Code Viewer -->
        <div class="live-css-box">
          <div class="live-css-header">
            <span class="tech-pill css">LIVE CSS</span>
            <span>現在のスタイル（OFFの行は打ち消し線になります）</span>
          </div>
          <pre class="code-box compact-lab-code"><code><span class="tok-kw">.drawer</span> {
  <span :class="{ 'code-disabled': !propsState.transform }"><span class="tok-prop">transform</span>: <span class="tok-val">{{ isOpen ? 'translateX(0)' : 'translateX(100%)' }}</span>;</span>
  <span :class="{ 'code-disabled': !propsState.opacity }"><span class="tok-prop">opacity</span>: <span class="tok-val">{{ isOpen ? '1' : '0' }}</span>;</span>
  <span :class="{ 'code-disabled': !propsState.visibility }"><span class="tok-prop">visibility</span>: <span class="tok-val">{{ isOpen ? 'visible' : 'hidden' }}</span>;</span>
  <span :class="{ 'code-disabled': !propsState.transition }"><span class="tok-prop">transition</span>: <span class="tok-val">all 0.45s ease</span>;</span>
}
<span class="tok-kw">.viewport</span> {
  <span :class="{ 'code-disabled': !propsState.overflowHidden }"><span class="tok-prop">overflow</span>: <span class="tok-val">hidden</span>;</span>
}</code></pre>
        </div>
      </div>
    </div>
  </section>
</template>

<style scoped>
.preset-bar {
  display: flex;
  flex-wrap: wrap;
  align-items: center;
  gap: 0.5rem;
  margin-bottom: 1.25rem;
}

.preset-label {
  font-size: 0.85rem;
  font-weight: 700;
  color: var(--text-sub);
}

.lab-grid {
  display: grid;
  grid-template-columns: 1.05fr 1fr;
  gap: 1.4rem;
  align-items: start;
}

.lab-controls {
  display: flex;
  flex-direction: column;
  gap: 0.55rem;
}

.prop-toggle-card {
  display: block;
  padding: 0.65rem 0.9rem;
  border-radius: 12px;
  border: 2px solid var(--css-border);
  background: #f8fbff;
  cursor: pointer;
  transition: all 0.2s ease;
}

.prop-toggle-card:hover {
  border-color: var(--css-color);
}

.prop-toggle-card.is-off {
  background: #fff5f5;
  border-color: var(--danger-border);
}

.prop-card-top {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 0.75rem;
}

.prop-name {
  font-size: 0.96rem;
  font-weight: 700;
  color: var(--css-color);
  margin-right: 0.5rem;
}

.prop-toggle-card.is-off .prop-name {
  color: var(--danger-color);
  text-decoration: line-through;
}

.prop-values {
  font-family: var(--font-mono);
  font-size: 0.74rem;
  color: var(--text-muted);
}

.prop-desc {
  margin: 0.4rem 0 0;
  font-size: 0.82rem;
  color: var(--text-sub);
  line-height: 1.5;
}

.prop-toggle-card.is-off .prop-desc {
  color: #991b1b;
  font-weight: 600;
}

/* Toggle Switch */
.switch-wrap {
  display: inline-flex;
  align-items: center;
  gap: 0.45rem;
  flex-shrink: 0;
}

.switch-input {
  position: absolute;
  opacity: 0;
  width: 0;
  height: 0;
}

.switch-track {
  width: 44px;
  height: 24px;
  border-radius: 999px;
  background: #cbd5e1;
  position: relative;
  transition: background 0.2s ease;
}

.switch-thumb {
  position: absolute;
  top: 3px;
  left: 3px;
  width: 18px;
  height: 18px;
  border-radius: 50%;
  background: #ffffff;
  box-shadow: 0 1px 3px rgba(0, 0, 0, 0.2);
  transition: transform 0.2s ease;
}

.switch-input:checked + .switch-track {
  background: var(--css-color);
}

.switch-input:checked + .switch-track .switch-thumb {
  transform: translateX(20px);
}

.switch-text {
  font-family: var(--font-mono);
  font-size: 0.75rem;
  font-weight: 700;
  min-width: 26px;
}

/* Right column */
.lab-stage-col {
  display: flex;
  flex-direction: column;
  gap: 1rem;
}

.lab-preview-stage {
  background: #f1f5f9;
  border: 2px dashed var(--border-strong);
  border-radius: 14px;
  padding: 0.75rem 0.9rem;
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 0.55rem;
  overflow: hidden;
}

.lab-stage-caption {
  font-size: 0.76rem;
  font-weight: 700;
  color: var(--text-muted);
}

.lab-phone {
  position: relative;
  width: 245px;
  height: 178px;
  background: #ffffff;
  border-radius: 15px;
  box-shadow: var(--shadow-md);
}

.lab-phone.has-overflow-hidden {
  overflow: hidden;
}

.lab-phone-border {
  position: absolute;
  inset: 0;
  border: 3px solid #334155;
  border-radius: 16px;
  pointer-events: none;
  z-index: 15;
}

.lab-phone-header {
  position: relative;
  z-index: 12;
  height: 38px;
  padding: 0 12px;
  background: #f8fafc;
  border-bottom: 1px solid var(--border-color);
  border-radius: 13px 13px 0 0;
  display: flex;
  align-items: center;
  justify-content: space-between;
}

.lab-phone-title {
  font-family: var(--font-heading);
  font-weight: 800;
  font-size: 0.85rem;
  color: var(--css-color);
}

.lab-burger {
  width: 30px;
  height: 26px;
  border: 1px solid var(--border-color);
  border-radius: 7px;
  background: #ffffff;
  position: relative;
  z-index: 20;
}

.lab-burger span {
  position: absolute;
  left: 5px;
  width: 18px;
  height: 2.5px;
  border-radius: 2px;
  background: #1e293b;
  transition: transform 0.3s ease, opacity 0.25s ease;
}

.lab-burger span:nth-child(1) {
  top: 5px;
}
.lab-burger span:nth-child(2) {
  top: 11px;
}
.lab-burger span:nth-child(3) {
  top: 17px;
}

.lab-burger.is-open span:nth-child(1) {
  transform: translateY(6px) rotate(45deg);
}
.lab-burger.is-open span:nth-child(2) {
  opacity: 0;
}
.lab-burger.is-open span:nth-child(3) {
  transform: translateY(-6px) rotate(-45deg);
}

.lab-phone-body {
  padding: 10px 12px;
  display: flex;
  flex-direction: column;
  align-items: flex-start;
  gap: 8px;
}

.lab-page-text {
  margin: 0;
  font-size: 0.74rem;
  color: var(--text-sub);
  line-height: 1.45;
}

.page-sample-btn {
  padding: 0.35rem 0.68rem;
  border-radius: 8px;
  border: 1.5px solid #cbd5e1;
  background: #f8fafc;
  font-size: 0.74rem;
  font-weight: 700;
  color: var(--text-main);
}

.lab-drawer {
  position: absolute;
  top: 38px;
  right: 0;
  bottom: 0;
  width: 146px;
  z-index: 10;
  background: linear-gradient(160deg, #2563eb, #1e40af);
  color: #ffffff;
  padding: 8px 10px;
  border-radius: 0 0 13px 0;
  display: flex;
  flex-direction: column;
  gap: 5px;
  box-shadow: -4px 0 16px rgba(15, 23, 42, 0.15);
}

.lab-drawer-head {
  font-size: 0.62rem;
  font-weight: 800;
  letter-spacing: 0.08em;
  opacity: 0.8;
}

.lab-menu-link {
  text-align: left;
  padding: 4px 7px;
  border-radius: 6px;
  border: none;
  background: rgba(255, 255, 255, 0.16);
  color: #ffffff;
  font-size: 0.74rem;
  font-weight: 700;
  transition: background 0.15s ease;
}

.compact-lab-code {
  padding: 0.75rem 0.95rem;
  font-size: 0.8rem;
  line-height: 1.55;
}

.lab-menu-link:hover {
  background: rgba(255, 255, 255, 0.3);
}

.ghost-alert {
  width: 100%;
  padding: 0.55rem 0.8rem;
  border-radius: 9px;
  font-size: 0.8rem;
  font-weight: 700;
  background: var(--open-bg);
  color: var(--open-color);
  border: 1.5px solid var(--open-border);
}

.ghost-alert.danger {
  background: var(--danger-bg);
  color: var(--danger-color);
  border-color: var(--danger-border);
}

.live-css-box {
  display: flex;
  flex-direction: column;
  gap: 0.45rem;
}

.live-css-header {
  display: flex;
  align-items: center;
  gap: 0.5rem;
  font-size: 0.8rem;
  font-weight: 700;
  color: var(--text-sub);
}

.code-disabled {
  text-decoration: line-through;
  opacity: 0.38;
}

.diagnostics-box {
  background: #f8fafc;
  border: 1.5px solid var(--border-color);
  border-radius: 12px;
  padding: 0.85rem 1rem;
}

.diag-title {
  font-family: var(--font-heading);
  font-weight: 800;
  font-size: 0.88rem;
  margin-bottom: 0.35rem;
  color: var(--text-main);
}

.diagnostics-box ul {
  margin: 0;
  padding-left: 1.15rem;
  font-size: 0.82rem;
  color: var(--text-sub);
  display: flex;
  flex-direction: column;
  gap: 0.25rem;
}

@media (max-width: 900px) {
  .lab-grid {
    grid-template-columns: 1fr;
  }
}
</style>

# lobster.js Slide System 実装プラン

## ブラウザ対応方針

**3大ブラウザ（Chrome, Firefox, Safari）すべてで動作するCSS機能のみをコアに使用。**

### 使用する CSS 機能（全て 3 ブラウザ対応済み）

| CSS 機能 | Chrome | Firefox | Safari | 用途 |
|---|---|---|---|---|
| `scroll-snap` | 全対応 | 全対応 | 全対応 | スライド間のスナップ停止 |
| `@property` | 全対応 | 全対応 | 全対応 | グラデーション・色の補間 |
| `@starting-style` | 117+ | 129+ | 17.5+ | 出現アニメーション |
| `transition-behavior: allow-discrete` | 117+ | 129+ | 17.5+ | display:none からの遷移 |
| Container Queries | 全対応 | 全対応 | 全対応 | レスポンシブスライド |
| `offset-path` | 46+ | 72+ | 16+ | パスに沿った動き |
| `linear()` easing | 113+ | 112+ | 17.2+ | バウンス・スプリング効果 |
| 個別 transform | 104+ | 72+ | 14.1+ | 合成可能なアニメーション |
| `@keyframes` + transitions | 全対応 | 全対応 | 全対応 | スライド内アニメーション |

### 使用しない CSS 機能（Firefox 未対応）

| CSS 機能 | 理由 |
|---|---|
| `animation-timeline: scroll()` / `view()` | Firefox ではフラグのみ |
| `interpolate-size` | Chrome/Edge のみ |
| Cross-document View Transitions | Firefox 未対応 |
| Element Capture API | Chrome のみ |

## 設計原則

lobster.js の哲学に忠実に従う：

1. **構造のみ提供、見た目は CSS に委ねる** — パーサーは `<section class="lbs-slide">` を出力するだけ
2. **`src/core/` は純粋関数** — DOM/ブラウザ API 非依存を維持
3. **既存パターンの踏襲** — `:::details` / `:::warp` と同じ `extractCustomBlocks` パターンで実装
4. **ゼロ依存** — 外部ライブラリ不使用

## アーキテクチャ

```
:::slide → パーサー → SlideNode AST → レンダラー → <section class="lbs-slide">
                                                       ↓
                                               CSS テーマがすべてを制御:
                                               ├── scroll-snap → スナップ停止
                                               ├── @keyframes  → アニメーション
                                               ├── @starting-style → 出現効果
                                               └── container queries → レスポンシブ
                                                       ↓
                                               dom.ts の最小限 JS:
                                               ├── IntersectionObserver → .lbs-slide-active 付与
                                               └── キーボードナビ → scrollTo()
```

## 実装ステップ

### Step 1: 型定義の追加 (`src/core/types.ts`)

`SlideNode` を追加し、`BlockNode` union と `Document` を拡張する。

```typescript
/** :::slide ... ::: or :::slide Title ... ::: */
export interface SlideNode {
  type: "slide";
  title?: string;
  children: BlockNode[];
}
```

- `BlockNode` union に `SlideNode` を追加
- `Document` に `slides?: SlideNode[]` を追加（スライドが1つでもあればスライドモード）

### Step 2: パーサーの拡張 (`src/core/block-parser.ts`)

`extractCustomBlocks()` に `:::slide` パターンを追加する。

- 認識パターン: `/^:::slide(?:\s+(.*?))?\s*$/`（タイトルはオプション）
- 既存の `:::details` と同じ処理フロー:
  1. 内部行を収集（`:::` で閉じるまで、ネストの depth 追跡あり）
  2. 再帰的に `extractCustomBlocks()` を適用（ネストされた `:::warp` / `:::details` を処理）
  3. `parseBlocks()` で子ノードをパース
  4. プレースホルダー `__SLIDE_PLACEHOLDER_N__` で位置を保持
- `ExtractedCustomBlocks` に `slideBlocks` を追加
- `parseDocument()` でプレースホルダーを `SlideNode` に置換
- `Document.slides` にスライドを収集（body からはスライドを除外）
- depth 追跡の正規表現に `:::slide` を追加

### Step 3: レンダラーの拡張 (`src/renderer/html/renderer.ts`)

`renderBlockNode()` に slide case を追加し、`renderDocument()` でスライドモードを処理。

**通常モード** (`doc.slides` が undefined または空):
- 既存の動作と完全に同じ

**スライドモード** (`doc.slides` に1つ以上のスライドがある):
- 全スライドを `<div class="lbs-slide-deck">` でラップ
- 各スライドを `<section class="lbs-slide" data-slide="N">` でレンダリング
- タイトルがある場合は `data-slide-title="..."` 属性を追加
- スライド外の body ブロックは通常通りレンダリング（スライドの前後に配置可能）

出力例:
```html
<div class="lbs-slide-deck">
<section class="lbs-slide" data-slide="1">
<h1 class="lbs-heading-1">タイトル</h1>
<p class="lbs-paragraph">サブタイトル</p>
</section>
<section class="lbs-slide" data-slide="2" data-slide-title="Features">
<h2 class="lbs-heading-2">Features</h2>
<ul class="lbs-ul lbs-ul-depth-0">
<li class="lbs-list-item">Item 1</li>
</ul>
</section>
</div>
```

### Step 4: ブラウザ API の拡張 (`src/renderer/html/dom.ts`)

`renderToDOM()` の後処理としてスライド機能を初期化。

**`initSlides(container)` 関数を追加:**
- `.lbs-slide-deck` の存在を検出
- `IntersectionObserver` で各 `.lbs-slide` を監視
  - threshold: 0.5（50% 以上表示で active）
  - 表示中のスライドに `.lbs-slide-active` クラスを付与
  - 退場するスライドから `.lbs-slide-active` を除去
- キーボードナビゲーション:
  - `ArrowDown` / `ArrowRight` / `Space` → 次のスライド
  - `ArrowUp` / `ArrowLeft` → 前のスライド
  - `scrollTo({ behavior: 'smooth' })` で移動

**`renderToDOM()` を拡張:**
- `container.innerHTML` 設定後、`.lbs-slide-deck` があれば `initSlides()` を呼ぶ

### Step 5: スライドテーマ CSS (`docs/themes/slide.css`)

3 ブラウザ対応の CSS 機能のみで構築するデモテーマ。

```css
/* スライドデッキ基盤 */
.lbs-slide-deck {
  scroll-snap-type: y mandatory;
  overflow-y: scroll;
  height: 100vh;
}

.lbs-slide {
  min-height: 100vh;
  scroll-snap-align: start;
  scroll-snap-stop: always;
  display: grid;
  place-items: center;
  container-type: inline-size;
}

/* IntersectionObserver による .lbs-slide-active でアニメーション発火 */
.lbs-slide .lbs-heading-1,
.lbs-slide .lbs-heading-2 {
  opacity: 0;
  translate: 0 30px;
  transition: opacity 0.6s ease-out, translate 0.6s ease-out;
}

.lbs-slide.lbs-slide-active .lbs-heading-1,
.lbs-slide.lbs-slide-active .lbs-heading-2 {
  opacity: 1;
  translate: 0 0;
}

/* リストアイテムのステップ表示 */
.lbs-slide .lbs-list-item {
  opacity: 0;
  translate: -20px 0;
  transition: opacity 0.4s ease-out, translate 0.4s ease-out;
}

.lbs-slide.lbs-slide-active .lbs-list-item:nth-child(1) { transition-delay: 0.2s; }
.lbs-slide.lbs-slide-active .lbs-list-item:nth-child(2) { transition-delay: 0.4s; }
.lbs-slide.lbs-slide-active .lbs-list-item:nth-child(3) { transition-delay: 0.6s; }

.lbs-slide.lbs-slide-active .lbs-list-item {
  opacity: 1;
  translate: 0 0;
}

/* @property でグラデーション背景 */
@property --slide-bg-angle {
  syntax: "<angle>";
  inherits: false;
  initial-value: 135deg;
}

.lbs-slide {
  background: linear-gradient(var(--slide-bg-angle), #1a1a2e, #16213e);
  transition: --slide-bg-angle 1s ease;
}

.lbs-slide.lbs-slide-active {
  --slide-bg-angle: 225deg;
}

/* レスポンシブ */
@container (max-width: 600px) {
  .lbs-slide { padding: 1rem; }
  .lbs-heading-1 { font-size: 2rem; }
}

@container (min-width: 1200px) {
  .lbs-heading-1 { font-size: 4rem; }
}
```

### Step 6: テスト追加 (`tests/`)

**block-parser.test.ts に追加:**
- `:::slide` の基本パース（タイトルなし）
- `:::slide Title` のパース（タイトルあり）
- ネストされた `:::details` / `:::warp` を含むスライド
- 複数スライドの `Document.slides` 収集
- スライドとスライド外ブロックの共存

**renderer.test.ts に追加:**
- スライドなし → 既存動作が変わらないこと
- スライドあり → `lbs-slide-deck` ラッパーが出力されること
- `data-slide` 属性の連番
- `data-slide-title` 属性（タイトルあり時のみ）
- スライド内の子ブロックが正しくレンダリングされること

### Step 7: デモページ (`docs/`)

- `docs/slide-demo.html` — スライドデモ用 HTML
- `docs/slide-demo.md` — スライドデモ用 Markdown
- `docs/index.html` のテーマセレクターに `slide` を追加

### Step 8: ドキュメント

- `markdowns/spec.md` にスライド構文のセクションを追加

## ファイル変更一覧

| ファイル | 変更内容 |
|---|---|
| `src/core/types.ts` | `SlideNode` 追加, `BlockNode` union 拡張, `Document.slides` 追加 |
| `src/core/block-parser.ts` | `extractCustomBlocks()` に slide 対応, `parseDocument()` でスライド収集 |
| `src/renderer/html/renderer.ts` | `renderSlide()`, `renderDocument()` スライドモード |
| `src/renderer/html/dom.ts` | `initSlides()` — IntersectionObserver + キーボードナビ |
| `src/index.ts` | 型エクスポートの確認（自動的に含まれる） |
| `tests/block-parser.test.ts` | スライドパースのテスト追加 |
| `tests/renderer.test.ts` | スライドレンダリングのテスト追加 |
| `docs/themes/slide.css` | スライドテーマ CSS（新規） |
| `docs/slide-demo.html` | スライドデモページ（新規） |
| `docs/slide-demo.md` | スライドデモ Markdown（新規） |

## 動作フロー

```
1. ユーザーが Markdown を書く:
   :::slide
   # Hello
   :::

2. parseDocument() が SlideNode を生成:
   { type: "slide", children: [{ type: "heading", ... }] }

3. renderDocument() が HTML を出力:
   <div class="lbs-slide-deck">
     <section class="lbs-slide" data-slide="1">
       <h1 class="lbs-heading-1">Hello</h1>
     </section>
   </div>

4. dom.ts の initSlides() が IntersectionObserver を設定:
   - スライドが50%以上表示 → .lbs-slide-active 付与
   - キーボード → scrollTo()

5. CSS テーマが .lbs-slide-active に反応してアニメーション:
   - opacity, translate のトランジション
   - @property によるグラデーション遷移
   - nth-child による段階的な出現
```

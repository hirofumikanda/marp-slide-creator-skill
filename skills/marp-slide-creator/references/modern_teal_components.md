# Modern Teal スタイル コンポーネントリファレンス

`template_modern_teal.md` を使う場合に利用できる HTML コンポーネントの一覧。

---

## HTMLコンポーネント一覧

| コンポーネント | 記法 | 用途 |
|---|---|---|
| 2カラム | `<div class="columns">` | 並列比較・図＋説明 |
| カード（teal） | `<div class="card">` | 情報ブロック（デフォルト） |
| カード（seafoam） | `<div class="card seafoam">` | 補足・別観点 |
| カード（coral） | `<div class="card coral">` | 課題・警告・問題提起 |
| カード（mint） | `<div class="card mint">` | ポイント・推奨 |
| カード（amber） | `<div class="card amber">` | 注意・参考情報 |
| コールアウト | `<div class="card callout">` | 解決策・まとめ・CTA |
| 番号グリッド | `<div class="grid-2x3">` + `<div class="grid-item">` | 目次・概要 |
| バッジ | `<span class="badge">TEXT</span>` | ラベル・タグ |
| 小文字 | `<span class="small">TEXT</span>` | 補足・出典 |
| ハイライト | `<span class="highlight">TEXT</span>` | teal強調 |
| 警告テキスト | `<span class="warn">TEXT</span>` | coral強調 |

---

## スライドクラス

| ディレクティブ | 外観 | 用途 |
|---|---|---|
| `<!-- _class: lead -->` | ネイビーグラデーション背景・白文字 | タイトル・エンディング |
| `<!-- _class: light -->` | 薄いmint背景 | 目次・まとめ |
| `<!-- _class: dark -->` | ネイビー背景・白文字 | セクション区切り |

---

## リードスライドの構造

```html
<div class="lead-main">  <!-- 中央揃えのメインコンテンツ -->
  # タイトル
  **サブタイトル**
</div>
<div class="lead-author">  <!-- 下部の発表者情報（区切り線あり） -->
  <p class="lead-affiliation">所属</p>
  <p class="lead-name">氏名</p>
</div>
```

---

## カラーパレット

| 変数名 | 値 | 用途 |
|---|---|---|
| `--midnight` | `#21295C` | 背景（dark/lead）・テーブルヘッダー |
| `--deep-teal` | `#065A82` | leadグラデーション終端 |
| `--teal` | `#028090` | h3・カードボーダー・ハイライト |
| `--seafoam` | `#00A896` | seafoamカードボーダー |
| `--mint` | `#02C39A` | section左ボーダー・callout |
| `--light` | `#F0FDFA` | lightクラス背景・callout背景 |
| `--slate` | `#1E293B` | 本文テキスト・h1 |
| `--muted` | `#64748B` | h2・フッター |
| `--coral` | `#E11D48` | coralカード・warnテキスト |
| `--amber` | `#D97706` | amberカードボーダー |
| `--ice` | `#CADCFC` | lead内のサブテキスト・発表者情報 |

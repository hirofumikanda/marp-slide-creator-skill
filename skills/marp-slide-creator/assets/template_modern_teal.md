---
marp: true
title: スライドタイトル
description: サブタイトル・概要説明
author: 氏名
lang: ja
size: 16:9
theme: default
paginate: true
html: true
style: |
  :root {
    --midnight: #21295C;
    --deep-teal: #065A82;
    --teal: #028090;
    --seafoam: #00A896;
    --mint: #02C39A;
    --light: #F0FDFA;
    --slate: #1E293B;
    --muted: #64748B;
    --coral: #E11D48;
    --amber: #D97706;
    --ice: #CADCFC;
  }
  section {
    font-family: "Hiragino Sans", "Noto Sans JP", "Yu Gothic", sans-serif;
    color: var(--slate);
    background: #FFFFFF;
    padding: 48px 56px 56px 64px;
    border-left: 8px solid var(--mint);
  }
  section.lead {
    border-left: none;
    background: linear-gradient(135deg, var(--midnight) 0%, var(--deep-teal) 100%);
    color: #FFFFFF;
    text-align: left;
    display: flex;
    flex-direction: column;
  }
  section.lead h1 {
    color: #FFFFFF;
    font-size: 2.2em;
    line-height: 1.25;
  }
  section.lead p, section.lead strong {
    color: var(--ice);
  }
  section.lead .lead-main {
    flex: 1;
    display: flex;
    flex-direction: column;
    justify-content: center;
  }
  section.lead .lead-author {
    flex-shrink: 0;
    padding-top: 1.2em;
    border-top: 1px solid rgba(202, 220, 252, 0.35);
  }
  section.lead .lead-affiliation {
    font-size: 0.95em;
    color: var(--ice);
    margin: 0 0 0.3em 0;
    opacity: 0.95;
  }
  section.lead .lead-name {
    font-size: 1.15em;
    color: #FFFFFF;
    font-weight: bold;
    margin: 0;
    letter-spacing: 0.02em;
  }
  section.light {
    background: var(--light);
  }
  section.dark {
    border-left: none;
    background: var(--midnight);
    color: #FFFFFF;
  }
  section.dark h1, section.dark h2, section.dark strong {
    color: #FFFFFF;
  }
  section.dark p, section.dark li {
    color: var(--ice);
  }
  h1 {
    color: var(--slate);
    font-size: 1.55em;
    margin-bottom: 0.15em;
  }
  h2 {
    color: var(--muted);
    font-size: 0.85em;
    font-weight: normal;
    margin-top: 0;
    margin-bottom: 0.8em;
  }
  h3 {
    color: var(--teal);
    font-size: 0.95em;
    margin-top: 0.6em;
  }
  table {
    font-size: 0.78em;
    width: 100%;
    border-collapse: collapse;
  }
  th {
    background: var(--midnight);
    color: #FFFFFF;
    padding: 0.45em 0.6em;
  }
  td {
    padding: 0.4em 0.6em;
    border: 1px solid #E2E8F0;
  }
  tr:nth-child(even) td {
    background: #F8FAFC;
  }
  blockquote {
    border-left: 4px solid var(--mint);
    background: var(--light);
    color: var(--teal);
    font-size: 0.85em;
    padding: 0.6em 1em;
    margin: 0.8em 0;
  }
  .columns {
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 1.2em;
    align-items: start;
  }
  .card + .columns { margin-top: 0.9em; }
  .card + .card { margin-top: 0.9em; }
  .columns > .card + .card { margin-top: 0; }
  .columns-37 {
    display: grid;
    grid-template-columns: 1.1fr 0.9fr;
    gap: 1em;
  }
  .card {
    background: #FFFFFF;
    border: 1px solid #E2E8F0;
    border-left: 4px solid var(--teal);
    padding: 0.7em 1em;
    border-radius: 4px;
    font-size: 0.82em;
  }
  .card.seafoam { border-left-color: var(--seafoam); }
  .card.coral   { border-left-color: var(--coral);   background: #FEF2F2; }
  .card.mint    { border-left-color: var(--mint); }
  .card.amber   { border-left-color: var(--amber);   background: #FFFBEB; }
  .card.callout {
    border-left-color: var(--mint);
    background: var(--light);
    color: var(--teal);
    font-size: 0.85em;
    padding: 0.6em 1em;
    margin: 0.8em 0;
  }
  .card.callout h3 { color: var(--teal); margin: 0 0 0.35em 0; font-size: 1em; }
  .card.callout p,
  .card.callout li { margin: 0; color: var(--teal); }
  .badge {
    display: inline-block;
    background: var(--teal);
    color: #FFF;
    font-size: 0.75em;
    font-weight: bold;
    padding: 0.15em 0.5em;
    border-radius: 3px;
    margin-right: 0.4em;
  }
  .grid-2x3 {
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 0.6em;
    font-size: 0.78em;
  }
  .grid-item {
    background: #FFF;
    border: 1px solid #E2E8F0;
    border-left: 4px solid var(--teal);
    padding: 0.5em 0.7em;
  }
  .grid-item .num { color: var(--teal); font-weight: bold; font-size: 1.1em; }
  .small     { font-size: 0.75em; color: var(--muted); }
  .highlight { color: var(--teal); font-weight: bold; }
  .warn      { color: var(--coral); font-weight: bold; }
  footer { color: var(--muted); font-size: 0.65em; }
  section.lead footer, section.dark footer { color: rgba(255,255,255,0.5); }
---

<!-- _class: lead -->
<!-- _paginate: false -->

<div class="lead-main">

# スライドのタイトル

**サブタイトル・キャッチコピー**

</div>

<div class="lead-author">

<p class="lead-affiliation">所属部署・組織名</p>
<p class="lead-name">発表者名</p>

</div>

---

<!-- _class: light -->

# 本日の内容

<div class="grid-2x3">

<div class="grid-item"><span class="num">01</span> セクション1<br><span class="small">サブ説明テキスト</span></div>
<div class="grid-item"><span class="num">02</span> セクション2<br><span class="small">サブ説明テキスト</span></div>
<div class="grid-item"><span class="num">03</span> セクション3<br><span class="small">サブ説明テキスト</span></div>
<div class="grid-item"><span class="num">04</span> セクション4<br><span class="small">サブ説明テキスト</span></div>
<div class="grid-item"><span class="num">05</span> セクション5<br><span class="small">サブ説明テキスト</span></div>
<div class="grid-item"><span class="num">06</span> まとめ<br><span class="small">サブ説明テキスト</span></div>

</div>

---

# スライドタイトル（通常スライド）

## h2はサブタイトル・補足として使用（細字・グレー）

通常のテキスト段落。**強調テキスト**はteal色で表示される。

<div class="columns">

<div class="card">

### カード（teal）

- 項目A：説明テキスト
- 項目B：説明テキスト
- 項目C：説明テキスト

</div>

<div class="card seafoam">

### カード（seafoam）

- 項目A：説明テキスト
- 項目B：説明テキスト
- 項目C：説明テキスト

</div>

</div>

---

# 課題・注意事項スライド

## 問題提起や警告を示す場合

<div class="card coral">

### 問題・課題（coral / 赤系）

- 課題1：説明テキスト
- 課題2：説明テキスト
- 課題3：説明テキスト

</div>

<div class="card callout">

### 解決策・ポイント（callout / mint系）

**→** 解決策や次のステップをここに書く

</div>

---

# 比較・一覧スライド

## テーブルを使った比較

| 観点 | 方法A | 方法B | 方法C |
|:---|:---|:---|:---|
| 特徴1 | ◎ 優れている | ○ 良い | △ 課題あり |
| 特徴2 | ○ 良い | ◎ 優れている | ○ 良い |
| 特徴3 | △ 課題あり | △ 課題あり | ◎ 優れている |
| 移植性 | **高い** | 中程度 | 低い |

<div class="card callout">

**推奨**: 方法Aを推奨する理由を1〜2文で記載

</div>

---

# 詳細解説スライド

## 2カラム + カード構成で情報を整理

<div class="columns">

<div>

### 左カラム（説明・図）

テキストまたは画像をここに配置。

`![width:100%](./image.png)`

</div>

<div class="card mint">

### 右カラム（補足・ポイント）

- **ポイント1**: 説明
- **ポイント2**: 説明
- **ポイント3**: 説明

<span class="small">補足情報や出典はsmallクラスで</span>

</div>

</div>

---

<!-- _class: dark -->

# ダークスライド（セクション区切り）

## セクション間の区切り、あるいは重要なメッセージに使用

---

# ポジティブ強調スライド

## amber カードで注意・参考情報を表示

<div class="card amber">

### 注意・参考情報（amber / 黄系）

注意事項や参考情報をここに記述する。

</div>

<div class="columns">

<div class="card">

### 左：詳細説明

説明テキスト

</div>

<div class="card seafoam">

### 右：補足

補足テキスト

</div>

</div>

---

<!-- _class: light -->

# まとめ

| 項目 | 内容 |
|:---|:---|
| **ポイント1** | まとめ内容を1行で |
| **ポイント2** | まとめ内容を1行で |
| **ポイント3** | まとめ内容を1行で |
| **ポイント4** | まとめ内容を1行で |

<br>

> **キーメッセージ：スライド全体を通じて伝えたい1文をここに置く**

---

<!-- _class: lead -->
<!-- _paginate: false -->

<div class="lead-main">

# ご清聴ありがとうございました

**ご質問はありますか？**

</div>

<div class="lead-author">

<p class="lead-affiliation">所属部署・組織名</p>
<p class="lead-name">発表者名 | email@example.com</p>

</div>

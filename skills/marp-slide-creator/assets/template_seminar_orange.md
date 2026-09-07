---
marp: true
title: スライドタイトル
description: サブタイトル・概要説明
author: 氏名
lang: ja
size: 16:9
theme: default
paginate: false
html: true
style: |
  :root {
    --navy: #1F3A5F;        /* ヘッダー・タイトル・アジェンダ文字 */
    --navy-deep: #12314F;
    --orange: #F18F1F;      /* タイトルスライドの枠・アクセント文字 */
    --teal: #16A394;        /* スライド下端のライン */
    --banner: #2F5EA8;      /* 下部メッセージバー */
    --ink: #1A1A1A;         /* 本文スライドの見出し（黒） */
    --body: #2B2B2B;        /* 本文テキスト */
    --muted: #6B7280;       /* 補足テキスト */
    --hair: #E5E7EB;
  }

  section {
    font-family: "Hiragino Sans", "Hiragino Kaku Gothic ProN", "Noto Sans JP", "Yu Gothic", "Meiryo", sans-serif;
    color: var(--body);
    background: #FFFFFF;
    padding: 76px 64px 68px 64px;
    font-size: 24px;
    line-height: 1.6;
    border-bottom: 5px solid var(--teal);
  }

  /* 全スライド共通：下端のティールライン（section border）＋左端のネイビーインジケータ */
  section::before {
    content: "";
    position: absolute;
    left: 0; bottom: -5px;
    width: 96px; height: 5px;
    background: var(--navy);
    z-index: 2;
  }

  /* ヘッダー："01 | セクション名" 形式、左上・ネイビー太字 */
  header {
    color: var(--navy);
    font-weight: 700;
    font-size: 19px;
    letter-spacing: 0.04em;
    left: 56px;
    top: 30px;
  }

  footer {
    color: var(--muted);
    font-size: 14px;
  }

  /* 本文スライドの見出し（黒・大） */
  h1 {
    color: var(--ink);
    font-size: 40px;
    font-weight: 800;
    letter-spacing: 0.01em;
    margin: 8px 0 28px 0;
  }
  h2 {
    color: var(--muted);
    font-size: 20px;
    font-weight: 500;
    margin: 0 0 20px 0;
  }
  h3 {
    color: var(--ink);
    font-size: 25px;
    font-weight: 700;
    margin: 22px 0 8px 0;
  }

  ul, ol { margin: 6px 0 0 0; }
  li { margin: 8px 0; }
  li::marker { color: var(--navy); }

  strong { color: var(--ink); font-weight: 700; }

  /* オレンジの強調リード文（本文スライド上部の一言） */
  .accent {
    color: var(--orange);
    font-weight: 700;
    font-size: 26px;
    margin: 4px 0 22px 0;
  }

  .muted, .small { color: var(--muted); font-size: 18px; }

  table {
    font-size: 20px;
    width: 100%;
    border-collapse: collapse;
    margin-top: 12px;
  }
  th { background: var(--navy); color: #FFFFFF; padding: 10px 14px; text-align: left; }
  td { padding: 9px 14px; border: 1px solid var(--hair); }
  tr:nth-child(even) td { background: #F7F9FC; }

  blockquote {
    border-left: 4px solid var(--teal);
    background: #F2FBFA;
    color: var(--navy-deep);
    padding: 12px 18px;
    margin: 16px 0;
    font-size: 21px;
  }

  code {
    background: #F1F5F9;
    color: var(--navy-deep);
    padding: 1px 6px;
    border-radius: 4px;
    font-size: 0.9em;
  }

  .columns {
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 28px;
  }

  /* 下部メッセージバー：全幅・ブルー・白抜き中央 */
  .banner {
    position: absolute;
    left: 0;
    bottom: 14px;
    width: 100%;
    box-sizing: border-box;
    background: var(--banner);
    color: #FFFFFF;
    text-align: center;
    font-weight: 700;
    font-size: 21px;
    padding: 15px 40px;
  }

  /* ===== タイトルスライド（_class: lead）===== */
  section.lead {
    border: 10px solid var(--orange);
    border-top-width: 16px;
    padding: 52px 64px 48px 64px;
    display: flex;
    flex-direction: column;
  }
  section.lead { border-bottom: none; }
  section.lead::before { display: none; }
  section.lead header {
    color: var(--navy);
    font-weight: 700;
    font-size: 20px;
    left: 56px;
    top: 30px;
  }
  section.lead .lead-main {
    flex: 1;
    display: flex;
    flex-direction: column;
    justify-content: center;
  }
  section.lead h1 {
    color: var(--navy);
    font-size: 58px;
    font-weight: 800;
    line-height: 1.32;
    margin: 0;
  }
  section.lead .lead-sub {
    color: var(--muted);
    font-size: 22px;
    margin-top: 18px;
  }
  section.lead .lead-author {
    flex-shrink: 0;
    display: flex;
    align-items: center;
    gap: 16px;
  }
  section.lead .avatar {
    width: 56px;
    height: 56px;
    border-radius: 50%;
    background: var(--orange);
    color: #FFFFFF;
    display: flex;
    align-items: center;
    justify-content: center;
    font-weight: 700;
    font-size: 20px;
    flex-shrink: 0;
  }
  section.lead .lead-role { color: var(--muted); font-size: 16px; margin: 0; }
  section.lead .lead-name { color: var(--ink); font-size: 22px; font-weight: 700; margin: 2px 0 0 0; }

  /* ===== セクション扉（_class: section）===== */
  section.section {
    display: flex;
    align-items: center;
    justify-content: center;
  }
  section.section h1 {
    color: var(--ink);
    font-size: 44px;
    font-weight: 800;
    text-align: center;
    margin: 0;
  }

  /* ===== アジェンダ（_class: agenda）===== */
  section.agenda {
    display: flex;
    flex-direction: column;
    justify-content: center;
  }
  section.agenda ol {
    list-style-position: inside;
    padding-left: 40px;
    margin: 0;
  }
  section.agenda li {
    color: var(--navy);
    font-weight: 700;
    font-size: 32px;
    margin: 22px 0;
  }
  section.agenda li::marker { color: var(--navy); font-weight: 700; }
---

<!-- _class: lead -->
<!-- _header: '2026/09/04  AI駆動開発勉強会' -->

<div class="lead-main">

# Human / Tool / AI の
# 責務をどう分けるか

<p class="lead-sub">サブタイトル・キャッチコピー（任意）</p>

</div>

<div class="lead-author">

<div class="avatar">S</div>

<div>
<p class="lead-role">Webエンジニア(新卒3年目)</p>
<p class="lead-name">shiyo__</p>
</div>

</div>

---

<!-- _class: agenda -->
<!-- _header: '01 | アジェンダ' -->

1. **AIという福利厚生が導入された結果**
2. **福利厚生を相棒に変えるために**
3. **Human / Tool / AI の責務分け**

---

<!-- _class: section -->
<!-- _header: '02 | アジェンダ①' -->

# AIという福利厚生が導入された結果

---

<!-- _header: '02 | AIという福利厚生が導入された結果' -->

# 仕事量と範囲が爆増した

<p class="accent">以前 ＝ 自分の経験や領域を少し超えるような仕事 ＋ 予測可能なPRや相談事項</p>

### メリット

- 個人の経験・領域を超えるタスクもAIを利用することで、挑戦できるようになった。
- 適切な設計をすれば人が書いていた時よりも速度を上げて対応することができた

### デメリット

**PR レビュー依頼が爆速で大量で大依存が大発生するようになった。**
**プログラムや事業背景がわかるメンバーがボトルネックになってしまった**

<div class="banner">

環境を整えていないのに、AI駆動開発したもんだから僕は毎日レビュー地獄

</div>

---

<!-- _header: '02 | AIという福利厚生が導入された結果' -->

# 通常の本文スライド（2カラム）

<div class="columns">

<div>

### 左カラム

- 項目A：説明テキスト
- 項目B：説明テキスト
- 項目C：説明テキスト

</div>

<div>

### 右カラム

- 項目A：説明テキスト
- 項目B：説明テキスト
- 項目C：説明テキスト

</div>

</div>

> 補足・引用・キーメッセージをここに置く

---

<!-- _class: section -->
<!-- _header: '03 | まとめ' -->

# まとめ

---

<!-- _header: '03 | まとめ' -->

# 本日のポイント

| 項目 | 内容 |
|:---|:---|
| **ポイント1** | まとめ内容を1行で |
| **ポイント2** | まとめ内容を1行で |
| **ポイント3** | まとめ内容を1行で |

<div class="banner">

スライド全体を通じて伝えたい一言をここに置く

</div>

---

<!-- _class: lead -->
<!-- _header: '' -->

<div class="lead-main">

# ご清聴ありがとうございました

<p class="lead-sub">ご質問はありますか？</p>

</div>

<div class="lead-author">

<div class="avatar">S</div>

<div>
<p class="lead-role">Webエンジニア(新卒3年目)</p>
<p class="lead-name">shiyo__ | email@example.com</p>
</div>

</div>

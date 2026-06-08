---
marp: true
theme: gaia
paginate: true
header: ''
footer: '学会名・研究会名 2026'
size: 16:9
style: |
  section {
    font-family: 'Noto Sans JP', 'Hiragino Kaku Gothic ProN', Arial, sans-serif;
    font-size: 26px;
    background: #ffffff;
    color: #1a1a1a;
  }
  section.lead h1 { font-size: 2rem; }
  h1 {
    color: #1a1a1a;
    font-size: 1.5rem;
  }
  h2 {
    color: #1a1a1a;
    border-bottom: 2px solid #27ae60;
    padding-bottom: 0.2em;
  }
  strong { color: #c0392b; }
  table { width: 100%; border-collapse: collapse; font-size: 0.85em; }
  th { background-color: #27ae60; color: white; padding: 0.4em 0.6em; }
  td { padding: 0.3em 0.6em; border-bottom: 1px solid #bdc3c7; }
  blockquote {
    background: #f0faf5;
    border-left: 4px solid #27ae60;
    color: #2c6e49;
    padding: 0.5em 1em;
  }
---

<!-- _class: lead -->
<!-- _paginate: false -->

# 研究タイトル

## サブタイトル

発表者名¹, 共著者名²
¹所属機関1 ²所属機関2

学会名・年月日

---

## 発表の概要

**背景**: 研究の背景を1〜2文で

**目的**: 本研究の目的を1文で

**手法**: 提案手法を1文で

**結果**: 主な結果を1文で

**結論**: 結論を1文で

---

## 背景と関連研究

- 先行研究の状況
  - 既存手法Aのアプローチ [著者, 年]
  - 既存手法Bのアプローチ [著者, 年]
- **未解決の課題**: 既存手法の限界を明確に示す
- 本研究がどのギャップを埋めるか

---

## 研究目的

本研究の目的は**〇〇すること**である。

具体的には以下を達成する:
1. 目標1の達成
2. 目標2の達成
3. 目標3の達成

---

<!-- _class: invert -->

## 提案手法

---

## 提案手法：概要

手法の全体像を図や箇条書きで示す。

- **ステップ1**: 説明
- **ステップ2**: 説明
- **ステップ3**: 説明

図を挿入する場合: `![width:600px](./figures/method.png)`

---

## 提案手法：詳細

数式や疑似コードなど手法の核心部分を説明する。

$$
\mathcal{L} = \sum_{i=1}^{N} \ell(y_i, \hat{y}_i) + \lambda \|\mathbf{w}\|^2
$$

- $\ell$: 損失関数
- $\lambda$: 正則化パラメータ

---

<!-- _class: invert -->

## 実験

---

## 実験設定

| 項目 | 設定値 |
|------|--------|
| データセット | データセット名 (N=xxxxx) |
| 評価指標 | Accuracy / F1 / RMSE など |
| ベースライン | 比較手法1, 比較手法2 |
| 実装環境 | Python 3.x, PyTorch x.x |

---

## 実験結果

| 手法 | 指標A | 指標B | 指標C |
|------|-------|-------|-------|
| ベースライン1 | 0.82 | 0.79 | 0.81 |
| ベースライン2 | 0.85 | 0.82 | 0.84 |
| **提案手法（本研究）** | **0.91** | **0.89** | **0.90** |

提案手法がベースラインを**〇〇%上回った**。

---

## 考察

- **ポジティブな結果**: なぜ提案手法が有効だったか
- **ネガティブケース**: どのような場合に効果が薄いか
- **アブレーション分析**: 各コンポーネントの寄与（あれば）

---

## まとめと今後の課題

**貢献**:
- 貢献1
- 貢献2

**今後の課題**:
- 課題1
- 課題2

---

## 参考文献

- [著者名 (年)] タイトル. 会議名/ジャーナル名.
- [著者名 (年)] タイトル. 会議名/ジャーナル名.
- [著者名 (年)] タイトル. 会議名/ジャーナル名.

---

<!-- _class: lead -->
<!-- _paginate: false -->

# ご清聴ありがとうございました

**ご質問はありますか？**

発表者: 氏名 | email@example.com
コード・データ: https://github.com/username/repo

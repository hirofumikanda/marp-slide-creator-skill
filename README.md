# Marp Slide Creator Skill

AIエージェント向けの Marp スライド作成スキルです。
タイトルと要旨・アウトラインを入力するだけで、内容を充実させた Marp 形式の Markdown スライドを生成します。

## ディレクトリ構成

```
.agents/
└── skills/
    └── marp-slide-creator/      # Marpスライド作成スキル
        ├── SKILL.md             # スキル定義（エントリポイント）
        ├── assets/              # Marpスライドテンプレート
        │   ├── template.md                  # 汎用テンプレート（defaultテーマ）
        │   ├── template_modern_teal.md      # Modern Tealスタイル（社内発表・勉強会向け）
        │   ├── template_seminar_orange.md   # Seminar Orangeスタイル（白背景・オレンジ枠、勉強会・LT向け）
        │   ├── template_research.md         # 研究発表向け（gaiaテーマ・カラー背景）
        │   ├── template_research_white.md   # 研究発表向け（gaiaテーマ・白背景）
        │   └── template_business.md         # ビジネス提案・報告向け
        └── references/          # 詳細リファレンス
            ├── modern_teal_components.md    # Modern TealのHTMLコンポーネント一覧
            └── seminar_orange_components.md # Seminar Orangeのスライドクラス・コンポーネント一覧
```

## スキル一覧

### marp-slide-creator

タイトルと要旨・アウトラインを入力すると、内容を充実させたMarp形式のMarkdownスライド（`.md`）を生成するスキルです。

**主な機能**:
- 要旨の形式（研究発表 / ビジネス提案 / チュートリアル）を自動判定し、適切な構成を設計
- 6種類のテンプレートから目的に応じて選択
- Marpディレクティブ（frontmatter・ローカルディレクティブ）のクイックリファレンス付き
- 生成後の品質チェックリスト内蔵

**使い方**（VS Code Copilot チャット）:

```
/marp-slide-creator AIの未来 / 機械学習の現状・課題・展望を3章構成で
```

または自然言語で:

```
スライドを作って:
  タイトル: 生成AIを活用したコード品質改善
  要旨: 現状の課題 → LLMを使ったレビュー自動化の提案 → 導入事例 → 効果測定
  聴衆: 開発チームリーダー、15枚程度
```

## 動作環境

スライドのビルドには [Marp CLI](https://github.com/marp-team/marp-cli) または [Marp for VS Code](https://marketplace.visualstudio.com/items?itemName=marp-team.marp-vscode) が必要です。

```bash
# Marp CLI でHTMLに変換
marp your_slide.md --html

# Marp CLI でPDFに変換
marp your_slide.md --pdf
```

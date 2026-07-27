# Ouchi Agent Skills

NaokiOouchiが実際の仕事や生活で使用し、改善しているAgent Skillsの公開リポジトリです。

現在は日本語の意思決定支援スキル `decision-intelligence-ja` を収録しています。今後、検証済みのスキルを追加していきます。

## 収録スキル

### decision-intelligence-ja

大量の情報や不確実な状況から、事実・解釈・仮説・本人の価値判断・不明点を分離し、意思決定を支援する日本語スキルです。

主な機能:

- 判断すべき問い、期限、成功条件を明確化
- 事実・解釈・仮説・価値判断・不明点を分離
- 判断を変える重要な事実だけを調査
- 仮説の反証と代替説明の検討
- 第一候補、代替案、現状維持、小さな実験を比較
- AIの推奨と本人の決定を分離
- 最初の行動と継続・変更・中止条件を設定

## Codexプラグインとしてインストール

マーケットプレイスを追加します。

```bash
codex plugin marketplace add NaokiOouchi/ouchi-agent-skills
```

続いて、Codexのプラグイン画面から `decision-intelligence-ja` をインストールします。CLIでは次のコマンドも使用できます。

```bash
codex plugin add decision-intelligence-ja@ouchi-agent-skills
```

インストール後、新しいチャットまたはCLIセッションを開始してください。

## 単体スキルとしてインストール

Codexで `$skill-installer` を呼び出し、次のように依頼します。

```text
Install decision-intelligence-ja from NaokiOouchi/ouchi-agent-skills,
path plugins/decision-intelligence-ja/skills/decision-intelligence-ja
```

## 使い方

明示的に呼び出す場合:

```text
$decision-intelligence-ja
今後どの事業に注力するかを、事実と仮説と自分の希望に分けて考えたい。
```

スキルの説明に一致する相談では、Codexが暗黙的に選択することもあります。

## リポジトリ構成

```text
.
├── .agents/plugins/marketplace.json
└── plugins/
    └── decision-intelligence-ja/
        ├── .codex-plugin/plugin.json
        └── skills/
            └── decision-intelligence-ja/
                ├── SKILL.md
                ├── agents/openai.yaml
                └── references/
```

## 出典と独立性

このスキルは、公開されている意思決定・AI活用の方法論を参考にしつつ、個人でも使用できる独自のワークフローとして再構成しています。

BCG、Deloitte、Bain & Company、McKinsey & Companyその他の組織が、本スキルを提供、承認、推奨しているものではありません。公開記事の文章や図表は転載していません。詳細な出典はスキル内の `references/public-methods.md` を参照してください。

## 注意事項

- 個人で使用しながら改善しているスキルであり、動作や後方互換性を保証しません。
- 医療、法務、投資、安全などの高リスクな判断では、適切な専門家へ確認してください。
- 本スキルの出力は、利用者本人の最終判断を代替するものではありません。
- IssueやPull Requestは歓迎しますが、対応期限や個別サポートは保証しません。

## License

[MIT](LICENSE)

# Ouchi Agent Skills

NaokiOouchiが実際の仕事や生活で使用し、改善しているAgent Skillsの公開リポジトリです。

現在は、意思決定支援の `decision-intelligence-ja` と、目標から必要条件を逆算する `reverse-work-design` を収録しています。今後も、由来と使用実績を確認できたスキルだけを追加します。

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

分類: `Original synthesis`

### reverse-work-design

目標の直前に必要な状態から逆向きにたどり、隠れた前提と現在のボトルネックを明らかにして、実行可能なタスクへ変換するスキルです。

主な機能:

- 目標、対象者、成功指標、期限、制約を明確化
- 最後の意思決定・契約・導入など、成功直前のイベントを特定
- 動機、信用、証拠、接点、提供能力を逆算
- 逆算を止めて実行へ移る条件を設定
- 最初のボトルネックを優先
- 成果物、受け入れ条件、検証方法、依存関係、最初の一手までタスク化

分類: `Original`

## Codexプラグインとしてインストール

マーケットプレイスを追加します。

```bash
codex plugin marketplace add NaokiOouchi/ouchi-agent-skills
```

続いて、Codexのプラグイン画面から使用するスキルをインストールします。CLIでは次のコマンドも使用できます。

```bash
codex plugin add decision-intelligence-ja@ouchi-agent-skills
codex plugin add reverse-work-design@ouchi-agent-skills
```

インストール後、新しいチャットまたはCLIセッションを開始してください。

## 単体スキルとしてインストール

Codexで `$skill-installer` を呼び出し、次のように依頼します。

```text
Install decision-intelligence-ja from NaokiOouchi/ouchi-agent-skills,
path plugins/decision-intelligence-ja/skills/decision-intelligence-ja
```

または:

```text
Install reverse-work-design from NaokiOouchi/ouchi-agent-skills,
path plugins/reverse-work-design/skills/reverse-work-design
```

## 使い方

明示的に呼び出す場合:

```text
$decision-intelligence-ja
今後どの事業に注力するかを、事実と仮説と自分の希望に分けて考えたい。
```

```text
$reverse-work-design
この目標から逆算して、必要条件、現在のボトルネック、最初の実行タスクを出して。
```

スキルの説明に一致する相談では、Codexが暗黙的に選択することもあります。

## リポジトリ構成

```text
.
├── .agents/plugins/marketplace.json
└── plugins/
    ├── decision-intelligence-ja/
    │   ├── .codex-plugin/plugin.json
    │   └── skills/decision-intelligence-ja/
    └── reverse-work-design/
        ├── .codex-plugin/plugin.json
        └── skills/reverse-work-design/
```

## 出典と独立性

スキルごとに `Original`、`Original synthesis`、`Adapter / Wrapper`、`Third-party` の分類を行います。分類基準と現在の監査結果は [PROVENANCE.md](PROVENANCE.md) を参照してください。

`decision-intelligence-ja` は、BCG、Deloitte、Bain & Company、McKinsey & Companyその他の組織が提供、承認、推奨しているものではありません。公開記事の文章や図表は転載していません。詳細な出典はスキル内の `references/public-methods.md` を参照してください。

## 注意事項

- 個人で使用しながら改善しているスキルであり、動作や後方互換性を保証しません。
- 医療、法務、投資、安全などの高リスクな判断では、適切な専門家へ確認してください。
- 本スキルの出力は、利用者本人の最終判断を代替するものではありません。
- IssueやPull Requestは歓迎しますが、対応期限や個別サポートは保証しません。

## License

[MIT](LICENSE)

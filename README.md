# template.utils

汎用プロジェクト向けのテンプレートリポジトリ。`mise` によるツール・タスク管理、GitHub テンプレート、および APM（Agent Package Manager）による AI エージェント設定の土台を含む。

## 構成

- `AGENTS.md` / `.claude/CLAUDE.md` — プロジェクト共通のエージェント向け指示
- `apm.yml` / `.apm/` — APM 設定（対応ターゲット・MCP・スキル管理）
- `mise.toml` — 開発ツールとタスク定義
- `.github/` — Issue / PR テンプレート、CI ワークフロー、Dependabot 設定
- `.vscode/` / `.editorconfig` — エディタ設定
- `docs/` — ドキュメント置き場
- `src/` — ソースコード置き場

## クイックスタート

1. GitHub の「Use this template」から新規リポジトリを作成し、クローンする

   ```bash
   git clone <repo-url> <project-name>
   cd <project-name>
   ```

2. ツールとエージェント設定をセットアップする

   ```bash
   mise trust
   mise install
   apm install
   ```

3. AI エージェントで `/bootstrap` を実行し、プロジェクト情報・`apm.yml`・`mise.toml`・`README.md`・GitHub 設定を初期化する

## コマンド

利用可能なタスクは [mise.toml](mise.toml) を参照（`mise tasks` でも一覧表示可能）。

```bash
mise run format
mise run lint
```

## ライセンス

[LICENSE](LICENSE) を参照。

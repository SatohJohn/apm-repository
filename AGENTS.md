# AGENTS.md

## Project Overview

APM (Agent Package Manager) で管理される AI エージェント設定リポジトリ。
`apm.yml` を通じてエージェントの依存パッケージ、スキル、プロンプト、MCP サーバーなどを宣言的に管理する。

## Setup Commands

```bash
# APM CLI のインストール (macOS/Linux)
curl -sSL https://aka.ms/apm-unix | sh

# 依存パッケージのインストール
apm install
```

## Project Structure

```
apm.yml          # パッケージマニフェスト (依存関係・メタデータ)
apm.lock.yaml    # ロックファイル (自動生成、コミット対象)
apm_modules/     # インストール済みパッケージ (gitignore 対象)
.github/         # GitHub Copilot 向け設定 (apm install で生成)
.claude/         # Claude 向け設定 (apm install で生成)
.cursor/         # Cursor 向け設定 (apm install で生成)
```

## Development Workflow

1. `apm.yml` に依存パッケージを追加する
2. `apm install` を実行してパッケージをインストール・デプロイする
3. `apm.yml` と `apm.lock.yaml`、生成された設定ファイルをコミットする
4. `apm_modules/` はコミットしない

## Code Style

- 設定ファイルは YAML 形式
- インデントはスペース 2 つ

## Security

- `apm install` 実行時にパッケージの Unicode 改ざんスキャンが自動実行される
- `apm audit` で信頼チェーンのレポートを確認できる
- 信頼できないパッケージを追加する前に必ず `apm audit` を実行すること

## Dependencies

パッケージの追加:

```bash
apm install <owner>/<package>#<version>
```

`apm.yml` の `dependencies` セクションで APM パッケージと MCP サーバーを管理する。

# Github Copilot カスタムファイルテンプレート作成

このディレクトリはテンプレートを一元管理し、新規プロジェクト時に再利用できるように準備します。

以下にGithub Copilotのカスタムファイル各種のテンプレート作成手順を示す。

## カスタム指示ファイルテンプレート作成

このセクションは、GitHub Copilotで利用するカスタム指示ファイルの作成と利用方法を示します。

### テンプレート作成、利用手順

1. `instructions/` に新しい `*.instructions.md` ファイルを作成します。
2. 後述する[カスタム指示ファイルテンプレート作成の基本ルール](#カスタム指示ファイルテンプレート作成の基本ルール)や[テンプレートの書き方](#テンプレートの書き方)を参考にカスタム指示ファイルの内容を記述します。
3. 既存/新規プロジェクトに作成したテンプレートをコピペして配置します。
   - `.github/copilot-instructions.md`として利用する場合はフロントマターを削除し、テンプレートの内容のみコピペしてください。
   - `.github/instructions/*.instructions.md`として利用する場合はテンプレートファイルをそのままコピーしてください。必要に応じてファイル名を変更しても大丈夫です。
4. 実際に利用し、改善点があった際には修正しテンプレートはメンテナンスを行うこと。

### カスタム指示ファイルテンプレート作成の基本ルール
- ファイル名: `<purpose>.instructions.md` のように目的が分かる名前にします。
- 保存場所: このディレクトリ直下の `instructions/` に配置します。
- 適用範囲: `applyTo` にGlob構文で対象ファイルを指定します。
- 指示内容: Copilotに守らせたいルール、レビュー観点、出力形式を具体的に記載します。

### カスタム指示ファイルの書き方

詳細は公式のドキュメント [Creating path-specific custom instructions (GitHub Docs)](https://docs.github.com/ja/copilot/how-tos/copilot-on-github/customize-copilot/add-custom-instructions/add-repository-instructions?tool=vscode#creating-path-specific-custom-instructions) を確認してください

以下を参考に、プロジェクトの構成や適用範囲に合わせてカスタム指示ファイルを作成してください。

```yml
---
applyTo: "**/*.ts,**/*.tsx"     # 【必須】適用するファイルをGlob構文で指定（例: 所有する主要言語の拡張子など）
# excludeAgent: "code-review"   # 【任意】特定の機能（"code-review" または "cloud-agent"）で読み込ませない場合にコメントアウトを解除
---

# GitHub Copilot Custom Instructions for [プロジェクト名/機能名]
<!-- Instructionsファイルのタイトル、用途などわかるような記載をする -->

Copilotにふるまってほしい動作や指示文を記載する
```

## エージェントファイルテンプレート作成

このセクションは、Github Copilotで利用するエージェント（agents）ファイルのテンプレート置き場です。

### テンプレート作成、利用手順

1. `agents/` に新しい `*.agent.md` ファイルを作成します。
2. 後述する[テンプレート作成の基本ルール](#エージェントテンプレート作成の基本ルール)や[テンプレートの書き方](#エージェントテンプレートの書き方)を参考にAgentsファイルの内容を記述します。
3. 既存/新規プロジェクトに作成したテンプレートをコピペして配置します。
   - `.github/agents/*.agent.md`として利用する場合はテンプレートファイルをそのままコピーしてください。必要に応じてファイル名を変更しても大丈夫です。
   - `.github/agents/`以外の場所にテンプレートを配置している場合も、利用時は`.github/agents/`配下へコピーしてください。
4. Copilot Chatからエージェント選択メニューを開き、作成したエージェントが選択できることを確認します。
5. 実際に利用し、改善点があった際には修正しテンプレートはメンテナンスを行うこと。

### エージェントテンプレート作成の基本ルール
- ファイル名: `<purpose>.agent.md` のように目的が分かる名前にします。
- 保存場所: このディレクトリ直下の `agents/` に配置します。
- エージェント名とファイル名は原則として一致させます。
- エージェントの役割、対象範囲、実行手順、禁止事項を明確に記載します。

### エージェントテンプレートの書き方

詳細は公式ドキュメント [Copilot cloud agent用のカスタム エージェントの作成](https://docs.github.com/ja/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/create-custom-agents) を確認してください。

以下の記述欄をコピーし、プロジェクトの構成に合わせて書き換えてください。

```yml
---
name: [エージェント名]                         # 【必須】エージェント選択メニューに表示される名前
description: [エージェントの目的と役割]       # 【必須】エージェントが何をするかを簡潔に記載
argument-hint: [ユーザーへの入力例]           # 【任意】チャット欄に表示する入力ヒント
tools: ['read', 'search', 'edit', 'todo']    # 【任意】エージェントが利用できるツール
user-invocable: true                         # 【任意】trueの場合、ユーザーがエージェント選択メニューから呼び出せる
---
```

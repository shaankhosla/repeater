# repeater

<p align="center">
  <a href="https://github.com/shaankhosla/repeater/actions/workflows/ci.yaml">
    <img alt="CI Status" src="https://img.shields.io/github/actions/workflow/status/shaankhosla/repeater/ci.yaml?branch=main&label=CI&logo=github" />
  </a>
  <a href="https://shaankhosla.github.io/repeater/">
    <img alt="Documentation" src="https://img.shields.io/badge/docs-GitHub%20Pages-blue?logo=github" />
  </a>
  <a href="https://github.com/shaankhosla/repeater/releases">
    <img alt="Latest Release" src="https://img.shields.io/github/v/release/shaankhosla/repeater?display_name=tag&sort=semver&logo=github" />
  </a>
  <a href="LICENSE">
    <img alt="License" src="https://img.shields.io/github/license/shaankhosla/repeater?color=informational" />
  </a>
</p>

`repeater` は、[間隔反復](https://en.wikipedia.org/wiki/Spaced_repetition)を使って記憶の定着を高める、コマンドラインのフラッシュカードプログラムです。ターミナルで動く、軽量でテキストベースの Anki のようなものです。デッキは Markdown で保持され、進捗は SQLite で追跡され、復習は最先端のアルゴリズムで90%の想起率を目標とする Free Spaced Repetition Scheduler（FSRS）によってスケジュールされます。


> *「試してみたけど、これはすごい！ ノートを取るのと同じファイル（たとえば授業中）を、そのままフラッシュカードのソースファイルとして使えるのが本当に画期的。ミニマルなところも気に入っています。」*  
> — Reddit ユーザー

<img src="check_example.png" alt="Checking card progress" />

> [!NOTE]
> インストールガイドを含むメインドキュメントは、[https://shaankhosla.github.io/repeater/](https://shaankhosla.github.io/repeater/) で公開されています。

## Anki とはどう違うのですか？

[Anki](https://apps.ankiweb.net) は、成熟した GUI、モバイルアプリ、豊富なプラグインエコシステムを備えた、強力で柔軟な間隔反復システムです。高度にカスタマイズできる学習システムが欲しいなら、Anki は優れた選択肢です。

`repeater` は異なるアプローチを取ります。アクティブリコールの素材を別のアプリケーションへ移すよう求めるのではなく、ノートそのものを信頼できる唯一の情報源とします。フラッシュカードは通常のノートと並んでプレーンな Markdown ファイルの中に直接置かれ、自動的に検出されます。カードエディタも、同期レイヤーも、管理しなければならない独立した「コレクション」もありません。

実際には、これは柔軟性が下がる代わりに、摩擦がはるかに小さくなることを意味します。カードはノートと同じ方法、同じツールで編集でき、エクスポートや移行をしなくても素材を簡単に確認、バージョン管理、リファクタリングできます。目標は、機能の深さよりもミニマリズム、ターミナル、プレーンなファイルを好む人に向けて、よりシンプルでテキストファーストなワークフローを提供することです。

## 特徴

- **Markdown ファーストのデッキ**：基本的な Q/A カードとクローズ（穴埋め）カードを、ノートと並べてプレーンな `.md` に書けます。
- **メディア対応**：リンクされた画像・音声・動画を開けます。
- **Anki インポート**：既存の Anki デッキ `.apkg` を Markdown にインポートできます。
- **安定したカード ID**：「意味のみ」のハッシュにより、書式の微調整で進捗がリセットされません。
- **オプションの LLM ヘルパー**：OpenAI のキーを一度追加すれば、不足しているクローズの括弧を自動で提案し、オプションで基本的な質問を言い換えます（[ドキュメント](https://shaankhosla.github.io/repeater/llm-usage.html) を参照）。
- **Apple Notes 連携** *(ベータ)*：Apple Notes に直接書いたカードをドリルできます。ファイルのエクスポートは不要です。macOS のみ。`drill` または `check` に `--apple-notes` を渡します（[ドキュメント](https://shaankhosla.github.io/repeater/commands.html) を参照）。


## クイックスタート

1. Markdown でデッキを作成します（`cards/neuro.md`）：

   ```markdown
   You can put your normal notes here, `repeater` will ignore them.
   Once a "Q:,A:,C:" block is detected, it will automatically
   turn it into a card.

   Q: What does a synaptic vesicle store?
   A: Neurotransmitters awaiting release.

   ---
   Use a separator to mark the end of a card^
   Then feel free to go back to adding regular notes.

   C: Speech is [produced] in [Broca's] area.
   ```


2. カードをインデックスして、セッションを開始します：

   ```
   repeater drill cards
   ```

3. ハイライトを試してみましょう：

   - オプションの LLM ヘルパー：自動クローズ＋言い換え（`repeater llm --set` を実行したあと、`repeater drill cards --rephrase`）
   - Anki インポート：`.apkg → Markdown`（`repeater import deck.apkg cards/anki`）


以上です！ `repeater` が自動的に進捗を追跡し、復習をスケジュールします。

### 応用：エージェント型 CLI と組み合わせる

デッキはプレーンな Markdown なので、[Claude Code](https://claude.com/claude-code) や [Codex](https://github.com/openai/codex) のようなエージェント型 CLI とは自然に相性が合います。試してほしいワークフローは2つあります：

- **ノートからカードを作る** — *「`notes/` 内のすべてのファイルを読み、重要な事実について `Q:/A:/C:` ブロックをその場に追加して。」*
- **トピックからカードを作る** — *「クレブス回路について調べて、`Q:/A:/C:` 構文を使って `cards/krebs.md` に学習デッキを書いて。」*


## インストール

### インストールスクリプト（Linux & macOS）- 推奨

```
curl --proto '=https' --tlsv1.2 -LsSf https://github.com/shaankhosla/repeater/releases/latest/download/repeater-installer.sh | sh
```

### Homebrew (macOS)

```
brew install shaankhosla/tap/repeater
```

### Windows (PowerShell)

```
irm https://github.com/shaankhosla/repeater/releases/latest/download/repeater-installer.ps1 | iex
```

### npm 

```
npm install @shaankhosla/repeater
```

## Star History

[![Star History Chart](https://star-history.dera.page/svg?repos=shaankhosla/repeater&type=date&legend=top-left)](https://star-history.dera.page/#shaankhosla/repeater&type=date&legend=top-left)

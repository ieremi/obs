---
tags:
  - Obsidian
  - AI
---
# Grimoire

**Grimoire**は、CodexやClaude CodeなどのCLIエージェントをObsidianの中から使うためのコミュニティプラグイン。チャットでノートやフォルダーを参照し、エージェントに検索や編集を依頼できる。デスクトップ版Obsidian用で、モバイル版はない。[Grimoire公式リポジトリ](https://github.com/sandsaber/Grimoire)

## 導入

1. Obsidianの「設定」→「コミュニティプラグイン」→「閲覧」で **Grimoire** を検索してインストールし、有効にする。
2. リボンまたはコマンドパレットからGrimoireを開く。
3. 使いたいCLIを別途インストールし、端末で認証する。Grimoireの「Providers」で利用するものを有効にする。Codexは初回から有効。

Grimoire自体は各CLIのアカウント、モデルの利用権、利用制限に代わるものではない。[[Obsidian から AI を使う]]も参照。

## Antigravity CLIを使う

[[Obsidian から AI を使う#Ubuntu に agy を入れる|agyをインストール]]してログインし、Grimoireの設定でAntigravityを有効にする。`agy` はPATHから自動検出され、見つからない場合はプロバイダー設定でCLIのパスを指定できる。

公式READMEによると、対応する `agy` ではACPを使って会話を続けられ、許可要求をチャットに表示できる。古いCLIではprintモードに切り替わり、自動承認が必要になる。使える機能はCLIとGrimoireのバージョンによって異なる。[Antigravity CLIの設定](https://github.com/sandsaber/Grimoire#antigravity-cli)

## データと権限

Grimoireの設定やセッション情報は、ボールト内の `.grimoire/` に保存される。公式READMEでは、Grimoire独自のサーバーへの送信やテレメトリーはないと説明している。一方、選択したプロバイダーのCLIには指示や必要なノートなどが渡り、外部サービスに送信される場合がある。

エージェントによるファイル編集やコマンド実行の範囲は、プロバイダーと作業モードによって異なる。利用前に権限を確認し、変更の前にGitで保存しておくと戻しやすい。

## 「Record id must be a constrained identifier.」で起動しない

### 起きたこと（2026-11-27）

Codex（GPT-6-Sol）を選んで何を送っても、`Error: Execution startup failed: Record id must be a constrained identifier.` と返り、エージェントが起動しなかった。

### 原因（確定）

`.grimoire/control/execution-sessions/` に、iCloud が競合のときに作る複製 `es-f7d2a8fb7ffb4803b49815014bab7268 2.json` があった。

- Grimoire 2.0.15 の `main.js` は、記録の ID を正規表現 `^[A-Za-z0-9][A-Za-z0-9._:-]{0,127}$` で確かめ、合わないと上のエラーを出す。ファイル名から取った ID に空白を含む「` 2`」が付いたため、この確認で止まった（この Mac の `main.js` で確認）。
- 複製は 2026-11-26 15:39 にでき、中身は元のファイルより古い版（revision 1885、元は 9235）だった。保管庫を iCloud に戻した直後で、iCloud の同期が古い版と新しい版をぶつけたものと考えられる。

### 対処（実施済み）

複製を保管庫の外の `~/vaults-backup/grimoire-conflict-20261127/` へ移した。消してはいない。ほかに「` 2`」の付いたファイルは保管庫になかった。Grimoire で送り直して、起動するか確かめる。

### 再発（2026-11-29）と根本的な対処

2026-11-29 に同じエラーがまた出た。今度は次の 2 つの複製ができていた。どちらも元のファイルより古い版だった。

- `.grimoire/sessions/conv-1795758358377-e44o2z58v.meta 2.json`（2026-11-28 12:52 にできた）。
- `.grimoire/control/execution-runs/run-01df8c27c64e4250a1aa24a7fa1c3265 2.json`（2026-11-28 12:59 にできた）。

11-27 の時点では「この Mac だけで使うなら競合は起きにくい」と考えたが、これは誤りだった。Grimoire は `.grimoire/` のファイルを、別名で書いてから名前を変える方法（`adapter.write` と `adapter.rename`）で頻繁に書きかえる。そのため、端末が 1 台でも iCloud の同期とぶつかり、複製ができる。複製の名前に空白が入ると、上のエラーで止まる。

Grimoire 2.0.15 では、データの置き場所が `.grimoire` に固定されていて、設定では変えられない（`main.js` の `yr=".grimoire"` で確認）。そこで、次のように実施した（確定）。

1. Obsidian を終了し、2 つの複製を `~/vaults-backup/grimoire-conflict-20261127/` へ移した。
2. `.grimoire/` の本体を、iCloud の外の `~/Library/Application Support/grimoire-obs` へ移した。
3. 保管庫には、そこを指すシンボリックリンク `.grimoire` だけを置いた。iCloud が同期するのはこのリンクだけになり、Grimoire が書きこむファイルは同期されない。
4. `.gitignore` の `.grimoire/` を `.grimoire` に直した（末尾の `/` はディレクトリにしか合わず、シンボリックリンクには効かないため）。

Grimoire の会話の記録は、この Mac の外には同期されなくなった。デスクトップ版だけのプラグインなので、困ることはない。

Grimoire の更新や再インストールで `.grimoire` が普通のフォルダーとして作り直されると、また iCloud で同期されるようになる。同じエラーが出たら、まずリンクが残っているかと、空白の入ったファイル名がないかを確かめる。

```sh
ls -la .grimoire
find -L .grimoire -name '* *'
```

iCloud の競合については [[Obsidian で Git を使う#iCloud で同期し、Git は履歴保存にする（現在の構成）]] も参照。

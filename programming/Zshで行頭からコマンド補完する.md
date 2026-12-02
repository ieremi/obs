---
aliases:
  - zshの行頭Tab補完
  - zshで空行からコマンド補完
確認日: 2026-12-02
---
# Zsh で行頭からコマンド補完する

**コマンド名を少し入力してから Tab** なら、通常の Zsh 補完でよい。**何も入力していない行頭で Tab を押し、コマンド候補を出したい**なら、`~/.zshrc` に次を追加する。

```zsh
autoload -Uz compinit
compinit
zstyle ':completion:*' insert-tab false
```

設定を反映するには新しい Zsh を起動する。すでに `compinit` を実行している設定なら、最後の `zstyle` 行だけでよい。Zsh の標準の `insert-tab` 動作は、カーソルより左に非空白文字がないと補完の代わりにタブ文字を挿入するもの。`false` にすると、その位置でも補完を試す。[Zsh 公式マニュアル「Completion System: `insert-tab`」](https://zsh.sourceforge.io/Doc/Release/Completion-System.html#Standard-Styles)

空のプロンプトでは候補が非常に多くなり、`do you wish to see all ... possibilities?` と確認されることがある。これは正常である。探すコマンドの先頭数文字（例：`gi`）を入力して Tab を押すほうが実用的。2026年12月2日、Zsh 5.9 で上記の設定後、空行の Tab が候補一覧の確認を出すことを実機確認した。

Tab が反応しない場合は `bindkey '^I'` で Tab の割当てを調べる。標準的な `expand-or-complete` 以外のウィジェットに変更されている場合は、その設定や補完プラグインも確認する。なお、この設定は**空行の Tab をコマンド補完に回す**ため、Tab 文字を入力したい場合には挙動が変わる。[Zsh ユーザーメーリングリスト「Menu completion on empty line」](https://www.zsh.org/mla/users/2016/msg00950.html)、[Zsh 公式マニュアル「Zsh Line Editor」](https://zsh.sourceforge.io/Doc/Release/Zsh-Line-Editor.html)

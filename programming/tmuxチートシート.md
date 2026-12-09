---
aliases:
  - tmux チートシート
  - tmux 操作早見表
確認日: 2026-12-09
---
# tmux チートシート

**tmux** は、１つの端末内で複数の作業を管理するためのターミナル・マルチプレクサ。構造は **セッション → ウィンドウ → ペイン**。端末や SSH 接続から切り離しても、セッション内のプログラムは動き続け、あとで再接続できる。[公式 Getting Started](https://github.com/tmux/tmux/wiki/Getting-Started)

以下は**標準のキーバインド**。`P` は `Ctrl+b` を押して離したあと、次のキーを押すことを表す（同時押しではない）。設定でプレフィックスを変えている場合は読み替える。[公式 Getting Started：コマンドとキーバインド](https://github.com/tmux/tmux/wiki/Getting-Started#commands-and-flags)

## まず使うコマンド（シェルで実行）

| したいこと | コマンド |
| --- | --- |
| 新しいセッションを作る | `tmux new -s work` |
| セッションを一覧表示 | `tmux ls` |
| 名前を指定して再接続 | `tmux attach -t work` |
| セッションを終了 | `tmux kill-session -t work` |
| 設定を読み直す | `tmux source-file ~/.tmux.conf` |

セッションを**切り離す**ときは tmux 内で `P d`。これは終了ではない。セッションを終了させる操作は、その中のプロセスも停止させるため区別する。[公式 Getting Started：セッションの作成・再接続・終了](https://github.com/tmux/tmux/wiki/Getting-Started#creating-sessions)

## セッション・ウィンドウ

| 操作 | キー |
| --- | --- |
| セッションから切り離す | `P d` |
| セッション名を変える | `P $` |
| 新しいウィンドウ | `P c` |
| 次／前のウィンドウ | `P n` ／ `P p` |
| 直前のウィンドウに戻る | `P l` |
| 番号でウィンドウを選ぶ | `P 0` ～ `P 9` |
| ウィンドウ一覧から選ぶ | `P w` |
| ウィンドウ名を変える | `P ,` |
| 現在のウィンドウを閉じる | `P &`（確認あり） |

[公式 Getting Started：ウィンドウの操作](https://github.com/tmux/tmux/wiki/Getting-Started#changing-the-current-window)

## ペイン（画面分割）

| 操作 | キー |
| --- | --- |
| 左右に分割 | `P %` |
| 上下に分割 | `P "` |
| 隣のペインへ移動 | `P ←` ／ `P →` ／ `P ↑` ／ `P ↓` |
| 次のペインへ移動 | `P o` |
| ペイン番号を表示し、数字で選択 | `P q`、続けて数字 |
| １ペインだけ一時拡大／元に戻す | `P z` |
| 配置を切り替える | `P Space` |
| 現在のペインを閉じる | `P x`（確認あり） |

「左右に分割」は２列、「上下に分割」は２段になることを指す。[公式 Getting Started：分割とペイン操作](https://github.com/tmux/tmux/wiki/Getting-Started#splitting-the-window)

## 履歴の閲覧・コピー

| 操作 | キー |
| --- | --- |
| コピーモードに入る（履歴をスクロール） | `P [` |
| コピーモードを抜ける | `q` |
| tmux 内のコピー内容を貼り付ける | `P ]` |

コピーモードの選択・コピーはキー設定で異なる。**vi モード**では `Space` で選択開始、`Enter` でコピーして終了。標準の **emacs モード**では `Ctrl+Space` で選択開始、`Alt+w` でコピーして終了。コピー先はまず **tmux のペーストバッファ**であり、OS のクリップボードとの連携は別途設定が必要。[公式 Getting Started：Copy and paste](https://github.com/tmux/tmux/wiki/Getting-Started#copy-and-paste)、[同：copy mode key bindings](https://github.com/tmux/tmux/wiki/Getting-Started#copy-mode-key-bindings)

## 困ったとき

| 操作 | 方法 |
| --- | --- |
| tmux のコマンドを直接入力 | `P :` のあとにコマンド（例：`rename-session work`） |
| 標準キーのヘルプ | `P ?` |
| 現在のプレフィックス用キー一覧 | `tmux list-keys -T prefix -N` |
| マウス操作を一時的に有効化 | `P :` → `set -g mouse on` |

`~/.tmux.conf` はサーバー起動時に読み込まれる。実行中の tmux に設定変更を反映させるには `tmux source-file ~/.tmux.conf` を使う。[公式 Getting Started：設定ファイル・キー一覧](https://github.com/tmux/tmux/wiki/Getting-Started#configuring-tmux)

*確認日：2026年12月９日。既定のキーバインドは設定や tmux のバージョンによって変わり得るため、実環境では `tmux list-keys` で確認する。*

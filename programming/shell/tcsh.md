---
aliases:
  - C shell
  - csh
  - tcshがすたれた理由
確認日: 2026-12-02
---
# tcsh

**tcsh は消滅したわけではないが、新しく書くシェルスクリプトや初期設定の対話用シェルとしては主流から退いた。** 主因は「性能が低い」ことではなく、**C shell 系の独自構文が標準的な `sh` のスクリプトと互換でないこと**、そしてかつての対話操作上の優位が他のシェルにも備わったことにある。tcsh は現在も配布・利用できる。[tcsh 公式サイト](https://www.tcsh.org/)、[FreeBSD「Linux 利用者向けガイド」](https://download.freebsd.org/doc/en/articles/linux-users/linux-users_en.pdf)、[FreeBSD 14.0 リリースノート](https://www.freebsd.org/releases/14.0R/relnotes/)

## なぜ選ばれにくくなったか

1. **スクリプトの標準が `sh` 系になった。** POSIX の Shell Command Language は `sh` の構文を定める。`tcsh` は C shell 由来の別の構文を使うため、**tcsh 用スクリプトを `sh` 用としてそのまま再利用できない**。環境変数の設定だけでも `tcsh` は `setenv NAME value`、`sh` は `NAME=value; export NAME` と異なる。システム管理・配布用のスクリプトを複数の環境で使うには `sh` 系で書くほうが再利用しやすい。なお、ログインシェルが tcsh でも、`#!/bin/sh` を指定した別のスクリプトは通常どおり起動できる。[The Open Group, *Shell Command Language*（POSIX.1-2024）](https://pubs.opengroup.org/onlinepubs/9799919799/utilities/V3_chap02.html)、[FreeBSD Handbook「Shells」](https://docs-archive.freebsd.org/doc/5.1-RELEASE/usr/share/doc/handbook/shells.html)
2. **C shell 系は複雑なプログラムに向かないと批判された。** Tom Christiansen の1996年の論考は、特にファイル記述子の操作・リダイレクトや制御構造など、`csh` でスクリプトを書く際の制約を具体例で示した。これは元の `csh` への批判であり、**後継の tcsh に同じ不具合がすべて残っているという意味ではない**。ただし tcsh は C shell 互換を保つ設計なので、`sh` とは別のスクリプト言語を選ぶ負担は残る。[Tom Christiansen, “Csh Programming Considered Harmful”（1996年）](https://www.faqs.org/faqs/unix-faq/shell/csh-whynot/)、[FreeBSD `tcsh(1)` マニュアル](https://man.freebsd.org/cgi/man.cgi?query=tcsh&sektion=1)
3. **対話操作の独自の強みが小さくなった。** tcsh は履歴、行編集、補完などを備えた対話用シェルとして魅力があった。一方、現在は `sh` 系にも対話機能を持つ実装があり、macOS の標準ログインシェルは `zsh`。FreeBSD も14.0で root の標準シェルを `sh` に変更し、その対話機能の改善を理由として挙げている。これらから、**対話用に tcsh を選ぶ必然性は以前より弱まった**といえる。[FreeBSD `tcsh(1)` マニュアル](https://man.freebsd.org/cgi/man.cgi?query=tcsh&sektion=1)、[Apple「Mac のターミナルでデフォルトのシェルを変更する」](https://support.apple.com/guide/terminal/change-the-default-shell-trml113/mac)、[FreeBSD 14.0 リリースノート](https://www.freebsd.org/releases/14.0R/relnotes/)

## 「すたれた」の範囲

**新規の汎用スクリプトの選択肢として不利**という意味であり、tcsh が使用不能・開発終了という意味ではない。FreeBSD の現行資料は、13以前では root の標準シェルが tcsh、14以降では `sh` と説明している。既存の `.tcshrc` や tcsh 用スクリプト、tcsh の操作感を好む利用者には、引き続き使う理由がある。対話用のシェルとスクリプトの実行シェルは別に選べるため、**ログインは tcsh、配布するスクリプトは `sh`** という使い分けも可能。[FreeBSD「Linux 利用者向けガイド」](https://download.freebsd.org/doc/en/articles/linux-users/linux-users_en.pdf)、[tcsh 公式サイト](https://www.tcsh.org/)

*確認日：2026年12月2日。「主流から退いた」は標準構文や OS の初期設定の変化からの評価であり、利用者数の厳密な時系列統計を示すものではない。*

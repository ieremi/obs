---
aliases:
  - /binと/usr/bin
  - Linuxで同じコマンドが二つ見える理由
  - usr merge
  - merged /usr
確認日: 2026-12-02
---
# Linux の /bin と /usr/bin に同じコマンドがある場合

**名前が両方に見えても、手動で消してはいけない。** 多くの Linux では `/bin` 自体が `/usr/bin` へのシンボリックリンクで、`/bin/ls` と `/usr/bin/ls` は**同じ一つのファイルへの二つの経路**である。この構成を *merged `/usr`*（usr merge）という。Debian の現行方針でも `/bin` などを `/usr` 側への別名として扱う。[Debian Wiki「UsrMerge」](https://wiki.debian.org/UsrMerge)、[Debian Policy Manual「Files」](https://www.debian.org/doc/debian-policy/ch-files.html)

`/bin` が `/usr/bin` へのリンクなら、**`rm /bin/ls` は「余分なコピー」を消す操作ではなく、実体の `/usr/bin/ls` を消す操作**になる。コマンドが両方のパスから使えなくなり得る。`/bin` のリンク自体も消さない。`/bin/sh` のような従来の絶対パスを使うプログラム・スクリプトとの互換性のため、この別名が保たれている。[systemd「The Case for the /usr Merge」](https://wiki.freedesktop.org/Software/systemd/TheCaseForTheUsrMerge/)、[Debian Technical Committee「Merged /usr」](https://lists.debian.org/debian-devel-announce/2019/03/msg00001.html)

## 読み取り専用で見分ける

例として `ls` を調べる。**調べたいコマンド名に置き換える**。

```sh
ls -ld /bin /usr/bin
readlink -f /bin/ls /usr/bin/ls
stat -Lc '%d:%i %n' /bin/ls /usr/bin/ls
```

- `ls -ld /bin` に `bin -> usr/bin` のように出れば、ディレクトリがリンク。`readlink -f` で両方が同じパスになれば、リンクをたどった先も同じ。
- `stat` の **装置番号 `%d` と inode 番号 `%i` が同じ**なら、その二つのパスは同じファイルを指す（ハードリンクも含む）。`-L` はファイル自体がシンボリックリンクの場合も、その先を調べるために付ける。これらは GNU coreutils の例。[GNU Coreutils「stat」](https://www.gnu.org/software/coreutils/manual/html_node/stat-invocation.html)
- 番号が違えば別ファイルだが、**それでも削除してよいとはいえない**。古い非 merged `/usr` 構成、パッケージの配置、絶対パスに依存するプログラムなどを確認する必要がある。歴史的なファイル階層規格では `/bin` は基本コマンド、`/usr/bin` は一般のコマンドを置く場所とされていた。[Filesystem Hierarchy Standard 3.0「/bin」](https://refspecs.linuxfoundation.org/FHS_3.0/fhs/ch03s04.html)、[同「/usr/bin」](https://refspecs.linuxfoundation.org/FHS_3.0/fhs/ch04s04.html)

容量を空けたいなら、まず**どのパッケージがそのファイルを所有するか**を調べ、不要なソフトはパッケージマネージャーで削除する。Debian/Ubuntu では `dpkg -S /usr/bin/ls`、RPM 系では `rpm -qf /usr/bin/ls` が所有パッケージを調べる例。ただし `ls` のような基本コマンドを含むパッケージは削除しない。`dpkg -S` は merged `/usr` の別名パスでは見つからない場合があるので、実体側のパスでも調べる。[Debian Reference「Package management」](https://www.debian.org/doc/manuals/debian-reference/ch02)、[RPM「Query Mode」](https://ftp.rpm.org/max-rpm/s1-rpm-commands-query-mode.html)

*確認日：2026年12月2日。実際の構成はディストリビューションと版によって異なる。上のコマンドは観察用で、削除の許可を判定するものではない。*

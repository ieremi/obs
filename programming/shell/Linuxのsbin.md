---
aliases:
  - /sbin
  - /usr/sbin
  - sbin
確認日: 2026-12-02
---
# Linux の `/sbin` は何のためにあるか

**`/sbin` は、主にシステム管理用のコマンドを一般のコマンドと区別するための場所**である。従来のファイル階層規格（FHS）では、特に起動・復旧・修復に必要な管理用コマンドを `/sbin` に置き、それ以外の管理用コマンドを `/usr/sbin` に置く。たとえばファイルシステムを検査する `fsck` や、停止する `shutdown` が前者の例に挙がる。ただし、どのコマンドが実際にそこにあるかは環境による。[FHS「/sbin」](https://xdg.pages.freedesktop.org/xdg-specs/fhs/latest/sbin.html)、[FHS「/usr/sbin」](https://xdg.pages.freedesktop.org/xdg-specs/fhs/latest/usrSbin.html)

| 場所 | 従来の役割 |
| --- | --- |
| `/bin` | 一般ユーザーも使う、起動・復旧に必要な基本コマンド |
| `/sbin` | 起動・復旧に必要なシステム管理コマンド |
| `/usr/bin` | 一般のコマンド |
| `/usr/sbin` | 起動・復旧には必須でないシステム管理コマンド |

この区別には、**`/usr` が別のファイルシステムにあり、まだマウントされていなくても、ルートファイルシステム上の `/bin` と `/sbin` だけで起動・修復できるようにする**という意味があった。[FHS「The Root Filesystem」](https://xdg.pages.freedesktop.org/xdg-specs/fhs/latest/rootFilesystem.html)、[FHS「/sbin」](https://xdg.pages.freedesktop.org/xdg-specs/fhs/latest/sbin.html)

**`/sbin` は権限を制限する仕組みではない。** 「管理に使うコマンド」の分類であって、「root しか実行できない」という意味ではない。FHS 自体も、この区別はセキュリティ目的ではないと説明する。操作が許されるかは、実行者の権限や Linux capabilities などで判定される。[FHS「/sbin」](https://xdg.pages.freedesktop.org/xdg-specs/fhs/latest/sbin.html)、[Linux man-pages「capabilities(7)」](https://man7.org/linux/man-pages/man7/capabilities.7.html)

## 現在の Linux では

`/sbin` が独立した実体のディレクトリとは限らない。Debian の merged `/usr` 構成では `/sbin` は `/usr/sbin` へのシンボリックリンクである。一方、UAPI.9 の階層仕様は `/sbin` と `/usr/sbin` をともに `/usr/bin` への互換リンクとして扱う。したがって**リンク先はディストリビューションの設計次第**だが、従来の絶対パスを使うプログラムとの互換性を保つ役割がある。[Debian Policy Manual「Files」](https://www.debian.org/doc/debian-policy/ch-files.html)、[UAPI.9「Compatibility Symlinks」](https://uapi-group.org/specifications/specs/linux_file_system_hierarchy/)

自分の環境では次の読み取り専用コマンドで確認できる。

```sh
ls -ld /sbin /usr/sbin
readlink -f /sbin /usr/sbin
```

`/sbin` を不要と判断して削除しない。リンクでも、古いパスへの参照を成立させている。`/bin` と `/usr/bin` の関係や削除時の危険については [[programming/shell/Linuxのbinとusrbin]] を参照。

*確認日：2026年12月2日。配置とリンク先はディストリビューション・版によって異なる。*

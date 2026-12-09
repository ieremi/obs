---
aliases:
  - ddrescueでDVDを救出する
  - 傷ついたDVDの読み出し
  - DVDのイメージをddrescueで作る
確認日: 2026-12-09
---
# ddrescueでDVDを読み出す

**GNU ddrescue** は、読める領域を先にイメージファイルへ保存し、読み取りエラーの箇所を後で再試行できる。作業を中断・再開するために、**イメージと mapfile の両方**を残す。以下は自分が読み出す権利を持つ**データDVD／自作DVD**を想定した手順。GNU のマニュアルは光学メディアで `-b2048`、初回に `-n`、後で `-r1` の例を示している。[GNU ddrescue マニュアル「Copying CD-ROMs and DVDs」（Debian配布ソース）](https://sources.debian.org/src/gddrescue/1.30-1/doc/ddrescue.texi/#L3526)

## macOS

```sh
brew install ddrescue
diskutil list
```

`diskutil list` で **DVDドライブのディスク番号**を確認する。以下の `N` はその番号に置き換える。内蔵SSDや外付けHDDを選ばないこと。出力先はDVDとは別の、空き容量のあるディスクにする。[Homebrew「ddrescue」](https://formulae.brew.sh/formula/ddrescue.html)、[米国政府 Federal Agencies Digital Guidelines Initiative「Preserving Write-Once DVDs」](https://www.digitizationguidelines.gov/audio-visual/documents/Preserve_DVDs_BloodReport_20140901.pdf#page=42)

```sh
diskutil unmountDisk /dev/diskN
sudo ddrescue -b2048 -n /dev/rdiskN "$HOME/dvd-rescue.img" "$HOME/dvd-rescue.map"
sudo ddrescue -b2048 -r1 /dev/rdiskN "$HOME/dvd-rescue.img" "$HOME/dvd-rescue.map"
```

`/dev/rdiskN` の **`r` は raw（生のデバイス）**の略。同じディスク `N` を指す `/dev/diskN` はバッファ付きのブロックデバイス、`/dev/rdiskN` はバッファキャッシュを介さない文字デバイスで、別のディスクという意味ではない。だからアンマウントの指定が `/dev/diskN`、読み出し元が `/dev/rdiskN` でも番号 `N` は同じにする。なお `rdisk` を使うことと、ddrescue の `-d`（`O_DIRECT` を要求するオプション）は別の話。[macOS `hdiutil(1)` マニュアル「DEVICE SPECIAL FILES」](https://man.freebsd.org/cgi/man.cgi?apropos=0&manpath=macOS+26.7&query=hdiutil&sektion=1)、[GNU ddrescue マニュアル「--idirect」](https://sources.debian.org/src/gddrescue/1.30-1/doc/ddrescue.texi/#L2847)

１行目は取り出しではなくアンマウント。２行目で読める部分を先に回収し、３行目で残った部分を１回再試行する。**再開するときも同じイメージ・mapfile を指定する。** `-n` は時間のかかる scraping 段階を省略し、`-r1` は不良セクターの再試行回数を指定する。macOS では `-d`（`O_DIRECT`）を使わない例にしている。このオプションは対応しないOS・装置がある。[GNU ddrescue マニュアル「Optical media」「Invoking ddrescue」](https://sources.debian.org/src/gddrescue/1.30-1/doc/ddrescue.texi/#L3526)

### `unmountDisk` に時間がかかるとき

`unmountDisk` はDVDの中身を丸ごと読む処理ではない。macOS がボリュームを使っているアプリの終了や Disk Arbitration の承認を待っていることがある。DVD自体やドライブに読み取り障害があり、進行中の入出力が終わらない可能性もあるが、**遅さだけでは原因を特定できない**。強制アンマウントでも進行中の入出力が即座に終わるとは限らない。[macOS `diskutil(8)` マニュアル](https://man.freebsd.org/cgi/man.cgi?apropos=0&manpath=macOS+26.7&query=diskutil&sektion=8)、[Apple「vfs_unmountbyfsid」](https://developer.apple.com/documentation/kernel/1523503-vfs_unmountbyfsid)

1. **ディスク番号とマウント状態を確認する。** 別のターミナルで `diskutil list` と `mount` を実行し、対象がDVDの `/dev/diskN` で、どの `/Volumes/…` にマウントされているか確認する。`diskutil` 自体も応答しないなら、機器側の待ちを疑う。`N` を推測で入力しない。
2. **マウント中なら使用プロセスを調べる。** たとえばマウント先が `/Volumes/MY_DVD` なら `sudo lsof "/Volumes/MY_DVD"`。FinderのDVDウインドウ、再生・プレビュー・コピー中のアプリを閉じる。ターミナルの作業ディレクトリがDVD内なら `cd ~` で移動してから再試行する。`lsof` にマウントポイントを渡せば、そのファイルシステム上で開かれたファイルを調べられる。傷んだDVDに対して全ディレクトリを走査する `lsof +D` は避ける。[Apple「If you can’t eject a disk on Mac because an app is using it」](https://support.apple.com/en-ie/guide/mac-help/mh27076/27/mac/27)、[lsof公式FAQ「How do I ask lsof to search a file system?」](https://github.com/lsof-org/lsof/blob/master/docs/faq.md#problems-with-path-name-arguments)
3. **なお待ち続ける場合。** まず `Ctrl-C` で中断を試み、開いているアプリを終了して再試行する。入出力待ちの最中は中断もすぐには効かないことがある。`diskutil unmountDisk force /dev/diskN` は開いているファイルを無効化し得るため、対象が**読み取り専用のDVD**だと確認した場合の最後の手段とし、書き込み可能な外付けディスクには安易に使わない。これでも止まるなら、Macを再起動してから試すか、DVDドライブを変える。[macOS `diskutil(8)` マニュアル](https://man.freebsd.org/cgi/man.cgi?apropos=0&manpath=macOS+26.7&query=diskutil&sektion=8)、[Apple「If you can’t eject a disk on Mac, try these solutions」](https://support.apple.com/en-lb/guide/mac-help/mchlp1285/mac)

**補足：** `/dev/rdiskN` はマウント中でも読み取りアクセスできる場合がある。ただし他のアプリと同時にDVDを読むと競合し、書き込み可能な媒体では一貫したイメージにならないおそれがある。アンマウントできないときに試すなら、**読み取り専用DVDであることとディスク番号を確認し、他アプリのアクセスを止めてから**、上記の ddrescue コマンドを実行する。`eject` は媒体を取り出すので代用しない。[macOS `hdiutil(1)` マニュアル「DEVICE SPECIAL FILES」](https://man.freebsd.org/cgi/man.cgi?apropos=0&manpath=macOS+26.7&query=hdiutil&sektion=1)

## Linux の場合

DVDドライブを `lsblk` などで確認し、たとえば `/dev/sr0` なら次のように読み替える。**`/dev/sr0` は例であり、環境で確認する。**

```sh
lsblk -o NAME,TYPE,SIZE,MODEL,MOUNTPOINTS
sudo umount /dev/sr0  # マウントされている場合のみ
sudo ddrescue -b2048 -n /dev/sr0 "$HOME/dvd-rescue.img" "$HOME/dvd-rescue.map"
sudo ddrescue -b2048 -r1 /dev/sr0 "$HOME/dvd-rescue.img" "$HOME/dvd-rescue.map"
```

GNU の光学メディアの例では再試行時に `-d` を付ける。Linux でドライブが直接アクセスを受け付けるなら試せるが、対応しなければ付けずに実行する。[GNU ddrescue マニュアル「Optical media」「Direct disc access」](https://sources.debian.org/src/gddrescue/1.30-1/doc/ddrescue.texi/#L3526)

## 結果の確認と注意

```sh
ddrescuelog -t "$HOME/dvd-rescue.map"
ddrescuelog -D "$HOME/dvd-rescue.map"  # 全ブロック回収済みなら終了コード0
```

`bad-sector` や未試行領域が残れば**完全なコピーではない**。イメージを開けても、一部のファイルが壊れている可能性がある。傷みのあるDVDを長時間繰り返し読む前に、別のDVDドライブでも同じイメージ・mapfile へ追加回収を試す方法がある。**同じDVDに限る**。[GNU ddrescue マニュアル「Optical media」「ddrescuelog」](https://sources.debian.org/src/gddrescue/1.30-1/doc/ddrescue.texi/#L3526)

市販の**CSS暗号化DVD-Video**は別問題。ddrescue は読めたセクターのコピーを作るツールであり、CSSを復号しない。イメージを作れてもそのまま再生できるとは限らない。[VideoLAN「libdvdcss」開発者文書](https://videolan.videolan.me/libdvdcss/)

*確認日：2026年12月９日。*

---
aliases:
  - VPN
  - VPNのつかいかた
  - 仮想プライベートネットワークの使い方
tags:
  - ネットワーク
  - セキュリティ
---
# VPNの使い方

**VPN（Virtual Private Network）**は、手元の端末とVPNの接続先との間に暗号化された通信経路を作る仕組み。**VPNのスイッチを入れるだけでは使えず、接続先（勤務先・自宅・契約したVPN事業者）と、そこへ接続するためのアプリまたは設定情報が必要**である。[AppleのVPN設定案内](https://support.apple.com/ja-jp/guide/mac-help/mchlp2963/27/mac/27)、[MicrosoftのVPN設定案内](https://support.microsoft.com/ja-jp/windows/experience/connectivity-networking/connect-to-a-vpn-in-windows)

## まず目的を分ける

| やりたいこと | 接続先 | 注意点 |
| --- | --- | --- |
| 外出先から会社・学校の内部サービスを使う | 組織が指定するVPN | 指定されたアプリ、アカウント、認証方法を使う。勝手に別のVPNサービスを契約しても社内ネットワークには入れない。[Microsoft](https://support.microsoft.com/ja-jp/windows/experience/connectivity-networking/connect-to-a-vpn-in-windows) |
| 外出先から自宅のNAS・PCに接続する | 自宅側に設けたVPNの入口、または両端に設定したメッシュVPN | 自宅側にも設定が必要。接続後、NASなどの内部アドレスへアクセスできることを確認する。「自宅へ入る」経路と「すべてのインターネット通信を自宅経由にする」出口設定は別。[Tailscaleの経路の説明](https://tailscale.com/docs/features/subnet-routers) |
| 公衆Wi-Fiなどからの通信をVPN事業者経由にする | 契約したVPN事業者のサーバー | 通信経路の一部を守れるが、事業者へ信頼を移すことになる。匿名化やマルウェア対策の万能策ではない。[米FTC](https://search.ftc.gov/business-guidance/blog/2018/02/market-vpn-app) |

## VPNサービスの選び方

### 1. 契約する必要があるか

- **会社・学校の内部ネットワーク**：組織指定のVPNを使う。市販のVPNサービスでは代用できない。
- **自宅のNAS・PC**：自宅側にも接続口を設けるVPNまたはメッシュVPNを検討する。市販の「IPアドレスを変える」サービスを契約するだけでは、自宅の機器には接続できない。[Tailscaleの経路の説明](https://tailscale.com/docs/features/subnet-routers)
- **公衆Wi-Fiで安全にウェブを見るだけ**：まずHTTPS、OS・ブラウザーの更新、二要素認証を優先する。ウェブのHTTPSが普及した現在、**公衆Wi-Fiを使う全員に有料VPNが必須というわけではない**。接続先ドメインなどの通信メタデータをWi-Fi運営者やプロバイダーから隠したい場合は、信頼できるVPNが役立つことがある。ただし、その情報をVPN事業者へ預けることになる。[EFFの2026年ガイド](https://ssd.eff.org/module/vpn.html)、[米FTCの公衆Wi-Fi解説](https://consumer.ftc.gov/articles/are-public-wi-fi-networks-safe-what-you-need-know)
- **匿名化が目的**：VPNはIPアドレスを隠すことはあっても、ログイン、Cookie、端末の識別情報などによる追跡は防げない。用途を再考し、匿名性が必要なら別の手段も検討する。[EFF](https://ssd.eff.org/module/vpn.html)

### 2. 候補を比べる順番

| 優先 | 確認すること | 判断のしかた |
| --- | --- | --- |
| **信頼性** | 運営会社・責任者、所在地、事業モデル、第三者による評価 | 運営主体が分からない、「完全に匿名」「すべての脅威から守る」といった過大な宣伝をするものは避ける。アプリストアにあるだけでは信頼の証明にならない。[EFF](https://ssd.eff.org/module/vpn.html)、[米FTC](https://search.ftc.gov/business-guidance/blog/2018/02/market-vpn-app) |
| **データの扱い** | プライバシーポリシーに記された接続・利用ログ、保持期間、第三者提供、法的請求への対応 | 「ノーログ」の一語ではなく、**何を収集し、いつ消すか**を読む。監査報告書・透明性報告書が公開されていれば対象範囲と実施日も見る。監査はその時点の検査であり、将来の無記録を保証しない。[EFF](https://ssd.eff.org/module/vpn.html) |
| **通信方式とアプリ** | WireGuard・OpenVPNなどの現代的な方式、端末用アプリの更新状況、接続断時の通信停止機能 | 古いPPTPを主な方式にしているものは避ける。接続断時の停止機能や自動接続は、**使うOS版で**提供されるか確認する。機能名だけでなく実際の設定画面と挙動を試す。[EFF](https://ssd.eff.org/module/vpn.html) |
| **用途への適合** | 接続したい国・地域、速度、遅延、同時接続台数、対応OS、分割トンネルの可否 | 使う場所・回線・端末で試す。配信サービスなどはVPN出口を遮断することがあり、「視聴できる」という宣伝を保証とみなさない。[EFF](https://ssd.eff.org/module/vpn.html) |
| **費用と解約** | 月額と年額、更新時の料金、データ量制限、返金条件、自動更新の止め方 | 長期契約の割引だけで決めず、まず短期で試し、接続品質と解約条件を確認する。無料サービスは料金の代わりに広告・データ利用などで収益を得る場合があるが、無料というだけで危険、有料というだけで安全とは決められない。[EFF](https://ssd.eff.org/module/vpn.html)、[米FTC](https://search.ftc.gov/business-guidance/blog/2018/02/market-vpn-app) |

**実際の選定手順**：目的を一行で書く → 条件を満たす候補を2～3社に絞る → 各社の公式の料金表・プライバシーポリシー・監査報告書を確認する → 短期契約や試用で、普段使う端末・回線・接続先を試す → 更新・解約日を記録する。**現時点で特定サービスを最良とは断定しない。** 料金、サーバー、機能、ポリシーは変わるため、契約直前に再確認する。[EFFの選定ガイド](https://ssd.eff.org/module/vpn.html)

## 接続する基本手順

1. **接続先から情報を入手**：組織なら管理者の案内、自宅なら自分で設定したVPNの招待・構成、商用VPNなら事業者の公式案内を使う。サーバー名や認証方式を推測しない。構成ファイル、秘密鍵、パスワードは公開ノートに貼らない。[Apple](https://support.apple.com/ja-jp/guide/mac-help/mchlp2963/27/mac/27)
2. **指定の公式アプリまたはOSのVPN機能で設定**：指定アプリがあるならその手順を優先する。手動設定ではサーバーアドレス、VPN方式、ユーザー名、証明書など、接続先が指定した値を入力する。[Apple](https://support.apple.com/ja-jp/guide/mac-help/mchlp2963/27/mac/27)、[Microsoft](https://support.microsoft.com/ja-jp/windows/experience/connectivity-networking/connect-to-a-vpn-in-windows)
3. **接続して目的のサービスを試す**：画面の「接続済み」表示だけでなく、会社の内部サイトや自宅NASなど、目的の接続先が実際に開くか確認する。一般のウェブサイトのIPアドレスが変わらなくても、社内宛だけVPNに通す「分割トンネル」なら正常な場合がある。全通信をVPN経由にする設定なら出口のIPアドレスも確認できる。[Tailscaleの経路の説明](https://tailscale.com/docs/features/exit-nodes)
4. **使い終えたら切断**：組織の「常時接続」等の指示がある場合はそれに従う。特に商用VPNは、自動接続・切断時の通信停止機能の有無を必要に応じて確認する。

## 端末別の入口

- **iPhone / iPad**：接続先が指定するアプリや構成プロファイルを入れる。設定を確認するには「設定」で「VPN」を検索し、「一般」→「VPNとデバイス管理」も確認する。知らないプロファイルを安易に許可しない。[Appleの設定案内](https://support.apple.com/ja-jp/guide/iphone/iph079e1fe9d/27/ios/27)、[プロファイルの確認方法](https://support.apple.com/ja-jp/guide/personal-safety/ips327569a75/web)
- **Mac**：「システム設定」→「VPN」で登録済み接続をオンにする。手動で追加する場合は「システム設定」→「ネットワーク」→「VPN構成を追加」から、指定された方式・情報を入力する。[Appleの接続案内](https://support.apple.com/ja-jp/guide/mac-help/mchlp15792/27/mac/27)、[設定案内](https://support.apple.com/ja-jp/guide/mac-help/mchlp2963/27/mac/27)
- **Windows 11**：「設定」→「ネットワークとインターネット」→「VPN」。組織・事業者の指定アプリを使うか、「VPNの追加」で接続情報を登録する。[Microsoft](https://support.microsoft.com/ja-jp/windows/experience/connectivity-networking/connect-to-a-vpn-in-windows)
- **Android**：接続先の指定アプリを使うか、端末の「設定」内の「VPN」から追加・接続する。画面名は機種によって異なる。[Androidヘルプ](https://support.google.com/android/answer/9089766?co=GENIE.Platform%3DAndroid&hl=ja)

## 誤解しやすい点とトラブル

- **VPNは匿名化ではない。** 接続先サイトにログインしたり個人情報を送ったりすれば、そのサイトには分かる。VPN事業者にも通信に関する情報を預けることになるため、プライバシーポリシーや運営主体を確かめる。ウェブサイトとの通信には引き続きHTTPSを使う。[米FTC](https://search.ftc.gov/business-guidance/blog/2018/02/market-vpn-app)
- **つながるが社内・自宅のサービスだけ開けない**：VPNが正しい接続先か、アクセス権、内部アドレス・DNS、経路を確認する。IPアドレス帯が外出先のWi-Fiと社内・自宅で重複している場合もあるため、組織の管理者に相談する。[Tailscaleの経路の説明](https://tailscale.com/docs/route)
- **VPN接続中だけインターネットやプリンターが使えない**：VPNの経路・DNS・ローカルネットワーク許可を確認する。組織管理の端末では勝手に構成を削除せず管理者へ相談する。[Appleのトラブルシューティング](https://support.apple.com/ja-jp/102281)、[Tailscaleのローカルネットワーク説明](https://tailscale.com/docs/features/exit-nodes)
- **公衆Wi-Fiのログイン画面が出ない**：Wi-Fi側への接続・認証が済んでいるかを先に確認し、VPNの再接続を試す。原因がVPN以外の場合もある。[Appleのネットワーク診断手順](https://support.apple.com/ja-jp/102281)

*確認日：2026年12月10日。OSの画面名、VPNアプリ、サービスの料金・機能・規約は更新され得る。利用する接続先が決まっていない場合、端末別の具体的な設定値は決められない。*

---
aliases:
  - Claude の 5 h limit
  - Claude の5時間制限
  - Claude Code の利用制限
確認日: 2026-12-09
---
# Claude の5時間制限

## 結論

**契約に含まれる５時間枠を、設定やコマンドだけで無制限にする方法はない。** 上限に達しても続けたいなら、**①表示された回復時刻まで待つ、②対象プランで使用量クレジットを有効にして従量課金で続ける、③より多い枠のプランに変更する、④Claude Code なら別契約の API 従量課金を使う**、という選択になる。アカウントに無料の *limit reset* が配布されている場合は、それを使って枠を回復できる。[Claude Help Center：利用上限の仕組み](https://support.claude.com/en/articles/11647753-how-do-usage-and-length-limits-work)、[使用量クレジット](https://support.claude.com/en/articles/12429409-manage-usage-credits-for-paid-claude-plans)、[limit reset](https://support.claude.com/en/articles/17007452-what-is-a-limit-reset)

## 「5-hour limit」とは

- ５時間**使い放題**という意味ではなく、**５時間の期間内に使える量**の上限。最初のメッセージから５時間後に枠が回復する。残量と回復予定は **Settings → Usage → Current session** で確認する。[利用上限の仕組み](https://support.claude.com/en/articles/11647753-how-do-usage-and-length-limits-work)
- Claude のチャット、Claude Desktop、Claude Code は、**同じ Claude アカウントの利用枠を共有**する。アプリを切り替えたり、新しい会話を作ったりしても、５時間枠そのものはリセットされない。[利用上限の仕組み](https://support.claude.com/en/articles/11647753-how-do-usage-and-length-limits-work)
- 有料プランには５時間枠とは別に**週次上限**もある。５時間後に再開できないときは週次上限も確認する。なお、会話の **context window（長さの限界）** は利用量の上限と別物である。[利用上限の仕組み](https://support.claude.com/en/articles/11647753-how-do-usage-and-length-limits-work)

## 制限に達した後に続ける方法

| 方法 | 何が起こるか・注意点 |
| --- | --- |
| 回復を待つ | `Settings → Usage` に表示される時刻まで待つ。追加費用なし。週次上限に達しているなら、週次の回復も必要。[公式](https://support.claude.com/en/articles/11647753-how-do-usage-and-length-limits-work) |
| 無料の *limit reset* を使う | 対象アカウントの `Settings → Usage` に「Reset for free」が**表示される場合のみ**使える。５時間枠用の reset ならその枠が直ちに満量に戻る。Claude Code のターミナル内にはこのボタンがないので、ブラウザーなどで操作する。[公式](https://support.claude.com/en/articles/17007452-what-is-a-limit-reset) |
| 使用量クレジットを有効にする | 対象の有料プランでは、`Settings → Usage → Usage credits` から有効にし、支払い方法・購入額・月額上限を設定できる。契約内の枠を使い切った後は**追加の従量課金**に切り替わり、Claude Code にも適用される。自動補充や「上限なし」の設定は意図しない請求に注意。[公式](https://support.claude.com/en/articles/12429409-manage-usage-credits-for-paid-claude-plans) |
| プランを変更する | 上位プランは利用枠が異なる。ただし**単に５時間枠を突破する手段ではなく**、プランごとの上限・料金を確認して選ぶ。公式説明では、認証済み Ultra アカウントには５時間枠がないが、週次上限は残る。[公式](https://support.claude.com/en/articles/11647753-how-do-usage-and-length-limits-work) |
| Claude Code を API で使う | Console などの **API キーで認証すると、サブスクリプション枠ではなく API の従量課金**になる。５時間のサブスク枠とは別の請求であり、無料の回避策ではない。API 側の残高・レート制限・支出上限を管理する。[Claude Code の課金方式](https://support.claude.com/en/articles/14552983-models-usage-and-limits-in-claude-code)、[API キーと認証の優先順位](https://support.claude.com/en/articles/12304248-manage-api-key-environment-variables-in-claude-code) |

**Claude Code の注意：** `ANTHROPIC_API_KEY` 環境変数があると、Claude のサブスクリプションでログインしていても API キーが優先され、意図せず従量課金になることがある。`/status` で現在の認証方式を確認する。[Anthropic：API key environment variables](https://support.claude.com/en/articles/12304248-manage-api-key-environment-variables-in-claude-code)

## 同じ枠を長持ちさせるには

- 長い会話・大きな添付・多段階のツール利用は消費が増える。話題が変わったら新しい会話を始め、必要な資料だけ渡す。[使用量を節約する公式ガイド](https://support.claude.com/en/articles/9797557-usage-limit-best-practices)
- 簡単な作業では軽いモデルや低い effort を選ぶ。不要なウェブ検索・外部ツールを使わず、質問は必要事項をまとめて送る。[使用量を節約する公式ガイド](https://support.claude.com/en/articles/9797557-usage-limit-best-practices)、[利用上限の仕組み](https://support.claude.com/en/articles/11647753-how-do-usage-and-length-limits-work)
- **新規会話や `/compact` は利用枠のリセットではない。** 会話に渡す文脈を短くするための操作であり、次のリクエストの消費を抑える目的に使う。[Claude Code のコンテキスト管理](https://support.claude.com/en/articles/14552983-models-usage-and-limits-in-claude-code)

関連：[[programming/Obsidian から AI を使う]]、[[programming/OpenCode]]。

*確認日：2026年12月９日。プラン名、無料 reset の配布、クレジットの画面や料金は変更され得る。個別アカウントに使える機能は `Settings → Usage` で確認する。*

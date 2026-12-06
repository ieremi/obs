# Notion と AI をつなぐ

Notion と AI をつなぐ方法は、大きく分けると **Notion に組み込まれた AI を使う**、**ChatGPT や Claude などから Notion を使う**、**Notion API を使って自分で連携を作る**の三つがある。

確認日：2026-12-06。画面や利用条件は変わることがある。

| 方法 | できることの例 | 向いている場合 |
| --- | --- | --- |
| Notion AI | Notion の中で文章を要約・作成し、ワークスペース内の情報を探す | Notion の画面から作業を完結したい |
| 外部 AI と Notion の連携 | ChatGPT や Claude などから、許可したページを検索・参照し、対応する環境では作成・編集する | 対話しながら既存の Notion ページを使いたい |
| Notion MCP | MCP 対応の AI アプリから Notion の情報を読み書きする | 対応する AI エージェントや開発ツールにつなぎたい |
| Notion API | プログラムからページやデータベースを操作する | 独自の処理や定期的な自動化を作りたい |

## ChatGPT や Claude から Notion を使う

Notion は [ChatGPT と Claude からページを開くための手順](https://www.notion.com/help/use-notion-pages-in-chatgpt) を案内している。利用できる機能は、AI 側のプラン・ワークスペースの設定、Notion 側の権限や接続方法によって異なる。

### ChatGPT

1. ChatGPT で Notion のプラグイン・アプリを探し、必要ならインストールまたは接続する。
2. Notion にサインインし、使いたいワークスペースを選ぶ。
3. 共有する範囲と求められる権限を確認して許可する。
4. チャットで、たとえば「Notion の○○ページを要約して」「このメモを指定したページに追記して」と依頼する。
5. 書き込みが提供されている場合も、対象ページと変更内容を確認する。

### Claude

Claude のブラウザ版またはデスクトップ版では、コネクタの一覧は **Customize（カスタマイズ）→ Connectors（コネクタ）** にある。 [Claude ヘルプ：コネクタ](https://support.claude.com/en/articles/11176164-use-connectors-to-extend-claude-s-capabilities)

1. Claude を開き、**Customize → Connectors** を開く。
2. **＋** を押して一覧を開き、`Notion` を探して選ぶ。
3. **Connect / Add to Claude** などのボタンを押す。
4. Notion にサインインし、対象のワークスペースと共有範囲を確認して接続を許可する。
5. 新しいチャットで対象ページを指定し、初回に Notion の内容を表示してよいか尋ねられたら確認して許可する。

チャット画面からは、入力欄の左下にある **＋ → Connectors → Manage connectors** からも管理画面を開ける。画面の表示名は言語や更新によって異なる。モバイルでのコネクタ導入はベータ版と案内されているため、見つからない場合はブラウザ版やデスクトップ版を試す。Claude Code の CLI とは設定画面が異なる。

会社・組織の Claude で一覧や Notion が表示されない場合は、管理者によってコネクタが無効化されていないか確認する。接続後にチャットから使えない場合は、入力欄の **＋ → Connectors** で Notion が有効かも確認する。

ページを見つけられない場合は、正しい Notion アカウント・ワークスペースを選んだか、そのページへのアクセス権があるかを確認する。ページへの URL を渡しても、権限がなければ読めるようにはならない。 [Notion の接続手順](https://www.notion.com/help/use-notion-pages-in-chatgpt)

## MCP 対応の AI アプリから使う

**MCP（Model Context Protocol）** は、AI アプリが外部ツールやデータに接続するための仕組み。Notion には、ページの読み書きなどを可能にする [Notion MCP](https://www.notion.com/help/notion-mcp) がある。

接続画面に Notion が用意されていれば、それを選び、Notion の認証画面でワークスペースと権限を確認する。接続先 URL を手動入力する対応クライアントでは、Notion 公式の Streamable HTTP エンドポイントは次のとおり。

```text
https://mcp.notion.com/mcp
```

接続には OAuth 認証への対応が必要。設定方法や、実際に使える検索・作成・更新などの操作は AI クライアントによって異なる。 [Notion 公式：MCP クライアント連携](https://github.com/makenotion/notion-cookbook/blob/main/docs/mcp-client-integration.md)

接続したからといって、AI が Notion のすべての機能を扱えるわけではない。たとえばページの更新と、Notion 独自のテンプレートや自動化を設定することは別の操作である。対応状況を確認する。

## 自分で連携を作る

Notion API を使えば、プログラムからページやデータベースにアクセスし、AI の処理結果を保存する仕組みを作れる。一般的には次のように進める。

1. Notion 側でインテグレーションを作り、必要な読み取り・書き込み権限を設定する。
2. 対象のページやデータベースに、そのインテグレーションのアクセスを許可する。
3. API トークンを安全に保管し、プログラムから Notion API を呼び出す。
4. AI に渡す情報と、Notion に書き戻す情報を制限し、まずテスト用ページで確認する。

これは MCP 接続とは別の実装方法であり、AI サービスと Notion API の両方の認証・利用条件が必要になる。 [Notion 開発者向けドキュメント](https://developers.notion.com/)

## Notion AI コネクタとの違い

**Notion AI コネクタ**は、Notion 側から Slack や Google Drive などの外部サービスを参照するための機能。一方、Notion MCP や ChatGPT・Claude の Notion 連携は、外部の AI アプリから Notion を使う方向の接続である。必要なプランや管理者権限もそれぞれ違う。 [Notion AI コネクタ](https://www.notion.com/help/notion-ai-connectors)

## 注意

- **アクセス範囲**：接続を許可したワークスペース・ページと、読み取り／書き込み権限を確認する。仕事や他人の情報は共有方針に従う。
- **書き込み**：AI は誤った場所への追記、重複作成、既存内容の変更をすることがある。初めはテスト用ページを使い、重要な変更は確認する。
- **機密情報**：API トークンや認証情報をチャットや公開ノートに貼らない。接続先のデータ利用・保存方針も確認する。
- **解除**：使わなくなった接続は、AI アプリ側と Notion 側の接続設定を確認して解除する。

このノートは設定方法の説明であり、Notion アカウントへの接続やページの変更は行っていない。

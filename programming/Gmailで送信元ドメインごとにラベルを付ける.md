# Gmail で送信元ドメインごとにラベルを付ける

Gmail の**フィルタ**を使えば、たとえば `example.com` から届くメールに、決めたラベルを自動で付けられる。ただし、通常のフィルタでは**ドメインごとに条件とラベルをあらかじめ設定する**。未知のドメインを自動で取り出して、それぞれ同名のラベルを新規作成する機能ではない。

確認日：2026-12-06。 [Gmail ヘルプ：フィルタの作成](https://support.google.com/mail/answer/6579?hl=ja)

## 特定のドメインにラベルを付ける

パソコンのブラウザで Gmail を開き、次の操作をする。例の `example.com` は、分類したいドメインに置き換える。

1. 上部の検索欄の右にある **検索オプションを表示** をクリックする。
2. **From** 欄に `@example.com` と入力する。
3. いったん **検索** をクリックし、対象メールが想定どおりか確認する。必要なら検索オプションを再び開く。
4. **フィルタを作成** をクリックする。
5. **ラベルを付ける** にチェックし、既存のラベルを選ぶか、**新しいラベル**を作成する。たとえばラベル名を `example.com` にする。
6. 過去のメールにも付けたい場合は、**一致するスレッドにもフィルタを適用する**にもチェックする。
7. **フィルタを作成**をクリックする。

今後、条件に一致するメールにそのラベルが付く。ラベルを付けても、**「受信トレイをスキップ」を選ばなければ、受信トレイから自動で消えるわけではない**。 [Gmail ヘルプ：メールの整理](https://support.google.com/mail/answer/9259770?hl=ja) · [Gmail ヘルプ：フィルタの選択肢](https://support.google.com/mail/answer/90559?hl=ja)

### 検索欄から試す

検索欄に次を入力して、まず対象を確認することもできる。

```text
from:(@example.com)
```

Gmail の `from:` は送信者による検索に使う。ドメインだけの検索は候補の絞り込みに便利だが、**厳密なドメイン境界の検証や認証を保証するものとは考えず**、作成前に結果を確認する。サブドメインや似た名前のドメインをどう扱うかも、実際の結果を確かめてから必要に応じて条件を調整する。 [Gmail の検索演算子](https://support.google.com/mail/answer/7190?hl=ja)

## 複数のドメインを分けたいとき

`example.com` → `example.com`、`example.org` → `example.org` のように、それぞれ異なるラベルを付けたいなら、**ドメインごとにフィルタを作成**する。同じラベルにまとめる場合は、複数の送信元条件を `OR` で組み合わせる方法もある。

ドメインの数が多く、未知のドメインにも同名のラベルを自動で作りたいなら、Google Apps Script や Gmail API などで、送信元の解析・ラベル作成・メールへの適用を実装する方法がある。ただし、定期実行や権限、処理上限、既存ラベルの数、送信者表示の扱いなどを別途設計する必要がある。単純な Gmail フィルタとは別の仕組みである。

## 未知のドメインも自動で分類する

**Google Apps Script と Gmail API を使えば、送信元ドメインの事前登録なしで自動化できる。** 受信メールの `From` を読み取り、`送信元/example.com` のようなラベルを必要に応じて作って付ける。時間主導トリガーで定期実行するため、受信と同時ではなく数分程度の遅れがある。

以下は**受信トレイ内の直近 7 日間**を対象に、1 回につき最大 100 通を処理する例。メール単位でラベルを付ける。すでに処理したメールには `送信元処理済` を付け、次回は除外する。ドメインを取り出せないメールも、繰り返し処理しないよう処理済みにする。フォルダや既読状態は変更せず、メールも削除しない。

### 設定

1. [Google Apps Script](https://script.google.com/) で新しいプロジェクトを作る。
2. 左側の **サービス** の `+` から **Gmail API** を追加する。標準外の Google Cloud プロジェクトを使う場合は、そちらでも API の有効化が必要になることがある。 [高度な Gmail サービス](https://developers.google.com/apps-script/advanced/gmail)
3. 以下を貼り付けて保存する。最初は `DRY_RUN = true` のまま、関数 `labelSenderDomains` を手動実行し、承認画面と実行ログを確認する。Gmail へのアクセス権限を求められる。最初はテスト用アカウントで試すとよい。
4. 問題なければ `DRY_RUN = false` に変更して保存し、再び手動実行する。Gmail 上のラベルと対象メールを確認する。
5. 左側の **トリガー → トリガーを追加** から、関数 `labelSenderDomains`、イベントのソース **時間主導型**、**分ベース → 15 分おき**を選んで保存する。 [インストール可能なトリガー](https://developers.google.com/apps-script/guides/triggers/installable)

```javascript
const DRY_RUN = true; // 確認後に false にする
const PREFIX = '送信元';
const DONE = '送信元処理済';

function labelSenderDomains() {
  const lock = LockService.getScriptLock();
  if (!lock.tryLock(1000)) return;

  try {
    const me = 'me';
    const labels = Gmail.Users.Labels.list(me).labels || [];
    const ids = new Map(labels.map(label => [label.name, label.id]));

    function labelId(name) {
      if (!ids.has(name)) {
        const created = Gmail.Users.Labels.create({name}, me);
        ids.set(name, created.id);
      }
      return ids.get(name);
    }

    // 受信トレイ内・直近7日・未処理のメールを最大100通取得
    const result = Gmail.Users.Messages.list(me, {
      q: 'in:inbox newer_than:7d -label:送信元処理済',
      maxResults: 100
    });

    for (const item of result.messages || []) {
      const message = Gmail.Users.Messages.get(me, item.id, {
        format: 'metadata',
        metadataHeaders: ['From']
      });
      const headers = message.payload?.headers || [];
      const from = headers.find(h => h.name.toLowerCase() === 'from')?.value || '';

      // 一般的な ASCII メールアドレスだけを扱う簡易的な抽出
      const match = from.match(/@([a-z0-9](?:[a-z0-9.-]*[a-z0-9])?)(?=>|\s|$)/i);
      const domain = match?.[1].toLowerCase() || '';

      if (DRY_RUN) {
        console.log(`${item.id}: ${domain || '(抽出できず)'}`);
        continue;
      }

      const addLabelIds = [labelId(DONE)];
      if (domain) {
        labelId(PREFIX); // 親ラベル
        addLabelIds.push(labelId(`${PREFIX}/${domain}`));
      }
      Gmail.Users.Messages.modify({addLabelIds}, me, item.id);
    }
  } finally {
    lock.releaseLock();
  }
}
```

### この例の限界

- **Gmail に広い権限を与える**。コードの内容と承認画面を確認し、信頼できないスクリプトは実行しない。この例は説明用で、実際のアカウントでは検証していない。
- 対象は受信トレイかつ直近 7 日間。既存メールも条件に入れば処理する。すでにアーカイブされたメール、7 日を超えたメール、迷惑メールやゴミ箱は対象外。未処理が 100 通を超えれば、次回以降に処理するが、大量の受信や実行エラーが続くと 7 日以内に処理しきれない場合がある。
- メールアドレスの解析は簡易的で、複雑な `From` や国際化アドレスなどは正しく抽出できない場合がある。`news.example.com` と `example.com` は別ラベルになる。
- `送信元処理済` が付いているメールは、ドメインラベルだけを手動で消しても再処理されない。再処理したい場合は処理済みラベルも外す。
- ラベル数や Gmail API・Apps Script の利用上限、実行時間制限に達すると失敗する。新しい送信元ごとにラベルが増え続けるため、ときどき整理する。 [Gmail のラベル](https://support.google.com/mail/answer/118708?hl=ja) · [Apps Script の割り当て](https://developers.google.com/apps-script/guides/services/quotas)
- `From` は詐称され得る。自動作成されたラベルは送信者の本人確認ではない。
- 停止するには Apps Script の **トリガー** で該当トリガーを削除する。すでに付いたラベルは自動では消えない。

## 注意

- メールの **From 表示はなりすまされる場合がある**。ラベルが付いたことだけを根拠に、送信者を信用したり自動転送・削除したりしない。
- フィルタの変更・削除は、Gmail の **設定 → すべての設定を表示 → フィルタとブロック中のアドレス** から行う。
- 返信が同じスレッドに入っても、別の送信元などで条件に一致しなければ、その返信には同じフィルタが適用されない。 [Gmail ヘルプ](https://support.google.com/mail/answer/6579?hl=ja)
- このページは設定方法の記録であり、Gmail の設定を変更したわけではない。

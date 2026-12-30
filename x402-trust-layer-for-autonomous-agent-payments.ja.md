---
slug: "x402-trust-layer-for-autonomous-agent-payments"
date: "2026.04.28"
category: "Announcements"
audience: technical
section: "Changelog"
title: "x402 で支払う前と後に、確かめること — AI エージェントの権限・金額・データ"
cover: "assets/cover-announcements.png"
abstract: "x402 を使うと、AI エージェントがウォレットだけで HTTP 経由の支払いをできます。ただし、その金額を払ってよいエージェントだったのか、届いたデータが目的のものかは、決済だけでは分かりません。支払いの前と後に確かめることを、公開中の npm パッケージのコードで解説します。"
tags:
  - agent-security
  - provenance
  - zk-proof
  - payments
  - x402
relatedLinks:
  - label: "Trust402：エージェントが支払う前の確認"
    href: "https://lemma.frame00.com/ja/trust402/"
  - label: "Trust402 クイックスタート（GitHub・英語）"
    href: "https://github.com/lemmaoracle/trust402/blob/main/docs/quickstart.md"
  - label: "example-x402：売り手側のリファレンス実装（GitHub・英語）"
    href: "https://github.com/lemmaoracle/example-x402"
---

**TL;DR**

- x402 で分かるのは、支払いが完了したこと。払ってよいエージェントだったかは、別に確認する
- 支払う前：役割・上限・請求額を確認してから署名する
- 支払った後：届いたデータのハッシュを計算し、登録済みのハッシュと比べる
- 決済に証明が付いていても、オンチェーンの取引の確認は省けない

_2026年4月に、x402 のリファレンス実装の公開記事として掲載しました。2026年12月30日に、現在のパッケージの動作に合わせて全面的に書き直しています。_

## x402 で分かること、分からないこと

[x402](https://docs.x402.org/) は、HTTP の `402 Payment Required` を使って、リクエストごとに支払う仕組みです。サーバーが金額を提示し、クライアントが支払いに署名し、ファシリテーターが検証と決済をします。エージェントに必要なのはウォレットだけで、サービスごとのアカウントは要りません。

これで分かるのは、支払いが完了したかどうかです。残りの3つは、別に確認する必要があります。

| 確認したいこと                         | 決済で分かるか                                             | 確認する場所             |
| -------------------------------------- | ---------------------------------------------------------- | ------------------------ |
| 支払いは完了したか                     | 分かる                                                     | オンチェーンの取引       |
| この金額を払ってよいエージェントか     | 分からない。有効な署名が示すのは、その鍵で署名したことだけ | 買い手側（署名の前）     |
| 請求額は想定どおりか                   | 分からない。金額はサーバーが決める                         | 買い手側（署名の前）     |
| 届いたデータは、発行者が登録したものか | 分からない                                                 | 買い手側（受け取った後） |

2つ目と3つ目は、署名の前に確認しなければなりません。決済が終わった後のログで分かるのは、何が起きたかだけです。

## 支払う前：役割・上限・請求額

[Trust402](https://lemma.frame00.com/ja/trust402/) は、エージェントが使っている `fetch` を包む形で組み込みます。エージェントの役割と上限が、設定した条件に合うことを示すゼロ知識証明を生成します。証明を生成できなければ、リクエストは送られません。

```bash
npm install @trust402/protocol @lemmaoracle/sdk
```

```typescript
import { create } from "@lemmaoracle/sdk";
import { nodeSigner, wrapFetchWithProof } from "@trust402/protocol";

const lemma = create({ apiKey: process.env.LEMMA_API_KEY });

// 単位は米ドルのセント。上限が $10.00 までのエージェントを通す
const gate = { role: "purchaser", maxSpend: 1000 };

const agentFetch = wrapFetchWithProof(fetch, artifact, gate, lemma, {
  payment: {
    apiBase: "https://api.example.com",
    getSigner: async () => nodeSigner(process.env.AGENT_PRIVATE_KEY!),
    allowedPayTo: "0xSellerAddress",
    maxAmountMicroUsdc: 1_000_000, // 1リクエストあたり 1 USDC まで
  },
});
```

`artifact` は、エージェントの資格情報（誰か・役割・上限）から作るデータです。作り方は[クイックスタート](https://github.com/lemmaoracle/trust402/blob/main/docs/quickstart.md)（英語）にあります。

上限の設定は2つあり、確認する対象が違います。

- **`gate.maxSpend`** は、資格情報に書かれた上限と比べます。402 のレスポンスにある請求額は見ません
- **`maxAmountMicroUsdc`** は、サーバーの請求額と比べます。請求額のほうが大きければ署名せず、402 のレスポンスをそのまま返します

両方を設定してください。1つ目だけでは、資格情報が有効なエージェントに、想定より高い金額が請求されても止まりません。

組み込みの支払い処理が対象にするのは、初期設定では `/v1/` 以下への `POST` で、x402 v1 の形式のレスポンスです。別のパスを使う場合は `allowedPathPrefix` を指定します。

## 支払った後：届いたのは、目的のデータか

`200` が返っても、中身が発行者の登録したものとは限りません。確認するには、発行者が先にコンテンツのハッシュを登録しておき、買い手が受け取ったものと比べます。

リファレンス実装の [example-x402](https://github.com/lemmaoracle/example-x402) は、テストネットの Base Sepolia で、次の4段階を実行します。

1. **コンテンツを無料で取得する。** レスポンスの `X-Lemma-Attestation` ヘッダーに、検証用の URL が入っています
2. **未検証として扱う。** コンテンツは手元にありますが、エージェントはまだ使いません
3. **検証に $0.001 を支払う。** 登録済みの属性（著者・日付・本文の SHA-256）が返ります
4. **ハッシュを計算して比べる。** 一致したときだけ、検証済みにします

一致すれば、登録された本文と同じものだと分かります。本文に書かれた内容が正しいかどうかは、分かりません。

## 売り手側：決済に証明を付ける

`@lemmaoracle/x402` は、`@x402/*` のパッケージと同じインターフェースです。import を替えて Lemma の API キーを渡すと、決済のたびに証明が生成されます。

```typescript
import {
  ExactEvmScheme,
  HTTPFacilitatorClient,
  paymentMiddleware,
  x402ResourceServer,
} from "@lemmaoracle/x402";

const server = new x402ResourceServer(
  new HTTPFacilitatorClient(facilitatorConfig),
  { apiKey: process.env.LEMMA_API_KEY }, // 渡さないと、証明は生成されない
).register("eip155:84532", new ExactEvmScheme());

app.use("*", paymentMiddleware(routes, server));
```

証明は、`PAYMENT-RESPONSE` ヘッダーの `extensions.lemma` に入ります。ルートハンドラーの変更は要りません。

利用する前に、次の4点を確認してください。

- **チェーンの状態は見ていません。** 証明が結び付けるのは、サーバーが渡した値（取引ハッシュ・受取先・金額・時刻）です。受取先はアドレスの一部だけが含まれ、時刻は決済ではなく証明を生成した時刻です。実際に送金されたかは、取引を参照して確認します
- **金額と時刻の条件は、証明では確認できません。** 金額が下限以上か、時刻が期限内かは、回路の制約に入っていません。どちらも取引を参照して確認します
- **支払った側の権限は分かりません。** これは、上で説明した買い手側の確認です
- **証明が付かないことがあります。** 証明の生成に失敗しても決済は成立し、証明の無いレスポンスが届きます。その場合の扱いを、先に決めておいてください

## まず確認すること

エージェントの支払いに署名しているコードを開き、請求額を上限と比べている行を探してください。無ければ、それを足すのが先です。証明がなくてもできます。

証明が役に立つのは、上限を守ったことを第三者に示す必要があり、そのために資格情報そのものは渡したくない場合です。

[Trust402 の仕組みを見る →](https://lemma.frame00.com/ja/trust402/)

## 参考資料

- 買い手側の設定手順（英語） — [Trust402 クイックスタート](https://github.com/lemmaoracle/trust402/blob/main/docs/quickstart.md)
- Trust402 がまだ対応していないこと（英語） — [Weak points and honest lines](https://github.com/lemmaoracle/trust402/blob/main/docs/weak-points.md)
- 売り手側のリファレンス実装（英語） — [example-x402](https://github.com/lemmaoracle/example-x402)
- Lemma で使える回路と、証明の仕組み — [ゼロ知識で事実を証明する（Lemma ドキュメント）](https://lemma.frame00.com/ja/docs/guides/prove-facts-with-zero-knowledge/)
- プロトコルの仕様（英語） — [x402 ドキュメント](https://docs.x402.org/)

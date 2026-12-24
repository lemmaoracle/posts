---
slug: "rag-summary-access-control"
date: "2026.12.11"
category: "Technical"
audience: technical
section: "Essays"
title: "AI の要約をチームに共有すると、アクセス権はどこへ消えるのか — LLM に原本を渡さない設計"
abstract: "アクセス制限のあるデータの要約を、AI に作らせてチームのチャンネルに共有してよいのか。要約には、元の文書のアクセス権がついてきません。貼る前の判断のしかた、RAG で権限が外れる5か所、要約に権限を引き継がせる実装、別の会社やシステムへ渡すときに原本の代わりに署名付きの事実だけを渡す設計を、実際に動かしたコードで示します。"
solution: dataless
tags:
  - rag
  - access-control
  - selective-disclosure
  - agent-security
  - verifiable-ai
relatedLinks:
  - label: "社内文書を AI に使わせるが生データは触らせない（ユースケース）"
    href: "https://lemma.frame00.com/ja/solutions/use-cases/ai-document-isolation/"
  - label: "AI に必要なものだけを開示する"
    href: "https://lemma.frame00.com/ja/blog/disclose-only-what-ai-needs/"
  - label: "AI の判断を、見ていたデータごと残す。半年後の説明に耐える記録へ"
    href: "https://lemma.frame00.com/ja/blog/ai-decision-record-with-inputs/"
  - label: "MCPツール呼び出しの監査証跡を、あとから検証できる形で残す"
    href: "https://lemma.frame00.com/ja/blog/mcp-tool-call-audit-trail/"
  - label: "@lemmaoracle/sdk (npm)"
    href: "https://www.npmjs.com/package/@lemmaoracle/sdk"
---

社内の契約書を検索できる AI アシスタントがあるとします。検索のたびに利用者の権限を確認し、読める契約書だけを LLM に渡しています。

営業部長が「今月更新の契約をまとめて」と頼み、返ってきた要約を部のチャンネルに貼りました。部員の多くは、元の契約書を開けません。それでも、取引先の名前と金額は全員に見えています。検索の権限確認は、正しく動いていました。

## チャンネルに貼る前に

要約を共有してよいかは、チャンネルにいる人が元の文書を開けるかで決まります。

1. **全員が元の文書をすべて開けるなら、そのまま貼れます。** あとから参加する人も過去の投稿を読めるチャンネルなら、その人たちも含めて考えます。
2. **開けない人がいるなら、伝えてよい項目だけに絞ります。** 「更新が近い契約が3件ある」で用が足りるなら、取引先の名前と金額は載せません。元の文書はリンクだけを添え、開けるかどうかは文書の側の権限に任せます。文書名に取引先の名前が入っていないかも見ます。
3. **文章のまま共有したいなら、元の文書を開ける人が読んでから貼ります。** 何が伏せるべき情報かは、元の文書を知っている人でないと判断できません。

ここからは、この判断を人の注意だけに頼らず、仕組みにする方法です。

## アクセス権が外れる5か所

アクセス権は、元の文書についています。LLM が作った文章は新しいデータなので、引き継ぐ処理を書かない限り、権限はついていません。RAG の構成では、次の5か所で外れます。

| 場所                                   | 起きること                                                                   |
| :------------------------------------- | :--------------------------------------------------------------------------- |
| チャンクと埋め込み                     | 取り込んだ時点の権限のまま残り、あとから元の文書の権限を変えても反映されない |
| 要約                                   | 複数の文書が1つの文章になり、どの文がどの文書から来たか分からなくなる        |
| キャッシュ                             | 権限のある人に作った答えを、同じ質問をした別の人に返す                       |
| エージェントのメモリ                   | ある会話で読んだ内容を、別の会話や別の利用者の前で使う                       |
| ほかのエージェントやツールへの受け渡し | 文字列だけが渡り、受け取った側は元の権限を知らない                           |

「社外秘は伏せて」とプロンプトに書く方法は、アクセス制御の代わりになりません。守られるかどうかがモデルの出力次第で、しかもモデルはすでに原本を読んでいます。外から届いた文書に指示が紛れていれば、なおさらです。2025年に公表された [EchoLeak](https://lemma.frame00.com/ja/critical/briefs/055-echoleak-m365-copilot-instruction-provenance/) では、メール1通に紛れた指示で、Microsoft 365 Copilot が社内データを外へ送りうることが実証されました（修正済みで、悪用された証拠はないと Microsoft は説明しています）。

## まず、要約に権限を引き継がせる

ここはゼロ知識証明も Lemma も要りません。要約に元の文書の ID を持たせ、見せる直前に、すべての文書を読める人かどうかを確認します。

```ts
type Derived = { text: string; sources: readonly string[] };
type CanRead = (userId: string, docId: string) => Promise<boolean>;

// 見る人全員が、元の文書すべてを読めるときだけ true
const canShow = async (
  d: Derived,
  viewers: readonly string[],
  canRead: CanRead,
) => {
  if (d.sources.length === 0 || viewers.length === 0) return false;
  const checks = viewers.flatMap((v) => d.sources.map((s) => canRead(v, s)));
  return (await Promise.all(checks)).every(Boolean);
};
```

実装で外しやすい点が4つあります。

- `sources` は、プロンプトに入れた文書の ID をコードで記録する。モデルに出典を答えさせると、使ったのに挙げない文書が出る
- `sources` が空なら見せない。空の配列に対する `every` は `true` を返すので、確認を書き忘れた要約が全員に見えてしまう
- 要約から要約を作るときは、`sources` を足し合わせる
- キャッシュやメモリから取り出すときも、毎回 `canShow` を通す。権限は作ったあとに変わる

同じシステムの中で完結するなら、ここまでで十分です。

## それでも残る2つの問題

1つ目は、権限を正しく引き継ぐほど、見せられる人が減ることです。10件の契約書から作った要約を見せられるのは、10件すべてを読める人だけです。「更新が近い契約が3件ある」とだけ伝えたい場面でも止まります。

2つ目は、渡す相手が別の会社や別のシステムのときです。こちらの `canRead` は、相手の環境では呼べません。受け取った側にも、届いた値が元の記録どおりなのか、途中のエージェントが書き換えたのかを確かめる手段がありません。

どちらも、文章を渡していることから来ています。そこで、渡すものを変えます。

## 文章ではなく、署名付きの事実を渡す

データの持ち主が、契約の項目にあらかじめ署名しておきます。渡すときは、必要な項目だけを取り出し、それが署名された記録の一部であるという証明を添えます。これが選択的開示です。仕組みは[AI に必要なものだけを開示する](https://lemma.frame00.com/ja/blog/disclose-only-what-ai-needs/)で説明しています。

以下は `@lemmaoracle/sdk` 0.1.3 で動かしたコードです。署名、開示、検証はすべて手元で処理され、契約の中身が Lemma に送られることはありません。

```bash
npm install @lemmaoracle/sdk @lemmaoracle/spec
```

### 1. 渡す側：署名して、必要な項目だけを開示する

```ts
import { create, disclose } from "@lemmaoracle/sdk";

const client = create({ apiBase: "https://workers.lemma.workers.dev" });
const header = new TextEncoder().encode("contract-facts/v1");

// 鍵の生成は最初の1回だけ。公開鍵は、別の経路で相手に渡しておく
const issuer = await disclose.generateKeyPair({ keyInfo: header });

const contract = {
  amount: 48000000,
  asOf: new Date().toISOString(),
  contractRef: "c-7f3a",
  counterparty: "Example Corp",
  renewalStatus: "due_soon",
  tier: "A",
};

const signed = await disclose.sign(client, {
  messages: disclose.payloadToMessages(contract),
  secretKey: issuer.secretKey,
  header,
  issuerId: "contracts-db",
});

// 項目名は、アルファベット順に並べて渡す
const fact = await disclose.createProof({
  attributes: ["asOf", "contractRef", "renewalStatus", "tier"],
  signed,
});
```

`fact` に入るのは、開示した4項目と証明です。`amount` と `counterparty` の値は含まれません。

```text
attributes: { asOf: "2026-12-11T…", contractRef: "c-7f3a", renewalStatus: "due_soon", tier: "A" }
indexes:    [1, 2, 4, 5]
count:      6
```

`indexes` と `count` から、ほかに伏せた項目が2つあることは相手に伝わります。項目の数も知らせたくない場合は、渡す用の記録を分けて署名してください。

### 2. 受け取る側：コードで検証してから、LLM に渡す

```ts
type Fact = Awaited<ReturnType<typeof disclose.createProof>>;

const toHex = (b: Uint8Array) => Buffer.from(b).toString("hex");
const bare = (h: string) => h.replace(/^0x/, "");

const EXPECTED = ["asOf", "contractRef", "renewalStatus", "tier"];
const TIERS = ["A", "B", "C"];
const STATUSES = ["active", "due_soon", "expired"];
const MAX_AGE_MS = 24 * 60 * 60 * 1000;

const acceptFact = async (
  fact: Fact,
  trustedKey: Uint8Array,
  contractRef: string,
) => {
  const reject = (why: string): never => {
    throw new Error(`fact rejected: ${why}`);
  };

  // 信頼する発行者の鍵か。証明に同梱された鍵を、そのまま信じない
  if (bare(fact.publicKey) !== toHex(trustedKey)) reject("unknown issuer");
  if (bare(fact.header) !== toHex(header)) reject("wrong context");

  // 署名された記録の一部か
  const input = disclose.fromSelectiveDisclosure(fact);
  if (!(await disclose.verifyProof(client, input))) reject("invalid proof");

  // 項目・対象・値・鮮度は、期待どおりか
  const a = fact.attributes as Record<string, string>;
  if (Object.keys(a).sort().join() !== EXPECTED.join())
    reject("unexpected fields");
  if (a.contractRef !== contractRef) reject("different contract");
  if (!TIERS.includes(a.tier) || !STATUSES.includes(a.renewalStatus))
    reject("unknown value");
  const age = Date.now() - Date.parse(a.asOf);
  if (!(age >= 0 && age <= MAX_AGE_MS)) reject("stale");

  return { tier: a.tier, renewalStatus: a.renewalStatus };
};

const safe = await acceptFact(fact, issuer.publicKey, "c-7f3a");
// → { tier: "A", renewalStatus: "due_soon" }
```

LLM に渡すのは、この `safe` だけです。原本は、プロンプトにもコンテキストにも入りません。モデルが読んでいないものを、モデルが漏らすことはありません。

値を決まった選択肢に絞ることには、もう1つ効果があります。自由な文章がこの経路を通らないので、受け取ったデータに指示を紛れ込ませる余地が小さくなります。

## verifyProof が true でも、安心できない

検証の関数を呼ぶだけでは足りません。上のコードから確認を1つずつ外すと、次のようになります。

| 試したこと                             | `verifyProof` | 止めるもの           |
| :------------------------------------- | :-----------: | :------------------- |
| 開示した `tier` を B に書き換える      |    `false`    | 証明の検証           |
| 別の人が、自分の鍵で偽の契約に署名する |    `true`     | 発行者の鍵の確認     |
| 別の契約の、正しい証明を渡す           |    `true`     | `contractRef` の確認 |
| 先月の、正しい証明を使い回す           |    `true`     | `asOf` の確認        |
| 署名した値に、自由な文章が入っている   |    `true`     | 選択肢の確認         |

特に見落としやすいのが2行目です。証明には検証用の公開鍵が同梱されているため、同梱の鍵で検証すると、誰が署名したものでも通ります。`verifyProof` が答えるのは「この鍵で署名された記録の一部か」であって、「信頼できる相手の鍵か」ではありません。公開鍵は別の経路で受け取り、固定してください。

SDK 0.1.3 の `createProof` には、使い方の注意も2つあります。項目名をアルファベット順に渡さないと、正しい証明でも検証が `false` になります。存在しない項目名を渡すとエラーにならず、その項目を除いた証明が返ります。受け取る側で項目の一覧を確認しているのは、このためです。

## どこまでを、何で守るか

| 場面                                            | 使うもの                       |
| :---------------------------------------------- | :----------------------------- |
| 同じシステムの中で、要約を見せる                | アクセス権の引き継ぎ           |
| 別の会社やシステムに、項目の値を渡す            | 選択的開示（BBS+）             |
| 「金額が100万円以上か」のように、条件だけを示す | ゼロ知識証明の回路             |
| 自由な文章の要約を、そのまま渡したい            | 権限の引き継ぎと、人による確認 |

この設計で守れない範囲もあります。

- 要約に機密が含まれていないことは証明できない。扱えるのは、項目に分けられるデータだけ
- 署名する前の値が正しいことは保証しない。間違った値に署名すれば、間違いがそのまま届く
- 事実を受け取ったモデルの結論が正しいことは保証しない
- 1つずつは問題のない事実も、集めれば中身を推測できることがある。どの項目を誰に渡すかは、データの持ち主が決める
- 証明は受け取った相手が転送できる。`asOf` で期限は切れるが、渡す相手を縛る仕組みではない

## 共有した要約について、あとから確かめられること

要約を作った時点で、要約のハッシュ値と、使った文書のハッシュ値を1件の記録にして登録しておく方法もあります。要約の本文も元の文書も、登録先には渡しません。要約を受け取った人は、手元の要約からハッシュ値を計算し、登録された値と照合します。改行が1つ変わっても別の値になるので、要約はファイルで渡すのが確実です。短い文は総当たりで中身を推測されるおそれがあるため、乱数を混ぜてから計算し、その乱数を要約と一緒に渡します。

これで確かめられるのは、次の2つです。

- 手元の要約が、登録したときから変わっていないこと
- その要約と、どの版の文書が、組として記録されていたか

要約の内容が正しいことや、その文書だけから作られたことまでは、確かめられません。記録の作り方は[AI の判断を、見ていたデータごと残す](https://lemma.frame00.com/ja/blog/ai-decision-record-with-inputs/)で、AI がいつ、どのツールを呼び出したかを残す方法は[MCP ツール呼び出しの監査証跡](https://lemma.frame00.com/ja/blog/mcp-tool-call-audit-trail/)で説明しています。

## いまの RAG で、最初に見るところ

エージェントが作った要約を1つ選び、「これを見られる人は、元の文書をすべて開けるか」を調べてみてください。答えられなければ、`sources` の記録から始められます。

相手が社外やほかのシステムなら、その要約のうち、相手が本当に必要としている項目を書き出します。3つか4つに収まるなら、原本を渡さずに済みます。

実装を進めるなら、ドキュメントの[AI に必要なものだけを開示する](https://lemma.frame00.com/ja/docs/guides/disclose-only-what-ai-needs/)へ。社内で導入を検討するなら、[社内文書を AI に使わせるユースケース](https://lemma.frame00.com/ja/solutions/use-cases/ai-document-isolation/)も参考にしてください。

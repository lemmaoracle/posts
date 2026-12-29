---
slug: "check-api-scope-without-sending-key"
date: "2026.12.29"
category: "Technical"
audience: technical
section: "Essays"
title: "API キーを渡さずに、権限だけ確かめる — ハッシュや署名で足りる場面、証明が要る場面"
ogTitle: "API キーを渡さずに、権限だけ確かめる"
abstract: "API キーをリクエストに載せると、キーは通り道のすべてに届きます。受け取る側が知りたいのは、この操作を許してよい相手かどうかだけです。キーを送らずに権限を確かめる流れを、公開中の npm パッケージと、実際に動かしたコードで示します。ハッシュや署名で足りる場面と、ゼロ知識証明が要る場面も分けて整理します。"
solution: agent-authority
tags:
  - authentication
  - authorization
  - api-security
  - zk-proof
  - agent-security
relatedLinks:
  - label: "Proof-as-Auth: 鍵を一度も送らずにサインインする"
    href: "https://lemma.frame00.com/ja/blog/proof-as-auth-sign-in-without-sending-your-key/"
  - label: "MCPツール呼び出しの監査証跡を、あとから検証できる形で残す"
    href: "https://lemma.frame00.com/ja/blog/mcp-tool-call-audit-trail/"
  - label: "@lemmaoracle/seal (npm)"
    href: "https://www.npmjs.com/package/@lemmaoracle/seal"
factCheck:
  by: "Claude Sonnet 5.6"
  at: "2026.12.29"
  rev: "28195251cbebea8e"
  ref: "https://github.com/lemmaoracle/posts/pull/180"
---

**この記事の結論**

- 受け取る側に必要なのは、キーそのものではなく「登録したキーの持ち主か」と「この操作を許しているか」の2つです
- 多くの場面は、公開鍵や HMAC の署名で足ります。証明が効くのは、配布済みの API キーをそのまま使い、サーバーが持つハッシュが漏れても、なりすまされないようにしたいときです
- 証明が正しいだけでは、実行を許せません。自分が発行した番号か、どの操作のためのものかを、受け取る側で突き合わせます

## キーは、相手のサーバー以外にも届いている

外部の協力会社や AI エージェントに、請求書を読む API を使ってもらうとします。よくある作り方は、API キーを1本渡し、リクエストのヘッダーに載せてもらう形です。

通信は TLS で守られています。それでも、復号したあとのキーは、ロードバランサー、API ゲートウェイ、エラー監視、デバッグ用のログを通ります。どこか1か所がヘッダーを記録していれば、そこに使えるキーが残ります。

ヘッダーに載せる OAuth の Bearer トークンの標準（[RFC 6750](https://www.rfc-editor.org/rfc/rfc6750)）も、持っている人なら誰でも使えることを前提に、保管と通信で漏らさないよう求めています。載せて送る限り、守る場所は通り道の数だけ増えます。

## ハッシュや署名で足りる場面

キーを守る方法は、証明だけではありません。先に、ほかの方法で足りるかを見ます。

| 困っていること                                       | 足りる方法                                                                                      | 残ること                                       |
| ---------------------------------------------------- | ----------------------------------------------------------------------------------------------- | ---------------------------------------------- |
| データベースが漏れたとき、キーまで漏れるのを避けたい | サーバーにはキーのハッシュだけを保存する                                                        | リクエストのたびに、キーは届く                 |
| キーを社内のどこに置くかを管理したい                 | シークレット管理のサービスを使う                                                                | 使うときは、相手にキーを送る                   |
| キーを送りたくない。仕組みは新しく作れる             | 公開鍵を登録し、リクエストに署名する（[RFC 9421](https://www.rfc-editor.org/rfc/rfc9421) など） | 相手ごとに鍵の組を作り、登録し直す             |
| キーを送りたくない。配布済みのキーは替えられない     | キーのハッシュを鍵にして、HMAC で署名する                                                       | サーバーが持つハッシュが漏れると、なりすませる |
| 上に加えて、ハッシュが漏れても、なりすまされたくない | ゼロ知識証明                                                                                    | 証明を作る時間がかかる                         |

4行目までで済むなら、そちらのほうが軽く、運用の知見も多くあります。

証明の出番は最後の行です。「登録されたハッシュの元になるキーを知っている」ことを、キーを見せずに示せます。HMAC と違い、ハッシュだけを手に入れても証明は作れません。

使えるのは、サーバーがキーの SHA-256（ソルトなし）を持っていて、キーが64文字の場合です。bcrypt などで保存している場合や、接頭辞が付いて長さが違うキーには、この回路はそのままでは使えません。

## 流れ：番号を受け取り、証明を返す

登場するのは、API を使う側と、確かめる側の2者です。

1. 使う側が「請求書を読みたい」と、操作の名前を伝える
2. 確かめる側が、一度きりの番号を発行し、どの操作のためのものかを控えておく
3. 使う側が、キーと番号から手元で証明を作る
4. 確かめる側が、証明と控えを突き合わせ、許した操作なら実行する

相手に届くのは、証明、番号、そして nullifier と呼ぶ値です。nullifier は、キーのハッシュと番号から計算した値で、番号が変わるたびに別の値になります。キーも、キーのハッシュも送りません。

## 使う側：キーは手元で使う

```bash
npm install @lemmaoracle/seal poseidon-lite
```

```ts
// client.mjs
import * as seal from "@lemmaoracle/seal";

export const proveKey = (secret, nonce) => seal.prove({ secret, nonce });
```

`secret` は64文字（ASCII）の API キーです。回路の入力の長さが決まっているため、ほかの長さではエラーになります。32バイトの乱数を16進数で書いたキーなら、そのまま使えます。

回路のファイル（約36MB）は、起動して最初の証明を作るときに取得し、メモリに置きます。回路の情報は、証明のたびに Lemma のサーバーへ問い合わせます。このとき、キーと番号は送りません。Lemma のアカウントも API キーも要りません。

## 確かめる側：4つを順に突き合わせる

```ts
// verifier.mjs
import { createHash, randomBytes } from "node:crypto";
import * as seal from "@lemmaoracle/seal";
import { poseidon3 } from "poseidon-lite";

export const sha256 = (s) => createHash("sha256").update(s).digest("hex");

// 登録簿：キーのハッシュと、そのキーに許した操作
const registry = [];
export const register = (keyHash, scopes) => registry.push({ keyHash, scopes });

// 発行した番号：どの操作のためのものか、いつまで有効か
const challenges = new Map();
export const issueChallenge = (operation) => {
  const nonce = BigInt("0x" + randomBytes(31).toString("hex")).toString();
  challenges.set(nonce, { operation, expiresAt: Date.now() + 5 * 60_000 });
  return nonce;
};

const nullifierOf = (keyHash, nonce) =>
  poseidon3([
    BigInt("0x" + keyHash.slice(0, 32)),
    BigInt("0x" + keyHash.slice(32)),
    BigInt(nonce),
  ]).toString();

export const authorize = async (sealProof) => {
  // 1. 証明が正しいか
  const verified = await seal.verify(sealProof);
  if (!verified) return { ok: false, reason: "proof" };

  // 2. 自分が発行した番号か（一度きり・期限内）
  const challenge = challenges.get(verified.nonce);
  challenges.delete(verified.nonce);
  if (!challenge || challenge.expiresAt < Date.now())
    return { ok: false, reason: "challenge" };

  // 3. 登録したキーのどれかと一致するか
  const entry = registry.find(
    (e) => nullifierOf(e.keyHash, verified.nonce) === verified.nullifier,
  );
  if (!entry) return { ok: false, reason: "unknown key" };

  // 4. そのキーに、この操作を許しているか
  return entry.scopes.includes(challenge.operation)
    ? { ok: true, operation: challenge.operation }
    : { ok: false, reason: "scope" };
};
```

証明の検証は1だけです。2から4は、ふつうの照合です。

1だけで実行を許すと、使い終わった証明の再送も、登録していないキーで作った証明も通ります。どちらも、証明としては正しいからです。

操作の名前は、証明と一緒に受け取るのではなく、番号を発行したときの控えから読みます。「請求書を読む」ために作った証明を、「支払いを登録する」に使い回されないようにするためです。

## 通らないことを確かめる

`invoices:read` だけを許したキーで、次の5つを試します。

```ts
// run.mjs
import { randomBytes } from "node:crypto";
import { proveKey } from "./client.mjs";
import { authorize, issueChallenge, register, sha256 } from "./verifier.mjs";

const secret = randomBytes(32).toString("hex");
const otherSecret = randomBytes(32).toString("hex");
register(sha256(secret), ["invoices:read"]);

const request = (key, operation) => proveKey(key, issueChallenge(operation));

const proof = await request(secret, "invoices:read");
console.log("許した操作", await authorize(proof));
console.log("同じ証明の再送", await authorize(proof));
console.log(
  "許していない操作",
  await authorize(await request(secret, "payments:write")),
);
console.log(
  "登録していないキー",
  await authorize(await request(otherSecret, "invoices:read")),
);

const fresh = await request(secret, "invoices:read");
const [nullifier, nonce] = fresh.publicSignals;
const altered = [nullifier, (BigInt(nonce) + 1n).toString()];
console.log(
  "番号の書き換え",
  await authorize({ ...fresh, publicSignals: altered }),
);

process.exit(0);
```

`node run.mjs` の結果です。

```text
許した操作 { ok: true, operation: 'invoices:read' }
同じ証明の再送 { ok: false, reason: 'challenge' }
許していない操作 { ok: false, reason: 'scope' }
登録していないキー { ok: false, reason: 'unknown key' }
番号の書き換え { ok: false, reason: 'proof' }
```

通ったのは1つで、残りの4つは別々の理由で止まりました。

## 毎回のリクエストには向かない

手元の Mac（Node.js 26、`@lemmaoracle/seal` 0.3.9）では、証明を1つ作るのに約2.7秒かかりました。最初の1回は、回路のファイルの取得を含めて約5〜7秒です。確かめる側の処理は、4つの突き合わせを合わせて0.02〜0.03秒でした。1台で数回動かした値なので、目安として見てください。

毎回の API 呼び出しに付けるには重すぎます。使うなら、次のどちらかです。

- **接続の始めに1回。** 通ったら、期限の短いトークンを発行し、そのあとはトークンで呼び出す
- **大事な操作の前に1回。** 支払いの登録や権限の変更など、数秒待っても確かめたい操作に絞る

## このコードで確かめられないこと

- **キーを使ったのが本人か。** 示せるのは、証明を作った側がキーを知っていることです。キーが盗まれていれば、盗んだ側の証明も通ります。登録簿から外す手順は、別に要ります
- **登録した権限が正しいか。** 登録簿に広すぎる権限を書けば、そのとおりに通ります
- **誰が送ってきたか。** 証明は、送り先や通信路に結び付いていません。偽の API が本物の番号を取り次いだり、通り道で証明を先に使ったりすれば、通ってしまいます。証明は、本物だと分かっている接続先にだけ、TLS で送ります
- **リクエストの中身。** 番号に結び付けたのは、操作の名前だけです。金額や宛先は、通り道で差し替えられても、この証明では気づけません。中身まで縛りたいなら、本文のダイジェストを含めて署名する方法（RFC 9421 と Content-Digest など）が向いています
- **どのキーかを、確かめる側に隠すこと。** 確かめる側は登録簿と突き合わせるので、どのキーかは分かります。分からないのは、登録簿を持たない通り道の側です
- **回路のファイルが本物か。** キーを入力する回路のファイルは、実行時に取得します。いまの SDK は中身のハッシュを照合しないので、配る側を信頼することになります

本番で使う前に、次の4つを済ませます。

- 番号の控えを `Map` ではなく共有の保存先に置き、読み取りと削除を1回の操作で行う。サーバーが複数台あると、同じ証明が2台で同時に通るおそれがあります
- 番号の発行に回数の制限を付け、期限の切れた控えを消す
- 切り替えた相手については、キーをヘッダーで受け付けるのをやめる。残しておくと、漏れたキーがそのまま使えます
- 推測しやすい文字列をキーに使っているなら、先に乱数のキーへ替える

## 最初に見るところ

まず、API ゲートウェイとエラー監視のログを開き、`Authorization` ヘッダーが残っていないかを確かめてください。残っていれば、記録から外す設定が先です。証明を入れなくても、今日できます。

そのうえで、キーを渡している相手を並べ、「署名に替えられる相手」と「配布済みのキーを使い続け、ハッシュの漏えいにも備えたい相手」に分けます。証明を試すのは、後者の中の、大事な操作1つからで十分です。

Lemma のダッシュボードには、同じ仕組みのログインが入っています。アカウントとキーを作ったあとは、キーを送らずにログインできることを、画面で試せます。

[ダッシュボードで試す →](https://dashboard.lemma.workers.dev/signin)

## Resources

- The OAuth 2.0 Authorization Framework: Bearer Token Usage — [RFC 6750](https://www.rfc-editor.org/rfc/rfc6750)
- HTTP Message Signatures — [RFC 9421](https://www.rfc-editor.org/rfc/rfc9421)
- `@lemmaoracle/seal` — [npm](https://www.npmjs.com/package/@lemmaoracle/seal)

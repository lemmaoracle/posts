---
slug: "check-api-scope-without-sending-key"
date: "2026.12.29"
category: "Technical"
audience: technical
section: "Essays"
title: "API キーを渡さずに、権限だけ確かめる — ハッシュや署名で足りる場面、証明が要る場面"
ogTitle: "API キーを渡さずに、権限だけ確かめる"
abstract: "API キーをヘッダーに載せると、ロードバランサーや API ゲートウェイ、ログにもキーが渡ります。サーバーが知りたいのは、この操作を許可してよい相手かどうかだけです。キーを送らずに権限を確かめる実装を、npm パッケージと動作確認済みのコードで解説します。ハッシュや署名で足りるケースと、ゼロ知識証明が要るケースも整理します。"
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
  - label: "ゼロ知識で事実を証明する（Lemma ドキュメント）"
    href: "https://lemma.frame00.com/ja/docs/guides/prove-facts-with-zero-knowledge/"
factCheck:
  by: "Claude Sonnet 5.6"
  at: "2026.12.29"
  rev: "610fa1e63acb69e5"
  ref: "https://github.com/lemmaoracle/posts/pull/180"
---

**TL;DR**

- API キーを送らなくても、権限は確かめられる
- 多くの場合は、公開鍵や HMAC の署名で足りる
- 証明が要るのは、発行済みのキーを替えず、ハッシュ漏えいにも備えるとき
- 証明の検証に加えて、nonce・キー・権限もサーバー側で確かめる

## なぜ API キーを渡さないほうがよいのか

API キーは、渡した先から漏れることがあります。2026年12月には、国内のクラウドサービスが不正アクセスを受け、利用企業が連携のために登録していた API キーなどの認証情報が漏えいしたと[公表されました](https://www.oro.com/ja/pressrelease/2026/2026120902.html)。

自社の管理に問題がなくても、キーを置いた先や通る先で漏れれば、第三者に使われるおそれがあります。この記事で扱うのは、リクエストのたびにキーが通る先を減らす方法です。クラウドサービスへの登録のように、相手がキーそのものを持つ必要がある場合の漏えいは、この方法では防げません。

## API キーは、相手のサーバー以外にも渡っている

外部の協力会社や AI エージェントに、請求書を読む API を使ってもらうとします。よくあるのは、API キーを1本発行し、リクエストヘッダーに載せてもらう形です。

通信は TLS で暗号化されています。ただし、復号したあとのキーは、ロードバランサー、API ゲートウェイ、エラー監視、デバッグログを通ります。どれか1つでもヘッダーを記録していれば、有効なキーがそこに残ります。

OAuth の Bearer トークンの仕様（[RFC 6750](https://www.rfc-editor.org/rfc/rfc6750)）も、持っていれば誰でも使えることを前提に、保管時と通信時の保護を求めています。キーを送る限り、キーに触れるコンポーネントはすべて保護の対象になります。

## ハッシュや署名で足りるケース

証明を使う前に、ほかの方法で足りるかを確認します。

| やりたいこと                                       | 足りる方法                                                                                      | 残る課題                                       |
| -------------------------------------------------- | ----------------------------------------------------------------------------------------------- | ---------------------------------------------- |
| DB が漏えいしても、キーは漏らしたくない            | サーバーにはキーのハッシュだけを保存する                                                        | リクエストのたびにキーが届く                   |
| 社内でのキーの置き場所を管理したい                 | シークレット管理サービスを使う                                                                  | 使うときにキーを送る                           |
| キーを送りたくない。仕組みは新しく作れる           | 公開鍵を登録し、リクエストに署名する（[RFC 9421](https://www.rfc-editor.org/rfc/rfc9421) など） | 相手ごとに鍵ペアの生成と登録が要る             |
| キーを送りたくない。発行済みのキーは替えられない   | キーのハッシュを鍵にして、HMAC で署名する                                                       | サーバー側のハッシュが漏れると、なりすまされる |
| 上に加えて、ハッシュが漏れてもなりすましを防ぎたい | ゼロ知識証明                                                                                    | 証明の生成に時間がかかる                       |

上の4つで足りるなら、そちらを選んでください。軽く、運用の知見も豊富です。

証明が要るのは最後の行です。「登録済みのハッシュの元になるキーを知っている」ことを、キーを見せずに示せます。HMAC と違い、ハッシュを手に入れただけでは証明を作れません。

使えるのは、サーバーがキーの SHA-256（ソルトなし）を持ち、キーが64文字の場合です。bcrypt などで保存したキーや、プレフィックス付きで長さが違うキーには、この記事で使う回路（何を証明するかを定めたプログラム）をそのまま使えません。

## 処理の流れ：nonce を受け取り、証明を返す

登場するのは、API を呼ぶクライアントと、検証するサーバーです。

1. クライアントが、実行したい操作（例：請求書の読み取り）を伝える
2. サーバーが nonce を発行し、対象の操作とひも付けて保存する
3. クライアントが、キーと nonce から手元で証明を生成する
4. サーバーが証明を検証し、保存した内容と突き合わせて、許可した操作なら実行する

サーバーに届くのは、証明、nonce、nullifier の3つです。nullifier はキーのハッシュと nonce から計算する値で、nonce ごとに変わります。キーも、キーのハッシュも送りません。

## クライアント側：キーは手元で使う

証明の生成と検証には、npm パッケージの [@lemmaoracle/seal](https://www.npmjs.com/package/@lemmaoracle/seal) を使います。

```bash
npm install @lemmaoracle/seal poseidon-lite
```

```ts
// client.mjs
import * as seal from "@lemmaoracle/seal";

export const proveKey = (secret, nonce) => seal.prove({ secret, nonce });
```

`secret` は64文字（ASCII）の API キーです。回路の入力長が固定なので、ほかの長さではエラーになります。32バイトの乱数を16進数にしたキーなら、そのまま使えます。

回路のファイル（約36MB）は、プロセスを起動して最初に証明を生成するときに取得し、メモリに保持します。回路のメタデータは、証明のたびに Lemma のサーバーから取得します。どちらの通信でも、キーと nonce は送りません。Lemma のアカウントも API キーも不要です。

## サーバー側：4つを順に確かめる

```ts
// verifier.mjs
import { createHash, randomBytes } from "node:crypto";
import * as seal from "@lemmaoracle/seal";
import { poseidon3 } from "poseidon-lite";

export const sha256 = (s) => createHash("sha256").update(s).digest("hex");

// レジストリ：キーのハッシュと、許可した操作
const registry = [];
export const register = (keyHash, scopes) => registry.push({ keyHash, scopes });

// 発行した nonce：対象の操作と有効期限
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
  // 1. 証明は有効か
  const verified = await seal.verify(sealProof);
  if (!verified) return { ok: false, reason: "proof" };

  // 2. 自分が発行した nonce か（1回限り・期限内）
  const challenge = challenges.get(verified.nonce);
  challenges.delete(verified.nonce);
  if (!challenge || challenge.expiresAt < Date.now())
    return { ok: false, reason: "challenge" };

  // 3. 登録済みのキーと一致するか
  const entry = registry.find(
    (e) => nullifierOf(e.keyHash, verified.nonce) === verified.nullifier,
  );
  if (!entry) return { ok: false, reason: "unknown key" };

  // 4. そのキーに、この操作を許可しているか
  return entry.scopes.includes(challenge.operation)
    ? { ok: true, operation: challenge.operation }
    : { ok: false, reason: "scope" };
};
```

ゼロ知識証明の検証は1だけで、2〜4は通常の突き合わせです。

1だけで実行を許可すると、使用済みの証明の再送も、未登録のキーで作った証明も通ります。どちらも、証明としては有効だからです。

操作名は、証明と一緒に受け取らず、nonce の発行時に保存したものを使います。請求書の読み取り用に作った証明を、支払いの登録に使い回されないようにするためです。

## 拒否されることを確かめる

`invoices:read` だけを許可したキーで、5つのケースを試します。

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
console.log("許可した操作", await authorize(proof));
console.log("同じ証明の再送", await authorize(proof));
console.log(
  "許可していない操作",
  await authorize(await request(secret, "payments:write")),
);
console.log(
  "未登録のキー",
  await authorize(await request(otherSecret, "invoices:read")),
);

const fresh = await request(secret, "invoices:read");
const [nullifier, nonce] = fresh.publicSignals;
const altered = [nullifier, (BigInt(nonce) + 1n).toString()];
console.log(
  "nonce の書き換え",
  await authorize({ ...fresh, publicSignals: altered }),
);

process.exit(0);
```

`node run.mjs` の実行結果です。

```text
許可した操作 { ok: true, operation: 'invoices:read' }
同じ証明の再送 { ok: false, reason: 'challenge' }
許可していない操作 { ok: false, reason: 'scope' }
未登録のキー { ok: false, reason: 'unknown key' }
nonce の書き換え { ok: false, reason: 'proof' }
```

通ったのは1つだけです。残りの4つは、それぞれ別の理由で拒否されました。

## 毎回のリクエストには向かない

手元の Mac（Node.js 26、`@lemmaoracle/seal` 0.3.9）では、証明の生成に約2.7秒かかりました。初回は、回路のファイルの取得を含めて約5〜7秒です。サーバー側の処理は、4つ合わせて0.02〜0.03秒でした。1台で数回実行した値なので、目安として見てください。

API を呼ぶたびに使うには重すぎます。使いどころは次の2つです。

- **セッションの開始時に1回。** 通ったら有効期限の短いトークンを発行し、以降はトークンで呼び出す
- **重要な操作の直前に1回。** 支払いの登録や権限の変更など、数秒待っても確かめたい操作に絞る

## このコードで確かめられないこと

- **キーを使ったのが本人か。** 示せるのは、証明を作った側がキーを知っていることだけです。キーが盗まれていれば、盗んだ側の証明も通ります。キーを失効させる手順は別に用意します
- **登録した権限が適切か。** レジストリに広すぎる権限を登録すれば、そのまま通ります
- **誰が送ってきたか。** 証明は、送信先や通信経路にひも付いていません。偽の API が本物の nonce を中継したり、プロキシなどの中継点が証明を先に使ったりすれば、通ってしまいます。証明は、本物だと分かっている接続先にだけ、TLS で送ります
- **リクエストの中身。** nonce にひも付くのは操作名だけです。金額や宛先を途中で書き換えられても、この証明では検知できません。中身も守るなら、本文のダイジェストを含めて署名する方法（RFC 9421 と Content-Digest など）が向いています
- **どのキーかを、サーバーに隠すこと。** サーバーはレジストリと突き合わせるので、どのキーかが分かります。分からないのは、レジストリを持たないゲートウェイやログの側です
- **回路のファイルが本物か。** キーを入力する回路のファイルは、実行時に取得します。現在の SDK はファイルのハッシュを検証しないため、配布元を信頼することになります

本番で使う前に、次の4つに対応してください。

- nonce は `Map` ではなく共有ストアに保存し、読み取りと削除をアトミックに行う。サーバーが複数台あると、同じ証明が2台で同時に通るおそれがあります
- nonce の発行にレート制限をかけ、期限切れの nonce を削除する
- 移行が済んだ相手については、ヘッダーでのキーの受け付けをやめる。残しておくと、漏れたキーがそのまま使えます
- 推測しやすい文字列をキーにしている場合は、先に乱数のキーへ替える

## まず確認すること

API ゲートウェイとエラー監視のログに、`Authorization` ヘッダーが残っていないかを確認してください。残っていれば、記録から除外する設定が先です。証明を導入しなくても、今日できます。

次に、キーを発行した相手を「署名に移行できる相手」と「発行済みのキーを使い続け、ハッシュの漏えいにも備えたい相手」に分けます。証明は、後者の重要な操作1つから試せば十分です。

Lemma のダッシュボードのログインも、同じ仕組みです。アカウントとキーを作ると、キーを送らずにログインする流れを画面で試せます。

[ダッシュボードで試す →](https://dashboard.lemma.workers.dev/signin)

## 参考資料

- Lemma で使える回路と、証明の仕組み — [ゼロ知識で事実を証明する（Lemma ドキュメント）](https://lemma.frame00.com/ja/docs/guides/prove-facts-with-zero-knowledge/)
- コミットメントと証明の仕様 — [Lemma 仕様（Lemma ドキュメント）](https://lemma.frame00.com/ja/docs/specs/)
- OAuth 2.0 の Bearer トークンの使い方（英語） — [RFC 6750](https://www.rfc-editor.org/rfc/rfc6750)
- HTTP メッセージ署名（英語） — [RFC 9421](https://www.rfc-editor.org/rfc/rfc9421)

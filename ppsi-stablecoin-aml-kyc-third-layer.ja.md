---
slug: "ppsi-stablecoin-aml-kyc-third-layer"
date: "2026.05.15"
category: "Solutions"
audience: business
industries: [finance, developers]
coverPhoto: /assets/covers/ppsi-stablecoin-aml-kyc-third-layer.jpg
section: "Essays"
title: "x402 に第3層を足す — ステーブルコイン事業者の選択肢"
cover: "assets/cover-industry.png"
abstract: "ステーブルコインを扱う事業者にとっての「Layer 3」 — エージェント決済における顧客理解を、データを送らずに証明する設計。米国 PPSI 規則案・EU MiCA 対応を含む複数ユースケースを、Lemma の ZK 属性証明で単一基盤に統合する選択肢。"
tags:
  - ppsi
  - genius-act
  - stablecoin
  - kyc-aml
  - x402
  - payments
  - zk-proof
  - compliance
---

x402 を採用したエージェント決済スタックは、署名検証と支出制御まで揃いました。残されているのは「顧客理解」の層で、誰が誰に支払っているかを、原データを送らずに証明する仕組みです。2026年4月に米財務省（FinCEN・OFAC）が公表した PPSI NPRM — Permitted Payment Stablecoin Issuer 向け規則案 — は、ステーブルコイン発行者にこの層への対応を求める内容になっています。Lemma の ZK 属性証明レイヤーは、x402 + AWS Bedrock AgentCore Payments の上に補完的に乗る形で Layer 3 を埋め、PPSI 対応・A2A エージェント決済・規制監査証跡など複数のユースケースを単一基盤で実装可能にします。

規制は発行者に向けられます。しかし、その実装は、現場で属性を扱う委譲先で行われます。

_事実関係は 2026-05-12 時点のものです。preview scope や法令解釈は今後変動しうる点をご承知おきください。_

---

## 1. PPSI NPRM と x402 スタックの現在地

ステーブルコインを扱う事業者の視点で、規制と技術の両面の動きを概観します。

### 規制側 — PPSI NPRM

FinCEN（米財務省金融犯罪取締ネットワーク）と OFAC（外国資産管理局）が、GENIUS Act の下で stablecoin 発行者に対する AML/CFT および制裁プログラム要件を実装するための共同 NPRM を 2026-04-08 に公表しました。読み手にとって重要な日付は2つあります。**コメント期限が 2026-06-09**、**最終規則は公布から12ヶ月後に発効する見込み**です。

NPRM の中核は、PPSI を Bank Secrecy Act 上の financial institution として扱うことにあります。issuer に求められる主な要件は以下です:

- **顧客識別および顧客デューデリジェンス（CIP / CDD）**: 顧客の本人確認、リスク評価、ベネフィシャル・オーナーの特定。
- **疑わしい取引の届出（SAR）**: 規定の閾値および typology に該当する取引の継続的モニタリングと報告。
- **記録保持**: 取引記録および顧客書類の保管。
- **OFAC sanctions compliance program**: 上級管理職のコミットメント、リスク評価、内部統制、テスト・監査、トレーニングの5要素。

ここで規則案の特徴として読み取れるのは、これらの義務が「stablecoin の発行体それ自体」に課される設計になっている点です。

### 技術側 — x402 決済スタック

エージェント駆動の決済スタックは、過去6ヶ月で急速に層を重ねてきました。3層構造で整理します。

| 層      | 役割                                                         | 現状（2026-05時点）            | 提供主体                                                      |
| ------- | ------------------------------------------------------------ | ------------------------------ | ------------------------------------------------------------- |
| Layer 1 | HTTP 層の決済プロトコル、署名検証                            | 仕様確立、SDK 脆弱性は修正済み | x402 Foundation / Coinbase / Cloudflare                       |
| Layer 2 | spending limits、audit trail、wallet 連携                    | preview として稼働             | AWS Bedrock AgentCore Payments（Coinbase CDP / Stripe Privy） |
| Layer 3 | AML/KYC 属性、CDD、beneficial ownership、OFAC スクリーニング | preview scope 外、上位委譲     | 発行者・MSB・採用企業（PPSI 下では実装が求められる立場）      |

このスタックを構成する各プレイヤーの役割を整理すると、以下の通りです。

- **x402 Foundation** — プロトコル仕様（HTTP 402 Payment Required を核とする決済プロトコル）
- **Coinbase** — CDP wallet、SDK、x402 の共同推進
- **Stripe** — Privy wallet、AgentCore Payments の共同開発
- **AWS** — Bedrock AgentCore Payments による operational layer（spending limits / audit trail / wallet 連携）
- **Lemma** — attribute proof レイヤー（x402 のリクエストに付ける HTTP ヘッダーで動作）

この5者の組み合わせで、「決済プロトコル → 支出ガバナンス → 顧客理解」までを一貫して扱うスタックが成立します。Layer 1 と Layer 2 が決済プラットフォーム側でカバーされ、Layer 3 が上位委譲されている設計は、決済自動化と顧客理解が本来別の関心事であることを反映した、合理的なアーキテクチャ分業といえます。決済プラットフォームが KYC を内包すると、ベンダーロックインや管轄問題を生むためです。

ただし PPSI NPRM が施行されると、その委譲先（ステーブルコイン発行者・MSB ライセンスを持つ採用企業・middleware 提供者）が、自身の AML/CFT プログラムの一部として、エージェント経由の取引にも CDD と SAR を適用する立場になります。

---

## 2. 委譲先の責任 — 米国法律事務所の解釈

PPSI NPRM が委譲モデルに与える影響については、Lemma 独自の解釈ではなく、米国の主要法律事務所が公開している分析を参照することをおすすめします。

- **Mayer Brown**: issuer が直接顧客と接していない場合（典型的にはエージェント・middleware を介する場合）であっても、issuer が自身のリスク評価に基づいて取引監視と CDD を実装する必要があると指摘しています。
- **Holland & Knight**: エージェント駆動取引が増加する局面では、issuer が間接的な顧客アクセス経路についても明示的なリスク評価と controls を設けることが期待されると分析しています。
- **Fried Frank・PwC**: 委譲モデル下で issuer が間接的取引にも責任を負う構造を、別の角度から確認しています。

複数の独立した法的解釈が、Layer 3（顧客理解の属性）を委譲先である issuer・MSB・採用企業のいずれかが担う方向を示している、と読むことができます。具体的に何をどこまで実装すべきかは、各事業者が自社の法務・コンプライアンス体制と照らして判断する領域です。

本記事では、この判断を踏まえて選択肢のひとつとなる技術アーキテクチャを次節で示します。

---

## 3. Lemma 導入で Layer 3 を埋める

Layer 3 が満たすべき要件と、Lemma の attribute proof レイヤーがどう応えるかを、順にご紹介します。

### Layer 3 が満たすべき要件

- エージェント／その背後の主体が KYC を通過していることの証明
- 必要に応じて beneficial ownership・国籍・制裁リスト非掲載の属性
- これらを取引ごとに送付すること自体は privacy 上のコスト（PII を全送信するのは違法・実務的に不可）
- ゆえに **属性証明（attribute proof）** が必要となります — 「この主体は KYC を通過している」「制裁リストに含まれていない」を、原データを送らずに証明する仕組みです

### Lemma の ZK 属性証明レイヤー

Lemma が提供しているのは、まさにこの Layer 3 の attribute proof レイヤーです。BBS+ 署名による選択的開示で、issuer が要求する属性のみを HTTP 層に乗せて送付する仕組みになっています。仕様上の特徴は以下の通りです:

- **ウォレット非依存**: 証明は、支払いのリクエストに HTTP ヘッダーとして付けます。特定のウォレット製品には依存しません
- **HTTP 層完結**: チェーン上の追加検証を必須としません。発行者または検証者は属性 proof を HTTP Header から取り出して検証します
- **選択的開示**: 「KYC 済み」だけを開示することも、「KYC 済み + 居住国 + 制裁リスト非掲載」のように属性集合を指定することも可能です
- **PPSI 要件との対応**: CDD・beneficial ownership・OFAC スクリーニングのいずれもが、属性として表現可能です

### 実装例：支払いのリクエストに KYC の証明を付ける

登場するのは、本人確認をした事業者（発行者）、支払う側のエージェント、受け取る側の3者です。公開中の npm パッケージだけで実装できます。

**1. 発行者が、確認した結果に署名する**

```ts
import { create, disclose } from "@lemmaoracle/sdk";

// signed は、支払う側に安全な方法で渡す
const signed = await disclose.sign(create({ apiKey: "" }), {
  messages: disclose.payloadToMessages({
    name: "Alice Example",
    country: "JP",
    kyc_verified: true,
    ofac_clear: true,
    valid_until: 1830297600,
    wallet: walletAddress.toLowerCase(),
  }),
  secretKey: issuerSecretKey,
  header: new TextEncoder().encode("kyc-v1"),
  issuerId: "kyc-provider",
});
```

支払いに使うウォレットのアドレスと有効期限も、署名の対象に含めます。証明が別のウォレットで使い回されることや、古い確認結果が使われ続けることを防ぐためです。

**2. 支払う側が、必要な属性だけを見せて支払う**

```ts
import { disclose } from "@lemmaoracle/sdk";
import { ExactEvmScheme } from "@x402/evm/exact/client";
import { wrapFetchWithPayment, x402Client } from "@x402/fetch";

// 氏名と国籍は渡さず、4つの属性だけを見せる
const proof = await disclose.createProof({
  signed,
  attributes: ["kyc_verified", "ofac_clear", "valid_until", "wallet"],
});

const client = new x402Client().register(
  "eip155:84532",
  new ExactEvmScheme(account),
);
const response = await wrapFetchWithPayment(fetch, client)(
  "https://api.example.com/report",
  {
    headers: {
      "X-Lemma-Attributes": Buffer.from(JSON.stringify(proof)).toString(
        "base64",
      ),
    },
  },
);
```

**3. 受け取る側が、決済の前に検証する**

```ts
import { create, disclose, type SelectiveDisclosure } from "@lemmaoracle/sdk";
import type { MiddlewareHandler } from "hono";
import { decodePaymentSignatureHeader } from "@x402/core/http";

const lemma = create({ apiKey: process.env.LEMMA_API_KEY ?? "" });

type TrustedIssuer = { publicKey: string; header: string; count: number };

// paymentMiddleware の前に置く。支払いのないリクエストは通し、402 を返させる
export const requireAttributes =
  (issuer: TrustedIssuer): MiddlewareHandler =>
  async (c, next) => {
    const payment = c.req.header("PAYMENT-SIGNATURE");
    if (!payment) return next();

    const ok = await check(
      issuer,
      payment,
      c.req.header("X-Lemma-Attributes"),
    ).catch(() => false);
    return ok ? next() : c.json({ error: "attribute proof required" }, 403);
  };

const check = async (
  issuer: TrustedIssuer,
  payment: string,
  header?: string,
) => {
  if (!header) return false;
  const sent: SelectiveDisclosure = JSON.parse(
    Buffer.from(header, "base64").toString(),
  );

  // リクエスト内の鍵は使わず、信頼する発行者の鍵で検証する
  const proven = await disclose.verifyProof(
    lemma,
    disclose.fromSelectiveDisclosure({ ...sent, ...issuer }),
  );
  if (!proven) return false;

  const { authorization } = decodePaymentSignatureHeader(payment).payload as {
    authorization?: { from?: string };
  };
  const a = sent.attributes;
  return (
    a["kyc_verified"] === "true" &&
    a["ofac_clear"] === "true" &&
    Number(a["valid_until"]) > Date.now() / 1000 &&
    a["wallet"] === authorization?.from?.toLowerCase()
  );
};
```

これを、x402 の `paymentMiddleware` より前に置きます。`publicKey`・`header`・`count`（署名した属性の数）は、あらかじめ発行者から受け取った値です。

```ts
app.use("/report", requireAttributes({ publicKey, header, count })); // 先に属性を確かめる
app.use("/report", paymentMiddleware(routes, server));
```

Base Sepolia 向けの設定で、ファシリテーター（支払いの検証と決済を行うサービス）を模擬にして動作を確認しました。正しい証明では支払いが通ります。証明がない、別のウォレットで使い回した、値を書き換えた、発行者が違う、期限が切れている、といったリクエストは、決済の前に 403 で止まります。

導入するときは、次の点を確認してください。

- **証明が示すのは、発行者がその内容に署名したことです。** 本人確認そのものが正しいかは、発行者の業務に依存します。どの発行者を信頼するかは、受け取る側が決めます
- **検証には、発行者から先に受け取った鍵を使います。** 届いた証明には公開鍵も入っています。そのまま `verifyProof` に渡すと、送り手が用意した鍵で検証することになります。`publicKey`・`header`・`count` は、必ず手元の値で上書きします
- **ウォレットは、支払いの署名に含まれる支払元と比べます。** 支払いの署名そのものは、続く `paymentMiddleware` がファシリテーターを通じて検証します。属性の確認だけで処理を終えず、必ず両方を通します
- **期限の前に確認結果が変わることがあります。** この例は失効を確認しません。制裁リストのように変わりうる属性は、有効期限を短くするか、失効の確認を加えます
- **`X-Lemma-Attributes` は、この例のために付けた名前です。** 仕様で決まったヘッダー名ではないので、支払う側と受け取る側で名前をそろえます
- **この例は、EVM の `exact` 方式（EIP-3009）の支払いを対象にしています。** ほかの方式では、支払元のアドレスを取り出す部分を変更します

### x402 + AgentCore Payments + Lemma で広がるユースケース

x402 のプロトコル、AgentCore Payments の支出ガバナンス、Lemma の attribute proof を組み合わせることで、ステーブルコインを扱う事業者の複数のワークフローを単一基盤で支えられます。

- **規制対応（PPSI / MiCA）**: x402 の決済フローに attribute proof Header を載せることで、KYC・OFAC スクリーニング結果を原データ共有なしに連携相手へ証明
- **A2A エージェント決済**: AgentCore Payments の支出ガバナンス上で、取引相手のエージェント権限・属性も HTTP 層で検証
- **オンボーディング**: ベンダー・パートナー・顧客の属性を、各組織が独自に保持しながら、必要な属性のみを共有
- **規制報告・監査対応**: x402 + AgentCore Payments の取引証跡に attribute proof を組み合わせ、改ざん不能な形で長期保管し、規制当局・第三者監査に対する説明責任を支える

PPSI 対応という直近の必要性を契機に、x402 + AgentCore Payments + Lemma の組み合わせで複数のユースケースを段階的に展開できる構成として、ご活用いただけます。

---

## 4. EU MiCA との同時対応も視野に

米国の PPSI NPRM と並行して、EU MiCA も 2026-07-01 に grandfathering 期間が終了します。以降、非ライセンス CASP は EU 域内でのサービス提供が違法となります。MiCA も stablecoin issuer に対して、1:1 reserve・AML/KYC・定期 audit・取引報告を要求しており、issuer が顧客理解を行う必要性は米欧で重なっています。

Lemma の ZK 属性証明レイヤーは、米国 PPSI と EU MiCA の両方で要求される顧客理解の枠組みを、単一の attribute proof レイヤーで対応できる設計になっています。米国市場と欧州市場の両方を視野に入れる事業者にとって、規制対応コストの圧縮につながります。

---

## 5. まとめ

- 2026年4月の PPSI NPRM は、stablecoin 発行者に Bank Secrecy Act 上の AML/CFT 義務を課す内容です。同月の AWS Bedrock AgentCore Payments preview を含む x402 決済スタックは、Layer 1・Layer 2 が揃った一方、Layer 3（KYC属性の証明）は scope 外として上位に委譲されています。
- 委譲先となるステーブルコイン発行者・MSB・採用企業にとっては、Layer 3 を自前で実装するか、第三者の attribute provider を組み込むかという選択を迫られる立場になります。具体的な義務範囲については §2 で参照した法律事務所の解釈をご確認ください。
- Lemma の ZK 属性証明レイヤーは、ウォレット非依存・HTTP 層完結・選択的開示で Layer 3 を埋める設計です。PPSI 対応に加え、A2A エージェント決済・オンボーディング・規制監査証跡など、複数のユースケースを単一基盤で実装できます。
- 米国 PPSI と EU MiCA の同時対応も、単一の attribute proof レイヤーで支えられる設計となっています。

---

PPSI 施行は、ステーブルコインを扱う事業者にとって、顧客理解の仕組みを再設計する契機となります。Lemma の ZK 属性証明レイヤーをご導入いただくことで、

- **PPSI が要求する CDD・OFAC スクリーニング** を、顧客データを共有することなく証明
- **A2A エージェント決済** における取引相手の権限・属性を、HTTP 層で検証
- **規制対応の監査証跡** を、改ざん不能な形で長期保管

といった複数のユースケースを、ひとつの基盤の上に構築できます。

**本記事の対象読者**:

- **ステーブルコイン発行者** — JPYC・Progmat・USDC・USDT 等
- **fintech・AI エージェント事業者** — x402 や AgentCore 経由で決済を扱う組織
- **採用企業のコンプライアンス担当者** — MSB ライセンスを持つ事業者
- **規制対応・リスク管理責任者** — PPSI / MiCA 対応の実装を検討中の方

PPSI 対応をきっかけに、それ以外の用途も含めて Lemma の導入をご検討中のステーブルコイン発行者・採用事業者様からのご相談をお待ちしております。原則 1 営業日以内にご返信いたします。

[**Talk to us →**](https://clubs.place/f/a21vFEzWwVzMREdDuPIQib92?topic=Lemma%EF%BC%9A%E3%82%A8%E3%83%B3%E3%82%BF%E3%83%BC%E3%83%97%E3%83%A9%E3%82%A4%E3%82%BA%E7%9B%B8%E8%AB%87)

_Built for decisions that matter._

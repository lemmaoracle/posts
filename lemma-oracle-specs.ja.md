---
slug: "lemma-oracle-specs"
date: "2026.02.24"
category: "Foundations"
title: "Lemma 仕様"
abstract: "暗号学的に検証された真実レイヤー。ゼロ知識証明・選択的開示・オンチェーン来歴により、AI が機密データ上で推論しながら、生コンテンツは暗号化されたまま保持されます。"
solution: none
tags:
  - verifiable-origin
  - provenance
  - zk-proof
  - selective-disclosure
---

> この記事は、Lemma の考え方を説明するものです。API の呼び方は、変わることがあります。最新の形は [ドキュメント](/ja/docs/) を見てください。

## Lemma 概要

Lemma は、機密コンテンツを露出させずに検証済みデータ上で AI が推論できる、数学的に保証された真実レイヤーです。あらゆる AI インタラクションを包む汎用ラッパーではなく、ミッションクリティカルなデータの、高信頼な記録と参照のレイヤーとして機能します。

AI エージェントは MCP 経由で Lemma にアクセスし、安全クリティカルなワークフロー、公正な権利管理、暗号学的に検証された事実に基づく正確な応答といったユースケースで信頼できるデータソースとして利用します。

### 主な機能とメリット

- データライフサイクル全体での完全な透明性により、監査可能性と信頼を確保。
- 改ざん耐性により、AI システムは常に完全性が保護されたデータを参照。
- 機密情報を暗号化したまま保持し、セキュリティと正確性を維持する強力なプライバシー保証。

### 技術的基盤

- **ゼロ知識証明**: 任意の JSON ドキュメント（契約、ログ、申請など）は暗号化されたまま、Lemma は特定の条件を満たすかどうかのみを証明します。ブロックチェーンと組み合わせることで、機密性、条件充足の主張、公開かつ改ざん検知可能な来歴を提供します。
- **選択的開示（BBS+）**: ドキュメントに署名し、ホルダーは文書全体が真正であることを証明しつつ、選択したフィールドのみを開示できます。これにより、ロールベースおよび当事者別の部分開示が、無関係なデータを漏らさず実現します。
- **コミットメント**: 各属性は暗号学的コミットメントとして保存され、復号なしにカテゴリや範囲への所属といったゼロ知識クエリを可能にします。選択的開示と組み合わせることで、適切な合意が整った場合にのみコンテンツを開示し、学習や推論に利用できます。

## 仕様サマリー

- **ドキュメントモデル**
  - W3C VC に限らず、任意の JSON ドキュメント（気象データ、KYC 結果、医療メトリクスなど）を扱う。
  - ドキュメントはクライアント側で、ホルダーの公開鍵に向けて暗号化する（ECIES：secp256k1 の ECDH + HKDF-SHA256 + AES-256-GCM）。`docHash` は暗号文の SHA3-256、`cid` は暗号文から手元で計算する CIDv1。暗号文そのものの保存（IPFS など）は、アプリケーション側で行う。Lemma に渡すのは `docHash` と `cid`（登録時に `attributes` を渡した場合は、その属性も）。
- **スキーマと正規化**
  - 各 `schemaId` ごとに `Raw`、`Norm`、および `normalize: Raw -> Norm` を定義し、比較と証明が正規化された属性空間（年齢や温度のバケット化など）で行われるようにする。
  - 正規化はクライアント側で実行。Lemma が信頼するのはコミットメント、ZK 証明、レジストリメタデータであり、正規化コードそのものではない。
- **コミットメントと ZK**
  - 正規化された属性は **Poseidon ベースのマークルツリー** でコミットされ、`commitmentRoot` および ZK のウィットネス/公開入力として使う属性ごとのコミットメントを生成する。
  - `commitments` オブジェクトには `scheme` フィールド（デフォルト: `"poseidon"`）が含まれ、コミットメントに使用するハッシュアルゴリズムを指定します。これにより将来の Poseidon2 などの他の ZK フレンドリーなハッシュへの移行が可能です。
  - 回路は、Lemma に登録されたものから選び、`circuitId` で指定する。回路のメタデータは、`circuitId` をスキーマ・公開入力・検証器（オン/オフチェーン）・成果物（IPFS/HTTPS 上の `wasm`、`zkey` など）に紐づける。用意された回路に無い条件は、Lemma が専用の回路を作る。現在の SDK が証明を生成できるのは、snarkjs の Groth16（BN254）と WHIR（KoalaBear）の回路。
- **選択的開示（BBS+）**
  - 発行者が BBS+（BLS12-381）で生ドキュメントに署名。ホルダーは選択した属性のみを開示する証明を作成。
  - 検証者は、開示された属性・証明・発行者の公開鍵から、開示された属性が署名済みドキュメントに含まれることを `disclose.verifyProof` で確かめる。Lemma は、証明の提出時に受け取った開示（`disclosure`）を記録し、クエリの結果として返す。
- **オンチェーン来歴とフック**
  - `LemmaRegistry` コントラクトは `docHash`、`commitmentRoot`、スキーマ ID のハッシュ、発行者/主体 ID のハッシュ、失効ルート、登録時刻を保存する。
  - ドキュメント登録時に、レジストリ呼び出しと同じ来歴（公開入力）を受け取るオプションのスマートコントラクトフックを実行可能。
- **アーキテクチャと信頼**
  - **5 層モデル**:
    1. **オンチェーン来歴**: `LemmaRegistry` が `docHash`、`commitmentRoot`、スキーマ、発行者/主体 ID（ハッシュ）、失効ルートを保存。ZK 証明の検証結果をオンチェーンに記録するときは、`LemmaProofSettlement` コントラクトが `ProofSettled` イベントを発行。
    2. **オフチェーンストレージ**: 暗号化ドキュメントの保存（IPFS など）はアプリケーション側で行う。`cid` と `docHash` の組は、登録時に Lemma に記録される。
    3. **コミットメント / ZK**: Poseidon のコミットメントと、ZK 証明の生成（SDK で手元）/検証（Lemma の API またはオンチェーンの検証器）のコンポーネント（snarkjs Groth16、WHIR）。
    4. **オラクルコア / レジストリ / クエリゲートウェイ**: ドキュメント登録、証明送信、検証済み属性クエリ、スキーマ/回路/ジェネレータ登録のための API エンドポイント。
    5. **クライアント / AI / RAG / dApps**: TypeScript SDK（`@lemmaoracle/sdk`）や MCP 経由で Lemma API を利用。
  - Lemma の信頼境界はクライアントコードを除外。ZK 証明、コミットメント、発行者署名、オンチェーンレジストリ/検証器の正当性に依存する。

---

## ユースケース

### DeFi プライベートレンディングと低担保ローン

- **課題:** DeFi は過担保に縛られ、オフチェーンの信用をオンチェーンで評価する手段がない。
- **解決策:** 借り手は暗号化した収入/信用データを Lemma に登録。プロトコルは ZK で「スコア ≥ 700」を検証し、生の財務情報は一切露出しない。
- **効果:** 低担保の DeFi ローンが現実のものとなり、TradFi の信用をオンチェーン市場に橋渡しする。

### DeFi コンプライアンス — プライバシーを守る KYC/AML

- **課題:** 規制当局は KYC/AML を要求するが、ユーザーの PII をオンチェーンに保存するとプライバシーが破壊される。
- **解決策:** 一度だけオフチェーンで KYC を実施し、その結果を Lemma に登録。プロトコルは ZK で「本人確認済み・制裁対象外」を確かめる。氏名やパスポートは開示しない。
- **効果:** AML/CFT と GDPR を同時に満たしつつ、パーミッションレスな DeFi アクセスを維持。

### RWA — 実物資産のトークン化

- **課題:** 不動産・証券・コモディティをオンチェーン化するには厳格な KYC と所有権証明が必要だが、公開台帳への完全開示は現実的でない。
- **解決策:** 発行者とカストディアンは暗号化した所有権/コンプライアンスデータを Lemma に登録。RWA プロトコルは ZK で「ウォレットは KYC 済みかつ資産 X を保有」を検証し、本人情報や貸借対照表は露出しない。
- **効果:** コンプライアンスを満たし、プライバシーを守る RWA の発行・移転・担保付きレンディング。データリスクなしの機関向けグレード。

### 自律 AI エージェント決済と個人データ

- **課題:** ユーザーに代わって取引する AI エージェントは、決済を実行し、リスク限度・予算・KYC などの個人制約を守る必要があるが、取引先に個人データを漏らしてはならない。
- **解決策:** ユーザー制約と KYC クレデンシャルは Lemma に登録。エージェントは取引や決済指示ごとに ZK 証明（「リスク限度内」「取引先はコンプライアント」）を付与する。
- **効果:** 完全自律かつポリシー準拠のエージェント間取引。すべての判断が検証可能で、すべてのアイデンティティが保護される。

### KYC、アイデンティティ、クレデンシャル証明

- **課題:** ユーザーは同じ PII をサービスごとに再提出し、漏洩リスクが増幅する。
- **解決策:** Lemma に一度だけ登録し、ZK で「年齢 ≥ 20」や「免許 X を保有」を証明。生データは共有しない。
- **効果:** 1 回の登録で、全サービスにわたる無制限のプライバシー保護検証が可能。

### 機密データスクリーニング — 給与・健康・ローン

- **課題:** ローンや保険の審査では正確な給与や診断の開示を強いられる。
- **解決策:** 署名付きレコードを Lemma に登録。審査側は ZK で「年収 ≥ 500 万円」や「再検査不要」のみを確認する。
- **効果:** 資格は証明されつつ、実際の数値は金庫の外に出ない。

### オリジナリティの保護とデータクリエイターへの報酬

- **課題:** AI 学習には検証可能な来歴と公正なクリエイター報酬が欠けている。
- **解決策:** クリエイターは Lemma に署名付きメタデータを登録。AI オペレーターはアクセス前に ZK で権利を検証する。
- **効果:** オリジナリティ証明 + 利用監査証跡 + 支払い配分。1 プラットフォームでクリーンデータマーケットプレイスに対応。

### AI / RAG 向けの検証済み情報

- **課題:** AI チャットボットは古い・未レビュー・制限付きのドキュメントを引用する。
- **解決策:** ドキュメントごとのメタデータ（バージョン、レビュー状態、分類）を ZK 証明付き属性として提供する。
- **効果:** RAG は検証済みソースのみを使用。制限コンテンツは未承認クエリには見えない。

### 属性ベースアクセス制御

- **課題:** ユーザー認可のためだけに、各アプリが HR/組織データのコピーを保有している。
- **解決策:** 属性（ロール、部門、クリアランス）は Lemma に登録。アクセス権は ZK で検証し、PII はアプリに渡らない。
- **効果:** 真のゼロトラスト。「サービス A は部門のみ、サービス B はロールのみを見る」。

---

## 最小限の開発者ワークフロー（簡略版）

### 1. インストールと初期化

```shellscript
npm install @lemmaoracle/sdk
```

```typescript
import { create } from "@lemmaoracle/sdk";

const client = create({
  apiKey: process.env.LEMMA_API_KEY!, // SDK は x-api-key ヘッダーで送ります
});
```

`apiBase` を省くと、既定の API の URL が使われます。

### 2. スキーマと正規化の定義

```typescript
import { define, schemas } from "@lemmaoracle/sdk";

type UserKycRaw = { age: number; country: string };
type UserKycNorm = { age_bucket: "adult" | "minor"; country: string };

// 1. スキーマメタデータを取得（id + NormalizeArtifact を含む）
const schemaMeta = await schemas.getById(client, "user-kyc-v1");

// 2. WASM をダウンロード、SHA-256 を検証、インスタンス化、登録
const userKycSchema = await define<UserKycRaw, UserKycNorm>(schemaMeta);
```

`user-kyc-v1` は例として置いた名前です。実際には、登録済みのスキーマの ID を指定します。

### 3. 暗号化、正規化、コミット

```typescript
import { encrypt, normalize, commitDeep } from "@lemmaoracle/sdk";

const rawDoc: UserKycRaw = { age: 25, country: "JP" };
const holderPubKey = "..."; // ホルダーの公開鍵（secp256k1 の圧縮形式）

const enc = await encrypt(client, {
  payload: rawDoc,
  holderKey: holderPubKey,
  algorithm: "aes-256-gcm", // オプション — デフォルトは "aes-256-gcm"
});
// enc.docHash            → 暗号文の SHA3-256（オンチェーンの主キー）
// enc.cid                → 暗号化ドキュメントの CID（手元で計算）
// enc.ciphertext         → Base64 エンコードされた暗号化ドキュメント
// enc.algorithm          → 使用された暗号化アルゴリズム（例: "aes-256-gcm"）

const norm = await normalize<UserKycRaw, UserKycNorm>(client, {
  schema: userKycSchema.id,
  payload: rawDoc,
});
// norm → 正規化された属性（例: { age_bucket: "adult", country: "JP" }）

// data-commitment-v1.1 の木は深さ 16 です
const c = commitDeep({ data: norm }, { maxDepth: 16 });
// c.root, c.leaves, c.randomness, c.leafPreimages, c.inclusionProofs
```

一行説明: `encrypt` は `docHash`/`cid`/`ciphertext`/`algorithm` を返し、通信はしません。`normalize` は正規化された属性を、`commitDeep` は Poseidon のマークルツリーのコミットメントを返します。暗号文の保存（IPFS など）は、アプリケーション側で行います。

### 4. 署名と選択的開示の作成

```typescript
import { disclose } from "@lemmaoracle/sdk";

// BBS+ 鍵ペアの生成
const kp = await disclose.generateKeyPair();

// ペイロードをソートされた「キー:値」メッセージに変換
const messages = disclose.payloadToMessages({ age: 25, country: "JP" });
// → ["age:25", "country:JP"]  (キーでソート)

// 発行者が署名
const signed = await disclose.sign(client, {
  messages, // payloadToMessages からの ReadonlyArray<string>
  secretKey: kp.secretKey, // 発行者の BBS+ 秘密鍵
  header: new TextEncoder().encode("my-app-header"),
  issuerId: "issuer-1",
});
// signed.signature → BBS+ 署名

// ホルダーが選択的開示
const revealed = await disclose.reveal(client, {
  signature: signed.signature, // sign 出力から
  messages, // 元のメッセージ配列
  publicKey: signed.publicKey, // 発行者の公開鍵
  indexes: [0], // 開示するインデックス（属性名ではなく）
  header: signed.header,
});
// revealed.disclosed  → { age: "25" }
// revealed.proof      → BBS+ 派生証明

// 仕様準拠のラップ（検証に要る公開鍵・ヘッダー・メッセージ数を添える）
const sd = disclose.toSelectiveDisclosure(revealed, {
  publicKey: signed.publicKey,
  header: signed.header,
  count: messages.length,
});
// sd.format      → "bbs+"
// sd.attributes  → { age: "25" }
// sd.proof       → 16進エンコードされた文字列
```

### 5. ドキュメントの登録（オプションは省略）

```typescript
import { documents } from "@lemmaoracle/sdk";

await documents.register(client, {
  schema: userKycSchema.id,
  docHash: enc.docHash,
  cid: enc.cid,
  issuerId: "issuer-1",
  subjectId: "holder-1",
  commitments: {
    scheme: "poseidon",
    root: c.root,
    leaves: c.leaves,
    randomness: c.randomness,
  },
  revocation: { scheme: "none", root: "0x" + "0".repeat(64) },
  signature: {
    format: "bbs+",
    payload: "...", // 16進エンコードされた BBS+ 署名
    issuerId: "issuer-1",
  },
});
// → { status: "registered", docHash: "0x…" }
```

`revocation` は必須フィールドです。失効させる運用がないなら、上のようにゼロ値を入れます。失効の詳細設定や `hooks` などの本質的でないオプションはここでは省略しています。

### 6. 証明の生成と送信（オプションは省略）

```typescript
import { prover, proofs } from "@lemmaoracle/sdk";

// 証明したい（パス、値）の葉を選びます
const i = c.leafPreimages.findIndex((p) => p.name === '$["data"]["age_bucket"]');
const leaf = c.leafPreimages[i];
const inclusion = c.inclusionProofs[i];

const zkResult = await prover.prove(client, {
  circuitId: "data-commitment-v1.1",
  witness: {
    // 公開入力
    root: BigInt(c.root),
    randomness: BigInt(c.randomness),
    pathHash: BigInt(leaf.nameHash),
    valueHash: BigInt(leaf.valueHash),
    // 非公開入力（マークル証明）
    siblings: inclusion.siblings.map((s) => BigInt(s)),
    indices: inclusion.indices,
  },
});
// zkResult.proof   → ZK 証明（base64 の文字列）
// zkResult.inputs  → 公開入力の配列

const submitted = await proofs.submit(client, {
  docHash: enc.docHash,
  circuitId: "data-commitment-v1.1",
  proof: zkResult.proof,
  inputs: zkResult.inputs,
  disclosure: sd,
});
// submitted.status, submitted.verificationId
```

回路 `data-commitment-v1.1` が証明するのは、コミットされた木の中に、パス `$["data"]["age_bucket"]` と値 `"adult"` の組があることです。「18 歳以上か」の判定そのものは、回路ではしません。`"adult"` という値は、正規化のときにスキーマが決めます。witness は Lemma に送らず、証明は手元で生成します。ここでは証明をドキュメントにリンクするために必要なコアフィールドのみを扱います。`disclosure` フィールドには選択的開示の情報が含まれます。

### 7. 検証済み属性のクエリ

```typescript
import { attributes } from "@lemmaoracle/sdk";

const { results, hasMore } = await attributes.query(client, {
  attributes: [
    { name: "age_bucket", operator: "eq", value: "adult" },
    { name: "country", operator: "eq", value: "JP" },
  ],
  proof: { required: true, type: "zk-snark" }, // type: "zk-snark" | "opaque"
  targets: {
    schemas: ["user-kyc-v1"],
    chainIds: [8453], // ← オプション: チェーン ID でフィルター（8453 は本番の Base。Sandbox は 10143 の Monad Testnet）
  },
});
```

検証済み属性と、証明の状態（`proof.status`）・オンチェーンへのアンカー状態（`anchor.status`）が返され、アプリや AI エージェントが利用できます。「日本在住の18歳以上のユーザー」のような自然言語の問い合わせは、別パッケージ `@lemmaoracle/parser` で構造化クエリに変換してから渡します。

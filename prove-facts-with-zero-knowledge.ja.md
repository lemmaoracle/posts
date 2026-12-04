---
slug: "prove-facts-with-zero-knowledge"
date: "2026.02.28"
category: "Guides"
section: "Essays"
title: "ゼロ知識で事実を証明する"
abstract: "「18歳以上」「収益が閾値超」などのビジネスルールを機械検証可能な事実に変換。各証明は、使った回路とともに記録されます。"
tags:
  - zk-proof
  - attribute-verification
  - provenance
  - compliance
---

> この記事は、Lemma の考え方を説明するものです。API の呼び方は、変わることがあります。最新の形は [ドキュメント](/ja/docs/) を見てください。

## ビジネスルールから証明可能な事実へ

「このユーザーは 18 歳以上か？」はビジネスルールです。「コミットされた属性 `age_bucket` が回路 `age-over-18` の下で `adult` に等しく、Base（チェーン ID 8453）上の `commitmentRoot` に対して検証済み」は証明可能な事実です。この記事の `age-over-18` と `user-kyc-v1` は、例として置いた名前です。

Lemma はこのギャップを埋めます。ビジネスロジックを ZK 回路として定義すれば、条件がチェックされるたびに、元データを見ずに誰でも検証できる暗号学的証明が生成されます。

## Lemma における ZK 証明の仕組み

プロセスは3ステップです：

1. スキーマを使って生ドキュメントを型付き属性に**正規化**。
2. 正規化された属性を Poseidon ベースのマークルツリーで**コミット**し、`commitmentRoot` を生成。
3. ZK 回路を使ってコミットメントに対する述語を**証明**。

```typescript
import { create, prepare, prover } from "@lemmaoracle/sdk";

const client = create({ apiKey: "YOUR_API_KEY" });

// 先に define() でスキーマを読み込んでおきます
const prep = await prepare<UserKycRaw, UserKycNorm>(client, {
  schema: "user-kyc-v1",
  payload: rawDoc,
});

const zkResult = await prover.prove(client, {
  circuitId: "age-over-18",
  // witness の項目名は、回路ごとに決まります
  witness: {
    age_bucket: prep.normalized.age_bucket,
    randomness: prep.commitments.randomness,
    attr_commitment_root: prep.commitments.root,
  },
});
```

この例の回路 `age-over-18` は、`age_bucket` が `adult` に等しいかを検査する想定です。実際の年齢は見ません — コミットされた正規化値とコミットメントを開くランダムネスのみを扱います。`prepare` が返す `commitments` オブジェクトには、マークルツリーに使用されるハッシュアルゴリズムを指定する `scheme` フィールド（デフォルト: `"poseidon"`）が含まれ、`root`、`leaves`、`randomness` が含まれます。

## 回路は、選んで使う

回路は、確かめる条件の種類です。開発者が回路を書く必要はありません。Lemma が用意した回路から選び、`circuitId` を指定します。本人であること（`seal-identity-v2.2`）、任された上限の内にあること（`role-spend-limit-v1`）、登録したときから変わっていないこと（`data-commitment-v1.1`）などが、登録されています。

用意された回路に無い条件は、Lemma が専用の回路を作ります。業務の条件を伺うところから、ご相談ください。現在の SDK が証明を生成できるのは、snarkjs の Groth16（BN254）と WHIR（KoalaBear）の回路です。

SDK の `prover.prove` は `circuitId` からアーティファクトの場所を解決し、`wasm`/`zkey` をダウンロードし、ローカルで証明を生成します。witness を Lemma に送ることはありません。回路にアーティファクトが登録されていない場合は、ZK 証明ではなく SHA-256 のフォールバック値が返ります。

## 永続的な証明記録

生成した証明は `proofs.submit` で Lemma に送り、オンチェーンまたはオフチェーンで検証されます。検証結果は次の情報とともに記録されます：

- 証明が対象とする `docHash`（任意）。
- 使用された `circuitId`。
- 検証された公開入力（`inputs`）。
- 検証の状態（`status`）と、記録を引くための `verificationId`。

これにより、AI は後から「この事実はどう証明されたか？」と尋ね、`proofs.getById` で回路と検証の状態を引けます。回路のメタデータからは、スキーマと検証方法をたどれます。ブール値だけではありません。

## 信頼境界

Lemma はクライアントの正規化コードやジェネレータースクリプトを信頼しません。ZK 証明、コミットメント、オンチェーン検証器を信頼します。回路がコミットメントとの整合を検査していれば、合わない値で作った証明は検証を通りません。正しさを支えるのは、クライアントのコードへの信頼ではなく、暗号学的な検証です。

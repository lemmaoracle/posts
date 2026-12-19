---
slug: "query-verified-attributes"
date: "2026.02.28"
category: "Guides"
section: "Essays"
title: "検証済み属性をクエリする"
abstract: "条件を指定して問い合わせると、証明の状態・スキーマ・発行者を含む来歴付きの属性が返されます。"
solution: attribute-check
tags:
  - attribute-verification
  - rag
  - provenance
  - verifiable-origin
---

> この記事は、Lemma の考え方を説明するものです。API の呼び方は、変わることがあります。最新の形は [ドキュメント](/ja/docs/) を見てください。

## ラストマイル：証明から回答へ

暗号化、コミットメント、ZK 証明、選択的開示はすべてインフラです。開発者や AI エージェントが実際に必要としているのは回答です：「この条件に一致する検証済み属性をください。」

Lemma の `attributes.query` API がそのラストマイルです。構造化クエリを受け付け、来歴メタデータ付きの検証済み属性を返します。

## 構造化クエリ

```typescript
import { create, attributes } from "@lemmaoracle/sdk";

const client = create({ apiKey: "YOUR_API_KEY" });

const { results, hasMore } = await attributes.query(client, {
  attributes: [
    { name: "age_bucket", operator: "eq", value: "adult" },
    { name: "country", operator: "eq", value: "JP" },
  ],
  proof: { required: true, type: "zk-snark" }, // type: "zk-snark" | "opaque"
  targets: {
    schemas: ["user-kyc-v1"],
    chainIds: [10143], // ← オプション: チェーン ID でフィルター（10143 は Sandbox の Monad Testnet）
  },
});
```

`user-kyc-v1` は例として置いた名前です。「日本在住の18歳以上のユーザー」のような自然言語の問い合わせは、別パッケージ `@lemmaoracle/parser` で構造化クエリに変換してから渡します。

レスポンスの `results` には、一致する各ドキュメントについて以下が含まれます：

- 検証済み属性（例：`{ age_bucket: "adult", country: "JP" }`）。
- 証明状態（`proof.status`）：オンチェーン検証済み、またはオフチェーン検証済みなど。
- 証明を生成した回路（`proof.circuitId`）。
- 属性空間を定義するスキーマ（`schema`）。
- 元ドキュメントに署名した `issuerId`。
- オンチェーンへのアンカー状態（`anchor.status`）。

これはキーバリュー検索ではありません。アプリケーションや AI エージェントが信頼判断を下すための、来歴情報が豊富なレスポンスです。

## RAG ポリシー統合

`attributes.query` が返す来歴メタデータは、RAG ポリシーレイヤーに直接供給できるよう設計されています。一般的なパターン：

- **証明必須ポリシー**: `proof.status === "onchain-verified"` の属性のみを使用。
- **スキーマホワイトリスト**: 既知の監査済みスキーマからの属性のみを受け入れ。
- **発行者信頼リスト**: 信頼できる発行者でフィルターし、未検証ソースを除外。
- **アンカー確認**: `anchor.status === "anchored"` のドキュメントに限定。
- **回路の指定**: 特定の `proof.circuitId` を要求し、既知の回路で証明された属性だけを使用。

これらのポリシーは Lemma 自体ではなく、アプリケーション層で実装します。Lemma はファクトとその来歴を提供し、どのファクトを信頼するかはアプリケーションが決定します。

## 何が違うのか

従来のオラクルは値を返します。Lemma は証明付きの値を返します。AI が「このユーザーは適格です」と言うとき、その主張を裏付ける回路、スキーマ、発行者、オンチェーンのアンカー記録を指し示せます。これは主張と証拠の違いです。

# RGraphQL

Rust の公開入口は `rgraphql::RGraphQL` です。GitHub は `aon-co-jp/RGraphQL` です。従来の関数と `GraphQLRequest` は維持し、Poem 用の型名は `RGraphQLRequest` に統一しました。

Use `rgraphql::RGraphQL`. The repository is `aon-co-jp/RGraphQL`. Existing functions and the `GraphQLRequest` alias remain available. The canonical Poem request type is `RGraphQLRequest`.

```rust
use rgraphql::RGraphQL;
let document = RGraphQL::check("query Hello { hello }")?;
```

`check` は登録前に構文と一部の構造を検証します。上限は 262144 バイト、終端を含む 16384 トークン、深さ 64、フラグメント 64 件です。新しい入口は Subscription の構文も解析します。従来の自由関数 `parse` の動作は維持します。型検証、認可、実行は実行エンジン側で行います。

`check` validates syntax and selected structural rules before registration. Limits are 262144 bytes, 16384 tokens including EOF, depth 64 and 64 fragments. The new facade parses subscription syntax. The standalone `parse` keeps its original behavior. Schema checks, authorization and execution remain the executor's responsibility.

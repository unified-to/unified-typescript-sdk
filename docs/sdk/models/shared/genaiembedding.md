# GenaiEmbedding

## Example Usage

```typescript
import { GenaiEmbedding } from "@unified-api/typescript-sdk/sdk/models/shared";

let value: GenaiEmbedding = {};
```

## Fields

| Field                                                                                 | Type                                                                                  | Required                                                                              | Description                                                                           |
| ------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------- |
| `content`                                                                             | [shared.GenaiEmbeddingContent](../../../sdk/models/shared/genaiembeddingcontent.md)[] | :heavy_minus_sign:                                                                    | The texts to create embeddings for                                                    |
| `dimension`                                                                           | *number*                                                                              | :heavy_minus_sign:                                                                    | 256, 512, 1024, and 1536                                                              |
| `embeddings`                                                                          | *string*                                                                              | :heavy_minus_sign:                                                                    | JSON string based off of the format                                                   |
| `encodingFormat`                                                                      | [shared.EncodingFormat](../../../sdk/models/shared/encodingformat.md)                 | :heavy_minus_sign:                                                                    | N/A                                                                                   |
| `id`                                                                                  | *string*                                                                              | :heavy_minus_sign:                                                                    | N/A                                                                                   |
| `mapped`                                                                              | *shared.GenaiEmbeddingMapped*                                                         | :heavy_minus_sign:                                                                    | Values from this connection's saved field mappings, keyed by the mapping's name       |
| `maxTokens`                                                                           | *number*                                                                              | :heavy_minus_sign:                                                                    | N/A                                                                                   |
| `modelId`                                                                             | *string*                                                                              | :heavy_minus_sign:                                                                    | N/A                                                                                   |
| `raw`                                                                                 | Record<string, *any*>                                                                 | :heavy_minus_sign:                                                                    | N/A                                                                                   |
| `tokensUsed`                                                                          | *number*                                                                              | :heavy_minus_sign:                                                                    | N/A                                                                                   |
| `type`                                                                                | *string*                                                                              | :heavy_minus_sign:                                                                    | 'SEARCH_DOC' \| 'SEARCH_QUERY' \| 'CLUSTERING' \| 'CLASSIFICATION';                   |
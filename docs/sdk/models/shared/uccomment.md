# UcComment

## Example Usage

```typescript
import { UcComment } from "@unified-api/typescript-sdk/sdk/models/shared";

let value: UcComment = {};
```

## Fields

| Field                                                                           | Type                                                                            | Required                                                                        | Description                                                                     |
| ------------------------------------------------------------------------------- | ------------------------------------------------------------------------------- | ------------------------------------------------------------------------------- | ------------------------------------------------------------------------------- |
| `callId`                                                                        | *string*                                                                        | :heavy_minus_sign:                                                              | N/A                                                                             |
| `content`                                                                       | *string*                                                                        | :heavy_minus_sign:                                                              | N/A                                                                             |
| `createdAt`                                                                     | *string*                                                                        | :heavy_minus_sign:                                                              | (ISO-8601 / YYYY-MM-DDTHH:MM:SSZ format)                                        |
| `id`                                                                            | *string*                                                                        | :heavy_minus_sign:                                                              | N/A                                                                             |
| `mapped`                                                                        | *shared.UcCommentMapped*                                                        | :heavy_minus_sign:                                                              | Values from this connection's saved field mappings, keyed by the mapping's name |
| `metadata`                                                                      | [shared.UcMetadata](../../../sdk/models/shared/ucmetadata.md)[]                 | :heavy_minus_sign:                                                              | N/A                                                                             |
| `raw`                                                                           | Record<string, *any*>                                                           | :heavy_minus_sign:                                                              | N/A                                                                             |
| `updatedAt`                                                                     | *string*                                                                        | :heavy_minus_sign:                                                              | (ISO-8601 / YYYY-MM-DDTHH:MM:SSZ format)                                        |
| `userId`                                                                        | *string*                                                                        | :heavy_minus_sign:                                                              | reference to HrisEmployee (reference to HrisEmployee)                           |
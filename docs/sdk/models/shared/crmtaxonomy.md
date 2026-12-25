# CrmTaxonomy

## Example Usage

```typescript
import { CrmTaxonomy } from "@unified-api/typescript-sdk/sdk/models/shared";

let value: CrmTaxonomy = {
  id: "<id>",
};
```

## Fields

| Field                                                                           | Type                                                                            | Required                                                                        | Description                                                                     |
| ------------------------------------------------------------------------------- | ------------------------------------------------------------------------------- | ------------------------------------------------------------------------------- | ------------------------------------------------------------------------------- |
| `id`                                                                            | *string*                                                                        | :heavy_check_mark:                                                              | N/A                                                                             |
| `label`                                                                         | *string*                                                                        | :heavy_minus_sign:                                                              | N/A                                                                             |
| `mapped`                                                                        | *shared.CrmTaxonomyMapped*                                                      | :heavy_minus_sign:                                                              | Values from this connection's saved field mappings, keyed by the mapping's name |
| `metadata`                                                                      | [shared.CrmMetadata](../../../sdk/models/shared/crmmetadata.md)[]               | :heavy_minus_sign:                                                              | N/A                                                                             |
| `name`                                                                          | *string*                                                                        | :heavy_minus_sign:                                                              | N/A                                                                             |
| `raw`                                                                           | Record<string, *any*>                                                           | :heavy_minus_sign:                                                              | N/A                                                                             |
| `type`                                                                          | [shared.CrmTaxonomyType](../../../sdk/models/shared/crmtaxonomytype.md)         | :heavy_minus_sign:                                                              | N/A                                                                             |
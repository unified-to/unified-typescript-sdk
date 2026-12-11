# AffiliateMetadata

## Example Usage

```typescript
import { AffiliateMetadata } from "@unified-api/typescript-sdk/sdk/models/shared";

let value: AffiliateMetadata = {};
```

## Fields

| Field                                                                                   | Type                                                                                    | Required                                                                                | Description                                                                             |
| --------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------- |
| `extraData`                                                                             | *shared.AffiliateMetadataExtraData*                                                     | :heavy_minus_sign:                                                                      | N/A                                                                                     |
| `format`                                                                                | [shared.AffiliateMetadataFormat](../../../sdk/models/shared/affiliatemetadataformat.md) | :heavy_minus_sign:                                                                      | The data type of the custom field, which determines how `value` is formatted.           |
| `id`                                                                                    | *string*                                                                                | :heavy_minus_sign:                                                                      | The ID of the custom field definition (from the metadata/metadata endpoint).            |
| `namespace`                                                                             | *string*                                                                                | :heavy_minus_sign:                                                                      | N/A                                                                                     |
| `slug`                                                                                  | *string*                                                                                | :heavy_minus_sign:                                                                      | The integration's API name (key) of an existing custom field.                           |
| `value`                                                                                 | *shared.AffiliateMetadataValue*                                                         | :heavy_minus_sign:                                                                      | The field's value, typed by `format`.                                                   |
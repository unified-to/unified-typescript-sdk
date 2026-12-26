# FieldmappingMapping

## Example Usage

```typescript
import { FieldmappingMapping } from "@unified-api/typescript-sdk/sdk/models/shared";

let value: FieldmappingMapping = {
  name: "<value>",
  source: "<value>",
};
```

## Fields

| Field                                                                                                                                                                      | Type                                                                                                                                                                       | Required                                                                                                                                                                   | Description                                                                                                                                                                |
| -------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `name`                                                                                                                                                                     | *string*                                                                                                                                                                   | :heavy_check_mark:                                                                                                                                                         | The key under `mapped` in returned objects                                                                                                                                 |
| `source`                                                                                                                                                                   | *string*                                                                                                                                                                   | :heavy_check_mark:                                                                                                                                                         | Dot path to the value in the integration's raw object (eg. properties.favorite_color). Its last part is what the integration is asked for, as in fields=raw.favorite_color |
# AdsConversionUrlRule

## Example Usage

```typescript
import { AdsConversionUrlRule } from "@unified-api/typescript-sdk/sdk/models/shared";

let value: AdsConversionUrlRule = {
  matchType: "STARTS_WITH",
  value: "<value>",
};
```

## Fields

| Field                                                              | Type                                                               | Required                                                           | Description                                                        |
| ------------------------------------------------------------------ | ------------------------------------------------------------------ | ------------------------------------------------------------------ | ------------------------------------------------------------------ |
| `matchType`                                                        | [shared.MatchType](../../../sdk/models/shared/matchtype.md)        | :heavy_check_mark:                                                 | N/A                                                                |
| `value`                                                            | *string*                                                           | :heavy_check_mark:                                                 | The URL text to match (case-insensitive where the platform allows) |
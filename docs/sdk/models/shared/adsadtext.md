# AdsAdText

## Example Usage

```typescript
import { AdsAdText } from "@unified-api/typescript-sdk/sdk/models/shared";

let value: AdsAdText = {
  text: "<value>",
};
```

## Fields

| Field                                                                                  | Type                                                                                   | Required                                                                               | Description                                                                            |
| -------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------- |
| `pinnedPosition`                                                                       | *number*                                                                               | :heavy_minus_sign:                                                                     | 1-based slot the text is pinned to (e.g. Google HEADLINE_1 = 1); unset when not pinned |
| `text`                                                                                 | *string*                                                                               | :heavy_check_mark:                                                                     | N/A                                                                                    |
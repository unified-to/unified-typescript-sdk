# AffiliateMetric

## Example Usage

```typescript
import { AffiliateMetric } from "@unified-api/typescript-sdk/sdk/models/shared";

let value: AffiliateMetric = {};
```

## Fields

| Field                                                                           | Type                                                                            | Required                                                                        | Description                                                                     |
| ------------------------------------------------------------------------------- | ------------------------------------------------------------------------------- | ------------------------------------------------------------------------------- | ------------------------------------------------------------------------------- |
| `currency`                                                                      | *string*                                                                        | :heavy_minus_sign:                                                              | Currency of monetary metrics (REVENUE, COMMISSION)                              |
| `type`                                                                          | [shared.AffiliateMetricType](../../../sdk/models/shared/affiliatemetrictype.md) | :heavy_minus_sign:                                                              | N/A                                                                             |
| `value`                                                                         | *number*                                                                        | :heavy_minus_sign:                                                              | Rates (COMMISSION_RATE, ENGAGEMENT_RATE) are percentages, e.g. 22.5 for 22.5%   |
# ApiCallUsage

API call counts for a workspace, grouped by environment and/or day

## Example Usage

```typescript
import { ApiCallUsage } from "@unified-api/typescript-sdk/sdk/models/shared";

let value: ApiCallUsage = {
  groupBy: [],
  gte: "<value>",
  lte: "<value>",
  rows: [
    {
      billableCalls: 2149.46,
      nonBillableCalls: 7260.35,
      totalCalls: 4016.95,
    },
  ],
  totals: {
    billableCalls: 2987.95,
    nonBillableCalls: 4115.12,
    totalCalls: 627.06,
  },
};
```

## Fields

| Field                                                                                             | Type                                                                                              | Required                                                                                          | Description                                                                                       |
| ------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------- |
| `groupBy`                                                                                         | [shared.PropertyApiCallUsageGroupBy](../../../sdk/models/shared/propertyapicallusagegroupby.md)[] | :heavy_check_mark:                                                                                | The groupings of each row                                                                         |
| `gte`                                                                                             | *string*                                                                                          | :heavy_check_mark:                                                                                | First day counted (UTC, YYYY-MM-DD)                                                               |
| `lte`                                                                                             | *string*                                                                                          | :heavy_check_mark:                                                                                | Last day counted (UTC, YYYY-MM-DD)                                                                |
| `rows`                                                                                            | [shared.ApiCallUsageRow](../../../sdk/models/shared/apicallusagerow.md)[]                         | :heavy_check_mark:                                                                                | One row per group                                                                                 |
| `totals`                                                                                          | [shared.PropertyApiCallUsageTotals](../../../sdk/models/shared/propertyapicallusagetotals.md)     | :heavy_check_mark:                                                                                | Sum of all the rows                                                                               |
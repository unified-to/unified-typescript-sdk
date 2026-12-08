# PropertyApiCallUsageTotals

Sum of all the rows

## Example Usage

```typescript
import { PropertyApiCallUsageTotals } from "@unified-api/typescript-sdk/sdk/models/shared";

let value: PropertyApiCallUsageTotals = {
  billableCalls: 2909.45,
  nonBillableCalls: 9563.33,
  totalCalls: 4293.14,
};
```

## Fields

| Field                                                                    | Type                                                                     | Required                                                                 | Description                                                              |
| ------------------------------------------------------------------------ | ------------------------------------------------------------------------ | ------------------------------------------------------------------------ | ------------------------------------------------------------------------ |
| `billableCalls`                                                          | *number*                                                                 | :heavy_check_mark:                                                       | Billable API calls: the calls that count toward the plan and the invoice |
| `nonBillableCalls`                                                       | *number*                                                                 | :heavy_check_mark:                                                       | API calls that are not billable (total_calls minus billable_calls)       |
| `totalCalls`                                                             | *number*                                                                 | :heavy_check_mark:                                                       | All API calls, billable or not                                           |
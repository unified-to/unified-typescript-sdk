# ApiCallUsageRow

## Example Usage

```typescript
import { ApiCallUsageRow } from "@unified-api/typescript-sdk/sdk/models/shared";

let value: ApiCallUsageRow = {
  billableCalls: 9090.47,
  nonBillableCalls: 6295.46,
  totalCalls: 3822.27,
};
```

## Fields

| Field                                                                    | Type                                                                     | Required                                                                 | Description                                                              |
| ------------------------------------------------------------------------ | ------------------------------------------------------------------------ | ------------------------------------------------------------------------ | ------------------------------------------------------------------------ |
| `billableCalls`                                                          | *number*                                                                 | :heavy_check_mark:                                                       | Billable API calls: the calls that count toward the plan and the invoice |
| `day`                                                                    | *string*                                                                 | :heavy_minus_sign:                                                       | Day of the calls (UTC, YYYY-MM-DD); present when grouped by day          |
| `environment`                                                            | *string*                                                                 | :heavy_minus_sign:                                                       | Environment of the calls; present when grouped by environment            |
| `nonBillableCalls`                                                       | *number*                                                                 | :heavy_check_mark:                                                       | API calls that are not billable (total_calls minus billable_calls)       |
| `totalCalls`                                                             | *number*                                                                 | :heavy_check_mark:                                                       | All API calls, billable or not                                           |
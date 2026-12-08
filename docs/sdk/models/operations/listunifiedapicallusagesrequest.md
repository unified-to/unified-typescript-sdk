# ListUnifiedApicallusagesRequest

## Example Usage

```typescript
import { ListUnifiedApicallusagesRequest } from "@unified-api/typescript-sdk/sdk/models/operations";

let value: ListUnifiedApicallusagesRequest = {
  gte: "<value>",
  lte: "<value>",
};
```

## Fields

| Field                                                                                                           | Type                                                                                                            | Required                                                                                                        | Description                                                                                                     |
| --------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------- |
| `env`                                                                                                           | *string*                                                                                                        | :heavy_minus_sign:                                                                                              | Only this environment. Without it, every environment the API key can access is returned                         |
| `groupBy`                                                                                                       | *string*                                                                                                        | :heavy_minus_sign:                                                                                              | Comma-separated list of groupings: environment (default), day. One row is returned per combination              |
| `gte`                                                                                                           | *string*                                                                                                        | :heavy_check_mark:                                                                                              | First day to count (e.g. 2026-11-01). Dates are counted as whole UTC days, and the response shows the days used |
| `lte`                                                                                                           | *string*                                                                                                        | :heavy_check_mark:                                                                                              | Last day to count, inclusive (e.g. 2026-11-30). At most 92 days after gte                                       |
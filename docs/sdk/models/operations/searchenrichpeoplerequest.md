# SearchEnrichPeopleRequest

## Example Usage

```typescript
import { SearchEnrichPeopleRequest } from "@unified-api/typescript-sdk/sdk/models/operations";

let value: SearchEnrichPeopleRequest = {
  connectionId: "<id>",
};
```

## Fields

| Field                                  | Type                                   | Required                               | Description                            |
| -------------------------------------- | -------------------------------------- | -------------------------------------- | -------------------------------------- |
| `companyDomain`                        | *string*                               | :heavy_minus_sign:                     | People at the company with this domain |
| `connectionId`                         | *string*                               | :heavy_check_mark:                     | ID of the connection                   |
| `limit`                                | *number*                               | :heavy_minus_sign:                     | The most results to return             |
| `offset`                               | *number*                               | :heavy_minus_sign:                     | How many results to skip               |
| `query`                                | *string*                               | :heavy_minus_sign:                     | A keyword or name to match             |
| `title`                                | *string*                               | :heavy_minus_sign:                     | Job titles, comma-separated            |
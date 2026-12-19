# ListEnrichCompaniesRequest

## Example Usage

```typescript
import { ListEnrichCompaniesRequest } from "@unified-api/typescript-sdk/sdk/models/operations";

let value: ListEnrichCompaniesRequest = {
  connectionId: "<id>",
};
```

## Fields

| Field                                                                                                             | Type                                                                                                              | Required                                                                                                          | Description                                                                                                       |
| ----------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------- |
| `connectionId`                                                                                                    | *string*                                                                                                          | :heavy_check_mark:                                                                                                | ID of the connection                                                                                              |
| `country`                                                                                                         | *string*                                                                                                          | :heavy_minus_sign:                                                                                                | The company's country (an ISO 3166-1 alpha-2 code or a name), to narrow the lookup; required by some integrations |
| `domain`                                                                                                          | *string*                                                                                                          | :heavy_minus_sign:                                                                                                | The domain of the company to search                                                                               |
| `name`                                                                                                            | *string*                                                                                                          | :heavy_minus_sign:                                                                                                | The name of the company to search                                                                                 |
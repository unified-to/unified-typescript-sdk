# CreateAffiliateProgramRequest

## Example Usage

```typescript
import { CreateAffiliateProgramRequest } from "@unified-api/typescript-sdk/sdk/models/operations";

let value: CreateAffiliateProgramRequest = {
  affiliateProgram: {},
  connectionId: "<id>",
};
```

## Fields

| Field                                                                                                                                            | Type                                                                                                                                             | Required                                                                                                                                         | Description                                                                                                                                      |
| ------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------ |
| `affiliateProgram`                                                                                                                               | [shared.AffiliateProgram](../../../sdk/models/shared/affiliateprogram.md)                                                                        | :heavy_check_mark:                                                                                                                               | An affiliate program or collaboration that sets the commission partners earn on products                                                         |
| `connectionId`                                                                                                                                   | *string*                                                                                                                                         | :heavy_check_mark:                                                                                                                               | ID of the connection                                                                                                                             |
| `fields`                                                                                                                                         | [operations.CreateAffiliateProgramQueryParamFields](../../../sdk/models/operations/createaffiliateprogramqueryparamfields.md)[]                  | :heavy_minus_sign:                                                                                                                               | Fields to return                                                                                                                                 |
| `raw`                                                                                                                                            | *string*                                                                                                                                         | :heavy_minus_sign:                                                                                                                               | Raw parameters to include in the 3rd-party request. Encoded as a URL component. eg. raw parameters: foo=bar&zoo=bar -> raw=foo%3Dbar%26zoo%3Dbar |
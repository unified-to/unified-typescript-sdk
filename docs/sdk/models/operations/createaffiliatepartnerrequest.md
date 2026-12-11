# CreateAffiliatePartnerRequest

## Example Usage

```typescript
import { CreateAffiliatePartnerRequest } from "@unified-api/typescript-sdk/sdk/models/operations";

let value: CreateAffiliatePartnerRequest = {
  affiliatePartner: {},
  connectionId: "<id>",
};
```

## Fields

| Field                                                                                                                                            | Type                                                                                                                                             | Required                                                                                                                                         | Description                                                                                                                                      |
| ------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------ |
| `affiliatePartner`                                                                                                                               | [shared.AffiliatePartner](../../../sdk/models/shared/affiliatepartner.md)                                                                        | :heavy_check_mark:                                                                                                                               | An affiliate, creator or influencer who promotes products for commission                                                                         |
| `connectionId`                                                                                                                                   | *string*                                                                                                                                         | :heavy_check_mark:                                                                                                                               | ID of the connection                                                                                                                             |
| `fields`                                                                                                                                         | [operations.CreateAffiliatePartnerQueryParamFields](../../../sdk/models/operations/createaffiliatepartnerqueryparamfields.md)[]                  | :heavy_minus_sign:                                                                                                                               | Fields to return                                                                                                                                 |
| `raw`                                                                                                                                            | *string*                                                                                                                                         | :heavy_minus_sign:                                                                                                                               | Raw parameters to include in the 3rd-party request. Encoded as a URL component. eg. raw parameters: foo=bar&zoo=bar -> raw=foo%3Dbar%26zoo%3Dbar |
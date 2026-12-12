# UpdateAdsKeywordRequest

## Example Usage

```typescript
import { UpdateAdsKeywordRequest } from "@unified-api/typescript-sdk/sdk/models/operations";

let value: UpdateAdsKeywordRequest = {
  adsKeyword: {
    text: "<value>",
  },
  connectionId: "<id>",
  id: "<id>",
};
```

## Fields

| Field                                                                                                                                            | Type                                                                                                                                             | Required                                                                                                                                         | Description                                                                                                                                      |
| ------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------ |
| `adsKeyword`                                                                                                                                     | [shared.AdsKeyword](../../../sdk/models/shared/adskeyword.md)                                                                                    | :heavy_check_mark:                                                                                                                               | A search keyword: a targeting entry ({ text, match_type }) or an ads_keyword object                                                              |
| `connectionId`                                                                                                                                   | *string*                                                                                                                                         | :heavy_check_mark:                                                                                                                               | ID of the connection                                                                                                                             |
| `fields`                                                                                                                                         | [operations.UpdateAdsKeywordQueryParamFields](../../../sdk/models/operations/updateadskeywordqueryparamfields.md)[]                              | :heavy_minus_sign:                                                                                                                               | Fields to return                                                                                                                                 |
| `id`                                                                                                                                             | *string*                                                                                                                                         | :heavy_check_mark:                                                                                                                               | ID of the Keyword                                                                                                                                |
| `raw`                                                                                                                                            | *string*                                                                                                                                         | :heavy_minus_sign:                                                                                                                               | Raw parameters to include in the 3rd-party request. Encoded as a URL component. eg. raw parameters: foo=bar&zoo=bar -> raw=foo%3Dbar%26zoo%3Dbar |
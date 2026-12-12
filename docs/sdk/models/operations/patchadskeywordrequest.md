# PatchAdsKeywordRequest

## Example Usage

```typescript
import { PatchAdsKeywordRequest } from "@unified-api/typescript-sdk/sdk/models/operations";

let value: PatchAdsKeywordRequest = {
  adsKeywordPatch: {},
  connectionId: "<id>",
  id: "<id>",
};
```

## Fields

| Field                                                                                                                                            | Type                                                                                                                                             | Required                                                                                                                                         | Description                                                                                                                                      |
| ------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------ |
| `adsKeywordPatch`                                                                                                                                | [shared.AdsKeywordPatch](../../../sdk/models/shared/adskeywordpatch.md)                                                                          | :heavy_check_mark:                                                                                                                               | A search keyword: a targeting entry ({ text, match_type }) or an ads_keyword object                                                              |
| `connectionId`                                                                                                                                   | *string*                                                                                                                                         | :heavy_check_mark:                                                                                                                               | ID of the connection                                                                                                                             |
| `fields`                                                                                                                                         | [operations.PatchAdsKeywordQueryParamFields](../../../sdk/models/operations/patchadskeywordqueryparamfields.md)[]                                | :heavy_minus_sign:                                                                                                                               | Fields to return                                                                                                                                 |
| `id`                                                                                                                                             | *string*                                                                                                                                         | :heavy_check_mark:                                                                                                                               | ID of the Keyword                                                                                                                                |
| `raw`                                                                                                                                            | *string*                                                                                                                                         | :heavy_minus_sign:                                                                                                                               | Raw parameters to include in the 3rd-party request. Encoded as a URL component. eg. raw parameters: foo=bar&zoo=bar -> raw=foo%3Dbar%26zoo%3Dbar |
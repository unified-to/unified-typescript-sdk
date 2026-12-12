# Audiencemember

## Overview

### Available Operations

* [createAdsAudiencemember](#createadsaudiencemember) - Create an audiencemember

## createAdsAudiencemember

Creates a AdsAudiencemember. Provide the unified AdsAudiencemember fields in the request body; they are mapped to the provider's API. Returns the created AdsAudiencemember.

### Example Usage

<!-- UsageSnippet language="typescript" operationID="createAdsAudiencemember" method="post" path="/ads/{connection_id}/audiencemember" example="ads_audiencemember" -->
```typescript
import { UnifiedTo } from "@unified-api/typescript-sdk";

const unifiedTo = new UnifiedTo({
  security: {
    jwt: "<YOUR_API_KEY_HERE>",
  },
});

async function run() {
  const result = await unifiedTo.audiencemember.createAdsAudiencemember({
    adsAudiencemember: {
      action: "ADD",
      adPersonalizationConsent: "GRANTED",
      adUserDataConsent: "GRANTED",
      companyName: "Crist, Moen and Shanahan",
      country: "US",
      createdAt: new Date("2021-05-06T13:32:24.653Z"),
      emails: [
        "Dolly.Johnson30@gmail.com",
      ],
      firstName: "Amber",
      id: "c3707ad2-093d-42c4-8128-74269d38841e",
      jobTitle: "Chief Assurance Administrator",
      lastName: "O'Reilly",
      metadata: [],
      postalCode: "92677",
      updatedAt: new Date("2025-09-06T05:24:24.416Z"),
    },
    connectionId: "<id>",
  });

  console.log(result);
}

run();
```

### Standalone function

The standalone function version of this method:

```typescript
import { UnifiedToCore } from "@unified-api/typescript-sdk/core.js";
import { adsCreateAdsAudiencemember } from "@unified-api/typescript-sdk/funcs/adsCreateAdsAudiencemember.js";

// Use `UnifiedToCore` for best tree-shaking performance.
// You can create one instance of it to use across an application.
const unifiedTo = new UnifiedToCore({
  security: {
    jwt: "<YOUR_API_KEY_HERE>",
  },
});

async function run() {
  const res = await adsCreateAdsAudiencemember(unifiedTo, {
    adsAudiencemember: {
      action: "ADD",
      adPersonalizationConsent: "GRANTED",
      adUserDataConsent: "GRANTED",
      companyName: "Crist, Moen and Shanahan",
      country: "US",
      createdAt: new Date("2021-05-06T13:32:24.653Z"),
      emails: [
        "Dolly.Johnson30@gmail.com",
      ],
      firstName: "Amber",
      id: "c3707ad2-093d-42c4-8128-74269d38841e",
      jobTitle: "Chief Assurance Administrator",
      lastName: "O'Reilly",
      metadata: [],
      postalCode: "92677",
      updatedAt: new Date("2025-09-06T05:24:24.416Z"),
    },
    connectionId: "<id>",
  });
  if (res.ok) {
    const { value: result } = res;
    console.log(result);
  } else {
    console.log("adsCreateAdsAudiencemember failed:", res.error);
  }
}

run();
```

### Parameters

| Parameter                                                                                                                                                                      | Type                                                                                                                                                                           | Required                                                                                                                                                                       | Description                                                                                                                                                                    |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `request`                                                                                                                                                                      | [operations.CreateAdsAudiencememberRequest](../../sdk/models/operations/createadsaudiencememberrequest.md)                                                                     | :heavy_check_mark:                                                                                                                                                             | The request object to use for the request.                                                                                                                                     |
| `options`                                                                                                                                                                      | RequestOptions                                                                                                                                                                 | :heavy_minus_sign:                                                                                                                                                             | Used to set various options for making HTTP requests.                                                                                                                          |
| `options.fetchOptions`                                                                                                                                                         | [RequestInit](https://developer.mozilla.org/en-US/docs/Web/API/Request/Request#options)                                                                                        | :heavy_minus_sign:                                                                                                                                                             | Options that are passed to the underlying HTTP request. This can be used to inject extra headers for examples. All `Request` options, except `method` and `body`, are allowed. |
| `options.retries`                                                                                                                                                              | [RetryConfig](../../lib/utils/retryconfig.md)                                                                                                                                  | :heavy_minus_sign:                                                                                                                                                             | Enables retrying HTTP requests under certain failure conditions.                                                                                                               |

### Response

**Promise\<[shared.AdsAudiencemember](../../sdk/models/shared/adsaudiencemember.md)\>**

### Errors

| Error Type      | Status Code     | Content Type    |
| --------------- | --------------- | --------------- |
| errors.SDKError | 4XX, 5XX        | \*/\*           |
# Audiencemember

## Overview

### Available Operations

* [createAdsAudiencemember](#createadsaudiencemember) - Create an audiencemember

## createAdsAudiencemember

Creates a AdsAudiencemember. Provide the unified AdsAudiencemember fields in the request body; they are mapped to the provider's API. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header. Returns the created AdsAudiencemember.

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
      createdAt: new Date("2021-05-06T13:32:24.653Z"),
      id: "db2e7bac-e7fb-4079-8d7e-32b95cae46a5",
      isHashed: false,
      memberCount: 4,
      members: [
        {
          adPersonalizationConsent: "GRANTED",
          adUserDataConsent: "GRANTED",
          companyName: "Crist, Moen and Shanahan",
          country: "US",
          emails: [
            "Dolly.Johnson30@gmail.com",
          ],
          firstName: "Amber",
          jobTitle: "Chief Assurance Administrator",
          lastName: "O'Reilly",
          postalCode: "92677",
        },
        {
          adPersonalizationConsent: "GRANTED",
          adUserDataConsent: "GRANTED",
          country: "US",
          emails: [
            "Isabell.Rowe@gmail.com",
          ],
          firstName: "Antoinette",
          jobTitle: "Senior Mobility Officer",
          lastName: "Grady",
          postalCode: "59733",
        },
        {
          adPersonalizationConsent: "GRANTED",
          adUserDataConsent: "GRANTED",
          companyName: "Considine, Hyatt and D'Amore",
          country: "US",
          emails: [
            "Fannie_Veum@hotmail.com",
          ],
          firstName: "Nayeli",
          lastName: "Hoeger",
          postalCode: "86782",
        },
        {
          adPersonalizationConsent: "GRANTED",
          adUserDataConsent: "GRANTED",
          country: "US",
          emails: [
            "Zelma_Wunsch@gmail.com",
          ],
          firstName: "Gloria",
          lastName: "Bins",
          postalCode: "23737",
        },
      ],
      metadata: [],
      updatedAt: new Date("2025-07-06T09:46:30.039Z"),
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
      createdAt: new Date("2021-05-06T13:32:24.653Z"),
      id: "db2e7bac-e7fb-4079-8d7e-32b95cae46a5",
      isHashed: false,
      memberCount: 4,
      members: [
        {
          adPersonalizationConsent: "GRANTED",
          adUserDataConsent: "GRANTED",
          companyName: "Crist, Moen and Shanahan",
          country: "US",
          emails: [
            "Dolly.Johnson30@gmail.com",
          ],
          firstName: "Amber",
          jobTitle: "Chief Assurance Administrator",
          lastName: "O'Reilly",
          postalCode: "92677",
        },
        {
          adPersonalizationConsent: "GRANTED",
          adUserDataConsent: "GRANTED",
          country: "US",
          emails: [
            "Isabell.Rowe@gmail.com",
          ],
          firstName: "Antoinette",
          jobTitle: "Senior Mobility Officer",
          lastName: "Grady",
          postalCode: "59733",
        },
        {
          adPersonalizationConsent: "GRANTED",
          adUserDataConsent: "GRANTED",
          companyName: "Considine, Hyatt and D'Amore",
          country: "US",
          emails: [
            "Fannie_Veum@hotmail.com",
          ],
          firstName: "Nayeli",
          lastName: "Hoeger",
          postalCode: "86782",
        },
        {
          adPersonalizationConsent: "GRANTED",
          adUserDataConsent: "GRANTED",
          country: "US",
          emails: [
            "Zelma_Wunsch@gmail.com",
          ],
          firstName: "Gloria",
          lastName: "Bins",
          postalCode: "23737",
        },
      ],
      metadata: [],
      updatedAt: new Date("2025-07-06T09:46:30.039Z"),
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
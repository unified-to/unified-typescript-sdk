# Conversionevent

## Overview

### Available Operations

* [createAdsConversionevent](#createadsconversionevent) - Create a conversionevent

## createAdsConversionevent

Creates a AdsConversionevent. Provide the unified AdsConversionevent fields in the request body; they are mapped to the provider's API. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header. Returns the created AdsConversionevent.

### Example Usage

<!-- UsageSnippet language="typescript" operationID="createAdsConversionevent" method="post" path="/ads/{connection_id}/conversionevent" example="ads_conversionevent" -->
```typescript
import { UnifiedTo } from "@unified-api/typescript-sdk";

const unifiedTo = new UnifiedTo({
  security: {
    jwt: "<YOUR_API_KEY_HERE>",
  },
});

async function run() {
  const result = await unifiedTo.conversionevent.createAdsConversionevent({
    adsConversionevent: {
      adUserDataConsent: "GRANTED",
      category: "PURCHASE",
      clickIdentifier: "zP0SnlEAm31SxzqDwKN64seOZNbVauqmHxJ92aed",
      clickIdentifierType: "GCLID",
      createdAt: new Date("2022-10-25T23:05:38.574Z"),
      currency: "USD",
      emails: [
        "Giuseppe71@gmail.com",
      ],
      eventIdentifier: "43af85e4-db0e-4351-968f-8df92f480f7e",
      id: "9de34393-ce21-41c4-983f-ac8318f9b485",
      items: [
        {
          identifier: "uVc1e9Ay",
          priceAmount: 59.20555452397093,
          quantity: 1,
        },
      ],
      metadata: [],
      occurredAt: new Date("2022-10-25T23:05:38.574Z"),
      orderIdentifier: "mkjGTPiZL0HX",
      source: "WEBSITE",
      sourceUrl: "https://circular-mixture.name/",
      type: "CONVERSION",
      updatedAt: new Date("2024-10-19T21:23:25.175Z"),
      userAgent: "Mozilla/5.0 (compatible; MSIE 8.0; Windows NT 5.1; Trident/4.0)",
      valueAmount: 23.588218060322106,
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
import { adsCreateAdsConversionevent } from "@unified-api/typescript-sdk/funcs/adsCreateAdsConversionevent.js";

// Use `UnifiedToCore` for best tree-shaking performance.
// You can create one instance of it to use across an application.
const unifiedTo = new UnifiedToCore({
  security: {
    jwt: "<YOUR_API_KEY_HERE>",
  },
});

async function run() {
  const res = await adsCreateAdsConversionevent(unifiedTo, {
    adsConversionevent: {
      adUserDataConsent: "GRANTED",
      category: "PURCHASE",
      clickIdentifier: "zP0SnlEAm31SxzqDwKN64seOZNbVauqmHxJ92aed",
      clickIdentifierType: "GCLID",
      createdAt: new Date("2022-10-25T23:05:38.574Z"),
      currency: "USD",
      emails: [
        "Giuseppe71@gmail.com",
      ],
      eventIdentifier: "43af85e4-db0e-4351-968f-8df92f480f7e",
      id: "9de34393-ce21-41c4-983f-ac8318f9b485",
      items: [
        {
          identifier: "uVc1e9Ay",
          priceAmount: 59.20555452397093,
          quantity: 1,
        },
      ],
      metadata: [],
      occurredAt: new Date("2022-10-25T23:05:38.574Z"),
      orderIdentifier: "mkjGTPiZL0HX",
      source: "WEBSITE",
      sourceUrl: "https://circular-mixture.name/",
      type: "CONVERSION",
      updatedAt: new Date("2024-10-19T21:23:25.175Z"),
      userAgent: "Mozilla/5.0 (compatible; MSIE 8.0; Windows NT 5.1; Trident/4.0)",
      valueAmount: 23.588218060322106,
    },
    connectionId: "<id>",
  });
  if (res.ok) {
    const { value: result } = res;
    console.log(result);
  } else {
    console.log("adsCreateAdsConversionevent failed:", res.error);
  }
}

run();
```

### Parameters

| Parameter                                                                                                                                                                      | Type                                                                                                                                                                           | Required                                                                                                                                                                       | Description                                                                                                                                                                    |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `request`                                                                                                                                                                      | [operations.CreateAdsConversioneventRequest](../../sdk/models/operations/createadsconversioneventrequest.md)                                                                   | :heavy_check_mark:                                                                                                                                                             | The request object to use for the request.                                                                                                                                     |
| `options`                                                                                                                                                                      | RequestOptions                                                                                                                                                                 | :heavy_minus_sign:                                                                                                                                                             | Used to set various options for making HTTP requests.                                                                                                                          |
| `options.fetchOptions`                                                                                                                                                         | [RequestInit](https://developer.mozilla.org/en-US/docs/Web/API/Request/Request#options)                                                                                        | :heavy_minus_sign:                                                                                                                                                             | Options that are passed to the underlying HTTP request. This can be used to inject extra headers for examples. All `Request` options, except `method` and `body`, are allowed. |
| `options.retries`                                                                                                                                                              | [RetryConfig](../../lib/utils/retryconfig.md)                                                                                                                                  | :heavy_minus_sign:                                                                                                                                                             | Enables retrying HTTP requests under certain failure conditions.                                                                                                               |

### Response

**Promise\<[shared.AdsConversionevent](../../sdk/models/shared/adsconversionevent.md)\>**

### Errors

| Error Type      | Status Code     | Content Type    |
| --------------- | --------------- | --------------- |
| errors.SDKError | 4XX, 5XX        | \*/\*           |
# Affiliate

## Overview

### Available Operations

* [createAffiliatePartner](#createaffiliatepartner) - Create a partner
* [createAffiliateProgram](#createaffiliateprogram) - Create a program
* [getAffiliateConversion](#getaffiliateconversion) - Retrieve a conversion
* [getAffiliatePartner](#getaffiliatepartner) - Retrieve a partner
* [getAffiliateProgram](#getaffiliateprogram) - Retrieve a program
* [listAffiliateConversions](#listaffiliateconversions) - List all conversions
* [listAffiliatePartners](#listaffiliatepartners) - List all partners
* [listAffiliatePrograms](#listaffiliateprograms) - List all programs
* [listAffiliateReports](#listaffiliatereports) - List all reports
* [patchAffiliatePartner](#patchaffiliatepartner) - Update a partner
* [patchAffiliateProgram](#patchaffiliateprogram) - Update a program
* [removeAffiliatePartner](#removeaffiliatepartner) - Remove a partner
* [removeAffiliateProgram](#removeaffiliateprogram) - Remove a program
* [updateAffiliatePartner](#updateaffiliatepartner) - Update a partner
* [updateAffiliateProgram](#updateaffiliateprogram) - Update a program

## createAffiliatePartner

Creates a AffiliatePartner. Provide the unified AffiliatePartner fields in the request body; they are mapped to the provider's API. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header. Returns the created AffiliatePartner.

### Example Usage

<!-- UsageSnippet language="typescript" operationID="createAffiliatePartner" method="post" path="/affiliate/{connection_id}/partner" example="affiliate_partner" -->
```typescript
import { UnifiedTo } from "@unified-api/typescript-sdk";

const unifiedTo = new UnifiedTo({
  security: {
    jwt: "<YOUR_API_KEY_HERE>",
  },
});

async function run() {
  const result = await unifiedTo.affiliate.createAffiliatePartner({
    affiliatePartner: {
      avatarUrl: "https://cdn.jsdelivr.net/gh/faker-js/assets-person-portrait/female/512/55.jpg",
      createdAt: new Date("2020-05-07T10:20:02.883Z"),
      description: "Vaco corrumpo deleo censura soleo defaeco stillicidium eligendi.",
      hasCollaborated: false,
      id: "1b063cb0-33c1-44a6-bc54-1ed7fd5cfa18",
      metadata: [],
      metrics: [
        {
          type: "FOLLOWERS",
          value: 1077486,
        },
        {
          currency: "USD",
          type: "REVENUE",
          value: 8212.79,
        },
        {
          type: "UNITS_SOLD",
          value: 25160,
        },
        {
          type: "ENGAGEMENT_RATE",
          value: 13.37,
        },
      ],
      name: "Harry Schumm",
      region: "VN",
      updatedAt: new Date("2024-09-06T18:20:04.701Z"),
      username: "harry.grant",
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
import { affiliateCreateAffiliatePartner } from "@unified-api/typescript-sdk/funcs/affiliateCreateAffiliatePartner.js";

// Use `UnifiedToCore` for best tree-shaking performance.
// You can create one instance of it to use across an application.
const unifiedTo = new UnifiedToCore({
  security: {
    jwt: "<YOUR_API_KEY_HERE>",
  },
});

async function run() {
  const res = await affiliateCreateAffiliatePartner(unifiedTo, {
    affiliatePartner: {
      avatarUrl: "https://cdn.jsdelivr.net/gh/faker-js/assets-person-portrait/female/512/55.jpg",
      createdAt: new Date("2020-05-07T10:20:02.883Z"),
      description: "Vaco corrumpo deleo censura soleo defaeco stillicidium eligendi.",
      hasCollaborated: false,
      id: "1b063cb0-33c1-44a6-bc54-1ed7fd5cfa18",
      metadata: [],
      metrics: [
        {
          type: "FOLLOWERS",
          value: 1077486,
        },
        {
          currency: "USD",
          type: "REVENUE",
          value: 8212.79,
        },
        {
          type: "UNITS_SOLD",
          value: 25160,
        },
        {
          type: "ENGAGEMENT_RATE",
          value: 13.37,
        },
      ],
      name: "Harry Schumm",
      region: "VN",
      updatedAt: new Date("2024-09-06T18:20:04.701Z"),
      username: "harry.grant",
    },
    connectionId: "<id>",
  });
  if (res.ok) {
    const { value: result } = res;
    console.log(result);
  } else {
    console.log("affiliateCreateAffiliatePartner failed:", res.error);
  }
}

run();
```

### Parameters

| Parameter                                                                                                                                                                      | Type                                                                                                                                                                           | Required                                                                                                                                                                       | Description                                                                                                                                                                    |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `request`                                                                                                                                                                      | [operations.CreateAffiliatePartnerRequest](../../sdk/models/operations/createaffiliatepartnerrequest.md)                                                                       | :heavy_check_mark:                                                                                                                                                             | The request object to use for the request.                                                                                                                                     |
| `options`                                                                                                                                                                      | RequestOptions                                                                                                                                                                 | :heavy_minus_sign:                                                                                                                                                             | Used to set various options for making HTTP requests.                                                                                                                          |
| `options.fetchOptions`                                                                                                                                                         | [RequestInit](https://developer.mozilla.org/en-US/docs/Web/API/Request/Request#options)                                                                                        | :heavy_minus_sign:                                                                                                                                                             | Options that are passed to the underlying HTTP request. This can be used to inject extra headers for examples. All `Request` options, except `method` and `body`, are allowed. |
| `options.retries`                                                                                                                                                              | [RetryConfig](../../lib/utils/retryconfig.md)                                                                                                                                  | :heavy_minus_sign:                                                                                                                                                             | Enables retrying HTTP requests under certain failure conditions.                                                                                                               |

### Response

**Promise\<[shared.AffiliatePartner](../../sdk/models/shared/affiliatepartner.md)\>**

### Errors

| Error Type      | Status Code     | Content Type    |
| --------------- | --------------- | --------------- |
| errors.SDKError | 4XX, 5XX        | \*/\*           |

## createAffiliateProgram

Creates a AffiliateProgram. Provide the unified AffiliateProgram fields in the request body; they are mapped to the provider's API. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header. Returns the created AffiliateProgram.

### Example Usage

<!-- UsageSnippet language="typescript" operationID="createAffiliateProgram" method="post" path="/affiliate/{connection_id}/program" example="affiliate_program" -->
```typescript
import { UnifiedTo } from "@unified-api/typescript-sdk";

const unifiedTo = new UnifiedTo({
  security: {
    jwt: "<YOUR_API_KEY_HERE>",
  },
});

async function run() {
  const result = await unifiedTo.affiliate.createAffiliateProgram({
    affiliateProgram: {
      commissionRate: 23.1,
      createdAt: new Date("2022-01-28T02:01:16.336Z"),
      description: "Summopere acervus triumphus est necessitatibus.",
      endAt: new Date("2025-04-03T02:45:18.058Z"),
      hasFreeSample: true,
      id: "282b7ad0-5d8e-4c25-b2a1-6123baa9b2a4",
      itemIds: [],
      metadata: [],
      metrics: [
        {
          type: "INVITED_PARTNERS",
          value: 0,
        },
        {
          type: "PRODUCTS",
          value: 0,
        },
      ],
      name: "Handcrafted Baby collaboration",
      partnerIds: [],
      startAt: new Date("2025-03-15T06:18:12.925Z"),
      status: "ACTIVE",
      type: "OTHER",
      updatedAt: new Date("2026-08-05T11:32:19.565Z"),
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
import { affiliateCreateAffiliateProgram } from "@unified-api/typescript-sdk/funcs/affiliateCreateAffiliateProgram.js";

// Use `UnifiedToCore` for best tree-shaking performance.
// You can create one instance of it to use across an application.
const unifiedTo = new UnifiedToCore({
  security: {
    jwt: "<YOUR_API_KEY_HERE>",
  },
});

async function run() {
  const res = await affiliateCreateAffiliateProgram(unifiedTo, {
    affiliateProgram: {
      commissionRate: 23.1,
      createdAt: new Date("2022-01-28T02:01:16.336Z"),
      description: "Summopere acervus triumphus est necessitatibus.",
      endAt: new Date("2025-04-03T02:45:18.058Z"),
      hasFreeSample: true,
      id: "282b7ad0-5d8e-4c25-b2a1-6123baa9b2a4",
      itemIds: [],
      metadata: [],
      metrics: [
        {
          type: "INVITED_PARTNERS",
          value: 0,
        },
        {
          type: "PRODUCTS",
          value: 0,
        },
      ],
      name: "Handcrafted Baby collaboration",
      partnerIds: [],
      startAt: new Date("2025-03-15T06:18:12.925Z"),
      status: "ACTIVE",
      type: "OTHER",
      updatedAt: new Date("2026-08-05T11:32:19.565Z"),
    },
    connectionId: "<id>",
  });
  if (res.ok) {
    const { value: result } = res;
    console.log(result);
  } else {
    console.log("affiliateCreateAffiliateProgram failed:", res.error);
  }
}

run();
```

### Parameters

| Parameter                                                                                                                                                                      | Type                                                                                                                                                                           | Required                                                                                                                                                                       | Description                                                                                                                                                                    |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `request`                                                                                                                                                                      | [operations.CreateAffiliateProgramRequest](../../sdk/models/operations/createaffiliateprogramrequest.md)                                                                       | :heavy_check_mark:                                                                                                                                                             | The request object to use for the request.                                                                                                                                     |
| `options`                                                                                                                                                                      | RequestOptions                                                                                                                                                                 | :heavy_minus_sign:                                                                                                                                                             | Used to set various options for making HTTP requests.                                                                                                                          |
| `options.fetchOptions`                                                                                                                                                         | [RequestInit](https://developer.mozilla.org/en-US/docs/Web/API/Request/Request#options)                                                                                        | :heavy_minus_sign:                                                                                                                                                             | Options that are passed to the underlying HTTP request. This can be used to inject extra headers for examples. All `Request` options, except `method` and `body`, are allowed. |
| `options.retries`                                                                                                                                                              | [RetryConfig](../../lib/utils/retryconfig.md)                                                                                                                                  | :heavy_minus_sign:                                                                                                                                                             | Enables retrying HTTP requests under certain failure conditions.                                                                                                               |

### Response

**Promise\<[shared.AffiliateProgram](../../sdk/models/shared/affiliateprogram.md)\>**

### Errors

| Error Type      | Status Code     | Content Type    |
| --------------- | --------------- | --------------- |
| errors.SDKError | 4XX, 5XX        | \*/\*           |

## getAffiliateConversion

Retrieves a single AffiliateConversion by its `id`. Obtain `id` values from the corresponding list endpoint. Use `fields` to return only the fields you need.

### Example Usage

<!-- UsageSnippet language="typescript" operationID="getAffiliateConversion" method="get" path="/affiliate/{connection_id}/conversion/{id}" -->
```typescript
import { UnifiedTo } from "@unified-api/typescript-sdk";

const unifiedTo = new UnifiedTo({
  security: {
    jwt: "<YOUR_API_KEY_HERE>",
  },
});

async function run() {
  const result = await unifiedTo.affiliate.getAffiliateConversion({
    connectionId: "<id>",
    id: "<id>",
  });

  console.log(result);
}

run();
```

### Standalone function

The standalone function version of this method:

```typescript
import { UnifiedToCore } from "@unified-api/typescript-sdk/core.js";
import { conversionGetAffiliateConversion } from "@unified-api/typescript-sdk/funcs/conversionGetAffiliateConversion.js";

// Use `UnifiedToCore` for best tree-shaking performance.
// You can create one instance of it to use across an application.
const unifiedTo = new UnifiedToCore({
  security: {
    jwt: "<YOUR_API_KEY_HERE>",
  },
});

async function run() {
  const res = await conversionGetAffiliateConversion(unifiedTo, {
    connectionId: "<id>",
    id: "<id>",
  });
  if (res.ok) {
    const { value: result } = res;
    console.log(result);
  } else {
    console.log("conversionGetAffiliateConversion failed:", res.error);
  }
}

run();
```

### Parameters

| Parameter                                                                                                                                                                      | Type                                                                                                                                                                           | Required                                                                                                                                                                       | Description                                                                                                                                                                    |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `request`                                                                                                                                                                      | [operations.GetAffiliateConversionRequest](../../sdk/models/operations/getaffiliateconversionrequest.md)                                                                       | :heavy_check_mark:                                                                                                                                                             | The request object to use for the request.                                                                                                                                     |
| `options`                                                                                                                                                                      | RequestOptions                                                                                                                                                                 | :heavy_minus_sign:                                                                                                                                                             | Used to set various options for making HTTP requests.                                                                                                                          |
| `options.fetchOptions`                                                                                                                                                         | [RequestInit](https://developer.mozilla.org/en-US/docs/Web/API/Request/Request#options)                                                                                        | :heavy_minus_sign:                                                                                                                                                             | Options that are passed to the underlying HTTP request. This can be used to inject extra headers for examples. All `Request` options, except `method` and `body`, are allowed. |
| `options.retries`                                                                                                                                                              | [RetryConfig](../../lib/utils/retryconfig.md)                                                                                                                                  | :heavy_minus_sign:                                                                                                                                                             | Enables retrying HTTP requests under certain failure conditions.                                                                                                               |

### Response

**Promise\<[shared.AffiliateConversion](../../sdk/models/shared/affiliateconversion.md)\>**

### Errors

| Error Type      | Status Code     | Content Type    |
| --------------- | --------------- | --------------- |
| errors.SDKError | 4XX, 5XX        | \*/\*           |

## getAffiliatePartner

Retrieves a single AffiliatePartner by its `id`. Obtain `id` values from the corresponding list endpoint. Use `fields` to return only the fields you need.

### Example Usage

<!-- UsageSnippet language="typescript" operationID="getAffiliatePartner" method="get" path="/affiliate/{connection_id}/partner/{id}" -->
```typescript
import { UnifiedTo } from "@unified-api/typescript-sdk";

const unifiedTo = new UnifiedTo({
  security: {
    jwt: "<YOUR_API_KEY_HERE>",
  },
});

async function run() {
  const result = await unifiedTo.affiliate.getAffiliatePartner({
    connectionId: "<id>",
    id: "<id>",
  });

  console.log(result);
}

run();
```

### Standalone function

The standalone function version of this method:

```typescript
import { UnifiedToCore } from "@unified-api/typescript-sdk/core.js";
import { affiliateGetAffiliatePartner } from "@unified-api/typescript-sdk/funcs/affiliateGetAffiliatePartner.js";

// Use `UnifiedToCore` for best tree-shaking performance.
// You can create one instance of it to use across an application.
const unifiedTo = new UnifiedToCore({
  security: {
    jwt: "<YOUR_API_KEY_HERE>",
  },
});

async function run() {
  const res = await affiliateGetAffiliatePartner(unifiedTo, {
    connectionId: "<id>",
    id: "<id>",
  });
  if (res.ok) {
    const { value: result } = res;
    console.log(result);
  } else {
    console.log("affiliateGetAffiliatePartner failed:", res.error);
  }
}

run();
```

### Parameters

| Parameter                                                                                                                                                                      | Type                                                                                                                                                                           | Required                                                                                                                                                                       | Description                                                                                                                                                                    |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `request`                                                                                                                                                                      | [operations.GetAffiliatePartnerRequest](../../sdk/models/operations/getaffiliatepartnerrequest.md)                                                                             | :heavy_check_mark:                                                                                                                                                             | The request object to use for the request.                                                                                                                                     |
| `options`                                                                                                                                                                      | RequestOptions                                                                                                                                                                 | :heavy_minus_sign:                                                                                                                                                             | Used to set various options for making HTTP requests.                                                                                                                          |
| `options.fetchOptions`                                                                                                                                                         | [RequestInit](https://developer.mozilla.org/en-US/docs/Web/API/Request/Request#options)                                                                                        | :heavy_minus_sign:                                                                                                                                                             | Options that are passed to the underlying HTTP request. This can be used to inject extra headers for examples. All `Request` options, except `method` and `body`, are allowed. |
| `options.retries`                                                                                                                                                              | [RetryConfig](../../lib/utils/retryconfig.md)                                                                                                                                  | :heavy_minus_sign:                                                                                                                                                             | Enables retrying HTTP requests under certain failure conditions.                                                                                                               |

### Response

**Promise\<[shared.AffiliatePartner](../../sdk/models/shared/affiliatepartner.md)\>**

### Errors

| Error Type      | Status Code     | Content Type    |
| --------------- | --------------- | --------------- |
| errors.SDKError | 4XX, 5XX        | \*/\*           |

## getAffiliateProgram

Retrieves a single AffiliateProgram by its `id`. Obtain `id` values from the corresponding list endpoint. Use `fields` to return only the fields you need.

### Example Usage

<!-- UsageSnippet language="typescript" operationID="getAffiliateProgram" method="get" path="/affiliate/{connection_id}/program/{id}" -->
```typescript
import { UnifiedTo } from "@unified-api/typescript-sdk";

const unifiedTo = new UnifiedTo({
  security: {
    jwt: "<YOUR_API_KEY_HERE>",
  },
});

async function run() {
  const result = await unifiedTo.affiliate.getAffiliateProgram({
    connectionId: "<id>",
    id: "<id>",
  });

  console.log(result);
}

run();
```

### Standalone function

The standalone function version of this method:

```typescript
import { UnifiedToCore } from "@unified-api/typescript-sdk/core.js";
import { affiliateGetAffiliateProgram } from "@unified-api/typescript-sdk/funcs/affiliateGetAffiliateProgram.js";

// Use `UnifiedToCore` for best tree-shaking performance.
// You can create one instance of it to use across an application.
const unifiedTo = new UnifiedToCore({
  security: {
    jwt: "<YOUR_API_KEY_HERE>",
  },
});

async function run() {
  const res = await affiliateGetAffiliateProgram(unifiedTo, {
    connectionId: "<id>",
    id: "<id>",
  });
  if (res.ok) {
    const { value: result } = res;
    console.log(result);
  } else {
    console.log("affiliateGetAffiliateProgram failed:", res.error);
  }
}

run();
```

### Parameters

| Parameter                                                                                                                                                                      | Type                                                                                                                                                                           | Required                                                                                                                                                                       | Description                                                                                                                                                                    |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `request`                                                                                                                                                                      | [operations.GetAffiliateProgramRequest](../../sdk/models/operations/getaffiliateprogramrequest.md)                                                                             | :heavy_check_mark:                                                                                                                                                             | The request object to use for the request.                                                                                                                                     |
| `options`                                                                                                                                                                      | RequestOptions                                                                                                                                                                 | :heavy_minus_sign:                                                                                                                                                             | Used to set various options for making HTTP requests.                                                                                                                          |
| `options.fetchOptions`                                                                                                                                                         | [RequestInit](https://developer.mozilla.org/en-US/docs/Web/API/Request/Request#options)                                                                                        | :heavy_minus_sign:                                                                                                                                                             | Options that are passed to the underlying HTTP request. This can be used to inject extra headers for examples. All `Request` options, except `method` and `body`, are allowed. |
| `options.retries`                                                                                                                                                              | [RetryConfig](../../lib/utils/retryconfig.md)                                                                                                                                  | :heavy_minus_sign:                                                                                                                                                             | Enables retrying HTTP requests under certain failure conditions.                                                                                                               |

### Response

**Promise\<[shared.AffiliateProgram](../../sdk/models/shared/affiliateprogram.md)\>**

### Errors

| Error Type      | Status Code     | Content Type    |
| --------------- | --------------- | --------------- |
| errors.SDKError | 4XX, 5XX        | \*/\*           |

## listAffiliateConversions

Returns a list of AffiliateConversions. Narrow the results with the query parameters before paging, then page through them with `limit` and `offset` (the default and maximum page size depend on the integration). Use `fields` to return only the fields you need and reduce the response size. When the integration supports a total count, it is returned in the `X-Total-Count` response header. Some integrations name filters they could not apply in the `X-Unified-Ignored-Filters` response header. Use each item's `id` to retrieve, update, or delete it where those operations are supported.

### Example Usage

<!-- UsageSnippet language="typescript" operationID="listAffiliateConversions" method="get" path="/affiliate/{connection_id}/conversion" -->
```typescript
import { UnifiedTo } from "@unified-api/typescript-sdk";

const unifiedTo = new UnifiedTo({
  security: {
    jwt: "<YOUR_API_KEY_HERE>",
  },
});

async function run() {
  const result = await unifiedTo.affiliate.listAffiliateConversions({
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
import { conversionListAffiliateConversions } from "@unified-api/typescript-sdk/funcs/conversionListAffiliateConversions.js";

// Use `UnifiedToCore` for best tree-shaking performance.
// You can create one instance of it to use across an application.
const unifiedTo = new UnifiedToCore({
  security: {
    jwt: "<YOUR_API_KEY_HERE>",
  },
});

async function run() {
  const res = await conversionListAffiliateConversions(unifiedTo, {
    connectionId: "<id>",
  });
  if (res.ok) {
    const { value: result } = res;
    console.log(result);
  } else {
    console.log("conversionListAffiliateConversions failed:", res.error);
  }
}

run();
```

### Parameters

| Parameter                                                                                                                                                                      | Type                                                                                                                                                                           | Required                                                                                                                                                                       | Description                                                                                                                                                                    |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `request`                                                                                                                                                                      | [operations.ListAffiliateConversionsRequest](../../sdk/models/operations/listaffiliateconversionsrequest.md)                                                                   | :heavy_check_mark:                                                                                                                                                             | The request object to use for the request.                                                                                                                                     |
| `options`                                                                                                                                                                      | RequestOptions                                                                                                                                                                 | :heavy_minus_sign:                                                                                                                                                             | Used to set various options for making HTTP requests.                                                                                                                          |
| `options.fetchOptions`                                                                                                                                                         | [RequestInit](https://developer.mozilla.org/en-US/docs/Web/API/Request/Request#options)                                                                                        | :heavy_minus_sign:                                                                                                                                                             | Options that are passed to the underlying HTTP request. This can be used to inject extra headers for examples. All `Request` options, except `method` and `body`, are allowed. |
| `options.retries`                                                                                                                                                              | [RetryConfig](../../lib/utils/retryconfig.md)                                                                                                                                  | :heavy_minus_sign:                                                                                                                                                             | Enables retrying HTTP requests under certain failure conditions.                                                                                                               |

### Response

**Promise\<[shared.AffiliateConversion[]](../../models/.md)\>**

### Errors

| Error Type      | Status Code     | Content Type    |
| --------------- | --------------- | --------------- |
| errors.SDKError | 4XX, 5XX        | \*/\*           |

## listAffiliatePartners

Returns a list of AffiliatePartners. Narrow the results with the query parameters before paging, then page through them with `limit` and `offset` (the default and maximum page size depend on the integration). Use `fields` to return only the fields you need and reduce the response size. When the integration supports a total count, it is returned in the `X-Total-Count` response header. Some integrations name filters they could not apply in the `X-Unified-Ignored-Filters` response header. Use each item's `id` to retrieve, update, or delete it where those operations are supported.

### Example Usage

<!-- UsageSnippet language="typescript" operationID="listAffiliatePartners" method="get" path="/affiliate/{connection_id}/partner" -->
```typescript
import { UnifiedTo } from "@unified-api/typescript-sdk";

const unifiedTo = new UnifiedTo({
  security: {
    jwt: "<YOUR_API_KEY_HERE>",
  },
});

async function run() {
  const result = await unifiedTo.affiliate.listAffiliatePartners({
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
import { affiliateListAffiliatePartners } from "@unified-api/typescript-sdk/funcs/affiliateListAffiliatePartners.js";

// Use `UnifiedToCore` for best tree-shaking performance.
// You can create one instance of it to use across an application.
const unifiedTo = new UnifiedToCore({
  security: {
    jwt: "<YOUR_API_KEY_HERE>",
  },
});

async function run() {
  const res = await affiliateListAffiliatePartners(unifiedTo, {
    connectionId: "<id>",
  });
  if (res.ok) {
    const { value: result } = res;
    console.log(result);
  } else {
    console.log("affiliateListAffiliatePartners failed:", res.error);
  }
}

run();
```

### Parameters

| Parameter                                                                                                                                                                      | Type                                                                                                                                                                           | Required                                                                                                                                                                       | Description                                                                                                                                                                    |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `request`                                                                                                                                                                      | [operations.ListAffiliatePartnersRequest](../../sdk/models/operations/listaffiliatepartnersrequest.md)                                                                         | :heavy_check_mark:                                                                                                                                                             | The request object to use for the request.                                                                                                                                     |
| `options`                                                                                                                                                                      | RequestOptions                                                                                                                                                                 | :heavy_minus_sign:                                                                                                                                                             | Used to set various options for making HTTP requests.                                                                                                                          |
| `options.fetchOptions`                                                                                                                                                         | [RequestInit](https://developer.mozilla.org/en-US/docs/Web/API/Request/Request#options)                                                                                        | :heavy_minus_sign:                                                                                                                                                             | Options that are passed to the underlying HTTP request. This can be used to inject extra headers for examples. All `Request` options, except `method` and `body`, are allowed. |
| `options.retries`                                                                                                                                                              | [RetryConfig](../../lib/utils/retryconfig.md)                                                                                                                                  | :heavy_minus_sign:                                                                                                                                                             | Enables retrying HTTP requests under certain failure conditions.                                                                                                               |

### Response

**Promise\<[shared.AffiliatePartner[]](../../models/.md)\>**

### Errors

| Error Type      | Status Code     | Content Type    |
| --------------- | --------------- | --------------- |
| errors.SDKError | 4XX, 5XX        | \*/\*           |

## listAffiliatePrograms

Returns a list of AffiliatePrograms. Narrow the results with the query parameters before paging, then page through them with `limit` and `offset` (the default and maximum page size depend on the integration). Use `fields` to return only the fields you need and reduce the response size. When the integration supports a total count, it is returned in the `X-Total-Count` response header. Some integrations name filters they could not apply in the `X-Unified-Ignored-Filters` response header. Use each item's `id` to retrieve, update, or delete it where those operations are supported.

### Example Usage

<!-- UsageSnippet language="typescript" operationID="listAffiliatePrograms" method="get" path="/affiliate/{connection_id}/program" -->
```typescript
import { UnifiedTo } from "@unified-api/typescript-sdk";

const unifiedTo = new UnifiedTo({
  security: {
    jwt: "<YOUR_API_KEY_HERE>",
  },
});

async function run() {
  const result = await unifiedTo.affiliate.listAffiliatePrograms({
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
import { affiliateListAffiliatePrograms } from "@unified-api/typescript-sdk/funcs/affiliateListAffiliatePrograms.js";

// Use `UnifiedToCore` for best tree-shaking performance.
// You can create one instance of it to use across an application.
const unifiedTo = new UnifiedToCore({
  security: {
    jwt: "<YOUR_API_KEY_HERE>",
  },
});

async function run() {
  const res = await affiliateListAffiliatePrograms(unifiedTo, {
    connectionId: "<id>",
  });
  if (res.ok) {
    const { value: result } = res;
    console.log(result);
  } else {
    console.log("affiliateListAffiliatePrograms failed:", res.error);
  }
}

run();
```

### Parameters

| Parameter                                                                                                                                                                      | Type                                                                                                                                                                           | Required                                                                                                                                                                       | Description                                                                                                                                                                    |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `request`                                                                                                                                                                      | [operations.ListAffiliateProgramsRequest](../../sdk/models/operations/listaffiliateprogramsrequest.md)                                                                         | :heavy_check_mark:                                                                                                                                                             | The request object to use for the request.                                                                                                                                     |
| `options`                                                                                                                                                                      | RequestOptions                                                                                                                                                                 | :heavy_minus_sign:                                                                                                                                                             | Used to set various options for making HTTP requests.                                                                                                                          |
| `options.fetchOptions`                                                                                                                                                         | [RequestInit](https://developer.mozilla.org/en-US/docs/Web/API/Request/Request#options)                                                                                        | :heavy_minus_sign:                                                                                                                                                             | Options that are passed to the underlying HTTP request. This can be used to inject extra headers for examples. All `Request` options, except `method` and `body`, are allowed. |
| `options.retries`                                                                                                                                                              | [RetryConfig](../../lib/utils/retryconfig.md)                                                                                                                                  | :heavy_minus_sign:                                                                                                                                                             | Enables retrying HTTP requests under certain failure conditions.                                                                                                               |

### Response

**Promise\<[shared.AffiliateProgram[]](../../models/.md)\>**

### Errors

| Error Type      | Status Code     | Content Type    |
| --------------- | --------------- | --------------- |
| errors.SDKError | 4XX, 5XX        | \*/\*           |

## listAffiliateReports

Returns a list of AffiliateReports. Narrow the results with the query parameters before paging, then page through them with `limit` and `offset` (the default and maximum page size depend on the integration). Use `fields` to return only the fields you need and reduce the response size. When the integration supports a total count, it is returned in the `X-Total-Count` response header. Some integrations name filters they could not apply in the `X-Unified-Ignored-Filters` response header. Use each item's `id` to retrieve, update, or delete it where those operations are supported.

### Example Usage

<!-- UsageSnippet language="typescript" operationID="listAffiliateReports" method="get" path="/affiliate/{connection_id}/report" -->
```typescript
import { UnifiedTo } from "@unified-api/typescript-sdk";

const unifiedTo = new UnifiedTo({
  security: {
    jwt: "<YOUR_API_KEY_HERE>",
  },
});

async function run() {
  const result = await unifiedTo.affiliate.listAffiliateReports({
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
import { reportListAffiliateReports } from "@unified-api/typescript-sdk/funcs/reportListAffiliateReports.js";

// Use `UnifiedToCore` for best tree-shaking performance.
// You can create one instance of it to use across an application.
const unifiedTo = new UnifiedToCore({
  security: {
    jwt: "<YOUR_API_KEY_HERE>",
  },
});

async function run() {
  const res = await reportListAffiliateReports(unifiedTo, {
    connectionId: "<id>",
  });
  if (res.ok) {
    const { value: result } = res;
    console.log(result);
  } else {
    console.log("reportListAffiliateReports failed:", res.error);
  }
}

run();
```

### Parameters

| Parameter                                                                                                                                                                      | Type                                                                                                                                                                           | Required                                                                                                                                                                       | Description                                                                                                                                                                    |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `request`                                                                                                                                                                      | [operations.ListAffiliateReportsRequest](../../sdk/models/operations/listaffiliatereportsrequest.md)                                                                           | :heavy_check_mark:                                                                                                                                                             | The request object to use for the request.                                                                                                                                     |
| `options`                                                                                                                                                                      | RequestOptions                                                                                                                                                                 | :heavy_minus_sign:                                                                                                                                                             | Used to set various options for making HTTP requests.                                                                                                                          |
| `options.fetchOptions`                                                                                                                                                         | [RequestInit](https://developer.mozilla.org/en-US/docs/Web/API/Request/Request#options)                                                                                        | :heavy_minus_sign:                                                                                                                                                             | Options that are passed to the underlying HTTP request. This can be used to inject extra headers for examples. All `Request` options, except `method` and `body`, are allowed. |
| `options.retries`                                                                                                                                                              | [RetryConfig](../../lib/utils/retryconfig.md)                                                                                                                                  | :heavy_minus_sign:                                                                                                                                                             | Enables retrying HTTP requests under certain failure conditions.                                                                                                               |

### Response

**Promise\<[shared.AffiliateReport[]](../../models/.md)\>**

### Errors

| Error Type      | Status Code     | Content Type    |
| --------------- | --------------- | --------------- |
| errors.SDKError | 4XX, 5XX        | \*/\*           |

## patchAffiliatePartner

Updates the AffiliatePartner identified by `id`. Provide the unified AffiliatePartner fields to change in the request body. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header.

### Example Usage

<!-- UsageSnippet language="typescript" operationID="patchAffiliatePartner" method="patch" path="/affiliate/{connection_id}/partner/{id}" example="affiliate_partner" -->
```typescript
import { UnifiedTo } from "@unified-api/typescript-sdk";

const unifiedTo = new UnifiedTo({
  security: {
    jwt: "<YOUR_API_KEY_HERE>",
  },
});

async function run() {
  const result = await unifiedTo.affiliate.patchAffiliatePartner({
    affiliatePartner: {
      avatarUrl: "https://cdn.jsdelivr.net/gh/faker-js/assets-person-portrait/female/512/55.jpg",
      createdAt: new Date("2020-05-07T10:20:02.883Z"),
      description: "Vaco corrumpo deleo censura soleo defaeco stillicidium eligendi.",
      hasCollaborated: false,
      id: "f1315628-2e25-41bf-8ecc-6d5e3a401a5f",
      metadata: [],
      metrics: [
        {
          type: "FOLLOWERS",
          value: 1077486,
        },
        {
          currency: "USD",
          type: "REVENUE",
          value: 8212.79,
        },
        {
          type: "UNITS_SOLD",
          value: 25160,
        },
        {
          type: "ENGAGEMENT_RATE",
          value: 13.37,
        },
      ],
      name: "Harry Schumm",
      region: "VN",
      updatedAt: new Date("2024-09-06T18:20:04.707Z"),
      username: "harry.grant",
    },
    connectionId: "<id>",
    id: "<id>",
  });

  console.log(result);
}

run();
```

### Standalone function

The standalone function version of this method:

```typescript
import { UnifiedToCore } from "@unified-api/typescript-sdk/core.js";
import { affiliatePatchAffiliatePartner } from "@unified-api/typescript-sdk/funcs/affiliatePatchAffiliatePartner.js";

// Use `UnifiedToCore` for best tree-shaking performance.
// You can create one instance of it to use across an application.
const unifiedTo = new UnifiedToCore({
  security: {
    jwt: "<YOUR_API_KEY_HERE>",
  },
});

async function run() {
  const res = await affiliatePatchAffiliatePartner(unifiedTo, {
    affiliatePartner: {
      avatarUrl: "https://cdn.jsdelivr.net/gh/faker-js/assets-person-portrait/female/512/55.jpg",
      createdAt: new Date("2020-05-07T10:20:02.883Z"),
      description: "Vaco corrumpo deleo censura soleo defaeco stillicidium eligendi.",
      hasCollaborated: false,
      id: "f1315628-2e25-41bf-8ecc-6d5e3a401a5f",
      metadata: [],
      metrics: [
        {
          type: "FOLLOWERS",
          value: 1077486,
        },
        {
          currency: "USD",
          type: "REVENUE",
          value: 8212.79,
        },
        {
          type: "UNITS_SOLD",
          value: 25160,
        },
        {
          type: "ENGAGEMENT_RATE",
          value: 13.37,
        },
      ],
      name: "Harry Schumm",
      region: "VN",
      updatedAt: new Date("2024-09-06T18:20:04.707Z"),
      username: "harry.grant",
    },
    connectionId: "<id>",
    id: "<id>",
  });
  if (res.ok) {
    const { value: result } = res;
    console.log(result);
  } else {
    console.log("affiliatePatchAffiliatePartner failed:", res.error);
  }
}

run();
```

### Parameters

| Parameter                                                                                                                                                                      | Type                                                                                                                                                                           | Required                                                                                                                                                                       | Description                                                                                                                                                                    |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `request`                                                                                                                                                                      | [operations.PatchAffiliatePartnerRequest](../../sdk/models/operations/patchaffiliatepartnerrequest.md)                                                                         | :heavy_check_mark:                                                                                                                                                             | The request object to use for the request.                                                                                                                                     |
| `options`                                                                                                                                                                      | RequestOptions                                                                                                                                                                 | :heavy_minus_sign:                                                                                                                                                             | Used to set various options for making HTTP requests.                                                                                                                          |
| `options.fetchOptions`                                                                                                                                                         | [RequestInit](https://developer.mozilla.org/en-US/docs/Web/API/Request/Request#options)                                                                                        | :heavy_minus_sign:                                                                                                                                                             | Options that are passed to the underlying HTTP request. This can be used to inject extra headers for examples. All `Request` options, except `method` and `body`, are allowed. |
| `options.retries`                                                                                                                                                              | [RetryConfig](../../lib/utils/retryconfig.md)                                                                                                                                  | :heavy_minus_sign:                                                                                                                                                             | Enables retrying HTTP requests under certain failure conditions.                                                                                                               |

### Response

**Promise\<[shared.AffiliatePartner](../../sdk/models/shared/affiliatepartner.md)\>**

### Errors

| Error Type      | Status Code     | Content Type    |
| --------------- | --------------- | --------------- |
| errors.SDKError | 4XX, 5XX        | \*/\*           |

## patchAffiliateProgram

Updates the AffiliateProgram identified by `id`. Provide the unified AffiliateProgram fields to change in the request body. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header.

### Example Usage

<!-- UsageSnippet language="typescript" operationID="patchAffiliateProgram" method="patch" path="/affiliate/{connection_id}/program/{id}" example="affiliate_program" -->
```typescript
import { UnifiedTo } from "@unified-api/typescript-sdk";

const unifiedTo = new UnifiedTo({
  security: {
    jwt: "<YOUR_API_KEY_HERE>",
  },
});

async function run() {
  const result = await unifiedTo.affiliate.patchAffiliateProgram({
    affiliateProgram: {
      commissionRate: 23.1,
      createdAt: new Date("2022-01-28T02:01:16.336Z"),
      description: "Summopere acervus triumphus est necessitatibus.",
      endAt: new Date("2025-04-03T02:45:18.061Z"),
      hasFreeSample: true,
      id: "6d1d25bf-1b93-4be8-9cb5-d56189f386d7",
      itemIds: [],
      metadata: [],
      metrics: [
        {
          type: "INVITED_PARTNERS",
          value: 0,
        },
        {
          type: "PRODUCTS",
          value: 0,
        },
      ],
      name: "Handcrafted Baby collaboration",
      partnerIds: [],
      startAt: new Date("2025-03-15T06:18:12.928Z"),
      status: "ACTIVE",
      type: "OTHER",
      updatedAt: new Date("2026-08-05T11:32:19.571Z"),
    },
    connectionId: "<id>",
    id: "<id>",
  });

  console.log(result);
}

run();
```

### Standalone function

The standalone function version of this method:

```typescript
import { UnifiedToCore } from "@unified-api/typescript-sdk/core.js";
import { affiliatePatchAffiliateProgram } from "@unified-api/typescript-sdk/funcs/affiliatePatchAffiliateProgram.js";

// Use `UnifiedToCore` for best tree-shaking performance.
// You can create one instance of it to use across an application.
const unifiedTo = new UnifiedToCore({
  security: {
    jwt: "<YOUR_API_KEY_HERE>",
  },
});

async function run() {
  const res = await affiliatePatchAffiliateProgram(unifiedTo, {
    affiliateProgram: {
      commissionRate: 23.1,
      createdAt: new Date("2022-01-28T02:01:16.336Z"),
      description: "Summopere acervus triumphus est necessitatibus.",
      endAt: new Date("2025-04-03T02:45:18.061Z"),
      hasFreeSample: true,
      id: "6d1d25bf-1b93-4be8-9cb5-d56189f386d7",
      itemIds: [],
      metadata: [],
      metrics: [
        {
          type: "INVITED_PARTNERS",
          value: 0,
        },
        {
          type: "PRODUCTS",
          value: 0,
        },
      ],
      name: "Handcrafted Baby collaboration",
      partnerIds: [],
      startAt: new Date("2025-03-15T06:18:12.928Z"),
      status: "ACTIVE",
      type: "OTHER",
      updatedAt: new Date("2026-08-05T11:32:19.571Z"),
    },
    connectionId: "<id>",
    id: "<id>",
  });
  if (res.ok) {
    const { value: result } = res;
    console.log(result);
  } else {
    console.log("affiliatePatchAffiliateProgram failed:", res.error);
  }
}

run();
```

### Parameters

| Parameter                                                                                                                                                                      | Type                                                                                                                                                                           | Required                                                                                                                                                                       | Description                                                                                                                                                                    |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `request`                                                                                                                                                                      | [operations.PatchAffiliateProgramRequest](../../sdk/models/operations/patchaffiliateprogramrequest.md)                                                                         | :heavy_check_mark:                                                                                                                                                             | The request object to use for the request.                                                                                                                                     |
| `options`                                                                                                                                                                      | RequestOptions                                                                                                                                                                 | :heavy_minus_sign:                                                                                                                                                             | Used to set various options for making HTTP requests.                                                                                                                          |
| `options.fetchOptions`                                                                                                                                                         | [RequestInit](https://developer.mozilla.org/en-US/docs/Web/API/Request/Request#options)                                                                                        | :heavy_minus_sign:                                                                                                                                                             | Options that are passed to the underlying HTTP request. This can be used to inject extra headers for examples. All `Request` options, except `method` and `body`, are allowed. |
| `options.retries`                                                                                                                                                              | [RetryConfig](../../lib/utils/retryconfig.md)                                                                                                                                  | :heavy_minus_sign:                                                                                                                                                             | Enables retrying HTTP requests under certain failure conditions.                                                                                                               |

### Response

**Promise\<[shared.AffiliateProgram](../../sdk/models/shared/affiliateprogram.md)\>**

### Errors

| Error Type      | Status Code     | Content Type    |
| --------------- | --------------- | --------------- |
| errors.SDKError | 4XX, 5XX        | \*/\*           |

## removeAffiliatePartner

Deletes the AffiliatePartner identified by `id`.

### Example Usage

<!-- UsageSnippet language="typescript" operationID="removeAffiliatePartner" method="delete" path="/affiliate/{connection_id}/partner/{id}" -->
```typescript
import { UnifiedTo } from "@unified-api/typescript-sdk";

const unifiedTo = new UnifiedTo({
  security: {
    jwt: "<YOUR_API_KEY_HERE>",
  },
});

async function run() {
  const result = await unifiedTo.affiliate.removeAffiliatePartner({
    connectionId: "<id>",
    id: "<id>",
  });

  console.log(result);
}

run();
```

### Standalone function

The standalone function version of this method:

```typescript
import { UnifiedToCore } from "@unified-api/typescript-sdk/core.js";
import { affiliateRemoveAffiliatePartner } from "@unified-api/typescript-sdk/funcs/affiliateRemoveAffiliatePartner.js";

// Use `UnifiedToCore` for best tree-shaking performance.
// You can create one instance of it to use across an application.
const unifiedTo = new UnifiedToCore({
  security: {
    jwt: "<YOUR_API_KEY_HERE>",
  },
});

async function run() {
  const res = await affiliateRemoveAffiliatePartner(unifiedTo, {
    connectionId: "<id>",
    id: "<id>",
  });
  if (res.ok) {
    const { value: result } = res;
    console.log(result);
  } else {
    console.log("affiliateRemoveAffiliatePartner failed:", res.error);
  }
}

run();
```

### Parameters

| Parameter                                                                                                                                                                      | Type                                                                                                                                                                           | Required                                                                                                                                                                       | Description                                                                                                                                                                    |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `request`                                                                                                                                                                      | [operations.RemoveAffiliatePartnerRequest](../../sdk/models/operations/removeaffiliatepartnerrequest.md)                                                                       | :heavy_check_mark:                                                                                                                                                             | The request object to use for the request.                                                                                                                                     |
| `options`                                                                                                                                                                      | RequestOptions                                                                                                                                                                 | :heavy_minus_sign:                                                                                                                                                             | Used to set various options for making HTTP requests.                                                                                                                          |
| `options.fetchOptions`                                                                                                                                                         | [RequestInit](https://developer.mozilla.org/en-US/docs/Web/API/Request/Request#options)                                                                                        | :heavy_minus_sign:                                                                                                                                                             | Options that are passed to the underlying HTTP request. This can be used to inject extra headers for examples. All `Request` options, except `method` and `body`, are allowed. |
| `options.retries`                                                                                                                                                              | [RetryConfig](../../lib/utils/retryconfig.md)                                                                                                                                  | :heavy_minus_sign:                                                                                                                                                             | Enables retrying HTTP requests under certain failure conditions.                                                                                                               |

### Response

**Promise\<[operations.RemoveAffiliatePartnerResponse](../../sdk/models/operations/removeaffiliatepartnerresponse.md)\>**

### Errors

| Error Type      | Status Code     | Content Type    |
| --------------- | --------------- | --------------- |
| errors.SDKError | 4XX, 5XX        | \*/\*           |

## removeAffiliateProgram

Deletes the AffiliateProgram identified by `id`.

### Example Usage

<!-- UsageSnippet language="typescript" operationID="removeAffiliateProgram" method="delete" path="/affiliate/{connection_id}/program/{id}" -->
```typescript
import { UnifiedTo } from "@unified-api/typescript-sdk";

const unifiedTo = new UnifiedTo({
  security: {
    jwt: "<YOUR_API_KEY_HERE>",
  },
});

async function run() {
  const result = await unifiedTo.affiliate.removeAffiliateProgram({
    connectionId: "<id>",
    id: "<id>",
  });

  console.log(result);
}

run();
```

### Standalone function

The standalone function version of this method:

```typescript
import { UnifiedToCore } from "@unified-api/typescript-sdk/core.js";
import { affiliateRemoveAffiliateProgram } from "@unified-api/typescript-sdk/funcs/affiliateRemoveAffiliateProgram.js";

// Use `UnifiedToCore` for best tree-shaking performance.
// You can create one instance of it to use across an application.
const unifiedTo = new UnifiedToCore({
  security: {
    jwt: "<YOUR_API_KEY_HERE>",
  },
});

async function run() {
  const res = await affiliateRemoveAffiliateProgram(unifiedTo, {
    connectionId: "<id>",
    id: "<id>",
  });
  if (res.ok) {
    const { value: result } = res;
    console.log(result);
  } else {
    console.log("affiliateRemoveAffiliateProgram failed:", res.error);
  }
}

run();
```

### Parameters

| Parameter                                                                                                                                                                      | Type                                                                                                                                                                           | Required                                                                                                                                                                       | Description                                                                                                                                                                    |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `request`                                                                                                                                                                      | [operations.RemoveAffiliateProgramRequest](../../sdk/models/operations/removeaffiliateprogramrequest.md)                                                                       | :heavy_check_mark:                                                                                                                                                             | The request object to use for the request.                                                                                                                                     |
| `options`                                                                                                                                                                      | RequestOptions                                                                                                                                                                 | :heavy_minus_sign:                                                                                                                                                             | Used to set various options for making HTTP requests.                                                                                                                          |
| `options.fetchOptions`                                                                                                                                                         | [RequestInit](https://developer.mozilla.org/en-US/docs/Web/API/Request/Request#options)                                                                                        | :heavy_minus_sign:                                                                                                                                                             | Options that are passed to the underlying HTTP request. This can be used to inject extra headers for examples. All `Request` options, except `method` and `body`, are allowed. |
| `options.retries`                                                                                                                                                              | [RetryConfig](../../lib/utils/retryconfig.md)                                                                                                                                  | :heavy_minus_sign:                                                                                                                                                             | Enables retrying HTTP requests under certain failure conditions.                                                                                                               |

### Response

**Promise\<[operations.RemoveAffiliateProgramResponse](../../sdk/models/operations/removeaffiliateprogramresponse.md)\>**

### Errors

| Error Type      | Status Code     | Content Type    |
| --------------- | --------------- | --------------- |
| errors.SDKError | 4XX, 5XX        | \*/\*           |

## updateAffiliatePartner

Updates the AffiliatePartner identified by `id`. Provide the unified AffiliatePartner fields to change in the request body. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header.

### Example Usage

<!-- UsageSnippet language="typescript" operationID="updateAffiliatePartner" method="put" path="/affiliate/{connection_id}/partner/{id}" example="affiliate_partner" -->
```typescript
import { UnifiedTo } from "@unified-api/typescript-sdk";

const unifiedTo = new UnifiedTo({
  security: {
    jwt: "<YOUR_API_KEY_HERE>",
  },
});

async function run() {
  const result = await unifiedTo.affiliate.updateAffiliatePartner({
    affiliatePartner: {
      avatarUrl: "https://cdn.jsdelivr.net/gh/faker-js/assets-person-portrait/female/512/55.jpg",
      createdAt: new Date("2020-05-07T10:20:02.883Z"),
      description: "Vaco corrumpo deleo censura soleo defaeco stillicidium eligendi.",
      hasCollaborated: false,
      id: "f1315628-2e25-41bf-8ecc-6d5e3a401a5f",
      metadata: [],
      metrics: [
        {
          type: "FOLLOWERS",
          value: 1077486,
        },
        {
          currency: "USD",
          type: "REVENUE",
          value: 8212.79,
        },
        {
          type: "UNITS_SOLD",
          value: 25160,
        },
        {
          type: "ENGAGEMENT_RATE",
          value: 13.37,
        },
      ],
      name: "Harry Schumm",
      region: "VN",
      updatedAt: new Date("2024-09-06T18:20:04.707Z"),
      username: "harry.grant",
    },
    connectionId: "<id>",
    id: "<id>",
  });

  console.log(result);
}

run();
```

### Standalone function

The standalone function version of this method:

```typescript
import { UnifiedToCore } from "@unified-api/typescript-sdk/core.js";
import { affiliateUpdateAffiliatePartner } from "@unified-api/typescript-sdk/funcs/affiliateUpdateAffiliatePartner.js";

// Use `UnifiedToCore` for best tree-shaking performance.
// You can create one instance of it to use across an application.
const unifiedTo = new UnifiedToCore({
  security: {
    jwt: "<YOUR_API_KEY_HERE>",
  },
});

async function run() {
  const res = await affiliateUpdateAffiliatePartner(unifiedTo, {
    affiliatePartner: {
      avatarUrl: "https://cdn.jsdelivr.net/gh/faker-js/assets-person-portrait/female/512/55.jpg",
      createdAt: new Date("2020-05-07T10:20:02.883Z"),
      description: "Vaco corrumpo deleo censura soleo defaeco stillicidium eligendi.",
      hasCollaborated: false,
      id: "f1315628-2e25-41bf-8ecc-6d5e3a401a5f",
      metadata: [],
      metrics: [
        {
          type: "FOLLOWERS",
          value: 1077486,
        },
        {
          currency: "USD",
          type: "REVENUE",
          value: 8212.79,
        },
        {
          type: "UNITS_SOLD",
          value: 25160,
        },
        {
          type: "ENGAGEMENT_RATE",
          value: 13.37,
        },
      ],
      name: "Harry Schumm",
      region: "VN",
      updatedAt: new Date("2024-09-06T18:20:04.707Z"),
      username: "harry.grant",
    },
    connectionId: "<id>",
    id: "<id>",
  });
  if (res.ok) {
    const { value: result } = res;
    console.log(result);
  } else {
    console.log("affiliateUpdateAffiliatePartner failed:", res.error);
  }
}

run();
```

### Parameters

| Parameter                                                                                                                                                                      | Type                                                                                                                                                                           | Required                                                                                                                                                                       | Description                                                                                                                                                                    |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `request`                                                                                                                                                                      | [operations.UpdateAffiliatePartnerRequest](../../sdk/models/operations/updateaffiliatepartnerrequest.md)                                                                       | :heavy_check_mark:                                                                                                                                                             | The request object to use for the request.                                                                                                                                     |
| `options`                                                                                                                                                                      | RequestOptions                                                                                                                                                                 | :heavy_minus_sign:                                                                                                                                                             | Used to set various options for making HTTP requests.                                                                                                                          |
| `options.fetchOptions`                                                                                                                                                         | [RequestInit](https://developer.mozilla.org/en-US/docs/Web/API/Request/Request#options)                                                                                        | :heavy_minus_sign:                                                                                                                                                             | Options that are passed to the underlying HTTP request. This can be used to inject extra headers for examples. All `Request` options, except `method` and `body`, are allowed. |
| `options.retries`                                                                                                                                                              | [RetryConfig](../../lib/utils/retryconfig.md)                                                                                                                                  | :heavy_minus_sign:                                                                                                                                                             | Enables retrying HTTP requests under certain failure conditions.                                                                                                               |

### Response

**Promise\<[shared.AffiliatePartner](../../sdk/models/shared/affiliatepartner.md)\>**

### Errors

| Error Type      | Status Code     | Content Type    |
| --------------- | --------------- | --------------- |
| errors.SDKError | 4XX, 5XX        | \*/\*           |

## updateAffiliateProgram

Updates the AffiliateProgram identified by `id`. Provide the unified AffiliateProgram fields to change in the request body. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header.

### Example Usage

<!-- UsageSnippet language="typescript" operationID="updateAffiliateProgram" method="put" path="/affiliate/{connection_id}/program/{id}" example="affiliate_program" -->
```typescript
import { UnifiedTo } from "@unified-api/typescript-sdk";

const unifiedTo = new UnifiedTo({
  security: {
    jwt: "<YOUR_API_KEY_HERE>",
  },
});

async function run() {
  const result = await unifiedTo.affiliate.updateAffiliateProgram({
    affiliateProgram: {
      commissionRate: 23.1,
      createdAt: new Date("2022-01-28T02:01:16.336Z"),
      description: "Summopere acervus triumphus est necessitatibus.",
      endAt: new Date("2025-04-03T02:45:18.061Z"),
      hasFreeSample: true,
      id: "6d1d25bf-1b93-4be8-9cb5-d56189f386d7",
      itemIds: [],
      metadata: [],
      metrics: [
        {
          type: "INVITED_PARTNERS",
          value: 0,
        },
        {
          type: "PRODUCTS",
          value: 0,
        },
      ],
      name: "Handcrafted Baby collaboration",
      partnerIds: [],
      startAt: new Date("2025-03-15T06:18:12.928Z"),
      status: "ACTIVE",
      type: "OTHER",
      updatedAt: new Date("2026-08-05T11:32:19.571Z"),
    },
    connectionId: "<id>",
    id: "<id>",
  });

  console.log(result);
}

run();
```

### Standalone function

The standalone function version of this method:

```typescript
import { UnifiedToCore } from "@unified-api/typescript-sdk/core.js";
import { affiliateUpdateAffiliateProgram } from "@unified-api/typescript-sdk/funcs/affiliateUpdateAffiliateProgram.js";

// Use `UnifiedToCore` for best tree-shaking performance.
// You can create one instance of it to use across an application.
const unifiedTo = new UnifiedToCore({
  security: {
    jwt: "<YOUR_API_KEY_HERE>",
  },
});

async function run() {
  const res = await affiliateUpdateAffiliateProgram(unifiedTo, {
    affiliateProgram: {
      commissionRate: 23.1,
      createdAt: new Date("2022-01-28T02:01:16.336Z"),
      description: "Summopere acervus triumphus est necessitatibus.",
      endAt: new Date("2025-04-03T02:45:18.061Z"),
      hasFreeSample: true,
      id: "6d1d25bf-1b93-4be8-9cb5-d56189f386d7",
      itemIds: [],
      metadata: [],
      metrics: [
        {
          type: "INVITED_PARTNERS",
          value: 0,
        },
        {
          type: "PRODUCTS",
          value: 0,
        },
      ],
      name: "Handcrafted Baby collaboration",
      partnerIds: [],
      startAt: new Date("2025-03-15T06:18:12.928Z"),
      status: "ACTIVE",
      type: "OTHER",
      updatedAt: new Date("2026-08-05T11:32:19.571Z"),
    },
    connectionId: "<id>",
    id: "<id>",
  });
  if (res.ok) {
    const { value: result } = res;
    console.log(result);
  } else {
    console.log("affiliateUpdateAffiliateProgram failed:", res.error);
  }
}

run();
```

### Parameters

| Parameter                                                                                                                                                                      | Type                                                                                                                                                                           | Required                                                                                                                                                                       | Description                                                                                                                                                                    |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `request`                                                                                                                                                                      | [operations.UpdateAffiliateProgramRequest](../../sdk/models/operations/updateaffiliateprogramrequest.md)                                                                       | :heavy_check_mark:                                                                                                                                                             | The request object to use for the request.                                                                                                                                     |
| `options`                                                                                                                                                                      | RequestOptions                                                                                                                                                                 | :heavy_minus_sign:                                                                                                                                                             | Used to set various options for making HTTP requests.                                                                                                                          |
| `options.fetchOptions`                                                                                                                                                         | [RequestInit](https://developer.mozilla.org/en-US/docs/Web/API/Request/Request#options)                                                                                        | :heavy_minus_sign:                                                                                                                                                             | Options that are passed to the underlying HTTP request. This can be used to inject extra headers for examples. All `Request` options, except `method` and `body`, are allowed. |
| `options.retries`                                                                                                                                                              | [RetryConfig](../../lib/utils/retryconfig.md)                                                                                                                                  | :heavy_minus_sign:                                                                                                                                                             | Enables retrying HTTP requests under certain failure conditions.                                                                                                               |

### Response

**Promise\<[shared.AffiliateProgram](../../sdk/models/shared/affiliateprogram.md)\>**

### Errors

| Error Type      | Status Code     | Content Type    |
| --------------- | --------------- | --------------- |
| errors.SDKError | 4XX, 5XX        | \*/\*           |
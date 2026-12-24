# Partner

## Overview

### Available Operations

* [createAffiliatePartner](#createaffiliatepartner) - Create a partner
* [getAffiliatePartner](#getaffiliatepartner) - Retrieve a partner
* [listAffiliatePartners](#listaffiliatepartners) - List all partners
* [patchAffiliatePartner](#patchaffiliatepartner) - Update a partner
* [removeAffiliatePartner](#removeaffiliatepartner) - Remove a partner
* [updateAffiliatePartner](#updateaffiliatepartner) - Update a partner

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
  const result = await unifiedTo.partner.createAffiliatePartner({
    affiliatePartner: {
      avatarUrl: "https://cdn.jsdelivr.net/gh/faker-js/assets-person-portrait/female/512/55.jpg",
      createdAt: new Date("2020-05-07T10:20:02.883Z"),
      description: "Vaco corrumpo deleo censura soleo defaeco stillicidium eligendi.",
      hasCollaborated: false,
      id: "70f1a191-c837-45eb-b16c-65b8997f2afa",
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
      updatedAt: new Date("2024-09-05T12:16:13.455Z"),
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
      id: "70f1a191-c837-45eb-b16c-65b8997f2afa",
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
      updatedAt: new Date("2024-09-05T12:16:13.455Z"),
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
  const result = await unifiedTo.partner.getAffiliatePartner({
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
  const result = await unifiedTo.partner.listAffiliatePartners({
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
  const result = await unifiedTo.partner.patchAffiliatePartner({
    affiliatePartner: {
      avatarUrl: "https://cdn.jsdelivr.net/gh/faker-js/assets-person-portrait/female/512/55.jpg",
      createdAt: new Date("2020-05-07T10:20:02.883Z"),
      description: "Vaco corrumpo deleo censura soleo defaeco stillicidium eligendi.",
      hasCollaborated: false,
      id: "3a0b5321-fa68-43fb-b107-799f21d9d895",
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
      updatedAt: new Date("2024-09-05T12:16:13.458Z"),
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
      id: "3a0b5321-fa68-43fb-b107-799f21d9d895",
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
      updatedAt: new Date("2024-09-05T12:16:13.458Z"),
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
  const result = await unifiedTo.partner.removeAffiliatePartner({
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
  const result = await unifiedTo.partner.updateAffiliatePartner({
    affiliatePartner: {
      avatarUrl: "https://cdn.jsdelivr.net/gh/faker-js/assets-person-portrait/female/512/55.jpg",
      createdAt: new Date("2020-05-07T10:20:02.883Z"),
      description: "Vaco corrumpo deleo censura soleo defaeco stillicidium eligendi.",
      hasCollaborated: false,
      id: "3a0b5321-fa68-43fb-b107-799f21d9d895",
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
      updatedAt: new Date("2024-09-05T12:16:13.458Z"),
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
      id: "3a0b5321-fa68-43fb-b107-799f21d9d895",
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
      updatedAt: new Date("2024-09-05T12:16:13.458Z"),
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
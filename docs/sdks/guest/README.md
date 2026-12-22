# Guest

## Overview

### Available Operations

* [createPropertyGuest](#createpropertyguest) - Create a guest
* [getPropertyGuest](#getpropertyguest) - Retrieve a guest
* [listPropertyGuests](#listpropertyguests) - List all guests
* [patchPropertyGuest](#patchpropertyguest) - Update a guest
* [removePropertyGuest](#removepropertyguest) - Remove a guest
* [updatePropertyGuest](#updatepropertyguest) - Update a guest

## createPropertyGuest

Creates a PropertyGuest. Provide the unified PropertyGuest fields in the request body; they are mapped to the provider's API. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header. Returns the created PropertyGuest.

### Example Usage

<!-- UsageSnippet language="typescript" operationID="createPropertyGuest" method="post" path="/property/{connection_id}/guest" example="property_guest" -->
```typescript
import { UnifiedTo } from "@unified-api/typescript-sdk";

const unifiedTo = new UnifiedTo({
  security: {
    jwt: "<YOUR_API_KEY_HERE>",
  },
});

async function run() {
  const result = await unifiedTo.guest.createPropertyGuest({
    propertyGuest: {
      address: {
        address1: "5781 Jules Rest",
        city: "Brandiborough",
        country: "Uruguay",
        countryCode: "IS",
        postalCode: "29167",
        region: "Mississippi",
      },
      companyName: "Hettinger - Lockman",
      createdAt: new Date("2021-10-17T05:59:05.070Z"),
      emails: [
        {
          email: "ed.pacocha@icloud.com",
          type: "HOME",
        },
      ],
      firstName: "Ed",
      id: "151b5b27-7f59-47cf-9294-356f521235cb",
      imageUrl: "https://cdn.jsdelivr.net/gh/faker-js/assets-person-portrait/female/512/48.jpg",
      language: "es",
      lastName: "Pacocha",
      metadata: [],
      name: "Ed Pacocha",
      nationality: "AW",
      notes: "Officia cinis corrumpo conspergo delibero contra bos repellat.",
      telephones: [
        {
          telephone: "+14843285877",
          type: "MOBILE",
        },
      ],
      updatedAt: new Date("2025-08-11T12:33:49.325Z"),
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
import { propertyCreatePropertyGuest } from "@unified-api/typescript-sdk/funcs/propertyCreatePropertyGuest.js";

// Use `UnifiedToCore` for best tree-shaking performance.
// You can create one instance of it to use across an application.
const unifiedTo = new UnifiedToCore({
  security: {
    jwt: "<YOUR_API_KEY_HERE>",
  },
});

async function run() {
  const res = await propertyCreatePropertyGuest(unifiedTo, {
    propertyGuest: {
      address: {
        address1: "5781 Jules Rest",
        city: "Brandiborough",
        country: "Uruguay",
        countryCode: "IS",
        postalCode: "29167",
        region: "Mississippi",
      },
      companyName: "Hettinger - Lockman",
      createdAt: new Date("2021-10-17T05:59:05.070Z"),
      emails: [
        {
          email: "ed.pacocha@icloud.com",
          type: "HOME",
        },
      ],
      firstName: "Ed",
      id: "151b5b27-7f59-47cf-9294-356f521235cb",
      imageUrl: "https://cdn.jsdelivr.net/gh/faker-js/assets-person-portrait/female/512/48.jpg",
      language: "es",
      lastName: "Pacocha",
      metadata: [],
      name: "Ed Pacocha",
      nationality: "AW",
      notes: "Officia cinis corrumpo conspergo delibero contra bos repellat.",
      telephones: [
        {
          telephone: "+14843285877",
          type: "MOBILE",
        },
      ],
      updatedAt: new Date("2025-08-11T12:33:49.325Z"),
    },
    connectionId: "<id>",
  });
  if (res.ok) {
    const { value: result } = res;
    console.log(result);
  } else {
    console.log("propertyCreatePropertyGuest failed:", res.error);
  }
}

run();
```

### Parameters

| Parameter                                                                                                                                                                      | Type                                                                                                                                                                           | Required                                                                                                                                                                       | Description                                                                                                                                                                    |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `request`                                                                                                                                                                      | [operations.CreatePropertyGuestRequest](../../sdk/models/operations/createpropertyguestrequest.md)                                                                             | :heavy_check_mark:                                                                                                                                                             | The request object to use for the request.                                                                                                                                     |
| `options`                                                                                                                                                                      | RequestOptions                                                                                                                                                                 | :heavy_minus_sign:                                                                                                                                                             | Used to set various options for making HTTP requests.                                                                                                                          |
| `options.fetchOptions`                                                                                                                                                         | [RequestInit](https://developer.mozilla.org/en-US/docs/Web/API/Request/Request#options)                                                                                        | :heavy_minus_sign:                                                                                                                                                             | Options that are passed to the underlying HTTP request. This can be used to inject extra headers for examples. All `Request` options, except `method` and `body`, are allowed. |
| `options.retries`                                                                                                                                                              | [RetryConfig](../../lib/utils/retryconfig.md)                                                                                                                                  | :heavy_minus_sign:                                                                                                                                                             | Enables retrying HTTP requests under certain failure conditions.                                                                                                               |

### Response

**Promise\<[shared.PropertyGuest](../../sdk/models/shared/propertyguest.md)\>**

### Errors

| Error Type      | Status Code     | Content Type    |
| --------------- | --------------- | --------------- |
| errors.SDKError | 4XX, 5XX        | \*/\*           |

## getPropertyGuest

Retrieves a single PropertyGuest by its `id`. Obtain `id` values from the corresponding list endpoint. Use `fields` to return only the fields you need.

### Example Usage

<!-- UsageSnippet language="typescript" operationID="getPropertyGuest" method="get" path="/property/{connection_id}/guest/{id}" -->
```typescript
import { UnifiedTo } from "@unified-api/typescript-sdk";

const unifiedTo = new UnifiedTo({
  security: {
    jwt: "<YOUR_API_KEY_HERE>",
  },
});

async function run() {
  const result = await unifiedTo.guest.getPropertyGuest({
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
import { propertyGetPropertyGuest } from "@unified-api/typescript-sdk/funcs/propertyGetPropertyGuest.js";

// Use `UnifiedToCore` for best tree-shaking performance.
// You can create one instance of it to use across an application.
const unifiedTo = new UnifiedToCore({
  security: {
    jwt: "<YOUR_API_KEY_HERE>",
  },
});

async function run() {
  const res = await propertyGetPropertyGuest(unifiedTo, {
    connectionId: "<id>",
    id: "<id>",
  });
  if (res.ok) {
    const { value: result } = res;
    console.log(result);
  } else {
    console.log("propertyGetPropertyGuest failed:", res.error);
  }
}

run();
```

### Parameters

| Parameter                                                                                                                                                                      | Type                                                                                                                                                                           | Required                                                                                                                                                                       | Description                                                                                                                                                                    |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `request`                                                                                                                                                                      | [operations.GetPropertyGuestRequest](../../sdk/models/operations/getpropertyguestrequest.md)                                                                                   | :heavy_check_mark:                                                                                                                                                             | The request object to use for the request.                                                                                                                                     |
| `options`                                                                                                                                                                      | RequestOptions                                                                                                                                                                 | :heavy_minus_sign:                                                                                                                                                             | Used to set various options for making HTTP requests.                                                                                                                          |
| `options.fetchOptions`                                                                                                                                                         | [RequestInit](https://developer.mozilla.org/en-US/docs/Web/API/Request/Request#options)                                                                                        | :heavy_minus_sign:                                                                                                                                                             | Options that are passed to the underlying HTTP request. This can be used to inject extra headers for examples. All `Request` options, except `method` and `body`, are allowed. |
| `options.retries`                                                                                                                                                              | [RetryConfig](../../lib/utils/retryconfig.md)                                                                                                                                  | :heavy_minus_sign:                                                                                                                                                             | Enables retrying HTTP requests under certain failure conditions.                                                                                                               |

### Response

**Promise\<[shared.PropertyGuest](../../sdk/models/shared/propertyguest.md)\>**

### Errors

| Error Type      | Status Code     | Content Type    |
| --------------- | --------------- | --------------- |
| errors.SDKError | 4XX, 5XX        | \*/\*           |

## listPropertyGuests

Returns a list of PropertyGuests. Narrow the results with the query parameters before paging, then page through them with `limit` and `offset` (the default and maximum page size depend on the integration). Use `fields` to return only the fields you need and reduce the response size. When the integration supports a total count, it is returned in the `X-Total-Count` response header. Some integrations name filters they could not apply in the `X-Unified-Ignored-Filters` response header. Use each item's `id` to retrieve, update, or delete it where those operations are supported.

### Example Usage

<!-- UsageSnippet language="typescript" operationID="listPropertyGuests" method="get" path="/property/{connection_id}/guest" -->
```typescript
import { UnifiedTo } from "@unified-api/typescript-sdk";

const unifiedTo = new UnifiedTo({
  security: {
    jwt: "<YOUR_API_KEY_HERE>",
  },
});

async function run() {
  const result = await unifiedTo.guest.listPropertyGuests({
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
import { propertyListPropertyGuests } from "@unified-api/typescript-sdk/funcs/propertyListPropertyGuests.js";

// Use `UnifiedToCore` for best tree-shaking performance.
// You can create one instance of it to use across an application.
const unifiedTo = new UnifiedToCore({
  security: {
    jwt: "<YOUR_API_KEY_HERE>",
  },
});

async function run() {
  const res = await propertyListPropertyGuests(unifiedTo, {
    connectionId: "<id>",
  });
  if (res.ok) {
    const { value: result } = res;
    console.log(result);
  } else {
    console.log("propertyListPropertyGuests failed:", res.error);
  }
}

run();
```

### Parameters

| Parameter                                                                                                                                                                      | Type                                                                                                                                                                           | Required                                                                                                                                                                       | Description                                                                                                                                                                    |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `request`                                                                                                                                                                      | [operations.ListPropertyGuestsRequest](../../sdk/models/operations/listpropertyguestsrequest.md)                                                                               | :heavy_check_mark:                                                                                                                                                             | The request object to use for the request.                                                                                                                                     |
| `options`                                                                                                                                                                      | RequestOptions                                                                                                                                                                 | :heavy_minus_sign:                                                                                                                                                             | Used to set various options for making HTTP requests.                                                                                                                          |
| `options.fetchOptions`                                                                                                                                                         | [RequestInit](https://developer.mozilla.org/en-US/docs/Web/API/Request/Request#options)                                                                                        | :heavy_minus_sign:                                                                                                                                                             | Options that are passed to the underlying HTTP request. This can be used to inject extra headers for examples. All `Request` options, except `method` and `body`, are allowed. |
| `options.retries`                                                                                                                                                              | [RetryConfig](../../lib/utils/retryconfig.md)                                                                                                                                  | :heavy_minus_sign:                                                                                                                                                             | Enables retrying HTTP requests under certain failure conditions.                                                                                                               |

### Response

**Promise\<[shared.PropertyGuest[]](../../models/.md)\>**

### Errors

| Error Type      | Status Code     | Content Type    |
| --------------- | --------------- | --------------- |
| errors.SDKError | 4XX, 5XX        | \*/\*           |

## patchPropertyGuest

Updates the PropertyGuest identified by `id`. Provide the unified PropertyGuest fields to change in the request body. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header.

### Example Usage

<!-- UsageSnippet language="typescript" operationID="patchPropertyGuest" method="patch" path="/property/{connection_id}/guest/{id}" example="property_guest" -->
```typescript
import { UnifiedTo } from "@unified-api/typescript-sdk";

const unifiedTo = new UnifiedTo({
  security: {
    jwt: "<YOUR_API_KEY_HERE>",
  },
});

async function run() {
  const result = await unifiedTo.guest.patchPropertyGuest({
    propertyGuest: {
      address: {
        address1: "5781 Jules Rest",
        city: "Brandiborough",
        country: "Uruguay",
        countryCode: "IS",
        postalCode: "29167",
        region: "Mississippi",
      },
      companyName: "Hettinger - Lockman",
      createdAt: new Date("2021-10-17T05:59:05.070Z"),
      emails: [
        {
          email: "ed.pacocha@icloud.com",
          type: "HOME",
        },
      ],
      firstName: "Ed",
      id: "96e19777-9b56-43df-b7d9-ff28624633e5",
      imageUrl: "https://cdn.jsdelivr.net/gh/faker-js/assets-person-portrait/female/512/48.jpg",
      language: "es",
      lastName: "Pacocha",
      metadata: [],
      name: "Ed Pacocha",
      nationality: "AW",
      notes: "Officia cinis corrumpo conspergo delibero contra bos repellat.",
      telephones: [
        {
          telephone: "+14843285877",
          type: "MOBILE",
        },
      ],
      updatedAt: new Date("2025-08-11T12:33:49.330Z"),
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
import { propertyPatchPropertyGuest } from "@unified-api/typescript-sdk/funcs/propertyPatchPropertyGuest.js";

// Use `UnifiedToCore` for best tree-shaking performance.
// You can create one instance of it to use across an application.
const unifiedTo = new UnifiedToCore({
  security: {
    jwt: "<YOUR_API_KEY_HERE>",
  },
});

async function run() {
  const res = await propertyPatchPropertyGuest(unifiedTo, {
    propertyGuest: {
      address: {
        address1: "5781 Jules Rest",
        city: "Brandiborough",
        country: "Uruguay",
        countryCode: "IS",
        postalCode: "29167",
        region: "Mississippi",
      },
      companyName: "Hettinger - Lockman",
      createdAt: new Date("2021-10-17T05:59:05.070Z"),
      emails: [
        {
          email: "ed.pacocha@icloud.com",
          type: "HOME",
        },
      ],
      firstName: "Ed",
      id: "96e19777-9b56-43df-b7d9-ff28624633e5",
      imageUrl: "https://cdn.jsdelivr.net/gh/faker-js/assets-person-portrait/female/512/48.jpg",
      language: "es",
      lastName: "Pacocha",
      metadata: [],
      name: "Ed Pacocha",
      nationality: "AW",
      notes: "Officia cinis corrumpo conspergo delibero contra bos repellat.",
      telephones: [
        {
          telephone: "+14843285877",
          type: "MOBILE",
        },
      ],
      updatedAt: new Date("2025-08-11T12:33:49.330Z"),
    },
    connectionId: "<id>",
    id: "<id>",
  });
  if (res.ok) {
    const { value: result } = res;
    console.log(result);
  } else {
    console.log("propertyPatchPropertyGuest failed:", res.error);
  }
}

run();
```

### Parameters

| Parameter                                                                                                                                                                      | Type                                                                                                                                                                           | Required                                                                                                                                                                       | Description                                                                                                                                                                    |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `request`                                                                                                                                                                      | [operations.PatchPropertyGuestRequest](../../sdk/models/operations/patchpropertyguestrequest.md)                                                                               | :heavy_check_mark:                                                                                                                                                             | The request object to use for the request.                                                                                                                                     |
| `options`                                                                                                                                                                      | RequestOptions                                                                                                                                                                 | :heavy_minus_sign:                                                                                                                                                             | Used to set various options for making HTTP requests.                                                                                                                          |
| `options.fetchOptions`                                                                                                                                                         | [RequestInit](https://developer.mozilla.org/en-US/docs/Web/API/Request/Request#options)                                                                                        | :heavy_minus_sign:                                                                                                                                                             | Options that are passed to the underlying HTTP request. This can be used to inject extra headers for examples. All `Request` options, except `method` and `body`, are allowed. |
| `options.retries`                                                                                                                                                              | [RetryConfig](../../lib/utils/retryconfig.md)                                                                                                                                  | :heavy_minus_sign:                                                                                                                                                             | Enables retrying HTTP requests under certain failure conditions.                                                                                                               |

### Response

**Promise\<[shared.PropertyGuest](../../sdk/models/shared/propertyguest.md)\>**

### Errors

| Error Type      | Status Code     | Content Type    |
| --------------- | --------------- | --------------- |
| errors.SDKError | 4XX, 5XX        | \*/\*           |

## removePropertyGuest

Deletes the PropertyGuest identified by `id`.

### Example Usage

<!-- UsageSnippet language="typescript" operationID="removePropertyGuest" method="delete" path="/property/{connection_id}/guest/{id}" -->
```typescript
import { UnifiedTo } from "@unified-api/typescript-sdk";

const unifiedTo = new UnifiedTo({
  security: {
    jwt: "<YOUR_API_KEY_HERE>",
  },
});

async function run() {
  const result = await unifiedTo.guest.removePropertyGuest({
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
import { propertyRemovePropertyGuest } from "@unified-api/typescript-sdk/funcs/propertyRemovePropertyGuest.js";

// Use `UnifiedToCore` for best tree-shaking performance.
// You can create one instance of it to use across an application.
const unifiedTo = new UnifiedToCore({
  security: {
    jwt: "<YOUR_API_KEY_HERE>",
  },
});

async function run() {
  const res = await propertyRemovePropertyGuest(unifiedTo, {
    connectionId: "<id>",
    id: "<id>",
  });
  if (res.ok) {
    const { value: result } = res;
    console.log(result);
  } else {
    console.log("propertyRemovePropertyGuest failed:", res.error);
  }
}

run();
```

### Parameters

| Parameter                                                                                                                                                                      | Type                                                                                                                                                                           | Required                                                                                                                                                                       | Description                                                                                                                                                                    |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `request`                                                                                                                                                                      | [operations.RemovePropertyGuestRequest](../../sdk/models/operations/removepropertyguestrequest.md)                                                                             | :heavy_check_mark:                                                                                                                                                             | The request object to use for the request.                                                                                                                                     |
| `options`                                                                                                                                                                      | RequestOptions                                                                                                                                                                 | :heavy_minus_sign:                                                                                                                                                             | Used to set various options for making HTTP requests.                                                                                                                          |
| `options.fetchOptions`                                                                                                                                                         | [RequestInit](https://developer.mozilla.org/en-US/docs/Web/API/Request/Request#options)                                                                                        | :heavy_minus_sign:                                                                                                                                                             | Options that are passed to the underlying HTTP request. This can be used to inject extra headers for examples. All `Request` options, except `method` and `body`, are allowed. |
| `options.retries`                                                                                                                                                              | [RetryConfig](../../lib/utils/retryconfig.md)                                                                                                                                  | :heavy_minus_sign:                                                                                                                                                             | Enables retrying HTTP requests under certain failure conditions.                                                                                                               |

### Response

**Promise\<[operations.RemovePropertyGuestResponse](../../sdk/models/operations/removepropertyguestresponse.md)\>**

### Errors

| Error Type      | Status Code     | Content Type    |
| --------------- | --------------- | --------------- |
| errors.SDKError | 4XX, 5XX        | \*/\*           |

## updatePropertyGuest

Updates the PropertyGuest identified by `id`. Provide the unified PropertyGuest fields to change in the request body. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header.

### Example Usage

<!-- UsageSnippet language="typescript" operationID="updatePropertyGuest" method="put" path="/property/{connection_id}/guest/{id}" example="property_guest" -->
```typescript
import { UnifiedTo } from "@unified-api/typescript-sdk";

const unifiedTo = new UnifiedTo({
  security: {
    jwt: "<YOUR_API_KEY_HERE>",
  },
});

async function run() {
  const result = await unifiedTo.guest.updatePropertyGuest({
    propertyGuest: {
      address: {
        address1: "5781 Jules Rest",
        city: "Brandiborough",
        country: "Uruguay",
        countryCode: "IS",
        postalCode: "29167",
        region: "Mississippi",
      },
      companyName: "Hettinger - Lockman",
      createdAt: new Date("2021-10-17T05:59:05.070Z"),
      emails: [
        {
          email: "ed.pacocha@icloud.com",
          type: "HOME",
        },
      ],
      firstName: "Ed",
      id: "96e19777-9b56-43df-b7d9-ff28624633e5",
      imageUrl: "https://cdn.jsdelivr.net/gh/faker-js/assets-person-portrait/female/512/48.jpg",
      language: "es",
      lastName: "Pacocha",
      metadata: [],
      name: "Ed Pacocha",
      nationality: "AW",
      notes: "Officia cinis corrumpo conspergo delibero contra bos repellat.",
      telephones: [
        {
          telephone: "+14843285877",
          type: "MOBILE",
        },
      ],
      updatedAt: new Date("2025-08-11T12:33:49.330Z"),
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
import { propertyUpdatePropertyGuest } from "@unified-api/typescript-sdk/funcs/propertyUpdatePropertyGuest.js";

// Use `UnifiedToCore` for best tree-shaking performance.
// You can create one instance of it to use across an application.
const unifiedTo = new UnifiedToCore({
  security: {
    jwt: "<YOUR_API_KEY_HERE>",
  },
});

async function run() {
  const res = await propertyUpdatePropertyGuest(unifiedTo, {
    propertyGuest: {
      address: {
        address1: "5781 Jules Rest",
        city: "Brandiborough",
        country: "Uruguay",
        countryCode: "IS",
        postalCode: "29167",
        region: "Mississippi",
      },
      companyName: "Hettinger - Lockman",
      createdAt: new Date("2021-10-17T05:59:05.070Z"),
      emails: [
        {
          email: "ed.pacocha@icloud.com",
          type: "HOME",
        },
      ],
      firstName: "Ed",
      id: "96e19777-9b56-43df-b7d9-ff28624633e5",
      imageUrl: "https://cdn.jsdelivr.net/gh/faker-js/assets-person-portrait/female/512/48.jpg",
      language: "es",
      lastName: "Pacocha",
      metadata: [],
      name: "Ed Pacocha",
      nationality: "AW",
      notes: "Officia cinis corrumpo conspergo delibero contra bos repellat.",
      telephones: [
        {
          telephone: "+14843285877",
          type: "MOBILE",
        },
      ],
      updatedAt: new Date("2025-08-11T12:33:49.330Z"),
    },
    connectionId: "<id>",
    id: "<id>",
  });
  if (res.ok) {
    const { value: result } = res;
    console.log(result);
  } else {
    console.log("propertyUpdatePropertyGuest failed:", res.error);
  }
}

run();
```

### Parameters

| Parameter                                                                                                                                                                      | Type                                                                                                                                                                           | Required                                                                                                                                                                       | Description                                                                                                                                                                    |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `request`                                                                                                                                                                      | [operations.UpdatePropertyGuestRequest](../../sdk/models/operations/updatepropertyguestrequest.md)                                                                             | :heavy_check_mark:                                                                                                                                                             | The request object to use for the request.                                                                                                                                     |
| `options`                                                                                                                                                                      | RequestOptions                                                                                                                                                                 | :heavy_minus_sign:                                                                                                                                                             | Used to set various options for making HTTP requests.                                                                                                                          |
| `options.fetchOptions`                                                                                                                                                         | [RequestInit](https://developer.mozilla.org/en-US/docs/Web/API/Request/Request#options)                                                                                        | :heavy_minus_sign:                                                                                                                                                             | Options that are passed to the underlying HTTP request. This can be used to inject extra headers for examples. All `Request` options, except `method` and `body`, are allowed. |
| `options.retries`                                                                                                                                                              | [RetryConfig](../../lib/utils/retryconfig.md)                                                                                                                                  | :heavy_minus_sign:                                                                                                                                                             | Enables retrying HTTP requests under certain failure conditions.                                                                                                               |

### Response

**Promise\<[shared.PropertyGuest](../../sdk/models/shared/propertyguest.md)\>**

### Errors

| Error Type      | Status Code     | Content Type    |
| --------------- | --------------- | --------------- |
| errors.SDKError | 4XX, 5XX        | \*/\*           |
# Building

## Overview

### Available Operations

* [createPropertyBuilding](#createpropertybuilding) - Create a building
* [getPropertyBuilding](#getpropertybuilding) - Retrieve a building
* [listPropertyBuildings](#listpropertybuildings) - List all buildings
* [patchPropertyBuilding](#patchpropertybuilding) - Update a building
* [removePropertyBuilding](#removepropertybuilding) - Remove a building
* [updatePropertyBuilding](#updatepropertybuilding) - Update a building

## createPropertyBuilding

Creates a PropertyBuilding. Provide the unified PropertyBuilding fields in the request body; they are mapped to the provider's API. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header. Returns the created PropertyBuilding.

### Example Usage

<!-- UsageSnippet language="typescript" operationID="createPropertyBuilding" method="post" path="/property/{connection_id}/building" example="property_building" -->
```typescript
import { UnifiedTo } from "@unified-api/typescript-sdk";

const unifiedTo = new UnifiedTo({
  security: {
    jwt: "<YOUR_API_KEY_HERE>",
  },
});

async function run() {
  const result = await unifiedTo.building.createPropertyBuilding({
    propertyBuilding: {
      address: {
        address1: "29067 West Street",
        city: "West Noemy",
        country: "United States",
        countryCode: "US",
        postalCode: "72912-3359",
        region: "Arkansas",
        regionCode: "NJ",
      },
      createdAt: new Date("2023-05-07T18:53:59.761Z"),
      description: "Auctus asporto deserunt uredo vae adsidue mollitia laboriosam temeritas cerno. Venustas maiores consectetur. Cito somnus provident.",
      emails: [
        {
          email: "Nathan_Walter@gmail.com",
          type: "WORK",
        },
      ],
      id: "37519976-40f3-47c8-8f5a-3e0475f62f4f",
      imageUrls: [
        "https://picsum.photos/seed/iKwTH/3933/54",
      ],
      isActive: false,
      latitude: -57.9167,
      longitude: 167.1389,
      metadata: [],
      name: "Murphy Ways Lofts",
      telephones: [
        {
          telephone: "+19309710348",
          type: "WORK",
        },
      ],
      timezone: "America/Los_Angeles",
      type: "STUDENT",
      unitCount: 132,
      updatedAt: new Date("2026-10-10T09:20:13.094Z"),
      yearBuilt: 1963,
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
import { propertyCreatePropertyBuilding } from "@unified-api/typescript-sdk/funcs/propertyCreatePropertyBuilding.js";

// Use `UnifiedToCore` for best tree-shaking performance.
// You can create one instance of it to use across an application.
const unifiedTo = new UnifiedToCore({
  security: {
    jwt: "<YOUR_API_KEY_HERE>",
  },
});

async function run() {
  const res = await propertyCreatePropertyBuilding(unifiedTo, {
    propertyBuilding: {
      address: {
        address1: "29067 West Street",
        city: "West Noemy",
        country: "United States",
        countryCode: "US",
        postalCode: "72912-3359",
        region: "Arkansas",
        regionCode: "NJ",
      },
      createdAt: new Date("2023-05-07T18:53:59.761Z"),
      description: "Auctus asporto deserunt uredo vae adsidue mollitia laboriosam temeritas cerno. Venustas maiores consectetur. Cito somnus provident.",
      emails: [
        {
          email: "Nathan_Walter@gmail.com",
          type: "WORK",
        },
      ],
      id: "37519976-40f3-47c8-8f5a-3e0475f62f4f",
      imageUrls: [
        "https://picsum.photos/seed/iKwTH/3933/54",
      ],
      isActive: false,
      latitude: -57.9167,
      longitude: 167.1389,
      metadata: [],
      name: "Murphy Ways Lofts",
      telephones: [
        {
          telephone: "+19309710348",
          type: "WORK",
        },
      ],
      timezone: "America/Los_Angeles",
      type: "STUDENT",
      unitCount: 132,
      updatedAt: new Date("2026-10-10T09:20:13.094Z"),
      yearBuilt: 1963,
    },
    connectionId: "<id>",
  });
  if (res.ok) {
    const { value: result } = res;
    console.log(result);
  } else {
    console.log("propertyCreatePropertyBuilding failed:", res.error);
  }
}

run();
```

### Parameters

| Parameter                                                                                                                                                                      | Type                                                                                                                                                                           | Required                                                                                                                                                                       | Description                                                                                                                                                                    |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `request`                                                                                                                                                                      | [operations.CreatePropertyBuildingRequest](../../sdk/models/operations/createpropertybuildingrequest.md)                                                                       | :heavy_check_mark:                                                                                                                                                             | The request object to use for the request.                                                                                                                                     |
| `options`                                                                                                                                                                      | RequestOptions                                                                                                                                                                 | :heavy_minus_sign:                                                                                                                                                             | Used to set various options for making HTTP requests.                                                                                                                          |
| `options.fetchOptions`                                                                                                                                                         | [RequestInit](https://developer.mozilla.org/en-US/docs/Web/API/Request/Request#options)                                                                                        | :heavy_minus_sign:                                                                                                                                                             | Options that are passed to the underlying HTTP request. This can be used to inject extra headers for examples. All `Request` options, except `method` and `body`, are allowed. |
| `options.retries`                                                                                                                                                              | [RetryConfig](../../lib/utils/retryconfig.md)                                                                                                                                  | :heavy_minus_sign:                                                                                                                                                             | Enables retrying HTTP requests under certain failure conditions.                                                                                                               |

### Response

**Promise\<[shared.PropertyBuilding](../../sdk/models/shared/propertybuilding.md)\>**

### Errors

| Error Type      | Status Code     | Content Type    |
| --------------- | --------------- | --------------- |
| errors.SDKError | 4XX, 5XX        | \*/\*           |

## getPropertyBuilding

Retrieves a single PropertyBuilding by its `id`. Obtain `id` values from the corresponding list endpoint. Use `fields` to return only the fields you need.

### Example Usage

<!-- UsageSnippet language="typescript" operationID="getPropertyBuilding" method="get" path="/property/{connection_id}/building/{id}" -->
```typescript
import { UnifiedTo } from "@unified-api/typescript-sdk";

const unifiedTo = new UnifiedTo({
  security: {
    jwt: "<YOUR_API_KEY_HERE>",
  },
});

async function run() {
  const result = await unifiedTo.building.getPropertyBuilding({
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
import { propertyGetPropertyBuilding } from "@unified-api/typescript-sdk/funcs/propertyGetPropertyBuilding.js";

// Use `UnifiedToCore` for best tree-shaking performance.
// You can create one instance of it to use across an application.
const unifiedTo = new UnifiedToCore({
  security: {
    jwt: "<YOUR_API_KEY_HERE>",
  },
});

async function run() {
  const res = await propertyGetPropertyBuilding(unifiedTo, {
    connectionId: "<id>",
    id: "<id>",
  });
  if (res.ok) {
    const { value: result } = res;
    console.log(result);
  } else {
    console.log("propertyGetPropertyBuilding failed:", res.error);
  }
}

run();
```

### Parameters

| Parameter                                                                                                                                                                      | Type                                                                                                                                                                           | Required                                                                                                                                                                       | Description                                                                                                                                                                    |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `request`                                                                                                                                                                      | [operations.GetPropertyBuildingRequest](../../sdk/models/operations/getpropertybuildingrequest.md)                                                                             | :heavy_check_mark:                                                                                                                                                             | The request object to use for the request.                                                                                                                                     |
| `options`                                                                                                                                                                      | RequestOptions                                                                                                                                                                 | :heavy_minus_sign:                                                                                                                                                             | Used to set various options for making HTTP requests.                                                                                                                          |
| `options.fetchOptions`                                                                                                                                                         | [RequestInit](https://developer.mozilla.org/en-US/docs/Web/API/Request/Request#options)                                                                                        | :heavy_minus_sign:                                                                                                                                                             | Options that are passed to the underlying HTTP request. This can be used to inject extra headers for examples. All `Request` options, except `method` and `body`, are allowed. |
| `options.retries`                                                                                                                                                              | [RetryConfig](../../lib/utils/retryconfig.md)                                                                                                                                  | :heavy_minus_sign:                                                                                                                                                             | Enables retrying HTTP requests under certain failure conditions.                                                                                                               |

### Response

**Promise\<[shared.PropertyBuilding](../../sdk/models/shared/propertybuilding.md)\>**

### Errors

| Error Type      | Status Code     | Content Type    |
| --------------- | --------------- | --------------- |
| errors.SDKError | 4XX, 5XX        | \*/\*           |

## listPropertyBuildings

Returns a list of PropertyBuildings. Narrow the results with the query parameters before paging, then page through them with `limit` and `offset` (the default and maximum page size depend on the integration). Use `fields` to return only the fields you need and reduce the response size. When the integration supports a total count, it is returned in the `X-Total-Count` response header. Some integrations name filters they could not apply in the `X-Unified-Ignored-Filters` response header. Use each item's `id` to retrieve, update, or delete it where those operations are supported.

### Example Usage

<!-- UsageSnippet language="typescript" operationID="listPropertyBuildings" method="get" path="/property/{connection_id}/building" -->
```typescript
import { UnifiedTo } from "@unified-api/typescript-sdk";

const unifiedTo = new UnifiedTo({
  security: {
    jwt: "<YOUR_API_KEY_HERE>",
  },
});

async function run() {
  const result = await unifiedTo.building.listPropertyBuildings({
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
import { propertyListPropertyBuildings } from "@unified-api/typescript-sdk/funcs/propertyListPropertyBuildings.js";

// Use `UnifiedToCore` for best tree-shaking performance.
// You can create one instance of it to use across an application.
const unifiedTo = new UnifiedToCore({
  security: {
    jwt: "<YOUR_API_KEY_HERE>",
  },
});

async function run() {
  const res = await propertyListPropertyBuildings(unifiedTo, {
    connectionId: "<id>",
  });
  if (res.ok) {
    const { value: result } = res;
    console.log(result);
  } else {
    console.log("propertyListPropertyBuildings failed:", res.error);
  }
}

run();
```

### Parameters

| Parameter                                                                                                                                                                      | Type                                                                                                                                                                           | Required                                                                                                                                                                       | Description                                                                                                                                                                    |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `request`                                                                                                                                                                      | [operations.ListPropertyBuildingsRequest](../../sdk/models/operations/listpropertybuildingsrequest.md)                                                                         | :heavy_check_mark:                                                                                                                                                             | The request object to use for the request.                                                                                                                                     |
| `options`                                                                                                                                                                      | RequestOptions                                                                                                                                                                 | :heavy_minus_sign:                                                                                                                                                             | Used to set various options for making HTTP requests.                                                                                                                          |
| `options.fetchOptions`                                                                                                                                                         | [RequestInit](https://developer.mozilla.org/en-US/docs/Web/API/Request/Request#options)                                                                                        | :heavy_minus_sign:                                                                                                                                                             | Options that are passed to the underlying HTTP request. This can be used to inject extra headers for examples. All `Request` options, except `method` and `body`, are allowed. |
| `options.retries`                                                                                                                                                              | [RetryConfig](../../lib/utils/retryconfig.md)                                                                                                                                  | :heavy_minus_sign:                                                                                                                                                             | Enables retrying HTTP requests under certain failure conditions.                                                                                                               |

### Response

**Promise\<[shared.PropertyBuilding[]](../../models/.md)\>**

### Errors

| Error Type      | Status Code     | Content Type    |
| --------------- | --------------- | --------------- |
| errors.SDKError | 4XX, 5XX        | \*/\*           |

## patchPropertyBuilding

Updates the PropertyBuilding identified by `id`. Provide the unified PropertyBuilding fields to change in the request body. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header.

### Example Usage

<!-- UsageSnippet language="typescript" operationID="patchPropertyBuilding" method="patch" path="/property/{connection_id}/building/{id}" example="property_building" -->
```typescript
import { UnifiedTo } from "@unified-api/typescript-sdk";

const unifiedTo = new UnifiedTo({
  security: {
    jwt: "<YOUR_API_KEY_HERE>",
  },
});

async function run() {
  const result = await unifiedTo.building.patchPropertyBuilding({
    propertyBuilding: {
      address: {
        address1: "29067 West Street",
        city: "West Noemy",
        country: "United States",
        countryCode: "US",
        postalCode: "72912-3359",
        region: "Arkansas",
        regionCode: "NJ",
      },
      createdAt: new Date("2023-05-07T18:53:59.761Z"),
      description: "Auctus asporto deserunt uredo vae adsidue mollitia laboriosam temeritas cerno. Venustas maiores consectetur. Cito somnus provident.",
      emails: [
        {
          email: "Nathan_Walter@gmail.com",
          type: "WORK",
        },
      ],
      id: "129b7c3d-7bea-4051-bcab-8b4ea77a0548",
      imageUrls: [
        "https://picsum.photos/seed/iKwTH/3933/54",
      ],
      isActive: false,
      latitude: -57.9167,
      longitude: 167.1389,
      metadata: [],
      name: "Murphy Ways Lofts",
      telephones: [
        {
          telephone: "+19309710348",
          type: "WORK",
        },
      ],
      timezone: "America/Los_Angeles",
      type: "STUDENT",
      unitCount: 132,
      updatedAt: new Date("2026-10-10T09:20:13.103Z"),
      yearBuilt: 1963,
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
import { propertyPatchPropertyBuilding } from "@unified-api/typescript-sdk/funcs/propertyPatchPropertyBuilding.js";

// Use `UnifiedToCore` for best tree-shaking performance.
// You can create one instance of it to use across an application.
const unifiedTo = new UnifiedToCore({
  security: {
    jwt: "<YOUR_API_KEY_HERE>",
  },
});

async function run() {
  const res = await propertyPatchPropertyBuilding(unifiedTo, {
    propertyBuilding: {
      address: {
        address1: "29067 West Street",
        city: "West Noemy",
        country: "United States",
        countryCode: "US",
        postalCode: "72912-3359",
        region: "Arkansas",
        regionCode: "NJ",
      },
      createdAt: new Date("2023-05-07T18:53:59.761Z"),
      description: "Auctus asporto deserunt uredo vae adsidue mollitia laboriosam temeritas cerno. Venustas maiores consectetur. Cito somnus provident.",
      emails: [
        {
          email: "Nathan_Walter@gmail.com",
          type: "WORK",
        },
      ],
      id: "129b7c3d-7bea-4051-bcab-8b4ea77a0548",
      imageUrls: [
        "https://picsum.photos/seed/iKwTH/3933/54",
      ],
      isActive: false,
      latitude: -57.9167,
      longitude: 167.1389,
      metadata: [],
      name: "Murphy Ways Lofts",
      telephones: [
        {
          telephone: "+19309710348",
          type: "WORK",
        },
      ],
      timezone: "America/Los_Angeles",
      type: "STUDENT",
      unitCount: 132,
      updatedAt: new Date("2026-10-10T09:20:13.103Z"),
      yearBuilt: 1963,
    },
    connectionId: "<id>",
    id: "<id>",
  });
  if (res.ok) {
    const { value: result } = res;
    console.log(result);
  } else {
    console.log("propertyPatchPropertyBuilding failed:", res.error);
  }
}

run();
```

### Parameters

| Parameter                                                                                                                                                                      | Type                                                                                                                                                                           | Required                                                                                                                                                                       | Description                                                                                                                                                                    |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `request`                                                                                                                                                                      | [operations.PatchPropertyBuildingRequest](../../sdk/models/operations/patchpropertybuildingrequest.md)                                                                         | :heavy_check_mark:                                                                                                                                                             | The request object to use for the request.                                                                                                                                     |
| `options`                                                                                                                                                                      | RequestOptions                                                                                                                                                                 | :heavy_minus_sign:                                                                                                                                                             | Used to set various options for making HTTP requests.                                                                                                                          |
| `options.fetchOptions`                                                                                                                                                         | [RequestInit](https://developer.mozilla.org/en-US/docs/Web/API/Request/Request#options)                                                                                        | :heavy_minus_sign:                                                                                                                                                             | Options that are passed to the underlying HTTP request. This can be used to inject extra headers for examples. All `Request` options, except `method` and `body`, are allowed. |
| `options.retries`                                                                                                                                                              | [RetryConfig](../../lib/utils/retryconfig.md)                                                                                                                                  | :heavy_minus_sign:                                                                                                                                                             | Enables retrying HTTP requests under certain failure conditions.                                                                                                               |

### Response

**Promise\<[shared.PropertyBuilding](../../sdk/models/shared/propertybuilding.md)\>**

### Errors

| Error Type      | Status Code     | Content Type    |
| --------------- | --------------- | --------------- |
| errors.SDKError | 4XX, 5XX        | \*/\*           |

## removePropertyBuilding

Deletes the PropertyBuilding identified by `id`.

### Example Usage

<!-- UsageSnippet language="typescript" operationID="removePropertyBuilding" method="delete" path="/property/{connection_id}/building/{id}" -->
```typescript
import { UnifiedTo } from "@unified-api/typescript-sdk";

const unifiedTo = new UnifiedTo({
  security: {
    jwt: "<YOUR_API_KEY_HERE>",
  },
});

async function run() {
  const result = await unifiedTo.building.removePropertyBuilding({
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
import { propertyRemovePropertyBuilding } from "@unified-api/typescript-sdk/funcs/propertyRemovePropertyBuilding.js";

// Use `UnifiedToCore` for best tree-shaking performance.
// You can create one instance of it to use across an application.
const unifiedTo = new UnifiedToCore({
  security: {
    jwt: "<YOUR_API_KEY_HERE>",
  },
});

async function run() {
  const res = await propertyRemovePropertyBuilding(unifiedTo, {
    connectionId: "<id>",
    id: "<id>",
  });
  if (res.ok) {
    const { value: result } = res;
    console.log(result);
  } else {
    console.log("propertyRemovePropertyBuilding failed:", res.error);
  }
}

run();
```

### Parameters

| Parameter                                                                                                                                                                      | Type                                                                                                                                                                           | Required                                                                                                                                                                       | Description                                                                                                                                                                    |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `request`                                                                                                                                                                      | [operations.RemovePropertyBuildingRequest](../../sdk/models/operations/removepropertybuildingrequest.md)                                                                       | :heavy_check_mark:                                                                                                                                                             | The request object to use for the request.                                                                                                                                     |
| `options`                                                                                                                                                                      | RequestOptions                                                                                                                                                                 | :heavy_minus_sign:                                                                                                                                                             | Used to set various options for making HTTP requests.                                                                                                                          |
| `options.fetchOptions`                                                                                                                                                         | [RequestInit](https://developer.mozilla.org/en-US/docs/Web/API/Request/Request#options)                                                                                        | :heavy_minus_sign:                                                                                                                                                             | Options that are passed to the underlying HTTP request. This can be used to inject extra headers for examples. All `Request` options, except `method` and `body`, are allowed. |
| `options.retries`                                                                                                                                                              | [RetryConfig](../../lib/utils/retryconfig.md)                                                                                                                                  | :heavy_minus_sign:                                                                                                                                                             | Enables retrying HTTP requests under certain failure conditions.                                                                                                               |

### Response

**Promise\<[operations.RemovePropertyBuildingResponse](../../sdk/models/operations/removepropertybuildingresponse.md)\>**

### Errors

| Error Type      | Status Code     | Content Type    |
| --------------- | --------------- | --------------- |
| errors.SDKError | 4XX, 5XX        | \*/\*           |

## updatePropertyBuilding

Updates the PropertyBuilding identified by `id`. Provide the unified PropertyBuilding fields to change in the request body. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header.

### Example Usage

<!-- UsageSnippet language="typescript" operationID="updatePropertyBuilding" method="put" path="/property/{connection_id}/building/{id}" example="property_building" -->
```typescript
import { UnifiedTo } from "@unified-api/typescript-sdk";

const unifiedTo = new UnifiedTo({
  security: {
    jwt: "<YOUR_API_KEY_HERE>",
  },
});

async function run() {
  const result = await unifiedTo.building.updatePropertyBuilding({
    propertyBuilding: {
      address: {
        address1: "29067 West Street",
        city: "West Noemy",
        country: "United States",
        countryCode: "US",
        postalCode: "72912-3359",
        region: "Arkansas",
        regionCode: "NJ",
      },
      createdAt: new Date("2023-05-07T18:53:59.761Z"),
      description: "Auctus asporto deserunt uredo vae adsidue mollitia laboriosam temeritas cerno. Venustas maiores consectetur. Cito somnus provident.",
      emails: [
        {
          email: "Nathan_Walter@gmail.com",
          type: "WORK",
        },
      ],
      id: "129b7c3d-7bea-4051-bcab-8b4ea77a0548",
      imageUrls: [
        "https://picsum.photos/seed/iKwTH/3933/54",
      ],
      isActive: false,
      latitude: -57.9167,
      longitude: 167.1389,
      metadata: [],
      name: "Murphy Ways Lofts",
      telephones: [
        {
          telephone: "+19309710348",
          type: "WORK",
        },
      ],
      timezone: "America/Los_Angeles",
      type: "STUDENT",
      unitCount: 132,
      updatedAt: new Date("2026-10-10T09:20:13.103Z"),
      yearBuilt: 1963,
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
import { propertyUpdatePropertyBuilding } from "@unified-api/typescript-sdk/funcs/propertyUpdatePropertyBuilding.js";

// Use `UnifiedToCore` for best tree-shaking performance.
// You can create one instance of it to use across an application.
const unifiedTo = new UnifiedToCore({
  security: {
    jwt: "<YOUR_API_KEY_HERE>",
  },
});

async function run() {
  const res = await propertyUpdatePropertyBuilding(unifiedTo, {
    propertyBuilding: {
      address: {
        address1: "29067 West Street",
        city: "West Noemy",
        country: "United States",
        countryCode: "US",
        postalCode: "72912-3359",
        region: "Arkansas",
        regionCode: "NJ",
      },
      createdAt: new Date("2023-05-07T18:53:59.761Z"),
      description: "Auctus asporto deserunt uredo vae adsidue mollitia laboriosam temeritas cerno. Venustas maiores consectetur. Cito somnus provident.",
      emails: [
        {
          email: "Nathan_Walter@gmail.com",
          type: "WORK",
        },
      ],
      id: "129b7c3d-7bea-4051-bcab-8b4ea77a0548",
      imageUrls: [
        "https://picsum.photos/seed/iKwTH/3933/54",
      ],
      isActive: false,
      latitude: -57.9167,
      longitude: 167.1389,
      metadata: [],
      name: "Murphy Ways Lofts",
      telephones: [
        {
          telephone: "+19309710348",
          type: "WORK",
        },
      ],
      timezone: "America/Los_Angeles",
      type: "STUDENT",
      unitCount: 132,
      updatedAt: new Date("2026-10-10T09:20:13.103Z"),
      yearBuilt: 1963,
    },
    connectionId: "<id>",
    id: "<id>",
  });
  if (res.ok) {
    const { value: result } = res;
    console.log(result);
  } else {
    console.log("propertyUpdatePropertyBuilding failed:", res.error);
  }
}

run();
```

### Parameters

| Parameter                                                                                                                                                                      | Type                                                                                                                                                                           | Required                                                                                                                                                                       | Description                                                                                                                                                                    |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `request`                                                                                                                                                                      | [operations.UpdatePropertyBuildingRequest](../../sdk/models/operations/updatepropertybuildingrequest.md)                                                                       | :heavy_check_mark:                                                                                                                                                             | The request object to use for the request.                                                                                                                                     |
| `options`                                                                                                                                                                      | RequestOptions                                                                                                                                                                 | :heavy_minus_sign:                                                                                                                                                             | Used to set various options for making HTTP requests.                                                                                                                          |
| `options.fetchOptions`                                                                                                                                                         | [RequestInit](https://developer.mozilla.org/en-US/docs/Web/API/Request/Request#options)                                                                                        | :heavy_minus_sign:                                                                                                                                                             | Options that are passed to the underlying HTTP request. This can be used to inject extra headers for examples. All `Request` options, except `method` and `body`, are allowed. |
| `options.retries`                                                                                                                                                              | [RetryConfig](../../lib/utils/retryconfig.md)                                                                                                                                  | :heavy_minus_sign:                                                                                                                                                             | Enables retrying HTTP requests under certain failure conditions.                                                                                                               |

### Response

**Promise\<[shared.PropertyBuilding](../../sdk/models/shared/propertybuilding.md)\>**

### Errors

| Error Type      | Status Code     | Content Type    |
| --------------- | --------------- | --------------- |
| errors.SDKError | 4XX, 5XX        | \*/\*           |
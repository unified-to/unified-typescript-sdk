# Instance

## Overview

### Available Operations

* [createComputeInstance](#createcomputeinstance) - Create an instance
* [getComputeInstance](#getcomputeinstance) - Retrieve an instance
* [listComputeInstances](#listcomputeinstances) - List all instances
* [patchComputeInstance](#patchcomputeinstance) - Update an instance
* [removeComputeInstance](#removecomputeinstance) - Remove an instance
* [updateComputeInstance](#updatecomputeinstance) - Update an instance

## createComputeInstance

Creates a ComputeInstance. Provide the unified ComputeInstance fields in the request body; they are mapped to the provider's API. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header. Returns the created ComputeInstance.

### Example Usage

<!-- UsageSnippet language="typescript" operationID="createComputeInstance" method="post" path="/compute/{connection_id}/instance" example="compute_instance" -->
```typescript
import { UnifiedTo } from "@unified-api/typescript-sdk";

const unifiedTo = new UnifiedTo({
  security: {
    jwt: "<YOUR_API_KEY_HERE>",
  },
});

async function run() {
  const result = await unifiedTo.instance.createComputeInstance({
    computeInstance: {
      allowedActions: [
        "TERMINATE",
      ],
      architecture: "OTHER",
      cpuCount: 8,
      createdAt: new Date("2022-10-07T14:18:53.874Z"),
      currency: "USD",
      diskMb: 1024000,
      endpoints: [
        {
          isAuthRequired: true,
          port: 8080,
          protocol: "HTTPS",
          url: "https://equatorial-fog.net/",
        },
      ],
      gpuCount: 0,
      hasInternetAccess: true,
      id: "9fb12728-800e-4639-bb03-db109fa86f68",
      image: "ubuntu:24.04",
      market: "SPOT",
      memoryMb: 2048,
      metadata: [],
      name: "optical-microchip",
      onIdle: "TERMINATE",
      priceAmount: 24.90336107776966,
      priceUnit: "PER_INSTANCE_HOUR",
      projectIdentifier: "7sg547Kriv",
      ssh: {
        host: "206.84.216.197",
        port: 22,
        username: "root",
      },
      startedAt: new Date("2025-04-29T00:00:42.623Z"),
      status: "ERROR",
      statusReason: "Alioqui reiciendis arca.",
      type: "BAREMETAL",
      updatedAt: new Date("2025-07-25T14:37:44.372Z"),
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
import { computeCreateComputeInstance } from "@unified-api/typescript-sdk/funcs/computeCreateComputeInstance.js";

// Use `UnifiedToCore` for best tree-shaking performance.
// You can create one instance of it to use across an application.
const unifiedTo = new UnifiedToCore({
  security: {
    jwt: "<YOUR_API_KEY_HERE>",
  },
});

async function run() {
  const res = await computeCreateComputeInstance(unifiedTo, {
    computeInstance: {
      allowedActions: [
        "TERMINATE",
      ],
      architecture: "OTHER",
      cpuCount: 8,
      createdAt: new Date("2022-10-07T14:18:53.874Z"),
      currency: "USD",
      diskMb: 1024000,
      endpoints: [
        {
          isAuthRequired: true,
          port: 8080,
          protocol: "HTTPS",
          url: "https://equatorial-fog.net/",
        },
      ],
      gpuCount: 0,
      hasInternetAccess: true,
      id: "9fb12728-800e-4639-bb03-db109fa86f68",
      image: "ubuntu:24.04",
      market: "SPOT",
      memoryMb: 2048,
      metadata: [],
      name: "optical-microchip",
      onIdle: "TERMINATE",
      priceAmount: 24.90336107776966,
      priceUnit: "PER_INSTANCE_HOUR",
      projectIdentifier: "7sg547Kriv",
      ssh: {
        host: "206.84.216.197",
        port: 22,
        username: "root",
      },
      startedAt: new Date("2025-04-29T00:00:42.623Z"),
      status: "ERROR",
      statusReason: "Alioqui reiciendis arca.",
      type: "BAREMETAL",
      updatedAt: new Date("2025-07-25T14:37:44.372Z"),
    },
    connectionId: "<id>",
  });
  if (res.ok) {
    const { value: result } = res;
    console.log(result);
  } else {
    console.log("computeCreateComputeInstance failed:", res.error);
  }
}

run();
```

### Parameters

| Parameter                                                                                                                                                                      | Type                                                                                                                                                                           | Required                                                                                                                                                                       | Description                                                                                                                                                                    |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `request`                                                                                                                                                                      | [operations.CreateComputeInstanceRequest](../../sdk/models/operations/createcomputeinstancerequest.md)                                                                         | :heavy_check_mark:                                                                                                                                                             | The request object to use for the request.                                                                                                                                     |
| `options`                                                                                                                                                                      | RequestOptions                                                                                                                                                                 | :heavy_minus_sign:                                                                                                                                                             | Used to set various options for making HTTP requests.                                                                                                                          |
| `options.fetchOptions`                                                                                                                                                         | [RequestInit](https://developer.mozilla.org/en-US/docs/Web/API/Request/Request#options)                                                                                        | :heavy_minus_sign:                                                                                                                                                             | Options that are passed to the underlying HTTP request. This can be used to inject extra headers for examples. All `Request` options, except `method` and `body`, are allowed. |
| `options.retries`                                                                                                                                                              | [RetryConfig](../../lib/utils/retryconfig.md)                                                                                                                                  | :heavy_minus_sign:                                                                                                                                                             | Enables retrying HTTP requests under certain failure conditions.                                                                                                               |

### Response

**Promise\<[shared.ComputeInstance](../../sdk/models/shared/computeinstance.md)\>**

### Errors

| Error Type      | Status Code     | Content Type    |
| --------------- | --------------- | --------------- |
| errors.SDKError | 4XX, 5XX        | \*/\*           |

## getComputeInstance

Retrieves a single ComputeInstance by its `id`. Obtain `id` values from the corresponding list endpoint. Use `fields` to return only the fields you need.

### Example Usage

<!-- UsageSnippet language="typescript" operationID="getComputeInstance" method="get" path="/compute/{connection_id}/instance/{id}" -->
```typescript
import { UnifiedTo } from "@unified-api/typescript-sdk";

const unifiedTo = new UnifiedTo({
  security: {
    jwt: "<YOUR_API_KEY_HERE>",
  },
});

async function run() {
  const result = await unifiedTo.instance.getComputeInstance({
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
import { computeGetComputeInstance } from "@unified-api/typescript-sdk/funcs/computeGetComputeInstance.js";

// Use `UnifiedToCore` for best tree-shaking performance.
// You can create one instance of it to use across an application.
const unifiedTo = new UnifiedToCore({
  security: {
    jwt: "<YOUR_API_KEY_HERE>",
  },
});

async function run() {
  const res = await computeGetComputeInstance(unifiedTo, {
    connectionId: "<id>",
    id: "<id>",
  });
  if (res.ok) {
    const { value: result } = res;
    console.log(result);
  } else {
    console.log("computeGetComputeInstance failed:", res.error);
  }
}

run();
```

### Parameters

| Parameter                                                                                                                                                                      | Type                                                                                                                                                                           | Required                                                                                                                                                                       | Description                                                                                                                                                                    |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `request`                                                                                                                                                                      | [operations.GetComputeInstanceRequest](../../sdk/models/operations/getcomputeinstancerequest.md)                                                                               | :heavy_check_mark:                                                                                                                                                             | The request object to use for the request.                                                                                                                                     |
| `options`                                                                                                                                                                      | RequestOptions                                                                                                                                                                 | :heavy_minus_sign:                                                                                                                                                             | Used to set various options for making HTTP requests.                                                                                                                          |
| `options.fetchOptions`                                                                                                                                                         | [RequestInit](https://developer.mozilla.org/en-US/docs/Web/API/Request/Request#options)                                                                                        | :heavy_minus_sign:                                                                                                                                                             | Options that are passed to the underlying HTTP request. This can be used to inject extra headers for examples. All `Request` options, except `method` and `body`, are allowed. |
| `options.retries`                                                                                                                                                              | [RetryConfig](../../lib/utils/retryconfig.md)                                                                                                                                  | :heavy_minus_sign:                                                                                                                                                             | Enables retrying HTTP requests under certain failure conditions.                                                                                                               |

### Response

**Promise\<[shared.ComputeInstance](../../sdk/models/shared/computeinstance.md)\>**

### Errors

| Error Type      | Status Code     | Content Type    |
| --------------- | --------------- | --------------- |
| errors.SDKError | 4XX, 5XX        | \*/\*           |

## listComputeInstances

Returns a list of ComputeInstances. Narrow the results with the query parameters before paging, then page through them with `limit` and `offset` (the default and maximum page size depend on the integration). Use `fields` to return only the fields you need and reduce the response size. When the integration supports a total count, it is returned in the `X-Total-Count` response header. Some integrations name filters they could not apply in the `X-Unified-Ignored-Filters` response header. Use each item's `id` to retrieve, update, or delete it where those operations are supported.

### Example Usage

<!-- UsageSnippet language="typescript" operationID="listComputeInstances" method="get" path="/compute/{connection_id}/instance" -->
```typescript
import { UnifiedTo } from "@unified-api/typescript-sdk";

const unifiedTo = new UnifiedTo({
  security: {
    jwt: "<YOUR_API_KEY_HERE>",
  },
});

async function run() {
  const result = await unifiedTo.instance.listComputeInstances({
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
import { computeListComputeInstances } from "@unified-api/typescript-sdk/funcs/computeListComputeInstances.js";

// Use `UnifiedToCore` for best tree-shaking performance.
// You can create one instance of it to use across an application.
const unifiedTo = new UnifiedToCore({
  security: {
    jwt: "<YOUR_API_KEY_HERE>",
  },
});

async function run() {
  const res = await computeListComputeInstances(unifiedTo, {
    connectionId: "<id>",
  });
  if (res.ok) {
    const { value: result } = res;
    console.log(result);
  } else {
    console.log("computeListComputeInstances failed:", res.error);
  }
}

run();
```

### Parameters

| Parameter                                                                                                                                                                      | Type                                                                                                                                                                           | Required                                                                                                                                                                       | Description                                                                                                                                                                    |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `request`                                                                                                                                                                      | [operations.ListComputeInstancesRequest](../../sdk/models/operations/listcomputeinstancesrequest.md)                                                                           | :heavy_check_mark:                                                                                                                                                             | The request object to use for the request.                                                                                                                                     |
| `options`                                                                                                                                                                      | RequestOptions                                                                                                                                                                 | :heavy_minus_sign:                                                                                                                                                             | Used to set various options for making HTTP requests.                                                                                                                          |
| `options.fetchOptions`                                                                                                                                                         | [RequestInit](https://developer.mozilla.org/en-US/docs/Web/API/Request/Request#options)                                                                                        | :heavy_minus_sign:                                                                                                                                                             | Options that are passed to the underlying HTTP request. This can be used to inject extra headers for examples. All `Request` options, except `method` and `body`, are allowed. |
| `options.retries`                                                                                                                                                              | [RetryConfig](../../lib/utils/retryconfig.md)                                                                                                                                  | :heavy_minus_sign:                                                                                                                                                             | Enables retrying HTTP requests under certain failure conditions.                                                                                                               |

### Response

**Promise\<[shared.ComputeInstance[]](../../models/.md)\>**

### Errors

| Error Type      | Status Code     | Content Type    |
| --------------- | --------------- | --------------- |
| errors.SDKError | 4XX, 5XX        | \*/\*           |

## patchComputeInstance

Updates the ComputeInstance identified by `id`. Provide the unified ComputeInstance fields to change in the request body. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header.

### Example Usage

<!-- UsageSnippet language="typescript" operationID="patchComputeInstance" method="patch" path="/compute/{connection_id}/instance/{id}" example="compute_instance" -->
```typescript
import { UnifiedTo } from "@unified-api/typescript-sdk";

const unifiedTo = new UnifiedTo({
  security: {
    jwt: "<YOUR_API_KEY_HERE>",
  },
});

async function run() {
  const result = await unifiedTo.instance.patchComputeInstance({
    computeInstance: {
      allowedActions: [
        "TERMINATE",
      ],
      architecture: "OTHER",
      cpuCount: 8,
      createdAt: new Date("2022-10-07T14:18:53.874Z"),
      currency: "USD",
      diskMb: 1024000,
      endpoints: [
        {
          isAuthRequired: true,
          port: 8080,
          protocol: "HTTPS",
          url: "https://equatorial-fog.net/",
        },
      ],
      gpuCount: 0,
      hasInternetAccess: true,
      id: "8b13b5d7-9fde-485d-b731-be1ec01a82a1",
      image: "ubuntu:24.04",
      market: "SPOT",
      memoryMb: 2048,
      metadata: [],
      name: "optical-microchip",
      onIdle: "TERMINATE",
      priceAmount: 24.90336107776966,
      priceUnit: "PER_INSTANCE_HOUR",
      projectIdentifier: "7sg547Kriv",
      ssh: {
        host: "206.84.216.197",
        port: 22,
        username: "root",
      },
      startedAt: new Date("2025-04-29T00:00:42.632Z"),
      status: "ERROR",
      statusReason: "Alioqui reiciendis arca.",
      type: "BAREMETAL",
      updatedAt: new Date("2025-07-25T14:37:44.382Z"),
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
import { computePatchComputeInstance } from "@unified-api/typescript-sdk/funcs/computePatchComputeInstance.js";

// Use `UnifiedToCore` for best tree-shaking performance.
// You can create one instance of it to use across an application.
const unifiedTo = new UnifiedToCore({
  security: {
    jwt: "<YOUR_API_KEY_HERE>",
  },
});

async function run() {
  const res = await computePatchComputeInstance(unifiedTo, {
    computeInstance: {
      allowedActions: [
        "TERMINATE",
      ],
      architecture: "OTHER",
      cpuCount: 8,
      createdAt: new Date("2022-10-07T14:18:53.874Z"),
      currency: "USD",
      diskMb: 1024000,
      endpoints: [
        {
          isAuthRequired: true,
          port: 8080,
          protocol: "HTTPS",
          url: "https://equatorial-fog.net/",
        },
      ],
      gpuCount: 0,
      hasInternetAccess: true,
      id: "8b13b5d7-9fde-485d-b731-be1ec01a82a1",
      image: "ubuntu:24.04",
      market: "SPOT",
      memoryMb: 2048,
      metadata: [],
      name: "optical-microchip",
      onIdle: "TERMINATE",
      priceAmount: 24.90336107776966,
      priceUnit: "PER_INSTANCE_HOUR",
      projectIdentifier: "7sg547Kriv",
      ssh: {
        host: "206.84.216.197",
        port: 22,
        username: "root",
      },
      startedAt: new Date("2025-04-29T00:00:42.632Z"),
      status: "ERROR",
      statusReason: "Alioqui reiciendis arca.",
      type: "BAREMETAL",
      updatedAt: new Date("2025-07-25T14:37:44.382Z"),
    },
    connectionId: "<id>",
    id: "<id>",
  });
  if (res.ok) {
    const { value: result } = res;
    console.log(result);
  } else {
    console.log("computePatchComputeInstance failed:", res.error);
  }
}

run();
```

### Parameters

| Parameter                                                                                                                                                                      | Type                                                                                                                                                                           | Required                                                                                                                                                                       | Description                                                                                                                                                                    |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `request`                                                                                                                                                                      | [operations.PatchComputeInstanceRequest](../../sdk/models/operations/patchcomputeinstancerequest.md)                                                                           | :heavy_check_mark:                                                                                                                                                             | The request object to use for the request.                                                                                                                                     |
| `options`                                                                                                                                                                      | RequestOptions                                                                                                                                                                 | :heavy_minus_sign:                                                                                                                                                             | Used to set various options for making HTTP requests.                                                                                                                          |
| `options.fetchOptions`                                                                                                                                                         | [RequestInit](https://developer.mozilla.org/en-US/docs/Web/API/Request/Request#options)                                                                                        | :heavy_minus_sign:                                                                                                                                                             | Options that are passed to the underlying HTTP request. This can be used to inject extra headers for examples. All `Request` options, except `method` and `body`, are allowed. |
| `options.retries`                                                                                                                                                              | [RetryConfig](../../lib/utils/retryconfig.md)                                                                                                                                  | :heavy_minus_sign:                                                                                                                                                             | Enables retrying HTTP requests under certain failure conditions.                                                                                                               |

### Response

**Promise\<[shared.ComputeInstance](../../sdk/models/shared/computeinstance.md)\>**

### Errors

| Error Type      | Status Code     | Content Type    |
| --------------- | --------------- | --------------- |
| errors.SDKError | 4XX, 5XX        | \*/\*           |

## removeComputeInstance

Deletes the ComputeInstance identified by `id`.

### Example Usage

<!-- UsageSnippet language="typescript" operationID="removeComputeInstance" method="delete" path="/compute/{connection_id}/instance/{id}" -->
```typescript
import { UnifiedTo } from "@unified-api/typescript-sdk";

const unifiedTo = new UnifiedTo({
  security: {
    jwt: "<YOUR_API_KEY_HERE>",
  },
});

async function run() {
  const result = await unifiedTo.instance.removeComputeInstance({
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
import { computeRemoveComputeInstance } from "@unified-api/typescript-sdk/funcs/computeRemoveComputeInstance.js";

// Use `UnifiedToCore` for best tree-shaking performance.
// You can create one instance of it to use across an application.
const unifiedTo = new UnifiedToCore({
  security: {
    jwt: "<YOUR_API_KEY_HERE>",
  },
});

async function run() {
  const res = await computeRemoveComputeInstance(unifiedTo, {
    connectionId: "<id>",
    id: "<id>",
  });
  if (res.ok) {
    const { value: result } = res;
    console.log(result);
  } else {
    console.log("computeRemoveComputeInstance failed:", res.error);
  }
}

run();
```

### Parameters

| Parameter                                                                                                                                                                      | Type                                                                                                                                                                           | Required                                                                                                                                                                       | Description                                                                                                                                                                    |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `request`                                                                                                                                                                      | [operations.RemoveComputeInstanceRequest](../../sdk/models/operations/removecomputeinstancerequest.md)                                                                         | :heavy_check_mark:                                                                                                                                                             | The request object to use for the request.                                                                                                                                     |
| `options`                                                                                                                                                                      | RequestOptions                                                                                                                                                                 | :heavy_minus_sign:                                                                                                                                                             | Used to set various options for making HTTP requests.                                                                                                                          |
| `options.fetchOptions`                                                                                                                                                         | [RequestInit](https://developer.mozilla.org/en-US/docs/Web/API/Request/Request#options)                                                                                        | :heavy_minus_sign:                                                                                                                                                             | Options that are passed to the underlying HTTP request. This can be used to inject extra headers for examples. All `Request` options, except `method` and `body`, are allowed. |
| `options.retries`                                                                                                                                                              | [RetryConfig](../../lib/utils/retryconfig.md)                                                                                                                                  | :heavy_minus_sign:                                                                                                                                                             | Enables retrying HTTP requests under certain failure conditions.                                                                                                               |

### Response

**Promise\<[operations.RemoveComputeInstanceResponse](../../sdk/models/operations/removecomputeinstanceresponse.md)\>**

### Errors

| Error Type      | Status Code     | Content Type    |
| --------------- | --------------- | --------------- |
| errors.SDKError | 4XX, 5XX        | \*/\*           |

## updateComputeInstance

Updates the ComputeInstance identified by `id`. Provide the unified ComputeInstance fields to change in the request body. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header.

### Example Usage

<!-- UsageSnippet language="typescript" operationID="updateComputeInstance" method="put" path="/compute/{connection_id}/instance/{id}" example="compute_instance" -->
```typescript
import { UnifiedTo } from "@unified-api/typescript-sdk";

const unifiedTo = new UnifiedTo({
  security: {
    jwt: "<YOUR_API_KEY_HERE>",
  },
});

async function run() {
  const result = await unifiedTo.instance.updateComputeInstance({
    computeInstance: {
      allowedActions: [
        "TERMINATE",
      ],
      architecture: "OTHER",
      cpuCount: 8,
      createdAt: new Date("2022-10-07T14:18:53.874Z"),
      currency: "USD",
      diskMb: 1024000,
      endpoints: [
        {
          isAuthRequired: true,
          port: 8080,
          protocol: "HTTPS",
          url: "https://equatorial-fog.net/",
        },
      ],
      gpuCount: 0,
      hasInternetAccess: true,
      id: "8b13b5d7-9fde-485d-b731-be1ec01a82a1",
      image: "ubuntu:24.04",
      market: "SPOT",
      memoryMb: 2048,
      metadata: [],
      name: "optical-microchip",
      onIdle: "TERMINATE",
      priceAmount: 24.90336107776966,
      priceUnit: "PER_INSTANCE_HOUR",
      projectIdentifier: "7sg547Kriv",
      ssh: {
        host: "206.84.216.197",
        port: 22,
        username: "root",
      },
      startedAt: new Date("2025-04-29T00:00:42.632Z"),
      status: "ERROR",
      statusReason: "Alioqui reiciendis arca.",
      type: "BAREMETAL",
      updatedAt: new Date("2025-07-25T14:37:44.382Z"),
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
import { computeUpdateComputeInstance } from "@unified-api/typescript-sdk/funcs/computeUpdateComputeInstance.js";

// Use `UnifiedToCore` for best tree-shaking performance.
// You can create one instance of it to use across an application.
const unifiedTo = new UnifiedToCore({
  security: {
    jwt: "<YOUR_API_KEY_HERE>",
  },
});

async function run() {
  const res = await computeUpdateComputeInstance(unifiedTo, {
    computeInstance: {
      allowedActions: [
        "TERMINATE",
      ],
      architecture: "OTHER",
      cpuCount: 8,
      createdAt: new Date("2022-10-07T14:18:53.874Z"),
      currency: "USD",
      diskMb: 1024000,
      endpoints: [
        {
          isAuthRequired: true,
          port: 8080,
          protocol: "HTTPS",
          url: "https://equatorial-fog.net/",
        },
      ],
      gpuCount: 0,
      hasInternetAccess: true,
      id: "8b13b5d7-9fde-485d-b731-be1ec01a82a1",
      image: "ubuntu:24.04",
      market: "SPOT",
      memoryMb: 2048,
      metadata: [],
      name: "optical-microchip",
      onIdle: "TERMINATE",
      priceAmount: 24.90336107776966,
      priceUnit: "PER_INSTANCE_HOUR",
      projectIdentifier: "7sg547Kriv",
      ssh: {
        host: "206.84.216.197",
        port: 22,
        username: "root",
      },
      startedAt: new Date("2025-04-29T00:00:42.632Z"),
      status: "ERROR",
      statusReason: "Alioqui reiciendis arca.",
      type: "BAREMETAL",
      updatedAt: new Date("2025-07-25T14:37:44.382Z"),
    },
    connectionId: "<id>",
    id: "<id>",
  });
  if (res.ok) {
    const { value: result } = res;
    console.log(result);
  } else {
    console.log("computeUpdateComputeInstance failed:", res.error);
  }
}

run();
```

### Parameters

| Parameter                                                                                                                                                                      | Type                                                                                                                                                                           | Required                                                                                                                                                                       | Description                                                                                                                                                                    |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `request`                                                                                                                                                                      | [operations.UpdateComputeInstanceRequest](../../sdk/models/operations/updatecomputeinstancerequest.md)                                                                         | :heavy_check_mark:                                                                                                                                                             | The request object to use for the request.                                                                                                                                     |
| `options`                                                                                                                                                                      | RequestOptions                                                                                                                                                                 | :heavy_minus_sign:                                                                                                                                                             | Used to set various options for making HTTP requests.                                                                                                                          |
| `options.fetchOptions`                                                                                                                                                         | [RequestInit](https://developer.mozilla.org/en-US/docs/Web/API/Request/Request#options)                                                                                        | :heavy_minus_sign:                                                                                                                                                             | Options that are passed to the underlying HTTP request. This can be used to inject extra headers for examples. All `Request` options, except `method` and `body`, are allowed. |
| `options.retries`                                                                                                                                                              | [RetryConfig](../../lib/utils/retryconfig.md)                                                                                                                                  | :heavy_minus_sign:                                                                                                                                                             | Enables retrying HTTP requests under certain failure conditions.                                                                                                               |

### Response

**Promise\<[shared.ComputeInstance](../../sdk/models/shared/computeinstance.md)\>**

### Errors

| Error Type      | Status Code     | Content Type    |
| --------------- | --------------- | --------------- |
| errors.SDKError | 4XX, 5XX        | \*/\*           |
# Decision

## Overview

### Available Operations

* [createGenaiDecision](#creategenaidecision) - Create a decision

## createGenaiDecision

Creates a GenaiDecision. Provide the unified GenaiDecision fields in the request body; they are mapped to the provider's API. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header. Returns the created GenaiDecision.

### Example Usage

<!-- UsageSnippet language="typescript" operationID="createGenaiDecision" method="post" path="/genai/{connection_id}/decision" example="genai_decision" -->
```typescript
import { UnifiedTo } from "@unified-api/typescript-sdk";

const unifiedTo = new UnifiedTo({
  security: {
    jwt: "<YOUR_API_KEY_HERE>",
  },
});

async function run() {
  const result = await unifiedTo.decision.createGenaiDecision({
    genaiDecision: {
      answers: [
        {
          confidence: 0.7631093072704971,
          id: "o0ysSc4S",
          probabilities: [
            {
              option: "qui",
              probability: 0.1041784395929426,
            },
            {
              option: "advenio",
              probability: 0.020018219016492367,
            },
          ],
          score: 0.19052154896780849,
          type: "SCORE",
          value: "conor",
        },
        {
          confidence: 0.8946057627908885,
          id: "clBft6dQ",
          probabilities: [
            {
              option: "comitatus",
              probability: 0.7115685022436082,
            },
          ],
          score: 0.9313188439700752,
          type: "CHOICE",
          value: "spoliatio",
        },
      ],
      messages: [
        {
          content: "Aequitas voluptas carpo perferendis voluptates tamisium expedita urbanus.",
          images: [],
          role: "USER",
        },
        {
          content: "Summisse temptatio vicissitudo alius patria tot perspiciatis triduana agnitio.",
          images: [],
          role: "SYSTEM",
        },
      ],
      questions: [
        {
          id: "x3Rd3fyG",
          instructions: "Suggero dedico sumo theatrum conitor tres aestivus defendo damnatio terminatio.",
          options: [
            "vulgo",
            "caterva",
          ],
          type: "BOOLEAN",
        },
        {
          id: "MXDj653v",
          instructions: "Voluptatem centum unde cervus defessus allatus amitto summisse.",
          options: [
            "vita",
            "sursum",
          ],
          type: "BOOLEAN",
        },
      ],
      tokensUsed: 325,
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
import { genaiCreateGenaiDecision } from "@unified-api/typescript-sdk/funcs/genaiCreateGenaiDecision.js";

// Use `UnifiedToCore` for best tree-shaking performance.
// You can create one instance of it to use across an application.
const unifiedTo = new UnifiedToCore({
  security: {
    jwt: "<YOUR_API_KEY_HERE>",
  },
});

async function run() {
  const res = await genaiCreateGenaiDecision(unifiedTo, {
    genaiDecision: {
      answers: [
        {
          confidence: 0.7631093072704971,
          id: "o0ysSc4S",
          probabilities: [
            {
              option: "qui",
              probability: 0.1041784395929426,
            },
            {
              option: "advenio",
              probability: 0.020018219016492367,
            },
          ],
          score: 0.19052154896780849,
          type: "SCORE",
          value: "conor",
        },
        {
          confidence: 0.8946057627908885,
          id: "clBft6dQ",
          probabilities: [
            {
              option: "comitatus",
              probability: 0.7115685022436082,
            },
          ],
          score: 0.9313188439700752,
          type: "CHOICE",
          value: "spoliatio",
        },
      ],
      messages: [
        {
          content: "Aequitas voluptas carpo perferendis voluptates tamisium expedita urbanus.",
          images: [],
          role: "USER",
        },
        {
          content: "Summisse temptatio vicissitudo alius patria tot perspiciatis triduana agnitio.",
          images: [],
          role: "SYSTEM",
        },
      ],
      questions: [
        {
          id: "x3Rd3fyG",
          instructions: "Suggero dedico sumo theatrum conitor tres aestivus defendo damnatio terminatio.",
          options: [
            "vulgo",
            "caterva",
          ],
          type: "BOOLEAN",
        },
        {
          id: "MXDj653v",
          instructions: "Voluptatem centum unde cervus defessus allatus amitto summisse.",
          options: [
            "vita",
            "sursum",
          ],
          type: "BOOLEAN",
        },
      ],
      tokensUsed: 325,
    },
    connectionId: "<id>",
  });
  if (res.ok) {
    const { value: result } = res;
    console.log(result);
  } else {
    console.log("genaiCreateGenaiDecision failed:", res.error);
  }
}

run();
```

### Parameters

| Parameter                                                                                                                                                                      | Type                                                                                                                                                                           | Required                                                                                                                                                                       | Description                                                                                                                                                                    |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `request`                                                                                                                                                                      | [operations.CreateGenaiDecisionRequest](../../sdk/models/operations/creategenaidecisionrequest.md)                                                                             | :heavy_check_mark:                                                                                                                                                             | The request object to use for the request.                                                                                                                                     |
| `options`                                                                                                                                                                      | RequestOptions                                                                                                                                                                 | :heavy_minus_sign:                                                                                                                                                             | Used to set various options for making HTTP requests.                                                                                                                          |
| `options.fetchOptions`                                                                                                                                                         | [RequestInit](https://developer.mozilla.org/en-US/docs/Web/API/Request/Request#options)                                                                                        | :heavy_minus_sign:                                                                                                                                                             | Options that are passed to the underlying HTTP request. This can be used to inject extra headers for examples. All `Request` options, except `method` and `body`, are allowed. |
| `options.retries`                                                                                                                                                              | [RetryConfig](../../lib/utils/retryconfig.md)                                                                                                                                  | :heavy_minus_sign:                                                                                                                                                             | Enables retrying HTTP requests under certain failure conditions.                                                                                                               |

### Response

**Promise\<[shared.GenaiDecision](../../sdk/models/shared/genaidecision.md)\>**

### Errors

| Error Type      | Status Code     | Content Type    |
| --------------- | --------------- | --------------- |
| errors.SDKError | 4XX, 5XX        | \*/\*           |
# GenaiDecision

## Example Usage

```typescript
import { GenaiDecision } from "@unified-api/typescript-sdk/sdk/models/shared";

let value: GenaiDecision = {};
```

## Fields

| Field                                                                                          | Type                                                                                           | Required                                                                                       | Description                                                                                    |
| ---------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------- |
| `answers`                                                                                      | [shared.GenaiAnswer](../../../sdk/models/shared/genaianswer.md)[]                              | :heavy_minus_sign:                                                                             | One answer per question, matched by id.                                                        |
| `messages`                                                                                     | [shared.GenaiContent](../../../sdk/models/shared/genaicontent.md)[]                            | :heavy_minus_sign:                                                                             | The state to evaluate the questions against, in order; each message has a role and its content |
| `modelId`                                                                                      | *string*                                                                                       | :heavy_minus_sign:                                                                             | The ID of the decision model to use (a GenaiModel ID with has_questions)                       |
| `questions`                                                                                    | [shared.GenaiQuestion](../../../sdk/models/shared/genaiquestion.md)[]                          | :heavy_minus_sign:                                                                             | Typed questions to evaluate against the messages.                                              |
| `raw`                                                                                          | Record<string, *any*>                                                                          | :heavy_minus_sign:                                                                             | N/A                                                                                            |
| `tokensUsed`                                                                                   | *number*                                                                                       | :heavy_minus_sign:                                                                             | N/A                                                                                            |
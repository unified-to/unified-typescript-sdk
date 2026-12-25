# GenaiSkill

## Example Usage

```typescript
import { GenaiSkill } from "@unified-api/typescript-sdk/sdk/models/shared";

let value: GenaiSkill = {};
```

## Fields

| Field                                                                                         | Type                                                                                          | Required                                                                                      | Description                                                                                   |
| --------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------- |
| `createdAt`                                                                                   | [Date](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Date) | :heavy_minus_sign:                                                                            | (ISO-8601 / YYYY-MM-DDTHH:MM:SSZ format)                                                      |
| `description`                                                                                 | *string*                                                                                      | :heavy_minus_sign:                                                                            | What the skill does and when to use it.                                                       |
| `id`                                                                                          | *string*                                                                                      | :heavy_minus_sign:                                                                            | N/A                                                                                           |
| `mapped`                                                                                      | *shared.GenaiSkillMapped*                                                                     | :heavy_minus_sign:                                                                            | Values from this connection's saved field mappings, keyed by the mapping's name               |
| `name`                                                                                        | *string*                                                                                      | :heavy_minus_sign:                                                                            | N/A                                                                                           |
| `raw`                                                                                         | Record<string, *any*>                                                                         | :heavy_minus_sign:                                                                            | N/A                                                                                           |
| `updatedAt`                                                                                   | [Date](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Date) | :heavy_minus_sign:                                                                            | (ISO-8601 / YYYY-MM-DDTHH:MM:SSZ format)                                                      |
| `version`                                                                                     | *string*                                                                                      | :heavy_minus_sign:                                                                            | The version that is used when a prompt does not pin one.                                      |
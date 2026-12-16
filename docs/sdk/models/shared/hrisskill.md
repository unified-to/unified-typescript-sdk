# HrisSkill

## Example Usage

```typescript
import { HrisSkill } from "@unified-api/typescript-sdk/sdk/models/shared";

let value: HrisSkill = {};
```

## Fields

| Field                                                                    | Type                                                                     | Required                                                                 | Description                                                              |
| ------------------------------------------------------------------------ | ------------------------------------------------------------------------ | ------------------------------------------------------------------------ | ------------------------------------------------------------------------ |
| `level`                                                                  | *string*                                                                 | :heavy_minus_sign:                                                       | the employee's proficiency as the integration reports it (eg. Expert, 3) |
| `name`                                                                   | *string*                                                                 | :heavy_minus_sign:                                                       | the skill name                                                           |
| `taxonomyId`                                                             | *string*                                                                 | :heavy_minus_sign:                                                       | the hris_taxonomy item (type SKILL) this is an instance of               |
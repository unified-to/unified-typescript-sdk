# PropertyFhirGoalAchievementStatus

in-progress | improving | worsening | no-change | achieved | sustaining | not-achieved | no-progress | not-attainable (goal-achievement)

## Example Usage

```typescript
import { PropertyFhirGoalAchievementStatus } from "@unified-api/typescript-sdk/sdk/models/shared";

let value: PropertyFhirGoalAchievementStatus = {};
```

## Fields

| Field                                                                 | Type                                                                  | Required                                                              | Description                                                           |
| --------------------------------------------------------------------- | --------------------------------------------------------------------- | --------------------------------------------------------------------- | --------------------------------------------------------------------- |
| `coding`                                                              | [shared.FhirCoding](../../../sdk/models/shared/fhircoding.md)[]       | :heavy_minus_sign:                                                    | Codes defined by a terminology system                                 |
| `extension`                                                           | [shared.FhirExtension](../../../sdk/models/shared/fhirextension.md)[] | :heavy_minus_sign:                                                    | Extensions, eg. data-absent-reason when a required concept is unknown |
| `text`                                                                | *string*                                                              | :heavy_minus_sign:                                                    | Plain text representation of the concept                              |
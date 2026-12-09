# PropertyFhirCarePlanIntent

intent is always unknown (data-absent-reason): the unified care plan has no intent

## Example Usage

```typescript
import { PropertyFhirCarePlanIntent } from "@unified-api/typescript-sdk/sdk/models/shared";

let value: PropertyFhirCarePlanIntent = {};
```

## Fields

| Field                                                                               | Type                                                                                | Required                                                                            | Description                                                                         |
| ----------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------- |
| `extension`                                                                         | [shared.FhirExtension](../../../sdk/models/shared/fhirextension.md)[]               | :heavy_minus_sign:                                                                  | Extensions on a primitive element, eg. data-absent-reason when the value is unknown |
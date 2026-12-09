# PropertyFhirAppointmentParticipantStatus

participation status is always unknown (data-absent-reason): the unified appointment has none

## Example Usage

```typescript
import { PropertyFhirAppointmentParticipantStatus } from "@unified-api/typescript-sdk/sdk/models/shared";

let value: PropertyFhirAppointmentParticipantStatus = {};
```

## Fields

| Field                                                                               | Type                                                                                | Required                                                                            | Description                                                                         |
| ----------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------- |
| `extension`                                                                         | [shared.FhirExtension](../../../sdk/models/shared/fhirextension.md)[]               | :heavy_minus_sign:                                                                  | Extensions on a primitive element, eg. data-absent-reason when the value is unknown |
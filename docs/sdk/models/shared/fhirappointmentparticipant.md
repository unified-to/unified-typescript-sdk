# FhirAppointmentParticipant

## Example Usage

```typescript
import { FhirAppointmentParticipant } from "@unified-api/typescript-sdk/sdk/models/shared";

let value: FhirAppointmentParticipant = {
  status: {},
};
```

## Fields

| Field                                                                                                                     | Type                                                                                                                      | Required                                                                                                                  | Description                                                                                                               |
| ------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------- |
| `status`                                                                                                                  | [shared.PropertyFhirAppointmentParticipantStatus](../../../sdk/models/shared/propertyfhirappointmentparticipantstatus.md) | :heavy_check_mark:                                                                                                        | participation status is always unknown (data-absent-reason): the unified appointment has none                             |
| `actor`                                                                                                                   | [shared.PropertyFhirAppointmentParticipantActor](../../../sdk/models/shared/propertyfhirappointmentparticipantactor.md)   | :heavy_minus_sign:                                                                                                        | Person, Location or Practitioner participating in the appointment                                                         |
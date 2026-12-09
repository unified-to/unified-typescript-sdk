# FhirAppointmentStatus

proposed | pending | booked | arrived | fulfilled | cancelled | noshow | entered-in-error | checked-in | waitlist

## Example Usage

```typescript
import { FhirAppointmentStatus } from "@unified-api/typescript-sdk/sdk/models/shared";

let value: FhirAppointmentStatus = "booked";

// Open enum: unrecognized values are captured as Unrecognized<string>
```

## Values

```typescript
"proposed" | "pending" | "booked" | "arrived" | "fulfilled" | "cancelled" | "noshow" | "entered-in-error" | "checked-in" | "waitlist" | Unrecognized<string>
```
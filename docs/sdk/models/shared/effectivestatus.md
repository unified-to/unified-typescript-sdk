# EffectiveStatus

read-only; whether / why the ad can serve, like the campaign and group effective_status

## Example Usage

```typescript
import { EffectiveStatus } from "@unified-api/typescript-sdk/sdk/models/shared";

let value: EffectiveStatus = "PENDING";

// Open enum: unrecognized values are captured as Unrecognized<string>
```

## Values

```typescript
"UNSPECIFIED" | "SERVING" | "LIMITED" | "LEARNING" | "PAUSED" | "PENDING" | "ENDED" | "MISCONFIGURED" | "NOT_ELIGIBLE" | "ARCHIVED" | "REMOVED" | Unrecognized<string>
```
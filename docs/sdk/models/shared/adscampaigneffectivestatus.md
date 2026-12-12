# AdsCampaignEffectiveStatus

read-only; controlled by the provider (whether/why the campaign can serve), unlike the user-managed status

## Example Usage

```typescript
import { AdsCampaignEffectiveStatus } from "@unified-api/typescript-sdk/sdk/models/shared";

let value: AdsCampaignEffectiveStatus = "NOT_ELIGIBLE";

// Open enum: unrecognized values are captured as Unrecognized<string>
```

## Values

```typescript
"UNSPECIFIED" | "SERVING" | "LIMITED" | "LEARNING" | "PAUSED" | "PENDING" | "ENDED" | "MISCONFIGURED" | "NOT_ELIGIBLE" | "ARCHIVED" | "REMOVED" | Unrecognized<string>
```
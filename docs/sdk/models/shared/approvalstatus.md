# ApprovalStatus

read-only; provider policy review outcome

## Example Usage

```typescript
import { ApprovalStatus } from "@unified-api/typescript-sdk/sdk/models/shared";

let value: ApprovalStatus = "DISAPPROVED";

// Open enum: unrecognized values are captured as Unrecognized<string>
```

## Values

```typescript
"APPROVED" | "APPROVED_LIMITED" | "DISAPPROVED" | "UNDER_REVIEW" | Unrecognized<string>
```
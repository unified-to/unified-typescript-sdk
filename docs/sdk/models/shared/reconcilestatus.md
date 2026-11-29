# ReconcileStatus

Bank reconciliation state of the transaction

## Example Usage

```typescript
import { ReconcileStatus } from "@unified-api/typescript-sdk/sdk/models/shared";

let value: ReconcileStatus = "CLEARED";

// Open enum: unrecognized values are captured as Unrecognized<string>
```

## Values

```typescript
"UNRECONCILED" | "CLEARED" | "RECONCILED" | Unrecognized<string>
```
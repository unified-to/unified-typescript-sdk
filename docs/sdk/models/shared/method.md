# Method

the payment method

## Example Usage

```typescript
import { Method } from "@unified-api/typescript-sdk/sdk/models/shared";

let value: Method = "DEBIT_CARD";

// Open enum: unrecognized values are captured as Unrecognized<string>
```

## Values

```typescript
"ACH" | "CREDIT_CARD" | "DEBIT_CARD" | "CHECK" | "CASH" | "MONEY_ORDER" | "OTHER" | Unrecognized<string>
```
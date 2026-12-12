# CountType

ONE: one conversion per click; EVERY: every conversion after a click

## Example Usage

```typescript
import { CountType } from "@unified-api/typescript-sdk/sdk/models/shared";

let value: CountType = "EVERY";

// Open enum: unrecognized values are captured as Unrecognized<string>
```

## Values

```typescript
"ONE" | "EVERY" | Unrecognized<string>
```
# DocStatus

preliminary | final (preliminary: an unsigned draft awaiting sign-off)

## Example Usage

```typescript
import { DocStatus } from "@unified-api/typescript-sdk/sdk/models/shared";

let value: DocStatus = "amended";

// Open enum: unrecognized values are captured as Unrecognized<string>
```

## Values

```typescript
"preliminary" | "final" | "amended" | "entered-in-error" | Unrecognized<string>
```
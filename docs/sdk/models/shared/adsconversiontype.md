# AdsConversionType

How conversions are recorded (website tag, app, phone call, offline upload, import)

## Example Usage

```typescript
import { AdsConversionType } from "@unified-api/typescript-sdk/sdk/models/shared";

let value: AdsConversionType = "IMPORT";

// Open enum: unrecognized values are captured as Unrecognized<string>
```

## Values

```typescript
"WEBSITE" | "APP" | "PHONE_CALL" | "OFFLINE_UPLOAD" | "IMPORT" | "OTHER" | Unrecognized<string>
```
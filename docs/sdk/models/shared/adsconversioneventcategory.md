# AdsConversioneventCategory

What happened (purchase, lead, ...); integrations map it to the platform's standard event (e.g. Meta Purchase)

## Example Usage

```typescript
import { AdsConversioneventCategory } from "@unified-api/typescript-sdk/sdk/models/shared";

let value: AdsConversioneventCategory = "LEAD";

// Open enum: unrecognized values are captured as Unrecognized<string>
```

## Values

```typescript
"PURCHASE" | "LEAD" | "SIGNUP" | "ADD_TO_CART" | "BEGIN_CHECKOUT" | "PAGE_VIEW" | "DOWNLOAD" | "SUBSCRIBE" | "CONTACT" | "BOOK_APPOINTMENT" | "PHONE_CALL" | "OTHER" | Unrecognized<string>
```
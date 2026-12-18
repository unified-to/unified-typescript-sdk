# EnrichLocationType

How precisely the result matches: a rooftop or interpolated address, an intersection, a street, or a postal code, city, region, country or place

## Example Usage

```typescript
import { EnrichLocationType } from "@unified-api/typescript-sdk/sdk/models/shared";

let value: EnrichLocationType = "OTHER";

// Open enum: unrecognized values are captured as Unrecognized<string>
```

## Values

```typescript
"ROOFTOP" | "INTERPOLATED" | "INTERSECTION" | "STREET" | "POSTAL_CODE" | "CITY" | "REGION" | "COUNTRY" | "PLACE" | "OTHER" | Unrecognized<string>
```
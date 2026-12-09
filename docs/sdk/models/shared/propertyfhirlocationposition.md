# PropertyFhirLocationPosition

The absolute geographic location

## Example Usage

```typescript
import { PropertyFhirLocationPosition } from "@unified-api/typescript-sdk/sdk/models/shared";

let value: PropertyFhirLocationPosition = {
  latitude: 3528.36,
  longitude: 1793.76,
};
```

## Fields

| Field                      | Type                       | Required                   | Description                |
| -------------------------- | -------------------------- | -------------------------- | -------------------------- |
| `latitude`                 | *number*                   | :heavy_check_mark:         | Latitude with WGS84 datum  |
| `longitude`                | *number*                   | :heavy_check_mark:         | Longitude with WGS84 datum |
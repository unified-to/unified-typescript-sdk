# PropertyPropertyUnitAddress

postal address of the unit, when it differs from the building

## Example Usage

```typescript
import { PropertyPropertyUnitAddress } from "@unified-api/typescript-sdk/sdk/models/shared";

let value: PropertyPropertyUnitAddress = {};
```

## Fields

| Field                                 | Type                                  | Required                              | Description                           |
| ------------------------------------- | ------------------------------------- | ------------------------------------- | ------------------------------------- |
| `address1`                            | *string*                              | :heavy_minus_sign:                    | first line of the street address      |
| `address2`                            | *string*                              | :heavy_minus_sign:                    | second line of the street address     |
| `city`                                | *string*                              | :heavy_minus_sign:                    | city or locality                      |
| `country`                             | *string*                              | :heavy_minus_sign:                    | country name                          |
| `countryCode`                         | *string*                              | :heavy_minus_sign:                    | ISO 3166-1 alpha-2 country code       |
| `postalCode`                          | *string*                              | :heavy_minus_sign:                    | postal or ZIP code                    |
| `region`                              | *string*                              | :heavy_minus_sign:                    | state, province or regional area      |
| `regionCode`                          | *string*                              | :heavy_minus_sign:                    | state, province or regional area code |
# ListEnrichLocationsRequest

## Example Usage

```typescript
import { ListEnrichLocationsRequest } from "@unified-api/typescript-sdk/sdk/models/operations";

let value: ListEnrichLocationsRequest = {
  connectionId: "<id>",
};
```

## Fields

| Field                                                | Type                                                 | Required                                             | Description                                          |
| ---------------------------------------------------- | ---------------------------------------------------- | ---------------------------------------------------- | ---------------------------------------------------- |
| `address`                                            | *string*                                             | :heavy_minus_sign:                                   | The address to geocode, as one line of text          |
| `address1`                                           | *string*                                             | :heavy_minus_sign:                                   | The street address to geocode                        |
| `address2`                                           | *string*                                             | :heavy_minus_sign:                                   | The second line of the street address                |
| `city`                                               | *string*                                             | :heavy_minus_sign:                                   | The city of the address                              |
| `connectionId`                                       | *string*                                             | :heavy_check_mark:                                   | ID of the connection                                 |
| `country`                                            | *string*                                             | :heavy_minus_sign:                                   | The country of the address                           |
| `countryCode`                                        | *string*                                             | :heavy_minus_sign:                                   | The ISO 3166-1 alpha-2 country code of the address   |
| `latitude`                                           | *number*                                             | :heavy_minus_sign:                                   | The latitude to reverse geocode, in decimal degrees  |
| `longitude`                                          | *number*                                             | :heavy_minus_sign:                                   | The longitude to reverse geocode, in decimal degrees |
| `postalCode`                                         | *string*                                             | :heavy_minus_sign:                                   | The postal code of the address                       |
| `region`                                             | *string*                                             | :heavy_minus_sign:                                   | The region, state or province of the address         |
| `regionCode`                                         | *string*                                             | :heavy_minus_sign:                                   | The region code of the address                       |
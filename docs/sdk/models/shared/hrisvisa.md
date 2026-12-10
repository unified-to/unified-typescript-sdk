# HrisVisa

## Example Usage

```typescript
import { HrisVisa } from "@unified-api/typescript-sdk/sdk/models/shared";

let value: HrisVisa = {};
```

## Fields

| Field                                                                                         | Type                                                                                          | Required                                                                                      | Description                                                                                   |
| --------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------- |
| `countryCode`                                                                                 | *string*                                                                                      | :heavy_minus_sign:                                                                            | issuing country, ISO 3166-1 alpha-2                                                           |
| `expiresAt`                                                                                   | [Date](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Date) | :heavy_minus_sign:                                                                            | YYYY-MM-DD (ISO-8601 / YYYY-MM-DDTHH:MM:SSZ format)                                           |
| `issuedAt`                                                                                    | [Date](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Date) | :heavy_minus_sign:                                                                            | YYYY-MM-DD (ISO-8601 / YYYY-MM-DDTHH:MM:SSZ format)                                           |
| `number`                                                                                      | *string*                                                                                      | :heavy_minus_sign:                                                                            | the visa or work permit number                                                                |
| `originalType`                                                                                | *string*                                                                                      | :heavy_minus_sign:                                                                            | the integration's visa type (eg. H-1B, Skilled Worker)                                        |
| `status`                                                                                      | [shared.HrisVisaStatus](../../../sdk/models/shared/hrisvisastatus.md)                         | :heavy_minus_sign:                                                                            | N/A                                                                                           |
| `type`                                                                                        | [shared.HrisVisaType](../../../sdk/models/shared/hrisvisatype.md)                             | :heavy_minus_sign:                                                                            | whether this is a visa, a work permit or a residence permit                                   |
| `verifiedAt`                                                                                  | [Date](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Date) | :heavy_minus_sign:                                                                            | YYYY-MM-DD (ISO-8601 / YYYY-MM-DDTHH:MM:SSZ format)                                           |
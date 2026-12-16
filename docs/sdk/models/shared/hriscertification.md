# HrisCertification

## Example Usage

```typescript
import { HrisCertification } from "@unified-api/typescript-sdk/sdk/models/shared";

let value: HrisCertification = {};
```

## Fields

| Field                                                                                         | Type                                                                                          | Required                                                                                      | Description                                                                                   |
| --------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------- |
| `expiresAt`                                                                                   | [Date](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Date) | :heavy_minus_sign:                                                                            | YYYY-MM-DD (ISO-8601 / YYYY-MM-DDTHH:MM:SSZ format)                                           |
| `isActive`                                                                                    | *boolean*                                                                                     | :heavy_minus_sign:                                                                            | false when it has lapsed, expired or been revoked                                             |
| `issuedAt`                                                                                    | [Date](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Date) | :heavy_minus_sign:                                                                            | YYYY-MM-DD (ISO-8601 / YYYY-MM-DDTHH:MM:SSZ format)                                           |
| `issuer`                                                                                      | *string*                                                                                      | :heavy_minus_sign:                                                                            | the organization or authority that issued it                                                  |
| `name`                                                                                        | *string*                                                                                      | :heavy_minus_sign:                                                                            | the certification or license name (eg. First Aid, Registered Nurse)                           |
| `number`                                                                                      | *string*                                                                                      | :heavy_minus_sign:                                                                            | the certificate or license number                                                             |
| `taxonomyId`                                                                                  | *string*                                                                                      | :heavy_minus_sign:                                                                            | the hris_taxonomy item (type CERTIFICATION) this is an instance of                            |
| `type`                                                                                        | [shared.HrisCertificationType](../../../sdk/models/shared/hriscertificationtype.md)           | :heavy_minus_sign:                                                                            | whether this is a certification or a professional license                                     |
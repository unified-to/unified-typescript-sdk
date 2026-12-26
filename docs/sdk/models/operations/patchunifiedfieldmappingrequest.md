# PatchUnifiedFieldmappingRequest

## Example Usage

```typescript
import { PatchUnifiedFieldmappingRequest } from "@unified-api/typescript-sdk/sdk/models/operations";

let value: PatchUnifiedFieldmappingRequest = {
  fieldmapping: {
    integrationType: "<value>",
    mappings: [
      {
        name: "<value>",
        source: "<value>",
      },
    ],
    objectType: "lms_class",
  },
  id: "<id>",
};
```

## Fields

| Field                                                             | Type                                                              | Required                                                          | Description                                                       |
| ----------------------------------------------------------------- | ----------------------------------------------------------------- | ----------------------------------------------------------------- | ----------------------------------------------------------------- |
| `fieldmapping`                                                    | [shared.Fieldmapping](../../../sdk/models/shared/fieldmapping.md) | :heavy_check_mark:                                                | N/A                                                               |
| `id`                                                              | *string*                                                          | :heavy_check_mark:                                                | ID of the Fieldmapping                                            |
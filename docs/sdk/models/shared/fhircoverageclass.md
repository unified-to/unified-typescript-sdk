# FhirCoverageClass

## Example Usage

```typescript
import { FhirCoverageClass } from "@unified-api/typescript-sdk/sdk/models/shared";

let value: FhirCoverageClass = {
  type: {},
};
```

## Fields

| Field                                                                                                 | Type                                                                                                  | Required                                                                                              | Description                                                                                           |
| ----------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------- |
| `name`                                                                                                | *string*                                                                                              | :heavy_minus_sign:                                                                                    | Human readable description of the type and value                                                      |
| `type`                                                                                                | [shared.PropertyFhirCoverageClassType](../../../sdk/models/shared/propertyfhircoverageclasstype.md)   | :heavy_check_mark:                                                                                    | Type of class such as 'group' or 'plan' (coverage-class)                                              |
| `value`                                                                                               | *string*                                                                                              | :heavy_minus_sign:                                                                                    | Value associated with the type                                                                        |
| `valueExtension`                                                                                      | [shared.PropertyFhirCoverageClassValue](../../../sdk/models/shared/propertyfhircoverageclassvalue.md) | :heavy_minus_sign:                                                                                    | data-absent-reason when the value is unknown                                                          |
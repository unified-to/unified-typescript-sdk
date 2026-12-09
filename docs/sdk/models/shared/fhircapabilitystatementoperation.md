# FhirCapabilityStatementOperation

## Example Usage

```typescript
import { FhirCapabilityStatementOperation } from "@unified-api/typescript-sdk/sdk/models/shared";

let value: FhirCapabilityStatementOperation = {
  definition: "<value>",
  name: "<value>",
};
```

## Fields

| Field                                                           | Type                                                            | Required                                                        | Description                                                     |
| --------------------------------------------------------------- | --------------------------------------------------------------- | --------------------------------------------------------------- | --------------------------------------------------------------- |
| `definition`                                                    | *string*                                                        | :heavy_check_mark:                                              | The defined operation/query (canonical OperationDefinition URL) |
| `documentation`                                                 | *string*                                                        | :heavy_minus_sign:                                              | Specific details about operation behavior                       |
| `name`                                                          | *string*                                                        | :heavy_check_mark:                                              | Name by which the operation/query is invoked                    |
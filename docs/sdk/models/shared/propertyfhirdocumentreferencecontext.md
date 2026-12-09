# PropertyFhirDocumentReferenceContext

Clinical context of document

## Example Usage

```typescript
import { PropertyFhirDocumentReferenceContext } from "@unified-api/typescript-sdk/sdk/models/shared";

let value: PropertyFhirDocumentReferenceContext = {};
```

## Fields

| Field                                                                 | Type                                                                  | Required                                                              | Description                                                           |
| --------------------------------------------------------------------- | --------------------------------------------------------------------- | --------------------------------------------------------------------- | --------------------------------------------------------------------- |
| `encounter`                                                           | [shared.FhirReference](../../../sdk/models/shared/fhirreference.md)[] | :heavy_minus_sign:                                                    | Context of the document content (Encounter references)                |
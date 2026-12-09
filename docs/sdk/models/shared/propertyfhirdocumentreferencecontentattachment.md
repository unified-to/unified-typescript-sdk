# PropertyFhirDocumentReferenceContentAttachment

Where to access the document

## Example Usage

```typescript
import { PropertyFhirDocumentReferenceContentAttachment } from "@unified-api/typescript-sdk/sdk/models/shared";

let value: PropertyFhirDocumentReferenceContentAttachment = {};
```

## Fields

| Field                                                                 | Type                                                                  | Required                                                              | Description                                                           |
| --------------------------------------------------------------------- | --------------------------------------------------------------------- | --------------------------------------------------------------------- | --------------------------------------------------------------------- |
| `contentType`                                                         | *string*                                                              | :heavy_minus_sign:                                                    | Mime type of the content, with charset etc.                           |
| `creation`                                                            | *string*                                                              | :heavy_minus_sign:                                                    | Date attachment was first created                                     |
| `data`                                                                | *string*                                                              | :heavy_minus_sign:                                                    | Data inline, base64ed                                                 |
| `extension`                                                           | [shared.FhirExtension](../../../sdk/models/shared/fhirextension.md)[] | :heavy_minus_sign:                                                    | data-absent-reason when nothing is known about the content            |
| `title`                                                               | *string*                                                              | :heavy_minus_sign:                                                    | Label to display in place of the data                                 |
| `url`                                                                 | *string*                                                              | :heavy_minus_sign:                                                    | Uri where the data can be found                                       |
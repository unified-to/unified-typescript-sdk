# HealthcarePatientRecordIssue

## Example Usage

```typescript
import { HealthcarePatientRecordIssue } from "@unified-api/typescript-sdk/sdk/models/shared";

let value: HealthcarePatientRecordIssue = {
  objectType: "APPOINTMENT",
  type: "FORBIDDEN",
};
```

## Fields

| Field                                                                                                                 | Type                                                                                                                  | Required                                                                                                              | Description                                                                                                           |
| --------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------- |
| `message`                                                                                                             | *string*                                                                                                              | :heavy_minus_sign:                                                                                                    | Human-readable description of the issue                                                                               |
| `objectType`                                                                                                          | [shared.HealthcarePatientRecordIssueObjectType](../../../sdk/models/shared/healthcarepatientrecordissueobjecttype.md) | :heavy_check_mark:                                                                                                    | The object type the issue is about                                                                                    |
| `type`                                                                                                                | [shared.HealthcarePatientRecordIssueType](../../../sdk/models/shared/healthcarepatientrecordissuetype.md)             | :heavy_check_mark:                                                                                                    | Why the object type is missing or incomplete                                                                          |
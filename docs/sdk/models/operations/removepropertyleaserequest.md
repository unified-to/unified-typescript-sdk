# RemovePropertyLeaseRequest

## Example Usage

```typescript
import { RemovePropertyLeaseRequest } from "@unified-api/typescript-sdk/sdk/models/operations";

let value: RemovePropertyLeaseRequest = {
  connectionId: "<id>",
  id: "<id>",
};
```

## Fields

| Field                | Type                 | Required             | Description          |
| -------------------- | -------------------- | -------------------- | -------------------- |
| `connectionId`       | *string*             | :heavy_check_mark:   | ID of the connection |
| `id`                 | *string*             | :heavy_check_mark:   | ID of the Lease      |
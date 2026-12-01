# UpdateUnifiedWebhookRequest

## Example Usage

```typescript
import { UpdateUnifiedWebhookRequest } from "@unified-api/typescript-sdk/sdk/models/operations";

let value: UpdateUnifiedWebhookRequest = {
  webhook: {
    connectionId: "<id>",
    event: "updated",
    objectType: "performance_review",
  },
  id: "<id>",
};
```

## Fields

| Field                                                                      | Type                                                                       | Required                                                                   | Description                                                                |
| -------------------------------------------------------------------------- | -------------------------------------------------------------------------- | -------------------------------------------------------------------------- | -------------------------------------------------------------------------- |
| `webhook`                                                                  | [shared.Webhook](../../../sdk/models/shared/webhook.md)                    | :heavy_check_mark:                                                         | A webhook is used to POST new, updated, or deleted records to your server. |
| `id`                                                                       | *string*                                                                   | :heavy_check_mark:                                                         | ID of the Webhook                                                          |
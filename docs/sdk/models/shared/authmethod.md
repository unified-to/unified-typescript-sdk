# AuthMethod

How the call was authenticated

## Example Usage

```typescript
import { AuthMethod } from "@unified-api/typescript-sdk/sdk/models/shared";

let value: AuthMethod = "api_key";

// Open enum: unrecognized values are captured as Unrecognized<string>
```

## Values

```typescript
"session" | "enterprise_managed" | "service_key" | "api_key" | "legacy_api_key" | "mcp_connection_token" | Unrecognized<string>
```
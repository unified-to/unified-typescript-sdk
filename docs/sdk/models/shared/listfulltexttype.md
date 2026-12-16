# ListFulltextType

How deep query and fulltext search with parent_id: children = direct children only (expand is ignored), subtree = every level below, both = direct children unless expand=true

## Example Usage

```typescript
import { ListFulltextType } from "@unified-api/typescript-sdk/sdk/models/shared";

let value: ListFulltextType = "subtree";

// Open enum: unrecognized values are captured as Unrecognized<string>
```

## Values

```typescript
"children" | "subtree" | "both" | Unrecognized<string>
```
# N8N Workflow Validator Guide

## Recommended: `localValidator.ts`

Use `localValidator.ts` for workflow validation across the app.

```typescript
import { validateWithN8n } from '@/lib/n8n/localValidator';

const result = await validateWithN8n(workflowJson, { autofix: true });

if (result.valid) {
  if (result.normalized) {
    useWorkflow(result.normalized);
  }
} else {
  console.error('Invalid workflow:', result.errors);
}
```

### Features

- Uses the full n8n node registry from `nodeRegistry.ts`
- Suggests closest valid node types when an unknown node type is found
- Optional `autofix` pass fills missing workflow names, empty `connections`, node IDs, default positions, and parameters
- Validates required node fields and connection references

## Deprecated Validators

`lightValidator.ts` and `workflowValidator.ts` have been removed. Migrate any remaining imports to `localValidator.ts`:

```typescript
import { validateWithN8n } from '@/lib/n8n/localValidator';

const result = await validateWithN8n(workflow, { autofix: true });
```

## Validation Result Interface

```typescript
interface ValidationResult {
  valid: boolean;
  isValid: boolean;
  errors: string[];
  warnings: string[];
  fixes?: string[];
  autofixed?: boolean;
  normalized?: any;
  normalizedIncluded?: boolean;
}
```

## Common Validation Fixes

| Issue | Autofix Behavior |
|---|---|
| Missing workflow name | Sets `"My Workflow"` |
| Missing connections object | Sets `{}` |
| Invalid node type | Suggests closest match from registry |
| Generic node name (`Node1`, `node2`) | Generates descriptive name from type |
| Missing node ID | Generates unique ID |
| Missing node position | Calculates layout coordinates |
| Missing parameters | Sets `{}` |
| Invalid typeVersion | Defaults to `1` |

## Related Files

- `localValidator.ts` — main validator and autofixer
- `nodeRegistry.ts` — node type registry
- `nodeCategories.generated.ts` — generated category definitions

# API Documentation Template

> Use this template for functions, classes, and modules.

## Summary
Briefly describe what this API does and when to use it.

## Status
- Stability: experimental | stable | deprecated
- Availability: public | internal

## Signature
- Name: `YourApiName`
- Module: `your/module/path`
- Kind: function | class | module

### Parameters
| Name | Type | Required | Default | Description |
|------|------|----------|---------|-------------|
| param1 | string | yes | — | What it is used for |
| param2 | number | no | 0 | Notes |

### Returns
- Type: `YourReturnType`
- Description: What is returned; include shape/schema if complex

### Errors
List expected errors/exceptions with conditions.

- `YourError`: when X happens
- `TimeoutError`: after N ms without response

## Behavior and Notes
- Thread-safety / concurrency notes
- Performance characteristics and complexity
- Side effects, I/O, and external dependencies

## Examples

### Basic usage
```ts
// TypeScript example
import { YourApiName } from 'your/module/path';

const result = YourApiName('value');
console.log(result);
```

```python
# Python example
from your.module.path import your_api_name

result = your_api_name('value')
print(result)
```

### Advanced usage / edge cases
```ts
// Illustrate options, error handling, or composition
```

## Related
- See also: `[OtherApi](/docs/api/README.md)`
- Components using this API: `[SomeComponent](/docs/components/README.md)`

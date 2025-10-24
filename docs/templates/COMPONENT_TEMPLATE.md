# Component Documentation Template

> Use this template for UI components.

## Summary
Describe the purpose of the component and when to use it.

## Status
- Stability: experimental | stable | deprecated
- Availability: public | internal

## Props
| Prop | Type | Required | Default | Description |
|------|------|----------|---------|-------------|
| propA | string | no | '' | Purpose |
| propB | boolean | no | false | Purpose |

## Events / Callbacks
| Event | Payload | Description |
|-------|---------|-------------|
| onChange | `{ value: string }` | Fired when value changes |

## Accessibility
- Keyboard interaction
- ARIA roles/attributes
- Focus management

## Theming/Styling
- CSS variables, tokens, class names, or style props

## Examples

### Basic usage
```tsx
import { ComponentName } from 'your/component/path';

export default function Demo() {
  return <ComponentName propA="hello" />;
}
```

### Controlled vs uncontrolled
```tsx
// Show pattern differences
```

### Error states and edge cases
```tsx
// Show validations and boundaries
```

## Related
- Alternatives and complementary components
- APIs used by this component

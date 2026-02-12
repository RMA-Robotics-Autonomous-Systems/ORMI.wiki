## Renderers API Reference

Custom JSON Forms renderer development.

### RendererDefinition

```typescript
interface RendererDefinition {
  id: string;
  name: string;
  Component: React.ComponentType<RendererProps>;
}

interface RendererProps {
  data: any;
  onChange: (newValue: any) => void;
  uischema: UISchemaElement;
  schema: JSONSchema7;
}
```

See [Renderers](Renderers) documentation.

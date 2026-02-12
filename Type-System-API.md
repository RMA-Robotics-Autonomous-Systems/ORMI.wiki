## Type System API Reference

Message type conversion and validation.

### Type Registry

```typescript
class TypeRegistry {
  static register(type: TypeDefinition): void;
  static get(name: string): TypeDefinition | null;
  static list(): TypeDefinition[];
}

interface TypeDefinition {
  name: string;
  schema: JSONSchema7;
  converter?: TypeConverter;
}
```

### Raw Type Converter

```typescript
class RawTypeConverter {
  static toTyped(raw: any): any;
  static toRaw(typed: any): any;
  static validate(data: any, type: string): boolean;
}
```

See [Type System](Type-System) documentation.

## Dashboard API Reference

Dashboard state management and operations.

### Dashboard Interface

```typescript
interface Dashboard {
  id: string;
  name: string;
  description?: string;
  layout: LayoutModel;
  widgets: WidgetInstance[];
  datasources: DatasourceInstance[];
  created: Date;
  updated: Date;
  userId: string;
}

interface WidgetInstance {
  id: string;
  definitionId: string;
  config: Record<string, any>;
  topic?: string;
  position: LayoutNode;
}

interface DatasourceInstance {
  id: string;
  definitionId: string;
  config: Record<string, any>;
}
```

### Dashboard Operations

See [Dashboard System](Dashboard-System) documentation.

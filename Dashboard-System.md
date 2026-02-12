## Dashboard System

Dashboards are the top-level containers for organizing widgets and managing their layout and state.

### Dashboard Structure

```typescript
interface Dashboard {
  id: string;
  name: string;
  description?: string;
  layout: LayoutModel;      // Flex layout configuration
  widgets: WidgetInstance[];
  datasources: DatasourceInstance[];
  created: Date;
  updated: Date;
}
```

### Dashboard Persistence

Dashboards are saved to the database and can be:
- Created from templates
- Modified through the UI
- Shared with team members
- Versioned and restored

### Dashboard Operations

```typescript
// Create dashboard
const dashboard = await dashboardManager.create({
  name: 'My Dashboard',
  layout: defaultLayout
});

// Load dashboard
const dashboard = await dashboardManager.load(dashboardId);

// Save dashboard
await dashboardManager.save(dashboard);

// Delete dashboard
await dashboardManager.delete(dashboardId);

// List dashboards
const dashboards = await dashboardManager.list();
```

### Layout System

Dashboards use a flex-based layout system for responsive widget arrangement.

See [Dashboard API Reference](Dashboard-API) for detailed documentation.

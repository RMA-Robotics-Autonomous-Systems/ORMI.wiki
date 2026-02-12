## Templates

Templates allow you to save and reuse dashboard configurations.

### What are Templates?

Templates are reusable dashboard snapshots:
- Save current layout as template
- Create dashboards from templates
- Share templates with team
- Version templates
- Lock template widgets for consistency

### Template Structure

```typescript
interface DashboardTemplate {
  id: string;
  name: string;
  description?: string;
  version: string;
  layout: LayoutModel;
  widgets: WidgetDefinition[];
  datasources: DatasourceDefinition[];
  created: Date;
  author: string;
}
```

### Creating a Template

```typescript
// From current dashboard
const template = await templateManager.createFromDashboard(dashboardId, {
  name: 'Robot Monitoring',
  description: 'Monitor robot status in real-time'
});

// Manually
const template = await templateManager.create({
  name: 'Sensor Dashboard',
  layout: customLayout,
  widgets: [widgetDefinition1, widgetDefinition2]
});
```

### Using Templates

```typescript
// List available templates
const templates = await templateManager.list();

// Create dashboard from template
const dashboard = await templateManager.instantiate(templateId, {
  name: 'My Robot Dashboard'
});

// Update template
await templateManager.update(templateId, {
  description: 'Updated description'
});
```

See [Templates API Reference](Templates-API) for complete documentation.

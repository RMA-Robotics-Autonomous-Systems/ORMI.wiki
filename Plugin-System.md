## Plugin System

The foundation of ORMI-CORE extensibility. Plugins use a **hooks and filters** system to inject functionality without modifying core code.

### What are Plugins?

Plugins are TypeScript/JavaScript modules that extend ORMI functionality through:
- **Hooks** — Inject code at specific points in the application lifecycle
- **Filters** — Modify data as it passes through the system
- **Registration** — Register widgets, datasources, and renderers

### Hook Types

Plugins can hook into:

1. **Widget Registration** — Add custom widgets
2. **Datasource Registration** — Add data connectors
3. **Renderer Registration** — Add JSON Forms renderers
4. **Transform Registration** — Add coordinate transformations
5. **Map Visualizers** — Add map visualization capabilities

### Basic Plugin Structure

```typescript
import { Plugin, PluginsHooks } from '@workspace/ormi-plugins';

class MyPlugin extends Plugin {
  constructor() {
    super();
    this.name = "My Plugin";
    
    // Register widgets
    this.addFilter(PluginsHooks.WIDGETS_LIST, {
      id: "my-widgets",
      filter: (widgets) => {
        widgets.push(MyWidgetDefinition());
        return widgets;
      },
    });
    
    // Register datasources
    this.addFilter(PluginsHooks.DATASOURCES_LIST, {
      id: "my-datasources",
      filter: (datasources) => {
        datasources.push(MyDatasourceDefinition());
        return datasources;
      },
    });
  }
}

export default MyPlugin;
```

### Plugin Manager

The **PluginManager** handles:
- Plugin lifecycle (initialization, destruction)
- Hook execution (ordered, with error handling)
- Filter application (data transformation)
- Pub/Sub messaging between plugins

### Available Hooks

See [Plugin API Reference](Plugin-API) for complete hook documentation.

### Next Steps

- [Creating a Plugin](Creating-a-Plugin) — Step-by-step guide
- [Plugin API Reference](Plugin-API) — API documentation

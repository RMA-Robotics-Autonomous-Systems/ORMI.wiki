## Plugin API Reference

Complete API documentation for plugin development.

### Plugin Class

```typescript
class Plugin {
  name: string;
  
  // Add a hook filter
  addFilter(hook: string, config: {
    id: string;
    filter: (data: any) => any;
  }): void;
  
  // Remove a filter
  removeFilter(hook: string, filterId: string): void;
  
  // Emit an action
  doAction(action: string, ...args: any[]): void;
}
```

### Plugin Hooks

#### WIDGETS_LIST
Filter to register custom widgets.

```typescript
this.addFilter(PluginsHooks.WIDGETS_LIST, {
  id: "my-widgets",
  filter: (widgets: WidgetDefinition[]) => {
    widgets.push(myWidgetDefinition);
    return widgets;
  }
});
```

#### DATASOURCES_LIST
Filter to register custom datasources.

```typescript
this.addFilter(PluginsHooks.DATASOURCES_LIST, {
  id: "my-datasources",
  filter: (datasources: DatasourceDefinition[]) => {
    datasources.push(myDatasourceDefinition);
    return datasources;
  }
});
```

#### RENDERERS_LIST
Filter to register custom renderers.

#### TRANSFORMS_LIST
Filter to register coordinate transformations.

#### MAP_VISUALIZERS_LIST
Filter to register map visualization components.

### PluginManager

```typescript
class PluginManager {
  // Get all registered widgets
  getWidgets(): WidgetDefinition[];
  
  // Get all registered datasources
  getDatasources(): DatasourceDefinition[];
  
  // Get all registered renderers
  getRenderers(): RendererDefinition[];
  
  // Load a plugin
  loadPlugin(plugin: Plugin): void;
  
  // Execute hook filters
  async applyFilter(hook: string, data: any): Promise<any>;
}
```

### Plugin Manager Events

```typescript
pluginManager.on('plugin-loaded', (plugin) => {
  console.log('Loaded:', plugin.name);
});

pluginManager.on('filter-applied', (hook, result) => {
  console.log('Applied:', hook);
});
```

### Plugin Lifecycle

1. **Construction** — Create plugin instance
2. **Registration** — Add filters and hooks
3. **Loading** — PluginManager loads plugin
4. **Initialization** — Plugin ready to use
5. **Unloading** — Plugin cleanup

### Error Handling

```typescript
try {
  await pluginManager.applyFilter(hook, data);
} catch (error) {
  console.error('Plugin error:', error);
}
```

### Plugin Composition

Plugins can load other plugins:

```typescript
class CompositePlugin extends Plugin {
  constructor() {
    super();
    this.plugins = [
      new WidgetPlugin(),
      new DatasourcePlugin()
    ];
  }
}
```

See full source in `packages/ormi-plugins/`.

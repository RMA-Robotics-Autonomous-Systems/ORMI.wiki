## Renderers

Renderers are custom JSON Forms components for specialized input controls in widget configuration.

### What are Renderers?

Renderers extend JSON Forms to provide domain-specific UI components:
- Topic selection with validation
- Complex configuration interfaces
- Custom data type editors
- Map pickers
- Color selectors

### Creating a Custom Renderer

```typescript
import { RendererDefinition } from '@workspace/ormi-core';

export const TopicSelectorRenderer: RendererDefinition = {
  id: 'topic-selector',
  name: 'Topic Selector',
  uischema: {
    type: 'Control',
    scope: '#/properties/topic',
    options: {
      renderer: 'topic-selector'
    }
  },
  Component: ({ data, onChange, datasources }) => {
    return (
      <select value={data} onChange={(e) => onChange(e.target.value)}>
        <option>Select topic...</option>
        {/* List available topics from datasources */}
      </select>
    );
  }
};
```

### Registering Renderers

Register renderers in your plugin:

```typescript
this.addFilter(PluginsHooks.RENDERERS_LIST, {
  id: "my-renderers",
  filter: (renderers) => {
    renderers.push(TopicSelectorRenderer);
    return renderers;
  },
});
```

### Using Renderers in Widgets

Specify a renderer in the UI schema:

```typescript
uischema: {
  type: 'VerticalLayout',
  elements: [
    {
      type: 'Control',
      scope: '#/properties/topic',
      options: {
        renderer: 'topic-selector'
      }
    }
  ]
}
```

See [Renderers API Reference](Renderers-API) for complete documentation.

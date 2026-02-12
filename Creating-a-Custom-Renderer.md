## Creating a Custom Renderer

Build specialized input controls for widget configuration.

### Renderer Basics

```typescript
import { RendererDefinition } from '@workspace/ormi-core';
import React from 'react';

function MyCustomRenderer({ data, onChange, schema }) {
  return (
    <input
      value={data || ''}
      onChange={(e) => onChange(e.target.value)}
      placeholder={schema.description}
    />
  );
}

export const MyRendererDefinition: RendererDefinition = {
  id: 'my-renderer',
  name: 'My Custom Renderer',
  Component: MyCustomRenderer
};
```

### Topic Selector Renderer

```typescript
function TopicSelectorRenderer({ data, onChange }) {
  const [topics, setTopics] = React.useState([]);
  
  React.useEffect(() => {
    // Load available topics
    loadTopics().then(setTopics);
  }, []);
  
  return (
    <select 
      value={data || ''} 
      onChange={(e) => onChange(e.target.value)}
    >
      <option>Select topic...</option>
      {topics.map(t => (
        <option key={t} value={t}>{t}</option>
      ))}
    </select>
  );
}
```

### Register Renderer

```typescript
this.addFilter(PluginsHooks.RENDERERS_LIST, {
  id: "my-renderers",
  filter: (renderers) => {
    renderers.push(MyRendererDefinition);
    return renderers;
  }
});
```

### Use in Widget Schema

```typescript
uischema: {
  type: 'Control',
  scope: '#/properties/topic',
  options: {
    renderer: 'my-renderer'
  }
}
```

See [Renderers API](Renderers-API) for complete reference.

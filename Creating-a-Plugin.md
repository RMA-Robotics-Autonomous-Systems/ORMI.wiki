## Creating Your First Plugin

This guide walks you through creating a complete plugin with a widget and datasource.

### Plugin Structure

```
ormi-my-plugin/
├── package.json
├── tsconfig.json
├── eslint.config.js
└── src/
    ├── index.ts               # Plugin class
    ├── widgets/
    │   └── my-widget.tsx
    ├── datasources/
    │   ├── my-datasource.tsx  # Provider component
    │   └── my-datasource.worker.ts
    └── types.ts
```

### Step 1: Create Plugin Package

From the `plugins/` directory:

```bash
mkdir ormi-my-plugin
cd ormi-my-plugin
```

Create `package.json`:

```json
{
  "name": "ormi-my-plugin",
  "version": "1.0.0",
  "main": "./src/index.ts",
  "dependencies": {
    "@workspace/ormi-core": "*",
    "@workspace/ormi-plugins": "*",
    "react": "*"
  }
}
```

### Step 2: Create Plugin Class

Create `src/index.ts`:

```typescript
import { Plugin, PluginsHooks } from '@workspace/ormi-plugins';
import { MyWidgetDefinition } from './widgets/my-widget';
import { MyDatasourceDefinition } from './datasources/my-datasource';

class MyPlugin extends Plugin {
  constructor() {
    super();
    this.name = "My Plugin";

    // Register widget
    this.addFilter(PluginsHooks.WIDGETS_LIST, {
      id: "my-widgets",
      filter: (widgets) => {
        widgets.push(MyWidgetDefinition());
        return widgets;
      },
    });

    // Register datasource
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

### Step 3: Create a Widget

Create `src/widgets/my-widget.tsx`:

```typescript
import React from 'react';
import { WidgetDefinition, WidgetProps } from '@workspace/ormi-core';

function MyWidget({ config, data }: WidgetProps) {
  return (
    <div style={{ padding: '16px' }}>
      <h3>My Widget</h3>
      <p>Data: {JSON.stringify(data)}</p>
    </div>
  );
}

export function MyWidgetDefinition(): WidgetDefinition {
  return {
    id: 'my-widget',
    name: 'My Custom Widget',
    description: 'A simple custom widget',
    schema: {
      type: 'object',
      properties: {
        title: { type: 'string' }
      }
    },
    uischema: {
      type: 'Categorization',
      elements: [
        {
          type: 'Category',
          label: 'Settings',
          elements: [
            { scope: '#/properties/title' }
          ]
        }
      ]
    },
    Component: MyWidget
  };
}
```

### Step 4: Create a Datasource

Create `src/datasources/my-datasource.tsx`:

```typescript
import React, { useEffect } from 'react';
import { DatasourceDefinition, useWorkerDatasource } from '@workspace/ormi-core';

function MyDatasourceProvider({ children, props }: any) {
  const { datasource } = useWorkerDatasource({
    datasourceId: props.id,
    workerScript: new URL('./my-datasource.worker.ts', import.meta.url),
  });

  return <>{children}</>;
}

export const MyDatasourceDefinition: DatasourceDefinition = {
  id: 'my-datasource',
  name: 'My Data Source',
  description: 'Connects to my custom data source',
  schema: {
    type: 'object',
    properties: {
      url: { type: 'string' }
    }
  },
  uischema: {
    type: 'VerticalLayout',
    elements: [
      { scope: '#/properties/url' }
    ]
  },
  Provider: MyDatasourceProvider
};
```

Create `src/datasources/my-datasource.worker.ts`:

```typescript
import { createDatasourceWorker } from '@workspace/ormi-core/datasources/worker';

createDatasourceWorker((ctx) => ({
  async init(settings) {
    console.log('Initializing datasource with:', settings);
  },

  async listTopics() {
    return [
      {
        topic: '/my-topic',
        type: 'my.CustomType',
        size: 0
      }
    ];
  },

  async subscribe(topic) {
    // Simulate data flow
    const interval = setInterval(() => {
      const data = {
        value: Math.random() * 100,
        timestamp: Date.now()
      };
      
      ctx.publish(
        topic.topic,
        JSON.stringify(data),
        Date.now(),
        'base_link'
      );
    }, 1000);

    return () => clearInterval(interval);
  },

  async unsubscribe(topic) {
    // Cleanup handled by subscribe return
  },

  async shutdown() {
    console.log('Shutting down datasource');
  }
}));
```

### Step 5: Register Plugin

Add your plugin to [ormi-plugins.ts](https://github.com/RMA-Robotics-Autonomous-Systems/ORMI/blob/main/apps/web/ormi-plugins.ts):

```typescript
import MyPlugin from 'ormi-my-plugin';

const plugins = [
  // ... existing plugins
  new MyPlugin()
];
```

### Step 6: Test

```bash
bun run dev  # Start dev server
```

Visit `http://localhost:3000` and add your widget to a dashboard.

### Next Steps

- [Widget API Reference](Widget-API) — Learn widget configuration
- [Datasource API Reference](Datasource-API) — Learn datasource patterns
- [Plugin API Reference](Plugin-API) — Learn hooks and filters

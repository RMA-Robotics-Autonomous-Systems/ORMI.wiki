## Templates API Reference

Saved widget/datasource templates. All types and the context are exported from `@workspace/ormi-core/templates`. There is no `TemplateManager` class and no `DashboardTemplate` type.

### Types

```typescript
type TemplateType = "widget" | "datasource";

interface BaseTemplate {
	name: string;
	public: boolean;
	tags: string[];
	yours: boolean;
	type: TemplateType;
}

interface WidgetTemplate extends BaseTemplate {
	type: "widget";
	widget: Widget; // configured widget instance
}

interface DatasourceTemplate extends BaseTemplate {
	type: "datasource";
	datasource: Datasource; // configured datasource instance
}

type Template = WidgetTemplate | DatasourceTemplate;
```

### `useTemplates()`

Returns the templates context. Must be used inside a `TemplatesProvider`.

```typescript
interface TemplatesContext {
	templates: Map<string, Template>;
	addTemplate: (template: Template, key?: string) => void;
	removeTemplate: (id: string) => void;
	updateTemplate: (id: string, updatedTemplate: Template) => void;
	getTemplatesByType: (type: TemplateType) => Map<string, Template>;
	getWidgetTemplates: () => Map<string, WidgetTemplate>;
	getDatasourceTemplates: () => Map<string, DatasourceTemplate>;
}
```

### `TemplatesProvider`

The provider holds the template map and delegates persistence to async callbacks supplied as props. The context mutators above call these and then update the in-memory map.

```typescript
interface TemplatesProviderProps {
	children: React.ReactNode;
	addTemplate: (template: Template) => Promise<string>; // returns new id
	removeTemplate: (template_id: string) => Promise<boolean>;
	updateTemplate: (id: string, template: Template) => Promise<boolean>;
	// plus an initial load of existing templates
}
```

This separation lets the same UI be backed by the server API (`/api/templates`) or by localStorage. See [Templates](Templates) for the conceptual overview.

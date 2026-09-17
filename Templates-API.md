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

### `buildWidgetTemplate(definition, settings)`

Builds the `WidgetTemplate` payload that "Save to templates" hands to
`addTemplate`. Exported from `@workspace/ormi-core/templates`.

```typescript
function buildWidgetTemplate(
	definition: WidgetDefinition,
	settings?: Record<string, unknown>,
): WidgetTemplate;
```

The definition supplies only the template's identity (`id`, `name`); the
configured `settings` supply the widget instance, copied so the template does
not alias live state. When `settings` is omitted the definition's own defaults
are used.

The definition itself is **never written to**. It is the single object the
registry holds for that widget type, so assigning the template author's
settings onto `definition.data` would make them the defaults for every widget
of that type added afterwards, for the rest of the session. Any other code that
builds a template payload must follow the same rule — read the definition, copy
the instance settings, mutate neither.

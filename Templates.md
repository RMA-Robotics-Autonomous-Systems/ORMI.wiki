## Templates

Templates let users save a single configured **widget** or **datasource** and reuse it later. A template is not a whole-dashboard snapshot — it captures one widget instance or one datasource instance, with some metadata.

### Template types

The types are exported from `@workspace/ormi-core/templates`:

```typescript
type TemplateType = "widget" | "datasource";

interface BaseTemplate {
	name: string;
	public: boolean; // shared with everyone vs. private
	tags: string[];
	yours: boolean; // owned by the current user
	type: TemplateType;
}

interface WidgetTemplate extends BaseTemplate {
	type: "widget";
	widget: Widget; // a configured widget instance
}

interface DatasourceTemplate extends BaseTemplate {
	type: "datasource";
	datasource: Datasource; // a configured datasource instance
}

type Template = WidgetTemplate | DatasourceTemplate;
```

`Widget` and `Datasource` here are the runtime **instance** types (see [Widget API](Widget-API) and [Datasource API](Datasource-API)), i.e. a placed widget (`widget_id`, `box_id`, `title`, `settings`) or a configured datasource (`datasource_id`, `title`, `settings`).

### Using templates

Templates are exposed through a React context. `useTemplates()` (from `@workspace/ormi-core/templates`) returns the in-memory map plus mutators and typed selectors:

```typescript
import { useTemplates } from "@workspace/ormi-core/templates";

function TemplatePicker() {
	const { getWidgetTemplates, addTemplate, removeTemplate } = useTemplates();

	const widgetTemplates = getWidgetTemplates(); // Map<string, WidgetTemplate>
	// ...
}
```

### Persistence

`useTemplates()` works only inside a `TemplatesProvider`. The provider is given the persistence callbacks (`addTemplate`, `removeTemplate`, `updateTemplate`, plus an initial load) as props, so the same UI can be backed by different stores. In the web app these callbacks are wired to the templates API (`/api/templates`) via the app's server/data helpers; a localStorage-backed variant also exists for offline use.

See [Templates API Reference](Templates-API) for the full context interface.

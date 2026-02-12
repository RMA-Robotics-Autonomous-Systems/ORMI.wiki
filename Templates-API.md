## Templates API Reference

Dashboard template management.

### Template Interface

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

### Template Manager

```typescript
class TemplateManager {
	async create(
		template: Partial<DashboardTemplate>,
	): Promise<DashboardTemplate>;
	async load(id: string): Promise<DashboardTemplate>;
	async list(): Promise<DashboardTemplate[]>;
	async update(
		id: string,
		updates: Partial<DashboardTemplate>,
	): Promise<void>;
	async delete(id: string): Promise<void>;
	async instantiate(id: string, options: any): Promise<Dashboard>;
	async createFromDashboard(
		dashboardId: string,
		options: any,
	): Promise<DashboardTemplate>;
}
```

See [Templates](Templates) documentation.

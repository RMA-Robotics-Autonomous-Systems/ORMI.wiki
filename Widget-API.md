## Widget API

### WidgetDefinition

```typescript
interface WidgetDefinition<
	TSettings extends Record<string, unknown> = Record<string, unknown>,
> {
	id: string;
	name: string;
	description: string;
	icon?: JSX.Element;
	titleProp?: string;
	schema: JsonSchema;
	uischema: UISchemaElement;
	data: Partial<TSettings>;
	Component: React.FC<TSettings>;
	extensibilityHook?: (
		definition: WidgetDefinition<TSettings>,
		pluginsManager: PluginsManager,
	) => WidgetDefinition<TSettings>;
}
```

### Widget Instance Type

```typescript
interface Widget<
	TSettings extends Record<string, unknown> = Record<string, unknown>,
> {
	widget_id: string;
	box_id: string;
	title: string;
	settings: TSettings;
}
```

### Specialized JSON Forms Elements

```typescript
interface TopicSelectElement extends Omit<ControlElement, "type"> {
	type: "TopicSelect";
	options?: {
		dataRequirements?: {
			/** Webapp types this widget accepts (matched against topic.type). */
			accepts: string[];
			/**
			 * Raw datasource type names this widget accepts (matched directly
			 * against topic.rawType, e.g. "c2_msgs/msg/SwarmLog"). Use for
			 * topics that have no webapp type. A topic is compatible if its
			 * webapp type is in `accepts` OR its raw type is in `acceptsRaw`.
			 */
			acceptsRaw?: string[];
		};
		/** "subscribe" (default) or "publish" — see Topic Routing below. */
		direction?: "subscribe" | "publish";
		/** "primary" (default) or "secondary" — see Topic Routing below. */
		role?: "primary" | "secondary";
	};
}

interface FrameSelectElement extends Omit<ControlElement, "type"> {
	type: "FrameSelect";
	options?: {
		placeholder?: string;
	};
}
```

### Topic Routing

The topics list lets an operator pick a topic and have the dashboard find it a
home: it either appends the topic to a compatible widget already on screen or
creates one. There is exactly one such list —
`TopicsPanel` (`@workspace/ormi-core/dashboard/topic-list`) — rendered both by
the dashboard's topics dialog and by the topics-list widget, so search, sorting,
hover previews and the routing action behave identically wherever an operator
meets a topic. When the decision is forced the `+` acts on click; when it is a
tie the button opens a chooser of widget cards, viewers and controls kept apart
under their own headings. The decision is made by `resolveTopicRoute`
(`packages/ormi-core/src/widgets/topic-routing.ts`) against an index built by
walking every definition's `uischema` for `TopicSelect` elements.

Two fields on `TopicSelect.options` control what a widget offers.

#### `direction`

```typescript
{
	type: "TopicSelect",
	scope: "#/properties/topic",
	options: {
		dataRequirements: { accepts: ["number", "boolean"] },
		direction: "publish",
	},
}
```

**A `TopicSelect` on a topic the widget publishes to must declare
`direction: "publish"`.** `dataRequirements` alone cannot tell a publisher from
a subscriber — a button that writes a number to `/enable` and a gauge that
reads a number from `/battery` declare the same `accepts` — so without the
marker, routing would answer "what displays this lidar topic?" with "a Button
that commands it". A claim naming a publish slot can only be a `"command"`, and
a command is never an automatic decision; a display claim on a publish slot is
dropped with a warning. A publish slot is also never auto-bound: the picker
offers its sole matching topic as a one-click row and the operator picks it.
Otherwise the configuration dialog is unaffected.

#### `role`

```typescript
{
	type: "TopicSelect",
	scope: "#/properties/numericalTopic",
	options: {
		dataRequirements: { accepts: ["number"] },
		role: "secondary",
	},
}
```

Declare `role: "secondary"` on a supporting input — a heatmap's weighting
channel, a local frame's GPS origin, a side-channel profile topic — that is
only meaningful once the widget's primary topic is bound. A claim naming a
secondary slot is dropped with a warning: a supporting input is never what a
topic click meant. Make the slot primary if it really should be one.

#### What auto-routes

Precedence, highest first:

1. A single open widget that **claims** the type with an array-backed slot — the
   topic joins the viewer already on screen. This is context, not inference, so
   it stays; restricting it to claimed widgets is what keeps an open widget from
   becoming a destination its plugin never offered. Several such widgets is a
   real question, so it asks.
2. The sole `"default"` claim for the type, or the one whose `priority` is
   strictly lower than every other default's. Defaults that tie on priority ask:
   two plugins have both said "this is the destination" and nothing has said
   which wins.

There is no third rung. Everything else is *offered* and never chosen:
`"alternative"` claims, `"command"` claims, a slot whose array item schema still
requires a companion topic the operator has not bound, and the declared
`"fallback"` raw viewers. An `ask` lists them in that order — appends, defaults,
alternatives, companion-pending, raw viewers, commands — so a display always
leads and a control is never the first thing under the pointer.

A topic no plugin claims at all returns a `none` decision naming the type.
Every route is undoable from the toast it raises.

#### Array-backed slots

A slot is an append target when it sits inside a `Control` whose scope resolves
to a `type: "array"` schema node and whose `options.detail` carries the item's
elements. Appended items are seeded from the item schema — every `default`,
then the first `enum` value where no default exists, then the topic name for a
`name`/`label`/`title` and a palette colour for a `color`. An item property that
governs whether the entry renders at all (`enabled`, a marker type, a series
type) therefore needs a schema `default` or an `enum`, or the appended entry
will be invisible. A top-level slot names the widget's own `name`/`label`/`title`
after the topic too, but only over a placeholder (absent, blank, the schema
`default`, or the name the previous topic gave it).

### Contract Notes

- Widget `Component` receives resolved settings directly, not a `config` wrapper object.
- `data` is the initial/default settings object and may be partial.
- `extensibilityHook` should return the final definition object.

### Definitions Are Registry-Shared

A `WidgetDefinition` is held once by the registry. Every widget of that type —
every card, every dialog, every tile — resolves the **same object**, so a
consumer that is handed a definition must treat it as read-only.

```typescript
// ❌ Wrong — rewrites the defaults for every widget of this type, session-wide
props.widget.data = props.data;

// ✅ Correct — build the payload from the instance settings, and copy them
const settings = { ...instanceSettings };
```

`extensibilityHook` is the one sanctioned writer: it runs at registry time,
before any instance of the widget exists.

### `WidgetCard` Configuration Dialog

`WidgetCard` renders the JSON Forms configuration dialog for a definition. Two
properties of its contract matter to anything that embeds it:

- **It commits only on valid input.** The confirm button is not a
  `DialogClose`; the dialog stays open while AJV reports errors, and
  `onValidate` fires exactly once, on a valid commit. Cancel, Escape and the
  close button all discard without calling `onValidate`.
- **It resets from props on every open.** The card stays mounted between opens
  on the edit path (the dashboard renders it in the tile header while
  unlocked), so each open re-seeds the form from `data` — an abandoned edit is
  never the starting point of the next one.

| Prop            | Meaning                                                                     |
| --------------- | --------------------------------------------------------------------------- |
| `definition`    | Registry definition; read-only.                                             |
| `data`          | Persisted settings for the edit path; omitted on the add path.              |
| `onValidate`    | Called with `(definition, settings)` on a valid commit only.                |
| `isDialogOpen`  | Present to drive the dialog from the call site; absent means self-managed.  |
| `onDialogClose` | Called whenever the card closes itself, in either mode.                     |

Validation errors are surfaced **at the field**: the shadcn controls render
their own error inline, and the summary toast only names the offending fields.
Only errors that attach to no field (an empty `instancePath` with no
`missingProperty`) are spelled out in the toast. Give every field a `title` in
the schema — it is the name the operator is pointed at.

See [Creating a Widget](Creating-a-Widget) for implementation pattern.

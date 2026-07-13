---
name: tailwind-bem-logic
description: Apply BEM-derived ownership principles to reusable Tailwind CSS components without BEM class naming. Use when creating, refactoring, or reviewing Tailwind-styled components to decide utility ownership, external layout and spacing, semantic variants and states, and the boundaries of root class or slot composition.
---

# Tailwind BEM Logic

Use BEM as an ownership model, not as a class-naming system:

- **Block → component:** Treat each reusable styled component as the owner of its intrinsic appearance and internal styling.
- **Element → no Tailwind-specific construct:** Style internal parts with ordinary utilities inside the owning component. Let the component boundary, not class syntax, define ownership. Keep a part as an implementation detail unless it gains an independent purpose and reusable public API, at which point treat it as its own component/block.
- **Modifier → variation or state:** Model recurring differences through semantic variants, props, native states, ARIA attributes, or data attributes.
- **Mix → contextual root composition:** Let a parent place a component without taking ownership of its internal design.

Apply these rules to reusable styled components. Leave one-off page layout as inline utilities when no reusable abstraction is needed. Preserve the established composition contract of intentionally headless or unstyled primitives.

Blocks and internal parts use the same Tailwind utility syntax; they differ only in ownership and independence.

Do not introduce BEM class names, `@apply`, new helpers, or a BEM file structure solely to satisfy this skill.

## Component ownership

Keep the root's intrinsic appearance and all internal-part styling inside the component. Include borders, backgrounds, padding, typography, internal layout and gaps, and intrinsic or variant-defined sizes.

Keep ownership unchanged when extracting an internal part for readability. Promote it to an independent reusable component only when it has meaning and a useful API outside its owner.

Do not make callers depend on internal DOM structure or target internals with descendant selectors or arbitrary variants such as `[&_svg]:size-5`. Expose a semantic prop, compound part, or slot when customization is intentionally supported. Respect established slot-class APIs, but do not create new internal override surfaces casually.

Allow the owning component to use selectors or arbitrary variants internally when useful; avoid exposing its DOM structure as a caller-facing styling contract.

```tsx
// Prefer: Button owns icon sizing and spacing
<Button icon={PlusIcon}>Add</Button>

// Avoid making every caller reconstruct Button internals
<Button>
  <PlusIcon className="mr-2 size-4 text-gray-500" />
  Add
</Button>
```

## External layout and mixes

Classify utilities by responsibility, not only by utility name.

| Component owns | Parent owns |
| --- | --- |
| Borders, backgrounds, padding, and typography | Margins and sibling spacing |
| Internal layout and gaps | Grid or flex placement, order, growth, and self-alignment |
| Intrinsic or semantic size variants | Available-space constraints such as width, max-width, or flex basis |
| Positioning used to implement its own parts | Context-specific positioning and offsets relative to surrounding layout |

Prefer parent container utilities such as `gap-*` for repeated sibling spacing.

```tsx
<div className="flex gap-2">
  <Button>Cancel</Button>
  <Button>Save</Button>
</div>
```

When placement must be expressed on the child's root, allow a contextual root class as the Tailwind equivalent of a BEM mix.

```tsx
// Fine: the parent owns this Card's grid placement
<Card className="col-span-2 self-start" />

// Avoid: the parent replaces Card's intrinsic design
<Card className="bg-gray-50 p-6 text-sm" />
```

Allow contextual margins or positioning when container layout cannot express the relationship clearly. Do not bake that context into the component's default classes.

Components render themselves; parents arrange them.

## Semantic modifiers

Represent recurring, supported differences through semantic component APIs.

```tsx
// Prefer
<Button size="sm" intent="danger" variant="filled" />

// Avoid encoding a reusable design through utility overrides
<Button className="h-7 bg-red-600 px-2 text-xs" />
```

Name variants after meaning rather than CSS properties or location. Avoid APIs such as `red`, `largePadding`, or `inSidebar` unless they represent genuine, reusable component semantics.

Keep base classes shared and let modifier classes describe only what changes. Use booleans for independent conditions, enumerated values for mutually exclusive choices, and separate axes when values can coexist.

Do not create a new variant for every one-off request. Add one when the difference is recurring, supported, and belongs to the component rather than its current parent.

## State modifiers

Style state from its existing source of truth. Prefer native variants such as `disabled:` and `checked:` when native semantics exist. Use ARIA variants when an ARIA attribute truthfully represents accessibility state, and use `data-*` for library or styling state without a native or ARIA equivalent.

Do not add ARIA attributes only as styling hooks. Do not duplicate state in styling-only props. Simple conditional classes remain acceptable when they are the clearest option and do not create a second source of truth.

Use `group` or `peer` within the owning component when an internal part responds to root or sibling state.

```tsx
<button aria-expanded={open} className="group">
  Details
  <Chevron className="transition-transform group-aria-expanded:rotate-180" />
</button>
```

## Root class composition

Follow the project's existing class-composition pattern, such as constants, `cn`, CVA, or recipes. Do not introduce another abstraction solely for this skill.

Define the contract of a component's `className` or equivalent API:

- Default to contextual root layout and placement, not internal restyling.
- Prefer non-conflicting utilities and forbid caller selectors that reach into internal DOM.
- If visual overrides are intentionally supported, use the project's Tailwind-aware conflict merger and preserve a documented precedence.
- Do not assume a helper named `cn` resolves Tailwind conflicts; it may only concatenate classes.
- Do not rely on class-string order to resolve conflicting utilities.

When useful, organize classes by owned anatomy such as `root`, `icon`, and `label`, then by modifier axes. Keep large conditionals out of JSX when they obscure ownership, but keep simple components simple.

## Workflow

When creating, editing, or reviewing a component:

1. Confirm that it is a reusable styled component and preserve any established headless, slot, or override contract.
2. Identify its root, internal parts, recurring variations, actual states, and parent context.
3. Classify each utility as intrinsic styling, relational layout, modifier delta, state styling, or contextual root composition.
4. Keep intrinsic and internal styling with the component; leave relational geometry with the parent.
5. Expose semantic APIs only for recurring, supported differences that belong to the component.
6. Style state from native, ARIA, or data attributes when appropriate.
7. Verify that callers do not depend on internal DOM structure or accidental utility precedence.
8. Follow existing project patterns and keep simple components simple.

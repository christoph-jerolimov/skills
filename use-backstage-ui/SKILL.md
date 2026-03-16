---
name: use-backstage-ui
description: "Ensures Backstage frontend plugins use @backstage/ui (the new design system built on React Aria and vanilla CSS) instead of @backstage/core-components or Material UI. Use this skill whenever building, modifying, or reviewing Backstage plugin UI code, creating frontend components for a Backstage instance, or when the user mentions Backstage plugins, Backstage UI, or BUI. Also trigger when you see imports from @backstage/core-components or @mui/* in Backstage plugin code — the user wants to migrate away from those."
---

# Use Backstage UI (`@backstage/ui`)

Backstage has a new design system: **`@backstage/ui`** (also called BUI). It replaces `@backstage/core-components`, Material UI (`@material-ui/*`) and MUI (`@mui/*`) for all new frontend plugin development. It's built with React, TypeScript, vanilla CSS, and React Aria for accessibility.

## The Rule

**Never import from `@backstage/core-components`, `@material-ui/*` or `@mui/*` in new plugin code.** Use `@backstage/ui` exclusively.

If you encounter existing code that imports from those legacy packages, flag it to the user and offer to migrate.

### Why this matters

`@backstage/core-components` is built on Material UI v4/v5, which brings a massive dependency tree, complex theming via JSS/Emotion, and components that don't follow Backstage-specific conventions. `@backstage/ui` is purpose-built for Backstage — it's lighter, uses vanilla CSS with design tokens, has built-in accessibility via React Aria, and components automatically adapt to their visual context (the "adaptive design" system).

## Installation

In your plugin package directory:
```bash
yarn add @backstage/ui
```

Global styles are imported **once** at the app root (`packages/app/src/index.tsx`) — plugin developers do NOT import the CSS:
```typescript
import '@backstage/ui/css/styles.css';
```

## Core Import Pattern

```typescript
import { Flex, Button, Text, Card, CardHeader, CardBody } from '@backstage/ui';
```

Everything comes from a single package. No separate `@backstage/ui/layout` or similar — it's all `@backstage/ui`.

## Key Concepts

### Adaptive Design & Surfaces

Components automatically adjust colors, borders, and backgrounds based on their containing surface. Use the `surface` prop on layout components to set the background layer:

- `surface="0"` — Application root (lightest)
- `surface="1"` through `surface="3"` — Progressively deeper nesting
- `surface="auto"` — Automatically increments from parent
- `surface="danger"`, `"warning"`, `"success"` — Status surfaces

You don't need to manually set colors on child components — they adapt automatically.

### Layout System

Use `Box`, `Flex`, `Grid`, and `Card` for all layout. These accept design-token-mapped spacing props (`p`, `m`, `gap`, etc.) with values from 0 to 12. **Do not write raw CSS for spacing or layout.**

Spacing props support responsive breakpoints:
```typescript
<Flex gap={{ initial: '2', md: '4' }}>
  <Box p={{ initial: '2', lg: '4' }}>Content</Box>
</Flex>
```

### Plugin Page Structure

A typical plugin page uses this structure:
```typescript
import { Container, PluginHeader, Flex, Card, CardHeader, CardBody, Text } from '@backstage/ui';

export const MyPluginPage = () => (
  <>
    <PluginHeader
      title="My Plugin"
      tabs={[
        { id: 'overview', label: 'Overview', href: '/my-plugin/overview' },
        { id: 'settings', label: 'Settings', href: '/my-plugin/settings' },
      ]}
    />
    <Container>
      <Flex direction="column" gap="4">
        <Card>
          <CardHeader>Section Title</CardHeader>
          <CardBody>
            <Text>Content goes here</Text>
          </CardBody>
        </Card>
      </Flex>
    </Container>
  </>
);
```

### Icons

Use `@remixicon/react` for icons (this is what BUI uses in its examples):
```typescript
import { RiCloudLine, RiSettingsLine } from '@remixicon/react';
```

### Custom Components

When you need something BUI doesn't provide:
1. Use BUI's CSS variables (design tokens) for styling: `var(--bui-bg-solid)`, `var(--bui-fg-solid)`, `var(--bui-radius-md)`
2. Use React Aria as a foundation for interactive custom components (keyboard nav, focus management, ARIA attributes)
3. Never pull in Material UI or styled-components for the custom bits

### Analytics

For the **new frontend system**: analytics are configured automatically via `@backstage/plugin-app`.

For the **old frontend system**: wrap content with `BUIProvider`:
```typescript
import { BUIProvider } from '@backstage/ui';
import { useAnalytics } from '@backstage/core-plugin-api';

<BUIProvider useAnalytics={useAnalytics}>
  <AppContent />
</BUIProvider>
```

Use `noTrack` prop on individual components to suppress tracking.

## Available Components

### Layout
- **Box** — Lowest-level component with spacing, sizing, display, and surface props
- **Flex** — Flexbox container with gap, alignment, and direction
- **Grid** — CSS grid with `Grid.Root` and `Grid.Item` (columns 1-12 or "auto")
- **Card** — Container with `CardHeader`, `CardBody`, `CardFooter` sections. Supports `onPress` and `href` for interactivity
- **Container** — Page wrapper that centers content and constrains max-width

### Headers & Navigation
- **PluginHeader** — Plugin-level header with icon, title, customActions, and tabs
- **Header** — Secondary header with title, breadcrumbs, tabs, and actions
- **Tabs** / **TabList** / **Tab** / **TabPanel** — Tabbed interface (local state or URL-based via `href`)
- **Link** — Styled anchor with typography variants and colors
- **ButtonLink** — Button-styled link for navigation actions

### Actions
- **Button** — Primary, secondary, tertiary variants with destructive and loading states
- **ButtonIcon** — Icon-only button (always provide `aria-label`)
- **ToggleButton** / **ToggleButtonGroup** — Toggle selection (single or multiple)

### Forms
- **TextField** — Text input with label, description, icon, validation
- **PasswordField** — Password input with visibility toggle
- **SearchField** — Search input with collapsible mode
- **Select** — Dropdown with search support and single/multiple selection
- **Checkbox** — Boolean toggle with label
- **RadioGroup** / **Radio** — Single selection from a list
- **Switch** — On/off toggle

### Data Display
- **Table** — Full-featured table with `useTable` hook for pagination, sorting, filtering, selection, and server-side data. Use `CellText` and `CellProfile` for cell content
- **Text** — Typography with variants (`title-large` through `body-x-small`), weights, and colors
- **Avatar** — User avatar with initials fallback
- **TagGroup** / **Tag** — Tags for labeling/categorizing with optional removal
- **Skeleton** — Loading placeholder

### Feedback & Overlays
- **Alert** — Status messages (info, success, warning, danger) with optional actions
- **Dialog** / **DialogTrigger** — Modal with header, body, footer sections
- **Popover** — Floating panel anchored to trigger
- **Tooltip** / **TooltipTrigger** — Contextual popup on hover/focus
- **Menu** / **MenuTrigger** / **MenuItem** — Dropdown menu with sections, submenus, and autocomplete
- **Accordion** / **AccordionGroup** — Collapsible content panels

### Utilities
- **VisuallyHidden** — Screen-reader-only content
- **useBreakpoint** — Responsive breakpoint detection hook (use sparingly — has performance caveats)

## Migration Cheat Sheet

When you see legacy imports, replace them:

| Legacy (`@backstage/core-components` / `@mui/*`) | BUI (`@backstage/ui`) |
|---|---|
| `<InfoCard>` | `<Card>` + `<CardHeader>` + `<CardBody>` |
| `<Header>` from core-components | `<PluginHeader>` |
| `<Table>` from core-components | `<Table>` with `useTable` hook |
| `<Link>` from core-components | `<Link>` from `@backstage/ui` |
| `<Button>` from `@mui/material` | `<Button>` from `@backstage/ui` |
| `<Typography>` from `@mui/material` | `<Text>` |
| `<Box>` from `@mui/material` | `<Box>` from `@backstage/ui` |
| `<Grid>` from `@mui/material` | `<Grid.Root>` + `<Grid.Item>` |
| `<TextField>` from `@mui/material` | `<TextField>` from `@backstage/ui` |
| `<Select>` from `@mui/material` | `<Select>` from `@backstage/ui` |
| `<Dialog>` from `@mui/material` | `<Dialog>` + `<DialogTrigger>` |
| `<Tabs>` from `@mui/material` | `<Tabs>` + `<TabList>` + `<Tab>` + `<TabPanel>` |
| `<Tooltip>` from `@mui/material` | `<TooltipTrigger>` + `<Tooltip>` |
| `<Checkbox>` from `@mui/material` | `<Checkbox>` from `@backstage/ui` |
| `<Switch>` from `@mui/material` | `<Switch>` from `@backstage/ui` |
| `makeStyles()` / `styled()` / `sx` prop | BUI spacing props + CSS variables |
| `useTheme()` from `@mui/material` | BUI CSS variables (`var(--bui-*)`) |

## Detailed Component Reference

For complete props, subcomponents, and advanced patterns for each component, read `references/components.md`.

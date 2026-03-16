# Backstage UI Component Reference

Complete props and usage patterns for every `@backstage/ui` component (v0.12.0).

## Table of Contents

- [Layout](#layout): Box, Flex, Grid, Card, Container
- [Headers & Navigation](#headers--navigation): PluginHeader, Header, Tabs, Link, ButtonLink
- [Actions](#actions): Button, ButtonIcon, ToggleButton, ToggleButtonGroup
- [Forms](#forms): TextField, PasswordField, SearchField, Select, Checkbox, RadioGroup, Switch
- [Data Display](#data-display): Table, Text, Avatar, TagGroup, Skeleton
- [Feedback & Overlays](#feedback--overlays): Alert, Dialog, Popover, Tooltip, Menu, Accordion
- [Utilities](#utilities): VisuallyHidden, useBreakpoint

---

## Layout

### Box

Lowest-level component with spacing, sizing, and display props.

```tsx
import { Box } from '@backstage/ui';

<Box p="4" surface="1">Content</Box>

// Responsive
<Box p={{ initial: '2', md: '4' }} display={{ initial: 'block', md: 'flex' }}>
  Content
</Box>
```

**Props:**
- `as`: string (default: `div`) — HTML element to render
- `surface`: `0 | 1 | 2 | 3 | danger | warning | success | auto`
- `width`, `minWidth`, `maxWidth`, `height`, `minHeight`, `maxHeight`: CSS values
- `position`: `static | relative | absolute | fixed | sticky`
- `display`: `none | flex | block | inline`
- **Spacing** (values: 0, 0.5, 1, 1.5, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12, auto):
  - Padding: `p`, `px`, `py`, `pt`, `pr`, `pb`, `pl`
  - Margin: `m`, `mx`, `my`, `mt`, `mr`, `mb`, `ml`
- `className`, `style`

All spacing and layout props support responsive objects: `{ initial, xs, sm, md, lg, xl }`.

CSS class: `bui-Box`

---

### Flex

Flexbox container with gap, alignment, and direction.

```tsx
import { Flex } from '@backstage/ui';

<Flex gap="4" align="center" justify="between">
  <div>Item 1</div>
  <div>Item 2</div>
</Flex>
```

**Props:**
- `direction`: `row | column | row-reverse | column-reverse`
- `align`: `start | center | end | baseline | stretch`
- `justify`: `start | center | end | between`
- `gap`: spacing value (default: `4`)
- `surface`: same as Box
- All spacing props from Box
- `className`, `style`

CSS class: `bui-Flex`

---

### Grid

CSS grid with columns, gap, and item spanning.

```tsx
import { Grid } from '@backstage/ui';

<Grid.Root columns="3" gap="4">
  <Grid.Item colSpan="2">Wide item</Grid.Item>
  <div>Normal item</div>
</Grid.Root>

// Responsive
<Grid.Root columns={{ initial: '1', md: '3' }} gap="4">
  <Grid.Item colSpan={{ initial: '1', md: '2' }}>Content</Grid.Item>
</Grid.Root>
```

**Grid.Root props:**
- `columns`: `1-12 | "auto"` (default: `"auto"`)
- `gap`: spacing value (default: `4`)
- `surface`, all spacing props, `className`, `style`

**Grid.Item props:**
- `colSpan`: `1-12 | "auto"`
- `colStart`, `colEnd`: column position
- `rowSpan`: row span
- `surface`, `className`, `style`

CSS class: `bui-Grid`

---

### Card

Container with header, body, and footer sections.

```tsx
import { Card, CardHeader, CardBody, CardFooter } from '@backstage/ui';

<Card>
  <CardHeader>Title</CardHeader>
  <CardBody>Content</CardBody>
  <CardFooter>
    <Button variant="secondary">Cancel</Button>
    <Button>Save</Button>
  </CardFooter>
</Card>

// Interactive card (as button)
<Card onPress={() => navigate('/details')} label="View details">
  <CardBody>Click anywhere</CardBody>
</Card>

// Interactive card (as link)
<Card href="/details" label="View details">
  <CardBody>Click anywhere</CardBody>
</Card>
```

**Card props:**
- `onPress`: `() => void` — makes card interactive (requires `label`)
- `href`: string — makes card a link (mutually exclusive with `onPress`)
- `label`: string — accessible label (required when interactive)
- `className`, `style`

CardHeader, CardBody, CardFooter accept: `children`, `className`, `style`.

CardHeader stays fixed at top, CardBody scrolls, CardFooter stays fixed at bottom.

CSS classes: `bui-Card`, `bui-CardTrigger`

---

### Container

Page wrapper that centers content and constrains max-width.

```tsx
import { Container } from '@backstage/ui';

<Container>
  {/* Plugin content */}
</Container>

// With responsive vertical spacing
<Container py={{ initial: '4', md: '8' }}>
  Content
</Container>
```

**Props:**
- Vertical spacing only: `my`, `mt`, `mb`, `py`, `pt`, `pb`
- `className`, `style`

Use once per page to wrap main content area.

CSS class: `bui-Container`

---

## Headers & Navigation

### PluginHeader

Top-level plugin header with icon, title, actions, and tabs.

```tsx
import { PluginHeader } from '@backstage/ui';

<PluginHeader
  title="My Plugin"
  titleLink="/"
  icon={<RiSettingsLine />}
  customActions={
    <>
      <ButtonIcon variant="tertiary" icon={<RiRefreshLine />} aria-label="Refresh" />
      <Button variant="secondary">Settings</Button>
    </>
  }
  tabs={[
    { id: 'overview', label: 'Overview', href: '/overview' },
    { id: 'settings', label: 'Settings', href: '/settings' },
  ]}
/>
```

**Props:**
- `icon`: ReactNode
- `title`: string
- `titleLink`: string
- `customActions`: ReactNode
- `tabs`: `Array<{ id: string; label: string; href: string; matchStrategy?: 'exact' | 'prefix' }>`
- `onTabSelectionChange`: `(key: Key) => void`
- `className`

CSS classes: `bui-PluginHeader`, `bui-PluginHeaderToolbar`, etc.

---

### Header

Secondary header with title, breadcrumbs, tabs, and actions.

```tsx
import { Header } from '@backstage/ui';

<Header
  title="Page Title"
  breadcrumbs={[
    { label: 'Home', href: '/' },
    { label: 'Section', href: '/section' },
  ]}
  tabs={[
    { id: 'overview', label: 'Overview', href: '/overview' },
  ]}
  customActions={<Button>Action</Button>}
/>
```

**Props:**
- `title`: string
- `breadcrumbs`: `Array<{ label: string; href: string }>`
- `tabs`: same as PluginHeader
- `customActions`: ReactNode
- `className`

CSS classes: `bui-Header`, `bui-HeaderContent`, etc.

---

### Tabs

Tabbed interface supporting local state and URL-based navigation.

```tsx
import { Tabs, TabList, Tab, TabPanel } from '@backstage/ui';

// Local state
<Tabs defaultSelectedKey="tab1">
  <TabList>
    <Tab id="tab1">First</Tab>
    <Tab id="tab2">Second</Tab>
  </TabList>
  <TabPanel id="tab1">Content 1</TabPanel>
  <TabPanel id="tab2">Content 2</TabPanel>
</Tabs>

// URL-based
<Tabs>
  <TabList>
    <Tab id="overview" href="/overview">Overview</Tab>
    <Tab id="details" href="/details" matchStrategy="prefix">Details</Tab>
  </TabList>
</Tabs>
```

**Tabs props:**
- `orientation`: `"horizontal" | "vertical"`
- `selectedKey`: string (controlled)
- `defaultSelectedKey`: string
- `onSelectionChange`: `(key: Key) => void`
- `isDisabled`: boolean
- `disabledKeys`: `Iterable<Key>`

**Tab props:**
- `id`: string (required)
- `href`: string — enables URL-based selection
- `matchStrategy`: `"exact" | "prefix"`
- `isDisabled`, `noTrack`, `className`

**TabPanel props:** `id` (required), `children`, `className`

Inherits React Aria Tabs props.

CSS class: `bui-Tabs`

---

### Link

Styled anchor with typography variants and colors.

```tsx
import { Link } from '@backstage/ui';

<Link href="/path">Internal link</Link>
<Link href="https://example.com" target="_blank" standalone>External</Link>
```

**Props:**
- `href`: string
- `target`: `_self | _blank | _parent | _top`
- `variant`: `title-large | title-medium | title-small | title-x-small | body-large | body-medium | body-small | body-x-small` (default: `body-medium`)
- `weight`: `regular | bold`
- `color`: `primary | secondary | danger | warning | success | info`
- `truncate`: boolean
- `standalone`: boolean — removes underline (shows on hover)
- `noTrack`: boolean
- `title`, `className`, `style`

CSS class: `bui-Link`

---

### ButtonLink

Button-styled link for navigation actions.

```tsx
import { ButtonLink } from '@backstage/ui';

<ButtonLink href="/create" iconStart={<RiAddLine />}>Create New</ButtonLink>
<ButtonLink href="https://docs.example.com" target="_blank" variant="secondary">Docs</ButtonLink>
```

**Props:**
- `variant`: `primary | secondary | tertiary`
- `size`: `small | medium`
- `iconStart`, `iconEnd`: ReactElement
- `isDisabled`: boolean
- `href`: string
- `target`: `_self | _blank | _parent | _top`
- `noTrack`, `onSurface`, `className`, `style`

CSS classes: `bui-ButtonLink`, `bui-ButtonLinkContent`

---

## Actions

### Button

Button with primary, secondary, tertiary variants.

```tsx
import { Button } from '@backstage/ui';

<Button>Primary</Button>
<Button variant="secondary">Secondary</Button>
<Button variant="tertiary">Tertiary</Button>
<Button destructive>Delete</Button>
<Button loading>Saving...</Button>
<Button iconStart={<RiAddLine />}>Add Item</Button>
```

**Props:**
- `variant`: `primary | secondary | tertiary` (default: `primary`)
- `destructive`: boolean
- `size`: `small | medium` (default: `small`)
- `iconStart`, `iconEnd`: ReactElement
- `isDisabled`: boolean
- `loading`: boolean — shows spinner
- `type`: `button | submit | reset` (default: `button`)
- `onSurface`: surface value
- `className`, `style`

Inherits React Aria Button props.

CSS classes: `bui-Button`, `bui-ButtonContent`, `bui-ButtonSpinner`

---

### ButtonIcon

Icon-only button. Always provide `aria-label`.

```tsx
import { ButtonIcon } from '@backstage/ui';

<ButtonIcon icon={<RiCloseLine />} aria-label="Close" variant="tertiary" />
<ButtonIcon icon={<RiDeleteBinLine />} aria-label="Delete" variant="secondary" loading />
```

**Props:**
- `variant`: `primary | secondary | tertiary`
- `size`: `small | medium`
- `icon`: ReactElement (required)
- `isDisabled`, `loading`: boolean
- `type`: `button | submit | reset`
- `onSurface`, `className`, `style`

CSS classes: `bui-ButtonIcon`, `bui-ButtonIconContent`, `bui-ButtonIconSpinner`

---

### ToggleButton

Toggle between selected/unselected states.

```tsx
import { ToggleButton } from '@backstage/ui';

<ToggleButton isSelected={isSelected} onChange={setIsSelected}>
  Favorite
</ToggleButton>

<ToggleButton isSelected={isSelected} onChange={setIsSelected} iconStart={<RiStarLine />}>
  Star
</ToggleButton>
```

**Props:**
- `isSelected`: boolean (controlled)
- `defaultSelected`: boolean
- `onChange`: `(isSelected: boolean) => void`
- `size`: `small | medium`
- `iconStart`, `iconEnd`: ReactElement
- `isDisabled`: boolean
- `onSurface`, `className`

CSS classes: `bui-ToggleButton`, `bui-ToggleButtonContent`

---

### ToggleButtonGroup

Container for toggle buttons with single or multiple selection.

```tsx
import { ToggleButtonGroup, ToggleButton } from '@backstage/ui';

<ToggleButtonGroup selectionMode="single" defaultSelectedKeys={['list']}>
  <ToggleButton id="list" iconStart={<RiListCheck />}>List</ToggleButton>
  <ToggleButton id="grid" iconStart={<RiGridLine />}>Grid</ToggleButton>
</ToggleButtonGroup>
```

**Props:**
- `selectionMode`: `"single" | "multiple"` (required)
- `selectedKeys` / `defaultSelectedKeys`: `Iterable<Key>`
- `onSelectionChange`: `(keys: Selection) => void`
- `orientation`: `"horizontal" | "vertical"`
- `disallowEmptySelection`: boolean
- `isDisabled`: boolean
- `disabledKeys`: `Iterable<Key>`
- `className`

CSS class: `bui-ToggleButtonGroup`

---

## Forms

### TextField

Text input with label, description, icon, and validation.

```tsx
import { TextField } from '@backstage/ui';

<TextField label="Name" name="name" placeholder="Enter name" />
<TextField label="URL" name="url" type="url" description="Must start with https://" isRequired />
<TextField label="Email" type="email" icon={<RiMailLine />} size="medium" />
```

**Props:**
- `size`: `small | medium` (default: `small`)
- `label`, `secondaryLabel`, `description`: string
- `icon`: ReactNode
- `type`: `text | email | tel | url` (use SearchField for search, PasswordField for passwords)
- `placeholder`, `name`: string
- `isRequired`, `isDisabled`, `isReadOnly`, `isInvalid`: boolean
- `value` / `defaultValue`: string
- `onChange`: `(value: string) => void`
- `className`, `style`

Inherits React Aria TextField props.

CSS classes: `bui-TextField`, `bui-InputWrapper`, `bui-Input`, `bui-InputIcon`

---

### PasswordField

Password input with visibility toggle.

```tsx
import { PasswordField } from '@backstage/ui';

<PasswordField label="Password" name="password" isRequired />
<PasswordField label="Password" icon={<RiLockLine />} description="Min 8 characters" />
```

**Props:** Same as TextField (minus `type`). Inherits React Aria TextField props.

CSS classes: `bui-PasswordField`, `bui-PasswordFieldInput`, etc.

---

### SearchField

Search input with collapsible mode.

```tsx
import { SearchField } from '@backstage/ui';

<SearchField aria-label="Search" placeholder="Search items..." />
<SearchField aria-label="Search" startCollapsed size="small" />
<SearchField label="Search" description="Filter results" onChange={handleSearch} />
```

**Props:**
- `size`: `small | medium`
- `label`, `secondaryLabel`, `description`: string
- `placeholder`: string (default: `"Search"`)
- `icon`: `ReactNode | false` (false hides default icon)
- `startCollapsed`: boolean — starts collapsed, expands on focus
- `name`, `value`, `defaultValue`, `onChange`
- `isDisabled`, `isReadOnly`, `isRequired`, `isInvalid`: boolean
- `className`

Inherits React Aria SearchField props.

CSS classes: `bui-SearchField`, `bui-SearchFieldInput`, etc.

---

### Select

Dropdown with search support and single/multiple selection.

```tsx
import { Select } from '@backstage/ui';

<Select
  label="Language"
  name="language"
  options={[
    { value: 'ts', label: 'TypeScript' },
    { value: 'go', label: 'Go' },
    { value: 'py', label: 'Python' },
  ]}
/>

// Searchable multi-select
<Select
  label="Tags"
  selectionMode="multiple"
  searchable
  searchPlaceholder="Search tags..."
  options={tags}
/>
```

**Props:**
- `options`: `Array<{ value: string; label: string; disabled?: boolean }>`
- `selectionMode`: `"single" | "multiple"` (default: `"single"`)
- `value` / `defaultValue`: `string | string[]`
- `label`, `placeholder` (default: `"Select an option"`), `name`: string
- `searchable`: boolean — enables filtering
- `searchPlaceholder`: string (default: `"Search..."`)
- `isDisabled`: boolean
- `disabledKeys`: `Iterable<Key>`
- `size`: `small | medium` (responsive supported)
- `icon`: ReactNode
- `onSelectionChange`, `isOpen`, `defaultOpen`, `onOpenChange`
- `isRequired`, `isInvalid`
- `className`, `style`

CSS classes: `bui-Select`, `bui-SelectPopover`

---

### Checkbox

```tsx
import { Checkbox } from '@backstage/ui';

<Checkbox>Accept terms and conditions</Checkbox>
<Checkbox isSelected={checked} onChange={setChecked}>Subscribe</Checkbox>
<Checkbox isIndeterminate>Select all</Checkbox>
```

**Props:**
- `isSelected` / `defaultSelected`: boolean
- `onChange`: `(isSelected: boolean) => void`
- `isDisabled`, `isRequired`, `isIndeterminate`: boolean
- `name`, `value`: string
- `className`, `style`

Inherits React Aria Checkbox props.

CSS classes: `bui-Checkbox`, `bui-CheckboxIndicator`

---

### RadioGroup / Radio

```tsx
import { RadioGroup, Radio } from '@backstage/ui';

<RadioGroup label="Environment" name="env">
  <Radio value="dev">Development</Radio>
  <Radio value="staging">Staging</Radio>
  <Radio value="prod">Production</Radio>
</RadioGroup>

// Horizontal
<RadioGroup label="Size" orientation="horizontal">
  <Radio value="s">Small</Radio>
  <Radio value="m">Medium</Radio>
  <Radio value="l">Large</Radio>
</RadioGroup>
```

**RadioGroup props:**
- `label`, `secondaryLabel`, `description`: string
- `orientation`: `"horizontal" | "vertical"` (default: `"vertical"`)
- `value` / `defaultValue`: string
- `onChange`: `(value: string) => void`
- `name`: string
- `isDisabled`, `isReadOnly`, `isRequired`, `isInvalid`: boolean
- `className`

**Radio props:** `value` (required), `isDisabled`, `children`, `className`

CSS classes: `bui-RadioGroup`, `bui-RadioGroupContent`

---

### Switch

```tsx
import { Switch } from '@backstage/ui';

<Switch label="Enable notifications" />
<Switch label="Dark mode" isSelected={darkMode} onChange={setDarkMode} />
```

**Props:**
- `label`: string
- `isSelected` / `defaultSelected`: boolean
- `onChange`: `(isSelected: boolean) => void`
- `isDisabled`, `isReadOnly`: boolean
- `name`, `value`: string
- `autoFocus`: boolean
- `className`, `style`

Inherits React Aria Switch props.

CSS classes: `bui-Switch`, `bui-SwitchIndicator`

---

## Data Display

### Table

Full-featured table with the `useTable` hook for data fetching, pagination, sorting, filtering, and selection.

```tsx
import { Table, useTable, CellText } from '@backstage/ui';

// Client-side data
const { tableProps } = useTable({
  mode: 'complete',
  data: items,
  columnConfig: [
    {
      id: 'name',
      label: 'Name',
      isSortable: true,
      isRowHeader: true,
      cell: (item) => <CellText title={item.name} description={item.description} />,
    },
    {
      id: 'status',
      label: 'Status',
      cell: (item) => <CellText title={item.status} />,
    },
  ],
  pagination: { pageSize: 20 },
  sortFn: (data, sort) => {
    // custom sort logic
    return [...data].sort(/* ... */);
  },
  searchFn: (data, query) => data.filter(item =>
    item.name.toLowerCase().includes(query.toLowerCase())
  ),
});

return <Table {...tableProps} />;
```

**useTable modes:**
- `complete` — Client-side data
- `offset` — Offset/limit pagination APIs
- `cursor` — Cursor-based pagination

**Server-side (offset):**
```tsx
const { tableProps, reload, search } = useTable({
  mode: 'offset',
  columnConfig: [...],
  getData: async ({ offset, pageSize, sort, search, filter, signal }) => {
    const res = await fetch(`/api/items?offset=${offset}&limit=${pageSize}`);
    const data = await res.json();
    return { data: data.items, totalCount: data.total };
  },
  pagination: { pageSize: 20 },
});
```

**ColumnConfig:**
- `id`: string — unique identifier
- `label`: string — header text
- `cell`: `(item) => ReactNode` — cell renderer
- `header`: `() => ReactNode` — custom header
- `isSortable`: boolean
- `isHidden`: boolean
- `isRowHeader`: boolean — accessibility marker
- `width`, `defaultWidth`, `minWidth`, `maxWidth`

**Cell components:**
- `CellText`: `{ title, description?, color?, leadingIcon?, href? }`
- `CellProfile`: `{ name, src?, description?, href?, color? }`

**Selection:**
```tsx
const { tableProps } = useTable({
  // ...
  selection: {
    mode: 'multiple', // or 'single'
    behavior: 'toggle', // or 'replace'
    onSelectionChange: (keys) => { /* ... */ },
  },
});
```

**Row actions:**
```tsx
rowConfig: {
  getHref: (item) => `/items/${item.id}`,
  // or
  onClick: (item) => openPanel(item),
  getIsDisabled: (item) => item.archived,
}
```

**Custom table primitives** for full customization: `TableRoot`, `TableHeader`, `TableBody`, `Column`, `Row`, `Cell`.

CSS class: `bui-Table`

---

### Text

Typography component with variants, weights, and colors.

```tsx
import { Text } from '@backstage/ui';

<Text variant="title-large" as="h1">Page Title</Text>
<Text variant="body-medium">Body content</Text>
<Text color="secondary" variant="body-small">Subtitle</Text>
<Text color="danger" weight="bold">Error message</Text>
<Text truncate style={{ display: 'block', maxWidth: 200 }}>Long text that will be truncated...</Text>
```

**Props:**
- `variant`: `title-large | title-medium | title-small | title-x-small | body-large | body-medium | body-small | body-x-small` (default: `body-medium`)
- `weight`: `regular | bold` (default: `regular`)
- `color`: `primary | secondary | danger | warning | success`
- `as`: `h1-h6 | p | span | label | div | strong | em | small | legend` (default: `span`)
- `truncate`: boolean — requires `display: block`
- `className`, `style`

CSS class: `bui-Text`

---

### Avatar

User avatar with initials fallback.

```tsx
import { Avatar } from '@backstage/ui';

<Avatar src="https://example.com/photo.jpg" name="Jane Doe" />
<Avatar name="Jane Doe" size="large" /> {/* Shows "JD" initials */}
<Avatar name="Jane Doe" size="x-small" /> {/* Shows "J" initial */}
```

**Props:**
- `src`: string — image URL (empty string shows initials)
- `name`: string (required) — for initials and accessibility
- `size`: `x-small | small | medium | large | x-large` (default: `medium`)
- `purpose`: `informative | decoration` (default: `informative`)
- `className`, `style`

Sizes: x-small (20px, 1 initial), small (24px, 1), medium (32px, 2), large (40px, 2), x-large (48px, 2)

CSS classes: `bui-AvatarRoot`, `bui-AvatarImage`, `bui-AvatarFallback`

---

### TagGroup / Tag

Tags for labeling, categorizing, or filtering.

```tsx
import { TagGroup, Tag } from '@backstage/ui';

<TagGroup>
  <Tag>Frontend</Tag>
  <Tag>Backend</Tag>
  <Tag>Platform</Tag>
</TagGroup>

// With icons and links
<TagGroup>
  <Tag icon={<RiBugLine />} href="/bugs">Bug</Tag>
  <Tag icon={<RiStarLine />} href="/features">Feature</Tag>
</TagGroup>

// Removable
<TagGroup items={list.items} onRemove={keys => list.remove(...keys)}>
  {item => <Tag>{item.name}</Tag>}
</TagGroup>
```

**TagGroup props:**
- `items`: `Iterable<T>`
- `selectionMode`: `none | single | multiple`
- `selectedKeys` / `defaultSelectedKeys`, `disabledKeys`
- `onRemove`: `(keys: Set<Key>) => void`
- `onSelectionChange`: `(keys: Selection) => void`
- `renderEmptyState`: `() => ReactNode`
- `className`

**Tag props:**
- `id`: string
- `href`: string
- `icon`: ReactNode
- `size`: `small | medium` (default: `small`)
- `isDisabled`, `noTrack`: boolean
- `textValue`: string
- `className`

CSS classes: `bui-TagGroup`, `bui-TagList`

---

### Skeleton

Loading placeholder.

```tsx
import { Skeleton } from '@backstage/ui';

<Skeleton width={200} height={24} />
<Skeleton rounded width={48} height={48} /> {/* Circular */}

// Loading card pattern
<Card>
  <CardBody>
    <Flex gap="4">
      <Skeleton rounded width={48} height={48} />
      <Flex direction="column" gap="2">
        <Skeleton width={200} height={16} />
        <Skeleton width={150} height={12} />
      </Flex>
    </Flex>
  </CardBody>
</Card>
```

**Props:**
- `width`: number | string (default: 80)
- `height`: number | string (default: 24)
- `rounded`: boolean — fully rounded corners (circular)
- `className`, `style`

CSS class: `bui-Skeleton`

---

## Feedback & Overlays

### Alert

Status messages with optional actions.

```tsx
import { Alert } from '@backstage/ui';

<Alert status="info" title="Deployment queued" />
<Alert status="success" icon title="Build passed" description="All 42 tests passed." />
<Alert status="danger" icon title="Pipeline failed"
  customActions={<Button size="small" variant="tertiary">Retry</Button>}
/>
<Alert status="warning" loading title="Processing..." />
```

**Props:**
- `status`: `info | success | warning | danger` (default: `info`)
- `icon`: `boolean | ReactElement` — show status icon or custom
- `loading`: boolean — spinner instead of icon
- `title`: ReactNode
- `description`: ReactNode
- `customActions`: ReactNode
- Margin spacing: `m, mx, my, mt, mb, ml, mr`
- `className`, `style`

CSS classes: `bui-Alert`, `bui-AlertTitle`, `bui-AlertDescription`, etc.

---

### Dialog

Modal with header, body, and footer.

```tsx
import { DialogTrigger, Dialog, DialogHeader, DialogBody, DialogFooter, Button } from '@backstage/ui';

<DialogTrigger>
  <Button>Open</Button>
  <Dialog width={500}>
    <DialogHeader>Confirm Action</DialogHeader>
    <DialogBody>Are you sure you want to proceed?</DialogBody>
    <DialogFooter>
      <Button variant="secondary" slot="close">Cancel</Button>
      <Button onPress={handleConfirm}>Confirm</Button>
    </DialogFooter>
  </Dialog>
</DialogTrigger>

// Controlled
const [isOpen, setIsOpen] = useState(false);
<Dialog isOpen={isOpen} onOpenChange={setIsOpen} width={600}>
  {/* ... */}
</Dialog>
```

**DialogTrigger props:** `isOpen`, `defaultOpen`, `onOpenChange`, `children`

**Dialog props:**
- `width`: number | string (default: 400)
- `height`: number | string (default: auto)
- `isOpen`, `defaultOpen`, `onOpenChange`
- `className`, `style`

Use `slot="close"` on buttons to auto-close the dialog.

Inherits React Aria Modal props.

CSS classes: `bui-DialogOverlay`, `bui-Dialog`, `bui-DialogContent`

---

### Popover

Floating panel anchored to a trigger.

```tsx
import { DialogTrigger, Popover, Button, Text } from '@backstage/ui';

<DialogTrigger>
  <Button>Info</Button>
  <Popover placement="bottom" offset={8}>
    <Text>Additional details here</Text>
  </Popover>
</DialogTrigger>
```

**Props:**
- `placement`: `top | right | bottom | left`
- `offset`: number (default: 8)
- `containerPadding`: number (default: 12)
- `hideArrow`: boolean
- `className`

Inherits React Aria Popover props.

CSS classes: `bui-Popover`, `bui-PopoverArrow`, `bui-PopoverContent`

---

### Tooltip

Contextual popup on hover or focus.

```tsx
import { TooltipTrigger, Tooltip, ButtonIcon } from '@backstage/ui';

<TooltipTrigger>
  <ButtonIcon icon={<RiInfoLine />} aria-label="Info" variant="tertiary" />
  <Tooltip>More information about this feature</Tooltip>
</TooltipTrigger>
```

**TooltipTrigger props:**
- `delay`: number (default: 600) — ms before appearing
- `closeDelay`: number
- `trigger`: set to `"focus"` for focus-only
- `isOpen`, `defaultOpen`, `isDisabled`

**Tooltip props:**
- `placement`: `top | bottom | left | right` + alignment variants (default: `top`)
- `offset`: number (default: 4)
- `containerPadding`: number (default: 12)
- `className`, `style`

CSS classes: `bui-Tooltip`, `bui-TooltipContent`, `bui-TooltipArrow`

---

### Menu

Dropdown menu with actions, submenus, sections, and keyboard navigation.

```tsx
import { MenuTrigger, Menu, MenuItem, MenuSection, MenuSeparator, ButtonIcon } from '@backstage/ui';

<MenuTrigger>
  <ButtonIcon icon={<RiMore2Line />} aria-label="Actions" variant="tertiary" />
  <Menu placement="bottom end">
    <MenuSection title="Actions">
      <MenuItem iconStart={<RiEditLine />} onAction={handleEdit}>Edit</MenuItem>
      <MenuItem iconStart={<RiFileCopyLine />} onAction={handleDuplicate}>Duplicate</MenuItem>
    </MenuSection>
    <MenuSeparator />
    <MenuItem color="danger" iconStart={<RiDeleteBinLine />} onAction={handleDelete}>Delete</MenuItem>
  </Menu>
</MenuTrigger>
```

**MenuTrigger props:** `isOpen`, `defaultOpen`, `onOpenChange`

**Menu props:**
- `placement`: various positions (e.g. `"bottom end"`, `"top start"`)
- `selectionMode`: `none | single | multiple`
- `selectedKeys` / `defaultSelectedKeys`
- `onAction`, `onSelectionChange`
- `disabledKeys`
- `virtualized`: boolean — for large lists
- `maxWidth`, `maxHeight`
- `className`

**MenuItem props:**
- `iconStart`: ReactNode
- `color`: `primary | danger`
- `href`: string — for navigation
- `isDisabled`: boolean
- `textValue`: string — for typeahead
- `onAction`: `() => void`
- `id`, `className`

**Additional components:**
- `SubmenuTrigger` — nest with `delay` prop (default: 200ms)
- `MenuListBox` — selection with checkmarks
- `MenuAutocomplete` — search input to filter
- `MenuSection` — group with `title` prop
- `MenuSeparator` — horizontal divider

CSS classes: `bui-MenuPopover`, `bui-MenuInner`, `bui-MenuContent`

---

### Accordion

Collapsible content panels.

```tsx
import { Accordion, AccordionTrigger, AccordionPanel, AccordionGroup } from '@backstage/ui';

// Single
<Accordion>
  <AccordionTrigger title="Details" subtitle="Click to expand" />
  <AccordionPanel>Content here</AccordionPanel>
</Accordion>

// Group (only one open at a time)
<AccordionGroup>
  <Accordion>
    <AccordionTrigger title="Section 1" />
    <AccordionPanel>Content 1</AccordionPanel>
  </Accordion>
  <Accordion>
    <AccordionTrigger title="Section 2" />
    <AccordionPanel>Content 2</AccordionPanel>
  </Accordion>
</AccordionGroup>

// Allow multiple open
<AccordionGroup allowsMultiple>
  {/* ... */}
</AccordionGroup>
```

**Accordion props:**
- `defaultExpanded`: boolean
- `isExpanded`: boolean (controlled)
- `onExpandedChange`: `(isExpanded: boolean) => void`
- `children`: ReactNode or `(({ isExpanded }) => ReactNode)`
- `className`, `style`

**AccordionTrigger props:**
- `level`: 1-6 (default: 3) — heading level
- `title`, `subtitle`: string
- `children`: ReactNode (custom trigger content)
- `className`, `style`

**AccordionGroup props:**
- `allowsMultiple`: boolean (default: false)
- `className`, `style`

CSS class: `bui-Accordion`

---

## Utilities

### VisuallyHidden

Hides content visually while keeping it accessible to screen readers.

```tsx
import { VisuallyHidden } from '@backstage/ui';

<VisuallyHidden>
  <Text as="h2">Navigation section</Text>
</VisuallyHidden>
```

**Props:** `children`, `className`, `style`

CSS class: `bui-VisuallyHidden`

---

### useBreakpoint

Responsive breakpoint detection hook. **Use sparingly — has performance caveats.** Prefer responsive props on components instead.

```tsx
import { useBreakpoint } from '@backstage/ui';

const { breakpoint, up, down } = useBreakpoint();

// Breakpoints:
// initial: < 640px
// xs: >= 640px
// sm: >= 768px
// md: >= 1024px
// lg: >= 1280px
// xl: >= 1536px

if (up('md')) { /* medium or larger */ }
if (down('sm')) { /* small or smaller */ }
```

Returns: `{ breakpoint: string, up: (bp) => boolean, down: (bp) => boolean }`

# Admin Design System

> **For agents:** Follow this document exactly when building or modifying admin pages. All patterns, classes, and components listed here reflect the actual codebase. Do not invent new patterns — reuse what's here.

---

## 1. Layout Structure

Every admin page lives inside the `(dashboard)` route group which provides the sidebar + header shell automatically. You only write the **page content**.

**Page content wrapper:**
```tsx
<div className="space-y-6">
  {/* Page header */}
  <div>
    <h1 className="text-2xl font-semibold tracking-tight">Page Title</h1>
    <p className="text-muted-foreground text-sm">Optional subtitle or description.</p>
  </div>

  {/* Content */}
</div>
```

**Sidebar width:** `md:w-56` (224px), fixed, dark-themed.
**Main content offset:** `md:pl-56` applied by the layout — do not add this yourself.
**Page padding:** `p-4 md:p-8` applied by the layout — do not add this yourself.
**Max width:** `max-w-7xl mx-auto` applied by the layout.

---

## 2. Color Tokens

Use CSS variables (Tailwind semantic tokens), **not raw hex or hardcoded colors**.

| Token | Usage |
|-------|-------|
| `bg-background` | Page background |
| `bg-card` | Card/panel background |
| `bg-muted` | Subtle backgrounds, table headers |
| `bg-primary` | Primary action buttons, active accents |
| `bg-destructive/10` | Destructive action backgrounds |
| `text-foreground` | Primary body text |
| `text-muted-foreground` | Secondary/placeholder text |
| `text-primary` | Primary accent text |
| `text-destructive` | Error text |
| `border-border` | Standard borders |
| `border-input` | Form field borders |
| `ring-foreground/10` | Card shadow rings |

**Status colors** (always use these exact combos):

| Status | Classes |
|--------|---------|
| Active / Paid / Approved / Present | `bg-emerald-500/15 text-emerald-700 border-emerald-500/25` |
| Pending / Draft / Late / Low Stock | `bg-amber-500/15 text-amber-700 border-amber-500/25` |
| Rejected / Inactive / Cancelled / Absent | `bg-red-500/15 text-red-700 border-red-500/25` |
| Processing / Review / In Progress | `bg-primary/15 text-primary border-primary/25` |
| Attendance Review | `bg-violet-500/15 text-violet-700 border-violet-500/25` |

---

## 3. Typography

| Use | Classes |
|-----|---------|
| Page title | `text-2xl font-semibold tracking-tight` |
| Section heading | `text-base font-medium` |
| Card title | `text-base leading-snug font-medium` |
| Sidebar section label | `text-[10px] font-semibold uppercase tracking-wider text-sidebar-foreground/40` |
| Body / default | `text-sm` |
| Caption / meta | `text-xs text-muted-foreground` |
| Form label | `text-sm font-medium` |
| Monospace | `font-mono text-sm` |

**Font family:** `Plus Jakarta Sans` (loaded via `--font-jakarta`). Applied globally — do not specify manually.

---

## 4. Cards

Use the `Card` component from `@/components/ui/card`.

```tsx
import { Card, CardHeader, CardTitle, CardDescription, CardContent, CardFooter } from "@/components/ui/card";

<Card>
  <CardHeader>
    <CardTitle>Title</CardTitle>
    <CardDescription>Optional description</CardDescription>
  </CardHeader>
  <CardContent>
    {/* content */}
  </CardContent>
</Card>
```

**With a footer action:**
```tsx
<Card>
  <CardHeader>
    <CardTitle>Title</CardTitle>
  </CardHeader>
  <CardContent>{/* content */}</CardContent>
  <CardFooter>
    <Button variant="outline" size="sm">Cancel</Button>
    <Button size="sm">Save</Button>
  </CardFooter>
</Card>
```

**Key styles applied by the component:**
- `rounded-xl bg-card text-card-foreground ring-1 ring-foreground/10`
- Default padding: `py-4 px-4`
- Small variant: add `size="sm"` → `py-3 px-3 gap-3`

---

## 5. Buttons

Use the `Button` component from `@/components/ui/button`.

```tsx
import { Button } from "@/components/ui/button";
```

**Variants:**

| Variant | When to use |
|---------|------------|
| `default` | Primary action (save, submit, create) |
| `outline` | Secondary action (cancel, edit) |
| `ghost` | Inline/icon-only actions |
| `destructive` | Delete / irreversible actions |
| `secondary` | Neutral alternative action |
| `link` | Text-only navigation links |

**Sizes:**

| Size | Height | Use |
|------|--------|-----|
| `xs` | h-6 | Compact inline buttons |
| `sm` | h-7 | Table row actions, card actions |
| `default` | h-8 | Standard form buttons |
| `lg` | h-9 | Primary CTA in headers |
| `icon` | size-8 | Square icon-only button |
| `icon-sm` | size-7 | Small icon-only button |
| `icon-xs` | size-6 | Tiny icon-only button |

**Examples:**
```tsx
<Button>Save Changes</Button>
<Button variant="outline" size="sm">Cancel</Button>
<Button variant="destructive" size="sm">Delete</Button>
<Button variant="ghost" size="icon-sm"><Pencil className="h-4 w-4" /></Button>
```

---

## 6. Form Fields

Use components from `@/components/ui/`.

### Input
```tsx
import { Input } from "@/components/ui/input";
import { Label } from "@/components/ui/label";

<div className="space-y-1.5">
  <Label htmlFor="name">Full Name</Label>
  <Input id="name" placeholder="Enter full name" />
</div>
```

### Textarea
```tsx
import { Textarea } from "@/components/ui/textarea";

<div className="space-y-1.5">
  <Label htmlFor="notes">Notes</Label>
  <Textarea id="notes" placeholder="Optional notes..." rows={3} />
</div>
```

### Select
```tsx
import { Select, SelectTrigger, SelectValue, SelectContent, SelectItem } from "@/components/ui/select";

<div className="space-y-1.5">
  <Label>Status</Label>
  <Select value={value} onValueChange={setValue}>
    <SelectTrigger>
      <SelectValue placeholder="Select status" />
    </SelectTrigger>
    <SelectContent>
      <SelectItem value="active">Active</SelectItem>
      <SelectItem value="inactive">Inactive</SelectItem>
    </SelectContent>
  </Select>
</div>
```

### Field with validation error
```tsx
<div className="space-y-1.5">
  <Label htmlFor="email">Email</Label>
  <Input id="email" aria-invalid={!!error} />
  {error && <p className="text-xs text-destructive">{error}</p>}
</div>
```

### Form layout (multi-field)
```tsx
<div className="space-y-4">
  <div className="grid grid-cols-1 gap-4 sm:grid-cols-2">
    <div className="space-y-1.5">
      <Label>First Name</Label>
      <Input />
    </div>
    <div className="space-y-1.5">
      <Label>Last Name</Label>
      <Input />
    </div>
  </div>
  <div className="space-y-1.5">
    <Label>Email</Label>
    <Input type="email" />
  </div>
</div>
```

### Server/form-level error banner
```tsx
{serverError && (
  <div className="bg-destructive/10 text-destructive text-sm p-3 rounded-md">
    {serverError}
  </div>
)}
```

---

## 7. Tables

Use the `Table` family from `@/components/ui/table`.

```tsx
import { Table, TableHeader, TableBody, TableRow, TableHead, TableCell } from "@/components/ui/table";

<div className="w-full overflow-x-auto">
  <Table>
    <TableHeader>
      <TableRow>
        <TableHead>Name</TableHead>
        <TableHead>Status</TableHead>
        <TableHead className="text-right">Actions</TableHead>
      </TableRow>
    </TableHeader>
    <TableBody>
      {rows.map((row) => (
        <TableRow key={row.id}>
          <TableCell className="font-medium">{row.name}</TableCell>
          <TableCell><StatusBadge status={row.status} /></TableCell>
          <TableCell className="text-right">
            <Button variant="ghost" size="icon-sm">
              <Pencil className="h-4 w-4" />
            </Button>
          </TableCell>
        </TableRow>
      ))}
    </TableBody>
  </Table>
</div>
```

**Table inside a card (standard pattern):**
```tsx
<Card>
  <CardHeader>
    <CardTitle>Employees</CardTitle>
  </CardHeader>
  <CardContent className="p-0">
    <div className="overflow-x-auto">
      <Table>...</Table>
    </div>
  </CardContent>
</Card>
```

---

## 8. Badges & Status Indicators

Use the `Badge` component from `@/components/ui/badge`.

```tsx
import { Badge } from "@/components/ui/badge";

<Badge variant="secondary">Inactive</Badge>
```

**Status badge (semantic colors) — inline utility pattern:**
```tsx
function StatusBadge({ status }: { status: string }) {
  const map: Record<string, string> = {
    ACTIVE:   "bg-emerald-500/15 text-emerald-700 border-emerald-500/25",
    PAID:     "bg-emerald-500/15 text-emerald-700 border-emerald-500/25",
    APPROVED: "bg-emerald-500/15 text-emerald-700 border-emerald-500/25",
    PENDING:  "bg-amber-500/15 text-amber-700 border-amber-500/25",
    DRAFT:    "bg-amber-500/15 text-amber-700 border-amber-500/25",
    REJECTED: "bg-red-500/15 text-red-700 border-red-500/25",
    INACTIVE: "bg-red-500/15 text-red-700 border-red-500/25",
  };
  return (
    <span className={`inline-flex items-center rounded-4xl border px-2 py-0.5 text-xs font-medium ${map[status] ?? "bg-muted text-muted-foreground"}`}>
      {status.replace(/_/g, " ")}
    </span>
  );
}
```

---

## 9. Dialogs & Modals

Use `Dialog` from `@/components/ui/dialog`.

```tsx
import { Dialog, DialogTrigger, DialogContent, DialogHeader, DialogTitle, DialogDescription, DialogFooter } from "@/components/ui/dialog";

<Dialog open={open} onOpenChange={setOpen}>
  <DialogTrigger asChild>
    <Button size="sm">Add Record</Button>
  </DialogTrigger>
  <DialogContent>
    <DialogHeader>
      <DialogTitle>Add Record</DialogTitle>
      <DialogDescription>Fill in the details below.</DialogDescription>
    </DialogHeader>

    {/* form fields */}
    <div className="space-y-4 py-2">
      {/* ... */}
    </div>

    <DialogFooter>
      <Button variant="outline" onClick={() => setOpen(false)}>Cancel</Button>
      <Button onClick={handleSubmit} disabled={pending}>
        {pending ? "Saving…" : "Save"}
      </Button>
    </DialogFooter>
  </DialogContent>
</Dialog>
```

**Key dialog sizing:** `max-w-sm` by default. For wider dialogs: pass `className="sm:max-w-lg"` to `DialogContent`.

---

## 10. Page Sections & Stats Grid

**Stats / KPI row:**
```tsx
<div className="grid grid-cols-2 gap-4 sm:grid-cols-4">
  <Card>
    <CardContent className="pt-4">
      <p className="text-xs text-muted-foreground">Total Employees</p>
      <p className="text-2xl font-semibold tracking-tight mt-1">128</p>
    </CardContent>
  </Card>
  {/* repeat */}
</div>
```

**Two-column layout (form + summary):**
```tsx
<div className="grid grid-cols-1 gap-6 lg:grid-cols-3">
  <div className="lg:col-span-2 space-y-4">
    {/* main content */}
  </div>
  <div className="space-y-4">
    {/* sidebar/summary */}
  </div>
</div>
```

---

## 11. Spacing Cheatsheet

| Context | Classes |
|---------|---------|
| Page sections (vertical) | `space-y-6` |
| Card content sections | `space-y-4` |
| Form fields | `space-y-4` |
| Field (label + input) | `space-y-1.5` |
| Inline icon + text | `gap-2` |
| Button group | `gap-2` |
| Table cell padding | `p-2` (handled by component) |
| Card padding | `px-4 py-4` (handled by component) |

---

## 12. Icons

Use **Lucide React** icons throughout.

```tsx
import { Pencil, Trash2, Plus, ChevronDown, Search, X } from "lucide-react";
```

**Standard sizes:**
- In buttons: `h-4 w-4`
- In sidebar nav: `h-4 w-4` or `h-5 w-5`
- In stat cards: `h-5 w-5` or `h-6 w-6`
- Muted icons: add `text-muted-foreground` or `opacity-50`

---

## 13. Notification Toasts

Use `sonner` via the `toast` function.

```tsx
import { toast } from "sonner";

toast.success("Employee saved.");
toast.error("Something went wrong.");
toast.loading("Processing…");
```

---

## 14. Do's and Don'ts

| Do | Don't |
|----|-------|
| Use `Card` + `CardHeader` / `CardContent` for panels | Use raw `div` with inline bg colors |
| Use semantic color tokens (`text-muted-foreground`) | Hardcode `text-gray-500` |
| Use `Button` with `variant` + `size` | Write custom button styles |
| Use `space-y-4` / `space-y-6` between sections | Use arbitrary margin values |
| Use status color combos from Section 2 | Invent new status colors |
| Wrap tables in `overflow-x-auto` | Let tables overflow on mobile |
| Use `toast` for feedback after actions | Use `alert()` or inline banners for success |
| Use `Dialog` for confirmations and short forms | Use page navigations for simple dialogs |
| Keep forms inside `space-y-4` with `space-y-1.5` per field | Nest forms in unusual structures |

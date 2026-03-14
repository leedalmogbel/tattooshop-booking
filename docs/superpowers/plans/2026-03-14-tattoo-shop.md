# Tattoo Shop Implementation Plan

> **For agentic workers:** REQUIRED: Use superpowers:subagent-driven-development (if subagents available) or superpowers:executing-plans to implement this plan. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Build a full-stack tattoo studio website with public booking and admin panel for artist "Rowan Black".

**Architecture:** Next.js 14 App Router with Supabase (DB, Auth, Storage), Stripe payments, Resend email. Public site is dark/high-end with Framer Motion animations. Admin panel follows `docs/ADMIN-DESIGN-SYSTEM.md` conventions with shadcn/ui.

**Tech Stack:** Next.js 14, Supabase, Stripe, Tailwind CSS, shadcn/ui, Framer Motion, Lucide React, Sonner, Resend, Zod, Upstash Redis (rate limiting)

**Spec:** `docs/superpowers/specs/2026-03-14-tattoo-shop-design.md`
**Admin Design System:** `docs/ADMIN-DESIGN-SYSTEM.md`

---

## File Structure

```
src/
├── app/
│   ├── layout.tsx                          # Root layout (fonts, providers)
│   ├── page.tsx                            # Homepage
│   ├── gallery/page.tsx                    # Portfolio gallery
│   ├── services/page.tsx                   # Services listing
│   ├── book/page.tsx                       # Multi-step booking form
│   ├── admin/
│   │   ├── login/page.tsx                  # Admin login
│   │   ├── (dashboard)/
│   │   │   ├── layout.tsx                  # Sidebar + header shell
│   │   │   ├── page.tsx                    # Overview/dashboard
│   │   │   ├── appointments/
│   │   │   │   ├── page.tsx                # Appointments list
│   │   │   │   └── [id]/page.tsx           # Appointment detail
│   │   │   ├── schedule/page.tsx           # Schedule management
│   │   │   ├── services/page.tsx           # Services CRUD
│   │   │   ├── portfolio/page.tsx          # Portfolio management
│   │   │   └── insights/page.tsx           # Analytics
│   ├── api/
│   │   ├── availability/
│   │   │   ├── route.ts                    # GET dates with open slots
│   │   │   └── [date]/route.ts             # GET slots for date
│   │   ├── services/route.ts               # GET active services
│   │   ├── bookings/route.ts               # POST create booking
│   │   ├── payments/
│   │   │   ├── create-intent/route.ts      # POST Stripe PaymentIntent
│   │   │   └── webhook/route.ts            # POST Stripe webhook
│   │   └── admin/
│   │       ├── bookings/
│   │       │   ├── route.ts                # GET list bookings
│   │       │   └── [id]/route.ts           # GET detail, PATCH update
│   │       ├── schedule/
│   │       │   ├── route.ts                # GET list, POST add slot
│   │       │   └── [id]/route.ts           # DELETE slot
│   │       ├── services/
│   │       │   ├── route.ts                # GET list, POST create
│   │       │   └── [id]/route.ts           # PATCH update, DELETE
│   │       └── portfolio/
│   │           ├── route.ts                # GET list, POST upload
│   │           ├── [id]/route.ts           # PATCH update, DELETE
│   │           └── reorder/route.ts        # PATCH bulk reorder
├── components/
│   ├── ui/                                 # shadcn/ui components
│   ├── admin/
│   │   ├── sidebar.tsx                     # Admin sidebar nav
│   │   ├── header.tsx                      # Admin header
│   │   ├── status-badge.tsx                # StatusBadge component
│   │   ├── stat-card.tsx                   # KPI stat card
│   │   ├── slot-manager.tsx                # Schedule slot manager
│   │   ├── service-dialog.tsx              # Add/edit service dialog
│   │   ├── portfolio-grid.tsx              # Drag-and-drop portfolio grid
│   │   └── image-lightbox.tsx              # Reference image viewer
│   ├── public/
│   │   ├── hero.tsx                        # Hero section
│   │   ├── meet-artist.tsx                 # Artist bio section
│   │   ├── portfolio-preview.tsx           # Gallery preview grid
│   │   ├── services-section.tsx            # Service cards
│   │   ├── process-section.tsx             # Idea→Ink process
│   │   ├── faq-section.tsx                 # FAQ accordion
│   │   ├── quote-block.tsx                 # Pull quote
│   │   ├── cta-footer.tsx                  # CTA + footer
│   │   └── navbar.tsx                      # Public site nav
│   └── booking/
│       ├── booking-wizard.tsx              # Multi-step form container
│       ├── step-service.tsx                # Step 1: service select
│       ├── step-datetime.tsx               # Step 2: date/time pick
│       ├── step-details.tsx                # Step 3: details + images
│       ├── step-payment.tsx                # Step 4: payment options
│       └── step-confirmation.tsx           # Step 5: confirm + submit
├── lib/
│   ├── supabase/
│   │   ├── client.ts                       # Browser Supabase client
│   │   ├── server.ts                       # Server Supabase client
│   │   └── admin.ts                        # Service-role client (storage ops)
│   ├── stripe.ts                           # Stripe instance
│   ├── resend.ts                           # Resend instance
│   ├── rate-limit.ts                       # Upstash rate limiter
│   └── validators.ts                       # Zod schemas
├── middleware.ts                            # Auth middleware for /admin/*
supabase/
├── migrations/
│   └── 001_initial_schema.sql              # Full DB schema
└── seed.sql                                # Seed data (services, sample slots)
```

---

## Chunk 1: Project Scaffolding & Database

### Task 1: Initialize Next.js project

**Files:**
- Create: `package.json`, `tsconfig.json`, `next.config.js`, `tailwind.config.ts`, `postcss.config.js`

- [ ] **Step 1: Scaffold Next.js with TypeScript + Tailwind**

```bash
cd /Users/leedalmogbel/server/public/projects/nextjs/tattoo-shop
npx create-next-app@14 . --typescript --tailwind --eslint --app --src-dir --import-alias "@/*" --use-npm
```

- [ ] **Step 2: Install core dependencies**

```bash
npm install @supabase/supabase-js @supabase/ssr stripe @stripe/stripe-js resend @upstash/ratelimit @upstash/redis zod framer-motion sonner lucide-react
```

- [ ] **Step 3: Install shadcn/ui and init**

```bash
npx shadcn-ui@latest init
```
Select: TypeScript, default style, CSS variables, `src/app/globals.css`, tailwind config, `@/components`, `@/lib/utils`

- [ ] **Step 4: Add shadcn components**

```bash
npx shadcn-ui@latest add button card input textarea label select dialog badge table accordion tabs separator calendar
```

- [ ] **Step 5: Set up Plus Jakarta Sans font**

In `src/app/layout.tsx`:
```tsx
import { Plus_Jakarta_Sans } from "next/font/google";

const jakarta = Plus_Jakarta_Sans({
  subsets: ["latin"],
  variable: "--font-jakarta",
});

export default function RootLayout({ children }: { children: React.ReactNode }) {
  return (
    <html lang="en" className={jakarta.variable}>
      <body className="font-sans antialiased">{children}</body>
    </html>
  );
}
```

Update `tailwind.config.ts` fontFamily:
```ts
fontFamily: {
  sans: ["var(--font-jakarta)", ...fontFamily.sans],
},
```

- [ ] **Step 6: Add environment variables template**

Create `.env.local.example`:
```
NEXT_PUBLIC_SUPABASE_URL=
NEXT_PUBLIC_SUPABASE_ANON_KEY=
SUPABASE_SERVICE_ROLE_KEY=
STRIPE_SECRET_KEY=
NEXT_PUBLIC_STRIPE_PUBLISHABLE_KEY=
STRIPE_WEBHOOK_SECRET=
RESEND_API_KEY=
UPSTASH_REDIS_REST_URL=
UPSTASH_REDIS_REST_TOKEN=
ARTIST_EMAIL=
```

- [ ] **Step 7: Verify dev server starts**

```bash
npm run dev
```
Expected: Server starts on localhost:3000

- [ ] **Step 8: Commit**

```bash
git init && git add -A && git commit -m "chore: scaffold Next.js 14 project with dependencies"
```

---

### Task 2: Database schema migration

**Files:**
- Create: `supabase/migrations/001_initial_schema.sql`

- [ ] **Step 1: Write the migration SQL**

```sql
-- Enable UUID generation
CREATE EXTENSION IF NOT EXISTS "pgcrypto";

-- Updated_at trigger function
CREATE OR REPLACE FUNCTION update_updated_at_column()
RETURNS TRIGGER AS $$
BEGIN
  NEW.updated_at = NOW();
  RETURN NEW;
END;
$$ LANGUAGE plpgsql;

-- Services table
CREATE TABLE services (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  name TEXT NOT NULL,
  description TEXT NOT NULL DEFAULT '',
  duration_minutes INTEGER NOT NULL,
  price_from NUMERIC NOT NULL DEFAULT 0,
  price_to NUMERIC,
  is_active BOOLEAN NOT NULL DEFAULT true,
  created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
  updated_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE TRIGGER set_updated_at_services
  BEFORE UPDATE ON services
  FOR EACH ROW EXECUTE FUNCTION update_updated_at_column();

-- Availability slots table
CREATE TABLE availability_slots (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  date DATE NOT NULL,
  start_time TIME NOT NULL,
  is_booked BOOLEAN NOT NULL DEFAULT false,
  created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
  updated_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
  UNIQUE (date, start_time)
);

CREATE TRIGGER set_updated_at_availability_slots
  BEFORE UPDATE ON availability_slots
  FOR EACH ROW EXECUTE FUNCTION update_updated_at_column();

-- Booking status enum
CREATE TYPE booking_status AS ENUM ('PENDING', 'CONFIRMED', 'COMPLETED', 'CANCELLED');
CREATE TYPE payment_type AS ENUM ('DEPOSIT', 'FULL', 'IN_STORE');
CREATE TYPE payment_status AS ENUM ('UNPAID', 'DEPOSIT_PAID', 'PAID', 'REFUNDED');

-- Bookings table
CREATE TABLE bookings (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  service_id UUID NOT NULL REFERENCES services(id),
  slot_id UUID NOT NULL REFERENCES availability_slots(id),
  customer_name TEXT NOT NULL,
  customer_email TEXT NOT NULL CHECK (customer_email ~* '^[A-Za-z0-9._%+-]+@[A-Za-z0-9.-]+\.[A-Za-z]{2,}$'),
  customer_phone TEXT NOT NULL,
  tattoo_description TEXT NOT NULL DEFAULT '',
  placement TEXT NOT NULL DEFAULT '',
  size TEXT NOT NULL DEFAULT '',
  status booking_status NOT NULL DEFAULT 'PENDING',
  payment_type payment_type NOT NULL DEFAULT 'IN_STORE',
  payment_status payment_status NOT NULL DEFAULT 'UNPAID',
  stripe_payment_intent_id TEXT,
  admin_notes TEXT,
  created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
  updated_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE TRIGGER set_updated_at_bookings
  BEFORE UPDATE ON bookings
  FOR EACH ROW EXECUTE FUNCTION update_updated_at_column();

-- Booking images table
CREATE TABLE booking_images (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  booking_id UUID NOT NULL REFERENCES bookings(id) ON DELETE CASCADE,
  storage_path TEXT NOT NULL,
  created_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

-- Portfolio items table
CREATE TABLE portfolio_items (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  storage_path TEXT NOT NULL,
  style_tag TEXT,
  sort_order INTEGER NOT NULL DEFAULT 0,
  is_visible BOOLEAN NOT NULL DEFAULT true,
  created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
  updated_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE TRIGGER set_updated_at_portfolio_items
  BEFORE UPDATE ON portfolio_items
  FOR EACH ROW EXECUTE FUNCTION update_updated_at_column();

-- Indexes for common queries
CREATE INDEX idx_availability_slots_date ON availability_slots(date) WHERE is_booked = false;
CREATE INDEX idx_bookings_status ON bookings(status);
CREATE INDEX idx_bookings_slot_id ON bookings(slot_id);
CREATE INDEX idx_portfolio_items_visible ON portfolio_items(sort_order) WHERE is_visible = true;
```

- [ ] **Step 2: Write seed data**

Create `supabase/seed.sql`:
```sql
INSERT INTO services (name, description, duration_minutes, price_from, price_to, is_active) VALUES
  ('Custom Tattoo', 'A fully custom design created just for you. We''ll work together from concept to final piece.', 180, 200, 800, true),
  ('Touch-up', 'Refresh or repair an existing tattoo. Includes color touch-ups and line corrections.', 60, 50, 150, true),
  ('Consultation', 'Free 30-minute consultation to discuss your idea, placement, and pricing.', 30, 0, NULL, true),
  ('Flash Tattoo', 'Choose from our collection of pre-designed flash sheets. Walk-in friendly.', 90, 100, 300, true);
```

- [ ] **Step 3: Run migration against Supabase**

Apply via Supabase dashboard SQL editor or `supabase db push` if using CLI.

- [ ] **Step 4: Commit**

```bash
git add supabase/ && git commit -m "feat: add database schema and seed data"
```

---

### Task 3: Supabase client setup

**Files:**
- Create: `src/lib/supabase/client.ts`, `src/lib/supabase/server.ts`, `src/lib/supabase/admin.ts`

- [ ] **Step 1: Browser client**

`src/lib/supabase/client.ts`:
```ts
import { createBrowserClient } from "@supabase/ssr";

export function createClient() {
  return createBrowserClient(
    process.env.NEXT_PUBLIC_SUPABASE_URL!,
    process.env.NEXT_PUBLIC_SUPABASE_ANON_KEY!
  );
}
```

- [ ] **Step 2: Server client**

`src/lib/supabase/server.ts`:
```ts
import { createServerClient } from "@supabase/ssr";
import { cookies } from "next/headers";

export async function createServerSupabaseClient() {
  const cookieStore = await cookies();

  return createServerClient(
    process.env.NEXT_PUBLIC_SUPABASE_URL!,
    process.env.NEXT_PUBLIC_SUPABASE_ANON_KEY!,
    {
      cookies: {
        getAll() {
          return cookieStore.getAll();
        },
        setAll(cookiesToSet) {
          cookiesToSet.forEach(({ name, value, options }) => {
            cookieStore.set(name, value, options);
          });
        },
      },
    }
  );
}
```

- [ ] **Step 3: Admin (service role) client**

`src/lib/supabase/admin.ts`:
```ts
import { createClient } from "@supabase/supabase-js";

export function createAdminClient() {
  return createClient(
    process.env.NEXT_PUBLIC_SUPABASE_URL!,
    process.env.SUPABASE_SERVICE_ROLE_KEY!
  );
}
```

- [ ] **Step 4: Commit**

```bash
git add src/lib/supabase/ && git commit -m "feat: add Supabase client utilities"
```

---

### Task 4: Zod validators

**Files:**
- Create: `src/lib/validators.ts`

- [ ] **Step 1: Write Zod schemas**

```ts
import { z } from "zod";

export const bookingSchema = z.object({
  serviceId: z.string().uuid(),
  slotId: z.string().uuid(),
  customerName: z.string().min(1, "Name is required").max(200),
  customerEmail: z.string().email("Invalid email address"),
  customerPhone: z.string().min(1, "Phone is required").max(50),
  tattooDescription: z.string().max(2000).default(""),
  placement: z.string().max(200).default(""),
  size: z.string().max(100).default(""),
  stagingKey: z.string().uuid(),
  stripePaymentIntentId: z.string().nullable().optional(),
  paymentType: z.enum(["DEPOSIT", "FULL", "IN_STORE"]),
});

export const createIntentSchema = z.object({
  serviceId: z.string().uuid(),
  slotId: z.string().uuid(),
  paymentType: z.enum(["DEPOSIT", "FULL"]),
});

export const serviceSchema = z.object({
  name: z.string().min(1).max(200),
  description: z.string().max(2000).default(""),
  durationMinutes: z.number().int().positive(),
  priceFrom: z.number().nonnegative(),
  priceTo: z.number().nonnegative().nullable().optional(),
  isActive: z.boolean().default(true),
});

export const slotSchema = z.object({
  date: z.string().regex(/^\d{4}-\d{2}-\d{2}$/),
  startTime: z.string().regex(/^\d{2}:\d{2}$/),
});

export const portfolioUpdateSchema = z.object({
  styleTag: z.string().max(100).nullable().optional(),
  isVisible: z.boolean().optional(),
});

export const reorderSchema = z.array(
  z.object({
    id: z.string().uuid(),
    sort_order: z.number().int().nonnegative(),
  })
);

export const bookingPatchSchema = z.object({
  status: z.enum(["PENDING", "CONFIRMED", "COMPLETED", "CANCELLED"]).optional(),
  adminNotes: z.string().max(2000).nullable().optional(),
  paymentStatus: z.enum(["UNPAID", "DEPOSIT_PAID", "PAID", "REFUNDED"]).optional(),
});
```

- [ ] **Step 2: Commit**

```bash
git add src/lib/validators.ts && git commit -m "feat: add Zod validation schemas"
```

---

### Task 5: Lib utilities (Stripe, Resend, Rate Limit)

**Files:**
- Create: `src/lib/stripe.ts`, `src/lib/resend.ts`, `src/lib/rate-limit.ts`

- [ ] **Step 1: Stripe utility**

```ts
import Stripe from "stripe";

export const stripe = new Stripe(process.env.STRIPE_SECRET_KEY!, {
  apiVersion: "2024-06-20",
});
```

- [ ] **Step 2: Resend utility**

```ts
import { Resend } from "resend";

export const resend = new Resend(process.env.RESEND_API_KEY!);
```

- [ ] **Step 3: Rate limiter**

```ts
import { Ratelimit } from "@upstash/ratelimit";
import { Redis } from "@upstash/redis";

export const rateLimiter = new Ratelimit({
  redis: Redis.fromEnv(),
  limiter: Ratelimit.slidingWindow(5, "1 m"),
  analytics: true,
});
```

- [ ] **Step 4: Commit**

```bash
git add src/lib/stripe.ts src/lib/resend.ts src/lib/rate-limit.ts && git commit -m "feat: add Stripe, Resend, rate-limit utilities"
```

---

### Task 6: Auth middleware

**Files:**
- Create: `src/middleware.ts`

- [ ] **Step 1: Write middleware**

```ts
import { createServerClient } from "@supabase/ssr";
import { NextResponse, type NextRequest } from "next/server";

export async function middleware(request: NextRequest) {
  const { pathname } = request.nextUrl;

  // Only protect admin routes (except login)
  if (!pathname.startsWith("/admin") || pathname === "/admin/login") {
    return NextResponse.next();
  }

  let response = NextResponse.next({ request });

  const supabase = createServerClient(
    process.env.NEXT_PUBLIC_SUPABASE_URL!,
    process.env.NEXT_PUBLIC_SUPABASE_ANON_KEY!,
    {
      cookies: {
        getAll() {
          return request.cookies.getAll();
        },
        setAll(cookiesToSet) {
          cookiesToSet.forEach(({ name, value, options }) => {
            request.cookies.set(name, value);
            response.cookies.set(name, value, options);
          });
        },
      },
    }
  );

  const { data: { user } } = await supabase.auth.getUser();

  if (!user) {
    const loginUrl = new URL("/admin/login", request.url);
    return NextResponse.redirect(loginUrl);
  }

  return response;
}

export const config = {
  matcher: ["/admin/:path*"],
};
```

- [ ] **Step 2: Commit**

```bash
git add src/middleware.ts && git commit -m "feat: add auth middleware for admin routes"
```

---

## Chunk 2: Admin Panel

### Task 7: Admin login page

**Files:**
- Create: `src/app/admin/login/page.tsx`

- [ ] **Step 1: Write login page**

```tsx
"use client";

import { useState } from "react";
import { useRouter } from "next/navigation";
import { createClient } from "@/lib/supabase/client";
import { Button } from "@/components/ui/button";
import { Input } from "@/components/ui/input";
import { Label } from "@/components/ui/label";
import { Card, CardContent, CardHeader, CardTitle } from "@/components/ui/card";

export default function AdminLoginPage() {
  const [email, setEmail] = useState("");
  const [password, setPassword] = useState("");
  const [error, setError] = useState("");
  const [loading, setLoading] = useState(false);
  const router = useRouter();
  const supabase = createClient();

  async function handleLogin(e: React.FormEvent) {
    e.preventDefault();
    setLoading(true);
    setError("");

    const { error } = await supabase.auth.signInWithPassword({ email, password });
    if (error) {
      setError(error.message);
      setLoading(false);
      return;
    }

    router.push("/admin");
    router.refresh();
  }

  return (
    <div className="min-h-screen flex items-center justify-center bg-background p-4">
      <Card className="w-full max-w-sm">
        <CardHeader>
          <CardTitle className="text-center">Admin Login</CardTitle>
        </CardHeader>
        <CardContent>
          <form onSubmit={handleLogin} className="space-y-4">
            {error && (
              <div className="bg-destructive/10 text-destructive text-sm p-3 rounded-md">{error}</div>
            )}
            <div className="space-y-1.5">
              <Label htmlFor="email">Email</Label>
              <Input id="email" type="email" value={email} onChange={(e) => setEmail(e.target.value)} required />
            </div>
            <div className="space-y-1.5">
              <Label htmlFor="password">Password</Label>
              <Input id="password" type="password" value={password} onChange={(e) => setPassword(e.target.value)} required />
            </div>
            <Button type="submit" className="w-full" disabled={loading}>
              {loading ? "Signing in…" : "Sign In"}
            </Button>
          </form>
        </CardContent>
      </Card>
    </div>
  );
}
```

- [ ] **Step 2: Commit**

```bash
git add src/app/admin/login/ && git commit -m "feat: add admin login page"
```

---

### Task 8: Admin dashboard layout (sidebar + header)

**Files:**
- Create: `src/app/admin/(dashboard)/layout.tsx`, `src/components/admin/sidebar.tsx`, `src/components/admin/header.tsx`

- [ ] **Step 1: Write sidebar**

`src/components/admin/sidebar.tsx`:
```tsx
"use client";

import Link from "next/link";
import { usePathname } from "next/navigation";
import { LayoutDashboard, CalendarDays, Calendar, Wrench, Image, BarChart3 } from "lucide-react";
import { cn } from "@/lib/utils";

const navItems = [
  { href: "/admin", label: "Overview", icon: LayoutDashboard },
  { href: "/admin/appointments", label: "Appointments", icon: CalendarDays },
  { href: "/admin/schedule", label: "Schedule", icon: Calendar },
  { href: "/admin/services", label: "Services", icon: Wrench },
  { href: "/admin/portfolio", label: "Portfolio", icon: Image },
  { href: "/admin/insights", label: "Insights", icon: BarChart3 },
];

export function Sidebar() {
  const pathname = usePathname();

  return (
    <aside className="fixed inset-y-0 left-0 z-30 hidden md:flex md:w-56 flex-col bg-zinc-950 border-r border-zinc-800">
      <div className="p-4 border-b border-zinc-800">
        <h2 className="text-sm font-semibold text-white tracking-wide">Rowan Black</h2>
        <p className="text-[10px] text-zinc-400 uppercase tracking-wider">Studio Admin</p>
      </div>
      <nav className="flex-1 p-3 space-y-1">
        {navItems.map((item) => {
          const isActive = pathname === item.href || (item.href !== "/admin" && pathname.startsWith(item.href));
          return (
            <Link
              key={item.href}
              href={item.href}
              className={cn(
                "flex items-center gap-3 rounded-lg px-3 py-2 text-sm transition-colors",
                isActive
                  ? "bg-white/10 text-white font-medium"
                  : "text-zinc-400 hover:bg-white/5 hover:text-white"
              )}
            >
              <item.icon className="h-4 w-4" />
              {item.label}
            </Link>
          );
        })}
      </nav>
    </aside>
  );
}
```

- [ ] **Step 2: Write header**

`src/components/admin/header.tsx`:
```tsx
"use client";

import { useRouter } from "next/navigation";
import { createClient } from "@/lib/supabase/client";
import { Button } from "@/components/ui/button";
import { LogOut } from "lucide-react";

export function Header() {
  const router = useRouter();
  const supabase = createClient();

  async function handleLogout() {
    await supabase.auth.signOut();
    router.push("/admin/login");
    router.refresh();
  }

  return (
    <header className="sticky top-0 z-20 flex h-14 items-center justify-end border-b bg-background/95 backdrop-blur px-4 md:px-8">
      <Button variant="ghost" size="sm" onClick={handleLogout}>
        <LogOut className="h-4 w-4 mr-2" />
        Sign Out
      </Button>
    </header>
  );
}
```

- [ ] **Step 3: Write dashboard layout**

`src/app/admin/(dashboard)/layout.tsx`:
```tsx
import { Sidebar } from "@/components/admin/sidebar";
import { Header } from "@/components/admin/header";
import { Toaster } from "sonner";

export default function DashboardLayout({ children }: { children: React.ReactNode }) {
  return (
    <div className="min-h-screen bg-background">
      <Sidebar />
      <div className="md:pl-56">
        <Header />
        <main className="p-4 md:p-8">
          <div className="max-w-7xl mx-auto">{children}</div>
        </main>
      </div>
      <Toaster />
    </div>
  );
}
```

- [ ] **Step 4: Commit**

```bash
git add src/app/admin/\(dashboard\)/layout.tsx src/components/admin/ && git commit -m "feat: add admin dashboard layout with sidebar and header"
```

---

### Task 9: StatusBadge + StatCard shared components

**Files:**
- Create: `src/components/admin/status-badge.tsx`, `src/components/admin/stat-card.tsx`

- [ ] **Step 1: StatusBadge**

```tsx
const statusMap: Record<string, string> = {
  PENDING: "bg-amber-500/15 text-amber-700 border-amber-500/25",
  CONFIRMED: "bg-emerald-500/15 text-emerald-700 border-emerald-500/25",
  COMPLETED: "bg-emerald-500/15 text-emerald-700 border-emerald-500/25",
  CANCELLED: "bg-red-500/15 text-red-700 border-red-500/25",
  PAID: "bg-emerald-500/15 text-emerald-700 border-emerald-500/25",
  DEPOSIT_PAID: "bg-amber-500/15 text-amber-700 border-amber-500/25",
  UNPAID: "bg-red-500/15 text-red-700 border-red-500/25",
  REFUNDED: "bg-red-500/15 text-red-700 border-red-500/25",
};

export function StatusBadge({ status }: { status: string }) {
  return (
    <span
      className={`inline-flex items-center rounded-full border px-2 py-0.5 text-xs font-medium ${statusMap[status] ?? "bg-muted text-muted-foreground"}`}
    >
      {status.replace(/_/g, " ")}
    </span>
  );
}
```

- [ ] **Step 2: StatCard**

```tsx
import { Card, CardContent } from "@/components/ui/card";
import { type LucideIcon } from "lucide-react";

interface StatCardProps {
  label: string;
  value: string | number;
  icon: LucideIcon;
}

export function StatCard({ label, value, icon: Icon }: StatCardProps) {
  return (
    <Card>
      <CardContent className="pt-4">
        <div className="flex items-center justify-between">
          <div>
            <p className="text-xs text-muted-foreground">{label}</p>
            <p className="text-2xl font-semibold tracking-tight mt-1">{value}</p>
          </div>
          <Icon className="h-5 w-5 text-muted-foreground" />
        </div>
      </CardContent>
    </Card>
  );
}
```

- [ ] **Step 3: Commit**

```bash
git add src/components/admin/status-badge.tsx src/components/admin/stat-card.tsx && git commit -m "feat: add StatusBadge and StatCard components"
```

---

### Task 10: Admin API — Services CRUD

**Files:**
- Create: `src/app/api/admin/services/route.ts`, `src/app/api/admin/services/[id]/route.ts`

- [ ] **Step 1: GET list + POST create**

`src/app/api/admin/services/route.ts`:
```ts
import { NextResponse } from "next/server";
import { createServerSupabaseClient } from "@/lib/supabase/server";
import { serviceSchema } from "@/lib/validators";

export async function GET() {
  const supabase = await createServerSupabaseClient();
  const { data, error } = await supabase
    .from("services")
    .select("*")
    .order("created_at", { ascending: false });

  if (error) return NextResponse.json({ error: error.message }, { status: 500 });
  return NextResponse.json(data);
}

export async function POST(request: Request) {
  const supabase = await createServerSupabaseClient();
  const body = await request.json();
  const parsed = serviceSchema.safeParse(body);

  if (!parsed.success) {
    return NextResponse.json({ error: parsed.error.flatten() }, { status: 400 });
  }

  const { name, description, durationMinutes, priceFrom, priceTo, isActive } = parsed.data;

  const { data, error } = await supabase
    .from("services")
    .insert({
      name,
      description,
      duration_minutes: durationMinutes,
      price_from: priceFrom,
      price_to: priceTo ?? null,
      is_active: isActive,
    })
    .select()
    .single();

  if (error) return NextResponse.json({ error: error.message }, { status: 500 });
  return NextResponse.json(data, { status: 201 });
}
```

- [ ] **Step 2: PATCH update + DELETE**

`src/app/api/admin/services/[id]/route.ts`:
```ts
import { NextResponse } from "next/server";
import { createServerSupabaseClient } from "@/lib/supabase/server";
import { serviceSchema } from "@/lib/validators";

export async function PATCH(request: Request, { params }: { params: { id: string } }) {
  const supabase = await createServerSupabaseClient();
  const body = await request.json();
  const parsed = serviceSchema.partial().safeParse(body);

  if (!parsed.success) {
    return NextResponse.json({ error: parsed.error.flatten() }, { status: 400 });
  }

  const updates: Record<string, unknown> = {};
  if (parsed.data.name !== undefined) updates.name = parsed.data.name;
  if (parsed.data.description !== undefined) updates.description = parsed.data.description;
  if (parsed.data.durationMinutes !== undefined) updates.duration_minutes = parsed.data.durationMinutes;
  if (parsed.data.priceFrom !== undefined) updates.price_from = parsed.data.priceFrom;
  if (parsed.data.priceTo !== undefined) updates.price_to = parsed.data.priceTo;
  if (parsed.data.isActive !== undefined) updates.is_active = parsed.data.isActive;

  const { data, error } = await supabase
    .from("services")
    .update(updates)
    .eq("id", params.id)
    .select()
    .single();

  if (error) return NextResponse.json({ error: error.message }, { status: 500 });
  return NextResponse.json(data);
}

export async function DELETE(_request: Request, { params }: { params: { id: string } }) {
  const supabase = await createServerSupabaseClient();
  const { error } = await supabase.from("services").delete().eq("id", params.id);

  if (error) return NextResponse.json({ error: error.message }, { status: 500 });
  return NextResponse.json({ success: true });
}
```

- [ ] **Step 3: Commit**

```bash
git add src/app/api/admin/services/ && git commit -m "feat: add admin services CRUD API"
```

---

### Task 11: Admin API — Schedule (slots)

**Files:**
- Create: `src/app/api/admin/schedule/route.ts`, `src/app/api/admin/schedule/[id]/route.ts`

- [ ] **Step 1: GET list + POST add slot**

`src/app/api/admin/schedule/route.ts`:
```ts
import { NextResponse } from "next/server";
import { createServerSupabaseClient } from "@/lib/supabase/server";
import { slotSchema } from "@/lib/validators";

export async function GET(request: Request) {
  const supabase = await createServerSupabaseClient();
  const { searchParams } = new URL(request.url);
  const month = searchParams.get("month"); // YYYY-MM

  let query = supabase.from("availability_slots").select("*").order("date").order("start_time");

  if (month) {
    const start = `${month}-01`;
    const endDate = new Date(parseInt(month.split("-")[0]), parseInt(month.split("-")[1]), 0);
    const end = `${month}-${String(endDate.getDate()).padStart(2, "0")}`;
    query = query.gte("date", start).lte("date", end);
  }

  const { data, error } = await query;
  if (error) return NextResponse.json({ error: error.message }, { status: 500 });
  return NextResponse.json(data);
}

export async function POST(request: Request) {
  const supabase = await createServerSupabaseClient();
  const body = await request.json();
  const parsed = slotSchema.safeParse(body);

  if (!parsed.success) {
    return NextResponse.json({ error: parsed.error.flatten() }, { status: 400 });
  }

  const { data, error } = await supabase
    .from("availability_slots")
    .insert({ date: parsed.data.date, start_time: parsed.data.startTime })
    .select()
    .single();

  if (error) {
    if (error.code === "23505") {
      return NextResponse.json({ error: "Slot already exists for this date and time" }, { status: 409 });
    }
    return NextResponse.json({ error: error.message }, { status: 500 });
  }

  return NextResponse.json(data, { status: 201 });
}
```

- [ ] **Step 2: DELETE slot (only if not booked)**

`src/app/api/admin/schedule/[id]/route.ts`:
```ts
import { NextResponse } from "next/server";
import { createServerSupabaseClient } from "@/lib/supabase/server";

export async function DELETE(_request: Request, { params }: { params: { id: string } }) {
  const supabase = await createServerSupabaseClient();

  // Check if booked
  const { data: slot } = await supabase
    .from("availability_slots")
    .select("is_booked")
    .eq("id", params.id)
    .single();

  if (!slot) return NextResponse.json({ error: "Slot not found" }, { status: 404 });
  if (slot.is_booked) return NextResponse.json({ error: "Cannot delete a booked slot" }, { status: 409 });

  const { error } = await supabase.from("availability_slots").delete().eq("id", params.id);
  if (error) return NextResponse.json({ error: error.message }, { status: 500 });

  return NextResponse.json({ success: true });
}
```

- [ ] **Step 3: Commit**

```bash
git add src/app/api/admin/schedule/ && git commit -m "feat: add admin schedule API"
```

---

### Task 12: Admin API — Bookings

**Files:**
- Create: `src/app/api/admin/bookings/route.ts`, `src/app/api/admin/bookings/[id]/route.ts`

- [ ] **Step 1: GET list with filters**

`src/app/api/admin/bookings/route.ts`:
```ts
import { NextResponse } from "next/server";
import { createServerSupabaseClient } from "@/lib/supabase/server";

export async function GET(request: Request) {
  const supabase = await createServerSupabaseClient();
  const { searchParams } = new URL(request.url);

  let query = supabase
    .from("bookings")
    .select("*, services(name), availability_slots(date, start_time)")
    .order("created_at", { ascending: false });

  const status = searchParams.get("status");
  if (status) query = query.eq("status", status);

  const serviceId = searchParams.get("serviceId");
  if (serviceId) query = query.eq("service_id", serviceId);

  const dateFrom = searchParams.get("dateFrom");
  if (dateFrom) query = query.gte("availability_slots.date", dateFrom);

  const dateTo = searchParams.get("dateTo");
  if (dateTo) query = query.lte("availability_slots.date", dateTo);

  const { data, error } = await query;
  if (error) return NextResponse.json({ error: error.message }, { status: 500 });
  return NextResponse.json(data);
}
```

- [ ] **Step 2: GET detail + PATCH update**

`src/app/api/admin/bookings/[id]/route.ts`:
```ts
import { NextResponse } from "next/server";
import { createServerSupabaseClient } from "@/lib/supabase/server";
import { createAdminClient } from "@/lib/supabase/admin";
import { bookingPatchSchema } from "@/lib/validators";

export async function GET(_request: Request, { params }: { params: { id: string } }) {
  const supabase = await createServerSupabaseClient();
  const admin = createAdminClient();

  const { data: booking, error } = await supabase
    .from("bookings")
    .select("*, services(name, duration_minutes, price_from), availability_slots(date, start_time)")
    .eq("id", params.id)
    .single();

  if (error || !booking) return NextResponse.json({ error: "Booking not found" }, { status: 404 });

  // Get signed URLs for images
  const { data: images } = await supabase
    .from("booking_images")
    .select("*")
    .eq("booking_id", params.id);

  const imagesWithUrls = await Promise.all(
    (images ?? []).map(async (img) => {
      const { data } = await admin.storage
        .from("booking-images")
        .createSignedUrl(img.storage_path, 3600);
      return { ...img, signedUrl: data?.signedUrl ?? null };
    })
  );

  return NextResponse.json({ ...booking, images: imagesWithUrls });
}

export async function PATCH(request: Request, { params }: { params: { id: string } }) {
  const supabase = await createServerSupabaseClient();
  const body = await request.json();
  const parsed = bookingPatchSchema.safeParse(body);

  if (!parsed.success) {
    return NextResponse.json({ error: parsed.error.flatten() }, { status: 400 });
  }

  const updates: Record<string, unknown> = {};
  if (parsed.data.status !== undefined) updates.status = parsed.data.status;
  if (parsed.data.adminNotes !== undefined) updates.admin_notes = parsed.data.adminNotes;
  if (parsed.data.paymentStatus !== undefined) updates.payment_status = parsed.data.paymentStatus;

  // If cancelling, get the slot_id first to reset it
  if (parsed.data.status === "CANCELLED") {
    const { data: booking } = await supabase
      .from("bookings")
      .select("slot_id")
      .eq("id", params.id)
      .single();

    if (booking) {
      await supabase
        .from("availability_slots")
        .update({ is_booked: false })
        .eq("id", booking.slot_id);
    }
  }

  const { data, error } = await supabase
    .from("bookings")
    .update(updates)
    .eq("id", params.id)
    .select()
    .single();

  if (error) return NextResponse.json({ error: error.message }, { status: 500 });
  return NextResponse.json(data);
}
```

- [ ] **Step 3: Commit**

```bash
git add src/app/api/admin/bookings/ && git commit -m "feat: add admin bookings API with filters and status updates"
```

---

### Task 13: Admin API — Portfolio

**Files:**
- Create: `src/app/api/admin/portfolio/route.ts`, `src/app/api/admin/portfolio/[id]/route.ts`, `src/app/api/admin/portfolio/reorder/route.ts`

- [ ] **Step 1: GET list + POST upload**

`src/app/api/admin/portfolio/route.ts`:
```ts
import { NextResponse } from "next/server";
import { createServerSupabaseClient } from "@/lib/supabase/server";
import { createAdminClient } from "@/lib/supabase/admin";

export async function GET() {
  const supabase = await createServerSupabaseClient();
  const { data, error } = await supabase
    .from("portfolio_items")
    .select("*")
    .order("sort_order");

  if (error) return NextResponse.json({ error: error.message }, { status: 500 });
  return NextResponse.json(data);
}

export async function POST(request: Request) {
  const supabase = await createServerSupabaseClient();
  const admin = createAdminClient();
  const formData = await request.formData();

  const file = formData.get("file") as File;
  const styleTag = formData.get("styleTag") as string | null;

  if (!file) return NextResponse.json({ error: "File required" }, { status: 400 });

  const ext = file.name.split(".").pop();
  const path = `portfolio/${crypto.randomUUID()}.${ext}`;

  const { error: uploadError } = await admin.storage
    .from("portfolio")
    .upload(path, file, { contentType: file.type });

  if (uploadError) return NextResponse.json({ error: uploadError.message }, { status: 500 });

  // Get max sort_order
  const { data: maxRow } = await supabase
    .from("portfolio_items")
    .select("sort_order")
    .order("sort_order", { ascending: false })
    .limit(1)
    .single();

  const sortOrder = (maxRow?.sort_order ?? -1) + 1;

  const { data, error } = await supabase
    .from("portfolio_items")
    .insert({ storage_path: path, style_tag: styleTag, sort_order: sortOrder })
    .select()
    .single();

  if (error) return NextResponse.json({ error: error.message }, { status: 500 });
  return NextResponse.json(data, { status: 201 });
}
```

- [ ] **Step 2: PATCH + DELETE individual item**

`src/app/api/admin/portfolio/[id]/route.ts`:
```ts
import { NextResponse } from "next/server";
import { createServerSupabaseClient } from "@/lib/supabase/server";
import { createAdminClient } from "@/lib/supabase/admin";
import { portfolioUpdateSchema } from "@/lib/validators";

export async function PATCH(request: Request, { params }: { params: { id: string } }) {
  const supabase = await createServerSupabaseClient();
  const body = await request.json();
  const parsed = portfolioUpdateSchema.safeParse(body);

  if (!parsed.success) return NextResponse.json({ error: parsed.error.flatten() }, { status: 400 });

  const updates: Record<string, unknown> = {};
  if (parsed.data.styleTag !== undefined) updates.style_tag = parsed.data.styleTag;
  if (parsed.data.isVisible !== undefined) updates.is_visible = parsed.data.isVisible;

  const { data, error } = await supabase
    .from("portfolio_items")
    .update(updates)
    .eq("id", params.id)
    .select()
    .single();

  if (error) return NextResponse.json({ error: error.message }, { status: 500 });
  return NextResponse.json(data);
}

export async function DELETE(_request: Request, { params }: { params: { id: string } }) {
  const supabase = await createServerSupabaseClient();
  const admin = createAdminClient();

  const { data: item } = await supabase
    .from("portfolio_items")
    .select("storage_path")
    .eq("id", params.id)
    .single();

  if (item) {
    await admin.storage.from("portfolio").remove([item.storage_path]);
  }

  const { error } = await supabase.from("portfolio_items").delete().eq("id", params.id);
  if (error) return NextResponse.json({ error: error.message }, { status: 500 });

  return NextResponse.json({ success: true });
}
```

- [ ] **Step 3: Bulk reorder**

`src/app/api/admin/portfolio/reorder/route.ts`:
```ts
import { NextResponse } from "next/server";
import { createServerSupabaseClient } from "@/lib/supabase/server";
import { reorderSchema } from "@/lib/validators";

export async function PATCH(request: Request) {
  const supabase = await createServerSupabaseClient();
  const body = await request.json();
  const parsed = reorderSchema.safeParse(body);

  if (!parsed.success) return NextResponse.json({ error: parsed.error.flatten() }, { status: 400 });

  const updates = parsed.data.map((item) =>
    supabase
      .from("portfolio_items")
      .update({ sort_order: item.sort_order })
      .eq("id", item.id)
  );

  await Promise.all(updates);
  return NextResponse.json({ success: true });
}
```

- [ ] **Step 4: Commit**

```bash
git add src/app/api/admin/portfolio/ && git commit -m "feat: add admin portfolio API with upload, reorder, delete"
```

---

### Task 14: Admin Overview (Dashboard) page

**Files:**
- Create: `src/app/admin/(dashboard)/page.tsx`

- [ ] **Step 1: Write dashboard page**

```tsx
import { createServerSupabaseClient } from "@/lib/supabase/server";
import { StatCard } from "@/components/admin/stat-card";
import { StatusBadge } from "@/components/admin/status-badge";
import { Card, CardContent, CardHeader, CardTitle } from "@/components/ui/card";
import { Table, TableBody, TableCell, TableHead, TableHeader, TableRow } from "@/components/ui/table";
import { CalendarDays, Clock, DollarSign, BookOpen } from "lucide-react";

export default async function AdminOverviewPage() {
  const supabase = await createServerSupabaseClient();
  const today = new Date().toISOString().split("T")[0];

  // Today's appointments
  const { data: todayBookings } = await supabase
    .from("bookings")
    .select("*, services(name), availability_slots(date, start_time)")
    .eq("availability_slots.date", today)
    .neq("status", "CANCELLED")
    .order("availability_slots(start_time)");

  // Pending count
  const { count: pendingCount } = await supabase
    .from("bookings")
    .select("*", { count: "exact", head: true })
    .eq("status", "PENDING");

  // Monthly revenue
  const monthStart = `${today.substring(0, 7)}-01`;
  const { data: monthlyBookings } = await supabase
    .from("bookings")
    .select("services(price_from)")
    .in("payment_status", ["PAID", "DEPOSIT_PAID"])
    .gte("created_at", monthStart);

  const monthlyRevenue = (monthlyBookings ?? []).reduce(
    (sum, b) => sum + ((b.services as any)?.price_from ?? 0), 0
  );

  // Total bookings
  const { count: totalBookings } = await supabase
    .from("bookings")
    .select("*", { count: "exact", head: true });

  return (
    <div className="space-y-6">
      <div>
        <h1 className="text-2xl font-semibold tracking-tight">Overview</h1>
        <p className="text-muted-foreground text-sm">Your studio at a glance.</p>
      </div>

      <div className="grid grid-cols-2 gap-4 sm:grid-cols-4">
        <StatCard label="Today's Appointments" value={(todayBookings ?? []).length} icon={CalendarDays} />
        <StatCard label="Pending Confirmations" value={pendingCount ?? 0} icon={Clock} />
        <StatCard label="Monthly Revenue" value={`$${monthlyRevenue.toLocaleString()}`} icon={DollarSign} />
        <StatCard label="Total Bookings" value={totalBookings ?? 0} icon={BookOpen} />
      </div>

      <Card>
        <CardHeader>
          <CardTitle>Today&apos;s Appointments</CardTitle>
        </CardHeader>
        <CardContent className="p-0">
          <div className="overflow-x-auto">
            <Table>
              <TableHeader>
                <TableRow>
                  <TableHead>Time</TableHead>
                  <TableHead>Customer</TableHead>
                  <TableHead>Service</TableHead>
                  <TableHead>Status</TableHead>
                </TableRow>
              </TableHeader>
              <TableBody>
                {(todayBookings ?? []).length === 0 ? (
                  <TableRow>
                    <TableCell colSpan={4} className="text-center text-muted-foreground">
                      No appointments today.
                    </TableCell>
                  </TableRow>
                ) : (
                  (todayBookings ?? []).map((booking: any) => (
                    <TableRow key={booking.id}>
                      <TableCell className="font-mono text-sm">
                        {booking.availability_slots?.start_time?.slice(0, 5)}
                      </TableCell>
                      <TableCell className="font-medium">{booking.customer_name}</TableCell>
                      <TableCell>{booking.services?.name}</TableCell>
                      <TableCell><StatusBadge status={booking.status} /></TableCell>
                    </TableRow>
                  ))
                )}
              </TableBody>
            </Table>
          </div>
        </CardContent>
      </Card>
    </div>
  );
}
```

- [ ] **Step 2: Commit**

```bash
git add src/app/admin/\(dashboard\)/page.tsx && git commit -m "feat: add admin overview dashboard page"
```

---

### Task 15: Admin Appointments pages

**Files:**
- Create: `src/app/admin/(dashboard)/appointments/page.tsx`, `src/app/admin/(dashboard)/appointments/[id]/page.tsx`, `src/components/admin/image-lightbox.tsx`

- [ ] **Step 1: Appointments list page**

Build the table with status/service/date filters, using client-side fetching with `useEffect`. Include filter dropdowns, status badges, and link to detail view.

- [ ] **Step 2: Appointment detail page**

Server component that fetches booking + signed image URLs via `/api/admin/bookings/[id]`. Display customer info, tattoo details, reference images with lightbox, status actions (Confirm/Cancel/Complete buttons), notes field with save.

- [ ] **Step 3: Image lightbox component**

Simple overlay component: click thumbnail → full-size image overlay with close button.

- [ ] **Step 4: Commit**

```bash
git add src/app/admin/\(dashboard\)/appointments/ src/components/admin/image-lightbox.tsx && git commit -m "feat: add admin appointments list and detail pages"
```

---

### Task 16: Admin Schedule page

**Files:**
- Create: `src/app/admin/(dashboard)/schedule/page.tsx`, `src/components/admin/slot-manager.tsx`

- [ ] **Step 1: Schedule page with calendar**

Monthly calendar view. Dates with slots are highlighted. Click a date to open slot manager.

- [ ] **Step 2: Slot manager component**

Shows existing slots for selected date. Add new time slots via time input + Add button. Delete unbooked slots. Booked slots shown as occupied (non-deletable).

- [ ] **Step 3: Commit**

```bash
git add src/app/admin/\(dashboard\)/schedule/ src/components/admin/slot-manager.tsx && git commit -m "feat: add admin schedule management page"
```

---

### Task 17: Admin Services page

**Files:**
- Create: `src/app/admin/(dashboard)/services/page.tsx`, `src/components/admin/service-dialog.tsx`

- [ ] **Step 1: Services list page**

Table with name, description, duration, price range, active toggle. "Add Service" button opens dialog.

- [ ] **Step 2: Service dialog (add/edit)**

Dialog with form fields: name, description, duration (minutes), price from, price to, active toggle. Handles both create (POST) and edit (PATCH).

- [ ] **Step 3: Commit**

```bash
git add src/app/admin/\(dashboard\)/services/ src/components/admin/service-dialog.tsx && git commit -m "feat: add admin services management page"
```

---

### Task 18: Admin Portfolio page

**Files:**
- Create: `src/app/admin/(dashboard)/portfolio/page.tsx`, `src/components/admin/portfolio-grid.tsx`

- [ ] **Step 1: Portfolio page**

Upload button, filter by style tag, grid of images with visibility toggle and delete.

- [ ] **Step 2: Drag-and-drop grid**

Use `@dnd-kit/core` and `@dnd-kit/sortable` for reorder. On drop, call `PATCH /api/admin/portfolio/reorder`.

```bash
npm install @dnd-kit/core @dnd-kit/sortable @dnd-kit/utilities
```

- [ ] **Step 3: Commit**

```bash
git add src/app/admin/\(dashboard\)/portfolio/ src/components/admin/portfolio-grid.tsx && git commit -m "feat: add admin portfolio management with drag-and-drop"
```

---

### Task 19: Admin Insights page

**Files:**
- Create: `src/app/admin/(dashboard)/insights/page.tsx`

- [ ] **Step 1: Install charting library**

```bash
npm install recharts
```

- [ ] **Step 2: Insights page**

Server component that queries bookings aggregated by month. Renders:
- Bookings over time (line chart)
- Revenue over time (line chart)
- Bookings by service (bar chart)
- Stats cards: total bookings, total revenue, avg booking value, cancellation rate

- [ ] **Step 3: Commit**

```bash
git add src/app/admin/\(dashboard\)/insights/ && git commit -m "feat: add admin insights page with charts"
```

---

## Chunk 3: Public API Routes

### Task 20: Public Services API

**Files:**
- Create: `src/app/api/services/route.ts`

- [ ] **Step 1: GET active services**

```ts
import { NextResponse } from "next/server";
import { createServerSupabaseClient } from "@/lib/supabase/server";

export async function GET() {
  const supabase = await createServerSupabaseClient();
  const { data, error } = await supabase
    .from("services")
    .select("*")
    .eq("is_active", true)
    .order("created_at");

  if (error) return NextResponse.json({ error: error.message }, { status: 500 });
  return NextResponse.json(data);
}
```

- [ ] **Step 2: Commit**

```bash
git add src/app/api/services/route.ts && git commit -m "feat: add public services API"
```

---

### Task 21: Public Availability API

**Files:**
- Create: `src/app/api/availability/route.ts`, `src/app/api/availability/[date]/route.ts`

- [ ] **Step 1: GET dates with open slots (edge-cached 60s)**

`src/app/api/availability/route.ts`:
```ts
import { NextResponse } from "next/server";
import { createServerSupabaseClient } from "@/lib/supabase/server";

export const revalidate = 60;

export async function GET() {
  const supabase = await createServerSupabaseClient();
  const today = new Date().toISOString().split("T")[0];

  const { data, error } = await supabase
    .from("availability_slots")
    .select("date")
    .eq("is_booked", false)
    .gte("date", today)
    .order("date");

  if (error) return NextResponse.json({ error: error.message }, { status: 500 });

  const uniqueDates = [...new Set((data ?? []).map((s) => s.date))];
  return NextResponse.json(uniqueDates);
}
```

- [ ] **Step 2: GET open slots for a specific date**

`src/app/api/availability/[date]/route.ts`:
```ts
import { NextResponse } from "next/server";
import { createServerSupabaseClient } from "@/lib/supabase/server";

export const revalidate = 60;

export async function GET(_request: Request, { params }: { params: { date: string } }) {
  const supabase = await createServerSupabaseClient();

  const { data, error } = await supabase
    .from("availability_slots")
    .select("id, start_time")
    .eq("date", params.date)
    .eq("is_booked", false)
    .order("start_time");

  if (error) return NextResponse.json({ error: error.message }, { status: 500 });
  return NextResponse.json(data);
}
```

- [ ] **Step 3: Commit**

```bash
git add src/app/api/availability/ && git commit -m "feat: add public availability API with edge caching"
```

---

### Task 22: Public Bookings API

**Files:**
- Create: `src/app/api/bookings/route.ts`

- [ ] **Step 1: POST create booking with atomic slot lock + image move**

```ts
import { NextResponse } from "next/server";
import { createServerSupabaseClient } from "@/lib/supabase/server";
import { createAdminClient } from "@/lib/supabase/admin";
import { bookingSchema } from "@/lib/validators";
import { rateLimiter } from "@/lib/rate-limit";
import { resend } from "@/lib/resend";
import { headers } from "next/headers";

export async function POST(request: Request) {
  // Rate limit
  const headersList = await headers();
  const ip = headersList.get("x-forwarded-for") ?? "unknown";
  const { success } = await rateLimiter.limit(ip);
  if (!success) return NextResponse.json({ error: "Too many requests" }, { status: 429 });

  const supabase = await createServerSupabaseClient();
  const admin = createAdminClient();
  const body = await request.json();
  const parsed = bookingSchema.safeParse(body);

  if (!parsed.success) {
    return NextResponse.json({ error: parsed.error.flatten() }, { status: 400 });
  }

  const d = parsed.data;

  // Atomic slot lock
  const { data: lockedSlot, error: lockError } = await supabase.rpc("lock_slot", { slot_id: d.slotId });

  // Fallback if RPC not set up: direct conditional update
  if (lockError) {
    const { data: updated } = await supabase
      .from("availability_slots")
      .update({ is_booked: true })
      .eq("id", d.slotId)
      .eq("is_booked", false)
      .select("id")
      .single();

    if (!updated) {
      return NextResponse.json({ error: "Slot is no longer available" }, { status: 409 });
    }
  }

  // Create booking
  const { data: booking, error: bookingError } = await supabase
    .from("bookings")
    .insert({
      service_id: d.serviceId,
      slot_id: d.slotId,
      customer_name: d.customerName,
      customer_email: d.customerEmail,
      customer_phone: d.customerPhone,
      tattoo_description: d.tattooDescription,
      placement: d.placement,
      size: d.size,
      payment_type: d.paymentType,
      payment_status: d.paymentType === "IN_STORE" ? "UNPAID" : "UNPAID",
      stripe_payment_intent_id: d.stripePaymentIntentId ?? null,
    })
    .select()
    .single();

  if (bookingError) {
    return NextResponse.json({ error: bookingError.message }, { status: 500 });
  }

  // Move images from staging to bookings folder
  const { data: stagingFiles } = await admin.storage
    .from("booking-images")
    .list(`staging/${d.stagingKey}`);

  if (stagingFiles && stagingFiles.length > 0) {
    for (const file of stagingFiles) {
      const from = `staging/${d.stagingKey}/${file.name}`;
      const to = `bookings/${booking.id}/${file.name}`;

      await admin.storage.from("booking-images").move(from, to);
      await supabase
        .from("booking_images")
        .insert({ booking_id: booking.id, storage_path: to });
    }
  }

  // Send emails (fire-and-forget)
  const { data: slot } = await supabase
    .from("availability_slots")
    .select("date, start_time")
    .eq("id", d.slotId)
    .single();

  const { data: service } = await supabase
    .from("services")
    .select("name")
    .eq("id", d.serviceId)
    .single();

  try {
    // Customer confirmation
    await resend.emails.send({
      from: "Rowan Black Studio <bookings@yourdomain.com>",
      to: d.customerEmail,
      subject: "Booking Confirmed — Rowan Black Studio",
      html: `<h2>Thanks for booking, ${d.customerName}!</h2>
        <p><strong>Service:</strong> ${service?.name}</p>
        <p><strong>Date:</strong> ${slot?.date}</p>
        <p><strong>Time:</strong> ${slot?.start_time}</p>
        <p>We'll be in touch with more details soon.</p>`,
    });

    // Artist notification
    await resend.emails.send({
      from: "Booking System <bookings@yourdomain.com>",
      to: process.env.ARTIST_EMAIL!,
      subject: `New Booking: ${d.customerName} — ${service?.name}`,
      html: `<h2>New booking received</h2>
        <p><strong>Customer:</strong> ${d.customerName} (${d.customerEmail})</p>
        <p><strong>Service:</strong> ${service?.name}</p>
        <p><strong>Date:</strong> ${slot?.date} at ${slot?.start_time}</p>
        <p><strong>Description:</strong> ${d.tattooDescription}</p>
        <p><strong>Placement:</strong> ${d.placement}</p>
        <p><strong>Payment:</strong> ${d.paymentType}</p>`,
    });
  } catch {
    // Email failure should not fail the booking
  }

  return NextResponse.json(booking, { status: 201 });
}
```

- [ ] **Step 2: Commit**

```bash
git add src/app/api/bookings/route.ts && git commit -m "feat: add public booking creation API with slot locking and email"
```

---

### Task 23: Payments API (Stripe)

**Files:**
- Create: `src/app/api/payments/create-intent/route.ts`, `src/app/api/payments/webhook/route.ts`

- [ ] **Step 1: POST create-intent**

`src/app/api/payments/create-intent/route.ts`:
```ts
import { NextResponse } from "next/server";
import { createServerSupabaseClient } from "@/lib/supabase/server";
import { stripe } from "@/lib/stripe";
import { createIntentSchema } from "@/lib/validators";
import { rateLimiter } from "@/lib/rate-limit";
import { headers } from "next/headers";

export async function POST(request: Request) {
  const headersList = await headers();
  const ip = headersList.get("x-forwarded-for") ?? "unknown";
  const { success } = await rateLimiter.limit(ip);
  if (!success) return NextResponse.json({ error: "Too many requests" }, { status: 429 });

  const supabase = await createServerSupabaseClient();
  const body = await request.json();
  const parsed = createIntentSchema.safeParse(body);

  if (!parsed.success) {
    return NextResponse.json({ error: parsed.error.flatten() }, { status: 400 });
  }

  // Validate service exists
  const { data: service } = await supabase
    .from("services")
    .select("price_from")
    .eq("id", parsed.data.serviceId)
    .single();

  if (!service) return NextResponse.json({ error: "Service not found" }, { status: 404 });

  // Validate slot is available
  const { data: slot } = await supabase
    .from("availability_slots")
    .select("is_booked")
    .eq("id", parsed.data.slotId)
    .single();

  if (!slot) return NextResponse.json({ error: "Slot not found" }, { status: 404 });
  if (slot.is_booked) return NextResponse.json({ error: "Slot no longer available" }, { status: 409 });

  // Compute amount server-side
  let amountCents: number;
  if (parsed.data.paymentType === "DEPOSIT") {
    amountCents = Math.max(Math.round(Number(service.price_from) * 0.3 * 100), 5000); // min $50
  } else {
    amountCents = Math.round(Number(service.price_from) * 100);
  }

  if (amountCents < 50) {
    return NextResponse.json({ error: "Amount too low for online payment" }, { status: 400 });
  }

  const paymentIntent = await stripe.paymentIntents.create({
    amount: amountCents,
    currency: "usd",
    metadata: {
      serviceId: parsed.data.serviceId,
      slotId: parsed.data.slotId,
      paymentType: parsed.data.paymentType,
    },
  });

  return NextResponse.json({ clientSecret: paymentIntent.client_secret, paymentIntentId: paymentIntent.id });
}
```

- [ ] **Step 2: POST webhook**

`src/app/api/payments/webhook/route.ts`:
```ts
import { NextResponse } from "next/server";
import { stripe } from "@/lib/stripe";
import { createAdminClient } from "@/lib/supabase/admin";
import Stripe from "stripe";

export async function POST(request: Request) {
  const body = await request.text();
  const sig = request.headers.get("stripe-signature")!;

  let event: Stripe.Event;
  try {
    event = stripe.webhooks.constructEvent(body, sig, process.env.STRIPE_WEBHOOK_SECRET!);
  } catch {
    return NextResponse.json({ error: "Invalid signature" }, { status: 400 });
  }

  const supabase = createAdminClient();

  if (event.type === "payment_intent.succeeded") {
    const pi = event.data.object as Stripe.PaymentIntent;
    const paymentType = pi.metadata.paymentType;

    const newStatus = paymentType === "DEPOSIT" ? "DEPOSIT_PAID" : "PAID";

    await supabase
      .from("bookings")
      .update({ payment_status: newStatus })
      .eq("stripe_payment_intent_id", pi.id);
  }

  if (event.type === "payment_intent.payment_failed") {
    // Leave as UNPAID — no action needed
  }

  if (event.type === "charge.refunded") {
    const charge = event.data.object as Stripe.Charge;
    if (charge.payment_intent) {
      await supabase
        .from("bookings")
        .update({ payment_status: "REFUNDED" })
        .eq("stripe_payment_intent_id", charge.payment_intent as string);
    }
  }

  return NextResponse.json({ received: true });
}
```

- [ ] **Step 3: Commit**

```bash
git add src/app/api/payments/ && git commit -m "feat: add Stripe payment intent and webhook APIs"
```

---

## Chunk 4: Public Site

### Task 24: Public site layout + navbar

**Files:**
- Create: `src/components/public/navbar.tsx`, update `src/app/layout.tsx`

- [ ] **Step 1: Navbar component**

Dark, minimal navbar with logo text + nav links (Gallery, Services, Book Now CTA). Mobile hamburger menu.

- [ ] **Step 2: Update root layout**

Add Toaster, dark theme class on html. The public site uses a dark theme by default.

- [ ] **Step 3: Commit**

```bash
git add src/components/public/navbar.tsx src/app/layout.tsx && git commit -m "feat: add public site navbar and root layout"
```

---

### Task 25: Homepage

**Files:**
- Create: `src/app/page.tsx`, all `src/components/public/` section components

- [ ] **Step 1: Hero section** — Full-screen dark hero with artist name, tagline, CTA. Framer Motion fade-in.

- [ ] **Step 2: Meet the Artist section** — Photo placeholder + bio text, two-column layout.

- [ ] **Step 3: Portfolio Preview section** — Grid of images fetched from portfolio API (visible items only, limit 6). Link to `/gallery`.

- [ ] **Step 4: Services section** — Four service cards from API. Each shows name, description, duration, price range.

- [ ] **Step 5: Process section** — "Idea → Ink" 4-step numbered section with icons and descriptions.

- [ ] **Step 6: FAQ section** — Accordion using shadcn Accordion component. 5-6 hardcoded questions.

- [ ] **Step 7: Quote block** — Full-width typographic quote.

- [ ] **Step 8: CTA Footer + Footer** — "Let's Create Something Permanent" CTA + footer with nav links, social, contact.

- [ ] **Step 9: Assemble homepage** — Import all sections into `page.tsx`.

- [ ] **Step 10: Commit**

```bash
git add src/app/page.tsx src/components/public/ && git commit -m "feat: add public homepage with all sections"
```

---

### Task 26: Gallery page

**Files:**
- Create: `src/app/gallery/page.tsx`

- [ ] **Step 1: Gallery page**

Server component. Fetch visible portfolio items from Supabase. Render masonry-style grid. Filter by style tag. Click to enlarge.

- [ ] **Step 2: Commit**

```bash
git add src/app/gallery/ && git commit -m "feat: add public gallery page"
```

---

### Task 27: Services page

**Files:**
- Create: `src/app/services/page.tsx`

- [ ] **Step 1: Services listing page**

Server component. Fetch active services. Display cards with description, duration, price range, CTA to book.

- [ ] **Step 2: Commit**

```bash
git add src/app/services/ && git commit -m "feat: add public services page"
```

---

### Task 28: Booking wizard

**Files:**
- Create: `src/app/book/page.tsx`, all `src/components/booking/` step components

- [ ] **Step 1: Booking wizard container**

`src/components/booking/booking-wizard.tsx` — manages current step (1-5), shared form state, step navigation with progress indicator.

- [ ] **Step 2: Step 1 — Select Service**

`src/components/booking/step-service.tsx` — Fetch services, display as selectable cards with duration and price.

- [ ] **Step 3: Step 2 — Pick Date & Time**

`src/components/booking/step-datetime.tsx` — Calendar showing available dates (from `/api/availability`). On date click, fetch slots for that date. Select a time slot.

- [ ] **Step 4: Step 3 — Your Details + Reference Images**

`src/components/booking/step-details.tsx` — Form: name, email, phone, tattoo description, placement, size. Image upload (max 5, max 10MB each). Upload to `staging/{uuid}/` in Supabase Storage. Generate `stagingKey` via `crypto.randomUUID()`.

- [ ] **Step 5: Step 4 — Payment**

`src/components/booking/step-payment.tsx` — Three options: Pay Deposit, Pay Full, Pay In Store. For online payments, call `/api/payments/create-intent`, use Stripe Elements to collect card. Store `paymentIntentId` in state. Skip step entirely for IN_STORE.

```bash
npm install @stripe/react-stripe-js
```

- [ ] **Step 6: Step 5 — Confirmation**

`src/components/booking/step-confirmation.tsx` — Review summary. Submit button calls `POST /api/bookings`. Handle 409 (slot taken) gracefully. Show success state.

- [ ] **Step 7: Wire up book page**

`src/app/book/page.tsx` — Render `<BookingWizard />`.

- [ ] **Step 8: Commit**

```bash
git add src/app/book/ src/components/booking/ && git commit -m "feat: add multi-step booking wizard with Stripe payments"
```

---

## Chunk 5: Final Integration & Polish

### Task 29: Supabase Storage buckets setup

- [ ] **Step 1: Document bucket configuration**

Two buckets needed in Supabase dashboard:
- `booking-images` — private bucket (signed URLs for admin access)
- `portfolio` — public bucket

File upload constraints (set in bucket policies):
- Max 10MB per file
- Accepted MIME: `image/jpeg`, `image/png`, `image/webp`

- [ ] **Step 2: Commit any config/docs**

---

### Task 30: Staging cleanup Edge Function

- [ ] **Step 1: Document the Edge Function**

Supabase Edge Function (deployed separately) that runs on cron every hour. Deletes all files under `staging/` in the `booking-images` bucket that are older than 24 hours.

```ts
// supabase/functions/cleanup-staging/index.ts
import { createClient } from "https://esm.sh/@supabase/supabase-js";

Deno.serve(async () => {
  const supabase = createClient(
    Deno.env.get("SUPABASE_URL")!,
    Deno.env.get("SUPABASE_SERVICE_ROLE_KEY")!
  );

  const cutoff = new Date(Date.now() - 24 * 60 * 60 * 1000).toISOString();

  const { data: files } = await supabase.storage
    .from("booking-images")
    .list("staging", { limit: 1000 });

  if (!files) return new Response("No files");

  // List subdirectories and their files
  for (const dir of files) {
    const { data: subFiles } = await supabase.storage
      .from("booking-images")
      .list(`staging/${dir.name}`);

    if (subFiles && subFiles.length > 0) {
      const old = subFiles.filter((f) => f.created_at && f.created_at < cutoff);
      if (old.length > 0) {
        const paths = old.map((f) => `staging/${dir.name}/${f.name}`);
        await supabase.storage.from("booking-images").remove(paths);
      }
    }
  }

  return new Response("OK");
});
```

- [ ] **Step 2: Commit**

```bash
git add supabase/functions/ && git commit -m "feat: add staging cleanup edge function"
```

---

### Task 31: Final wiring and smoke test

- [ ] **Step 1: Verify all environment variables are set in `.env.local`**
- [ ] **Step 2: Run `npm run build` — fix any type errors**
- [ ] **Step 3: Run dev server and manually test:**
  - Public homepage loads
  - Gallery shows portfolio items
  - Booking flow completes (all 5 steps)
  - Admin login works
  - Admin dashboard shows stats
  - Admin can manage services, schedule, portfolio, appointments
- [ ] **Step 4: Final commit**

```bash
git add -A && git commit -m "chore: final wiring and build fixes"
```

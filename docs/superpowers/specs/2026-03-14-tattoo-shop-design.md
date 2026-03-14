# Tattoo Shop — Design Spec
**Date:** 2026-03-14
**Status:** Approved

---

## 1. Overview

A full-stack tattoo studio website for a single artist ("Rowan Black") with:
- A dark, high-end public-facing site with online booking
- An admin panel for the artist to manage everything

---

## 2. Tech Stack

| Concern | Tool |
|---------|------|
| Framework | Next.js 14 App Router |
| Database | Supabase (PostgreSQL) |
| Auth | Supabase Auth (single admin account) |
| File Storage | Supabase Storage (reference images, portfolio photos) |
| Payments | Stripe (optional at booking — online or pay in-store) |
| Styling | Tailwind CSS + shadcn/ui |
| Animations | Framer Motion |
| Font | Plus Jakarta Sans (admin) + display font (public site) |
| Icons | Lucide React |
| Toasts | Sonner |
| Email | Resend (booking confirmations + admin notifications) |

---

## 3. Public Site

### 3.1 Pages

| Route | Page |
|-------|------|
| `/` | Homepage |
| `/gallery` | Full portfolio |
| `/services` | Services listing |
| `/book` | Multi-step booking form |

### 3.2 Homepage Sections (in order)

1. **Hero** — Full-screen dark hero with artist name, tagline, and CTA to book
2. **Meet the Artist** — Artist photo, short bio, personality/accolades
3. **Portfolio Preview** — Curated gallery grid (links to `/gallery`)
4. **Services** — Four service cards (Custom, Touch-up, Consultation, Flash)
5. **Process (Idea → Ink)** — 4-step numbered process section
6. **FAQ** — Accordion-style, 5–6 common questions
7. **Quote/Pull** — Full-width typographic quote block
8. **CTA Footer** — "Let's Create Something Permanent" + booking link
9. **Footer** — Nav links, social links, contact info

### 3.3 Booking Flow (Multi-Step)

**Step 1 — Select Service**
- Custom Tattoo / Touch-up / Consultation / Flash Tattoo
- Each card shows estimated duration and price range

**Step 2 — Pick Date & Time**
- Calendar shows only dates with available slots (fetched from API)
- On date select, available time slots for that date are shown
- Only open (non-booked) slots returned from backend

**Step 3 — Your Details + Reference Images**
- Full name, email (validated format), phone
- Tattoo idea / description (textarea)
- Placement on body, approximate size
- Reference image upload (max 5 images, each max 10MB, accepted: `image/jpeg`, `image/png`, `image/webp`)
- Images are uploaded to a **staging path** in Supabase Storage keyed by a client-generated UUID (`staging/{uuid}/{filename}`). This UUID is submitted with the booking in Step 5 to link images to the created booking row.
- `stagingKey` UUIDs are generated client-side (crypto.randomUUID()) at the start of Step 3 and are single-use — never reused across booking attempts.
- Abandoned staging uploads are cleaned up by a Supabase Edge Function running on a **cron every hour**, deleting all files under `staging/` older than **24 hours**. If the copy-to-`bookings/{id}/` succeeds but the staging delete fails, the file temporarily exists in both locations and will be removed by the next cleanup run — this is acceptable and no rollback is needed.

**Step 4 — Payment**
- Option A: Pay **deposit** online via Stripe (deposit = 30% of `price_from`, minimum $50)
- Option B: Pay **full amount** online via Stripe (uses `price_from` as the charge amount)
- Option C: Pay **in store** (skip Stripe entirely; Step 4 is skipped; `stripePaymentIntentId` will be NULL)
- For Options A and B: `POST /api/payments/create-intent` is called with `{ serviceId, slotId, paymentType: "DEPOSIT" | "FULL" }`. The server **validates** that the service exists, that the slot is still available (`is_booked = false`), and computes the correct amount server-side (never trusts client-provided amount). If the computed amount is below Stripe's minimum ($0.50), the endpoint returns 400 — services with `price_from = 0` are not bookable via online payment (IN_STORE only). Returns `client_secret`. The `paymentIntentId` is stored in component state.

**Step 5 — Confirmation**
- The booking is created via `POST /api/bookings` with:
  - All form data
  - The `stagingKey` (UUID from Step 3) to link images
  - The `stripePaymentIntentId` (if online payment was chosen)
  - The `paymentIntent` field: `DEPOSIT | FULL | IN_STORE`
- Server handler moves images from `staging/{uuid}/` to `bookings/{bookingId}/` in Supabase Storage
- Booking is created with status `PENDING`
- Slot is marked `is_booked = true` via a conditional `UPDATE ... WHERE is_booked = false RETURNING id`; if 0 rows are returned, a 409 Conflict is returned to the client (slot was taken)
- **Two emails sent via Resend:**
  1. Customer confirmation email (booking summary, date/time, service)
  2. Artist notification email (new booking alert with all customer details)

---

## 4. Admin Panel

### 4.1 Auth

- Single admin account via Supabase Auth (email + password)
- Login page at `/admin/login`
- All `/admin/*` routes protected by Next.js middleware — redirect to `/admin/login` if unauthenticated

### 4.2 Routes & Sidebar Nav

| Route | Nav Label | Purpose |
|-------|-----------|---------|
| `/admin` | Overview | Dashboard with stats and today's appointments |
| `/admin/appointments` | Appointments | Full bookings list with filters |
| `/admin/appointments/[id]` | — | Booking detail view |
| `/admin/schedule` | Schedule | Set available dates and time slots |
| `/admin/services` | Services | Manage service offerings |
| `/admin/portfolio` | Portfolio | Upload and manage gallery photos |
| `/admin/insights` | Insights | Analytics: bookings, revenue, trends |

### 4.3 Overview (Dashboard)

- KPI cards: Today's Appointments, Pending Confirmations, Monthly Revenue, Total Bookings
- Today's appointment list (name, time, service, status)
- Quick-confirm pending bookings inline

### 4.4 Appointments

**List view:**
- Table: Customer name, service, date/time, status badge, payment status, actions
- Filters: status (PENDING / CONFIRMED / COMPLETED / CANCELLED), service, date range

**Status badge colors** (extends the base StatusBadge map):
| Status | Classes |
|--------|---------|
| `PENDING` | `bg-amber-500/15 text-amber-700 border-amber-500/25` |
| `CONFIRMED` | `bg-emerald-500/15 text-emerald-700 border-emerald-500/25` |
| `COMPLETED` | `bg-emerald-500/15 text-emerald-700 border-emerald-500/25` |
| `CANCELLED` | `bg-red-500/15 text-red-700 border-red-500/25` |

**Detail view (`/admin/appointments/[id]`):**
- Customer info, booking details, tattoo description, placement, size
- Reference image viewer (thumbnails → lightbox); images fetched via **signed URLs with 1-hour expiry**. The admin detail page regenerates signed URLs on load; stale links are refreshed on revisit.
- Status actions: Confirm / Cancel / Mark Complete
  - On **Cancel**: slot's `is_booked` is reset to `false` (slot becomes available again)
  - On **Confirm** or **Complete**: slot remains `is_booked = true`
- Notes field (internal artist notes)
- Payment status (paid online / deposit paid / pay in-store)

### 4.5 Schedule

- Calendar UI (monthly view)
- Click a date to open a slot manager for that day
- Add time slots freely (e.g., 10:00, 11:30, 14:00)
- Remove unbooked slots at any time (booked slots cannot be deleted)
- Slots booked by customers are shown as occupied
- **v1 scope:** Individual slot add/remove only. Bulk copy and recurring weekly template are **out of scope for v1**.

### 4.6 Services

- List of services with name, description, duration, price range, active/inactive toggle
- Add / Edit via Dialog modal
- Inactive services are hidden from the public booking form

### 4.7 Portfolio

- Grid of uploaded photos
- Upload new photos (Supabase Storage, public bucket)
- Tag photos by style (blackwork, realism, neo-trad, flash, etc.)
- Reorder via drag-and-drop — on drop, a **bulk PATCH** (`PATCH /api/admin/portfolio/reorder`) is called with an array of `{ id, sort_order }` pairs
- Delete photos
- Toggle visibility (public / hidden)

### 4.8 Insights

- Bookings over time (line chart — monthly)
- Revenue over time (line chart — monthly)
- Bookings by service (bar or donut chart)
- Stats: total bookings, total revenue, avg booking value, cancellation rate

---

## 5. Database Schema (Supabase PostgreSQL)

### `services`
| Column | Type | Notes |
|--------|------|-------|
| id | uuid PK | |
| name | text | e.g., "Custom Tattoo" |
| description | text | |
| duration_minutes | int | |
| price_from | numeric | |
| price_to | numeric | nullable |
| is_active | boolean | default true |
| created_at | timestamptz | |
| updated_at | timestamptz | updated via trigger |

### `availability_slots`
| Column | Type | Notes |
|--------|------|-------|
| id | uuid PK | |
| date | date | |
| start_time | time | |
| is_booked | boolean | default false |
| created_at | timestamptz | |
| updated_at | timestamptz | updated via trigger |

**Constraint:** `UNIQUE (date, start_time)` — prevents duplicate slots for the same time.

### `bookings`
| Column | Type | Notes |
|--------|------|-------|
| id | uuid PK | |
| service_id | uuid FK → services | |
| slot_id | uuid FK → availability_slots | |
| customer_name | text | |
| customer_email | text | validated format at API layer + CHECK constraint |
| customer_phone | text | |
| tattoo_description | text | |
| placement | text | |
| size | text | |
| status | enum | PENDING / CONFIRMED / COMPLETED / CANCELLED |
| payment_type | enum | DEPOSIT / FULL / IN_STORE (customer's stated intent at booking) |
| payment_status | enum | UNPAID / DEPOSIT_PAID / PAID / REFUNDED |
| stripe_payment_intent_id | text | nullable; NULL for IN_STORE bookings; set for DEPOSIT or FULL |
| admin_notes | text | nullable |
| created_at | timestamptz | |
| updated_at | timestamptz | updated via trigger |

### `booking_images`
| Column | Type | Notes |
|--------|------|-------|
| id | uuid PK | |
| booking_id | uuid FK → bookings | |
| storage_path | text | Final path: `bookings/{bookingId}/{filename}` |
| created_at | timestamptz | |

### `portfolio_items`
| Column | Type | Notes |
|--------|------|-------|
| id | uuid PK | |
| storage_path | text | Public bucket path |
| style_tag | text | nullable |
| sort_order | int | |
| is_visible | boolean | default true |
| created_at | timestamptz | |
| updated_at | timestamptz | updated via trigger |

**Note:** All mutable tables use a `updated_at` trigger: `CREATE TRIGGER set_updated_at BEFORE UPDATE ON <table> FOR EACH ROW EXECUTE FUNCTION update_updated_at_column();`

---

## 6. API Routes

### Public (no auth)

| Method | Route | Purpose |
|--------|-------|---------|
| GET | `/api/availability` | Dates that have at least one open slot — edge-cached 60s TTL |
| GET | `/api/availability/[date]` | Open (non-booked) time slots for a date — edge-cached 60s TTL |
| GET | `/api/services` | Active services only |
| POST | `/api/bookings` | Create booking; links staging images; atomic slot lock |
| POST | `/api/payments/create-intent` | Validates serviceId + slotId server-side; computes amount server-side; creates Stripe PaymentIntent; returns `client_secret` |
| POST | `/api/payments/webhook` | Stripe signature verified; `payment_intent.succeeded` → set `payment_status` to `DEPOSIT_PAID` or `PAID`; `payment_intent.payment_failed` → leave `PENDING`; `charge.refunded` → set `payment_status` to `REFUNDED` |

**Rate limiting:** `POST /api/bookings` and `POST /api/payments/create-intent` are protected by IP-based rate limiting (Upstash Redis + `@upstash/ratelimit`): max 5 requests/minute per IP → 429. GET availability endpoints use edge caching instead of rate limiting.

**Input validation:** All public POST endpoints validate input with Zod schemas. `customer_email` validated as RFC 5321 format before insertion.

**File upload constraints (enforced server-side and in Supabase Storage bucket policy):**
- Max 5 images per booking
- Max 10MB per image
- Accepted MIME types: `image/jpeg`, `image/png`, `image/webp`

### Admin (Supabase session required — middleware-protected)

| Method | Route | Purpose |
|--------|-------|---------|
| GET | `/api/admin/bookings` | List all bookings (filterable) |
| GET | `/api/admin/bookings/[id]` | Get booking detail + signed image URLs (1h expiry) |
| PATCH | `/api/admin/bookings/[id]` | Update status / notes; on CANCELLED resets slot `is_booked = false` |
| GET | `/api/admin/schedule` | List all slots |
| POST | `/api/admin/schedule` | Add a slot (enforces unique constraint) |
| DELETE | `/api/admin/schedule/[id]` | Delete slot only if `is_booked = false`; else 409 |
| GET | `/api/admin/services` | List all services |
| POST | `/api/admin/services` | Create service |
| PATCH | `/api/admin/services/[id]` | Update service |
| DELETE | `/api/admin/services/[id]` | Delete service |
| GET | `/api/admin/portfolio` | List all portfolio items |
| POST | `/api/admin/portfolio` | Upload photo to public bucket |
| PATCH | `/api/admin/portfolio/[id]` | Update tag / visibility |
| PATCH | `/api/admin/portfolio/reorder` | Bulk update `sort_order` (body: `[{ id, sort_order }]`) |
| DELETE | `/api/admin/portfolio/[id]` | Delete photo + remove from storage |

---

## 7. Admin Design System

Follows the conventions from `docs/ADMIN-DESIGN-SYSTEM.md`:
- shadcn/ui components (Card, Button, Table, Dialog, Badge, Select, Input, Textarea)
- Tailwind semantic tokens — no hardcoded colors
- Custom `StatusBadge` extended with `PENDING / CONFIRMED / COMPLETED / CANCELLED` mappings
- Sonner toasts for all action feedback
- Lucide React icons (`h-4 w-4` in buttons, `h-5 w-5` in stat cards)
- Dark sidebar, `md:w-56`, fixed
- Page layout: `space-y-6`, card content `space-y-4`, field groups `space-y-1.5`

---

## 8. Key Constraints & Decisions

| Concern | Decision |
|---------|---------|
| Slot double-booking | Conditional `UPDATE availability_slots SET is_booked = true WHERE id = $1 AND is_booked = false RETURNING id`; 0 rows → 409 Conflict |
| Reference images before booking | Uploaded to `staging/{uuid}/`; booking creation moves them to `bookings/{id}/`; cron cleanup Edge Function (every hour, deletes files older than 24h) removes orphans; dual-existence on partial failure is acceptable — cleanup handles it |
| Signed URL expiry | 1 hour; regenerated on each admin detail page load |
| Deposit amount | 30% of `price_from`, minimum $50; computed server-side — never trusted from client |
| Slot on cancellation | `is_booked` reset to `false` — slot becomes bookable again |
| Rate limiting | Upstash Redis; 5 req/min/IP on POST booking + POST payment-intent; GET availability uses edge cache (60s TTL) |
| Email on new booking | Both customer (confirmation) and artist (notification) receive emails via Resend |
| `payment_type` column name | Named `payment_type` (not `payment_intent`) to avoid confusion with Stripe's PaymentIntent object |
| IN_STORE payment status | Bookings with `payment_type = IN_STORE` start with `payment_status = UNPAID`; admin manually marks as `PAID` after receiving payment in store |
| Webhook events handled | `payment_intent.succeeded` → `DEPOSIT_PAID` or `PAID`; `payment_intent.payment_failed` → remain `PENDING`; `charge.refunded` → set `REFUNDED` |
| Free services + online payment | Services with `price_from = 0` are not bookable via online payment (IN_STORE only); `create-intent` returns 400 if computed amount < $0.50 |
| IN_STORE `stripePaymentIntentId` | NULL — Step 4 is skipped for IN_STORE bookings |
| `staging/{uuid}` key uniqueness | Generated via `crypto.randomUUID()` client-side at Step 3; single-use, never reused |

---

## 9. Out of Scope (v1)

- Customer accounts / login
- SMS notifications
- Multi-artist support
- Waitlist / cancellation auto-notifications to customer
- Gift cards or vouchers
- Bulk schedule copy / recurring weekly templates
- Recurring/subscription bookings

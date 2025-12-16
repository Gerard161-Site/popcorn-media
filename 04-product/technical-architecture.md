# Technical Architecture

**Popcorn Media Platform - System Design & Infrastructure**

This document provides a comprehensive overview of Popcorn Media's technical architecture, covering the tech stack, system design, data models, infrastructure, and security considerations.

---

## Table of Contents

1. [Architecture Overview](#architecture-overview)
2. [Tech Stack](#tech-stack)
3. [Multi-Tenant Architecture](#multi-tenant-architecture)
4. [Database Schema](#database-schema)
5. [Authentication & Authorization](#authentication--authorization)
6. [File Storage & Media Management](#file-storage--media-management)
7. [External Integrations](#external-integrations)
8. [API Architecture](#api-architecture)
9. [Frontend Architecture](#frontend-architecture)
10. [Deployment & Infrastructure](#deployment--infrastructure)
11. [Security](#security)
12. [Monitoring & Logging](#monitoring--logging)
13. [Performance Optimization](#performance-optimization)
14. [Scalability Considerations](#scalability-considerations)

---

## Architecture Overview

### High-Level Architecture

```
┌─────────────────────────────────────────────────────────────────┐
│                         User Layer                               │
├─────────────────────────────────────────────────────────────────┤
│  Tenant Admins  │  Super Admins  │  End Users (Patients)       │
└────────┬──────────────────┬─────────────────────┬──────────────┘
         │                  │                     │
         ▼                  ▼                     ▼
┌─────────────────────────────────────────────────────────────────┐
│                     Next.js 14 Frontend                          │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐         │
│  │  App Router  │  │  React 18    │  │  Tailwind    │         │
│  │  (SSR/CSR)   │  │  Components  │  │  CSS         │         │
│  └──────────────┘  └──────────────┘  └──────────────┘         │
└────────┬─────────────────────────────────────────────┬──────────┘
         │                                             │
         ▼                                             ▼
┌─────────────────────────────────────┐  ┌───────────────────────┐
│    API Routes (Next.js Backend)     │  │  Template Engine      │
│  ┌────────────────────────────────┐ │  │  ┌─────────────────┐ │
│  │  /api/tenant-admin/*           │ │  │  │  5 Templates    │ │
│  │  /api/super-admin/*            │ │  │  │  Dynamic Theme  │ │
│  │  /api/consultation/*           │ │  │  │  CSS Variables  │ │
│  │  /api/onboarding               │ │  │  └─────────────────┘ │
│  └────────────────────────────────┘ │  └───────────────────────┘
└────────┬────────────────────────────┘
         │
         ▼
┌─────────────────────────────────────────────────────────────────┐
│                      Data & Services Layer                       │
├────────────────────┬─────────────────┬──────────────────────────┤
│  PostgreSQL        │  AWS S3         │  Dr. Green API           │
│  (Prisma ORM)      │  (File Storage) │  (External Service)      │
│  ┌──────────────┐  │  ┌───────────┐  │  ┌────────────────────┐ │
│  │  Tenants     │  │  │  Logos    │  │  │  Product Catalog   │ │
│  │  Users       │  │  │  Hero Img │  │  │  Order Fulfillment │ │
│  │  Products    │  │  │  Videos   │  │  │  Prescription API  │ │
│  │  Orders      │  │  └───────────┘  │  └────────────────────┘ │
│  │  AuditLogs   │  │                 │                           │
│  │  Webhooks    │  │                 │                           │
│  └──────────────┘  │                 │                           │
└────────────────────┴─────────────────┴──────────────────────────┘
```

### Key Architectural Decisions

**1. Monolithic Next.js Application**
- **Choice:** Single Next.js app with App Router (not microservices)
- **Rationale:**
  - Faster development velocity for early-stage startup
  - Simpler deployment and debugging
  - Built-in SSR/SSG for SEO optimization
  - Can migrate to microservices post-PMF if needed

**2. Multi-Tenant Single-Database**
- **Choice:** All tenants share one PostgreSQL database (vs. database-per-tenant)
- **Rationale:**
  - Cost-effective for 250-850 tenants (Year 1-3 projections)
  - Easier backups, migrations, and schema updates
  - Row-level security via `tenantId` foreign key
  - Can shard database if >10,000 tenants

**3. Path-Based Routing (Primary)**
- **Choice:** `/store/{slug}` instead of subdomains as primary routing method
- **Rationale:**
  - Avoids DNS propagation delays and wildcard SSL complexity
  - Simpler local development and testing
  - Custom domains (Pro Plan) still supported as secondary method
  - SEO-friendly URLs

**4. Serverless Deployment**
- **Choice:** Vercel/Netlify serverless functions (vs. self-hosted EC2/Kubernetes)
- **Rationale:**
  - Auto-scaling for traffic spikes (product launches, promotions)
  - Zero DevOps overhead (managed infrastructure)
  - Edge network for global CDN (fast page loads in Portugal, UK, Thailand, etc.)
  - Cost-effective at <1M requests/month

---

## Tech Stack

### Frontend

| Technology | Version | Purpose |
|-----------|---------|---------|
| **Next.js** | 14.2.28 | React framework with App Router, SSR, API routes |
| **React** | 18.2.0 | UI library for components |
| **TypeScript** | 5.2.2 | Type safety, improved DX |
| **Tailwind CSS** | 3.3.3 | Utility-first CSS framework |
| **ShadCN UI** | Latest | Pre-built accessible components (Button, Card, Dialog, etc.) |
| **Lucide React** | 0.446.0 | Icon library (modern alternative to Font Awesome) |
| **Framer Motion** | 10.18.0 | Animations (hero sections, page transitions) |
| **React Hook Form** | 7.53.0 | Form validation (consultation questionnaire, onboarding) |
| **Zod** | 3.23.8 | Schema validation (API requests, forms) |
| **Sonner** | 1.5.0 | Toast notifications (success, error messages) |

### Backend

| Technology | Version | Purpose |
|-----------|---------|---------|
| **Next.js API Routes** | 14.2.28 | Backend API endpoints (RESTful) |
| **NextAuth.js** | 4.24.11 | Authentication (email/password, sessions) |
| **Prisma ORM** | 6.7.0 | Database ORM (type-safe queries, migrations) |
| **PostgreSQL** | Latest | Relational database (Vercel Postgres or self-hosted) |
| **bcryptjs** | 2.4.3 | Password hashing (PBKDF2 algorithm) |
| **jose** | 5.x | JWT signing and verification (NextAuth dependency) |

### Infrastructure & DevOps

| Technology | Version | Purpose |
|-----------|---------|---------|
| **Vercel** | Latest | Hosting platform (serverless functions, CDN, CI/CD) |
| **AWS S3** | - | Object storage (logos, hero images, videos) |
| **GitHub** | - | Version control, CI/CD via GitHub Actions |
| **Playwright** | Latest | End-to-end testing (auth, onboarding, consultation flows) |

### External Services

| Service | Purpose |
|---------|---------|
| **Dr. Green API** | Product catalog, order fulfillment, prescription approval |
| **Namecheap API** | (Planned Q3 2025) Automatic subdomain/custom domain provisioning |
| **Stripe** | (Planned Q2 2025) Subscription billing management |

---

## Multi-Tenant Architecture

### Tenant Isolation Strategy

**Database-Level Isolation:**
- All tenant data includes `tenantId` foreign key
- Application enforces tenant filtering in every query:
  ```typescript
  const products = await prisma.product.findMany({
    where: { tenantId: session.user.tenantId } // Always filter by tenant
  });
  ```
- Prisma middleware (future enhancement) can auto-inject `tenantId` globally

**Request-Level Tenant Detection:**
- **Method 1: Path-Based (Primary)** - `/store/{slug}` → Middleware extracts `{slug}`, sets `x-tenant-slug` header
- **Method 2: Subdomain** - `{slug}.budstack.to` → Middleware parses subdomain
- **Method 3: Custom Domain** - `customdomain.com` → Database lookup via `customDomain` field

**Tenant Resolution Flow:**

```typescript
// middleware.ts (simplified)
export function middleware(request: NextRequest) {
  const pathname = request.nextUrl.pathname;
  
  // Method 1: Path-based (/store/{slug})
  if (pathname.startsWith('/store/')) {
    const slug = pathname.split('/')[2];
    const response = NextResponse.next();
    response.headers.set('x-tenant-slug', slug);
    return response;
  }
  
  // Method 2: Subdomain
  const host = request.headers.get('host');
  if (host?.includes('.budstack.to') && !host.startsWith('www')) {
    const subdomain = host.split('.')[0];
    const response = NextResponse.next();
    response.headers.set('x-tenant-slug', subdomain);
    return response;
  }
  
  // Method 3: Custom domain (lookup required)
  const tenant = await prisma.tenant.findFirst({
    where: { customDomain: host }
  });
  if (tenant) {
    const response = NextResponse.next();
    response.headers.set('x-tenant-slug', tenant.subdomain);
    return response;
  }
  
  return NextResponse.next();
}
```

**Template Rendering:**
- Each tenant selects a template slug (e.g., `healing-buds-video`, `gta-cannabis`)
- `/store/[slug]/page.tsx` dynamically imports template component:
  ```typescript
  switch (tenant.templateSlug) {
    case 'healing-buds-video':
      return <HealingBudsVideoTemplate tenant={tenant} />;
    case 'gta-cannabis':
      return <GTACannabisTemplate tenant={tenant} />;
    // ... other templates
  }
  ```

### Tenant Data Isolation

**Strict Isolation (No Cross-Tenant Access):**
- Tenant A cannot access Tenant B's data
- Enforced at application layer (every query filters by `tenantId`)
- Future enhancement: PostgreSQL Row-Level Security (RLS) policies

**Shared Resources:**
- **Templates:** All tenants can use the same templates (no tenant-specific templates)
- **Dr. Green Products:** Product catalog is global (fetched from Dr. Green API, not tenant-specific)
- **System Settings:** Platform-wide configurations (e.g., Dr. Green API key, AWS S3 credentials)

---

## Database Schema

### Core Models

```prisma
// schema.prisma (simplified)

model Tenant {
  id              String   @id @default(cuid())
  businessName    String
  subdomain       String   @unique
  customDomain    String?  @unique
  country         String
  nftTokenId      String   @unique
  templateSlug    String   @default("healing-buds-video")
  primaryColor    String   @default("#16a34a")
  fontFamily      String   @default("Inter")
  logoUrl         String?
  heroImageUrl    String?
  heroVideoUrl    String?
  heroType        String   @default("image") // "image" | "video"
  isActive        Boolean  @default(true)
  createdAt       DateTime @default(now())
  updatedAt       DateTime @updatedAt
  
  users           User[]
  orders          Order[]
  auditLogs       AuditLog[]
  webhooks        Webhook[]
  consultations   ConsultationQuestionnaire[]
}

model User {
  id         String   @id @default(cuid())
  email      String   @unique
  password   String   // bcrypt hashed
  name       String?
  role       Role     @default(TENANT_ADMIN)
  tenantId   String?
  tenant     Tenant?  @relation(fields: [tenantId], references: [id])
  createdAt  DateTime @default(now())
  updatedAt  DateTime @updatedAt
  
  auditLogs  AuditLog[]
}

enum Role {
  SUPER_ADMIN      // Platform admin (full access)
  TENANT_ADMIN     // Dispensary owner/manager
  SUPPORT_AGENT    // Read-only access to orders/customers
}

model Order {
  id               String   @id @default(cuid())
  tenantId         String
  tenant           Tenant   @relation(fields: [tenantId], references: [id])
  drGreenOrderId   String   @unique // ID from Dr. Green API
  customerEmail    String
  customerName     String
  totalAmount      Float
  status           String   // "pending" | "processing" | "shipped" | "delivered"
  trackingNumber   String?
  createdAt        DateTime @default(now())
  updatedAt        DateTime @updatedAt
}

model ConsultationQuestionnaire {
  id           String   @id @default(cuid())
  tenantId     String
  tenant       Tenant   @relation(fields: [tenantId], references: [id])
  email        String
  fullName     String
  dateOfBirth  DateTime
  address      Json     // { street, city, postalCode, country }
  conditions   Json     // Array of selected conditions
  medications  String?
  allergies    String?
  status       String   @default("pending") // "pending" | "approved" | "denied"
  createdAt    DateTime @default(now())
  updatedAt    DateTime @updatedAt
}

model AuditLog {
  id         String   @id @default(cuid())
  action     String   // "user.login", "tenant.branding.updated", etc.
  entityType String   // "User", "Tenant", "Order", etc.
  entityId   String?
  userId     String?
  user       User?    @relation(fields: [userId], references: [id])
  tenantId   String?
  tenant     Tenant?  @relation(fields: [tenantId], references: [id])
  metadata   Json?    // Additional context (IP address, user agent, changes)
  createdAt  DateTime @default(now())
}

model Webhook {
  id          String   @id @default(cuid())
  tenantId    String
  tenant      Tenant   @relation(fields: [tenantId], references: [id])
  url         String
  events      String[] // ["order.completed", "consultation.submitted", etc.]
  secret      String   // For HMAC signature verification
  isActive    Boolean  @default(true)
  description String?
  createdAt   DateTime @default(now())
  updatedAt   DateTime @updatedAt
  
  deliveries  WebhookDelivery[]
}

model WebhookDelivery {
  id          String   @id @default(cuid())
  webhookId   String
  webhook     Webhook  @relation(fields: [webhookId], references: [id], onDelete: Cascade)
  event       String
  payload     Json
  statusCode  Int?
  response    String?
  error       String?
  attempts    Int      @default(1)
  createdAt   DateTime @default(now())
}
```

### Data Relationships

```
Tenant (1) ──────────── (N) User
Tenant (1) ──────────── (N) Order
Tenant (1) ──────────── (N) ConsultationQuestionnaire
Tenant (1) ──────────── (N) AuditLog
Tenant (1) ──────────── (N) Webhook
Webhook (1) ─────────── (N) WebhookDelivery
User (1) ───────────── (N) AuditLog
```

### Indexing Strategy

**Primary Indexes (Auto-Created):**
- `Tenant.id` (PK)
- `Tenant.subdomain` (unique)
- `Tenant.customDomain` (unique)
- `Tenant.nftTokenId` (unique)
- `User.id` (PK)
- `User.email` (unique)

**Custom Indexes (Performance):**
```prisma
@@index([tenantId, createdAt])  // For tenant-specific time-based queries
@@index([tenantId, status])     // For order filtering
@@index([tenantId, email])      // For customer lookup
```

---

## Authentication & Authorization

### Authentication Flow (NextAuth.js)

**1. Credentials Provider (Email + Password):**
```typescript
// app/api/auth/[...nextauth]/route.ts
import NextAuth from "next-auth";
import CredentialsProvider from "next-auth/providers/credentials";
import bcrypt from "bcryptjs";
import prisma from "@/lib/db";

export const authOptions = {
  providers: [
    CredentialsProvider({
      credentials: {
        email: { type: "email" },
        password: { type: "password" }
      },
      async authorize(credentials) {
        const user = await prisma.user.findUnique({
          where: { email: credentials.email },
          include: { tenant: true }
        });
        
        if (!user || !await bcrypt.compare(credentials.password, user.password)) {
          throw new Error("Invalid credentials");
        }
        
        return {
          id: user.id,
          email: user.email,
          name: user.name,
          role: user.role,
          tenantId: user.tenantId,
          tenant: user.tenant
        };
      }
    })
  ],
  callbacks: {
    jwt: async ({ token, user }) => {
      if (user) {
        token.role = user.role;
        token.tenantId = user.tenantId;
      }
      return token;
    },
    session: async ({ session, token }) => {
      session.user.role = token.role;
      session.user.tenantId = token.tenantId;
      return session;
    }
  }
};
```

**2. Session Management:**
- Sessions stored in **JWT tokens** (stateless, no database sessions)
- Token includes: `userId`, `email`, `role`, `tenantId`
- Expires after 30 days (configurable)

**3. Protected Routes:**
```typescript
// lib/auth.ts
export async function requireAuth(
  req: NextRequest,
  allowedRoles: Role[] = []
) {
  const session = await getServerSession(authOptions);
  
  if (!session?.user) {
    return NextResponse.json({ error: "Unauthorized" }, { status: 401 });
  }
  
  if (allowedRoles.length > 0 && !allowedRoles.includes(session.user.role)) {
    return NextResponse.json({ error: "Forbidden" }, { status: 403 });
  }
  
  return session;
}
```

### Authorization Hierarchy

```
SUPER_ADMIN (Level 3)
├─ Full platform access
├─ Manage all tenants
├─ View all audit logs
└─ Access super-admin routes (/super-admin/*)

TENANT_ADMIN (Level 2)
├─ Manage own tenant branding
├─ View own tenant orders
├─ Configure webhooks
├─ View tenant-specific audit logs
└─ Access tenant-admin routes (/tenant-admin/*)

SUPPORT_AGENT (Level 1)
├─ Read-only access to orders
├─ Contact customers
├─ View products
└─ No branding/settings access
```

### Role-Based Access Control (RBAC)

**API Route Protection:**
```typescript
// app/api/tenant-admin/branding/route.ts
export async function POST(req: NextRequest) {
  const session = await requireAuth(req, ['TENANT_ADMIN', 'SUPER_ADMIN']);
  
  // Session user can only edit their own tenant (unless SUPER_ADMIN)
  if (session.user.role !== 'SUPER_ADMIN' && 
      session.user.tenantId !== formData.tenantId) {
    return NextResponse.json({ error: "Forbidden" }, { status: 403 });
  }
  
  // ... rest of logic
}
```

**Client-Side Protection:**
```typescript
// app/tenant-admin/page.tsx
'use client';
import { useSession } from 'next-auth/react';
import { redirect } from 'next/navigation';

export default function TenantAdminDashboard() {
  const { data: session, status } = useSession();
  
  if (status === 'loading') return <div>Loading...</div>;
  
  if (!session || session.user.role !== 'TENANT_ADMIN') {
    redirect('/auth/login');
  }
  
  return <div>Dashboard content...</div>;
}
```

---

## File Storage & Media Management

### AWS S3 Integration

**Configuration:**
```typescript
// lib/aws-config.ts
import { S3Client } from "@aws-sdk/client-s3";

export function getBucketConfig() {
  return {
    bucketName: process.env.AWS_BUCKET_NAME ?? "",
    folderPrefix: process.env.AWS_FOLDER_PREFIX ?? ""
  };
}

export function createS3Client() {
  return new S3Client({
    region: process.env.AWS_REGION ?? "eu-west-1",
    credentials: {
      accessKeyId: process.env.AWS_ACCESS_KEY_ID ?? "",
      secretAccessKey: process.env.AWS_SECRET_ACCESS_KEY ?? ""
    }
  });
}
```

**File Upload Flow:**
```typescript
// lib/s3.ts
import { PutObjectCommand, GetObjectCommand } from "@aws-sdk/client-s3";
import { getSignedUrl } from "@aws-sdk/s3-request-presigner";

export async function uploadFile(
  file: File,
  folder: string = "uploads"
): Promise<string> {
  const client = createS3Client();
  const { bucketName, folderPrefix } = getBucketConfig();
  
  const key = `${folderPrefix}${folder}/${Date.now()}-${file.name}`;
  
  const command = new PutObjectCommand({
    Bucket: bucketName,
    Key: key,
    Body: Buffer.from(await file.arrayBuffer()),
    ContentType: file.type
  });
  
  await client.send(command);
  
  return key; // Store this in database (cloud_storage_path)
}

export async function getFileUrl(
  key: string,
  isPublic: boolean = false
): Promise<string> {
  const { bucketName } = getBucketConfig();
  
  if (isPublic) {
    return `https://${bucketName}.s3.amazonaws.com/${key}`;
  }
  
  // Generate signed URL (expires in 1 hour)
  const client = createS3Client();
  const command = new GetObjectCommand({ Bucket: bucketName, Key: key });
  return await getSignedUrl(client, command, { expiresIn: 3600 });
}
```

**Supported File Types:**

| File Type | Max Size | Use Case | Formats |
|-----------|----------|----------|---------|
| **Logo** | 2MB | Tenant branding | PNG, SVG |
| **Hero Image** | 5MB | Template hero section | JPG, PNG |
| **Hero Video** | 20MB | Template hero section | MP4, WebM |

**Storage Structure:**
```
budstack-popcorn-media/
├── uploads/
│   ├── logos/
│   │   ├── 1704564800000-clinic-logo.png
│   │   └── 1704568400000-dispensary-logo.svg
│   ├── hero-images/
│   │   ├── 1704572000000-greenhouse.jpg
│   │   └── 1704575600000-products.png
│   └── hero-videos/
│       ├── 1704579200000-intro.mp4
│       └── 1704582800000-cultivation.webm
└── public/
    └── (publicly accessible files)
```

---

## External Integrations

### Dr. Green API Integration

**API Base URL:** `https://api.drgreen.com/v1`

**Authentication:**
```typescript
// lib/doctor-green-api.ts
const API_KEY = process.env.DR_GREEN_API_KEY;

async function fetchFromDrGreen(endpoint: string, method: string = 'GET', body?: any) {
  const response = await fetch(`https://api.drgreen.com/v1${endpoint}`, {
    method,
    headers: {
      'Authorization': `Bearer ${API_KEY}`,
      'Content-Type': 'application/json'
    },
    body: body ? JSON.stringify(body) : undefined
  });
  
  if (!response.ok) {
    throw new Error(`Dr. Green API error: ${response.statusText}`);
  }
  
  return response.json();
}
```

**Key Endpoints Used:**

**1. Product Catalog:**
```typescript
// GET /products
export async function fetchProducts(filters?: {
  category?: string;
  minCBD?: number;
  maxTHC?: number;
}) {
  return await fetchFromDrGreen('/products', 'GET');
}

// Response:
{
  "products": [
    {
      "sku": "CBD-OIL-10ML",
      "name": "Full Spectrum CBD Oil 10ml",
      "category": "oils",
      "price": 49.99,
      "currency": "EUR",
      "cbd_percentage": 10,
      "thc_percentage": 0.2,
      "images": ["url1", "url2"],
      "description": "...",
      "stock_quantity": 127
    }
  ]
}
```

**2. Order Submission:**
```typescript
// POST /orders
export async function submitOrder(orderData: {
  customer: { name: string; email: string; address: object };
  items: { sku: string; quantity: number }[];
  tenantId: string;
}) {
  return await fetchFromDrGreen('/orders', 'POST', orderData);
}

// Response:
{
  "order_id": "DRGREEN-12345",
  "status": "pending",
  "tracking_number": null,
  "estimated_delivery": "2024-12-20"
}
```

**3. Consultation Submission:**
```typescript
// POST /consultations
export async function submitConsultation(data: ConsultationFormData) {
  return await fetchFromDrGreen('/consultations', 'POST', data);
}

// Response:
{
  "consultation_id": "CONS-67890",
  "status": "under_review",
  "estimated_review_time": "24-48 hours"
}
```

**Webhook Integration (Incoming from Dr. Green):**
```typescript
// app/api/webhooks/dr-green/route.ts
export async function POST(req: NextRequest) {
  const signature = req.headers.get('X-DrGreen-Signature');
  const payload = await req.json();
  
  // Verify signature
  if (!verifyDrGreenSignature(payload, signature)) {
    return NextResponse.json({ error: "Invalid signature" }, { status: 401 });
  }
  
  switch (payload.event) {
    case 'order.shipped':
      await prisma.order.update({
        where: { drGreenOrderId: payload.data.order_id },
        data: {
          status: 'shipped',
          trackingNumber: payload.data.tracking_number
        }
      });
      break;
    
    case 'consultation.approved':
      await prisma.consultationQuestionnaire.update({
        where: { id: payload.data.consultation_id },
        data: { status: 'approved' }
      });
      break;
  }
  
  return NextResponse.json({ received: true });
}
```

---

## API Architecture

### RESTful API Design

**Base URL Structure:**
- **/api/tenant-admin/** - Tenant admin endpoints (requires TENANT_ADMIN role)
- **/api/super-admin/** - Platform admin endpoints (requires SUPER_ADMIN role)
- **/api/consultation/** - Public consultation submission
- **/api/onboarding** - Public tenant registration

**Standard Response Format:**
```typescript
// Success Response
{
  "success": true,
  "data": { ... }
}

// Error Response
{
  "error": "Error message",
  "code": "INVALID_INPUT", // Optional error code
  "details": { ... } // Optional additional context
}
```

### Key API Endpoints

**Tenant Admin:**
- `GET /api/tenant-admin/analytics` - Get tenant-specific analytics
- `GET /api/tenant-admin/orders` - List orders for tenant
- `POST /api/tenant-admin/branding` - Update tenant branding
- `GET /api/tenant-admin/audit-logs` - View audit logs
- `GET /api/tenant-admin/webhooks` - List webhooks
- `POST /api/tenant-admin/webhooks` - Create webhook
- `PATCH /api/tenant-admin/webhooks/[id]` - Update webhook
- `DELETE /api/tenant-admin/webhooks/[id]` - Delete webhook

**Super Admin:**
- `GET /api/super-admin/tenants` - List all tenants
- `POST /api/super-admin/tenants` - Create tenant
- `POST /api/super-admin/templates/upload` - Upload new template
- `DELETE /api/super-admin/templates/[id]` - Delete template
- `GET /api/super-admin/audit-logs` - View all audit logs
- `GET /api/super-admin/analytics` - Platform-wide analytics

**Public:**
- `POST /api/consultation/submit` - Submit consultation questionnaire
- `POST /api/onboarding` - Register new tenant
- `POST /api/auth/signup` - Create user account
- `POST /api/auth/signin` - Login user

---

## Frontend Architecture

### Component Structure

```
app/
├── layout.tsx                    # Root layout (SessionProvider)
├── page.tsx                      # Homepage (marketing site)
├── store/[slug]/                 # Tenant storefronts
│   ├── layout.tsx                # Tenant-specific layout (TenantThemeProvider)
│   ├── page.tsx                  # Template renderer (dynamic imports)
│   ├── about/page.tsx
│   ├── products/page.tsx
│   ├── consultation/page.tsx
│   └── contact/page.tsx
├── tenant-admin/                 # Tenant dashboard
│   ├── layout.tsx
│   ├── page.tsx
│   ├── branding/page.tsx
│   ├── orders/page.tsx
│   ├── analytics/page.tsx
│   ├── audit-logs/page.tsx
│   └── webhooks/page.tsx
├── super-admin/                  # Platform admin dashboard
│   ├── page.tsx
│   ├── tenants/page.tsx
│   ├── templates/page.tsx
│   └── analytics/page.tsx
├── auth/                         # Authentication pages
│   ├── login/page.tsx
│   ├── signup/page.tsx
│   └── forgot-password/page.tsx
└── onboarding/page.tsx           # Tenant registration

components/
├── ui/                           # ShadCN UI components
├── navigation.tsx                # Main navigation
├── footer.tsx                    # Main footer
├── tenant-theme-provider.tsx    # CSS variable injection
└── consultation/
    ├── consultation-form.tsx
    └── steps/
        ├── contact-step.tsx
        ├── address-step.tsx
        ├── medical-conditions-step.tsx
        └── medical-history-step.tsx

templates/
├── healing-buds-video/
│   ├── index.tsx                 # Template entry point
│   ├── components/
│   │   ├── Hero.tsx
│   │   ├── Navigation.tsx
│   │   └── Footer.tsx
│   ├── styles.css                # Template-specific styles
│   └── template.config.json      # Template metadata
├── gta-cannabis/
├── wellness-nature/
├── lovable/
└── medical-professional/
```

### State Management

**Global State (Context API):**
```typescript
// lib/i18n/language-context.tsx
const LanguageContext = React.createContext<{
  language: string;
  setLanguage: (lang: string) => void;
  t: (key: string) => string;
}>({
  language: 'en',
  setLanguage: () => {},
  t: (key) => key
});

export function LanguageProvider({ children }: { children: React.ReactNode }) {
  const [language, setLanguage] = useState('en');
  
  const t = (key: string) => {
    return translations[language]?.[key] ?? key;
  };
  
  return (
    <LanguageContext.Provider value={{ language, setLanguage, t }}>
      {children}
    </LanguageContext.Provider>
  );
}
```

**Client-Side State (useState, useReducer):**
- Form state (consultation questionnaire, onboarding)
- UI state (modals, dropdowns, loading states)
- Cached API responses (products, orders)

**Server-Side State (RSC):**
- Tenant data (fetched on server, passed as props)
- Product catalog (fetched from Dr. Green API server-side)
- User session (NextAuth getServerSession)

### Theming System

**Dynamic CSS Variables:**
```typescript
// components/tenant-theme-provider.tsx
export function TenantThemeProvider({
  tenant,
  children
}: {
  tenant: Tenant;
  children: React.ReactNode;
}) {
  const cssVars = {
    '--tenant-color-primary': tenant.primaryColor,
    '--tenant-font-base': tenant.fontFamily,
    // ... other variables from template.config.json
  };
  
  return (
    <div style={cssVars}>
      {children}
    </div>
  );
}
```

**Template-Specific Styles:**
- Each template has `styles.css` with default CSS variables
- Tenant customizations override these defaults via `TenantThemeProvider`
- All components use CSS variables: `color: var(--tenant-color-primary)`

---

## Deployment & Infrastructure

### Hosting (Vercel)

**Build Configuration:**
```json
// vercel.json
{
  "buildCommand": "yarn build",
  "installCommand": "yarn install",
  "framework": "nextjs",
  "regions": ["iad1", "fra1", "sfo1"], // US East, Frankfurt, US West
  "env": {
    "DATABASE_URL": "@database-url",
    "AWS_ACCESS_KEY_ID": "@aws-access-key",
    "DR_GREEN_API_KEY": "@dr-green-api-key"
  }
}
```

**Environment Variables:**
- `DATABASE_URL` - PostgreSQL connection string (Vercel Postgres or external)
- `NEXTAUTH_SECRET` - JWT signing secret (generated via `openssl rand -base64 32`)
- `NEXTAUTH_URL` - App base URL (`https://budstack.to`)
- `AWS_BUCKET_NAME` - S3 bucket name
- `AWS_ACCESS_KEY_ID`, `AWS_SECRET_ACCESS_KEY` - AWS credentials
- `DR_GREEN_API_KEY` - Dr. Green API authentication key

**CI/CD Pipeline:**
1. Push to `main` branch → Vercel auto-deploys to production
2. Push to `dev` branch → Vercel deploys to preview environment
3. Pull requests → Vercel creates temporary preview deployments

**CDN & Edge Network:**
- Static assets (CSS, JS, images) cached at edge (CloudFront-equivalent)
- Dynamic pages (storefronts) cached with ISR (Incremental Static Regeneration)
- API routes run on serverless functions (AWS Lambda-equivalent)

### Database (PostgreSQL)

**Hosting Options:**
1. **Vercel Postgres** (Recommended for <10GB data)
   - Managed service, auto-backups, 99.9% uptime SLA
   - $20/month for 1GB storage + compute
2. **Supabase** (Free tier available)
   - 500MB storage free, $25/month for 8GB
3. **AWS RDS** (For >10GB or custom performance tuning)
   - Self-managed, more control, higher cost

**Backup Strategy:**
- **Automated Daily Backups:** Vercel Postgres auto-backups (7-day retention)
- **Manual Backups (Weekly):** `pg_dump` to S3 (kept for 90 days)
- **Point-in-Time Recovery:** Restore to any point in last 7 days

**Migration Workflow:**
```bash
# 1. Create migration
npx prisma migrate dev --name add_webhooks_table

# 2. Apply to production
npx prisma migrate deploy
```

---

## Security

### OWASP Top 10 Mitigations

**1. Injection (SQL, NoSQL):**
- ✅ Prisma ORM (parameterized queries)
- ✅ No raw SQL queries in production code

**2. Broken Authentication:**
- ✅ bcrypt password hashing (10 salt rounds)
- ✅ JWT tokens with expiry (30 days)
- ✅ Session invalidation on logout

**3. Sensitive Data Exposure:**
- ✅ HTTPS enforced (TLS 1.3)
- ✅ Passwords never logged or returned in API responses
- ✅ API keys stored in environment variables (not codebase)

**4. XML External Entities (XXE):**
- ✅ No XML parsing in application

**5. Broken Access Control:**
- ✅ Role-based access control (RBAC)
- ✅ Tenant isolation enforced at every query
- ✅ API routes require authentication

**6. Security Misconfiguration:**
- ✅ Default passwords changed (database, admin accounts)
- ✅ Error messages don't expose stack traces in production
- ✅ CORS restricted to known domains

**7. Cross-Site Scripting (XSS):**
- ✅ React auto-escapes user input
- ✅ DOMPurify for sanitizing rich text (if needed)

**8. Insecure Deserialization:**
- ✅ No deserialization of untrusted data

**9. Using Components with Known Vulnerabilities:**
- ✅ Dependabot alerts enabled (GitHub)
- ✅ Monthly dependency audits (`yarn audit`)

**10. Insufficient Logging & Monitoring:**
- ✅ Audit logs for critical actions (login, branding changes, webhook creation)
- ✅ Webhook delivery logs (success, failure, retries)

### Data Encryption

**At Rest:**
- Database: Encrypted by hosting provider (Vercel Postgres, AWS RDS)
- S3: Server-side encryption (SSE-S3)

**In Transit:**
- HTTPS (TLS 1.3) for all API requests
- Webhook payloads signed with HMAC SHA256

---

## Monitoring & Logging

### Audit Logging

**What We Log:**
- User login/logout
- Tenant branding updates
- Webhook creation/deletion
- Template uploads
- Consultation submissions
- Order placements

**Log Structure:**
```typescript
{
  id: "log_123",
  action: "tenant.branding.updated",
  entityType: "Tenant",
  entityId: "tenant_abc",
  userId: "user_xyz",
  tenantId: "tenant_abc",
  metadata: {
    changes: {
      primaryColor: { old: "#16a34a", new: "#2563eb" }
    },
    ipAddress: "203.0.113.42",
    userAgent: "Mozilla/5.0..."
  },
  createdAt: "2024-12-16T10:30:00Z"
}
```

### Webhook Delivery Tracking

**Delivery Logs:**
- Every webhook delivery attempt is logged
- Includes: HTTP status code, response body, error message
- Retry logic: 3 attempts with exponential backoff (1s, 5s, 25s)

**Monitoring:**
- Tenant admins can view delivery logs in UI
- Failed deliveries trigger notifications

---

## Performance Optimization

### Caching Strategy

**1. Static Assets:**
- Images, CSS, JS cached for 1 year
- Cache-Control: `public, max-age=31536000, immutable`

**2. Product Catalog:**
- Cached in-memory for 5 minutes
- Invalidated on Dr. Green webhook (product.updated)

**3. Tenant Data:**
- Cached per request (Next.js RSC cache)
- Revalidated on branding updates

### Image Optimization

**Next.js Image Component:**
```typescript
<Image
  src={product.imageUrl}
  alt={product.name}
  width={400}
  height={400}
  quality={80}
  loading="lazy" // Lazy load below fold
/>
```

**Responsive Images:**
- Generates multiple sizes (640w, 750w, 828w, 1080w, 1200w, 1920w)
- Serves WebP format (30% smaller than JPEG)

---

## Scalability Considerations

### Horizontal Scaling

**Stateless Architecture:**
- No server-side sessions (JWT tokens)
- API routes are stateless functions
- Can scale to 1000+ instances on Vercel

**Database Connection Pooling:**
```typescript
// lib/db.ts
import { PrismaClient } from '@prisma/client';

const globalForPrisma = global as unknown as { prisma: PrismaClient };

export const prisma =
  globalForPrisma.prisma ||
  new PrismaClient({
    log: ['query'], // Enable query logging in dev
    datasources: {
      db: {
        url: process.env.DATABASE_URL
      }
    }
  });

if (process.env.NODE_ENV !== 'production') globalForPrisma.prisma = prisma;
```

### Database Sharding (Future)

**Shard by Tenant:**
- When >10,000 tenants, shard database by `tenantId`
- Shard 1: Tenants A-M
- Shard 2: Tenants N-Z

**Read Replicas:**
- Route read queries to replicas (analytics, reports)
- Write queries to primary database

---

**Document Version:** 1.0  
**Last Updated:** December 2024  
**Next Review:** March 2025

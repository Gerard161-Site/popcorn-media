# API Documentation

**Popcorn Media Platform - Complete API Reference**

This document provides comprehensive documentation for all API endpoints in the Popcorn Media platform, including authentication, request/response formats, error handling, and integration examples.

---

## Table of Contents

1. [Overview](#overview)
2. [Authentication](#authentication)
3. [Request/Response Format](#requestresponse-format)
4. [Error Handling](#error-handling)
5. [Rate Limiting](#rate-limiting)
6. [Public API Endpoints](#public-api-endpoints)
7. [Tenant Admin API](#tenant-admin-api)
8. [Super Admin API](#super-admin-api)
9. [Dr. Green API Integration](#dr-green-api-integration)
10. [Webhooks](#webhooks)
11. [Code Examples](#code-examples)

---

## Overview

**Base URL:** `https://budstack.to`

**API Architecture:**
- RESTful design
- JSON request/response format
- JWT-based authentication
- Role-based access control (RBAC)
- Idempotent operations

**Supported HTTP Methods:**
- `GET` - Retrieve resources
- `POST` - Create resources
- `PATCH` - Update resources (partial)
- `PUT` - Replace resources (full)
- `DELETE` - Remove resources

---

## Authentication

### Session-Based Authentication (NextAuth.js)

**Login Endpoint:**
```http
POST /api/auth/signin
Content-Type: application/json

{
  "email": "admin@cooleysbuds.com",
  "password": "your-secure-password"
}
```

**Response:**
```json
{
  "user": {
    "id": "user_123",
    "email": "admin@cooleysbuds.com",
    "name": "John Doe",
    "role": "TENANT_ADMIN",
    "tenantId": "tenant_abc"
  },
  "expires": "2025-01-15T10:30:00.000Z"
}
```

**Session Cookie:**
- Cookie name: `next-auth.session-token`
- HttpOnly: `true`
- Secure: `true` (HTTPS only)
- SameSite: `lax`
- Expires: 30 days

### Protected Routes

All tenant-admin and super-admin routes require authentication. Include the session cookie in requests:

```javascript
fetch('/api/tenant-admin/analytics', {
  method: 'GET',
  credentials: 'include' // Include session cookie
});
```

### Role-Based Access

| Role | Permissions |
|------|-------------|
| **SUPER_ADMIN** | Full platform access, manage all tenants |
| **TENANT_ADMIN** | Manage own tenant (branding, orders, webhooks) |
| **SUPPORT_AGENT** | Read-only access to orders and customers |

---

## Request/Response Format

### Standard Success Response

```json
{
  "success": true,
  "data": {
    // Resource data
  },
  "meta": {
    "page": 1,
    "limit": 20,
    "total": 156,
    "totalPages": 8
  }
}
```

### Standard Error Response

```json
{
  "error": "Validation failed",
  "code": "VALIDATION_ERROR",
  "details": {
    "email": "Invalid email format",
    "subdomain": "Subdomain already taken"
  }
}
```

### HTTP Status Codes

| Code | Meaning | Usage |
|------|---------|-------|
| **200** | OK | Successful GET, PATCH, DELETE |
| **201** | Created | Successful POST (resource created) |
| **400** | Bad Request | Validation error, malformed request |
| **401** | Unauthorized | Missing or invalid authentication |
| **403** | Forbidden | Authenticated but insufficient permissions |
| **404** | Not Found | Resource doesn't exist |
| **409** | Conflict | Duplicate resource (e.g., subdomain already exists) |
| **422** | Unprocessable Entity | Semantic validation error |
| **429** | Too Many Requests | Rate limit exceeded |
| **500** | Internal Server Error | Unexpected server error |
| **503** | Service Unavailable | Dependency (Dr. Green API, database) down |

---

## Error Handling

### Error Codes

```typescript
enum ErrorCode {
  VALIDATION_ERROR = 'VALIDATION_ERROR',
  UNAUTHORIZED = 'UNAUTHORIZED',
  FORBIDDEN = 'FORBIDDEN',
  NOT_FOUND = 'NOT_FOUND',
  CONFLICT = 'CONFLICT',
  RATE_LIMIT_EXCEEDED = 'RATE_LIMIT_EXCEEDED',
  EXTERNAL_API_ERROR = 'EXTERNAL_API_ERROR',
  INTERNAL_ERROR = 'INTERNAL_ERROR'
}
```

### Example Error Responses

**Validation Error (400):**
```json
{
  "error": "Validation failed",
  "code": "VALIDATION_ERROR",
  "details": {
    "businessName": "Required field",
    "subdomain": "Must be 3-30 characters"
  }
}
```

**Unauthorized (401):**
```json
{
  "error": "Authentication required",
  "code": "UNAUTHORIZED"
}
```

**Forbidden (403):**
```json
{
  "error": "Insufficient permissions",
  "code": "FORBIDDEN",
  "details": {
    "required": "SUPER_ADMIN",
    "current": "TENANT_ADMIN"
  }
}
```

**Not Found (404):**
```json
{
  "error": "Tenant not found",
  "code": "NOT_FOUND",
  "details": {
    "tenantId": "tenant_xyz"
  }
}
```

---

## Rate Limiting

**Limits:**
- **Public endpoints:** 100 requests/minute per IP
- **Authenticated endpoints:** 500 requests/minute per user
- **Onboarding endpoint:** 10 requests/hour per IP (anti-spam)

**Headers:**
```http
X-RateLimit-Limit: 100
X-RateLimit-Remaining: 87
X-RateLimit-Reset: 1704564800
```

**Rate Limit Exceeded Response (429):**
```json
{
  "error": "Rate limit exceeded",
  "code": "RATE_LIMIT_EXCEEDED",
  "details": {
    "retryAfter": 42,
    "limit": 100,
    "reset": 1704564800
  }
}
```

---

## Public API Endpoints

### 1. Tenant Onboarding

Register a new dispensary tenant.

**Endpoint:** `POST /api/onboarding`

**Request:**
```json
{
  "businessName": "Cooley's Buds",
  "email": "admin@cooleysbuds.com",
  "password": "SecurePassword123!",
  "subdomain": "cooleysbuds",
  "nftTokenId": "12345",
  "country": "Portugal"
}
```

**Validation Rules:**
- `businessName`: 2-100 characters
- `email`: Valid email format, unique
- `password`: Min 8 characters, at least 1 uppercase, 1 lowercase, 1 number
- `subdomain`: 3-30 characters, lowercase, alphanumeric + hyphens, unique
- `nftTokenId`: Required, must be valid Dr. Green NFT
- `country`: ISO 3166-1 alpha-2 code

**Response (201):**
```json
{
  "success": true,
  "data": {
    "tenant": {
      "id": "tenant_abc123",
      "businessName": "Cooley's Buds",
      "subdomain": "cooleysbuds",
      "country": "Portugal",
      "storeUrl": "https://budstack.to/store/cooleysbuds",
      "dashboardUrl": "https://budstack.to/tenant-admin"
    },
    "user": {
      "id": "user_xyz789",
      "email": "admin@cooleysbuds.com",
      "role": "TENANT_ADMIN"
    }
  }
}
```

**Error Responses:**
- **400:** Validation failed
- **409:** Subdomain or NFT token already registered
- **503:** Dr. Green API unavailable (NFT verification failed)

---

### 2. Consultation Submission

Submit a patient consultation questionnaire to Dr. Green.

**Endpoint:** `POST /api/consultation/submit`

**Request:**
```json
{
  "tenantId": "tenant_abc123",
  "personalInfo": {
    "fullName": "Jane Smith",
    "email": "jane@example.com",
    "phone": "+351912345678",
    "dateOfBirth": "1985-06-15"
  },
  "shippingAddress": {
    "street": "Rua das Flores 123",
    "city": "Lisbon",
    "postalCode": "1200-001",
    "country": "Portugal"
  },
  "businessAddress": {
    "businessName": "Acme Corp",
    "street": "Avenida da Liberdade 456",
    "city": "Lisbon",
    "postalCode": "1250-001",
    "country": "Portugal"
  },
  "medicalInfo": {
    "conditions": ["chronic_pain", "anxiety"],
    "medications": "Ibuprofen 200mg daily",
    "allergies": "Penicillin",
    "previousCannabisUse": true,
    "doctorName": "Dr. Carlos Silva",
    "doctorPhone": "+351213456789"
  }
}
```

**Response (200):**
```json
{
  "success": true,
  "data": {
    "consultationId": "cons_dr123456",
    "status": "under_review",
    "estimatedReviewTime": "24-48 hours",
    "message": "Your consultation has been submitted successfully. You will receive an email once reviewed."
  }
}
```

**Error Responses:**
- **400:** Missing required fields, invalid data format
- **503:** Dr. Green API unavailable

---

### 3. Product Catalog (Public)

Fetch available products from Dr. Green catalog.

**Endpoint:** `GET /api/store/products?tenantId={tenantId}`

**Query Parameters:**
- `tenantId` (required): Tenant identifier
- `category` (optional): Filter by category (oils, flowers, edibles)
- `minCBD` (optional): Minimum CBD percentage
- `maxTHC` (optional): Maximum THC percentage
- `page` (optional): Page number (default: 1)
- `limit` (optional): Items per page (default: 20, max: 100)

**Response (200):**
```json
{
  "success": true,
  "data": {
    "products": [
      {
        "sku": "CBD-OIL-10ML",
        "name": "Full Spectrum CBD Oil 10ml",
        "category": "oils",
        "price": 49.99,
        "currency": "EUR",
        "cbd_percentage": 10,
        "thc_percentage": 0.2,
        "images": [
          "https://drgreen-cdn.com/products/cbd-oil-10ml-1.jpg",
          "https://drgreen-cdn.com/products/cbd-oil-10ml-2.jpg"
        ],
        "description": "Premium full-spectrum CBD oil extracted using CO2 method...",
        "stock_quantity": 127,
        "available": true
      }
    ]
  },
  "meta": {
    "page": 1,
    "limit": 20,
    "total": 156,
    "totalPages": 8
  }
}
```

---

## Tenant Admin API

All tenant-admin endpoints require `TENANT_ADMIN` or `SUPER_ADMIN` role.

### 1. Get Tenant Analytics

**Endpoint:** `GET /api/tenant-admin/analytics`

**Query Parameters:**
- `startDate` (optional): ISO 8601 date (default: 30 days ago)
- `endDate` (optional): ISO 8601 date (default: now)
- `metrics` (optional): Comma-separated list (revenue, orders, customers, consultations)

**Response (200):**
```json
{
  "success": true,
  "data": {
    "overview": {
      "totalOrders": 127,
      "totalRevenue": 6234.50,
      "averageOrderValue": 49.09,
      "totalCustomers": 89,
      "totalConsultations": 45,
      "consultationConversionRate": 0.71
    },
    "timeSeriesData": {
      "orders": [
        { "date": "2024-12-01", "count": 12 },
        { "date": "2024-12-02", "count": 15 }
      ],
      "revenue": [
        { "date": "2024-12-01", "amount": 589.50 },
        { "date": "2024-12-02", "amount": 735.00 }
      ]
    },
    "topProducts": [
      { "sku": "CBD-OIL-10ML", "name": "CBD Oil 10ml", "orderCount": 34, "revenue": 1699.66 }
    ]
  }
}
```

---

### 2. Get Tenant Orders

**Endpoint:** `GET /api/tenant-admin/orders`

**Query Parameters:**
- `status` (optional): Filter by status (pending, processing, shipped, delivered)
- `page` (optional): Page number
- `limit` (optional): Items per page (max: 100)

**Response (200):**
```json
{
  "success": true,
  "data": {
    "orders": [
      {
        "id": "order_123",
        "drGreenOrderId": "DRGREEN-67890",
        "customerEmail": "customer@example.com",
        "customerName": "John Doe",
        "totalAmount": 149.97,
        "status": "shipped",
        "trackingNumber": "PT1234567890",
        "items": [
          {
            "sku": "CBD-OIL-10ML",
            "name": "CBD Oil 10ml",
            "quantity": 3,
            "price": 49.99
          }
        ],
        "createdAt": "2024-12-10T14:30:00Z",
        "updatedAt": "2024-12-11T09:15:00Z"
      }
    ]
  },
  "meta": {
    "page": 1,
    "limit": 20,
    "total": 127,
    "totalPages": 7
  }
}
```

---

### 3. Update Tenant Branding

**Endpoint:** `POST /api/tenant-admin/branding`

**Content-Type:** `multipart/form-data`

**Form Fields:**
- `templateSlug` (string): Template identifier
- `primaryColor` (string): Hex color code (e.g., #16a34a)
- `fontFamily` (string): Font name (e.g., Inter, Poppins)
- `logoUrl` (file, optional): Logo image (PNG/SVG, max 2MB)
- `heroImageUrl` (file, optional): Hero image (JPG/PNG, max 5MB)
- `heroVideoUrl` (file, optional): Hero video (MP4/WebM, max 20MB)
- `heroType` (string): "image" or "video"

**Response (200):**
```json
{
  "success": true,
  "data": {
    "tenant": {
      "id": "tenant_abc123",
      "templateSlug": "wellness-nature",
      "primaryColor": "#2563eb",
      "fontFamily": "Poppins",
      "logoUrl": "https://s3.amazonaws.com/bucket/logos/1704564800000-logo.png",
      "heroImageUrl": "https://s3.amazonaws.com/bucket/heroes/1704564800000-hero.jpg",
      "heroType": "image",
      "updatedAt": "2024-12-16T10:30:00Z"
    }
  }
}
```

**Error Responses:**
- **400:** Invalid color format, unsupported file type, file too large
- **403:** Not authorized to update this tenant

---

### 4. List Audit Logs

**Endpoint:** `GET /api/tenant-admin/audit-logs`

**Query Parameters:**
- `action` (optional): Filter by action type
- `entityType` (optional): Filter by entity (User, Tenant, Order, etc.)
- `page` (optional): Page number
- `limit` (optional): Items per page (max: 100)

**Response (200):**
```json
{
  "success": true,
  "data": {
    "logs": [
      {
        "id": "log_123",
        "action": "tenant.branding.updated",
        "entityType": "Tenant",
        "entityId": "tenant_abc123",
        "userId": "user_xyz789",
        "user": {
          "email": "admin@cooleysbuds.com",
          "name": "John Doe"
        },
        "metadata": {
          "changes": {
            "primaryColor": { "old": "#16a34a", "new": "#2563eb" }
          },
          "ipAddress": "203.0.113.42",
          "userAgent": "Mozilla/5.0..."
        },
        "createdAt": "2024-12-16T10:30:00Z"
      }
    ]
  },
  "meta": {
    "page": 1,
    "limit": 50,
    "total": 245,
    "totalPages": 5
  }
}
```

---

### 5. Webhook Management

#### List Webhooks

**Endpoint:** `GET /api/tenant-admin/webhooks`

**Response (200):**
```json
{
  "success": true,
  "data": {
    "webhooks": [
      {
        "id": "webhook_123",
        "url": "https://api.example.com/webhooks",
        "events": ["order.completed", "consultation.submitted"],
        "isActive": true,
        "secret": "whsec_abc123def456",
        "description": "Production webhook for order notifications",
        "_count": {
          "deliveries": 127
        },
        "createdAt": "2024-11-01T10:00:00Z",
        "updatedAt": "2024-12-10T14:30:00Z"
      }
    ]
  }
}
```

#### Create Webhook

**Endpoint:** `POST /api/tenant-admin/webhooks`

**Request:**
```json
{
  "url": "https://api.example.com/webhooks",
  "events": ["order.completed", "order.shipped", "consultation.submitted"],
  "description": "Production webhook for order and consultation notifications"
}
```

**Response (201):**
```json
{
  "success": true,
  "data": {
    "webhook": {
      "id": "webhook_456",
      "url": "https://api.example.com/webhooks",
      "events": ["order.completed", "order.shipped", "consultation.submitted"],
      "secret": "whsec_xyz789abc123",
      "isActive": true,
      "description": "Production webhook for order and consultation notifications",
      "createdAt": "2024-12-16T11:00:00Z"
    }
  }
}
```

**Webhook Secret Usage:**
Use this secret to verify webhook signatures (HMAC SHA256). See [Webhooks](#webhooks) section.

#### Update Webhook

**Endpoint:** `PATCH /api/tenant-admin/webhooks/:id`

**Request:**
```json
{
  "url": "https://api.example.com/webhooks/v2",
  "events": ["order.completed", "order.shipped"],
  "isActive": false,
  "description": "Updated webhook URL"
}
```

**Response (200):**
```json
{
  "success": true,
  "data": {
    "webhook": {
      "id": "webhook_123",
      "url": "https://api.example.com/webhooks/v2",
      "events": ["order.completed", "order.shipped"],
      "isActive": false,
      "description": "Updated webhook URL",
      "updatedAt": "2024-12-16T11:15:00Z"
    }
  }
}
```

#### Delete Webhook

**Endpoint:** `DELETE /api/tenant-admin/webhooks/:id`

**Response (200):**
```json
{
  "success": true,
  "message": "Webhook deleted successfully"
}
```

#### View Webhook Deliveries

**Endpoint:** `GET /api/tenant-admin/webhooks/:id/deliveries`

**Query Parameters:**
- `page` (optional): Page number
- `limit` (optional): Items per page (max: 100)

**Response (200):**
```json
{
  "success": true,
  "data": {
    "deliveries": [
      {
        "id": "delivery_123",
        "event": "order.completed",
        "payload": {
          "orderId": "order_789",
          "status": "completed",
          "customerEmail": "customer@example.com"
        },
        "statusCode": 200,
        "response": "{\"received\":true}",
        "attempts": 1,
        "createdAt": "2024-12-16T10:45:00Z"
      },
      {
        "id": "delivery_124",
        "event": "consultation.submitted",
        "payload": {
          "consultationId": "cons_456",
          "customerEmail": "patient@example.com"
        },
        "statusCode": null,
        "error": "Connection timeout",
        "attempts": 3,
        "createdAt": "2024-12-16T11:00:00Z"
      }
    ]
  },
  "meta": {
    "page": 1,
    "limit": 50,
    "total": 127,
    "totalPages": 3
  }
}
```

---

## Super Admin API

All super-admin endpoints require `SUPER_ADMIN` role.

### 1. List All Tenants

**Endpoint:** `GET /api/super-admin/tenants`

**Query Parameters:**
- `isActive` (optional): Filter by active status (true/false)
- `country` (optional): Filter by country
- `page` (optional): Page number
- `limit` (optional): Items per page (max: 100)

**Response (200):**
```json
{
  "success": true,
  "data": {
    "tenants": [
      {
        "id": "tenant_abc123",
        "businessName": "Cooley's Buds",
        "subdomain": "cooleysbuds",
        "customDomain": null,
        "country": "Portugal",
        "nftTokenId": "12345",
        "templateSlug": "wellness-nature",
        "isActive": true,
        "storeUrl": "https://budstack.to/store/cooleysbuds",
        "_count": {
          "users": 2,
          "orders": 127
        },
        "createdAt": "2024-11-15T10:00:00Z",
        "updatedAt": "2024-12-16T10:30:00Z"
      }
    ]
  },
  "meta": {
    "page": 1,
    "limit": 50,
    "total": 245,
    "totalPages": 5
  }
}
```

---

### 2. Platform Analytics

**Endpoint:** `GET /api/super-admin/analytics`

**Query Parameters:**
- `startDate` (optional): ISO 8601 date
- `endDate` (optional): ISO 8601 date
- `groupBy` (optional): Group data by (day, week, month)

**Response (200):**
```json
{
  "success": true,
  "data": {
    "overview": {
      "totalTenants": 245,
      "activeTenants": 198,
      "totalOrders": 12456,
      "totalRevenue": 612340.50,
      "averageRevenuePerTenant": 3092.63,
      "totalConsultations": 5678,
      "consultationConversionRate": 0.68
    },
    "tenantsByCountry": [
      { "country": "Portugal", "count": 61 },
      { "country": "United Kingdom", "count": 49 },
      { "country": "South Africa", "count": 49 },
      { "country": "Thailand", "count": 37 }
    ],
    "tenantsByTemplate": [
      { "templateSlug": "healing-buds-video", "count": 89 },
      { "templateSlug": "wellness-nature", "count": 67 },
      { "templateSlug": "gta-cannabis", "count": 45 }
    ],
    "growth": {
      "newTenantsThisMonth": 23,
      "ordersGrowthRate": 0.18,
      "revenueGrowthRate": 0.21
    }
  }
}
```

---

### 3. View All Audit Logs

**Endpoint:** `GET /api/super-admin/audit-logs`

**Query Parameters:**
- `action` (optional): Filter by action type
- `entityType` (optional): Filter by entity
- `tenantId` (optional): Filter by specific tenant
- `userId` (optional): Filter by specific user
- `page` (optional): Page number
- `limit` (optional): Items per page (max: 100)

**Response:** Same format as tenant-admin audit logs, but includes all tenants.

---

## Dr. Green API Integration

Popcorn Media integrates with Dr. Green's API for product catalog, order fulfillment, and consultation submissions.

### Authentication

**API Key:** Stored in `DR_GREEN_API_KEY` environment variable.

**Request Header:**
```http
Authorization: Bearer dr_green_api_key_abc123def456
```

### Endpoints Used

**1. Get Products**
```http
GET https://api.drgreen.com/v1/products
Authorization: Bearer {API_KEY}
```

**2. Submit Order**
```http
POST https://api.drgreen.com/v1/orders
Authorization: Bearer {API_KEY}
Content-Type: application/json

{
  "customer": {
    "name": "Jane Smith",
    "email": "jane@example.com",
    "address": { ... }
  },
  "items": [
    { "sku": "CBD-OIL-10ML", "quantity": 2 }
  ],
  "tenantId": "tenant_abc123"
}
```

**3. Submit Consultation**
```http
POST https://api.drgreen.com/v1/consultations
Authorization: Bearer {API_KEY}
Content-Type: application/json

{
  "personalInfo": { ... },
  "medicalInfo": { ... },
  "tenantId": "tenant_abc123"
}
```

### Webhook Events from Dr. Green

Dr. Green sends webhooks to Popcorn Media for order and consultation updates.

**Endpoint:** `POST /api/webhooks/dr-green`

**Events:**
- `order.shipped` - Order has been shipped
- `order.delivered` - Order has been delivered
- `consultation.approved` - Consultation approved by doctor
- `consultation.denied` - Consultation denied

**Example Payload:**
```json
{
  "event": "order.shipped",
  "data": {
    "order_id": "DRGREEN-67890",
    "tracking_number": "PT1234567890",
    "carrier": "CTT",
    "estimated_delivery": "2024-12-18"
  },
  "timestamp": "2024-12-16T12:00:00Z"
}
```

**Signature Verification:**
Dr. Green includes `X-DrGreen-Signature` header (HMAC SHA256).

---

## Webhooks

Popcorn Media sends webhooks to tenant-configured URLs for real-time event notifications.

### Available Events

```typescript
{
  // Product Events
  "product.low_stock": "Product stock below threshold",
  "product.out_of_stock": "Product is out of stock",
  "product.price_changed": "Product price updated",
  
  // Order Events
  "order.created": "New order placed",
  "order.completed": "Order marked as completed",
  "order.shipped": "Order has been shipped",
  "order.delivered": "Order delivered to customer",
  "order.cancelled": "Order cancelled",
  
  // Consultation Events
  "consultation.submitted": "New consultation form submitted",
  "consultation.approved": "Consultation approved by doctor",
  "consultation.denied": "Consultation denied",
  
  // Customer Events
  "customer.registered": "New customer account created",
  "customer.email_verified": "Customer email verified"
}
```

### Webhook Payload Format

```json
{
  "event": "order.completed",
  "timestamp": "2024-12-16T12:00:00Z",
  "data": {
    "orderId": "order_789",
    "drGreenOrderId": "DRGREEN-67890",
    "customerEmail": "customer@example.com",
    "totalAmount": 149.97,
    "items": [
      { "sku": "CBD-OIL-10ML", "quantity": 3, "price": 49.99 }
    ]
  },
  "tenant": {
    "id": "tenant_abc123",
    "businessName": "Cooley's Buds",
    "subdomain": "cooleysbuds"
  }
}
```

### Signature Verification

**Header:** `X-Webhook-Signature`

**Algorithm:** HMAC SHA256

**Verification (Node.js):**
```javascript
const crypto = require('crypto');

function verifySignature(payload, signature, secret) {
  const expectedSignature = crypto
    .createHmac('sha256', secret)
    .update(JSON.stringify(payload))
    .digest('hex');
  
  return crypto.timingSafeEqual(
    Buffer.from(signature),
    Buffer.from(expectedSignature)
  );
}

// Usage
const isValid = verifySignature(req.body, req.headers['x-webhook-signature'], webhookSecret);
if (!isValid) {
  return res.status(401).json({ error: 'Invalid signature' });
}
```

### Retry Logic

- **Max Attempts:** 3
- **Backoff:** Exponential (1s, 5s, 25s)
- **Timeout:** 10 seconds per attempt
- **Success:** HTTP 200-299
- **Failure:** HTTP 400-599 or connection timeout

### Testing Webhooks

Use [webhook.site](https://webhook.site) or [RequestBin](https://requestbin.com) to inspect webhook payloads during development.

---

## Code Examples

### Example 1: Fetch Products (Client-Side)

```typescript
// app/store/[slug]/products/page.tsx
'use client';

import { useEffect, useState } from 'react';

export default function ProductsPage({ params }: { params: { slug: string } }) {
  const [products, setProducts] = useState([]);
  const [loading, setLoading] = useState(true);
  
  useEffect(() => {
    async function fetchProducts() {
      try {
        const response = await fetch(`/api/store/products?tenantId=${params.slug}`);
        const data = await response.json();
        
        if (data.success) {
          setProducts(data.data.products);
        }
      } catch (error) {
        console.error('Failed to fetch products:', error);
      } finally {
        setLoading(false);
      }
    }
    
    fetchProducts();
  }, [params.slug]);
  
  if (loading) return <div>Loading...</div>;
  
  return (
    <div className="grid grid-cols-3 gap-4">
      {products.map((product) => (
        <ProductCard key={product.sku} product={product} />
      ))}
    </div>
  );
}
```

---

### Example 2: Update Branding (Server Action)

```typescript
// app/tenant-admin/branding/actions.ts
'use server';

import { getServerSession } from 'next-auth';
import { authOptions } from '@/lib/auth';

export async function updateBranding(formData: FormData) {
  const session = await getServerSession(authOptions);
  
  if (!session || session.user.role !== 'TENANT_ADMIN') {
    throw new Error('Unauthorized');
  }
  
  const response = await fetch(`${process.env.NEXTAUTH_URL}/api/tenant-admin/branding`, {
    method: 'POST',
    body: formData,
    headers: {
      'Cookie': `next-auth.session-token=${session.sessionToken}`
    }
  });
  
  if (!response.ok) {
    const error = await response.json();
    throw new Error(error.error || 'Failed to update branding');
  }
  
  return await response.json();
}
```

---

### Example 3: Webhook Handler (Express.js)

```javascript
// external-service/webhooks.js
const express = require('express');
const crypto = require('crypto');
const router = express.Router();

const WEBHOOK_SECRET = process.env.POPCORN_WEBHOOK_SECRET;

router.post('/popcorn/webhooks', async (req, res) => {
  const signature = req.headers['x-webhook-signature'];
  const payload = req.body;
  
  // Verify signature
  const expectedSignature = crypto
    .createHmac('sha256', WEBHOOK_SECRET)
    .update(JSON.stringify(payload))
    .digest('hex');
  
  if (!crypto.timingSafeEqual(Buffer.from(signature), Buffer.from(expectedSignature))) {
    return res.status(401).json({ error: 'Invalid signature' });
  }
  
  // Handle event
  switch (payload.event) {
    case 'order.completed':
      await handleOrderCompleted(payload.data);
      break;
    case 'consultation.submitted':
      await handleConsultationSubmitted(payload.data);
      break;
    default:
      console.log('Unhandled event:', payload.event);
  }
  
  res.json({ received: true });
});

async function handleOrderCompleted(data) {
  // Send confirmation email, update CRM, etc.
  console.log('Order completed:', data.orderId);
}

async function handleConsultationSubmitted(data) {
  // Notify medical team, create support ticket, etc.
  console.log('Consultation submitted:', data.consultationId);
}

module.exports = router;
```

---

**Document Version:** 1.0  
**Last Updated:** December 2024  
**Next Review:** March 2025

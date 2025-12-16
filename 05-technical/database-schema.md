# Database Schema Documentation

## 1. Prisma Schema Overview
[Copy from /healingbuds_website/nextjs_space/prisma/schema.prisma]

## 2. Entity Relationship Diagram
[INSERT ERD]

## 3. Key Tables
- User (authentication, roles)
- Tenant (dispensary settings, branding)
- Product (catalog from Dr. Green)
- Order (customer orders)
- ConsultationQuestionnaire
- AuditLog
- Webhook
- WebhookDelivery

## 4. Indexes & Performance
- Primary keys
- Foreign keys
- Indexes for common queries

## 5. Multi-Tenant Isolation
- tenantId column in all tenant-specific tables
- Row-level security (enforced in application layer)

**Status**: 📝 Detailed Outline
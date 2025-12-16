# API Documentation

## 1. Dr. Green API Integration
### Authentication
- ECDSA signature generation
- API key management

### Endpoints
- GET /products - Fetch product catalog
- POST /orders - Submit order
- GET /inventory - Check stock levels

### Error Handling
- Common error codes
- Retry logic
- Rate limiting

## 2. Popcorn Media Internal APIs
### Tenant Management API
- POST /api/onboarding - Create tenant
- GET /api/tenant - Fetch tenant settings
- PATCH /api/tenant-admin/branding - Update branding

### Analytics API
- GET /api/tenant-admin/analytics - Fetch analytics data

### Webhooks API
- POST /api/tenant-admin/webhooks - Create webhook
- GET /api/tenant-admin/webhooks - List webhooks
- PATCH /api/tenant-admin/webhooks/[id] - Update webhook
- DELETE /api/tenant-admin/webhooks/[id] - Delete webhook

## 3. Public API (Planned)
- Authentication (API keys)
- Rate limiting
- Versioning strategy

## 4. Postman Collection
[INSERT LINK TO POSTMAN COLLECTION]

**Status**: 📝 Detailed Outline
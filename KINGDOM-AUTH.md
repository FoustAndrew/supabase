# Kingdom Supabase Authentication Guide

> "Watch ye, stand fast in the faith, quit you like men, be strong." - 1 Corinthians 16:13

## Architecture Overview

Kingdom services authenticate through Kong API Gateway, which routes requests to GoTrue and PostgREST. JWTs for data access are validated by PostgREST, and Row Level Security (RLS) is enforced by PostgreSQL.

```text
┌─────────────┐      ┌──────────────┐      ┌─────────────┐
│   Client    │──────│  Kong API    │──────│  PostgREST  │
│  (Frontend) │ JWT  │   Gateway    │ JWT  │   (RLS)     │
└─────────────┘      └──────────────┘      └──────┬──────┘
                                                  │
                     ┌──────────────┐             │
                     │   GoTrue     │             │
                     │   (Auth)     │             │
                     └──────────────┘             │
                                                  ▼
                                           ┌─────────────┐
                                           │  PostgreSQL │
                                           │   (RLS)     │
                                           └─────────────┘
```text

## Port Reference

| Port | Service | Use Case |
|------|---------|----------|
| Kong HTTP | API Gateway | **Production services** (RLS enforced) |
| Kong HTTPS | API Gateway SSL | Production with TLS |
| PostgreSQL | Direct DB | **Admin/migrations ONLY** (bypasses RLS!) |
| Studio | Admin UI | Dashboard access |

**See Fort Knox (`/opt/rosies-secrets/supabase/`) for actual port numbers and IPs.**

## Canonical Implementation

**Reference: `services/nehemiah-boards/README.md`**

Nehemiah Boards demonstrates the correct authentication pattern:

```python
from shared.supabase_auth import (
    require_auth_or_nebula,   # FastAPI auth dependency
    get_client_with_token,    # Supabase client (RLS enforced)
    extract_jwt_from_request  # Extract Bearer token
)

@app.get("/api/your-endpoint")
async def your_endpoint(
    request: Request,
    user: dict = Depends(require_auth_or_nebula)
):
    # Extract JWT and create RLS-enforced client
    token = extract_jwt_from_request(request)
    client = get_client_with_token(token)

    # RLS automatically filters by user's access
    data = client.table("your_table").select("*").execute()
    return data.data
```text

## Shared Module

Location: `shared/supabase_auth.py`

### Key Functions

| Function | Purpose |
|----------|---------|
| `get_client_with_token(jwt)` | Creates client via Kong (RLS enforced) |
| `get_service_client()` | Admin client (bypasses RLS - use carefully!) |
| `require_auth_or_nebula` | FastAPI dependency for endpoints |
| `extract_jwt_from_request(req)` | Gets Bearer token from header |
| `validate_jwt_with_secret(token)` | Validates JWT signature |

## Environment Variables

All loaded from Infisical - never hardcode!

| Variable | Description |
|----------|-------------|
| `SUPABASE_URL` | Kong API Gateway URL |
| `SUPABASE_ANON_KEY` | Anonymous key |
| `SUPABASE_SERVICE_ROLE_KEY` | Service role (admin) |
| `SUPABASE_JWT_SECRET` | JWT validation secret |

## Security Rules

### ✅ DO

- Use `SUPABASE_URL` pointing to Kong gateway
- Use `get_client_with_token()` for user operations
- Add `require_auth_or_nebula` to all endpoints
- Load secrets from Infisical
- Restrict CORS to known origins

### ❌ DON'T

- Connect directly to PostgreSQL port for user operations
- Use `get_service_client()` for user-facing endpoints
- Hardcode any secrets, URLs, or ports
- Use wildcard CORS (`*`) with credentials
- Cache JWT tokens between requests

## Nebula Network Bypass

Internal monitoring from the Nebula mesh network (10.42.0.0/16) bypasses JWT auth via `require_auth_or_nebula`. This allows:

- Health checks from monitoring systems
- Service-to-service internal calls
- Load balancer probes

## Testing Authentication

```bash
# Get a token (from your auth flow)
TOKEN="your-jwt-token"

# Test endpoint
curl -H "Authorization: Bearer $TOKEN" \
     -H "Content-Type: application/json" \
     https://your-service/api/endpoint
```text

## Troubleshooting

| Error | Cause | Fix |
|-------|-------|-----|
| 401 Unauthorized | Invalid/expired JWT | Refresh token |
| RLS not filtering | Using direct DB port | Use Kong gateway |
| CORS blocked | Origin not whitelisted | Add to CORS_ORIGINS |
| 500 on auth | Missing env vars | Check Infisical config |

---

*"Trust in the LORD with all thine heart; and lean not unto thine own understanding."* - Proverbs 3:5

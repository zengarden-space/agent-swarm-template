# Homelab Agent Migration Status

## ✅ Completed Updates

### 1. devops-engineer.md - FULLY UPDATED
- Replaced Digital Ocean with Kubernetes + ArgoCD
- Added ARM64 Docker builds
- Integrated Gitea Actions workflows  
- Added complete Helm chart generation
- Configured PostgreSQL/Redis Helm subcharts
- Added External Secrets Operator support

### 2. software-architect.md - PARTIALLY UPDATED
**Completed Sections:**
- Updated description for homelab deployment
- Changed tech stack to PostgreSQL + Redis + K8s
- Updated architecture diagram
- Changed data flow for API routes
- Added PostgreSQL schema examples (Prisma)
- Changed API architecture from Convex to REST/tRPC
- Updated directory structure for Prisma + Helm
- Changed React Query integration examples

**Remaining Sections (minimal updates needed):**
- Environment variables section (update for External Secrets)
- Deployment section (change from DO to K8s)
- Linear tickets (keep or remove - optional)

### 3. dba.md - PARTIALLY UPDATED  
**Completed Sections:**
- Updated description for PostgreSQL + Prisma
- Changed mission statement
- Updated documentation research (Prisma instead of Convex)
- Added Prisma schema examples
- Added database client setup

**Remaining Sections:**
- Update index strategy for PostgreSQL
- Update field type reference for Prisma
- Update validation patterns
- Update seed data examples for Prisma
- Update relationship patterns
- Update Jina research URLs
- Update success criteria

## 🔄 Files Still Needing Updates

### 4. backend-dev.md
**Required Changes:**
- Replace Convex functions with Next.js API routes
- Add Prisma/Drizzle ORM usage patterns
- Add PostgreSQL query examples
- Add Redis caching implementation
- Update Stripe integration for API routes
- Keep structure, just swap tech stack

### 5. frontend-dev.md
**Required Changes:**
- Replace Convex hooks with React Query
- Update data fetching patterns
- Remove real-time subscription examples
- Add React Query mutation examples
- Keep all other patterns (responsive, a11y, etc.)

### 6. qa-engineer.md
**Minor Updates:**
- Add PostgreSQL test database setup
- Add Redis test instance
- Update docker-compose.test.yml example
- Keep all Playwright tests unchanged

### 7. CLAUDE.md
**Updates:**
- Change tech stack references (Convex → PostgreSQL/Redis)
- Update deployment target (DO → Homelab K8s)
- Add Helm chart generation to workflow
- Update environment variable strategy
- Keep agent workflow the same

### 8. AGENT_MEMORY.md
**Updates:**
- Update technology stack section
- Add PostgreSQL/Redis connection patterns
- Add Helm chart best practices
- Add ARM64-specific notes
- Add homelab troubleshooting
- Keep Jina integration unchanged

## 🎯 Quick Completion Guide

To finish the remaining files, use these find/replace patterns:

### For backend-dev.md:
- `Convex functions` → `Next.js API routes`
- `useConvex` → `fetch` or `React Query`
- `mutation` → `POST/PUT/DELETE requests`
- `query` → `GET requests`
- `convex/` → `app/api/`

### For frontend-dev.md:
- `useQuery from "convex/react"` → `useQuery from "@tanstack/react-query"`
- `useMutation from "convex/react"` → `useMutation from "@tanstack/react-query"`
- `api.users.getCurrentUser` → `fetch('/api/users/me')`
- `ConvexProvider` → `QueryClientProvider`

### For CLAUDE.md:
- `Convex (serverless functions, real-time database)` → `PostgreSQL + Redis + Next.js API Routes`
- `Digital Ocean App Platform` → `Kubernetes ARM64 + ArgoCD`
- `GitHub Actions` → `Gitea Actions`

### For AGENT_MEMORY.md:
Add new sections for:
- PostgreSQL connection with Prisma
- Redis connection patterns
- Helm chart structure
- ARM64 Docker builds
- External Secrets usage

## 📝 Priority Order

1. **backend-dev.md** - Critical for API implementation
2. **frontend-dev.md** - Critical for UI data fetching
3. **CLAUDE.md** - Important for orchestration
4. **AGENT_MEMORY.md** - Important for shared context
5. **qa-engineer.md** - Minor updates only
6. **Finish dba.md** - Complete remaining sections
7. **Finish software-architect.md** - Complete remaining sections

## ✨ What's Working Now

The DevOps agent can already:
- Generate Helm charts for your homelab
- Create Gitea Actions CI/CD workflows
- Build ARM64 Docker images
- Deploy to Kubernetes via ArgoCD
- Configure PostgreSQL + Redis Helm subcharts

You can start using it immediately for deploymentrelated tasks!

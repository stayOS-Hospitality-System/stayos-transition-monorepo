# StayOS Organization Repository Migration Plan

**Target Organization:** `stayOS-Hospitality-System`  
**Status:** Proposed migration plan  
**Related References:** [STAYOS_MASTER_BLUEPRINT.md](STAYOS_MASTER_BLUEPRINT.md), [PROJECT_STATUS.md](PROJECT_STATUS.md), [ORGANIZATION_GIT_MIGRATION_COMMANDS.md](ORGANIZATION_GIT_MIGRATION_COMMANDS.md), [PLATFORM_SHARED_LIBS_PUBLISH_READINESS_PLAN.md](PLATFORM_SHARED_LIBS_PUBLISH_READINESS_PLAN.md)

---

## 1. Objective

Move StayOS from its current transition-era repository into a **hybrid repository strategy** under the GitHub organization, with:

- separate repositories for independently deployable services
- shared repositories for infrastructure, contracts, and common libraries
- a service template repo to standardize CI/CD, security, observability, and testing

This plan also preserves an important truth already documented elsewhere: **the platform implementation is still partial and the required test pyramid is not yet complete**.

---

## 2. Recommended Migration Strategy

Use a **two-step migration** instead of splitting everything at once:

1. **Move the current repository into the organization as a transitional source repo**
2. **Incrementally split target repositories with history preservation**

Recommended transitional repository name:

- `stayos-transition-monorepo`

This keeps the current codebase intact while the organization structure is rolled out safely.

---

## 3. Current-to-Target Repository Map

| Current Location | Target Repository | Notes |
|---|---|---|
| `infrastructure/` | `platform-infra` | Terraform, Kubernetes, monitoring, deployment scripts |
| `api/` | `platform-contracts` | OpenAPI specs, schemas, reusable contract assets |
| `sdks/` + reusable client generation assets | `platform-shared-libs` | API clients and shared client libraries |
| `services/shared/` | `platform-shared-libs` | Shared utilities, tracing/logging helpers, common types |
| `services/auth-service/` | `service-auth` | Independently deployable auth service |
| `services/property-service/` | `service-pms` | Property management service |
| `services/reservation-service/` | `service-reservations` | Reservation domain |
| `services/restaurant-service/` | `service-pos-orders` | Restaurant/POS service seed |
| `services/payment-service/` | `service-payments` | Payments and billing |
| `services/guest-service/` | `service-guests-crm` | Guest profile / CRM service |
| `services/notification-service/` | `service-notifications` | Messaging and notification service |
| `services/storage-service/` | `service-storage` | File/media storage |
| `services/api-gateway/` | `service-api-gateway` | Gateway should remain separately deployable |
| `services/analytics-service/` | `service-analytics` initially, later evaluate `data-platform` | Current analytics service is not yet a full data platform |
| root `docs/` cross-cutting architecture/status docs | keep in transition repo initially, then distribute | Master blueprint/status docs should guide the split |
| `backend/` | transitional legacy repo content | Extract reusable pieces, then decommission gradually |

---

## 4. Target Repositories in the Organization

### Platform Repositories

1. `platform-infra`
2. `platform-contracts`
3. `platform-shared-libs`
4. `service-template`

### Service Repositories (Wave 1)

1. `service-auth`
2. `service-pms`
3. `service-reservations`
4. `service-pos-orders`
5. `service-payments`
6. `service-api-gateway`

### Service Repositories (Wave 2)

1. `service-guests-crm`
2. `service-notifications`
3. `service-storage`
4. `service-analytics`

### Future Product Repositories

1. `frontend-admin-portal`
2. `mobile-guest-app`
3. `mobile-staff-app`
4. `edge-runtime`
5. `data-platform`

---

## 5. Required Internal Structure Per Service Repository

Each service repository should converge on:

- `src/`
- `test/`
- `contracts/`
- `helm/`
- `docs/adr/`
- `migrations/`
- `ops/runbooks/`
- `.github/workflows/`
- `Dockerfile`

Current status: most services already have `src/`, `tests/`, `package.json`, `tsconfig.json`, and in some cases `migrations/`, but most do **not yet** have `contracts/`, `helm/`, `docs/adr/`, `ops/runbooks/`, or service-local GitHub workflows.

---

## 6. Migration Phases

### Phase A - Organization Bootstrap

- create the target repositories in `stayOS-Hospitality-System`
- define repository naming conventions
- set branch protection, CODEOWNERS, and baseline security settings
- create `service-template` first

### Phase B - Preserve Current Work

- move the current repository into the organization as `stayos-transition-monorepo`
- keep it as the source of truth during extraction
- do not stop delivery work while repo extraction is in progress

### Phase C - Extract Platform Foundations

- split `platform-contracts` from `api/`
- split `platform-infra` from `infrastructure/`
- split `platform-shared-libs` from `services/shared/` and shared SDK assets

### Phase D - Extract Service Repositories

- start with `service-auth`, `service-pms`, `service-reservations`, `service-pos-orders`, `service-api-gateway`
- preserve history using subtree/filter-repo style extraction
- remove `file:` local dependency coupling and publish shared libraries properly

### Phase E - Standardize Delivery Quality

- apply the `service-template` baseline to every service repo
- add contract validation, security scanning, and service-local CI
- add service-local Helm/deployment assets
- document runbooks and ADRs in each repo

### Phase F - Retire Transitional Legacy Areas

- progressively decommission `backend/`
- move reusable middleware/utilities into shared libraries or service-local code
- keep `CURRENT_STATE.md`, `PROJECT_STATUS.md`, and the master blueprint aligned with actual migration progress

---

## 7. Development Workflow to Adopt

- **Trunk-based development**
- short-lived feature branches
- small PRs merged frequently
- feature flags for incomplete work
- branch protection on `main`

Every PR should require:

- peer review
- passing CI
- contract validation
- security checks
- architecture review for cross-cutting changes

---

## 8. Testing Standard to Enforce Across Repositories

The organization migration should not just split code; it should enforce the required test pyramid:

- unit tests
- service integration tests
- contract tests
- end-to-end tests for critical flows
- performance tests
- chaos/resilience tests for critical services

Critical flows to automate early:

- create reservation
- modify/cancel reservation
- check-in/check-out
- POS order and charge posting
- payment authorization/refund
- housekeeping task completion

---

## 9. Recommended First Execution Wave

The safest first migration wave is:

1. create `service-template`
2. move current repo to `stayos-transition-monorepo`
3. extract `platform-contracts`
4. extract `platform-infra`
5. extract `platform-shared-libs`
6. extract `service-auth`
7. extract `service-pms`

This gives the organization a stable platform skeleton before splitting every remaining service.

---

## 10. Immediate Next Actions

1. confirm the final repository names in the organization
2. decide whether the current repo should become `stayos-transition-monorepo`
3. create `service-template`
4. extract `platform-contracts`, `platform-infra`, and `platform-shared-libs`
5. standardize one service repo fully (`service-auth`) before cloning the pattern across the rest

This is the recommended path to align StayOS with the hybrid repository blueprint while preserving delivery continuity and reducing migration risk.
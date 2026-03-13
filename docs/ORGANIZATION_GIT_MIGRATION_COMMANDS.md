# StayOS Organization Git Migration Commands

**Target Organization:** `stayOS-Hospitality-System`  
**Execution Model:** create empty repositories first, then run the commands below from the current StayOS repository  
**Strategy:** preserve history with `git subtree split`

---

## 1. Repositories to Create First

Create these empty repositories in the GitHub organization before running any push commands:

- `stayos-transition-monorepo`
- `platform-contracts`
- `platform-infra`
- `platform-shared-libs`
- `service-auth`

---

## 2. Preflight Safety Commands

Run these from the current repository root:

```bash
git rev-parse --show-toplevel
git branch --show-current
git status --short

export ORG="stayOS-Hospitality-System"
export CURRENT_BRANCH="$(git branch --show-current)"
export SOURCE_REPO="stayos-transition-monorepo"

git tag "pre-org-migration-$(date +%Y%m%d-%H%M%S)"
```

Only continue when `git status --short` is clean.

---

## 3. Move the Current Repository into the Organization

If a local `origin` already exists, preserve it first:

```bash
git remote get-url origin >/dev/null 2>&1 && git remote rename origin pre-org-origin || true
git remote add origin "git@github.com:${ORG}/${SOURCE_REPO}.git"
git push -u origin "${CURRENT_BRANCH}:main"
git push origin --tags
```

If your local default branch is already `main`, the last push command can also be run as:

```bash
git push -u origin main
```

---

## 4. Split and Push `platform-contracts`

```bash
git subtree split --prefix=api -b split/platform-contracts
git push "git@github.com:${ORG}/platform-contracts.git" split/platform-contracts:main
git branch -D split/platform-contracts
```

---

## 5. Split and Push `platform-infra`

```bash
git subtree split --prefix=infrastructure -b split/platform-infra
git push "git@github.com:${ORG}/platform-infra.git" split/platform-infra:main
git branch -D split/platform-infra
```

---

## 6. Split and Push `platform-shared-libs`

Start with the current shared service package history:

```bash
git subtree split --prefix=services/shared -b split/platform-shared-libs
git push "git@github.com:${ORG}/platform-shared-libs.git" split/platform-shared-libs:main
git branch -D split/platform-shared-libs
```

After that push, move additional shared SDK/client-generation assets into that repository in follow-up PRs rather than trying to force them into the initial split.

---

## 7. Split and Push `service-auth`

Run this only after the auth-service scaffolding in `services/auth-service/` is committed:

```bash
git subtree split --prefix=services/auth-service -b split/service-auth
git push "git@github.com:${ORG}/service-auth.git" split/service-auth:main
git branch -D split/service-auth
```

Because the current service still depends on `@stayos/shared` via `file:../shared`, the first follow-up change in `service-auth` should replace that local file dependency with a published/shared package version from `platform-shared-libs`.

For the exact decoupling sequence, see `services/auth-service/docs/SHARED_LIBRARY_DECOUPLING_PLAN.md` in the transition repository before extraction.

---

## 8. Recommended Verification After Each Split

Clone each new repository into a temporary location and verify that history and files look correct:

```bash
git clone "git@github.com:${ORG}/platform-contracts.git" /tmp/platform-contracts
git clone "git@github.com:${ORG}/platform-infra.git" /tmp/platform-infra
git clone "git@github.com:${ORG}/platform-shared-libs.git" /tmp/platform-shared-libs
git clone "git@github.com:${ORG}/service-auth.git" /tmp/service-auth
```

Then validate inside each clone with commands such as:

```bash
git log --oneline --decorate -5
find . -maxdepth 2 -type f | sort | head -50
```

---

## 9. Next Repositories After `service-auth`

Repeat the same pattern for the next extraction wave:

```bash
git subtree split --prefix=services/property-service -b split/service-pms
git push "git@github.com:${ORG}/service-pms.git" split/service-pms:main
git branch -D split/service-pms

git subtree split --prefix=services/reservation-service -b split/service-reservations
git push "git@github.com:${ORG}/service-reservations.git" split/service-reservations:main
git branch -D split/service-reservations
```

---

## 10. Important Constraints

- These commands preserve history for the selected folder only.
- Nested service-local assets added under `services/auth-service/.github`, `contracts`, `helm`, `docs`, and `ops` will become root-level files automatically after the subtree split.
- The current repository should remain active as `stayos-transition-monorepo` until shared dependencies, contracts, and service delivery pipelines have been stabilized.
- This migration sequence does **not** mean the platform is complete; the required test pyramid is still unfinished and must continue to be built out during repository extraction.
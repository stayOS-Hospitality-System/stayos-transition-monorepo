# Platform Shared Libs Publish & Readiness Plan

**Target Repository:** `platform-shared-libs`  
**Primary Package:** `@stayos/shared`  
**Recommended Registry:** GitHub Packages under `stayOS-Hospitality-System`

---

## 1. Objective

Turn the current `services/shared` package into a publishable, versioned shared-library repository that other StayOS services can consume without monorepo-local filesystem coupling.

This is a prerequisite for making extracted services such as `service-auth` truly independent.

---

## 2. Current Readiness Snapshot

Observed in the current transition repository:

- `services/shared/package.json` already defines `@stayos/shared`
- `main` and `types` already point to `dist/index.js` and `dist/index.d.ts`
- `npm run build` succeeds
- `npm test -- --passWithNoTests` succeeds, but there are no real tests
- `npm run lint` currently fails because no ESLint config is in scope
- `src/` currently contains generated `.js`, `.d.ts`, and `.map` artifacts alongside `.ts`
- there is no dedicated package publish workflow yet
- there is no evident package registry auth/publish configuration yet

Conclusion: the package is **close to buildable**, but **not yet publish-ready as a disciplined shared library**.

---

## 3. Minimum Compatibility Surface to Preserve First

Before the first publish, preserve the shared API currently required by `service-auth`:

- `Logger`
- `Tracer`
- `Result`
- `UseCase`
- `Entity`
- `AggregateRoot`
- `ValueObject`

Avoid breaking these exports during the first extraction/publish cycle.

---

## 4. Required Readiness Work Before First Publish

### A. Repository Hygiene

In the extracted `platform-shared-libs` repository:

1. keep `src/` as the source of truth
2. stop committing generated build artifacts into `src/`
3. keep compiled output only in `dist/`
4. add or confirm `.gitignore` entries for:
   - `dist/`
   - coverage output
   - local logs

### B. Package Metadata Hardening

Update `package.json` to include at least:

- `repository`
- `publishConfig`
- `files`
- `homepage` or docs reference if desired

Recommended intent:

- publish only the built package surface needed by consumers
- avoid accidental publication of repository-only files

### C. Quality Gate Baseline

Add a service-local/package-local baseline for:

- ESLint configuration
- test execution that works in the repo by design
- type-safe build verification in CI

At minimum, the package should pass:

- `npm ci`
- `npm run build`
- `npm run lint`
- `npm test`

### D. Release Workflow

Add a dedicated GitHub Actions workflow in `platform-shared-libs` for:

1. install dependencies
2. build
3. lint
4. test
5. publish on tag or approved release event

If GitHub Packages is used, the workflow should authenticate with:

- `NODE_AUTH_TOKEN`
- repository/package permissions suitable for publishing

Do not commit a real token to the repository.

---

## 5. Recommended Registry and Publishing Model

### Recommended choice

Use **GitHub Packages** first because it aligns naturally with the new GitHub organization.

Recommended package ownership model:

- repo: `stayOS-Hospitality-System/platform-shared-libs`
- package: `@stayos/shared`

### Practical implications

- CI for consumer services may need registry authentication if the package is private
- local developer setup may require `.npmrc` configuration
- release/version policy should be explicit before multiple services depend on the package

---

## 6. Suggested First-Publish Package Shape

The first published version should stay conservative:

- keep the current package name: `@stayos/shared`
- keep `main` and `types` pointing to `dist/`
- preserve current export names from `src/index.ts`
- avoid refactoring internal folder structure unless it does not affect the public API

Recommended first publish target:

- `1.0.x` if preserving current compatibility

Use semver consistently and tag the exact version that `service-auth` will consume first.

---

## 7. Consumer Rollout Sequence

### First consumer

Use `service-auth` as the first consumer after publish.

In the extracted `service-auth` repository:

1. replace `file:../shared` with the published version of `@stayos/shared`
2. remove TypeScript path remapping
3. remove Jest module remapping
4. simplify Dockerfile so it no longer copies the shared library from the monorepo
5. validate in CI and locally

### Later consumers

After `service-auth` is stable, migrate the remaining services one by one rather than all at once.

---

## 8. Validation Checklist for `platform-shared-libs`

Before declaring the shared library publish-ready, confirm all of the following:

- package builds cleanly from a fresh clone
- no local monorepo path assumptions remain
- lint passes with a committed config
- tests pass or the package intentionally documents why coverage is still minimal
- published artifact can be installed by a clean consumer repository
- `service-auth` can build against the published package version

---

## 9. Risks and Watchouts

- publishing too early while `src/` still contains generated artifacts
- private registry auth breaking CI for extracted services
- changing shared exports before first consumer adoption stabilizes
- assuming package publish readiness means the platform test pyramid is complete

The shared package migration improves repository independence, but it does **not** prove overall platform readiness.

---

## 10. Recommended Immediate Next Actions

1. extract `services/shared` into `platform-shared-libs`
2. clean source/build artifact boundaries in that repo
3. add package-local lint configuration and package CI
4. add publish metadata and release workflow
5. publish the first `@stayos/shared` version
6. update `service-auth` to consume the published package
7. validate `service-auth` fully after the switch

This is the cleanest path to removing the current monorepo-local shared-library coupling.
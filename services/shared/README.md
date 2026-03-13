# StayOS Shared Library

Transition-state standalone-repo candidate for the future `platform-shared-libs` repository.

## Purpose

This package provides shared domain, application, infrastructure, and type utilities used by StayOS services.

## Current State

- package name is `@stayos/shared`
- build output targets `dist/`
- current consumer compatibility should be preserved for `service-auth`
- the required test pyramid is still incomplete

## Current Export Surface

- domain primitives such as `Entity`, `AggregateRoot`, `ValueObject`, and `Result`
- application primitives such as `UseCase` and `Mapper`
- infrastructure helpers such as `Logger` and `Tracer`

## Local Commands

- `npm run build`
- `npm run type-check`
- `npm run lint`
- `npm test`

## Transition Constraint

This package is being standardized so it can be extracted and published from `platform-shared-libs`, then consumed by services such as `service-auth` without `file:../shared` coupling.

See `../../docs/PLATFORM_SHARED_LIBS_PUBLISH_READINESS_PLAN.md` for the current publish-readiness plan.
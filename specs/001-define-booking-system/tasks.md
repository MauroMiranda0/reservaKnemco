# Tasks: Sistema de Reservaciones Knemco

**Input**: Design documents from `/specs/001-define-booking-system/`
**Prerequisites**: plan.md (required), spec.md (required for user stories), research.md, data-model.md, contracts/

**Tests**: Include unit, integration, and E2E tasks to satisfy constitutional quality gates and >=70% coverage.

**Organization**: Tasks are grouped by user story to enable independent implementation and testing of each story.

## Format: `[ID] [P?] [Story] Description`

- **[P]**: Can run in parallel (different files, no dependencies)
- **[Story]**: Which user story this task belongs to (e.g., US1, US2, US3)
- Include exact file paths in descriptions

## Phase 1: Setup (Shared Infrastructure)

**Purpose**: Initialize frontend/backend structure, tooling, and baseline project configuration.

- [ ] T001 Create backend and frontend directory skeleton from plan in `backend/src/` and `frontend/src/`
- [ ] T002 Initialize backend Node.js project and base scripts in `backend/package.json`
- [ ] T003 [P] Initialize frontend Vite React project in `frontend/package.json`
- [ ] T004 [P] Configure Tailwind brand tokens and global theme styles in `frontend/src/styles/tokens.css`
- [ ] T005 [P] Configure shared linting and formatting rules for JS/JSX in `.eslintrc.cjs` and `.prettierrc`
- [ ] T006 Configure CI workflow for lints and tests on PRs in `.github/workflows/ci.yml`

---

## Phase 2: Foundational (Blocking Prerequisites)

**Purpose**: Implement core architecture, security, persistence, and observability before user stories.

**CRITICAL**: No user story work can begin until this phase is complete.

- [ ] T007 Implement backend clean architecture bootstrap and module wiring in `backend/src/app/bootstrap.js`
- [ ] T008 [P] Implement SQLite connection, WAL mode, and transaction helper in `backend/src/infrastructure/db/sqlite-client.js`
- [ ] T009 [P] Implement database schema and migration runner for users, agenda, bookings, audit events in `backend/src/infrastructure/db/migrations/001_initial_schema.sql`
- [ ] T010 Implement encryption service for sensitive fields at rest in `backend/src/infrastructure/security/encryption-service.js`
- [ ] T011 [P] Implement JWT cookie auth middleware in `backend/src/interfaces/http/middleware/auth-middleware.js`
- [ ] T012 [P] Implement RBAC authorization middleware for `customer`/`instructor`/`admin` in `backend/src/interfaces/http/middleware/rbac-middleware.js`
- [ ] T013 Implement input sanitization and validation pipeline in `backend/src/interfaces/http/middleware/validation-middleware.js`
- [ ] T014 Implement safe error handler without stack trace leakage in `backend/src/interfaces/http/middleware/error-middleware.js`
- [ ] T015 Implement structured audit logging writer with 24-month retention policy hooks in `backend/src/infrastructure/logging/audit-log-service.js`
- [ ] T016 Implement API router registration and health endpoint in `backend/src/interfaces/http/server.js`
- [ ] T017 [P] Create base frontend API client with cookie credentials and error normalization in `frontend/src/services/api-client.js`
- [ ] T018 Add foundational unit/integration smoke tests for auth, db, and middleware in `backend/tests/integration/foundation.spec.js`

**Checkpoint**: Foundation ready - user story implementation can now begin.

---

## Phase 3: User Story 1 - Reservar una clase (Priority: P1) MVP

**Goal**: Customers can discover availability, create bookings, and cancel bookings within policy.

**Independent Test**: A customer can book an available slot, cannot overbook, and can cancel only when >=24h before start.

### Tests for User Story 1

- [ ] T019 [P] [US1] Create contract tests for `/bookings` and `/bookings/{id}/cancel` in `backend/tests/contract/bookings.contract.spec.js`
- [ ] T020 [P] [US1] Create integration tests for booking concurrency and 24-hour cancellation policy in `backend/tests/integration/bookings.integration.spec.js`
- [ ] T021 [P] [US1] Create E2E customer booking flow test in `frontend/tests/e2e/customer-booking.e2e.spec.js`

### Implementation for User Story 1

- [ ] T022 [P] [US1] Implement `Reserva` domain entity with state transitions in `backend/src/domain/entities/reserva.js`
- [ ] T023 [P] [US1] Implement booking repository for CRUD and atomic capacity checks in `backend/src/infrastructure/repositories/booking-repository.js`
- [ ] T024 [US1] Implement create-booking use case with anti-overbooking transaction in `backend/src/application/use-cases/create-booking.js`
- [ ] T025 [US1] Implement cancel-booking use case enforcing 24h policy in `backend/src/application/use-cases/cancel-booking.js`
- [ ] T026 [US1] Implement bookings HTTP controller and routes in `backend/src/interfaces/http/routes/bookings-routes.js`
- [ ] T027 [P] [US1] Implement availability and booking UI flow in `frontend/src/features/bookings/pages/booking-page.jsx`
- [ ] T028 [P] [US1] Implement booking service client methods in `frontend/src/features/bookings/services/booking-service.js`
- [ ] T029 [US1] Add audit event emission for booking create action in `backend/src/application/use-cases/create-booking.js`

**Checkpoint**: User Story 1 is independently functional and testable.

---

## Phase 4: User Story 2 - Gestionar agenda de instructor (Priority: P2)

**Goal**: Instructors can manage agenda blocks without breaking existing bookings.

**Independent Test**: An instructor can create/update/disable free blocks, and the system rejects changes affecting existing bookings.

### Tests for User Story 2

- [ ] T030 [P] [US2] Create contract tests for `/instructors/{id}/agenda` in `backend/tests/contract/agenda.contract.spec.js`
- [ ] T031 [P] [US2] Create integration tests for overlap validation and reservation-impact rejection in `backend/tests/integration/agenda.integration.spec.js`
- [ ] T032 [P] [US2] Create E2E instructor agenda management flow in `frontend/tests/e2e/instructor-agenda.e2e.spec.js`

### Implementation for User Story 2

- [ ] T033 [P] [US2] Implement `BloqueDeAgenda` domain entity and overlap rules in `backend/src/domain/entities/bloque-de-agenda.js`
- [ ] T034 [P] [US2] Implement agenda repository with conflict queries in `backend/src/infrastructure/repositories/agenda-repository.js`
- [ ] T035 [US2] Implement upsert-agenda-block use case with reservation-impact guard in `backend/src/application/use-cases/upsert-agenda-block.js`
- [ ] T036 [US2] Implement list-agenda-blocks use case in `backend/src/application/use-cases/list-agenda-blocks.js`
- [ ] T037 [US2] Implement instructor agenda HTTP routes and controller in `backend/src/interfaces/http/routes/instructor-agenda-routes.js`
- [ ] T038 [P] [US2] Implement instructor agenda UI and validations in `frontend/src/features/agenda/pages/instructor-agenda-page.jsx`
- [ ] T039 [P] [US2] Implement agenda API service client in `frontend/src/features/agenda/services/agenda-service.js`
- [ ] T040 [US2] Add audit event emission for agenda mutations in `backend/src/application/use-cases/upsert-agenda-block.js`

**Checkpoint**: User Stories 1 and 2 are both independently functional.

---

## Phase 5: User Story 3 - Supervisar operacion y auditoria (Priority: P3)

**Goal**: Admins can query audit trails and booking history for governance and incident response.

**Independent Test**: An admin can filter audit events by actor/date range and inspect booking lifecycle history.

### Tests for User Story 3

- [ ] T041 [P] [US3] Create contract tests for `/admin/audit-events` in `backend/tests/contract/audit.contract.spec.js`
- [ ] T042 [P] [US3] Create integration tests for admin-only access and filter correctness in `backend/tests/integration/audit.integration.spec.js`
- [ ] T043 [P] [US3] Create E2E admin audit dashboard flow in `frontend/tests/e2e/admin-audit.e2e.spec.js`

### Implementation for User Story 3

- [ ] T044 [P] [US3] Implement `EventoAuditoria` domain entity in `backend/src/domain/entities/evento-auditoria.js`
- [ ] T045 [P] [US3] Implement audit event repository with date/actor filters in `backend/src/infrastructure/repositories/audit-repository.js`
- [ ] T046 [US3] Implement query-audit-events use case in `backend/src/application/use-cases/query-audit-events.js`
- [ ] T047 [US3] Implement admin audit HTTP route and controller in `backend/src/interfaces/http/routes/admin-audit-routes.js`
- [ ] T048 [P] [US3] Implement admin audit page and filter UI in `frontend/src/features/admin/pages/admin-audit-page.jsx`
- [ ] T049 [P] [US3] Implement admin audit API service client in `frontend/src/features/admin/services/audit-service.js`
- [ ] T050 [US3] Implement booking lifecycle read model endpoint for admin review in `backend/src/interfaces/http/routes/admin-booking-history-routes.js`

**Checkpoint**: All user stories are independently functional and testable.

---

## Phase 6: Polish & Cross-Cutting Concerns

**Purpose**: Hardening, observability checks, performance validation, and delivery readiness.

- [ ] T051 [P] Add performance benchmark tests for read/write thresholds in `backend/tests/integration/performance.integration.spec.js`
- [ ] T052 [P] Add security regression tests for auth cookie, RBAC, and error leakage in `backend/tests/integration/security.integration.spec.js`
- [ ] T053 Validate quickstart end-to-end scenarios and record results in `specs/001-define-booking-system/quickstart.md`
- [ ] T054 [P] Update implementation notes and API usage docs in `specs/001-define-booking-system/contracts/README.md`
- [ ] T055 Run full test suite and verify >=70% coverage output in `backend/tests/coverage/coverage-summary.json`
- [ ] T056 Add explicit cancel-booking audit emission and tests in `backend/src/application/use-cases/cancel-booking.js` and `backend/tests/integration/bookings.integration.spec.js`
- [ ] T057 [P] Add E2E assertion for customer booking completion under 2 minutes in `frontend/tests/e2e/customer-booking.e2e.spec.js`
- [ ] T058 [P] Add E2E perceived-latency assertions for availability and booking confirmation in `frontend/tests/e2e/customer-booking.e2e.spec.js`

---

## Dependencies & Execution Order

### Phase Dependencies

- Setup (Phase 1): no dependencies.
- Foundational (Phase 2): depends on Setup completion; blocks all user stories.
- User Stories (Phases 3-5): depend on Foundational completion.
- Polish (Phase 6): depends on selected user stories being complete.

### User Story Dependencies

- US1 (P1): starts after Phase 2; no dependency on US2/US3.
- US2 (P2): starts after Phase 2; can run parallel with US1 but may reuse booking read models.
- US3 (P3): starts after Phase 2; depends on audit events emitted by US1/US2 for full value.

### Within Each User Story

- Tests first (contract/integration/E2E), then entities/repositories, then use cases/routes, then UI/service wiring.

---

## Parallel Execution Examples

### User Story 1

```bash
# Parallel test authoring
Task: "T019 backend/tests/contract/bookings.contract.spec.js"
Task: "T020 backend/tests/integration/bookings.integration.spec.js"
Task: "T021 frontend/tests/e2e/customer-booking.e2e.spec.js"
```

### User Story 2

```bash
# Parallel model/repository/UI tasks
Task: "T033 backend/src/domain/entities/bloque-de-agenda.js"
Task: "T034 backend/src/infrastructure/repositories/agenda-repository.js"
Task: "T038 frontend/src/features/agenda/pages/instructor-agenda-page.jsx"
```

### User Story 3

```bash
# Parallel admin reporting tasks
Task: "T045 backend/src/infrastructure/repositories/audit-repository.js"
Task: "T048 frontend/src/features/admin/pages/admin-audit-page.jsx"
Task: "T049 frontend/src/features/admin/services/audit-service.js"
```

---

## Implementation Strategy

### MVP First (User Story 1 only)

1. Complete Phase 1 and Phase 2.
2. Deliver Phase 3 (US1) end-to-end.
3. Validate policy, concurrency, and booking UX targets.

### Incremental Delivery

1. Add US1 (customer value and core booking loop).
2. Add US2 (instructor operations and schedule integrity).
3. Add US3 (admin governance and audit observability).
4. Finish polish and full non-functional validation.

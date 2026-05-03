# Research: Sistema de Reservaciones Knemco

## Decision 1: Session authentication model
- Decision: JWT en cookie HTTP-only con expiracion corta y renovacion controlada.
- Rationale: Reduce exposicion a XSS y se alinea con la constitucion de seguridad.
- Alternatives considered:
  - JWT en localStorage (rechazado por mayor riesgo XSS).
  - Session server-side pura (viable, pero menor portabilidad para cliente/API futura).

## Decision 2: Authorization enforcement
- Decision: RBAC estricto por endpoint y caso de uso (`customer`, `instructor`, `admin`).
- Rationale: Evita escalacion de privilegios y simplifica auditoria por actor.
- Alternatives considered:
  - Permisos ad-hoc por pantalla (rechazado por inconsistencia).
  - ACL detallada por recurso desde inicio (rechazado por sobrecomplejidad temprana).

## Decision 3: SQLite concurrency strategy
- Decision: Configurar WAL mode, transacciones cortas y validacion atomica de cupos.
- Rationale: Permite sostener 50 usuarios concurrentes con menor bloqueo en escritura.
- Alternatives considered:
  - Modo journal por defecto (rechazado por peor concurrencia).
  - Migrar a DB externa (rechazado por non-goals).

## Decision 4: Sensitive data protection
- Decision: Cifrado de campos sensibles a nivel aplicacion con gestion de clave por entorno.
- Rationale: Cumple requisito de cifrado en reposo sin cambiar tecnologia de persistencia.
- Alternatives considered:
  - Cifrado completo del archivo sqlite unicamente (insuficiente para control granular).
  - Sin cifrado y solo controles de acceso (no cumple constitucion).

## Decision 5: Audit log retention
- Decision: Retener logs de auditoria por 24 meses.
- Rationale: Coincide con aclaracion de spec y balancea cumplimiento con costo operativo.
- Alternatives considered:
  - 12 meses (podria ser insuficiente para investigaciones largas).
  - 36+ meses (mayor costo sin beneficio inmediato en fase actual).

## Decision 6: Testing strategy and quality gate
- Decision: Suite mixta con unitarias de dominio, integracion SQLite y E2E de flujos criticos,
  con cobertura minima de 70% y ejecucion en CI por PR.
- Rationale: Cumple constitucion y reduce rework en historias con reglas de negocio sensibles.
- Alternatives considered:
  - Solo E2E (rechazado por baja trazabilidad de fallas).
  - Solo unitarias (rechazado por falta de evidencia de integracion real).

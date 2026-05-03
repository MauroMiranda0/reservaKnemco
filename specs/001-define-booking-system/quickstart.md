# Quickstart: Sistema de Reservaciones Knemco

## Objetivo
Validar rapidamente los flujos criticos (reserva, agenda, auditoria) y los objetivos de
seguridad/rendimiento definidos para la fase de implementacion.

## Precondiciones
- Variables de entorno configuradas para JWT y cifrado de datos sensibles.
- Base SQLite inicializada con esquema y datos semilla.
- Roles disponibles: `customer`, `instructor`, `admin`.

## Escenarios de validacion

1. Reserva exitosa (US1)
- Iniciar sesion como `customer`.
- Consultar disponibilidad y reservar un bloque con cupo.
- Verificar confirmacion y decremento de capacidad.

2. Bloqueo por cupo agotado (US1)
- Intentar reservar un bloque sin cupo.
- Verificar mensaje accionable y ausencia de sobreventa.

3. Cancelacion dentro/fuera de politica (US1)
- Cancelar reserva con mas de 24h de anticipacion (debe permitir).
- Cancelar reserva con menos de 24h (debe rechazar).

4. Gestion de agenda sin afectar reservas (US2)
- Iniciar sesion como `instructor`.
- Actualizar bloques sin reservas asociadas (debe permitir).
- Intentar modificar bloque con reservas existentes (debe rechazar).

5. Auditoria operativa (US3)
- Iniciar sesion como `admin`.
- Consultar trazas por periodo y actor.
- Verificar eventos de reserva, agenda y autenticacion.

6. Seguridad base
- Verificar cookie de sesion HTTP-only.
- Verificar denegacion de acceso por RBAC en endpoints no autorizados.
- Verificar mensajes de error sin stack trace.

## Criterios de salida
- Flujos criticos pasan en E2E.
- Pruebas unitarias e integracion en verde.
- Cobertura global >=70%.
- Evidencia de auditoria generada para transacciones clave.

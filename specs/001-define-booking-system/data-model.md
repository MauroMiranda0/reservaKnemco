# Data Model: Sistema de Reservaciones Knemco

## Usuario
- Fields:
  - id (UUID, PK)
  - role (`customer` | `instructor` | `admin`)
  - fullName (string, 2..120)
  - email (string, unico, formato valido)
  - phone (string, opcional)
  - status (`active` | `inactive`)
  - createdAt (datetime)
  - updatedAt (datetime)
- Validation rules:
  - email unico e insensible a mayusculas/minusculas.
  - role obligatorio.

## BloqueDeAgenda
- Fields:
  - id (UUID, PK)
  - instructorId (FK -> Usuario.id)
  - startAt (datetime)
  - endAt (datetime)
  - capacity (integer, >0)
  - status (`active` | `disabled`)
  - createdAt (datetime)
  - updatedAt (datetime)
- Validation rules:
  - endAt > startAt.
  - no traslape entre bloques activos del mismo instructor.
- State transitions:
  - active -> disabled (solo si no afecta reservas existentes).

## Reserva
- Fields:
  - id (UUID, PK)
  - customerId (FK -> Usuario.id)
  - instructorId (FK -> Usuario.id)
  - agendaBlockId (FK -> BloqueDeAgenda.id)
  - status (`pending` | `confirmed` | `cancelled`)
  - cancellationReason (string, opcional)
  - createdAt (datetime)
  - confirmedAt (datetime, opcional)
  - cancelledAt (datetime, opcional)
- Validation rules:
  - confirmacion atomica contra disponibilidad.
  - cancelacion permitida hasta 24h antes de startAt.
- State transitions:
  - pending -> confirmed
  - confirmed -> cancelled (si cumple ventana de 24h)
  - pending -> cancelled

## EventoAuditoria
- Fields:
  - id (UUID, PK)
  - actorUserId (FK -> Usuario.id, nullable para eventos de sistema)
  - action (string)
  - targetType (`reserva` | `agenda` | `auth` | `admin`)
  - targetId (string)
  - result (`success` | `failure`)
  - metadata (json)
  - createdAt (datetime)
- Validation rules:
  - action y result obligatorios.
  - metadata sanitizada (sin datos sensibles en texto plano).
- Retention:
  - conservar 24 meses.

## Relationships
- Usuario (instructor) 1..* BloqueDeAgenda
- Usuario (customer) 1..* Reserva
- BloqueDeAgenda 1..* Reserva
- Usuario 1..* EventoAuditoria

## Concurrency and consistency notes
- Confirmacion de reserva debe ejecutarse en transaccion para prevenir sobreventa.
- Cambios de agenda que afecten reservas existentes deben rechazarse.

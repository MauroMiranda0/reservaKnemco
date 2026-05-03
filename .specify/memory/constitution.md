<!--
Sync Impact Report
- Version change: 0.0.0 -> 1.0.0
- Modified principles:
  - Template Principle 1 -> I. Arquitectura Limpia y Stack Fijo
  - Template Principle 2 -> II. Seguridad por Defecto
  - Template Principle 3 -> III. Rendimiento y Confiabilidad Operativa
  - Template Principle 4 -> IV. Consistencia Visual y de Integracion
  - Template Principle 5 -> V. Calidad, Trazabilidad y Cumplimiento
- Added sections:
  - Restricciones y Alcance
  - Flujo de Desarrollo y Entrega
- Removed sections:
  - None
- Templates requiring updates:
  - ✅ updated: .specify/templates/plan-template.md
  - ✅ updated: .specify/templates/spec-template.md
  - ✅ updated: .specify/templates/tasks-template.md
  - ⚠ pending review: .specify/templates/commands/*.md (directory not present)
- Follow-up TODOs:
  - TODO(RATIFICATION_DATE): Confirmar fecha formal de ratificacion con Knemco.
-->

# Knemco Booking System Constitution

## Core Principles

### I. Arquitectura Limpia y Stack Fijo
El sistema MUST implementarse con React 18+ y Vite en frontend, Node.js LTS en backend,
JavaScript ES6+ y SQLite local via better-sqlite3. La separacion de responsabilidades de
Clean Architecture es obligatoria (dominio, aplicacion, infraestructura, interfaces),
evitando acoplamiento directo entre UI y persistencia.
Rationale: reduce complejidad accidental, facilita mantenimiento y protege decisiones
tecnicas acordadas por negocio.

### II. Seguridad por Defecto
La autenticacion MUST usar JWT almacenado en cookies HTTP-only. La autorizacion MUST usar
RBAC con roles `customer`, `instructor` y `admin`. Toda entrada de usuario MUST sanitizarse
y los datos sensibles en reposo MUST cifrarse. Los errores expuestos a usuario final MUST
ser claros y accionables, y MUST NOT incluir stack traces.
Rationale: minimizar superficie de ataque, cumplir expectativas regulatorias y evitar fuga
de informacion sensible.

### III. Rendimiento y Confiabilidad Operativa
Los cambios MUST preservar objetivos operativos: lecturas < 200 ms, escrituras < 500 ms,
soporte de 50 usuarios concurrentes en SQLite y 99.5% de uptime en horario operativo.
Las decisiones de diseno que afecten estos umbrales MUST documentarse en plan y validarse
con pruebas o mediciones reproducibles.
Rationale: asegurar experiencia consistente para usuarios y operacion estable para el cliente.

### IV. Consistencia Visual y de Integracion
La UI MUST respetar tokens de marca definidos (colores, tipografia, radios, sombras,
interacciones) y heredar variables CSS de la landing principal para integracion en
`https://knemco.ca/reservar` mediante subdominio o reverse proxy. Se MUST usar Tailwind CSS
extendido con design tokens de marca, sin librerias UI que rompan consistencia visual.
Rationale: proteger identidad de marca y reducir friccion al integrar con el sitio principal.

### V. Calidad, Trazabilidad y Cumplimiento
Todo cambio MUST incluir estrategia de pruebas unitarias, integracion y E2E para flujos
criticos, y el repositorio MUST mantener al menos 70% de cobertura. Linters y tests MUST
ejecutarse en cada Pull Request via GitHub Actions. Cada transaccion y reservacion MUST dejar
traza en logs internos. El producto MUST cumplir regulaciones canadienses de proteccion de
datos personales y mantenerse como software propietario exclusivo de Knemco.
Rationale: garantizar calidad verificable, auditoria completa y cumplimiento legal.

## Restricciones y Alcance

- El sistema MUST NOT usar bases de datos NoSQL ni servicios externos en la nube para
  persistencia.
- El sistema MUST NOT implementar pasarelas de pago en esta fase; el alcance se limita a
  reservacion y agenda.
- El proyecto MUST mantenerse en JavaScript/JSX puro; TypeScript queda fuera de alcance.

## Flujo de Desarrollo y Entrega

- Cada especificacion de feature MUST incluir requisitos de seguridad, rendimiento,
  observabilidad y no-objetivos.
- Cada plan de implementacion MUST aprobar un Constitution Check antes de diseno detallado y
  volver a validarse antes de desarrollo.
- Ningun cambio se considera listo si no demuestra cumplimiento de cobertura, pruebas de
  integracion SQLite y validacion de flujos criticos E2E.

## Governance
Esta constitucion prevalece sobre practicas contradictorias en documentos de trabajo.
Toda enmienda MUST incluir: (1) propuesta escrita, (2) impacto en plantillas y flujos,
(3) plan de migracion para trabajo en curso, y (4) aprobacion explicita de responsables
tecnicos y de negocio.

Versionado de la constitucion:
- MAJOR: eliminacion o redefinicion incompatible de principios o gobernanza.
- MINOR: adicion de principios/secciones o expansion material de obligaciones.
- PATCH: aclaraciones editoriales sin cambio normativo.

Cumplimiento:
- Cada PR MUST registrar verificacion de cumplimiento constitucional en revision.
- Incumplimientos MUST documentarse en plan con justificacion y fecha objetivo de remediacion.
- Revisiones de cumplimiento MUST ejecutarse al menos en cada release planificado.

**Version**: 1.0.0 | **Ratified**: TODO(RATIFICATION_DATE): Fecha inicial no registrada en el repositorio. | **Last Amended**: 2026-05-03

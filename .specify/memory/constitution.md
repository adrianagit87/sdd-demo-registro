<!--
SYNC IMPACT REPORT
=================
Version change: (none) → 1.0.0  (initial ratification)

Modified principles: N/A (initial ratification)

Added sections:
  - Core Principles
      I.   ISTQB-First (NON-NEGOTIABLE)
      II.  Zero Happy-Path-Only (NON-NEGOTIABLE)
      III. States Must Be Explicit (NON-NEGOTIABLE)
      IV.  Error Leakage Forbidden (NON-NEGOTIABLE)
      V.   Gatekeeping Before Code (NON-NEGOTIABLE)
  - Technology & Security Constraints
  - Development Workflow & Quality Gates
  - Governance

Removed sections: N/A

Templates requiring updates:
  - ⚠ .specify/templates/spec-template.md   — pending alignment with P1 (ISTQB techniques),
       P2 (4 input categories), P3 (states/transitions), and the mandatory spec structure
       (inputs, outputs, errors enumerated, side effects, business rules).
  - ⚠ .specify/templates/plan-template.md   — pending alignment: Constitution Check must
       reference P1–P5 and the gating rules.
  - ⚠ .specify/templates/tasks-template.md  — pending alignment: task categories must include
       ISTQB technique tasks, gate-validation tasks, and security tasks (rate limiting,
       bcrypt cost, zod boundary validation).
  - ⚠ .specify/templates/checklist-template.md — pending alignment: must include checklist
       items derived from P1–P5 to make the QA gate enforceable.

Follow-up TODOs: none
-->

# SDD-Demo-Registro Constitution

Endpoint de registro de usuario para una plataforma de e-learning. Demo pedagógica que muestra cómo
un QA Senior aplica Spec-Driven Development con las técnicas de diseño de pruebas del Cap. 4 ISTQB.

## Core Principles

### I. ISTQB-First (NON-NEGOTIABLE)

Cada especificación funcional MUST documentar explícitamente la aplicación de las cuatro técnicas
de diseño de pruebas del Cap. 4 ISTQB antes de avanzar a la fase de planificación:

- **Partición de equivalencia**: clases válidas e inválidas para cada input.
- **Análisis de valores límite**: mínimo, mínimo+1, máximo-1, máximo, y un valor fuera de rango por
  cada extremo.
- **Tabla de decisión**: condiciones × acciones cubriendo todas las combinaciones relevantes,
  incluidas las imposibles que MUST quedar marcadas como tales.
- **Transición de estados**: estados, eventos, transiciones permitidas y transiciones prohibidas.

Una spec sin las cuatro técnicas está incompleta por definición y MUST NOT avanzar a `/speckit-plan`.

**Rationale**: las cuatro técnicas son redes complementarias; cada una atrapa una clase de defecto
que las otras dejan pasar. Saltarse el paso traslada el costo del defecto a fases donde corregirlo
cuesta órdenes de magnitud más.

### II. Zero Happy-Path-Only (NON-NEGOTIABLE)

Cada caso de uso MUST cubrir, como mínimo, las cuatro categorías de comportamiento:

- Entrada válida típica.
- Entrada en valores límite.
- Entrada inválida (sintáctica o semánticamente).
- Comportamiento ante error o excepción del sistema (timeout, fallo de DB, dependencia caída).

Una especificación que documente únicamente el camino feliz MUST NOT pasar la compuerta de
clarificación y MUST NOT avanzar a `/speckit-plan`.

**Rationale**: el happy path es la fracción más pequeña del comportamiento real. Los defectos viven
en los bordes; ignorarlos en la spec equivale a delegar el descubrimiento al usuario final.

### III. States Must Be Explicit (NON-NEGOTIABLE)

Toda funcionalidad con estado (formularios, sesiones, flujos de registro, operaciones asíncronas)
MUST declarar:

- El conjunto cerrado de estados permitidos.
- Las transiciones permitidas: origen, evento disparador, destino, y guardas.
- Las transiciones explícitamente prohibidas, con la razón por la cual lo están.

Lo que no esté declarado prohibido SHALL ser asumido permitido por la IA implementadora. Por eso
las transiciones prohibidas MUST aparecer en el modelo, no quedar implícitas.

**Rationale**: los bugs más caros viven en transiciones que nadie pensó. Hacer explícito lo
prohibido es el único antídoto disciplinado cuando el código se genera asistido por IA.

### IV. Error Leakage Forbidden (NON-NEGOTIABLE)

Las respuestas de error visibles al cliente MUST NOT revelar:

- Si un email o nombre de usuario existe en el sistema.
- Cuál campo específico falló cuando esa información sea sensible (auth, registro, recuperación
  de contraseña).
- Stack traces, identificadores internos, queries, ni detalles de infraestructura.

Reglas operativas:

- Logs internos MUST capturar el detalle preciso para diagnóstico operativo.
- Los tiempos de respuesta MUST ser estables ante "existe vs no existe" en flujos sensibles, para
  no habilitar enumeración por timing.
- Errores genéricos hacia afuera; errores precisos en logs internos.

**Rationale**: la diferencia entre un error genérico y un error específico al exterior es la
diferencia entre un sistema seguro y un oráculo de enumeración para un atacante.

### V. Gatekeeping Before Code (NON-NEGOTIABLE)

La progresión a través del flujo SDD MUST respetar las siguientes compuertas:

- `/speckit-clarify` MUST ejecutarse y todos los huecos identificados MUST quedar resueltos antes
  de `/speckit-plan`.
- `/speckit-checklist` MUST ejecutarse y aprobarse desde la mirada QA antes de `/speckit-implement`.
- `/speckit-analyze` SHOULD ejecutarse antes de la implementación final cuando existan múltiples
  artefactos cruzados (spec + plan + tasks).

Una fase NO comienza hasta que la compuerta previa quedó documentada como aprobada (engram o
archivo).

**Rationale**: las compuertas son el mecanismo físico que impide que ambigüedades de la spec
lleguen al código. Sin compuertas, la presión por avanzar disuelve la disciplina; con compuertas,
la disciplina queda enforced por el proceso, no por la fuerza de voluntad.

## Technology & Security Constraints

### Stack obligatorio

- Node.js 20+ con TypeScript en modo `strict`.
- Express como framework HTTP.
- Prisma sobre PostgreSQL como ORM.
- Vitest como test runner único.
- `zod` como librería de validación de schemas en cada borde.

Cualquier desviación del stack MUST justificarse en una enmienda formal a esta constitución (ver
Governance).

### Seguridad obligatoria

- Passwords MUST hashearse con `bcrypt` con factor de costo ≥ 12.
- Validación `zod` MUST aplicarse en tres bordes:
  1. Entrada HTTP (controller / route handler).
  2. Entrada al servicio de dominio (application service).
  3. Antes de toda persistencia (repository).
- Endpoints de autenticación y de registro MUST aplicar rate limiting; el límite numérico y la
  ventana de tiempo MUST documentarse en la spec del endpoint correspondiente.
- El Principio IV (Error Leakage Forbidden) aplica a la totalidad de las respuestas de error de la
  API; cualquier desviación requiere justificación explícita y aprobada en la spec.

## Development Workflow & Quality Gates

### Estructura obligatoria de toda spec

Cada especificación MUST declarar de forma explícita los siguientes bloques. La ausencia de
cualquiera de ellos vuelve la spec inadmisible para la compuerta de clarificación:

- **Inputs**: nombre, tipo, reglas de validación (longitud, formato, dominio, requerido/opcional).
- **Outputs**: payload de éxito y código HTTP por cada escenario exitoso.
- **Errores**: catálogo enumerado con `{código interno, código HTTP, mensaje al cliente, mensaje al
  log interno}` por cada error posible.
- **Side effects**: persistencia, eventos emitidos, llamadas a servicios externos, mutaciones de
  estado fuera del agregado.
- **Reglas de negocio**: invariantes y condiciones que el dominio MUST mantener antes, durante, y
  después del caso de uso.

### Compuertas operativas

| Gate | Comando | Bloqueante | Artefacto de aprobación |
|------|---------|------------|-------------------------|
| Clarificación | `/speckit-clarify` antes de `/speckit-plan` | Sí | Spec actualizada con respuestas resueltas |
| Checklist QA | `/speckit-checklist` antes de `/speckit-implement` | Sí | Checklist aprobada (engram o archivo) |
| Análisis cruzado | `/speckit-analyze` antes del implement final | Recomendado | Reporte de consistencia |

Cada gate aprobado MUST quedar registrado como artefacto auditable. Saltarse una compuerta
bloqueante es una violación constitucional.

## Governance

Esta constitución supersede cualquier otra práctica o convención del repositorio. Cualquier
conflicto entre código, plantillas, o documentación frente a esta constitución se resuelve a favor
de la constitución.

### Procedimiento de enmienda

1. Toda enmienda MUST entrar como Pull Request dedicado, con justificación técnica explícita.
2. Si la enmienda afecta artefactos existentes (specs, plans, tasks, templates), MUST incluir el
   plan de migración correspondiente.
3. La versión MUST incrementarse según semver:
   - **MAJOR**: remoción o redefinición incompatible de un principio existente.
   - **MINOR**: nuevo principio, nueva sección normativa, o expansión material de uno existente.
   - **PATCH**: clarificación, redacción, o refinamiento no semántico.
4. Las fechas (`Ratified`, `Last Amended`) MUST mantenerse en formato `YYYY-MM-DD`.

### Cumplimiento

- Todo PR que toque specs, plans, tasks, o código de producción MUST verificar el cumplimiento
  explícito de los Principios I–V.
- Toda complejidad agregada MUST justificarse en la spec o en el plan; la complejidad sin
  justificación es removible por defecto en revisión.
- La revisión usa esta constitución como referencia normativa; la guía operativa de runtime y
  estilo del agente vive en `CLAUDE.md` y NO sustituye a esta constitución.

**Version**: 1.0.0 | **Ratified**: 2026-04-30 | **Last Amended**: 2026-04-30

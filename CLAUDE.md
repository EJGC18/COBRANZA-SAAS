# Reglas del proyecto

## Contexto
SaaS multi-tenant de cobranza para distribuidoras. Lee `README.md` y `docs/00-plan-maestro.md` antes de actuar.

## Roles
- **Emanuel (humano)**: orquestador. Decide, aprueba y revisa. Nada pasa de fase sin su visto bueno.
- **Agente principal (Claude Code)**: coordina y delega a los subagentes de `.claude/agents/`.
- **Subagentes**: planificador, investigador, analista-requisitos, desarrollador, auditor-seguridad, qa-pruebas.

## Flujo
1. El planificador descompone la tarea en pasos pequeños y verificables.
2. El agente principal delega cada paso al subagente adecuado.
3. El desarrollador implementa; qa-pruebas y auditor-seguridad revisan.
4. Nada se da por hecho sin evidencia (prueba ejecutada, cita de fuente, diff revisado).
5. Cada decisión relevante se registra en `docs/decisiones/` (una página por decisión).

## Reglas
- Todo cambio va en una rama y un commit pequeño con mensaje claro.
- No inventar requisitos: si falta información del cliente, anotarla como pregunta abierta en `docs/preguntas-abiertas.md`.
- Multi-tenant desde el inicio: toda tabla y consulta lleva `tenant_id`.
- Sin secretos en el repo. Variables de entorno y `.env.example`.
- No enviar datos reales de clientes (nombres, teléfonos, saldos) a servicios de IA durante el desarrollo (RN-69). Usar datos ficticios.
- Comentarios solo cuando explican un porqué. Sin comentarios que repitan el código.
- Documentos y comentarios en español; nombres de código en inglés.

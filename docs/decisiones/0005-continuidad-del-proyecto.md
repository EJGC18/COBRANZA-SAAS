# 0005. Continuidad del proyecto

- Fecha: 2026-12-10
- Estado: aceptada
- Decide: Emanuel
- PA que resuelve: PA-20

## Contexto

PA-20 preguntaba cómo reducir la dependencia de una sola persona (documentación, tecnologías comunes, acceso al repositorio). Carlos respondió: "Solo te pido saber dónde quedan mis datos y poder acceder al código o a una copia si no sigues" (`docs/05-respuestas-validacion-carlos.md`).

## Decisión

Para la continuidad del proyecto se mantienen:

- README del repositorio.
- Registro de decisiones en `docs/decisiones/`.
- Pruebas.
- Comentarios que explican el porqué.

Carlos tiene acceso al repositorio o a una copia del código si Emanuel no sigue.

## Motivo

- Dependencia de una sola persona: es la tercera preocupación de Carlos ("si mi cobranza queda en manos de alguien que ya no está, estoy peor que ahora", P28 punto 3). Quiere poder conseguir a otro programador (P22).
- Pedido explícito de Carlos: "poder acceder al código o a una copia si no sigues" (PA-20, RN-93).
- README, registro de decisiones, pruebas y comentarios que explican el porqué permiten que otro programador entienda el proyecto. El registro de decisiones y los comentarios que explican el porqué ya son reglas del proyecto (`CLAUDE.md`).

## Consecuencias

- PA-20 pasa a "Resueltas".
- Se agrega RN-93 (candidata a RNF o contrato) con el acceso de Carlos al código o a una copia.
- Pendiente: si el acceso es al repositorio o a una copia, desde cuándo y bajo qué condiciones no está definido; es materia de contrato (L-09 en `docs/investigacion-legal.md` trata el contrato de servicio).

## Historial

- 2026-12-10: decisión registrada (aceptada).
- 2026-12-10: se completó el motivo con lo que dicen los documentos.

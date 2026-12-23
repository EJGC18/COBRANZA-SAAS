# 0003. Base de datos PostgreSQL

- Fecha: 2026-12-10
- Estado: aceptada
- Decide: Emanuel
- PA que resuelve: PA-16 (parcial)

## Contexto

PA-16 preguntaba dónde se aloja la información. Carlos pidió saber dónde quedan sus datos (`docs/05-respuestas-validacion-carlos.md`). La Ley 81 de 2019 menciona el consentimiento para transferencias de datos, nacionales o transfronterizas; si el servidor está en el extranjero esto importa, y L-04 de `docs/investigacion-legal.md` sigue sin respuesta.

RN-70 exige que los datos de cada empresa estén completamente separados, y las reglas del proyecto piden `tenant_id` en toda tabla y consulta.

## Decisión

La base de datos es PostgreSQL. La región del servidor queda por definir con la investigación legal (L-04).

## Motivo

- Carlos prefiere tecnologías comunes y bien documentadas, para poder conseguir a otro programador si Emanuel no sigue (P22, P28 punto 3, decisión 0005).
- Los datos de cada empresa deben estar completamente separados (RN-70, P19) y toda tabla y consulta lleva `tenant_id` (reglas del proyecto). Hace falta un motor de base de datos que lo permita.
- Carlos no puede perder ningún pago registrado si el sistema se cae (P18).
- Motivo principal: PostgreSQL permite aislar los datos de cada empresa con más seguridad mediante seguridad a nivel de fila (row-level security). Es lo que más le importa a Carlos: que ninguna otra empresa vea sus clientes ni sus saldos (RN-70; P27 punto 1: "que cada empresa vea solo sus datos (separación total)"; P19: las empresas del producto son distintas entre sí; P25: su mayor temor es que un competidor vea sus clientes, saldos y condiciones).
- Por qué PostgreSQL y no otro motor: es un motor relacional de código abierto, de uso común y con transacciones, que encaja con lo anterior (motivo técnico confirmado por Emanuel el 2026-12-10).

## Consecuencias

- PA-16 no se cierra: se reescribe para preguntar solo por la región del servidor, según L-04.
- Se agrega RN-94 (candidata a RNF): Carlos debe poder saber dónde están sus datos. La región concreta queda pendiente en PA-16.
- Pendiente: región y proveedor de alojamiento.

## Historial

- 2026-12-10: decisión registrada (aceptada).
- 2026-12-10: se completó el motivo. La razón de elegir PostgreSQL es un motivo técnico propuesto, pendiente de confirmar por Emanuel.
- 2026-12-10: motivo confirmado por Emanuel.

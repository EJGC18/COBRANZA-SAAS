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

Emanuel decidió el motor. Los documentos no registran otro motivo.

## Consecuencias

- PA-16 no se cierra: se reescribe para preguntar solo por la región del servidor, según L-04.
- Se agrega RN-94 (candidata a RNF): Carlos debe poder saber dónde están sus datos. La región concreta queda pendiente en PA-16.
- Pendiente: región y proveedor de alojamiento.

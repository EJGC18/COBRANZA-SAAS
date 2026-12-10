# 0004. Banco: en la etapa 2 solo se sube el extracto

- Fecha: 2026-12-10
- Estado: aceptada
- Decide: Emanuel
- PA que resuelve: PA-18

## Contexto

PA-18 preguntaba si el banco ofrece conexión directa o solo extractos PDF/Excel, y cómo aparecen los pagos de Yappy. Carlos dijo que se lo pregunta a su ejecutivo del banco (`docs/05-respuestas-validacion-carlos.md`). Los documentos no registran esa respuesta.

El tema es de la etapa 2. M-07 limita la vista de extractos bancarios a Luis y al gerente. RN-68 dice que el sistema no guarda claves del banco ni números de tarjeta.

## Decisión

En la etapa 2 solo se sube el extracto bancario. No hay API bancaria.

## Motivo

- El banco es de la etapa 2: subir el extracto con sugerencias de factura "puede esperar", y la conexión directa con el banco es "para más adelante" (P27, P29).
- No se sabe si el banco ofrece conexión directa: Carlos no lo sabe (P20 punto 3) y su ejecutivo aún no respondió (PA-18).
- Hoy Luis descarga el extracto en PDF o Excel, y Carlos dijo que subir ese archivo ya sería una gran ayuda (P14, P20 punto 3).
- El sistema no guarda claves del banco ni números de tarjeta (RN-68, P23).

## Consecuencias

- PA-18 pasa a "Resueltas".
- Se agrega RN-91 con esta regla.
- Pendiente: la parte de PA-18 sobre cómo aparecen los pagos de Yappy en el extracto no queda respondida por esta decisión. Tampoco se define el formato del extracto. Quién lo sube lo indicó Emanuel el 2026-12-10: solo Luis y el gerente (M-41, M-07, RN-91). Carlos confirmó quién sube el extracto en la 4.ª ronda (M-41). Quién ve la información del banco (M-07) lo dijo Carlos en P23: "Luis y yo".

## Historial

- 2026-12-10: decisión registrada (aceptada).
- 2026-12-10: se completó el motivo con lo que dicen los documentos.
- 2026-12-10: indicación de Emanuel sobre quién sube y quién ve el extracto (M-41, M-07).
- 2026-12-10: el origen de quién ve la información del banco (M-07) pasa de indicación de Emanuel a P23 de Carlos.
- 2026-12-10: lo de Yappy en el extracto y la plantilla propia del extracto pasan a `docs/roadmap.md` (etapa 2).

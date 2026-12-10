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

Emanuel decidió esto. Los documentos no registran otro motivo.

## Consecuencias

- PA-18 pasa a "Resueltas".
- Se agrega RN-91 con esta regla.
- Pendiente: la parte de PA-18 sobre cómo aparecen los pagos de Yappy en el extracto no queda respondida por esta decisión. Tampoco se define quién sube el extracto ni en qué formato.

# 0006. Permisos: lo no nombrado se deniega por defecto

- Fecha: 2026-12-10
- Estado: aceptada
- Decide: Emanuel
- PA que resuelve: ninguna (es criterio de diseño)

## Contexto

En sus respuestas de validación (PA-33, PA-34, PA-35 y otras) Carlos enumeró quién puede hacer cada acción. La matriz de roles de `docs/04-requisitos.md` marca "No, no nombrado" donde Carlos enumeró quién sí puede y no incluyó a ese rol.

## Decisión

Lo que Carlos no nombró en la matriz de roles se deniega por defecto ("No, no nombrado"). El permiso se concede solo si Carlos lo dice.

## Motivo

- Los datos son sensibles: saldos y condiciones de cada cliente que un competidor aprovecharía, datos personales, extractos del banco y la lista de morosos (P23). Carlos teme sobre todo que un competidor vea sus clientes y saldos, y que alguien entre con la clave de un empleado (P25).
- Las reglas de acceso ya son restrictivas: notas internas, comprobantes en foto y auditoría tienen acceso limitado (RN-71, RN-72, RN-58).
- Es más seguro conceder un permiso después que retirarlo cuando ya se usó, porque un acceso dado de más puede haber expuesto datos antes de corregirse (principio de mínimo privilegio; motivo técnico propuesto; Emanuel lo confirma).
- La leyenda de la matriz ya decía que esos casos quedan sin permiso hasta que Carlos diga otra cosa.

## Consecuencias

- La leyenda de la matriz en `docs/04-requisitos.md` cita esta decisión.
- Si Carlos nombra después a otro rol para una acción, se cambia la celda correspondiente y se cita su respuesta como origen.
- No cierra ni abre ninguna PA.

## Historial

- 2026-12-10: decisión registrada (aceptada).
- 2026-12-10: se completó el motivo. El argumento de mínimo privilegio es un motivo técnico propuesto, pendiente de confirmar por Emanuel.

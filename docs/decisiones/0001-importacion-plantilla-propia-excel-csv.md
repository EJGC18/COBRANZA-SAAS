# 0001. Importación con plantilla propia en Excel o CSV

- Fecha: 2026-12-10
- Estado: aceptada
- Decide: Emanuel
- PA que resuelve: PA-14

## Contexto

PA-14 preguntaba si el sistema de facturación tiene API o exportaciones programables, si el export trae el CUFE y con qué formato y campos. Carlos respondió que se lo pregunta al proveedor (`docs/05-respuestas-validacion-carlos.md`). Los documentos no registran una respuesta del proveedor.

RN-75 dice que el sistema lee de facturación y no escribe en él. RN-78 y la validación PA-09 fijan que en el MVP las facturas se actualizan importando archivos 2 veces al día (8 a.m. y 1 p.m.). M-29 ya permitía importar desde Excel a Rosa, Luis y el gerente.

## Decisión

El sistema define su propio formato de importación (plantilla en Excel o CSV). No depende de la API ni del export del proveedor de facturación.

## Motivo

- La API y el export del proveedor son inciertos: Carlos no sabe si el sistema de facturación tiene API ni si se puede conectar con otro (P2, seguimiento 2), y el proveedor aún no respondió (PA-14).
- Carlos acepta archivos de Excel: "si solo se puede con archivos de Excel, está bien" (P20) y aceptó importar archivos 2 veces al día en el MVP (PA-09, RN-78).
- Carlos teme que el proveedor no colabore o cambie el formato y todo se detenga (P28, punto 5). Una plantilla propia no depende de ese formato.
- Cada empresa del producto multiempresa tiene su propio sistema de facturación, y algunas facturan desde una hoja de cálculo (P19). Una plantilla común sirve a todas.
- El sistema lee de facturación y no escribe en él (RN-75).

## Consecuencias

- PA-14 pasa a "Resueltas".
- RN-75 y RN-78 dejan de remitir a PA-14 y remiten a la plantilla propia. Se agrega RN-90.
- M-29 se refiere a la plantilla en Excel o CSV.
- PA-24 (facturas anuladas) sigue abierta: depende de que el proveedor diga si su reporte trae el estado "anulada".
- Pendiente: los campos concretos de la plantilla no están definidos. Si la factura se identifica por CUFE queda en L-06 de `docs/investigacion-legal.md`.
- RN-88 (15 a 30 minutos con conexión directa) no cambia.

## Historial

- 2026-12-10: decisión registrada (aceptada).
- 2026-12-10: se completó el motivo con lo que dicen los documentos.

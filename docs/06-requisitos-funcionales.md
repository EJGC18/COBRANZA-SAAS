# Requisitos funcionales del MVP y posteriores

Fecha: 2026-12-22. Estado: borrador para aprobación de Emanuel.

## Cómo leer este documento

El producto es un sistema de cobranza para distribuidoras que venden a crédito. Varias empresas lo usan y cada una ve solo sus datos. La empresa piloto es la de Carlos Mendoza (gerente). Los cobradores de esa empresa son Rosa y Luis.

**Fuentes**

- `docs/04-requisitos.md`: reglas de negocio (RN) y matriz de roles y permisos (M).
- `docs/05-respuestas-validacion-carlos.md`: respuestas de Carlos, en ocho rondas. Si hay contradicción, manda la más reciente.
- `docs/decisiones/`: decisiones de Emanuel.
- `docs/preguntas-abiertas.md`: preguntas abiertas y resueltas (PA).
- "P27 punto N": punto N de la lista "Tiene que estar sí o sí" de la respuesta 27 de `docs/03-notas-entrevista.md`. "P13", "P18", etc. son otras respuestas de la entrevista.

**Roles:** gerente, supervisor (de ventas), vendedor, cobrador (dos roles separados, el de Rosa y el de Luis, con un usuario cada uno; sus nombres están por definir, PA-75) y contador (externo, solo lectura y exportación). El administrador es un rol del proveedor del sistema, no de la distribuidora (decisión 0007). Lo que la matriz no concede a un rol se deniega (decisión 0006).

**Prioridad (MoSCoW)**

- **Must:** sale de los 12 puntos de P27, Carlos lo adelantó al MVP en las rondas de validación o Emanuel lo pidió o lo subió de forma expresa (RF-94, 2026-12-22, que Carlos respaldó después en la 6.ª ronda; RF-72, 2026-12-23, porque Carlos cuenta con ese respaldo durante una caída, 7.ª ronda; y RF-80, 2026-12-24, porque el piloto usa datos reales, decisión 0008; RF-96, 2026-12-24, porque es la única vía para cargar la cédula; y RF-98, 2026-12-24, porque RF-88 conserva lo corregido a mano y necesita que exista la edición).
- **Should:** pedido o validado por Carlos, sin indicación de que entre en el MVP.
- **Could:** deseable, sin confirmar o sin pedido de función al sistema.
- **Won't (por ahora):** dejado expresamente para después del MVP.

Varios Should ya tienen reglas validadas por Carlos pero sin fecha de entrega. Su inclusión en el MVP se pregunta en PA-43.

**PA:** "abiertas" son dudas sin respuesta. "Resueltas" son preguntas ya respondidas y se citan como origen, no como pendiente. "Respondida, pendiente de criterio legal" significa que Carlos ya contestó y falta el abogado (hoy solo PA-55, por L-02). Un criterio que dependa de una PA abierta no se puede dar por cerrado hasta resolverla.

RF-94 y RF-95 (consentimiento, en el módulo de cobranza y recordatorios) se agregaron después de numerar los demás y por eso están fuera de secuencia. Lo mismo pasa con RF-96 a RF-98, del módulo de clientes (2026-12-24).

Los requisitos no funcionales (rendimiento, disponibilidad, retención, alojamiento) no forman parte de este documento.

## Cantidad de RF por módulo y prioridad

| Módulo | Must | Should | Could | Won't | Total |
|---|---|---|---|---|---|
| 1. Clientes | 7 | 6 | 0 | 0 | 13 |
| 2. Facturas | 4 | 5 | 0 | 1 | 10 |
| 3. Pagos | 6 | 5 | 0 | 2 | 13 |
| 4. Cobranza y recordatorios | 16 | 7 | 2 | 3 | 28 |
| 5. Reportes | 4 | 10 | 0 | 1 | 15 |
| 6. Usuarios y permisos | 6 | 0 | 2 | 0 | 8 |
| 7. Auditoría | 2 | 0 | 0 | 0 | 2 |
| 8. Importación | 5 | 3 | 0 | 1 | 9 |
| **Total** | **50** | **36** | **4** | **8** | **98** |

---

## 1. Clientes

### RF-01. Consultar saldo y estado de un cliente

- **Historia:** Como cobrador, quiero ver el saldo y el estado de cada cliente, para saber a quién gestionar.
- **Criterios de aceptación:**
  1. Dado un cliente con facturas pendientes, cuando abro su ficha, entonces veo un saldo igual a la suma de los saldos de sus facturas pendientes.
  2. Dado un cliente sin facturas vencidas, cuando abro su ficha, entonces su estado es "al día".
  3. Dado un cliente con una factura vencida que no supera el umbral de bloqueo, cuando abro su ficha, entonces su estado es "con mora".
  4. Dado un cliente no exento cuyo atraso supera el umbral de bloqueo, sin disputa ni excepción, cuando abro su ficha, entonces su estado es "bloqueado".
- **Prioridad:** Must
- **Origen de la prioridad:** P27 punto 4
- **RN:** RN-11, RN-12, RN-47, RN-70
- **PA:** abiertas: PA-46

### RF-02. Consultar el saldo desde el celular

- **Historia:** Como vendedor, quiero consultar desde mi celular el saldo de mis clientes, para saberlo antes de tomar un pedido.
- **Criterios de aceptación:**
  1. Dado un vendedor en un celular Android o iPhone, cuando abre el sistema en el navegador, entonces puede consultar el saldo sin instalar nada.
  2. Dado un cliente asignado al vendedor, cuando lo consulta, entonces ve su saldo, sus facturas vencidas y si está bloqueado o al día, en 3 segundos o menos (P18).
  3. Dado un cliente de otro vendedor, cuando intenta consultarlo, entonces el sistema niega el acceso y no muestra ningún dato.
- **Prioridad:** Must
- **Origen de la prioridad:** P27 punto 6
- **RN:** RN-70
- **PA:** ninguna

### RF-03. Ver la antigüedad de la deuda de un cliente

- **Historia:** Como cobrador, quiero ver la deuda de cada cliente separada por antigüedad, para atender primero la más atrasada.
- **Criterios de aceptación:**
  1. Dado un cliente con facturas vencidas, cuando abro su ficha, entonces veo la deuda repartida en 0 a 15, 16 a 30, 31 a 60, 61 a 90 y más de 90 días.
  2. Dada una factura con 31 días de atraso, cuando se calcula la antigüedad, entonces su saldo aparece solo en el tramo de 31 a 60 días.
- **Prioridad:** Must
- **Origen de la prioridad:** P27 punto 4
- **RN:** RN-46
- **PA:** abiertas: PA-45

### RF-04. Mostrar los datos personales según el rol

- **Historia:** Como vendedor, quiero ver los datos de contacto de los clientes de mi ruta, para poder ubicarlos.
- **Criterios de aceptación:**
  1. Dado un vendedor, cuando abre un cliente de su ruta, entonces ve sus datos personales salvo la cédula, y no puede abrir los de clientes de otra ruta.
  2. Dado el supervisor, cuando abre un cliente de sus vendedores, entonces ve teléfono, correo, persona de contacto y dirección (esta porque la edita, M-51). El RUC no se muestra (no nombrado). Dado el contador, entonces no ve ningún dato personal.
  3. Dado el gerente o Luis, cuando abre un cliente, entonces ve sus datos personales y puede ver la cédula (cómo se muestra: RNF-47; quién la escribe: RF-96). Dada Rosa, entonces ve los datos personales salvo la cédula.
  4. Dado cualquier usuario que no sea el gerente ni Luis, cuando pide un cliente, también por enlace directo, entonces el sistema no le envía la cédula, ni enmascarada.
- **Prioridad:** Must
- **Origen de la prioridad:** P27 punto 7; validación PA-25 y PA-34 (M-21); 8.ª ronda y decisión 0008 (cédula)
- **RN:** RN-70
- **PA:** abiertas: PA-69 (si el RUC de una persona natural contiene o coincide con su cédula, ese RUC se trata igual que la cédula). Resueltas: PA-25, PA-34, PA-53, PA-71

### RF-05. Asignar el plazo de crédito de un cliente

- **Historia:** Como gerente, quiero asignar el plazo de cada cliente, para que sus vencimientos reflejen lo acordado.
- **Criterios de aceptación:**
  1. Dado el gerente en la ficha de un cliente, cuando asigna el plazo, entonces puede elegir 15, 30, 45 o 60 días y el valor queda guardado.
  2. Dado un rol distinto del gerente, cuando intenta cambiar el plazo, entonces el sistema lo rechaza.
  3. Dado un cambio de plazo (por ejemplo, en diciembre), cuando se guarda, entonces queda registrado quién lo hizo, cuándo, el valor anterior y el nuevo.
- **Prioridad:** Must
- **Origen de la prioridad:** validación PA-05 (plazo por cliente entra al MVP)
- **RN:** RN-02, RN-05, RN-08, RN-57, RN-77
- **PA:** abiertas: PA-51. Resueltas: PA-05, PA-72

### RF-06. Aprobar el paso de un cliente nuevo a crédito

- **Historia:** Como gerente, quiero aprobar el paso a crédito de un cliente nuevo y fijar su límite, para controlar el riesgo.
- **Criterios de aceptación:**
  1. Dado un cliente con menos de 3 compras de contado pagadas, cuando se intenta pasarlo a crédito, entonces el sistema lo impide.
  2. Dado un cliente con exactamente 3 compras de contado pagadas, cuando el gerente lo aprueba, entonces pasa a crédito con un límite inicial de B/. 500.
  3. Dado un rol distinto del gerente, cuando intenta aprobarlo, entonces el sistema lo rechaza.
- **Prioridad:** Should
- **Origen de la prioridad:** validación PA-28; no figura en P27
- **RN:** RN-01, RN-04, RN-77
- **PA:** abiertas: PA-43. Resueltas: PA-28, PA-72

### RF-07. Sugerir el límite de crédito

- **Historia:** Como gerente, quiero ver como sugerencia el equivalente a dos meses de compras de un cliente, para decidir su límite.
- **Criterios de aceptación:**
  1. Dado un cliente con historial de compras, cuando el gerente abre su límite, entonces ve el monto equivalente a dos meses de compras, identificado como sugerencia.
  2. Dada una sugerencia, cuando el gerente no la aprueba, entonces el límite vigente no cambia.
- **Prioridad:** Should
- **Origen de la prioridad:** validación PA-28; no figura en P27
- **RN:** RN-03
- **PA:** abiertas: PA-43, PA-45. Resueltas: PA-28

### RF-08. Subir el límite de crédito

- **Historia:** Como gerente, quiero subir el límite de crédito de un cliente, para permitirle comprar más.
- **Criterios de aceptación:**
  1. Dado el gerente, cuando guarda un límite mayor, entonces el nuevo límite queda vigente y se registra quién, cuándo, valor anterior y nuevo.
  2. Dado un rol distinto del gerente, cuando intenta subirlo, entonces el sistema lo rechaza.
- **Prioridad:** Should
- **Origen de la prioridad:** P12; no figura en P27
- **RN:** RN-05, RN-57
- **PA:** abiertas: PA-43. Resueltas: PA-72

### RF-09. Marcar un cliente como inactivo

- **Historia:** Como gerente, quiero marcar como inactivos a los clientes que dejan de comprar, para conservar su historial sin borrarlos.
- **Criterios de aceptación:**
  1. Dado un cliente que dejó de comprar, cuando se marca inactivo, entonces sus facturas, pagos y gestiones siguen disponibles.
  2. Dado un cliente, cuando un usuario de la distribuidora busca borrarlo, entonces el sistema no ofrece esa opción.
  3. Dado el gerente, con una propuesta de Luis o Rosa, cuando marca el cliente como inactivo, entonces queda inactivo y se registra quién y cuándo (cómo llega la propuesta: PA-75).
  4. Dado cualquier otro usuario, incluidos Luis y Rosa, cuando intenta marcarlo como inactivo, entonces el sistema lo rechaza.
- **Prioridad:** Should
- **Origen de la prioridad:** P15; no figura en P27
- **RN:** RN-59, RN-61
- **PA:** abiertas: PA-43, PA-75 (propuesta y reactivación). Resueltas: PA-73

### RF-10. Escribir y ver las notas internas de un cliente

- **Historia:** Como supervisor, quiero escribir y ver las notas internas de un cliente, para conocer su contexto antes de decidir.
- **Criterios de aceptación:**
  1. Dado el gerente, el supervisor o un cobrador, cuando abre un cliente con notas, entonces las ve.
  2. Dado un vendedor o el contador, cuando abre el mismo cliente, entonces no ve las notas, ni en pantalla ni en exportaciones.
  3. Dado el gerente, el supervisor o un cobrador, cuando escribe una nota en un cliente, entonces queda guardada con autor y fecha.
  4. Dado un vendedor o el contador, cuando intenta escribir una nota, entonces el sistema lo rechaza.
- **Prioridad:** Should
- **Origen de la prioridad:** validación PA-33 (quién las ve) y 8.ª ronda, tercer cierre (quién las escribe); no figura en P27
- **RN:** RN-71
- **PA:** abiertas: PA-43. Resueltas: PA-33, PA-73

### RF-96. Escribir, corregir o quitar la cédula de un cliente

- **Historia:** Como gerente, quiero que solo Luis y yo pongamos la cédula en la ficha del cliente, para tenerla cuando la necesitemos sin que la maneje nadie más.
- **Criterios de aceptación:**
  1. Dado el gerente o Luis en la ficha de un cliente, cuando escribe, corrige o quita la cédula y guarda, entonces la ficha refleja ese cambio.
  2. Dado cualquier otro usuario, incluida Rosa, cuando intenta escribirla, corregirla o quitarla, también con una solicitud directa, entonces el sistema lo rechaza.
  3. Dado un cambio de cédula, cuando el gerente lo consulta en la auditoría, entonces ve quién, cuándo, a qué cliente y si se escribió, se cambió o se quitó, sin el número anterior ni el nuevo.
  4. Dado el gerente o Luis que abre la cédula para corregirla, cuando ve el campo, entonces aparece enmascarada, y si la muestra completa queda registrada como consulta (RNF-47).
- **Prioridad:** Must
- **Origen de la prioridad:** decisión 0008 (Emanuel, 2026-12-24) y 8.ª ronda, segundo cierre: es la única vía para cargar la cédula, porque la plantilla de importación no la lleva
- **RN:** RN-57, RN-58, RN-59, RN-70
- **PA:** abiertas: PA-69. Resueltas: PA-53, PA-71, PA-72

### RF-97. Crear y editar un cliente a mano

- **Historia:** Como gerente, quiero crear clientes y que quien corresponda corrija su ficha, para tenerla al día sin importar un archivo.
- **Criterios de aceptación:**
  1. Dado Luis o el gerente, cuando crea un cliente a mano, entonces queda solo en su empresa, de contado y sin límite de crédito; plazo y límite los asigna solo el gerente (RN-01, RN-05).
  2. Dado un usuario con permiso sobre el dato (nombre o RUC, M-49; dirección o persona de contacto, M-51; vendedor asignado o zona o ruta, M-52), cuando lo cambia, entonces queda guardado y en la auditoría con usuario, fecha, hora, valor anterior y nuevo.
  3. Dado un usuario sin permiso para crear o para cambiar ese dato, también con una solicitud directa, o cualquier usuario que intente editar el estado, que calcula el sistema, cuando lo intenta, entonces el sistema lo rechaza.
  4. Dado Luis que crea un cliente, cuando llena la dirección, la persona de contacto, el vendedor asignado o la zona o ruta, entonces quedan guardados; y cuando después de la creación intenta cambiarlos, también con una solicitud directa, entonces el sistema lo rechaza.
- **Prioridad:** Should
- **Origen de la prioridad:** decisión de Emanuel (2026-12-24); se revisa con el estimado de esfuerzo, porque el MVP está grande. Teléfono, WhatsApp y correo se separaron en RF-98. Quién crea y quién edita: 8.ª ronda, tercer, cuarto y quinto cierre
- **RN:** RN-01, RN-05, RN-47, RN-57, RN-70, RN-80
- **PA:** abiertas: PA-44 (cómo se reconoce en el Excel un cliente creado a mano), PA-69, PA-75 (cliente sin vendedor y si lo llenado al crear cuenta como corregido a mano). Resueltas: PA-71, PA-72, PA-74

### RF-98. Editar el teléfono, el WhatsApp y el correo de un cliente

- **Historia:** Como cobrador, quiero corregir el teléfono, el WhatsApp y el correo de un cliente, para poder contactarlo.
- **Criterios de aceptación:**
  1. Dado Rosa, Luis o el gerente, cuando corrige el teléfono, el WhatsApp o el correo de un cliente de su empresa, entonces la ficha guarda el valor nuevo.
  2. Dado un cambio guardado, cuando el gerente consulta la auditoría, entonces ve usuario, fecha, hora, valor anterior y nuevo.
  3. Dado el supervisor, un vendedor o el contador, cuando intenta cambiarlos, también con una solicitud directa, entonces el sistema lo rechaza.
- **Prioridad:** Must
- **Origen de la prioridad:** decisión de Emanuel (2026-12-24): RF-88 (Must) conserva lo corregido a mano y necesita que exista la edición. Quién edita: 8.ª ronda, tercer y cuarto cierre
- **RN:** RN-57, RN-70, RN-80
- **PA:** resueltas: PA-72, PA-74

---

## 2. Facturas

### RF-11. Calcular el vencimiento de cada factura

- **Historia:** Como cobrador, quiero que el sistema calcule el vencimiento de cada factura, para no perder facturas vencidas.
- **Criterios de aceptación:**
  1. Dada una factura con fecha de entrega firmada, cuando se calcula el vencimiento, entonces el plazo se cuenta desde esa fecha.
  2. Dada una factura sin fecha de entrega, cuando se calcula el vencimiento, entonces el plazo se cuenta desde la fecha de la factura.
  3. Dado un vencimiento que cae en domingo o feriado, cuando se calcula, entonces se corre una sola vez al siguiente día hábil.
  4. Dado un vencimiento que cae en sábado no feriado, cuando se calcula, entonces se mantiene ese sábado.
- **Prioridad:** Must
- **Origen de la prioridad:** P27 punto 4 (sin vencimiento no hay estado ni antigüedad); validación PA-01
- **RN:** RN-06, RN-07, RN-89, RN-99
- **PA:** abiertas: PA-44, PA-51. Resueltas: PA-01

### RF-12. Mantener el saldo de cada factura

- **Historia:** Como cobrador, quiero ver el saldo actual de cada factura, para no cobrar montos ya pagados o descontados.
- **Criterios de aceptación:**
  1. Dada una factura de B/. 1,240 con un pago aplicado de B/. 600, cuando la consulto, entonces su saldo es B/. 640.
  2. Dada una factura con una nota de crédito importada, cuando la consulto, entonces su saldo está reducido en el monto de la nota.
  3. Dado un cobro "pendiente de confirmar", cuando consulto la factura, entonces su saldo no ha bajado.
- **Prioridad:** Must
- **Origen de la prioridad:** P27 puntos 3 y 4; validación PA-10
- **RN:** RN-20, RN-24, RN-31
- **PA:** resueltas: PA-10, PA-11

### RF-13. Marcar una factura en disputa

- **Historia:** Como cobrador, quiero marcar una factura "en disputa" con su motivo, para que no se le cobre mientras se resuelve el reclamo.
- **Criterios de aceptación:**
  1. Dado Rosa, Luis o el supervisor, cuando marca una factura en disputa con un motivo, entonces queda marcada con motivo, autor y fecha.
  2. Dada una marca sin motivo, cuando se intenta guardar, entonces el sistema la rechaza.
  3. Dado el gerente, un vendedor o el contador, cuando intenta marcarla, entonces el sistema lo rechaza.
- **Prioridad:** Must
- **Origen de la prioridad:** validación PA-06 (marcador en el MVP); 8.ª ronda, cuarto cierre (quién la marca)
- **RN:** RN-38, RN-57
- **PA:** resueltas: PA-06, PA-73, PA-74

### RF-14. Congelar la cobranza de una factura en disputa

- **Historia:** Como supervisor, quiero que una factura en disputa no genere recordatorios ni bloqueo, para no dañar la relación mientras se revisa.
- **Criterios de aceptación:**
  1. Dada una factura en disputa, cuando se genera la lista de recordatorios, entonces no se prepara mensaje para esa factura (si aparece marcada: PA-50).
  2. Dada una factura en disputa como única factura que supera el umbral, cuando se evalúa el bloqueo, entonces el cliente no queda bloqueado.
  3. Dado un cliente con otra factura no disputada que supera el umbral, cuando se evalúa el bloqueo, entonces sí queda bloqueado.
  4. Dada una factura en disputa, cuando el gerente la resuelve, entonces se levanta la marca y vuelve a contar para recordatorios y bloqueo; si lo intenta otro usuario, el sistema lo rechaza.
- **Prioridad:** Must
- **Origen de la prioridad:** validación PA-06; 8.ª ronda, tercer cierre (quién resuelve)
- **RN:** RN-38, RN-47
- **PA:** abiertas: PA-46, PA-50. Resueltas: PA-06, PA-73

### RF-15. Pedir la anulación de una factura

- **Historia:** Como supervisor, quiero pedir la anulación de una factura, para que el gerente decida sin que se siga cobrando.
- **Criterios de aceptación:**
  1. Dado el supervisor, cuando pide la anulación, entonces la factura queda "en revisión" y no se anula.
  2. Dada una factura en revisión, cuando se generan recordatorios o se evalúa el bloqueo, entonces esa factura se trata como una en disputa.
  3. Dado otro rol, cuando intenta pedir la anulación, entonces el sistema lo rechaza.
- **Prioridad:** Should
- **Origen de la prioridad:** validación PA-22; no figura en P27
- **RN:** RN-36, RN-85
- **PA:** abiertas: PA-43. Resueltas: PA-22

### RF-16. Anular una factura

- **Historia:** Como gerente, quiero anular una factura errónea o no entregada, para que deje de contar como deuda.
- **Criterios de aceptación:**
  1. Dado el gerente, cuando anula una factura, entonces su saldo queda en cero y conserva su historial.
  2. Dado un rol distinto del gerente, cuando intenta anular, entonces el sistema lo rechaza.
  3. Dada una factura con entrega fallida que no se ha anulado, cuando pasa el tiempo, entonces el plazo sigue corriendo.
- **Prioridad:** Should
- **Origen de la prioridad:** P6, P11, validación PA-22; no figura en P27
- **RN:** RN-34, RN-35, RN-36, RN-59
- **PA:** abiertas: PA-43. Resueltas: PA-22

### RF-17. Marcar a mano una factura anulada en facturación

- **Historia:** Como gerente, quiero marcar como anulada una factura que se anuló en facturación cuando el reporte no lo indica, para que el saldo cuadre.
- **Criterios de aceptación:**
  1. Dado un reporte sin el estado "anulada", cuando el gerente marca la factura, entonces queda con saldo cero y conserva su historial.
  2. Dado un rol distinto del gerente, cuando intenta marcarla, entonces el sistema lo rechaza.
- **Prioridad:** Should
- **Origen de la prioridad:** validación PA-24 (3.ª ronda), sin fecha de entrega; no figura en P27
- **RN:** RN-35
- **PA:** abiertas: PA-24, PA-43

### RF-18. Condonar un saldo

- **Historia:** Como gerente, quiero condonar un saldo, para cerrar una deuda que decidí no cobrar.
- **Criterios de aceptación:**
  1. Dado el gerente, cuando condona un saldo, entonces ese monto deja de estar pendiente y queda registrado quién y cuándo.
  2. Dado un rol distinto del gerente, cuando intenta condonar, entonces el sistema lo rechaza.
- **Prioridad:** Should
- **Origen de la prioridad:** P6, P12; no figura en P27
- **RN:** RN-34, RN-57
- **PA:** abiertas: PA-43

### RF-19. Declarar una deuda incobrable

- **Historia:** Como gerente, quiero pasar una factura a "incobrable" con un motivo, para sacarla de la cartera vencida normal sin borrarla.
- **Criterios de aceptación:**
  1. Dado el gerente, cuando la declara incobrable con un motivo, entonces la factura cambia de estado y no se borra.
  2. Dada una factura incobrable, cuando se consulta la cartera vencida normal, entonces no aparece en ella.
  3. Dado un rol distinto del gerente o una solicitud sin motivo, cuando se intenta, entonces el sistema lo rechaza.
- **Prioridad:** Should
- **Origen de la prioridad:** validación PA-23; no figura en P27
- **RN:** RN-37
- **PA:** abiertas: PA-43. Resueltas: PA-23

### RF-20. Aprobar notas de crédito según su monto

- **Historia:** Como supervisor, quiero aprobar en el sistema las notas de crédito pequeñas, para que ningún ajuste de saldo quede sin autorización.
- **Criterios de aceptación:**
  1. Dada una nota de hasta B/. 100, cuando la aprueba el supervisor o el gerente, entonces queda aprobada.
  2. Dada una nota de más de B/. 100, cuando el supervisor intenta aprobarla, entonces el sistema lo rechaza y solo el gerente puede hacerlo.
- **Prioridad:** Won't (por ahora)
- **Origen de la prioridad:** validación PA-10 (la aprobación por monto queda para después)
- **RN:** RN-32, RN-33
- **PA:** resueltas: PA-10

---

## 3. Pagos

### RF-21. Registrar un pago

- **Historia:** Como cobrador, quiero registrar un pago con su medio y su comprobante, para que quede constancia antes de aplicarlo.
- **Criterios de aceptación:**
  1. Dado un pago nuevo, cuando lo registro, entonces guarda fecha, monto, medio de pago y número de referencia, y queda registrado quién lo hizo.
  2. Dado el campo de medio de pago, cuando lo elijo, entonces las opciones son transferencia, Yappy, cheque y efectivo.
  3. Dado un pago sin comprobante, cuando intento guardarlo, entonces el sistema lo rechaza (qué cuenta como comprobante: PA-48).
- **Prioridad:** Must
- **Origen de la prioridad:** P27 punto 3; campos de P13
- **RN:** RN-18, RN-22, RN-57
- **PA:** abiertas: PA-48

### RF-22. Aplicar un pago a facturas

- **Historia:** Como cobrador, quiero aplicar un pago a una o varias facturas, para que cada saldo quede correcto.
- **Criterios de aceptación:**
  1. Dado un pago de un cliente, cuando Luis lo aplica sin indicación del cliente, entonces el sistema propone primero la factura más antigua, y Luis puede elegir otra si el cliente la indicó.
  2. Dado un pago mayor que una factura, cuando Luis lo reparte entre varias, entonces cada saldo baja en lo asignado y la suma asignada no supera el pago.
  3. Dado un pago menor que el saldo de la factura, cuando se aplica, entonces queda como abono, el pago queda "aplicado" y la factura conserva el saldo restante.
  4. Dado Rosa, el supervisor, un vendedor o el contador, cuando intenta aplicar un pago, entonces el sistema lo rechaza. El gerente sí puede, como respaldo de Luis.
- **Prioridad:** Must
- **Origen de la prioridad:** P27 punto 3; validación PA-34
- **RN:** RN-19, RN-20, RN-21, RN-23, RN-25
- **PA:** resueltas: PA-34

### RF-23. Registrar un cobro en ruta

- **Historia:** Como vendedor, quiero registrar en un formulario simple el cobro que recibo en ruta, para que la oficina lo sepa sin esperar.
- **Criterios de aceptación:**
  1. Dado un cobro en efectivo, cuando lo registro, entonces el formulario exige número del recibo de papel, medio y monto, y no pide foto.
  2. Dado un cobro con cheque, cuando lo registro, entonces exige además banco y número del cheque.
  3. Dado un cobro registrado, cuando se guarda, entonces queda "pendiente de confirmar" y no baja el saldo de ninguna factura.
  4. Dado el gerente, el vendedor, Rosa o Luis, cuando registra un cobro, entonces el sistema lo permite. Al supervisor y al contador se lo niega.
- **Prioridad:** Must
- **Origen de la prioridad:** P27 punto 3; validación PA-11 (formulario sin foto en el MVP), PA-36 (2.ª ronda)
- **RN:** RN-23, RN-24
- **PA:** resueltas: PA-11, PA-34, PA-36

### RF-24. Confirmar cobros y pagos pendientes

- **Historia:** Como cobrador, quiero confirmar los cobros y pagos pendientes al verlos en el banco o el depósito, para que solo cuente el dinero recibido.
- **Criterios de aceptación:**
  1. Dado un cobro o pago que registra Rosa o un vendedor, cuando se guarda, entonces queda "pendiente de confirmar" hasta que Luis lo confirme.
  2. Dado un pendiente, cuando Luis lo abre, entonces ve el medio y el monto (en un cobro en ruta, además el número de recibo y, si es cheque, banco y número) y, al confirmarlo, puede aplicarlo a facturas y queda registrado quién confirmó y cuándo.
  3. Dada una transferencia que registra Luis, cuando él mismo la aplica, entonces cuenta como confirmada sin otro paso.
  4. Dado Rosa, el supervisor, un vendedor o el contador, cuando intenta confirmar, entonces el sistema lo rechaza. El gerente sí puede, como respaldo de Luis.
- **Prioridad:** Must
- **Origen de la prioridad:** P27 punto 3; validación PA-34; 7.ª ronda, cierre
- **RN:** RN-23, RN-24, RN-25, RN-57
- **PA:** abiertas: PA-68 (otros medios y otros roles que registran). Resueltas: PA-34, PA-36

### RF-25. Dejar el excedente como saldo a favor

- **Historia:** Como cobrador, quiero que un pago de más o duplicado quede como saldo a favor, para que no se pierda ni dependa de la memoria.
- **Criterios de aceptación:**
  1. Dado un pago mayor que el saldo pendiente, cuando se aplica, entonces las facturas quedan en cero y el excedente queda como saldo a favor del cliente.
  2. Dado un pago duplicado, cuando Luis lo identifica, entonces su monto queda como saldo a favor.
  3. Dado un cliente con saldo a favor, cuando abro su ficha, entonces veo el monto.
- **Prioridad:** Must
- **Origen de la prioridad:** validación PA-21 (entra al MVP y se ve en pantalla)
- **RN:** RN-22, RN-28
- **PA:** abiertas: PA-48 (cómo se detecta un duplicado). Resueltas: PA-21

### RF-26. Aplicar el saldo a favor

- **Historia:** Como cobrador, quiero aplicar a mano el saldo a favor con una factura sugerida, para usarlo sin equivocarme.
- **Criterios de aceptación:**
  1. Dado un cliente con saldo a favor y facturas pendientes, cuando Luis lo abre, entonces el sistema sugiere la factura pendiente más antigua (RN-19).
  2. Dada una sugerencia, cuando Luis no la confirma, entonces el saldo a favor no se aplica solo.
  3. Dado Luis, cuando aplica el saldo a favor, entonces el saldo de la factura y el saldo a favor bajan en el mismo monto.
- **Prioridad:** Must
- **Origen de la prioridad:** validación PA-21
- **RN:** RN-19, RN-25, RN-28
- **PA:** resueltas: PA-21

### RF-27. Guardar un pago sin identificar

- **Historia:** Como cobrador, quiero guardar los pagos que no puedo identificar en una lista aparte, para resolverlos sin afectar a ningún cliente.
- **Criterios de aceptación:**
  1. Dado un pago sin cliente identificado, cuando lo guardo, entonces queda "sin identificar" y ningún saldo ni estado de cliente cambia.
  2. Dado Luis, cuando abre la lista, entonces ve todos los pagos sin identificar.
  3. Dado un pago de la lista, cuando Luis lo asigna a un cliente, entonces sale de la lista y puede aplicarse.
- **Prioridad:** Should
- **Origen de la prioridad:** validación PA-03; P27 punto 3 solo nombra "pendiente de confirmar" y "aplicado"
- **RN:** RN-23, RN-27
- **PA:** abiertas: PA-43. Resueltas: PA-03

### RF-28. Avisar de un pago sin identificar

- **Historia:** Como gerente, quiero recibir un aviso cuando un pago lleve más de 5 días sin identificar, para no depender de que alguien me lo cuente.
- **Criterios de aceptación:**
  1. Dado un pago que pasa de 5 días sin identificar, cuando se cumple el plazo, entonces el sistema avisa a la vez a Luis y al gerente, sin acción de nadie.
  2. Dado ese aviso, cuando el gerente abre su tablero o su correo, entonces lo encuentra en ambos.
  3. Dado un pago resuelto antes de pasar de 5 días, cuando se cumple el plazo, entonces no se envía aviso.
- **Prioridad:** Should
- **Origen de la prioridad:** validación PA-38 (2.ª ronda); no figura en P27
- **RN:** RN-27
- **PA:** abiertas: PA-43, PA-48 (días naturales o hábiles). Resueltas: PA-38

### RF-29. Registrar un cheque devuelto

- **Historia:** Como cobrador, quiero registrar un cheque que rebotó, para que la deuda vuelva a quedar pendiente.
- **Criterios de aceptación:**
  1. Dado un pago con cheque aplicado, cuando Luis registra la devolución, entonces las facturas afectadas se reabren con el saldo que cubría el cheque.
  2. Dada la devolución registrada, cuando se guarda, entonces el sistema propone un cargo de B/. 25 (configurable) y el paso a contado, sin aplicarlos.
  3. Dado un rol distinto de Luis, cuando intenta registrar la devolución, entonces el sistema lo rechaza.
- **Prioridad:** Should
- **Origen de la prioridad:** validación PA-04 y PA-27; no figura en P27
- **RN:** RN-29, RN-77
- **PA:** abiertas: PA-43. Resueltas: PA-04, PA-27

### RF-30. Confirmar las consecuencias de un cheque devuelto

- **Historia:** Como gerente, quiero confirmar el cargo y el paso a contado propuestos, para decidir qué hacer con ese cliente.
- **Criterios de aceptación:**
  1. Dada una propuesta pendiente, cuando el gerente la confirma, entonces se suma el cargo a la deuda y el cliente pasa a contado.
  2. Dada una propuesta sin confirmar, cuando se consulta el cliente, entonces no tiene cargo ni ha cambiado su condición de pago.
  3. Dado un rol distinto del gerente, cuando intenta confirmar, entonces el sistema lo rechaza.
- **Prioridad:** Should
- **Origen de la prioridad:** validación PA-27; no figura en P27
- **RN:** RN-29, RN-30
- **PA:** abiertas: PA-43. Resueltas: PA-27

### RF-31. Revertir un pago aplicado

- **Historia:** Como cobrador, quiero revertir un pago mal aplicado indicando el motivo, para corregir saldos sin perder el rastro.
- **Criterios de aceptación:**
  1. Dado un pago aplicado, cuando Luis o el gerente lo revierte con un motivo escrito, entonces las facturas recuperan su saldo anterior a ese pago.
  2. Dada una reversión, cuando se consulta la auditoría, entonces aparece quién, cuándo y el motivo.
  3. Dada una reversión sin motivo escrito, o pedida por alguien que no sea Luis ni el gerente, cuando se intenta guardar, entonces el sistema la rechaza.
  4. Dada una reversión hecha por Luis, cuando se guarda, entonces el gerente recibe un aviso (por dónde llega: PA-75).
- **Prioridad:** Should
- **Origen de la prioridad:** decisión de Emanuel (2026-12-24). Función propuesta por el tutor (P30); Carlos respondió quién revierte (8.ª ronda, tercer cierre, no literal), sin fecha de entrega
- **RN:** RN-26, RN-57
- **PA:** abiertas: PA-75 (aviso al gerente). Resueltas: PA-73

### RF-32. Adjuntar y abrir la foto del comprobante

- **Historia:** Como cobrador, quiero adjuntar y abrir la foto de un comprobante, para verificar un pago sin buscar en chats.
- **Criterios de aceptación:**
  1. Dado un pago, cuando se adjunta una foto, entonces queda asociada a ese pago.
  2. Dado Luis, el gerente o quien la subió, cuando pide abrirla, entonces puede verla.
  3. Dado cualquier otro usuario, incluido el contador, cuando intenta abrirla, entonces el sistema lo rechaza.
- **Prioridad:** Won't (por ahora)
- **Origen de la prioridad:** validación PA-11 (la foto queda para después); P27, segunda etapa
- **RN:** RN-24, RN-72
- **PA:** resueltas: PA-11, PA-33

### RF-33. Subir el extracto bancario

- **Historia:** Como cobrador, quiero subir el extracto del banco, para identificar los pagos con menos trabajo manual.
- **Criterios de aceptación:**
  1. Dado Luis o el gerente, cuando sube un extracto, entonces puede ver sus movimientos.
  2. Dado cualquier otro rol, incluida Rosa, cuando intenta subirlo o verlo, entonces el sistema lo rechaza.
  3. Dado un extracto subido, cuando el sistema sugiere una factura para un movimiento, entonces nada se aplica sin confirmación de Luis.
- **Prioridad:** Won't (por ahora)
- **Origen de la prioridad:** P27, segunda etapa; decisión 0004
- **RN:** RN-25, RN-91
- **PA:** resueltas: PA-18

---

## 4. Cobranza y recordatorios

### RF-34. Configurar los días de mora que bloquean

- **Historia:** Como gerente, quiero configurar los días de mora que bloquean las ventas, para ajustar la regla a mi empresa.
- **Criterios de aceptación:**
  1. Dada una empresa nueva o sin cambios, cuando se consulta el umbral, entonces es de 30 días (bloquea con más de 30).
  2. Dado el gerente, cuando cambia el valor, entonces los estados se evalúan con el nuevo valor y el de otras empresas no cambia.
  3. Dado un rol distinto del gerente, cuando intenta cambiarlo, entonces el sistema lo rechaza.
- **Prioridad:** Must
- **Origen de la prioridad:** P27 punto 8
- **RN:** RN-11, RN-12, RN-70, RN-77
- **PA:** ninguna

### RF-35. Bloquear a un cliente por mora

- **Historia:** Como gerente, quiero que el sistema marque como bloqueado al cliente que supera la mora permitida, para no seguir vendiéndole sin saberlo.
- **Criterios de aceptación:**
  1. Dado un cliente no exento con una factura no disputada de más de 30 días de atraso (umbral inicial), cuando se evalúa, entonces queda "bloqueado".
  2. Dado un cliente con exactamente 30 días de atraso, cuando se evalúa, entonces no queda bloqueado.
  3. Dado un cliente bloqueado, cuando su vendedor lo consulta, entonces ve que está bloqueado.
- **Prioridad:** Must
- **Origen de la prioridad:** P27 punto 8
- **RN:** RN-11, RN-12, RN-47
- **PA:** abiertas: PA-46

### RF-36. Autorizar una excepción de bloqueo

- **Historia:** Como gerente, quiero autorizar un pedido a un cliente bloqueado con una promesa de pago por escrito, para hacer excepciones controladas.
- **Criterios de aceptación:**
  1. Dado un cliente bloqueado, cuando el gerente autoriza sin registrar la promesa escrita, entonces el sistema lo rechaza.
  2. Dado un cliente bloqueado y la promesa registrada, cuando el gerente autoriza, entonces queda registrada la excepción con autor, fecha y promesa.
  3. Dado un rol distinto del gerente, incluido quien pidió la excepción, cuando intenta aprobarla, entonces el sistema lo rechaza.
- **Prioridad:** Must
- **Origen de la prioridad:** P27 punto 8
- **RN:** RN-13, RN-14, RN-17
- **PA:** abiertas: PA-47

### RF-37. Pedir una excepción de bloqueo

- **Historia:** Como vendedor, quiero pedir al supervisor una excepción para un cliente bloqueado, para que llegue al gerente con registro.
- **Criterios de aceptación:**
  1. Dado un vendedor, cuando pide una excepción de su cliente, entonces la solicitud llega al supervisor.
  2. Dado el supervisor, cuando la eleva, entonces llega al gerente con quién la pidió y la fecha.
  3. Dada una solicitud sin autorización del gerente, cuando se consulta el cliente, entonces sigue bloqueado.
- **Prioridad:** Should
- **Origen de la prioridad:** validación PA-34 (define quién pide); P27 punto 8 solo nombra la autorización
- **RN:** RN-17
- **PA:** abiertas: PA-43, PA-47. Resueltas: PA-34

### RF-38. Verificar el crédito antes de despachar

- **Historia:** Como supervisor, quiero verificar antes de despachar que el cliente no esté bloqueado y que el pedido no pase su límite, para evitar ventas de riesgo.
- **Criterios de aceptación:**
  1. Dado un cliente bloqueado sin excepción, cuando se verifica un pedido, entonces el resultado es "no despachar".
  2. Dado un pedido que, sumado a la deuda, pasa el límite del cliente, cuando se verifica, entonces el resultado indica que excede el límite.
- **Prioridad:** Should
- **Origen de la prioridad:** P12; no figura en P27
- **RN:** RN-16
- **PA:** abiertas: PA-43, PA-54

### RF-39. Mantener la lista de clientes exentos

- **Historia:** Como gerente, quiero mantener la lista de clientes exentos, para que no se bloqueen sin una llamada previa ni reciban recordatorios por mensaje.
- **Criterios de aceptación:**
  1. Dado el gerente, cuando agrega un cliente, entonces se exige motivo y se guarda la fecha.
  2. Dado un rol distinto del gerente, cuando intenta modificar la lista, entonces el sistema lo rechaza.
  3. Dado un cliente exento que supera el umbral, cuando se evalúa, entonces no se bloquea automáticamente y queda señalado para llamada previa.
  4. Dado un cliente exento (incluidas las cadenas), cuando corresponde un recordatorio, entonces no se prepara un mensaje para enviarle y queda señalado en la lista de llamadas de Rosa (contenido y forma de la lista: PA-50).
- **Prioridad:** Must
- **Origen de la prioridad:** P27 puntos 8 y 9; validación PA-07
- **RN:** RN-15, RN-53
- **PA:** abiertas: PA-46, PA-50. Resueltas: PA-07

### RF-40. Agregar fechas al calendario de feriados

- **Historia:** Como gerente, quiero agregar fechas propias a los feriados nacionales, para que no venzan facturas ni se envíen mensajes esos días.
- **Criterios de aceptación:**
  1. Dado el calendario, cuando se consulta, entonces incluye los feriados nacionales.
  2. Dado el gerente, cuando agrega una fecha, entonces esa fecha se trata como no hábil solo para su empresa.
  3. Dado un vencimiento en esa fecha, cuando se calcula, entonces se corre al siguiente día hábil.
- **Prioridad:** Must
- **Origen de la prioridad:** P27 punto 9 (envíos en días permitidos); validación PA-17 y PA-30
- **RN:** RN-07, RN-89, RN-99
- **PA:** resueltas: PA-17

### RF-41. Configurar los días hábiles

- **Historia:** Como gerente, quiero cambiar la lista de días hábiles de mi empresa, para que el sistema siga mi semana de trabajo.
- **Criterios de aceptación:**
  1. Dada una empresa sin cambios, cuando se consulta, entonces los días hábiles son de lunes a sábado.
  2. Dado el gerente, cuando cambia la lista, entonces vencimientos y envíos posteriores la usan.
  3. Dado un rol distinto del gerente, cuando intenta cambiarla, entonces el sistema lo rechaza.
- **Prioridad:** Should
- **Origen de la prioridad:** indicación de Emanuel (2026-12-10), **sin confirmar con Carlos**. El valor lunes a sábado sí está confirmado (5.ª ronda) y es Must dentro de RF-11 y RF-44.
- **RN:** RN-77, RN-99
- **PA:** ninguna

### RF-42. Configurar las fechas de los recordatorios

- **Historia:** Como gerente, quiero configurar en qué días respecto al vencimiento se recuerda, para ajustar el calendario de cobro.
- **Criterios de aceptación:**
  1. Dada una empresa sin cambios, cuando se consulta el calendario, entonces es 3 días antes, el día del vencimiento y 3, 7 y 15 días después.
  2. Dado el gerente, cuando cambia una fecha, entonces las listas posteriores usan el nuevo calendario.
  3. Dado un calendario que produciría mensajes con menos de 3 días entre sí, cuando se generan las listas, entonces el límite de RF-44 se mantiene.
- **Prioridad:** Must
- **Origen de la prioridad:** P27 punto 9; validación PA-39 (2.ª ronda: "que esas fechas sean configurables")
- **RN:** RN-48, RN-77, RN-82
- **PA:** resueltas: PA-39

### RF-94. Exigir consentimiento registrado para enviar mensajes

- **Historia:** Como gerente, quiero que los recordatorios salgan solo a los contactos con consentimiento registrado y que Rosa llame a los demás, para hacerlo bien sin dejar de cobrar.
- **Criterios de aceptación:**
  1. Dado Rosa, el supervisor o el gerente (M-42), cuando registra el consentimiento de un contacto, entonces quedan guardados la fecha, el medio y quién lo registró.
  2. Dado un vendedor, Luis o el contador, o un registro sin fecha o sin medio, cuando se intenta guardar el consentimiento, entonces el sistema lo rechaza.
  3. Dada la preparación de recordatorios, cuando se genera la lista, entonces solo se preparan mensajes para contactos con consentimiento registrado y los demás aparecen en la lista de llamadas de Rosa.
  4. Dado un contacto sin consentimiento registrado, cuando se intenta enviarle un mensaje, entonces el sistema no lo permite; la única excepción es la solicitud de permiso de RF-95, y solo cuando esté disponible.
- **Prioridad:** Must
- **Origen de la prioridad:** indicación de Emanuel (2026-12-22); validación PA-55 (6.ª ronda de Carlos, para el arranque de marzo)
- **RN:** RN-54, RN-57
- **PA:** PA-55 (respondida, pendiente de criterio legal L-02: la forma válida del consentimiento, `docs/investigacion-legal.md`). Abiertas: PA-50 (lista de llamadas). Resueltas: PA-53, PA-72

### RF-95. Enviar una solicitud de permiso a un contacto

- **Historia:** Como gerente, quiero que se pueda pedir permiso con un primer mensaje a un contacto sin consentimiento, para incluirlo en los recordatorios si lo autoriza.
- **Criterios de aceptación:**
  1. Dado L-02 sin resolver, o resuelto en el sentido de que ese mensaje no hace falta, cuando se intenta enviar la solicitud, entonces el sistema no lo permite.
  2. Dado que el abogado determinó que hace falta y un contacto sin consentimiento registrado, cuando se prepara la solicitud, entonces el mensaje pide permiso y no contiene facturas, montos, vencimientos ni otro cobro.
  3. Dada una solicitud preparada, cuando nadie hace clic para enviarla, entonces no se envía ningún mensaje.
  4. Dado un contacto que recibió la solicitud y no tiene consentimiento registrado, cuando se genera la lista de recordatorios, entonces no se le prepara recordatorio y sigue en la lista de llamadas de Rosa.
- **Prioridad:** Should
- **Origen de la prioridad:** validación PA-55 (6.ª ronda: "si el abogado dice que hace falta"); sujeto a L-02; decisión 0002 (envío semiautomático)
- **RN:** RN-54, RN-56
- **PA:** PA-55 (respondida, pendiente de criterio legal L-02). Abiertas: PA-56 (quién envía, texto, límite de 3 días y demás condiciones).

### RF-43. Generar la lista de recordatorios

- **Historia:** Como cobrador, quiero que el sistema arme la lista de recordatorios con sus mensajes, para no revisar facturas una por una.
- **Criterios de aceptación:**
  1. Dada una factura pendiente que vence en 3 días y un contacto con consentimiento registrado, cuando se genera la lista del día, entonces el cliente aparece con su mensaje preparado.
  2. Dadas facturas en el día del vencimiento o a 3, 7 o 15 días de atraso, cuando se genera la lista, entonces aparecen según el calendario.
  3. Dada una factura sin saldo, en disputa o en revisión, cuando se genera la lista, entonces no se prepara mensaje para ella (si las disputas aparecen marcadas o se excluyen: PA-50).
  4. Dado un contacto sin consentimiento registrado (RF-94), cuando se genera la lista, entonces no se prepara recordatorio para ese contacto y aparece en la lista de llamadas de Rosa.
- **Prioridad:** Must
- **Origen de la prioridad:** P27 punto 9; validación PA-55 (6.ª ronda)
- **RN:** RN-38, RN-40, RN-48, RN-54, RN-56, RN-85
- **PA:** PA-55 (respondida, pendiente de criterio legal L-02). Abiertas: PA-50. Resueltas: PA-39

### RF-44. Limitar la frecuencia y los días de los mensajes

- **Historia:** Como gerente, quiero que ningún cliente reciba mensajes demasiado seguidos ni en días no hábiles, para cuidar la relación.
- **Criterios de aceptación:**
  1. Dado un cliente con un mensaje enviado hace menos de 3 días, cuando corresponde otro, entonces no se puede enviar.
  2. Dado un recordatorio en domingo o feriado, cuando se programa, entonces pasa al siguiente día hábil si han pasado al menos 3 días desde el último mensaje realmente enviado; si no, se omite.
  3. Dada una llamada o visita reciente, cuando corresponde un mensaje, entonces no cuenta para el límite de 3 días.
  4. Dado un sábado no feriado, cuando corresponde un recordatorio, entonces se puede enviar.
- **Prioridad:** Must
- **Origen de la prioridad:** P27 punto 9; validación PA-08, PA-42 (3.ª ronda), 4.ª y 5.ª rondas
- **RN:** RN-07, RN-82, RN-99
- **PA:** abiertas: PA-50 (cómo sabe el sistema que un mensaje salió). Resueltas: PA-08, PA-39, PA-42

### RF-45. Redactar y aprobar los textos de los mensajes

- **Historia:** Como gerente, quiero aprobar los textos que redacta Rosa antes de que se usen, para que el cobro sea respetuoso.
- **Criterios de aceptación:**
  1. Dado Rosa, cuando redacta o cambia un texto, entonces queda pendiente de aprobación.
  2. Dado un texto pendiente, cuando se arma un mensaje, entonces el sistema no lo usa.
  3. Dado el gerente, cuando aprueba un texto, entonces queda disponible; ningún otro rol puede aprobarlo.
  4. Dado un texto presentado a aprobación, cuando el gerente lo revisa, entonces trata al cliente de "usted".
- **Prioridad:** Must
- **Origen de la prioridad:** P27 punto 9; validación PA-08
- **RN:** RN-52, RN-81, RN-84
- **PA:** resueltas: PA-08

### RF-46. Revisar la lista antes del envío

- **Historia:** Como cobrador, quiero revisar y aprobar la lista de recordatorios antes de enviar sus mensajes, para evitar mensajes equivocados.
- **Criterios de aceptación:**
  1. Dada una lista sin aprobar, cuando se intenta hacer el clic de envío (RF-47) en uno de sus mensajes, entonces el sistema no lo permite.
  2. Dado Rosa, o Luis cuando Rosa no está, cuando aprueba la lista, entonces queda registrado quién y cuándo y se habilita el clic de RF-47; la aprobación por sí sola no envía ningún mensaje.
  3. Dado el gerente, el supervisor, un vendedor o el contador, cuando intenta aprobarla, entonces el sistema lo rechaza.
  4. Dada la lista, cuando se revisa, entonces se distinguen los saldos de más de B/. 2,000 y los clientes con promesa vigente (cómo aparecen los exentos y las disputas: PA-50).
- **Prioridad:** Must
- **Origen de la prioridad:** P27 punto 9; validación PA-34; decisión 0002
- **RN:** RN-49, RN-56, RN-57
- **PA:** abiertas: PA-49 (qué es una promesa vigente), PA-50. Resueltas: PA-30, PA-34

### RF-47. Enviar un recordatorio con un clic

- **Historia:** Como cobrador, quiero enviar cada mensaje preparado con un clic, para ahorrar tiempo sin arriesgar el número de la empresa.
- **Criterios de aceptación:**
  1. Dado un mensaje aprobado para un contacto con consentimiento registrado, en día hábil entre 8 a.m. y 6 p.m. (hora de Panamá), cuando Rosa hace un clic, entonces el mensaje queda listo en WhatsApp para que Rosa lo envíe.
  2. Dado un contacto sin consentimiento registrado, una hora fuera de ese rango, un domingo o un feriado, cuando se intenta enviar un recordatorio, entonces el sistema no lo permite.
  3. Dada una lista aprobada, cuando nadie hace clic, entonces no se envía ningún mensaje.
  4. Dado un mensaje que consta como enviado (cómo lo sabe el sistema: PA-50), cuando se consulta el historial del cliente, entonces aparece con fecha, hora y quién lo envió.
- **Prioridad:** Must
- **Origen de la prioridad:** P27 punto 9 y recorte de P27; decisión 0002
- **RN:** RN-51, RN-52, RN-54, RN-55, RN-56, RN-57
- **PA:** PA-55 (respondida, pendiente de criterio legal L-02). Abiertas: PA-50 (incluye si Luis puede enviar cuando Rosa no está). Resueltas: PA-15

### RF-48. Pausar el envío de recordatorios

- **Historia:** Como cobrador, quiero pausar el envío de recordatorios, para detener un problema antes de que llegue a más clientes.
- **Criterios de aceptación:**
  1. Dado Rosa, Luis o el gerente, cuando pausa, entonces no se puede enviar ningún recordatorio hasta que se reanude.
  2. Dado el supervisor, un vendedor o el contador, cuando intenta pausar, entonces el sistema lo rechaza.
  3. Dada una pausa, cuando se consulta la auditoría, entonces aparece quién pausó y cuándo.
- **Prioridad:** Must
- **Origen de la prioridad:** P27 punto 9; validación PA-35
- **RN:** RN-50, RN-57
- **PA:** abiertas: PA-50 (alcance de la pausa y quién reanuda). Resueltas: PA-35

### RF-49. Pausar los envíos a un cliente que responde

- **Historia:** Como cobrador, quiero que se detengan los envíos a un cliente que respondió, para atender su respuesta antes de insistir.
- **Criterios de aceptación:**
  1. Dada una respuesta del cliente conocida por el sistema, cuando corresponde otro recordatorio, entonces no se puede enviar a ese cliente.
  2. Dado un cliente en pausa, cuando Rosa consulta los pendientes, entonces aparece para su atención.
  3. Dada la pausa de un cliente, cuando se genera la lista, entonces los demás clientes no se ven afectados.
- **Prioridad:** Must
- **Origen de la prioridad:** P27 punto 9; validación PA-08
- **RN:** RN-83
- **PA:** abiertas: PA-50 (cómo se entera el sistema de la respuesta y cómo se reanuda). Resueltas: PA-08

### RF-50. Activar el envío automático (fuera del MVP)

- **Historia:** Como gerente, quiero activar el envío automático de los casos normales, para que Rosa revise solo los casos raros.
- **Criterios de aceptación:**
  1. Dado el envío oficial disponible y un mes sin mensajes equivocados registrados, cuando el gerente activa el interruptor, entonces los casos normales se envían sin revisión.
  2. Dado el envío oficial y el interruptor activo, cuando hay un exento, una disputa, un saldo de más de B/. 2,000 o una promesa vigente, entonces el caso sigue requiriendo revisión, y al exento no se le envía mensaje automático.
  3. Dado el envío oficial disponible, cuando un rol distinto del gerente intenta cambiar el interruptor, entonces el sistema lo rechaza.
- **Prioridad:** Won't (por ahora)
- **Origen de la prioridad:** decisión 0002. En el MVP no existen ni la función ni el interruptor: el envío es semiautomático (RF-47). Los criterios de este RF aplican solo cuando haya envío oficial.
- **RN:** RN-49, RN-53
- **PA:** resueltas: PA-30, PA-40

### RF-51. Reportar un mensaje equivocado

- **Historia:** Como vendedor, quiero reportar un mensaje de cobro equivocado que me reclaman, para que se corrija.
- **Criterios de aceptación:**
  1. Dado Rosa, Luis, el supervisor o el vendedor al que le reclaman, cuando reporta un mensaje, entonces el reporte queda asociado al cliente con autor y fecha.
  2. Dado un reporte sin registrar (RF-52), cuando se calcula el conteo mensual, entonces no cuenta todavía.
  3. Dado el gerente o el contador, cuando intenta reportar, entonces el sistema lo rechaza.
- **Prioridad:** Should
- **Origen de la prioridad:** validación PA-41 (3.ª ronda); no figura en P27
- **RN:** RN-95
- **PA:** abiertas: PA-43. Resueltas: PA-41

### RF-52. Registrar un mensaje equivocado

- **Historia:** Como cobrador, quiero registrar el mensaje equivocado con su motivo, para que quede en el historial y se pueda contar.
- **Criterios de aceptación:**
  1. Dado Rosa o Luis, cuando registra, entonces elige entre "cliente equivocado", "ya pagado", "monto mal" u "otro".
  2. Dado el motivo "otro" sin texto, cuando se intenta guardar, entonces el sistema lo rechaza.
  3. Dado un registro guardado, cuando se abre el historial del cliente, entonces aparece.
  4. Dado otro rol, cuando intenta registrar, entonces el sistema lo rechaza.
- **Prioridad:** Should
- **Origen de la prioridad:** validación PA-41 (3.ª ronda) y 4.ª ronda; no figura en P27
- **RN:** RN-96
- **PA:** abiertas: PA-43. Resueltas: PA-41

### RF-53. Registrar gestiones de cobro

- **Historia:** Como cobrador, quiero registrar llamadas y mensajes en el historial del cliente, para que la gestión no quede perdida en chats.
- **Criterios de aceptación:**
  1. Dada una gestión, cuando se guarda, entonces aparece en el historial del cliente con tipo, autor, fecha y hora.
  2. Dado un cobrador, el supervisor o el gerente, cuando registra una gestión, entonces el sistema lo permite.
  3. Dado un vendedor, cuando registra una gestión de un cliente ajeno, entonces el sistema lo rechaza; de uno propio la permite.
  4. Dado el contador, cuando intenta registrar, entonces el sistema lo rechaza.
- **Prioridad:** Must
- **Origen de la prioridad:** P27 punto 10; validación PA-34
- **RN:** RN-41, RN-57
- **PA:** resueltas: PA-34

### RF-54. Registrar una promesa de pago

- **Historia:** Como cobrador, quiero registrar la fecha en que un cliente promete pagar, para darle seguimiento.
- **Criterios de aceptación:**
  1. Dada una promesa, cuando se guarda, entonces exige la fecha prometida y queda con autor y fecha de registro.
  2. Dado el historial del cliente, cuando se consulta, entonces muestra sus promesas con la fecha prometida.
- **Prioridad:** Must
- **Origen de la prioridad:** P27 punto 10
- **RN:** RN-41
- **PA:** abiertas: PA-49

### RF-55. Aprobar promesas a más de 30 días

- **Historia:** Como gerente, quiero aprobar las promesas de pago a más de 30 días, para no aceptar plazos largos sin saberlo.
- **Criterios de aceptación:**
  1. Dada una promesa a más de 30 días, cuando se registra, entonces queda pendiente de aprobación.
  2. Dado el gerente, cuando la aprueba, entonces queda aprobada con autor y fecha.
  3. Dado un rol distinto del gerente, cuando intenta aprobarla, entonces el sistema lo rechaza.
- **Prioridad:** Should
- **Origen de la prioridad:** P12; P27 punto 10 no nombra la aprobación
- **RN:** RN-39
- **PA:** abiertas: PA-43, PA-49

### RF-56. Indicar la gestión que corresponde según el atraso

- **Historia:** Como cobrador, quiero ver qué gestión corresponde a cada deuda según sus días de atraso, para seguir el escalamiento.
- **Criterios de aceptación:**
  1. Dado un atraso de 1 a 15 días, cuando se consulta, entonces indica mensaje por WhatsApp; de 16 a 30, llamada.
  2. Dado un atraso de 31 a 60 días, cuando se consulta, entonces indica visita del vendedor y aviso al gerente.
  3. Dado un atraso de más de 60 días, cuando se consulta, entonces indica carta formal firmada por el gerente.
- **Prioridad:** Could
- **Origen de la prioridad:** P9 describe el proceso; no figura en P27. Que los tramos sean configurables es propuesta del tutor **sin confirmar con Carlos**.
- **RN:** RN-40, RN-41, RN-42, RN-43, RN-45
- **PA:** abiertas: PA-43

### RF-57. Señalar deudas para revisión de abogado

- **Historia:** Como gerente, quiero ver las deudas que pasan a revisión de abogado, para decidir a tiempo.
- **Criterios de aceptación:**
  1. Dada una deuda de más de 90 días y de más de B/. 2,000, cuando se consulta, entonces aparece señalada.
  2. Dada una deuda que cumple solo una de las dos condiciones, cuando se consulta, entonces no aparece.
  3. Dado el gerente, cuando cambia el monto, entonces la señal usa el nuevo valor.
- **Prioridad:** Could
- **Origen de la prioridad:** validación PA-29; no figura en P27
- **RN:** RN-44, RN-77
- **PA:** abiertas: PA-43. Resueltas: PA-29

### RF-58. Calcular y mostrar el recargo por mora

- **Historia:** Como gerente, quiero ver el recargo por mora calculado, para decidir si algún día lo cobro.
- **Criterios de aceptación:**
  1. Dada la función apagada, cuando se consulta una factura vencida, entonces no se muestra ni se suma ningún recargo.
  2. Dada la función encendida con porcentaje y base definidos, cuando el gerente consulta, entonces ve el recargo y ningún otro rol lo ve.
  3. Dado un recargo calculado, cuando se consulta el saldo, entonces no lo incluye.
- **Prioridad:** Won't (por ahora)
- **Origen de la prioridad:** validación PA-02 y PA-37 (sale del MVP, queda apagado)
- **RN:** RN-10
- **PA:** resueltas: PA-02, PA-37

### RF-59. Aplicar el descuento por pronto pago

- **Historia:** Como gerente, quiero que se calcule el descuento por pronto pago de ciertos clientes grandes, para aplicar lo negociado.
- **Criterios de aceptación:**
  1. Dado un cliente con ese beneficio que paga dentro de los primeros 8 días, cuando se aplica el pago, entonces se reconoce un 2% de descuento.
  2. Dado un pago posterior al día 8, cuando se aplica, entonces no hay descuento.
- **Prioridad:** Won't (por ahora)
- **Origen de la prioridad:** validación PA-05 y P27 ("para más adelante")
- **RN:** RN-09
- **PA:** resueltas: PA-05

---

## 5. Reportes

### RF-60. Ver la cartera por antigüedad

- **Historia:** Como contador, quiero ver el reporte de cartera por antigüedad, para mis cierres y auditorías.
- **Criterios de aceptación:**
  1. Dado el gerente o el contador, cuando abre el reporte, entonces ve por cliente los tramos 0 a 15, 16 a 30, 31 a 60, 61 a 90 y más de 90 días, y sus totales.
  2. Dado el reporte, cuando se suman los tramos, entonces coinciden con el total mostrado.
  3. Dado el reporte, cuando hay facturas incobrables, entonces no están incluidas.
  4. Dado un cobrador, cuando consulta la cartera, entonces no ve los totales de la empresa.
- **Prioridad:** Must
- **Origen de la prioridad:** P27 punto 5
- **RN:** RN-37, RN-46, RN-70
- **PA:** abiertas: PA-45. Resueltas: PA-26

### RF-61. Exportar a Excel

- **Historia:** Como contador, quiero exportar los reportes a Excel, para trabajarlos y entregarlos.
- **Criterios de aceptación:**
  1. Dado el reporte de antigüedad en pantalla, cuando lo exporto, entonces el archivo abre en Excel con las mismas filas y totales.
  2. Dado el archivo, cuando se abre, entonces los montos están en balboas y las fechas en día/mes/año.
  3. Dado el gerente, el supervisor, un cobrador o el contador, cuando exporta, entonces el archivo contiene solo datos que ese rol puede ver.
  4. Dado un vendedor, cuando intenta exportar, entonces el sistema lo rechaza.
- **Prioridad:** Must
- **Origen de la prioridad:** P27 punto 5; validación PA-34 (quién exporta)
- **RN:** RN-70, RN-76, RN-80
- **PA:** resueltas: PA-34

### RF-62. Ver el tablero del gerente

- **Historia:** Como gerente, quiero un tablero con total por cobrar, total vencido, días promedio de cobro y los diez que más deben, para saber cómo va la cobranza.
- **Criterios de aceptación:**
  1. Dado el gerente, cuando abre el tablero, entonces ve los cuatro datos en 10 segundos o menos (P18).
  2. Dado el tablero, cuando se compara con el reporte de antigüedad del mismo momento, entonces el total vencido coincide.
  3. Dado el listado de los que más deben, cuando se muestra, entonces tiene como máximo 10 clientes ordenados de mayor a menor deuda.
  4. Dado el supervisor, un vendedor o un cobrador, cuando intenta abrirlo, entonces el sistema lo rechaza. El contador sí puede.
- **Prioridad:** Must
- **Origen de la prioridad:** P27 punto 12; validación PA-26 (quién lo ve)
- **RN:** RN-70, RN-76
- **PA:** abiertas: PA-45. Resueltas: PA-26

### RF-63. Ver el porcentaje vencido en el tablero

- **Historia:** Como gerente, quiero ver qué porcentaje de la cartera está vencido, para medir el riesgo.
- **Criterios de aceptación:**
  1. Dado el tablero, cuando se muestra el porcentaje, entonces es total vencido dividido por total por cobrar, por 100.
  2. Dada una cartera sin saldo pendiente, cuando se abre el tablero, entonces el porcentaje es 0 y no hay error.
- **Prioridad:** Should
- **Origen de la prioridad:** P13; P27 punto 12 no lo incluye
- **RN:** RN-70
- **PA:** abiertas: PA-43

### RF-64. Ver la información de ventas del supervisor

- **Historia:** Como supervisor, quiero ver los vencidos por vendedor, los bloqueados y la cartera de mi equipo, para orientar a mis vendedores.
- **Criterios de aceptación:**
  1. Dado el supervisor, cuando abre su vista, entonces ve vencidos por vendedor, clientes bloqueados y cartera de sus vendedores.
  2. Dada esa vista, cuando se revisa, entonces no muestra el tablero financiero ni la proyección.
  3. Dado más de un supervisor, cuando cada uno abre su vista, entonces ve solo lo de sus vendedores.
- **Prioridad:** Should
- **Origen de la prioridad:** validación PA-26 (define el contenido); no figura en P27. El acceso a saldos y estados de su equipo es Must (RF-78).
- **RN:** RN-70
- **PA:** abiertas: PA-43. Resueltas: PA-25, PA-26

### RF-65. Ver vencidos por cobrador y por vendedor

- **Historia:** Como gerente, quiero ver los vencidos por cobrador y por vendedor, para saber dónde se acumula el atraso.
- **Criterios de aceptación:**
  1. Dado el reporte, cuando se agrupa por vendedor, entonces la suma de los grupos es el total vencido.
  2. Dado el reporte, cuando se agrupa por cobrador, entonces muestra el monto vencido de cada cobrador.
- **Prioridad:** Should
- **Origen de la prioridad:** P13; no figura en P27
- **RN:** RN-70
- **PA:** abiertas: PA-43, PA-45 (cómo se asigna un cliente a un cobrador)

### RF-66. Generar el estado de cuenta de un cliente

- **Historia:** Como cobrador, quiero generar el estado de cuenta de un cliente, para mandarlo o imprimirlo.
- **Criterios de aceptación:**
  1. Dado un cliente, cuando genero el estado de cuenta, entonces lista sus facturas pendientes con saldo y vencimiento, y el total.
  2. Dado el documento, cuando se revisa, entonces no contiene datos de ningún otro cliente ni notas internas.
  3. Dado el documento generado, cuando lo imprimo o guardo, entonces queda en un formato que se puede enviar por WhatsApp.
- **Prioridad:** Should
- **Origen de la prioridad:** P13; no figura en P27
- **RN:** RN-71, RN-73, RN-76
- **PA:** abiertas: PA-43

### RF-67. Ver clientes bloqueados y excepciones autorizadas

- **Historia:** Como gerente, quiero ver los clientes bloqueados y las excepciones que autoricé, para revisar mis decisiones.
- **Criterios de aceptación:**
  1. Dado el reporte, cuando se abre, entonces lista todos los clientes bloqueados en ese momento.
  2. Dada una excepción autorizada, cuando se abre el reporte, entonces aparece con cliente, fecha y promesa.
- **Prioridad:** Should
- **Origen de la prioridad:** P13; no figura en P27. El registro de la excepción es Must (RF-36).
- **RN:** RN-14
- **PA:** abiertas: PA-43

### RF-68. Ver facturas en disputa y reclamos

- **Historia:** Como gerente, quiero un reporte de facturas en disputa, para que ningún reclamo quede olvidado.
- **Criterios de aceptación:**
  1. Dado el reporte, cuando se abre, entonces lista cada factura en disputa con motivo, autor y fecha.
  2. Dada una factura que deja de estar en disputa, cuando se actualiza el reporte, entonces ya no aparece como abierta.
  3. Dado el supervisor, cuando abre el reporte, entonces ve las disputas de los clientes de sus vendedores (qué más incluye seguirlas: PA-75).
- **Prioridad:** Should
- **Origen de la prioridad:** P13; no figura en P27. El marcador es Must (RF-13). El seguimiento del supervisor: 8.ª ronda, tercer cierre
- **RN:** RN-38
- **PA:** abiertas: PA-43, PA-75 (seguimiento del supervisor). Resueltas: PA-73

### RF-69. Ver los días promedio de cobro mes a mes

- **Historia:** Como gerente, quiero ver los días promedio de cobro de cada mes, para saber si el proyecto funciona.
- **Criterios de aceptación:**
  1. Dado un histórico de varios meses, cuando abro el reporte, entonces muestra un valor por mes.
  2. Dado un mes cerrado, cuando comparo su valor con el del tablero calculado a ese cierre, entonces usan la misma fórmula.
- **Prioridad:** Should
- **Origen de la prioridad:** P13; no figura en P27
- **RN:** RN-70
- **PA:** abiertas: PA-43, PA-45

### RF-70. Exportar pagos aplicados y notas de crédito para el contador

- **Historia:** Como contador, quiero un archivo de Excel con los pagos aplicados y las notas de crédito de un período, para mi contabilidad.
- **Criterios de aceptación:**
  1. Dado un período, cuando exporto, entonces el archivo contiene todos los pagos aplicados y las notas de crédito de ese período, y ningún pago pendiente.
  2. Dado el contador, cuando usa el sistema, entonces puede exportar y no puede modificar ningún dato.
- **Prioridad:** Should
- **Origen de la prioridad:** P13; no figura en P27
- **RN:** RN-80
- **PA:** abiertas: PA-43

### RF-71. Ver el reporte de incobrables

- **Historia:** Como contador, quiero un reporte aparte de las facturas incobrables, para auditoría y cierre.
- **Criterios de aceptación:**
  1. Dado el reporte, cuando se abre, entonces lista cada factura incobrable con monto, motivo y fecha de autorización.
  2. Dada una factura incobrable, cuando se abre el reporte de antigüedad, entonces no aparece en él.
- **Prioridad:** Should
- **Origen de la prioridad:** validación PA-23; no figura en P27
- **RN:** RN-37, RN-86
- **PA:** abiertas: PA-43. Resueltas: PA-23

### RF-72. Enviar el respaldo de la cartera dos veces al día

- **Historia:** Como gerente, quiero recibir la cartera en mi correo dos veces al día, para trabajar aunque el sistema falle.
- **Criterios de aceptación:**
  1. Dada la importación de la 1 p. m. terminada, cuando sale la copia del mediodía, entonces llega al correo del gerente con los datos de esa importación.
  2. Dado el mismo día, cuando sale la copia de la noche, entonces llega una segunda copia al correo del gerente.
  3. Dada cualquiera de las dos copias, cuando se revisan sus destinatarios, entonces solo figura el correo del gerente.
  4. Dado el archivo de cualquiera de las dos, cuando se intenta abrir sin contraseña, entonces no se puede, y el envío no trae una copia de Excel sin protección.
- **Prioridad:** Must
- **Origen de la prioridad:** decisión de Emanuel (2026-12-23): Carlos acepta caídas de hasta 4 horas contando con este respaldo (validación PA-58, 7.ª ronda); pedido en validación PA-13 y P25; dos copias al día en 7.ª ronda, cierre
- **RN:** RN-87
- **PA:** abiertas: PA-68 (hora de la copia de la noche e importación retrasada). Resueltas: PA-13, PA-58

### RF-73. Ver el conteo mensual de mensajes equivocados

- **Historia:** Como gerente, quiero ver cuántos mensajes equivocados hubo en el mes, para saber si el envío es confiable.
- **Criterios de aceptación:**
  1. Dado un mes, cuando abro el conteo, entonces es igual al número de registros de RF-52 de ese mes.
  2. Dado un rol distinto del gerente, cuando intenta verlo, entonces el sistema lo rechaza.
- **Prioridad:** Should
- **Origen de la prioridad:** validación PA-41 (3.ª ronda); no figura en P27
- **RN:** RN-97
- **PA:** abiertas: PA-43. Resueltas: PA-41

### RF-74. Ver la proyección de cobros

- **Historia:** Como gerente, quiero ver cuánto dinero debería entrar por semana, para planificar mis compras.
- **Criterios de aceptación:**
  1. Dado el gerente o el contador, cuando abre la proyección, entonces ve un monto por cada semana siguiente.
  2. Dado otro rol, cuando intenta abrirla, entonces el sistema lo rechaza.
- **Prioridad:** Won't (por ahora)
- **Origen de la prioridad:** P27, segunda etapa
- **RN:** RN-70
- **PA:** ninguna

---

## 6. Usuarios y permisos

### RF-75. Separar los datos de cada empresa

- **Historia:** Como gerente, quiero que solo los usuarios de mi empresa vean sus datos, para que ningún competidor vea mis clientes ni saldos.
- **Criterios de aceptación:**
  1. Dados dos usuarios de empresas distintas, cuando cada uno busca, lista o exporta, entonces no aparece ningún dato de la otra.
  2. Dado un usuario que pide un registro de otra empresa por su identificador o enlace directo, cuando hace la solicitud, entonces el sistema la rechaza sin revelar datos.
  3. Dada una importación de una empresa, cuando termina, entonces no cambia ningún dato de otra.
- **Prioridad:** Must
- **Origen de la prioridad:** P27 punto 1
- **RN:** RN-70, RN-73
- **PA:** ninguna

### RF-76. Gestionar usuarios y roles

- **Historia:** Como gerente, quiero crear usuarios y asignarles un rol, para controlar quién entra y qué puede hacer.
- **Criterios de aceptación:**
  1. Dado el gerente, cuando crea un usuario para una persona, entonces le asigna uno de estos roles: gerente, supervisor, vendedor, el de cobrador de Rosa, el de cobrador de Luis o contador; Rosa y Luis quedan en usuarios distintos.
  2. Dado un usuario desactivado, cuando intenta entrar, entonces no accede y sus registros anteriores se conservan.
  3. Dado un rol distinto del gerente, cuando intenta gestionar usuarios, entonces el sistema lo rechaza.
  4. Dado el gerente, cuando cierra las sesiones de un usuario de su empresa sin desactivarlo, entonces esas sesiones dejan de servir, el usuario sigue activo y el cierre queda en la auditoría (RNF-52).
- **Prioridad:** Must
- **Origen de la prioridad:** P27 punto 7; validación PA-35; decisión 0008 (cierre de sesiones)
- **RN:** RN-59, RN-70, RN-100
- **PA:** abiertas: PA-75 (nombres de los dos roles de cobrador y si falta algún respaldo). Resueltas: PA-35, PA-53, PA-73

### RF-77. Negar toda acción no concedida al rol

- **Historia:** Como gerente, quiero que cada usuario solo pueda hacer lo que su rol tiene concedido, para evitar cambios indebidos.
- **Criterios de aceptación:**
  1. Dada una acción que la matriz no concede a un rol, cuando un usuario de ese rol la intenta, entonces se rechaza, también si la pide por un enlace directo.
  2. Dado el contador, cuando intenta crear, modificar o anular cualquier dato, entonces se rechaza.
  3. Dada cada celda de la matriz, cuando se prueba con un usuario de ese rol, entonces el resultado coincide con la matriz (la columna cobrador se prueba con el rol de Rosa y con el de Luis por separado).
- **Prioridad:** Must
- **Origen de la prioridad:** P27 punto 7; decisión 0006
- **RN:** RN-25, RN-80
- **PA:** ninguna

### RF-78. Limitar la información de clientes según el rol

- **Historia:** Como gerente, quiero que cada rol vea solo los clientes que le corresponden, para proteger las condiciones de mi negocio.
- **Criterios de aceptación:**
  1. Dado un vendedor, cuando lista clientes, entonces ve solo los suyos.
  2. Dado el supervisor, cuando lista clientes, entonces ve los de los vendedores a su cargo.
  3. Dado un cobrador, cuando consulta, entonces ve toda la cartera vencida y lo necesario para cobrar, sin totales de la empresa.
  4. Dado el gerente o el contador, cuando lista clientes, entonces ve todos; el contador en solo lectura.
- **Prioridad:** Must
- **Origen de la prioridad:** P27 puntos 6 y 7; validación PA-25 y PA-26
- **RN:** RN-70, RN-80
- **PA:** resueltas: PA-25, PA-26

### RF-79. Exigir doble verificación al gerente

- **Historia:** Como gerente, quiero entrar con doble verificación, para que una clave robada no baste para ver todo.
- **Criterios de aceptación:**
  1. Dado el usuario del gerente con clave correcta, cuando no completa la segunda verificación, entonces no accede.
  2. Dado que completa ambas, cuando entra, entonces accede.
  3. Dada una segunda verificación incorrecta, cuando se envía, entonces se niega el acceso.
- **Prioridad:** Must
- **Origen de la prioridad:** validación PA-12 (adelantada al MVP)
- **RN:** RN-74
- **PA:** abiertas: PA-52. Resueltas: PA-12

### RF-80. Autorizar el acceso del proveedor

- **Historia:** Como gerente, quiero autorizar expresamente el acceso del proveedor a mis datos, para que nadie de fuera los vea sin mi permiso.
- **Criterios de aceptación:**
  1. Dada una empresa sin autorización vigente, cuando el proveedor intenta ver datos de sus clientes, entonces se le niega.
  2. Dada una autorización del gerente, cuando el proveedor accede, entonces el acceso queda registrado con quién y cuándo.
  3. Dado un rol distinto del gerente, cuando intenta autorizar, entonces el sistema lo rechaza.
- **Prioridad:** Must
- **Origen de la prioridad:** decisión 0008 (2026-12-24): el piloto usa datos reales; pedido en P23 y coherente con la decisión 0007
- **RN:** RN-67
- **PA:** ninguna

### RF-81. Borrar datos de forma definitiva

- **Historia:** Como gerente, quiero pedir por escrito al administrador del proveedor un borrado definitivo, para cumplir un requerimiento legal.
- **Criterios de aceptación:**
  1. Dado un usuario de la distribuidora, incluido el gerente, cuando busca borrar datos, entonces no puede hacerlo; la única excepción es que el gerente o Luis quiten la cédula de una ficha (RN-59, RF-96).
  2. Dada una solicitud escrita del gerente con razón, cuando el administrador ejecuta el borrado, entonces queda registrado en la auditoría.
  3. Dado un borrado sin solicitud registrada, cuando se intenta, entonces no se ejecuta.
- **Prioridad:** Could
- **Origen de la prioridad:** P15, validación PA-31, decisión 0007; no figura en P27
- **RN:** RN-59, RN-60
- **PA:** abiertas: PA-43. Resueltas: PA-31

### RF-82. Entregar los datos al terminar el servicio

- **Historia:** Como gerente, quiero recibir todos los datos de mi empresa si dejo el servicio, para conservarlos.
- **Criterios de aceptación:**
  1. Dada la baja de una empresa, cuando se entrega el archivo, entonces está en Excel o CSV y contiene todos sus datos, y solo los suyos.
  2. Dada la entrega hecha, cuando se ejecuta la baja, entonces los datos se borran de los servidores.
- **Prioridad:** Could
- **Origen de la prioridad:** P15; no figura en P27
- **RN:** RN-66
- **PA:** abiertas: PA-43

---

## 7. Auditoría

### RF-83. Registrar quién hizo qué

- **Historia:** Como gerente, quiero que quede registrado quién hizo cada cosa y cuándo, para rastrear errores.
- **Criterios de aceptación:**
  1. Dado un usuario que registra, aplica, confirma o cambia un dato, cuando guarda, entonces se crea un registro con usuario, fecha, hora y acción.
  2. Dado un cambio a un dato existente, cuando se consulta su registro, entonces muestra el valor anterior y el nuevo (de la cédula solo se registra que se quitó o cambió, sin ningún número: RN-59, RF-96).
  3. Dado cualquier usuario de la distribuidora, cuando intenta modificar o borrar un registro, entonces no puede.
  4. Dado el gerente o Luis, cuando muestra una cédula completa, entonces se crea un registro con usuario, cliente, fecha y hora, sin el número (RNF-47).
- **Prioridad:** Must
- **Origen de la prioridad:** P27 punto 11
- **RN:** RN-57, RN-59
- **PA:** ninguna

### RF-84. Consultar la auditoría

- **Historia:** Como gerente, quiero consultar el registro de auditoría, para saber qué pasó con un pago o un cambio.
- **Criterios de aceptación:**
  1. Dado el gerente, cuando abre la auditoría, entonces ve los registros de su empresa y de ninguna otra.
  2. Dado un pago, cuando busca su historial, entonces ve quién lo registró y quién lo aplicó.
  3. Dado cualquier otro rol, cuando intenta abrirla, entonces el sistema lo rechaza.
- **Prioridad:** Must
- **Origen de la prioridad:** P27 puntos 11 y 7
- **RN:** RN-58, RN-70
- **PA:** ninguna

---

## 8. Importación

### RF-85. Importar clientes

- **Historia:** Como cobrador, quiero importar los clientes desde una plantilla de Excel o CSV, para no escribirlos a mano.
- **Criterios de aceptación:**
  1. Dada una plantilla válida, cuando Rosa, Luis o el gerente la importa, entonces los clientes quedan creados en su empresa y el número creado coincide con las filas válidas.
  2. Dado el supervisor, un vendedor o el contador, cuando intenta importar, entonces el sistema lo rechaza.
  3. Dada una importación, cuando termina, entonces no se escribe nada en el sistema de facturación.
  4. Dado un archivo de clientes con una columna de más, como una de cédula, que la plantilla no lleva, cuando se importa, entonces el archivo no se rechaza por ella, el aviso la indica y su contenido no se guarda (RF-87, RNF-48).
- **Prioridad:** Must
- **Origen de la prioridad:** P27 punto 2; validación PA-35; decisiones 0001 y 0008 (cédula)
- **RN:** RN-70, RN-75, RN-90
- **PA:** abiertas: PA-44. Resueltas: PA-14, PA-35, PA-71, PA-72

### RF-86. Importar facturas pendientes

- **Historia:** Como cobrador, quiero importar las facturas pendientes desde la plantilla, para ver la cartera sin copiarla a mano.
- **Criterios de aceptación:**
  1. Dada una plantilla válida, cuando se importa, entonces cada factura queda asociada a su cliente con número, fecha, monto, plazo y, si viene, fecha de entrega.
  2. Dado el archivo importado, cuando se suman los saldos creados, entonces coinciden con la suma de las filas válidas.
  3. Dado el supervisor, un vendedor o el contador, cuando intenta importar, entonces el sistema lo rechaza.
- **Prioridad:** Must
- **Origen de la prioridad:** P27 punto 2; campos de P13; decisión 0001
- **RN:** RN-70, RN-75, RN-90
- **PA:** abiertas: PA-44, PA-51. Resueltas: PA-14

### RF-87. Avisar los errores de importación

- **Historia:** Como cobrador, quiero un aviso claro de los errores de un archivo, para corregirlos sin adivinar.
- **Criterios de aceptación:**
  1. Dado un archivo con filas erróneas, cuando se importa, entonces el aviso indica para cada error la fila, el campo y la causa.
  2. Dada una importación, cuando termina, entonces muestra cuántas filas se cargaron y cuántas se rechazaron, y la suma es el total de filas.
  3. Dado un archivo al que le falta una columna obligatoria de la plantilla, cuando se importa, entonces se rechaza completo y no cambia ningún dato.
  4. Dado un archivo con todas las columnas obligatorias y alguna de más, cuando se importa, entonces no se rechaza por ella, el aviso indica qué columna se ignoró, sin mostrar su contenido, y ese contenido no se guarda.
- **Prioridad:** Must
- **Origen de la prioridad:** P27 punto 2
- **RN:** RN-90
- **PA:** abiertas: PA-44 (qué columnas son obligatorias y si las filas válidas se cargan cuando otras fallan)

### RF-88. Actualizar la cartera dos veces al día

- **Historia:** Como cobrador, quiero importar archivos a las 8 a.m. y a la 1 p.m., para trabajar con facturas al día.
- **Criterios de aceptación:**
  1. Dada una importación de las 8 a.m., cuando se importa otra a la 1 p.m. el mismo día, entonces las facturas nuevas aparecen y las existentes se actualizan.
  2. Dado un archivo ya importado, cuando se importa de nuevo, entonces no hay facturas duplicadas, los pagos aplicados se conservan y los saldos no cambian.
  3. Dado un dato de la ficha corregido a mano (teléfono, WhatsApp, correo, nombre, RUC u otro que traiga el Excel, como la dirección), cuando se reimporta con otro valor, entonces se conserva el corregido y, si es el nombre o el RUC, el sistema avisa al gerente.
  4. Dada una reimportación, cuando el nombre o el RUC sin corrección a mano trae otro valor, entonces queda el de la factura; y cuando una casilla viene vacía, entonces se conserva lo que había.
- **Prioridad:** Must
- **Origen de la prioridad:** validación PA-09 (MVP); 8.ª ronda, tercer, cuarto y quinto cierre (qué valor manda)
- **RN:** RN-78, RN-101
- **PA:** abiertas: PA-44, PA-75 (archivo de clientes, si lo llenado al crear cuenta como corregido a mano y por dónde llega el aviso). Resueltas: PA-09, PA-72, PA-74

### RF-89. Importar notas de crédito

- **Historia:** Como cobrador, quiero importar las notas de crédito, para que los saldos cuadren.
- **Criterios de aceptación:**
  1. Dada una nota con número, factura afectada, monto y motivo, cuando se importa, entonces el saldo de esa factura baja en ese monto.
  2. Dada una nota cuya factura no existe, cuando se importa, entonces aparece en el aviso de errores y no cambia ningún saldo.
  3. Dada una nota ya importada, cuando se importa de nuevo, entonces no descuenta dos veces.
- **Prioridad:** Must
- **Origen de la prioridad:** validación PA-10 (MVP por importación)
- **RN:** RN-31, RN-90
- **PA:** abiertas: PA-44. Resueltas: PA-10

### RF-90. Reconocer las facturas anuladas al importar

- **Historia:** Como gerente, quiero que las facturas que llegan como anuladas queden en cero, para no cobrarlas.
- **Criterios de aceptación:**
  1. Dado un reporte que trae una factura como anulada, cuando se importa, entonces queda con saldo cero y conserva su historial.
  2. Dado un reporte sin el estado, cuando se importa, entonces el sistema no anula ninguna factura por su cuenta.
- **Prioridad:** Should
- **Origen de la prioridad:** validación PA-24 (3.ª ronda), sin fecha de entrega; depende del proveedor
- **RN:** RN-35
- **PA:** abiertas: PA-24, PA-43

### RF-91. Importar el historial de pagos de 12 meses

- **Historia:** Como gerente, quiero cargar los pagos de los últimos 12 meses, para saber cómo paga cada cliente.
- **Criterios de aceptación:**
  1. Dado un archivo de pagos de los últimos 12 meses, cuando se importa, entonces cada pago queda en el historial de su cliente con fecha y monto.
  2. Dado el historial cargado, cuando se revisan los saldos pendientes, entonces no han cambiado.
- **Prioridad:** Should
- **Origen de la prioridad:** P14 y P21 (migración); P27 punto 2 solo nombra clientes y facturas pendientes
- **RN:** RN-90
- **PA:** abiertas: PA-43, PA-44

### RF-92. Verificar el cuadre de saldos al arrancar

- **Historia:** Como gerente, quiero comparar los saldos cargados con los de facturación, para confiar en el sistema desde el primer día.
- **Criterios de aceptación:**
  1. Dada la carga inicial, cuando se genera la comparación, entonces muestra el saldo por cliente y el total del sistema de cobranza y del sistema de facturación.
  2. Dada una diferencia, cuando se muestra, entonces identifica el cliente y el monto de la diferencia.
  3. Dado un cuadre correcto, cuando se revisa, entonces la diferencia por cliente y total es B/. 0.
- **Prioridad:** Should
- **Origen de la prioridad:** P21; no figura en P27. Que los saldos cuadren es regla (RN-78); que el sistema haga la comparación no está pedido.
- **RN:** RN-78
- **PA:** abiertas: PA-43, PA-44

### RF-93. Conectar directamente con facturación

- **Historia:** Como gerente, quiero que las facturas pasen solas desde facturación, para no subir archivos.
- **Criterios de aceptación:**
  1. Dada la conexión activa, cuando se emite una factura, entonces aparece en 30 minutos o menos.
  2. Dada la conexión, cuando se revisa el sistema de facturación, entonces no se ha escrito nada en él.
- **Prioridad:** Won't (por ahora)
- **Origen de la prioridad:** P27 ("para más adelante"); validación PA-09; decisión 0001
- **RN:** RN-75, RN-88
- **PA:** resueltas: PA-09

---

## Cobertura de los 12 puntos de la pregunta 27

| Punto | Contenido | RF que lo cubren |
|---|---|---|
| 1 | Cada empresa ve solo sus datos | RF-75 |
| 2 | Importar clientes y facturas pendientes, con aviso de errores | RF-85, RF-86, RF-87 |
| 3 | Registrar y aplicar pagos, abonos, estados "pendiente de confirmar" y "aplicado" | RF-12, RF-21, RF-22, RF-23, RF-24 |
| 4 | Saldo, estado y antigüedad de cada cliente | RF-01, RF-03, RF-11, RF-12 |
| 5 | Reporte por antigüedad con exportación a Excel | RF-60, RF-61 |
| 6 | Saldo en el celular para el vendedor, solo sus clientes | RF-02, RF-78 |
| 7 | Usuarios y permisos por rol | RF-04, RF-76, RF-77, RF-78, RF-84 |
| 8 | Bloqueo configurable con excepción autorizada | RF-34, RF-35, RF-36, RF-39 |
| 9 | Recordatorios antes y después, revisión de Rosa, pausa, horario, sin domingos | RF-39, RF-40, RF-42, RF-43, RF-44, RF-45, RF-46, RF-47, RF-48, RF-49 |
| 10 | Historial de gestiones y promesas | RF-53, RF-54 |
| 11 | Registro de quién hizo qué | RF-83, RF-84 |
| 12 | Tablero del gerente | RF-62 |

## Must que no salen solo de los 12 puntos

| RF | Qué se adelantó, precisó o pidió | Cita |
|---|---|---|
| RF-94 | Recordatorios solo a contactos con consentimiento registrado; los demás, por llamada de Rosa | indicación de Emanuel (2026-12-22); validación PA-55 (6.ª ronda) |
| RF-05 | Plazo por cliente entra al MVP | validación PA-05 |
| RF-13, RF-14 | Marcador "en disputa" entra al MVP | validación PA-06 |
| RF-25, RF-26 | Saldo a favor entra al MVP | validación PA-21 |
| RF-79 | Doble verificación del gerente se adelanta | validación PA-12 |
| RF-88 | Importar 2 veces al día en el MVP | validación PA-09 |
| RF-89 | Notas de crédito entran al MVP por importación | validación PA-10 |
| RF-72 | Respaldo de la cartera por correo, dos veces al día | decisión de Emanuel (2026-12-23); validación PA-58 (7.ª ronda); 7.ª ronda, cierre |
| RF-80 | El proveedor accede a los datos solo con autorización del gerente | decisión 0008 (2026-12-24); P23 |
| RF-96 | El gerente y Luis escriben la cédula en la ficha | 8.ª ronda, segundo cierre; decisión 0008 (2026-12-24) |
| RF-98 | Corregir a mano teléfono, WhatsApp y correo, que RF-88 (Must) conserva al reimportar | decisión de Emanuel (2026-12-24); 8.ª ronda, tercer y cuarto cierre |

El formulario de cobro en ruta sin foto (RF-23, validación PA-11) y los detalles de los recordatorios y exentos (RF-39, RF-40, RF-42, RF-44, RF-45, RF-49) se apoyan en los puntos 3, 8 y 9 y los precisan las rondas de validación.

---

## Trazabilidad RF contra RN

| RF | Prioridad | RN |
|---|---|---|
| RF-01 | Must | RN-11, RN-12, RN-47, RN-70 |
| RF-02 | Must | RN-70 |
| RF-03 | Must | RN-46 |
| RF-04 | Must | RN-70 |
| RF-05 | Must | RN-02, RN-05, RN-08, RN-57, RN-77 |
| RF-06 | Should | RN-01, RN-04, RN-77 |
| RF-07 | Should | RN-03 |
| RF-08 | Should | RN-05, RN-57 |
| RF-09 | Should | RN-59, RN-61 |
| RF-10 | Should | RN-71 |
| RF-96 | Must | RN-57, RN-58, RN-59, RN-70 |
| RF-97 | Should | RN-01, RN-05, RN-47, RN-57, RN-70, RN-80 |
| RF-98 | Must | RN-57, RN-70, RN-80 |
| RF-11 | Must | RN-06, RN-07, RN-89, RN-99 |
| RF-12 | Must | RN-20, RN-24, RN-31 |
| RF-13 | Must | RN-38, RN-57 |
| RF-14 | Must | RN-38, RN-47 |
| RF-15 | Should | RN-36, RN-85 |
| RF-16 | Should | RN-34, RN-35, RN-36, RN-59 |
| RF-17 | Should | RN-35 |
| RF-18 | Should | RN-34, RN-57 |
| RF-19 | Should | RN-37 |
| RF-20 | Won't | RN-32, RN-33 |
| RF-21 | Must | RN-18, RN-22, RN-57 |
| RF-22 | Must | RN-19, RN-20, RN-21, RN-23, RN-25 |
| RF-23 | Must | RN-23, RN-24 |
| RF-24 | Must | RN-23, RN-24, RN-25, RN-57 |
| RF-25 | Must | RN-22, RN-28 |
| RF-26 | Must | RN-19, RN-25, RN-28 |
| RF-27 | Should | RN-23, RN-27 |
| RF-28 | Should | RN-27 |
| RF-29 | Should | RN-29, RN-77 |
| RF-30 | Should | RN-29, RN-30 |
| RF-31 | Should | RN-26, RN-57 |
| RF-32 | Won't | RN-24, RN-72 |
| RF-33 | Won't | RN-25, RN-91 |
| RF-34 | Must | RN-11, RN-12, RN-70, RN-77 |
| RF-35 | Must | RN-11, RN-12, RN-47 |
| RF-36 | Must | RN-13, RN-14, RN-17 |
| RF-37 | Should | RN-17 |
| RF-38 | Should | RN-16 |
| RF-39 | Must | RN-15, RN-53 |
| RF-40 | Must | RN-07, RN-89, RN-99 |
| RF-41 | Should | RN-77, RN-99 |
| RF-42 | Must | RN-48, RN-77, RN-82 |
| RF-94 | Must | RN-54, RN-57 |
| RF-95 | Should | RN-54, RN-56 |
| RF-43 | Must | RN-38, RN-40, RN-48, RN-54, RN-56, RN-85 |
| RF-44 | Must | RN-07, RN-82, RN-99 |
| RF-45 | Must | RN-52, RN-81, RN-84 |
| RF-46 | Must | RN-49, RN-56, RN-57 |
| RF-47 | Must | RN-51, RN-52, RN-54, RN-55, RN-56, RN-57 |
| RF-48 | Must | RN-50, RN-57 |
| RF-49 | Must | RN-83 |
| RF-50 | Won't | RN-49, RN-53 |
| RF-51 | Should | RN-95 |
| RF-52 | Should | RN-96 |
| RF-53 | Must | RN-41, RN-57 |
| RF-54 | Must | RN-41 |
| RF-55 | Should | RN-39 |
| RF-56 | Could | RN-40, RN-41, RN-42, RN-43, RN-45 |
| RF-57 | Could | RN-44, RN-77 |
| RF-58 | Won't | RN-10 |
| RF-59 | Won't | RN-09 |
| RF-60 | Must | RN-37, RN-46, RN-70 |
| RF-61 | Must | RN-70, RN-76, RN-80 |
| RF-62 | Must | RN-70, RN-76 |
| RF-63 | Should | RN-70 |
| RF-64 | Should | RN-70 |
| RF-65 | Should | RN-70 |
| RF-66 | Should | RN-71, RN-73, RN-76 |
| RF-67 | Should | RN-14 |
| RF-68 | Should | RN-38 |
| RF-69 | Should | RN-70 |
| RF-70 | Should | RN-80 |
| RF-71 | Should | RN-37, RN-86 |
| RF-72 | Must | RN-87 |
| RF-73 | Should | RN-97 |
| RF-74 | Won't | RN-70 |
| RF-75 | Must | RN-70, RN-73 |
| RF-76 | Must | RN-59, RN-70, RN-100 |
| RF-77 | Must | RN-25, RN-80 |
| RF-78 | Must | RN-70, RN-80 |
| RF-79 | Must | RN-74 |
| RF-80 | Must | RN-67 |
| RF-81 | Could | RN-59, RN-60 |
| RF-82 | Could | RN-66 |
| RF-83 | Must | RN-57, RN-59 |
| RF-84 | Must | RN-58, RN-70 |
| RF-85 | Must | RN-70, RN-75, RN-90 |
| RF-86 | Must | RN-70, RN-75, RN-90 |
| RF-87 | Must | RN-90 |
| RF-88 | Must | RN-78, RN-101 |
| RF-89 | Must | RN-31, RN-90 |
| RF-90 | Should | RN-35 |
| RF-91 | Should | RN-90 |
| RF-92 | Should | RN-78 |
| RF-93 | Won't | RN-75, RN-88 |

### RN que ningún RF cubre

| RN | Motivo |
|---|---|
| RN-62 | Retención de facturas, pagos y comprobantes: no funcional y legal (L-05). |
| RN-63 | Retención del historial de gestiones: no funcional y legal (PA-32, abierta). |
| RN-64 | Retención de la auditoría: no funcional. |
| RN-65 | Solicitudes de borrado de datos personales: legal, sin definir (L-03). |
| RN-68 | No guardar claves del banco ni tarjetas: requisito no funcional de seguridad. |
| RN-69 | No enviar datos reales a servicios de IA: regla del proceso de desarrollo. |
| RN-79 | Resolver duplicados antes de cargar: tarea manual de migración de Rosa y el supervisor. |
| RN-92 | Tiempos de respuesta ante caídas: no funcional y de contrato. |
| RN-93 | Acceso al código si Emanuel no sigue: contrato y continuidad (decisión 0005). |
| RN-94 | Ubicación de los datos: no funcional (PA-16, abierta). |
| RN-98 | Fusionada en RN-07. |

Reglas cubiertas solo por RF que no entran al MVP (Could o Won't): RN-09, RN-10, RN-32, RN-33, RN-42, RN-43, RN-44, RN-45, RN-60, RN-66, RN-72, RN-88, RN-91.

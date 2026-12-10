# Requisitos: reglas de negocio y matriz de roles (borrador, paso 1)

Fuente: `docs/03-notas-entrevista.md` (Carlos Mendoza). Las notas del tutor (`docs/notas-tutor.md`) se citan como "notas-tutor" y no son palabras del cliente: lo que sale solo de ellas queda marcado como "sin confirmar con Carlos".

Convenciones:
- Origen "P10" = respuesta del cliente a la pregunta 10 de las notas de entrevista.
- "ver PA-xx" = el dato falta o es ambiguo y está registrado en `docs/preguntas-abiertas.md`. No se decide aquí.
- "ver L-xx" = duda legal registrada en `docs/investigacion-legal.md`. No se decide aquí.

Este documento aún no incluye requisitos funcionales, no funcionales ni historias de usuario.

---

## 1. Reglas de negocio (RN)

### A. Crédito y plazos

| ID | Regla | Origen |
|---|---|---|
| RN-01 | Un cliente nuevo compra de contado las primeras compras. Después de "unas tres" compras puede pasar a crédito con un límite bajo. Qué cuenta como "bajo" y si "tres" es exacto: ver PA-28. | P10 |
| RN-02 | El plazo es de 15 días para la mayoría de los clientes. El plazo de 30 días es solo para clientes con más de un año y buen historial. Qué es "buen historial": ver PA-28. | P10 |
| RN-03 | Cada cliente tiene un límite de crédito. Hoy se maneja por costumbre, más o menos el equivalente a dos meses de compras del cliente, y no está en el sistema. Si esa fórmula pasa a ser regla del sistema: ver PA-28. | P10, P13, P14 |
| RN-04 | Solo el gerente aprueba pasar a un cliente nuevo a crédito y fijar su límite. | P10, P12 |
| RN-05 | Solo el gerente aprueba subir el límite de crédito o cambiar el plazo de un cliente. | P12 |
| RN-06 | Hoy el plazo corre desde la fecha de la factura, aunque el camión entregue uno o dos días después. Si debe correr desde la entrega firmada: ver PA-01. | P10 (PA-01) |
| RN-07 | Si el vencimiento cae en domingo o feriado, se cobra el siguiente día hábil. Calendario de feriados: ver PA-17. | P10 (PA-17) |
| RN-08 | Los clientes grandes (cadenas) tienen términos negociados de 45 o 60 días, y en diciembre se amplía el plazo a los clientes buenos. Si entran al MVP como plazo por cliente: ver PA-05. | P10, P27 (PA-05) |
| RN-09 | A algunos clientes grandes se les da 2% de descuento por pronto pago si pagan dentro de los primeros 8 días. Carlos lo ubica "para más adelante". Ver PA-05. | P10, P27 (PA-05) |
| RN-10 | Los recargos por mora existen "de palabra" pero nunca se cobran. Si el sistema debe calcularlos y mostrarlos: ver PA-02. | P10 (PA-02) |

### B. Bloqueo de ventas y excepciones

| ID | Regla | Origen |
|---|---|---|
| RN-11 | Con más de 30 días de atraso no se vende al cliente. Hoy es una regla verbal que no se hace cumplir. | P2 (seguimiento 3), P10 |
| RN-12 | Los días de mora que bloquean las ventas son configurables, no fijos. | P6, P27 (punto 8), notas-tutor (P11) |
| RN-13 | Solo el gerente puede autorizar un pedido a un cliente bloqueado, y lo hace con una promesa de pago por escrito. | P10, P12, P30 |
| RN-14 | Las excepciones de bloqueo autorizadas quedan registradas. | P30, P13 (reporte 5) |
| RN-15 | Unos 20 clientes antiguos no se bloquean sin llamarlos primero. Solo el gerente autoriza esa exención y queda registrada. Quién mantiene la lista de exentos y cómo se registra: ver PA-07. | P30, notas-tutor (P30) (PA-07) |
| RN-16 | Antes de despachar se valida que el cliente no esté bloqueado y que el pedido no pase de su límite de crédito. | P12 |
| RN-17 | Quien pide una excepción no puede ser quien la aprueba. El supervisor de ventas puede pedirla pero no aprobarla. | P6, P12 |

### C. Pagos

| ID | Regla | Origen |
|---|---|---|
| RN-18 | Los medios de pago son transferencia, Yappy, cheque y efectivo. | P9, P13 |
| RN-19 | Un pago se aplica primero a la factura más antigua, salvo que el cliente indique otra. | P10 |
| RN-20 | Se aceptan abonos (pagos parciales). | P10, P27 (punto 3) |
| RN-21 | Un pago puede aplicarse a una o varias facturas. | P27 (punto 3), P2 (seguimiento 1) |
| RN-22 | Al registrar un pago, el monto no puede ser mayor al saldo y debe traer el comprobante. Choca con el pago de más o duplicado (RN-28): ver PA-21. | P12 (PA-21) |
| RN-23 | Un pago tiene al menos los estados "pendiente de confirmar" y "aplicado". El tutor propone además "registrado" (sin confirmar con Carlos). | P27 (punto 3), notas-tutor (semillas) |
| RN-24 | Un cobro recibido por un vendedor en ruta (efectivo o cheque) queda "pendiente de confirmar" hasta que Luis lo vea en el banco o en el depósito. Hasta entonces no cuenta como pagado. Cómo entra en el MVP: ver PA-11. | P6, P12 (PA-11) |
| RN-25 | Solo Luis aplica los pagos a las facturas. Quien gestiona el cobro (Rosa) no da por pagada una factura. | P6 |
| RN-26 | Un pago aplicado puede revertirse con motivo y con rastro en la auditoría. Sin confirmar con Carlos. Para cheque devuelto, ver PA-04. | notas-tutor (P30), PA-04 |
| RN-27 | Un pago que no se puede identificar hoy se anota aparte hasta aclararlo. Cómo se guarda para que el cliente no figure moroso: ver PA-03. | P11 (PA-03) |
| RN-28 | Un pago de más o duplicado hoy se deja como saldo a favor y se aplica en la siguiente factura. Si entra al MVP y quién decide: ver PA-21. | P11 (PA-21) |
| RN-29 | Si un cheque rebota, se reabre la factura, el cliente paga un cargo y pasa a pagar de contado. Monto del cargo y quién lo registra: ver PA-04. Si es automático o lo decide el gerente: ver PA-27. | P10, P11, P30 (PA-04, PA-27) |
| RN-30 | El gerente aprueba qué hacer con el cliente tras un cheque devuelto. Esto no está conciliado con RN-29 (que lo presenta como consecuencia automática): ver PA-27. | P12 |

### D. Notas de crédito, anulaciones, disputas y deuda perdida

| ID | Regla | Origen |
|---|---|---|
| RN-31 | Una nota de crédito (devolución o reclamo) baja el saldo de la factura a la que afecta. Si entra al MVP al menos por importación: ver PA-10. | P9, P11, P13 (PA-10) |
| RN-32 | Una nota de crédito de hasta B/. 100 la aprueba el supervisor de ventas. | P12 |
| RN-33 | Una nota de crédito de más de B/. 100 la aprueba el gerente. | P12 |
| RN-34 | Solo el gerente puede anular una factura o condonar un saldo. | P6, P10, P12 |
| RN-35 | Una factura con error de monto o cliente se anula y se emite otra. Cómo se refleja en saldos e importación: ver PA-24. | P11 (PA-24) |
| RN-36 | Si la entrega falla o el cliente rechaza el pedido, la factura queda emitida y el plazo corre igual. Quién la anula o ajusta: ver PA-22. | P11 (PA-22) |
| RN-37 | La deuda se da por perdida solo cuando el gerente lo autoriza. Estado y efecto en reportes: ver PA-23. | P11 (PA-23) |
| RN-38 | Una factura en disputa se congela hasta resolver el reclamo. Si el MVP necesita un marcador: ver PA-06. | P10, P13 (PA-06) |
| RN-39 | Una promesa de pago a más de 30 días la aprueba el gerente. | P12 |

### E. Escalamiento de cobranza y antigüedad

| ID | Regla | Origen |
|---|---|---|
| RN-40 | De 1 a 15 días de atraso: mensaje por WhatsApp del cobrador (hoy Rosa). | P9 (paso 7) |
| RN-41 | De 16 a 30 días de atraso: llamada del cobrador. Si el cliente promete pagar en una fecha, la promesa se registra. | P9 (paso 7), P27 (punto 10) |
| RN-42 | De 31 a 60 días de atraso: el vendedor visita al cliente y el gerente se entera. | P9 (paso 7) |
| RN-43 | A más de 60 días de atraso: carta formal firmada por el gerente. | P9 (paso 7) |
| RN-44 | Si pasa de 90 días y es "mucho dinero", se evalúa con un abogado. Cuánto es "mucho dinero": ver PA-29. | P9 (paso 7) |
| RN-45 | Los tramos del escalamiento deben ser parámetros configurables por empresa. Sin confirmar con Carlos. | notas-tutor (P9, P11) |
| RN-46 | La antigüedad de la deuda se clasifica en 0 a 15, 16 a 30, 31 a 60, 61 a 90 y más de 90 días. | P13 |
| RN-47 | Cada cliente tiene un estado: al día, con mora, bloqueado o en disputa. | P13 (PA-06) |

### F. Recordatorios y mensajes de cobro

| ID | Regla | Origen |
|---|---|---|
| RN-48 | Los recordatorios se envían antes y después del vencimiento (hoy no hay aviso previo). Cuántos días antes: ver PA-30. | P9, P27 (punto 9), notas-tutor (P9) |
| RN-49 | Al inicio, Rosa revisa la lista de recordatorios antes de que salgan. Cuando funcione bien, los casos normales saldrán solos y solo los raros pasarán por revisión. Qué es un caso "raro" y cuándo se pasa a envío automático: ver PA-30. | P12, P27 (punto 9) |
| RN-50 | El envío de recordatorios debe poder pausarse. Quién lo pausa: ver PA-35. | P8, P27 (punto 9) |
| RN-51 | Los recordatorios salen solo entre las 8 a.m. y las 6 p.m., nunca en domingo, en hora de Panamá. Si se envían en feriados: ver PA-30. | P18, P22, P27 (punto 9) |
| RN-52 | El cobro debe ser respetuoso: sin mensajes de madrugada ni acoso. | P24 |
| RN-53 | Hay clientes a los que no se les escribe con un mensaje frío. Quién mantiene esa lista, plantillas, límite de intentos y respuesta del cliente: ver PA-07 y PA-08. | P28 (punto 7), notas-tutor (semillas) (PA-07, PA-08) |
| RN-54 | Cada contacto debe tener consentimiento trazable para recibir mensajes. Sin confirmar con Carlos. Ver PA-15. | notas-tutor (semillas), PA-15 |
| RN-55 | No se automatiza WhatsApp de una forma que pueda causar el bloqueo del número de la empresa. Ver PA-15. | P22, P28 (punto 8) (PA-15) |
| RN-56 | Si la conexión oficial con WhatsApp se complica, el sistema arma la lista y el mensaje y Rosa los envía con un clic. Ver PA-15. | P27, notas-tutor (semillas) (PA-15) |

### G. Datos, auditoría, retención y privacidad

| ID | Regla | Origen |
|---|---|---|
| RN-57 | Queda registrado quién hizo cada cosa y cuándo (quién registró un pago, quién lo aplicó, quién cambió algo). | P6, P13, P27 (punto 11) |
| RN-58 | El registro de auditoría solo lo ve el gerente. | P23, notas-tutor (semillas) |
| RN-59 | En el día a día nadie borra nada: se anula o se inactiva y queda el rastro. | P15 |
| RN-60 | El borrado real solo lo hace un administrador, a pedido del gerente y con una razón clara (por ejemplo, un requerimiento legal). Quién es el "administrador" (no es uno de los cinco roles): ver PA-31. | P15 |
| RN-61 | Los clientes que dejan de comprar se marcan como inactivos, no se borran. | P15 |
| RN-62 | Facturas, pagos, notas de crédito y comprobantes se conservan mínimo 5 años, preferiblemente 7. Carlos no está seguro: ver L-05. | P15 |
| RN-63 | El historial de gestiones (mensajes, llamadas, promesas) se conserva unos 2 o 3 años. Si son 2 o 3 años: ver PA-32. | P15 |
| RN-64 | El registro de auditoría se conserva el mismo tiempo que los datos que audita. | P15 |
| RN-65 | Qué hacer si un cliente pide borrar sus datos personales: Carlos no sabe: ver L-03. | P15 |
| RN-66 | Si la empresa deja el servicio, recibe todos sus datos en un archivo abrible (Excel o CSV) y después se borran de los servidores. | P15 |
| RN-67 | El proveedor del sistema no ve los datos de clientes salvo que el gerente lo autorice, y ese acceso queda registrado. | P23, notas-tutor (semillas) |
| RN-68 | El sistema no guarda claves del banco ni números de tarjeta. | P23, notas-tutor (semillas) |
| RN-69 | Los datos reales de clientes (nombres, teléfonos, saldos) no se envían a servicios de IA durante el desarrollo. | P22, notas-tutor (semillas) |
| RN-70 | Los datos de cada empresa están completamente separados de los de las demás. | P19, P27 (punto 1) |
| RN-71 | Las notas internas sobre un cliente no las pueden ver los clientes ni gente de fuera. Qué roles internos las ven: ver PA-33. | P23 |
| RN-72 | Los comprobantes en foto (pueden traer cédula) tienen acceso restringido. Qué roles los abren: ver PA-33. | P23, notas-tutor (semillas) |
| RN-73 | Un cliente nunca puede ver saldos o mensajes de otro cliente. | P23 |
| RN-74 | Carlos pidió doble verificación al entrar para su usuario, porque ve todo. Carlos la ubica en segunda etapa: ver PA-12. | P25, P27 (PA-12) |

### H. Alcance, formato y migración

| ID | Regla | Origen |
|---|---|---|
| RN-75 | El sistema no reemplaza al sistema de facturación: lee de él y no escribe en él. No emite facturas, no hace contabilidad ni calcula impuestos. Cómo se lee (API o archivos): ver PA-14. | P13, P20, P22, P27 |
| RN-76 | La interfaz está en español, con montos en balboas, fechas día/mes/año y hora de Panamá. | P22 |
| RN-77 | Los valores de las reglas (días de mora, plazos, descuentos, horarios de mensajes) son parámetros configurables por empresa, no fijos en el código. | notas-tutor (P11, semillas), P19 |
| RN-78 | Al arrancar, el saldo de cada cliente y el total deben cuadrar con el sistema de facturación. La fecha de corte es a inicio de mes, no en quincena. Frecuencia de actualización de facturas: ver PA-09. Qué trae el export de facturación: ver PA-14. | P14, P21 (PA-09, PA-14) |
| RN-79 | Los clientes duplicados se resuelven antes de cargar los datos (Rosa y el supervisor). | P21, notas-tutor (semillas) |
| RN-80 | El contador externo es de solo lectura y exportación: no modifica nada. | P6 |

---

## 2. Matriz de roles y permisos

Leyenda: "Sí" y "No" están dichos en las notas (la fuente va entre paréntesis). "No" por exclusividad significa que las notas designan a otro rol como único autorizado. "ver PA-xx" remite a una pregunta abierta. En la columna cobrador, Rosa y Luis se distinguen solo donde las notas lo hacen. El "administrador" de P15 no es una de las cinco columnas (ver RN-60 y PA-31).

| ID | Acción / permiso | Gerente | Supervisor | Vendedor | Cobrador | Contador |
|---|---|---|---|---|---|---|
| M-01 | Ver saldos, plazos, límites y estado de clientes | Sí, todos (P6, P23) | ver PA-25 (P6: todos los clientes; P23: cartera de su equipo) | Solo sus propios clientes (P6, P23) | Sí, toda la cartera vencida y lo necesario para cobrar (P6, P23) | Sí, solo lectura (P6, P23) |
| M-02 | Ver tablero y reportes financieros (cartera total, vencido, proyección, antigüedad) | Sí (P6, P23) | Solo lo de ventas (P23); alcance exacto: ver PA-26 | No (P23 "los demás no") | ver PA-26 (P23 "los demás no" vs P13 reportes 3 y 4) | Sí (P23) |
| M-03 | Exportar reportes a Excel | Sí (P11, P20) | ver PA-34 | ver PA-34 | ver PA-34 | Sí (P6) |
| M-04 | Registrar gestiones de cobro (llamadas, mensajes, promesas) | ver PA-34 | ver PA-34 | ver PA-34 | Sí (P6) | No (P6) |
| M-05 | Registrar un cobro en ruta (efectivo o cheque), queda pendiente de confirmar | ver PA-34 | ver PA-34 | Sí (P6); cómo entra al MVP: ver PA-11 | ver PA-34 | No (P6) |
| M-06 | Confirmar cobros pendientes y aplicar pagos a facturas | ver PA-34 | ver PA-34 | No (P6, P12) | Solo Luis; Rosa no (P6, P12); ver PA-11 | No (P6) |
| M-07 | Ver extractos bancarios | Sí (P23) | No, por exclusividad (P23) | No, por exclusividad (P23) | Solo Luis (P23) | No, por exclusividad (P23) |
| M-08 | Anular una factura | Sí (P6) | No, por exclusividad (P12) | No, por exclusividad (P12) | No (P6) | No (P6) |
| M-09 | Condonar un saldo | Sí (P6) | No, por exclusividad (P12) | No, por exclusividad (P12) | No (P6) | No (P6) |
| M-10 | Aprobar nota de crédito de hasta B/. 100 | ver PA-34 | Sí (P12) | No, por exclusividad (P12) | No, por exclusividad (P12) | No, por exclusividad (P12) |
| M-11 | Aprobar nota de crédito de más de B/. 100 | Sí (P12) | No, por exclusividad (P12) | No, por exclusividad (P12) | No, por exclusividad (P12) | No, por exclusividad (P12) |
| M-12 | Pasar un cliente nuevo a crédito y fijar su límite | Sí (P12) | No, por exclusividad (P12) | No, por exclusividad (P12) | No, por exclusividad (P12) | No, por exclusividad (P12) |
| M-13 | Subir el límite de crédito o cambiar el plazo de un cliente | Sí (P12) | No, por exclusividad (P12) | No, por exclusividad (P12) | No, por exclusividad (P12) | No, por exclusividad (P12) |
| M-14 | Autorizar una excepción de crédito (vender a un cliente bloqueado) | Sí, con promesa de pago por escrito (P12) | No (P6) | No, por exclusividad (P30) | No, por exclusividad (P30) | No, por exclusividad (P30) |
| M-15 | Pedir una excepción de crédito | ver PA-34 | Sí (P6) | ver PA-34 | ver PA-34 | No (P6) |
| M-16 | Mantener la lista de clientes exentos de bloqueo y de mensajes automáticos | Autoriza las exenciones (P30); quién la mantiene: ver PA-07 | ver PA-07 | ver PA-07 | ver PA-07 | ver PA-07 |
| M-17 | Decidir qué hacer con un cliente tras un cheque devuelto | Sí (P12); si es automático: ver PA-27 | No, por exclusividad (P12) | No, por exclusividad (P12) | No, por exclusividad (P12) | No, por exclusividad (P12) |
| M-18 | Aprobar una promesa de pago a más de 30 días | Sí (P12) | No, por exclusividad (P12) | No, por exclusividad (P12) | No, por exclusividad (P12) | No, por exclusividad (P12) |
| M-19 | Configurar las reglas (por ejemplo, días de mora para bloquear) | Sí (P6) | No (P6) | ver PA-34 | ver PA-34 | No (P6) |
| M-20 | Ver el registro de auditoría (quién hizo qué y cuándo) | Sí (P23) | No, por exclusividad (P23) | No, por exclusividad (P23) | No, por exclusividad (P23) | No, por exclusividad (P23) |
| M-21 | Ver datos personales de clientes (teléfono, correo, cédula, RUC, dirección) | Sí (P6 "ve todo") | ver PA-25 | Solo los de su ruta (P23) | Sí (P23) | ver PA-34 |
| M-22 | Abrir comprobantes en foto | ver PA-33 | ver PA-33 | ver PA-33 | ver PA-33 | ver PA-33 |
| M-23 | Revisar y aprobar la lista de recordatorios antes del envío | ver PA-34 | ver PA-34 | ver PA-34 | Rosa sí (P12); Luis: ver PA-34 | ver PA-34 |
| M-24 | Autorizar el acceso del proveedor del sistema a datos de clientes | Sí (P23) | No, por exclusividad (P23) | No, por exclusividad (P23) | No, por exclusividad (P23) | No, por exclusividad (P23) |
| M-25 | Borrado real de datos | No lo ejecuta; lo solicita a un administrador (P15) | ver PA-31 | No (P15) | No (P15) | ver PA-31 |

# Requisitos: reglas de negocio y matriz de roles (borrador, paso 1)

Fuente: `docs/03-notas-entrevista.md` (Carlos Mendoza) y, desde 2026-12-10, `docs/05-respuestas-validacion-carlos.md`. Las notas del tutor (`docs/notas-tutor.md`) se citan como "notas-tutor" y no son palabras del cliente: lo que sale solo de ellas queda marcado como "sin confirmar con Carlos".

Convenciones:
- Origen "P10" = respuesta del cliente a la pregunta 10 de las notas de entrevista.
- Origen "validación PA-xx" = respuesta de Carlos a esa pregunta abierta, en `docs/05-respuestas-validacion-carlos.md`. La pregunta ya está en "Resueltas" de `docs/preguntas-abiertas.md`. "validación PA-xx (2.ª ronda)" y "(3.ª ronda)" = respuesta de Carlos en la segunda o en la tercera ronda de `docs/05-respuestas-validacion-carlos.md`.
- Origen "validación 4.ª ronda" = respuesta de Carlos en la cuarta ronda de `docs/05-respuestas-validacion-carlos.md`, a casos límite que dejó la tercera (no tienen PA propia).
- Origen "validación 5.ª ronda" = respuesta de Carlos en la quinta ronda de `docs/05-respuestas-validacion-carlos.md`, a dos casos que dejó la cuarta: SLA fuera de horario y sábados (no tienen PA propia).
- Origen "validación PA-55 (6.ª ronda)" = respuesta de Carlos en la sexta ronda. PA-55 no está en "Resueltas": quedó respondida, pendiente de criterio legal (L-02).
- Origen "indicación de Emanuel (fecha)" = instrucción de Emanuel que Carlos todavía no confirmó.
- Origen "decisión NNNN" = decisión de Emanuel registrada en `docs/decisiones/`.
- "ver PA-xx" = el dato falta o es ambiguo y está registrado como pregunta abierta en `docs/preguntas-abiertas.md`. No se decide aquí.
- "ver L-xx" = duda legal registrada en `docs/investigacion-legal.md`. No se decide aquí.

Este documento aún no incluye requisitos funcionales, no funcionales ni historias de usuario.

---

## 1. Reglas de negocio (RN)

### A. Crédito y plazos

| ID | Regla | Origen |
|---|---|---|
| RN-01 | Un cliente nuevo compra de contado. Después de exactamente 3 compras de contado pagadas puede pasar a crédito con un límite bajo de B/. 500. | P10, validación PA-28 |
| RN-02 | El plazo es de 15 días para la mayoría de los clientes. El plazo de 30 días es solo para clientes con buen historial, que es: más de 1 año sin atrasos de más de 15 días. | P10, validación PA-28 |
| RN-03 | Cada cliente tiene un límite de crédito. Hoy se maneja por costumbre, más o menos el equivalente a dos meses de compras del cliente, y no está en el sistema. El sistema calcula "dos meses de compras" y lo muestra como sugerencia; el gerente aprueba el límite (RN-04, RN-05). | P10, P13, P14, validación PA-28 |
| RN-04 | Solo el gerente aprueba pasar a un cliente nuevo a crédito y fijar su límite. | P10, P12 |
| RN-05 | Solo el gerente aprueba subir el límite de crédito o cambiar el plazo de un cliente. | P12 |
| RN-06 | El plazo corre desde la fecha de entrega firmada. Si no hay fecha de entrega cargada, se usa la fecha de la factura. | P10, validación PA-01 |
| RN-07 | Corrimiento por día no hábil. Días hábiles: ver RN-99. Un vencimiento que cae en día hábil se cobra ese día. Si el vencimiento cae en un día no hábil según RN-99, se corre una sola vez, al siguiente día hábil, y se cobra ese día. Si un recordatorio (RN-48) cae en un día no hábil según RN-99, se corre al siguiente día hábil, siempre que queden al menos 3 días desde el último mensaje que realmente salió al cliente; si no, se omite. Los 3 días se cuentan desde el mensaje que realmente salió, no desde la fecha original (RN-82). Feriados: ver RN-89. Esta regla absorbe a RN-98. | P10, validación PA-17, validación PA-42 (3.ª ronda), validación 4.ª ronda, validación 5.ª ronda (sábado hábil), indicación de Emanuel (2026-12-10) (redacción: día no hábil según RN-99) |
| RN-08 | El plazo se asigna por cliente (15, 30, 45 o 60 días) y entra al MVP. Los clientes grandes (cadenas) tienen términos negociados de 45 o 60 días. En diciembre el gerente cambia a mano el plazo de los clientes buenos. | P10, P27, validación PA-05 |
| RN-09 | A algunos clientes grandes se les da 2% de descuento por pronto pago si pagan dentro de los primeros 8 días. El pronto pago y los términos de cadena quedan para después del MVP. | P10, P27, validación PA-05 |
| RN-10 | Los recargos por mora existen "de palabra" pero nunca se cobran. El sistema podrá calcular y mostrar el recargo solo al gerente, y nunca lo cobra por sí solo. Esta función sale del MVP y queda apagada. El porcentaje y la base de cálculo son parámetros sin valores definidos todavía; Carlos avisará cuando decida cobrarlo. | P10, validación PA-02, validación PA-37 (2.ª ronda) |
| RN-89 | El gerente puede agregar fechas propias al calendario de feriados, además de los feriados nacionales. Estas fechas se tratan como feriado para el vencimiento de RN-07. | validación PA-17 |
| RN-99 | Los días hábiles son de lunes a sábado; domingo y feriados (RN-89) no son hábiles. La lista de días hábiles es configurable por empresa y solo el gerente la cambia (M-19). El valor inicial es lunes a sábado. | validación 5.ª ronda (lunes a sábado), indicación de Emanuel (2026-12-10) (lista configurable por empresa) |

### B. Bloqueo de ventas y excepciones

| ID | Regla | Origen |
|---|---|---|
| RN-11 | Con más de 30 días de atraso no se vende al cliente. Hoy es una regla verbal que no se hace cumplir. | P2 (seguimiento 3), P10 |
| RN-12 | Los días de mora que bloquean las ventas son configurables, no fijos. | P6, P27 (punto 8), notas-tutor (P11) |
| RN-13 | Solo el gerente puede autorizar un pedido a un cliente bloqueado, y lo hace con una promesa de pago por escrito. | P10, P12, P30 |
| RN-14 | Las excepciones de bloqueo autorizadas quedan registradas. | P30, P13 (reporte 5) |
| RN-15 | Unos 20 clientes antiguos no se bloquean sin llamarlos primero. Solo el gerente autoriza esa exención y es el único que mantiene la lista de exentos, con motivo y fecha. | P30, notas-tutor (P30), validación PA-07 |
| RN-16 | Antes de despachar se valida que el cliente no esté bloqueado y que el pedido no pase de su límite de crédito. | P12 |
| RN-17 | Quien pide una excepción no puede ser quien la aprueba. El supervisor de ventas puede pedirla pero no aprobarla. | P6, P12 |

### C. Pagos

| ID | Regla | Origen |
|---|---|---|
| RN-18 | Los medios de pago son transferencia, Yappy, cheque y efectivo. | P9, P13 |
| RN-19 | Un pago se aplica primero a la factura más antigua, salvo que el cliente indique otra. | P10 |
| RN-20 | Se aceptan abonos (pagos parciales). | P10, P27 (punto 3) |
| RN-21 | Un pago puede aplicarse a una o varias facturas. | P27 (punto 3), P2 (seguimiento 1) |
| RN-22 | Al registrar un pago debe traer el comprobante. Si el monto es mayor al saldo o el pago está duplicado, el excedente queda como saldo a favor (RN-28); la versión anterior de esta regla no permitía montos mayores al saldo. En el cobro en ruta sin foto, el comprobante es el recibo de papel numerado (RN-24). | P12, validación PA-21, validación PA-36 (2.ª ronda) |
| RN-23 | Un pago tiene al menos los estados "pendiente de confirmar", "aplicado" y "sin identificar". El tutor propone además "registrado" (sin confirmar con Carlos). | P27 (punto 3), notas-tutor (semillas), validación PA-03 |
| RN-24 | Un cobro recibido por un vendedor en ruta (efectivo o cheque) lo registra el vendedor en un formulario simple, sin foto, y queda "pendiente de confirmar" hasta que Luis lo confirme al verlo en el banco o en el depósito. Hasta entonces no cuenta como pagado. El formulario lleva el número del recibo de papel numerado, el medio de pago y el monto, y si es cheque, el banco y el número del cheque. El recibo de papel vuelve a la oficina con el depósito y Luis confirma comparando ambos. La foto del comprobante queda para después del MVP. | P6, P12, validación PA-11, validación PA-36 (2.ª ronda) |
| RN-25 | Solo Luis aplica los pagos a las facturas, con el gerente de respaldo. Quien gestiona el cobro (Rosa) no da por pagada una factura. | P6, validación PA-34 |
| RN-26 | Un pago aplicado puede revertirse con motivo escrito y con rastro en la auditoría. Lo revierte Luis; el gerente recibe el aviso y también puede revertirlo. Para cheque devuelto, ver RN-29. | notas-tutor (P30), validación PA-04, validación 8.ª ronda, tercer cierre |
| RN-27 | Un pago que no se puede identificar se guarda con el estado "sin identificar". No cambia el estado de ningún cliente. Luis lo ve en una lista y lo resuelve. Si pasa de 5 días, el sistema avisa automáticamente a Luis y al gerente a la vez, en el tablero del gerente y por correo. Anotación: confirmar con Luis (todavía no fue entrevistado). | P11, validación PA-03, validación PA-38 (2.ª ronda), indicación de Emanuel (2026-12-10) |
| RN-28 | Un pago de más o duplicado se deja como saldo a favor. El saldo a favor entra al MVP y se ve en pantalla. Luis lo aplica a mano y el sistema le sugiere la factura. | P11, validación PA-21 |
| RN-91 | En la etapa 2 los pagos bancarios se incorporan subiendo el extracto bancario. No hay conexión por API con el banco. Solo Luis y el gerente suben el extracto y ven la información del banco (M-41, M-07). | decisión 0004, P23 (quién ve la información del banco), validación 4.ª ronda (quién sube el extracto) |
| RN-29 | Si un cheque rebota, Luis lo registra. El sistema reabre la factura y propone el cargo por cheque devuelto, de B/. 25 (configurable), y el paso del cliente a pagar de contado. El gerente confirma. | P10, P11, P30, validación PA-04, validación PA-27 |
| RN-30 | El gerente confirma qué hacer con el cliente tras un cheque devuelto (cargo y paso a contado). El sistema propone, no lo aplica solo. | P12, validación PA-27 |

### D. Notas de crédito, anulaciones, disputas y deuda perdida

| ID | Regla | Origen |
|---|---|---|
| RN-31 | Una nota de crédito (devolución o reclamo) baja el saldo de la factura a la que afecta. Las notas de crédito entran al MVP por importación, para que los saldos cuadren. | P9, P11, P13, validación PA-10 |
| RN-32 | Una nota de crédito de hasta B/. 100 la aprueba el supervisor de ventas o el gerente. La aprobación por monto queda para después del MVP. | P12, validación PA-10, validación PA-34 |
| RN-33 | Una nota de crédito de más de B/. 100 la aprueba el gerente. La aprobación por monto queda para después del MVP. | P12, validación PA-10 |
| RN-34 | Solo el gerente puede anular una factura o condonar un saldo. | P6, P10, P12 |
| RN-35 | Una factura con error de monto o cliente se anula y se emite otra. Si el reporte de facturación trae la factura como anulada, el sistema la marca con saldo cero y deja el historial. Si el reporte no trae el estado, el gerente la marca a mano (M-40). Si el reporte del proveedor incluye las anuladas: ver PA-24. | P11, validación PA-24 (3.ª ronda) |
| RN-36 | Si la entrega falla o el cliente rechaza el pedido, la factura queda emitida y el plazo corre igual. El supervisor pide la anulación y solo el gerente anula. Mientras tanto la factura queda "en revisión" (RN-85). | P11, validación PA-22 |
| RN-37 | La deuda se da por perdida solo cuando el gerente lo autoriza, con motivo. La factura pasa al estado "incobrable", sale de la cartera vencida normal y no se borra. El reporte aparte se define en RN-86. | P11, P24, validación PA-23 |
| RN-38 | Una factura puede marcarse "en disputa" en el MVP, con motivo y registro de quién la marcó. La marcan Rosa, Luis o el supervisor, la resuelve el gerente y el supervisor la sigue. Una factura en disputa congela los recordatorios y el bloqueo para esa factura hasta resolver el reclamo. | P10, P13, validación PA-06, validación 8.ª ronda, tercer cierre (quién resuelve) y cuarto cierre (quién marca) |
| RN-39 | Una promesa de pago a más de 30 días la aprueba el gerente. | P12 |
| RN-85 | Una factura con anulación pedida por el supervisor queda en estado "en revisión" hasta que el gerente decida. Mientras tanto se congela igual que una factura en disputa (RN-38). | validación PA-22 |
| RN-86 | Las facturas "incobrables" van a un reporte aparte, pensado para auditoría y para el contador. | validación PA-23 |

### E. Escalamiento de cobranza y antigüedad

| ID | Regla | Origen |
|---|---|---|
| RN-40 | De 1 a 15 días de atraso: mensajes por WhatsApp del cobrador (hoy Rosa), en las fechas de RN-48 (3, 7 y 15 días después del vencimiento). Nunca más de un mensaje cada 3 días (RN-82). | P9 (paso 7), validación PA-30, validación PA-39 (2.ª ronda) |
| RN-41 | De 16 a 30 días de atraso: llamada del cobrador. Si el cliente promete pagar en una fecha, la promesa se registra. Las llamadas las decide Rosa y no cuentan para el límite de mensajes de RN-82. | P9 (paso 7), P27 (punto 10), validación 4.ª ronda |
| RN-42 | De 31 a 60 días de atraso: el vendedor visita al cliente y el gerente se entera. | P9 (paso 7) |
| RN-43 | A más de 60 días de atraso: carta formal firmada por el gerente. | P9 (paso 7) |
| RN-44 | Una deuda de más de 90 días y de más de B/. 2,000 pasa a revisión de abogado. El monto es configurable. | P9 (paso 7), validación PA-29 |
| RN-45 | Los tramos del escalamiento deben ser parámetros configurables por empresa. Sin confirmar con Carlos. | notas-tutor (P9, P11) |
| RN-46 | La antigüedad de la deuda se clasifica en 0 a 15, 16 a 30, 31 a 60, 61 a 90 y más de 90 días. | P13 |
| RN-47 | Cada cliente tiene un estado: al día, con mora, bloqueado o en disputa. | P13, validación PA-06 |

### F. Recordatorios y mensajes de cobro

| ID | Regla | Origen |
|---|---|---|
| RN-48 | Los recordatorios se envían antes y después del vencimiento (hoy no hay aviso previo): 3 días antes del vencimiento, el día del vencimiento y 3, 7 y 15 días después. Todos quedan separados por 3 días o más, así que respetan el límite de RN-82. Las fechas son configurables. Si una fecha cae en un día no hábil según RN-99, ver RN-07. | P9, P27 (punto 9), notas-tutor (P9), validación PA-30, validación PA-39 (2.ª ronda) |
| RN-49 | Al inicio, Rosa revisa la lista de recordatorios antes de que salgan, y Luis si ella no está. Los casos "raros" siguen pasando por revisión: exentos, disputas, saldos de más de B/. 2,000 y clientes con promesa vigente. Cuando pase un mes sin ningún mensaje equivocado (RN-95 a RN-97), el resto podrá pasar a envío automático. El paso es un interruptor que solo el gerente cambia (M-36). El interruptor no existe en el MVP: hasta que haya envío oficial (API oficial), el envío es solo semiautomático y lo hace Rosa (RN-56, decisión 0002). | P12, P27 (punto 9), validación PA-30, validación PA-34, validación PA-40 (2.ª ronda), validación PA-41 (3.ª ronda), decisión 0002 (actualizada 2026-12-10) |
| RN-50 | El envío de recordatorios debe poder pausarse. Lo pausan Rosa, Luis o el gerente. | P8, P27 (punto 9), validación PA-35 |
| RN-51 | Los recordatorios salen de 8 a.m. a 6 p.m. en días hábiles según RN-99, en hora de Panamá. Nunca en un día no hábil según RN-99. Qué pasa con un recordatorio que cae en un día no hábil según RN-99: RN-07. | P18, P22, P27 (punto 9), validación PA-30, validación PA-42 (3.ª ronda), validación 5.ª ronda (sábados), indicación de Emanuel (2026-12-10) (días hábiles configurables), indicación de Emanuel (2026-12-10) (redacción: día no hábil según RN-99) |
| RN-52 | El cobro debe ser respetuoso: sin mensajes de madrugada ni acoso. | P24 |
| RN-53 | A los clientes exentos (unos 20 clientes antiguos y las cadenas, lista en RN-15) no se les envía mensaje automático: los llama Rosa. | P28 (punto 7), notas-tutor (semillas), validación PA-07, validación PA-08 |
| RN-54 | Cada contacto debe tener consentimiento trazable para recibir mensajes. Los recordatorios solo van a contactos con consentimiento registrado; a los demás los llama Rosa. Hoy no hay constancia de consentimiento: nunca se pidió por escrito. Qué forma de consentimiento es válida: ver L-02. | notas-tutor (semillas), validación PA-55 (6.ª ronda) |
| RN-55 | No se automatiza WhatsApp de una forma que pueda causar el bloqueo del número de la empresa. Reglas de la plataforma oficial: ver L-08. | P22, P28 (punto 8), decisión 0002 |
| RN-56 | En el MVP el envío por WhatsApp es semiautomático: el sistema arma la lista y el mensaje y Rosa los envía con un clic. La API oficial (WhatsApp Business Platform) se investiga después. | P27, notas-tutor (semillas), decisión 0002 |
| RN-81 | Los mensajes de cobro tratan al cliente de "usted", con tono respetuoso. | validación PA-08 |
| RN-82 | Máximo un mensaje cada 3 días por cliente. Este límite prevalece sobre cualquier otra regla de envío; el calendario de RN-48 ya lo respeta y un envío corrido por RN-07 también debe respetarlo. Los 3 días se cuentan desde el mensaje que realmente salió, no desde la fecha original. El límite es solo para mensajes: las llamadas y las visitas no cuentan, y las decide Rosa. | validación PA-08, validación PA-39 (2.ª ronda), validación PA-42 (3.ª ronda), validación 4.ª ronda |
| RN-83 | Si el cliente responde un mensaje, los envíos a ese cliente se pausan y Rosa lo atiende. | validación PA-08 |
| RN-84 | Rosa redacta los textos de los mensajes y el gerente los aprueba. | validación PA-08 |
| RN-95 | Un mensaje de cobro equivocado lo pueden reportar Rosa, Luis, el supervisor o el vendedor al que le reclaman. Reportarlo no es lo mismo que registrarlo (RN-96). | P8, P11, validación PA-41 (3.ª ronda) |
| RN-96 | Un mensaje equivocado lo registran Rosa o Luis, con motivo. La lista inicial de motivos es: cliente equivocado, ya pagado y monto mal; más "otro", con texto libre. El registro queda en el historial del cliente. | validación PA-41 (3.ª ronda), validación 4.ª ronda |
| RN-97 | El gerente ve el conteo mensual de mensajes equivocados. | validación PA-41 (3.ª ronda) |
| RN-98 | RN-98: fusionada en RN-07 (2026-12-10) | validación PA-42 (3.ª ronda); orígenes combinados en RN-07 |

### G. Datos, auditoría, retención y privacidad

| ID | Regla | Origen |
|---|---|---|
| RN-57 | Queda registrado quién hizo cada cosa y cuándo (quién registró un pago, quién lo aplicó, quién cambió algo). | P6, P13, P27 (punto 11) |
| RN-58 | El registro de auditoría solo lo ve el gerente. | P23, notas-tutor (semillas) |
| RN-59 | En el día a día nadie borra nada: se anula o se inactiva y queda el rastro. Única excepción, solo para la cédula: el gerente o Luis pueden quitarla o cambiarla, y la auditoría registra que se quitó o cambió, sin el número. | P15, decisión 0008 (excepción de la cédula) |
| RN-60 | El borrado real lo ejecuta el administrador, que es un rol del proveedor del sistema (hoy Emanuel y, después, quien lo reemplace en soporte técnico) y no uno de los cinco roles de Carlos. Solo borra con una solicitud escrita del gerente y con una razón clara (por ejemplo, un requerimiento legal), y queda registro en la auditoría. Ninguna persona de la distribuidora lo ejecuta. | P15, validación PA-31, decisión 0007 |
| RN-61 | Los clientes que dejan de comprar se marcan como inactivos, no se borran. Solo el gerente los marca, a propuesta de Luis o Rosa. | P15, validación 8.ª ronda, tercer cierre |
| RN-62 | Facturas, pagos, notas de crédito y comprobantes se conservan mínimo 5 años, preferiblemente 7. Carlos no está seguro: ver L-05. | P15 |
| RN-63 | El historial de gestiones (mensajes, llamadas, promesas) se conserva 3 años, sujeto a lo que diga el abogado. Ver PA-32. | P15, validación PA-32 |
| RN-64 | El registro de auditoría se conserva el mismo tiempo que los datos que audita. | P15 |
| RN-65 | Qué hacer si un cliente pide borrar sus datos personales: Carlos no sabe: ver L-03. | P15 |
| RN-66 | Si la empresa deja el servicio, recibe todos sus datos en un archivo abrible (Excel o CSV) y después se borran de los servidores. | P15 |
| RN-67 | El proveedor del sistema no ve los datos de clientes salvo que el gerente lo autorice, y ese acceso queda registrado. El borrado que ejecuta el administrador del proveedor (RN-60) es un acceso autorizado por escrito por el gerente y registrado. | P23, notas-tutor (semillas), decisión 0007 |
| RN-68 | El sistema no guarda claves del banco ni números de tarjeta. | P23, notas-tutor (semillas) |
| RN-69 | Los datos reales de clientes (nombres, teléfonos, saldos) no se envían a servicios de IA durante el desarrollo. | P22, notas-tutor (semillas) |
| RN-70 | Los datos de cada empresa están completamente separados de los de las demás. | P19, P27 (punto 1) |
| RN-71 | Las notas internas sobre un cliente las ven y las escriben el gerente, el supervisor y los cobradores. El vendedor no las ve, ni los clientes ni gente de fuera. | P23, validación PA-33, validación 8.ª ronda, tercer cierre (quién escribe) |
| RN-72 | Los comprobantes en foto (pueden traer cédula) tienen acceso restringido: los abren Luis, el gerente y quien lo subió. | P23, notas-tutor (semillas), validación PA-33 |
| RN-73 | Un cliente nunca puede ver saldos o mensajes de otro cliente. | P23 |
| RN-100 | Cada usuario es de una sola persona: no hay cuentas compartidas. Rosa y Luis tienen cada uno su usuario y su rol, aunque ambos son cobradores. | decisión 0008 (resuelve PA-53) |
| RN-74 | El usuario del gerente entra con doble verificación desde el MVP, porque ve todo. | P25, P27, validación PA-12 |
| RN-87 | El sistema envía dos copias al día de la cartera, protegidas con contraseña y solo al correo del gerente: una al mediodía, tras la importación de la 1 p. m., y otra en la noche. No se envían como Excel suelto. | validación PA-13, 7.ª ronda, cierre |
| RN-94 | (candidata a RNF) Carlos debe poder saber dónde están alojados sus datos. La región del servidor está pendiente: ver PA-16. La base de datos es PostgreSQL. | validación PA-16, decisión 0003 (PA-16) |

### H. Alcance, formato y migración

| ID | Regla | Origen |
|---|---|---|
| RN-75 | El sistema no reemplaza al sistema de facturación: lee de él y no escribe en él. No emite facturas, no hace contabilidad ni calcula impuestos. Se lee mediante la plantilla de importación propia (RN-90). | P13, P20, P22, P27, decisión 0001 |
| RN-76 | La interfaz está en español, con montos en balboas, fechas día/mes/año y hora de Panamá. | P22 |
| RN-77 | Los valores de las reglas (días de mora, plazos, descuentos, horarios de mensajes, días hábiles según RN-99) son parámetros configurables por empresa, no fijos en el código. | notas-tutor (P11, semillas), P19, indicación de Emanuel (2026-12-10) (días hábiles) |
| RN-78 | Al arrancar, el saldo de cada cliente y el total deben cuadrar con el sistema de facturación. La fecha de corte es a inicio de mes, no en quincena. En el MVP las facturas se actualizan importando archivos 2 veces al día (8 a.m. y 1 p.m.). Los archivos siguen la plantilla propia (RN-90). | P14, P21, validación PA-09, decisión 0001 |
| RN-79 | Los clientes duplicados se resuelven antes de cargar los datos (Rosa y el supervisor). | P21, notas-tutor (semillas) |
| RN-80 | El contador externo es de solo lectura y exportación: no modifica nada. | P6 |
| RN-88 | Cuando haya conexión directa con facturación, las facturas nuevas deben aparecer en 15 a 30 minutos. | P18, validación PA-09 |
| RN-90 | La importación usa una plantilla propia del sistema, en Excel o CSV. No depende de la API ni del export del proveedor de facturación. | decisión 0001 |
| RN-101 | Al reimportar, lo corregido a mano, también por el gerente, manda sobre el Excel en teléfono, WhatsApp, correo y los demás datos de la ficha que traiga el Excel, como la dirección. El nombre y el RUC los manda la factura, salvo que se hayan corregido a mano: la corrección no se pisa y, si el Excel trae otro valor, el sistema avisa al gerente. El error de la factura se corrige en la facturación. Una casilla vacía conserva lo que había. | validación 8.ª ronda, tercer cierre (frase literal) y cuarto cierre (corrección de nombre y RUC, casilla vacía) y quinto cierre (demás datos); Emanuel, 2026-12-24 (también lo que corrige el gerente) |
| RN-92 | (candidata a RNF) Si el sistema se cae en horario normal, la caída dura como máximo 4 horas; en quincena, como máximo 1 hora. La respuesta del proveedor ocurre dentro de esos mismos plazos. Con aviso el mismo día; durante el piloto, el aviso a Carlos es inmediato y hay un teléfono de contacto. Carlos pidió que quede por escrito. "Horario normal" es en días hábiles según RN-99, de 7 a.m. a 7 p.m. "Quincena" es del 14 al 16 y del 29 al 1. "Respuesta" es que alguien conteste a Carlos y empiece a trabajar. Los máximos de 4 horas y de 1 hora valen solo dentro del horario normal. No hay guardia nocturna: si el sistema se cae fuera del horario normal o en un día no hábil según RN-99, la meta es que esté funcionando antes de las 7 a.m. del siguiente día de operación, con aviso a Carlos el mismo día. "Siguiente día de operación" es el próximo día hábil según RN-99, hasta las 7 a.m. Durante el piloto, en quincena, la meta es responder en 1 hora y, si no se logra, en 4 horas. Qué duración máxima rige en quincena durante el piloto está por definir (PA-68). El suplente que atienda las caídas es condición del contrato definitivo. | validación PA-19, validación 4.ª ronda, validación 5.ª ronda, validación PA-58 (7.ª ronda), 7.ª ronda, cierre, indicación de Emanuel (2026-12-10), indicación de Emanuel (2026-12-10) (redacción: RN-99) |
| RN-93 | (candidata a RNF o contrato) Si Emanuel no sigue con el proyecto, Carlos puede acceder al código o a una copia. | validación PA-20, decisión 0005 |

---

## 2. Matriz de roles y permisos

Leyenda: "Sí" y "No" están dichos en las notas o en la validación de Carlos (la fuente va entre paréntesis). "No, por exclusividad" significa que Carlos o las notas designan a otro rol como único autorizado. "No, no nombrado" significa que Carlos enumeró quién sí puede y no incluyó a ese rol; queda sin permiso hasta que Carlos diga otra cosa. Este criterio está respaldado por la decisión 0006 (`docs/decisiones/0006-permisos-denegar-por-defecto.md`). "ver PA-xx" remite a una pregunta abierta. Una celda con "indicación de Emanuel" es una instrucción que Carlos todavía no confirmó. Rosa y Luis tienen roles y usuarios separados (RN-100; los nombres de los dos roles están por definir, PA-75). La columna cobrador reúne ambos: sus permisos se distinguen solo donde las notas o la validación lo hacen, y lo que no distingue vale para los dos. El borrado real (P15) lo ejecuta el administrador, un rol del proveedor del sistema que no es una de las cinco columnas (ver RN-60 y la decisión 0007).

| ID | Acción / permiso | Gerente | Supervisor | Vendedor | Cobrador | Contador |
|---|---|---|---|---|---|---|
| M-01 | Ver saldos, plazos, límites y estado de clientes | Sí, todos (P6, P23) | Sí, los clientes de los vendedores a su cargo, que hoy son todos. Si hay otro supervisor, cada uno ve solo los de sus vendedores (P6, P23, validación PA-25, 3.ª ronda) | Solo sus propios clientes (P6, P23) | Sí, toda la cartera vencida y lo necesario para cobrar (P6, P23) | Sí, solo lectura (P6, P23) |
| M-02 | Ver tablero y reportes financieros (cartera total, vencido, proyección, antigüedad) | Sí (P6, P23) | Solo lo de ventas: vencidos por vendedor, bloqueados y cartera de su equipo. No ve el tablero financiero ni la proyección (P23, validación PA-26) | No (P23 "los demás no") | Solo vencidos y pagos pendientes de confirmar; no ve los totales de la empresa (validación PA-26) | Sí (P23) |
| M-03 | Exportar reportes a Excel | Sí (P11, P20) | Sí (validación PA-34) | No (validación PA-34) | Sí (validación PA-34) | Sí (P6) |
| M-04 | Registrar gestiones de cobro (llamadas, mensajes, promesas) | Sí (validación PA-34) | Sí (validación PA-34) | Sí, de sus clientes (validación PA-34) | Sí (P6, validación PA-34) | No (P6) |
| M-05 | Registrar un cobro en ruta (efectivo o cheque), queda pendiente de confirmar | Sí (validación PA-34) | No, no nombrado (validación PA-34) | Sí, en formulario simple sin foto (P6, validación PA-11) | Sí, Rosa y Luis (validación PA-34) | No (P6) |
| M-06 | Confirmar cobros pendientes y aplicar pagos a facturas | Sí, de respaldo de Luis (validación PA-34) | No, no nombrado (validación PA-34) | No (P6, P12) | Solo Luis; Rosa no (P6, P12, validación PA-11) | No (P6) |
| M-07 | Ver información del banco (extractos bancarios y sus movimientos) | Sí (P23) | No, por exclusividad (P23) | No, por exclusividad (P23) | Luis: Sí. Rosa: No (P23) | No, por exclusividad (P23) |
| M-08 | Anular una factura | Sí (P6, validación PA-22) | No anula; puede pedir la anulación (M-31) (P12, validación PA-22) | No, por exclusividad (P12) | No (P6) | No (P6) |
| M-09 | Condonar un saldo | Sí (P6) | No, por exclusividad (P12) | No, por exclusividad (P12) | No (P6) | No (P6) |
| M-10 | Aprobar nota de crédito de hasta B/. 100 | Sí (validación PA-34); aprobación por monto después del MVP (validación PA-10) | Sí (P12); aprobación por monto después del MVP (validación PA-10) | No, por exclusividad (P12) | No, por exclusividad (P12) | No, por exclusividad (P12) |
| M-11 | Aprobar nota de crédito de más de B/. 100 | Sí (P12); aprobación por monto después del MVP (validación PA-10) | No, por exclusividad (P12) | No, por exclusividad (P12) | No, por exclusividad (P12) | No, por exclusividad (P12) |
| M-12 | Pasar un cliente nuevo a crédito y fijar su límite | Sí (P12) | No, por exclusividad (P12) | No, por exclusividad (P12) | No, por exclusividad (P12) | No, por exclusividad (P12) |
| M-13 | Subir el límite de crédito o cambiar el plazo de un cliente | Sí (P12) | No, por exclusividad (P12) | No, por exclusividad (P12) | No, por exclusividad (P12) | No, por exclusividad (P12) |
| M-14 | Autorizar una excepción de crédito (vender a un cliente bloqueado) | Sí, con promesa de pago por escrito (P12) | No (P6) | No, por exclusividad (P30) | No, por exclusividad (P30) | No, por exclusividad (P30) |
| M-15 | Pedir una excepción de crédito | No, no nombrado (la autoriza, M-14) (validación PA-34) | Sí, la pide al gerente a solicitud del vendedor (P6, validación PA-34) | Sí, la pide al supervisor (validación PA-34) | No, no nombrado (validación PA-34) | No (P6) |
| M-16 | Mantener la lista de clientes exentos de bloqueo y de mensajes automáticos | Sí, solo él, con motivo y fecha (P30, validación PA-07) | No, por exclusividad (validación PA-07) | No, por exclusividad (validación PA-07) | No, por exclusividad (validación PA-07) | No, por exclusividad (validación PA-07) |
| M-17 | Decidir qué hacer con un cliente tras un cheque devuelto | Sí, confirma lo que propone el sistema (cargo y paso a contado) (P12, validación PA-27) | No, por exclusividad (P12) | No, por exclusividad (P12) | No, por exclusividad (P12) | No, por exclusividad (P12) |
| M-18 | Aprobar una promesa de pago a más de 30 días | Sí (P12) | No, por exclusividad (P12) | No, por exclusividad (P12) | No, por exclusividad (P12) | No, por exclusividad (P12) |
| M-19 | Configurar las reglas (por ejemplo, días de mora para bloquear, lista de días hábiles según RN-99) | Sí, solo él (P6, validación PA-34; días hábiles: indicación de Emanuel, 2026-12-10) | No (P6) | No, por exclusividad (validación PA-34) | No, por exclusividad (validación PA-34) | No (P6) |
| M-20 | Ver el registro de auditoría (quién hizo qué y cuándo) | Sí (P23) | No, por exclusividad (P23) | No, por exclusividad (P23) | No, por exclusividad (P23) | No, por exclusividad (P23) |
| M-21 | Ver datos personales de clientes (teléfono, correo, persona de contacto, cédula, RUC, dirección). La cédula la ven solo el gerente y Luis, enmascarada, con opción de verla completa y registro de cada consulta (decisión 0008). Si el RUC de una persona natural contiene o coincide con su cédula, se trata igual: ver PA-69. Quién la escribe: M-43 | Sí (P6 "ve todo"); cédula: sí (validación 8.ª ronda) | Sí, teléfono, correo, persona de contacto y dirección de los clientes de los vendedores a su cargo; sin cédulas. RUC: no nombrado (validación PA-25, ronda 1 y 3.ª ronda). La dirección, porque la edita (M-51, validación 8.ª ronda, cuarto cierre; aprobado por Emanuel, 2026-12-24) | Solo los de su ruta (P23), sin cédula (validación 8.ª ronda) | Sí (P23). Cédula: Luis, sí; Rosa, no (validación 8.ª ronda) | No (validación PA-34) |
| M-22 | Abrir comprobantes en foto | Sí (validación PA-33) | Solo los que subió él (validación PA-33) | Solo los que subió él (validación PA-33) | Solo Luis, y los que haya subido el cobrador (validación PA-33) | No, por exclusividad (RN-80, validación PA-33) |
| M-23 | Revisar y aprobar la lista de recordatorios antes del envío | No, no nombrado (validación PA-34) | No, no nombrado (validación PA-34) | No, no nombrado (validación PA-34) | Rosa sí (P12); Luis solo si Rosa no está (validación PA-34) | No, no nombrado (validación PA-34) |
| M-24 | Autorizar el acceso del proveedor del sistema a datos de clientes | Sí (P23) | No, por exclusividad (P23) | No, por exclusividad (P23) | No, por exclusividad (P23) | No, por exclusividad (P23) |
| M-25 | Borrado real de datos | No lo ejecuta; lo pide por escrito al administrador del proveedor, que lo ejecuta y lo registra en la auditoría (P15, validación PA-31, decisión 0007) | No (ninguna persona de la distribuidora lo ejecuta, validación PA-31) | No (P15) | No (P15) | No (ninguna persona de la distribuidora lo ejecuta, validación PA-31) |
| M-26 | Ver notas internas de un cliente | Sí (validación PA-33) | Sí (validación PA-33) | No (validación PA-33) | Sí (validación PA-33) | No, no nombrado (validación PA-33) |
| M-27 | Pausar el envío de recordatorios | Sí (validación PA-35) | No, no nombrado (validación PA-35) | No, no nombrado (validación PA-35) | Sí, Rosa y Luis (validación PA-35) | No, no nombrado (validación PA-35) |
| M-28 | Gestionar usuarios y roles, incluido cerrar las sesiones de un usuario de su empresa sin desactivarlo (decisión 0008) | Sí, solo él (validación PA-35; cierre de sesiones: decisión 0008) | No, por exclusividad (validación PA-35) | No, por exclusividad (validación PA-35) | No, por exclusividad (validación PA-35) | No, por exclusividad (validación PA-35) |
| M-29 | Importar clientes y facturas desde la plantilla Excel o CSV (decisión 0001). La plantilla no lleva cédula (decisión 0008) | Sí (validación PA-35) | No, no nombrado (validación PA-35) | No, no nombrado (validación PA-35) | Sí, Rosa y Luis (validación PA-35) | No, no nombrado (validación PA-35) |
| M-30 | Marcar una factura "en disputa" | No, no nombrado (la resuelve, M-44) (validación PA-06) | Sí (validación PA-06; 8.ª ronda, cuarto cierre) | No, no nombrado (validación PA-06) | Sí, Rosa y Luis (validación PA-06; 8.ª ronda, cuarto cierre) | No, no nombrado (validación PA-06) |
| M-31 | Pedir la anulación de una factura | No, no nombrado (él anula, M-08) (validación PA-22) | Sí (validación PA-22) | No, no nombrado (validación PA-22) | No, no nombrado (validación PA-22) | No, no nombrado (validación PA-22) |
| M-32 | Autorizar que una deuda pase a "incobrable", con motivo | Sí, solo él (validación PA-23) | No, por exclusividad (validación PA-23) | No, por exclusividad (validación PA-23) | No, por exclusividad (validación PA-23) | No, por exclusividad (validación PA-23) |
| M-33 | Registrar un cheque devuelto | No, no nombrado (confirma la consecuencia, M-17) (validación PA-04) | No, no nombrado (validación PA-04) | No, no nombrado (validación PA-04) | Solo Luis (validación PA-04) | No, no nombrado (validación PA-04) |
| M-34 | Redactar los textos de los mensajes de cobro | No, no nombrado (los aprueba, M-35) (validación PA-08) | No, no nombrado (validación PA-08) | No, no nombrado (validación PA-08) | Solo Rosa (validación PA-08) | No, no nombrado (validación PA-08) |
| M-35 | Aprobar los textos de los mensajes de cobro | Sí (validación PA-08) | No, no nombrado (validación PA-08) | No, no nombrado (validación PA-08) | No, no nombrado (validación PA-08) | No, no nombrado (validación PA-08) |
| M-36 | Activar el envío automático de recordatorios (interruptor). Fuera del MVP: no existe hasta que haya envío oficial (API oficial); en el MVP el envío es solo semiautomático (decisión 0002). Los permisos valen para cuando exista | Sí, solo él (validación PA-40, 2.ª ronda) | No, por exclusividad (validación PA-40, 2.ª ronda) | No, por exclusividad (validación PA-40, 2.ª ronda) | No, por exclusividad (validación PA-40, 2.ª ronda) | No, por exclusividad (validación PA-40, 2.ª ronda) |
| M-37 | Reportar un mensaje de cobro equivocado | No, no nombrado (validación PA-41, 3.ª ronda) | Sí (validación PA-41, 3.ª ronda) | Sí, el vendedor al que le reclaman (validación PA-41, 3.ª ronda) | Sí, Rosa y Luis (validación PA-41, 3.ª ronda) | No, no nombrado (validación PA-41, 3.ª ronda) |
| M-38 | Registrar un mensaje de cobro equivocado, con motivo (cliente equivocado, ya pagado, monto mal u otro con texto libre; validación 4.ª ronda) | No, no nombrado (validación PA-41, 3.ª ronda) | No, no nombrado (validación PA-41, 3.ª ronda) | No, no nombrado (validación PA-41, 3.ª ronda) | Sí, Rosa y Luis (validación PA-41, 3.ª ronda) | No, no nombrado (validación PA-41, 3.ª ronda) |
| M-39 | Ver el conteo mensual de mensajes equivocados | Sí (validación PA-41, 3.ª ronda) | No, no nombrado (validación PA-41, 3.ª ronda) | No, no nombrado (validación PA-41, 3.ª ronda) | No, no nombrado (validación PA-41, 3.ª ronda) | No, no nombrado (validación PA-41, 3.ª ronda) |
| M-40 | Marcar a mano una factura como anulada (con saldo cero e historial) cuando el reporte de facturación no trae el estado | Sí, solo él (validación PA-24, 3.ª ronda) | No, por exclusividad (validación PA-24, 3.ª ronda) | No, por exclusividad (validación PA-24, 3.ª ronda) | No, por exclusividad (validación PA-24, 3.ª ronda) | No, por exclusividad (validación PA-24, 3.ª ronda) |
| M-41 | Subir el extracto bancario (etapa 2) | Sí (validación 4.ª ronda; decisión 0004) | No, no nombrado (validación 4.ª ronda) | No, no nombrado (validación 4.ª ronda) | Luis: Sí. Rosa: No (P23, validación 4.ª ronda) | No, no nombrado (validación 4.ª ronda) |
| M-42 | Registrar el consentimiento de un contacto para recibir mensajes | Sí (indicación de Emanuel, 2026-12-22; confirmado en validación 8.ª ronda, tercer cierre) | Sí (validación PA-55, 6.ª ronda) | No; pide el permiso en la visita y avisa a Rosa (validación PA-55, 6.ª ronda) | Solo Rosa (validación PA-55, 6.ª ronda). Luis: No, no nombrado | No, no nombrado (validación PA-55, 6.ª ronda) |
| M-43 | Escribir, corregir o quitar la cédula de un cliente desde su ficha, con registro en la auditoría sin el número (decisión 0008) | Sí (validación 8.ª ronda, segundo cierre) | No, por exclusividad (validación 8.ª ronda, segundo cierre) | No, por exclusividad (validación 8.ª ronda, segundo cierre) | Luis: Sí. Rosa: No (validación 8.ª ronda, segundo cierre) | No, por exclusividad (validación 8.ª ronda, segundo cierre) |
| M-44 | Resolver una disputa y levantar la marca | Sí (validación 8.ª ronda, tercer cierre) | No resuelve; la sigue (validación 8.ª ronda, tercer cierre; qué incluye seguirla: PA-75) | No, no nombrado (validación 8.ª ronda, tercer cierre) | No, no nombrado (validación 8.ª ronda, tercer cierre) | No, no nombrado (validación 8.ª ronda, tercer cierre) |
| M-45 | Marcar un cliente como inactivo | Sí, solo él, a propuesta de Luis o Rosa (validación 8.ª ronda, tercer cierre) | No, por exclusividad (validación 8.ª ronda, tercer cierre) | No, por exclusividad (validación 8.ª ronda, tercer cierre) | No; Luis o Rosa lo proponen (validación 8.ª ronda, tercer cierre) | No, por exclusividad (validación 8.ª ronda, tercer cierre) |
| M-46 | Escribir notas internas de un cliente | Sí (validación 8.ª ronda, tercer cierre) | Sí (validación 8.ª ronda, tercer cierre) | No, no nombrado (validación 8.ª ronda, tercer cierre) | Sí, Rosa y Luis (validación 8.ª ronda, tercer cierre) | No, no nombrado (validación 8.ª ronda, tercer cierre) |
| M-47 | Revertir un pago aplicado, con motivo escrito | Sí, y recibe el aviso cuando lo revierte Luis (validación 8.ª ronda, tercer cierre) | No, no nombrado (validación 8.ª ronda, tercer cierre) | No, no nombrado (validación 8.ª ronda, tercer cierre) | Luis: Sí. Rosa: No, no nombrada (validación 8.ª ronda, tercer cierre) | No, no nombrado (validación 8.ª ronda, tercer cierre) |
| M-48 | Editar teléfono, WhatsApp y correo de un cliente | Sí (validación 8.ª ronda, cuarto cierre) | No, no nombrado (validación 8.ª ronda, tercer cierre) | No, no nombrado (validación 8.ª ronda, tercer cierre) | Sí, Rosa y Luis (validación 8.ª ronda, tercer cierre) | No, no nombrado (validación 8.ª ronda, tercer cierre) |
| M-49 | Corregir el nombre o el RUC de un cliente. Si el RUC contiene la cédula, además rige el trato de la cédula (PA-69) | Sí (validación 8.ª ronda, cuarto cierre) | No, no nombrado (validación 8.ª ronda, tercer cierre) | No, no nombrado (validación 8.ª ronda, tercer cierre) | Luis: Sí. Rosa: No, no nombrada (validación 8.ª ronda, tercer cierre) | No, no nombrado (validación 8.ª ronda, tercer cierre) |
| M-50 | Crear un cliente a mano | Sí (validación 8.ª ronda, cuarto cierre) | No, no nombrado (validación 8.ª ronda, cuarto cierre) | No, no nombrado (validación 8.ª ronda, cuarto cierre) | Luis: Sí; al crear puede llenar además la dirección, la persona de contacto, el vendedor asignado y la zona o ruta (validación 8.ª ronda, cuarto y quinto cierre). Rosa: No, no nombrada (validación 8.ª ronda, cuarto cierre) | No, no nombrado (validación 8.ª ronda, cuarto cierre) |
| M-51 | Editar la dirección y la persona de contacto de un cliente | Sí (validación 8.ª ronda, cuarto cierre) | Sí, de los clientes de los vendedores a su cargo (validación 8.ª ronda, cuarto cierre; alcance: PA-25, aprobado por Emanuel, 2026-12-24) | No, no nombrado (validación 8.ª ronda, cuarto cierre) | Rosa: Sí. Luis: No; solo los llena al crear el cliente, M-50 (validación 8.ª ronda, quinto cierre) | No, no nombrado (validación 8.ª ronda, cuarto cierre) |
| M-52 | Editar el vendedor asignado y la zona o ruta de un cliente | Sí (validación 8.ª ronda, cuarto cierre) | Sí, de los clientes de los vendedores a su cargo (validación 8.ª ronda, cuarto cierre; alcance: PA-25, aprobado por Emanuel, 2026-12-24) | No, por exclusividad (validación 8.ª ronda, cuarto cierre) | No, por exclusividad; Luis solo los llena al crear el cliente, M-50 (validación 8.ª ronda, cuarto y quinto cierre) | No, por exclusividad (validación 8.ª ronda, cuarto cierre) |

### Quién edita cada dato de la ficha del cliente

Resume la matriz y las reglas para los datos de la ficha (P13 de las notas y requisitos que hablan de ella). Resuelve PA-72 y PA-74. Lo no nombrado queda denegado (decisión 0006); lo pendiente está en PA-75. El gerente puede corregir todos los datos de la ficha, menos el estado, que calcula el sistema. Crean un cliente a mano el gerente y Luis (M-50); Luis puede llenar al crearlo la dirección, la persona de contacto, el vendedor asignado y la zona o ruta, aunque después no los edite. Un cliente nuevo queda de contado (RN-01). Al reimportar, lo corregido a mano manda sobre el Excel; nombre y RUC tienen además su regla (RN-101).

| Dato de la ficha | Quién lo edita | Respaldo |
|---|---|---|
| Nombre o razón social | Viene de la factura; el error se corrige en la facturación y, mientras tanto, Luis o el gerente | M-49, RN-101 |
| RUC | Igual que el nombre. Si contiene la cédula, además se trata como ella (PA-69) | M-49, RN-101 |
| Cédula | Gerente y Luis | M-43, RF-96 |
| Teléfono, WhatsApp y correo | Gerente, Rosa y Luis; lo corregido a mano manda sobre el Excel | M-48, RN-101, RF-98 |
| Dirección | Gerente, supervisor y Rosa | M-51 |
| Zona o ruta | Gerente y supervisor | M-52 |
| Vendedor asignado | Gerente y supervisor | M-52 |
| Persona de contacto | Gerente, supervisor y Rosa | M-51 |
| Plazo de crédito | Solo el gerente | RN-05, M-13, RF-05 |
| Límite de crédito | Solo el gerente | RN-04, RN-05, M-12, M-13 |
| Paso de contado a crédito, o a contado tras un cheque devuelto | Solo el gerente | RN-04, RN-30, M-12, M-17 |
| Exento de bloqueo y de mensajes | Solo el gerente | RN-15, M-16 |
| Consentimiento para mensajes, por contacto | Gerente, supervisor y Rosa | M-42 |
| Estado (al día, con mora, bloqueado, en disputa) | Lo calcula el sistema; la disputa la marcan Rosa, Luis o el supervisor y la resuelve el gerente | RN-47, RN-38, M-30, M-44 |
| Activo o inactivo | Solo el gerente, a propuesta de Luis o Rosa | RN-61, M-45 |
| Notas internas | Gerente, supervisor, Rosa y Luis | RN-71, M-46 |

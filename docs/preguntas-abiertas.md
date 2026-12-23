# Preguntas abiertas

Cosas que no se pueden decidir con la información actual. Regla del proyecto: no inventar requisitos; si falta información, se anota aquí.

**Estados:** abierta, en investigación, respondida pendiente de criterio legal (con la respuesta, la fecha y la duda legal L-xx), resuelta (con la respuesta y la fecha).

**Columnas:**
- **Decide:** quién tiene la última palabra (Carlos, abogado, contador, proveedor o Emanuel).
- **Bloquea:** qué regla de negocio (RN) o permiso de la matriz (M) de `docs/04-requisitos.md` depende de la duda.

## Dudas de negocio (para Carlos)

| ID | Pregunta | Origen | Decide | Bloquea | Estado |
|---|---|---|---|---|---|
| (ninguna) | Las dudas PA-43 a PA-56 están en "Dudas abiertas al redactar los requisitos funcionales", al final de este archivo. PA-32 pasó a "Dudas técnicas e investigación" el 2026-12-10, porque la decide el abogado. | | | | |

## Tensiones entre respuestas

| ID | Qué se contradice | Por qué importa | Decide | Bloquea | Estado |
|---|---|---|---|---|---|
| (ninguna) | Ninguna en esta tabla. La tensión entre RN-49, RN-38 y RN-53 se pregunta en PA-50. PA-36 y PA-39 se resolvieron el 2026-12-10 (ver "Resueltas"). | | | | |

## Dudas técnicas e investigación

| ID | Pregunta | A quién / cómo | Decide | Bloquea | Estado |
|---|---|---|---|---|---|
| PA-24 | Facturas anuladas en la importación: ¿el reporte del proveedor de facturación incluye las facturas anuladas y trae su estado "anulada"? Parte resuelta el 2026-12-10 (3.ª ronda): si el reporte la trae como anulada, el sistema la marca con saldo cero y deja el historial; si no trae el estado, el gerente la marca a mano (RN-35, M-40). Falta solo la respuesta del proveedor. Va ligada a la decisión 0001 (que resolvió PA-14: plantilla propia) y a la pregunta pendiente de campos de la plantilla y CUFE (L-06). | Carlos se lo pregunta al proveedor de facturación (3.ª ronda). Origen: P11 | Proveedor | RN-35 | Abierta |
| PA-32 | Historial de gestiones (mensajes, llamadas, promesas): Carlos dijo 3 años, sujeto a lo que diga el abogado. ¿El abogado confirma 3 años o indica otro plazo? | Origen: P15, validación PA-32 | Abogado (Carlos aceptó su criterio) | RN-63 | Abierta |
| PA-16 | ¿En qué región se aloja el servidor (dentro o fuera de Panamá)? Depende de lo que establezca la investigación legal sobre la transferencia transfronteriza de datos personales (L-04). Carlos pidió saber dónde quedan sus datos. La base de datos ya se decidió: PostgreSQL (`docs/decisiones/0003-base-de-datos-postgresql.md`). | `docs/investigacion-legal.md` (L-04) | Abogado (L-04), Emanuel | RN-94 | Abierta |

Las preguntas legales (retención, borrado de datos, consentimiento, CUFE) están en `docs/investigacion-legal.md`. De ellas dependen RN-54 (L-02), RN-62 (L-05) y RN-65 (L-03).

## Entrevistas pendientes

Cada una necesita su propia guía de preguntas, distinta de la de Carlos.

| Con quién | Qué hay que aclarar |
|---|---|
| Rosa (cobradora) | Cómo es realmente un día de trabajo, qué anota fuera del Excel, clientes difíciles, mensajes que envía hoy |
| Luis (cobrador) | Cómo identifica pagos, errores frecuentes, notas de crédito, cheques devueltos |
| 2–3 vendedores (uno de ruta con mala señal) | Qué consultan al visitar un cliente, qué los frustra, cómo cobran en ruta |
| Contador externo | Retención, notas de crédito, formato del reporte de antigüedad, requisitos de auditoría |
| Proveedor de facturación | Exportaciones, API, CUFE, formatos y costos |
| 2–3 clientes (tiendas) | Cómo reciben los cobros, qué les molesta, canal preferido |
| Abogado | Datos personales, consentimiento, cobro a morosos |

## Resueltas

Fuente de las respuestas con fecha 2026-12-10: `docs/05-respuestas-validacion-carlos.md`.

| ID | Respuesta | Fecha | Fuente | Afecta |
|---|---|---|---|---|
| (antes PA-03) | Falta la respuesta de Carlos a la pregunta 11. Ya está incluida en `docs/03-notas-entrevista.md`. Generó PA-03 y PA-21 a PA-24. | 2026-12-10 | `docs/03-notas-entrevista.md` | Ninguna |
| PA-01 | El plazo corre desde la entrega firmada. Si no hay fecha de entrega cargada, se usa la de la factura. | 2026-12-10 | `docs/05-respuestas-validacion-carlos.md` | RN-06 |
| PA-02 | Que el sistema calcule y muestre el recargo solo al gerente, pero que nunca lo cobre solo. Sale del MVP y queda apagado. | 2026-12-10 | `docs/05-respuestas-validacion-carlos.md` | RN-10 |
| PA-03 | Sí, estado "sin identificar". El pago no cambia el estado de ningún cliente. Luis lo ve en una lista y, si pasa de 5 días, avisa al gerente (quién avisa: PA-38, resuelta). | 2026-12-10 | `docs/05-respuestas-validacion-carlos.md` | RN-23, RN-27 |
| PA-04 | Cargo por cheque devuelto de B/. 25, configurable. Luis lo registra. El sistema reabre la factura y propone el cargo y el paso a contado; el gerente confirma. | 2026-12-10 | `docs/05-respuestas-validacion-carlos.md` | RN-26, RN-29, M-33 |
| PA-05 | El plazo por cliente (15, 30, 45 o 60) entra al MVP. En diciembre el gerente cambia el plazo a mano. Pronto pago y términos de cadena quedan para después. | 2026-12-10 | `docs/05-respuestas-validacion-carlos.md` | RN-08, RN-09 |
| PA-06 | Sí, un marcador "en disputa" en el MVP, con motivo y quién lo puso. Lo ponen Rosa, Luis o el supervisor. Congela recordatorios y bloqueo para esa factura. | 2026-12-10 | `docs/05-respuestas-validacion-carlos.md` | RN-38, RN-47, M-30 |
| PA-07 | Solo el gerente mantiene la lista de exentos, con motivo y fecha. Los 20 clientes antiguos y las cadenas no reciben mensaje automático: los llama Rosa. | 2026-12-10 | `docs/05-respuestas-validacion-carlos.md` | RN-15, RN-53, M-16 |
| PA-08 | Trato de "usted", tono respetuoso. Máximo un mensaje cada 3 días por cliente (choque con PA-30: resuelto en PA-39). Si el cliente responde, se pausa y Rosa lo atiende. Rosa redacta los textos y el gerente los aprueba. | 2026-12-10 | `docs/05-respuestas-validacion-carlos.md` | RN-53, RN-81, RN-82, RN-83, RN-84, M-34, M-35 |
| PA-09 | En el MVP acepta importar archivos 2 veces al día (8 a.m. y 1 p.m.). Los 15 a 30 minutos los exige cuando haya conexión directa. | 2026-12-10 | `docs/05-respuestas-validacion-carlos.md` | RN-78, RN-88 |
| PA-10 | Las notas de crédito entran al MVP por importación, para que los saldos cuadren. Marcarlas bien con aprobación por monto queda para después. | 2026-12-10 | `docs/05-respuestas-validacion-carlos.md` | RN-31, RN-32, RN-33, M-10, M-11 |
| PA-11 | El vendedor registra el cobro en un formulario simple, sin foto. Luis lo confirma. La foto queda para después (comprobante sin foto: PA-36, resuelta). | 2026-12-10 | `docs/05-respuestas-validacion-carlos.md` | RN-24, M-05, M-06 |
| PA-12 | Se adelanta: doble verificación para el usuario del gerente en el MVP. | 2026-12-10 | `docs/05-respuestas-validacion-carlos.md` | RN-74 |
| PA-13 | Quiere el respaldo diario, con contraseña y solo a su correo. No quiere un Excel suelto que pueda reenviarse. | 2026-12-10 | `docs/05-respuestas-validacion-carlos.md` | RN-87 |
| PA-14 | El sistema define su propia plantilla de importación (Excel o CSV) y no depende de la API ni del export del proveedor de facturación. PA-24 sigue abierta: depende de que el proveedor diga si su reporte trae el estado "anulada". | 2026-12-10 | `docs/decisiones/0001-importacion-plantilla-propia-excel-csv.md` | RN-75, RN-78, RN-90, M-29 |
| PA-15 | En el MVP el WhatsApp es semiautomático: el sistema arma la lista y el mensaje y Rosa envía. La API oficial (WhatsApp Business Platform) se investiga después. El consentimiento de los contactos (RN-54) queda pendiente en L-02 de `docs/investigacion-legal.md`. | 2026-12-10 | `docs/decisiones/0002-whatsapp-semiautomatico-mvp.md` | RN-49, RN-54, RN-55, RN-56 |
| PA-17 | Feriados nacionales, y el gerente puede agregar fechas propias. | 2026-12-10 | `docs/05-respuestas-validacion-carlos.md` | RN-07, RN-89 |
| PA-18 | En la etapa 2 solo se sube el extracto bancario, sin API bancaria. | 2026-12-10 | `docs/decisiones/0004-banco-solo-extracto-etapa-2.md` | RN-91 |
| PA-19 | Caída en horario normal: respuesta en 4 horas. En quincena: respuesta en 1 hora. Aviso el mismo día. | 2026-12-10 | `docs/05-respuestas-validacion-carlos.md` | RN-92 |
| PA-20 | Continuidad: README, registro de decisiones, pruebas, comentarios que explican el porqué, y acceso de Carlos al repositorio o a una copia del código. | 2026-12-10 | `docs/decisiones/0005-continuidad-del-proyecto.md` | RN-93 |
| PA-21 | El saldo a favor entra al MVP y se ve en pantalla. Luis lo aplica a mano y el sistema le sugiere la factura. | 2026-12-10 | `docs/05-respuestas-validacion-carlos.md` | RN-22, RN-28 |
| PA-22 | El supervisor pide la anulación y solo el gerente anula. Mientras tanto la factura queda "en revisión", congelada como una disputa. | 2026-12-10 | `docs/05-respuestas-validacion-carlos.md` | RN-36, RN-85, M-08, M-31 |
| PA-23 | Estado "incobrable", solo el gerente lo autoriza, con motivo. Sale de la cartera vencida normal y va a un reporte aparte para auditoría y contador. No se borra. | 2026-12-10 | `docs/05-respuestas-validacion-carlos.md` | RN-37, RN-86, M-32 |
| PA-25 | Los "contactos" son datos de los clientes (teléfono, correo, persona de contacto), no de los vendedores. El supervisor ve los clientes de los vendedores a su cargo, que hoy son todos. Si algún día hay otro supervisor, cada uno ve solo los de sus vendedores. Sin cédulas (validación de la ronda 1, que se mantiene). | 2026-12-10 | `docs/05-respuestas-validacion-carlos.md`, tercera ronda | M-01, M-21 |
| PA-26 | "Lo de ventas" del supervisor son vencidos por vendedor, bloqueados y cartera de su equipo. No ve el tablero financiero ni la proyección. Los cobradores ven vencidos y pagos pendientes, pero no los totales de la empresa. | 2026-12-10 | `docs/05-respuestas-validacion-carlos.md` | M-02 |
| PA-27 | El sistema reabre la factura y propone el cargo y el paso a contado; el gerente confirma. | 2026-12-10 | `docs/05-respuestas-validacion-carlos.md` | RN-29, RN-30, M-17 |
| PA-28 | Son exactamente 3 compras de contado pagadas. Límite bajo: B/. 500. "Buen historial": más de 1 año sin atrasos de más de 15 días. "Dos meses de compras" lo calcula el sistema como sugerencia y el gerente aprueba. | 2026-12-10 | `docs/05-respuestas-validacion-carlos.md` | RN-01, RN-02, RN-03 |
| PA-29 | Deuda de más de 90 días y de más de B/. 2,000 pasa a revisión de abogado. El monto es configurable. | 2026-12-10 | `docs/05-respuestas-validacion-carlos.md` | RN-44 |
| PA-30 | Aviso 3 días antes y el día del vencimiento; después, a 1, 7 y 15 días de atraso. Casos "raros": exentos, disputas, saldos de más de B/. 2,000 y clientes con promesa vigente. Pasa a automático cuando pase un mes sin ningún mensaje equivocado (quién decide: PA-40, resuelta). Nada en feriados ni domingos. | 2026-12-10 | `docs/05-respuestas-validacion-carlos.md` | RN-48, RN-49, RN-51 |
| PA-33 | Notas internas: gerente, supervisor y cobradores; el vendedor no las ve. Comprobantes: Luis, el gerente y quien lo subió. | 2026-12-10 | `docs/05-respuestas-validacion-carlos.md` | RN-71, RN-72, M-22, M-26 |
| PA-34 | Exportar a Excel: supervisor y cobradores (vendedor no). Registrar gestiones: cobradores, vendedores (sus clientes), supervisor y gerente. Cobro en ruta: vendedor, Rosa, Luis y gerente. Confirmar y aplicar pagos: solo Luis (gerente de respaldo). Nota de crédito hasta B/. 100: supervisor y gerente. Excepción de crédito: el vendedor la pide al supervisor y este la eleva al gerente. Configurar reglas: solo el gerente. Datos personales: el contador no los ve. Revisar la lista de recordatorios: Rosa, y Luis si ella no está. | 2026-12-10 | `docs/05-respuestas-validacion-carlos.md` | M-03, M-04, M-05, M-06, M-10, M-15, M-19, M-21, M-23 |
| PA-35 | Pausar recordatorios: Rosa, Luis o el gerente. Gestionar usuarios y roles: el gerente. Importar desde Excel: Rosa, Luis o el gerente. | 2026-12-10 | `docs/05-respuestas-validacion-carlos.md` | RN-50, M-27, M-28, M-29 |
| PA-31 | El "administrador" que ejecuta el borrado real es un rol del proveedor (hoy Emanuel y quien lo reemplace en soporte técnico), no uno de los cinco roles de Carlos. Borra solo con solicitud escrita del gerente y queda registro en auditoría. Quien reemplace a Emanuel hereda el rol y el procedimiento documentado (PA-20). | 2026-12-10 | `docs/decisiones/0007-administrador-rol-del-proveedor.md` (decisión 0007) | RN-60, RN-67, M-25 |
| PA-36 | El cobro en ruta lleva el número del recibo de papel numerado, el medio de pago y el monto, y si es cheque, el banco y el número del cheque. El recibo de papel vuelve con el depósito y Luis confirma comparando ambos. La foto, después. | 2026-12-10 | `docs/05-respuestas-validacion-carlos.md`, segunda ronda | RN-22, RN-24 |
| PA-37 | El recargo por mora es un parámetro apagado, con porcentaje y base de cálculo, sin valores definidos todavía. Carlos avisará cuando decida cobrarlo. | 2026-12-10 | `docs/05-respuestas-validacion-carlos.md`, segunda ronda | RN-10 |
| PA-38 | A los 5 días el sistema avisa automáticamente a Luis y al gerente a la vez, en el tablero del gerente y por correo. Luis sigue siendo quien lo resuelve. | 2026-12-10 | `docs/05-respuestas-validacion-carlos.md`, segunda ronda | RN-27 |
| PA-39 | Prevalece el límite de un mensaje cada 3 días. Calendario: 3 días antes del vencimiento, el día del vencimiento, y 3, 7 y 15 días después. Todos separados por 3 días o más. Las fechas son configurables. | 2026-12-10 | `docs/05-respuestas-validacion-carlos.md`, segunda ronda | RN-48, RN-82 |
| PA-40 | El paso a envío automático es un interruptor que solo el gerente cambia. El criterio es un mes sin ningún mensaje equivocado. El interruptor no existe en el MVP: no hay envío automático hasta que haya envío oficial (decisión 0002, actualizada el 2026-12-10). | 2026-12-10 | `docs/05-respuestas-validacion-carlos.md`, segunda ronda | RN-49, M-36 |
| PA-41 | Mensaje equivocado: lo puede reportar Rosa, Luis, el supervisor o el vendedor al que le reclaman. Lo registran Rosa o Luis con motivo (cliente equivocado, ya pagado, monto mal). Queda en el historial del cliente y el gerente ve el conteo del mes. | 2026-12-10 | `docs/05-respuestas-validacion-carlos.md`, tercera ronda | RN-49, RN-95, RN-96, RN-97, M-37, M-38, M-39 |
| PA-42 | Un recordatorio que cae en domingo o feriado se corre al siguiente día hábil, siempre que queden al menos 3 días desde el último mensaje. Si no, se omite. | 2026-12-10 | `docs/05-respuestas-validacion-carlos.md`, tercera ronda | RN-07 (absorbió a RN-98), RN-51, RN-82 |

## Dudas abiertas al redactar los requisitos funcionales

Surgieron al redactar `docs/06-requisitos-funcionales.md` (2026-12-22). En "Bloquea", RF remite a ese documento.

| ID | Pregunta | Origen | Decide | Bloquea | Estado |
|---|---|---|---|---|---|
| PA-43 | ¿Cuáles de estas funciones, que no figuran en los 12 puntos de P27, deben estar en el MVP?: crédito y límite (RF-06 a RF-08), inactivar clientes y notas internas (RF-09, RF-10), anulaciones, condonación e incobrables (RF-15 a RF-19, RF-90), pagos sin identificar y cheques devueltos (RF-27 a RF-30), pedir excepción, control antes de despachar, aprobación de promesas y escalamiento (RF-37, RF-38, RF-55 a RF-57), mensajes equivocados (RF-51, RF-52, RF-73), reportes adicionales y respaldo diario (RF-63 a RF-72), acceso del proveedor, borrado y entrega de datos (RF-80 a RF-82), historial de pagos y cuadre de arranque (RF-91, RF-92). | P27, rondas de validación | Carlos, Emanuel | RN-27, RN-29, RN-35, RN-37, RN-87 | Abierta |
| PA-44 | Plantilla de importación: ¿qué columnas lleva cada archivo, con qué dato se identifica una factura o un cliente al reimportar, cómo se carga la fecha de entrega firmada y, si hay filas con error, se cargan las válidas? (CUFE: L-06.) | Decisión 0001, P27 punto 2 | Emanuel, Carlos | RN-06, RN-78, RN-90 | Abierta |
| PA-45 | Cálculos: ¿cómo se calculan los días promedio de cobro? ¿Dónde se muestra la deuda aún no vencida en la antigüedad? ¿Qué período se usa para "dos meses de compras"? ¿Cómo se asigna un cliente a un cobrador? | P13, P27 puntos 4, 5 y 12 | Carlos, contador | RN-03, RN-46 | Abierta |
| PA-46 | Estado del cliente: si tiene a la vez mora, bloqueo y disputa, ¿qué estado se muestra? Un cliente exento que supera el umbral, ¿en qué estado queda y qué pasa después de la llamada? | P13, P30 | Carlos | RN-15, RN-47 | Abierta |
| PA-47 | Excepción de bloqueo: ¿vale para un pedido o por un período? ¿En qué forma se guarda la promesa de pago "por escrito"? | P10, P12 | Carlos | RN-13, RN-14 | Abierta |
| PA-48 | Pagos: ¿quién registra los pagos que no son cobros en ruta? ¿Qué cuenta como comprobante en el MVP, sin foto? ¿Cómo se detecta un pago duplicado? Los 5 días de un pago sin identificar, ¿son naturales o hábiles? | P12, P13, validación PA-21 y PA-38 | Carlos | RN-22, RN-27, RN-28 | Abierta |
| PA-49 | Promesas de pago: además de la fecha, ¿qué se registra (por ejemplo, monto)? ¿Cuándo está vigente, cumplida o incumplida? ¿Desde qué fecha se cuentan los 30 días que exigen aprobación? | P9, P12, validación PA-30 | Carlos | RN-39, RN-41, RN-49 | Abierta |
| PA-50 | Recordatorios semiautomáticos: ¿los clientes exentos y las facturas en disputa aparecen en la lista marcados o se excluyen? (RN-49 los pone entre los casos que se revisan; RN-38 y RN-53 dicen que no reciben recordatorio.) ¿Cómo sabe el sistema que un mensaje preparado salió de verdad, dato del que depende el límite de 3 días? ¿Puede enviar Luis si Rosa no está? ¿Cómo se entera el sistema de que un cliente respondió y cómo se reanuda? ¿La pausa es general o por cliente, y quién reanuda? Si un cliente tiene varias facturas el mismo día, ¿va un solo mensaje? ¿Qué pasa con un mensaje que no se envió en su día? ¿Qué datos lleva la lista de llamadas de Rosa (exentos y contactos sin consentimiento), con qué calendario se arma y quién la atiende si Rosa no está? | P27 punto 9, validación PA-07, PA-08, PA-35 y PA-55 (6.ª ronda) | Carlos | RN-38, RN-49, RN-50, RN-53, RN-54, RN-56, RN-82, RN-83 | Abierta |
| PA-51 | Plazo: ¿el vencimiento usa el plazo que trae la factura o el del cliente en el sistema? Si el gerente cambia el plazo de un cliente, ¿afecta a las facturas ya emitidas? | P13, validación PA-05 | Carlos | RN-06, RN-08 | Abierta |
| PA-52 | Doble verificación del gerente: ¿con qué método (por ejemplo, código al correo o aplicación)? | P25, validación PA-12 | Emanuel, Carlos | RN-74 | Abierta |
| PA-53 | Permisos que la matriz no define: ¿quién resuelve una disputa y levanta la marca, inactiva un cliente, escribe notas internas y revierte un pago aplicado? ¿Cómo distingue el sistema los permisos de Rosa y de Luis, ambos cobradores? | Decisión 0006, matriz de roles | Carlos | RN-26, RN-38, RN-61, RN-71, M-06, M-42 | Abierta |
| PA-54 | Control antes de despachar: el sistema no tiene pedidos. ¿Cómo recibe el monto del pedido para compararlo con el límite? | P12, P9 | Carlos | RN-16 | Abierta |
| PA-55 | Consentimiento para mensajes: ¿las tiendas ya autorizaron que les escriban por WhatsApp? ¿Existe constancia de ello? ¿Qué rol registra el consentimiento? La forma válida del consentimiento es criterio legal (L-02). **Respuesta de Carlos (2026-12-22, 6.ª ronda de `docs/05-respuestas-validacion-carlos.md`):** nunca se pidió autorización por escrito; les escriben porque son clientes y ellos dieron el número. No hay constancia. La registran Rosa y el supervisor; el vendedor pide el permiso en la visita y avisa a Rosa. Los recordatorios salen solo a contactos con consentimiento registrado y a los demás los sigue llamando Rosa. Si el abogado dice que hace falta, se envía un primer mensaje a cada tienda pidiendo permiso. | RN-54, indicación de Emanuel (2026-12-22) | Carlos; abogado (L-02) | RN-54, M-42, RF-94, RF-95 | Respondida, pendiente de criterio legal (L-02) |
| PA-56 | Solicitud de permiso (RF-95): ¿quién la envía? ¿Qué texto lleva y quién lo aprueba? ¿Cuenta para el límite de un mensaje cada 3 días? ¿Respeta el horario, los días hábiles y la pausa de los recordatorios? ¿Se envía una sola vez a cada tienda? ¿Se envía también a los exentos? | Validación PA-55 (6.ª ronda) | Carlos (envío, texto, límite, exentos); Emanuel (alcance) | RN-54, RN-82, RF-95 | Abierta |

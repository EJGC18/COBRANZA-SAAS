# Preguntas abiertas

Cosas que no se pueden decidir con la información actual. Regla del proyecto: no inventar requisitos; si falta información, se anota aquí.

**Estados:** abierta, en investigación, resuelta (con la respuesta y la fecha).

**Columnas:**
- **Decide:** quién tiene la última palabra (Carlos, abogado, contador, proveedor o Emanuel).
- **Bloquea:** qué regla de negocio (RN) o permiso de la matriz (M) de `docs/04-requisitos.md` depende de la duda.

## Dudas de negocio (para Carlos)

| ID | Pregunta | Origen | Decide | Bloquea | Estado |
|---|---|---|---|---|---|
| (ninguna) | No hay dudas de negocio abiertas para Carlos. PA-32 pasó a "Dudas técnicas e investigación" el 2026-12-10, porque la decide el abogado. | | | | |

## Tensiones entre respuestas

| ID | Qué se contradice | Por qué importa | Decide | Bloquea | Estado |
|---|---|---|---|---|---|
| (ninguna) | No hay tensiones abiertas. PA-36 y PA-39 se resolvieron el 2026-12-10 (ver "Resueltas"). | | | | |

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

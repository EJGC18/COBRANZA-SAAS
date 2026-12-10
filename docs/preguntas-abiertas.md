# Preguntas abiertas

Cosas que no se pueden decidir con la información actual. Regla del proyecto: no inventar requisitos; si falta información, se anota aquí.

**Estados:** abierta, en investigación, resuelta (con la respuesta y la fecha).

**Columnas:**
- **Decide:** quién tiene la última palabra (Carlos, abogado, contador, proveedor o Emanuel).
- **Bloquea:** qué regla de negocio (RN) o permiso de la matriz (M) de `docs/04-requisitos.md` depende de la duda.

## Dudas de negocio (para Carlos)

| ID | Pregunta | Origen | Decide | Bloquea | Estado |
|---|---|---|---|---|---|
| PA-01 | ¿Desde cuándo corre el plazo: fecha de factura o entrega firmada? Hoy es la factura, pero algunos clientes reclaman porque la entrega tarda 1 o 2 días. | P9, P10 | Carlos | RN-06 | Abierta |
| PA-02 | Recargos por mora: ¿el sistema los calcula y los muestra aunque nunca se cobren? | P10, P27 | Carlos | RN-10 | Abierta |
| PA-03 | Pago que no se puede identificar: ¿cómo se guarda mientras se aclara, para que el cliente no figure como moroso? ¿Hace falta un estado "sin identificar"? | P11 | Carlos | RN-27 | Abierta |
| PA-21 | Pago de más o duplicado: hoy queda como saldo a favor y se lleva de memoria. ¿Entra al MVP? ¿Se aplica solo a la siguiente factura o lo decide una persona? | P11 | Carlos | RN-22, RN-28 | Abierta |
| PA-22 | Entrega fallida o pedido rechazado: la factura queda emitida y el plazo corre. ¿Quién la anula o ajusta y cómo se refleja en el saldo? | P11 | Carlos | RN-36 | Abierta |
| PA-23 | Deuda dada por perdida: ¿qué estado tiene, quién la autoriza (el gerente) y cómo afecta los reportes de antigüedad y de auditoría? | P11, P24 | Carlos, contador | RN-37 | Abierta |
| PA-24 | Factura anulada: el Excel quedaba con la fila vieja. ¿Cómo se refleja la anulación en saldos y en la importación desde facturación? | P11 | Carlos, proveedor | RN-35 | Abierta |
| PA-04 | Cheque devuelto: ¿de cuánto es el cargo, quién lo registra y cómo se revierte el pago aplicado? | P10, P30 | Carlos | RN-26, RN-29 | Abierta |
| PA-05 | Clientes con 45 o 60 días (cadenas) y la ampliación de diciembre: ¿entran al MVP como plazo por cliente? Los descuentos por pronto pago y términos especiales quedaron "para más adelante". | P10, P27 | Carlos | RN-08, RN-09 | Abierta |
| PA-06 | Facturas en disputa: el estado del cliente incluye "en disputa" (P13), pero marcarlas bien quedó para la segunda etapa (P27). ¿El MVP necesita al menos un marcador? | P13, P27 | Carlos | RN-38, RN-47 | Abierta |
| PA-07 | Lista de clientes exentos de bloqueo y de mensajes automáticos (unos 20 clientes antiguos y algunas cadenas): ¿quién la mantiene y cómo se registra? | P28, P30 | Carlos | RN-15, RN-53, M-16 | Abierta |
| PA-08 | Plantillas de mensajes: tono, texto, límite de intentos por cliente y qué pasa si el cliente responde. | P12, P24, P28 | Carlos | RN-53 | Abierta |
| PA-25 | Alcance del supervisor: en P6 ve todos los clientes; en P23, solo la cartera de su equipo. ¿Cuál vale? ¿Ve los datos personales de los clientes? | P6, P23 | Carlos | M-01, M-21 | Abierta |
| PA-26 | Reportes financieros: ¿qué es exactamente "lo de ventas" que ve el supervisor? ¿El cobrador ve reportes de vencidos y de pagos pendientes de confirmar (P13, reportes 3 y 4), si P23 dice que "los demás no" ven información financiera? | P13, P23 | Carlos | M-02 | Abierta |
| PA-27 | Cheque devuelto: P10 y P11 presentan el cargo y el paso a contado como automáticos, pero P12 dice que el gerente decide qué hacer con el cliente. ¿Es automático, o el sistema lo propone y el gerente lo confirma? | P10, P11, P12 | Carlos | RN-29, RN-30, M-17 | Abierta |
| PA-28 | Criterios de crédito sin cifra: ¿son exactamente tres compras de contado? ¿Cuánto es un "límite bajo"? ¿Qué es "buen historial" para pasar a 30 días? ¿La regla de "dos meses de compras" se calcula en el sistema o solo sirve de guía? | P10 | Carlos | RN-01, RN-02, RN-03 | Abierta |
| PA-29 | Pasar a abogado: ¿a partir de qué monto se considera "mucho dinero" una deuda de más de 90 días? | P9 | Carlos | RN-44 | Abierta |
| PA-30 | Recordatorios: ¿cuántos días antes del vencimiento sale el aviso? ¿Qué es un caso "raro" que sigue pasando por revisión y quién decide cuándo pasar a envío automático? ¿Se envían en feriados? | P9, P12, P18, P27 | Carlos | RN-48, RN-49, RN-51 | Abierta |
| PA-31 | Borrado real de datos: ¿quién es el "administrador" que lo ejecuta (ninguno de los cinco roles)? ¿Es alguien de la distribuidora o del proveedor del sistema? | P15 | Carlos, Emanuel | RN-60, M-25 | Abierta |
| PA-32 | Historial de gestiones (mensajes, llamadas, promesas): ¿se conserva 2 o 3 años? Carlos dio un rango. | P15 | Carlos, abogado | RN-63 | Abierta |
| PA-33 | Notas internas y comprobantes en foto (pueden traer cédula): ¿qué roles internos pueden verlos? | P23 | Carlos | RN-71, RN-72, M-22 | Abierta |
| PA-34 | Permisos que las notas no definen: exportar a Excel (supervisor, vendedor, cobrador); registrar gestiones (gerente, supervisor, vendedor); registrar cobro en ruta (gerente, supervisor, cobrador); confirmar y aplicar pagos (gerente, supervisor); aprobar nota de crédito de hasta B/. 100 (gerente); pedir excepción de crédito (gerente, vendedor, cobrador); configurar reglas (vendedor, cobrador); ver datos personales (contador); revisar la lista de recordatorios (todos salvo Rosa). | P6, P12, P23 | Carlos | M-03, M-04, M-05, M-06, M-10, M-15, M-19, M-21, M-23 | Abierta |
| PA-35 | Acciones sin rol asignado: ¿quién pausa el envío de recordatorios, quién gestiona usuarios y roles, y quién importa clientes y facturas desde Excel? | P8, P20, P27 | Carlos | RN-50 | Abierta |

## Tensiones entre respuestas (detectadas por el tutor)

| ID | Qué se contradice | Por qué importa | Decide | Bloquea | Estado |
|---|---|---|---|---|---|
| PA-09 | Facturas nuevas deben aparecer en 15 a 30 minutos (P18), pero la conexión con facturación puede ser por archivos de Excel (P20). | Con Excel manual no se cumple. Hay que decidir qué actualización diaria o frecuente es aceptable en el MVP. | Carlos, proveedor | RN-78 | Abierta |
| PA-10 | Notas de crédito quedan en la segunda etapa (P27), pero los saldos deben cuadrar con facturación desde el día 1 (P21) y las notas de crédito bajan el saldo (P9, P14). | Sin notas de crédito, los saldos no cuadran. Quizá deban entrar al menos por importación. | Carlos, contador | RN-31 | Abierta |
| PA-11 | Registrar cobros en ruta con foto queda en segunda etapa (P27), pero el MVP incluye el estado "pendiente de confirmar" y el vendedor registra cobros (P6, P12). | ¿Cómo entra en el MVP el cobro del vendedor? ¿Lo registra otra persona? | Carlos | RN-24, M-05, M-06 | Abierta |
| PA-12 | La doble verificación al entrar queda en segunda etapa (P27), pero Carlos la pidió porque su usuario ve todo (P25). | Es un control de seguridad del usuario con más acceso. Revisar si se adelanta. | Carlos, Emanuel | RN-74 | Abierta |
| PA-13 | El respaldo diario de la cartera por correo (P25) no aparece en la lista del MVP. | Es lo que le permite operar si el sistema cae. Además, un Excel con toda la cartera por correo es un riesgo de fuga (P25, punto 4). | Carlos, Emanuel | Ninguna RN todavía | Abierta |

## Dudas técnicas e investigación

| ID | Pregunta | A quién / cómo | Decide | Bloquea | Estado |
|---|---|---|---|---|---|
| PA-14 | ¿El sistema de facturación tiene API o exportaciones programables? ¿El export trae el CUFE? ¿Qué formato y qué campos? | Proveedor de facturación | Proveedor | RN-75, RN-78 | Abierta |
| PA-15 | ¿Existe forma oficial de enviar WhatsApp automáticos (WhatsApp Business Platform)? Reglas, costos y consentimiento. | Agente `investigador` | Emanuel, abogado | RN-54, RN-55, RN-56 | Abierta |
| PA-16 | ¿Dónde se aloja la información? Carlos pidió saber dónde están sus datos. Implicaciones de alojar fuera de Panamá. | Decisión de arquitectura + `docs/investigacion-legal.md` | Emanuel, abogado | Ninguna RN todavía | Abierta |
| PA-17 | Calendario de feriados de Panamá para vencimientos (si cae en domingo o feriado, pasa al siguiente día hábil). | Investigar y hacerlo configurable | Emanuel | RN-07 | Abierta |
| PA-18 | ¿El banco ofrece conexión directa o solo extractos PDF/Excel? ¿Cómo aparecen los pagos de Yappy? | Banco de Carlos (etapa 2) | Carlos | Ninguna RN todavía (etapa 2) | Abierta |
| PA-19 | Acuerdo de nivel de servicio (SLA): tiempos de respuesta, aviso de incidentes, soporte. Carlos pidió que quede por escrito. | Carlos + contrato | Carlos, Emanuel | Ninguna RN todavía | Abierta |
| PA-20 | Cómo reducir la dependencia de una sola persona: documentación, tecnologías comunes, acceso al repositorio. | Decisión de proyecto (`docs/decisiones/`) | Emanuel | Ninguna RN todavía | Abierta |

Las preguntas legales (retención, borrado de datos, consentimiento, CUFE) están en `docs/investigacion-legal.md`. De ellas dependen RN-62 (L-05) y RN-65 (L-03).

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

| ID | Respuesta | Fecha |
|---|---|---|
| (antes PA-03) | Falta la respuesta de Carlos a la pregunta 11. Ya está incluida en `docs/03-notas-entrevista.md`. Generó PA-03 y PA-21 a PA-24. | 2026-12-10 |

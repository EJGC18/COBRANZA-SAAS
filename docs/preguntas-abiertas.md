# Preguntas abiertas

Cosas que no se pueden decidir con la información actual. Regla del proyecto: no inventar requisitos; si falta información, se anota aquí.

**Estados:** abierta, en investigación, resuelta (con la respuesta y la fecha).

## Dudas de negocio (para Carlos)

| ID | Pregunta | Origen | Estado |
|---|---|---|---|
| PA-01 | ¿Desde cuándo corre el plazo: fecha de factura o entrega firmada? Hoy es la factura, pero algunos clientes reclaman porque la entrega tarda 1 o 2 días. | P9, P10 | Abierta |
| PA-02 | Recargos por mora: ¿el sistema los calcula y los muestra aunque nunca se cobren? | P10, P27 | Abierta |
| PA-03 | Pago que no se puede identificar: ¿cómo se guarda mientras se aclara, para que el cliente no figure como moroso? ¿Hace falta un estado "sin identificar"? | P11 | Abierta |
| PA-21 | Pago de más o duplicado: hoy queda como saldo a favor y se lleva de memoria. ¿Entra al MVP? ¿Se aplica solo a la siguiente factura o lo decide una persona? | P11 | Abierta |
| PA-22 | Entrega fallida o pedido rechazado: la factura queda emitida y el plazo corre. ¿Quién la anula o ajusta y cómo se refleja en el saldo? | P11 | Abierta |
| PA-23 | Deuda dada por perdida: ¿qué estado tiene, quién la autoriza (el gerente) y cómo afecta los reportes de antigüedad y de auditoría? | P11, P24 | Abierta |
| PA-24 | Factura anulada: el Excel quedaba con la fila vieja. ¿Cómo se refleja la anulación en saldos y en la importación desde facturación? | P11 | Abierta |
| PA-04 | Cheque devuelto: ¿de cuánto es el cargo, quién lo registra y cómo se revierte el pago aplicado? | P10, P30 | Abierta |
| PA-05 | Clientes con 45 o 60 días (cadenas) y la ampliación de diciembre: ¿entran al MVP como plazo por cliente? Los descuentos por pronto pago y términos especiales quedaron "para más adelante". | P10, P27 | Abierta |
| PA-06 | Facturas en disputa: el estado del cliente incluye "en disputa" (P13), pero marcarlas bien quedó para la segunda etapa (P27). ¿El MVP necesita al menos un marcador? | P13, P27 | Abierta |
| PA-07 | Lista de clientes exentos de bloqueo y de mensajes automáticos (unos 20 clientes antiguos y algunas cadenas): ¿quién la mantiene y cómo se registra? | P28, P30 | Abierta |
| PA-08 | Plantillas de mensajes: tono, texto, límite de intentos por cliente y qué pasa si el cliente responde. | P12, P24, P28 | Abierta |

## Tensiones entre respuestas (detectadas por el tutor)

| ID | Qué se contradice | Por qué importa | Estado |
|---|---|---|---|
| PA-09 | Facturas nuevas deben aparecer en 15 a 30 minutos (P18), pero la conexión con facturación puede ser por archivos de Excel (P20). | Con Excel manual no se cumple. Hay que decidir qué actualización diaria o frecuente es aceptable en el MVP. | Abierta |
| PA-10 | Notas de crédito quedan en la segunda etapa (P27), pero los saldos deben cuadrar con facturación desde el día 1 (P21) y las notas de crédito bajan el saldo (P9, P14). | Sin notas de crédito, los saldos no cuadran. Quizá deban entrar al menos por importación. | Abierta |
| PA-11 | Registrar cobros en ruta con foto queda en segunda etapa (P27), pero el MVP incluye el estado "pendiente de confirmar" y el vendedor registra cobros (P6, P12). | ¿Cómo entra en el MVP el cobro del vendedor? ¿Lo registra otra persona? | Abierta |
| PA-12 | La doble verificación al entrar queda en segunda etapa (P27), pero Carlos la pidió porque su usuario ve todo (P25). | Es un control de seguridad del usuario con más acceso. Revisar si se adelanta. | Abierta |
| PA-13 | El respaldo diario de la cartera por correo (P25) no aparece en la lista del MVP. | Es lo que le permite operar si el sistema cae. Además, un Excel con toda la cartera por correo es un riesgo de fuga (P25, punto 4). | Abierta |

## Dudas técnicas e investigación

| ID | Pregunta | A quién / cómo | Estado |
|---|---|---|---|
| PA-14 | ¿El sistema de facturación tiene API o exportaciones programables? ¿El export trae el CUFE? ¿Qué formato y qué campos? | Proveedor de facturación | Abierta |
| PA-15 | ¿Existe forma oficial de enviar WhatsApp automáticos (WhatsApp Business Platform)? Reglas, costos y consentimiento. | Agente `investigador` | Abierta |
| PA-16 | ¿Dónde se aloja la información? Carlos pidió saber dónde están sus datos. Implicaciones de alojar fuera de Panamá. | Decisión de arquitectura + `docs/investigacion-legal.md` | Abierta |
| PA-17 | Calendario de feriados de Panamá para vencimientos (si cae en domingo o feriado, pasa al siguiente día hábil). | Investigar y hacerlo configurable | Abierta |
| PA-18 | ¿El banco ofrece conexión directa o solo extractos PDF/Excel? ¿Cómo aparecen los pagos de Yappy? | Banco de Carlos (etapa 2) | Abierta |
| PA-19 | Acuerdo de nivel de servicio (SLA): tiempos de respuesta, aviso de incidentes, soporte. Carlos pidió que quede por escrito. | Carlos + contrato | Abierta |
| PA-20 | Cómo reducir la dependencia de una sola persona: documentación, tecnologías comunes, acceso al repositorio. | Decisión de proyecto (`docs/decisiones/`) | Abierta |

Las preguntas legales (retención, borrado de datos, consentimiento, CUFE) están en `docs/investigacion-legal.md`.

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

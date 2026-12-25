# Respuestas de validación de Carlos

Fecha: 2026-12-10

Fuente: respuesta de Carlos Mendoza a las preguntas abiertas PA-01 a PA-35 de `docs/preguntas-abiertas.md`. El texto se transcribe sin cambios.

---

Las respondo por grupos. Donde no sé, te digo a quién preguntar.

Reglas de plazo y cobro

PA-01: el plazo corre desde la entrega firmada. Si no hay fecha de entrega cargada, se usa la de la factura.
PA-02: que calcule y muestre el recargo solo para mí, pero que nunca lo cobre solo. Sale del MVP y queda apagado.
PA-05: plazo por cliente (15, 30, 45 o 60) sí entra al MVP. En diciembre cambio el plazo a mano. Pronto pago y términos de cadena quedan para después.
PA-28: son exactamente 3 compras de contado pagadas. Límite bajo: B/. 500. "Buen historial": más de 1 año sin atrasos de más de 15 días. Lo de "dos meses de compras" lo calcula el sistema como sugerencia y yo apruebo.
PA-29: deuda de más de 90 días y de más de B/. 2,000 pasa a revisión de abogado. Que el monto sea configurable.

Casos especiales

PA-03: sí, estado "sin identificar". El pago no cambia el estado de ningún cliente. Luis lo ve en una lista y, si pasa de 5 días, me avisa.
PA-21: el saldo a favor entra al MVP y se ve en pantalla. Luis lo aplica a mano y el sistema le sugiere la factura.
PA-22: el supervisor pide la anulación y solo yo anulo. Mientras tanto la factura queda "en revisión", congelada como una disputa.
PA-23: estado "incobrable", solo yo lo autorizo, con motivo. Sale de la cartera vencida normal y va a un reporte aparte para auditoría y contador. No se borra.
PA-24: si el reporte de facturación trae el estado anulada, que el sistema la marque con saldo cero. Si no lo trae, solo yo la marco. Eso se lo pregunto al proveedor.
PA-04 y PA-27: cargo por cheque devuelto de B/. 25, configurable. Luis lo registra. El sistema reabre la factura y propone el cargo y el paso a contado, y yo confirmo.
PA-06: sí, un marcador "en disputa" en el MVP, con motivo y quién lo puso. Lo ponen Rosa, Luis o el supervisor. Congela recordatorios y bloqueo para esa factura.

Recordatorios

PA-07: solo yo mantengo la lista de exentos, con motivo y fecha. Mis 20 clientes antiguos y las cadenas no reciben mensaje automático: los llama Rosa.
PA-08: trato de "usted", tono respetuoso. Máximo un mensaje cada 3 días por cliente. Si el cliente responde, se pausa y Rosa lo atiende. Rosa redacta los textos y yo los apruebo.
PA-30: aviso 3 días antes y el día del vencimiento. Después, a 1, 7 y 15 días de atraso. Casos "raros": exentos, disputas, saldos de más de B/. 2,000 y clientes con promesa vigente. Paso a automático cuando pase un mes sin ningún mensaje equivocado. Nada en feriados ni domingos.
PA-35: pausar: Rosa, Luis o yo. Gestionar usuarios y roles: yo. Importar desde Excel: Rosa, Luis o yo.

Permisos

PA-25: el supervisor ve a todos los vendedores de su equipo (hoy son todos) y sus datos de contacto, sin cédulas.
PA-26: "lo de ventas" son vencidos por vendedor, bloqueados y cartera de su equipo. No ve mi tablero financiero ni la proyección. Los cobradores ven vencidos y pagos pendientes, pero no los totales de la empresa.
PA-33: notas internas: yo, supervisor y cobradores. El vendedor no las ve. Comprobantes: Luis, yo y quien lo subió.
PA-34:
Exportar a Excel: supervisor y cobradores. Vendedor no.
Registrar gestiones: cobradores, vendedores (sus clientes), supervisor y yo.
Cobro en ruta: vendedor, Rosa, Luis y yo.
Confirmar y aplicar pagos: solo Luis (y yo de respaldo).
Nota de crédito hasta B/. 100: supervisor y yo.
Excepción de crédito: el vendedor la pide al supervisor, y este me la eleva.
Configurar reglas: solo yo.
Datos personales: el contador no los ve.
Revisar la lista de recordatorios: Rosa, y Luis si ella no está.

Datos y borrado

PA-31: el borrado real lo hace el proveedor, a pedido mío por escrito, y queda registrado. Ninguna persona mía lo ejecuta.
PA-32: historial de gestiones 3 años. Si el abogado dice otra cosa, se ajusta.

Tus contradicciones

PA-09: en el MVP acepto importar archivos 2 veces al día (8 a.m. y 1 p.m.). Los 15 a 30 minutos los exijo cuando haya conexión directa.
PA-10: las notas de crédito entran al MVP por importación, para que los saldos cuadren. Marcarlas bien con aprobación por monto queda para después.
PA-11: el vendedor registra el cobro en un formulario simple, sin foto. Luis lo confirma. La foto queda para después.
PA-12: adelántala. Doble verificación para mi usuario en el MVP.
PA-13: quiero el respaldo diario, pero con contraseña y solo a mi correo. No quiero un Excel suelto que pueda reenviarse.

Esto no lo sé yo

PA-14 (API de facturación) y PA-24 (anuladas): le pregunto al proveedor.
PA-18 (banco): se lo pregunto a mi ejecutivo.
PA-15, PA-16, PA-20: son tuyas. Solo te pido saber dónde quedan mis datos y poder acceder al código o a una copia si no sigues.
PA-17: feriados nacionales, y que yo pueda agregar fechas propias.
PA-19: caída en horario normal, respuesta en 4 horas. En quincena, en 1 hora. Aviso el mismo día.

---

## Segunda ronda

Fecha: 2026-12-10

Fuente: respuesta de Carlos Mendoza a PA-36, PA-37, PA-38, PA-39 y PA-40. El texto se transcribe sin cambios.

PA-36: comprobante del cobro en ruta sin foto

Ya usamos recibos de papel numerados. Que el vendedor anote en el formulario:

el número del recibo,
el medio de pago y el monto,
y si es cheque, el banco y el número del cheque.

El recibo en papel vuelve a la oficina con el depósito. Luis lo confirma comparando ambos. La foto, después.

PA-38: pago sin identificar a los 5 días

Tu idea me gusta: que avise el sistema automáticamente, a Luis y a mí a la vez. Que salga en mi tablero y también por correo. Luis sigue siendo quien lo resuelve, pero yo no quiero depender de que se acuerde de avisarme.

PA-39: un mensaje cada 3 días frente al calendario

Gana el límite de un mensaje cada 3 días. Es lo que protege la relación con el cliente. Entonces el calendario queda así:

3 días antes del vencimiento,
el día del vencimiento,
3 días después,
7 días después,
15 días después.

Todos están separados por 3 días o más. Que esas fechas sean configurables.

PA-37 y PA-40: confirmo

PA-37: no cobro recargos, así que no lo he definido. Que sea un parámetro apagado, con porcentaje y base. Cuando decida cobrarlo, te digo.
PA-40: sí, un interruptor que solo yo cambio. El criterio es un mes sin ningún mensaje equivocado.

---

## Tercera ronda

Fecha: 2026-12-10

Fuente: respuesta de Carlos Mendoza a PA-24, PA-25, PA-16, PA-32 y a las dos preguntas nuevas: PA-41 (mensaje equivocado) y PA-42 (domingo o feriado en los recordatorios). El texto se transcribe sin cambios.

PA-25: los "contactos" son los datos de los clientes (teléfono, correo, persona de contacto), no de los vendedores. El supervisor ve los clientes de los vendedores a su cargo, que hoy son todos. Si algún día hay otro supervisor, cada uno ve solo los de sus vendedores.
PA-24: si el reporte de facturación trae la factura como anulada, que el sistema la marque con saldo cero y deje el historial. Si no trae el estado, la marco yo a mano. Al proveedor le pregunto si el reporte incluye las anuladas.
Mensaje equivocado (nueva): lo puede reportar Rosa, Luis, el supervisor o el vendedor al que reclaman. Rosa o Luis lo registran con motivo (cliente equivocado, ya pagado, monto mal). Queda en el historial del cliente, y yo veo el conteo del mes.
Domingo o feriado (nueva): se corre al siguiente día hábil, siempre que queden al menos 3 días desde el último mensaje. Si no, se omite.
PA-16 y PA-32: no son mías. Las ve el abogado y tú.

---

## Cuarta ronda

Fecha: 2026-12-10

Fuente: respuestas de Carlos Mendoza a casos límite que dejó la ronda 3 (no tienen PA propia). El texto se transcribe sin cambios.

Mensaje corrido por domingo o feriado: los 3 días se cuentan desde el mensaje que realmente salió, no desde la fecha original.
Vencimiento en feriado: se corre una sola vez, al siguiente día hábil.
Llamadas: no cuentan. El límite es solo para mensajes. Las llamadas y visitas las decide Rosa.
Motivos de mensaje equivocado: lista inicial con esos tres, más "otro" con un texto libre.
Permiso de subir el extracto (M-41): lo confirmo. Solo Luis y yo.
SLA: "horario normal" es lunes a sábado, de 7 a.m. a 7 p.m. "Quincena" son del 14 al 16 y del 29 al 1. "Respuesta" es que alguien me conteste y empiece a trabajar. La solución puede tardar más.

---

## Quinta ronda

Fecha: 2026-12-10

Fuente: respuestas de Carlos Mendoza a dos casos que dejó la ronda 4: SLA fuera de horario y sábados (no tienen PA propia). El texto se transcribe sin cambios.

SLA fuera de horario: no pido guardia de noche. Lo que quiero es que, si el sistema cae fuera de horario o en domingo, esté funcionando antes de las 7 a.m. del siguiente día de operación, y que me avisen el mismo día. La respuesta de 4 horas y la de 1 hora en quincena valen solo dentro del horario.
Sábados: el sábado sí es día hábil para mí. Cobramos y despachamos. Un vencimiento que cae en sábado se cobra ese día, y los recordatorios pueden salir los sábados en el mismo horario de 8 a 6. Solo cuentan como no hábiles los domingos y feriados.

---

## Sexta ronda

Fecha: 2026-12-22

Fuente: respuesta de Carlos Mendoza a PA-55. El texto se transcribe sin cambios.

PA-55, respuesta de Carlos:

- ¿Ya autorizaron los mensajes? Nunca se lo pedimos por escrito. Les escribimos porque son clientes y ellos mismos nos dieron el número.
- ¿Hay constancia? No.
- ¿Quién la registra? Rosa y el supervisor. El vendedor pide el permiso en la visita y avisa a Rosa.
- Cómo arrancar en marzo: no quiero parar los recordatorios, pero prefiero hacerlo bien. Que los recordatorios salgan solo a los contactos con consentimiento registrado. A los demás los sigue llamando Rosa, como hoy. Si el abogado dice que hace falta, mandamos un primer mensaje a cada tienda pidiendo permiso.

---

## Séptima ronda

Fecha: 2026-12-23

Fuente: respuesta de Carlos Mendoza a PA-57, PA-58, PA-59 y PA-64. El texto se transcribe sin cambios.

PA-58, caídas: "Lo de 15 minutos era lo que yo quisiera. Lo que puedo aceptar es lo que ya dije: máximo 4 horas en horario normal y 1 hora en quincena. Con eso puedo trabajar con la hoja de Excel de respaldo."

PA-57, pagos en picos: "Los 44 son un día normal. En quincena, entre el 14 y el 16 y entre el 29 y el 1, se registran 70 a 90 pagos, porque un cliente paga varias facturas juntas. Diseñen para 90."

PA-59, pérdida de datos: "Un pago ya confirmado no se puede perder nunca. Lo que sí tolero perder es lo digitado en la última hora, si el sistema me avisa y Luis lo vuelve a digitar con el recibo en papel."

PA-64, subir a Must: "Sí, respuesta ante caídas, aviso de caída y aviso de filtración. Con datos reales no puedo arrancar sin eso. La retención de documentos depende del abogado."

### Séptima ronda, continuación

Fecha: 2026-12-23

Fuente: aclaraciones transmitidas por Emanuel; no es una transcripción literal de Carlos.

- Pago confirmado es el que confirma Luis. Lo digitado y sin confirmar se tolera perderlo, hasta 1 hora, si el sistema avisa. Los cobros en ruta se vuelven a digitar con el recibo en papel; las transferencias y Yappy, con la captura o el comprobante del banco.
- Los 44 pagos son el total diario, con abonos y pagos parciales. Los 25 a 30 son clientes distintos que pagan.

### Séptima ronda, cierre

Fecha: 2026-12-23

Fuente: aclaraciones y decisiones transmitidas por Emanuel; no es una transcripción literal de Carlos.

- Caídas en quincena durante el piloto: la meta es responder en 1 hora y, si no se logra, en 4 horas, con aviso inmediato a Carlos y un teléfono de contacto. El suplente es condición del contrato definitivo.
- Respaldo de la cartera: Carlos pide dos copias al día, una al mediodía, tras la importación de la 1 p. m., y otra en la noche, ambas a su correo.
- Pago confirmado: una transferencia que Luis registra y aplica él mismo cuenta como confirmada. Lo que registra Rosa o un vendedor queda pendiente hasta que Luis lo confirme.

---

## Octava ronda

Fecha: 2026-12-24

Fuente: respuesta de Carlos Mendoza sobre el uso de la cédula de los clientes. El texto se transcribe sin cambios.

"La uso para distinguir dos clientes con nombre parecido y para dársela al abogado en un cobro judicial. Los vendedores y los cobradores no la necesitan en pantalla. Que la vean solo Luis y yo."

### Octava ronda, continuación

Fecha: 2026-12-24

Fuente: respuestas transmitidas por Emanuel; no es una transcripción literal de Carlos.

- Archivos de Excel exportados: salen sin cédula y queda registrado quién exportó y cuándo. La clave en el archivo es deseable, no obligatoria para el MVP (Should).
- Aviso de una caída: por correo y por WhatsApp al número de Carlos.
- Aviso de una filtración: por llamada y por correo.
- Explicación escrita de una caída: dentro de 24 horas.
- Explicación escrita de una filtración: en el plazo que diga la ley. Se pregunta al abogado (L-11).

### Octava ronda, cierre

Fecha: 2026-12-24

Fuente: respuesta de Carlos Mendoza sobre el correo de los vendedores, transcrita por Emanuel. El texto se transcribe sin cambios.

"Todos tienen correo. Si alguno no, le creo uno de la empresa para el sistema."

### Octava ronda, segundo cierre

Fecha: 2026-12-24

Fuente: respuesta de Carlos Mendoza sobre quién escribe la cédula, transcrita por Emanuel. El texto se transcribe sin cambios.

"La cédula la ponemos Luis y yo, nadie más."

### Octava ronda, tercer cierre

Fecha: 2026-12-24

Fuente: respuestas de Carlos Mendoza sobre la ficha del cliente y los permisos pendientes, transmitidas por Emanuel.

Frase literal, transcrita sin cambios:

"Lo que Rosa o los cobradores corrigieron a mano en teléfono, WhatsApp y correo manda sobre el Excel. Nombre y RUC los manda la factura."

Lo que sigue lo transmitió Emanuel y no es una transcripción literal de Carlos:

- Teléfono, WhatsApp y correo del cliente los editan Rosa y los cobradores.
- Plazo y límite de crédito: solo el gerente.
- Nombre y RUC vienen de la factura; si hay error, lo corrige Luis.
- Cédula: Luis y el gerente.
- Consentimiento de WhatsApp: Rosa, el supervisor y el gerente.
- Disputa: Rosa la registra, el gerente la resuelve y el supervisor la sigue.
- Inactivar un cliente: solo el gerente, a propuesta de Luis o Rosa. Nada se borra.
- Notas internas: gerente, supervisor y cobradores.
- Revertir un pago aplicado: Luis, con motivo escrito. El gerente recibe el aviso y también puede hacerlo.

### Octava ronda, cuarto cierre

Fecha: 2026-12-24

Fuente: respuestas de Carlos Mendoza transmitidas por Emanuel; no es una transcripción literal de Carlos.

- Disputa: la ponen Rosa, Luis o el supervisor (como en PA-06); la resuelve el gerente.
- Crear un cliente a mano: Luis y el gerente.
- Dirección y persona de contacto: las editan Rosa y el supervisor. Vendedor asignado y ruta: solo el supervisor y el gerente.
- El gerente puede corregir todo en la ficha.
- Nombre o RUC mal en la factura: se corrige en la facturación. Mientras tanto Luis lo corrige en el sistema y, si el Excel trae otro valor, el sistema avisa al gerente sin pisar la corrección.
- Casilla vacía en el Excel: se conserva lo que había.

### Octava ronda, quinto cierre

Fecha: 2026-12-24

Fuente: respuestas de Carlos Mendoza transmitidas por Emanuel; no es una transcripción literal de Carlos.

- Luis puede llenar la dirección, el contacto, el vendedor y la ruta al crear un cliente, solo en la creación. Después, cada quien con su permiso.
- Al reimportar, en los demás datos, como la dirección, manda lo corregido a mano, igual que en el teléfono.

# Notas de la entrevista con el cliente

- **Cliente:** Carlos Mendoza, gerente de Distribuidora Istmo S.A. (caso ficticio de práctica)
- **Entrevistador:** Emanuel González
- **Banco de preguntas usado:** `docs/01-banco-de-preguntas.md` (31 preguntas, categorías A–H + cierre)
- **Fuente:** transcripción de las respuestas del cliente. Contiene solo lo que dijo Carlos. Las notas del tutor están en `docs/notas-tutor.md`, las dudas en `docs/preguntas-abiertas.md` y lo legal en `docs/investigacion-legal.md`.
- **Datos:** todas las cifras son aproximadas y ficticias. Nunca se agregan datos reales de clientes.

## Resumen de cifras clave

| Dato | Valor |
|---|---|
| Clientes (tiendas) activos | ~300 |
| Usuarios internos | 17 |
| Ventas a crédito al mes | ~B/. 320,000 |
| Facturas al mes | ~700 |
| Cartera total | ~B/. 380,000 |
| Cartera vencida | ~B/. 95,000 |
| Días promedio de cobro | 48 (plazo de 15 o 30) |
| Costo de financiamiento | ~B/. 1,400 al mes |
| Deuda incobrable (un cliente) | B/. 14,500 |
| Reclamos por pagos mal aplicados | 8 a 10 al mes |
| Inicio del piloto | inicios de marzo de 2027 |

---

## A. Contexto y objetivo

### 1. ¿Cuál es el problema principal que quieres resolver y por qué ahora?

El problema principal es que no tengo control de lo que me deben ni de cuándo me van a pagar. Vendemos a crédito a unas 300 tiendas. Mis dos cobradores llevan todo en Excel y escriben por WhatsApp uno por uno. Cuando una factura se vence, nadie me avisa a tiempo. Me entero cuando ya hay semanas de atraso, y para entonces el cliente ya hizo otros pedidos.

**¿Por qué ahora?**

- Crecimos. El año pasado casi duplicamos los clientes y los cobradores ya no dan abasto. Lo que funcionaba con 120 tiendas no funciona con 300.
- El flujo de caja nos aprieta. Les pagamos a nuestros proveedores a 30 días, pero a nosotros nos pagan en unos 48. Esa diferencia la financiamos con una línea de crédito del banco, y eso cuesta.
- Tuvimos un golpe. Un cliente grande nos dejó una deuda que no cobramos, y nos dimos cuenta tarde porque seguimos vendiéndole mientras no pagaba.

Si no ordeno esto, el crecimiento me va a ahogar en vez de ayudarme.

### 2. ¿Cómo lo resuelves hoy, paso a paso? ¿Puedes mostrarme un caso real reciente?

**Proceso actual**

1. Facturamos en nuestro sistema de facturación. Cada factura sale con su plazo, de 15 o 30 días según el cliente.
2. Rosa, una de mis cobradoras, pasa las facturas nuevas a un Excel, a mano. Una fila por factura.
3. Cada lunes ella revisa el Excel y mira cuáles están vencidas o por vencer.
4. Escribe por WhatsApp a cada cliente, uno por uno, con un mensaje que copia y pega.
5. El cliente paga por transferencia, Yappy, cheque o efectivo, a veces a un vendedor en ruta.
6. Luis, mi otro cobrador, revisa el banco y marca "pagado" en el Excel.
7. A fin de mes armo el reporte de cartera, también a mano.

**Caso real reciente: Minimarket El Progreso**

| Fecha | Qué pasó |
|---|---|
| 12 de noviembre | Factura #18734 por B/. 1,240.00, a 15 días. Vencía el 27 de noviembre. |
| 1 de diciembre | Rosa nota la factura vencida, cuatro días tarde, porque se le pasó el lunes anterior. |
| 2 de diciembre | Les escribe por WhatsApp. No contestaron. |
| 4 de diciembre | El vendedor los visita y les toma otro pedido por B/. 860. No sabía que tenían una factura vencida. |
| 5 de diciembre | El dueño dice que ya pagó, pero solo manda una captura de una transferencia de B/. 600. |
| 8 de diciembre | Luis confirma en el banco que llegaron B/. 600. Quedan B/. 640 pendientes, 12 días de atraso y un pedido nuevo despachado. |

En ese caso ningún sistema me avisó a tiempo, nadie sabía el saldo real y seguimos vendiendo.

**Seguimiento 1: cómo Luis sabe a qué factura corresponde un pago**

Honestamente, a ojo. Luis entra a la banca en línea y mira los movimientos del día. Cada transferencia trae un nombre y un monto:

- Si el nombre coincide con el del cliente y el monto con una factura, la marca como pagada.
- Si el nombre no coincide (por ejemplo, paga el dueño con su cuenta personal y la factura está a nombre de la sociedad), le escribe al cliente o le pregunta al vendedor.
- Si el cliente paga varias facturas juntas, o paga de menos, Luis adivina a cuáles se aplicó.

Hemos tenido pagos que se aplicaron a la factura equivocada y clientes que reclamaron que ya habían pagado. Los cheques y el efectivo que cobran los vendedores en ruta los reportan al final del día y tardan en llegar al Excel.

**Seguimiento 2: qué sistema de facturación usamos**

Un sistema de facturación que compramos hace unos ocho años a un proveedor local. De ahí salen las facturas, y también sacamos reportes de ventas y de cuentas por cobrar a Excel. No sé si tiene API ni si se puede conectar con otro sistema, eso tendría que preguntárselo al proveedor. Lo que sí sé es que lo que sale a Excel hoy lo copia Rosa a mano.

**Seguimiento 3: quién decide si se sigue vendiendo a un cliente con mora**

Nadie, formalmente. Existe una regla verbal: con más de 30 días de atraso no se vende. Pero no está escrita ni se hace cumplir:

- El vendedor casi nunca sabe el saldo del cliente. A veces le pregunta a Rosa por WhatsApp, cuando se acuerda.
- El supervisor de ventas puede frenar un pedido si se entera.
- Yo decido solo en los casos grandes, cuando alguien me avisa.
- Los vendedores cobran comisión por vender, no por cobrar. Es difícil que frenen una venta por su cuenta.

### 3. ¿Qué te cuesta hoy este problema (tiempo, dinero, clientes, errores)?

Las cifras son aproximadas, hechas a ojo, porque no las medimos.

**Dinero**

- Intereses. Vendemos a crédito unos B/. 320,000 al mes. Cobrar a 48 días en vez de 30 nos deja unos B/. 190,000 financiados con la línea de crédito del banco. Entre eso y el interés, serán unos B/. 1,400 al mes.
- Deuda incobrable. El cliente grande que mencioné nos dejó unos B/. 14,500 sin pagar.
- Cartera vencida. Hoy tenemos como B/. 95,000 vencidos, de una cartera total de unos B/. 380,000.

**Tiempo**

- Rosa y Luis dedican más de la mitad de la semana a pasar datos al Excel y a escribir por WhatsApp. Por eso no les queda tiempo para llamar a los clientes difíciles.
- Yo pierdo casi dos días al mes armando el reporte de cartera.

**Clientes**

- Hemos tenido unos 8 o 10 reclamos al mes, casi todos por pagos aplicados a la factura equivocada o por cobros de facturas ya pagadas.
- Un cliente bueno se molestó por eso y se pasó a otra distribuidora.

**Errores**

- Se nos pasan facturas vencidas. A veces las detectamos a las dos o tres semanas.
- Seguimos despachando a clientes con mora.

**Internos**

- Hay fricción entre ventas y cobranza: los vendedores dicen que les frenamos las ventas, y los cobradores dicen que los vendedores no cuidan el crédito.
- No puedo planificar las compras a proveedores porque no sé cuánto dinero me va a entrar el mes siguiente.

### 4. ¿Cómo sabrás que el proyecto funcionó? ¿Qué número o resultado tendría que cambiar?

Lo evaluaría con números que ya conozco, y le daría un plazo de prueba.

| Medida | Hoy | Meta a 6 meses |
|---|---|---|
| Días promedio de cobro | 48 | 35 o menos |
| Monto vencido | unos B/. 95,000 | menos de B/. 40,000 |
| Reclamos por pagos mal aplicados | 8 a 10 al mes | 2 o menos |
| Tiempo de mis cobradores en tareas manuales | más de la mitad de la semana | menos de una quinta parte |
| Reporte de cartera | 2 días a fin de mes | disponible cuando lo abra |
| Pedidos despachados a clientes bloqueados | frecuentes | ninguno sin mi autorización |

**Cómo lo juzgaría**

- A los 3 meses: si los días de cobro bajaron al menos a 42 y mis cobradores lo usan todos los días, sigo adelante con el proyecto.
- A los 6 meses: si logramos lo de la tabla, lo considero un éxito.
- Lo que me haría cancelarlo: que los cobradores lo dejen de usar y vuelvan al Excel, o que el sistema se caiga en días de cobro fuerte.
- El costo: tiene que ahorrarme más de lo que cuesta. Hablamos de precio cuando sepa qué incluye.

Estoy de acuerdo con avances constantes. Mi contacto del día a día sería Rosa, que es quien más lo va a usar. Yo reviso resultados y decido.

---

## B. Usuarios y roles

### 5 y 6. ¿Quiénes usarán el sistema y quiénes solo ven resultados? ¿Qué hace cada rol y qué no debería poder hacer?

> Nota de Emanuel: la pregunta 5 y la 6 se respondieron juntas; todo está en la respuesta a la 6.

Unos 17 usuarios por ahora. No tenemos cajeros como tal; lo más parecido es el vendedor en ruta, que a veces cobra efectivo o cheques.

**Gerente (Carlos)**

- Ve todo: cartera completa, dashboard, reportes, resultados por vendedor y por cliente.
- Autoriza excepciones de crédito (vender a alguien bloqueado).
- Configura las reglas (por ejemplo, los días de mora para bloquear).
- Es el único que puede condonar un saldo o anular una factura.

**Supervisor de ventas (1 persona)**

- Ve la cartera y el estado de crédito de todos los clientes y de su equipo de vendedores.
- Puede pedirme una excepción de crédito, pero no aprobarla.
- No configura reglas.

**Vendedores (unos 12)**

- Ven solo sus propios clientes: saldo, facturas vencidas y si el cliente está bloqueado o al día.
- Pueden registrar un cobro en ruta (efectivo o cheque), que queda pendiente hasta que Luis lo confirme.
- No ven los clientes de otros vendedores.

**Cobradores (Rosa y Luis)**

- Ven toda la cartera vencida.
- Registran gestiones de cobro: llamadas, mensajes, promesas de pago.
- Luis aplica los pagos a las facturas. Rosa no. Prefiero que quien gestiona el cobro no sea quien da por pagada una factura.
- Ninguno puede anular facturas ni perdonar saldos.

**Contador (externo)**

- Solo lectura de reportes y exportar. No modifica nada.

**Los clientes (las tiendas)**

- Hoy no usan nada. A futuro me gustaría que pudieran ver su estado de cuenta, pero no es prioridad.

**Algo que quiero sí o sí:** que quede registrado quién hizo cada cosa y cuándo: quién registró un pago, quién lo aplicó, quién cambió algo. Con los errores que hemos tenido, necesito poder rastrearlo.

### 7. ¿Qué nivel técnico tienen? ¿Desde qué dispositivos lo usarán?

**Oficina (gerente, supervisor, cobradores, contador)**

- Trabajan en computadoras de escritorio y laptops con Windows y Chrome.
- Rosa maneja bien Excel. Luis, a un nivel medio. Yo uso más el celular que la computadora para ver números, sobre todo en las noches.

**Vendedores en ruta (unos 12)**

- Usan su propio celular, casi todos Android y unos pocos iPhone.
- Lo que dominan es WhatsApp, las llamadas y Google Maps. Con aplicaciones complicadas se frustran rápido.
- Tienen plan de datos limitado y en algunas zonas del interior la señal falla.
- No tenemos presupuesto para comprarles equipos nuevos.
- Hoy mandan los pedidos por WhatsApp a la oficina.

### 8. ¿Quién decide, quién paga y quién se queja primero si algo falla?

**Quién decide.** Yo. Decido y firmo. Antes de cerrar algo importante consulto a dos personas: a Rosa, porque es quien más lo va a usar, y a nuestro supervisor de ventas, porque su equipo es el más difícil de convencer.

**Quién paga.** La empresa, y lo apruebo yo. Si el costo se sale de lo que tengo previsto, lo hablo con mi socio antes de aceptar.

**Quién se queja primero si algo falla**

- Si el sistema no abre o va lento: Rosa y Luis, en el momento, porque lo usan todo el día. Me escriben por WhatsApp.
- Si el vendedor no ve el saldo del cliente: el vendedor se lo dice al supervisor, que me avisa a mí.
- Si un cliente recibe un cobro equivocado (por una factura que ya pagó, o con un monto mal): el cliente llama directamente a su vendedor o a mí, y esa queja es la que más me duele. Un cobro mal enviado daña la relación con una tienda.

**Lo que más me preocupa.** Que un mensaje automático salga mal y no podamos pararlo a tiempo. Y que el sistema falle justo en quincena o fin de mes, cuando más lo necesitamos.

**Soporte.** No tenemos personal de sistemas. Tenemos a una persona externa que nos ve las computadoras. Si algo falla, necesito saber a quién llamar y cuánto tarda en responder.

---

## C. Procesos y reglas de negocio

### 9. ¿Cuáles son los pasos del proceso, desde que empieza hasta que termina?

1. **Pedido.** El cliente le hace el pedido al vendedor. Los vendedores lo mandan por WhatsApp a la oficina.
2. **Aprobación de crédito.** No hay un paso formal. Si el cliente ya compra a crédito, se despacha. Solo en los clientes nuevos pasa por mí.
3. **Facturación.** En la oficina se emite la factura en nuestro sistema de facturación, con el plazo del cliente (15 o 30 días).
4. **Despacho y entrega.** El camión entrega, y el cliente firma la guía de entrega. La guía vuelve a la oficina.
5. **Registro en el Excel.** Rosa copia la factura al Excel, con cliente, monto, fecha y plazo. Lo hace por lotes, a veces con un día o dos de retraso.
6. **Seguimiento semanal.** Cada lunes, Rosa revisa el Excel y mira qué está vencido. No hay aviso previo al vencimiento; solo cobramos cuando ya venció.
7. **Gestión de cobro, según los días de atraso.**
   - 1 a 15 días: WhatsApp de Rosa.
   - 16 a 30 días: llamada de Rosa. Si el cliente promete pagar en una fecha, lo anota en el Excel o se queda en el chat de WhatsApp.
   - 31 a 60 días: el vendedor visita al cliente y yo me entero. Aquí aplica la regla verbal de no vender.
   - Más de 60 días: una carta formal que firmo yo. Si pasa de 90 días y es mucho dinero, lo evaluamos con un abogado. Pasa pocas veces.
8. **Pago.** El cliente paga por transferencia, Yappy, cheque o efectivo. El efectivo y los cheques los puede recibir el vendedor en ruta.
9. **Confirmación y aplicación.** Luis revisa el banco, identifica el pago, lo aplica a la factura y la marca como pagada en el Excel.
10. **Casos especiales.** Si el cliente devuelve mercadería o reclama algo, la oficina emite una nota de crédito. Eso baja el saldo, pero el Excel no siempre se actualiza.
11. **Cierre de mes.** Armo el reporte de cartera a mano, con el Excel y los reportes del sistema de facturación.

### 10. ¿Qué reglas o políticas se aplican? ¿Hay excepciones?

Algunas reglas están escritas, otras viven en mi cabeza.

**Crédito**

- Cliente nuevo: las primeras compras son de contado. Después de unas tres compras, puede pasar a crédito con un límite bajo. Lo apruebo yo.
- Plazo: 15 días para la mayoría. 30 días solo para clientes con más de un año y buen historial.
- Límite de crédito: lo manejo por costumbre, más o menos el equivalente a dos meses de compras del cliente. No está en el sistema.
- Desde cuándo corre el plazo: desde la fecha de la factura. Pero a veces el camión entrega uno o dos días después y el cliente reclama que le descontamos días.

**Bloqueo de ventas**

- Con más de 30 días de atraso, no se vende.
- Excepción: yo puedo autorizar un pedido si el cliente me da una promesa de pago por escrito.

**Pagos**

- Se aplican primero a la factura más antigua, salvo que el cliente indique otra.
- Aceptamos abonos (pagos parciales).
- Si un cheque rebota, el cliente paga un cargo y pasa a pagar de contado.

**Excepciones que complican todo**

- Clientes grandes (cadenas): tienen términos negociados de 45 o 60 días.
- Pronto pago: a algunos clientes grandes les damos un 2% de descuento si pagan dentro de los primeros 8 días.
- Diciembre: ampliamos el plazo a los clientes buenos, porque venden más y pagan más tarde.
- Facturas en disputa: se "congelan" hasta resolver el reclamo. Hoy no se marcan de ninguna manera, solo se acuerdan Rosa o el vendedor.
- Recargos por mora: decimos que existen, pero nunca los cobramos.
- Condonar o anular: solo yo.
- Vencimiento en domingo o feriado: se cobra el siguiente día hábil.

### 11. ¿Qué pasa cuando algo sale mal o se sale del proceso normal?

Esto es lo que pasa hoy cuando algo se sale del flujo normal:

**Pago que no se puede identificar.** Llega una transferencia con un nombre que no coincide con ningún cliente. Luis lo deja anotado aparte y pregunta por WhatsApp a los vendedores y a Rosa. A veces tarda días en aclararse, y mientras tanto el cliente figura como moroso aunque ya pagó.

**Pago de más, o duplicado.** Pasa poco. Si alguien paga dos veces, se deja como saldo a favor y se aplica en la siguiente factura. Hoy eso se lleva de memoria.

**Cheque devuelto.** Luis me avisa. Se vuelve a abrir la factura, el cliente paga un cargo y pasa a pagar de contado.

**Cobro equivocado a un cliente.** El cliente reclama que ya pagó. Rosa revisa el Excel y el banco. Si se equivocó, se le pide disculpas por WhatsApp. Es lo que más me incomoda.

**Mercadería devuelta o dañada.** La oficina emite una nota de crédito, que baja el saldo. Pero el Excel a veces no se actualiza y seguimos cobrando el monto original.

**Factura con error (monto o cliente equivocado).** Se anula y se emite otra. Solo yo puedo anular. Cuando se anula, el Excel queda con la fila vieja si Rosa no se da cuenta.

**Entrega fallida.** Si el camión no entrega o el cliente rechaza el pedido, la factura queda emitida y el plazo corre igual. Hay que anularla o ajustarla a mano.

**Cobros en ruta que no llegan.** Alguna vez un cobro en efectivo se reportó tarde o con diferencia. Por eso quiero que quede pendiente hasta confirmarse.

**El cliente desaparece o cierra.** Se agota el escalamiento y llega a carta formal o abogado. Se da por perdida la deuda cuando yo la autorizo.

**Si el sistema falla.** Hoy no hay sistema nuevo; si esto llegara a caerse, no puedo quedarme sin ver mi cartera. Necesito poder sacar la información a Excel para seguir trabajando.

### 12. ¿Qué aprobaciones o validaciones hacen falta y quién las da?

**Aprobaciones**

| Qué | Quién aprueba |
|---|---|
| Pasar a un cliente nuevo a crédito y fijar su límite | Gerente |
| Subir el límite de crédito o cambiar el plazo de un cliente | Gerente |
| Vender a un cliente bloqueado por mora (excepción) | Gerente, con promesa de pago por escrito |
| Nota de crédito hasta B/. 100 | Supervisor de ventas |
| Nota de crédito de más de B/. 100 | Gerente |
| Anular una factura o condonar un saldo | Solo el gerente |
| Cheque devuelto: qué hacer con ese cliente | Gerente |
| Promesa de pago a más de 30 días | Gerente |

**Validaciones (controles automáticos o de revisión)**

- Antes de despachar: que el cliente no esté bloqueado y que el pedido no pase de su límite de crédito.
- Cuando se registra un pago: que el monto no sea mayor al saldo, y que traiga el comprobante.
- Cobros que recibe un vendedor en ruta: quedan "pendientes de confirmar" hasta que Luis los vea en el banco o en el depósito. Hasta entonces no cuentan como pagados.
- Recordatorios a clientes: al inicio quiero que Rosa revise la lista antes de que salgan. Cuando veamos que funciona bien, que los casos normales salgan solos y solo los casos raros pasen por revisión.
- Que nadie apruebe lo suyo: quien pide una excepción no debe ser quien la aprueba.

---

## D. Datos

### 13. ¿Qué información entra, cuál se genera y cuál debe salir (reportes)?

**Lo que entra**

- **Clientes:** nombre o razón social, RUC o cédula, dirección, zona o ruta, vendedor asignado, teléfono de WhatsApp, correo, persona de contacto, plazo y límite de crédito.
- **Facturas:** número, fecha, cliente, vendedor, monto con impuesto, plazo y fecha de entrega.
- **Notas de crédito:** número, factura a la que afectan, monto y motivo.
- **Pagos:** fecha, monto, medio de pago (transferencia, Yappy, cheque, efectivo), número de referencia, foto del comprobante y quién lo registró.

**Lo que el sistema debería generar solo**

- Saldo por factura y por cliente.
- Días de atraso y antigüedad de cada deuda (0 a 15, 16 a 30, 31 a 60, 61 a 90, más de 90 días).
- Estado de cada cliente: al día, con mora, bloqueado, en disputa.
- A qué facturas se aplicó cada pago.
- Historial de gestiones: mensajes enviados, llamadas, promesas de pago.
- Un registro de quién hizo qué y cuándo.
- Cuánto tarda cada cliente en pagar, en promedio, para distinguir a los buenos pagadores.
- Una proyección de cuánto dinero debería entrar la próxima semana y la próxima quincena.

**Lo que tiene que salir (reportes)**

1. Cartera por antigüedad: el más importante, para mí y para el contador.
2. Estado de cuenta de un cliente, para mandarlo por WhatsApp o imprimirlo.
3. Vencidos por cobrador y por vendedor.
4. Pagos pendientes de confirmar (para Luis).
5. Clientes bloqueados y las excepciones que autoricé.
6. Proyección de cobros por semana.
7. Facturas en disputa y reclamos.
8. Días promedio de cobro, mes a mes (mi métrica de éxito).
9. Archivo de Excel de pagos aplicados y notas de crédito, para mi contador.
10. Un tablero para mí, con total por cobrar, total vencido, porcentaje vencido, días promedio de cobro y los diez clientes que más deben.

**Lo que no necesito:** contabilidad completa ni cálculo de impuestos. De eso se encarga mi contador y mi sistema de facturación.

### 14. ¿Dónde vive esa información hoy y en qué formato? ¿Qué tan limpia está?

La información está repartida en seis lugares y no está igual de limpia en todos.

**1. Sistema de facturación**

- Qué tiene: clientes con datos fiscales, y todas las facturas de unos 8 años.
- Formato: reportes que exportan a Excel.
- Calidad: es lo más confiable. Los montos y las fechas casi siempre están bien. Pero los teléfonos y correos están desactualizados, y hay unos 15% de clientes sin RUC cargado.

**2. El Excel de Rosa (cobranza)**

- Qué tiene: lo que se debe y el seguimiento.
- Formato: un archivo con una pestaña por mes.
- Calidad: regular. Las fechas están escritas de varias maneras (algunas como texto), se fueron agregando columnas con el tiempo y el estado se marca con colores (rojo es vencido), sin una columna de estado. A veces los saldos no coinciden con los del sistema de facturación, sobre todo por las notas de crédito que no se anotaron.

**3. Pagos**

- Qué tiene: movimientos del banco, que se descargan en PDF o Excel.
- Dónde más: las capturas de comprobantes están en los chats de WhatsApp, y los recibos de efectivo y cheques, en papel o en fotos en el celular del vendedor.
- Calidad: baja para efectos de buscar. No hay una lista única.

**4. Teléfonos y contactos**

- Están en los celulares de los vendedores y en el Excel de Rosa. No hay una lista central.

**5. Promesas de pago y gestiones**

- Están en los chats de WhatsApp de Rosa. No están estructuradas.

**6. Límites de crédito**

- Están en mi cabeza y en un Excel mío, desactualizado.

**Problemas de calidad que conozco**

- Clientes duplicados escritos distinto ("Minimarket El Progreso" y "Mini Market Progreso").
- Direcciones imprecisas, con referencias como "frente a la iglesia".
- Teléfonos que ya no funcionan.

**Para arrancar.** No hace falta migrar los ocho años. Me alcanza con:

- las facturas pendientes,
- los pagos de los últimos 12 meses, para calcular cómo paga cada cliente,
- y que el día que empecemos, el saldo de cada cliente cuadre con el del sistema de facturación.

Rosa puede darte los archivos. Para el sistema de facturación, habría que pedírselo al proveedor.

### 15. ¿Cuánto tiempo hay que conservar los datos y quién puede borrarlos?

**Cuánto tiempo conservar.** Mi contador dice que los documentos de facturación y de pagos hay que guardarlos varios años. Creo que son 5, y por si acaso preferiría 7. No estoy seguro, así que confírmalo con él o con la ley.

| Tipo de dato | Cuánto tiempo |
|---|---|
| Facturas, pagos, notas de crédito y comprobantes | Mínimo 5 años, mejor 7 |
| Historial de gestiones (mensajes, llamadas, promesas) | Unos 2 o 3 años, por si hay una disputa |
| Registro de quién hizo qué | El mismo tiempo que lo que audita |
| Clientes que dejan de comprar | Se marcan como inactivos, no se borran |

**Quién puede borrar**

- En el día a día, nadie borra nada. Las cosas se anulan o se inactivan, y queda el rastro. Solo yo puedo anular.
- Borrar de verdad (eliminarlo del sistema) solo debería hacerlo un administrador, a pedido mío y por una razón clara, como un requerimiento legal. Ni cobradores ni vendedores.
- Si un cliente me pide que borre sus datos personales, no sé qué corresponde hacer. Habría que revisarlo.

**Si dejo de usar el servicio.** Quiero que me entreguen todos mis datos en un archivo que pueda abrir (Excel o CSV), y que después los borren de sus servidores. Mis datos son míos.

---

## E. Volumen y escala

### 16. ¿Cuántos usuarios, clientes y transacciones hay hoy? ¿Cuántos habrá en 1 y 3 años?

Cifras de la empresa de Carlos, aproximadas.

| | Hoy | En 1 año | En 3 años |
|---|---|---|---|
| Clientes (tiendas) activos | unos 300 | unos 450 | unos 800 |
| Usuarios internos | 17 | unos 20 | unos 30 |
| Facturas al mes | unas 700 | unas 1,100 | unas 2,500 |
| Pagos al mes | unos 550 | unos 900 | unos 2,000 |
| Mensajes de cobro al mes | unos 1,500 (a mano) | sin dato | sin dato |

### 17. ¿Hay picos (quincena, fin de mes, temporadas)? ¿Qué tan altos?

**Los picos.** Cerca del 40% de los pagos llegan en cinco días: alrededor del 15 y del 30, cuando las tiendas cobran. Un día normal recibimos unos 25 o 30 pagos. En esos días pasamos de 70 a 90.

**Otras empresas, si esto se vuelve un producto.** Conozco a tres o cuatro dueños de distribuidoras que tienen el mismo problema. No sé cuántas más habría. De cada una te daría un tamaño parecido al mío, o menor.

### 18. ¿Cuánto retraso es aceptable en una respuesta o un proceso?

**Cuando alguien espera frente a la pantalla**

- Vendedor consultando el saldo de un cliente: en 2 o 3 segundos. Si tarda más de 5, se frustra y vuelve a preguntarle a Rosa por WhatsApp. Está frente al cliente.
- Pantallas de la oficina (buscar un cliente, ver la cartera): unos 2 segundos.
- Registrar un pago: que la confirmación sea inmediata.
- Dashboard y reportes: hasta 10 segundos está bien. Un reporte grande puede tardar hasta un minuto, siempre que me muestre que está trabajando.

**Datos que vienen de afuera**

- Facturas nuevas: que aparezcan en el sistema en máximo 15 o 30 minutos. No hace falta al segundo, pero tampoco al día siguiente como hoy.
- Bloqueo de un cliente: debe estar activo antes del siguiente pedido. Si se bloquea por la mañana, que a mediodía ya se vea.

**Recordatorios a los clientes**

- No necesitan salir al segundo. Un retraso de unas horas está bien.
- Lo importante es la hora a la que salen: dentro de horario normal, de 8 a.m. a 6 p.m., y no en domingo.

**Si el sistema se cae**

- En horario normal, que no pase de una hora.
- En quincena y fin de mes, casi nada: unos 15 minutos como máximo.
- Lo necesito disponible de lunes a sábado, de 7 a.m. a 7 p.m.
- Si se cae, no puedo perder ningún pago registrado. Como mucho, lo de la última hora.

### 19. En un producto multiempresa: ¿cuántas organizaciones esperas y qué tan distintas son entre sí?

Yo no soy el dueño de ese negocio, pero te cuento lo que sé de los colegas que me han preguntado por esto.

**Cuántas.** Conozco a tres o cuatro dueños de distribuidoras con el mismo problema. Más allá de eso, no sé. Podría haber interés en otros rubros que venden a crédito, como ferreterías o distribuidoras de bebidas, pero eso es especulación mía.

**Qué tan distintas son**

- Tamaño: desde empresas con unos 50 clientes hasta alguna con más de 1,000.
- Plazos: hay quienes dan 8 días y quienes dan 60. Las reglas de bloqueo también cambian: algunos no bloquean a nadie.
- Sistema de facturación: no usan el mismo que yo. Cada uno tiene el suyo. Algunos ni siquiera tienen uno formal y facturan desde una hoja de cálculo.
- Cómo cobran: unos tienen cobradores en la calle, otros solo oficina. Algunos prefieren el correo antes que WhatsApp.
- Medios de pago: casi todos usan transferencia, pero cambia el uso del efectivo, los cheques y Yappy.

**Algo que me importa mucho.** Algunas de estas empresas son competidoras mías y venden a los mismos clientes. Ni de broma quiero que otra distribuidora pueda ver mis clientes, mis saldos o mis condiciones. Si esto se comparte, mis datos tienen que estar completamente separados de los de ellos.

**Como cliente piloto.** Espero un trato especial por ayudarte a construirlo. Eso lo hablamos más adelante.

---

## F. Integraciones y entorno técnico

### 20. ¿Con qué sistemas, herramientas o canales debe conectarse?

**Imprescindibles**

1. **Sistema de facturación**
   - Necesito que las facturas, clientes y notas de crédito pasen de ahí al sistema nuevo, sin que Rosa las copie a mano.
   - Por ahora basta con que el nuevo lea de ahí. No quiero que escriba nada en mi sistema de facturación.
   - Si solo se puede con archivos de Excel, está bien.
2. **WhatsApp**
   - Es el canal principal para avisar a los clientes. Hoy se usa el número de la empresa en el celular de Rosa, con la aplicación normal.
   - No sé si existe una forma "oficial" de automatizarlo.

**Importantes**

3. **El banco**
   - Hoy Luis descarga el extracto en PDF o Excel.
   - Si pudiera subir ese archivo y el sistema me propusiera a qué factura corresponde cada pago, ya sería una gran ayuda. Luego Luis lo confirma. No sé si mi banco ofrece conexión directa.
   - Los pagos por Yappy me aparecen en el extracto como cualquier otro movimiento.
4. **Excel**
   - Poder importar y exportar es clave: mi contador y yo vivimos en Excel.

**Después**

5. **Correo electrónico:** como canal secundario, para clientes que lo prefieran. Usamos correo con el dominio de la empresa.
6. **Contabilidad:** mi contador usa su propio programa. No necesito integración directa, solo la exportación a Excel.
7. **Link de pago:** a futuro, que el cliente pueda pagar desde un enlace. No es prioridad.
8. **Portal para clientes:** también a futuro.

### 21. ¿Hay que migrar datos existentes? ¿De dónde y quién los entrega?

Sí, hay que migrar, pero no todo.

| Qué | De dónde | Quién lo entrega |
|---|---|---|
| Clientes (datos fiscales, plazo) | Sistema de facturación | El proveedor del sistema, o Rosa con un reporte a Excel |
| Facturas pendientes y notas de crédito | Sistema de facturación | Igual que arriba |
| Saldos y gestiones actuales (promesas, notas) | Excel de Rosa | Rosa |
| Pagos de los últimos 12 meses | Extractos del banco y Excel de Rosa | Luis |
| Teléfonos y correos de los clientes | Celulares de los vendedores y Excel | El supervisor de ventas los reúne |
| Límites de crédito y términos especiales (cadenas) | Mi Excel y mi cabeza | Yo |

**Cómo debería hacerse**

- Fecha de corte: me gustaría arrancar a inicio de mes, después de cerrar el mes anterior, para que los saldos cuadren. Y que no sea en quincena.
- Limpieza antes de cargar: los clientes duplicados los resuelven Rosa y el supervisor. Les tomaría como una semana.
- Cómo sé que quedó bien: el saldo total y el saldo de cada cliente tienen que cuadrar con mi sistema de facturación. Las diferencias las revisan Rosa y Luis antes de arrancar.
- Corrida en paralelo: durante el primer mes seguiría con el Excel, por si algo falla.
- Quién da el visto bueno final: yo, después de que Rosa y Luis confirmen.

### 22. ¿Existe alguna tecnología obligatoria o prohibida?

No soy técnico, así que no tengo una tecnología favorita. Pero sí tengo condiciones.

**Obligatorio**

- Que funcione en Chrome, en Windows y en Android, sin instalar nada en cada computadora o celular.
- Que no reemplace mi sistema de facturación. Se conecta a él, no lo sustituye.
- Que esté en español, con montos en balboas (dólares) y fechas en formato día/mes/año.
- Que use hora de Panamá. Los recordatorios y las fechas de vencimiento no pueden correrse por una zona horaria.

**Prohibido o que no quiero**

- Nada que tenga que instalarse en el servidor de mi oficina. Prefiero que esté en internet, pero quiero saber dónde están guardados mis datos.
- Nada que me obligue a comprar equipos nuevos.
- Nada que automatice WhatsApp de una forma que pueda hacer que me bloqueen el número de la empresa. Es mi herramienta de trabajo.
- Que dependa de una sola persona. Quiero poder conseguir a otro programador si usted algún día no puede seguir. Por eso prefiero tecnologías comunes y bien documentadas, no cosas raras.

**Sobre la inteligencia artificial.** Me dijeron que usted usa herramientas de IA para programar. Eso me parece bien. Pero no quiero que datos reales de mis clientes (nombres, teléfonos, saldos) se envíen a esos servicios mientras lo desarrolla.

**Lo demás.** Elija usted lo que considere mejor y me explica por qué.

---

## G. Seguridad, privacidad y cumplimiento

### 23. ¿Qué datos son sensibles y quién puede verlos?

**1. Lo que le debe cada cliente y sus condiciones**

- Saldos, plazos, límites de crédito y descuentos especiales.
- Si un competidor viera esto, sabría cómo trato a mis clientes.
- Quién puede verlo: yo y el contador, todo. El supervisor, la cartera de su equipo. Cada vendedor, solo sus propios clientes. Los cobradores, lo vencido y lo que necesitan para cobrar.

**2. Datos personales de los clientes**

- Nombres de los dueños, teléfonos, correos, cédulas, RUC y direcciones.
- Quién puede verlos: quien los necesite para su trabajo (cobradores, vendedores de su ruta). Nadie de fuera.

**3. Información financiera de mi empresa**

- La cartera total, el monto vencido, la proyección de cobros y los reportes.
- Quién puede verlos: yo y el contador. El supervisor, lo de ventas. Los demás no.

**4. Información del banco**

- Los extractos con los movimientos de la empresa.
- Quién puede verlos: Luis y yo.
- No quiero que el sistema guarde claves del banco ni números de tarjeta. Para eso no hay motivo.

**Otras cosas delicadas**

- Las notas internas sobre un cliente ("es conflictivo", "paga mal") no deben poder verlas los clientes ni nadie de fuera.
- Los comprobantes en foto pueden traer una cédula o datos personales. No cualquiera debería abrirlos.
- La lista de morosos es delicada. Un cliente nunca debe poder ver saldos o mensajes de otro.
- El registro de auditoría (quién hizo qué): solo yo.

**Quién de afuera puede ver mis datos.** El proveedor del sistema (usted) no debería ver mis datos de clientes salvo que yo lo autorice para arreglar algún problema. Y si lo hace, quiero que quede registrado.

### 24. ¿Qué leyes, normas o auditorías aplican?

No soy abogado, así que te digo lo que conozco.

- **La DGI (impuestos):** emitimos factura electrónica a través del proveedor de nuestro sistema de facturación. Mi contador se encarga de las declaraciones y me dice que hay que guardar los documentos por varios años.
- **Auditoría externa:** una vez al año, los auditores revisan la cartera por cobrar y cuánto damos por perdido. Les doy el reporte de antigüedad que hoy armo a mano.
- **El banco:** para la línea de crédito me piden cada cierto tiempo un reporte de cartera por antigüedad. Si ese reporte sale mal o tarde, me complica la línea.
- **Datos personales:** me dijeron que existe una ley de protección de datos, pero no sé qué exige.
- **WhatsApp:** tiene sus propias reglas de uso, y no quiero perder mi número.
- **Reglas para cobrar:** no sé si hay alguna. Yo quiero cobrar con respeto: nada de mensajes de madrugada ni de acoso.

> Lo que se investigó sobre estas leyes está en `docs/investigacion-legal.md`.

### 25. ¿Qué pasaría si el sistema se cae un día o se filtran los datos?

**Si el sistema se cae un día**

- En un día normal sería molesto. Mis cobradores no verían la cartera, los vendedores no sabrían el saldo de nadie y los recordatorios no saldrían.
- En quincena sería grave. Llegan de 70 a 90 pagos en un día y quedarían sin registrar. Al día siguiente habría confusión sobre quién pagó, y podríamos mandar cobros a clientes que ya pagaron.
- Lo que haría falta para sobrevivir un día así:
  - Que cada mañana me llegue por correo un archivo con la cartera del día, para poder trabajar aunque el sistema falle.
  - Que me avisen ustedes primero, no que yo me entere porque Rosa me llama.
  - Que después me expliquen qué pasó y qué van a hacer para que no se repita.

**Si se filtran los datos.** Lo que más temo, en orden:

1. Que un competidor vea mis clientes, mis saldos y mis condiciones. Eso me haría un daño comercial serio.
2. Que mis clientes se enteren de que sus datos salieron. Perdería su confianza y probablemente a algunos.
3. Que alguien entre con la clave de un empleado. Pasa más de lo que se cree.
4. Los casos pequeños: un mensaje de cobro enviado al cliente equivocado, o un Excel con la cartera reenviado por WhatsApp a quien no debía.

**Lo que esperaría**

- Que me avisen el mismo día que lo descubran, no semanas después.
- Que me digan qué datos fueron, de quién, y qué tengo que hacer yo.
- Que quede por escrito en el contrato quién responde por qué.
- Para mi usuario, que haya doble verificación al entrar, porque ve todo.

Si pasara algo grave y me ocultaran información, dejaría de usar el sistema.

---

## H. Restricciones, riesgos y futuro

### 26. ¿Cuál es el presupuesto, la fecha límite y quién aprueba cambios de alcance?

**Presupuesto.** No tengo un monto fijo, porque nunca compré algo así. Mi criterio es simple: tiene que costarme menos de lo que me ahorra. Solo en intereses del banco pierdo unos B/. 1,400 al mes, sin contar las horas de mi gente. Una cuota mensual de unos B/. 200 a 300 me parecería razonable por algo que funcione bien. Lo veo mejor como pago mensual que como un gran pago inicial.

**Condiciones como cliente piloto**

- Sin pago inicial.
- Un precio reducido el primer año, a cambio de darte retroalimentación constante.
- Después hablamos del precio normal.

**Fecha límite.** Me gustaría empezar el piloto a inicios de marzo, con el cierre de febrero ya hecho. Para eso necesitaría ver una primera versión utilizable unas semanas antes. Avances cada dos semanas, como te dije.

**Quién aprueba cambios de alcance.** Yo. Rosa, Luis y el supervisor me pueden pedir cosas, pero las decisiones pasan por mí. Antes de aprobar un cambio quiero saber qué cuesta y cuánto retrasa. No quiero sorpresas. Si un cambio es necesario para que el sistema funcione, lo acepto. Si es un "sería lindo tener", lo dejamos para después.

### 27. ¿Qué es lo mínimo que debe tener la primera versión y qué puede esperar?

**Tiene que estar sí o sí (primera versión)**

1. Que cada empresa vea solo sus datos (separación total).
2. Importar clientes y facturas pendientes desde Excel, con un aviso claro de los errores.
3. Registrar pagos y aplicarlos a una o varias facturas, con abonos parciales. Con los estados "pendiente de confirmar" y "aplicado".
4. Saldo y estado de cada cliente: al día, con mora o bloqueado, y su antigüedad.
5. Reporte de cartera por antigüedad, con exportación a Excel.
6. Consulta de saldo en el celular para el vendedor, solo con sus clientes.
7. Usuarios y permisos según los roles que te di.
8. Regla de bloqueo configurable por días de mora, con excepción autorizada por mí.
9. Recordatorios de cobro antes y después del vencimiento, con revisión previa de Rosa, botón de pausa, y solo en horario de 8 a 6, sin domingos.
10. Historial de gestiones (promesas de pago).
11. Registro de quién hizo qué.
12. Un tablero sencillo para mí: total por cobrar, total vencido, días promedio de cobro y los diez que más deben.

**Puede esperar a una segunda etapa**

- Subir el extracto del banco con sugerencias de a qué factura corresponde cada pago.
- Registrar cobros en ruta con foto desde el celular.
- Notas de crédito y facturas en disputa bien marcadas.
- Correo como segundo canal.
- Proyección de cobros.
- Doble verificación al entrar.

**Para más adelante**

- Descuento por pronto pago, términos especiales por cadena y recargos por mora.
- Portal para clientes y link de pago.
- Conexión directa con mi sistema de facturación y con el banco.
- Que los vendedores trabajen sin conexión.

**Lo que no quiero que hagan:** contabilidad, emitir facturas o calcular impuestos.

**Un recorte posible.** Si la conexión oficial con WhatsApp se complica, me sirve que el sistema arme la lista y el mensaje listos y que Rosa los envíe con un clic. Eso me quita el 80% del trabajo.

### 28. ¿Qué es lo que más te preocupa o lo que podría hacer fracasar el proyecto?

De la más fuerte a la menos fuerte:

1. **Que mi gente no lo use.** Si Rosa o los vendedores lo ven difícil, vuelven al Excel y al WhatsApp, y habré pagado por nada. Con los vendedores me preocupa más: ellos cobran por vender, no por cobrar.
2. **Que un mensaje salga mal.** Un cobro por una factura ya pagada, o un mensaje a la tienda equivocada. Eso daña una relación de años.
3. **Que dependa de una sola persona.** Usted está solo en esto. ¿Qué pasa si se enferma, si consigue otro trabajo o si no tiene tiempo? Si mi cobranza queda en manos de alguien que ya no está, estoy peor que ahora.
4. **Los datos sucios al empezar.** Si los saldos no cuadran el primer día, nadie va a confiar en el sistema, y esa primera impresión no se recupera.
5. **Que el proveedor de mi sistema de facturación no colabore.** Si no me da las exportaciones, o cambian el formato, todo se detiene.
6. **Que me prometan mucho y entreguen tarde,** o que el proyecto se alargue sin fin.
7. **Que algunos clientes grandes se molesten con recordatorios automáticos.** Hay clientes a los que no les escribo con un mensaje frío.
8. **Que me bloqueen el número de WhatsApp.**
9. **Que Rosa y Luis no tengan tiempo de ayudar con la migración** mientras siguen cobrando.

### 29. ¿Qué debería poder hacer el sistema dentro de dos años que hoy no necesitas?

**Con mis clientes**

- Un portal donde cada tienda vea su estado de cuenta y descargue sus facturas.
- Que puedan pagar con un enlace desde el celular, y que el pago se aplique solo.

**Con el banco y mis sistemas**

- Que la conciliación con el banco sea automática, sin que Luis suba archivos.
- Conexión directa con mi sistema de facturación, sin pasar por Excel.

**Con mi gente**

- Que los vendedores puedan trabajar sin conexión en las zonas con mala señal.
- Reportes de comisión por cobranza, para que a los vendedores también les convenga que el cliente pague. Eso resolvería el problema de incentivos que comenté.
- Metas y seguimiento por cobrador, por ruta y por zona.

**Para decidir mejor**

- Que el sistema me diga qué clientes probablemente pagarán tarde, según cómo han pagado antes.
- Que me sugiera el límite de crédito de cada cliente.
- Que me proyecte el flujo de caja de las próximas semanas, para planificar mis compras.
- Poder preguntarle en lenguaje normal, por ejemplo "¿quién me debe más en la zona oeste?". Eso sí: recuerde lo que le dije sobre mis datos y la IA.

**Una idea más lejana.** Si esto me funciona con lo que me deben, quizá lo quiera también para lo que yo debo a mis proveedores. Pero eso es otro proyecto.

---

## Cierre

### 30. ¿Qué pregunta no te hice que debería haberte hecho?

**1. ¿Qué han probado antes y por qué no funcionó?**
Hace unos dos años intentamos controlar la cobranza con una plantilla de Excel más elaborada. Duró tres meses. Nadie la actualizaba a tiempo y cada vendedor tenía su propia copia. También me ofrecieron un sistema contable completo, pero era caro y nadie quiso aprenderlo. Si este sistema pide demasiado trabajo extra, pasará lo mismo.

**2. ¿Qué pasa con las notas de crédito y los cheques devueltos?**

- Cuando un cliente devuelve mercancía, se hace una nota de crédito y el saldo baja. Hoy Luis lo ajusta a mano y a veces se le olvida.
- A veces un cheque rebota días después de haberlo aplicado. La factura vuelve a quedar pendiente y el cliente no siempre se entera.

**3. ¿Hay clientes a los que no se les puede aplicar la misma regla?**
Sí. Tengo clientes antiguos, unos 20, con los que la relación pesa más que el reglamento. No les bloquearía un pedido sin llamarlos primero. El sistema debe permitir excepciones, pero que solo yo las autorice y que queden registradas.

### 31. ¿Con quién más debería hablar para completar esta información?

En este orden:

1. **Rosa y Luis, mis cobradores.** Ellos hacen el trabajo todos los días. Yo te di mi versión, pero ellos saben lo que realmente pasa: los atajos, los clientes difíciles, lo que anotan en la libreta y no en el Excel.
2. **Dos o tres vendedores,** uno de ellos de ruta con mala señal. Son los que van a usar la vista móvil y los que más se pueden resistir.
3. **El contador externo.** Sabe cómo se registran los pagos, las notas de crédito y las retenciones, y qué papeles necesita para sus cierres.
4. **El proveedor de mi sistema de facturación.** Hay que confirmar qué datos se pueden exportar y cómo.
5. **Dos o tres clientes,** tiendas de las que pagan bien y de las que no. Quiero saber cómo les llegan los cobros y qué les molesta.
6. **Un abogado,** para el tema de datos personales y de cobro a morosos. No quiero que el sistema me meta en un problema legal.

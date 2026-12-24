# Requisitos no funcionales del MVP y posteriores

Fecha: 2026-12-23. Estado: borrador para aprobación de Emanuel.

## Cómo leer este documento

El producto es un sistema de cobranza para distribuidoras que venden a crédito. Varias empresas lo usan y cada una ve solo sus datos. La empresa piloto es la de Carlos Mendoza (gerente), con oficina y vendedores en ruta. Los cobradores de esa empresa son Rosa y Luis. El piloto se quiere empezar a inicios de marzo (P26).

Un requisito no funcional (RNF) dice con qué calidad o bajo qué condiciones debe funcionar el sistema. Lo que el sistema hace está en `docs/06-requisitos-funcionales.md` (RF). Cuando una función ya tiene un RF, el RNF fija la cualidad y cita el RF.

**Fuentes**

- `docs/03-notas-entrevista.md`: entrevista a Carlos. "P18" es la respuesta a la pregunta 18. "P27 punto N" es el punto N de la lista "Tiene que estar sí o sí".
- `docs/05-respuestas-validacion-carlos.md`: respuestas de Carlos en siete rondas. Si hay contradicción, manda la más reciente.
- `docs/04-requisitos.md`: reglas de negocio (RN) y matriz de roles.
- `docs/decisiones/`: decisiones de Emanuel.
- `docs/preguntas-abiertas.md`: preguntas abiertas y resueltas (PA).
- `docs/investigacion-legal.md`: dudas legales (L-01 a L-10). Es un borrador por validar: nada de lo que depende de una L es una obligación confirmada.

**Cifras y metas.** Toda cifra cita su fuente. Las cifras de volumen de Carlos son aproximadas. "Meta por definir" significa que Carlos no dio el número; la PA citada lo pregunta. Un requisito con una meta por definir no se puede dar por cumplido hasta resolverla.

**Prioridad (MoSCoW)**

- **Must:** está respaldado por los 12 puntos de P27, Carlos lo adelantó o lo pidió en las rondas de validación como condición del producto (incluye lo que subió a Must en la validación PA-64, 7.ª ronda), o lo declaró condición obligatoria o prohibida sin atarla a una etapa (P22 y P23). También es Must lo que Emanuel subió por decisión expresa (RNF-16, 2026-12-23).
- **Should:** pedido por Carlos o necesario por una duda legal, sin indicación de que entre en el MVP. Incluye las metas de servicio y de conservación que Carlos no subió a Must en la validación PA-64.
- **Could:** deseable, sin pedido confirmado. Hoy no hay ningún RNF en este nivel.
- **Won't (por ahora):** dejado expresamente para después del MVP.

**Numeración.** RNF-14 (duración máxima de una caída) se fusionó en RNF-12 (2026-12-23) al fijarse la meta en la 7.ª ronda. Los demás requisitos no se renumeran y RNF-14 no cuenta en los conteos ni en la trazabilidad.

**Términos.** "Días hábiles": de lunes a sábado, sin feriados (RN-99). "Horario normal": días hábiles de 7 a.m. a 7 p.m. "Quincena": del 14 al 16 y del 29 al 1 (RN-92). Todas las horas son de Panamá.

**Regla del proceso.** RN-69 (no enviar datos reales a servicios de IA durante el desarrollo) no es un RNF del producto: está en `CLAUDE.md`.

## Cantidad de RNF por grupo y prioridad

| Grupo | Must | Should | Could | Won't | Total |
|---|---|---|---|---|---|
| 1. Rendimiento | 6 | 3 | 0 | 1 | 10 |
| 2. Disponibilidad y respaldo | 4 | 1 | 0 | 0 | 5 |
| 3. Seguridad y privacidad | 4 | 0 | 0 | 0 | 4 |
| 4. Retención de datos | 0 | 3 | 0 | 0 | 3 |
| 5. Compatibilidad y entorno | 6 | 2 | 0 | 1 | 9 |
| 6. Mantenibilidad y continuidad | 4 | 0 | 0 | 0 | 4 |
| 7. Legal | 0 | 5 | 0 | 0 | 5 |
| **Total** | **24** | **14** | **0** | **2** | **40** |

---

## 1. Rendimiento

### RNF-01. Consulta de saldo del vendedor

- **Descripción:** La consulta del saldo de un cliente desde el celular muestra el resultado en 3 segundos o menos (Carlos pide 2 a 3 segundos; más de 5 lo da por inaceptable, P18). Función: RF-02.
- **Verificación:** Medir el tiempo desde que se pide el saldo hasta que se ve, en un celular Android con datos móviles y con el volumen de RNF-07 (condiciones de medición: PA-68).
- **Origen:** P18; P7 (datos limitados y señal que falla)
- **RN:** ninguna
- **Prioridad:** Must
- **Origen de la prioridad:** P27 punto 6
- **Depende de:** PA-68

### RNF-02. Respuesta de las pantallas de oficina

- **Descripción:** Las pantallas de oficina, como buscar un cliente o ver la cartera, se muestran en unos 2 segundos (P18). El margen aceptado y la forma de medir están por definir (PA-68).
- **Verificación:** Medir la búsqueda de un cliente y la vista de cartera en Chrome sobre Windows, con el volumen de RNF-07.
- **Origen:** P18
- **RN:** ninguna
- **Prioridad:** Must
- **Origen de la prioridad:** P27 punto 4 (saldo, estado y antigüedad se consultan en esas pantallas)
- **Depende de:** PA-68

### RNF-03. Tiempo del tablero y de los reportes

- **Descripción:** El tablero y los reportes se muestran en 10 segundos o menos (P18), salvo los reportes grandes de RNF-04. Funciones: RF-60 y RF-62.
- **Verificación:** Medir el tablero y el reporte de antigüedad con el volumen de RNF-07.
- **Origen:** P18
- **RN:** ninguna
- **Prioridad:** Must
- **Origen de la prioridad:** P27 puntos 5 y 12
- **Depende de:** PA-68

### RNF-04. Reportes grandes

- **Descripción:** Un reporte grande termina en 1 minuto o menos y, mientras se genera, la pantalla muestra que el sistema está trabajando (P18). Qué reporte cuenta como grande está por definir (PA-68).
- **Verificación:** Generar el reporte más pesado que se defina, medir el tiempo y comprobar que el indicador se ve hasta que termina.
- **Origen:** P18
- **RN:** ninguna
- **Prioridad:** Should
- **Origen de la prioridad:** P18 no indica si algún reporte grande entra al MVP
- **Depende de:** PA-68

### RNF-05. Confirmación al registrar un pago

- **Descripción:** Al registrar un pago, el sistema confirma de inmediato que quedó guardado (P18). El número de segundos que cuenta como "inmediato" es una meta por definir (PA-68). Función: RF-21.
- **Verificación:** Medir el tiempo entre guardar el pago y ver la confirmación, con la carga de RNF-07.
- **Origen:** P18
- **RN:** ninguna
- **Prioridad:** Must
- **Origen de la prioridad:** P27 punto 3
- **Depende de:** PA-68

### RNF-06. Bloqueo vigente antes del siguiente pedido

- **Descripción:** Cuando un cliente pasa a cumplir la condición de bloqueo, el bloqueo se ve antes del siguiente pedido; como referencia de Carlos, si se bloquea por la mañana, a mediodía ya se ve (P18). Función: RF-35.
- **Verificación:** Cargar por la mañana los datos que provocan un bloqueo y comprobar antes del mediodía que el vendedor ve el cliente bloqueado.
- **Origen:** P18
- **RN:** RN-11, RN-12
- **Prioridad:** Must
- **Origen de la prioridad:** P27 punto 8
- **Depende de:** PA-54 (el sistema no recibe pedidos)

### RNF-07. Capacidad para el volumen de hoy y los días de pico

- **Descripción:** El sistema cumple RNF-01 a RNF-05 con el volumen actual de la empresa piloto: unos 300 clientes activos, 17 usuarios, 700 facturas al mes y 550 pagos al mes (P16), y se diseña para 90 pagos registrados en un día de quincena (del 14 al 16 y del 29 al 1; se esperan de 70 a 90). Un día normal son unos 44 pagos (validación PA-57, 7.ª ronda). Aclaración: los 44 son el total diario, con abonos y pagos parciales; los 25 a 30 de P17 son clientes distintos que pagan (7.ª ronda, continuación). Los 550 pagos al mes de P16 siguen sin explicación: 44 por día darían más. Los usuarios simultáneos y los pagos por minuto en quincena son metas por definir (PA-68).
- **Verificación:** Cargar datos ficticios con ese volumen, registrar 44 pagos en un día de prueba normal y 90 en un día de prueba de quincena, y medir RNF-01 a RNF-05 mientras tanto.
- **Origen:** P16, P17; validación PA-57 (7.ª ronda); 7.ª ronda, continuación
- **RN:** ninguna
- **Prioridad:** Must
- **Origen de la prioridad:** P27 puntos 2 y 3 (el piloto carga y registra ese volumen)
- **Depende de:** PA-68

### RNF-08. Crecimiento a 1 y 3 años

- **Descripción:** El sistema mantiene RNF-01 a RNF-05 con los volúmenes que Carlos estima (P16): en 1 año, unos 450 clientes activos, 20 usuarios, 1,100 facturas y 900 pagos al mes; en 3 años, unos 800 clientes, 30 usuarios, 2,500 facturas y 2,000 pagos al mes. El pico diario de esos años es una meta por definir (PA-68).
- **Verificación:** Repetir la prueba de RNF-07 con datos ficticios del volumen de 3 años.
- **Origen:** P16
- **RN:** ninguna
- **Prioridad:** Should
- **Origen de la prioridad:** las notas no indican que el MVP deba soportar el volumen futuro
- **Depende de:** PA-68

### RNF-09. Capacidad para varias empresas

- **Descripción:** El sistema atiende a varias distribuidoras a la vez, con tamaños desde unos 50 clientes hasta más de 1,000 (P19). Carlos conoce a tres o cuatro dueños interesados (P17, P19); el número de empresas que se debe soportar es una meta por definir (PA-68).
- **Verificación:** Con datos ficticios, cargar una empresa de 50 clientes y otra de más de 1,000 y medir RNF-01 a RNF-03 en ambas.
- **Origen:** P17, P19
- **RN:** RN-70
- **Prioridad:** Should
- **Origen de la prioridad:** el MVP exige separar empresas (RNF-17); las notas no piden una capacidad para varias
- **Depende de:** PA-68

### RNF-10. Facturas nuevas con conexión directa

- **Descripción:** Con conexión directa a facturación, una factura nueva aparece en el sistema en 30 minutos o menos (rango pedido: 15 a 30 minutos, P18). En el MVP se importan archivos 2 veces al día (RF-88). Función: RF-93.
- **Verificación:** Con la conexión activa, emitir una factura de prueba y medir cuándo aparece.
- **Origen:** P18; validación PA-09
- **RN:** RN-88
- **Prioridad:** Won't (por ahora)
- **Origen de la prioridad:** P27 ("para más adelante"); validación PA-09
- **Depende de:** ninguna

---

## 2. Disponibilidad y respaldo

La duración máxima de una caída quedó fijada en la 7.ª ronda: 4 horas en horario normal y 1 hora en quincena (RNF-12). Reemplaza las cifras de P18 (1 hora y unos 15 minutos, que eran un deseo). RN-92 recoge ese máximo. Durante el piloto, la respuesta en quincena tiene la regla propia de RNF-12 (7.ª ronda, cierre).

### RNF-11. Horario en que el sistema debe estar disponible

- **Descripción:** El sistema está disponible de lunes a sábado, de 7 a.m. a 7 p.m., en días hábiles. El porcentaje de disponibilidad es una meta por definir (PA-68).
- **Verificación:** Registrar de forma continua las caídas dentro de ese horario y revisar el registro cada mes.
- **Origen:** P18; validación 4.ª ronda (horario normal)
- **RN:** RN-92, RN-99
- **Prioridad:** Should
- **Origen de la prioridad:** P18 no indica si es exigencia del MVP y Carlos no lo nombró al subir requisitos a Must (validación PA-64)
- **Depende de:** PA-68

### RNF-12. Respuesta y duración máxima de una caída

- **Descripción:** Dentro del horario normal, una caída dura como máximo 4 horas; en quincena, como máximo 1 hora (meta fijada por indicación de Emanuel con la respuesta de Carlos a PA-58). Dentro de esos mismos plazos, alguien del proveedor contesta al gerente y empieza a trabajar. Durante el piloto, en quincena, la meta es responder en 1 hora y, si no se logra, en 4 horas, con aviso inmediato a Carlos (RNF-13) y un teléfono de contacto. Si la respuesta puede llegar a 4 horas, la duración máxima de 1 hora no se puede garantizar durante el piloto; no se ha dicho qué duración máxima rige entonces (PA-68). El suplente es condición del contrato definitivo (RNF-41). No hay guardia nocturna: si la caída ocurre fuera del horario normal o en un día no hábil, el sistema debe estar funcionando antes de las 7 a.m. del siguiente día hábil. El gerente sabe por escrito a quién llamar (P8). Los 15 minutos de P18 eran un deseo, no una meta.
- **Verificación:** Simular una caída en día normal, otra en quincena y otra fuera de horario, y comparar las horas registradas de caída, respuesta y recuperación con estos plazos. En el simulacro de quincena del piloto, comprobar además si se respondió en 1 hora o, como límite, en 4, y que Carlos recibió el aviso y tiene el teléfono de contacto.
- **Origen:** validación PA-19, 4.ª y 5.ª rondas; validación PA-58 (7.ª ronda); 7.ª ronda, cierre; P8
- **RN:** RN-92
- **Prioridad:** Must
- **Origen de la prioridad:** validación PA-64 (7.ª ronda)
- **Depende de:** PA-68

### RNF-13. Aviso y explicación de una caída

- **Descripción:** El proveedor avisa al gerente de una caída sin esperar a que el gerente se entere por un usuario, y después le explica qué pasó y qué se hará para que no se repita. Durante el piloto el aviso es inmediato y el gerente tiene un teléfono de contacto; fuera del piloto, el aviso llega el mismo día. Cuántos minutos es "inmediato" (PA-68) y el plazo de la explicación (PA-60) son metas por definir.
- **Verificación:** En un simulacro del piloto, comprobar la hora de la caída y la del aviso, que el teléfono de contacto responde y que existe la explicación escrita.
- **Origen:** P25; validación PA-19 y 5.ª ronda; 7.ª ronda, cierre
- **RN:** RN-92
- **Prioridad:** Must
- **Origen de la prioridad:** validación PA-64 (7.ª ronda)
- **Depende de:** PA-60, PA-68

RNF-14: fusionado en RNF-12 (2026-12-23)

### RNF-15. No perder pagos registrados

- **Descripción:** Ningún pago confirmado se pierde nunca. Está confirmado el pago que confirma Luis, o el gerente como su respaldo, y la transferencia que Luis registra y aplica él mismo; lo que registra Rosa o un vendedor queda pendiente hasta que Luis lo confirme (RF-24). Ante una caída o una falla, solo se tolera perder lo digitado y sin confirmar, hasta 1 hora, y si el sistema avisa de la pérdida. Lo perdido se vuelve a digitar: los cobros en ruta, con el recibo en papel; las transferencias y Yappy, con la captura o el comprobante del banco. La captura o el comprobante se consultan fuera del sistema: guardar su foto sigue fuera del MVP (RF-32). Con qué se vuelve a digitar un cheque recibido en oficina o un efectivo sin recibo está por definir (PA-68). La frecuencia de los respaldos, el tiempo que se guardan y el tiempo de restauración son metas por definir (PA-68).
- **Verificación:** En un entorno de prueba, registrar pagos confirmados (incluida una transferencia que Luis registre y aplique) y sin confirmar (registrados por Rosa y por un vendedor) con hora conocida, provocar una pérdida de datos y restaurar. Comprobar tres cosas: están todos los pagos confirmados, incluidos los de la última hora; lo que falte es solo lo digitado y sin confirmar, de no más de 1 hora; y el sistema avisa de la pérdida y lo perdido se puede volver a digitar con el recibo en papel (cobros en ruta) o con la captura o el comprobante del banco (transferencias y Yappy).
- **Origen:** P18; validación PA-59 (7.ª ronda); 7.ª ronda, continuación; 7.ª ronda, cierre
- **RN:** ninguna
- **Prioridad:** Must
- **Origen de la prioridad:** P27 punto 3 (registrar pagos)
- **Depende de:** PA-68

### RNF-16. Cartera disponible aunque el sistema falle

- **Descripción:** El gerente recibe en su correo dos copias de la cartera al día, de modo que pueda consultarla sin el sistema: una al mediodía, tras la importación de la 1 p. m., y otra en la noche. La hora de la copia de la noche, la hora límite de llegada y qué pasa si la importación de la 1 p. m. se retrasa o no se hace están por definir (PA-68). Función: RF-72 (con contraseña y solo a su correo). Carlos cuenta con "la hoja de Excel de respaldo" para trabajar durante una caída (7.ª ronda).
- **Verificación:** Durante varios días, comprobar que llegan las dos copias solo al correo del gerente, con su hora de llegada, y que la del mediodía trae los datos de la importación de la 1 p. m. Con el sistema detenido después de un envío, abrir el archivo desde el correo y consultar la cartera.
- **Origen:** P25; validación PA-13; validación PA-58 (7.ª ronda); 7.ª ronda, cierre
- **RN:** RN-87
- **Prioridad:** Must
- **Origen de la prioridad:** decisión de Emanuel (2026-12-23): Carlos acepta caídas de hasta 4 horas contando con ese respaldo (validación PA-58, 7.ª ronda)
- **Depende de:** PA-68

---

## 3. Seguridad y privacidad

La doble verificación del gerente (RF-79), los permisos por rol (RF-77, RF-78), la auditoría (RF-83, RF-84) y el acceso del proveedor (RF-80) ya están como funciones en 06 y no se repiten aquí.

### RNF-17. Separación total entre empresas

- **Descripción:** Ningún dato de una empresa es accesible para otra por ninguna vía: pantallas, enlaces directos, búsquedas, exportaciones, importaciones, correos ni respaldos. Toda tabla y consulta lleva `tenant_id` (`CLAUDE.md`). Función: RF-75.
- **Verificación:** Pruebas automáticas con dos empresas de datos ficticios sobre cada vía de acceso; el resultado debe ser cero datos de la otra empresa.
- **Origen:** P19, P23, P25; decisión 0003
- **RN:** RN-70, RN-73
- **Prioridad:** Must
- **Origen de la prioridad:** P27 punto 1
- **Depende de:** ninguna

### RNF-18. No guardar claves del banco ni tarjetas

- **Descripción:** El sistema no pide ni guarda claves bancarias ni números de tarjeta.
- **Verificación:** Revisar el modelo de datos, los formularios y las plantillas de importación: no hay ningún campo para esos datos.
- **Origen:** P23
- **RN:** RN-68
- **Prioridad:** Must
- **Origen de la prioridad:** P23: prohibición de Carlos sin etapa
- **Depende de:** ninguna

### RNF-19. Saber dónde están los datos

- **Descripción:** El gerente tiene por escrito el proveedor de alojamiento y la región donde están sus datos y sus respaldos, y se le informa cuando cambian. La región está por definir (PA-16). La base de datos es PostgreSQL (decisión 0003).
- **Verificación:** Comparar el documento entregado al gerente con la configuración real del alojamiento y de los respaldos.
- **Origen:** P22; validación ronda 1 (respuesta sobre PA-15, PA-16 y PA-20); decisión 0003
- **RN:** RN-94
- **Prioridad:** Must
- **Origen de la prioridad:** P22 y ronda 1: Carlos lo pide como condición
- **Depende de:** PA-16, L-04

### RNF-20. Aviso de una filtración de datos

- **Descripción:** El proveedor avisa al gerente el mismo día en que descubre una filtración e indica qué datos fueron, de quién y qué debe hacer el gerente. Las obligaciones ante terceros o autoridades están en RNF-40.
- **Verificación:** Simulacro de incidente: el aviso escrito lleva fecha del mismo día del descubrimiento y los tres contenidos.
- **Origen:** P25; validación PA-64 (7.ª ronda)
- **RN:** ninguna
- **Prioridad:** Must
- **Origen de la prioridad:** validación PA-64 (7.ª ronda)
- **Depende de:** PA-60

---

## 4. Retención de datos

El sistema no borra en el uso diario (RN-59, RF-83). El borrado definitivo (RF-81) y la entrega de datos al dejar el servicio (RF-82) ya son funciones de 06.

### RNF-21. Conservación de facturas y pagos

- **Descripción:** Las facturas, pagos, notas de crédito y comprobantes se conservan como mínimo 5 años; Carlos prefiere 7 (P15). Carlos no está seguro del plazo y el legal está sin confirmar (L-05). El plazo que se aplica (5 o 7) y la fecha desde la que se cuenta están por definir (PA-61).
- **Verificación:** Comprobar que ningún proceso del sistema ni de los respaldos elimina esos registros antes del plazo definido.
- **Origen:** P15
- **RN:** RN-62
- **Prioridad:** Should
- **Origen de la prioridad:** la retención depende del abogado (validación PA-64)
- **Depende de:** L-05, PA-61

### RNF-22. Conservación del historial de gestiones

- **Descripción:** Los mensajes, llamadas y promesas se conservan 3 años, sujeto a lo que diga el abogado (PA-32).
- **Verificación:** Comprobar que ningún proceso elimina gestiones antes de 3 años.
- **Origen:** P15; validación PA-32 (ronda 1)
- **RN:** RN-63
- **Prioridad:** Should
- **Origen de la prioridad:** la retención depende del abogado (validación PA-64)
- **Depende de:** PA-32, PA-61

### RNF-23. Conservación de la auditoría

- **Descripción:** Cada registro de auditoría se conserva el mismo tiempo que el dato que audita: según RNF-21 para facturas y pagos, y según RNF-22 para gestiones. El plazo de la auditoría de otros datos está por definir (PA-61).
- **Verificación:** Revisar que la regla de conservación de cada tipo de registro de auditoría coincide con la del dato auditado.
- **Origen:** P15
- **RN:** RN-64
- **Prioridad:** Should
- **Origen de la prioridad:** la retención depende del abogado (validación PA-64); el registro en sí es Must (RF-83)
- **Depende de:** L-05, PA-32, PA-61

---

## 5. Compatibilidad y entorno

### RNF-24. Computadoras de oficina

- **Descripción:** Todas las funciones de oficina se usan en Chrome sobre Windows, sin instalar nada en la computadora. La versión mínima de Chrome y de Windows está por definir (PA-62).
- **Verificación:** Ejecutar las pruebas de las funciones Must de oficina en una computadora con Windows y Chrome, sin instalaciones.
- **Origen:** P7, P22
- **RN:** ninguna
- **Prioridad:** Must
- **Origen de la prioridad:** P22: condición obligatoria
- **Depende de:** PA-62

### RNF-25. Celulares de los vendedores

- **Descripción:** Las funciones del vendedor se usan en el navegador de un celular Android, sin instalar nada. Casi todos los vendedores usan Android y unos pocos iPhone (P7). RF-02 incluye iPhone; la condición obligatoria de P22 solo nombra Android (PA-62).
- **Verificación:** Probar las funciones del vendedor en Chrome sobre un celular Android.
- **Origen:** P7, P22
- **RN:** ninguna
- **Prioridad:** Must
- **Origen de la prioridad:** P22 (condición obligatoria) y P27 punto 6
- **Depende de:** PA-62

### RNF-26. Sin servidor en la oficina ni equipos nuevos

- **Descripción:** El sistema funciona por internet: no se instala nada en un servidor de la oficina del cliente y no obliga a comprar equipos. Se aloja en un servidor en internet cuya región y proveedor están por decidir (decisión 0003; la región, además, en RNF-19 y RNF-39).
- **Verificación:** Poner en marcha a un usuario de oficina y a un vendedor solo con sus equipos actuales y un navegador.
- **Origen:** P7, P22
- **RN:** ninguna
- **Prioridad:** Must
- **Origen de la prioridad:** P22: prohibición de Carlos sin etapa
- **Depende de:** ninguna

### RNF-27. Idioma y formatos

- **Descripción:** La interfaz, los mensajes de error y los archivos que genera el sistema están en español, con montos en balboas y fechas en formato día/mes/año.
- **Verificación:** Revisar pantallas, errores y exportaciones con una fecha cuyo día sea mayor que 12 y un monto con decimales.
- **Origen:** P22
- **RN:** RN-76
- **Prioridad:** Must
- **Origen de la prioridad:** P22: condición obligatoria
- **Depende de:** ninguna

### RNF-28. Hora de Panamá

- **Descripción:** Vencimientos, recordatorios, horarios y registros usan la hora de Panamá, sea cual sea la zona horaria del equipo o del servidor.
- **Verificación:** Ejecutar pruebas de vencimiento y de envío cerca de la medianoche y de los límites 8 a.m. y 6 p.m., con el equipo y el servidor en otra zona horaria.
- **Origen:** P22; validación 5.ª ronda (envío de 8 a 6)
- **RN:** RN-76, RN-51
- **Prioridad:** Must
- **Origen de la prioridad:** P22: condición obligatoria; P27 punto 9
- **Depende de:** ninguna

### RNF-29. Uso con datos móviles limitados y señal débil

- **Descripción:** La consulta del vendedor funciona con planes de datos limitados y señal que falla en zonas del interior (P7). El consumo máximo de datos por consulta y la calidad mínima de señal son metas por definir (PA-62).
- **Verificación:** Medir los datos transferidos por consulta y repetir la consulta con una red lenta simulada.
- **Origen:** P7
- **RN:** ninguna
- **Prioridad:** Should
- **Origen de la prioridad:** es un dato del entorno sin meta ni indicación de etapa
- **Depende de:** PA-62

### RNF-30. Facilidad de uso

- **Descripción:** Vendedores y cobradores pueden hacer sus tareas sin dificultad y con poco trabajo extra; Carlos teme que, si no, vuelvan al Excel y a WhatsApp (P28, P30). La meta medible (tarea, tiempo, pasos o capacitación) está por definir (PA-62).
- **Verificación:** Prueba con usuarios de cada rol sobre las tareas que defina PA-62.
- **Origen:** P7, P28, P30
- **RN:** ninguna
- **Prioridad:** Should
- **Origen de la prioridad:** preocupación de Carlos sin meta ni indicación de etapa
- **Depende de:** PA-62

### RNF-31. Trabajo sin conexión

- **Descripción:** Los vendedores pueden trabajar sin conexión en zonas con mala señal.
- **Verificación:** Cuando entre al alcance: usar las funciones que se definan con la red apagada.
- **Origen:** P27, P29
- **RN:** ninguna
- **Prioridad:** Won't (por ahora)
- **Origen de la prioridad:** P27 ("para más adelante")
- **Depende de:** ninguna

### RNF-32. WhatsApp sin riesgo de bloqueo del número

- **Descripción:** El sistema no automatiza el envío con herramientas que puedan hacer que bloqueen el número de la empresa: en el MVP cada mensaje lo envía una persona con un clic. Función: RF-47. Las reglas de la plataforma están sin investigar (L-08).
- **Verificación:** Revisar que no existe ningún proceso ni integración que envíe mensajes de WhatsApp sin la acción de una persona.
- **Origen:** P22, P28; decisión 0002
- **RN:** RN-55, RN-56
- **Prioridad:** Must
- **Origen de la prioridad:** P22 (prohibición) y P27 punto 9
- **Depende de:** L-08

---

## 6. Mantenibilidad y continuidad

### RNF-33. Tecnologías comunes y documentadas

- **Descripción:** El sistema se construye con tecnologías de uso común y con documentación pública, para que otro programador pueda continuarlo. La base de datos es PostgreSQL (decisión 0003).
- **Verificación:** Revisar la lista de tecnologías y dependencias con su documentación; cada excepción tiene una decisión registrada.
- **Origen:** P22, P28; decisiones 0003 y 0005
- **RN:** ninguna
- **Prioridad:** Must
- **Origen de la prioridad:** P22: condición de Carlos sin etapa
- **Depende de:** ninguna

### RNF-34. Proyecto que otra persona puede continuar

- **Descripción:** El repositorio tiene README, registro de decisiones en `docs/decisiones/`, pruebas y comentarios que explican el porqué (decisión 0005). La cobertura de pruebas exigida está por definir (PA-63).
- **Verificación:** Una persona ajena al proyecto levanta el sistema y ejecuta las pruebas siguiendo solo el repositorio.
- **Origen:** P22, P28; validación PA-20; decisión 0005
- **RN:** ninguna
- **Prioridad:** Must
- **Origen de la prioridad:** P22 (no depender de una sola persona) y decisión 0005
- **Depende de:** PA-63

### RNF-35. Acceso al código si Emanuel no sigue

- **Descripción:** Si Emanuel no sigue con el proyecto, Carlos puede acceder al código o a una copia. La forma (repositorio o copia), el momento desde el que rige y las condiciones están por definir (PA-63, contrato L-09).
- **Verificación:** Comprobar que existe por escrito el procedimiento y que la copia o el acceso entregado permite levantar el sistema.
- **Origen:** validación ronda 1 (respuesta sobre PA-20); decisión 0005
- **RN:** RN-93
- **Prioridad:** Must
- **Origen de la prioridad:** ronda 1: pedido expreso de Carlos como condición
- **Depende de:** PA-63, L-09

### RNF-36. Reglas configurables por empresa

- **Descripción:** Los valores de las reglas (días de mora, plazos, descuentos, horarios de mensajes y días hábiles) se guardan por empresa y se pueden cambiar sin modificar el código ni afectar a otra empresa. Las pantallas para cambiarlos son funciones de 06 (RF-34, RF-41, RF-42).
- **Verificación:** Cambiar cada valor para una empresa de prueba, sin desplegar código, y comprobar que la otra conserva los suyos.
- **Origen:** P19, P27 punto 8; notas-tutor (P11)
- **RN:** RN-77, RN-12, RN-99
- **Prioridad:** Must
- **Origen de la prioridad:** P27 punto 8
- **Depende de:** PA-65

---

## 7. Legal

Nada de este grupo está confirmado por un abogado. El consentimiento para mensajes ya está en RF-94 y RF-95 (L-02).

### RNF-37. Tratamiento de datos personales

- **Descripción:** Lo que exija la norma de protección de datos personales (L-01) se aplica al nombre, teléfono, correo, cédula, RUC y dirección de contactos. La investigación propone un aviso de privacidad y un canal para pedir ver, corregir o borrar datos; es una propuesta por validar.
- **Verificación:** Lista de obligaciones confirmada por el abogado, con la evidencia de cumplimiento de cada una.
- **Origen:** P23, P24
- **RN:** ninguna
- **Prioridad:** Should
- **Origen de la prioridad:** obligación sin confirmar; las notas no indican si es parte del MVP
- **Depende de:** L-01

### RNF-38. Solicitudes de borrado de datos personales

- **Descripción:** Las solicitudes de un cliente para borrar sus datos personales se atienden con un procedimiento por definir, que resuelva su relación con la conservación obligatoria (L-03). Carlos no sabe qué corresponde hacer. El borrado lo ejecuta solo el administrador del proveedor (RF-81).
- **Verificación:** Simular una solicitud y comprobar que el resultado sigue el procedimiento aprobado y queda registrado.
- **Origen:** P15
- **RN:** RN-65
- **Prioridad:** Should
- **Origen de la prioridad:** sin definir; las notas no indican si es parte del MVP
- **Depende de:** L-03

### RNF-39. Alojamiento fuera de Panamá

- **Descripción:** La región del servidor y de los respaldos se elige cumpliendo las condiciones que se confirmen para alojar o transferir datos personales fuera de Panamá (L-04).
- **Verificación:** Decisión registrada en `docs/decisiones/` con la región y el criterio legal que la permite.
- **Origen:** P22, P24
- **RN:** RN-94
- **Prioridad:** Should
- **Origen de la prioridad:** condición legal sin confirmar
- **Depende de:** L-04, PA-16

### RNF-40. Notificación legal de filtraciones

- **Descripción:** Si la norma obliga a notificar una filtración de datos personales (L-10), el sistema y el proveedor permiten hacerlo a quien corresponda y en el plazo que se confirme. El aviso al gerente que pide Carlos está en RNF-20.
- **Verificación:** Procedimiento de incidentes aprobado por el abogado y probado con un simulacro.
- **Origen:** P25
- **RN:** ninguna
- **Prioridad:** Should
- **Origen de la prioridad:** obligación sin confirmar
- **Depende de:** L-10

### RNF-41. Contrato de servicio por escrito

- **Descripción:** Antes de operar queda por escrito quién responde por qué ante una caída o una filtración (P25), y los plazos de respuesta y de duración máxima de una caída de RNF-12. El contrato definitivo exige además contar con un suplente que atienda las caídas. El contenido legal del contrato está por confirmar (L-09).
- **Verificación:** Revisar que el contrato firmado contiene las responsabilidades y los plazos de RNF-12 y, en el definitivo, que hay un suplente designado.
- **Origen:** P25; validación PA-19; 7.ª ronda, cierre
- **RN:** RN-92
- **Prioridad:** Should
- **Origen de la prioridad:** es una condición del servicio, no de una función del MVP, y Carlos no lo nombró al subir requisitos a Must (validación PA-64)
- **Depende de:** L-09

---

## Contradicciones y diferencias entre fuentes

| Tema | Diferencia | Cómo se trata |
|---|---|---|
| Horario de los mensajes | RN-77 dice que los horarios de mensajes son configurables por empresa; RN-51 y RF-47 fijan de 8 a.m. a 6 p.m. y 06 no tiene una función para cambiarlo. | RNF-36 sigue RN-77 con 8 a 6 como valor confirmado; quién lo cambia y entre qué límites se pregunta en PA-65. |
| Dispositivos | P22 exige Chrome, Windows y Android; P7 menciona unos pocos iPhone y RF-02 los incluye. | RNF-25 exige Android; iPhone se confirma en PA-62. |
| Quincena y fin de mes | P18 nombra "quincena y fin de mes"; la definición de la 4.ª ronda (14 al 16 y 29 al 1) no dice qué pasa en un febrero sin día 29. | Se usa la definición de RN-92; febrero se pregunta en PA-68. |
| Copia de la cartera | P25 la situaba en la mañana y la validación PA-13 pedía un respaldo diario; en la 7.ª ronda, cierre, Carlos pide dos copias al día. | RNF-16, RF-72 y RN-87 siguen las dos copias: mediodía y noche. |
| Respuesta en quincena durante el piloto | La validación PA-58 fija una caída de 1 hora como máximo; la 7.ª ronda, cierre, admite que la respuesta llegue a 4 horas en el piloto. | RNF-12 recoge ambas; la duración máxima en el piloto se pregunta en PA-68. |

## Condiciones de la entrevista que no son un RNF aquí

| Condición | Dónde está o por qué no entra |
|---|---|
| Recordatorios de 8 a 6, en días hábiles (P18) | Funciones RF-44 y RF-47; la hora se cubre en RNF-28. |
| Los recordatorios pueden retrasarse unas horas (P18) | En el MVP los envía una persona con un clic; no hay envío automático que medir (decisión 0002). |
| Costo mensual, sin pago inicial, avances y fecha del piloto (P26) | Condiciones comerciales y del proyecto, no cualidades del sistema. |
| Piezas separadas y una API para el futuro (notas-tutor, P29) | Propuesta del tutor sin confirmar con Carlos; queda para el diseño de arquitectura. |
| Cifrado, duración de sesiones y reglas de claves | Las notas no los piden; se preguntan en PA-60. |

---

## Trazabilidad RNF contra RN

| RNF | Prioridad | RN |
|---|---|---|
| RNF-01 | Must | ninguna |
| RNF-02 | Must | ninguna |
| RNF-03 | Must | ninguna |
| RNF-04 | Should | ninguna |
| RNF-05 | Must | ninguna |
| RNF-06 | Must | RN-11, RN-12 |
| RNF-07 | Must | ninguna |
| RNF-08 | Should | ninguna |
| RNF-09 | Should | RN-70 |
| RNF-10 | Won't (por ahora) | RN-88 |
| RNF-11 | Should | RN-92, RN-99 |
| RNF-12 | Must | RN-92 |
| RNF-13 | Must | RN-92 |
| RNF-15 | Must | ninguna |
| RNF-16 | Must | RN-87 |
| RNF-17 | Must | RN-70, RN-73 |
| RNF-18 | Must | RN-68 |
| RNF-19 | Must | RN-94 |
| RNF-20 | Must | ninguna |
| RNF-21 | Should | RN-62 |
| RNF-22 | Should | RN-63 |
| RNF-23 | Should | RN-64 |
| RNF-24 | Must | ninguna |
| RNF-25 | Must | ninguna |
| RNF-26 | Must | ninguna |
| RNF-27 | Must | RN-76 |
| RNF-28 | Must | RN-76, RN-51 |
| RNF-29 | Should | ninguna |
| RNF-30 | Should | ninguna |
| RNF-31 | Won't (por ahora) | ninguna |
| RNF-32 | Must | RN-55, RN-56 |
| RNF-33 | Must | ninguna |
| RNF-34 | Must | ninguna |
| RNF-35 | Must | RN-93 |
| RNF-36 | Must | RN-77, RN-12, RN-99 |
| RNF-37 | Should | ninguna |
| RNF-38 | Should | RN-65 |
| RNF-39 | Should | RN-94 |
| RNF-40 | Should | ninguna |
| RNF-41 | Should | RN-92 |

## RN que siguen sin cobertura

Se revisaron RN-01 a RN-99 contra la trazabilidad de 06 y la de este documento. Quedan sin ningún RF ni RNF:

| RN | Motivo |
|---|---|
| RN-69 | Regla del proceso de desarrollo, no del producto. Está en `CLAUDE.md`. |
| RN-79 | Tarea manual de migración: Rosa y el supervisor resuelven los duplicados antes de cargar. |
| RN-98 | No es una regla aparte: se fusionó en RN-07. |

**Cubiertas solo por requisitos que no entran al MVP (Could o Won't):** RN-09, RN-10, RN-26, RN-32, RN-33, RN-42, RN-43, RN-44, RN-45, RN-60, RN-66, RN-72, RN-88, RN-91.

**Cubiertas, pero sin ningún Must** (entre las que motivaron este documento): RN-62, RN-63, RN-64 y RN-65 solo tienen RNF Should.

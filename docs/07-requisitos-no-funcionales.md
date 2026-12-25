# Requisitos no funcionales del MVP y posteriores

Fecha: 2026-12-23. Estado: borrador para aprobación de Emanuel.

## Cómo leer este documento

El producto es un sistema de cobranza para distribuidoras que venden a crédito. Varias empresas lo usan y cada una ve solo sus datos. La empresa piloto es la de Carlos Mendoza (gerente), con oficina y vendedores en ruta. Los cobradores de esa empresa son Rosa y Luis. El piloto se quiere empezar a inicios de marzo (P26).

Un requisito no funcional (RNF) dice con qué calidad o bajo qué condiciones debe funcionar el sistema. Lo que el sistema hace está en `docs/06-requisitos-funcionales.md` (RF). Cuando una función ya tiene un RF, el RNF fija la cualidad y cita el RF.

**Fuentes**

- `docs/03-notas-entrevista.md`: entrevista a Carlos. "P18" es la respuesta a la pregunta 18. "P27 punto N" es el punto N de la lista "Tiene que estar sí o sí".
- `docs/05-respuestas-validacion-carlos.md`: respuestas de Carlos en ocho rondas. Si hay contradicción, manda la más reciente.
- `docs/04-requisitos.md`: reglas de negocio (RN) y matriz de roles.
- `docs/decisiones/`: decisiones de Emanuel.
- `docs/preguntas-abiertas.md`: preguntas abiertas y resueltas (PA).
- `docs/investigacion-legal.md`: dudas legales (L-01 a L-11). Es un borrador por validar: nada de lo que depende de una L es una obligación confirmada.
- `docs/investigacion-seguridad.md`: cifras de seguridad contrastadas con guías de OWASP y NIST. Son recomendaciones técnicas, no leyes.

**Cifras y metas.** Toda cifra cita su fuente. Las cifras de volumen de Carlos son aproximadas. "Meta por definir" significa que Carlos no dio el número; la PA citada lo pregunta. Un requisito con una meta por definir no se puede dar por cumplido hasta resolverla.

**Prioridad (MoSCoW)**

- **Must:** está respaldado por los 12 puntos de P27, Carlos lo adelantó o lo pidió en las rondas de validación como condición del producto (incluye lo que subió a Must en la validación PA-64, 7.ª ronda), o lo declaró condición obligatoria o prohibida sin atarla a una etapa (P22 y P23). También es Must lo que Emanuel subió por decisión expresa (RNF-16, 2026-12-23; RNF-42 a RNF-54, decisión 0008, 2026-12-24).
- **Should:** pedido por Carlos o necesario por una duda legal, sin indicación de que entre en el MVP. Incluye las metas de servicio y de conservación que Carlos no subió a Must en la validación PA-64.
- **Could:** deseable, sin pedido confirmado. Hoy no hay ningún RNF en este nivel.
- **Won't (por ahora):** dejado expresamente para después del MVP.

**Numeración.** RNF-14 (duración máxima de una caída) se fusionó en RNF-12 (2026-12-23) al fijarse la meta en la 7.ª ronda. Los demás requisitos no se renumeran y RNF-14 no cuenta en los conteos ni en la trazabilidad. RNF-42 a RNF-55 se agregaron después (2026-12-24): están en el grupo 3 y por eso aparecen fuera de secuencia.

**Propuestas técnicas.** Las cifras y los detalles técnicos que no salen de Carlos ni de una guía los aprobó Emanuel (decisión 0008, 2026-12-24). No queda ninguna pendiente.

**Términos.** "Días hábiles": de lunes a sábado, sin feriados (RN-99). "Horario normal": días hábiles de 7 a.m. a 7 p.m. "Quincena": del 14 al 16 y del 29 al 1 (RN-92). Todas las horas son de Panamá.

**Regla del proceso.** RN-69 (no enviar datos reales a servicios de IA durante el desarrollo) no es un RNF del producto: está en `CLAUDE.md`.

## Cantidad de RNF por grupo y prioridad

| Grupo | Must | Should | Could | Won't | Total |
|---|---|---|---|---|---|
| 1. Rendimiento | 6 | 3 | 0 | 1 | 10 |
| 2. Disponibilidad y respaldo | 4 | 1 | 0 | 0 | 5 |
| 3. Seguridad y privacidad | 17 | 1 | 0 | 0 | 18 |
| 4. Retención de datos | 0 | 3 | 0 | 0 | 3 |
| 5. Compatibilidad y entorno | 6 | 2 | 0 | 1 | 9 |
| 6. Mantenibilidad y continuidad | 4 | 0 | 0 | 0 | 4 |
| 7. Legal | 0 | 5 | 0 | 0 | 5 |
| **Total** | **37** | **15** | **0** | **2** | **54** |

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

- **Descripción:** El proveedor avisa al gerente de una caída sin esperar a que el gerente se entere por un usuario. El aviso va por correo y por WhatsApp al número de Carlos, por medios que funcionan aunque el sistema esté caído; el WhatsApp lo envía una persona (RNF-32). Durante el piloto el aviso es inmediato y el gerente tiene un teléfono de contacto; fuera del piloto, el aviso llega el mismo día. Cuántos minutos es "inmediato" es una meta por definir (PA-68). Dentro de las 24 horas, contadas desde que el sistema vuelve a funcionar (inicio del plazo aprobado por Emanuel, decisión 0008, 2026-12-24), el proveedor entrega una explicación escrita de qué pasó y qué se hará para que no se repita.
- **Verificación:** En un simulacro del piloto, con el sistema detenido, comprobar la hora de la caída y la del aviso, que llegan el correo y el WhatsApp, que el teléfono de contacto responde y que la explicación escrita se entrega dentro de las 24 horas.
- **Origen:** P25; validación PA-19 y 5.ª ronda; 7.ª ronda, cierre; 8.ª ronda, continuación
- **RN:** RN-92
- **Prioridad:** Must
- **Origen de la prioridad:** validación PA-64 (7.ª ronda)
- **Depende de:** PA-68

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

La doble verificación del gerente (RF-79), los permisos por rol (RF-77, RF-78), quién ve los datos personales (RF-04), la auditoría (RF-83, RF-84) y el acceso del proveedor (RF-80) ya están como funciones en 06 y no se repiten aquí.

RNF-42 a RNF-55 son la seguridad básica que aprobó Emanuel en la decisión 0008. Las cifras tomadas de OWASP y NIST están en `docs/investigacion-seguridad.md`.

**Palabras técnicas**

- **HTTPS (cifrado en tránsito):** la información viaja codificada entre el equipo y el servidor; quien la intercepte no puede leerla.
- **Cifrado en reposo:** la información está codificada donde se guarda; quien se lleve el disco o el archivo no puede leerla sin la clave de cifrado.
- **Hash:** transformación de una sola vía. El sistema comprueba si una clave es correcta sin guardarla ni poder recuperarla.
- **Segundo paso o segundo factor:** además de la clave, se pide otra prueba, como un código que cambia en el celular.
- **Par de claves:** dos claves de cifrado unidas. Una solo cierra y la otra solo abre; quien tiene la que cierra no puede leer lo cifrado.
- **Clave de usuario** es la que escribe una persona para entrar. **Clave de cifrado** es la que protege datos o archivos.

### RNF-17. Separación total entre empresas

- **Descripción:** Ningún dato de una empresa es accesible para otra por ninguna vía: pantallas, enlaces directos, búsquedas, exportaciones, importaciones, correos ni respaldos. Toda tabla y consulta lleva `tenant_id` (`CLAUDE.md`). La única excepción aprobada es la tabla de intentos de acceso sin empresa (RNF-50, decisión 0008): no guarda datos de clientes y solo la ve el administrador del proveedor. Función: RF-75.
- **Verificación:** Pruebas automáticas con dos empresas de datos ficticios sobre cada vía de acceso; el resultado debe ser cero datos de la otra empresa. Revisar además el modelo de datos: la única tabla sin `tenant_id` es la de la excepción, y no tiene datos de clientes.
- **Origen:** P19, P23, P25; decisiones 0003 y 0008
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

- **Descripción:** El proveedor avisa al gerente, por llamada y por correo, el mismo día en que descubre una filtración, e indica qué datos fueron, de quién y qué debe hacer el gerente. El aviso va por medios que no dependen del propio sistema. Después entrega una explicación escrita en el plazo que diga la ley, aún sin confirmar (L-11). Las obligaciones ante terceros o autoridades están en RNF-40.
- **Verificación:** Simulacro de incidente, con el sistema detenido: hay constancia de la llamada, y el correo lleva fecha del mismo día del descubrimiento y los tres contenidos. Cuando se resuelva L-11, comprobar también el plazo de la explicación escrita.
- **Origen:** P25; validación PA-64 (7.ª ronda); 8.ª ronda, continuación
- **RN:** ninguna
- **Prioridad:** Must
- **Origen de la prioridad:** validación PA-64 (7.ª ronda)
- **Depende de:** L-11

### RNF-42. Conexión cifrada (HTTPS)

- **Descripción:** Toda comunicación entre el navegador y el sistema va por HTTPS con un certificado válido. Se usa TLS 1.3 como versión preferida y TLS 1.2 como mínimo; las anteriores se rechazan (`docs/investigacion-seguridad.md`). Una dirección escrita con `http://` lleva a la versión segura sin mostrar ni recibir datos antes. La conexión entre la aplicación y la base de datos también va cifrada si pasa por una red.
- **Verificación:** (1) Abrir el sistema con `http://` y comprobar que pasa a `https://` y que ningún dato viaja sin cifrar. (2) Con una herramienta de análisis de TLS, comprobar que se rechazan las versiones anteriores a 1.2, que se acepta la 1.3 y que el certificado es válido. (3) Entrar desde Chrome en Windows y en Android sin avisos de seguridad. (4) Revisar la configuración de la conexión con la base de datos.
- **Origen:** P7 (vendedores con celular propio y datos móviles), P22 (sistema en internet), P25 (temor a una filtración)
- **RN:** ninguna
- **Prioridad:** Must
- **Origen de la prioridad:** decisión 0008: el piloto usa datos reales y, sin esto, claves y saldos viajan legibles por redes que la empresa no controla
- **Depende de:** PA-62

### RNF-43. Claves de usuario guardadas con hash

- **Descripción:** El sistema nunca guarda la clave de un usuario; guarda solo su hash, hecho con un valor aleatorio distinto por usuario. El algoritmo es Argon2id con al menos 19 MiB de memoria, 2 iteraciones y paralelismo 1, el mínimo de OWASP (`docs/investigacion-seguridad.md`). Nadie puede consultar la clave de otro, tampoco el gerente ni el proveedor. La clave no aparece en registros, correos ni mensajes de error. La contraseña de las copias de cartera (RF-72) es otro caso: el sistema necesita usarla, así que se guarda cifrada y no con hash.
- **Verificación:** (1) Crear dos usuarios de prueba con la misma clave y comprobar que los valores guardados son distintos. (2) Buscar esa clave en la base de datos, los registros y un respaldo de prueba: cero resultados. (3) Revisar algoritmo y parámetros en la configuración. (4) Comprobar que ninguna pantalla muestra una clave guardada.
- **Origen:** P25 (temor a que alguien entre con la clave de un empleado)
- **RN:** ninguna
- **Prioridad:** Must
- **Origen de la prioridad:** decisión 0008: si se filtra la base de datos, las claves legibles darían acceso inmediato a todas las cuentas
- **Depende de:** ninguna

### RNF-44. Datos cifrados en el servidor

- **Descripción:** La base de datos y los archivos que guarda el sistema (incluidos los importados y los exportados, mientras existan) están cifrados en reposo con AES de 256 bits. OWASP pide 128 como mínimo y 256 como ideal (`docs/investigacion-seguridad.md`). La clave de cifrado no está en el repositorio ni junto a los datos. Es distinta de la que abre los respaldos (RNF-45): el sistema la necesita para funcionar, así que no la custodia el gerente. Límite: protege si alguien se lleva el disco; no protege si alguien entra con la clave de un usuario, administra el servidor o aprovecha una falla del sistema.
- **Verificación:** (1) Comprobar en la configuración real del alojamiento que el cifrado está activo en cada disco o servicio con datos, y guardar la evidencia. (2) Buscar la clave de cifrado en el repositorio y su historial: cero resultados. (3) Importar un archivo ficticio y comprobar que el lugar donde queda está cifrado.
- **Origen:** P23 (datos sensibles), P25 (temor a una filtración)
- **RN:** ninguna
- **Prioridad:** Must
- **Origen de la prioridad:** decisión 0008: el piloto guarda datos reales, y activarlo antes de cargarlos es más simple que cambiarlo después
- **Depende de:** PA-16, L-01

### RNF-45. Respaldos cifrados y recuperables

- **Descripción:** Todo respaldo del sistema está cifrado con AES de 256 bits desde que se guarda y mientras se traslada. Las copias automáticas que haga el alojamiento cuentan como respaldo: cumplen lo mismo o se desactivan. La copia de cartera que recibe el gerente es otra cosa (RF-72). Emanuel aprobó el tratamiento de las copias automáticas, la generación del par de claves, el borrado de la clave tras restaurar y la separación por empresa (decisión 0008, 2026-12-24).
  - **Par de claves:** el servidor cifra con una clave que no sirve para abrir. La que abre no está en el servidor ni junto a los respaldos. Se genera en presencia del gerente y el proveedor no conserva copia.
  - **Custodia:** la clave que abre la guarda el gerente. La segunda vía es una copia sellada con el abogado o el contador, sin acceso a los respaldos.
  - **Uso:** el proveedor recibe la clave solo cuando el gerente autoriza una restauración. Si el sistema está caído, la autorización se da por escrito fuera de él y se registra después. Al terminar, el proveedor borra la clave y deja constancia.
  - **Varias empresas:** antes de incorporar una segunda empresa, cada una tiene su respaldo y su clave propios.
  - **Límites:** restaurar depende de localizar a quien tenga la clave, y eso cuenta dentro de los plazos de RNF-12. Si se pierden las dos copias, los respaldos no se recuperan.
- **Verificación:** (1) Con datos ficticios y un par de claves de prueba, intentar abrir un respaldo con lo que hay en el servidor: no se puede. Restaurarlo con la clave que abre y comparar los registros con los originales. (2) Con autorización escrita del gerente, restaurar un respaldo real en un entorno aislado antes de terminar la puesta en marcha y cada 3 meses, medir el tiempo desde que se pide la clave y borrar la copia al terminar. (3) Comprobar que la copia sellada existe y sigue cerrada, y hacer al menos una prueba con ella. (4) Antes de la segunda empresa, comprobar que la clave de una no abre el respaldo de la otra.
- **Origen:** P25 (temor a una filtración); P18 (no perder pagos registrados); decisiones 0005, 0007 y 0008
- **RN:** RN-67, RN-70
- **Prioridad:** Must
- **Origen de la prioridad:** decisión 0008: un respaldo contiene los mismos datos reales que el sistema, y RNF-15 (Must) necesita poder restaurarlo
- **Depende de:** PA-16, PA-68, L-01

### RNF-46. Cierre de sesión por inactividad

- **Descripción:** La sesión se cierra sola tras un tiempo sin uso, y para seguir hay que volver a entrar. El tiempo depende del rol, no del equipo:
  - Administrador del proveedor: 15 minutos. Es la cuenta de mayor alcance.
  - Gerente, supervisor, cobradores y contador: 30 minutos, también en el celular. Permite una llamada de cobro sin volver a entrar.
  - Vendedor: 4 horas. Cubre el tiempo entre visitas con señal débil. Supera los rangos comunes de OWASP, de 2 a 30 minutos según el riesgo (`docs/investigacion-seguridad.md`); es un riesgo aceptado en la decisión 0008 y lo compensa el cierre a distancia (RNF-52).

  Cuenta como uso lo que hace la persona (tocar, escribir, cambiar de pantalla), no las actualizaciones automáticas. El cierre lo decide el servidor. Perder la señal no cierra la sesión por sí solo. En los roles de 15 y 30 minutos, un aviso 2 minutos antes permite continuar. Los tiempos son parámetros y se revisan tras un mes de piloto.
- **Verificación:** Con un usuario de cada rol: (1) dejar la sesión quieta hasta pasar su límite y comprobar que se piden de nuevo las credenciales y que el botón "atrás" no muestra datos; (2) repetir una solicitud con la sesión vencida, sin usar la pantalla: el servidor la rechaza; (3) usar el sistema justo antes del límite: la sesión sigue; (4) donde hay aviso, verlo y continuar; (5) como vendedor, quitar la señal 10 minutos y recuperarla: la sesión sigue abierta. Tras un mes de piloto, comprobar que la revisión quedó registrada.
- **Origen:** P7 (celulares propios, señal débil), P25 (entrada con la clave de un empleado)
- **RN:** ninguna
- **Prioridad:** Must
- **Origen de la prioridad:** decisión 0008: un equipo perdido o desatendido con la sesión abierta muestra datos reales sin pedir clave
- **Depende de:** ninguna

### RNF-47. Cédulas enmascaradas en pantalla

- **Descripción:** El gerente y Luis, los únicos que pueden ver la cédula (RF-04, M-21), la ven enmascarada: los 3 últimos dígitos, con una cantidad fija de puntos delante. Ejemplo ficticio: `•••••678`.
  - Pueden pulsar "Ver" para mostrarla completa. Se vuelve a ocultar al salir de la pantalla o a los 30 segundos.
  - Cada "Ver" queda registrado en la auditoría (RF-83) con usuario, cliente, fecha y hora, sin el número. Ese registro lo ve solo el gerente (RF-84, RN-58). Las consultas del propio gerente también se registran, y no puede borrarlas ni modificarlas.
  - Abrir la cédula para corregirla (RF-96) cuenta como consulta: aparece enmascarada también al editar y, si se muestra completa, queda registrada igual que cualquier "Ver".
  - El número completo no sale del servidor hasta que se pulsa "Ver". Tampoco aparece en los avisos de error de importación (RF-87), las copias de cartera (RF-72) ni los valores anterior y nuevo de la auditoría (RF-83). Las exportaciones están en RNF-54.
  - Si el RUC de una persona natural contiene o coincide con su cédula (PA-69), ese RUC se trata igual.
- **Verificación:** Con un cliente ficticio: (1) como gerente y como Luis, comprobar que se ve enmascarada y que la respuesta del servidor no trae el número completo antes de pulsar "Ver"; (2) pulsar "Ver", medir los 30 segundos y encontrar el registro; (3) buscar el número completo en un error de importación, una copia de cartera y la auditoría: cero resultados; (4) como gerente, pulsar "Ver", encontrar ese registro propio y los de Luis, e intentar borrarlos y modificarlos: se rechaza; (5) como Luis y con los demás roles, intentar consultar esos registros: se rechaza; (6) como gerente y como Luis, abrir la cédula para corregirla: aparece enmascarada; mostrarla completa y encontrar el registro.
- **Origen:** P23; 8.ª ronda (uso de la cédula y quién la ve); decisión 0008
- **RN:** RN-57, RN-58
- **Prioridad:** Must
- **Origen de la prioridad:** decisión 0008 (Emanuel, 2026-12-24): sin la máscara y el registro de cada consulta, la regla de que solo el gerente y Luis ven la cédula no se puede comprobar
- **Depende de:** PA-69, L-01

### RNF-48. Cédulas guardadas solo si hacen falta

- **Descripción:** La cédula se guarda solo para los dos usos que dio Carlos: distinguir clientes con nombre parecido y entregarla al abogado en un cobro judicial (8.ª ronda). El campo es opcional y se llena solo para los clientes que lo necesiten; no se guarda en ningún otro campo. La plantilla de importación no lleva columna de cédula (decisión 0008): ninguno de los dos usos la necesita al importar. La escriben, corrigen o quitan solo el gerente y Luis desde la ficha (RF-96). Una columna no prevista en la plantilla de importación se ignora con un aviso, sin guardar su contenido; el archivo no se rechaza por ella, solo si falta una columna obligatoria (RF-87). Las pantallas de texto libre advierten que no se escriban cédulas; el sistema no puede impedirlo del todo. Límite: si Rosa recibe un archivo que trae una columna de cédula de más, puede verla en el archivo original, fuera del sistema.
- **Verificación:** (1) Importar un cliente, que llega sin cédula: el sistema lo permite. (2) Revisar el modelo de datos: hay un solo campo de cédula. (3) Importar un archivo ficticio con una columna no prevista que contenga cédulas y buscar su contenido en la base de datos, los registros y los archivos guardados: cero resultados, y el archivo no se rechaza por esa columna. (4) Comprobar la advertencia en las pantallas de texto libre. (5) Revisar las plantillas de importación: ninguna tiene columna de cédula.
- **Origen:** P13 (la ficha del cliente incluye "RUC o cédula"); P23; 8.ª ronda; decisión 0008
- **RN:** ninguna
- **Prioridad:** Must
- **Origen de la prioridad:** decisión 0008: hay que aplicarlo antes de cargar datos reales, porque una cédula guardada de más queda expuesta desde que entra
- **Depende de:** PA-44, L-01

### RNF-49. Segundo paso para el administrador del proveedor

- **Descripción:** La cuenta de administrador del proveedor (decisión 0007) exige clave y segundo paso cada vez que entra. El segundo paso es una aplicación que genera códigos o una llave física de seguridad. No se usa un código por correo, que NIST no admite como segundo factor, ni por mensaje de texto, que OWASP desaconseja con datos personales (`docs/investigacion-seguridad.md`). Hay códigos de recuperación de un solo uso, guardados fuera del equipo habitual. El segundo paso del gerente está en RF-79.
- **Verificación:** (1) Entrar con la clave correcta y sin segundo paso: no accede. (2) Con un código incorrecto o ya usado: no accede. (3) Con ambos correctos: accede. (4) Usar un código de recuperación dos veces: solo sirve la primera. (5) Comprobar que no se puede desactivar el segundo paso desde la propia cuenta.
- **Origen:** P25 (entrada con la clave de otro); decisión 0007
- **RN:** ninguna
- **Prioridad:** Must
- **Origen de la prioridad:** decisión 0008: es la cuenta de mayor alcance y ejecuta el borrado definitivo (RN-60)
- **Depende de:** ninguna

### RNF-50. Registro de intentos de acceso fallidos

- **Descripción:** Cada intento fallido de entrar queda registrado con fecha y hora de Panamá, cuenta, empresa si la tiene, dirección de internet (IP), tipo de navegador y motivo (clave incorrecta, segundo paso incorrecto, usuario desactivado o usuario inexistente).
  - Nunca se guarda la clave ni el código escritos. Si la cuenta no existe, se anota "usuario inexistente" sin guardar el texto, porque es común escribir la clave en la casilla del usuario.
  - Los intentos sobre cuentas de una empresa llevan `tenant_id` y los ve solo su gerente, junto a la auditoría.
  - Los intentos sobre cuentas inexistentes o del administrador van a una tabla aparte sin `tenant_id`, única excepción aprobada (decisión 0008). No guarda datos de clientes y solo la ve el administrador.
  - Nadie de la distribuidora puede modificarlos ni borrarlos.
  - Aparecen en 1 minuto o menos. Se propone conservarlos 12 meses; el plazo se define en PA-61.
- **Verificación:** (1) Provocar un fallo de cada motivo y comprobar los datos registrados, la tabla donde quedan y que aparecen antes de 1 minuto. (2) Escribir una clave de prueba reconocible en la casilla de clave y en la de usuario, y buscarla en todos los registros: cero resultados. (3) Con dos empresas ficticias, comprobar que cada gerente ve solo los de la suya, que los demás roles no ven ninguno y que nadie de una distribuidora ve la tabla sin empresa. (4) Intentar modificar un registro: se rechaza.
- **Origen:** P25 (alguien entra con la clave de un empleado: "Pasa más de lo que se cree"); P23 (la auditoría, solo el gerente)
- **RN:** RN-58
- **Prioridad:** Must
- **Origen de la prioridad:** decisión 0008: lo que no se registra no se puede reconstruir después, y ayuda a decir qué pasó en una filtración (RNF-20)
- **Depende de:** PA-61, L-01

### RNF-51. Límite de intentos de clave

- **Descripción:** El sistema frena a quien prueba claves o códigos del segundo paso una y otra vez.
  - Tras 5 fallos seguidos en una cuenta hay que esperar 1 minuto. La espera se duplica con cada fallo nuevo, hasta 15 minutos. OWASP y NIST no recomiendan un número concreto; estas cifras las aprobó Emanuel (decisión 0008, 2026-12-24).
  - Al llegar a 100 fallos seguidos, la clave deja de servir y hay que recuperarla (RNF-53). Es el máximo que admite NIST (`docs/investigacion-seguridad.md`).
  - Durante la espera se rechaza también la clave correcta, y esos intentos no suman fallos. Entrar bien pone la cuenta a cero.
  - La espera es temporal para que nadie pueda dejar fuera a otra persona de forma permanente. Recuperar la clave la levanta.
  - El mensaje es el mismo si la cuenta existe o no.
- **Verificación:** Con un usuario ficticio: (1) fallar 5 veces y comprobar que la clave correcta se rechaza durante 1 minuto y funciona después; (2) seguir fallando y medir que la espera crece hasta 15 minutos y no más; (3) simular 100 fallos seguidos: la clave correcta ya no sirve hasta recuperarla; (4) recuperar la clave durante una espera y entrar; (5) repetir con el código del segundo paso; (6) comparar los mensajes de una cuenta existente y una inexistente: son iguales.
- **Origen:** P25 (entrada con la clave de un empleado); decisión 0008
- **RN:** ninguna
- **Prioridad:** Must
- **Origen de la prioridad:** decisión 0008: RNF-50 registra los intentos, pero no los frena
- **Depende de:** ninguna

### RNF-52. Cierre de sesiones de usuarios desactivados o celular perdido

- **Descripción:** Las sesiones abiertas de un usuario se pueden cerrar sin tener su equipo.
  - Cuando el gerente desactiva a un usuario (RF-76), se cierran todas sus sesiones, en todos sus equipos.
  - Ante un celular perdido, el gerente (solo de usuarios de su empresa) o el administrador del proveedor cierran a distancia todas las sesiones de ese usuario, sin desactivarlo. El administrador lo hace sin ver datos de clientes.
  - Desde ese momento, el servidor rechaza cualquier solicitud de esas sesiones. Para volver, el usuario necesita su clave y, si le corresponde, el segundo paso.
  - Cada cierre queda registrado en la auditoría con quién lo hizo, a quién y cuándo.
  - Límite: lo que ya estaba en la pantalla sigue visible hasta que el equipo intente conectarse.
- **Verificación:** Con un usuario ficticio y la sesión abierta en dos equipos: (1) desactivarlo y comprobar que la siguiente solicitud de ambos se rechaza y que no puede entrar; (2) reactivarlo, abrir sesión y cerrarla como administrador: la siguiente solicitud se rechaza y el usuario puede volver a entrar con su clave; (3) comprobar que el administrador no vio datos de clientes; (4) como gerente, cerrar las sesiones sin desactivarlo: la siguiente solicitud se rechaza, el usuario sigue activo y puede volver a entrar; (5) como gerente de otra empresa ficticia, intentar cerrarlas: se rechaza; con un rol distinto del gerente, también; (6) encontrar en la auditoría cada uno de los cierres hechos.
- **Origen:** P7 (celulares propios de los vendedores), P25; decisión 0008
- **RN:** RN-57
- **Prioridad:** Must
- **Origen de la prioridad:** decisión 0008: RF-76 impide volver a entrar, pero no cierra una sesión abierta; compensa además las 4 horas del vendedor (RNF-46)
- **Depende de:** ninguna

### RNF-53. Reglas de claves, primera clave y recuperación

- **Descripción:** Las claves se rigen por las reglas de NIST (`docs/investigacion-seguridad.md`).
  - **Largo:** al menos 15 caracteres para quien entra solo con clave y al menos 8 para quien usa segundo paso (gerente y administrador). Se aceptan hasta 64 o más, para poder usar una frase de varias palabras. El mínimo de 15 admite frases de contraseña y pegar desde un gestor, sin reglas de composición, y se revisa tras un mes de piloto (decisión 0008).
  - **Sin trabas inútiles:** no se obliga a mezclar mayúsculas, números o símbolos ni a cambiar la clave cada cierto tiempo. Se cambia si hay indicios de que alguien la conoce. Se puede pegar y usar el gestor de claves del navegador.
  - **Claves conocidas:** se rechazan las comunes o ya filtradas, sin enviar la clave completa a ningún servicio externo.
  - **Primera clave:** el gerente crea el usuario (RF-76) y el sistema envía a esa persona un enlace para elegir su clave. Nadie más la conoce. El enlace sirve una vez y vence a las 24 horas. Las guías no dan cifra; la aprobó Emanuel (decisión 0008, 2026-12-24).
  - **Recuperación:** quien olvida su clave pide un enlace que sirve una vez y vence a 1 hora (las guías no dan cifra; la aprobó Emanuel, decisión 0008, 2026-12-24). La respuesta es igual si la cuenta existe o no. No salta el segundo paso.
  - **Después de recuperar:** se cierran las demás sesiones, se avisa al usuario por correo, sin la clave, y hay que entrar con la clave nueva.
  - Los enlaces van al correo del usuario. Todos los vendedores tienen correo y, a quien no, Carlos le crea uno de la empresa (PA-70).
- **Verificación:** (1) Probar claves de 14 y 15 caracteres con un vendedor, y de 7 y 8 con el gerente. (2) Aceptar una frase larga solo con minúsculas y espacios, pegada desde un gestor; rechazar una clave de la lista de comunes. (3) Crear un usuario y comprobar que el gerente no ve ninguna clave. (4) Usar cada enlace dos veces y después de vencido: se rechaza. (5) Pedir la recuperación de una cuenta existente y de una inexistente: la respuesta es igual. (6) Recuperar la clave del gerente: se sigue pidiendo el segundo paso, las otras sesiones se cierran y llega el aviso. Tras un mes de piloto, comprobar que la revisión del mínimo de 15 quedó registrada.
- **Origen:** P25 (entrada con la clave de un empleado); decisión 0008; 8.ª ronda, cierre (correo de los vendedores)
- **RN:** ninguna
- **Prioridad:** Must
- **Origen de la prioridad:** decisión 0008: sin reglas ni entrega segura, una clave débil o conocida por otra persona anula las demás medidas
- **Depende de:** ninguna

### RNF-54. Exportaciones sin cédula y con registro

- **Descripción:** Ningún archivo de Excel que exporta un usuario contiene cédulas, tampoco si exporta el gerente o Luis. Si el RUC de una persona natural contiene o coincide con su cédula (PA-69), se trata igual. Cada exportación queda registrada en la auditoría con quién la hizo, cuándo y qué reporte fue. La única excepción es la entrega de todos los datos al terminar el servicio (RF-82). Función: RF-61.
- **Verificación:** Con clientes ficticios que tengan cédula: (1) exportar cada reporte con cada rol que puede hacerlo y buscar las cédulas en todas las hojas y columnas, también las ocultas: cero resultados; (2) como gerente, encontrar en la auditoría cada exportación con usuario, fecha, hora y reporte.
- **Origen:** P25 (temor a un Excel reenviado a quien no debía); 8.ª ronda, continuación
- **RN:** RN-57, RN-58
- **Prioridad:** Must
- **Origen de la prioridad:** decisión 0008: un archivo exportado sale del control del sistema
- **Depende de:** PA-69

### RNF-55. Clave en los archivos exportados

- **Descripción:** Cada Excel exportado necesita una clave para abrirse y su contenido está cifrado. Quien exporta elige la clave en ese momento, con al menos 15 caracteres; el sistema no la guarda y advierte que no se envíe junto con el archivo (aprobado por Emanuel, decisión 0008, 2026-12-24). No incluye las copias de cartera, cuya contraseña ya exige RF-72.
- **Verificación:** (1) Exportar un reporte y abrirlo en Excel: pide la clave y no abre con una incorrecta. (2) Abrir el archivo con un programa que muestre su contenido sin la clave: no se lee ningún dato. (3) Buscar la clave en la base de datos y los registros: cero resultados.
- **Origen:** P25; 8.ª ronda, continuación
- **RN:** ninguna
- **Prioridad:** Should
- **Origen de la prioridad:** decisión 0008: Emanuel la fijó como Should
- **Depende de:** ninguna

---

## 4. Retención de datos

El sistema no borra en el uso diario (RN-59, RF-83), salvo la cédula, que el gerente o Luis pueden quitar (RF-96). El borrado definitivo (RF-81) y la entrega de datos al dejar el servicio (RF-82) ya son funciones de 06.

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
| Cifrado, duración de sesiones y reglas de claves | Las notas no los piden. Los decidió Emanuel (decisión 0008) y están en RNF-42 a RNF-46, RNF-51 y RNF-53. |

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
| RNF-42 | Must | ninguna |
| RNF-43 | Must | ninguna |
| RNF-44 | Must | ninguna |
| RNF-45 | Must | RN-67, RN-70 |
| RNF-46 | Must | ninguna |
| RNF-47 | Must | RN-57, RN-58 |
| RNF-48 | Must | ninguna |
| RNF-49 | Must | ninguna |
| RNF-50 | Must | RN-58 |
| RNF-51 | Must | ninguna |
| RNF-52 | Must | RN-57 |
| RNF-53 | Must | ninguna |
| RNF-54 | Must | RN-57, RN-58 |
| RNF-55 | Should | ninguna |

## RN que siguen sin cobertura

Se revisaron RN-01 a RN-101 contra la trazabilidad de 06 y la de este documento. Quedan sin ningún RF ni RNF:

| RN | Motivo |
|---|---|
| RN-69 | Regla del proceso de desarrollo, no del producto. Está en `CLAUDE.md`. |
| RN-79 | Tarea manual de migración: Rosa y el supervisor resuelven los duplicados antes de cargar. |
| RN-98 | No es una regla aparte: se fusionó en RN-07. |

**Cubiertas solo por requisitos que no entran al MVP (Could o Won't):** RN-09, RN-10, RN-32, RN-33, RN-42, RN-43, RN-44, RN-45, RN-60, RN-66, RN-72, RN-88, RN-91.

**Cubiertas, pero sin ningún Must** (entre las que motivaron este documento): RN-62, RN-63, RN-64 y RN-65 solo tienen RNF Should.

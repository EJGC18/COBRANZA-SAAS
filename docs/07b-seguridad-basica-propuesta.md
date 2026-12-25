# Seguridad básica: propuesta de requisitos no funcionales

Fecha: 2026-12-24. Estado: integrada en `docs/07-requisitos-no-funcionales.md` con cambios, por la decisión 0008 (`docs/decisiones/0008-seguridad-basica.md`). Este documento queda como histórico: si algo difiere, valen el 07 y la decisión.

## Cómo leer este documento

Son nueve requisitos no funcionales (RNF) nuevos, con el formato del 07 y numerados desde RNF-42.

- **Qué viene de Carlos:** solo lo que cita una respuesta de la entrevista (P23, P25...) o una validación. Carlos no pidió cifrado, tiempos de sesión ni reglas de claves. Sí dijo que teme que un competidor vea sus clientes y saldos, y que alguien entre con la clave de un empleado (P25).
- **Qué es propuesta:** todo lo técnico y toda cifra marcada "(propuesta)", con su motivo.
- **"Por verificar":** guías externas (OWASP) o datos citados de memoria, sin consultar la fuente. Hay que comprobarlos antes de usarlos.
- **Línea "RN":** dice "ninguna" cuando ninguna regla de negocio pide eso directamente. "Respaldo" explica en qué se apoya la propuesta.
- **Prioridad:** el 07 reserva Must para lo que pidió Carlos o subió Emanuel por decisión expresa. Los Must de aquí solo lo serán si Emanuel los aprueba.

**Palabras técnicas**

- **HTTPS (cifrado en tránsito):** la información viaja codificada entre el equipo y el servidor; quien la intercepte no puede leerla.
- **Cifrado en reposo:** la información está codificada donde se guarda; quien se lleve el disco o el archivo no puede leerla sin la clave de cifrado.
- **Hash:** transformación de una sola vía. El sistema comprueba si una clave es correcta sin guardar la clave ni poder recuperarla.
- **Segundo factor o segundo paso:** además de la clave, se pide otra prueba, como un código que cambia en el celular.
- **Clave de usuario** es la que escribe una persona para entrar. **Clave de cifrado** es la que usa el sistema para leer datos cifrados.

## Resumen

| RNF | Título | Prioridad | Depende de |
|---|---|---|---|
| RNF-42 | Conexión cifrada (HTTPS) | Must | PA-60, PA-62 |
| RNF-43 | Claves de usuario guardadas con hash | Must | PA-60 |
| RNF-44 | Datos cifrados en el servidor | Must | PA-16, PA-60, L-01 |
| RNF-45 | Respaldos cifrados y recuperables | Must | PA-16, PA-60, PA-68, L-01 |
| RNF-46 | Cierre de sesión por inactividad | Must | PA-60 |
| RNF-47 | Cédulas enmascaradas en pantalla | Should | PA nueva (uso de la cédula), L-01 |
| RNF-48 | Cédulas guardadas solo si hacen falta | Must | PA nueva (uso de la cédula), PA-44, L-01 |
| RNF-49 | Segundo paso para el administrador del proveedor | Should | PA-52 |
| RNF-50 | Registro de intentos de acceso fallidos | Must | PA-61, L-01 |

Son 7 Must y 2 Should. Si se aprueban todos así, el 07 pasaría de 40 a 49 RNF: 31 Must, 16 Should y 2 Won't.

---

## Requisitos propuestos

### RNF-42. Conexión cifrada (HTTPS)

- **Descripción:** Toda comunicación entre el navegador y el sistema va por HTTPS, con TLS 1.2 o superior (propuesta: las versiones anteriores se consideran inseguras) y un certificado válido. Una dirección escrita con `http://` lleva a la versión segura sin mostrar ni recibir datos antes. La conexión entre la aplicación y la base de datos también va cifrada si pasa por una red.
- **Verificación:** (1) Abrir el sistema con `http://` y comprobar que pasa a `https://` y que ningún dato viaja sin cifrar. (2) Con una herramienta de análisis de TLS, comprobar que se rechazan las versiones anteriores a 1.2 y que el certificado es válido. (3) Entrar desde Chrome en Windows y en Android sin avisos de seguridad. (4) Revisar la configuración de la conexión con la base de datos.
- **Origen:** propuesta técnica; P7 (vendedores con celular propio y datos móviles), P22 (sistema en internet), P25 (temor a una filtración)
- **RN:** ninguna
- **Prioridad:** Must
- **Origen de la prioridad:** propuesta: el piloto usa datos reales y, sin esto, claves y saldos viajan legibles por redes que la empresa no controla
- **Depende de:** PA-60 (qué se exige de cifrado), PA-62 (versiones mínimas de Chrome, Windows y Android)
- **Respaldo:** decisión 0006, por su motivo: los datos son sensibles y un competidor los aprovecharía. Ninguna RN pide HTTPS.
- **Estado:** propuesta, pendiente de Emanuel

### RNF-43. Claves de usuario guardadas con hash

- **Descripción:** El sistema nunca guarda la clave de un usuario; guarda solo su hash, hecho con un algoritmo lento diseñado para claves y un valor aleatorio distinto por usuario (la "sal"). Se propone Argon2id con al menos 19 MiB de memoria y 2 iteraciones (propuesta: mínimo que recomienda OWASP, por verificar). Nadie puede consultar la clave de otro, tampoco el gerente ni el proveedor. La clave no aparece en registros, correos ni mensajes de error.
- **Verificación:** (1) Crear dos usuarios de prueba con la misma clave y comprobar que los valores guardados son distintos. (2) Buscar esa clave en la base de datos, los registros y un respaldo de prueba: cero resultados. (3) Revisar algoritmo y parámetros en la configuración. (4) Comprobar que ninguna pantalla muestra una clave guardada.
- **Origen:** propuesta técnica; P25 (temor a que alguien entre con la clave de un empleado)
- **RN:** ninguna
- **Prioridad:** Must
- **Origen de la prioridad:** propuesta: si se filtra la base de datos, las claves legibles darían acceso inmediato a todas las cuentas, y corregirlo después obliga a cambiar todas las claves
- **Depende de:** PA-60 (reglas de claves)
- **Respaldo:** decisión 0006, por su motivo: cita el temor a que alguien entre con la clave de un empleado. RN-68 no aplica: trata de claves del banco.
- **Estado:** propuesta, pendiente de Emanuel

La contraseña de las copias de cartera (RN-87) es otro caso: el sistema necesita usarla para proteger cada archivo, así que no puede guardarse con hash. Debe guardarse cifrada.

### RNF-44. Datos cifrados en el servidor

- **Descripción:** La base de datos y los archivos que guarda el sistema (incluidos los importados y los exportados, mientras existan) están cifrados en reposo con AES de 256 bits (propuesta: estándar de uso común). La clave de cifrado no está en el repositorio ni junto a los datos. **Límite:** protege si alguien se lleva el disco o una copia; no protege si alguien entra con la clave de un usuario o aprovecha una falla del sistema. De eso se ocupan RNF-17, RF-77 y los demás requisitos de este documento.
- **Verificación:** (1) Comprobar en la configuración real del alojamiento que el cifrado está activo en cada disco o servicio con datos, y guardar la evidencia. (2) Buscar la clave de cifrado en el repositorio y su historial: cero resultados. (3) Importar un archivo ficticio y comprobar que el lugar donde queda está cifrado.
- **Origen:** propuesta técnica; P23 (datos sensibles), P25 (temor a una filtración)
- **RN:** ninguna
- **Prioridad:** Must
- **Origen de la prioridad:** propuesta: el piloto guarda datos reales, y activarlo antes de cargarlos es más simple que cambiarlo después
- **Depende de:** PA-16 (el alojamiento, aún sin definir, determina cómo se activa y quién administra la clave), PA-60, L-01 (si la norma exige medidas concretas)
- **Respaldo:** decisión 0003: PostgreSQL se eligió para proteger los datos de cada empresa, y el alojamiento queda pendiente. Decisión 0006, por la sensibilidad de los datos.
- **Estado:** propuesta, pendiente de Emanuel

### RNF-45. Respaldos cifrados y recuperables

- **Descripción:** Todo respaldo del sistema está cifrado con AES de 256 bits (propuesta: igual que RNF-44) desde que se guarda y mientras se traslada. Su clave de cifrado se guarda en un lugar distinto del respaldo. Hay una segunda vía documentada para obtenerla si falta la persona que la custodia (propuesta: sin la clave, el respaldo no sirve). Trata de los respaldos del sistema; la copia de cartera que recibe el gerente es RF-72.
- **Verificación:** (1) Intentar leer un respaldo de prueba sin la clave: no se puede. (2) Restaurarlo con la clave en un entorno de prueba y comparar los registros con los originales. (3) Repetir la restauración obteniendo la clave por la segunda vía. (4) Hacerlo antes del piloto y cada 3 meses (propuesta: frecuencia asumible para una persona que detecta a tiempo una clave perdida).
- **Origen:** propuesta técnica; P25 (temor a una filtración); P18 (no perder pagos registrados)
- **RN:** ninguna
- **Prioridad:** Must
- **Origen de la prioridad:** propuesta: un respaldo contiene los mismos datos reales que el sistema, y RNF-15 (Must) depende de poder restaurarlo
- **Depende de:** PA-16 (dónde se guardan), PA-60, PA-68 (frecuencia, conservación y tiempo de restauración), L-01
- **Respaldo:** decisión 0005 (continuidad): el sistema no puede depender de una sola persona, tampoco para la clave de los respaldos. RNF-17 incluye los respaldos en la separación entre empresas.
- **Estado:** propuesta, pendiente de Emanuel

La segunda vía no debería ser entregar la clave a Carlos si el respaldo contiene datos de varias empresas: podría leer los de las demás (RN-70).

### RNF-46. Cierre de sesión por inactividad

- **Descripción:** La sesión se cierra sola tras un tiempo sin uso, y para seguir hay que volver a entrar. Tiempos por rol:

  | Rol | Tiempo sin uso (propuesta) | Motivo |
  |---|---|---|
  | Administrador del proveedor | 15 minutos | Es la cuenta de mayor alcance y se usa poco. |
  | Gerente, supervisor, cobradores y contador | 30 minutos | Ven mucha información. Permite una llamada de cobro sin tener que volver a entrar. |
  | Vendedor | 4 horas | Cubre el tiempo entre visitas. Con señal débil, volver a entrar es lento, y solo ve a sus clientes. |

  El tiempo depende del rol, no del equipo: el gerente tiene 30 minutos también en su celular. Cuenta como uso lo que hace la persona (tocar, escribir, cambiar de pantalla), no las actualizaciones automáticas. El cierre lo decide el servidor. Perder la señal no cierra la sesión por sí solo. En los roles de 15 y 30 minutos, un aviso 2 minutos antes permite continuar (propuesta: evita perder lo que se está escribiendo). Los tiempos son parámetros, para ajustarlos con lo que se aprenda en el piloto.
- **Verificación:** Con un usuario de cada rol: (1) dejar la sesión quieta hasta pasar su límite y comprobar que se piden de nuevo las credenciales y que el botón "atrás" no muestra datos; (2) repetir una solicitud con la sesión vencida, sin usar la pantalla: el servidor la rechaza; (3) usar el sistema justo antes del límite: la sesión sigue; (4) ver el aviso y continuar; (5) como vendedor, quitar la señal 10 minutos y recuperarla: la sesión sigue abierta.
- **Origen:** propuesta técnica; P7 (celulares propios, señal débil; el gerente usa más el celular), P25 (entrada con la clave de un empleado)
- **RN:** ninguna
- **Prioridad:** Must
- **Origen de la prioridad:** propuesta: los vendedores usan su propio celular, y un equipo perdido o desatendido con la sesión abierta muestra datos reales sin pedir clave
- **Depende de:** PA-60 (duración de sesiones)
- **Respaldo:** decisión 0006, por su motivo: evitar el acceso de quien no corresponde. RN-74 protege la entrada del gerente, pero no una sesión que ya quedó abierta.
- **Estado:** propuesta, pendiente de Emanuel

OWASP sugiere de 15 a 30 minutos para aplicaciones de bajo riesgo y menos para las de alto riesgo (por verificar). Las 4 horas del vendedor superan ese rango: es una concesión al trabajo en la calle. Pesa más si se aprueba también cerrar a distancia la sesión de un celular perdido (ver "Otras carencias detectadas").

### RNF-47. Cédulas enmascaradas en pantalla

- **Descripción:** Si se guardan cédulas (RNF-48), la pantalla muestra solo los 3 últimos dígitos (propuesta: bastan para distinguir a una persona sin revelar el número), con una cantidad fija de puntos delante. Ejemplo ficticio: `•••••678`.
  - Solo los roles que M-21 autoriza (gerente, cobradores y el vendedor con los clientes de su ruta) ven el número enmascarado y pueden pulsar "Ver" para mostrarlo completo.
  - Se vuelve a ocultar al salir de la pantalla o a los 30 segundos (propuesta: tiempo para leerlo o copiarlo).
  - Cada "Ver" queda registrado con usuario, cliente, fecha y hora, sin el número.
  - El supervisor y el contador no reciben la cédula, ni siquiera enmascarada (RF-04).
  - El número completo no sale del servidor hasta que se pulsa "Ver". Tampoco aparece en exportaciones (RF-61), copias de cartera (RF-72), avisos de error de importación (RF-87) ni en los valores anterior y nuevo de la auditoría (RF-83). La excepción es la entrega de todos los datos al terminar el servicio (RF-82).
- **Verificación:** Con un cliente ficticio y un usuario de cada rol: (1) comprobar qué ve cada uno; (2) revisar la respuesta del servidor antes de pulsar "Ver": no trae el número completo, y para el supervisor y el contador no trae el campo; (3) pulsar "Ver", medir los 30 segundos y encontrar el registro; (4) buscar el número completo en una exportación, una copia de cartera, un error de importación y la auditoría: cero resultados.
- **Origen:** petición de Emanuel; P23 (las cédulas son datos sensibles; las ve quien las necesite para su trabajo); validación PA-25 (supervisor sin cédulas) y PA-34 (contador sin datos personales)
- **RN:** ninguna
- **Prioridad:** Should
- **Origen de la prioridad:** propuesta: el control principal, que cada rol vea solo lo suyo, ya es Must (RF-04); esto añade una capa y solo aplica si se guardan cédulas
- **Depende de:** PA nueva (para qué se usa la cédula y quién necesita verla completa), L-01
- **Respaldo:** M-21, que define quién ve la cédula: esta propuesta no quita ni da permisos, solo añade un paso. RN-72 no lo cubre: trata de fotos de comprobantes, que están fuera del MVP (RF-32) y donde este enmascarado no funciona.
- **Estado:** propuesta, pendiente de Emanuel

### RNF-48. Cédulas guardadas solo si hacen falta

- **Descripción:** El sistema guarda la cédula solo si existe un uso concreto, escrito y aprobado. Mientras no exista, no hay campo de cédula en los formularios ni en la plantilla de importación, y una columna no prevista en el archivo se ignora con un aviso, sin guardar su contenido. Si se aprueba un uso, el campo es opcional y se guarda solo para los clientes que lo necesiten. **Límite:** el sistema no puede impedir que alguien escriba una cédula en una nota de texto libre; las pantallas de notas lo advierten.
- **Verificación:** (1) Comprobar que existe la decisión escrita con el uso, o que no hay campo de cédula en el modelo de datos, los formularios ni la plantilla. (2) Importar un archivo ficticio con una columna "cédula" no prevista y buscar su contenido en la base de datos, los registros y los archivos guardados: cero resultados. (3) Si el uso se aprobó, crear un cliente sin cédula: el sistema lo permite.
- **Origen:** petición de Emanuel; P13 (la ficha del cliente incluye "RUC o cédula"); P23
- **RN:** ninguna
- **Prioridad:** Must
- **Origen de la prioridad:** propuesta: hay que decidirlo antes de cargar datos reales, porque después nadie borra en el uso diario (RN-59) y quitarlas exige el borrado formal de RN-60
- **Depende de:** PA nueva (para qué se usa la cédula), PA-44 (columnas de la plantilla y dato que identifica al cliente), L-01
- **Respaldo:** decisión 0006, por analogía: conceder solo lo necesario. La decisión habla de permisos, no de qué datos se guardan.
- **Estado:** propuesta, pendiente de Emanuel

Las notas nombran la cédula (P13, P23), pero no dicen para qué se necesita. Como Carlos la incluyó entre los datos que entran, no debe quitarse sin preguntarle.

### RNF-49. Segundo paso para el administrador del proveedor

- **Descripción:** La cuenta de administrador del proveedor (decisión 0007) exige clave y segundo paso cada vez que entra. Se propone una aplicación que genera códigos o una llave física de seguridad (propuesta: un código por correo o mensaje de texto cae si alguien controla ese correo o ese número). Hay códigos de recuperación de un solo uso, guardados fuera del equipo habitual.
- **Verificación:** (1) Entrar con la clave correcta y sin segundo paso: no accede. (2) Con un código incorrecto o ya usado: no accede. (3) Con ambos correctos: accede. (4) Usar un código de recuperación dos veces: solo sirve la primera. (5) Comprobar que no se puede desactivar el segundo paso desde la propia cuenta.
- **Origen:** petición de Emanuel; decisión 0007
- **RN:** ninguna
- **Prioridad:** Should
- **Origen de la prioridad:** petición de Emanuel (ver la recomendación en "Decisiones que necesita Emanuel")
- **Depende de:** PA-52 (solo si se quiere el mismo método que para el gerente)
- **Respaldo:** decisión 0007 (define el rol). RN-60 y RN-67 limitan lo que el proveedor puede hacer y ver; este requisito dificulta que otra persona use esa cuenta para saltárselo. RN-74 cubre solo al gerente.
- **Estado:** propuesta, pendiente de Emanuel

**Diferencia con lo pedido:** Emanuel pidió este punto como Should para gerente y administrador. El del gerente ya es Must en el MVP (RF-79, RN-74, validación PA-12), así que aquí no se repite ni se baja.

### RNF-50. Registro de intentos de acceso fallidos

- **Descripción:** Cada intento fallido de entrar queda registrado con fecha y hora de Panamá, cuenta, empresa, dirección de internet (IP), tipo de navegador y motivo (clave incorrecta, segundo paso incorrecto o usuario desactivado).
  - Nunca se guarda la clave ni el código escritos.
  - Si la cuenta no existe, se anota "usuario inexistente" sin guardar el texto (propuesta: es común escribir la clave en la casilla del usuario).
  - Los intentos sobre cuentas de una empresa los ve solo su gerente, junto a la auditoría.
  - Los intentos sobre cuentas inexistentes o del administrador no pertenecen a ninguna empresa: van a un registro técnico aparte que solo ve el administrador.
  - Nadie de la distribuidora puede modificarlos ni borrarlos.
  - Aparecen en 1 minuto o menos (propuesta: permite revisarlos mientras ocurre el problema) y se conservan 12 meses (propuesta: cubre la investigación de un problema descubierto tarde).
- **Verificación:** (1) Provocar un fallo de cada motivo y comprobar los datos registrados y que aparecen antes de 1 minuto. (2) Escribir una clave de prueba reconocible en la casilla de clave y en la de usuario, y buscarla en todos los registros: cero resultados. (3) Con dos empresas ficticias, comprobar que cada gerente ve solo los de la suya y que los demás roles no ven ninguno. (4) Intentar modificar un registro: se rechaza.
- **Origen:** petición de Emanuel; P25 (alguien entra con la clave de un empleado: "Pasa más de lo que se cree"); P23 (la auditoría, solo el gerente)
- **RN:** RN-58
- **Prioridad:** Must
- **Origen de la prioridad:** propuesta: lo que no se registra no se puede reconstruir después, y ayuda a decir qué pasó en una filtración (RNF-20, Must)
- **Depende de:** PA-61 (cuánto se conserva la auditoría que no es de facturas, pagos ni gestiones), L-01 (la IP podría ser un dato personal)
- **Respaldo:** RN-58, en quién puede verlo. RN-57 y RF-83 registran cambios de datos, no intentos de entrada: por eso hace falta este requisito.
- **Estado:** propuesta, pendiente de Emanuel

---

## Lo que ya está cubierto y no se repite

| Tema | Dónde está |
|---|---|
| Separación entre empresas, incluidos los respaldos | RF-75, RNF-17 |
| Usuarios, roles y rechazo de lo no concedido | RF-76, RF-77, RF-78 |
| Quién ve los datos personales | RF-04 |
| Doble verificación del gerente (Must) | RF-79 |
| Acceso del proveedor con autorización del gerente (Should) | RF-80 |
| Auditoría de cambios y su consulta | RF-83, RF-84 |
| No guardar claves del banco ni tarjetas | RNF-18 |
| Copia de cartera con contraseña y solo al gerente | RF-72, RNF-16 |
| Saber dónde están los datos y respaldos | RNF-19, RNF-39 |
| Aviso de una filtración | RNF-20, RNF-40 |
| Protección y borrado de datos personales según la ley | RNF-37, RNF-38 |

## Decisiones que necesita Emanuel

| N.º | Decisión | Recomendación |
|---|---|---|
| 1 | ¿Se aprueban los siete Must? | Sí, antes de cargar datos reales. Al aprobarlos, registrarlos como decisión expresa, para cumplir la definición de Must del 07. |
| 2 | ¿El segundo paso del administrador sigue como Should o sube a Must? | Subirlo a Must. Es la cuenta de mayor alcance: atiende a todas las empresas y ejecuta el borrado definitivo. Hoy quedaría menos protegida que la del gerente, que solo ve la suya. El costo es bajo si se reutiliza lo construido para RF-79. |
| 3 | ¿Se aceptan 15 minutos, 30 minutos y 4 horas? | Sí para el piloto, y revisarlos al mes con Rosa, Luis y dos vendedores. |
| 4 | ¿Se guardan cédulas en el piloto? | No, hasta que Carlos diga para qué las necesita. Es el dato que menos cuesta proteger si no se guarda. |
| 5 | ¿Quién custodia la clave de los respaldos y cuál es la segunda vía? | Emanuel la custodia, con una copia sellada en otro lugar seguro y un procedimiento escrito. Cuando haya suplente (RNF-41), que el suplente sea la segunda vía. |
| 6 | ¿RF-80 (autorizar el acceso del proveedor) entra en el piloto? | Sí. Está como Should y depende de PA-43, pero con datos reales es lo que hace cumplir RN-67. |
| 7 | ¿Dónde se guardan los registros que no son de ninguna empresa? | En un registro técnico aparte. `CLAUDE.md` pide `tenant_id` en toda tabla: conviene dejar esta excepción como decisión escrita. |

## Preguntas sin respuesta

**En preguntas que ya existen**

| PA | Qué falta |
|---|---|
| PA-16 | Dónde se alojan los datos: condiciona cómo se cumplen RNF-44 y RNF-45. Cifrar no resuelve la duda legal L-04. |
| PA-44 | Si la plantilla lleva cédula y si se usa para reconocer a un cliente al reimportar. |
| PA-52 | Método del segundo paso del gerente. Con RNF-46 lo repetirá tras 30 minutos sin uso: el método debe ser rápido en el celular. |
| PA-60 | Este documento propone respuesta a cifrado y duración de sesiones. Siguen abiertas las reglas de claves, la protección de las exportaciones, y el canal y el plazo de los avisos. |
| PA-61 | Cuánto se conservan los intentos fallidos. Propuesta: 12 meses. |
| PA-62 | Versiones mínimas de Chrome, Windows y Android, para confirmar que aceptan RNF-42. |
| PA-68 | Cada cuánto se respalda, cuánto se guardan los respaldos y en cuánto tiempo se restauran. |

**Propuestas como PA nueva (sin numerar)**

1. **Uso de la cédula (decide Carlos).** ¿Para qué se necesita la cédula de un cliente? ¿Hace falta para todos o solo para los que no tienen RUC? ¿Quién necesita verla completa? Hoy M-21 se la permite al vendedor para los clientes de su ruta: ¿la usa en su trabajo?
2. **RUC de personas naturales (contador).** ¿El RUC de una persona natural contiene su número de cédula? Entiendo que sí (por verificar). En ese caso, ocultar la cédula y mostrar el RUC no protege nada, y RNF-47 debería aplicarse también a esos RUC.
3. **Respaldos al terminar el servicio (Emanuel; abogado si afecta a la ley).** RN-66 pide borrar los datos de los servidores cuando una empresa se va. ¿Qué pasa con los que siguen en respaldos anteriores y en cuánto tiempo desaparecen?

## Otras carencias detectadas

No se proponen como RNF. Van de mayor a menor urgencia.

| Carencia | Motivo |
|---|---|
| Freno a los intentos repetidos de entrar | RNF-50 los registra, pero no impide probar claves sin límite. |
| Cierre inmediato de sesiones al desactivar un usuario, cambiar su clave o perder un celular | RF-76 impide volver a entrar, pero no dice qué pasa con una sesión ya abierta. |
| Reglas de claves, primera clave y recuperación | No está definido cómo recibe su clave un usuario nuevo ni cómo la recupera sin que otra persona la conozca. |
| Cuentas del proveedor: personales, con alta y baja, y segundo paso en alojamiento, correo y repositorio | Quien entre al alojamiento llega a los datos sin pasar por el sistema. |
| Protección real de los archivos que salen (RF-72, RF-61) | No se define la fuerza de la contraseña de la copia ni cómo se entrega (no debe ir en el mismo correo). Las exportaciones van sin protección, y Carlos teme que se reenvíen (P25; PA-60). |
| Registro de accesos correctos | Sin él no se sabe si, tras varios fallos, alguien logró entrar. |
| Registros técnicos sin datos personales | Los errores del sistema pueden copiar nombres, teléfonos o saldos. |
| Prueba de seguridad antes del piloto y actualización de componentes | Ningún requisito obliga a buscar fallas conocidas antes de cargar datos reales. |

## Trazabilidad RNF contra RN

| RNF | Prioridad | RN |
|---|---|---|
| RNF-42 | Must | ninguna |
| RNF-43 | Must | ninguna |
| RNF-44 | Must | ninguna |
| RNF-45 | Must | ninguna |
| RNF-46 | Must | ninguna |
| RNF-47 | Should | ninguna |
| RNF-48 | Must | ninguna |
| RNF-49 | Should | ninguna |
| RNF-50 | Must | RN-58 |

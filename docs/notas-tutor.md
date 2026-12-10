# Notas del tutor

Observaciones del tutor durante la entrevista. **No son palabras del cliente.** Son criterio de diseño y buenas prácticas que el analista de requisitos debe tener en cuenta, pero cada punto que cambie el sistema se confirma con Carlos antes de volverse requisito.

Estado: algunas notas de las preguntas 1–8, 10, 12–23 y 25–26 no se copiaron del chat. Pegarlas en la sección "Pendientes de pegar" cuando se recuperen.

---

## Notas por pregunta

### Pregunta 9: pasos del proceso

- **No hay recordatorio antes del vencimiento.** Solo se actúa tarde. El sistema puede avisar antes.
- **Las promesas de pago no se registran bien.** Se pierden en WhatsApp. Hace falta un historial de gestiones.
- **El plazo no tiene un punto de inicio claro.** Carlos dijo que cuenta desde la factura, pero la entrega puede ocurrir días después. Hay que preguntarle desde cuándo corre el plazo: ¿desde la fecha de factura o desde la entrega firmada? Esa duda cambia cuándo se vence cada factura. (Ver PA-01.)
- **Las notas de crédito no llegan al Excel.** Esto causa saldos desactualizados.
- **Escalamiento por días de atraso.** Ya existe una regla informal (15, 30, 60, 90 días). Es la base de una regla de negocio configurable.
- **Aprobación de crédito inexistente.** Es el punto donde el sistema puede bloquear o pedir autorización.

### Pregunta 11: cuando algo sale mal

- **Distingue regla de excepción.** Escribe primero la regla general y debajo sus excepciones. Esto evita que el sistema se vuelva un desorden de casos especiales.
- **Esto cambia el diseño porque es un SaaS.** Cada distribuidora tendrá plazos, límites y reglas de bloqueo distintos. Los valores (30 días de mora, 2% de descuento, 45 días de plazo) deben ser **parámetros configurables por empresa**, no estar fijos en el código. Anótalo como requisito no funcional.
- **Aclara lo ambiguo.** Dos puntos abiertos: desde cuándo corre el plazo (factura o entrega) y qué se hace con los recargos por mora (¿se calculan, aunque no se cobren?). (Ver PA-01 y PA-02.)

### Pregunta 24: leyes y normas

Las notas están en `docs/investigacion-legal.md`, porque hay que validarlas con fuentes oficiales y con un profesional.

### Pregunta 27: MVP

- **Qué entra al MVP por seguridad y no por funcionalidad.** El aislamiento entre empresas, los permisos y la auditoría parecen "extras", pero no se pueden agregar después sin reescribir. Carlos los puso primero y tiene razón.

### Pregunta 29: lo que viene en dos años

- **Separa el futuro del MVP.** Esto va en una hoja de ruta (`docs/roadmap.md`). No lo mezcles con los requisitos de marzo. Regla útil: no se construye nada de esta lista hasta que el MVP esté funcionando y Carlos lo apruebe.
- **Deja las puertas abiertas.** Si más adelante habrá portal, pagos en línea y conexiones directas, conviene diseñar desde ahora con piezas separadas y una forma ordenada de exponer los datos (por ejemplo, una API). No cuesta mucho hoy y ahorra reescribir. Anótalo como principio de arquitectura, no como funcionalidad.
- **Predicción de morosos.** Hace falta historial de pagos de calidad. Es otra razón para guardar bien los datos desde el primer día, con fechas correctas y cada pago aplicado a su factura.
- **La comisión por cobranza** es un cambio de política de la empresa, no solo de software. Se puede sugerir como idea, pero la decisión es de Carlos.
- **IA en el producto.** Preguntar en lenguaje normal es posible, pero Carlos ya dejó una condición clara sobre sus datos. Cualquier función así requeriría decidir qué servicio se usa, dónde se procesan los datos y pedir consentimiento. Anótalo como condición previa.
- **Cuentas por pagar** es otro producto. Queda fuera de alcance y puede ser una oportunidad futura.

### Pregunta 30: la pregunta que faltó

Esta pregunta es la red de seguridad de la entrevista. Casi siempre aparece algo que el resto del banco no cubrió.

- **Alternativas anteriores.** Dan un requisito de adopción: pocos pasos, y que la información no dependa de que alguien "se acuerde". Es un riesgo real.
- **Notas de crédito y cheques devueltos.** Son requisitos nuevos. Cambian el diseño: un pago aplicado debe poder **revertirse** con motivo y con rastro en la auditoría. Si se descubre tarde, se rehace la lógica de saldos.
- **Excepciones.** Conecta con la regla de bloqueo del MVP: una lista de clientes exentos, autorizada solo por el gerente.
- **Mejora del banco de preguntas.** Agregar a `docs/01-banco-de-preguntas.md` dos preguntas: "¿Qué han intentado antes?" y "¿Hay casos que rompen la regla general (devoluciones, cheques devueltos, clientes especiales)?".

### Pregunta 31: con quién más hablar

- **Carlos dio su visión, no la de los usuarios.** El gerente paga, pero Rosa, Luis y los vendedores son quienes usan el sistema. Si no se los entrevista, se puede construir algo que el gerente aprueba y nadie usa.
- **Contrasta las versiones.** Si Luis cuenta algo distinto a lo que dijo Carlos, no es un error, es un hallazgo. Se anota en `docs/preguntas-abiertas.md` y se resuelve con Carlos.
- **Lo legal se valida con un profesional.** Lo investigado sobre la Ley 81 de 2019 y el ITBMS es un punto de partida.
- **Siguiente ronda.** Entrevistas a Rosa, Luis, vendedores, contador, proveedor de facturación, clientes y abogado, cada una con su propia guía de preguntas (ver `docs/preguntas-abiertas.md`, sección "Entrevistas pendientes").

---

## Semillas de requisitos (borrador del tutor, sin validar)

Resumen de lo que las respuestas sugieren como requisito. Es el punto de partida del analista, no una lista aprobada. Cada línea se ordena con prioridad MoSCoW y se confirma con Carlos en la Fase 2.

### Principios de arquitectura

- Aislamiento total entre empresas (multi-tenant): `tenant_id` en toda tabla y consulta. Es seguridad, no solo funcionalidad.
- Reglas y valores configurables por empresa (días de mora, plazos, descuentos, horarios de mensajes).
- Nada se borra en el día a día: se anula o se inactiva con rastro. Borrado real solo por un administrador con motivo.
- Pagos con estados: registrado, pendiente de confirmar, aplicado. Un pago aplicado puede revertirse con motivo.
- Auditoría completa: quién hizo qué y cuándo, visible solo para el gerente.
- Piezas separadas y una API ordenada, para poder agregar portal, link de pago y conexiones directas sin reescribir.
- Tecnologías comunes y bien documentadas, para que otra persona pueda continuar el proyecto.
- Hora de Panamá, balboas, fechas día/mes/año, interfaz en español.
- Funciona en Chrome (Windows) y en celulares Android/iPhone, sin instalar nada.

### Seguridad y privacidad

- Permisos por rol según las preguntas 5/6 y 23 (matriz de roles pendiente en `docs/04-requisitos.md`).
- Separación de funciones: quien pide una excepción no la aprueba; quien gestiona el cobro no aplica el pago.
- Comprobantes en foto con acceso restringido (pueden traer cédulas).
- Acceso del proveedor a datos de clientes solo con autorización del gerente y con registro.
- Sin claves del banco ni números de tarjeta en el sistema.
- Datos reales de clientes **nunca** se usan en el desarrollo con IA: solo datos sintéticos.

### Operación y rendimiento

- Consulta de saldo del vendedor en 2–3 segundos; pantallas de oficina ~2 segundos; reportes hasta 10 segundos.
- Disponibilidad lunes a sábado, 7 a.m. a 7 p.m.; en quincena y fin de mes, caídas de 15 minutos como máximo.
- No perder pagos registrados (como máximo la última hora).
- Pico de 70 a 90 pagos al día alrededor del 15 y del 30.
- Entrega diaria de la cartera por correo como respaldo para trabajar si el sistema falla.

### Datos y migración

- Importar desde Excel con aviso claro de errores.
- Migrar solo facturas pendientes, pagos de los últimos 12 meses y datos de clientes.
- Los saldos del día de arranque deben cuadrar con el sistema de facturación, por cliente y en total.
- Detección de clientes duplicados antes de cargar.

### Mensajes de cobro

- Revisión previa por Rosa, botón de pausa, horario de 8 a.m. a 6 p.m., sin domingos.
- Consentimiento trazable de cada contacto (ver `docs/investigacion-legal.md`).
- Límite de intentos por cliente y lista de clientes que no reciben mensaje automático.
- Opción de recorte: el sistema prepara lista y mensaje, y Rosa envía con un clic.

---

## Pendientes de pegar

Notas del tutor de otras preguntas que no estaban en el PDF. Pegarlas aquí cuando se recuperen:

- Preguntas 1–8 (contexto, usuarios y roles)
- Preguntas 10, 12–23 (reglas, datos, escala, integraciones, seguridad)
- Preguntas 25–26 (caída/filtración, presupuesto)

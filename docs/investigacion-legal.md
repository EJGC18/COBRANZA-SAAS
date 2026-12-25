# Investigación legal y de cumplimiento

**Estado: borrador por validar.** Lo de aquí sale de búsquedas web hechas durante la entrevista (pregunta 24). Son lecturas preliminares, no asesoría legal. Cada punto se confirma con la fuente oficial y, cuando afecte una regla del sistema, con un abogado o con el contador.

Fecha de la primera revisión: diciembre de 2026.

## Hallazgos previos

### Protección de datos personales

- La norma es la **Ley 81 de 2019**, complementada por el **Decreto Ejecutivo 285 de 28 de mayo de 2021**. Entró en vigor el 29 de marzo de 2021. *(Fuentes consultadas: Fortra, IAPP.)*
- El consentimiento debe ser **trazable**. Esto afecta los recordatorios por WhatsApp: hay que guardar la prueba de que el contacto aceptó recibirlos. *(IAPP.)*
- Dato personal: información de **personas naturales** que las identifica o las hace identificables. Los clientes de Carlos son negocios, pero los dueños y contactos son personas naturales. Es una lectura del tutor; debe confirmarla un abogado. *(ANTAI.)*
- Si los reclamos no se resuelven, el interesado puede acudir a la **ANTAI**. *(Fortra.)*
- La ley menciona consentimiento para transferencias de datos, nacionales o transfronterizas. Si el servidor está en el extranjero, esto importa. Conecta con la pregunta de Carlos sobre dónde se guardan los datos. *(IAPP.)*

### Conservación de documentos

- Una tabla de Deloitte (de **2016**) indica que para el ITBMS el plazo es de **5 años** e incluye las facturas de ventas. Otro documento dice que las facturas deben conservarse por un mínimo de 5 años. *(Deloitte, Edicom Group.)*
- No conservarlas el tiempo exigido es una infracción, tanto para el emisor como para el receptor. *(KPMG.)*
- Esto respalda lo que dijo Carlos ("5, mejor 7"), pero la fuente de Deloitte es de 2016 y otros impuestos tienen plazos distintos. Debe confirmarlo su contador.

### Factura electrónica

- En Panamá las facturas deben ser validadas por un **Proveedor Autorizado Calificado (PAC)** antes de distribuirse, y el sistema usa el código **CUFE**, que valida fiscalmente el documento. *(Edicom Group, Sovos.)*
- Este sistema no emite facturas, solo las lee. Según la lectura del tutor, no tendría que ser PAC. El CUFE podría servir como identificador único de cada factura al importarlas. **Por validar.**
- Una ficha de la DGI dice que la factura electrónica prestará mérito ejecutivo. Puede ser útil para el cobro legal, pero requiere revisión de un abogado. *(DGI.)*

## Qué se convierte en requisito (propuesto)

- Consentimiento y su prueba para enviar mensajes (requisito funcional y regla de negocio).
- Aviso de privacidad y un canal para que un contacto pida ver, corregir o borrar sus datos.
- Retención configurable con un mínimo legal, y registro de lo borrado.
- Reporte de antigüedad de cartera exacto y a tiempo, para auditoría y para el banco. Sube de prioridad: es un "Must".
- Ventana de horario para los mensajes, y límite de intentos por cliente, como forma de cobrar con respeto.

## Preguntas para investigar

Orden sugerido. Para cada una: fuente oficial primero, fecha de la norma, texto o resumen citado y nivel de certeza.

| ID | Pregunta | Por qué importa |
|---|---|---|
| L-01 | ¿Qué exige exactamente la Ley 81 de 2019 y el Decreto 285 de 2021 a un software que guarda nombre, teléfono, correo y RUC/cédula de contactos? | Diseño de datos y permisos |
| L-02 | ¿Cómo debe ser el consentimiento para recibir mensajes de cobro? ¿Sirve el consentimiento existente en una relación comercial o hay que pedirlo? | Recordatorios por WhatsApp |
| L-03 | Derecho de acceso, rectificación, cancelación y oposición: ¿qué pasa si un contacto pide borrar sus datos y la factura debe conservarse 5 años? | Retención vs borrado |
| L-04 | ¿Se pueden alojar datos personales en servidores fuera de Panamá? ¿Qué condiciones aplican a la transferencia transfronteriza? | Elección de hosting |
| L-05 | ¿Cuál es el plazo vigente de conservación de facturas, pagos y notas de crédito, y para qué impuestos? | Retención configurable |
| L-06 | ¿Un sistema que solo lee facturas electrónicas necesita autorización especial de la DGI? ¿Qué es el CUFE y cómo se usa para identificar facturas? | Importación y duplicados |
| L-07 | ¿Existen reglas panameñas sobre prácticas de cobro (horarios, frecuencia, trato)? | Reglas de mensajes |
| L-08 | ¿Qué reglas de uso y de opt-in tiene la WhatsApp Business Platform para mensajes de cobro? ¿Qué pasa si se usa el número con herramientas no oficiales? | Riesgo de bloqueo del número |
| L-09 | ¿Qué debe incluir un contrato de servicio SaaS en Panamá sobre responsabilidad, aviso de incidentes y entrega de datos al terminar? | Contrato con Carlos |
| L-10 | ¿Hay obligación de notificar una filtración de datos personales, a quién y en qué plazo? | Plan de incidentes |
| L-11 | ¿En qué plazo y con qué contenido exige la ley entregar una explicación escrita de una filtración, tanto a la empresa cliente como a las personas afectadas? Relacionada con L-10. | Explicación escrita de una filtración (RNF-20) |

## Reglas para investigar

- Priorizar fuentes oficiales: Gaceta Oficial, ANTAI, DGI, MEF. Los artículos de firmas son fuente secundaria.
- Anotar fecha de cada fuente. Si es de hace más de dos años, buscar una versión reciente.
- Distinguir lo que dice la norma de lo que opina quien la comenta.
- No incluir datos de clientes reales en ninguna consulta a herramientas de búsqueda o de IA.
- Lo que no esté confirmado se marca "por validar" y se lleva a `docs/preguntas-abiertas.md`.
- Una regla de negocio solo se escribe en `docs/04-requisitos.md` cuando un profesional la confirma o Carlos la aprueba.

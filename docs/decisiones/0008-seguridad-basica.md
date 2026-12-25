# 0008. Seguridad básica del MVP

- Fecha: 2026-12-24
- Estado: aceptada
- Decide: Emanuel
- PA que resuelve: PA-60; después, PA-71 y PA-53

## Contexto

PA-60 preguntaba qué se exige de cifrado, sesiones y claves, si las exportaciones necesitan protección, y cómo y cuándo se avisa y se explica un incidente. El 07 no tenía requisitos sobre eso. El auditor de seguridad los propuso en `docs/07b-seguridad-basica-propuesta.md` y las cifras se contrastaron con OWASP y NIST en `docs/investigacion-seguridad.md`. Carlos respondió sobre la cédula en la 8.ª ronda; las demás respuestas las transmitió Emanuel (`docs/05-respuestas-validacion-carlos.md`).

## Decisión

1. **Requisitos.** Entran al 07 como Must RNF-42 a RNF-54, y como Should RNF-55. RF-80 (autorizar el acceso del proveedor) sube a Must. RNF-47 entró como Should y Emanuel lo subió a Must: sin la máscara y el registro de cada consulta, la regla de que solo el gerente y Luis ven la cédula no se puede comprobar.
2. **Sesiones.** Se cierran sin uso a los 15 minutos (administrador), 30 minutos (oficina) y 4 horas (vendedores). Se revisa tras un mes de piloto. El administrador puede cerrar sesiones a distancia, y el gerente puede cerrar las de un usuario de su empresa sin desactivarlo. Cada cierre queda en la auditoría.
3. **Cédula.** Solo la ven el gerente y Luis, enmascarada, con opción de verla completa y registro de cada consulta. Rosa, los vendedores, el supervisor y el contador no la ven, ni enmascarada. La plantilla de importación no la lleva: ninguno de los dos usos que dio Carlos la necesita al importar, y la plantilla nunca llegó a definir sus columnas (PA-44). Una columna de más, de cédula o de otra cosa, se ignora con aviso y no se guarda; el archivo se rechaza solo si falta una columna obligatoria (RF-87, RNF-48). La escriben, corrigen o quitan solo el gerente y Luis desde la ficha del cliente (RF-96), y cada cambio queda en la auditoría sin el número anterior ni el nuevo. Cada consulta queda en la auditoría y la ve solo el gerente; las suyas también se registran y no puede borrarlas ni modificarlas (RNF-47). Abrir la cédula para corregirla cuenta como consulta: enmascarada también al editar y, si se muestra completa, queda registrada. **Excepción a RN-59**, solo para este campo: el gerente y Luis pueden quitar o cambiar la cédula, y la auditoría registra que se quitó o cambió, sin el número.
4. **Exportaciones.** Los Excel salen sin cédula y queda registrado quién exportó y cuándo. La clave en el archivo es Should.
5. **Avisos.** Caída: correo y WhatsApp a Carlos, y explicación escrita en 24 horas. Filtración: llamada y correo, y explicación en el plazo que diga la ley (L-11).
6. **Excepción a `tenant_id`.** Solo para la tabla de intentos de acceso sin empresa. No guarda datos de clientes y solo la ve el administrador.
7. **Clave de los respaldos.** La custodia Carlos. La segunda vía es una copia sellada con el abogado o el contador. El proveedor la recibe solo cuando el gerente autoriza una restauración.
8. **Propuestas técnicas.** Emanuel aprueba las que estaban pendientes en el 07: límite de intentos de clave (RNF-51); enlaces por correo de 24 horas y 1 hora (RNF-53); clave del Excel (RNF-55); respaldos (RNF-45: par de claves generado ante el gerente, borrado de la clave tras restaurar, copias automáticas del alojamiento cifradas igual o desactivadas, y respaldo y clave propios por empresa antes de la segunda); y las 24 horas de la explicación de una caída contadas desde que el sistema vuelve (RNF-13).
9. **Mínimo de 15 caracteres.** Admite frases de contraseña y pegar desde un gestor, sin reglas de composición. Se revisa tras un mes de piloto (RNF-53).
10. **Correo.** Los enlaces van al correo del usuario. Carlos confirmó que todos los vendedores tienen y que, a quien no, le crea uno de la empresa (PA-70).
11. **Usuarios.** Rosa y Luis tienen roles y usuarios separados, y no hay cuentas compartidas (RN-100). Sus permisos no cambian.

## Motivo

- El piloto usa datos reales. Carlos teme que un competidor vea sus clientes y saldos, y que alguien entre con la clave de un empleado (P25).
- La cuenta del administrador es la de mayor alcance; la del gerente ya tenía segundo paso (RF-79).
- Carlos usa la cédula para distinguir clientes con nombre parecido y para el abogado en un cobro judicial (8.ª ronda).
- El proveedor no ve datos de clientes sin autorización del gerente (RN-67, decisión 0007); por eso no guarda la clave de los respaldos.
- Un intento con una cuenta inexistente o del administrador no pertenece a ninguna empresa.

## Consecuencias

- **Riesgo aceptado:** las 4 horas del vendedor superan los rangos de OWASP (de 2 a 5 minutos en alto valor y de 15 a 30 en bajo riesgo). Se aceptan por el trabajo en la calle con señal débil (P7). Compensan que solo ve a sus clientes y el cierre a distancia (RNF-52).
- **Respaldos, cifrado:** el servidor cifra con una clave que no sirve para abrir (par de claves). La que abre no está en el servidor.
- **Respaldos, varias empresas:** antes de incorporar una segunda empresa, cada una debe tener su respaldo y su clave propios, para no romper RN-70. Influye en el diseño de la base de datos.
- **Respaldos, plazos:** restaurar depende de localizar a quien tenga la clave. Si una caída exige restaurar, los plazos de RNF-12 dependen también de eso.
- **Respaldos, pruebas:** probar la restauración de respaldos reales necesita autorización del gerente.
- **Respaldos, pérdida:** si se pierden las dos copias de la clave, los respaldos no se recuperan. En ese caso, RNF-15 (no perder pagos confirmados) no se puede garantizar si también falla el servidor.
- M-21, M-28, M-29, M-43, RN-100, RF-04, RF-76, RF-77, RF-80, RF-83, RF-85, RF-87, RF-96, RNF-13, RNF-17, RNF-20, RNF-47 y RNF-48 se crean o actualizan. PA-60, PA-71 y PA-53 pasan a "Resueltas"; PA-72 y PA-73 también están resueltas; lo que no respondieron pasó a PA-74, también resuelta, y sus detalles pendientes están en PA-75. Se crean o actualizan además M-42, M-44 a M-52, RN-26, RN-38, RN-59, RN-61, RN-71, RN-101, RF-09, RF-10, RF-13, RF-14, RF-31, RF-68, RF-81, RF-88, RF-97 y RF-98.
- **Consecuencia de la excepción a RN-59:** la auditoría no permite recuperar una cédula quitada o cambiada.
- **Riesgo aceptado:** las fotos de comprobantes pueden traer una cédula y no se puede evitar. Las abre quien define RN-72: Luis, el gerente y quien subió la foto, aunque no sea uno de los dos primeros.
- **Límite:** Rosa importa archivos (M-29). Si uno trae una columna de cédula de más, el sistema no la guarda, pero no puede impedir que la vea en el archivo original.
- Pendiente: si el RUC de una persona natural contiene o coincide con su cédula (PA-69).

## Historial

- 2026-12-24: decisión registrada (aceptada).
- 2026-12-24: Emanuel aprueba las propuestas técnicas pendientes, sube RNF-47 a Must, permite al gerente cerrar sesiones sin desactivar al usuario y saca la cédula de la plantilla de importación. Se registra la respuesta de Carlos sobre el correo (PA-70) y se abre PA-71.
- 2026-12-24: Emanuel decide quién escribe la cédula (PA-71, confirmado por Carlos), que las columnas de más se ignoran, quién ve el registro de consultas y que Rosa y Luis tienen roles y usuarios separados (PA-53). Se abren PA-72 y PA-73.
- 2026-12-24: se registra la excepción a RN-59 para la cédula y que abrirla para corregirla cuenta como consulta. Carlos responde PA-72 y PA-73; RF-97 pasa a Should. Se abre PA-74.
- 2026-12-24: Carlos responde PA-74 (quién marca una disputa, quién crea y edita la ficha, reimportación). Emanuel pasa RF-31 a Should y separa la edición de teléfono, WhatsApp y correo en RF-98 (Must). Se abre PA-75.
- 2026-12-24: Emanuel aprueba tres interpretaciones: el supervisor ve la dirección porque la edita, y el RUC sigue oculto para él (M-21); edita solo los clientes de sus vendedores (M-51, M-52); y lo que corrige el gerente en teléfono, WhatsApp y correo también manda sobre el Excel (RN-101).
- 2026-12-24: Carlos responde dos puntos de PA-75. Queda resuelto el pendiente sobre Luis al crear un cliente: puede llenar la dirección, el contacto, el vendedor y la ruta solo en la creación (M-50, RF-97). Al reimportar, lo corregido a mano manda también en los demás datos de la ficha (RN-101, RF-88).

# 0007. El "administrador" es un rol del proveedor

- Fecha: 2026-12-10
- Estado: aceptada
- Decide: Emanuel
- PA que resuelve: PA-31

## Contexto

PA-31 preguntaba quién es el "administrador" que ejecuta el borrado real de datos, ya que no es ninguno de los cinco roles de Carlos (gerente, supervisor, vendedor, cobrador y contador). Carlos dijo: "el borrado real lo hace el proveedor, a pedido mío por escrito, y queda registrado. Ninguna persona mía lo ejecuta" (`docs/05-respuestas-validacion-carlos.md`).

## Decisión

El "administrador" es un rol del proveedor del sistema: hoy Emanuel y, en el futuro, quien lo reemplace en soporte técnico. No es ninguno de los cinco roles de Carlos.

El administrador borra solo con una solicitud escrita del gerente, y el borrado queda registrado en la auditoría.

## Motivo

Es coherente con la respuesta de Carlos a PA-31 y con la decisión 0005 (continuidad del proyecto): quien reemplace a Emanuel hereda este rol y el procedimiento de borrado documentado (PA-20).

## Consecuencias

- PA-31 pasa a "Resueltas".
- RN-60 y M-25 se actualizan: el administrador es un rol del proveedor, con solicitud escrita del gerente y registro en auditoría.
- RN-67 se concilia con esta decisión: el borrado que ejecuta el administrador es un acceso autorizado por escrito por el gerente y registrado.
- Quien reemplace a Emanuel hereda el rol de administrador y el procedimiento de borrado documentado (conecta con PA-20 y la decisión 0005).

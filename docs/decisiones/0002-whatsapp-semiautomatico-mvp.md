# 0002. WhatsApp semiautomático en el MVP

- Fecha: 2026-12-10
- Estado: aceptada
- Decide: Emanuel
- PA que resuelve: PA-15

## Contexto

PA-15 preguntaba si existe una forma oficial de enviar WhatsApp automáticos (WhatsApp Business Platform), con sus reglas, costos y consentimiento. Carlos dijo que esa pregunta es de Emanuel (`docs/05-respuestas-validacion-carlos.md`).

RN-55 exige no automatizar WhatsApp de una forma que pueda causar el bloqueo del número de la empresa. RN-56 planteaba el envío por Rosa con un clic como alternativa si la conexión oficial se complicaba. `docs/investigacion-legal.md` (L-08) deja abierta la pregunta sobre las reglas de la plataforma y el riesgo de usar herramientas no oficiales. RN-54 exige consentimiento trazable por contacto; qué forma debe tener (L-02) no está resuelto.

## Decisión

En el MVP el envío de WhatsApp es semiautomático: el sistema arma la lista y el mensaje y Rosa los envía. La API oficial (WhatsApp Business Platform) se investiga después.

El interruptor de envío automático (RN-49, M-36) no existe hasta que haya envío oficial (API oficial). En el MVP el envío es solo semiautomático.

## Motivo

- Riesgo de bloqueo del número: Carlos no quiere nada que automatice WhatsApp de una forma que haga que le bloqueen el número, que es su herramienta de trabajo (P22, P28 punto 8, RN-55).
- No se sabe si hay una forma oficial: Carlos no lo sabe (P20) y las reglas de la plataforma y el uso de herramientas no oficiales siguen sin investigar (L-08).
- Ruta alternativa propuesta por Carlos: que el sistema arme la lista y el mensaje y Rosa los envíe con un clic, lo que "quita el 80% del trabajo" (P27, RN-56).
- Un mensaje mal enviado es el segundo mayor temor de Carlos y daña la relación con el cliente (P28 punto 2, P8). Con envío por Rosa hay una persona que revisa antes de que salga (P12, RN-49).
- El consentimiento de los contactos sigue pendiente (L-02, RN-54).

## Consecuencias

- PA-15 pasa a "Resueltas".
- RN-56 pasa a ser la regla del MVP (envío por Rosa) y deja de ser una alternativa condicional. RN-55 deja de remitir a PA-15.
- El consentimiento de los contactos (RN-54) queda pendiente y se remite a L-02, no a una pregunta abierta nueva.
- RN-49 prevé pasar a envío automático; con esta decisión ese paso depende de que se adopte la API oficial. Quién decide el paso lo resolvió PA-40: el gerente, con un interruptor.
- El interruptor (RN-49, M-36) no existe en el MVP: se crea cuando haya envío oficial. M-36 queda "fuera del MVP".
- Pendiente: la investigación de la API oficial (reglas, costos) queda para después y no tiene una PA abierta; las reglas de la plataforma siguen en L-08.

## Historial

- 2026-12-10: decisión registrada (aceptada).
- 2026-12-10: se agrega que el interruptor de envío automático no existe hasta que haya envío oficial; en el MVP el envío es solo semiautomático. Se ajustan RN-49 y M-36.
- 2026-12-10: se completó el motivo con lo que dicen los documentos.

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

## Motivo

Emanuel decidió esto. Los documentos no registran otro motivo que el que ya está en RN-55 (evitar el bloqueo del número).

## Consecuencias

- PA-15 pasa a "Resueltas".
- RN-56 pasa a ser la regla del MVP (envío por Rosa) y deja de ser una alternativa condicional. RN-55 deja de remitir a PA-15.
- El consentimiento de los contactos (RN-54) queda pendiente y se remite a L-02, no a una pregunta abierta nueva.
- RN-49 prevé pasar a envío automático; con esta decisión ese paso depende de que se adopte la API oficial. Quién decide el paso sigue en PA-40.
- Pendiente: la investigación de la API oficial (reglas, costos) queda para después y no tiene una PA abierta; las reglas de la plataforma siguen en L-08.

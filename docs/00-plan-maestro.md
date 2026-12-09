# Plan maestro

## Fase 1: Descubrimiento
- Entrevista al cliente con `01-banco-de-preguntas.md`.
- Entregable: `docs/03-notas-entrevista.md` (respuestas), `docs/preguntas-abiertas.md`.
- Hecho cuando: cada categoría del banco tiene respuesta o está marcada como abierta.

## Fase 2: Requisitos
- Entregables: `docs/04-requisitos.md` con RF, RNF, reglas de negocio e historias de usuario (formato "Como / quiero / para") con criterios de aceptación.
- Priorización MoSCoW (Must, Should, Could, Won't) para definir el MVP.
- Hecho cuando: cada requisito es verificable y el cliente confirma el MVP.

## Fase 3: Diseño
- Arquitectura (monolito modular vs. servicios), modelo de datos multi-tenant, colas para los picos de quincena, integración WhatsApp/correo, autenticación y roles.
- Entregables: `docs/05-arquitectura.md`, diagrama de datos, `docs/decisiones/`.
- Hecho cuando: cada RF del MVP tiene un componente responsable.

## Fase 4: Implementación
- Incrementos pequeños por historia de usuario, cada uno con su rama y PR.
- Pipeline CI: lint, pruebas, análisis de dependencias y de secretos.

## Fase 5: Pruebas, auditoría y despliegue
- Pruebas unitarias, de integración y de carga (simular quincena).
- Auditoría de seguridad (aislamiento entre tenants, autenticación, datos personales).
- Despliegue y piloto con el cliente.

## Flujo de orquestación por tarea

```
Emanuel -> agente principal -> planificador (pasos)
                            -> investigador (si falta información)
                            -> desarrollador (implementa)
                            -> qa-pruebas (verifica)
                            -> auditor-seguridad (revisa)
                            -> Emanuel (aprueba)
```

## Temas a investigar durante el proyecto
- Facturación electrónica y obligaciones fiscales en Panamá.
- Normativa de protección de datos personales aplicable.
- WhatsApp Business API: costos, plantillas y límites.
- Estrategias multi-tenant (esquema compartido vs. por tenant).
- Modelos de precio de SaaS B2B.

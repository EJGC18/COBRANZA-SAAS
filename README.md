# Cobranza SaaS

Plataforma SaaS multi-empresa para gestionar cuentas por cobrar de distribuidoras: seguimiento de facturas, recordatorios automáticos por WhatsApp y correo, y tablero de cartera en tiempo real.

Autor: Emanuel González
Rol en el proyecto: orquestador de agentes (Claude Code + subagentes)

## Caso de origen

Cliente piloto: **Distribuidora Istmo S.A.** (alimentos a tiendas y minimarkets, ventas a crédito de 15 y 30 días). Ver `docs/02-caso-distribuidora-istmo.md`.

## Por qué SaaS y no una herramienta a medida

El problema de cobranza lo tienen muchas distribuidoras. El producto se diseña desde el día uno para varias empresas (multi-tenant), con datos aislados y picos de carga en quincena.

## Estructura del repo

```
.claude/agents/   subagentes de Claude Code
docs/             descubrimiento, requisitos, diseño, decisiones
src/              código (fase 4)
tests/            pruebas (fase 5)
CLAUDE.md         reglas del proyecto para los agentes
```

## Fases

1. Descubrimiento (entrevista al cliente)
2. Requisitos
3. Diseño y arquitectura
4. Implementación
5. Pruebas, auditoría y despliegue

Detalle en `docs/00-plan-maestro.md`.

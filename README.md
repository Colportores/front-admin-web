# front-admin-web

Panel web de administración: catálogo de productos, usuarios y roles, estructura territorial (unión / asociación / distrito) y reportes globales.

**Estado: en construcción** — repo creado según la nomenclatura de [ADR-015](https://github.com/Colportores/docs-organizacion/blob/main/docs/decisiones/ADR-015-nomenclatura-repositorios.md); todavía sin código.

## Contexto

Parte del sistema [Colportaje App](https://github.com/Colportores). La arquitectura, los flujos y las decisiones viven en la [documentación de la organización](https://github.com/Colportores/docs-organizacion).

- Habla únicamente con su BFF ([bff-admin](https://github.com/Colportores/bff-admin)); nunca con Supabase directo ([ADR-016](https://github.com/Colportores/docs-organizacion/blob/main/docs/decisiones/ADR-016-bff-por-aplicacion.md)).
- Stack previsto: Next.js 14 (App Router) + React + TypeScript + Shadcn/ui ([ADR-008](https://github.com/Colportores/docs-organizacion/blob/main/docs/decisiones/ADR-008-stack-panel-web.md)).

## Privacidad

Los datos personales de clientes (`persona.nombre`, `persona.apellido`, `persona.telefono`, `nota.texto`) son **local-only**: viven solo en el dispositivo del colportor y nunca llegan al cloud, por la Ley 18.331 de Uruguay. Ver [`02-restricciones.md`](https://github.com/Colportores/docs-organizacion/blob/main/docs/02-restricciones.md).

Ser administrador **no da acceso** a datos de clientes: no existen en el cloud. El borrado de cuentas es soft delete, sin anonimización ([ADR-011](https://github.com/Colportores/docs-organizacion/blob/main/docs/decisiones/ADR-011-borrado-cuentas.md)).

## Licencia

© 2026 Cristian Leonel Osorio. Todos los derechos reservados. Ver [LICENSE](./LICENSE).

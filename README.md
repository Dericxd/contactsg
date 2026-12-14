# Contacts

Frontend Angular para consultar y administrar el directorio de contactos de Genia Care.

## Funcionalidades

- Inicio de sesión con JWT.
- Consulta de personal por nombre, lugar y departamento.
- Administración de empleados y soft delete/restauración.
- Administración de líneas telefónicas.
- Gestión de permisos por usuario.
- Navegación protegida por autenticación y permisos efectivos.

## Requisitos

- Node.js compatible con Angular 22.
- npm 11.
- API REST disponible en `http://localhost:3000`.

Nota: el backend no está incluido en este repositorio.

## Instalación y ejecución

```bash
npm install
npm start
```

Abre `http://localhost:4200/`.

Comandos disponibles:

```bash
npm run build
npm test
npm run watch
```

## Rutas principales

| Ruta | Función |
| --- | --- |
| `/` | Página de inicio |
| `/login` | Inicio de sesión |
| `/contacts/admin/by-staff` | Buscar personal |
| `/contacts/admin/by-place` | Buscar por lugar |
| `/contacts/admin/by-departments` | Buscar por departamento |
| `/contacts/admin/by-company-line` | Listar líneas telefónicas |
| `/contacts/admin/by-create` | Crear empleado |
| `/contacts/admin/by-create-line` | Crear línea telefónica |
| `/contacts/admin/permissions` | Gestionar permisos, solo administrador |

Las rutas protegidas usan `authGuard`, `permissionGuard` y `adminGuard`.

## Arquitectura

```text
src/app/
  app.routes.ts          Rutas raíz
  app.config.ts          Router y cliente HTTP
  auth/                  Login, JWT, guards e interceptor
  contacts/              Directorio y páginas administrativas
  layouts/               Estructura visual principal
  Services/              Clientes HTTP
  interface/             Interfaces de datos
  models/                Modelo User
  shared/                Componentes compartidos
  utils/                 Utilidades
public/                  Recursos públicos
.claude/CLAUDE.md        Instrucciones para Claude Code
```

## Backend y autenticación

La URL base actual está escrita directamente en los servicios:

```text
http://localhost:3000
```

El interceptor agrega el JWT almacenado en `localStorage` a las peticiones API. La información de permisos se obtiene de `/api/me/permissions` y se conserva mediante señales en `PermissionService`.

Al cambiar la URL del backend se deben actualizar primero los servicios o, preferiblemente, introducir una configuración central de entorno.

## Convenciones de desarrollo

- Angular standalone; no usar NgModules.
- Signals y `computed()` para estado derivado.
- `inject()` para dependencias.
- Reactive Forms o Signal Forms.
- Control flow nativo de Angular.
- TypeScript estricto, sin `any`.
- Tailwind CSS y DaisyUI.
- Componentes pequeños y una responsabilidad por archivo.

Consulta `.claude/CLAUDE.md` antes de realizar cambios amplios o asistidos por IA.

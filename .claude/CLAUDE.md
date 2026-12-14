
# CLAUDE.md

Esta guía describe el proyecto `contacts` para agentes que trabajen en el repositorio.

## Propósito del proyecto

Aplicación Angular 22 para consultar y administrar la agenda/contactos internos de Genia Care. Permite buscar personal por nombre, lugar o departamento, administrar líneas telefónicas y gestionar permisos por usuario. El frontend espera una API REST separada en `http://localhost:3000`.

## Stack y ejecución

- Angular 22 con componentes standalone.
- TypeScript 6 estricto.
- RxJS 7.
- Tailwind CSS 4 y DaisyUI 5.
- Vitest para pruebas unitarias.
- npm 11 como gestor de paquetes.

Comandos principales:

```bash
npm install
npm start
npm run build
npm test
```

El servidor de desarrollo usa `http://localhost:4200/`.

El repositorio no incluye el backend. Las llamadas HTTP requieren que una API REST esté disponible en `http://localhost:3000`.

## Arquitectura

```text
src/
  main.ts                    Arranque de la aplicación
  styles.css                 Tailwind y DaisyUI
  app/
    app.ts                   Componente raíz
    app.routes.ts            Rutas públicas y carga lazy del área contacts
    app.config.ts            Configuración HTTP/router
    auth/                    Login, guards, interceptor y sesión
    contacts/
      contacts.routes.ts     Rutas protegidas por autenticación y permisos
      components/            Componentes reutilizables del directorio
      pages/                 Vistas de personal, lugares, departamentos y líneas
    layouts/                 Layout con menú superior
    Services/                Clientes HTTP (convención existente, carpeta con mayúscula S)
    interface/               Contratos TypeScript de API
    models/                  Modelos de dominio
    shared/                  Componentes y páginas compartidas
    utils/                   Utilidades de formularios
public/                      Recursos estáticos
```

## Flujo de navegación

- `/` muestra la página de inicio.
- `/login` carga el inicio de sesión.
- `/contacts/admin/by-staff` muestra personal por búsqueda.
- `/contacts/admin/by-place` muestra personal por lugar.
- `/contacts/admin/by-departments` muestra personal por departamento.
- `/contacts/admin/by-company-line` muestra líneas de teléfono.
- `/contacts/admin/by-create` permite crear empleados.
- `/contacts/admin/by-create-line` permite crear líneas telefónicas.
- `/contacts/admin/permissions` está reservado para administradores.
- Las rutas antiguas bajo `/contacts/by-*` mantienen redirecciones de compatibilidad.

La capa de rutas usa carga lazy. Las rutas administrativas pasan primero por `authGuard` y luego por `permissionGuard` o `adminGuard`, según el permiso requerido.

## Autenticación y permisos

- El login se realiza mediante `POST /api/auth/login`.
- El token JWT se guarda en `localStorage` con la clave `token`.
- Los datos básicos del usuario se guardan en `localStorage` con la clave `user`.
- `authInterceptor` agrega `Authorization: Bearer <token>` a las peticiones del backend.
- Un 401 cierra la sesión y redirige a `/login`; un 403 queda disponible para que el componente lo trate.
- `PermissionService` carga `GET /api/me/permissions`, conserva permisos efectivos en una señal y expone comprobaciones `has()`, `hasAny()` e `isAdmin`.
- Las rutas declaran permisos en `data.permissions`.
- Los componentes también deben ocultar acciones con `AuthService` o `PermissionService`; las guards protegen navegación, pero no sustituyen la validación visual ni la autorización del backend.

Permisos usados actualmente:

- `agenda.view`
- `agenda.by-place`
- `departments.view`
- `phone-lines.view`
- `phone-lines.create`
- `employees.create`
- `employees.update`
- `employees.delete`
- `employees.restore`
- `employees.assign-role`

## Servicios HTTP

- `UsersService`: personal, lugares, departamentos y operaciones completas de contactos.
- `DepartmentService`: consulta de departamentos.
- `CompanyLineService`: consulta y administración de líneas telefónicas.
- `PermissionService`: permisos propios, matriz de permisos y administración de usuarios.
- `LocaleService`: configuración regional cuando exista integración activa.

No hay una variable central de entorno para la URL del backend. Actualmente varios servicios usan URLs absolutas a `http://localhost:3000`. Al cambiar el backend o añadir configuración de despliegue, centraliza la base URL en lugar de extender las URLs repetidas.

## Convenciones Angular y TypeScript

- Usa componentes standalone; no agregues `standalone: true`.
- Usa `input()` y `output()` en lugar de decoradores de entrada/salida.
- Usa señales para estado local y `computed()` para valores derivados.
- Usa `update()` o `set()` en señales; no uses `mutate()`.
- Usa control flow nativo (`@if`, `@for`, `@switch`).
- Para formularios nuevos usa Signal Forms o, si aún no están disponibles, Reactive Forms.
- Usa `inject()` en lugar de constructor injection.
- Usa tipos estrictos y evita `any`; usa `unknown` cuando no se conoce el valor.
- Mantén los componentes enfocados en una responsabilidad.
- Respeta las rutas existentes y sus permisos al añadir páginas.
- Mantén las plantillas y estilos externos junto al componente, usando rutas relativas.

## Accesibilidad y UI

- Todas las vistas deben cumplir WCAG AA y pasar comprobaciones AXE.
- Conserva estados de foco, contraste, etiquetas y atributos ARIA.
- Usa Tailwind y DaisyUI siguiendo los patrones ya existentes.
- Usa el control flow nativo y no `ngClass`/`ngStyle`.
- Preferiblemente usa `NgOptimizedImage` para imágenes estáticas; no aplica a base64.

## Pruebas

Las pruebas usan el builder de unit tests de Angular con Vitest. Busca las colocadas junto al código:

- `*.spec.ts` de componentes, guards y servicios.
- `app.spec.ts` como prueba básica de arranque.

Al modificar comportamiento agrega o actualiza la prueba mínima relacionada. Antes de finalizar una tarea ejecuta como mínimo:

```bash
npm test -- --watch=false
npm run build
```

Si una prueba o build falla, reporta el error concreto sin asumir que la modificación está completa.

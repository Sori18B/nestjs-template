# Rescate del template

Base: rama `feature/multi-tenancy` de `backend_template`. Revisado el 26/12/2026 leyendo el código y ejecutando sus tests en una copia temporal.

> Antes de reutilizarlo fuera del equipo, confirmar el permiso: el repositorio es de la organización Yankuilotl y tiene varios autores.

## Estado comprobado

| Prueba | Resultado |
|---|---|
| Tipos, versión original (NestJS 11) | Sin errores |
| Tests, versión original | 596 de 616 pasan |
| Tests con NestJS 12.7.6, Node 24.24.0 y TypeScript 6.0.3 | 596 de 616 pasan |
| Vulnerabilidades (`pnpm audit`) | 36, de ellas 2 críticas |

Los 20 tests que fallan son los mismos en ambas versiones:

- **17 de `OtpService`:** fallaban solo por no tener Redis. Con un Redis real pasan todos: **613 de 616** en la versión original.
- **3 "should be defined"** (`BiometricAuth`, `Permissions`, `Roles`): los tests no declaran sus dependencias.

**Arranque comprobado** (versión original, PostgreSQL 18.7 y Redis reales): 16 tablas, seed, login, refresh, revocación del token anterior y permisos por rol. Los correos se imprimen en el log si falta `RESEND_API_KEY`.

**No se probó:** envío real de correos, Firebase con credenciales verdaderas, `prisma migrate` ni Docker.

## Qué incluye

- **Acceso:** registro con código, login, access y refresh token, sesiones revocables, detección de reuso y recuperación de contraseña.
- **Permisos:** roles, permisos y excepciones por usuario.
- **Organizaciones:** alta, baja, miembros e invitaciones.
- **Mensajes:** los códigos y las invitaciones salen por **correo** (Resend o Azure). **No hay SMS.** También hay notificaciones push con Firebase.
- **Otros:** archivos en Firebase, acuerdos legales, biometría, borrado de cuenta con plazo de gracia, seeds y Swagger por cliente.

## Cómo funciona su multitenancy

Una sola base y las mismas tablas para todas las organizaciones.

1. `Tenant` es la organización y `TenantUser` une a una persona con ella. Una persona puede estar en varias.
2. Los roles se asignan a ese vínculo, no a la persona.
3. Cada sesión pertenece a una organización. `TenantGuard` la toma y la guarda en `AsyncLocalStorage`.
4. Una extensión de Prisma agrega el filtro de organización a cada consulta. Sin organización activa, la consulta falla (salvo en `User`).
5. `runAsSystem` salta el filtro en procesos internos.

**Jerarquía:** `Tenant.parentId` es una adjacency list, pero nada la usa. No hay Materialized Path. Son temas distintos: el filtro separa organizaciones; el árbol las relaciona entre sí.

### Límites

- Solo filtra 7 modelos: `TenantUser`, `Role`, `RolePermission`, `UserRole`, `UserPermission`, `User` y `TenantInvitation`. Un modelo nuevo **no se filtra** si nadie lo registra, y no avisa.
- El SQL directo (`$queryRaw`) no pasa por el filtro.
- Quien pertenece a varias organizaciones entra siempre a la más antigua; no puede elegir.

## Pendientes

### Seguridad

- [ ] Un administrador puede cambiar la contraseña o borrar la cuenta de un miembro que también pertenece a otra organización. Debe limitarse al vínculo.
- [ ] Registro: un tercero puede iniciar uno con un correo ajeno y su propia contraseña. Pedir la contraseña al verificar el código.
- [ ] Biometría: una petición firmada puede repetirse durante 5 minutos. Usar un desafío de un solo uso.
- [ ] El listado administrativo de sesiones devuelve el hash del refresh token.
- [ ] Límite de peticiones en memoria y sin `trust proxy`.
- [ ] Una ruta sin `@Permissions` queda abierta a cualquier usuario autenticado.

### Funcionamiento

- [ ] `prisma/migrations/` está en `.gitignore` y no hay historial.
- [ ] Sin credenciales de Firebase la app no arranca.
- [ ] Falta CORS para usarla desde una web en otro dominio.
- [ ] El rol `CLIENTE` no puede registrar biometría ni editar su propio perfil.
- [ ] El test E2E busca una ruta que ya no existe.
- [ ] `prisma-dbml-generator` está abandonado y arrastra vulnerabilidades.
- [ ] Sesiones caducadas aparecen como activas.

### Multitenancy

- [ ] Elegir y cambiar de organización.
- [ ] Que falle un modelo no clasificado como "de organización" o "global".
- [ ] Decidir si habrá suborganizaciones. Si las hay, `parentId` más Materialized Path.

## Orden de trabajo

1. **Recuperar tal cual:** copia de trabajo desde `feature/multi-tenancy`, con PostgreSQL y Redis. Meta: app arrancada y 613 de 616 tests en verde.
2. **Cerrar la base:** migración inicial versionada, Firebase opcional, tests rotos y E2E.
3. **Seguridad:** los puntos de arriba, cada uno con un test que lo reproduzca.
4. **Versiones:** NestJS 12, Node 24, TypeScript 6 y dependencias sin vulnerabilidades.
5. **Multitenancy:** los tres pendientes.
6. **Skills y `AGENTS.md`:** extraer las reglas del código ya corregido.
7. **Refactor con las skills:** módulo por módulo.

Se conservan CommonJS y Jest. Pasar a ESM y Vitest queda como mejora opcional al final.

### Ajustes ya identificados para NestJS 12

- Quitar `baseUrl` de `tsconfig.json`, usar `nodenext` y declarar `rootDir`.
- Cambiar 2 imports de `@nestjs/common/decorators` a `@nestjs/common`.
- Usar `import type` en 29 lugares y corregir 4 propiedades sin inicializar.
- Ejecutar Jest con `NODE_OPTIONS=--experimental-vm-modules`.

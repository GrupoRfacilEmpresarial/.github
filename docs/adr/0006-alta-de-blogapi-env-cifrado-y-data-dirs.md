# ADR-0006: Alta de `blogapi` en QA con `.env` cifrado y carpetas de datos declaradas en `sites.yml`

| Campo | Valor |
|---|---|
| Estado | Propuesto |
| Fecha | 2026-12-22 |
| Autor | `rodrigozalpich` |
| Ticket | PES-834 |
| Norma | ENG-STD-001 §13.1 (un cambio R3 lleva ADR, plan de rollback y revisión de seguridad) |
| Implementación | `rfacil-platform#237` (plataforma). Pendiente: compose y despliegue en `NewApiBlog` |

## Resumen

El backend de publicación del blog (`NewApiBlog`, API en .NET 10 con PostgreSQL 18) necesita que la plataforma lo conozca antes
de su primer despliegue a QA. Este ADR registra cómo se da de alta: la app en `sites.yml`, su `.env` entregado cifrado desde el
repositorio y una clave nueva, `data_dirs`, para las carpetas que la app escribe en el servidor.

## Contexto

- `sites.yml` es la única fuente de datos: Terraform crea con él los Environments y secretos de GitHub, y Ansible las carpetas,
  los `.env` y las rutas de Caddy.
- La app guarda imágenes y videos en el disco del VPS, en `<deploy_path>/<ambiente>/media`, montado en el contenedor.
- Si la carpeta de un bind mount no existe, Docker la crea como `root`, y el usuario no `root` del contenedor no puede escribir.
  Según el diseño de la app, ese usuario es el uid `1654` de las imágenes de .NET.
- El código y el compose de la app todavía no existen.

## Decisiones

### D1. El `.env` de QA se entrega cifrado desde el primer día

`env/blogapi/qa.env` (SOPS con age) lleva `IMAGE_TAG`, `ENV_NAME`, `POSTGRES_DB`, `POSTGRES_USER` y `POSTGRES_PASSWORD`, con
`env_managed: { qa: true }`. Es el segundo destino administrado, después del piloto `timbrado/dev`.

**Por qué.** La app es nueva, así que no hay un `.env` vivo que preservar; la clave de la base queda versionada, se puede
reconstruir el servidor y el valor nunca se escribe a mano.

**Alternativas descartadas:**
- *Dejar el `.env` de plantilla y completarlo por SSH.* El secreto vive solo en el servidor, sin historial ni revisión.

### D2. Las carpetas de datos se declaran en `sites.yml`

Cada app puede declarar `data_dirs: { <nombre>: "<uid>:<gid>" }`. Ansible crea la carpeta dentro del directorio de despliegue de
cada ambiente, con ese dueño y modo `0755`. El esquema rechaza uid o gid `0` y nombres que no sean `[a-z0-9-]`.

**Por qué.** La carpeta tiene que existir con el dueño correcto antes del primer despliegue y tiene que poder reconstruirse.

**Alternativas descartadas:**
- *`chown` a mano por SSH.* No queda en el repositorio y se pierde al reconstruir el servidor.
- *Un contenedor de inicio en el compose que ajuste el dueño.* Agrega un contenedor que corre como `root` en cada despliegue.

### D3. La base de QA queda fuera del acceso SQA por ahora

`blogapi` no tiene fila en `sqa_access.clusters`, así que su `.env` no lleva `SQA_DB_NETWORK`.

**Por qué.** Todavía no hay esquema ni compose. Sumarla después pide la fila en `clusters`, la línea en el `.env` cifrado y que
el compose de la app se una a la red.

### D4. El environment `qa` de `NewApiBlog` solo acepta despliegues desde `develop`

`sites.yml` declara `branch_policy: { qa: { branches: [develop] } }` para la app.

**Por qué.** `develop` es la rama que despliega a QA y solo recibe cambios por PR aprobado, así que solo código revisado usa
los secretos de despliegue.

**Alternativas descartadas:**
- *Permitir solo `main`.* La app despliega a QA desde `develop`, así que no desplegaría nunca.
- *No restringir ramas.* Cualquier rama podría usar los secretos de despliegue.

## Consecuencias

- Las ramas `release/*` y `hotfix/*` no despliegan a QA hasta que se agreguen a la política.
- El compose de la app tiene que respetar lo que la plataforma ya da por hecho: alias `api-blogapi-qa` en la red `web`, puerto
  8080, la base solo en una red interna y sin puertos publicados, y montar de la carpeta de despliegue únicamente `media`.
- Cambiar `POSTGRES_PASSWORD` en git no cambia una base ya inicializada: hay que cambiarla también en PostgreSQL.
- Revertir no borra del servidor las carpetas, el `.env` ni los medios.

## Revisión de seguridad

Revisión de contexto limpio, solo lectura, sobre `rfacil-platform#237` (22/12/2026). Este repositorio es público, así que la tabla
de hallazgos y sus resoluciones queda en la descripción de `rfacil-platform#237`, que es privado.

## No aplican

Guía de migración (el cambio es `semver:minor`), revisión de DBA (no toca ningún esquema de base de datos) y matriz de
compatibilidad (no hay contrato de API).

## Verificación

- En `rfacil-platform#237`: la suite de `tests/` (748 tests; 5 errores de entorno que ya ocurrían sin el cambio),
  `yamllint --strict`, `caddy validate` y el check `checks` en verde.
- Después de aplicar (pendiente): carpeta `media` con dueño `1654:1654`, `.env` entregado y `qa.apiblog.gruporfacil.com`
  respondiendo con el certificado.

## Reversión

Revertir `rfacil-platform#237`, ejecutar `terraform apply` (quita el Environment, los secretos y la variable) y
`site.yml --tags caddy-files --limit devqa` (quita la ruta). La carpeta, el `.env` y los medios quedan en el servidor.

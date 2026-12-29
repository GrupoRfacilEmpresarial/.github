# ADR-0012: `.env` cifrado de `sitioweb` en QA para las credenciales de Jira del formulario de demo

| Campo | Valor |
|---|---|
| Estado | Aceptado el 2026-12-29; la verificación después de aplicar queda pendiente (ver «Verificación») |
| Fecha | 2026-12-29 |
| Autor | `rodrigozalpich` |
| Ticket | PES-834 |
| Norma | ENG-STD-001 §13.1 (un cambio R3 lleva ADR, plan de rollback y revisión de seguridad) |
| Implementación | `rfacil-platform#250` (plataforma), `rfacil-sitio-web#392` y `#393` (sitio) |

## Resumen

El formulario de demo del sitio crea un ticket en Jira por cada solicitud. Para eso el contenedor necesita el token de una
cuenta de servicio de Atlassian, que es un secreto nuevo en devqa. Este ADR registra cómo llega al servidor y quién lo cuida.

## Contexto

- El `.env` de QA de `sitioweb` lo creaba la plataforma como plantilla y solo llevaba `IMAGE_TAG` y `ENV_NAME`.
- El sitio necesita cuatro variables `JIRA_*`; una de ellas es el token.
- El formulario es público y las solicitudes llevan datos personales que escribe quien lo llena.
- El sitio limita los envíos por dirección antes de recibir el token.

## Decisiones

### D1. El `.env` de QA de `sitioweb` se entrega cifrado desde el repositorio

`env/sitioweb/qa.env` (SOPS con age) lleva las variables que ya tenía el servidor y las cuatro `JIRA_*`, con
`env_managed: { qa: true }`.

**Por qué.** El token queda versionado y revisado, el servidor se puede reconstruir y el valor no se escribe a mano.

**Alternativas descartadas:**
- *Completar el `.env` por SSH.* El secreto vive solo en el servidor, sin historial ni revisión, y se pierde al reconstruirlo.
- *Un secreto del Environment de GitHub que el despliegue copie al servidor.* Suma un segundo camino para entregar el `.env`,
  que la plataforma ya administra.

### D2. La integración usa una cuenta de servicio, no una cuenta personal

El sitio se autentica con un token de API de una cuenta de servicio de Atlassian.

**Por qué.** La integración no depende de una persona y los tickets quedan identificados como creados por el sitio.

Antes de aplicar se confirma que el token solo puede crear issues en el proyecto del formulario; si tiene de más, se revoca
y se recifra.

**Alternativas descartadas:**
- *El token personal de quien desarrolla.* Daría al sitio todos los permisos de esa persona y dejaría de funcionar con su baja.

### D3. El responsable del token es `rodrigozalpich`

Para rotarlo se emite un token nuevo en Atlassian, se reemplaza con `sops edit env/sitioweb/qa.env`, se aplica
`site.yml --tags env-managed --limit devqa` y se vuelve a correr el `deploy` del sitio. Después se revoca el anterior.

**Por qué.** El token se entrega desde el repositorio cifrado, y su responsable ya guarda las llaves que permiten editarlo y
aplicarlo.

**Suplencia.** Si no está, quien administra Atlassian revoca el token, que es lo urgente. Reemplazarlo necesita una llave age;
nombrar una segunda persona con llave queda pendiente (PES-771).

**Vencimiento.** La fecha, su recordatorio y la rotación se siguen en `rfacil-platform#252`.

### D4. El environment `qa` del sitio solo acepta despliegues desde `main`

`sites.yml` declara `branch_policy: { qa: { branches: [main] } }` para `sitioweb`.

**Por qué.** Ese environment guarda la llave SSH de devqa, que da acceso al token. `main` es la única rama que despliega el
sitio y solo recibe cambios por PR aprobado.

**Alternativas descartadas:**
- *No restringir ramas.* Cualquier rama podría usar los secretos de despliegue.

## Consecuencias

- El `.env` de QA deja de editarse a mano: cualquier variable nueva del sitio en QA pasa por este repositorio.
- Con el token vencido o revocado, el formulario muestra un error y no se crea el ticket hasta que se rote.
- El texto cifrado queda en el historial de git; si se compromete una llave age, hay que revocar el token y no solo borrar el archivo.
- Los datos personales de cada solicitud quedan en un ticket del proyecto comercial de Jira, que atiende Mercadotecnia. Quién
  puede verlos, cuánto se conservan y el aviso de privacidad se definen antes de prod (`rfacil-sitio-web#401`).
- Prod queda fuera de este ADR.
- Riesgo residual: el hallazgo 1 de la revisión de seguridad de `rfacil-platform#250` no se cierra del todo con D4. Lo acepta
  `rodrigozalpich` como Version Owner el 29/12/2026; el seguimiento está en `rfacil-platform#251`.
- Autoaceptación declarada: quien acepta ese riesgo es también autor del cambio, y los aprobadores la confirman al aprobar. No
  hay un registro aparte que nombre al Version Owner de `rfacil-platform`; se declara aquí.
- Tech lead de `rfacil-platform`: el Version Owner nombra a `controlVersionesGRfacil` el 29/12/2026, y quien lo recibe lo
  acepta al aprobar. Con su aprobación se cumple la regla 13 de ENG-STD-001 §13.3 y queda confirmada la aceptación del riesgo.

## Revisión de seguridad

Revisión de contexto limpio, solo lectura, sobre `rfacil-platform#250`. Este repositorio es público, así que la tabla de
hallazgos y sus resoluciones queda en la descripción de ese PR, que es privado.

Quedan abiertos: `rfacil-platform#251` (hallazgo 1), `rfacil-sitio-web#399` (hallazgo 3) y `rfacil-sitio-web#400` (hallazgo 4). El hallazgo 2 se cierra en el paso 0 de
«Cómo se aplica» de `rfacil-platform#250`.

## No aplican

Guía de migración (el cambio es `semver:minor`), revisión de DBA (no toca ningún esquema de base de datos) y matriz de
compatibilidad (no hay contrato de API en la plataforma).

## Verificación

- En `rfacil-platform#250`: la suite de `tests/` (806 tests) y el check `checks` en verde.
- Después de aplicar (pendiente): `.env` entregado en devqa, despliegue del sitio repetido y un ticket de prueba en Jira.

## Reversión

Para cortar el envío a Jira ya, se revoca el token en Atlassian. Para volver al estado anterior se siguen los pasos de
"Cómo se revierte" de `rfacil-platform#250`: revertir ese PR, aplicar Terraform para quitar la política de rama, quitar las
`JIRA_*` del `.env` de devqa y volver a correr el `deploy` del sitio. Las líneas se quitan a mano porque, ya revertido, ese
`.env` deja de estar administrado. Revertir no revoca el token ni borra el texto cifrado del historial, así que la reversión
termina revocando el token en Atlassian.

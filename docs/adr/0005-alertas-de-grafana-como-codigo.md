# ADR-0005: Alertas de Grafana como código sobre las métricas de devqa y la oficina

| Campo | Valor |
|---|---|
| Estado | Aceptado el 2026-12-22, tras aplicar las reglas y el canal de Teams en devqa (ver «Verificación»); sin la semana de calibración que pedía D3 |
| Fecha | 2026-12-22 |
| Autor | `rodrigozalpich` |
| Ticket | sin ticket (seguimiento en `rfacil-platform#235`) |
| Norma | ENG-STD-001 §13.1 (un cambio R3 lleva ADR, plan de rollback y revisión de seguridad) |
| Implementación | `rfacil-platform#236` (reglas), `#238` (dashboard `Hosts`), `#239` (uptime y retención) y `#240` (canal de Microsoft Teams) |
| Actualiza | ADR-0003 y ADR-0004, riesgo «Cuenta compartida»: se permite alertar sobre estos datos (D4) |
| Actualizado por | ADR-0008 (la carpeta y el dashboard `Hosts` pasan a llamarse `Servidores`); ADR-0013 (la primera regla sobre logs) |

## Resumen

Las fases 1 a 3 dejaron en el Prometheus de devqa las métricas de CPU, RAM y disco de devqa y de las tres máquinas de CI de la
oficina, pero nadie se entera si una máquina deja de reportar o se queda sin disco. Este ADR registra cómo se agregan las
alertas: reglas de Grafana entregadas desde el repositorio, primero sin avisar a nadie y después a un canal de Microsoft Teams.
Es la fase 4 de 4 del plan de observabilidad, en su parte de alertas.

## Contexto

- El Grafana de devqa tenía 0 reglas de alerta y 0 contact points; desde el repositorio solo recibía data sources.
- Cada máquina envía con `job="node"` e `instance` igual a su nombre en el inventario (ADR-0004, D3), con una sola cuenta para
  todos los remitentes.
- ADR-0003 dejó escrito que no se debía alertar sobre estos datos hasta que cada remitente tuviera su identidad. ADR-0004 repite
  esa frase y, a la vez, acepta el hueco de una alerta de ausencia en la fase 4.

## Decisiones

### D1. Reglas gestionadas por Grafana, provisionadas desde archivos

Las reglas salen de `ansible/templates/logging-alerting.yml.j2`, con la carpeta, el intervalo y los umbrales en `logging.alerting`
de `sites.yml` y una regla por cada máquina de `alloy.hosts`. El playbook de logging las entrega y recrea Grafana. En la
interfaz son de solo lectura.

**Por qué.** Grafana ya es el punto de entrada y el repositorio es la fuente de verdad del stack.

**Alternativas descartadas:**
- *Reglas de Prometheus con Alertmanager.* Suma un servicio que hoy no existe.
- *Reglas creadas en la interfaz.* No quedan en git ni se pueden reconstruir.

### D2. Tres tipos de regla, con umbrales calibrados

`host-silent` por máquina (sin muestras en 10 minutos, o scrape fallido, más 2 minutos de espera), `disk-high` (`/` sobre 85 %
durante 15 minutos) y `memory-low` (memoria disponible bajo 10 % durante 15 minutos). Sin datos cuenta como correcto en las dos
últimas; un error de la consulta se muestra como error. Con unas 99 horas de historia (2026-12-21), ningún umbral habría disparado.

**Por qué.** Cubren las fallas que hoy pasan inadvertidas: máquina callada, disco lleno y memoria agotada.

**Alternativas descartadas:**
- *Una sola regla de ausencia para todas las máquinas.* Una serie que desaparece no da «sin datos» mientras otras sigan reportando.
- *Regla por carga.* La carga a 5 minutos superó el número de CPUs el 0,6 % al 0,8 % del tiempo en la oficina y el 3,9 % en devqa: ruido.

### D3. Primero sin canal, después Microsoft Teams

El primer PR no crea contact points: las reglas muestran su estado y no avisan. Tras al menos una semana de calibración, otro PR
agrega un contact point de Teams (webhook de Workflows) y la política de notificación. La URL del webhook no entra al
repositorio: se escribe a mano en `/opt/logging/.env` del VPS. También queda visible en la configuración del contenedor
(`docker inspect`) y puede quedar en la base de Grafana.

Antes de activar el canal: las consultas se limitan a las máquinas de `alloy.hosts` y agregan por `job` e `instance`, para que
una serie con etiquetas inventadas no llegue al mensaje; y se comprueba quién puede leer la URL y silenciar desde Grafana.

**Resultado (2026-12-22).** El canal se activó el mismo día que las reglas, sin la semana de calibración: en los cuatro días anteriores,
fin de semana incluido, ninguna regla habría disparado. Las consultas quedaron limitadas antes de activarlo y se revisó quién puede leer
la URL y silenciar; el autor acepta ese riesgo. El detalle está en `rfacil-platform#235`.

**Por qué.** Separa el ajuste de umbrales del aviso a personas, y el primer PR no necesita ningún secreto.

**Alternativas descartadas:**
- *Correo.* Requiere configurar SMTP y el equipo trabaja en Teams.

### D4. Se alerta sobre datos enviados con una cuenta compartida

Se reemplaza la condición del ADR-0003: las alertas de esta fase se activan sin identidad por remitente.

**Por qué.** Vigilan disponibilidad y capacidad de máquinas internas y no disparan ninguna acción automática.

**Quién puede falsear.** Más gente de la que sugiere «quien tenga la clave»: el usuario de los runners está en el grupo `docker`,
así que cualquier trabajo de CI en las máquinas de la oficina puede leer la clave, y sale por la IP permitida (ADR-0004, D5).
También puede escribir quien esté en la red `logging-edge` de devqa (no se verificó si un proceso del host devqa llega a ella).
El efecto es ocultar una máquina caída, provocar alertas falsas o llenarlas de series inventadas.

**Alternativas descartadas:**
- *Una identidad por máquina antes de alertar.* Tres usuarios en Caddy: permite revocar una máquina sin rotar las demás, pero no
  impide falsear `instance`, porque Caddy no valida las etiquetas. Se revisa si una alerta llega a disparar una acción
  automática o si se agrega un remitente fuera de la oficina.

### D5. Las reglas se borran de forma explícita

Grafana conserva una regla que desaparece del archivo y su API responde `409` para las de archivo (probado en 13.0.2). Quitar una
regla exige una entrada `deleteRules`; revertir la fase exige borrar las reglas antes de retirar el montaje.

**Por qué.** Sin esto, una máquina dada de baja alerta para siempre y una reversión deja las reglas vivas.

## Consecuencias y riesgos aceptados

Los riesgos los acepta el autor de este ADR; los aprobadores los confirman al aprobar `rfacil-platform#236` y `#240`.

- **Nadie vigila al vigilante.** Si cae el VPS de devqa caen juntos Prometheus, Grafana y las alertas.
- **Acceso a la URL del webhook** (hallazgo 3): revisado y aceptado; el detalle está en `rfacil-platform#235`.
- **Cuenta compartida** (D4): un trabajo de CI o quien tenga la clave puede ocultar o fabricar el estado de una máquina.
- **Grafana está publicado sin filtro de IP.** Quien tenga una cuenta con permiso puede silenciar alertas, sin rastro en git.
- **Un archivo de provisioning con error deja a Grafana en bucle de reinicio.** El playbook termina en rojo; se repara a mano con
  la copia anterior o, la primera vez, apartando el archivo.
- **Umbrales con poca historia** (99 horas) y ya con canal: se revisan hacia el 2026-12-29.
- **Dar de baja una máquina** requiere el paso manual de D5.

## Revisión de seguridad

Revisión de contexto limpio, solo lectura, sobre `rfacil-platform#236` y el borrador de este ADR (2026-12-22).

| # | Hallazgo | Gravedad | Resolución |
|---|---|---|---|
| 1 | Cualquier trabajo de CI de la oficina puede leer la clave y sale por la IP permitida; una identidad por máquina no impide falsear `instance`. | Alta | Recogido y aceptado en D4. |
| 2 | Las consultas dejan pasar etiquetas arbitrarias: con canal, un `instance` inventado llegaría al mensaje (enlaces engañosos, avalancha de alertas). | Media (Alta con canal) | Cumplido en `rfacil-platform#240`, con prueba (D3). |
| 3 | La URL del webhook también queda en `docker inspect` y puede quedar en la base de Grafana, donde otros usuarios podrían leerla. | Media | Comprobado el 2026-12-22 y aceptado (`rfacil-platform#235`). |
| 4 | Grafana está publicado sin filtro de IP y un silencio no deja rastro en git. | Baja | Riesgo aceptado; cuentas revisadas el 2026-12-22. |
| 5 | Repetir el comando de reversión vaciaba la lista de borrado. | Baja | Corregido en `rfacil-platform#236`, con prueba. |
| 6 | En la primera aplicación no hay copia anterior que restaurar. | Baja | Guía corregida en `rfacil-platform#236`. |

Una segunda revisión de contexto limpio, sobre `rfacil-platform#240`, encontró que reiniciar Grafana no le pasaba la variable nueva (bucle
de reinicio en una corrida parcial) y que los enlaces de los mensajes apuntaban a `localhost`; ambos se corrigieron antes de integrar.

Sin hallazgos en la primera: secretos en el diff, montaje de solo lectura, nombres de máquina restringidos por el esquema y ningún cambio en
Caddy ni en puertos publicados. La escritura en Prometheus a través de Grafana se descartó leyendo el código, sin probarlo en vivo.

## Verificación

- En `rfacil-platform#236`: la suite de `tests/`, `yamllint --strict` y `ansible-playbook --syntax-check`; Grafana 13.0.2 y
  Prometheus v3.13.7 en local, con las seis reglas cargadas y disparando en los casos esperados.
- El 2026-12-22, las expresiones sobre el Prometheus de devqa: las cuatro máquinas dan 0 en la consulta de ausencia, una máquina
  inexistente da 1, el `/` está entre 17 % y 47 % y la memoria disponible sobre 56 %.
- El 2026-12-22, después de aplicar `alloy.yml` en las cuatro máquinas y `logging.yml` en devqa: seis reglas sanas en `Normal`, sin alertas
  activas, política raíz al contact point `teams`, `Uptime` en las cuatro máquinas y retención de 180 días. Un mensaje de prueba llegó al canal.
- Después, `--check --diff` de `logging.yml` en devqa y de `alloy.yml` en las cuatro máquinas no muestra diferencias (`changed=0`).
- Sin probar: el envío al canal desde una alerta real.

## Reversión

Primero se borran las reglas con el montaje presente y después se revierte el PR, con los pasos de «Revertir las reglas de alerta»
de `docs/logging-stack.md` en `rfacil-platform`. El canal se quita antes, con «Revertir el canal de Teams» de la misma guía.

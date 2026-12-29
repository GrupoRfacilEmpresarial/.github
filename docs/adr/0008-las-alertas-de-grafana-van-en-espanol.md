# ADR-0008: Las alertas y el dashboard de Grafana en español neutro

| Campo | Valor |
|---|---|
| Estado | Aceptado el 2026-12-29, tras aplicar en devqa (ver «Verificación») |
| Fecha | 2026-12-28 |
| Autor | `rodrigozalpich` |
| Ticket | PES-1148 |
| Norma | ENG-STD-001 §13.1 (un cambio R3 lleva ADR, plan de rollback y revisión de seguridad) |
| Implementación | `rfacil-platform#243` |
| Actualiza | ADR-0005: la carpeta y el dashboard `Hosts` pasan a llamarse `Servidores` |

## Resumen

El equipo lee en español y Grafana envía sus mensajes en inglés. Este ADR registra que lo que el equipo lee en las alertas y en el
dashboard de servidores va en español neutro, con plantillas propias para los mensajes, y que los identificadores no cambian.

## Contexto

- Las reglas de alerta, el dashboard de servidores y el canal de avisos salen del repositorio de la plataforma (ADR-0005).
- Sin plantillas propias, los avisos usan el texto por defecto de Grafana, en inglés.
- El cambio toca archivos de infraestructura, por eso es R3 aunque lo que cambia son textos.

## Decisiones

### D1. Carpeta, dashboard, reglas, paneles y avisos en español neutro

**Por qué.** Quien recibe un aviso debe entender qué pasa sin traducirlo.

**Alternativas descartadas:**
- *Dejar los textos en inglés.* No resuelve el problema.
- *Traducir solo los resúmenes de las reglas.* El título y los encabezados del mensaje seguirían en inglés.

### D2. Los avisos usan plantillas propias, entregadas desde el repositorio

**Por qué.** Controlan el título y el cuerpo, incluidos los casos en que una regla no se puede evaluar o no devuelve datos.

**Alternativas descartadas:**
- *Mensaje por defecto de Grafana.* Sale en inglés.

### D3. Los `uid` son el identificador estable; los nombres y la carpeta pueden cambiar

Con los mismos `uid`, Grafana mueve las reglas y el dashboard a la carpeta nueva sin duplicarlos (el dashboard depende además
del orden de aplicación; ver «Verificación»). Cambian `alertname` y
`grafana_folder`. Se clasifica como `semver:minor`: no es una métrica expuesta y el único consumidor es el equipo.

**Alternativas descartadas:**
- *Reglas nuevas con `uid` nuevos.* Las anteriores seguirían activas hasta borrarlas con `deleteRules` (ADR-0005, D5).
- *Conservar los nombres en inglés y traducir solo el mensaje.* El nombre de la regla aparece en el título del aviso.

## Consecuencias y riesgos aceptados

- Al aplicar y al revertir hay que revisar los silencios activos y programados, y rehacer los que filtren por los nombres anteriores
  (`alertname`, `rulename` o `grafana_folder`). Hasta rehacerlos, esas alertas vuelven a avisar.
- La carpeta `Hosts` queda vacía y se borra a mano. La carpeta nueva no hereda sus permisos.
- La interfaz de Grafana, sus unidades de tiempo y el botón `View URL` de la tarjeta de Teams siguen en inglés.
- La plantilla es código propio que hay que mantener.
- Lo que no está en el repositorio no se traduce.
- No se probó contra el canal real antes de integrar.

## Reversión

Revertir el PR en `rfacil-platform` y, desde `ansible/` en el nodo de control, ejecutar
`ansible-playbook playbooks/logging.yml --limit devqa`, primero con `--check --diff`. Las reglas vuelven a la carpeta anterior y la
plantilla queda guardada sin uso. Antes y después, revisar los silencios igual que al aplicar. El dashboard puede quedar en
`Servidores` (ver «Verificación»): en ese caso se agrega una línea en blanco al final de `/opt/logging/grafana/dashboards/hosts.json`
en devqa, se comprueba que el dashboard se movió y se vuelve a ejecutar el playbook, que restaura el archivo. No hay datos que
restaurar.

## Revisión de seguridad

Revisión de contexto limpio, de solo lectura (2026-12-28): el cambio no toca red, puertos ni credenciales y no se hallaron
secretos. Los hallazgos y su resolución quedan en la descripción de `rfacil-platform#243` (repositorio privado).

La carpeta `Servidores` no hereda los permisos de `Hosts`; la guía pide repetirlos. Los riesgos los acepta el autor de este ADR.

## Verificación

- La suite de `tests/` de `rfacil-platform`, con pruebas que exigen la plantilla en español.
- Una instancia local de Grafana, con datos falsos y un receptor local: las reglas y el dashboard se movieron con los mismos `uid`, sin
  duplicados, y los avisos activos, resueltos y con la consulta caída llegaron en español.
- El 2026-12-29 se aplicó en devqa. La ejecución previa con `--check --diff` mostraba solo la traducción, y un segundo
  `--check --diff` posterior no muestra diferencias (`changed=0`). Las seis reglas quedaron en `Servidores`, en `Normal`.
- El dashboard tomó el nombre nuevo pero siguió en `Hosts`, un caso que D3 no contemplaba. El playbook escribe el dashboard antes
  de reiniciar Grafana: el proceso en marcha, que todavía usa la carpeta anterior, relee el archivo y lo guarda en ella, y después
  del reinicio no lo vuelve a guardar porque el archivo no cambió. Se reprodujo en local con Grafana 13.0.2.
- Se movió a `Servidores` con un cambio temporal de una línea en el archivo del servidor, ya con Grafana usando la carpeta nueva.
  Después el playbook restauró el archivo y un `--check --diff` posterior da `changed=0`. El orden del playbook y la guía quedan por
  corregir en `rfacil-platform#256`.
- El 2026-12-29 un mensaje de prueba llegó al canal en español.

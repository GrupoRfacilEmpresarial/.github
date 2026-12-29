# ADR-0013: Aviso al equipo cuando el formulario de demo no crea el ticket en Jira

| Campo | Valor |
|---|---|
| Estado | Aceptado el 2026-12-29, tras aplicar en devqa y provocar un envío fallido en QA (ver «Verificación») |
| Fecha | 2026-12-29 |
| Autor | `rodrigozalpich` |
| Ticket | PES-834 (`rfacil-sitio-web#399`) |
| Norma | ENG-STD-001 §13.1 (un cambio R3 lleva ADR, plan de rollback y revisión de seguridad) |
| Implementación | `rfacil-platform#255` (regla y access log) y `rfacil-sitio-web#403` (sitio) |
| Actualiza | ADR-0005: agrega la primera regla sobre logs a las reglas sobre métricas |

## Resumen

El formulario de demo del sitio crea un ticket en Jira por cada solicitud (ADR-0012). Si la credencial vence o Jira no
responde, la persona ve un error, la solicitud se pierde y nadie del equipo se entera. Este ADR registra que el aviso sale del
access log de Caddy, sobre una marca que pone el sitio, con una regla de Grafana que escribe al canal de Teams que ya existe, y
que la solicitud no se guarda ni se reintenta.

## Contexto

- El sitio ya escribe en su log una línea fija cuando falla el envío, sin datos del visitante. Nadie la lee.
- El log del sitio y el estado de la respuesta dependen en parte de lo que manda el visitante: ninguno sirve solo como señal.
- En devqa, Promtail lleva a Loki la salida de los contenedores, incluido Caddy, y Grafana ya avisa a Teams (ADR-0005), en
  español (ADR-0008).
- El bloque del sitio en Caddy no tenía access log.
- Las reglas de ADR-0005 solo leen métricas, y el sitio no publica ninguna.
- El data source de Loki se creó a mano y se aprovisiona sin `uid` (ADR-0003, D6): su identificador no estaba en el repositorio.
- El Grafana de prod no tiene reglas ni canal, y el sitio todavía no se despliega en prod.

## Decisiones

### D1. El aviso es una regla de Grafana sobre el access log de Caddy

La regla `demo-form-ticket` consulta Loki, cuenta las líneas de Caddy con la marca de envío fallido y avisa por el canal de
ADR-0005.

**Por qué.** Caddy, Loki y el canal ya existen, la línea la escribe la plataforma y el contenedor del sitio, que atiende
internet, no recibe ningún secreto nuevo.

**Alternativas descartadas:**
- *Leer el log del sitio.* Un visitante puede escribir en él: daría avisos falsos que además esconden los reales.
- *Contar respuestas 502.* Se pueden provocar desde fuera sin que se haya intentado el envío.
- *Que el sitio llame a un webhook de Teams.* Pone la URL del webhook en ese contenedor y obliga al sitio a agrupar y limitar
  los mensajes.
- *Una sonda que vigile la credencial o Jira.* No ve las demás causas (permisos, configuración, red desde el contenedor) y
  necesita la credencial en otro lugar.

### D2. El sitio marca el envío fallido con una cabecera y Caddy la anota

Cuando no logra crear el ticket, el sitio responde 502 con `X-Demo-Ticket: failed`, y Caddy copia ese valor al access log. Es
un contrato entre los dos repositorios: una prueba del sitio fija la cabecera y una de la plataforma fija el campo y la regla.
La consulta agrega con `sum()` y el texto del aviso es fijo: al canal no llega nada del log.

**Por qué.** Las cabeceras de la respuesta las pone solo el servidor.

**Alternativas descartadas:**
- *Cerrar cada forma conocida de escribir en el log o de provocar un 502.* La lista no se puede dar por completa.
- *Reconocer la respuesta del sitio por su tipo de contenido.* Funciona por casualidad y no queda escrito en ningún contrato.
- *Una métrica propia del sitio.* El sitio no expone métricas: habría que sumar un endpoint y quién lo recoja.

### D3. El access log es solo de la ruta del formulario, sin direcciones ni cabeceras

**Por qué.** La regla necesita el método, la ruta, el estado y la marca. Lo demás serían datos de visitantes en Loki. Las
líneas de error de Caddy ya incluían dirección y cabeceras antes de este cambio, y siguen igual.

**Alternativas descartadas:**
- *Access log completo del sitio.* Guarda direcciones y cabeceras de cada visita sin que nada las necesite.

### D4. Un solo fallo avisa

Al menos un fallo en los últimos 60 minutos (`logging.alerting.form_failure_minutes`), gravedad crítica y 1 minuto de espera
antes de disparar.

**Por qué.** Cada fallo es una solicitud comercial que se pierde. La espera descarta una sola consulta fallida a Loki; un fallo
real sigue contado durante 60 minutos.

**Alternativas descartadas:**
- *Sin espera.* Un error aislado de Loki escribe al canal.
- *Exigir varios fallos.* Las primeras solicitudes perdidas no avisarían.

### D5. La solicitud no se guarda ni se reintenta

Cuando falla el envío, la persona ve el enlace a WhatsApp. El equipo se entera por el aviso, pero no puede recuperar esa
solicitud.

**Por qué.** Guardarla crea un almacén de datos personales, con una conservación y un aviso de privacidad que hoy no están
definidos (`rfacil-sitio-web#401`). Un reintento automático puede duplicar el ticket, porque Jira puede haberlo creado aunque no
haya respondido a tiempo.

**Alternativas descartadas:**
- *Guardar las solicitudes fallidas para reenviarlas.* Por lo anterior.
- *Reintentar en el momento.* No resuelve una credencial vencida y puede duplicar.

### D6. El identificador del data source de Loki va en `sites.yml`

`logging.alerting.loki_uid` se toma del Grafana vivo.

**Por qué.** Un `uid` distinto del vivo en el data source impide arrancar Grafana (ADR-0003, D6). En la regla no: Grafana
arranca y avisa que no puede evaluarla (probado en 13.0.2 en local).

**Alternativas descartadas:**
- *Fijar el `uid` en el data source.* Descartado en ADR-0003.

### D7. Solo QA

La regla vigila el ambiente de QA. Antes de conectar el formulario en prod hacen falta allí una regla y un canal; ese paso
está en la lista previa a producción de `deploy/README.md` de `rfacil-sitio-web`.

**Por qué.** Prod no tiene alertas y todavía no despliega el sitio.

## Consecuencias y riesgos aceptados

Los riesgos los acepta el autor de este ADR; los aprobadores los confirman al aprobar `rfacil-platform#255`.

- **Silencio sin logs.** Si Promtail o Loki dejan de recibir la salida de Caddy, la regla no dispara.
- **No vigila la credencial por sí misma.** Avisa cuando alguien intenta enviar y falla.
- **Casos sin aviso.** El sitio caído, el envío simulado cuando faltan las cuatro variables `JIRA_*` fuera de prod, la solicitud
  atrapada por el filtro antibots y la rechazada por el límite de envíos no llevan la marca.
- **La persona se va antes de la respuesta.** Si abandona la página mientras el sitio espera a Jira (hasta 10 segundos),
  Caddy registra la petición sin la marca: un ticket que no se creó queda sin aviso.
- **Un aviso por episodio.** Mientras la regla está activa, un fallo nuevo no vuelve a escribir al canal hasta la repetición
  de 4 horas.
- **«Resuelta»** significa 60 minutos sin otro fallo, no que el formulario funcione.
- **La causa se busca en el log del sitio**, donde un visitante puede escribir: se confirma antes de cambiar la credencial.
- **Caddy compartido.** El access log se aplica recargando el Caddy de devqa, que atiende a otras aplicaciones; el play valida
  la configuración antes de recargar.
- **Datos sin identidad por remitente.** Loki no tiene autenticación y cualquier proceso de devqa puede escribir por su puerto
  local (ADR-0003). Como en ADR-0005 (D4) para las métricas, este ADR lo acepta para esta regla porque no dispara ninguna
  acción automática.
- **Devqa reconstruido.** Hay que actualizar `loki_uid`; mientras tanto la regla avisa que no se puede evaluar.
- **Quitar la regla** requiere `deleteRules` (ADR-0005, D5).

## Revisión de seguridad

Revisión de contexto limpio, solo lectura, sobre `rfacil-platform#255`, `rfacil-sitio-web#403` y el borrador de este ADR
(2026-12-29). Su hallazgo principal cambió el origen de la señal (D1 y D2), y la versión nueva se revisó otra vez. Este
repositorio es público, así que la tabla de hallazgos y sus resoluciones queda en la descripción de `rfacil-platform#255`, que
es privado.

## No aplican

Guía de migración (`rfacil-platform#255` es `semver:minor`), revisión de DBA (no toca ningún esquema de base de datos) y matriz de
compatibilidad (no hay contrato de API en la plataforma).

## Verificación

- En `rfacil-platform#255`: las 36 pruebas de `test_alerting` en verde.
- En local, Caddy 2.11.7 (la imagen fijada) delante del sitio compilado: de las peticiones probadas, solo el envío que no crea
  el ticket queda marcado, incluidas las que provocan un 502 desde fuera; las líneas de acceso no llevan direcciones ni
  cabeceras.
- En local, Grafana 13.0.2 con Loki y el webhook simulados, con la consulta anterior sobre el log del sitio: carga las siete
  reglas, un fallo simulado envía el mensaje y con un `loki_uid` inexistente arranca y avisa que no puede evaluar la regla.
- En `rfacil-sitio-web#403`: la prueba exige la cabecera cuando falla el envío y su ausencia cuando no.
- El 2026-12-29, sobre el Loki de devqa (solo lectura): la consulta es válida y el mismo parseo JSON lee líneas reales de Caddy.
- El 2026-12-29 se aplicó en devqa (`site.yml --tags caddy-files` y `logging.yml`). La ejecución previa con `--check --diff`
  mostraba cambios solo en los archivos de rutas de Caddy y en `alert-rules.yml`, y la regla cargó en `Normal`.
- El mismo día se provocó un envío fallido en QA: el sitio quedó sin salida a Jira de forma temporal y se envió una solicitud
  con datos ficticios, que no creó ningún ticket. El sitio respondió 502 con la cabecera, la línea de Caddy llegó a Loki con
  `demo_ticket: failed` y sin direcciones ni cabeceras, la regla pasó a `Firing` y el aviso llegó al canal.
- Después, un segundo `--check --diff` de los dos no muestra diferencias (`changed=0`).

## Reversión

Antes de aplicar, basta revertir `rfacil-platform#255`. Después de aplicar, primero un cambio agrega `deleteRules` para la
regla y quita el grupo `apps`, se aplica `logging.yml` en devqa y luego se revierte el resto y se aplica
`site.yml --tags caddy-files`, que quita el access log (`docs/logging-stack.md`, «Alertas», en `rfacil-platform`).
`rfacil-sitio-web#403` se revierte después de quitar la regla: sin la cabecera, la regla queda en silencio y sin error.

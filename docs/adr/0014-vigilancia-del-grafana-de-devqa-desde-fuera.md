# ADR-0014: Vigilancia del Grafana de devqa desde fuera

| Campo | Valor |
|---|---|
| Estado | Aceptado el 2026-12-30, tras aplicar en prod y provocar una caída del Grafana de devqa (ver «Verificación») |
| Fecha | 2026-12-29 |
| Autor | `rodrigozalpich` |
| Ticket | PES-1151 |
| Norma | ENG-STD-001 §13.1 (un cambio R3 lleva ADR, plan de rollback y revisión de seguridad) |
| Implementación | `rfacil-platform#261` (aviso de los issues) y `rfacil-platform#262` (vigilancia) |
| Relacionado | ADR-0005 (alertas de Grafana como código) |

## Resumen

Las reglas de alerta viven en el Grafana de devqa, así que no pueden avisar de su propia caída. El monitor de runners, que ya
corre en prod, revisa también ese Grafana desde fuera y mantiene un issue de GitHub abierto mientras no responde. Un workflow
comenta ese issue para que la persona responsable reciba la notificación.

## Contexto

- Prometheus, Grafana y las reglas corren en el mismo servidor: si cae, caen las alertas con él (ADR-0005).
- El monitor de runners es un temporizador en el servidor de prod, que no comparte nada con devqa, y ya sabe abrir, mantener y
  cerrar un issue con espera previa para descartar cortes breves.
- El aviso de los issues de ese monitor no era suficiente (detalle en `rfacil-platform#261`, privado).

## Decisiones

### D1. Vigila el monitor de runners de prod

**Por qué.** Ya corre fuera de devqa, ya puede abrir issues y no suma servicios ni credenciales.

**Alternativas descartadas:**
- *Un servicio nuevo en prod.* Otra unidad que mantener y endurecer para la misma tarea.
- *Un workflow programado de GitHub Actions.* Los minutos alojados son escasos y los runners propios son parte de lo vigilado.
- *Un servicio externo de disponibilidad.* Una cuenta y un proveedor más para una sola comprobación.

### D2. El aviso es un issue de GitHub, comentado por `github-actions`

El monitor abre y cierra el issue; un workflow lo comenta en los dos momentos y menciona a sus asignados.

**Por qué.** No depende de devqa ni del canal de Teams, y no obliga a copiar a prod la URL del webhook, que es una credencial.
El comentario del workflow genera la notificación.

**Alternativas descartadas:**
- *El mismo webhook de Teams copiado a prod.* Deja la credencial en un segundo servidor.
- *Un webhook aparte.* Otra credencial y otro flujo que mantener.
- *Un ajuste personal de notificaciones.* No queda en el repositorio.

### D3. Sano es `/api/health` con `"database": "ok"`, no solo un 200

**Por qué.** El proxy puede contestar un 200 vacío sin que Grafana haya atendido la petición.

**Alternativas descartadas:**
- *Mirar solo el código de estado.* Daría por sano un Grafana que no está.

### D4. Un solo issue, tras 10 minutos, que se cierra al primer chequeo sano

El issue no recibe comentarios del monitor mientras la caída sigue.

**Por qué.** Un reinicio de Grafana dura menos que la espera y un comentario por ciclo sería ruido.

### D5. Las dos revisiones fallan por separado

Un error al revisar los runners no impide revisar Grafana, ni al revés, y cada una guarda su propio estado.

**Por qué.** Un error de permisos o una respuesta inesperada en una no debe apagar la otra. El estado de ambas va en un mismo
archivo: si ese archivo se daña, no corre ninguna.

## Consecuencias y riesgos aceptados

Los riesgos los acepta el autor de este ADR; los aprobadores los confirman al aprobar los dos PR.

- **Solo ve que Grafana responde.** No detecta que Prometheus o Loki estén caídos, ni que las reglas dejen de evaluarse, ni que
  falle el envío a Teams.
- **Nadie vigila a prod.** Si prod cae, el monitor calla sin avisar.
- **Caídas intermitentes.** Una sola respuesta sana reinicia la espera y cierra el issue.
- **El aviso depende de GitHub Actions.** Sin minutos alojados o con Actions caído, el issue se abre y no notifica.
- **Los cambios dentro de una caída no notifican.** Solo la apertura y el cierre.

## Revisión de seguridad

Revisión de contexto limpio, solo lectura, de los dos cambios antes del commit (2026-12-29 y 30). La vigilancia no abre entradas
nuevas ni suma credenciales: es una petición de salida, sin autenticación, a un extremo que ya es público, y el issue no copia
el cuerpo de la respuesta. El workflow solo puede escribir issues, no descarga código y recibe los datos del evento como
variables de entorno. El resumen de la revisión queda en la descripción de cada PR, que es privada.

## No aplican

Guía de migración (los dos PR son menores o de corrección), revisión de DBA (no toca ningún esquema de base de datos) y matriz
de compatibilidad (no hay contrato de API en la plataforma).

## Verificación

- Pruebas automáticas del monitor, del archivo de configuración que genera el playbook y del workflow.
- Aplicado el 2026-12-30: la etiqueta `grafana-down` con `terraform apply` limitado a ese recurso y el monitor con
  `playbooks/runner-monitor.yml`. En prod el monitor registra `grafana=ok` y un segundo `--check --diff` no muestra cambios.
- Aviso: con un issue de prueba (`rfacil-platform#267`), el workflow comentó al abrirlo y al cerrarlo, y la persona responsable
  confirmó que recibió la notificación de apertura.
- Caída provocada el 2026-12-30 (`rfacil-platform#268`), con el contenedor de Grafana detenido a las 19:43 UTC: el issue se
  abrió a las 19:57, unos 14 minutos después, y el workflow lo comentó. Grafana volvió a las 19:57 y el monitor cerró el issue a
  las 20:02, con el segundo comentario del workflow.

## Reversión

El aviso: revertir `rfacil-platform#261`; no hay nada que aplicar. `rfacil-platform#262` modifica el mismo workflow: si sigue
integrado, la reversión da un conflicto y, sin el workflow, la vigilancia abre su issue sin notificar. La vigilancia: revertir `rfacil-platform#262`, aplicar
`playbooks/runner-monitor.yml` y después `terraform apply`, que borra la etiqueta `grafana-down`. Un issue abierto se cierra a
mano.

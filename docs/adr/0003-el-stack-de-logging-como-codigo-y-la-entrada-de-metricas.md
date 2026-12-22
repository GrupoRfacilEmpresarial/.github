# ADR-0003: El stack de logging como código y la entrada de métricas por push

| Campo | Valor |
|---|---|
| Estado | Propuesto |
| Fecha | 2026-12-17 |
| Autor | `rodrigozalpich` |
| Ticket | sin ticket (seguimiento en `rfacil-platform#220`) |
| Norma | ENG-STD-001 §13.1 (un cambio R3 lleva ADR, plan de rollback y revisión de seguridad) |
| Implementación | `rfacil-platform#221` (versionar el stack de devqa y prod) y `rfacil-platform#222` (Prometheus y la entrada de métricas en devqa) |
| Actualizado por | ADR-0004 (D5 y el hallazgo 1) y ADR-0005 (alertar con la cuenta compartida) |

## Resumen

Loki, Promtail y Grafana corrían en `/opt/logging` de devqa y prod sin estar en ningún repositorio. Este ADR registra cómo
pasan a ser código (`sites.yml` y `ansible/playbooks/logging.yml`) y cómo se agrega en devqa un Prometheus que recibe
métricas por `remote_write` detrás de Caddy. Es la fase 2 de 4 del plan de observabilidad.

## Contexto

- La fase 1 (`rfacil-platform#219`) endureció Grafana y documentó el stack, pero el stack seguía viviendo solo en los
  servidores: sin revisión de cambios, sin forma de reconstruirlo y con Loki y Promtail por tag.
- La fase 3 instala Grafana Alloy en `oficina-1`, `oficina-2` y `oficina-3` para empujar métricas y logs a devqa, y la
  fase 4 hace que la rutina del dashboard de CI lea CPU, RAM y disco por el MCP de Grafana. Las dos necesitan un receptor
  de métricas alcanzable desde la oficina y un data source `prometheus` en Grafana.
- devqa ya publica sus aplicaciones por Caddy, con un archivo por aplicación en `ansible/caddy/devqa/`.

## Decisiones

### D1. El stack se versiona sin cambiar su comportamiento, y el playbook nunca escribe el `.env`

`sites.yml` (sección `logging`, con esquema cerrado) y `logging.yml` reproducen los archivos vivos de devqa y prod. La clave
de administrador de Grafana se queda en `/opt/logging/.env` del host: el playbook solo comprueba que existe, que es de
`root`, que tiene modo 0600 y que define la variable, y se detiene si algo falta.

**Por qué.** La clave no pasa por el repositorio ni por la salida del play, y el cambio de #221 no altera lo que corre.

**Alternativa descartada:** *dejar la guía y el servidor como única fuente.* Es el estado de la fase 1: sin revisión y
sin reconstrucción.

### D2. Toda imagen se fija por digest

Loki y Promtail pasan del tag `3.0.0` al digest de la imagen que ya corre; Grafana y Prometheus también van por digest.
El playbook se detiene si una imagen no lo tiene. Un digest nuevo tiene que tener al menos 7 días de publicado al
integrarse.

**Por qué.** El mismo tag puede cambiar de contenido sin que lo revise nadie.

### D3. Prometheus solo en devqa, solo como receptor

`prom/prometheus` v3.13.7 (línea LTS) en devqa, con `--web.enable-remote-write-receiver`, sin API de administración ni
endpoint de ciclo de vida, sin puertos publicados, retención de 30 días o 5 GB y un `prometheus.yml` que solo se raspa a
sí mismo. El contenedor corre sin capacidades de Linux, sin poder ganar privilegios, con el sistema de archivos de solo
lectura y un tope de 2 GB de memoria. Prod no recibe servicios nuevos.

**Por qué.** Es lo mínimo que necesita la fase 3, y el tope de tamaño protege el disco de devqa.

**Alternativa descartada:** *que Prometheus raspe a las oficinas (pull).* Obliga a abrir una entrada hacia la red de la
oficina; con push, las oficinas solo necesitan salida a internet.

### D4. La entrada es `metrics.grupoteckio.com`, con `basic_auth` y una sola ruta

`ansible/caddy/devqa/18-metrics.caddy` deja pasar solo `POST /api/v1/write`, con `basic_auth` (usuario `remote-write`, hash
bcrypt de costo 14 en el archivo, la clave en el gestor de contraseñas del responsable) y un cuerpo máximo de 16 MB. Todo
lo demás responde 404.

**Por qué.** Es el patrón de Caddy por aplicación que devqa ya usa; el hash no revela la clave y la mitad del trabajo de la
fase 3 es poder cambiar el remitente sin tocar el servidor.

**Alternativas descartadas:**
- *mTLS.* Distingue a cada remitente, pero exige una CA y repartir certificados a tres máquinas. Se reconsidera si crecen
  los remitentes.
- *Lista de IP de origen.* Ata el acceso a la IP de salida de las oficinas. Puede sumarse como segunda capa si esa IP es
  estable; no se adoptó como único control.

### D5. Prometheus comparte la red `web` hasta la fase 3

Prometheus está solo en `web` (Caddy y Grafana lo alcanzan ahí; no ve Loki ni Promtail) y no tiene autenticación propia:
cualquier contenedor de devqa en `web`, que son decenas, llega al puerto 9090.

**Por qué.** La red aislada para la entrada (`logging-edge`) hace falta también para el push de Loki de la fase 3, y
conectar Caddy a una red nueva es un cambio de otro stack. Se hace una vez, allí, y Prometheus sale de `web`.

**Alternativa descartada:** *la red aislada en esta fase.* Duplica un cambio de Caddy que la fase 3 repite.

### D6. Los data sources de Grafana se provisionan, y `loki` sin `uid`

En devqa, Grafana recibe `loki` (adoptando el data source hecho a mano) y `prometheus` (`uid` fijo `prometheus`), los dos
con `editable: false`.

**Por qué.** Probado con Grafana 13.0.2: si el archivo trae un `uid` distinto del vivo, Grafana no arranca
(`Failed to provision data sources: data source not found`); sin `uid`, adopta el existente por nombre, conserva su `uid`
y no cambia entre reinicios. Así no se rompen los dashboards ni el MCP.

**Consecuencia.** Quitar el archivo de provisioning deja los dos data sources de solo lectura; el procedimiento para
devolverlos a editables está en la guía.

### D7. Cada configuración se valida antes de reemplazar el archivo vivo

Loki, Promtail y Prometheus se validan con su propia imagen (`validate:` de `template`) antes de que el archivo nuevo
reemplace al vivo. El play termina en rojo si Grafana o Prometheus no responden después de reiniciarse.

**Por qué.** Con `force_handlers`, un handler reiniciaba el contenedor sobre una configuración que la validación posterior
acababa de rechazar. Una revisión con contexto fresco lo encontró; se probó con Ansible real y las imágenes fijadas: el
archivo bueno se escribe y el malo se rechaza sin tocar el vivo.

## Consecuencias y riesgos aceptados

- **Cuenta compartida.** Todos los remitentes usan una cuenta y no hay límite de intentos fallidos. Frenan el ataque el
  costo 14 del hash y una clave larga y aleatoria (la guía lo exige). Rotarla corta a todos los remitentes hasta que se
  actualicen. No hay revocación por remitente y las etiquetas se pueden falsificar: no se debe alertar sobre estos datos
  hasta que cada remitente tenga su identidad.
- **Hash en el repositorio.** Permite un ataque por fuerza bruta fuera de línea; mismo freno.
- **Volumen de series.** Un remitente con la clave puede enviar series sin límite de cardinalidad: el tope de 5 GB acota
  el disco y no hay alertas todavía.
- **Prometheus en `web` sin autenticación** hasta la fase 3 (D5).
- **Entrada pública nueva en devqa.** Prod no cambia: su compose renderizado es idéntico, byte a byte, al de #221.

## Revisión de seguridad

Revisión de contexto limpio del 2026-12-17 sobre #221 y #222 (los archivos del playbook, las plantillas, el archivo de
Caddy, `sites.yml`, el esquema y la guía; sin acceso a los servidores). Lo que depende del comportamiento de Caddy y de
Prometheus se probó después en local, con las imágenes fijadas.

**Hallazgos y qué se hizo con cada uno**

| # | Hallazgo | Gravedad | Resolución |
|---|---|---|---|
| 1 | Cada clave errónea cuesta un compare de bcrypt de costo 14 y nada limita las solicitudes: medido en local, 0,65 s de CPU por solicitud frente a 4 ms sin cabecera de autorización. Una ráfaga desde internet puede consumir CPU de devqa. | Media | **Riesgo aceptado hasta la fase 3.** Se agrega el access log para verla en Loki. La fase 3 conoce las IP de salida de las oficinas y cierra la entrada con `remote_ip`. |
| 2 | Una credencial filtrada puede agotar memoria o disco del host compartido: no había tope de memoria ni endurecimiento del contenedor, y `retention.size` no recorta el WAL. | Media | **Corregido en #222:** `cap_drop: [ALL]`, `no-new-privileges`, `read_only` y `mem_limit: 2g` (probado: `up{job="prometheus"}` vale 1 y no hay errores). El WAL sobre el tope y la falta de alerta de disco quedan documentados. |
| 3 | Prometheus estaba en `logging` sin necesitarlo, con alcance a Loki (sin autenticación) y a Promtail (root y `docker.sock`) desde un proceso que atiende internet. | Baja | **Corregido en #222:** solo `web`, con prueba. |
| 4 | Los contenedores de validación corren como root con la red por defecto. | Baja | Aceptado: imágenes fijadas, configuración del repositorio y comandos con `argv`, sin shell. |
| 5 | El sitio de la entrada no tenía access log. | Baja | **Corregido en #222:** `log` (Caddy redacta `Authorization`; verificado en el log: `REDACTED`). |
| 6 | El `path` de Caddy ignora mayúsculas y normaliza la ruta: ¿hay un rodeo? | Informativo | Probado en local con clave válida: `/API/V1/WRITE`, `/%61pi/v1/write`, `/api/v1/write/`, `/api/v1/write/../query` y `/api/v1/query` dan 404; `//api/v1/write` da 307 hacia la misma ruta, que sigue exigiendo clave. No hay rodeo. |
| 7 | Grafana conserva los valores por defecto de acceso anónimo y de `cookie_secure`, y `GF_USERS_VIEWERS_CAN_EDIT=true`; ninguna prueba los fija. | Baja | Fuera de alcance: no los cambia ni #221 ni #222 (vienen de la fase 1). |
| 8 | Las copias `~` de `backup: true` tienen modo 0644 y nadie las poda. | Baja | Aceptado: no contienen secretos (el compose solo referencia `${GRAFANA_ADMIN_PASSWORD}` y los data sources no llevan credenciales). Si un archivo gestionado llega a tener credenciales, se apaga `backup` en esa tarea. |

**Controles verificados**

- Caddy: método y ruta van en el mismo matcher (se exigen los dos); `basic_auth` precede a `reverse_proxy`; todo lo demás
  responde 404; cuerpo máximo de 16 MB; `Strict-Transport-Security`, `nosniff` y sin cabecera `Server`.
- Prometheus: sin puerto en el host, sin API de administración ni ciclo de vida, configuración montada de solo lectura, y
  solo se raspa a sí mismo.
- Loki publica solo en `127.0.0.1:3100`; Loki y Promtail están solo en `logging`.
- Grafana: ningún secreto en el compose y `${GRAFANA_ADMIN_PASSWORD:?}` falla cerrado; registro de usuarios apagado; data
  sources `editable: false` y sin credenciales.
- La guarda del `.env` comprueba existencia, dueño `root`, modo 0600 y variable no vacía; el programa de `awk` no imprime
  nada y ninguna tarea escribe el archivo. Hay una prueba por cada una de esas condiciones.
- Todos los comandos del playbook usan `argv` y los valores de `sites.yml` pasan por patrones del esquema: no hay camino a
  una inyección. La clave no entra en la salida del play.
- Digest exigido dos veces (esquema y `assert` del playbook). Las configuraciones se validan antes de reemplazar el archivo
  vivo.
- Prod no cambia: ni `ansible/caddy/prod` ni `hosts.prod` se tocan, y el compose renderizado para prod es idéntico al de #221.

**Riesgos residuales que se aceptan**

- La cuenta compartida (sin revocación ni identidad por remitente) y el costo de CPU del hallazgo 1, hasta la fase 3.
- Prometheus sin autenticación en la red `web`, que comparten decenas de contenedores de QA y demo. Un contenedor
  comprometido allí podría leer las métricas y los nombres de las máquinas de la oficina, inyectar o inundar datos y lanzar
  consultas pesadas; no obtiene credenciales. Lo cierra la red aislada de la fase 3.
- Un remitente configurado con `http://` filtraría la clave antes del redirect 308 de Caddy. La fase 3 configura solo
  `https://`.
- Ya existía en #221 y no lo introduce: Promtail corre como root con `docker.sock` (y está en fin de vida), Loki y
  Promtail 3.0.0 son antiguos, y quien esté en el grupo `docker` del host puede leer la clave de Grafana con `docker inspect`.
- No se revisaron vulnerabilidades conocidas de las imágenes fijadas.

Los riesgos los acepta el autor de este ADR; los aprobadores los confirman al aprobar #221 y #222.

## Verificación

- 693 pruebas en `tests/` (con las de cada decisión de arriba y las de la guarda del `.env`), `yamllint --strict`, `ansible-lint` y
  `ansible-playbook --syntax-check` limpios. Las pruebas de la guarda se verificaron por mutación: quitar cada condición las hace fallar.
- Prueba local de punta a punta con Prometheus y Caddy en las imágenes fijadas: sin clave `401`; clave errónea `401`;
  `POST` autenticado y vacío `400` (llegó al receptor); `GET` a la ruta de escritura, a `/api/v1/query` y a `/` `404`;
  cuerpo de 17 MB `413`; sin cabecera `Server`.
- Después de aplicar en devqa: los mismos `curl` contra `https://metrics.grupoteckio.com`, `up{job="prometheus"}` en
  Grafana y el data source `prometheus` junto a `loki` en el MCP.

## Reversión

Revertir `rfacil-platform#222` y ejecutar `logging.yml` y `site.yml --tags caddy-files` en devqa (retira
`18-metrics.caddy`); el contenedor `prometheus` se detiene a mano y el volumen `logging_prometheus_data` queda. Revertir
`rfacil-platform#221` devuelve el stack a su estado actual en los servidores (el playbook deja copias `~` de lo que
reemplaza). Los pasos para devolver los data sources a editables están en `docs/logging-stack.md`.

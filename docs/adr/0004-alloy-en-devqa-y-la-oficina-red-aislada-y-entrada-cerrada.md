# ADR-0004: Alloy en devqa y la oficina, red aislada de la entrada y entrada cerrada por IP

| Campo | Valor |
|---|---|
| Estado | Aceptado el 2026-12-21, tras verificar la fase 3 en devqa y en las tres máquinas de la oficina (ver «Resultado de la verificación»); sin alertas sobre la entrada ni sobre las máquinas hasta la fase 4 |
| Fecha | 2026-12-17 |
| Autor | `rodrigozalpich` |
| Ticket | sin ticket (seguimiento en `rfacil-platform#225`) |
| Norma | ENG-STD-001 §13.1 (un cambio R3 lleva ADR, plan de rollback y revisión de seguridad) |
| Implementación | `rfacil-platform#226` (red `logging-edge`), `#227` (contrato de Alloy en `sites.yml`), `#228` (`alloy.yml`), `#230` (las tres máquinas de la oficina) y `#232` (`remote_ip`) |
| Actualiza | ADR-0003, D5 (Prometheus en la red `web`) y el riesgo residual del hallazgo 1 |
| Actualizado por | ADR-0005 (alertar con la cuenta compartida) |

## Resumen

La fase 2 dejó en devqa un receptor `remote_write` (Prometheus) detrás de Caddy, sin ningún remitente, con Prometheus en la red
plana `web` y la entrada abierta a cualquier IP. Este ADR registra cómo la fase 3 lo cierra y lo usa: Prometheus pasa a una red
interna que solo comparten Caddy, Prometheus y Grafana; Grafana Alloy se instala como contenedor en devqa y en las tres máquinas de
CI de la oficina para enviar CPU, RAM y disco; y la entrada se limita a la IP de salida de la oficina. Es la fase 3 de 4 del plan de
observabilidad.

## Contexto

- El ADR-0003 aceptó dos riesgos hasta esta fase: Prometheus en `web` sin autenticación propia (D5) y una entrada que acepta
  intentos de cualquier IP, donde cada clave errónea cuesta unos 0,65 s de CPU de bcrypt (hallazgo 1).
- La fase 4 (la rutina del dashboard de CI) lee CPU, RAM y disco por host desde el data source `prometheus` de Grafana. Hoy no hay
  ningún remitente.
- `oficina-1`, `oficina-2` y `oficina-3` son máquinas Ubuntu 26.04 con Docker, que corren los runners de GitHub Actions
  (`ci_runners` en `sites.yml`). Con push, solo necesitan salida a internet (ADR-0003, D3).
- Promtail está en fin de vida (ADR-0003) y Alloy es su reemplazo.
- El ADR-0003 previó que Alloy también empujara logs. Este ADR cubre las métricas; el push de logs a Loki queda como un PR
  aparte y opcional, con su propia cuenta, y se decide después.

## Decisiones

### D1. Prometheus sale de `web` y pasa a una red interna, `logging-edge` (rfacil-platform#226)

`logging.yml` crea la red `logging-edge` (`internal: true`, nombre fijo en `sites.yml`, `logging.edge_network`) y solo Prometheus,
Grafana y Caddy se unen a ella en #226. En el PR 2, el contenedor de Alloy de devqa se une como cuarto miembro para enviar sin
pasar por Caddy (D3), y `alloy.yml` se detiene, como el play de Caddy, si la red no existe. Prometheus deja `web`. El compose de Caddy de devqa la une como red externa y el play de Caddy de
`site.yml` se detiene, antes de escribir o levantar ese compose, si la red no existe. Prod no cambia.

**Por qué.** Los contenedores de las apps (decenas de QA y demo) ya no llegan a Prometheus; la entrada pública sigue siendo solo Caddy.

**Consecuencia.** Aplicarlo recrea Prometheus y Grafana, y recrea Caddy: unos segundos sin HTTPS en todos los sitios de devqa. Entre
los dos pasos la entrada de métricas responde 502, y todavía no hay remitentes. El orden es `logging.yml` y después `site.yml --tags caddy`.

**Alternativas descartadas:**
- *Reglas de firewall sobre `DOCKER-USER`.* Quedan fuera del código y Docker las salta al publicar puertos.
- *Prometheus en `logging` con Loki y Promtail.* Acerca un proceso que atiende internet a Loki, que no tiene autenticación, y a
  Promtail, que corre como root con `docker.sock` (era el hallazgo 3 del ADR-0003).
- *Autenticación propia en Prometheus.* No la tiene y agregarla exige un proxy más.

### D2. Alloy como contenedor fijado por digest, no como paquete

Alloy (`grafana/alloy`, versión con al menos 7 días de publicada y digest fijo en `sites.yml`) corre como un proyecto de compose en
`/opt/alloy`, entregado por un playbook nuevo (`alloy.yml`) que apunta a devqa y a `ci_runners`. El contenedor corre con
`cap_drop: ALL`, `no-new-privileges`, sistema de archivos de solo lectura, tope de memoria, `/proc` y `/sys` en solo lectura y
`--disable-reporting`. No usa `pid: host` (los colectores elegidos leen `/proc` montado; el PR 2 comprueba que las cifras coinciden
con las del host), no monta `docker.sock` ni se une a `web`. Se prueba primero con un usuario sin privilegios: sin root no lee
los archivos `0600` de root del host (variables de entorno de los contenedores de CI, claves SSH, `/opt/alloy/secrets`). Solo si esa
prueba demuestra que no funciona, corre como root, con `/` montado en solo lectura para el colector de sistemas de archivos, y
eso se registra como riesgo aceptado (hallazgo 1). El puerto de depuración (`127.0.0.1:12345`) se publica por una red propia del
compose, que no es `logging-edge`: Docker no publica puertos de una red `internal`.

**Por qué.** Es el mismo agente que reemplaza a Promtail, se fija por digest como todas las imágenes del repositorio y no suma un
repositorio de paquetes de terceros a las máquinas de CI.

**Alternativas descartadas:**
- *Paquete `apt` de Grafana.* Repositorio externo en máquinas que corren CI, sin digest.
- *`node_exporter` y que Prometheus raspe a la oficina (pull).* Obliga a abrir una entrada hacia la red de la oficina (ADR-0003, D3).

### D3. Solo métricas del host, con etiquetas fijadas por la plantilla

La configuración de Alloy se valida con `alloy validate` antes de reemplazar el archivo vivo. Recoge CPU, memoria, sistemas de
archivos, discos, carga y reloj con una lista acotada de colectores, cada 60 s, con `job="node"` e `instance="<nombre del
inventario>"` (`devqa`, `oficina-1`, `oficina-2`, `oficina-3`) puestos por la plantilla y no por el nombre del contenedor. No se
recogen métricas de red: con un espacio de nombres de red propio serían las del contenedor y no las del host (hallazgo 3). devqa
envía directo a `http://prometheus:9090/api/v1/write` por `logging-edge`, sin Caddy y sin clave; la oficina envía por
`https://metrics.grupoteckio.com/api/v1/write` con la cuenta compartida `remote-write`, y el esquema solo acepta `https://` para ese destino.

**Por qué.** La lista acotada y el intervalo fijan la cardinalidad; el envío interno de devqa no sale a internet ni necesita su IP
en la lista de la entrada; `https` evita filtrar la clave antes de la redirección 308 de Caddy (riesgo residual del ADR-0003).

### D4. La clave llega desde un archivo del nodo de control, no del repositorio

La clave `remote-write` está en el gestor de contraseñas del responsable (ADR-0003, D4). Quien aplica la deja en un archivo del nodo de
control (`~/.config/rfacil/alloy/remote-write-password`, fuera de git, como `secrets_dir` de SQA); el playbook la comprueba, la copia a
`/opt/alloy/secrets/` (carpeta de root, `0755`) con modo 0400, dueño el uid de Alloy y `no_log`, y Alloy la lee con `password_file`, de modo que no queda en `docker inspect`. El repositorio solo guarda el hash bcrypt.

**Por qué.** No suma una superficie nueva ni deja un secreto cifrado en el historial de git; es el patrón que el repositorio ya usa
para el secreto de Entra de SQA.

**Alternativa descartada:** *SOPS con age.* El repositorio lo usa para los `.env` de las apps, que sí se versionan cifrados; aquí
la clave de rotación y quién la guarda son de una sola persona y cifrarla en git no aporta.

### D5. La entrada se cierra con `remote_ip`

Cuando las tres máquinas ya envían, el matcher `@write` de `18-metrics.caddy` suma `remote_ip` con la IP de salida de la oficina.
Cualquier otra IP recibe 404, como cualquier otra ruta, y no paga el costo de bcrypt. Se conservan el bloque `header` y su copia en `handle_errors`.

**Por qué.** Cierra el hallazgo 1 del ADR-0003 y es la segunda capa que D4 de aquel ADR dejó para cuando la IP se conociera.

**Consecuencia.** Si el proveedor de internet cambia la IP de salida, las tres máquinas reciben 404 y las muestras enviadas hasta que
se actualice se pierden: Alloy solo reintenta los 5xx y el 429 (`retry_on_http_429`, activo por defecto) y no reintenta ningún otro 4xx, así que el WAL no las guarda
(comprobado en la documentación de Alloy el 2026-12-21; la propuesta original suponía lo contrario). La guía documenta cómo cambiarla.
La IP se confirmó el 2026-12-21 con las tres máquinas y con el access log de Caddy.

### D6. Promtail no se retira en esta fase

Esta fase agrega Alloy y no toca Promtail en devqa ni en prod. Reproducir el filtro de `/health` y las etiquetas
(`proyecto`, `ambiente`, `container`, `service`) y retirar Promtail es un PR aparte, cuando las métricas estén estables.

**Por qué.** Un error al migrar los logs de prod pierde líneas sin aviso; las métricas de la oficina no dependen de eso.

## Consecuencias y riesgos aceptados

- **Cuenta compartida** (sin cambio respecto del ADR-0003): una cuenta para todos los remitentes, sin revocación por remitente.
  Un remitente con la clave puede escribir series con la etiqueta `instance` de otro: no se debe alertar sobre estos datos hasta que cada remitente tenga su identidad.
- **Lista de IP de un solo valor.** D5 ata la entrada a la IP de salida de la oficina, solo IPv4. Si cambia, se pierden muestras y no hay alerta que lo avise.
- **Alloy como root con `/` en solo lectura**, solo si la prueba con un usuario sin privilegios falla (D2, hallazgo 1).
- **Etiquetas falsificables y cardinalidad** por quien tenga la clave compartida (hallazgo 6).
- **Hueco de la alerta de ausencia (fase 4).** Esa alerta detecta caídas, no manipulación: con la cuenta compartida, un remitente
  podría tapar la ausencia de otro escribiendo series con su `instance`. Se acepta hasta que cada remitente tenga su propia cuenta.
- **Caddy recreado en devqa** al aplicar D1.
- Sin alertas sobre Prometheus ni sobre la entrada (sin cambio).

## Revisión de seguridad

Revisión de contexto limpio, solo razonamiento sobre el diseño: el revisor no tuvo herramientas de lectura y no leyó código. Los
hechos marcados "verificado" los comprobé después contra `rfacil-platform#226`; el resto queda "sin verificar" y se revisa con el
código en el PR de Alloy (2) y el de las oficinas (3).

| # | Hallazgo | Gravedad | Resolución |
|---|---|---|---|
| 1 | Alloy como root con `/` montado lee todo archivo `0600` de root del host: variables de entorno de los contenedores de CI (`config.v2.json`), claves SSH, `/opt/alloy/secrets`, y en devqa los `.env` de las apps. No lee los de otros usuarios ni `/proc/<pid>/environ`. | Alta | Se prueba primero sin privilegios (D2); si funciona, no hay root ni `/` completo. Si no, se acepta como riesgo explícito, con `/` en solo lectura. Se cierra en el PR 2. |
| 2 | Docker no publica puertos de una red `internal`; si Alloy se uniera a `web` para publicar el de depuración, quedaría abierto a todas las apps. | Media | Alloy nunca va en `web`; el puerto sale por una red propia del compose, solo a `127.0.0.1` (D2). |
| 3 | Con una red propia, las métricas de red son las del contenedor y no las del host, sin error. | Baja | No se recogen métricas de red (D3). |
| 4 | Tras #226, un contenedor de `web` pierde la ruta a Prometheus. Verificado: Prometheus solo está en `logging-edge` y sin API de administración ni ciclo de vida (solo `--web.enable-remote-write-receiver`); Loki sigue en `logging`, sin `web`, y publica en `127.0.0.1:3100`. Grafana y Caddy quedan como puente entre `web` y `logging-edge`; Grafana es el más expuesto (interfaz y proxy de data sources). Desde el PR 2 también está Alloy de devqa, que escribe en Prometheus sin clave: si corre como root (hallazgo 1), quien lo comprometa llega a Prometheus y a Grafana por esta red. `internal` no filtra por puerto entre los miembros. | Media | Aceptado: es la mejora de D1 respecto de ADR-0003 D5, y Caddy ya veía a Prometheus. |
| 5 | Unirse a la red recrea Caddy (corte de HTTPS en devqa); si la red no existe, el compose de Caddy falla. | Media | Verificado: el play de Caddy se detiene antes de escribir el compose y de levantarlo, con el mensaje de qué ejecutar antes, y Caddy sigue en marcha. Ventana acordada antes de aplicar; `--check --diff` antes. |
| 6 | Cuenta compartida: un remitente puede falsificar `instance` o `job`, pisar series de devqa e inflar la cardinalidad; el tope de 16 MB es por solicitud, no por serie. | Media | Aceptado hasta la fase 4 (sin alertas sobre estos datos). Verificado: Prometheus ya tiene `mem_limit: 2g`, `retention.size`, `retention.time` y `read_only`. Una cuenta por host queda como mejora si la cantidad de remitentes crece. |
| 7 | `password_file`: `docker inspect` muestra la ruta y no la clave; riesgos al copiar sin `no_log` o con modo por defecto y `chmod` después. | Baja | `no_log`, `mode: "0600"` en la misma tarea `copy`, directorio `0700` y procedimiento de rotación (D4). |
| 8 | `remote_ip` con una IP única: no está confirmada como salida de las tres máquinas, puede cambiar y un envío por IPv6 llegaría con otra IP; con `docker-proxy` en IPv6 Caddy puede ver la IP de la pasarela. Alloy recibiría 404 sin que Prometheus avise (es push). | Media | Antes del PR 4: el responsable de la red confirma la IP de cada máquina y que `metrics.grupoteckio.com` no tiene registro AAAA; se prueba desde la oficina y desde fuera; se usa `remote_ip` (el par directo), nunca `client_ip`. Alerta por ausencia de series por host: fase 4, con el límite que dicen los riesgos aceptados. |
| 9 | La imagen fijada por digest congela las CVE y corre como root si falla la prueba del hallazgo 1. | Baja | Se registran tag, digest y fecha en `sites.yml`, con revisión periódica; se mantiene `--disable-reporting`. |
| 10 | PR 5 (opcional): Loki con `auth_enabled: false` es un solo tenant; la cuenta puede escribir cualquier flujo y llenar el disco; los logs de CI pueden contener secretos. | Media (futura) | Fuera de este ADR. Si se hace: solo `POST /loki/api/v1/push`, cuenta propia, `limits_config` y `remote_ip`. |

No hallé nada en (solo razonamiento, sin leer código): publicar en `127.0.0.1` evita saltarse `ufw`; `cap_drop ALL`, `no-new-privileges`
y `read_only` son coherentes; basic auth, tope de 16 MB y 404 por defecto ya los aceptó ADR-0003; HTTP/3 no abre una salida a `remote_ip`.

## Verificación

- En `rfacil-platform#226`: `python tests/run_tests.py tests`, `yamllint --strict` y `ansible-playbook --syntax-check`; 10 mutaciones sobre una copia, todas atrapadas por la suite.
- Después de aplicar: `up{job="node"}` de devqa y de las tres máquinas en el data source `prometheus` (por el MCP de Grafana), CPU, RAM y disco por instancia, la entrada responde 404 a cualquier IP de origen que no sea la de la oficina, y un segundo `--check --diff` de `logging.yml`, `alloy.yml` y del play de Caddy no deja diferencias.

## Resultado de la verificación (2026-12-21)

Los cinco PR están fusionados y aplicados (`#226`, `#227`, `#228`, `#230`, `#232`).

- **Series.** `up{job="node"}` vale 1 para `devqa`, `oficina-1`, `oficina-2` y `oficina-3` en el data source `prometheus`, con `instance`
  igual al nombre del inventario. Tras aplicar `#232`, cada instancia tuvo 45 muestras en 45 minutos, sin huecos.
- **Cifras contra el host (D2).** En `devqa` y `oficina-1`, la cantidad de CPU (8 y 8), la memoria total (25199153152 y 16135049216
  bytes) y el tamaño del sistema de archivos raíz (414921494528 y 471413596160 bytes) que Alloy envía coinciden exactamente con
  `nproc`, `/proc/meminfo` y `df -B1 /` leídos en el host. No se compararon `oficina-2` ni `oficina-3`, y solo se miraron estos tres datos.
- **Entrada.** En el access log de Caddy (Loki), de 15:58Z a 16:47Z: 147 escrituras `204`, todas desde la IP de salida de la oficina.
  Un `POST` sin credenciales desde el VPS de devqa recibió `404` en 0,48 ms; desde la oficina, el mismo `POST` recibió `401`.
  `remote_ip` y `client_ip` coinciden en el log: no hay proxy delante.
- **Segundo `--check --diff`.** `site.yml --tags caddy-files` (devqa), `logging.yml` (prod) y `alloy.yml` (devqa y las tres máquinas):
  `changed=0`. `logging.yml` en devqa mostró solo dos líneas de comentario del compose (del `#227`, sin aplicar): se aplicó sin
  recrear contenedores y el check posterior dio `changed=0`.
- **Hallazgo 1.** Alloy corre como `473:473`, sin root y con `cap_drop: ALL`, y las series llegan: no se cumplió la condición de D2 para
  usar root. Sigue montando `/`, `/proc` y `/sys` en solo lectura. No se probó leer desde el contenedor un archivo `0600` de root.
- **Hallazgo 8.** La IP de salida se confirmó con `api.ipify.org` en las tres máquinas y con el access log de Caddy. `metrics.grupoteckio.com`
  no tiene registro AAAA (consulta del 2026-12-21: solo el `SOA` de la zona; el `A` da la IP del VPS). Se usa `remote_ip`, no `client_ip`.
- **Diferencias respecto de la propuesta.** (a) La clave en el host es `0400` del uid de Alloy y `/opt/alloy/secrets` es de root `0755`,
  no el `0600` y el `0700` del hallazgo 7: Alloy no corre como root y tiene que poder leerla. (b) Cada host lleva `hostname:` igual al
  nombre del inventario, para que `nodename` de `node_uname_info` sea el host y no el id del contenedor. (c) `alloy.yml` comprueba la
  forma de la clave en el nodo de control (una línea de 8 a 256 caracteres ASCII imprimibles) antes de escribir nada en el host.
- **Sigue abierto.** Sin alertas sobre la entrada ni sobre las series de la oficina (fase 4). El push de logs a Loki (PR 5) no se hizo.
  Promtail se mantiene (D6).

## Reversión

Cada PR se revierte solo. Para D1: revertir `rfacil-platform#226` y ejecutar `logging.yml` y después `site.yml --tags caddy` en devqa; la red se retira a mano con `docker network rm logging-edge`. Para Alloy: revertir el PR, ejecutar el playbook en cada host y detener el contenedor `alloy` a mano (el playbook no usa `--remove-orphans`); el volumen de Alloy queda. Para D5: revertir el PR y ejecutar `site.yml --tags caddy-files --limit devqa` (recarga, sin recrear Caddy).

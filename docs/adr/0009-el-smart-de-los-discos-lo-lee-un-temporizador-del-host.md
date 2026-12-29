# ADR-0009: El SMART de los discos de oficina lo lee un temporizador del host, no Alloy

| Campo | Valor |
|---|---|
| Estado | Aceptado el 2026-12-29, tras aplicar en las tres máquinas de la oficina (ver «Verificación») |
| Fecha | 2026-12-28 |
| Autor | `rodrigozalpich` |
| Ticket | PES-1147 |
| Norma | ENG-STD-001 §13.1 (un cambio R3 lleva ADR, plan de rollback y revisión de seguridad) |
| Implementación | `rfacil-platform#245` (Alloy lee una carpeta) y `rfacil-platform#247` (el servicio y el temporizador que la escriben) |

## Resumen

Las máquinas físicas de la oficina no informan la salud de sus discos. Leer el SMART exige `root` y acceso al dispositivo. Este ADR
registra que ese acceso lo tiene un servicio corto del host, encerrado, y que Alloy sigue sin privilegios: solo lee un archivo.

## Contexto

- Grafana Alloy corre sin privilegios (ADR-0004) y ya envía CPU, memoria y disco de cada máquina.
- El SMART no está en `/proc` ni en `/sys` en la forma que hace falta: hay que enviar órdenes al disco con `smartctl`.
- El collector `textfile` de Alloy lee métricas de archivos de una carpeta.

## Decisiones

### D1. Un temporizador de systemd ejecuta `smartctl` como `root` y escribe un archivo de métricas

**Por qué.** El privilegio dura lo que dura una lectura, cada 10 minutos, y no queda un proceso residente ni un puerto nuevo.

**Alternativas descartadas:**
- *Un exportador de SMART en un contenedor privilegiado.* Deja un proceso residente con acceso a todo el host y suma una imagen.
- *Dar los dispositivos y las capacidades a Alloy.* Alloy atiende un puerto y envía datos a la red: no conviene que además acceda a los discos.

### D2. Alloy solo lee la carpeta

La carpeta es de `root`, se monta en solo lectura en el contenedor y únicamente en las máquinas que la piden.

### D3. El servicio corre encerrado

Solo las capacidades `CAP_SYS_ADMIN` y `CAP_SYS_RAWIO`, solo los dispositivos de disco, sin red ni sockets, con el sistema de
archivos de solo lectura salvo la carpeta de métricas y con las llamadas al sistema filtradas.

**Por qué no el endurecimiento compartido del repositorio.** Quita los dispositivos y todas las capacidades: `smartctl` no podría leer.

## Consecuencias

- **Riesgo aceptado:** `CAP_SYS_ADMIN` y `CAP_SYS_RAWIO` permiten enviar cualquier orden a los discos, también las que escriben
  o borran; abrir el dispositivo en solo lectura no lo impide. Un proceso que tomara el control del servicio podría destruir datos.
  Se necesitan para leer el SMART. El límite real es la revisión del código que corre como `root`: el resto del encierro no
  protege contra una escritura directa al disco.
- El script que corre como `root` se entrega desde el repositorio, como el resto de los playbooks: según ENG-STD-001, cualquier
  cambio al script o a la unidad es R3 en `rfacil-platform` y pide dos aprobaciones y revisión de seguridad.
- Un disco en reposo no se lee, y uno que deja de aparecer pierde sus series. Si el servicio deja de correr o falla antes de
  escribir, Alloy sigue enviando la última lectura como si fuera actual. Las alertas, pendientes en `rfacil-platform#257`,
  deben contemplar los tres casos y vigilar la antigüedad de la lectura (`node_textfile_mtime_seconds`).

## Reversión

Revertir los cambios en `rfacil-platform`, volver a aplicar el playbook de Alloy y deshabilitar el temporizador en cada máquina.
La última lectura queda en la carpeta: si Alloy la sigue leyendo, hay que apartarla o se sigue enviando sin cambiar.
No hay datos que restaurar; las muestras ya enviadas vencen con la retención.

## Revisión de seguridad

Revisión de contexto limpio, de solo lectura: un hallazgo bloqueante, corregido (un disco que no se podía leer se informaba como
en reposo).

El encierro se probó en una máquina de la oficina, como unidad transitoria con las mismas restricciones, salvo la carpeta de
escritura: leyó un disco NVMe y uno SATA; otro SATA estaba en reposo y no se leyó. En la prueba `RestrictAddressFamilies` va
vacío, porque `systemd-run` no acepta el valor `none` que usa la unidad. El detalle queda en la descripción de
`rfacil-platform#247` (repositorio privado).

## Verificación

- El 2026-12-29 se aplicó en las tres máquinas de la oficina, una por vez. En cada una la primera lectura terminó sin fallos y un
  segundo `--check --diff` no muestra diferencias (`changed=0`). En devqa, que no activa el collector, el playbook de Alloy tampoco
  muestra diferencias.
- El 2026-12-29 se revisó con `systemctl show` la unidad cargada en una de las máquinas (las tres reciben la misma). Tiene solo las
  dos capacidades, `PrivateNetwork=yes`, `RestrictAddressFamilies` como lista de permitidos vacía (no admite ninguna familia) y los
  dos tipos de disco en lectura. Figura además `char-rtc` (el reloj) en lectura, que systemd agrega por `ProtectClock=yes`.
- El 2026-12-29, en Grafana, `smartmon_device_read_ok` valía 1 para cada disco leído de las tres máquinas.

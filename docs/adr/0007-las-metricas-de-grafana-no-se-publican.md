# ADR-0007: Las métricas de Grafana no se publican en internet

| Campo | Valor |
|---|---|
| Estado | Aceptado el 2026-12-28, tras aplicar el corte en devqa y prod (ver «Verificación») |
| Fecha | 2026-12-24 |
| Autor | `rodrigozalpich` |
| Ticket | PES-1146 |
| Norma | ENG-STD-001 §13.1 (un cambio R3 lleva ADR, plan de rollback y revisión de seguridad) |
| Implementación | `rfacil-platform#242` |

## Resumen

Grafana ofrece métricas de su propio proceso en rutas que, por defecto, no piden inicio de sesión. Este ADR registra que esas
rutas no se publican: el proxy inverso responde `404` antes de llegar a Grafana.

## Contexto

- El equipo usa Grafana a través de un proxy inverso.
- Nada en la plataforma necesita leer las métricas de Grafana desde internet.

## Decisiones

### D1. El proxy responde `404` a las rutas de métricas, en todos los entornos

El corte se hace en la entrada pública, para `/metrics` y sus subrutas (`/metrics/plugins/<id>`). Dentro de la red interna de
contenedores las métricas siguen disponibles.

**Por qué.** Cierra el acceso externo sin reiniciar Grafana y permite recogerlas por la red interna más adelante.

**Alternativas descartadas:**
- *Apagar las métricas en Grafana.* Impide recogerlas por la red interna.
- *Protegerlas con usuario y clave.* Agrega un secreto que hoy nadie usa.

### D2. Todo sitio que publique Grafana lleva el corte, y una prueba lo exige

**Por qué.** Un sitio nuevo o una edición no debe volver a publicarlas sin que se note.

## Consecuencias

- Quien necesite esas métricas las consulta desde la red interna.
- El endpoint de salud de Grafana sigue público, para poder comprobar desde fuera que responde.
- El corte vive en la configuración del proxy: si una versión de Grafana cambia esas rutas, hay que revisarlo.

## Reversión

Revertir el cambio en `rfacil-platform` y, desde `ansible/` en el nodo de control, ejecutar
`ansible-playbook playbooks/site.yml --tags caddy-files --limit <vps>` en cada VPS donde se haya aplicado (recarga Caddy sin
recrear el contenedor). No hay datos que restaurar.

## Revisión de seguridad

Revisión de contexto limpio, de solo lectura: seis hallazgos (uno alto, uno medio, cuatro bajos). El alto, el medio y uno de
los bajos se corrigieron en el mismo PR; los otros tres bajos quedaron sin cambio. El detalle queda en la descripción de
`rfacil-platform#242` (repositorio privado).

## Verificación

Las pruebas y el laboratorio local están en la descripción del mismo PR.

**Resultado (2026-12-28).** Aplicado en devqa y prod: `/metrics` y `/metrics/plugins/prometheus` responden `404` desde internet,
`/api/health` responde `200`, el inicio de sesión funciona y un segundo `--check --diff` no muestra diferencias (`changed=0`).

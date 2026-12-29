# ADR-0010: El CI obtiene las colecciones de Ansible del paquete de PyPI, no de Galaxy

| Campo | Valor |
|---|---|
| Estado | Aceptado el 2026-12-28, tras integrar `rfacil-platform#246` (ver «Verificación») |
| Fecha | 2026-12-28 |
| Autor | `rodrigozalpich` |
| Ticket | PES-1149 |
| Norma | ENG-STD-001 §13.1 (un cambio R3 lleva ADR, plan de rollback y revisión de seguridad) |
| Implementación | `rfacil-platform#246` |

## Resumen

El CI de la plataforma revisa los playbooks con `ansible-lint` y necesita tres colecciones que instalaba desde
`galaxy.ansible.com`. Este ADR registra que ahora salen del paquete `ansible` de PyPI, fijado en la versión que usa el nodo de
control.

## Contexto

- Desde el 26/12/2026 Galaxy está fuera de línea por un incidente de seguridad, sin fecha de vuelta (forum.ansible.com/t/47041).
- El check obligatorio de `main` incluye ese paso: ninguna PR podía quedar en verde.
- El paquete `ansible==14.4.0` incluye `community.docker` 5.3.0, `community.library_inventory_filtering_v1` 1.1.5 y
  `community.sops` 2.4.0, las tres versiones que el repositorio ya fijaba. Se publicó el 08/09/2026.
- El paquete trae además muchas colecciones que el repositorio no usa.

## Decisiones

### D1. Las colecciones salen de `ansible==14.4.0` de PyPI

**Por qué.** Son las versiones del nodo de control, PyPI no permite reemplazar un archivo publicado y cada archivo que el paquete
trae de las tres colecciones (salvo los manifiestos) coincide con el de su etiqueta en GitHub.

**Alternativas descartadas:**
- *Instalar desde las etiquetas de GitHub.* Una etiqueta se puede mover, así que habría que fijar commits, sumar una segunda
  lista de orígenes y construir desde el código. Es más liviano, pero el CI dejaría de usar el mismo paquete que tiene el nodo de control.
- *Esperar a Galaxy.* No hay fecha.
- *Usar un índice o réplica alternativa.* No hay forma de confirmar el origen de su contenido.
- *Guardar las colecciones en el repositorio.* Suma código de terceros que habría que mantener.

### D2. El lint lee solo las colecciones declaradas

Un paso copia a una carpeta las de `ansible/requirements.yml`, en sus versiones fijadas, y `ansible-lint` lee únicamente esa
carpeta. Si el paquete no trae una de esas colecciones, o la trae en otra versión, el paso falla y no copia nada.

**Por qué.** Con el paquete entero a la vista, un playbook podría usar una colección que el repositorio no declara y pasar.

### D3. El paquete se actualiza a mano, junto con el nodo de control

Dependabot no propone sus actualizaciones de versión; la exclusión no alcanza a las de seguridad. Una PR de seguridad de
Dependabot para `ansible` no se integra sola: se aplica en la misma PR que actualiza el nodo de control y los pines de
`ansible/requirements.yml`, y el paso de D2 falla mientras esos pines no coincidan con el paquete.

**Por qué.** El CI debe probar con las mismas versiones que ejecutan los playbooks.

## Consecuencias

- El CI descarga unos 51 MB más (unos 435 MB instalados).
- Una colección ya no se actualiza sola: sus correcciones llegan al actualizar el paquete, a mano, junto con
  `ansible/requirements.yml`.
- Una colección que no venga en el paquete necesitará otro origen; se decide entonces.

## Reversión

Revertir la PR de `rfacil-platform`. No hay nada que aplicar en servidores. Mientras Galaxy siga fuera de línea, revertir deja
otra vez los checks en rojo.

## Revisión de seguridad

Revisión de contexto limpio, de solo lectura. El cambio suma el paquete `ansible` de PyPI, fijado por versión, y quita la
descarga desde Galaxy. No cambian permisos, secretos ni hosts. Los hallazgos y su resolución quedan en la descripción de
`rfacil-platform#246` (repositorio privado).

## Verificación

El job `checks` de `rfacil-platform#246` quedó en verde sin contactar a Galaxy. Las pruebas están en la descripción de esa PR.

**Resultado (2026-12-28).** Después de integrar, el CI de `main` quedó en verde, y también los de `rfacil-platform#243` y `#245`
tras actualizarlas sobre `main`.

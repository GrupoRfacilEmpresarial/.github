# ADR-0011: Cada runner propio usa su carpeta de paquetes de NuGet

| Campo | Valor |
|---|---|
| Estado | Propuesto |
| Fecha | 2026-12-29 |
| Autor | `rodrigozalpich` |
| Ticket | PES-834 |
| Norma | ENG-STD-001 §13.1 (un cambio R3 lleva ADR, plan de rollback y revisión de seguridad) |
| Implementación | `rfacil-platform#249` |

## Resumen

Los runners de una misma máquina de CI restauraban .NET en una sola carpeta de paquetes de NuGet. Este ADR registra que ahora cada
runner usa la suya.

## Contexto

- El 28/12/2026 un restore falló porque desapareció un archivo temporal de la extracción de un paquete mientras otro runner de la
  misma máquina restauraba los mismos paquetes. El reintento pasó.
- NuGet coordina la extracción entre procesos con candados en la carpeta temporal (github.com/NuGet/Home/issues/7060). El fallo no
  se reprodujo y no se sabe por qué el candado no protegió.
- La guía de los runners ya registraba fallos de restauraciones simultáneas sobre esa carpeta después de repararla.

## Decisiones

### D1. Cada runner tiene su carpeta de paquetes

La configuración de los runners fija `NUGET_PACKAGES` con una carpeta distinta para cada uno.

**Por qué.** Sin escritura compartida no hay carrera, sea cual sea la causa de que el candado fallara. La carpeta persiste entre
jobs, así que cada runner descarga un paquete una sola vez.

**Alternativas descartadas:**
- *Una carpeta por job.* Descarga todos los paquetes en cada job. Los repositorios que ya lo hacen pueden seguir igual.
- *Fijarlo en el workflow reutilizable de .NET.* Solo cubre a los jobs que lo usan.
- *Dejar la carpeta compartida y relanzar el job.* Deja en rojo cambios correctos y depende de que alguien reconozca el fallo.

### D2. La limpieza de arranque revisa también esas carpetas

La tarea que al arrancar la máquina quita los paquetes cortados por un apagón recorre la carpeta anterior y la de cada runner.

**Por qué.** Un apagón con jobs en curso puede dejar un paquete incompleto en cualquiera de ellas, y NuGet lo da por instalado.

### D3. La caché de herramientas locales de `dotnet` no se aísla ni se vacía sola

Esa caché sigue compartida, guarda la ruta de cada herramienta y `dotnet` no reemplaza una entrada existente. Si se borran paquetes,
una herramienta local puede fallar hasta vaciarla. La guía de los runners trae el remedio.

**Por qué.** Solo ocurre si se borran paquetes.

**Alternativas descartadas:**
- *Dar a cada runner su propia carpeta de `dotnet`.* Mueve también las herramientas globales, y el workflow reutilizable de .NET
  las busca en su ubicación actual.
- *Vaciar la caché en cada arranque.* Añade otro borrado automático para un caso poco frecuente. Se puede sumar si ocurre.

## Consecuencias

- Cada runner guarda su propia copia de los paquetes, así que ocupan más disco; no se midió cuánto.
- La primera restauración de cada runner vuelve a descargar sus paquetes.
- Aplicar el cambio reinicia los runners: se hace sin jobs en curso.
- Los jobs que ya fijan su propia carpeta no cambian.
- La prueba de humo de los runners no comprueba la variable: un runner sin ella pasaría sin aviso. Queda pendiente.

## Reversión

Revertir la PR de `rfacil-platform` y volver a aplicar la configuración de los runners. Aplicarla no quita una variable que deja de
gestionar: hay que borrar `NUGET_PACKAGES` a mano en cada runner y reiniciarlo sin jobs. Las carpetas nuevas quedan en disco.

## Revisión de seguridad

Revisión de contexto limpio, de solo lectura. No cambian permisos, secretos ni hosts. La tarea de arranque puede escribir además en la
carpeta de paquetes de cada runner, con el mismo usuario que ya usaba. Los hallazgos y su resolución quedan en la descripción de
`rfacil-platform#249` (repositorio privado).

## Verificación

El job `checks` de `rfacil-platform#249` quedó en verde; las pruebas están en la descripción de esa PR. El cambio todavía no se
aplicó en las máquinas.

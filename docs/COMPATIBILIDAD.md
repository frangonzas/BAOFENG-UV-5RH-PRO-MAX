# Compatibilidad, limitaciones y recuperación

## Compatibilidad delimitada

El desarrollo se ha realizado sobre una única unidad Baofeng UV-5RH Pro Max con identificación original **5RHBK V0.11 BF**. La revisión de PCB exacta de esta unidad no está confirmada.

El proyecto comunitario de referencia documenta una plataforma BK4819 y AT32F421C8T7, y advierte que sus imágenes solo se han confirmado en la revisión 5RB10W HARDWARE V01. Una denominación comercial, una versión similar o una respuesta del bootloader no bastan para garantizar compatibilidad.

No se considera compatible ninguna variante FD6818B/NRF, AT1846S, otra revisión de PCB o firmware base distinto sin un análisis y validación específicos.

## Riesgos

La actualización de firmware experimental puede inutilizar el dispositivo, alterar su funcionamiento o invalidar garantías. No se ha obtenido un volcado completo de la flash original de esta unidad. El respaldo CHIRP conserva los datos accesibles de programación, pero no sustituye una copia íntegra del firmware ni garantiza la recuperación.

El desarrollo de DarkFran se ha limitado a paquetes de aplicación de una sola región. El bootloader y la región auxiliar quedan fuera de ese paquete. No se ofrece un procedimiento público de instalación ni una garantía de recuperación.

## Buenas prácticas

- Conservar una copia compatible y legítima de la versión anterior, respaldos CHIRP y datos accesibles del equipo.
- Verificar la revisión física y la integridad del archivo antes de cualquier intervención.
- No experimentar con imágenes incompatibles, regiones auxiliares o el bootloader.
- Comprobar el funcionamiento del equipo después de cualquier actualización y utilizarlo dentro de las condiciones de autorización y normativa aplicables.

## Estado de la documentación

La versión 1.9.1 tiene confirmación electrónica de instalación y lectura CHIRP. Las comprobaciones específicas de interfaz y radiofrecuencia siguen pendientes. No se publica 2.0 como una versión instalada o estable.

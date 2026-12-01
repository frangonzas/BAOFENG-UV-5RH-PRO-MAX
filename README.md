# DarkFran RF Firmware

**Firmware experimental para Baofeng UV-5RH Pro Max · Ingeniería inversa · Diagnóstico de radiofrecuencia**

![Versión](https://img.shields.io/badge/versi%C3%B3n-1.9.1-red)
![Plataforma](https://img.shields.io/badge/plataforma-BK4819-333333)
![Estado](https://img.shields.io/badge/estado-experimental-orange)

<p align="center">
  <img src="docs/imagenes/darkfran-arranque.png" alt="Logotipo DarkFran" width="320">
</p>

*Recurso gráfico real empleado en el arranque desde la versión 1.5, ampliado para su visualización. No es una fotografía de la pantalla ni una captura de 2.0.*

DarkFran es un proyecto independiente de investigación electrónica y modificación de firmware embebido. Su objetivo es ampliar las capacidades de monitorización RF y mejorar la interfaz del Baofeng UV-5RH Pro Max, reutilizando las funciones originales del dispositivo sin modificar intencionadamente los parámetros de transmisión.

## Estado del proyecto

**DarkFran 1.9.1 — RF Precision** es la última versión instalada con resultado de programación satisfactorio (1 de diciembre de 2026). Los 60 bloques fueron aceptados, la aplicación respondió por puerto serie y la lectura CHIRP posterior resultó idéntica a la de la versión 1.9. La validación visual y RF específica de 1.9.1 sigue pendiente de confirmación completa. La versión 1.9 fue confirmada funcionalmente por el propietario del equipo.

DarkFran 2.0 RC está compilada y probada en escritorio, pero no se ha confirmado su instalación. No forma parte de las prestaciones de 1.9.1.

## Funcionalidades

| Área | Característica |
| --- | --- |
| Interfaz | Tema rojo y negro, identificación personalizada y logotipo DarkFran de arranque prolongado. |
| Idioma | Traducción al español de numerosos mensajes y menús; se conservan algunos textos originales y abreviaturas por limitaciones de espacio. |
| Alimentación | Tensión de batería y porcentaje estimado. |
| Recepción | RSSI estimado en dBm, medidor S y retención del pico de señal. |
| Diagnóstico RF | Indicadores relativos de ruido y glitch del BK4819. |
| RF TOOLS | Pantalla de diagnóstico accesible con pulsación prolongada de A/B. |
| Procesamiento | Filtro EMA de punto fijo Q4, resolución de visualización de 0,5 dB en RF TOOLS y reinicio del filtro al cambiar el contexto de sintonía. |
| Integridad | Optimización de flash, pruebas de regresión, verificación SHA-256 y comprobación de configuración CHIRP. |

## Hardware y memoria

| Parámetro | Valor |
| --- | --- |
| Equipo ensayado | Baofeng UV-5RH Pro Max |
| Identificación original | 5RHBK V0.11 BF |
| Plataforma de referencia comunitaria | AT32F421C8T7 (ARM Cortex-M4 / Thumb-2), BK4819 |
| Pantalla | TFT 160 × 128 píxeles |
| Flash interna | 64 KiB: 4 KiB de bootloader y 60 KiB de aplicación |
| SRAM | 16 KiB |
| Aplicación 1.9.1 | 61.268 de 61.440 bytes |
| Flash de aplicación disponible | 172 bytes |
| Módulo añadido | 2.194 bytes |
| RAM reservada por el módulo | 16 bytes |
| Herramientas de desarrollo | C, Python, Clang y GNU Arm binutils |

La revisión exacta de PCB del equipo no está confirmada. La información del microcontrolador y la distribución de memoria procede de la plataforma documentada por la comunidad. No se garantiza compatibilidad con otras revisiones comerciales.

## RF TOOLS

Desde la pantalla principal, una pulsación prolongada de **A/B** abre la pantalla de diagnóstico. Otra pulsación prolongada permite salir; la acción corta de A/B se conserva. El módulo contempla la salida ante acciones de usuario, menú, bloqueo o PTT sin sustituir el procesamiento nativo de radio.

| Campo | Interpretación |
| --- | --- |
| RSSI F | Intensidad estimada, suavizada por el filtro EMA. |
| NIVEL | Medidor S derivado del RSSI, con referencia nominal S9 = −93 dBm. |
| PICO | Mayor muestra válida sin suavizar del contexto de recepción. |
| RUIDO/G | Indicadores internos relativos de ruido y glitch; no son medidas absolutas de potencia ni una tasa de error. |

Las lecturas se invalidan cuando no existe una muestra de recepción válida. La conversión de RSSI es aproximada (raw/2 − 160 dBm). **La resolución de 0,5 dB no equivale a una exactitud de 0,5 dB.** La tensión y el porcentaje de batería también son estimaciones, no medidas metrológicas calibradas.

## Documentación

- [Arquitectura e ingeniería inversa](docs/ARQUITECTURA.md)
- [Validación y resultados de pruebas](docs/VALIDACION.md)
- [Compatibilidad, limitaciones y recuperación](docs/COMPATIBILIDAD.md)
- [Historial de versiones](CHANGELOG.md)
- [Atribuciones y derechos](NOTICE.md)

## Seguridad y alcance

DarkFran no es firmware oficial de Baofeng. El proyecto es experimental y se limita a la unidad de referencia ensayada. Una modificación incompatible puede dejar el dispositivo inutilizable. Conserva respaldos y respeta la normativa de radiocomunicaciones aplicable.

Este repositorio documenta el desarrollo; no distribuye la imagen propietaria de fábrica, binarios completos derivados, volcados de calibración ni datos privados del equipo. No se incluye un instalador público. La licencia del código propio y los permisos de redistribución deberán determinarse antes de publicar esos materiales.

---

**Fran Gonzas — DarkFran**  
Ingeniería inversa · Sistemas embebidos · Electrónica · Radiofrecuencia

*Proyecto independiente, sin afiliación oficial con Baofeng.*

# Validación e integridad — DarkFran 1.9.1 RF Precision

## Estado de verificación

Fecha de instalación registrada: **1 de diciembre de 2026**.

| Comprobación | Resultado |
| --- | --- |
| Compilación del módulo | Correcta |
| Auditoría de tamaño de aplicación | 61.268 bytes; dentro de los 60 KiB |
| Paquete BF de una región | Verificado |
| Bloques de programación aceptados | 60 de 60 |
| Resultado del programador | Código de salida 0 |
| Comunicación serie posterior al reinicio | Correcta |
| Lectura CHIRP posterior | 33.664 bytes de datos brutos |
| Diferencias frente al respaldo 1.9 | 0 bytes |
| Funcionamiento visual y RF completo de 1.9.1 | Pendiente de confirmación específica |

La aceptación de los bloques y la respuesta serie no constituyen una lectura integral de la flash. CHIRP comprueba la configuración accesible, no el contenido completo del firmware ni toda la calibración del equipo.

## Pruebas automatizadas

| Prueba | Casos comprobados |
| --- | ---: |
| Transiciones EMA | 103.041 |
| Inicializaciones de filtro | 321 |
| Formatos de medio decibelio | 321 |
| Equivalencia de glifos frente a 1.9 | 256 |
| Equivalencia de conversión ADC | 256 |
| Equivalencia de pares de eventos | 65.536 |
| Equivalencia de teclado | 672 |
| Notificaciones A3/FF | 1.000 |

Se comprobaron además cambios de sintonía, retención de pico, invalidación de muestras, estados RX/TX/espera simulados y retorno al procesamiento nativo de eventos. La auditoría del módulo verificó 19 saltos directos a 16 destinos nativos, nueve llamadas indirectas locales y un salto de cola. Son resultados de análisis estático y pruebas con funciones simuladas en ordenador, no ensayos metrológicos de RF.

## Respuesta del filtro simulada

Una señal alternante de −84 y −76 dBm estimados (8 dB pico a pico) produjo una oscilación interna filtrada de 1,15625 dB pico a pico: reducción aproximada del 85,5 % en ese escenario. No se extrapola a todas las señales reales.

Ante un escalón de −80 a −60 dBm estimados:

| Muestra | RSSI interno estimado (dBm) |
| ---: | ---: |
| 0 | −80 |
| 1 | −75 |
| 2 | −71,25 |
| 4 | −66,3125 |
| 8 | −62 |
| 16 | −60,1875 |

Los valores internos poseen mayor resolución numérica que la pantalla y son resultados simulados.

## Identificadores de integridad

Los siguientes hashes se han contrastado con los archivos locales de la versión 1.9.1. No son enlaces de descarga.

| Archivo de referencia | SHA-256 |
| --- | --- |
| Paquete de fábrica comunitario 5RH_BK_Fangti_V0.11_231006.BF | `d46830b56cfba51100f7ad91b5ec9895dca5ccce13320565476e8a063bd1b4bc` |
| Aplicación base decodificada | `74a4a1d0a84e69cdc7a373f130275e7e8f1196a164712ef46db2b0182af00581` |
| Aplicación DarkFran 1.9.1 | `bc87d04159d070cba8adb27838b1f000fac916ce4aba9c7f4047159f35fcd6a8` |
| Paquete BF de aplicación 1.9.1 | `9ed5db277dab081c4df03e892a80e9b6df60b5f12a2888086cacb92173e8bd56` |

Los respaldos privados de configuración, logotipo y versiones previas se conservan localmente.

## Validación física pendiente

- Comprobar la visualización de RSSI y pico con decimales en RF TOOLS.
- Verificar estabilidad del filtro y cambio de contexto de frecuencia con una señal conocida.
- Confirmar permanencia de la página y salida mediante A/B.
- Caracterizar precisión por banda, tiempo de respuesta y margen real de pila.

## Versión posterior

DarkFran 2.0 RC superó las pruebas de escritorio y la verificación previa de programación. No se obtuvo confirmación de escritura. Se mantiene como desarrollo no instalado, separado de los resultados anteriores.

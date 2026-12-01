# Arquitectura técnica — DarkFran 1.9.1

## Estrategia

DarkFran se construye a partir de una imagen binaria específica de firmware 5RHBK V0.11. No es una reimplementación completa del firmware de fábrica. El desarrollo comprende desensamblado ARM Thumb-2, identificación de rutinas originales, análisis de estructuras de memoria, compilación de un módulo propio en C y auditoría de las modificaciones.

El módulo aprovecha las rutinas nativas de pantalla, teclado y recepción. Conserva el despacho original de eventos y no realiza escrituras en registros RF.

## Mapa de memoria de la plataforma de referencia

| Región | Intervalo | Uso |
| --- | --- | --- |
| Flash | 0x08000000–0x08000FFF | Bootloader, 4 KiB; no modificado. |
| Flash | 0x08001000–0x0800FFFF | Aplicación, 60 KiB. |
| Aplicación | Desde 0x08001000 | Prefijo original modificado, 59.072 bytes. |
| Extensión | Desde 0x0800F6C0 | Módulo DarkFran, 2.194 bytes y 2 de alineación. |
| SRAM | 0x20000000–0x20003FFF | Memoria de trabajo, 16 KiB. |
| Reserva del módulo | 0x20003DB8–0x20003DC7 | 8 bytes de filtro y 8 de diagnóstico. |

La pila inicial se desplaza a 0x20003DB8 para reservar los 16 bytes; la región de inicialización a cero original cubre esa reserva. No se ha medido el margen de pila real con instrumentación. La región auxiliar desde 0x1FFFE400 no se incluyó en los paquetes de aplicación utilizados.

## Procesamiento de recepción

```mermaid
flowchart TD
    A[Planificador nativo] --> B{Recepción válida}
    B -->|Sí| C[Lectura RSSI nativa]
    B -->|No| D[Invalidar filtro y marcar espera]
    C --> E[Filtro EMA Q4]
    C --> F[Retención de pico bruto]
    E --> G[RSSI y medidor S]
    F --> H[RF TOOLS]
    G --> H
    B -->|Sí| I[Indicadores relativos de ruido y glitch]
    I --> H
```

La función de RSSI original devuelve un valor de 9 bits. DarkFran acepta valores brutos entre 0 y 320 para su conversión estimada:

`RSSI (dBm) ≈ raw / 2 − 160`

El módulo comprueba el estado de recepción y los bits RX/TX del registro 0x30 antes de solicitar muestras. Los indicadores internos se obtienen del registro 0x65 (7 bits de ruido) y del 0x63 (8 bits de glitch). Son valores relativos, no magnitudes calibradas.

### Filtrado digital

Se utiliza una media móvil exponencial (EMA), con alfa = 1/4 y representación de punto fijo Q4. El acumulador interno almacena 16 unidades por paso bruto, más una unidad de codificación para distinguir el estado inválido. La primera muestra válida inicializa el filtro; las posteriores aplican una ponderación de 75 % al estado anterior y 25 % a la muestra actual, con redondeo entero. El pico se obtiene del valor bruto, independientemente del filtro.

El módulo observa el valor programado del sintetizador en RAM (0x20000020), sin modificarlo. Al cambiar este valor, invalida el filtro y reinicia el pico. También invalida el filtro ante determinados cambios de estado o acciones de usuario. En RF TOOLS puede conservarse el pico del mismo contexto durante una espera sin muestras. No se garantiza persistencia entre reinicios.

### Comportamiento de la interfaz

RF TOOLS es una superposición sobre la pantalla nativa, no un menú independiente del firmware original. Una pulsación prolongada de A/B activa o desactiva la pantalla. Las rutinas nativas de teclado y dibujo siguen ejecutándose. La versión 1.8.5 corrigió el cierre involuntario de la página causado por una notificación periódica 0xA3/0xFF; la notificación sigue llegando al procesamiento original.

La cabecera compacta alterna el medidor S y el pico retenido fuera de RF TOOLS. El porcentaje de batería se estima mediante una escala lineal aproximada entre 6,4 y 8,4 V; no representa una medición calibrada del estado de carga.

## Límites del diseño

- El módulo no sustituye el DSP del BK4819 ni mide el espectro simultáneamente.
- No se cambia intencionadamente la lógica nativa de transmisión, potencia, calibración o límites de banda.
- La resolución visual de medio decibelio no supone exactitud absoluta.
- El tiempo de respuesta del filtro se ha caracterizado en muestras; falta verificar la duración en segundos en hardware.
- La barra gráfica de 128 píxeles pertenece a 2.0 RC, no a la versión instalada 1.9.1.

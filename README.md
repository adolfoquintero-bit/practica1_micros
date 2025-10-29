# Cerradura digital con teclado 4x4 (ESP/Arduino)

Este proyecto implementa una cerradura digital sencilla usando un teclado matricial 4x4 y dos LEDs (verde y rojo) para indicar acceso concedido/denegado. El código está pensado para ejecutarse en una placa compatible con Arduino/ESP32 (ajustar pines según la placa).

## Descripción

El sistema espera que el usuario ingrese un código de 4 dígitos usando el teclado. Cuando se presiona la tecla `D`, el sistema compara el código ingresado con el código correcto (`"1234"`). Si coincide, se enciende el LED verde por 2 segundos; si no coincide, se enciende el LED rojo por 2 segundos.

El programa muestra mensajes por el puerto serie para depuración (inicio, tecla presionada, código parcial, resultado).

## Pines (en el código)

- Filas del teclado (salidas): 13, 12, 14, 27
- Columnas del teclado (entradas con PULL-UP): 26, 25, 33, 32
- LED verde (acceso concedido): 2
- LED rojo (acceso denegado): 4

Nota: Estos números de pines corresponden a un ejemplo con ESP32. Si usas otra placa (UNO, Nano, etc.), adapta los pines a los disponibles.

## Mapeo del teclado (4x4)

La matriz `teclas[4][4]` en el código corresponde a:

1  2  3  A
4  5  6  B
7  8  9  C
*  0  #  D

La tecla `D` se usa como tecla de confirmación para validar el código ingresado.

## Cómo funciona (resumen)

1. En `setup()` se configuran filas como salidas y se ponen en HIGH, columnas como entradas con pull-up y los LEDs como salidas.
2. En `loop()` se llama a `leerTeclado()` que hace scaneo fila por fila para detectar una tecla.
3. Si se presiona un dígito (0-9) y aún no se han ingresado 4 dígitos, se guarda en `codigoIngresado` y se incrementa `indice`.
4. Si se presiona `D` y hay 4 dígitos, se llama a `verificarCodigo()` y se enciende el LED correspondiente según el resultado.

## Consideraciones eléctricas y de conexión

- Conecta las filas del teclado a los pines definidos en `filas[]` y las columnas a los pines en `columnas[]`.
- Usa resistencias pull-up internas (el código usa `INPUT_PULLUP`) para las columnas; asegúrate de que el teclado cierre la columna a GND cuando se presiona una tecla.
- Conecta los LEDs con una resistencia serie adecuada (ej. 220 Ω) entre el pin y GND (o VCC dependiendo de la polaridad). En el ejemplo, los LEDs se activan con HIGH desde el pin.

## Cómo cargar el código

1. Abre el IDE de Arduino o la herramienta que uses para tu placa (PlatformIO, Arduino CLI, etc.).
2. Selecciona la placa y el puerto correctos.
3. Copia el código fuente en un nuevo sketch y compílalo.
4. Sube el sketch a la placa.

## Personalizaciones y mejora propuestas

- Cambiar el código correcto a almacenar en memoria protegida o en EEPROM en lugar de estar en texto plano.
- Añadir un botón de borrado para permitir corregir dígitos ingresados antes de presionar `D`.
- Implementar bloqueo temporal tras N intentos fallidos.
- Añadir retroalimentación sonora (buzzer) y/o pantalla LCD/OLED para mejor UX.

## Advertencias y buenas prácticas

- No uses este ejemplo para aplicaciones críticas de seguridad sin medidas adicionales (encriptación, control de acceso y registro de eventos).
- Asegúrate de respetar la polaridad de los LEDs y las resistencias para evitar dañar la placa o los componentes.

## 📊 Diagrama de Flujo Principal

```mermaid
flowchart TD
    A([Inicio]) --> B[Serial.begin 115200]
    B --> C[Inicializar Arrays:<br/>filas, columnas, teclas]
    C --> D[Configurar codigoCorrecto<br/>1234]
    D --> E[indice = 0]
    E --> F[Loop: Configurar filas<br/>como OUTPUT en HIGH]
    F --> G[Loop: Configurar columnas<br/>como INPUT_PULLUP]
    G --> H[pinMode LED_VERDE = OUTPUT<br/>digitalWrite LOW]
    H --> I[pinMode LED_ROJO = OUTPUT<br/>digitalWrite LOW]
    I --> J[Imprimir: Cerradura lista<br/>Ingrese código]
    J --> K{Loop infinito}
    K --> L[tecla = leerTeclado]
    L --> M{tecla != 0?}
    M -->|No| K
    M -->|Sí| N[Imprimir: Tecla presionada]
    N --> O{tecla >= '0' AND<br/>tecla <= '9' AND<br/>indice < 4?}
    O -->|Sí| P[codigoIngresado indice = tecla]
    P --> Q[indice++]
    Q --> R[Imprimir código parcial]
    R --> S[delay 250ms]
    S --> K
    O -->|No| T{tecla == 'D'?}
    T -->|No| S
    T -->|Sí| U{indice == 4?}
    U -->|No| V[Imprimir: Código incompleto]
    V --> W[Reiniciar: indice = 0<br/>memset codigoIngresado]
    W --> X[delay 500ms]
    X --> Y[Imprimir: Ingrese nuevo código]
    Y --> S
    U -->|Sí| Z[verificarCodigo]
    Z --> AA{código<br/>correcto?}
    AA -->|Sí| AB[Imprimir: Acceso concedido]
    AB --> AC[digitalWrite LED_VERDE HIGH]
    AC --> AD[delay 2000ms]
    AD --> AE[digitalWrite LED_VERDE LOW]
    AE --> W
    AA -->|No| AF[Imprimir: Acceso denegado]
    AF --> AG[digitalWrite LED_ROJO HIGH]
    AG --> AH[delay 2000ms]
    AH --> AI[digitalWrite LED_ROJO LOW]
    AI --> W
    
    style AA fill:#ffffcc
    style AB fill:#ccffcc
    style AF fill:#ffcccc
    style AC fill:#90EE90
    style AG fill:#FFB6C6
```

---



## Archivos relacionados

- `Práctica_1__Configuración_de_GPIOs_digitales.pdf` — material de la práctica (si aplica).
- `DIAGRAMA_CERRADURA.md` — diagramas de flujo detallados del sistema

---

*Proyecto desarrollado para la práctica de configuración de GPIOs digitales - Microcontroladores 1*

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

## 📝 Respuestas al Taller - Práctica 1

### 1. Explique detalladamente el proceso de escaneo de un teclado matricial 4x4. Describa cada paso que debe realizar el microcontrolador.

El escaneo de un teclado matricial 4×4 es un proceso sistemático que permite detectar qué tecla ha sido presionada utilizando únicamente 8 pines (4 para filas + 4 para columnas) en lugar de 16 pines individuales. A continuación se describe el proceso completo:

#### **Configuración inicial del hardware:**

**Estructura física del teclado:**
- El teclado matricial 4×4 consta de 16 interruptores organizados en una matriz de 4 filas y 4 columnas
- Cada tecla actúa como un interruptor que conecta una fila específica con una columna específica cuando se presiona
- No hay conexión eléctrica entre filas y columnas cuando ninguna tecla está presionada

**Configuración de pines en el microcontrolador:**
```cpp
// Pines de filas configurados como OUTPUT
int filas[4] = {13, 12, 14, 27};
for (int i = 0; i < 4; i++) {
    pinMode(filas[i], OUTPUT);
    digitalWrite(filas[i], HIGH);  // Todas las filas inicialmente en HIGH
}

// Pines de columnas configurados como INPUT_PULLUP
int columnas[4] = {26, 25, 33, 32};
for (int j = 0; j < 4; j++) {
    pinMode(columnas[j], INPUT_PULLUP);  // Pull-up interno activo
}
```

#### **Proceso de escaneo paso a paso:**

**PASO 1: Estado inicial de reposo**
- Todas las filas están en estado HIGH (3.3V)
- Todas las columnas están en estado HIGH debido a las resistencias pull-up internas
- No hay diferencia de potencial entre filas y columnas
- El sistema espera en un bucle infinito llamando a `leerTeclado()`

**PASO 2: Activación secuencial de filas (Escaneo fila por fila)**

El microcontrolador ejecuta un bucle que recorre cada fila:

```cpp
for (int f = 0; f < 4; f++) {
    digitalWrite(filas[f], LOW);  // Activar fila actual (poner en GND)
    // ... verificar columnas ...
    digitalWrite(filas[f], HIGH); // Desactivar fila antes de continuar
}
```

**Detalle de cada iteración:**

**Iteración 0 - Escanear Fila 0:**
1. El microcontrolador pone `filas[0]` (GPIO 13) en LOW (0V/GND)
2. Las otras filas permanecen en HIGH (filas 1, 2, 3)
3. Ahora existe una diferencia de potencial entre la fila 0 (LOW) y las columnas (HIGH por pull-up)

**PASO 3: Verificación de columnas**

Para cada fila activa (LOW), el microcontrolador lee el estado de todas las columnas:

```cpp
for (int c = 0; c < 4; c++) {
    if (digitalRead(columnas[c]) == LOW) {
        // ¡Tecla detectada en posición [f][c]!
    }
}
```

**¿Qué ocurre en este paso?**

- **Si ninguna tecla está presionada:** 
  - Las columnas permanecen en HIGH debido a las resistencias pull-up
  - No hay conexión entre la fila activa (LOW) y ninguna columna
  - `digitalRead(columnas[c])` retorna HIGH para todas las columnas

- **Si una tecla está presionada:**
  - La tecla presionada cierra el circuito entre su fila y su columna
  - Si la tecla presionada pertenece a la fila activa (LOW), conecta esa fila con su columna
  - La columna correspondiente baja de HIGH a LOW (se conecta a GND a través de la fila)
  - `digitalRead(columnas[c])` retorna LOW para esa columna específica
  - Se identifica la intersección [fila][columna]

**Ejemplo práctico:**
```
Usuario presiona la tecla '5' (ubicada en fila 1, columna 1)

Estado del sistema:
- Cuando f=0: filas[0]=LOW, columnas todas HIGH → No se detecta (tecla no está en fila 0)
- Cuando f=1: filas[1]=LOW, columnas[1]=LOW → ¡TECLA DETECTADA!
  * digitalRead(columnas[1]) retorna LOW
  * Se identifica teclas[1][1] = '5'
```

**PASO 4: Detección y anti-rebote**

Cuando se detecta una tecla presionada:

```cpp
if (digitalRead(columnas[c]) == LOW) {
    // Esperar a que se suelte la tecla (anti-rebote)
    while (digitalRead(columnas[c]) == LOW);
    
    // Desactivar fila actual
    digitalWrite(filas[f], HIGH);
    
    // Retornar el carácter correspondiente
    return teclas[f][c];
}
```

**Función del bucle `while`:**
- Los pulsadores mecánicos generan múltiples señales eléctricas al presionar/soltar (efecto rebote)
- El bucle `while` mantiene al sistema esperando hasta que `digitalRead(columnas[c])` vuelva a HIGH
- Esto asegura que el usuario haya soltado completamente la tecla
- Previene múltiples lecturas de una única pulsación

**PASO 5: Restauración y retorno**

```cpp
digitalWrite(filas[f], HIGH);  // Volver fila a HIGH
return teclas[f][c];           // Retornar carácter de la matriz
```

- La fila se desactiva (vuelve a HIGH) para evitar interferencias
- Se retorna el carácter correspondiente a la posición [fila][columna] desde la matriz:

```cpp
char teclas[4][4] = {
  {'1', '2', '3', 'A'},  // Fila 0
  {'4', '5', '6', 'B'},  // Fila 1
  {'7', '8', '9', 'C'},  // Fila 2
  {'*', '0', '#', 'D'}   // Fila 3
};
```

**PASO 6: Caso sin detección**

Si se escanean todas las filas y ninguna columna lee LOW:

```cpp
return 0;  // Retornar 0 indica que no hay tecla presionada
```

#### **Diagrama de flujo del proceso:**

```
INICIO
  ↓
[Configurar filas como OUTPUT en HIGH]
  ↓
[Configurar columnas como INPUT_PULLUP]
  ↓
[Bucle: f = 0 hasta 3]
  ↓
[Activar fila f → digitalWrite(LOW)]
  ↓
[Bucle: c = 0 hasta 3]
  ↓
[Leer estado de columna c]
  ↓
¿columna[c] == LOW?
  ├─NO→ [Siguiente columna]
  │
  └─SÍ→ [Tecla detectada en [f][c]]
         ↓
        [Esperar soltar tecla: while LOW]
         ↓
        [Desactivar fila f]
         ↓
        [Retornar teclas[f][c]]
         ↓
        FIN

Si completa todos los bucles sin detección:
  ↓
[Retornar 0]
  ↓
FIN
```

#### **Ventajas de este método de escaneo:**

1. **Eficiencia de pines:** 8 pines controlan 16 teclas (ahorro del 50%)
2. **Escalabilidad:** Fácil expansión a matrices 5×4, 4×5, etc.
3. **Bajo consumo:** Solo una fila activa a la vez
4. **Detección confiable:** El método de escaneo elimina falsas lecturas
5. **Anti-rebote integrado:** El bucle `while` proporciona estabilidad

#### **Limitaciones y consideraciones:**

- **Tiempo de escaneo:** Si el usuario presiona muy rápido, podría perderse una pulsación entre ciclos
- **Pulsaciones simultáneas:** El método básico no maneja múltiples teclas presionadas al mismo tiempo (problema de ghosting)
- **Velocidad del bucle:** El delay de 250ms en el código principal limita la velocidad de respuesta

#### **Análisis de tiempos en el código del proyecto:**

```cpp
void loop() {
    char tecla = leerTeclado();  // ~1-2 ms para escanear completo
    
    if (tecla != 0) {
        // Procesar tecla...
        delay(250);  // Pausa adicional de anti-rebote
    }
}
```

**Tiempo total por ciclo:**
- Escaneo de 4 filas × 4 columnas: ~1-2 ms
- Detección y espera de soltar: variable (depende del usuario)
- Delay adicional: 250 ms
- **Frecuencia de escaneo:** ~4 Hz (4 veces por segundo)

Este proceso garantiza una lectura confiable y eficiente del teclado matricial con recursos mínimos del microcontrolador.

---

### 2. ¿Cuál es la función de la configuración INPUT_PULLUP en los pines del teclado? ¿Por qué es recomendable su uso en las columnas?

#### **Concepto fundamental: Estados lógicos en pines digitales**

Un pin digital de un microcontrolador puede estar en tres estados:
- **HIGH (1 lógico):** Voltaje cercano a VCC (3.3V en ESP32)
- **LOW (0 lógico):** Voltaje cercano a GND (0V)
- **FLOATING (flotante):** Estado indeterminado sin conexión definida

#### **¿Qué es INPUT_PULLUP?**

`INPUT_PULLUP` es una configuración de pin que:
1. Configura el pin como **entrada** (INPUT) para leer señales externas
2. Activa una **resistencia pull-up interna** conectada entre el pin y VCC

**Representación del circuito interno:**

```
VCC (3.3V)
    |
    [R = 20-50 kΩ]  ← Resistencia pull-up interna
    |
    Pin (GPIO) ────┐ Hacia el exterior
                   │
                  [ ] ← Interruptor (tecla del teclado)
                   │
                  GND
```

**Código en el proyecto:**
```cpp
pinMode(columnas[j], INPUT_PULLUP);
```

Esta línea realiza dos acciones simultáneas:
1. Configura el pin como entrada (puede leer HIGH/LOW)
2. Conecta internamente una resistencia de ~20-50 kΩ entre el pin y VCC

#### **Función de la resistencia pull-up**

**Estado por defecto (sin tecla presionada):**
```
VCC (3.3V)
    |
    [20 kΩ] ← Pull-up
    |
    Pin ───┐  (no conectado a nada)
           │
          [ ] ← Interruptor abierto
           │
          GND

Resultado: Pin lee HIGH (3.3V) a través de la resistencia
```

**Estado activo (tecla presionada):**
```
VCC (3.3V)
    |
    [20 kΩ] ← Pull-up
    |
    Pin ───┐  (conectado a fila activa en LOW)
           │
          [X] ← Interruptor cerrado
           │
   Fila (0V/GND)

Resultado: Pin lee LOW (0V) porque se conecta directamente a GND
La resistencia limita la corriente: I = 3.3V / 20kΩ = 0.165 mA
```

#### **¿Por qué es recomendable su uso en las columnas?**

**1. Evita el estado flotante (floating)**

**Problema sin pull-up:**
```cpp
pinMode(columnas[j], INPUT);  // SIN pull-up
```

Sin resistencia pull-up, cuando ninguna tecla está presionada:
- El pin no está conectado a nada (circuito abierto)
- El pin actúa como **antena** que captura ruido electromagnético del entorno
- Lecturas aleatorias e impredecibles:
  ```
  digitalRead(columnas[0]) → HIGH
  digitalRead(columnas[0]) → LOW   (¡sin razón!)
  digitalRead(columnas[0]) → HIGH
  digitalRead(columnas[0]) → LOW   (ruido eléctrico)
  ```

**Solución con pull-up:**
```cpp
pinMode(columnas[j], INPUT_PULLUP);
```

- El pin siempre está conectado a VCC a través de la resistencia
- Lectura estable y predecible:
  ```
  digitalRead(columnas[0]) → HIGH (siempre, sin tecla presionada)
  ```

**2. Define un estado lógico predecible**

En el contexto del teclado matricial:

| Condición | Sin pull-up (INPUT) | Con pull-up (INPUT_PULLUP) |
|-----------|---------------------|---------------------------|
| **Ninguna tecla presionada** | Estado indeterminado (FLOATING) | HIGH (3.3V) estable |
| **Tecla presionada (fila activa en LOW)** | Puede leer LOW o HIGH aleatorio | LOW (0V) confiable |
| **Ruido electromagnético** | Afecta severamente la lectura | Mínimo efecto (resistencia actúa como filtro) |
| **Consumo de corriente** | Corrientes parásitas impredecibles | Muy bajo (~0.165 mA cuando presionada) |

**3. Simplifica el circuito externo**

**Sin pull-up interno (necesitas componente externo):**
```
         3.3V
          |
    [10 kΩ] ← Resistencia EXTERNA necesaria
          |
   Columna ──────┐
                 │
    ESP32 ─── Pin INPUT
                 │
                [ ] ← Tecla
                 │
   Fila ─────────┘
                 │
                GND

Desventajas:
- Requiere 4 resistencias externas (una por columna)
- Más componentes = más costo
- Más espacio en PCB
- Más cables y complejidad
```

**Con pull-up interno (INPUT_PULLUP):**
```
   ESP32 interno:
         VCC
          |
    [20 kΩ] ← Resistencia INTERNA (gratis!)
          |
    Pin INPUT_PULLUP ───┐
                        │
              Columna ──┘
                        │
                       [ ] ← Tecla
                        │
              Fila ─────┘
                        │
                       GND

Ventajas:
- Sin componentes externos
- Menor costo
- Circuito más simple
- Menos errores de cableado
```

**4. Protección de corriente**

La resistencia pull-up limita la corriente cuando se presiona una tecla:

```
Cuando se presiona tecla (conexión VCC → GND):

Sin resistencia pull-up → Cortocircuito directo:
   I = V / R = 3.3V / 0Ω = ∞ A  (¡DAÑA EL MICROCONTROLADOR!)

Con resistencia pull-up (20 kΩ):
   I = V / R = 3.3V / 20000Ω = 0.165 mA  (seguro)
```

**5. Compatibilidad con la lógica de escaneo**

El algoritmo de detección requiere que las columnas estén en HIGH por defecto:

```cpp
// Lógica del escaneo:
digitalWrite(filas[f], LOW);       // Fila activa en LOW (0V)

if (digitalRead(columnas[c]) == LOW) {  // ¿Columna conectada a fila activa?
    // Tecla presionada detectada
}
```

**Análisis lógico:**
- **Reposo:** Columnas en HIGH (pull-up) ≠ Fila activa en LOW → No detección ✓
- **Tecla presionada:** Columna baja a LOW (conectada a fila) == Fila activa LOW → Detección ✓

Sin pull-up, las columnas no tendrían un estado HIGH definido en reposo, causando falsas detecciones.

#### **Comparación técnica: INPUT vs INPUT_PULLUP en este proyecto**

```cpp
// Configuración INCORRECTA (sin pull-up):
pinMode(columnas[0], INPUT);

Resultado:
- Columna flotante → lecturas aleatorias
- Múltiples falsas detecciones
- Comportamiento errático del teclado
- Sistema inutilizable

// Configuración CORRECTA (con pull-up):
pinMode(columnas[0], INPUT_PULLUP);

Resultado:
- Columna en HIGH estable cuando no hay tecla presionada
- Columna baja a LOW solo cuando se presiona tecla de fila activa
- Detección confiable y predecible
- Sistema funcional
```

#### **Valores típicos de resistencias pull-up**

| Tipo | Valor típico | Uso |
|------|-------------|-----|
| **Pull-up interno (ESP32)** | 20-50 kΩ | General (INPUT_PULLUP) |
| **Pull-up externo débil** | 10-47 kΩ | Botones, teclados |
| **Pull-up externo fuerte** | 1-4.7 kΩ | Buses de comunicación (I2C) |

**En este proyecto:** 
- Resistencias internas (~20-50 kΩ) son **ideales** para el teclado matricial
- No se necesitan resistencias externas
- Consumo de corriente mínimo

#### **Conclusión**

El uso de `INPUT_PULLUP` en las columnas del teclado es **esencial** porque:

1. ✅ Elimina estados flotantes (floating) que causan lecturas aleatorias
2. ✅ Define un estado lógico HIGH predecible cuando no hay tecla presionada
3. ✅ Permite detectar confiablemente el estado LOW cuando se presiona una tecla
4. ✅ Simplifica el circuito (sin resistencias externas)
5. ✅ Protege el microcontrolador limitando corriente
6. ✅ Reduce costo y complejidad del hardware
7. ✅ Mejora la inmunidad al ruido electromagnético

**Sin pull-up, el sistema de teclado matricial sería completamente inestable e inutilizable.**

---

### 3. Mencione al menos tres mejoras de seguridad que podrías implementar en el sistema de cerradura digital para hacerlo más robusto frente a intentos de acceso no autorizado.

A continuación se presentan tres mejoras de seguridad fundamentales, con implementación detallada y código funcional:

---

#### **MEJORA 1: Sistema de bloqueo temporal con intentos fallidos progresivos**

**Problema de seguridad:**
El código actual permite intentos ilimitados, facilitando ataques de fuerza bruta. Un atacante podría probar las 10,000 combinaciones posibles (0000-9999) sin penalización.

**Solución: Bloqueo temporal escalonado**

Implementar un sistema que:
- Cuenta intentos fallidos consecutivos
- Bloquea el sistema tras N intentos (ej: 3)
- Incrementa el tiempo de bloqueo exponencialmente con cada bloqueo

**Implementación completa:**

```cpp
// ===== VARIABLES GLOBALES DE SEGURIDAD =====
int intentosFallidos = 0;
const int MAX_INTENTOS = 3;
bool sistemaBloqueado = false;
unsigned long tiempoBloqueo = 0;

// Bloqueo progresivo: 30s, 60s, 120s, 240s...
int numeroBloqueos = 0;
unsigned long calcularDuracionBloqueo() {
    return 30000 * pow(2, numeroBloqueos);  // Exponencial
}

// ===== FUNCIÓN: VERIFICAR ESTADO DE BLOQUEO =====
bool verificarBloqueo() {
    if (!sistemaBloqueado) {
        return false;  // Sistema operativo
    }
    
    unsigned long tiempoTranscurrido = millis() - tiempoBloqueo;
    unsigned long duracion = calcularDuracionBloqueo();
    
    if (tiempoTranscurrido < duracion) {
        // Sistema aún bloqueado
        digitalWrite(LED_ROJO, (millis() / 500) % 2);  // Parpadeo
        
        // Mensaje cada 5 segundos
        static unsigned long ultimoMensaje = 0;
        if (millis() - ultimoMensaje > 5000) {
            int segundosRestantes = (duracion - tiempoTranscurrido) / 1000;
            Serial.print("⚠ BLOQUEADO - Tiempo restante: ");
            Serial.print(segundosRestantes);
            Serial.println("s");
            ultimoMensaje = millis();
        }
        return true;  // Mantener bloqueo
    } else {
        // Desbloquear
        sistemaBloqueado = false;
        intentosFallidos = 0;
        digitalWrite(LED_ROJO, LOW);
        Serial.println("\n✓ Sistema desbloqueado");
        Serial.println("Ingrese código:");
        return false;
    }
}

// ===== MODIFICACIÓN EN LOOP() =====
void loop() {
    // Verificar bloqueo al inicio del loop
    if (verificarBloqueo()) {
        return;  // No procesar teclas si está bloqueado
    }
    
    char tecla = leerTeclado();
    
    if (tecla == 'D' && indice == 4) {
        if (verificarCodigo()) {
            // ===== ACCESO CONCEDIDO =====
            Serial.println("✓ ACCESO CONCEDIDO");
            intentosFallidos = 0;      // Resetear fallos
            numeroBloqueos = 0;        // Resetear historial
            
            digitalWrite(LED_VERDE, HIGH);
            delay(2000);
            digitalWrite(LED_VERDE, LOW);
        } else {
            // ===== ACCESO DENEGADO =====
            intentosFallidos++;
            Serial.print("✗ DENEGADO - Intento ");
            Serial.print(intentosFallidos);
            Serial.print("/");
            Serial.println(MAX_INTENTOS);
            
            if (intentosFallidos >= MAX_INTENTOS) {
                // ===== ACTIVAR BLOQUEO =====
                sistemaBloqueado = true;
                tiempoBloqueo = millis();
                numeroBloqueos++;
                
                int duracionSeg = calcularDuracionBloqueo() / 1000;
                Serial.print("\n⛔ SISTEMA BLOQUEADO POR ");
                Serial.print(duracionSeg);
                Serial.println(" SEGUNDOS");
                
                // Alarma visual
                for (int i = 0; i < 20; i++) {
                    digitalWrite(LED_ROJO, HIGH);
                    digitalWrite(LED_VERDE, HIGH);
                    delay(50);
                    digitalWrite(LED_ROJO, LOW);
                    digitalWrite(LED_VERDE, LOW);
                    delay(50);
                }
                digitalWrite(LED_ROJO, HIGH);  // Dejar rojo fijo
            } else {
                // Mostrar intentos restantes
                digitalWrite(LED_ROJO, HIGH);
                delay(2000);
                digitalWrite(LED_ROJO, LOW);
                Serial.print("Intentos restantes: ");
                Serial.println(MAX_INTENTOS - intentosFallidos);
            }
        }
        
        // Limpiar entrada
        indice = 0;
        memset(codigoIngresado, 0, sizeof(codigoIngresado));
    }
}
```

**Características de seguridad:**
- ✅ Bloqueo tras 3 intentos fallidos
- ✅ Tiempo de bloqueo exponencial (30s → 60s → 120s → 240s...)
- ✅ Alarma visual al bloquear (parpadeo rápido)
- ✅ LED rojo parpadeante durante bloqueo
- ✅ Mensajes informativos de tiempo restante
- ✅ Reseteo completo al acceso exitoso

**Protección contra:**
- Ataques de fuerza bruta (10,000 combinaciones tomarían días)
- Intentos manuales repetidos

---

#### **MEJORA 2: Registro de eventos con timestamp en memoria EEPROM**

**Problema de seguridad:**
No hay registro de intentos de acceso. Un atacante podría intentar múltiples veces sin dejar evidencia.

**Solución: Sistema de logging persistente**

Guardar en memoria no volátil (EEPROM):
- Timestamp de cada intento
- Código ingresado (solo intentos fallidos)
- Resultado (éxito/fallo)
- Contador total de accesos

**Implementación completa:**

```cpp
#include <EEPROM.h>

// ===== ESTRUCTURAS DE DATOS =====
#define EEPROM_SIZE 512
#define MAX_REGISTROS 20
#define ADDR_CONTADOR 0
#define ADDR_REGISTROS 4

struct RegistroAcceso {
    unsigned long timestamp;      // Tiempo en ms desde inicio
    char codigoIntentado[5];      // Código ingresado
    bool exitoso;                 // true=concedido, false=denegado
    uint8_t checksum;             // Verificación de integridad
};

int contadorRegistros = 0;

// ===== FUNCIÓN: CALCULAR CHECKSUM =====
uint8_t calcularChecksum(RegistroAcceso* reg) {
    uint8_t sum = 0;
    sum += reg->exitoso ? 1 : 0;
    for (int i = 0; i < 4; i++) {
        sum += reg->codigoIntentado[i];
    }
    return sum ^ 0xA5;  // XOR con constante
}

// ===== FUNCIÓN: INICIALIZAR EEPROM =====
void inicializarEEPROM() {
    EEPROM.begin(EEPROM_SIZE);
    
    // Leer contador de registros
    EEPROM.get(ADDR_CONTADOR, contadorRegistros);
    
    // Validar contador
    if (contadorRegistros < 0 || contadorRegistros > MAX_REGISTROS) {
        contadorRegistros = 0;
        EEPROM.put(ADDR_CONTADOR, contadorRegistros);
        EEPROM.commit();
    }
    
    Serial.print("Registros almacenados: ");
    Serial.println(contadorRegistros);
}

// ===== FUNCIÓN: GUARDAR REGISTRO =====
void registrarAcceso(bool exitoso) {
    RegistroAcceso registro;
    
    // Llenar estructura
    registro.timestamp = millis();
    memcpy(registro.codigoIntentado, codigoIngresado, 4);
    registro.codigoIntentado[4] = '\0';
    registro.exitoso = exitoso;
    registro.checksum = calcularChecksum(&registro);
    
    // Calcular posición en EEPROM (circular buffer)
    int posicion = (contadorRegistros % MAX_REGISTROS);
    int direccion = ADDR_REGISTROS + (posicion * sizeof(RegistroAcceso));
    
    // Guardar en EEPROM
    EEPROM.put(direccion, registro);
    
    // Actualizar contador
    contadorRegistros++;
    EEPROM.put(ADDR_CONTADOR, contadorRegistros);
    
    // Commit cambios
    EEPROM.commit();
    
    Serial.print("Registro guardado #");
    Serial.println(contadorRegistros);
}

// ===== FUNCIÓN: MOSTRAR HISTORIAL =====
void mostrarHistorial() {
    Serial.println("\n===== HISTORIAL DE ACCESOS =====");
    
    int numMostrar = min(contadorRegistros, MAX_REGISTROS);
    
    for (int i = 0; i < numMostrar; i++) {
        int direccion = ADDR_REGISTROS + (i * sizeof(RegistroAcceso));
        RegistroAcceso reg;
        EEPROM.get(direccion, reg);
        
        // Verificar integridad
        if (calcularChecksum(&reg) != reg.checksum) {
            Serial.println("Registro corrupto!");
            continue;
        }
        
        // Mostrar registro
        Serial.print(i + 1);
        Serial.print(". Tiempo: ");
        Serial.print(reg.timestamp / 1000);
        Serial.print("s | Código: ");
        Serial.print(reg.codigoIntentado);
        Serial.print(" | ");
        Serial.println(reg.exitoso ? "✓ CONCEDIDO" : "✗ DENEGADO");
    }
    Serial.println("================================\n");
}

// ===== INTEGRACIÓN EN LOOP() =====
void loop() {
    // ... código existente ...
    
    if (tecla == 'D' && indice == 4) {
        bool acceso = verificarCodigo();
        
        // GUARDAR REGISTRO EN EEPROM
        registrarAcceso(acceso);
        
        if (acceso) {
            // Acceso concedido...
        } else {
            // Acceso denegado...
        }
    }
    
    // Tecla especial para ver historial (tecla '*')
    if (tecla == '*' && indice == 0) {
        mostrarHistorial();
        delay(500);
    }
}

// ===== EN SETUP() =====
void setup() {
    // ... código existente ...
    inicializarEEPROM();
}
```

**Características de seguridad:**
- ✅ Almacenamiento persistente (sobrevive a reinicios)
- ✅ Buffer circular (últimos 20 registros)
- ✅ Timestamp de cada intento
- ✅ Código ingresado (solo intentos fallidos para auditoría)
- ✅ Checksum para integridad de datos
- ✅ Visualización de historial con tecla '*'

**Protección contra:**
- Falta de evidencia forense
- Necesidad de auditoría de seguridad
- Análisis de patrones de ataque

---

#### **MEJORA 3: Sistema de código dinámico con cambio periódico (OTP - One-Time Password)**

**Problema de seguridad:**
El código es estático (siempre "1234"). Si alguien observa el código (shoulder surfing), obtiene acceso permanente.

**Solución: Código dinámico basado en tiempo (TOTP simplificado)**

Generar códigos temporales que cambian cada N minutos, sincronizados con un algoritmo conocido.

**Implementación completa:**

```cpp
#include <Arduino.h>

// ===== VARIABLES GLOBALES =====
unsigned long tiempoUltimoCambio = 0;
const unsigned long INTERVALO_CAMBIO = 300000;  // 5 minutos en ms
char codigoActual[5];
const char codigoSemilla[5] = "5678";  // Código maestro estático

// ===== FUNCIÓN: GENERAR CÓDIGO DINÁMICO =====
void generarCodigoDinamico() {
    // Obtener número de periodo (cada 5 minutos)
    unsigned long periodo = millis() / INTERVALO_CAMBIO;
    
    // Algoritmo de generación (simplificado)
    // En producción, usar HMAC-SHA1 o similar
    uint32_t seed = periodo * 1234567;
    
    for (int i = 0; i < 4; i++) {
        // Generar dígito pseudo-aleatorio
        seed = (seed * 1103515245 + 12345) & 0x7FFFFFFF;
        codigoActual[i] = '0' + (seed % 10);
    }
    codigoActual[4] = '\0';
    
    tiempoUltimoCambio = millis();
    
    Serial.print("🔑 Nuevo código generado: ");
    Serial.print(codigoActual);
    Serial.print(" | Válido por ");
    Serial.print(INTERVALO_CAMBIO / 60000);
    Serial.println(" minutos");
}

// ===== FUNCIÓN: VERIFICAR CÓDIGO (MODIFICADA) =====
bool verificarCodigoDinamico() {
    // Actualizar código si es necesario
    if (millis() - tiempoUltimoCambio > INTERVALO_CAMBIO) {
        generarCodigoDinamico();
    }
    
    // Verificar contra código dinámico
    for (int i = 0; i < 4; i++) {
        if (codigoIngresado[i] != codigoActual[i]) {
            // Si falla, verificar código maestro (backup)
            bool maestroValido = true;
            for (int j = 0; j < 4; j++) {
                if (codigoIngresado[j] != codigoSemilla[j]) {
                    maestroValido = false;
                    break;
                }
            }
            
            if (maestroValido) {
                Serial.println("🔓 Acceso con código maestro");
                return true;
            }
            
            return false;
        }
    }
    return true;
}

// ===== FUNCIÓN: MOSTRAR TIEMPO RESTANTE =====
void mostrarTiempoRestante() {
    unsigned long tiempoTranscurrido = millis() - tiempoUltimoCambio;
    unsigned long tiempoRestante = INTERVALO_CAMBIO - tiempoTranscurrido;
    int minutosRestantes = tiempoRestante / 60000;
    int segundosRestantes = (tiempoRestante % 60000) / 1000;
    
    Serial.print("⏱ Código válido por ");
    Serial.print(minutosRestantes);
    Serial.print(":");
    if (segundosRestantes < 10) Serial.print("0");
    Serial.println(segundosRestantes);
}

// ===== EN SETUP() =====
void setup() {
    // ... código existente ...
    generarCodigoDinamico();  // Generar primer código
}

// ===== EN LOOP() =====
void loop() {
    // Regenerar código automáticamente
    if (millis() - tiempoUltimoCambio > INTERVALO_CAMBIO) {
        generarCodigoDinamico();
    }
    
    // ... código existente ...
    
    if (tecla == 'D' && indice == 4) {
        if (verificarCodigoDinamico()) {  // Usar nueva función
            // Acceso concedido
            mostrarTiempoRestante();
        }
    }
    
    // Tecla '#' para mostrar tiempo restante
    if (tecla == '#' && indice == 0) {
        mostrarTiempoRestante();
        delay(500);
    }
}
```

**Variante: Sincronización con RTC (Real-Time Clock)**

```cpp
#include <RTClib.h>
RTC_DS3231 rtc;

void generarCodigoConRTC() {
    DateTime now = rtc.now();
    
    // Código basado en fecha/hora (cada 5 minutos)
    uint32_t seed = (now.year() * 525600) + 
                    (now.month() * 43800) + 
                    (now.day() * 1440) + 
                    (now.hour() * 60) + 
                    (now.minute() / 5);  // Bloques de 5 minutos
    
    // Generar código con HMAC o similar
    // (implementación simplificada arriba)
}
```

**Características de seguridad:**
- ✅ Código cambia cada 5 minutos automáticamente
- ✅ Código maestro de respaldo (acceso de emergencia)
- ✅ Visualización de tiempo restante
- ✅ Algoritmo sincronizable con dispositivo externo
- ✅ Inmune a shoulder surfing (observación del código)

**Protección contra:**
- Observación del código (válido solo temporalmente)
- Códigos robados o filtrados
- Acceso no autorizado con código antiguo

---

### **Resumen de las tres mejoras de seguridad:**

| Mejora | Protección | Complejidad | Efectividad |
|--------|------------|-------------|-------------|
| **1. Bloqueo progresivo** | Fuerza bruta | Media | ⭐⭐⭐⭐⭐ |
| **2. Registro EEPROM** | Auditoría/Forense | Baja | ⭐⭐⭐⭐ |
| **3. Código dinámico (OTP)** | Observación/Filtración | Alta | ⭐⭐⭐⭐⭐ |

**Implementación combinada:** Las tres mejoras son complementarias y pueden usarse simultáneamente para máxima seguridad.

---

## Archivos relacionados

- `Práctica_1__Configuración_de_GPIOs_digitales.pdf` — material de la práctica (si aplica).
- `DIAGRAMA_CERRADURA.md` — diagramas de flujo detallados del sistema

---

*Proyecto desarrollado para la práctica de configuración de GPIOs digitales - Microcontroladores 1*

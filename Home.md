# Monitoreo del nivel de un tanque de líquido químico

Solución de automatización para representar y monitorear el nivel de un tanque de líquido químico, desarrollada con **CODESYS** y **OpenPLC** mediante programación **LADDER**.

## Contenido

1. [Descripción](#1-descripción)
2. [Restricciones](#2-restricciones)
3. [Solución propuesta](#3-solución-propuesta)
4. [Arquitectura del sistema](#4-arquitectura-del-sistema)
5. [Variables](#5-variables)
6. [Programación LADDER](#6-programación-ladder)
7. [Implementación en CODESYS y HMI](#7-implementación-en-codesys-y-hmi)
8. [Implementación en OpenPLC e integración con ESP32](#8-implementación-en-openplc-e-integración-con-esp32)
9. [Pruebas, validación y limitaciones](#9-pruebas-validación-y-limitaciones)
10. [Uso de Inteligencia Artificial](#10-uso-de-inteligencia-artificial)
11. [Conclusiones](#11-conclusiones)

---

## 1. Descripción

El proyecto consiste en diseñar e implementar una solución de automatización para el monitoreo del nivel de un tanque de líquido químico.

El sistema permite representar diferentes estados del nivel del tanque y mostrar esta información mediante indicadores. Para desarrollar la solución se utilizaron **CODESYS** y **OpenPLC**.

La lógica de control fue desarrollada utilizando programación **LADDER**:

- En **CODESYS** se realizó el diseño y la simulación del funcionamiento del sistema.
- **OpenPLC** se utilizó para preparar la lógica que posteriormente sería ejecutada mediante un **ESP32** como dispositivo de entradas y salidas.

El sistema cuenta con un botón de inicio, un botón de parada y una entrada para simular una condición de falla.

Para representar el aumento del nivel del tanque se utilizaron tres temporizadores:

| Temporizador | Representa |
|:------------:|------------|
| 3 segundos | Nivel bajo |
| 6 segundos | Nivel medio |
| 9 segundos | Nivel alto |

A partir de estas señales se determinan las diferentes condiciones del tanque y se activan los indicadores correspondientes.

---

## 2. Restricciones

Durante el desarrollo del proyecto se tuvieron en cuenta algunas restricciones para la implementación.

> **Restricción principal:** no se contó con el montaje físico necesario para realizar la prueba completa con sensores, actuadores y el ESP32.

Por esta razón, la solución fue desarrollada y validada principalmente mediante la simulación realizada en CODESYS. También se desarrolló la solución correspondiente para OpenPLC, teniendo en cuenta que la implementación física estaba planteada utilizando un ESP32.

Se diferenciaron las siguientes etapas:

| # | Etapa | Estado |
|:-:|-------|:------:|
| 1 | Diseño de la solución en CODESYS | ✅ Realizada |
| 2 | Programación de la lógica LADDER | ✅ Realizada |
| 3 | Simulación del funcionamiento | ✅ Realizada |
| 4 | Desarrollo de la solución para OpenPLC | ✅ Realizada |
| 5 | Preparación de la conexión con el ESP32 | ✅ Realizada |
| 6 | Validación física del sistema | ⏳ Pendiente |

Las primeras etapas fueron desarrolladas, mientras que la validación física quedó pendiente debido a la falta del montaje.

> No se presenta como realizada una prueba física que no pudo ser ejecutada.

---

## 3. Solución propuesta

La solución propuesta utiliza una lógica de control para representar el aumento del nivel de un tanque.

El funcionamiento comienza cuando el operador presiona `BTN_INICIO`. Después de presionar el botón, la variable `SISTEMA_ACTIVO` mantiene el sistema funcionando. El sistema puede detenerse utilizando `BTN_PARADA`.

Mientras el sistema se encuentra activo se ejecutan tres temporizadores:

```text
                  SISTEMA_ACTIVO
                        │
             ┌──────────┼──────────┐
             │          │          │
             ▼          ▼          ▼
           3 s        6 s        9 s
             │          │          │
             ▼          ▼          ▼
       NIVEL BAJO   NIVEL MEDIO  NIVEL ALTO
```

Los temporizadores permiten representar el cambio progresivo del nivel del tanque.

### Indicadores de nivel

Después de determinar el nivel, se activan las luces correspondientes:

| Condición | Indicador activado |
|-----------|--------------------|
| Ningún sensor activo | TANQUE VACÍO |
| Nivel bajo activo | NIVEL BAJO |
| Nivel medio activo | NIVEL OK |
| Nivel alto activo | NIVEL ALTO |

También se incluye una condición de falla para detectar combinaciones incorrectas de los niveles o permitir la simulación manual de una falla.

### Diagrama de funcionamiento

El funcionamiento general del sistema puede representarse de la siguiente manera:

```text
                    INICIO
                      │
                      ▼
               SISTEMA ACTIVO
                      │
                      ▼
               TEMPORIZADORES
                      │
          ┌───────────┼───────────┐
          │           │           │
          ▼           ▼           ▼
         3 s         6 s         9 s
          │           │           │
          ▼           ▼           ▼
    NIVEL BAJO    NIVEL MEDIO   NIVEL ALTO
          │           │           │
          └───────────┼───────────┘
                      │
                      ▼
               INDICADORES HMI
                      │
                      ▼
               ¿EXISTE FALLA?
                  │       │
                 NO       SÍ
                  │       │
                  │       ▼
                  │   LUZ_FALLA
                  │       │
                  └───────┘
```

El botón `BTN_PARADA` permite detener el sistema en cualquier momento.

---

## 4. Arquitectura del sistema

La arquitectura del sistema está compuesta por los elementos utilizados para generar las señales de entrada, procesar la lógica y representar las condiciones del tanque.

La solución fue diseñada para utilizar un **ESP32** como dispositivo de entradas y salidas y **OpenPLC** como plataforma para ejecutar la lógica de control.

```text
             ┌────────────────────┐
             │      ENTRADAS      │
             │                    │
             │   BTN_INICIO       │
             │   BTN_PARADA       │
             │   SIMULAR_FALLA    │
             └─────────┬──────────┘
                       │
                       ▼
                ┌──────────────┐
                │    ESP32     │
                │              │
                │   ENTRADAS   │
                │   SALIDAS    │
                └──────┬───────┘
                       │
                       ▼
                ┌──────────────┐
                │   OpenPLC    │
                │              │
                │    LADDER    │
                └──────┬───────┘
                       │
             ┌─────────┼─────────┐
             │         │         │
             ▼         ▼         ▼
          SENSORES   LUCES     FALLA
          DE NIVEL  INDICADORAS ALARMA
```

- El **ESP32** representa la interfaz entre las señales físicas y el controlador.
- **OpenPLC** procesa las señales de acuerdo con la lógica desarrollada.
- En la etapa de simulación, **CODESYS** permite representar el mismo comportamiento sin utilizar el montaje físico.

---

## 5. Variables

Las variables fueron definidas de acuerdo con la función que cumplen dentro del sistema.

| Variable | Tipo | Dirección | Descripción |
|----------|:----:|:---------:|-------------|
| `BTN_INICIO` | BOOL | `%IX0.0` | Botón utilizado para iniciar el sistema |
| `BTN_PARADA` | BOOL | `%IX0.1` | Botón utilizado para detener el sistema |
| `SIMULAR_FALLA` | BOOL | `%IX0.2` | Entrada utilizada para simular una condición de falla |
| `SEN_NIVEL_BAJO` | BOOL | `%QX0.0` | Representa la detección del nivel bajo |
| `SEN_NIVEL_MEDIO` | BOOL | `%QX0.1` | Representa la detección del nivel medio |
| `SEN_NIVEL_ALTO` | BOOL | `%QX0.2` | Representa la detección del nivel alto |
| `LUZ_TANQUE_VACIO` | BOOL | `%QX0.3` | Indica que el tanque se encuentra vacío |
| `LUZ_NIVEL_BAJO` | BOOL | `%QX0.4` | Indica que el tanque se encuentra en nivel bajo |
| `LUZ_NIVEL_OK` | BOOL | `%QX0.5` | Indica que el nivel se encuentra en una condición normal |
| `LUZ_NIVEL_ALTO` | BOOL | `%QX0.6` | Indica que el tanque se encuentra en nivel alto |
| `LUZ_FALLA` | BOOL | `%QX0.7` | Indica que se detectó una condición de falla |
| `SISTEMA_ACTIVO` | BOOL | Interna | Indica que el sistema se encuentra funcionando |
| `TMR_NIVEL_BAJO` | TON | Interna | Temporizador utilizado para representar el nivel bajo |
| `TMR_NIVEL_MEDIO` | TON | Interna | Temporizador utilizado para representar el nivel medio |
| `TMR_NIVEL_ALTO` | TON | Interna | Temporizador utilizado para representar el nivel alto |

---

## 6. Programación LADDER

La programación LADDER fue desarrollada en CODESYS. La lógica se divide en diferentes partes para facilitar la comprensión del funcionamiento.

### 6.1 Arranque y parada del sistema

El primer rung controla el estado de `SISTEMA_ACTIVO`. La lógica utiliza `BTN_INICIO` para activar el sistema y utiliza `SISTEMA_ACTIVO` como enclavamiento. La condición de funcionamiento también depende de que no exista una parada ni una falla.

```text
BTN_INICIO ───────┐
                  │
SISTEMA_ACTIVO ───┘
                  │
                  ├── BTN_PARADA
                  │
                  ├── LUZ_FALLA
                  │
                  ▼
            SISTEMA_ACTIVO
```

Cuando se presiona `BTN_INICIO`, el sistema comienza a funcionar. El contacto de `SISTEMA_ACTIVO` permite mantener el estado después de soltar el botón.

### 6.2 Temporizadores de nivel

Los siguientes rungs utilizan un temporizador TON por cada nivel, todos habilitados por `SISTEMA_ACTIVO`:

| Rung | Temporizador | Tiempo configurado | Salida |
|:----:|--------------|:------------------:|--------|
| 2 | `TMR_NIVEL_BAJO` | `T#3S` | `SEN_NIVEL_BAJO` |
| 3 | `TMR_NIVEL_MEDIO` | `T#6S` | `SEN_NIVEL_MEDIO` |
| 4 | `TMR_NIVEL_ALTO` | `T#9S` | `SEN_NIVEL_ALTO` |

```text
SISTEMA_ACTIVO
      │
      ▼
 TMR_NIVEL_xxx  ──(T#3S / T#6S / T#9S)──▶  SEN_NIVEL_xxx
```

De esta forma los tres temporizadores permiten simular el crecimiento del nivel del tanque.

### 6.3 Indicadores de nivel

Después de generar las señales de los niveles se utilizan diferentes combinaciones de contactos para determinar qué indicador debe activarse. En todos los casos `SISTEMA_ACTIVO` debe estar activo.

| Indicador | `SEN_NIVEL_BAJO` | `SEN_NIVEL_MEDIO` | `SEN_NIVEL_ALTO` | Condición |
|-----------|:----------------:|:-----------------:|:----------------:|-----------|
| `LUZ_TANQUE_VACIO` | NOT | NOT | NOT | Ningún sensor activo |
| `LUZ_NIVEL_BAJO` | ✔ | NOT | NOT | Solamente el nivel bajo activo |
| `LUZ_NIVEL_OK` | ✔ | ✔ | NOT | Condición normal: niveles bajo y medio activos |
| `LUZ_NIVEL_ALTO` | ✔ | ✔ | ✔ | Los tres niveles activos |

Ejemplo de la lógica para `LUZ_NIVEL_OK`:

```text
SISTEMA_ACTIVO
      │
      ├── NOT SEN_NIVEL_ALTO
      ├── SEN_NIVEL_MEDIO
      └── SEN_NIVEL_BAJO
                │
                ▼
            LUZ_NIVEL_OK
```

### 6.4 Detección de falla

El sistema también cuenta con una lógica para detectar condiciones de falla. La variable utilizada para representar esta condición es `LUZ_FALLA`.

La falla puede aparecer cuando:

- El nivel medio está activo mientras el nivel bajo no está activo.
- El nivel alto está activo pero el nivel medio no está activo.
- Se activa la entrada manual `SIMULAR_FALLA`.

```text
                 SISTEMA_ACTIVO
                       │
             ┌─────────┼─────────┐
             │         │         │
             ▼         ▼         ▼
        MEDIO sin   ALTO sin   SIMULAR
          BAJO       MEDIO      FALLA
             │         │         │
             └─────────┼─────────┘
                       │
                       ▼
                   LUZ_FALLA
```

Cuando `LUZ_FALLA` se activa, la condición de falla también impide que el sistema continúe activo.

---

## 7. Implementación en CODESYS y HMI

### 7.1 Simulación en CODESYS

CODESYS fue utilizado para realizar el diseño de la lógica y la simulación del sistema. El programa permite observar el comportamiento de las variables mientras se ejecuta la secuencia.

La simulación permite comprobar:

- Arranque del sistema.
- Parada del sistema.
- Activación de los temporizadores.
- Cambio entre niveles.
- Activación de las luces.
- Detección de condiciones de falla.
- Activación de la entrada de simulación de falla.

La simulación permite verificar la lógica antes de realizar una implementación con hardware.

### 7.2 HMI en CODESYS

El HMI fue desarrollado en CODESYS con el objetivo de representar visualmente el estado del tanque. La interfaz permite mostrar los principales estados del proceso mediante indicadores.

La representación incluye:

- Estado del sistema.
- Botón de inicio.
- Botón de parada.
- Estado del tanque.
- Nivel bajo.
- Nivel medio.
- Nivel alto.
- Nivel normal.
- Estado de falla.

La finalidad del HMI es permitir que el operador pueda identificar de forma rápida el estado actual del proceso. La representación visual también permite realizar la simulación del proceso sin disponer del montaje físico.

---

## 8. Implementación en OpenPLC e integración con ESP32

### 8.1 Implementación en OpenPLC

La lógica desarrollada en CODESYS fue trasladada a OpenPLC para preparar una segunda implementación del controlador. La estructura de funcionamiento es la misma:

```text
ENTRADAS
   │
   ▼
LÓGICA DE CONTROL
   │
   ├── Arranque
   ├── Parada
   ├── Temporizadores
   ├── Niveles
   └── Falla
   │
   ▼
SALIDAS
   │
   ├── Nivel bajo
   ├── Nivel medio
   ├── Nivel alto
   ├── Tanque vacío
   ├── Nivel OK
   └── Falla
```

El archivo de OpenPLC se entrega junto con los demás archivos del proyecto. La implementación fue preparada teniendo en cuenta la utilización de un ESP32 como dispositivo de entradas y salidas.

### 8.2 Integración con ESP32

Para la prueba física se había planteado utilizar un ESP32 para recibir las señales de entrada y manejar las salidas del sistema.

```text
                 ESP32
                   │
          ┌────────┴────────┐
          │                 │
       ENTRADAS          SALIDAS
          │                 │
          ▼                 ▼
     BTN_INICIO        INDICADORES
     BTN_PARADA        DE NIVEL
     SIMULAR_FALLA     Y FALLA
```

La asignación propuesta para el ESP32 es:

| Variable | GPIO propuesto | Función |
|----------|:--------------:|---------|
| `BTN_INICIO` | GPIO 25 | Inicio del sistema |
| `BTN_PARADA` | GPIO 26 | Parada del sistema |
| `SIMULAR_FALLA` | GPIO 27 | Simulación de falla |
| `SEN_NIVEL_BAJO` | GPIO 16 | Señal de nivel bajo |
| `SEN_NIVEL_MEDIO` | GPIO 17 | Señal de nivel medio |
| `SEN_NIVEL_ALTO` | GPIO 18 | Señal de nivel alto |
| `LUZ_TANQUE_VACIO` | GPIO 19 | Indicador de tanque vacío |
| `LUZ_NIVEL_BAJO` | GPIO 21 | Indicador de nivel bajo |
| `LUZ_NIVEL_OK` | GPIO 22 | Indicador de nivel normal |
| `LUZ_NIVEL_ALTO` | GPIO 23 | Indicador de nivel alto |
| `LUZ_FALLA` | GPIO 13 | Indicador de falla |

> **Nota:** estas conexiones corresponden a la propuesta realizada para la implementación física. La conexión física con el ESP32 no pudo ser probada debido a la falta del montaje físico.

---

## 9. Pruebas, validación y limitaciones

### 9.1 Pruebas

Las pruebas principales fueron planteadas utilizando la simulación de CODESYS.

| # | Prueba | Acción / Condición | Resultado esperado |
|:-:|--------|--------------------|--------------------|
| 1 | Inicio | Se activa `BTN_INICIO = 1` | `SISTEMA_ACTIVO = 1`. El sistema comienza a ejecutar los temporizadores |
| 2 | Tanque vacío | Durante los primeros segundos ningún sensor de nivel se encuentra activo | `LUZ_TANQUE_VACIO = 1` |
| 3 | Nivel bajo | Después de 3 segundos se activa `SEN_NIVEL_BAJO` | `LUZ_NIVEL_BAJO = 1` |
| 4 | Nivel OK | Después de 6 segundos se activa `SEN_NIVEL_MEDIO` junto con el nivel bajo | `LUZ_NIVEL_OK = 1` |
| 5 | Nivel alto | Después de 9 segundos se activa `SEN_NIVEL_ALTO` | `LUZ_NIVEL_ALTO = 1` |
| 6 | Simulación de falla | Se activa `SIMULAR_FALLA = 1` | `LUZ_FALLA = 1`. La falla también provoca que el sistema deje de mantenerse activo |

### 9.2 Resultado de la validación

Las pruebas anteriores corresponden a la lógica desarrollada para la simulación en CODESYS. La validación física mediante OpenPLC y ESP32 quedó pendiente debido a que no se contó con el montaje físico necesario para realizar esta etapa.

### 9.3 Limitaciones

La principal limitación del proyecto fue la falta de disponibilidad del montaje físico. Debido a esta condición no fue posible comprobar físicamente:

- El funcionamiento de los sensores.
- La conexión de los botones.
- Las salidas del ESP32.
- La ejecución de OpenPLC sobre el montaje.
- El comportamiento de los indicadores físicos.
- La comunicación completa entre el controlador y el hardware.

Por esta razón, la evidencia de funcionamiento corresponde principalmente a la simulación realizada en CODESYS. La solución de OpenPLC fue desarrollada y preparada para una implementación posterior con ESP32.

---

## 10. Uso de Inteligencia Artificial

Durante el desarrollo se utilizó ChatGPT como apoyo principalmente para comprender conceptos técnicos, solucionar dudas puntuales y organizar la documentación del proyecto.

Las consultas se realizaron de manera directa y estuvieron relacionadas principalmente con CODESYS, OpenPLC, LADDER, ESP32, temporizadores TON y entradas y salidas digitales.

### Consultas técnicas

Algunas de las consultas realizadas fueron:

- cómo implementar en OpenPLC la lógica que desarrollé en CODESYS
- cómo plantear la conexión entre OpenPLC y el ESP32 para una futura prueba física
- cómo interpretar la lógica LADDER del arranque, la parada y el enclavamiento de `SISTEMA_ACTIVO`
- cómo funcionan los temporizadores TON para representar los niveles bajo, medio y alto
- cómo organizar las condiciones de nivel y de falla en LADDER

También se realizaron consultas para comprender cómo asignar las entradas y salidas digitales del ESP32 a las variables del programa.

### Uso de IA para representaciones

Además de las consultas técnicas, se utilizó ChatGPT para transformar información que ya había sido definida en el proyecto en representaciones gráficas sencillas.

Estas representaciones incluyen:

- Diagrama de arquitectura.
- Diagrama de bloques.
- Diagrama de funcionamiento.
- Diagrama de secuencia.
- Representación de la lógica LADDER.
- Organización de las entradas y salidas.
- Organización de las pruebas.

En estos casos la IA se utilizó como apoyo para organizar visualmente las ideas y no para reemplazar el desarrollo de la lógica realizada en CODESYS.

### Uso de IA para la Wiki

También se utilizó ChatGPT para convertir la información del proyecto en un formato compatible con GitHub Wiki.

La información técnica de la Wiki fue definida a partir del desarrollo realizado en el proyecto, incluyendo las variables, la lógica LADDER, la configuración de CODESYS, la implementación de OpenPLC, la propuesta de conexión con ESP32, las pruebas de simulación y el funcionamiento del HMI.

### Verificación

La lógica de control fue contrastada con el comportamiento observado en la simulación de CODESYS. La conexión con el ESP32 y la ejecución de OpenPLC sobre el montaje no pudieron verificarse físicamente, por lo que esa parte permanece como propuesta pendiente de validación.

La IA fue utilizada como herramienta de aprendizaje y apoyo para organizar la documentación y las representaciones, mientras que el diseño de la lógica y la simulación fueron realizados en el proyecto.

---

## 11. Conclusiones

- El desarrollo permitió diseñar una solución de automatización para el monitoreo del nivel de un tanque utilizando CODESYS, LADDER y OpenPLC.
- La utilización de temporizadores permitió representar el aumento progresivo del nivel del tanque y comprobar el comportamiento de los diferentes estados mediante la simulación.
- La programación LADDER permitió implementar el arranque y parada del sistema, la generación de los diferentes niveles, los indicadores y la detección de fallas.
- También se desarrolló la solución correspondiente para OpenPLC y se planteó una distribución de entradas y salidas utilizando un ESP32.
- La simulación realizada en CODESYS permitió comprobar el comportamiento de la lógica antes de realizar la implementación física.
- La principal limitación fue la falta de disponibilidad del montaje físico, por lo que no fue posible realizar la validación completa de OpenPLC con el ESP32.

A pesar de esta limitación, se desarrolló la solución de control, se preparó la implementación para OpenPLC y se documentó la forma en que se realizaría la integración con el hardware.
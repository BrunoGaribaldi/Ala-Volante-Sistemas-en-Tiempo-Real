# Ala volante: controlador de vuelo en tiempo real

Estabilizador de alabeo (roll) para un ala volante, hecho con un **ESP32 y FreeRTOS**.
Cada 20 ms el sistema lee un MPU6050 por I2C, estima la inclinación con un filtro
complementario y mueve los dos alerones (servos SG90) para llevar el ala de vuelta a su
punto cero. Un pulsador fija ese punto cero en cualquier momento, y la PC muestra la
actitud en vivo en un horizonte artificial hecho en Python.

Proyecto integrador de **Sistemas en Tiempo Real** (Ingeniería en Informática, Instituto
Universitario Aeronáutico, 2026).

![Diagrama de bloques](docs/img/diagrama-de-bloques.png)

## Qué muestra el proyecto

- **Tareas con prioridades.** Tres tareas de FreeRTOS: sensor (prioridad 5), actuador
  (7, la más alta) y monitor (3).
- **Periodo fijo sin deriva.** `vTaskDelayUntil` a 20 ms (50 Hz), con el tick de
  FreeRTOS a 1000 Hz.
- **Productor-consumidor con cola.** El sensor publica los ángulos en una cola de 5
  lugares; el actuador se despierta al llegar cada muestra y desaloja al sensor por
  prioridad.
- **Mutex.** El punto cero lo escribe una tarea y lo leen otras dos, siempre bajo
  `zero_mutex`.
- **Interrupción del pulsador.** Una ISR en IRAM, con antirrebote de 300 ms medido con
  `esp_timer_get_time()`, que solo levanta una bandera: el trabajo se hace en la tarea
  del sensor (trabajo diferido).
- **Filtro complementario.** 98 % giroscopio y 2 % acelerómetro:
  `roll = 0.98 * (roll + gyro_x * dt) + 0.02 * accel_roll`.
- **Control proporcional.** `pulso = 1500 µs ± 10 µs por grado de error`, saturado
  entre 1000 y 2000 µs. Se controla solo el roll; el pitch se mide y se informa.

## Hardware

| Componente | Función | Conexión |
|---|---|---|
| ESP32 DevKit (30 pines) | Corre FreeRTOS y las tres tareas | USB a la PC |
| MPU6050 | Acelerómetro y giroscopio | I2C a 400 kHz: SDA en GPIO 21, SCL en GPIO 22 |
| 2 servos SG90 | Alerón izquierdo y derecho | PWM (MCPWM) a 50 Hz: GPIO 16 y GPIO 17 |
| Pulsador | Fija el punto cero | GPIO 19, interrupción por flanco de bajada |

Los servos se alimentan con 5 V (Vin) y el MPU6050 con 3,3 V, con masa común.

![Conexionado](docs/img/conexionado.png)

## Telemetría

El ESP32 manda por el puerto serie (UART0, 115200 baudios) dos tipos de líneas:

```text
$ATT,3.40,-1.20,0.00,0.00                    <- trama para la PC, cada 20 ms
I (17589) MONITOR: [VUELO] Roll: +3.4° | ... <- logs para leer, cada 200 ms
```

`AirTelemetry/uart_attitude.py` lee solo las líneas `$ATT` y dibuja el horizonte
artificial, con una línea amarilla en el punto cero.

## Compilar y grabar

Hace falta [ESP-IDF](https://docs.espressif.com/projects/esp-idf/) (probado con la v6.0).

```bash
idf.py set-target esp32
idf.py build flash monitor
```

Para ver el horizonte artificial (cerrar antes `idf.py monitor`: el puerto admite un solo
programa a la vez):

```bash
cd AirTelemetry
pip install -r requirements.txt      # en Linux, además: sudo apt install python3-tk
python uart_attitude.py /dev/ttyUSB0
```

Los parámetros (pines, ganancia, periodos, prioridades y el centro de cada servo) están
todos en `main/config.h`.

## Estructura

```text
main/
  main.c        arranque: I2C y MPU6050, servos al centro, cola y mutex, tareas
  tasks.c       las tres tareas, la ISR del pulsador y la sincronización
  mpu6050.c     lectura del sensor por I2C
  servos.c      PWM de los servos con MCPWM
  config.h      todos los parámetros ajustables
AirTelemetry/   horizonte artificial en Python (tkinter + pyserial)
docs/img/       imágenes de este README
```

## Documentación

- `Trabajo Final STR.pdf`: la presentación del proyecto.
- `Anteproyecto - STR.pdf`: la propuesta inicial.
- `RESUMEN_INTEGRAL.md`: guía de estudio que explica cada concepto y cada archivo.

## Equipo

- Bruno Garibaldi
- Maximo Agustin Rodeyro
- Bautista Macedo Rodriguez
- Tiziano Massimo Bertorello

El horizonte artificial parte del proyecto de código abierto
[AirTelemetry](https://github.com/tlkm4n/AirTelemetry).

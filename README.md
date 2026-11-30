# Simulador de Control de Temperatura - K4572 - Garro M

Simulador web interactivo del sistema de control de temperatura para cámara frigorífica de camión de transporte refrigerado.  
Desarrollado como parte del Trabajo Práctico Integrador de **Teoría de Control · UTN FRBA**.

> 🔗 **[Trabajo Practico Integrador](https://docs.google.com/document/d/16MbuTcbAVecGPkxl5EHJjnWhF4H_R21C_0WgKtsimVE/edit?usp=sharing)**

---

## ¿Cómo acceder?

El simulador es una **página web autocontenida**, no requiere instalar ningún programa ni lenguaje de programación.  
Basta con abrir el link en cualquier navegador moderno (Chrome, Firefox, Edge, Safari):

> 🔗 **[Pagina de Simulación](https://milenagarro.github.io/Simulacion-AgroLink-TdC/simulador.html)**

No se necesita conexión a internet una vez cargada la página (todos los recursos están embebidos).

---

## ¿Qué simula?

Sistema de control de lazo cerrado con **controlador PD con zonas de umbral** aplicado a la temperatura interior de una cámara frigorífica de camión.

**Señales graficadas en tiempo real:**

| Señal | Descripción |
|-------|-------------|
| `y(t)` | Temperatura real de la cámara (°C) |
| `e(k)` | Error: diferencia entre setpoint y temperatura medida |
| `Δe(k)` | Variación del error (término derivativo) |
| `u(k)` | Señal de control PD con líneas de umbral |
| `a(k)` | Estado del compresor (ON / OFF) |
| `f(k)` | Señal del sensor Teltonika BTSMP1 (redondeada a 2 decimales) |
| `d(t)` | Perturbación por apertura de puertas |

---

## Parámetros configurables

### Controlador PD
- **Kp** — Ganancia proporcional
- **Kd** — Ganancia derivativa
- **Umbral inferior / superior** — Zona de histéresis para activar/desactivar el compresor

### Cámara frigorífica
- **τ** — Constante de tiempo térmica (s)
- **K compresor** — Ganancia de enfriamiento
- **Carga calórica base** — Entrada de calor ambiental
- **Temperatura inicial** — Condición inicial de la cámara

### Perturbaciones
- Intensidad y duración de apertura de puertas
- Botón para aplicar la perturbación en cualquier momento de la simulación

---

## Hardware del sistema real

| Componente | Dispositivo |
|------------|-------------|
| Sensor de temperatura | Teltonika BTSMP1 (BLE, ±0.2 °C) |
| Actuador | Compresor Carrier Supra (relay ON/OFF) |
| Gateway IoT (edge) | Arduino Nano ESP32 |
| Gateway IoT (fog) | Rinho Spider IoT |
| Plataforma cloud | AgroLink (MQTT 4G) |

---

## Parámetros del modelo

- **Valor de Referencia:** r = 1 °C  
- **Rango admisible:** −2 a 4 °C  
- **Período de muestreo:** T = 60 s  
- **Tiempo mínimo ON del compresor:** 1 ciclo (1 min)  
- **Tiempo mínimo OFF del compresor:** 10 ciclos (10 min)  
- **Perturbación modelada:** apertura de puertas de la cámara

---

## Autora

**Milena Leila Garro** · Legajo 1690826  
UTN FRBA · Teoría de Control

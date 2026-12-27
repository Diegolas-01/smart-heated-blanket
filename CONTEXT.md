# CONTEXT.md — Smart Heated Blanket (Batamanta Térmica Inteligente)

## 1. Idea y Objetivo del Proyecto
Sistema portátil de calefacción integrado en una batamanta normal, compuesto por almohadillas calefactoras USB de 5 V controladas por un ESP32 alojado en una caja extraíble (para poder lavar la prenda en la lavadora).

El sistema está diseñado para una **usuaria sin conocimientos técnicos que usa un iPhone** (aunque debe funcionar igual en Android y ordenador). Por ello, la prioridad absoluta es:
1. **Seguridad térmica y eléctrica** (protección física + límites simples por software).
2. **Simplicidad extrema de uso** (abrir un icono en el móvil y pulsar botones grandes y claros, sin mantenimiento ni certificados que caduquen).
3. **Código limpio, directo y fácil de mantener** (proyecto funcional y profesional, **no** sobre-ingenierizado).

---

## 2. Principio de Diseño: Reglas Anti-Sobreingeniería (KISS)
> **INSTRUCCIÓN CLAVE PARA EL AGENTE:** Esto es un controlador térmico de 3 canales PWM con una interfaz web sencilla. **No compliques la arquitectura.**

* **Firmware (C++ / PlatformIO):**
  * Módulos pequeños y claros (un `.h` y un `.cpp` por responsabilidad) con funciones o structs simples.
  * **NO** crear jerarquías complejas de clases, fábricas, inyección de dependencias, patrones Observer/Strategy innecesarios ni múltiples tareas de FreeRTOS si un bucle `loop()` no bloqueante con `millis()` resuelve todo de forma limpia y determinista.
  * Prohibido usar `delay()` en `loop()`.
* **Aplicación Web (PWA en `firmware/data/`):**
  * **HTML5 + CSS3 + JavaScript Vanilla** puros y ligeros (< 40 KB totales).
  * **NO** usar React, Vue, Tailwind, Vite, Webpack ni Node/npm. Los archivos deben subirse directamente a la flash del ESP32 con `LittleFS` sin pasos de compilación frontend.
* **Protocolo de comunicación:**
  * JSON plano, legible y mínimo sobre WebSockets (con respaldo HTTP si hace falta). Sin Protobuf ni capas intermedias redundantes.

---

## 3. Hardware Real (Fuente de Verdad)
> **ADVERTENCIA CRÍTICA SOBRE `hardware/`:** Los esquemas y archivos de EasyEDA guardados en `hardware/` pertenecen a una revisión anterior que todavía incluye sensores de temperatura `DS18B20` (`H2`, `H9`, resistencia `R3 4.7kΩ` en `GPIO 4`) y tiene la serigrafía de polaridad de los diodos `D1–D4` invertida. **Los sensores digitales fueron ELIMINADOS del montaje físico** (resultaban molestos en la tela) y la polaridad de `D1–D4` se corrige manualmente al soldar. **Ignora cualquier referencia a sensores en `hardware/`.**

### Componentes Principales
* **Microcontrolador:** ESP32 WROOM-32 DevKit 38 pines (CP2102, Wi-Fi, 4 MB Flash, SKU `LCWFNM9`), soldado a mano en placa perforada de fibra de vidrio (`CN21FD2`) dentro de una caja ABS (`CJPPTK202`, 125 × 70 × 39 mm).
* **Alimentación:** Powerbank **Anker PowerCore 15W 20.000 mAh** (5 V DC, límite real 3,0 A / 15 W en puerto USB-A, energía útil estimada `~62,9 Wh`, indicador físico de 4 LEDs sin telemetría digital, con autoapagado por bajo consumo).
* **Protecciones Físicas (Hardware):**
  * Fusible rápido aéreo de vidrio **`3,15 A`** en serie en la línea `+5V` a la salida del conector USB-A macho.
  * Diodo Schottky **`1N5822` (`D1`)** en serie + condensador electrolítico **`470 µF / 16 V` (`C1`)** en el pin `5V (VIN)` del ESP32 para evitar reinicios (*brownout*) por picos PWM.
  * 3 diodos flyback **`1N5822` (`D2–D4`)** en antiparalelo en cada canal calefactor.
  * 1 termostato bimetálico normalmente cerrado **`KSD9700-45°C (NC)`** en serie física con cada almohadilla (sellado impermeable), actuando como corte mecánico *fail-safe* independiente del ESP32 a 45 °C.
* **Etapa de Potencia (3 Canales Low-Side PWM Independientes):**
  * 3x MOSFET Canal N de nivel lógico **`IRLZ44N`** (`Q1`, `Q2`, `Q3`), cada uno con resistencia de puerta de `220 Ω` en serie y `10 kΩ` *pull-down* a `GND`.
  * 3 salidas desconectables para lavado mediante conectores Jack DC `5,5 × 2,1 mm` (`H3`, `H4`, `H5`).
  * Carga: Almohadillas calefactoras USB de fibra de carbono de 5 V (`~8,3 Ω` / `~0,6 A` / `~3 W` por almohadilla; 3 a 4 almohadillas en total).

### Mapa de Pines Definitivo (ESP32 38 Pines)
| Canal / Zona | Pin ESP32 | MOSFET | Configuración PWM |
| :--- | :--- | :--- | :--- |
| **Canal 0 — Espalda** | `GPIO 25` | `Q1` (`IRLZ44N`) | 200 Hz, 8 bits (0–255) |
| **Canal 1 — Tripa** | `GPIO 26` | `Q2` (`IRLZ44N`) | 200 Hz, 8 bits (0–255) |
| **Canal 2 — Cuello / Reserva** | `GPIO 27` | `Q3` (`IRLZ44N`) | 200 Hz, 8 bits (0–255) |
| **Sensores** | *Eliminados* | — | `GPIO 4` queda libre (no configurar) |

---

## 4. Arquitectura de Software y Comunicaciones

### Por qué Wi-Fi + PWA Embebida (y no App Nativa / BLE)
El desarrollo se realiza desde Windows y el móvil principal es un iPhone. Safari en iOS bloquea Web Bluetooth y las apps nativas compiladas con cuenta gratuita de Apple caducan cada 7 días. Alojar una **PWA (Progressive Web App)** ligera dentro de la Flash del propio ESP32 (`LittleFS`) permite añadirla a la pantalla de inicio de **iPhone y Android** como una app a pantalla completa, con mantenimiento cero, sin caducidad y sin depender de servidores externos.

### Conectividad Wi-Fi Dual (Casa + Fuera de Casa)
1. **Modo Normal en Casa (STA + mDNS):** Al encender, intenta conectarse durante ~12 segundos al Wi-Fi de casa (credenciales en `include/secrets.h`, excluido en `.gitignore`). Una vez conectado, se anuncia por mDNS como **`http://batamanta.local`** (y responde también por IP local). El móvil no pierde internet.
2. **Modo Respaldo Fuera de Casa (SoftAP):** Si no encuentra el Wi-Fi de casa, levanta automáticamente un punto de acceso propio (`SSID: Batamanta`, contraseña configurable en `config.h`) con portal cautivo DNS básico apuntando a `192.168.4.1`, permitiendo usar exactamente la misma app web en cualquier lugar.

### Stack Técnico del Firmware (`firmware/`)
* **Entorno:** VS Code + PlatformIO (`espressif32`, framework Arduino).
* **API PWM:** Compatible con la versión de ESP32 Arduino Core configurada en `platformio.ini` (preferiblemente Core 3.x usando `ledcAttach` / `ledcWrite`, o dejando fijada explícitamente la plataforma en `platformio.ini` para evitar incompatibilidades).
* **Servidor Web + WebSocket:** Librería ligera y estable (ej. `ESPAsyncWebServer` + `AsyncTCP` o `WebServer` + `WebSocketsServer`, eligiendo la combinación más estable y sin conflictos con el Core elegido) + `LittleFS` para servir `firmware/data/`.
* **Persistencia:** `Preferences` (NVS nativa del ESP32) solo para guardar el estado estimado de batería de forma espaciada (cada varios minutos o al cambiar significativamente, para no desgastar la flash).

---

## 5. Requisitos Funcionales y de Seguridad del Firmware

1. **Arranque Seguro (*Safe Boot*):** Al encender o reiniciar por cualquier motivo, los 3 canales arrancan siempre al **`0%`** (apagado total).
2. **Control por Canales y Presets:**
   * Cada zona (`espalda`, `tripa`, `reserva`) se controla de forma independiente (`0–100%`) y soporta 4 niveles rápidos: **Apagado (`0%`)**, **Bajo (`35%`)**, **Medio (`65%`)**, **Alto (`100%`)**.
   * **Arranque suave (*Soft-Start*):** Al subir potencia, aplicar una pequeña rampa gradual (~1 segundo) para evitar picos bruscos de corriente en la Anker.
   * **Techo de corriente configurable:** Constante en `config.h` para limitar la suma máxima si hiciera falta proteger el límite de 3 A de la powerbank.
3. **Seguridad Térmica por Tiempo (Crítico al no tener sensores):**
   * **Escalado automático (*Step-down*):** Si un canal supera el `75%` durante más de `25 minutos` seguidos, baja automáticamente al `50%` para evitar quemaduras por calor prolongado (*eritema ab igne*).
   * **Autoapagado maestro:** Temporizador general de `60 minutos` desde el encendido de cualquier canal (con botón en la app para reiniciar/extender el tiempo). Al llegar a 0, apaga los 3 canales.
   * **Hardware Watchdog Timer (TWDT):** Timeout de `5 segundos`. Si el código se bloquea, la placa se reinicia sola volviendo a `0%`.
4. **Pulso *Keep-Alive* para Powerbank Anker:**
   * Cuando los 3 canales están al `0%`, opción (activable/configurable en `config.h`) de emitir un pulso breve e imperceptible (ej. `15%` durante `120 ms` cada `15 s` en un canal) para evitar que la Anker entre en reposo y corte el ESP32.
5. **Estimador Virtual de Batería:**
   * Calcula el consumo acumulado en `Wh` a partir del porcentaje PWM activo de cada canal y su potencia nominal definida en `config.h` (más consumo base del ESP32 con Wi-Fi ~`0,5 W`), restándolo de los `62,9 Wh` útiles de la Anker.
   * Expone un comando **"Batería al 100%"** para que la usuaria lo pulse cuando ponga la powerbank recién cargada.

---

## 6. Requisitos de la App Web / PWA (`firmware/data/`)
Diseñada **mobile-first** con estética cálida, limpia y muy intuitiva para alguien sin experiencia técnica:

* **Instalable como App:** Incluir `manifest.json` y metaetiquetas `apple-mobile-web-app-capable` + icono limpio para iOS y Android.
* **Pantalla Única (sin menús complejos):**
  * Cabecera simple con estado de conexión (`Conectada` / `Reconectando...`) y porcentaje estimado de batería con un botón discreto de `Recargada 100%`.
  * **3 tarjetas de zona** (**Espalda**, **Tripa**, **Cuello / Reserva**), cada una con 4 botones grandes y claros (`Off`, `Bajo`, `Medio`, `Alto`) y un deslizador fino opcional para ajuste preciso.
  * Barra de **Temporizador de seguridad** mostrando los minutos restantes y un botón para reiniciar a 60 min (y aviso visual suave si algún canal bajó a modo seguro *step-down*).
  * Botón grande y visible de **APAGAR TODO** siempre accesible.
* **Sincronización en tiempo real:** Al abrir la web o si dos móviles se conectan a la vez, la interfaz refleja instantáneamente el estado real del ESP32 vía WebSocket (y reconecta sola si el iPhone bloquea la pantalla y vuelve a abrirla).

---

## 7. Estructura del Repositorio

```text
smart-heated-blanket/
├── CONTEXT.md                      # Este documento (contexto maestro)
├── README.md                       # Guía general del proyecto
├── .gitignore                      # Excluir .pio/, secrets.h, etc.
├── docs/
│   ├── api-protocol.md             # Contrato JSON (WebSocket / HTTP)
│   ├── BOM.md                      # Lista definitiva de materiales
│   ├── safety-audit.md             # Resumen de protecciones y lavado
│   └── wiring-guide.md             # Guía de soldadura y corrección D1-D4
├── hardware/                       # Archivos EasyEDA, PDFs y planos (solo referencia)
└── firmware/
    ├── platformio.ini              # Configuración ESP32 + LittleFS + librerías
    ├── include/
    │   ├── config.h                # Pines, PWM, timers, constantes eléctricas
    │   ├── secrets.example.h       # Plantilla Wi-Fi (subida a Git)
    │   ├── secrets.h               # Credenciales reales (en .gitignore)
    │   ├── thermal_ctrl.h
    │   ├── safety.h
    │   ├── battery_estimator.h
    │   └── web_server.h
    ├── src/
    │   ├── main.cpp                # Orquestador simple (setup + loop millis)
    │   ├── thermal_ctrl.cpp        # Control PWM + soft-start
    │   ├── safety.cpp              # Step-down, auto-off, watchdog, keep-alive
    │   ├── battery_estimator.cpp   # Estimación Wh + guardado NVS
    │   └── web_server.cpp          # Wi-Fi STA/AP, mDNS, LittleFS, WebSocket
    └── data/                       # PWA servida por el ESP32 (LittleFS)
        ├── index.html
        ├── style.css
        ├── app.js
        ├── manifest.json
        └── icon.svg
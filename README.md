Estructura principal:

smart-heated-blanket/
├── README.md                  # Resumen del proyecto, fotos, esquema general y guía de uso
├── docs/
│   ├── BOM.md                 # Tabla definitiva de los 24 componentes, precios y SKUs
│   ├── safety-audit.md        # Reglas de seguridad térmica (42°C SW / 45°C HW) y protocolo de lavado
│   └── wiring-guide.md        # Guía de pines (GPIO 25 PWM, GPIO 4 OneWire) y códigos de color
├── hardware/
│   ├── schematic.pdf          # Esquemático exportado desde EasyEDA / KiCad
│   ├── perfboard-layout.png   # Vista superior de distribución en la placa CN21FD2 (80x100 mm)
│   └── easyeda-source.json    # Archivo fuente editable del circuito
├── firmware/                  # Proyecto creado con VS Code + PlatformIO
│   ├── platformio.ini         # Configuración de la placa ESP32 y librerías (OneWire, DallasTemperature)
│   └── src/
│       ├── main.cpp           # Bucle principal limpio (solo coordina los módulos)
│       ├── config.h           # Pines, límites de temperatura (42°C), frecuencia PWM (200Hz) y capacidad Anker
│       ├── sensors.cpp/.h     # Lectura e identificación de las 3 sondas DS18B20
│       ├── thermal_ctrl.cpp/.h# Control PWM, modo termostato y pulso Keep-Alive para la Anker
│       ├── safety.cpp/.h      # Perro guardián (Watchdog), detección de cable roto (-127°C) y corte de emergencia
│       └── ble_server.cpp/.h  # Comunicación Bluetooth Low Energy con el móvil
└── app/                       # Interfaz web/móvil (se deja vacía hasta terminar el firmware)
    └── index.html
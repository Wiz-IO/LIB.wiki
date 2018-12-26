**BC66 OpenCPU Framework for [PlatformIO](http://platformio.org)**

OpenCPU is an embedded development solution for M2M field that GSM/GPRS module can be designed
as the main processor. And it has been designed to facilitate the design and accelerate the application
development. OpenCPU makes it possible to create innovative applications and embed them directly into
Quectel GSM/GPRS modules to run without external MCU. It has been widely used in M2M field, such as
tracker & tracing, automotive, energy.

* [Home](http://platformio.org/platforms/quectel) (home page in PlatformIO Platform Registry)
* [Documentation](http://docs.platformio.org/page/platforms/quectel.html) (advanced usage, packages, boards, frameworks, etc.)

# Usage

1. [Install PlatformIO](http://platformio.org)
2. Create PlatformIO project and configure a platform option in [platformio.ini](http://docs.platformio.org/page/projectconf.html) file:

## Stable version

```ini
[env:bc66]
platform = quectel
framework = opencpu
board = bc66
...
```

# Configuration

Please navigate to [documentation](http://docs.platformio.org/page/platforms/espressif8266.html).
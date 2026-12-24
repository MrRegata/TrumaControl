# TrumaControl OTA Releases

Repositorio oficial de binarios de actualización OTA (**Over-The-Air**) para **Truma Control by Regata**.

- **Manifiesto OTA:** `releases/manifest.json`
- **Pantallas ESP32:** archivos `.bin` (actualización HTTPS directa + rollback)
- **Placas IO esclavas (PIC18F2550 / ATmega328P / STM32F103):** archivos `.trumaio` (descarga HTTPS por la pantalla + flasheo UART con verificación CRC32)

> Este repositorio contiene únicamente los binarios de distribución OTA.

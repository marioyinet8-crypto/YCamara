# CamaraFull 2.0.1 — APK reparados

## Qué pasaba con el APK original
El APK `CamaraFull-2.0.0-compat-api23.apk` estaba bien firmado (v1+v2) y mostraba la pantalla de instalación, pero:

- Incluía el dex completo de Kotlin sin optimizar: 2,4 MB y 14.125 métodos. En un móvil antiguo con Android 7 el `dex2oat` del instalador tarda muchísimo y parece que la instalación nunca termina.
- Estaba compilado con `targetSdk 30`, no con Android 6/7.
- No pedía los permisos de Bluetooth en tiempo de ejecución para Android 12+.
- En Android 14 faltaba el tipo de servicio en primer plano (`connectedDevice`) y su permiso, y el receptor de escaneo WiFi usaba `registerReceiver` sin los flags obligatorios.

## Qué se ha hecho
- Recompilado, alineado y firmado de nuevo con v1+v2 (y v3 en la versión Android 14).
- Reducido el dex con R8: de 2,4 MB a 343 KB; el APK pasa de 1,06 MB a 453 KB. La app es la misma; solo se eliminó código de librería que no se usa.
- **Versión Android 6:** `minSdk 23`, `targetSdk 23`, permisos Bluetooth clásicos. Pensada para el móvil antiguo.
- **Versión Android 14:** `minSdk 23`, `targetSdk 34`, `foregroundServiceType="connectedDevice"` + permiso, `POST_NOTIFICATIONS`, permisos de Bluetooth en tiempo de ejecución y `registerReceiver` con `RECEIVER_NOT_EXPORTED`.
- Firma nueva válida desde 2020. Si tenías instalada una versión anterior de CamaraFull, desinstálala antes de instalar esta.

## Archivos
- `CamaraFull-2.0.1-android6-api23.apk` → móvil antiguo Android 6/7 (también instala en Android 6 o superior).
- `CamaraFull-2.0.1-android14-api34.apk` → Android 14 (también Android 10-14).

## Instalación
1. Desinstala CamaraFull si ya estaba instalada.
2. Copia el APK al móvil y ábrelo. Si el sistema lo pide, activa «Instalar apps desconocidas» para el explorador de archivos.
3. Pulsa Instalar. La primera instalación tarda solo unos segundos.

## Verificación
- Instalado y abierto correctamente en Android 6.0 (API 23) y Android 7.0 (API 24) de prueba.
- Firmas verificadas: v1 para Android 6 y v2/v3 para Android 7/14.
- SHA-256:
  - `CamaraFull-2.0.1-android6-api23.apk` → `924b7f2d86f01b4b25a3b037d2a2733f41bc98e157fd5d0b41a34b125e8a1eea`
  - `CamaraFull-2.0.1-android14-api34.apk` → `367e1069e33b3f7e6d4fca7a29bebe938fcaf394149f5ec1460d7b8f434a165d`

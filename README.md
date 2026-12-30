# CamaraFull 2.1.2 — vídeo corregido (dec=0)

## Causa del vídeo en negro / dec=0
La app recibía los fotogramas (velocidad, resolución y kbps correctos), pero el `VideoDecoder` solo los recibía a través de `FrameOrder`, que esperaba un fotograma marcado como keyframe en el canal/flags esperados. Si la cámara envía el vídeo en otro canal o no marca el keyframe como esperaba la app, `FrameOrder` no entregaba nada y el decodificador se quedaba en `dec=0`.

## Corrección 2.1.2
- **Todos los fotogramas van directamente al decodificador**, sin depender del filtro de keyframe ni de `FrameOrder`.
- **Keyframe detectado por contenido**: se buscan NAL SPS/PPS/IDR (H.264) o VPS/SPS/PPS/IDR (H.265), sin depender del canal ni de los flags.
- **Desencriptado de I-frame por contenido**: se prueban los dos bloques AES en cada fotograma y solo se acepta el resultado si el primer NAL es SPS/PPS/IDR; los fotogramas P en claro quedan intactos.
- Configuración de MediaCodec con CSD cacheado y reintento con/sin CSD; si llegan fotogramas y no hay imagen, se reconfigura y se vuelve a pedir el stream.
- El visor muestra `dec=N q=N` (fotogramas decodificados y en cola).
- El log registra el primer fotograma con canal, flags, keyframe, tamaño y primeros bytes para diagnóstico.

Se mantienen las mejoras de la 2.1.1: audio AAC/G.711, detección de movimiento, WiFi/BLE más robusto, permisos Android 14 y empaquetado compatible con Android 6/7.

## Archivos
- `CamaraFull-2.1.2-android6-api23.apk` → móvil antiguo Android 6/7 (minSdk 23, targetSdk 23).
- `CamaraFull-2.1.2-android14-api34.apk` → Android 14 (minSdk 23, targetSdk 34).

Misma clave de firma que 2.0.1/2.1.x: se instala como actualización directa.

## Nota
La app usa la red local: el móvil y la cámara deben estar en la misma WiFi (o el móvil en el AP `CAM_…`). Con datos móviles no se recibe vídeo local.

## Verificación
- Instalado y abierto en Android 6.0 (API 23) y Android 7.0 (API 24).
- Firmas v1+v2 (y v3 en Android 14), zipalign correcto.
- SHA-256:
  - `CamaraFull-2.1.2-android6-api23.apk` → `78731bfdc61cfcd8ebe26e8424176960972a22dda9a93a5a9da673642ff57a64`
  - `CamaraFull-2.1.2-android14-api34.apk` → `b7b4bca0f5cd90e6016d342787cf37cbb717499af31ca8b099a64f7ca9011a4d`

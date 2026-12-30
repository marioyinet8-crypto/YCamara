# CamaraFull 2.1.0 — vídeo, audio, movimiento y conexión WiFi reforzada

## Cambios de la versión 2.1.0

### Vídeo en negro corregido
- Detección de fotograma clave (IDR/SPS/PPS) por contenido NAL, flags y canal, no solo por número de canal. Así el decodificador ya no se queda esperando un keyframe que nunca llega.
- Se guardan y cachean SPS/PPS (H.264) o VPS/SPS/PPS (H.265) y se prueban dos configuraciones de MediaCodec (con CSD y sin CSD) si el móvil rechaza una.
- Se conserva el keyframe al abrir el visor y se añade un vigilante: si llegan fotogramas pero no hay imagen, se reintenta el keyframe y se reconfigura el decodificador.
- Se normalizan NAL con prefijo de longitud a formato Annex-B.
- El visor muestra `dec=N` para ver cuántos fotogramas ha pintado el decodificador.

### Sonido
- Botón **Sonido** en el visor y en pantalla completa.
- Pide el audio al stream TNP (`0x0300`/`0x0301`), soporta AAC-LC (ADTS o crudo 16 kHz mono) y PCM/G.711 8 kHz.
- Desencripta los bloques AES del audio cuando la cámara va cifrada.

### Detección de movimiento
- Botón **Movimiento** en el visor y en pantalla completa.
- Activa la detección en la cámara (`0x1230`, sensibilidad media) y añade detección local por análisis de luminancia del vídeo, para que funcione aunque la cámara no soporte el comando.
- Aviso rojo **MOVIMIENTO DETECTADO** en pantalla completa y registro en el log.

### WiFi y conexión automática
- Se acepta el WiFi de casa aunque el móvil esté en 5 GHz: se envía igualmente para que la cámara use la banda de 2.4 GHz (antes se abortaba).
- BLE: se acepta cualquier respuesta `success/ok/connected`, se reintenta una escritura si no hay respuesta y, si la cámara aplica los datos sin confirmar, se continúa verificando en la red.
- Búsqueda automática en segundo plano hasta 5 minutos tras el BLE para detectar la cámara cuando aparezca en la WiFi de casa.
- Descubrimiento PPPP por broadcast + barrido unicast de la subred /24 (funciona en routers que bloquean broadcast).
- Si el AP `CAM_…` no aparece en el escaneo, no se pierden 30 s intentando conectar a él: se usa directamente la WiFi actual.
- Se corrige `registerReceiver` con flags en Android 13/14 (`RECEIVER_NOT_EXPORTED`).
- `LocalService` declara `foregroundServiceType="connectedDevice"` y su permiso en Android 14.

### API local
- Nuevos endpoints: `POST /api/v1/audio {enabled}` y `POST /api/v1/motion {enabled}`.

## Archivos
- `CamaraFull-2.1.0-android6-api23.apk` → móvil antiguo Android 6/7 (minSdk 23, targetSdk 23).
- `CamaraFull-2.1.0-android14-api34.apk` → Android 14 (minSdk 23, targetSdk 34).

Ambos están firmados con la misma clave que la versión 2.0.1: si ya tenías instalada la 2.0.1, se actualiza directamente. Si vienes de la 2.0.0 original, desinstala antes.

## Importante para la imagen y el sonido
La app usa la conexión local (PPPP/UDP de la cámara). Para ver imagen y oír el sonido, el móvil y la cámara deben estar en la misma WiFi (o el móvil en el AP `CAM_…` de la cámara). Si el móvil está en datos móviles, la app no puede recibir el vídeo local.

## Verificación
- Instalado y abierto en Android 6.0 (API 23) y Android 7.0 (API 24).
- Firmas v1+v2 (y v3 en Android 14), zipalign correcto.
- SHA-256:
  - `CamaraFull-2.1.0-android6-api23.apk` → `85ae91d86bfdc1df54a160b8ac8e77fe3c7d9572e489ea3fe1a8681d8971b8b2`
  - `CamaraFull-2.1.0-android14-api34.apk` → `b79206030135589d17cb501e031738611b113eec7ff9c6ecc2412bcf28a5f8af`

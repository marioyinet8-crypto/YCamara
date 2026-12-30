# CamaraFull 2.1.1 — vídeo, audio, movimiento y conexión WiFi

## Corrección de instalación (2.1.1)
La 2.1.0 se empaquetó con un formato distinto al de la 2.0.1 (el manifiesto iba primero y `classes.dex` al final, sin los recursos de Kotlin). En algunos instaladores Android 7 eso podía quedarse en «Instalando…».
La 2.1.1 vuelve al mismo empaquetado exacto de la 2.0.1 que sí funcionaba: `classes.dex` al principio, 31 entradas, `resources.arsc` sin comprimir y alineado, firma v1+v2 (v3 en Android 14) y la misma clave de firma. Además el dex es más pequeño y se optimiza en unos segundos.

Si la instalación anterior se quedó colgada, desinstala primero CamaraFull (o borra la sesión pendiente del instalador) y después instala la 2.1.1.

## Cambios incluidos desde la 2.0.1

### Vídeo en negro corregido
- Detección de fotograma clave (IDR/SPS/PPS) por contenido NAL, flags y canal, no solo por número de canal.
- Caché de SPS/PPS (H.264) o VPS/SPS/PPS (H.265) y dos configuraciones de MediaCodec (con CSD y sin CSD).
- Se conserva el keyframe al abrir el visor y hay un vigilante que reintenta el keyframe si llegan fotogramas pero no hay imagen.
- Normalización de NAL con prefijo de longitud a Annex-B.
- El visor muestra `dec=N` para ver los fotogramas pintados.

### Sonido
- Botón **Sonido** en el visor y en pantalla completa.
- Pide el audio TNP (`0x0300`/`0x0301`), soporta AAC-LC (ADTS o crudo 16 kHz mono) y PCM/G.711 8 kHz.
- Desencripta los bloques AES del audio cuando la cámara va cifrada.

### Detección de movimiento
- Botón **Movimiento** en el visor y en pantalla completa.
- Activa la detección en la cámara (`0x1230`, sensibilidad media) y añade detección local por luminancia del vídeo.
- Aviso rojo **MOVIMIENTO DETECTADO** en pantalla completa y registro en el log.

### WiFi y conexión automática
- Se acepta el WiFi de casa aunque el móvil esté en 5 GHz; se envía igualmente para que la cámara use 2.4 GHz.
- BLE: respuesta success/ok/connected, reintento de escritura y verificación aunque no confirme.
- Búsqueda automática 5 minutos tras el BLE; descubrimiento PPPP por broadcast y barrido unicast de la subred /24.
- Si el AP `CAM_…` no aparece, no se pierden 30 s intentando conectar a él.
- `registerReceiver` con flags en Android 13/14, `foregroundServiceType="connectedDevice"`, permisos Bluetooth y notificaciones en tiempo de ejecución.

### API local
- `POST /api/v1/audio {enabled}` y `POST /api/v1/motion {enabled}`.

## Archivos
- `CamaraFull-2.1.1-android6-api23.apk` → móvil antiguo Android 6/7 (minSdk 23, targetSdk 23).
- `CamaraFull-2.1.1-android14-api34.apk` → Android 14 (minSdk 23, targetSdk 34).

## Importante
La app usa la conexión local de la cámara. Para ver imagen y oír sonido, el móvil y la cámara deben estar en la misma WiFi (o el móvil en el AP `CAM_…`). Con datos móviles no se recibe el vídeo local.

## Verificación
- Instalado y abierto en Android 6.0 (API 23) y Android 7.0 (API 24), también por la interfaz del instalador.
- Firmas v1+v2 (y v3 en Android 14), zipalign correcto.
- SHA-256:
  - `CamaraFull-2.1.1-android6-api23.apk` → `ce801506a1aa2fa39591eab03e45453c4aeb6d258d4c8e022e407cbb03768a2e`
  - `CamaraFull-2.1.1-android14-api34.apk` → `25aef0367d713924821eb49a73a171b4ef6ed178f72b041ab7753942b3020cba`

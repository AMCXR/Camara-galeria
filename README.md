Preguntas:
1. ¿Diferencia entre permiso de cámara y permiso de galería?
Son dos permisos distintos. El de cámara me deja usar el sensor para ver y capturar, y el de galería me deja escribiren el almacenamiento del teléfono. Puedo tener uno y no el otro, por eso puedo tomar la foto pero no guardarla.
3. ¿Por qué cameraRef es una referencia y facing es un estado?
Facing es estado porque cuando cambia, la pantalla se tiene que volver a renderizar para mostrar la otra cámara. CameraRef es una referencia porque solo apunta a la cámara para poder usar sus métodos, como takePictureAsync o recordAsync, y cambiarla no vuelve a renderizar nada.
4. ¿En qué momento una captura pasa de caché a galería?
Cuando se ejecuta Asset.create con la URI de la captura, dentro de guardarCaptura, y solo si el usuario dio permiso. Antes de eso es solo un archivo temporal en la caché de la app. Si descarto, se borra ese archivo y nunca llega a la galería.
5. ¿Por qué recordAsync requiere esperar hasta detener la grabación?
Porque recordAsync devuelve una promesa que se queda pendiente mientras se graba. Recién cuando se detiene, ya sea con stopRecording o porque llegó a los 30 segundos, el video está completo y la promesa se resuelve con la URI. Por eso stopRecording no devuelve la URI, solo ordena parar.
6. ¿Qué cambia si se niega el permiso de micrófono?
No se puede grabar video con sonido. La app muestra la alerta de que el video con sonido requiere micrófono y no inicia la grabación. Las fotos no se afectan, porque el micrófono solo se pide al empezar un video.

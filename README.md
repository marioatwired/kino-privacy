# Kino — privacy policy / política de privacidad

effective 2026-12-29 · version 1.0.0
vigente 2026-12-29 · versión 1.0.0

Kino saves videos and gifs from X when you press save. This page is the full
policy. / Kino guarda vídeos y gifs de X cuando pulsas guardar. Esta página
recoge la política completa.

## english

### the short version

- Kino doesn't collect, transmit, sell, or share personal data.
- No servers, accounts, analytics, telemetry, or remote code.
- Everything runs locally in your browser.

### what Kino stores

- Your settings (`maxQuality` and `language`) are saved with
  `chrome.storage.sync` so your max quality setting and interface language
  carry over between sessions. If you use Chrome Sync, Chrome may sync them;
  Kino has no server.
- `kinoSessionCount` (a number) and `kinoPending` (ids of downloads in
  progress) are saved with `chrome.storage.session`. Chrome clears this data
  when the browser session ends.
- Nothing else is stored.

### what Kino reads and requests

On `x.com` and `twitter.com`, Kino reads the page DOM and the public media
details X has already loaded: the video element and its sources, the
player's React props, poster URLs and embedded `video_info.variants` data. It
only uses them to find video players, show the save button and work out the
available qualities when you hover or click. This all happens locally.

If those props aren't available, Kino watches, in read-only mode, the GraphQL
responses X itself requests while you browse. It keeps their public variant
details (media id and `video_info.variants`) in memory for the current page
only. That cache is discarded on reload, is never stored or sent anywhere, and
causes no extra network requests.

When you open the quality menu, Kino asks Chrome to send read-only `HEAD`
requests to X's CDN (`video.twimg.com` or `pbs.twimg.com`) for the listed
variants and reads their `Content-Length` header to show the real file sizes.
These requests don't download any media, omit credentials, and only the
resulting sizes are cached in memory.

When you press save, Kino asks Chrome's downloads API to fetch the selected
file directly from X's CDN into your Downloads folder. Kino doesn't proxy,
upload or inspect the file. It doesn't read cookies, authentication tokens,
direct messages or browsing history, and it never downloads anything on its own.

If a download fails and you press "copy diagnostic", Kino writes a local JSON
diagnostic to your clipboard (extension version, interface language, error,
page path, author, tweet and media ids, strategies tried, variants and selected
URL). Nothing is sent to a server or stored automatically.

### permissions

- `downloads` — starts one download per click and reports how it went.
- `storage` — saves the max quality setting, the interface language and the
  session counter.
- `activeTab` — lets the toolbar button access the tab you're viewing without
  requesting the `tabs` permission.
- `x.com` and `twitter.com` access — lets Kino add its save button to X.
- `video.twimg.com` and `pbs.twimg.com` access — the media hosts Kino accepts
  for downloads and size lookups.

### third parties

Kino doesn't share data with anyone. A download goes straight to X's CDN and is
subject to X's own privacy policy. If Chrome Sync is on, Chrome may sync your
settings as part of its browser sync; that's a Chrome feature, not a Kino
service.

### changes

If this policy changes, the updated version will ship with a Kino update and
carry a new effective date.

## español

### resumen

- Kino no recopila, transmite, vende ni comparte datos personales.
- Sin servidores, cuentas, analíticas, telemetría ni código remoto.
- Todo se ejecuta en local, en tu navegador.

### qué guarda Kino

- Tus ajustes (`maxQuality` y `language`) se guardan con `chrome.storage.sync`
  para mantener la opción de máxima calidad y el idioma de la interfaz entre
  sesiones. Si usas Chrome Sync, Chrome puede sincronizarlos; Kino no tiene
  servidor.
- `kinoSessionCount` (un número) y `kinoPending` (ids de descargas en curso) se
  guardan con `chrome.storage.session`. Chrome borra estos datos al terminar la
  sesión del navegador.
- No se guarda nada más.

### qué lee Kino y qué pide a la red

En `x.com` y `twitter.com`, Kino lee el DOM de la página y los datos públicos
del vídeo que X ya ha cargado: el elemento de vídeo y sus fuentes, los datos
del reproductor (props de React), las URLs de las miniaturas y el JSON
incrustado `video_info.variants`. Solo los usa para localizar reproductores,
mostrar el botón de guardado y calcular las calidades disponibles cuando pasas
el ratón o pulsas. Todo ocurre en local.

Si esos datos no están disponibles, Kino observa en modo de solo lectura las
respuestas GraphQL que X solicita mientras navegas. Guarda en memoria, solo
durante la página actual, los datos públicos de las variantes (id del contenido
y `video_info.variants`). Esa caché se descarta al recargar, no se almacena ni
se envía a ningún sitio y no genera peticiones de red adicionales.

Al abrir el menú de calidad, Kino pide a Chrome que envíe peticiones `HEAD` de
solo lectura al CDN de X (`video.twimg.com` o `pbs.twimg.com`) para las
variantes mostradas y lee la cabecera `Content-Length` para mostrar el tamaño
real de cada archivo. Esas peticiones no descargan el vídeo, no incluyen
credenciales y solo guardan en memoria los tamaños obtenidos.

Al pulsar guardar, Kino pide a la API de descargas de Chrome que descargue el
archivo elegido directamente desde el CDN de X a tu carpeta de Descargas. Kino
no actúa como intermediario, no sube ni inspecciona el archivo. Tampoco lee
cookies, tokens de autenticación, mensajes directos ni el historial de
navegación, y nunca descarga nada por su cuenta.

Si una descarga falla y pulsas «copiar diagnóstico», Kino copia al portapapeles
un diagnóstico JSON local (versión de la extensión, idioma de la interfaz,
error, ruta de la página, identificadores del autor, del tuit y del contenido,
estrategias probadas, variantes y URL seleccionada). Nada se envía a un servidor
ni se guarda automáticamente.

### permisos

- `downloads`: inicia una descarga por clic e informa de cómo ha ido.
- `storage`: guarda la opción de máxima calidad, el idioma de la interfaz y el
  contador de la sesión.
- `activeTab`: permite que el botón de la barra de herramientas acceda a la
  pestaña que tienes abierta sin pedir el permiso `tabs`.
- acceso a `x.com` y `twitter.com`: permite a Kino añadir su botón de guardado
  en X.
- acceso a `video.twimg.com` y `pbs.twimg.com`: los servidores de medios que
  Kino acepta para descargar archivos y consultar tamaños.

### terceros

Kino no comparte datos con nadie. La descarga va directamente al CDN de X y
queda sujeta a la política de privacidad de X. Si tienes Chrome Sync activado,
Chrome puede sincronizar tus ajustes como parte de su sincronización; es una
función de Chrome, no un servicio de Kino.

### cambios

Si esta política cambia, la versión actualizada llegará con una actualización de
Kino e indicará una nueva fecha de vigencia.

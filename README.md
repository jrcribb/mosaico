# Mosaico

Mosaico es una página de una sola pieza para reunir videos de YouTube, radios por Internet, transmisiones de video y páginas web en una grilla adaptable. El catálogo se guarda en el navegador. No necesita instalar programas, frameworks ni servicios propios; YouTube se reproduce mediante su API oficial de reproductor.

## Abrir Mosaico

Abrí `mosaico.html` en un navegador moderno. También podés alojar el archivo en un sitio HTTPS. YouTube y algunas páginas requieren HTTPS o `localhost`; si los abrís directamente como archivo local, algunas funciones o reproductores pueden no estar disponibles.

La versión publicada está en [mosaico.jorge-cribb.chatgpt.site](https://mosaico.jorge-cribb.chatgpt.site).

## Primera apertura

Al iniciar por primera vez, Mosaico agrega estos canales al catálogo:

| Alias | Tipo | Estado inicial |
| --- | --- | --- |
| A24 | YouTube | Activo |
| LN+ | YouTube | Activo |
| TN | YouTube | Activo |
| Crónica | YouTube | Activo |
| 26 | YouTube | Activo |
| CNN | YouTube | Activo |

Los videos activos aparecen en la grilla y empiezan silenciados. Los canales se agregan una sola vez a los catálogos que ya existen; las demás fuentes guardadas se conservan.

## Catálogo y grilla

La botonera general está en la esquina superior izquierda. En una computadora, pasá el cursor por esa zona para mostrarla; también aparece al enfocarla con el teclado. En pantallas táctiles queda visible para que sus botones se puedan tocar.

- **Catálogo**: el botón de menú muestra u oculta la lista lateral.
- **Agregar fuente**: incorpora un canal o una página. Elegí el tipo, pegá su URL o ID de YouTube, asignale un alias y decidí si queda activo.
- **Activar o desactivar una fuente**: usá la casilla junto a su alias en el catálogo. Desactivar una fuente la oculta de la grilla, pero la conserva en el catálogo.
- **Mostrar fuentes**: activa las fuentes guardadas. Todas las radios seleccionadas quedan visibles, agrupadas de a tres por tarjeta. Mosaico avisa antes de activar más de 30 fuentes porque pueden consumir muchos recursos.
- **Desactivar fuentes**: detiene las fuentes activas y las oculta de la grilla.
- **Buscar y filtrar**: buscá por alias o grupo y, cuando corresponda, filtrá por lista IPTV. Los catálogos extensos se muestran en páginas.
- **Controles del video**: al pasar el cursor sobre una tarjeta aparecen sus controles. En pantallas táctiles, tocá la tarjeta para mostrarlos.
- **Enfocar**: el icono de enfoque amplía esa tarjeta sobre las demás. Cerrá el enfoque con su botón o la tecla `Esc`.

La grilla ocupa el espacio disponible y reorganiza las tarjetas al cambiar el tamaño de la ventana. La página oculta las barras de desplazamiento; el catálogo usa páginas que caben en el panel y flechas para recorrerlas sin desplazamiento.

## Reproducción y audio

Cada tarjeta tiene controles para reproducir o pausar, detener, activar o silenciar el audio, enfocar y abrir la fuente fuera de Mosaico. El enlace externo puede reproducir sonido independientemente de la regla de audio de Mosaico.

Mosaico mantiene un solo audio habilitado a la vez. Al activar el audio de otro video, silencia el anterior. Los videos comienzan silenciados y necesitan una acción del usuario para reproducirse con sonido. En los directos de YouTube, Mosaico vigila si el reproductor se queda más de 25 segundos detrás y lo adelanta automáticamente hacia el borde en vivo. La API permite estimar ese retraso porque en un directo su duración representa el tiempo transcurrido desde el inicio.

Las radios se reproducen una por vez. Al cambiar de radio, Mosaico intenta aplicar un fundido de salida y entrada de medio segundo. El navegador o el stream pueden limitar este efecto. Cambiar a otra fuente detiene las radios.

Los controles también permiten mantener la pantalla encendida mientras Mosaico está visible, cuando el navegador admite esa función. El sistema operativo puede liberar esa opción o suspender la reproducción al bloquear el teléfono. Iniciar sesión en YouTube abre la página oficial de Google; Mosaico no recibe la contraseña y la sesión Premium no garantiza que un video insertado siga sonando con la pantalla apagada.

## Tipos de fuente

- **YouTube**: pegá un ID o una URL de YouTube (`watch`, `youtu.be`, `shorts`, `live` o `embed`). El reproductor requiere conexión y puede no permitir insertar algunos videos.
- **Radio online**: usá la dirección directa de una transmisión de audio, por ejemplo MP3, AAC o un HLS compatible. La página del proveedor por sí sola normalmente no es una dirección de audio.
- **Video / stream directo**: usá una dirección de video accesible por el navegador, por ejemplo MP4. HLS (`.m3u8`) funciona sólo si el navegador lo reproduce de forma nativa.
- **Página web**: Mosaico intenta abrirla dentro de la tarjeta. Algunos sitios bloquean la inserción; en ese caso, abrila con el enlace externo. No se puede controlar directamente el audio interno de una página externa.

Las fuentes deben usar HTTPS cuando Mosaico está publicado en HTTPS. Los navegadores bloquean contenido HTTP inseguro dentro de una página HTTPS.

## Importar y exportar el catálogo

El botón de configuración abre un editor de texto con una fuente por línea, separada por tabuladores. El formato es:

```text
ALIAS	URL	TIPO	ESTADO
A24	https://www.youtube.com/watch?v=ArKbAx1K-2U	youtube	ACTIVO
TELEFE Rosario	https://www.youtube.com/watch?v=-vXfVikRPTw	youtube	INACTIVO
```

1. Elegí **Exportar** y copiá el contenido del cuadro de texto.
2. En el otro equipo, abrí el botón de configuración y pegá el contenido. Podés editar las filas antes de importar.
3. Elegí **Importar y reemplazar catálogo** y confirmá el reemplazo.

La importación valida el conjunto completo antes de aplicarlo. Cada fila debe tener alias, URL, tipo y estado válidos; si una fila tiene un problema, Mosaico indica cuál y conserva el catálogo actual. Se aceptan los tipos `youtube`, `radio`, `web` y `video`; como estado, `ACTIVO` o `INACTIVO`. En YouTube se acepta una URL o un ID. La importación reemplaza las fuentes del catálogo; las listas IPTV administradas se conservan, pero sus canales deben volver a importarse si no figuran en la configuración pegada.

## Listas IPTV

Abrí **Listas IPTV** en la botonera para:

- Importar una o varias listas M3U desde una URL, una URL por línea.
- Importar archivos `.m3u` o `.m3u8`.
- Suscribirte al catálogo de [IPTV-org](https://iptv-org.github.io/). La lista se actualiza cada seis horas mientras Mosaico está abierto y al volver a abrirlo si ya venció el intervalo. Podés pausar la actualización automática o actualizarla manualmente.
- Buscar canales, filtrar por lista y eliminar listas.

Los canales nuevos importados quedan guardados e inactivos. Si falla una actualización, Mosaico conserva la última copia. El servidor de la lista debe permitir su lectura desde el navegador (CORS); si no, descargá el archivo e importalo. La actualización automática sólo puede funcionar cuando la página está abierta y conectada. Una lista IPTV de canales `.m3u` no es lo mismo que un stream HLS `.m3u8` de video.

El reproductor depende del navegador y de cada servidor. HLS requiere soporte nativo; no se admiten DRM ni URLs que necesiten cabeceras especiales.

## Ventana separada

El botón **Separar ventana** abre Mosaico en una ventana emergente compacta. Si el navegador bloquea las ventanas emergentes, permitilas para el sitio y volvé a pulsar el botón. La botonera general aparece al pasar el cursor por la esquina superior izquierda.

El navegador controla sus propias barras, certificados y avisos de cookies. Mosaico no puede quitarlos ni ocultar mensajes que un reproductor o sitio externo muestra dentro de su contenido.

## Guardado y privacidad

El catálogo, el estado activo, los alias y las listas se guardan en `localStorage` del navegador. No hay una cuenta de Mosaico ni una base de datos central. Los datos del archivo local, el sitio publicado y otros navegadores quedan separados; usá la exportación e importación para copiarlos entre equipos.

Borrar los datos del sitio en el navegador también borra el catálogo guardado ahí. La suscripción IPTV-org descarga la lista cuando corresponde, pero no guarda una copia del archivo M3U completo.

## Ayuda rápida

- **No aparece una tarjeta**: comprobá que la fuente esté activa en el catálogo.
- **No se oye**: pulsá el control de audio de esa tarjeta. El navegador puede pedir una acción manual para iniciar la reproducción.
- **YouTube no carga**: verificá conexión y HTTPS. Algunos videos no permiten inserción o pueden tener restricciones del propietario.
- **La radio falla**: comprobá que la dirección sea un stream directo accesible por HTTPS, no una página web.
- **No se importa una lista URL**: el servidor puede bloquear solicitudes desde otros sitios; descargá el archivo y cargalo localmente.
- **No se ve una página web en la tarjeta**: el sitio puede prohibir su inserción. Probá el enlace externo.
- **No se abre la ventana separada**: habilitá ventanas emergentes para Mosaico.
- **No ves tus fuentes en otro navegador**: exportá el catálogo del primero e importalo en el segundo.


## Navegación en TV y ajuste de ventana

El catálogo muestra sólo los canales que caben en su altura. Usá las flechas de página anterior/siguiente al pie para recorrerlos sin hacer scroll. También podés usar Page Up y Page Down con el foco en el panel. La búsqueda y los filtros siguen disponibles.

El botón con icono **Reorganizar ventana · conservar filas** ajusta la proporción de las tarjetas y solicita redimensionar la ventana para reducir las franjas vacías, tomando 16:9 como referencia. Conserva la cantidad de filas actuales, aunque la última tenga menos canales. Esa cantidad se mantiene al redimensionar hasta que cambie el número de fuentes activas.

El ajuste del tamaño funciona cuando el navegador lo permite, normalmente en una ventana abierta con **Separar ventana**. Las pestañas comunes y los navegadores de TV pueden impedirlo; Mosaico muestra un aviso y conserva las filas sin prometer que la ventana cambió de tamaño. Las franjas que formen parte de la imagen emitida no se pueden eliminar de esta forma.


El primer botón de la botonera general permite **contraerla o expandirla**. Al contraerla queda únicamente una flecha visible para volver a abrirla, también en la ventana separada. El navegador recuerda esta preferencia. Contraer la botonera no cierra el catálogo ni detiene las transmisiones.


## Radios: visibilidad, reproducción y sonido

Las radios visibles se agrupan en tarjetas de hasta tres emisoras, con controles independientes. La cuarta radio ocupa una nueva tarjeta. Marcar una fuente como activa significa mostrarla; no inicia su reproducción.

Reproducir inicia la radio y cambia a Detener. Detener corta la conexión sin ocultar la ficha. Silenciar mantiene la reproducción sin sonido y conserva la ficha. Sólo el botón de ocultar o la casilla del catálogo la retiran de la grilla.

Sólo una radio se reproduce a la vez: al iniciar otra, la anterior termina su fade de salida y se detiene antes de iniciar la nueva, que entra con fade. Sólo una fuente controlada por Mosaico tiene sonido; al seleccionar un video se detiene la radio, y al seleccionar una radio se silencian los videos. Páginas externas y enlaces abiertos fuera de Mosaico conservan las limitaciones de control del navegador.

### Ciclo de radios
Cada radio muestra siempre su estado (detenida, conectando, reproduciendo o silenciada). La que reproduce se destaca en verde. La casilla «En el ciclo» incluye o excluye la emisora y se guarda localmente; inicialmente todas están incluidas. El botón circular de cada tarjeta pasa a la siguiente radio visible incluida, en el orden del catálogo, y vuelve al principio al llegar al final. El ciclo es común a todas las tarjetas de radios. La anterior se detiene con fade antes de iniciar la siguiente. Si sólo hay una, se reinicia; sin radios incluidas, el botón queda deshabilitado.

### Distribución de radios por ciclo
Las radios visibles incluidas en el ciclo se reúnen en una sola tarjeta con una grilla interna adaptable. Las excluidas se reúnen en otra tarjeta. La casilla discreta «Ciclo» cambia la agrupación inmediatamente. El botón para avanzar queda en la esquina superior derecha de la tarjeta del ciclo. Esta distribución reemplaza el límite anterior de tres radios por tarjeta.

Los reportes se encuentran organizados dentro de la carpeta _reports. Este se compone de dos partes, la primera, se encuentra entre los delimitadores '---'

**layout**: Corresponde a la capa que utilizará para el despliegue de este contenido, para este caso "report" el cual se encuentra dentro de la carpeta "_layouts" bajo el mismo nombre (report.html).

**published**: Solo permite dos valores (true,false) el cual permite publicar o despublicar (borrador) un reporte.

**highlighted**: Solo permite dos valores (true,false). Solo un reporte debe ser destacado, el cual aparecerá en la portada del sitio.

**title**: Título del reporte

**description**: Descripción de un reporte, pequeño extracto del reporte.

**author**: Nombre del monitor, comunidad, investigador a cargo del reporte.

**published_at**: Fecha en formato ISO-8601 (ejemplo: 2005-08-15T15:52:01+0000) 

**country**: País afectado (Perú, Bolivia, Ecuador)

**main_image**: Corresponde a la imagen que aparecerá en portada acompañando la descripción de un reporte.

**lat**: Corresponde a la latitud geográfica donde se encuentra un problema.

**lng**: Corresponde a la longitud geográfica donde se encuentra un problema.

**zoom**: Corresponde al nivel de zoom con el que se generará la imagen geográfico de un reporte.

La segunda parte corresponde al reporte en si, este debe ser escrito debajo del último delimitador '---',
permite código HTML y Markdown
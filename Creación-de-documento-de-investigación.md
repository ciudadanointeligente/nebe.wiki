Las investigaciones/documentos se encuentran organizados dentro de la carpeta _investigations. Este se compone de dos partes, la primera, se encuentra entre los delimitadores '---'

**layout**: Corresponde a la plantilla que se utilizará para el despliegue del contenido, para este caso "investigation" el cual se encuentra dentro de la carpeta "_layouts" bajo el mismo nombre (investigation.html).

**highlighted**: Solo permite dos valores (true,false). Solo una investigación/documento debe ser destacado, el cual aparecerá en la portada del sitio.

**published**: Solo permite dos valores (true,false) el cual permite publicar o despublicar (borrador) una investigación/documento.

**title**: Título de la investigación/documento

**description**: Pequeña descripción de una investigación/documento.

**date**: Fecha en formato ISO-8601 (ejemplo: 2005-08-15T15:52:01+0000) 

**author**: Nombre del Investigador a cargo de la investigación/documento.

**link**: enlace a la investigación/documento puede estar localmente o en la nube.

**chapters**: conjunto de arreglo que contiene title y permalink. La variable Title hace referencia al título que contendrá el capítulo, el cual se verá reflejado en el costado derecho del artículo. La variable permalink hace referencia al ancla que permitirá alcanzar el contenido de la investigación.

El contenido de la investigación puede ser escrito usando [Markdown](https://daringfireball.net/projects/markdown/basics) y/o HTML

####Imágenes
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

###Imágenes

Para insertar imágenes existen dos métodos: Markdown y HTML

Markdown, se debe usar el siguiente formato:

`![Título Imagen](//i.imgur.com/jXh99iH.jpg)`

HTML, se puede usar alguno de los siguientes formatos:

Imágen alineada a la derecha del contenido

`<div class="pull-right img-content">
	<img alt="Mapa Bolivia" class="img-responsive" src="https://upload.wikimedia.org/wikipedia/commons/thumb/e/e2/Bolivia_location_map.svg/250px-Bolivia_location_map.svg.png">
</div>`

Imágen alineada a la izquierda del contenido

`<div class="pull-left img-content">
	<img alt="Mapa Bolivia" class="img-responsive" src="https://upload.wikimedia.org/wikipedia/commons/thumb/e/e2/Bolivia_location_map.svg/250px-Bolivia_location_map.svg.png">
</div>`

Imágen en el contenido

`<img alt="Mapa Bolivia" class="img-responsive" src="https://upload.wikimedia.org/wikipedia/commons/thumb/e/e2/Bolivia_location_map.svg/250px-Bolivia_location_map.svg.png">`

###Videos

Los videos deben ser insertados como iframe, Youtube, Vimeo y otros servicios en la nube permiten esto. El código para la inserción de estos es:

Para videos con formato 16:9

`<div class="embed-responsive embed-responsive-16by9">`
	`<iframe width="640" height="360" src="https://www.youtube.com/embed/LRvr3eGghVI?rel=0&amp;controls=0&amp;showinfo=0" frameborder="0" allowfullscreen></iframe>`
`</div>`

Para videos con formato 4:3

`<div class="embed-responsive embed-responsive-4by3">`
	`<iframe width="640" height="360" src="https://www.youtube.com/embed/LRvr3eGghVI?rel=0&amp;controls=0&amp;showinfo=0" frameborder="0" allowfullscreen></iframe>`
`</div>`
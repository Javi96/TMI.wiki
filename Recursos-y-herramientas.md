Entre los recursos y librerías que hemos usado para nuestro proyecto podemos distinguir dos finalidades: la construcción de la propia app y la implementación de las distintas funcionalidades.

# Construcción de la aplicación

### [Android Studio](https://developer.android.com/studio)
La app ha sido desarrollada de forma nativa para dispositivos con sistema operativo Android, siendo necesario al menos una versión igual o superior a Android 4.1.x. Para un proyecto de estas características, y teniendo en cuenta la gran cantidad de documentación existente, el entorno de desarrollo más adecuado es Android Studio. Para evitar posibles problemas por incompatibilidad el equipo acordó trabajar con la versión Android Studio 3.3.2.

### [Room](https://developer.android.com/topic/libraries/architecture/room)
La base de datos que sirve como soporte para las funcionalidades se ha construído con Room. La principal ventaja que presenta esta tecnología es que nos proporciona una capa de abstracción más que SQLite a la vez que disponemos de las mismas capacidades. Otro beneficio de Room es que permite la verificación de las queries en tiempo de compilación y no necesita de constantes actualizaciones en caso de cambios en el esquema de la base de datos. La información almacenada en Room es automáticamente _casteada_ a objetos de Java, y viceversa.

### [Adobe Xd](https://www.adobe.com/es/products/xd.html)
Es el editor gráfico que hemos usado para crear los assets de la aplicación. Nos decantamos por esta herramienta debido a su facilidad de uso y adaptación a nuestro proyecto al necesitar diseños simples.

# Implementación de funcionalidades
Podemos considerar que la aplicación se ha planteado para satisfacer dos funcionalidades: escaneo de un menú para la generación automática de una lista de la compra y escaneo de los ingredientes de los que se dispone el usuario.

## Escaneo del menú y generación de la lista de la compra
A través de la cámara de su móvil el usuario podrá tomar una imagen de su dieta y se extraerá el texto que en esta aparezca. A continuación se obtendrán los platos y se consultará en la API de Edamam los ingredientes necesarios para su preparación. Para cada ingrediente se identificará la cantidad y la unidad de medida y comparando con el inventario del usuario se generará la lista de la compra.

### [Google Cloud Vision (Detect Text API)](https://cloud.google.com/vision/docs/ocr)
Este servicio de Google permite al usuario el reconocimiento de texto a través de la cámara del móvil. A través de esta función el usuario podrá escanear su dieta y la app la traducirá las imágenes a texto. A continuación se realiza un procesado para identificar los distintos paltos.

### [Flask](http://flask.pocoo.org/)
Para minimizar el número de llamadas a servicios externos se ha desarrollado una API utilizando Flask, la cual actúa como intermediaria. Esta API es la responsable de obtener los ingredientes necesarios para la preparación de cada plato así como de las tareas de procesado del lenguaje natural para extraer la información relevante.

### [Edamam](https://developer.edamam.com/edamam-docs-recipe-api)
Es una API nutricional que utilizamos como fuente de conocimiento para la búsqueda de recetas y sus ingredientes. Para cada plato podemos encontrar varias recetas por lo que de entre todas seleccionaremos la más apropiada. A continuación se procesará la lista de ingredientes para adaptarla a un formato con el que nos resulte más sencillo trabajar.

### [Spacy](https://spacy.io/)
Es una librería gratuita open-source escrita en Python utilizada para tareas de procesamiento de lenguaje natural. Se utiliza durante la obtención de ingredientes para realizar extracción de entidades, es decir, aquellos términos relevantes dentro de la frase. Esto nos permite identificar el nombre de los ingredientes y su unidad de medida.

## Escaneo de los ingredientes de los que se dispone
A través de la cámara el usuario podrá tomar fotos de los ingredientes que tiene. Para cada una de estas imágenes se identificará el contenido y el usuario podrá especificar la cantidad de la que dispone y una unidad de medida. Por cada foto se realizará una consulta que nos devolverá varias etiquetas, las cuales filtraremos a partir de un diccionario de ingredientes generado previamente mediante web scraping.

### [Google Cloud Vision (Label Detection API)](https://cloud.google.com/vision/docs/detecting-labels)
Para acceder a este servicio es necesaria la creación de un proyecto en Google Cloud Platform, la habilitación de esta API y la generación de las correspondientes credenciales. Cada consulta nos devuelve una lista de etiquetas de las cuales nos interesa el descriptor y la puntuación. Asumiremos que el contenido de la imagen será el de la etiqueta con mayor puntuación y cuyo descriptor figure en el diccionario de ingredientes.

### [Beautiful Soup](https://www.crummy.com/software/BeautifulSoup/bs4/doc/)
Es una librería escrita en Python utilizada para la extracción de datos de HTML y ficheros XML. El diccionario de ingredientes se ha generado a partir del web scraping de la siguiente [página](https://food.ndtv.com/ingredient).
Cada categoría se explora extrayendo los distintos ingredientes para posteriormente generar un documento .json o .csv con los pares clave-valor (ingrediente-categoría). Este documento se utilizará para el filtrado de las etiquetas, por los que su contenido limita el dominio de ingredientes reconocibles.
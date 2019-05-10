# Tecnologías utilizadas

La principal funcionalidad que debe implementar nuestra aplicación es el procesado tanto de imágenes como de texto.
Para el desarrollo vamos a utilizar las siguientes tecnologías:

## Gestión del proyecto

- **Github:** como plataforma para el control de versiones. Alojará el repositorio de todo el material y será utilizada como
  herramienta de gestión para coordinar la actividad del equipo y la distribución de las tareas. Seguiremos un sistema basado
  en issues, las cuales serán asignadas a cada integrante del grupo y revisadas por el resto.

## Desarrollo de la aplicación

- **Android Studio:** la aplicación se desarrollará de forma nativa para el sistema operativo Android usando Android Studio
  como entorno de trabajo. Será requisito necesario una versión de sistema operativo igual o superior a Android 4.0.3 
  IceCreamSandwich.

- **SQLite:** para la gestión de la base de datos local asociada a la aplicación. En esta se almacenarán los productos de los que dispone el usuario y se utilizará como referencia para identificar los ingredientes pendientes para elaborar las recetas.
  Al tratarse de una versión ligera es perfecta para su utilización en dispositivos móviles.
  
- **Java/C++:** Java es el principal lenguaje para el desarrollo de aplicaciones Android. En base a esto deberemos identificar aquellas tecnología compatibles y fácilmente integrables. En caso de necesidad, Android Studio también nos proporciona la posibilidad de programar parte de la aplicación en C++.

 - **Python:** Dada la necesidad de procesar y extraer entidades de sentencias en lenguaje natural, también utilizaremos el lenguaje predilecto para ello, Python. Este lenguaje, a parte de facilitar enormemente la dicha tarea, nos daacceso a múltiples librerías o tecnologías con un gran potencial para resolver nuestro problema. 

## Tecnologías para reconocimiento de imágenes y procesamiento del lenguaje natural
  
- **Text Recognition API de Google:** para el reconocimiento de texto en imágenes.<br/>
  https://developers.google.com/vision/android/text-overview
  
  Esta API nos permite la detección de texto a tres niveles:
  - **Bloque:** un conjunto de líneas como podrían ser un párrafo o una columna.
  - **Línea:** un conjunto de palabras contiguas localizadas en el mismo eje.
  - **Palabras:** un conjunto de caracteres alfanuméricos localizados en el mismo eje.
  
  ![texto](https://developers.google.com/vision/images/text-structure.png)
  
  Esto puede sernos de utilidad para extraer más información y facilitar la identificación de alimentos almacenados en latas,
  bricks, etc.


- **SpaCy:** para el procesamiento de sentencias en lenguaje natural.<br/>

  https://spacy.io/

  Nuestro sistema deberá analizar y extraer la información relevante de múltiples sentencias en lenguaje natural. Para ello, utilizará la librería SpaCy. Dicha librería proporciona funcionalidades de análisis y procesamiento de sentencias en lenguaje natural. Esto nos permitirá, dado un texto, identificar y extraer los fragmentos realmente relevantes para nuestro sistema y facilitar el procesamiento de la información.

  Una ocasión en el que el sistema deberá realizar esta funcionalidad será cuando, utilizando la API de Edamam, obtenga la receta asociada a un plato. La receta que nos proporcionará dicha API consistirá en un conjunto de sentencias en lenguaje natural. Utilizando esta tecnología, obtendremos los ingredientes asociados a cada una de las sentencias obtenidas.
 

  ![texto](https://spacy.io/vocab_stringstore-1d1c9ccd7a1cf4d168bfe4ca791e6eed.svg)

- **TextRazor y Dandelion:** Para la obtención de entidades de usa sentencia en lenguaje natural.<br/>

  APIs que realizan, entre otras tareas, la identificación y extracción de entidades contenidas en una cierta sentencia en lenguaje natural. Se acceden a sus funcionalidades a través de mensajes HTTP en los cuales se introduce la sentencia a analizar. 
 
  Al acceder a sus funcionalidades vía HTTP, no requiere un lenguaje de programación específico para utilizarlo. Tan solo es necesario que dicho lenguaje permita, mediante una librería o su propia implementación, realizar mensajes HTTP.

  Por otro lado, para que los mensajes HTTP realizados lleguen a su destino, es necesario que es sistema esté conectado a Internet de forma que, si no hay conexión a Internet, el sistema no puede acceder a los servios de estas APIs.

- **OpenCV:** para análisis de imágenes y detección de objetos.<br/>
  https://opencv.org/
  
  OpenCV es una librería *open source* con soporte para Android y Java y diseñada para rendir eficientemente en aplicaciones
  en tiempo real. Para su utilización será necesaria la creación y entrenamiento de un modelo de aprendizaje para la detección
  y distinción de distintos alimentos haciendo uso de la cámara del móvil.
 
  ![texto](http://answers.opencv.org/upfiles/14285711591298042.png)
  

  ## Tecnologías para la implementación de Servicios REST

- **Flask:** para desplegar el servicio REST que soportará las operaciones de obtención de ingredientes. 
  http://flask.pocoo.org/

  Consiste en una librería que permite, de forma cómoda y eficiente, implementar y lanzar servicios REST en Python. 

  El sistema lo utiliza para implementar un servicio REST que soportará todas las operaciones de obtención de ingredientes y el correspondiente procesamiento de las sentencias en lenguaje natural que la obtención de ingredientes implica. De esta forma, se libera a la aplicación final de un conjunto de operaciones cuyo coste computacional es elevado y además se unifica en un único dispositivo, lo que nos permite tener un mayor control y seguimiento de su funcionamiento.

  ## Identificación de ingredientes
  
- **Edamam API:** para obtener los ingredientes de cada receta utilizaremos la API buscador de recetas de Edamam.
  https://developer.edamam.com/es/api-recetas-edamam-documentacion

  Tras el procesado de la dieta se enviarán consultas HTTPS a las correspondientes URL para obtener los JSON de distintas
  recetas. Entre la información devuelta encontraríamos:
  
  - Base con más de 200,000 de recetas.
  - Base de datos de recetas normalizada.
  - Lista de ingredientes.
  - Nutrición detallada para cada receta
  - Filtros por calorías y dietas
  - Declaración de alérgenos
  
  **Ejemplo:** https://test-es.edamam.com/search?q=ensalada
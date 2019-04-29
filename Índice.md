# Reconocimiento de entidades en texto
Una de las principales funcionalidades que proporciona nuestra aplicación es la extracción de texto a partir de imágenes. Sin embargo, ese texto requiere de un procesado para extraer la información útil que necesitamos.
El objetivo sería la identificación de los distintos elementos que componen una dieta (fechas y platos) y la extracción de los ingredientes necesarios para llevarla a cabo.

Para ello nuestra aplicación hará uso de dos API para procesamiento de lenguaje natural: Dandelion (enfocada hacia la extracción de entidades) y TextRazor (más enfocada hacia el análisis sintáctico del texto).

## Dandelion
De entre las múltiples funcionalidades que nos proporciona esta API nos hemos centrado en la extracción de entidades.
En la consulta se deben incluir al menos el texto a procesar y la clave de usuario. Opcionalmente podremos incluir como parámetro el idioma (por defecto se detecta automáticamente), el número máximo de entidades a mostrar y los atributos de las entidades que nos interesan.

![Dandelion API](https://github.com/Javi96/TMI/blob/wiki/wiki/dandelion1.png)

En nuestro caso debemos filtrar los resultados para identificar aquellas entidades relacionadas con nuestro dominio. Dandelion integra los tipos y categorías de DBpedia, una base de datos masiva con información semántica de diversas entidades construida a partir de la información contenida en Wikipedia. Esto nos permite seleccionar fácilmente aquellos términos relacionados con "comida".

![Dandelion API](https://github.com/Javi96/TMI/blob/wiki/wiki/dandelion2.png)

## TextRazor
Esta API también nos proporciona extracción de entidades, además de un análisis profundo del texto. De las funcionalidades que nos ofrece nos centraremos en la extracción de grupos nominales con el fin de identificar expresiones temporales, las cuales no conseguimos con la anterior API.

![TextRazor API](https://github.com/Javi96/TMI/blob/wiki/wiki/textrazor1.png)

Para la extracción de entidades TextRazor también incorpora los tipos de DBpedia. Sin embargo, en este caso utilizaremos los tipos de Freebase ya que nos permiten una mayor precisión en la categorización y por lo tanto un filtrado más eficiente.

![TextRazor API](https://github.com/Javi96/TMI/blob/wiki/wiki/textrazor2.png)

# Reconocimiento de imágenes
Una vez que ya sabemos todos los ingredientes que vamos a necesitar llega el momento de ver lo que tenemos por casa. Para ahorrarnos la pesada tarea de apuntar cada cosa utilizaremos la cámara del móvil. El usuario sacará fotos a los ingredientes que tenga y estos se registrarán en el "inventario" del usuario. En base a esto se generará la lista de la compra para seguir la dieta.

El reconocimiento de imágenes no es una tarea sencilla y para ello necesitaremos de entrenar un modelo. Como simplemente queremos identificar el contenido de la imagen optaremos orcrear un modelo de clasificación utilizando Keras, una API de redes neuronales de alto nivel compatible con TensorFlow.

## Paso 1: recopilando el material
Para que nuestro modelo sirva de algo primero tendremos que entrenarlo y para ello vamos a necesitar de gran cantidad de imágenes. En este caso, obtendremos las imágenes mediante webscrapping en Google Images. Para ello buscaremos el ingrediente y haremos scroll hasta que tengamos suficiente fotos. En ese momento abriremos las herramientas de desarrollador y ejecutaremos el script. Esto generará un documento con las urls de las imágenes y simplemente tendremos que descargarlas en un directorio utilizando el fichero de python.

![Keras Model](https://github.com/Javi96/TMI/blob/wiki/wiki/keras1.png)

## Paso 2: preparando las imágenes
Lo primero que deberíamos hacer para facilitar un correcto entrenamiento del modelo sería limpiar el conjunto descargado de aquellas imágenes no representativas del ingrediente que queremos identificar.

![Keras Model](https://github.com/Javi96/TMI/blob/wiki/wiki/keras2.png)

Una vez que tengamos una colección abundante de imágenes y para poder entrenar fácilmente nuestro modelo es necesario que todas sean del mismo tamaño. En nuestro caso, para reducir el consumo de memoria y aligerar el posterior procesado, hemos optado por una resolución de 400x300. Para redimensionar todo el bloque de imágenes hemos utilizado la página de [Bulk Resize Photos](https://bulkresizephotos.com/).

![Keras Model](https://github.com/Javi96/TMI/blob/wiki/wiki/keras3.png)

## Paso 3: preparando el conjunto de entrenamiento
Repetiremos el proceso tantas veces como ingredientes queramos identificar almacenando cada grupo de fotos en un directorio distinto. Todos estos directorios los colocaremos dentro de una carpeta "data" y constituirán nuestro conjunto de entrenamiento.

## Paso 4: definiendo la red neuronal
El la carpeta "pyimagesearch" se encuentra el fichero python que define la red neuronal. Esta la crearemos de forma secuencial, añadiendo distintos tipos de capas de forma sucesiva. Debemos especificar las dimensiones de nuestras imágenes así como el número de componentes que definen un píxel. Principalmente utilizaremos capas convolucionales 2D porque son las mejores resultados proporcionan en el reconocimieno de imágenes. Debemos prestar atención a la complejidad de la red neuronal ya que el entrenamiento del modelo supondrá una elevada carga de trabajo para el equipo.

## Paso 5: entrenando el modelo
Para entrenar el modelo utilizaremos el fichero python "train_network.py". En el momento de ejecutarlo le pasaremos como parámetro el dataset (nuestro carpeta data con los directorios de las imágenes) y el fichero donde queremos que guarde el modelo, por ejemplo "test.model". Es importante que la carpeta data tenga el formato mencionado en el apartado 3.

Las variables que definen el entrenamiento son las siguientes:
* EPOCHS: número de iteraciones.
* INIT_LR: ratio de aprendizaje (velocidad a la que aprenderá el modelo).
* BS: tamaño del bloque. El entrenamiento se realizará analizando las imágenes por grupos.
* n_classes: número de clases con las que vamos a trabajar.

El proceso de entrenamiento comienza con la carga de las imágenes. A cada una se le asignará una etiqueta/clase en función del directorio en el que estaba contenida. Debemos asegurarnos que el tamaño de las imágenes y el número de etiquetas dsitinats asignadas se corresponden con el contenido de nuestro dataset.

Una vez cargadas todas las imágenes se crearán dos conjuntos, uno de entrenamiento y otro de validación, en nuestro caso con una proporción de 80% y 20%. A continuación se procederá al entrenamiento del modelo, mostrando para cada iteración las precisiones obtenidas para conjunto. Al finalizar el proceso se generará el modelo, ya listo para ser utilizado.
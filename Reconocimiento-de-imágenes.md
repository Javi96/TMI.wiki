# Reconocimiento de imágenes
Una vez que ya sabemos todos los ingredientes que vamos a necesitar llega el momento de ver lo que tenemos por casa. Para ahorrarnos la pesada tarea de apuntar cada cosa utilizaremos la cámara del móvil. El usuario sacará fotos a los ingredientes que tenga y estos se registrarán en el "inventario" del usuario. En base a esto se generará la lista de la compra para seguir la dieta.

## Solución 1 - Creación de un modelo en Keras
El reconocimiento de imágenes no es una tarea sencilla y para ello necesitaremos entrenar un modelo. Como simplemente queremos identificar el contenido de la imagen optaremos por crear un modelo de clasificación utilizando Keras, una API de redes neuronales de alto nivel compatible con TensorFlow.

### Paso 1: recopilando el material
Para que nuestro modelo sirva de algo primero tendremos que entrenarlo y para ello vamos a necesitar de gran cantidad de imágenes. En este caso, obtendremos las imágenes mediante webscrapping en Google Images. Para ello buscaremos el ingrediente y haremos scroll hasta que tengamos suficiente fotos. En ese momento abriremos las herramientas de desarrollador y ejecutaremos el script. Esto generará un documento con las urls de las imágenes y simplemente tendremos que descargarlas en un directorio utilizando el fichero de python.

![Keras Model](https://github.com/Javi96/TMI/blob/wiki/wiki/keras1.png)

### Paso 2: preparando las imágenes
Lo primero que deberíamos hacer para facilitar un correcto entrenamiento del modelo sería limpiar el conjunto descargado de aquellas imágenes no representativas del ingrediente que queremos identificar.

![Keras Model](https://github.com/Javi96/TMI/blob/wiki/wiki/keras2.png)

Una vez que tengamos una colección abundante de imágenes y para poder entrenar fácilmente nuestro modelo es necesario que todas sean del mismo tamaño. En nuestro caso, para reducir el consumo de memoria y aligerar el posterior procesado, hemos optado por una resolución de 400x300. Para redimensionar todo el bloque de imágenes hemos utilizado la página de [Bulk Resize Photos](https://bulkresizephotos.com/).

![Keras Model](https://github.com/Javi96/TMI/blob/wiki/wiki/keras3.png)

### Paso 3: preparando el conjunto de entrenamiento
Repetiremos el proceso tantas veces como ingredientes queramos identificar almacenando cada grupo de fotos en un directorio distinto. Todos estos directorios los colocaremos dentro de una carpeta "data" y constituirán nuestro conjunto de entrenamiento.

### Paso 4: definiendo la red neuronal
El la carpeta "pyimagesearch" se encuentra el fichero python que define la red neuronal. Esta la crearemos de forma secuencial, añadiendo distintos tipos de capas de forma sucesiva. Debemos especificar las dimensiones de nuestras imágenes así como el número de componentes que definen un píxel. Principalmente utilizaremos capas convolucionales 2D porque son las mejores resultados proporcionan en el reconocimieno de imágenes. Debemos prestar atención a la complejidad de la red neuronal ya que el entrenamiento del modelo supondrá una elevada carga de trabajo para el equipo.

### Paso 5: entrenando el modelo
Para entrenar el modelo utilizaremos el fichero python "train_network.py". En el momento de ejecutarlo le pasaremos como parámetro el dataset (nuestro carpeta data con los directorios de las imágenes) y el fichero donde queremos que guarde el modelo, por ejemplo "test.model". Es importante que la carpeta data tenga el formato mencionado en el apartado 3.

Las variables que definen el entrenamiento son las siguientes:
* EPOCHS: número de iteraciones.
* INIT_LR: ratio de aprendizaje (velocidad a la que aprenderá el modelo).
* BS: tamaño del bloque. El entrenamiento se realizará analizando las imágenes por grupos.
* n_classes: número de clases con las que vamos a trabajar.

El proceso de entrenamiento comienza con la carga de las imágenes. A cada una se le asignará una etiqueta/clase en función del directorio en el que estaba contenida. Debemos asegurarnos que el tamaño de las imágenes y el número de etiquetas dsitinats asignadas se corresponden con el contenido de nuestro dataset.

Una vez cargadas todas las imágenes se crearán dos conjuntos, uno de entrenamiento y otro de validación, en nuestro caso con una proporción de 80% y 20%. A continuación se procederá al entrenamiento del modelo, mostrando para cada iteración las precisiones obtenidas para conjunto. Al finalizar el proceso se generará el modelo, ya listo para ser utilizado.

## Solución 2 - Identificación de las imágenes a través de Google Cloud Vision
La creación de un modelo entrenado es una tarea muy compleja que requiere de una gran cantidad de datos y capacidad de cómputo. Si no podemos cumplir estos requisitos correctamente, una posible alternativa sería la utilización de la API Google Cloud Vision. Esta nos proporciona funcionalidades que van desde el reconocimiento facial y de objetos hasta el etiquetado de imágenes.

### Paso 1: creación de un proyecto en Google Cloud
Para poder acceder a los servicios de esta API debemos crear previamente un proyecto de Google Cloud y habilitarla. Una vez creado debemos generar las credenciales para el acceso, en nuestro caso con un ApiKey será suficiente. De forma gratuita dispondremos de 1000 consultas mensuales.

![Keras Model](https://github.com/Javi96/TMI/blob/wiki/wiki/google_cloud1.png)

### Paso 2: creación del dataset de palabras relacionadas con ingredientes
De entre las funcionalidades de Google Vision, nosotros haremos uso del etiquetado de imágenes. De entre todas las posibles palabras que nos serán devueltas nos interesa identificar aquellas que hacen referencia a un ingrediente.

![Keras Model](https://github.com/Javi96/TMI/blob/wiki/wiki/google_cloud2.png)

La página https://food.ndtv.com/ingredient nos proporciona numerosas listas con material de interés. Mediante *web scraping* crearemos un diccionario que contendrá numerosos ingredientes, así como la categoría a la que pertenecen. Este lo almacenaremos en un fichero JSON para su posterior utilización como filtro para los resultados conseguidos con Google Vision.

![Keras Model](https://github.com/Javi96/TMI/blob/wiki/wiki/google_cloud3.png)

### Paso 3: identificación del ingrediente
En nuestra app tomaremos una imagen a través de la cámara y la enviaremos a la API para su análisis. Como respuesta recibiremos una serie de etiquetas con un descriptor y una puntuación. Debido a la complejidad que supone la tarea de reconocimiento de imágenes asumiremos como correcta la etiqueta con mayor puntuación cuyo descriptor figure en la lista de ingredientes generada anteriormente.

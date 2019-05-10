# Obtención de los ingredientes de un plato

Para obtener los ingredientes que nos faltan para cumplir una dieta, es necesaria la obtención de los ingredientes asociados a cada plato de dicha dieta.

En este apartado de la documentación vamos a ver qué componentes del sistema participan para lograr dicha tarea y cómo la realizan, analizando cada paso que se sigue para ello.

## Componentes 
* **Servicio Rest:** consiste en el punto de acceso a los componentes del sistema encargados de obtener los ingredientes asociados a un cierto plato y realizar procesamiento de sentencias en lenguaje natural. Está implementado en Python y utiliza la librería Flask para lanzar el servicio que responderá a los mensajes HTTP realizados por los demás componentes del sistema. En función de la petición (vía HTTP) recibida, utilizará un componente u otro (de los descritos a continuación) para generar la respuesta apropiada.

* **Módulo de obtención de los ingredientes:** componente del sistema encargado de interactuar con la API Edamam y obtener los ingredientes asociados a un cierto plato. El resultado de la interacción con la API es un conjunto de sentencias en lenguaje natural que contienen los ingredientes deseados. Entonces, este componente utilizará el módulo de extracción de entidades para obtener dichos ingredientes y formateará como corresponda el resultado para proporcionar una respuesta a quien ha realizado la petición vía HTTP.

* **Módulo de extracción de entidades:** es el encargado de extraer las entidades de las sentencias en lenguaje natural mediante el análisis y el procesamiento de estas. En función de cómo se configure, esta extracción se puede realzar accediendo a la API de Dandelion o utilizando la librería SpaCy.

* **Almacenamiento caché del sistema:** el sistema almacena el resultado de las peticiones realizadas por los usuarios. Entonces, en el caso de que se realice una petición que se procesó previamente, el sistema devolverá la respuesta que el sistema calculó en su momento.

## Funcionamiento

### Paso 1: Obtención de la receta

Dado el nombre de un plato, representado mediante una cadena de caracteres, se busca si dicha cadena aparece en el almacenamiento caché del sistema. En el caso de que la respuesta se encuentre en el almacenamiento caché, se devuelve la respuesta almacenada. Si no, se realiza una petición HTTP a la API de Edamam para obtener la receta asociada.

Para ello, primero se formatea el nombre del plato para evitar que la existencia de caracteres inválidos o espacios en blanco impidan que se pueda realizar la petición. Luego, se realiza dicha petición mediante un mensaje GET, utilizando la librería de Python urllib.

La respuesta a esta petición consistirá en un objeto JSON que incluirá múltiples recetas. De entre todas estas se selecciona la receta cuyo título tiene un mayor índice de similitud semántica con la cadena de caracteres introducida por el usuario.

![Dandelion API](https://github.com/Javi96/TMI/blob/wiki/wiki/recipe_text.png)


### Paso 2: Extracción de los ingredientes

Al seleccionar la receta que encaja más con el nombre del plato, extraemos de ella un conjunto de sentencias en lenguaje natural que representan el contenido textual de la propia receta.

Para cada una de estas sentencias, se extrae (si es posible):
* El número de unidades.
* La medida/métrica a la que hace referencia esas unidades.
* El nombre del ingrediente.

![Dandelion API](https://github.com/Javi96/TMI/blob/wiki/wiki/dict_tort.png)


Para obtener el nombre del ingrediente, se puede utilizar:
* **API de Edamam:** en ese caso el sistema realizará una llamada vía HTTP a dicha API y formateará los resultados para obtener las entidades de la sentencia. De entre todas las entidades que devuelve, se selecciona aquella cuya temática es "comida" o alguna similar. 
* **Librería SpaCy:** si se selecciona esta librería, la extracción de las entidades se realizará de forma local y no se realizará ninguna llamada vía HTTP. 

### Resultado

El resultado de los pasos anteriores será un diccionario que contendrá el nombre del plato buscado y una lista con diccionarios. Para cada diccionario se indicará el número de unidades, la medida o métrica asociada a las unidades (kg, litros, etc) y el nombre del ingrediente.

Esta respuesta se almacenará en el sistema para evitar realizar este mismo procesamiento en un futuro.

![Dandelion API](https://github.com/Javi96/TMI/blob/wiki/wiki/tortilla_result.png)


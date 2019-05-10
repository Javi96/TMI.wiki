# Reconocimiento de entidades en texto
Una de las principales funcionalidades que proporciona nuestra aplicación es la extracción de texto a partir de imágenes. Sin embargo, ese texto requiere de un procesado para extraer la información útil que necesitamos.
El objetivo sería la identificación de los distintos elementos que componen una dieta (fechas y platos) y la extracción de los ingredientes necesarios para llevarla a cabo.

Para ello nuestra aplicación hará uso de una librería y dos APIs para procesamiento de lenguaje natural:

## SpaCy

SpaCy consiste en una librería de código abierto implementada en Python y Cython para realizar operaciones avanzadas de procesamiento de sentencias en lenguaje natural.

En la actualidad es una de las librerías de procesamiento de lenguaje natural más utilizadas en la industria, junto a Stanford NLP y NLTK gracias al amplio abanico de funcionalidades que ofrece, a la eficiencia con la que estas operaciones están implementadas y a su extensa documentación.

Además, al estar implementada en Python, permite su acceso mediante el lenguaje más utilizado para implementar tareas de procesamiento de sentencias en lenguaje natural. Stanford NLP, por ejemplo, está implementado en Java y, si se desea acceder desde Python, es necesario realizar peticiones vía HTTP a una API implementada en Java, lo que disminuye considerablemente el rendimiento del sistema implementado.

Dicho esto, el sistema utiliza SpaCy para obtener las entidades (ingredientes) que se encuentran dentro de la receta que nos proporciona la API Edamam. 

Utilizando dicha librería, se realizan una serie de operaciones para extraer los ingredientes que incluye cada frase de la receta:
* Eliminación de los caracteres numéricos. 
* Eliminación de las palabras asociadas a cantidades o medidas (kg, some, tablespoons, etc).
* Eliminación de los términos con un único caracter.
* Eliminación del texto ubicado entre paréntesis.
* Análisis sintáctico y semántico del texto resultante.
* Obtención del núcleo de la sentencia resultante junto a los dos adjetivos asociados (si existen).

![Dandelion API](https://github.com/Javi96/TMI/blob/wiki/wiki/SPACY.png)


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

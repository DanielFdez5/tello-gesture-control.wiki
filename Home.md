# Estructura del proyecto
En el siguiente apartado, se mostrará la estructura del proyecto, se recuerda que todos los archivos que se mencionan, tienen un archivo con traducción anglosajona y otro para los usuarios hispanohablantes. Para comprender cómo funciona y dónde se encuentran los principales archivos de ejecución:

Se irá recorriendo las carpetas y archivos, viendo lo que es cada una:

*** venv: **contiene el entorno virtual creado con Python 3.7.6 y el conjunto de librerías para ejecutar el código desarrollado.

*** main.py: **dicho archivo contiene el menú principal que se verá al ejecutar el proyecto, como se observa durante su ejecución permite ejecutar cada una de las funcionalidades en dos idiomas distintos inglés y español, además de permitir hacer un testeo antes de ejecutar estas funcionalidades.

*** Tested: **dicha carpeta contiene los siguientes archivos: FlyingDemo, ImageDemo y TestedConnection. Estos archivos, son los encargados de testear que el dron funcione correctamente realizando pruebas de vuelo, imagen y conexión.

*** KeyboardControl: **la siguiente carpeta contiene la funcionalidad que permite al usuario controlar al dron desde el puesto en tierra, para ello son necesarios los siguientes archivos: KeyboardControl y KeyPressModule. Donde KeyPressModule es el encargado de reconocer la tecla que se presiona y desde KeyboardControl se asocia a las teclas un movimiento a realizar. Además de estos archivos, dentro de la carpeta se encuentra otra llamada saved, en dicha carpeta se guardan las fotos que se toman desde el dron en esta funcionalidad.

*** HandGestures: **dicha carpeta contiene la funcionalidad que permite al usuario controlar el dron mediante gestos realizados con la mano y sus articulaciones, para ello es necesario el archivo llamado HandGestureResult. Además del archivo mencionado, dentro de la carpeta se puede encontrar otra llamada saved, esta carpeta es la contenedora de las fotos que son tomadas desde el dron utilizando la funcionalidad.

*** FaceFollowing: **esta carpeta contiene la funcionalidad que permite al usuario utilizar la funcionalidad de seguimiento facial, para ello es necesario el archivo llamado FaceFollowingResult.

*** BodyGestureDetection: **dicha carpeta contiene la funcionalidad que permite al usuario controlar el dron mediante gestos realizados con el cuerpo además del seguimiento corporal, para ello es necesario el archivo llamado BodyGestureDetectionResult. Además de dicho archivo, dentro de la carpeta se puede encontrar otra llamada saved, esta carpeta contiene las fotos que son tomadas desde el dron utilizando la funcionalidad.

*** TestForDevelopmentHand, TestForDevelopmentFace y TestForDevelopmentBody: **las siguientes carpetas contienen las pruebas realizadas con la aeronave y la cámara del equipo, además de archivos fundamentales usadas como base para el desarrollo total de las funcionalidades.
 
# Explicación del uso del proyecto
Para ejecutar el proyecto, se debe descargar o importar el código del proyecto, tras esto, hay que situarse el archivo main.py y ejecutarlo (Ctrl + Mayus + F10 o si se hace clic derecho sobre al archivo y dentro de las opciones Run “main”). 
Al ejecutarlo, se verá el siguiente menú, en este menú se debe elegir el idioma en el que se quiere ejecutar el programa y ver la información relacionada con el dron o salir del menú:

* Si se escribe 1 y se pulsa “Enter”, se mostrará las funcionalidades y el menú en español.
* Si se escribe 2 y se pulsa “Enter”, se mostrará las funcionalidades y el menú en inglés.
* Si se escribe 3 y se pulsa “Enter”, el programa terminará.

A partir de este punto, únicamente se mostrará las funcionalidades en español, ya que las funcionalidades son exactamente las mismas, pero traducidas tanto en el código, como los comentarios y la información relacionada que aparece en el dron. Por consiguiente, se verá a continuación una a una las funciones ejecutadas.

Existen tres primeras pruebas, que se deben realizar si es de tus primeras veces ejecutando el software, ya que para facilitar la corrección de errores más comunes. Si eres un usuario avanzado este tipo de pruebas no hace falta que las sean realizadas; por lo que se podría pasar directamente a ejecutar las funcionalidades. Como pruebas se facilita el testeo de la conexión con el dron, este mostrará por pantalla si el dron está conectado y si la prueba es satisfactoria. Un segundo test, para probar que el dron pueda volar sin problemas, en la cual esta preconfigurado para que el dron realice los movimientos básicos. Y un último test, dónde se prueba que existe conexión con la cámara y que esa es capaz de ejecutarse en el equipo. 

Para ejecutar la prueba de conexión, una vez que se ha introducido el idioma, se debe escribir 1 y pulsar la tecla “Enter” tras esto comenzará a conectarse con el dron. Una vez finalizada la prueba, regresará al menú dónde se deben escoger las funciones.

Para ejecutar la prueba de vuelo, una vez que se ha introducido el idioma, se debe escribir 2 y pulsar la tecla “Enter” tras esto comenzará el dron a despegar, y realizará los movimientos establecidos. Una vez finalizada la prueba, regresará al menú dónde se deben escoger las funciones.

Para ejecutar la prueba de la cámara, una vez que se ha introducido el idioma, se debe escribir 3 y pulsar la tecla “Enter” tras esto comenzará la prueba de la cámara del dron. Una vez finalizada la prueba, regresará al menú dónde se deben escoger las funciones.

Una vez hecho esto, se procede a ejecutar el resto de las funciones. Para ejecutar la primera funcionalidad de Seguimiento facial, o transcrita en el menú del software desarrollado como FaceFollowing, una vez introducido el idioma, se debe escribir en el menú principal 4 y pulsar la tecla “Enter” tras esto, comenzará a ejecutarse la función desarrollada.


Una vez comience a ejecutarse, este se levantará del suelo a una altura aproximada a la cara de una persona que mide 1.75 m, fallarán los primeros frames que entren en la cámara (éste es un error de la librería con el códec de vídeo que todavía no está resuelto por parte del autor), y ya se podrá ver la cámara del dron en la pantalla del equipo y cómo cuando un sujeto se muestra a la cámara este, le detecta la cara y comienza a seguirle de forma automática, en el cual se busca que la cara del individuo quede siempre centrada en la cámara del dron; es en esto, en lo que se basa el movimiento del dron. (Véase la ilustración 92)

 
Ilustración 92: Funcionalidad detectando y siguiendo un rostro facial (2022)
Para ejecutar la segunda funcionalidad de Seguimiento corporal, o transcrita en el menú del software desarrollado como BodyGestureDetection, una vez introducido el idioma, se debe escribir en el menú principal 5 y pulsar la tecla “Enter” tras esto, comenzará a ejecutarse la función desarrollada (véase la Ilustración 93).

 
Ilustración 93: Ejecutar la función Seguimiento Corporal mediante la opción 5 (2022)

Una vez comience a ejecutarse, este se levantará del suelo a una altura aproximada a la cara de una persona que mide 1.75 m, fallarán los primeros frames que entren en la cámara (éste es un error de la librería con el códec de vídeo que todavía no está resuelto por parte del autor), y ya se podrá ver la cámara del dron en la pantalla del equipo y cómo cuando un sujeto se muestra a la cámara este, le detecta el cuerpo y comienza a seguirle de forma automática, en el cual se busca que el cuerpo del individuo quede siempre centrado en la cámara del dron; es en esto, en lo que se basa el movimiento del dron.

Además de lo comentado anteriormente, el dron es capaz de detectar varias movimientos, que son los siguientes:

•	Brazos arriba: este movimiento activará función de seguimiento corporal (Véase la ilustración 94).

 
Ilustración 94: Gesto de brazos arriba en Seguimiento Corporal (2022)
•	Brazos en posición T: este movimiento desactivará la función de seguimiento corporal (Véase la Ilustración 95).

 
Ilustración 95: Gesto de brazos en posición T en Seguimiento Corporal (2022)

•	Brazos cruzados: este movimiento activará la función selfi, que tras 3 segundos de cuenta atrás tomará una foto (Véase la Ilustración 96).

 
Ilustración 96: Gesto de brazos cruzados en Seguimiento Corporal (2022)

Para ejecutar la tercera funcionalidad de Asociación y ejecución de acciones mediante gestos, o transcrita en el menú del software desarrollado como HandGestureDetection, una vez introducido el idioma, se debe escribir en el menú principal 6 y pulsar la tecla “Enter” tras esto, comenzará a ejecutarse la función desarrollada (Véase la Ilustración 97).

 
Ilustración 97: Ejecutar la función de Asociación y ejecución de acciones mediante gestos con la opción 5 (2022)
Una vez comience a ejecutarse, este se levantará del suelo a una altura aproximada a la cara de una persona que mide 1.75 m, fallarán los primeros frames que entren en la cámara (éste es un error de la librería con el códec de vídeo que todavía no está resuelto por parte del autor), y ya se podrá ver la cámara del dron en la pantalla del equipo y cómo cuando un sujeto se muestra a la cámara este, le detecta la cara y comienza a seguirle de forma automática, en el cual se busca que la cara del individuo quede siempre centrada en la cámara del dron; es en esto, en lo que se basa el movimiento del dron (Véase la Ilustración 98).

 
Ilustración 98: Ejecución de la función Asociación y ejecución de acciones mediante gestos (2022)

Además de lo comentado anteriormente, el dron es capaz de detectar varias movimientos realizados con la mano, que son los siguientes:

•	Mano abierta: este movimiento desactivará la función se seguimiento (Véase la Ilustración 99).

 
Ilustración 99: Gesto de parar con las manos (2022)

•	Dedo índice, corazón y anular levantado: este movimiento activará la función de seguimiento (Véase la Ilustración 100).

 
Ilustración 100: Gesto de seguir con las manos (2022)

•	Dedo índice levantado: este movimiento le enviará al dron el comando para que este suba (Véase la Ilustración 101).

 
Ilustración 101: Gesto de arriba con las manos (2022)

•	Dedo pulgar levantado: este movimiento le enviará al dron el comando para que este baje (Véase la Ilustración 102).

 
Ilustración 102: Gesto de abajo con las manos (2022)
•	Dedo índice y corazón levantados: este movimiento le enviará al dron el comando para que se desplace a la derecha (Véase la Ilustración 103).

 
Ilustración 103: Gesto de derecha con las manos (2022)

•	Dedo meñique y pulgar levantados: este movimiento le enviará al dron el comando para que se desplace a la izquierda (Véase la Ilustración 104).

 
Ilustración 104: Gesto de izquierda con las manos (2022)

•	Dedo meñique, índice y pulgar levantados: este movimiento activará la función selfi, que tras 3 segundos de cuenta atrás tomará una foto (Véase la Ilustración 105).

 
Ilustración 105: Gesto de selfi con las manos (2022)
Para ejecutar la última funcionalidad de control del dron desde el puesto en tierra, o transcrita en el menú del software desarrollado como Tomar control desde el PC, una vez introducido el idioma, se debe escribir en el menú principal 7 y pulsar la tecla “Enter” tras esto, comenzará a ejecutarse la función desarrollada. Esta función consiste en poder desplazar y tomar fotos con el PC, para ello se han implementado las siguientes teclas para su correcto uso:

•	Tecla IZQUIERDA: desplaza el dron hacia la izquierda.

•	Tecla DERECHA: desplaza el dron hacia la derecha.

•	Tecla ARRIBA: desplaza el dron hacia delante.

•	Tecla ABAJO: desplaza el dron hacia atrás.

•	Tecla W: el dron sube en altura.

•	Tecla S: el dron baja en altura.

•	Tecla A: el dron rota hacia la izquierda.

•	Tecla D: el dron rota hacia la derecha.

•	Tecla Q: el dron aterriza.

•	Tecla E: el dron despega.

•	Tecla ESPACIO: el dron toma una foto.

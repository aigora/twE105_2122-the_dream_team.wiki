
#### Bienvenidos twE105_2122-the_dream_team wiki!
### Hotel Encantado
### Descripción
Se trata de un juego basado en la historia de un personaje que trata de escapar de un hotel encantado.
En este hotel el jugador se va encontrando con distintos personajes que le imponen una serie de acertijos y según la respuesta el destino del jugador es uno u otro.
También incluye opciones de camino que el jugador deberá elegir conduciéndole a retos diferentes.
El juego cuenta con tres niveles de dificultad:
- Fácil
- Medio
- Difícil

El jugador decidirá por que nivel optar y comenzar a jugar.
Este jugador cuenta con una serie de vidas que podrá ir usando a lo largo del juego y si logra llegar vivo al final habrá finalizado el juego victoriosamente.

### Comparación objetivos y resultados

### Guía uso
En la primera ventana que aparece es la siguiente:

![](https://github.com/aigora/twE105_2122-the_dream_team/blob/master/Images/inicio.PNG)

Aquí debes elegir una de las opciones por ejemplo si seleccionas la primera opción **jugar** que seria la función principal aparecerá lo siguiente:

![](https://github.com/aigora/twE105_2122-the_dream_team/blob/master/Images/3.PNG)

Aquí en esta imagen ya hemos seleccionado la siguiente opción de **iniciar sesión** que es lo que debes hacer si ya te has registrado en el juego, te pedirá que introduzcas tu usuario y contraseña y si lo haces de forma correcta te dejara continuar.(El juego almacena la información de cada usuario en ficheros)

Si no te has registrado debes hacerlo pulsando la opción número 2 que te pedirá un usuario y una clave que comparará con el fichero almacenado para que no sea igual a ningún otro usuario registrado.

Lo siguiente que te pedirá ser el nivel en el que deseas jugar y a partir de ahí que comience el juego.

El juego esta basado en una serie de acertijos que debes responder hasta agotar sus vidas. Existen acertijos de tipo numérico y de tipo **char**, es decir se debe responder con una letra.


### Funciones
Las funciones implementadas son las siguientes:
- `int FicheroUsuarios(struct usuario info[], int *nUsuarios)`
- `void IniciarSesion(int *nUsuarios,struct usuario info[])`
- `void CrearUsuarios(int *nUsuarios,struct usuario info[])`
- `int preguntamatematicas(float solucion)`
- `int preguntatest(char solucion)`
La primera lo que realiza es abrir el fichero en el que están almacenados los datos de los usuarios (usuario y contraseña) y lee el número de usuarios que hay en el fichero.
La segunda lo que hace es relee el fichero buscando que el usuario y la contraseña coincidan con los que hay en el fichero.
La tercera lo que hace es primero pedir el nombre con el que quieres registrarte y mirar si coincide con alguno que haya en el fichero. Sino coincide lo que hace es añadirlo al fichero con la contraseña.
Estas dos últimas funciones funcionan de forma similar se basan en devolver un contador que evalúa si la respuesta que se ha introducido coincide con la opción marcada como correcta y va sumando hasta tres o dos en cada pregunta como máximo. La solución correcta se pone en el **main** y la función simplemente se encarga de compararlo.
Para el sistema de vidas se realiza mediante este contador que ha sido devuelto que será comparado con el máximo y llevará a una decisión u otra.

### Ficheros
Hay dos ficheros, el primero es de almacenamiento de los usuarios y contraseñas y el segundo es en el que vienen redactadas las intrucciones del juego para cada nivel.

![](https://github.com/aigora/twE105_2122-the_dream_team/blob/master/Images/Fichero%20Contrase%C3%B1as.png)
![](https://github.com/aigora/twE105_2122-the_dream_team/blob/master/Images/Fichero%20intrucciones.png)

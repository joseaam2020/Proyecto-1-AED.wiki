
***
**Introduccion**
Para este proyecto se asigno la implementacion de Monster TecG. Este es un juego de cartas que permite la comunicacion de dos jugadores por medio de sockets utilizando el protocolo Json. Los jugadores comienzan con una cierta cantidad de mana, la cual se utiliza para invocar las carta,y una cantidad de vida que dismunye con los ataques de las cartas hsata llegar a cero. Existen tres tipos de cartas: esbirros, secretos y hechizos, los caules pueden utilizarse y responden a eventos dentro de la partida. Los jugadores reciben un deck de cartas aleatorio implementado como una pila y, además. la partida es guardada por medio de una lista doble enlazada que puede ser visualisada durante la partida.

**Diagrama de clases**
![]([[https://github.com/joseaam2020/Proyecto-1-AED/blob/main/clases.PNG]])
**Diagrama de arquitectura**

**Estructuras de datos desarrolladas**
Para Este pryecto se utilizaron tres tipos de listas: la lista simple, la lista doblemente enlazada y la lista circular. Cada una se utilizo en diferentes situaciones, la lista simple siendo util para guardar series de datos de manera fácil y rapida, la lista doblemente enlazada para guardar el historial de la partida y a lista circular para guardar la mano de los jugadores. Para cada una de estas listas se desarrollo un diferente tipo de nodo que cumpliera con las caracteristcas necesarias y metodos que permitieran insertar, eliminar y recuperar los datos guardados en las listas. 

Además de la listas se utilizó un arreglo de pila para guardar las cartas de la baraja, que funcionó de manera conveniente para conseguir cartas en el orden necesario que pudieran ser agregadas a las manos de los jugadores. 
**Algoritmos desarrollados**
**Lecciones aprendidas**
Jose Arroyo: Durante este proyecto aprendí como comunicarme con mi compañero en el transcurso de un proyecto más extenso, ya que había que usar de manera eficiente el tiempo de reuniones para la planeacion del codigo, de tal manera que el proyecto diera resultados optimos. Estoy satisfecho con la manera en que nos comunicamos, ya que es la primera vez que la integracion del codigo de ambos no genero problemas severos. También durante este periodo aprendí a utilizar de mejor manera las herramientas de IntelliJ, como lo es la herramienta para crear GUI y la herramienta para facilitar la visualizacion de Github, las cuales aceleraron el proceso de desarrollo del proyecto. Además, otra lección que aprendi durante este proyecto es la de la busqueda de informacion, ya que al tener problemas con el codigo (en especial la implementación del servidor para Sockets) tuve que desarrollar mis habilidades de busqueda hasta poder encontrar la solución dada a mi problema utilizando fuentes como StackOverFlow y la documentacion de Java dada por Oracle. > 1. * 
# DOCUMENTACIÓN

### Introducción
Somos Jaume Cané y Saúl Timoteo y hemos desarrollado Reforesting Bears, un juego donde un grupo de tres osos se turnan para coger salmones en el rio. Está basado en el juego diseñado en la asignatura _Disseny conceptuals dels videojocs_ e implementado con Phaser.

### Descripción de diseño
Hemos decidido implementar el juego totalmente en Phaser, incluido menú de pausa, con un script base y otros tres separados para los diferentes animales con los que se puede interactuar. Todos los assets y sonidos han sido escogidos y modificados de internet. Por lo que hace al menú principal este fue implementado con ayuda de Vue y con el logo hecho en SVG y animado en CSS.

### Partes más relevantes de la implementación
A destacar caben las máquinas de estados que facilitan la lectura, versatilidad y cooperación que hemos utilizado para el movimiento del jugador y el enemigo Rata. Además la creación de los tres objetos que representan los tres animales vuelven a facilitar la comodidad del código haciéndolo mucho más intuitivo.  

### Conclusiones y problemas encontrados
Estamos orgullosos del juego que ha resultado, que partiendo de una base sencilla consigue ser entretenido y divertido y sin ningún cabo suelto. Pese a ello, nos hemos encontrado muchos problemas relacionados principalmente con pequeños detalles de JavaScript que, aunque solucionados con éxito, eran molestos y difíciles de detectar. 

### Enlace al GitHub Pages
[https://github.com/UdG-a-Mimir/ProjecteJocEnEquip](https://github.com/UdG-a-Mimir/ProjecteJocEnEquip)

### Manual de usuario
El objetivo principal del juego es recoger la mayor cantidad de salmones (los peces rojos) posible. Para hacerlo el jugador (el oso) deberá tocar a estos en el rio para acumularlos e ir depositándolos en la cesta que se encuentra a la izquierda. Mientras no los deposite los tendrá en la boca, pudiéndolos perder si le toca una piraña, además de también perder una de las tres vidas de las que dispone. Aún así en la cesta los salmones no se encuentran totalmente a salvo, ya que de vez en cuando puede aparecer una rata que querrá robar. El jugador debe encargarse de acercarse a ella para asustarla y no perder salmones. El movimiento del oso se controla con las flechas del teclado (solo izquierda y derecha) y el menú de pausa con Esc. En este menú además de puede ajustar el volumen del juego arrastrando la bola con el ratón.


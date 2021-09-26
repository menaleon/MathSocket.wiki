## Problema: elección de los componentes y métodos para la interfaz de juego ## 
### Opción 1: método paint() de Swing ### 

Este método ofrecía modelar las casillas como dibujos en la ventana de juego (JFrame); sin embargo, se descartó porque al utilizarla se requería borrar el constructor de la clase de la interfaz de juego. El constructor de la clase interfaz era de suma importancia, pues recibiría como argumento la configuración particular del tablero creado en cada ejecución. Así que por términos de funcionalidad, no se utilizó esta opción.

### Opción 2: botones en matriz ### 

Una vez descartado el método paint(), se decidió probar una matriz de botones con imágenes de fondo. Estos cumplían con los requerimientos de funcionalidad; es decir, el tablero se dibujaba sin problemas. Por otro lado, no contibuían de forma positiva con la apariencia de la interfaz. Al ser botones, el fondo de las imágenes en formato .png resultaba ser el fondo por defecto de un botón. A pesar de que se le asignaron también colores de fondo, la apariencia no no mejoró significativamente. Por lo anterior, esta opción no se utilizó.


### Opción 3: matriz de JLabels ###

Los componentes JLabel de Swing son prácticos para posicionar imágenes individuales y, de hecho, estos se utilizaron para la ventana de inicio. Además, al modelar el tablero de 16 casillas también se obtuvieron buenos resultados, esta vez en formato de matriz, para automatizar la colocación de imágenes. Además, al utilizar estos componentes, la interfaz cobró un nuevo aspecto, mucho mejor en términos de estética y estilo. Al cumplir tanto los requerimientos de funcionalidad así como los criterios estéticos establecidos por los programadores, se consideró como la mejor opción y por ello se decidió implementarla.





## Problema: elección de los componentes y métodos para la interfaz de juego ## 
### Opción 1: método paint de Swing ### 

Este método ofrecía modelar las casillas como dibujos en la ventana de juego (JFrame); sin embargo, se descartó porque al utilizarla se requería borrar el constructor de la clase en donde estaba. El constructor de la clase interfaz era de suma importancia, pues recibiría como argumento la configuración particular del tablero creado en cada ejecución. Así que por términos de funcionalidad, no se utilizó esta opción.

### Opción 2: matriz de JLabels ###

Los componentes JLabel de Swing son prácticos para posicionar imágenes individuales y de hecho estos se usaron para la ventana de inicio. Al modelar el tablero de 16 casillas se quería implementar como una matriz de JLabels; sin embargo, al ejecutar el código, las imágenes no se mostraban. La matriz de JLabels parecía servir cuando los JLabel solo contenía texto. Por ello, no se utilizó esta opción.

### Opción 1: botones en matriz ### 

Tras investigar distintas opciones de crear una interfaz medianamente agradable, se decidió utilizar esta tercera opción de modelar las casillas como una serie de botones que serían programados como una matriz. Esto resultó muy útil, pues permitía implementar el constructor y sí mostraba imágenes. Es decir, cumplió con nuestras necesidades funcionales y estéticas, por lo cual se optó por esta última opción.


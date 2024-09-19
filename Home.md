## Partes del robot PIERO
Parte de Andrés

## Programación IDE del Arduino MEGA
Parte de Enrique

## Programación del Arduino MEGA en el entorno de Simulink
En primer lugar, debemos de considerar que el bloque controlador de salida en Simulink, tiene alguna señal de entrada y la utiliza para realizar alguna actuación en el destino como escribir por un puerto cualquiera. El de entrada en cambio le llega algo de algún sensor y lo que hace es usarlo para hacer cálculos.

Con Simulink, vamos a poder ejecutar los modelos de dos formas, por un lado simulándolos que se ejecutan en nuestro ordenador o podemos ejecutarlo en lo que es la placa que conectemos y con la que vamos a controlar el robot.

### Para tener el botón para cargarlo en el Arduino, vamos a tener que descargar "Simulink Coder".

Para crear las funciones en Simulink, vamos a usar un bloque llamado S-Function Builder que lo que va a hacer es generarnos el código en C que se necesita para programar la placa. Para configurar este bloque lo que se hace es definir las entradas, las salidas y los parámetros que van a afectar. En todos ellos se debe de especificar si van a ser booleanos, sin signos de 8 bits, con signo, etc. Siempre que se modifique cualquier cosa en el este bloque hay que compilarlo para que los cambios se guarden. Para que se genere el archivo ejecutable que se va a cargar en el arduino, se debe de seleccionar la ventana de "Generate Wrapper TLC" y debe de no estar seleccionado la ventana "Enable access to SimStruct".

Para configurar la inicialización, se deben de estableces los estados continuos y discretos, así como el tiempo de muestreo y el modo (continuo o discreto). Posteriormente, debemos de colocar la condición inicial que para el estado discreto, es 0. Es importante incluir la función pinMode que es la que al ejecutar sobre el Arduino va a hacer que se inicialicen los pines que vayamos a usar, ya que de no incluirla, cuando trabajemos en Simulink todo va a ir bien, pero al cargarlo sobre la placa, los pines no se van a inicializar.

En cuanto a las librerías a incluir, se debe de colocar siempre:
- ifndef MATLAB_MEX_FILE
- include <Arduino.h> 
- endif

Ya que de lo contrario no vamos a poder usar funciones como pinmode o digitalWrite. Aunque resulte sorprendente, lo que se coloque en este panel de librerías no va a acabar en ninguna función, por lo que se va a ubicar al principio de todo, es por eso que es el lugar más recomendable para definir las variables globales, pero no es recomendable usarlas.

Además, se puede trabajar con librerías externas, pero para ello, el compilador debe de saber donde están, para ello deben de estar en la carpeta sobre la que se esté corriendo Matlab (igual que ocurría con las funciones que estaban en carpetas diferentes en Métodos Numéricos). Para usar librerías que estén en C, se debe de incluir el código "extern C" antes de la declaración de la librería para que el compilador pueda conectar con esta librería. Cuando no se puedan conectar bien las librerías externas, el error que va a salir es Undefined Reference.

El error "Variable not defined in this scope" ocurre cuando estamos usando una variable en el panel de actualizar y el de salida. Para solucionarlo se puede definir esa variable como global.

Además haciendo uso de ctrl+M se puede enmascarar parámetros lo cual puede ser útil para que el usuario no pueda cambiar parámetros de pines sin rehacer la función S.

EL bloque de Matlab, permite pasar como parámetro el tiempo de muestreo, lo cual mejora al bloque de función S, ya que como se ha dicho anteriormente, al enmascararlo, para modificar el bloque hay que rehacerlo, en cambio con estos bloques, no
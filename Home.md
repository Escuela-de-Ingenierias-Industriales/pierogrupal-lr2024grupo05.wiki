> Imagen que haré en algún momento

En este repositorio se indicará todo lo que hemos necesitado y realizado para construir nuestro robot móvil PIERO. Desde su diseño y construcción hasta su lógica y control. En esta página inicial se refleja la primera investigación básica que hemos hecho sobre los componentes y la programación en el IDE de Arduino y en Simulink.

1. [Partes del robot](https://github.com/Escuela-de-Ingenierias-Industriales/pierogrupal-lr2024grupo05/wiki#partes-del-robot-piero)
2. [Programación del IDE](https://github.com/Escuela-de-Ingenierias-Industriales/pierogrupal-lr2024grupo05/wiki#programaci%C3%B3n-ide-del-arduino-mega)
3. [Programación en Simulink](https://github.com/Escuela-de-Ingenierias-Industriales/pierogrupal-lr2024grupo05/wiki#programaci%C3%B3n-del-arduino-mega-en-el-entorno-de-simulink)

# Partes del robot PIERO

Primero de todo vamos a conocer los diferentes componentes que formarán el robot. Para conocer los diferentes dispositivos de nuestro PIERO vamos a dividirlos en **sensores** y **actuadores**. Pero primeramente vamos a ver el controlador encargado de toda la lógica.

### Arduino ATmega 2560
Este controlador Arduino será el encargado de dirigir al resto de dispositivos para que el PIERO se comporte de la manera que hemos programado.
> [Enlace de compra de la ATmega 2560](https://es.aliexpress.com/item/4001027660428.html?spm=a2g0o.order_list.order_list_main.9.5ec4194d6XHKfr&gatewayAdapt=glo2esp)

Alguna información relevante para su programación y montaje esta contenida en los respectivos *datasheets*:
> [Datasheet](https://github.com/Escuela-de-Ingenierias-Industriales/pierogrupal-lr2024grupo05/blob/master/Datasheets/Arduino%20Mega%202560-datasheet.pdf) [Pinout](https://github.com/Escuela-de-Ingenierias-Industriales/pierogrupal-lr2024grupo05/blob/master/Datasheets/Arduino%20Mega%202560-pinout.pdf) [Schematic](https://github.com/Escuela-de-Ingenierias-Industriales/pierogrupal-lr2024grupo05/blob/master/Datasheets/Arduino%20Mega%202560-schematics.pdf)

### Sensores
Para que nuestro robot pueda conocer parte del entorno y aspectos relevantes de sus componentes internos haremos uso de los diferentes sensores:

- **2 Sonar US-016:** Para poder medir a que distancia están los objetos que tiene en frente.
  > [Enlace de compra de los US-016](https://es.aliexpress.com/item/4000955640400.html?spm=a2g0o.order_list.order_list_main.44.5ec4194d6XHKfr&gatewayAdapt=glo2esp)

  > [Guía de uso](https://github.com/Escuela-de-Ingenierias-Industriales/pierogrupal-lr2024grupo05/blob/master/Datasheets/Arduino%20Mega%202560-schematics.pdf)

- **2 Sensores de distancia laser VL53L0X:** Alternativa a los sensores anteriores donde también se usa el tiempo de vuelo, pero en este caso con un laser. Útil tener dos para entornos ruidosos o con mucha exposición de luz solar.
  > [Enlace de compra de los VL53L0X](https://es.aliexpress.com/item/1005006293224896.html?spm=a2g0o.order_list.order_list_main.15.5ec4194d6XHKfr&gatewayAdapt=glo2esp)

  > [Datasheet](https://github.com/Escuela-de-Ingenierias-Industriales/pierogrupal-lr2024grupo05/blob/master/Datasheets/Arduino%20Mega%202560-schematics.pdf)

- **Voltímetro:** Para saber en todo momento la tensión de las baterías, y poder monitorizar su descarga.
  > [Enlace de compra del voltímetro](https://es.aliexpress.com/item/32922905194.html?spm=a2g0o.order_list.order_list_main.32.5ec4194d6XHKfr&gatewayAdapt=glo2esp)

- **Sensor de batería:** Para traducir al controlador el estado de la batería, y así poder programar acciones en función de esta.
  > [Enlace de compra del sensor de batería](https://es.aliexpress.com/item/1005006385487339.html?spm=a2g0o.order_list.order_list_main.80.5ec4194d6XHKfr&gatewayAdapt=glo2esp)


### Actuadores
Los que realmente dan vida al robot, los que logran que se mueva o realice diferentes acciones:

- **2 Motores:** Son los que moveran las ruedas del PIERO, logrando así que se mueva. Además este motor tiene también un enconder, por lo que le permitira al controlador saber la distancia que se ha movido cada rueda (en nuestro caso usaremos de 12V y 170 rpm).
El cableado es:
	- Cable rojo-fuente de alimentación positiva del motor(+)(cambio positivo y negativo del motor, la rotación cambiará)
	- Cable blanco: fuente de alimentación negativa del motor(-)(cambio positivo y negativo del motor, la rotación cambiará)
	- Cable amarillo: retroalimentación de señal (un giro del motor tiene 11 señales)
	- Cable verde: retroalimentación de señal (un giro del motor tiene 11 señales)
	- Cable azul-positivo de la fuente de alimentación del codificador (+)(3,3-5V)
	- Cable negro negativo de la fuente de alimentación del codificador (-)(3,3-5V)

  > [Enlace de compra de los motores](https://es.aliexpress.com/item/1005001279982165.html?spm=a2g0o.order_list.order_list_main.122.5ec4194d6XHKfr&gatewayAdapt=glo2esp)

- **Led RGB:** Permitirá realizar diferentes señales visuales dependiendo de la situación. Es un led de accionamiento de cátodo común que se controla mediante entrada PWM, ajustando cada una de las tres entradas (R, G, B) se puede obtener cualquier color.
  > [Enlace de compra del Led RGB](https://es.aliexpress.com/item/1005005992633491.html?spm=a2g0o.order_list.order_list_main.138.5ec4194d6XHKfr&gatewayAdapt=glo2esp)

- **Driver L298N:** Nos permite regular la tensión que le llega en todo momento a los dos motores, para poder así controlar tanto la dirección de giro de cada uno de ellos como la velocidad.
  > [Enlace de compra del L298N](https://es.aliexpress.com/item/1005006208083845.html?spm=a2g0o.order_list.order_list_main.110.5ec4194d6XHKfr&gatewayAdapt=glo2esp)
  
  > [Guía de uso](https://github.com/Escuela-de-Ingenierias-Industriales/pierogrupal-lr2024grupo05/blob/master/Datasheets/L298N%20Motor%20Driver.pdf)


### Otros elementos
Por último, para completar la lista de todo lo que se usará en este proyecto, vamos a indicar otros elementos que también son necesarios para nuestro robot:

- **3 Pilas 18650:** Todo estara alimentado por tres pilas recargables tamaño 18650.
  > [Enlace para comprar las pilas](https://www.nkon.nl/es/rechargeable/li-ion/18650-size/eve-inr18650-35v-3500mah-10-2a.html)

- **Interruptor ON-ON:** Por último para encender y apagar el robot se usará un interruptor ON-ON de tres pines.
  > [Enlace para comprar el interruptor](https://es.aliexpress.com/item/4000413987958.html?spm=a2g0o.order_list.order_list_main.210.5ec4194d6XHKfr&gatewayAdapt=glo2esp)

# Programación IDE del Arduino MEGA

En este apartado se irá tratando la programación del Arduino MEGA conforme vayamos realizando las diferentes funcionalidades de nuestro robot PIERO. Por tanto, partiremos de un boceto de código donde tendremos los comandos más comunes del lDE de Arduino, para usarlo como 'chuleta' y así arrancar con la programación lo más rápidamente posible, hasta haber obtenido la programación al completo de cada uno de los sensores y funcionalidades del robot, así como el control de interrupciones del mismo.

## Comandos básicos para programar en Arduino
```
// DECLARACIÓN DE VARIABLES GLOBALES: Podemos observar cómo se declaran algunos tipos de variables muy comunes que utilizaremos
int entero = 100;
float Tension;
String operador = "+";

// FUNCIÓN QUE VIENE POR DEFECTO Y DONDE INICIALIZAREMOS PINES Y HARDWARE DEL ARDUINO
void setup()
{
 Serial.begin(9600);  // Inicializamos el monitor serie del Arduino para poder visualizar información (Baudios)
 pinMode(7,OUTPUT);   // Comando importantísimo. Declaramos el pin 7 del Arduino como pin de Salida
 pinMOde(8,INPUT);    // Declaramos el pin 8 del Arduino como pin de Entrada
}

// FUNCIÓN QUE VIENE POR DEFECTO Y DONDE CREAREMOS TODO EL CÓDIGO NECESARIO
void loop()
{

// IMPORTANTE: Cuando leemos información Arduino tiene una resolución de 10 bits, sin embargo, para escribir contamos solo con 8 bits
 
// Comandos analógicos
 analogWrite(3,100);  // Primero escribirmos en el pin 3 un valor de 100 (Recordamos que para escribir podemos mandar valores de 0 a 255)
 TensionAnalogica = analogRead(3);  // Almacenamos en la variable TensionAnalogica el valor analógico leído en el pin 3
 Serial.print("El valor de la tensión medida es: ");  // Mostramos por el monitor serie el texto
 Serial.print(TensionAnalogica);
 delay(100)  // Metemos un retardo en milisegundos
 
// Comandos digitales
 digitalWrite(3,HIGH);  // Le mandamos un 1 al pin digital 3
 delay(100);
 digitalWrite(3,LOW);   // Le mandamos un 0 al pin digital 3
 delay(100); 
}
```
## Control de Interrupciones
```
// LOS PINES DIGITALES PARA EL ARDUINO MEGA Y MEGA2560 DISPONIBLES PARA EL USO DE INTERRUPCIONES SON 2, 3, 18, 19, 20, 21 

int ledPin = 3;
int buttonPin = 2;

// Variables Globales
int toggleState;
int lastButtonState = 1;
long unsigned int lastPress;
volatile int buttonFlag;
int debounceTime = 20;


void setup() {

  pinMode(ledPin,OUTPUT);
  PINmODE(buttonPin,INPUT_PULLUP);

  // La interrupción se activará cuando se cumpla el primer parámetro.
  // El segundo parámetro es la función que ejecutará una vez se active la interrupción 
  // (debe ser una función muy corta porque el programa estará bloqueado mientras tanto).
  // El tercer parámetro es el momento en el cual se ejecutará la acción, en este caso con CHANGE 
  // significa con cualquier cambio de valor del flanco, tanto ascendente como descendente (LOW, RISING, FALLING CHANGE).
  
 attachInterrupt(digitalPinToInterrupt(buttonPin),ISR_button,CHANGE);
}

void loop() {

  if((millis() - lastPress) > debounceTime && buttonFlag)
  {
    lastPress = millis();   // Update lastPress
    if (digitalRead(buttonPin) == 0 && lastButtonState == 1)    // If button is pressed and was released last change
    {
      toggleState =! toggleState;   // Toggle the led state (Toggle = Conmutar)
      digitalWrite(ledPin,toggleState);
      lastButtonState = 0;  // Record the lastButtonState
    };
    else if (digitalRead(buttonPin) == 1 && lastButtonState == 0)
    {
      lastButtonState = 1;  // Record the lastButtonState
    }
    buttonFlag = 0;
  }
}

// ISR = Interruption Service Routine
void ISR_button(
  {
    buttonFlag = 1;
  }
```

# Programación del Arduino MEGA en el entorno de Simulink
En primer lugar, debemos de considerar que el bloque controlador de salida en Simulink, tiene alguna señal de entrada y la utiliza para realizar alguna actuación en el destino como escribir por un puerto cualquiera. El de entrada en cambio le llega algo de algún sensor y lo que hace es usarlo para hacer cálculos.

Con Simulink, vamos a poder ejecutar los modelos de dos formas, por un lado simulándolos que se ejecutan en nuestro ordenador o podemos ejecutarlo en lo que es la placa que conectemos y con la que vamos a controlar el robot.

### Para tener el botón para cargarlo en el Arduino, vamos a tener que descargar "Simulink Coder".
Para crear las funciones en Simulink, vamos a usar un bloque llamado S-Function Builder que lo que va a hacer es generarnos el código en C que se necesita para programar la placa. Para configurar este bloque lo que se hace es definir las entradas, las salidas y los parámetros que van a afectar. En todos ellos se debe de especificar si van a ser booleanos, sin signos de 8 bits, con signo, etc. Siempre que se modifique cualquier cosa en el este bloque hay que compilarlo para que los cambios se guarden. Para que se genere el archivo ejecutable que se va a cargar en el arduino, se debe de seleccionar la ventana de "Generate Wrapper TLC" y debe de no estar seleccionado la ventana "Enable access to SimStruct".

Para configurar la inicialización, se deben de estableces los estados continuos y discretos, así como el tiempo de muestreo y el modo (continuo o discreto). Posteriormente, debemos de colocar la condición inicial que para el estado discreto, es 0. Es importante incluir la función pinMode que es la que al ejecutar sobre el Arduino va a hacer que se inicialicen los pines que vayamos a usar, ya que de no incluirla, cuando trabajemos en Simulink todo va a ir bien, pero al cargarlo sobre la placa, los pines no se van a inicializar.

En cuanto a las librerías a incluir, se debe de colocar siempre:
```
ifndef MATLAB_MEX_FILE
include <Arduino.h>
endif
```

Ya que de lo contrario no vamos a poder usar funciones como pinmode o digitalWrite. Aunque resulte sorprendente, lo que se coloque en este panel de librerías no va a acabar en ninguna función, por lo que se va a ubicar al principio de todo, es por eso que es el lugar más recomendable para definir las variables globales, pero no es recomendable usarlas.

Además, se puede trabajar con librerías externas, pero para ello, el compilador debe de saber donde están, para ello deben de estar en la carpeta sobre la que se esté corriendo Matlab (igual que ocurría con las funciones que estaban en carpetas diferentes en Métodos Numéricos). Para usar librerías que estén en C, se debe de incluir el código "extern C" antes de la declaración de la librería para que el compilador pueda conectar con esta librería. Cuando no se puedan conectar bien las librerías externas, el error que va a salir es Undefined Reference.

El error "Variable not defined in this scope" ocurre cuando estamos usando una variable en el panel de actualizar y el de salida. Para solucionarlo se puede definir esa variable como global.

Además haciendo uso de ctrl+M se puede enmascarar parámetros lo cual puede ser útil para que el usuario no pueda cambiar parámetros de pines sin rehacer la función S.

EL bloque de Matlab, permite pasar como parámetro el tiempo de muestreo, lo cual mejora al bloque de función S, ya que como se ha dicho anteriormente, al enmascararlo, para modificar el bloque hay que rehacerlo, en cambio con estos bloques, no
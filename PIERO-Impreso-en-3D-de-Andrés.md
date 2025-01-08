En estas páginas va a ir un resumen de lo más importante del proyecto. Centrándonos en los elementos finales y en los resultados. Para poder ver todo el proyecto más a detalle está la [wiki individual](https://github.com/Escuela-de-Ingenierias-Industriales/Seguimiento_Individual-010000010100011101010000/wiki), donde se explica todo paso a paso y con el orden seguido.

### ÍNDICE
1. [Diseño del PIERO](https://github.com/Escuela-de-Ingenierias-Industriales/pierogrupal-lr2024grupo05/wiki/PIERO-Impreso-en-3D-de-Andr%C3%A9s#dise%C3%B1o-del-piero)
   1. [Modelado](https://github.com/Escuela-de-Ingenierias-Industriales/pierogrupal-lr2024grupo05/wiki/PIERO-Impreso-en-3D-de-Andr%C3%A9s#modelado)
   2. [Impresión](https://github.com/Escuela-de-Ingenierias-Industriales/pierogrupal-lr2024grupo05/wiki/PIERO-Impreso-en-3D-de-Andr%C3%A9s#impresi%C3%B3n)
   3. [Montaje](https://github.com/Escuela-de-Ingenierias-Industriales/pierogrupal-lr2024grupo05/wiki/PIERO-Impreso-en-3D-de-Andr%C3%A9s#montaje)
2. [Cableado del PIERO](https://github.com/Escuela-de-Ingenierias-Industriales/pierogrupal-lr2024grupo05/wiki/PIERO-Impreso-en-3D-de-Andr%C3%A9s#cableado-del-piero)
   1. [Componentes](https://github.com/Escuela-de-Ingenierias-Industriales/pierogrupal-lr2024grupo05/wiki/PIERO-Impreso-en-3D-de-Andr%C3%A9s#componentes)
   2. [Conexiones](https://github.com/Escuela-de-Ingenierias-Industriales/pierogrupal-lr2024grupo05/wiki/PIERO-Impreso-en-3D-de-Andr%C3%A9s#conexiones)
3. [Programación del PIERO](https://github.com/Escuela-de-Ingenierias-Industriales/pierogrupal-lr2024grupo05/wiki/PIERO-Impreso-en-3D-de-Andr%C3%A9s#programaci%C3%B3n-del-piero)
   1. [Pure Pursuit](https://github.com/Escuela-de-Ingenierias-Industriales/pierogrupal-lr2024grupo05/wiki/PIERO-Impreso-en-3D-de-Andr%C3%A9s#pure-pursuit)
   2. [Evitar Obstáculos](https://github.com/Escuela-de-Ingenierias-Industriales/pierogrupal-lr2024grupo05/wiki/PIERO-Impreso-en-3D-de-Andr%C3%A9s#evitar-obst%C3%A1culos)
   3. [Vídeo](https://github.com/Escuela-de-Ingenierias-Industriales/pierogrupal-lr2024grupo05/wiki/PIERO-Impreso-en-3D-de-Andr%C3%A9s#v%C3%ADdeo)

# Diseño del PIERO
Para empezar a hablar del robot, vamos a comentar lo primero que se ve. Uno de los elementos más importantes de mi PIERO es su diseño.

## Modelado
Para darle un toque de personalización y de originalidad se ha optado por diseñar desde 0 todo el chasis del robot. Para ello, inspirándonos en los populares robots de limpieza y en los PIERO de clase, se ha modelado en Solidworks toda la carcasa donde se insertarán los componentes.
> Para tener más información sobre el diseño del chasis se puede leer los puntos [Chasis del PIERO](https://github.com/Escuela-de-Ingenierias-Industriales/Seguimiento_Individual-010000010100011101010000/wiki/Primeros-Controladores-y-Dise%C3%B1o-del-Chasis#chasis-del-piero), [Piero 1.1](https://github.com/Escuela-de-Ingenierias-Industriales/Seguimiento_Individual-010000010100011101010000/wiki/Evitar-paredes-y-PIERO-1.1#piero-11) y [Modelo Definitivo](https://github.com/Escuela-de-Ingenierias-Industriales/Seguimiento_Individual-010000010100011101010000/wiki/Versi%C3%B3n-final#modelo-definitivo) del wiki individual.

![Chasis del PIERO](https://github.com/user-attachments/assets/b9ca634f-7fd9-4aec-9d75-a20350f25d08)

![Modelo del PIERO](https://github.com/user-attachments/assets/d0b256f5-148d-40b1-b21c-d05dc7c094af)

![Modelo del PIERO abajo](https://github.com/user-attachments/assets/6be3b17c-dc34-4525-bc4f-4d3c31b8eafa)

## Impresión
El siguiente paso es imprimirla, para ello se ha laminado con Ultimaker Cura y se ha impreso con la Anycubic Kobra. Con únicamente 235g de filamento (contando soportes) podemos tener nuestro chasis resistente como una roca. Y del laminador directo a la impresora.
> Para tener más información sobre la impresión del chasis, leer los puntos [Impresión del chasis](https://github.com/Escuela-de-Ingenierias-Industriales/Seguimiento_Individual-010000010100011101010000/wiki/Impresi%C3%B3n-del-Chasis-y-primer-Branch#impresi%C3%B3n-del-chasis) y [Impresión](https://github.com/Escuela-de-Ingenierias-Industriales/Seguimiento_Individual-010000010100011101010000/wiki/Versi%C3%B3n-final#impresi%C3%B3n) del wiki individual.

![Laminado Cura](https://github.com/user-attachments/assets/d50715ec-4942-4004-8c40-34176f9b7b62)

![Impresión](https://github.com/user-attachments/assets/73df23ca-991a-4cd5-9807-aabc91d887e9)

## Montaje
Para tener un diseño más compacto y elegante se ha preparado para que todos los componentes estén atornillados directamente al chasis mediante tuercas de inserción. Así que una vez quitados todos los soportes, se han insertado con calor todas las tuercas y atornillado los componentes.
> Para tener más información sobre el montaje del PIERO, leer el punto [Tuercas y tornillos](https://github.com/Escuela-de-Ingenierias-Industriales/Seguimiento_Individual-010000010100011101010000/wiki/Montaje-del-PIERO#tuercas-y-tornillos) del wiki individual.

![Chasis ya sin soporotes](https://github.com/user-attachments/assets/e397b11c-5151-40ff-93bd-b3a80103fadc)

<img src="https://github.com/Escuela-de-Ingenierias-Industriales/Seguimiento_Individual-010000010100011101010000/blob/master/Imagenes/5_MontajePIERO/Tuerca%20de%20Inserci%C3%B3n.jpg" height="400">

<img src="https://github.com/Escuela-de-Ingenierias-Industriales/Seguimiento_Individual-010000010100011101010000/blob/master/Imagenes/5_MontajePIERO/Tornillo%20roscado%20en%20tuerca%20de%20inserci%C3%B3n.jpg" height="400">

https://github.com/user-attachments/assets/31a2a79b-4f6c-45ad-a0a3-9014ebb51e70

# Cableado del PIERO
Antes de comentar como se ha cableado nuestro robot, es importante saber que componentes lo forman. Estos ya se han visto en alguna imagen anterior, pero los vamos a comentar en detalle.

## Componentes
Los diferentes componentes de nuestro robot son:
* **Arduino ATmega 2560:** La cabeza pensante del robot. El que dirigirá al resto de componentes.
* **2 Sonar US-016:** Para poder medir a que distancia están los objetos.
* **3 Sensores de distancia laser VL53L0X:** Más precisos que los sónares pero con menor rango.
* **Voltímetro:** Para saber en todo momento la tensión de las baterías.
* **Sensor de batería:** Para traducir al controlador el estado de la batería.
* **2 Motores:** Son los que mueven las ruedas del PIERO, logrando así que se desplace. Además también tienen enconder, por lo que le permite al controlador saber la distancia que se ha movido cada rueda.
* **2 Led RGB:** Nos ayudan a saber que está pasando.
* **Driver L298N:** Nos permite regular la tensión que le llega en todo momento a los dos motores, para poder así controlar tanto la dirección de giro de cada uno de ellos como la velocidad.
* **Interruptor ON-ON:** Para encender y apagar el robot
* **3 Pilas 18650:** Todo está alimentado por tres pilas recargables tamaño 18650.
> Para tener más información de cada componente, como enlaces a las páginas de compra y los datasheet ver la primera tarea del repositorio grupal o el punto [partes del PIERO](https://github.com/Escuela-de-Ingenierias-Industriales/Seguimiento_Individual-010000010100011101010000/wiki/Partes-del-PIERO) del individual.

## Conexiones
Ahora que ya sabemos por encima que componentes vamos a usar vamos a hablar sobre como se interconectarán entre ellos. Se diferencia el circuito de alimentación con el que se conectan con las pilas los diferentes dispositivos que necesitan una mayor tensión con el resto de componentes.

![Circuito 12V](https://github.com/user-attachments/assets/dc960ec1-bb21-4e2e-be6e-74be46c1de8a)

El resto de componentes que no se ven en el esquema superior necesitan 5V o 3.3V, para ello se han usado los pines de el Arduino o del L298N. Y se han conectado siguiendo la siguiente tabla:

| **DISPOSITIVO**            | **VCC** | **GND** | **OTROS PINES**| &nbsp; | &nbsp; | &nbsp; | &nbsp; | &nbsp; |
|----------------------------|---------|---------|-----------------| - | - | - | - | - |
| **Sonar Izquierdo**        | 5V      | ✓       | Out: A1 (Verde) | Range: X | &nbsp; |  &nbsp; | &nbsp; | &nbsp; |
| **Sonar Derecho**          | 5V      | ✓       | Out: A2 (Verde) | Range: X | &nbsp; | &nbsp; | &nbsp; | &nbsp; |
| **Encoder Izquierdo**      | L298N   | L298N   | Amarillo: 3     | Verde: 2  | &nbsp; | &nbsp; | &nbsp; | &nbsp; |
| **Encoder Derecho**        | L298N   | L298N   | Amarillo: 18    | Verde: 19 | &nbsp; | &nbsp; | &nbsp; | &nbsp; |
| **Sensor Laser Izquierdo** | 3.3V    | ✓       | SCL: 21 | SDA: 20 | GPIO1: X | XSHUT: 48 | &nbsp; | &nbsp; |
| **Sensor Laser Centro**    | 3.3V    | ✓       | SCL: 21 | SDA: 20 | GPIO1: X | XSHUT: 50 | &nbsp; | &nbsp; |
| **Sensor Laser Derecho**   | 3.3V    | ✓       | SCL: 21 | SDA: 20 | GPIO1: X | XSHUT: 52 | &nbsp; | &nbsp; |
| **Circuito 12V**           | Vin     | X       | X   | &nbsp; | &nbsp; | &nbsp; | &nbsp; | &nbsp; |
| **Led Izquierdo**          | X       | ✓       | R: 11 (Rojo) | G: 12 (Verde) | B: 13 (Azul) | &nbsp; | &nbsp; | &nbsp; |
| **Led Derecho**            | X       | ✓       | R: 8 (Rojo)  | G: 9 (Verde)  | B: 10 (Azul) | &nbsp; | &nbsp; | &nbsp; |
| **Sensor de batería**      | X       | ✓       | SIG: A0 (Amarillo)  | &nbsp; | &nbsp; | &nbsp; | &nbsp; | &nbsp; |
| **L298N**                  | X       | X       | ENA: ON | IN1: 7 (Marrón) | IN2: 6 (Morado) | IN3: 5 (Marrón) | IN4: 4 (Morado) | ENB: ON |

Entre paréntesis se ha indicado el color del cable de cada pin, los cuales en el montaje se agruparán convenientemente. Para la alimentación se seguirán los siguientes colores:
- 12V: Rojo
- 5V: Azul
- GND: Negro

Los cables I2C serán:
- SCL: Blanco
- SDA: Gris

> Para más información sobre el cableado leer la página [cableado](https://github.com/Escuela-de-Ingenierias-Industriales/Seguimiento_Individual-010000010100011101010000/wiki/Montaje-del-PIERO#cableado) del wiki individual.

![Cableado Motores](https://github.com/user-attachments/assets/e38f0aff-7208-4b69-b9db-380be57f5413)
> El cableado de los motores (sin láseres)

![Cableado Arriba](https://github.com/user-attachments/assets/d6c20f25-a1b8-4491-bbbd-808dbd0fd3e7)
> Ya todo cableado desde arriba


# Programación del PIERO
Al ser la programación el groso de la asignatura, es lo más extenso y complejo. Es por ello que únicamente voy a poner el modelo final usado para la trayectoria con evasión de obstáculos. Este divide en ir una coordenada (Pure Pursuit) y en evitar los obstáculos que se ponen en medio.

## Pure Pursuit
Nos interesa proporcionarle al robot unos puntos que indiquen la trayectoria que debe seguir, y que el por propia cuenta calcule las velocidades necesarias para ir a esos puntos. Para ello hay variedad de formas de hacerlo, nosotros vamos a hacerlo usando un script de Matlab.

A este se le indicará como parámetros de entrada los puntos deseados *"waypoints"* y la posición actual *"pose"*, la salida serán la velocidad y orientación pertinente. Además, como la trayectoria puede ir definida por más de un punto, será necesario llevar un contador interno para saber cual es el siguiente. Por tanto, una entrada y salida se conectarán para proporcionar esta información.

El modelo de **TrayectoriaPurePursuit** usando esta función y todo lo que usábamos en el control de orientación sería:
> Para leer en detalle como se han hecho el resto de bloques visitar las páginas [control en bucle abierto](https://github.com/Escuela-de-Ingenierias-Industriales/Seguimiento_Individual-010000010100011101010000/wiki/Control-en-Bucle-Abierto), [control en bucle cerrado](https://github.com/Escuela-de-Ingenierias-Industriales/Seguimiento_Individual-010000010100011101010000/wiki/Stateflow-Onramp-y-Control-en-Bucle-Cerrado#control-en-bucle-cerrado), [control en velocidad y trayectorias](https://github.com/Escuela-de-Ingenierias-Industriales/Seguimiento_Individual-010000010100011101010000/wiki/Control-en-Velocidad-y-Trayectorias) y [control en orientación](https://github.com/Escuela-de-Ingenierias-Industriales/Seguimiento_Individual-010000010100011101010000/wiki/Control-en-Orientaci%C3%B3n).

![TrayectoriaPurePursuit](https://github.com/user-attachments/assets/96768a9e-ab29-4cd7-8d95-cfaf33a28861)

Esta función internamente es muy sencilla. Únicamente calcula la orientación necesaria y controla si ya hemos llegado al punto para pasar al siguiente. Para evitar tener que pasar por el punto exacto usamos un margen ``LA``.

```
function [v, o, i1] = PurePursuit(pose, waypoints, i)

% Margen de distancia
LA = 0.20;

%Inicializamos variables
v = 0.205;
o = 0;
if(isempty(i) || i < 1)
    i = 1;
end

% Extraemos la posición
x = pose(1);
y = pose(2);

if(length(waypoints) >= i)
    distancia = sqrt((waypoints(i,1)-x)^2 + (waypoints(i,2)-y)^2);

    if(distancia > LA)
        o = atan2(waypoints(i,2)-y, waypoints(i,1)-x);
        v = 0.205;
    else
        i = i+1;
    end    
else
    o = 0;
    v = 0;
end

i1 = i;
```

Con esta función y los *"waypoints"* ``[0 0; 0.9 0; 0.9 0.7; 3.7 0.6; 3.7 -2.4]`` obtenemos la siguiente trayectoria. Que como de costumbre, representa la ruta para salir de mi habitación que hemos estado usando hasta ahora.

![Trayectoria Waypoints](https://github.com/user-attachments/assets/cbc67f6c-2834-4b7b-9ca8-b2a3e8eb7b07)



## Evitar Obstáculos

Ya lo único que faltaría sería que el robot detecte si hay algún obstáculo a lo largo de la trayectoria y que lo sortee por su cuenta. Para ello vamos a implementar un flujo de estados que use la entrada de los sensores para ir alternando entre la trayectoria o el sorteo de obstáculos propiamente dicho. Esto lo conseguiremos mediante un switch y una señal de control, el cual en función de esta señal pasará al modelo cinemático la función adecuada.

El flujo en cuestión lo único que haría es comprobar la medida de los sensores. Si esta es inferior a un mínimo, se cambia la señal de control y se asigna una velocidad lineal y angular para girar al PIERO en dirección opuesta al obstáculo.

![Flujo Obstáculos](https://github.com/user-attachments/assets/5b0d6d19-48b3-490d-89c1-3874d74dc00a)

Pese a tener tres láseres y dos sónares, en esta primera versión únicamente se han usado los láseres, ya que estos dan menos problemas que los sónares. Pero la idea es usar las cinco medidas para obtener una evasión de obstáculos mejor. Además, también está la posibilidad de usar la información de la pose para la lógica de evitar obstáculos, aunque en este flujo no se haya usado.

El modelo **TrayectoriaObstaculos** donde se implementa todo lo anaterior junto al modelo del *"Pure Pursuit"* sería el siguiente:

![TrayectoriaObstáculos](https://github.com/user-attachments/assets/98145ac2-ee66-410f-a68a-22744e95bcc3)

Pese a no usarse la pose y las medidas de los sónares, para facilitar futuras implementaciones, ya se han dejado conectadas. Además, para poder entender mejor que está pensando el robot desde fuera, se han añadido los leds. Donde mediante un script se controlan en función de la señal de control, poniéndolos en verde si está siguiendo la trayectoria, o en rojo intermitente si ha visto un obstáculo y esta esquivándolo.

```
function leds = LedControl(control, sonares, laseres)
% Función para controlar los leds. Salida entero del 1-15
    % 1:  Azul
    % 2:  Verde
    % 3:  Cyan
    % 4:  Rojo
    % 5:  Rosa
    % 6:  Amarillo
    % 7:  Blanco
    % 8:  -----------------
    % 9:  Azul Intermitente
    % 10: Verde Intermitente
    % 11: Cyan Intermitente
    % 12: Rojo Intermitente
    % 13: Rosa Intermitente
    % 14: Amarillo Intermitente
    % 15: Blanco Intermitente

sonarIzq = sonares(1);
sonarDch = sonares(2);

laserIzq = laseres(1);
laserCto = laseres(2);
laserDch = laseres(3);
    
leds = 2;

if(control == 1)
    leds = 12;    
end
```

Al igual que antes, se ha dejado conectada también la entrada de los láseres y los sónares para facilitar futuras implementaciones donde se usen estas entradas para una lógica de control más compleja.

## Vídeo
Por último, para verificar el funcionamiento de todo este modelo está un vídeo con el robot siguiendo la trayectoria indicada, y esquivando los obstáculos que se le han puesto en medio. 


https://github.com/user-attachments/assets/52664c4a-1bd9-48c2-b022-daa0c7c057a9
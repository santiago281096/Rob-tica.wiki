Santiago Aguirre Huaman, Grupo 3, Laboratorio de Robótica

## Objetivos
### * Objetivo General
* Familiarizar al alumno con el funcionamiento del arduino, su programación y circuitos.

### * Objetivos Específicos
* Crear un circuito básico con resistencia y led, y otro con resistencia variable.
* Programar mediante metodología general y ciclos
* Crear un informe de la experiencia como wiki en cuenta github.

## Componentes Utilizados
* Arduino
* Protoboard
* Led
* Resistencia
* Potenciómetro
* Cables

## Procedimiento
Como inducción, el profesor propuso un circuito básico para encender un led, con la finalidad de mostrar el funcionamiento del arduino, utilizando una resistencia y un led como parte del circuito. 
### Circuito 1
Primeramente, se conecta el PIN a la línea positiva del protoboard y en serie se conecta primero la resistencia y luego el Led, luego, el extremo negativo del led se conecta a la tierra (GND) del arduino (ver Captura 1).

![img 1](https://user-images.githubusercontent.com/55820095/66707596-38895380-ed19-11e9-8aea-e05530a9f170.png)

**_Captura 1. Primer circuito electrónico_**

Para verificar si es correcta la instalación del circuito, se debe subir al arduino el programa Blink, que viene de ejemplo en el programa Arduino, cabe resaltar que se debe verificar si el código a utilizar esta correctamente escrito (ver Captura 2).

![cod1](https://user-images.githubusercontent.com/55820095/66707580-17286780-ed19-11e9-9282-8992f50001d9.png)

**_Captura 2. Código para el primer circuito_**

En la Captura 2, se observa que en la parte superior izquierda se encuentran las opciones para verificar y subir el programa a utilizar mencionado anteriormente; con respecto al código, se observa que existe dos acciones a realizar el led, la primera es la de encendido, la cual se observa en la línea "digitalWrite(LED_BUILTIN, HIGH)" que ocurre en un cierto tiempo, que se especifica en la línea "delay(1000)", la segunda acción es la de apagado del led, la cual se especifica en la línea "digitalWrite(LED_BUILTIN, LOW)" que también ocurre en un cierto tiempo, siendo un ciclo continuo el apagado y encendido del led.
### Circuito 2
Para el segundo circuito, se cambio la resistencia por un potenciómetro (ver Captura 3), con el fin de graduar la intensidad luminosa del led.

![img2](https://user-images.githubusercontent.com/55820095/66707600-42ab5200-ed19-11e9-9516-686b6c2eac65.png)

**_Captura 3. Segundo circuito electrónico_**

Con respecto al código, se modificó el programa Blink, utilizado anteriormente, con el fin de ir aumentando el tiempo de encendido del led, por cada ciclo, ver Captura 4), para realizar esto, se agrego un ciclo for y un contador, y se sumo el contador al tiempo especificado de encendido.

![cod2](https://user-images.githubusercontent.com/55820095/66707585-260f1a00-ed19-11e9-93ed-39f80b6901c8.png)

**_Captura 4. Código para el segundo circuito_**
### Circuito 3
Para este último circuito (ver Captura 5), se debe generar una tabla con lecturas al ir graduando el potenciómetro.

![img3](https://user-images.githubusercontent.com/55820095/66707609-68d0f200-ed19-11e9-8ae1-2e74dd966de0.png)

**_Captura 5. Tercer circuito electrónico_**

Para esto se utilizó el programa "AnalogReadSerial" en el que se debe enfatizar en dos puntos, primero en la salida análoga a utilizar, que en este caso es el "A0" y también el tiempo entre cada lectura, ver Captura 6.

![cod3](https://user-images.githubusercontent.com/55820095/66707591-2f988200-ed19-11e9-89c3-4febd244b321.png)

**_Captura 6. Código para el tercer circuito_**

## Conclusión
Se cumplieron los objetivos fijados ya que se logra desarrollar los circuitos establecidos y poder modificar los programas preescritos en el programa Arduino, además se comprendió cuando se debe utilizar salidas digitales y analógicas. También se profundizo un poco más en la utilización de la plataforma github, ya que brinda diversas opciones como el poder mantener un seguimiento al proyecto que se este realizando.
## Preguntas
### Qué es un protoboard?
Es una placa de pruebas en los que se pueden insertar elementos electrónicos y cables con los que se arman circuitos sin la necesidad de soldar ninguno de los componentes. Las Protoboards tienen orificios conectados entre si por medio de pequeñas laminas metálicas.
### Potencia de trabajo de un Led
Todos los leds tienen una característica muy importante que es la tensión de juntura. La misma depende de los compuestos con los que están hechos. En base a la tensión de juntura, los leds se pueden dividir en dos grupos: los leds con tensión entre 3[V] y 3,8[V] como por ejemplo los azules, blancos y algunos tipos de leds verdes azulados y los de tensión entre 1,8[V] y 2,1[V] de los cuales encontramos los leds rojos, los amarillos, los naranjas y muchos tipos de verde.
<p align="center">
<img src="https://github.com/csanrod/Mecatronica-Proyecto/blob/main/res/beertitle.png" alt="BeerBot" width="1000"/>
</p>

# Elección del proyecto
Han sido varias las opciones planteadas sobre la mesa para la elección de este proyecto: 
- brazo robótico
- BB8
- robot para jugar al ajedrez
- dron
- ...

En un principio barajamos con seriedad la opción de construir un BB8 (un robot esférico que se desplaza rodando). Sin embargo, observamos que otros compañeros tomaban el mismo camino. 

De modo que, con el propósito de dar variedad y diversidad a los proyectos, nos hemos decantado por un **robot-camarero**. 
Sigan conectados para no perderse las novedades!

# Boceto
Lo primero que quisimos hacer, al haber decidido el poyecto en el que íbamos a trabajar, fue dibujar un pequeño boceto, para así poder concretar, más o menos, que sensores y actuadores íbamos a necesitar; y como los íbamos a tener que utilizar. Más adelante, haremos bocetos de mayor calidad y precisión, pero nuestra primera visión de este proyecto es la siguiente:
<p align="center">
<img src="https://github.com/csanrod/Mecatronica-Proyecto/blob/c87b71e2749fba13ceba9cf3a3b5d318ef1088f8/res/bocetos.png" alt="boceto 1" width="500"/>
</p>

En la siguiente imagen podemos apreciar un boceto de nuestra primera idea. El funcionamiento es el siguiente:  
Contamos con una base sobre la que se soporta todo. A la derecha disponemos de la botella encajada en un soporte. Éste se conecta a un servo que permitirá girar. La botella asciende a través de una articulación lineal de tipo tornillo hasta que el eje del servo coincide con el eje de la articulación rotatoria, aprisionando la botella. 
A la izquierda de la imagen tenemos otro soporte para el vaso. La idea es ponerle un servo para permitir inclinarlo. Todo está montado sobre una báscula. Cuando el vaso se llene y tenga un determinado peso, el servo de la botella la girará para colocarla de nuevo verticalmente.
<p align="center">
<img src="https://github.com/csanrod/Mecatronica-Proyecto/blob/main/res/boceto_proyecto.png" alt="boceto 2" 
width="500"/>
</p>

## Sensores y actuadores
Tras diseñar la estructura, lo siguiente era decidir que elementos iba a llevar nuestro sistema, con la filosofía detras de simplificar al máximo lo necesario.

Por ello, estimamos que ibamos a necesitar un **[sensor para medir el peso]()**, para controlar el llenado. Y el otro lado, estimamos que debiamos usar dos tipos de motores, un **[motor DC]()** para los desplazamientos y varios **[servomotores](https://github.com/csanrod/Mecatronica-2022-2023/wiki/Bit%C3%A1cora#servomotores)** para los giros.

# Proceso de construcción
Lo primero que hicimos fue llevar a diseño 3D los bocetos planteados, entre los cuales se encuentran los **[soportes para los servos y los ejes](https://github.com/csanrod/Mecatronica-2022-2023/wiki/Bit%C3%A1cora#dise%C3%B1os)**, el **[recipiente para la botella](https://github.com/ciglesias1995/Mecatronica-2022-2023/wiki/Bit%C3%A1cora-proyecto#dise%C3%B1o-botella)** y para el **[vaso](https://github.com/benjapm/Mecatronica-2022-2023/wiki/Proyecto-Beerbot_Different-Approaches#soporte-del-vaso)**.

Estimamos que, para la primera aproximación, no ibamos a usar más que servomotores, poniendo la botella ya a la altura deseada y sin usar la báscula, es decir, controlariamos el sistema por tiempo. La idea es tener algo funcional, y mejorarlo si hay margen de tiempo.

En la primera impresión, sacamos el soporte del servomotor para la botella y vimos lo siguiente:
- El tamaño debía ser por lo menos del doble del diseñado.
- El hueco es demasiado justo, había que holgarlo más.
- Había que hacer un hueco para los cables de uno de los servos.
- Los tornillos encajaban correctamente.

<p align="center">
<img src="https://github.com/csanrod/Mecatronica-Proyecto/blob/main/res/soporte_servo_fallos.jpg" alt="Fallos en el soporte del servo" 
width="300"/>
</p>

Lo bueno, es que vimos que el tamaño era adecuado para el soporte del servomotor del vaso, a si que solo debíamos adaptar los huecos al otro servo.

En cuanto al soporte del vaso tuvimos los siguientes problemas:
- Diametro con poca holgura.
- Eje demasiado fino, poco resistente al peso.

<p align="center">
<img src="https://github.com/csanrod/Mecatronica-Proyecto/blob/main/res/soporte_vaso_fallos.jpg" alt="Fallos en el soporte del vaso" 
width="300"/>
</p>
Para solventarlos, no quedó otra opción que imprimir otra pieza.


## Soporte servo botella
Cuando diseñamos esta pieza, calculamos mal la altura a la que el botellín debería estar para que pudiera echar la cerveza correctamente.
<p align="center">
<img src="https://github.com/csanrod/Mecatronica-Proyecto/blob/main/res/problema_altura.jpeg" alt="Fallos en el soporte del botellín" 
width="300"/>
</p>
A consecuencia de ello tuvimos que diseñar una base en la que colocar dicho soporte del servo. Así, quedaría a la altura adecuada para verter el preciado contenido del botellín.

## Temblores
Ya en las últimas partes del montaje, vimos que el diseño conjunto del mecanismo para la botella, sufría ciertos temblores durante parte de su desempeño. Creímos que era una cuestión de **distribución de la carga**, que en parte se complicaba al trabajar con elementos líquidos.

<p align="center">
<img src="https://github.com/csanrod/Mecatronica-Proyecto/blob/main/res/temblor_botella.gif" alt="temblor gif" width="500"/>
</p>

La solución fue replicar la idea detrás del mecanismo del vaso, poniendo 2 puntos de apoyo al eje para reducir la tensión. De modo que imprimimos 3 piezas más:

- [Recubrimiento de la base](https://github.com/csanrod/Mecatronica-2022-2023/wiki/Bit%C3%A1cora#re-visitando-el-dise%C3%B1o-tras-pruebas-en-real)
- [Base del soporte del eje de la botella](https://github.com/ciglesias1995/Mecatronica-2022-2023/wiki/Bit%C3%A1cora-proyecto#base-para-soporte-de-la-botella)
- [Soporte del eje redimensionado](https://github.com/csanrod/Mecatronica-2022-2023/wiki/Bit%C3%A1cora#2-dise%C3%B1os)

# Código
En cuanto al código, aquí se mostrará un breve resumen, [toda la información detallada aquí](https://github.com/csanrod/Mecatronica-2022-2023/wiki/Bit%C3%A1cora#3-explicaci%C3%B3n-del-c%C3%B3digo).

En la versión final, se empleó la siguiente máquina de estados:

<p align="center">
<img src="https://github.com/csanrod/Mecatronica-2022-2023/blob/main/res/state_machine.png" alt="State Machine" width="700"/>
</p>

Donde, tras comenzar la secuencia acciones pulsando un botón de inicio, se distinguen los siguientes estados:

- Inclinación del vaso hacia la posición de servir.
- Inclinación de la botella a su correspondiente posición de servir.
- Estado sirviendo.
- Estado de retorno.

La posición de los servos se controlan con la función **millis()** para evitar bloqueos y poder extender la funcionalidad, como por ejemplo con la barra de progreso de leds, que se encienden progresivamente durante el estado sirviendo.

Por último, dispone de una interrupción ISR para activar un mecanismo de seguridad en el cual, retorna todo a su posición inicial a la máxima velocidad posible y enciende un led rojo de advertencia. Para reactivar el mecanismo, debe realizarse un reset.

# Resultado final y conclusiones
Esta es la presentación que hicimos de este nuestro proyecto:

https://docs.google.com/presentation/d/166GbYDMJtRUgCbBORDg7XjRUan_iUuDQkvKNrUIEOT0/edit?usp=sharing 

Finalmente quedó algo así:

... VIDEO DEMOSTRACION ...
https://www.youtube.com/watch?v=_Cswnibxjhg&ab_channel=BenjaPM

Gracias a este proyecto, hemos podido adentrarnos en lo que es el proceso de llevar una idea a la realidad, con toda su complejidad. Por nuestro lado decir, que hemos disfrutado con todo el proceso y podemos decir que ha habido un aprendizaje claro con respecto a todo el desarrollo.

Esperamos que les guste el proyecto y gracias!
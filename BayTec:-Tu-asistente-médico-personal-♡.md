Welcome to the BayTec wiki!
# EQUIPO

* **Laura Patricia Carrasco Molina** - [laumoli](https://github.com/laumoli)
* **Manuel Amadeo Villarreal González** - [ManuelAmadeoVillarrealGonzalez](https://github.com/ManuelAmadeoVillarrealGonzalez)
* **Sergio Alonso Saldaña Millán** - [Alonsomillan](https://github.com/Alonsomillan)
* **Antony Ibrail Ortega Méndez** - [anthonyibrail](https://github.com/anthonyibrail)

Proyecto de Robótica - Semestre AD 2022

***

# INTRODUCCIÓN

***

Hoy en día vivimos en una sociedad donde todo se mueve de manera muy rápida y en donde la obtención de datos y poder predecir eventos con el uso de estos se ha vuelto una forma viable de mirar al “futuro”.

Si bien es cierto que la tecnología se está apoderando del mundo, creemos que como equipo tenemos una responsabilidad con la sociedad como miembros de la misma y podemos hacer uso de las tecnologías emergentes para facilitar la obtención de datos que nos ayudaran a poder generar un impacto positivo.

La información censal de 1990 y 2020 indica que la población de 60 años y más pasó de 5 a 15.1 millones, lo cual representa 6% y 12% de la población total, respectivamente. Este incremento evidencia el proceso de envejecimiento que se observa a nivel mundial (INEGI). Y si tenemos en cuenta estos datos nos damos cuenta que las personas mayores son una gran parte de nuestra sociedad y a la cual no se les da la atención que se merecen.

Un estudio realizado por el INEGI sobre el censo realizado en 2021, este trabajo es de suma importancia porque nos da una base en la cual trabajar para saber a qué nos estaremos enfrentando y cuál es la cantidad de adultos mayores a los cuales este proyecto puede tener un alcance en un futuro. Y donde también observamos datos perturbadores acerca de las instituciones de salud y como el 20% de los adultos mayores no están afiliados a alguna de ellas  [[1]](https://github.com/anthonyibrail/BayTec/wiki/BayTec:-Tu-asistente-m%C3%A9dico-personal-%E2%99%A1#referencias). 

Ante esta situación, se plantea una opción de concepto para el cuidado de pacientes que requieran una atención **NO** intensiva para la toma de signos vitales y la recolección y entrega de pastillas mediante la tecnología del [LoCoBot WX250](https://www.trossenrobotics.com/locobot-wx250.aspx).

***

# OBJETIVO DE PROYECTO

***

BayTec será un robot enfermero capaz de realizar la recolección de datos de los principales 
signos vitales de cada uno de los usuarios, así como hacer la entrega de medicamentos 
en un horario establecido.

***

# ALCANCE DEL PROYECTO

***


* ## Navegación autónoma en espacio establecido
  * Detección de obstáculos
  * Entrega correcta de medicamentos
* ## Envío y recolección de datos - Sistemas embebidos, IoT y Big Data
  * Temperatura
  * Oxigenación
  * Frecuencia cardiaca
* ## Escalable
  * Se puede adaptar para la recolección y entrega de objetos pequeños para alguna otra situación.

***
# PLANOS DE INGENIERÍA

***
## Planos de construcción mecánica

![Quinto entregable_ Planos de ingeniería](https://user-images.githubusercontent.com/75114333/205376228-2c9ea745-a939-43d1-9fac-fb9a99bd1e39.png)

![Quinto entregable_ Planos de ingeniería (1)](https://user-images.githubusercontent.com/75114333/205376226-57f37eaa-3451-418d-a6fc-03d1a1992d59.png)

## Diagrama de conexiones eléctricas

Diagrama de conexiones de los sensores GY-906 y MAX30102 hacia la Raspberry Pi 3B+:

![Quinto entregable_ Planos de ingeniería (2)](https://user-images.githubusercontent.com/75114333/205376220-ae29e41f-dc2d-407f-a31e-fb53b82be865.png)

## Diagramas de flujo de software

Diagramas de flujo de software de la rutina que hará BayTec:

![Quinto entregable_ Planos de ingeniería (3)](https://user-images.githubusercontent.com/75114333/205376219-f4834bbd-4e04-4a13-b68a-1ba1019c6dc4.png)

![Quinto entregable_ Planos de ingeniería (4)](https://user-images.githubusercontent.com/75114333/205376212-5c9a370e-5a57-4634-935f-195ba62d22cd.png)

## Diagrama de interconexión entre sistemas

Relación de las tecnologías a utilizar para la realización del proyecto:

![Quinto entregable_ Planos de ingeniería (5)](https://user-images.githubusercontent.com/75114333/205376196-6c5dc539-178b-4098-9d27-942d0aa4a4b4.png)







***

# DESARROLLO

***

Para el desarrollo del proyecto se trabaja con los siguientes materiales:

## **Lista de materiales**
| Nombre | Cantidad |
| ------ | :------: |
| Base Kobuki YMR-K01-W1 | 1 |
| Cámara Intel RealSense Depth Camera D435 | 1 |
| Brazo robótico WidowX 250s | 1 |
| INTEL NUC - NUC7i5BNH | 1 |
| RPLIDAR A2M8 360° Laser Range Scanner | 1 |
| Cámara Web Perfect Choice | 1 |
| Raspberry Pi 4 | 1 |
| Sensor de Oxigenación y Frecuencia cardiaca MAX30102 | 1 |
| Sensor de Temperatura GY-906 | 1 |
| Protoboard | 1 |
| Cable | 1 |

La siguiente lista son las librerías que se utilizaron durante el proyecto y dichas librerías se instalan en diferentes dispositivos, además se colocará el comando con el que se instala dicha librería. Cabe mencionar que el lenguaje que se utiliza en el proyecto es **Python**.

Librerías para [LoCoBot WX250](https://www.trossenrobotics.com/locobot-wx250.aspx):

| Nombre de librería | Comando |
| ------------------ | :-----: |
| gTTs | ```pip install gTTs``` |
| playsound | ```pip install playsound``` |
| paho-mqtt | ```pip install paho-mqtt``` |
| psutil | ```pip install psutil``` |
| firebase | ```pip install firebase``` |
| numpy | ```pip install numpy``` |
| face_recognition | ```pip install face_recognition``` |

Librerías para Raspberry Pi 4:

| Nombre de librería | Comando |
| ------------------ | :-----: |
| paho-mqtt | ```pip install paho-mqtt``` |
| psutil | ```pip install psutil``` |
| smbus2 | ```pip install smbus2``` |
| MLX90614 | ```pip install pymlx90614``` |


* ## Sistemas Embebidos, IoT y Big Data
La obtención de la información es importante para llevar un seguimiento de los signos vitales y para la programación de los cuartos y pastilleros del paciente, para la parte de IoT y Big Data se creó la App BayTec en App Inventor para la asignación de habitaciones, pastilleros y horarios asignados para cada paciente y la información es guardada en la base de datos de [Firebase](https://firebase.google.com/).

![Duodécimo entregable_ Entrega semanal](https://user-images.githubusercontent.com/75114333/204677536-6d9ee1c7-2c17-428e-b60c-4f0f8774c0a9.png)

![Duodécimo entregable_ Entrega semanal (1)](https://user-images.githubusercontent.com/75114333/204677614-c39ca317-2833-4ca4-b926-a0202c4db10a.png)

En cuanto a Sistemas Embebidos y IoT se utiliza la tarjeta **Raspberry Pi 3B+** junto a los sensores **Sensor de Temperatura GY-906** y **Sensor de Oxigenación y Frecuencia cardiaca MAX30102** para la obtención de los signos vitales del paciente que se enviarán a la base de datos de **ThingSpeak** y los datos se verán reflejados en la **App ThingView Free**.

![Duodécimo entregable_ Entrega semanal (2)](https://user-images.githubusercontent.com/75114333/204677861-c81d7413-1cb9-4474-a718-b590e406cc1e.png)

También se hicieron unos cases para la colocación de los sensores al costado del gripper del LoCoBot, para ello, primero se consiguió el modelo y las medidas de la pinza del gripper:

![Octavo entregable_ Entrega semanal (1)](https://user-images.githubusercontent.com/75114333/205381662-ee066c62-e2b9-4215-9fbd-41b51f29aa7d.png)

Tomando dichas medidas se crearon los cases para después mandarlos a imprimir a las impresoras 3D:

![Octavo entregable_ Entrega semanal (2)](https://user-images.githubusercontent.com/75114333/205381796-2e20d1a0-8fb4-4b64-9e66-4e3c839b90be.png)


* ## Visión
  * ### Reconocimiento Facial
Decidimos agregar un programa de reconocimiento facial que trabaja con inteligencia artificial, como medida de seguridad para que los medicamentos solo sean entregados a los pacientes asignados, previamente registrados mediante imágenes de cara completa y nombre de usuario en una base de datos.

El programa que utilizamos para el reconocimiento facial fue proporcionado por el profesor como material en clase de visión por computadora, dicho programa está dividido en tres archivos y la base de datos. Estos están escritos en python y funcionan principalmente gracias a la librería de OpenCV para la adquisición de video y el módulo de “face recognition”, autoría de Adam Geitgey.
Específicamente usamos la librería de OpenCV para la captura de video de la cámara web en una definición establecida, tomar un frame de este, escalar a ¼ de su tamaño para así tener una mayor rapidez en el procesamiento, pasar de BGR (formato usado por OpenCV) a RGB (formato usado en el programa),  mostrar el video de salida ya con la detección de rostro, su etiquetado correspondiente y el cierre del programa al presionar la tecla “q”.
El módulo “face_recognition” intentar  reconocer, de una manera semejantemente al humano,  la cara de un individuo mediante diferentes algoritmos de machine learning, los cuales dividiremos en 4 puntos esenciales:

![imagen](https://user-images.githubusercontent.com/75091603/204874810-d7b1791c-875c-4836-af15-9310cb0cd33c.png)

Representación del funcionamiento del face recognition.


  * ### Face Detection

Para la detección de rostros usamos un método llamado Histogram of Oriented Gradients(HOG), donde primero tenemos que: 

Pasar la imagen a blanco y negro
Comparar el valor de negro de cada pixel respecto a sus vecinos 
Dibujar una flecha en dirección al vecino más oscuro
Promediar la dirección en cuadrados de 16x16
Para encontrar el rostro se busca el pedazo de la imagen que más se parezca a un patrón HOG extraído de una base de datos entrenada.

![imagen](https://user-images.githubusercontent.com/75091603/204874210-ffedf8e1-0cb8-4624-960d-cefe07e50644.png)
Representación de los puntos 1 y 2

![imagen](https://user-images.githubusercontent.com/75091603/204874256-4e958767-682e-4958-932a-ad38cb3fdd9c.png)
Representación del punto 3

![imagen](https://user-images.githubusercontent.com/75091603/204874321-cb20d147-9714-4f0c-8cef-7d07c9cc7f75.png)
Representación de los puntos 4 y 5

  * ### Posing and Projecting Faces
Ya que las computadoras no reconocen como un mismo rostro cuando este está volteando en otra dirección trataremos de deformar la imagen para que sea similar a las demás mediante el algoritmo de Face Landmark Estimation, el cual con 68 puntos específicos que existen en cada rostro entrena una machine learning para que estos puedan ser encontrados en cualquier rostro y dependiendo de su ubicación podamos hacer transformaciones afines(rotación, escala, etc..) para centrar el rostro lo mejor posible.

![imagen](https://user-images.githubusercontent.com/75091603/204874058-a9262eaf-88c2-47d7-8c3f-206c6569b7ea.png)

Ejemplificación del algoritmo de Face Landmarks y transformación afín.

  * ### Encoding Faces
En esta parte básicamente hacemos mediciones específicas del rostro desconocido para que pueda ser comparada y asignada a un rostro conocido con los valores más cercanos, esto lo hacemos mediante una Deep Convolutional Neural Network(CNN) la cual, gracias al entrenamiento, en el que toma 2 imágenes del mismo rostro y una tercera de otro rostro, ha decidido hacer las 128 mejores mediciones en la que las primeras dos imágenes tengan los datos más similares, mientras que la tercera los difernetes, para poder así realizar reconocimientos precisos.


![imagen](https://user-images.githubusercontent.com/75091603/204873994-81a2b305-a0e2-4faf-a075-ffc7b99ad356.png)

Ejemplificación del entrenamiento de la CNN.


![imagen](https://user-images.githubusercontent.com/75091603/204873833-aefdc211-bfd0-4a8f-a234-72a0cba758e0.png)

128 mediciones generadas a partir de la imagen.

  * ### Finding the person’s name from the encoding
Para encontrar a la persona a la que pertenece el rostro en nuestra base de datos se usa un Support Vector Machine(SVM) Classifier, el cual se entrena para tomar los valores de la medición de una nueva imagen y encontrar a la persona que tenga imágenes con los valores más cercanos.

  * ### Base de Datos
Para la creación de de la base de datos es necesario crear una carpeta con el nombre “known_faces” en la que dentro de ella se crearán carpetas independientes con el nombre de cada uno de los usuarios, dentro de ellas podrán colocar sus respectivas imágenes.

![imagen](https://user-images.githubusercontent.com/75091603/204875835-fb1b4046-69ae-4175-b2b9-4efd8ae3c94a.png)

Ejemplificación del correcto orden de la base de datos.

  * ### Demostración
Una vez implementados estos pasos llegamos a un resultado en el que con unos “if” logramos condicionar el acceso al programa para controlar el robot, el cual únicamente nos será accedido si somos reconocidos por este.

     
![imagen](https://user-images.githubusercontent.com/75091603/204873435-c916f506-4f58-4f25-867a-a277d11ad3d4.png)
           
Ejemplificación del correcto resultado del programa.


* ## Recolección de objetos

Para que BayTec lograra recolectar los pastilleros de los pacientes, se hizo uso del AR Tag que viene incorporado en el brazo del LoCoBot.
![artag](https://user-images.githubusercontent.com/84928665/205418229-ea9a52b0-2ec8-47c5-86b9-d33d8c11085d.jpeg)


En cada proceso de recolección de pastilleros, el robot coloca la cámara y el brazo de tal manera que el AR Tag sea visible para la cámara. Una vez que realiza esto, obtiene la posición del Tag respecto al brazo con una función predefinida. A continuación, coloca la cámara de manera que la superficie de la mesa de servicio sea claramente visible. 

![mesa](https://user-images.githubusercontent.com/84928665/205418234-2a849e68-7b09-45a1-8380-2eab7937e6d1.jpeg)

El siguiente paso consiste en realizar la detección de clusters y una vez que ha identificado los objetos sobre la mesa los etiqueta de la siguiente manera: "cluster_#cluster". Ya que tiene estas etiquetas, puede decidir cuál es el pastillero que debe recolectar según las instrucciones dadas.

* ## Mapeo

Uno de los objetivos de BayTec es llegar a las habitaciones de los pacientes, los cuales tienen una ubicación especifíca y estática. Para poder cumplir con esto, primero fue necesario realizar un mapeo del lugar en el que se trasladaría. Este mapeo consiste en un conjunto de datos e imágenes que representan un espacio físico. El trabajo en conjunto del LIDAR y la cámara 3D del LoCoBot hicieron que fuera posible obtener este mapa. Los pasos que se siguieron son los siguientes:

  * ### Setup inicial y definición del espacio de trabajo

El primer paso fue definir el espacio sobre el que se realizaría el mapeo. Para esto, el equipo construyó dos habitaciones con estructuras de madera, los cuales se colocaron en un cuarto más grande. 

![Octavo entregable_ Entrega semanal](https://user-images.githubusercontent.com/75114333/205381209-0c0273e2-3928-474d-ad35-7c7b741693c7.png)

![espacio de trabajo](https://user-images.githubusercontent.com/75114333/204881444-689e0a1e-900b-47fe-b273-ca39e0a3cb78.jpg)

Este fue el espacio que se delimitó y sobre el que el robot ejecutaría la navegación. Posteriormente, se realizó la conexión con un control de PS4 para poder controlar los movimientos del LoCoBot y llevarlo a los lugares que se deseaban mapear. 

![image](https://user-images.githubusercontent.com/75114333/205378468-b2151ca8-5552-4239-b7c2-47b83bc5cee9.png)


  * ### Mapeo y visualización en Rviz

A continuación, mediante los siguientes comandos de _roslaunch_ se inicializaron los sistemas necesarios para comenzar a navegar en el espacio.

`roslaunch xslocobot_nav xslocobot_nav.launch locobot_model:=locobot_wx250s use_lidar:=true use_rviz:=true rtabmap_args:=-d`

`roslaunch xslocobot_joy xslocobot_joy.launch locobot_model:=tocobot_wx250s launch_driver:=false`

Posteriormente, se procedió a realizar la navegación controlada a través del espacio delimitado previamente. Para esto, se llevó el robot a puntos separados por aproximadamente un metro, en los cuales se realizó una rotación de 360° de manera lenta para que este pudiera caṕturar la información sobre el lugar. Una vez realizado esto, se observó en el software Rviz el resultado obtenido, el cual se ve de la siguiente manera: 

![WhatsApp Image 2022-12-02 at 8 10 52 PM(1)](https://user-images.githubusercontent.com/84928665/205418252-8ea3d6e2-ffcb-4b45-812a-e1c1e910cfd2.jpeg)


Como se puede observar, el mapa cuenta con una representación gráfica del espacio de trabajo. Así como con mapas de costo global y local(global and local costmap), los cuales indican al robot cuáles son sus límites y así evitar chocar con obstáculos y paredes.

Una vez creado el mapa, este se guarda en una ubicación predeterminada y se encuentra listo para usarse y proceder con la navegación autónoma.

* ## Navegación autónoma

Una vez creado el mapa y que se ha verificado que es correcto, se puede continuar con la navegación autónoma. Para realizar esto, fue necesario primero ubicar el marco de referencia y establecer los puntos clave para el funcionamiento de nuestro sistema.

1. Marco de referencia

El mapa se encuentra ubicado en el II cuadrante del plano cartesiano. De la siguiente manera: (Imagen mapa con cuadrante)

El eje x llega hasta aproximadamente -3 unidades y el eje y hasta 5 unidades.

2. Coordenadas clave

Una vez obtenido el marco de referencia, se ubicaron los puntos clave entre los cuáles estaría navegando el LoCoBot. Estos corresponden a la ubicación de las dos habitaciones, así como la mesa en la que se encuentran los pastilleros. Las coordenadas aproximadas son:
* habitación 1: [x=-1.4,y=2.2,yaw=0.087] 
* habitación 2: [x=-1.55,y=2.2,yaw=3.14*1.05]
* mesa de servicio:[x=-1.5,y=0.75,yaw=-math.pi/2].

3. Movimiento de LoCoBot

Ya que se tienen definidas las coordenadas a las que navegará, se puede iniciar la navegación mediante funciones predefinidas. Asimismo, se incluyeron movimientos extra para poder lograr una navegación más precisa. Estos se hicieron, de igual manera. con funciones predefinidas en las que se le indicó si el movimiento sería a lo largo del eje X o un movimiento de rotación (yaw), además de la velocidad (m/s y rad/s) y la duración del movimiento.

Mediante esta combinación de poses y movimientos, el robot es capaz de llegar a las habitaciones y la mesa de servicio de manera precisa.

* ## Sistema completo

1. Se empezará por mapear la zona de trabajo con el sensor **LIDAR** en el que el **LoCoBot** estará repartiendo las pastillas a los pacientes para que se guarde el espacio de trabajo.

1. Mediante la **App BayTec** se asignará la habitación, pastillero y horario para la entrega de pastillas de los pacientes, esta información se guardará en la base de datos de **Firebase**.

1. **BayTec** activará la rutina de recolección de pastillas al momento de que coincida la hora actual con la recibida de la base de datos en **Firebase**.

1. Después de recoger las pastillas irá a la habitación asignada previamente en la **App BayTec**.

1. Entrará a la habitación asignada y hará un match entre el paciente asignado con la **Cámara Web Perfect Choice** mediante el algoritmo de **Reconocimiento facial**, si coincide paciente asignado con el reconocimiento facial hará la entrega de las pastillas, si no hace match se regresará a la base sin haber entregado las pastillas.

1. Si entregó las pastillas, el siguiente movimiento será tomar los signos vitales, para ello se tomará primero la temperatura con el **Sensor de Temperatura GY-906** que estará a un costado del gripper del LoCoBot el cual hará una rotación de 90° para mayor comodidad del paciente, luego el gripper dará un giro de 180° dado que el **Sensor de Oxigenación y Frecuencia cardiaca MAX30102 ** estará del lado contrario y tomará dichos signos.

1. Los datos de esos signos vitales se enviarán a la base de datos de **ThingSpeak** mediante la **Raspberry Pi 3B+** para que en la App de **ThingView Free** se visualicen las tomas de los signos vitales en gráficas del paciente en cuestión.

1. Finalmente, **BayTec** regresará a su punto de inicio en la espera de volver a realizar la rutina con la hora programada en **App BayTec**.

**Nota:** A partir del punto 3 se reproduce un audio para una interacción más amigable de **BayTec** con el espacio de trabajo y con el paciente.

* ## VIDEO FINAL

Video del proyecto en el siguiente link:
[BayTec: Tu asistente médico personal ♡](https://youtu.be/oMtpLIiOAt8)

***

# CONCLUSIONES

***
* BayTec es un asistente médico robótico para personas medianamente estables de salud que requieran atención no intensiva y/o que la zona sea riesgo de contagio.

* El área de oportunidad es grande por lo que es escalable y se puede acondicionar para otros propósitos para el bien del ser humano.

***

# REFERENCIAS

***
1. INEGI. “ESTADÍSTICAS A PROPÓSITO DEL DÍA INTERNACIONAL DE LAS PERSONAS ADULTAS MAYORES (1º DE OCTUBRE. 29 de Septiembre 2021”. INEGI.web.29 de Septiembre 2021.

1. Jonatan E. Salinas-Avila, Hugo G. Gonzalez-Hernandez, Nashely Martinez-Chan, Carlos M. Bielma-Avendano, Ximena A. Salinas-Molar, and Martin O. Garcia-Garcia.”Assistant Delivery Robot for Nursing Home using ROS: Robotic prototype for medicine delivery and vital signs registration”. In The 2022 5th International Conference on Electronics, Communications and Control Engineering (ICECC 2022).web. 8 de Julio de 2022

1. Y. Cheng and G. Y. Wang, “Mobile robot navigation based on lidar”. 2018 Chinese Control And Decision Conference (CCDC).( 2018): 1243-1246.web.

1. Ramos Leyva, Griselda Amayrani.”SENSOR MAX 30102 CON ARDUINO PARA LA DETECCIÓN DE LA OXIGENACIÓN EN LA SANGRE”. INNOVA INGENIERÍA.no. 6 (2021): 8.web 

1. Cuevas Castañeda, C. C. “Ros-Gazebo. Una Valiosa Herramienta De Vanguardia Para El Desarrollo De La Robótica”. Publicaciones E Investigación, vol. 10, (2016):145-60.web

1. Locsin, Rozzano C. and Hirokazu Ito. "Can humanoid nurse robots replace human nurses." Journal of Nursing 5.1 (2018): 1-6.

1. Hu, John, et al. "An advanced medical robotic system augmenting healthcare capabilities-robotic nursing assistant." 2011 IEEE international conference on robotics and automation. IEEE, 2011.

1. Hu, Guosheng, et al. "When face recognition meets with deep learning: an evaluation of convolutional neural networks for face recognition." Proceedings of the IEEE international conference on computer vision workshops. 2015.

1. Plageras, Andreas P., et al. "Efficient IoT-based sensor BIG Data collection–processing and analysis in smart buildings." Future Generation Computer Systems 82 (2018): 349-357.

1. Singh, Diksha, et al. "TurtleBot: Design and Hardware Component Selection." 2018 International Conference on Computing, Power and Communication Technologies (GUCON). IEEE, 2018.

1. Maalouf, N., Sidaoui, A., Elhajj, I.H. and Asmar, D. (2018), Robotics in Nursing: A Scoping Review. Journal of Nursing Scholarship, 50: 590-600. https://doi.org/10.1111/jnu.12424

1. P. Manikandan, G. Ramesh, G. Likith, D. Sreekanth and G. Durga Prasad, "Smart Nursing Robot for COVID-19 Patients," 2021 International Conference on Advance Computing and Innovative Technologies in Engineering (ICACITE), 2021, pp. 839-842, doi: 10.1109/ICACITE51222.2021.9404698.

1. Park, Hyun Keun, et al. "A nursing robot system for the elderly and the disabled." International Journal of Human-friendly Welfare Robotic Systems (HWRS) 2.4 (2001): 11-16.

1. S. Huang, T. Tanioka, R. Locsin, M. Parker and O. Masory, "Functions of a caring robot in nursing," 2011 7th International Conference on Natural Language Processing and Knowledge Engineering, 2011, pp. 425-429, doi: 10.1109/NLPKE.2011.6138237.

1. Pandey A, Pandey S, Parhi DR. Mobile robot navigation and obstacle avoidance techniques: A review. Int Rob Auto J. 2017;2(3):96-105. DOI: 10.15406/iratj.2017.02.00023

1. Domínguez-Alcón, Carmen. "Ética del cuidado y robots." Cultura de los cuidados 47 (2017): 9-13.

1. Waldow, Vera Regina, and Concha Gérman-Bés. "Tecnologías Avanzadas e Inteligencia Artificial: reflexión sobre desarrollo, tendencias e implicaciones para la Enfermería." Index de Enfermería 29.3 (2020): 142-146.

1. Franco, Florentino Nieto. "Implementación robótica de una visión intencional del cuidado cíclico dirigido al Otro." Revista Ene de Enfermería 11.3 (2017).

1. Vallor, Shannon. "Carebots and caregivers: Sustaining the ethical ideal of care in the twenty-first century." Machine Ethics and Robot Ethics. Routledge, 2020. 137-154.

1. Sparrow, Robert. "Robots in aged care: a dystopian future?." AI & society 31.4 (2016): 445-454.

***
# ANEXOS

***
Para acceder a los códigos se encuentran en el siguiente enlace: [Códigos](https://github.com/anthonyibrail/BayTec)

***

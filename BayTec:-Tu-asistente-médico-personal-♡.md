Welcome to the BayTec wiki!
## Equipo

* **Laura Patricia Carrasco Molina** - [laumoli](https://github.com/laumoli)
* **Manuel Amadeo Villarreal González** - [ManuelAmadeoVillarrealGonzalez](https://github.com/ManuelAmadeoVillarrealGonzalez)
* **Sergio Alonso Saldaña Millán** - [Alonsomillan](https://github.com/Alonsomillan)
* **Antony Ibrail Ortega Méndez** - [anthonyibrail](https://github.com/anthonyibrail)

Proyecto de Robótica - Semestre AD 2022

***

# INTRODUCCIÓN

***
Hace un par de años una pandemia golpeó al mundo entero causando que el personal médico se desgastara dando toda la atención posible por atender a las personas infectadas, al mismo tiempo, ellos también se cuidaran más para evitar ser contagiados y así no ser un riesgo para esparcir el coronavirus (COVID‑19) provocado por el virus SARS-CoV-2. Ante esta situación, se plantea una opción para el cuidado de pacientes que requieran una atención **NO** intensiva para la toma de signos vitales y la recolección y entrega de pastillas mediante la tecnología del [LoCoBot WX250](https://www.trossenrobotics.com/locobot-wx250.aspx).

***

# OBJETIVO

***
BayTec será un robot enfermero capaz de realizar la recolección de datos de los principales 
signos vitales de cada uno de los usuarios, así como hacer la entrega de medicamentos 
en un horario establecido.


***

# DESARROLLO

* ## Mapeo

Uno de los objetivos de BayTec es llegar a las habitaciones de los pacientes, los cuales tienen una ubicación especifíca y estática. Para poder cumplir con esto, primero fue necesario realizar un mapeo del lugar en el que se trasladaría. Este mapeo consiste en un conjunto de datos e imágenes que representan un espacio físico. El trabajo en conjunto del LIDAR y la cámara 3D del LoCoBot hicieron que fuera posible obtener este mapa. Los pasos que se siguieron son los siguientes:

* ### Setup inicial y definición del espacio de trabajo

El primer paso fue definir el espacio sobre el que se realizaría el mapeo. Para esto, el equipo construyó dos habitaciones con estructuras de madera, los cuales se colocaron en un cuarto más grande. (Imagen salón)


Este fue el espacio que se delimitó y sobre el que el robot ejecutaría la navegación. Posteriormente, se realizó la conexión con un control de PS4 para poder controlar los movimientos del LoCoBot y llevarlo a los lugares que se deseaban mapear. (Imagen PS4)

* ### Mapeo y visualización en Rviz

A continuación, mediante los siguientes comandos de _roslaunch_ se inicializaron los sistemas necesarios para comenzar a navegar en el espacio.

`roslaunch xslocobot_nav xslocobot_nav.launch locobot_model:=locobot_wx250s use_lidar:=true use_rviz:=true rtabmap_args:=-d`
`roslaunch xslocobot_joy xslocobot_joy.launch locobot_model:=tocobot_wx250s launch_driver:=false`

Posteriormente, se procedió a realizar la navegación controlada a través del espacio delimitado previamente. Para esto, se llevó el robot a puntos separados por aproximadamente un metro, en los cuales se realizó una rotación de 360° de manera lenta para que este pudiera caṕturar la información sobre el lugar. Una vez realizado esto, se observó en el software Rviz el resultado obtenido, el cual se ve de la siguiente manera: (imagen Rviz)

Como se puede observar, el mapa 




* ## Navegación autónoma
* ## Sistema completo

***

***

# CONCLUSIONES

***
* BayTec es un asistente médico robótico para personas medianamente estables de salud que requieran atención no intensiva y/o que la zona sea riesgo de contagio.

* El área de oportunidad es grande por lo que es escalable y se puede acondicionar para otros propósitos para el bien del ser humano.

***

# REFERENCIAS

***

***

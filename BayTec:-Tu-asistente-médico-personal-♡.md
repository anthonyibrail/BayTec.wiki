Welcome to the BayTec wiki!

***

# INTRODUCCIÓN

***

***

# OBJETIVO

***

***

# DESARROLLO

## Mapeo

Uno de los objetivos de BayTec es llegar a las habitaciones de los pacientes, los cuales tienen una ubicación especifíca y estática. Para poder cumplir con esto, primero fue necesario realizar un mapeo del lugar en el que se trasladaría. Este mapeo consiste en un conjunto de datos e imágenes que representan un espacio físico. El trabajo en conjunto del LIDAR y la cámara 3D del LoCoBot hicieron que fuera posible obtener este mapa. Los pasos que se siguieron son los siguientes:

### Setup inicial y definición del espacio de trabajo

El primer paso fue definir el espacio sobre el que se realizaría el mapeo. Para esto, el equipo construyó dos habitaciones con estructuras de madera, los cuales se colocaron en un cuarto más grande. (Imagen salón)


Este fue el espacio que se delimitó y sobre el que el robot ejecutaría la navegación. Posteriormente, se realizó la conexión con un control de PS4 para poder controlar los movimientos del LoCoBot y llevarlo a los lugares que se deseaban mapear. (Imagen PS4)

### Mapeo y visualización en Rviz

A continuación, mediante los siguientes comandos de _roslaunch_ se inicializaron los sistemas necesarios para comenzar a navegar en el espacio.

`roslaunch xslocobot_nav xslocobot_nav.launch locobot_model:=locobot_wx250s use_lidar:=true use_rviz:=true rtabmap_args:=-d`
`roslaunch xslocobot_joy xslocobot_joy.launch locobot_model:=tocobot_wx250s launch_driver:=false`

Posteriormente, se procedió a realizar la navegación controlada a través del espacio delimitado previamente. Para esto, se llevó el robot a puntos separados por aproximadamente un metro, en los cuales se realizó una rotación de 360° de manera lenta para que este pudiera caṕturar la información sobre el lugar. Una vez realizado esto, se observó en el software Rviz el resultado obtenido, el cual se ve de la siguiente manera: (imagen Rviz)

Como se puede observar, el mapa 




## Navegación autónoma
## Sistema completo

***

***

# CONCLUSIONES

***

***

# REFERENCIAS

***

***

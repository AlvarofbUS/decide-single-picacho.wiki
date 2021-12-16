# **Decide-single-picacho**
* Grupo 2
* Curso escolar: 2021/2022
* Asignatura: Evolución y gestión de la configuración
## Miembros del grupo:
* [Frías Balbuena, Álvaro](https://github.com/AlvarofbUS)
* [Chacón Romero, Luís](https://github.com/luicharom10)
* [Excoffier, Valentin](https://github.com/Balouze)
* [Romero Caro, Manuel Antonio](https://github.com/manromcar2)
## Enlaces de interés
* [Repositorio del código](https://github.com/AlvarofbUS/decide-single-picacho)

# Resumen ejecutivo
Nuestro equipo pertenece al tipo "single" dado que trabajamos en solitario sin coordinarnos con otros grupos. Por ello, en vez de que cada grupo se centre en mejorar un módulo en particular, nosotros tocamos varios módulos para poder hacer ciertas mejoras a la aplicación y que se vea reflejado en el flujo de la aplicación. Los módulos que vamos a tocar son: Votaciones, Cabina, Postprocesado y Visualizer.

En el módulo de **votaciones** es donde el usuario crea la votación con todos sus parámetros (preguntas, auth, nombre, descripción, preguntas, etc.).

El módulo de **cabina** es una interfaz que permite a los usuarios votar en las votaciones creadas y empezadas de manera sencilla accediendo a estas votaciones por url.

El módulo de **postprocesado** es el encargado de realizar el conteo de los votos provenientes de cabina de una votación dada. Puede implementar diferentes reglas para tratar estos datos, tales como Ley D'Hondt, regla de paridad, etc.

El módulo de **visualizer** es el encargado de mostrar los resultados de la votación, una vez finalizada, de manera visual.

Los **cambios propuestos** son: implementar en el módulo de votaciones la posibilidad de elegir la regla de paridad para procesar sus votos, crear en postprocesado esta regla de paridad, modificar el módulo de visualizer para que estos datos se vean de manera visual y para el módulo de cabina, permitir al usuario ver un listado con las votaciones que se le permite votar y así hacerle más fácil realizar esta acción. Además, se implementará una traducción al francés de la aplicación.

Por último, procederemos a exponer el número de horas invertidas por el equipo en cuando al desarrollo de los incrementos realizados sobre el proyecto decide. Además, se mostrará visualmente el número de commits, test y el incremento que ha realizado cada uno de los integrantes.

|Miembros del equipo	     | Commit |  Test  |           Incremento                | Horas invertidas
| --                         |  --    |  --    |               --                    |      --
|Frías Balbuena, Alvaro      |   x    |   x    |   Listado de votaciones en cabina   |       x
|Chacón Romero, Luís         |   x    |   x    |        Regla de paridad             |       x
|Excoffier, Valentin         |   x    |   x    |Traducción al francés y modificación en votación para elegir regla de postpocesado|    x
|Romero Caro, Manuel Antonio |   x    |   x    |   Mostrar de manera visual los votos efectuados    |     x

# Descripción del sistema
El sistema decide, sobre el cual se trabaja en este proyecto es un sistema de voto que implementa un sistema básico para llevar a cabo votaciones electrónicas de una manera más barata y más accesible para todo tipo de personas que vayan a realizar cualquier votación, ya sean personas con discapacidad, movilidad reducida o simplemente personas que quieran acceder a una votación de manera telemática en estos tiempos de pandemia.

EL sistema Decide se compone de distintos módulos independientes que están conectados mediante API requests. Dichos módulos son:

* Base
* Autentificación
* Censo
* Votación
* Cabina
* Mixnet
* PostProcesado
* Visualizer (Módulo encargado de la visualización de datos)

Comenzaremos hablando del **módulo base** que simplemente actúa como una librería Python, de tal manera que aporta funcionalidades generales y comunes para el resto del sistema.

El **módulo de autenticación** es el que permite a cada votante mediante un sistema de logueo mediante usuario contraseña ingresar en el sistema de manera que pueda responder a las preguntas de las votaciones, aumentando así la seguridad del sistema Decide.

El **módulo de Censo** es el módulo que se encarga de registrar la lista de los votantes que están autorizados a realizar las votaciones. De manera que si un votante y una votación no están relacionadas en el censo este usuario no tendrá los privilegios necesarios para poder votar en dicha votación. Además, almacena aquellos usuarios que ya han votado evitando así la problemática que surgiría si un votante tuviera la capacidad de votar varias veces en la misma votación favoreciendo sus intereses.

Por otro lado, tenemos el **módulo de Cabina** que se encarga de presentar una interfaz de usuario en la que el votante pueda elegir su respuesta a una votación. Para acceder a este módulo, se le ofrece una url al usuario y al entrar, si no está logueado, le exige loguearse para identificarse y, tras esto, accederá a la votación dónde podrá efectuar su voto de manera sencilla.

El **módulo de votación** se encarga de procesar la información que el usuario ha introducido en el módulo de cabina, para posteriormente, enviarla al **módulo de mixnet** donde se lleva a cabo el cifrado de todos los datos y se envía al módulo de postprocesado.

El **módulo de postprocesado** está conectado al módulo de votación, de que recibe los datos, y a quién envía los datos una vez han sido tratados. Los datos se presentan al módulo de postprocesado en un formato de tipo JSON, compuesto por las claves option que corresponde a las diferentes respuestas a una pregunta, 'number' que se corresponde con el número de esa respuesta dentro de la question y 'votes' que se corresponde con el número de votos que ha recibido cada pregunta. Con estos datos, los trata según el método elegido, regla de paridad, ley D'Hondt, etc. y tras esto, lo manda al módulo de votación.

 El **módulo de visualización** es un frontend en el que se muestran los resultados finales de la votación para poder visualizar de manera sencilla los votos realizados por los diferentes usuarios implicados en la votación.

## Los cambios propuestos son:
* En el **módulo de votación**, a la hora de la creación de esta, permitiremos incluir la posibilidad de elegir que tipo de postprocesado quiere el creador de la votación que se efectúe. En especial, será incluida como nueva forma de postprocesado la "Regla de la paridad" que se encarga de hacer una asignación de escaños a los candidatos de las options siguiendo ley de la paridad. Es decir, reparte los escaños entre los candidatos según su orden en la lista y alternando entre hombres y mujeres. Esta nueva regla será creada en el **módulo de postprocesado** donde se tendrá que implementar diferentes métodos para primero, saber cuál es el tipo elegido por el creador de la votación, luego si ha sido esta regla elegida, crear un método para efectuar el conteo de los votos aplicando esta regla y, tras esto, hacer que estos resultados sean mandados al módulo de votación. En el **módulo de visualizer**, mostraremos de manera sencilla estos resultados para que el creador de la votación puede ver de manera visual como ha acabado la votación y pueda tratar este resultado de la manera que él vea conveniente. Otro de los problemas que hemos encontrado, es que un usuario sólo puede acceder a su votación ofreciéndole una url en específico para una votación pero no tiene la posibilidad de visualizar todas las votaciones en las que se le permite votar si no que deben de ofrecerle una url por cada votación. Por ello, en el **módulo de cabina**, implementaremos un paso entre el logueo para la identificación y el acceder a la votación específica para votar. Entre estos pasos, accediendo a una url genérica, podrá visualizar un listado de todas las votaciones a la que puede acceder facilitando esta acción tanto a los usuarios como a las personas que crean las votaciones dado que así no debe de ofrecer una url a cada usuario pudiendo ser alguno de ellos olvidados. Ahora, el usuario podrá acceder a esta url y ver en cada momento si tiene alguna votación pendiente de votar. 

# Visión global del proceso de desarrollo

El proceso de desarrollo empeza por la definición de las tareas. Utilizabamos la herramienta de github.com en la pestaña _Projects_ para hacerlo. Dividiendo el trabajo en tareas, nos repartimos las tareas de desarollo y de documentación para que cada uno tenga tareas de los dos tipos asignadas. 

## El ejemplo de la implementacion de la ley de la paridad

La implementacion de la ley de la paridad(tarea #1), que consiste en añadir una opcion de postprocesado de los votes necesitaba por cierto la programmacion del algoritmo de postprocesado pero diversificando el grupo de posibilidades de postprocesado tenía que juntar su implementacion con la implementacion de la tarea #6 que consiste en añadir la posibilidad de elegir el tipo de postprocesionado. De hecho, con una segunda posibilidad de postprocesado, el usuario que cree una votacion tendriá que tener una manera de selecionar cual de la ley d'hondt, ya implementadaa, y la ley de la paridad prefierará utilizar.

Por eso, primeramente tenía que planificar este dos tareas juntas, creando primeramente la tarea #6, añadiendo un campo postprocesado en la creacion y modificacion de una votación y creando una lista desplegable para elegir la solucion deseada.


# Entorno de desarrollo

El entorno de desarollo de cada miembro del equipo es el mismo, primeramente trabajando en una partición de disco duro con el sistema operativo Ubuntu 20.04.3 LTS (Verificar)
   Siguendo el [Tutorial de installación de Decide](https://1984.lsi.us.es/wiki-egc/index.php/Instalaci%C3%B3n_de_Decide_21-22) disponible aquí, se instala todo el software requisito para poder ejecutar la applicacion decide.

(DESCRIBIR)

   Una vez la applicacion funcional con todas las pruebas funcionando se puede installar el software relacionado al propio desarollo. El equipo utilizaba Visual Studio Code 1.61.2 como IDE y Git 2.25.1 como software de control de versiones.(Verificar) Se instalaba Python 3.8.8 

Siguen todas las versiones de los componentes necesarios a la ejecuccion del proyecto:
* Django==2.0
* pycryptodome==3.6.6
* djangorestframework==3.7.7
* django-cors-headers==2.1.0
* requests==2.18.4
* django-filter==1.1.0
* psycopg2-binary==2.8.6
* django-rest-swagger==2.2.0
* coverage==4.5.2
* django-nose==1.4.6
* jsonnet==0.12.1

La lista de este componentes es escribida en el documento "requirements.txt" a la base del proyecto para que cada miembro del equipo utiliza las mismas versiones. Eso permite minimizar las erores relacionadas a versiones.
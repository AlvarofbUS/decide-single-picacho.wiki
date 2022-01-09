# **Decide-single-picacho**
* Grupo 2
* Curso escolar: 2021/2022
* Asignatura: Evolución y gestión de la configuración
## Miembros del grupo:
* [Frías Balbuena, Álvaro](https://github.com/AlvarofbUS)
* [Chacón Romero, Luís](https://github.com/luicharom10)
* [Excoffier, Valentin](https://github.com/Balouze)
* [Romero Caro, Manuel Antonio](https://github.com/manromcar2) - **No se presenta al M3**
## Enlaces de interés
* [Repositorio del código](https://github.com/AlvarofbUS/decide-single-picacho)

# Resumen ejecutivo
Nuestro equipo pertenece al tipo "single" dado que trabajamos en solitario sin coordinarnos con otros grupos. Por ello, en vez de que cada grupo se centre en mejorar un módulo en particular, nosotros tocamos varios módulos para poder hacer ciertas mejoras a la aplicación y que se vea reflejado en el flujo de la aplicación. Los módulos que vamos a tocar son: Votaciones, Cabina, Postprocesado y Visualizer.

En el módulo de **votaciones** es donde el usuario crea la votación con todos sus parámetros (preguntas, auth, nombre, descripción, preguntas, etc.).

El módulo de **cabina** es una interfaz que permite a los usuarios votar en las votaciones creadas y empezadas de manera sencilla accediendo a estas votaciones por url.

El módulo de **postprocesado** es el encargado de realizar el conteo de los votos provenientes de cabina de una votación dada. Puede implementar diferentes reglas para tratar estos datos, tales como Ley D'Hondt, regla de paridad, etc.

El módulo de **visualizer** es el encargado de mostrar los resultados de la votación, una vez finalizada, de manera visual.

Los **cambios propuestos** son: implementar en el módulo de votaciones la posibilidad de elegir la Ley D'Hondt para procesar sus votos, crear en postprocesado un método para aplicar la Ley D'Hondt, modificar el módulo de visualizer para que estos datos se vean de manera visual y para el módulo de cabina, permitir al usuario ver un listado con las votaciones que se le permite votar y así hacerle más fácil realizar esta acción. Además, se implementará una traducción al francés de la aplicación.

Por último, procederemos a exponer el número de horas invertidas por el equipo en cuando al desarrollo de los incrementos realizados sobre el proyecto decide. Además, se mostrará visualmente el número de commits, test y el incremento que ha realizado cada uno de los integrantes.

|Miembros del equipo	     | Commit | Líneas Añadidas | Líneas Borradas|  Test  |  Incremento     | Horas invertidas
| --                         |  --    |  --             |  --            |  --    |   --            |      --
|Frías Balbuena, Alvaro      |   115  |   +1055         |   -389         |   4    |   Listado de votaciones en cabina   |       x
|Chacón Romero, Luís         |   24   |   +331          |   -87          |   x    |   Ley D'Hondt y Ley Simple         |       x
|Excoffier, Valentin         |   7    |   +38           |   -24          |   0    | Añadir posibilidad de elegir tipo de postprocesado|    x
|Romero Caro, Manuel Antonio |   x    |   x             |   x            |   x    |   Mostrar de manera visual los votos efectuados    |   x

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

El **módulo de postprocesado** está conectado al módulo de votación, de que recibe los datos, y a quién envía los datos una vez han sido tratados. Los datos se presentan al módulo de postprocesado en un formato de tipo JSON, compuesto por las claves 'option' que corresponde a las diferentes respuestas a una pregunta, 'number' que se corresponde con el número de esa respuesta dentro de la question y 'votes' que se corresponde con el número de votos que ha recibido cada pregunta. Con estos datos, los trata según el método elegido, regla de paridad, ley D'Hondt, etc. y tras esto, lo manda al módulo de votación.

 El **módulo de visualización** es un frontend en el que se muestran los resultados finales de la votación para poder visualizar de manera sencilla los votos realizados por los diferentes usuarios implicados en la votación.

## Los cambios propuestos son:
* En el **módulo de votación**, a la hora de la creación de esta, permitiremos incluir la posibilidad de elegir que tipo de postprocesado quiere el creador de la votación que se efectúe. En especial, será incluida como nueva forma de postprocesado la "Ley D'Hondt" que se encarga de hacer una asignación de escaños a los candidatos de las options siguiendo Ley de D'Hondt. Es decir, reparte los escaños entre los candidatos según su orden en la lista y alternando entre hombres y mujeres. Esta nueva regla será creada en el **módulo de postprocesado** donde se tendrá que implementar diferentes métodos para primero, saber cuál es el tipo elegido por el creador de la votación, luego si ha sido esta regla elegida, crear un método para efectuar el conteo de los votos aplicando esta regla y, tras esto, hacer que estos resultados sean mandados al módulo de votación. En el **módulo de visualizer**, mostraremos de manera sencilla estos resultados para que el creador de la votación puede ver de manera visual como ha acabado la votación y pueda tratar este resultado de la manera que él vea conveniente. Otro de los problemas que hemos encontrado, es que un usuario sólo puede acceder a su votación ofreciéndole una url en específico para una votación pero no tiene la posibilidad de visualizar todas las votaciones en las que se le permite votar si no que deben de ofrecerle una url por cada votación. Por ello, en el **módulo de cabina**, implementaremos un paso entre el logueo para la identificación y el acceder a la votación específica para votar. Entre estos pasos, accediendo a una url genérica, podrá visualizar un listado de todas las votaciones a la que puede acceder facilitando esta acción tanto a los usuarios como a las personas que crean las votaciones dado que así no debe de ofrecer una url a cada usuario pudiendo ser alguno de ellos olvidados. Ahora, el usuario podrá acceder a esta url y ver en cada momento si tiene alguna votación pendiente de votar y un listado completo de todas las votaciones. 

# Visión global del proceso de desarrollo

Para explicar la visión global del proceso de desarrollo vamos a poner como ejemplo como se ha implementado el algoritmo de recuento de votos el cual se encuentra en el módulo de postprocesado. El funcionamiento de este algoritmo se basa en repartir un número de escaños asignados a una votación por medio de la ley D’Hondt.
Para asignar las tareas a realizar y llevar un control de las mismas se ha utilizado Github. Gracias a esta herramienta definimos las tareas, las asignamos a los miembros correspondientes y sabemos en que estado se encuentran en todo momento. En el caso de la funcionalidad que estamos poniendo de ejemplo se crean dos tareas: 

-	Implementar Ley D’Hondt.
-	Test Ley D’Hondt.

A lo largo de la realización de la funcionalidad podría haber más tareas relacionadas como la solución de bug, pero estas son las prioritarias para su desempeño.
Una vez creada la Issue en el tablero de Github cuyo estado siendo To Do, el miembro al que se le ha asignado la tarea es el responsable de decidir cuándo y como desarrollarla en función de las etiquetas de prioridad que tenga la Issue. Una vez que se dispone a empezar, lo primero que debe hacer es crear la rama correspondiente a esa tarea desde develop, esta es descrita según el id de la Issue, en el caso de que el id fuera #22 la rama en cuestión se denominaría feature/task-22 y posteriormente nos situaríamos en la rama recientemente creada, esto se realizaría gracias a los comandos:

-       git branch feature/task-22 
-       git checkout feature/task-22

Una vez comience a trabajar en la tarea se desplazada a la columna  In progress, el desarrollador encargado de la tarea irá subiendo los cambios que vaya creyendo conveniente a su rama en local y posteriormente en remoto, esto se realiza mediante los comandos:

-       Git commit 
-       Git push

Cuando comprueba que la funcionalidad implementada carece de fallos y funciona correctamente procede a notificar a los distintos miembros del grupo mediante los canales de comunicación whatsapp o discord del estado en el que se encuentra su tarea y a desplazar la Issue a la columna In review. Los demás miembros una vez han sido avisados revisan la tarea realizada por el compañero y una vez dan todos su consentimiento esta rama se mergea a develop con el fin de no subir código erróneo a una de las ramas principales, esto se realiza mediante los siguientes comandos:

-       Git checkout develop 
-       Git fetch
-       Git merge feature/task-22

Posteriormente se solucionarían los conflictos en el caso de que los hubiera, se desplazaría la tarea a la columna Done y se cerraría la Issue. Con esto ya tendríamos implementado correctamente el algoritmo de la Ley D’Hondt en develop como esta tarea depende de otras como elegir este método de recuento y mostrar los resultados según el mismo se queda en develop hasta que es integrado con sus tareas dependientes, una vez que funciona en develop todo correcto se mergea el código 100 % limpio a master y será esta rama la que será desplegada. 



El proceso de desarrollo empieza por la definición de las tareas. Utilizábamos la herramienta de github.com en la pestaña _Projects_ para hacerlo. Dividiendo el trabajo en tareas, nos repartimos las tareas de desarrollo y de documentación para que cada uno tenga tareas de los dos tipos asignadas, tan sobre la documentación que de programación. Una vez las tareas repartidas, cada uno tenia que documentarse sobre su tarea, las tecnologías disponibles en Django para obtener el resultado deseado, y pensar a que otro compañero su tarea es relacionada. Por ejemplo, la tarea #1 de implementación de la ley d'Hondt está muy relacionada con la tarea #6 permitir la elección del método de postprocesado.

Cada tarea es asignada a un miembro del equipo quien trabaja en sus tareas necesarias para tener un vista simple y precisa de las etapas que seguir para implementar, testar y desplegar sus tareas. Trabajando con la herramienta Git, la organización del código se hizo mediante la creación de las _features_ . En efecto, la rama master quedaba primeramente sin modificación. Creábamos la rama develop desde master y las ramas relacionadas a cada tareas desde develop despues algunos ligeros commit de ajustes para permitir una base homogéneo a cada tarea. Las ramas especificas a las tareas se llaman _feature/task_NUMERODETAREA_ y en este solo se desarrollan modificaciones especificadas al _Issue_ relacionado. El desarollador hace commits y el _push_ hasta el remote de Git cuando proporciona resultados suficientes en local. Después la rama se _merge_ en la rama develop cuando la _feature_ esta completa o en una rama que necesita el cambio echo para su propio desarollo, como por el ejemplo de las tareas #1 y #6 relacionado arriba. De la rama develop se hacen las pruebas y refactorizaciones potenciales y migraciones para que el código _mergado_ en master sea solo código 100% funcional y limpio.


## El ejemplo de la implementación de la ley D'Hondt
La implementación de la Ley D'Hondt(tarea #1), que consiste en añadir una opción de postprocesado de los votes necesitaba por cierto la programación del algoritmo de postprocesado pero diversificando el grupo de posibilidades de postprocesado tenía que juntar su implementación con la implementación de la tarea #6 que consiste en añadir la posibilidad de elegir el tipo de postprocesado. De hecho, con una segunda posibilidad de postprocesado, el usuario que cree una votación tendría que tener una manera de seleccionar la Ley D'Hondt.

Por eso, primeramente tenía que planificar este dos tareas juntas, creando primeramente la tarea #6, añadiendo un campo postprocesado en la creación y modificación de una votación y creando una lista desplegable para elegir la solución deseada.


# Entorno de desarrollo

Para algunos el entorno de desarrollo escogido ha sido la instalación de Ubuntu en un disco duro externo, otros han tomado la opción de trabajar en una partición de disco duro con el sistema operativo Ubuntu 20.04.3 LTS, siguiendo el [Tutorial de installación de Decide](https://1984.lsi.us.es/wiki-egc/index.php/Instalaci%C3%B3n_de_Decide_21-22) disponible aquí, se instala todo el software requisito para poder ejecutar la aplicación decide. El equipo utilizaba Visual Studio Code 1.61.2 como IDE y Git 2.25.1 como software de control de versiones.(Verificar) Se instalaba Python 3.8.8 

(DESCRIBIR)

   Una vez tenemos el sistema funcionando en el equipo de cada miembro pasamos a instalar los distintos componentes que necesita decide para poder ser ejecutado y probado. Estos componentes a instalar se encuentran en el archivo requeriments.txt, el cual se encuentra en la carpeta raíz de nuestro proyecto, dichos componentes son los siguientes:

* Django==2.0
* pycryptodome==3.6.6
* djangorestframework==3.7.7
* django-cors-headers==2.1.0
* requests==2.23.0
* django-filter==1.1.0
* psycopg2-binary==2.8.4
* django-rest-swagger==2.2.0
* coverage==4.5.2
* django-nose==1.4.6
* jsonnet==0.12.1
* django-heroku
* gunicorn
* django-chartjs
* chartjs
* selenium

En primer lugar para instalar estos componentes nos debemos crear un entorno virtual de python y posteriormente activarlo. Esto se realiza a través del comando: python3 -m env nombre_entorno

Tras ejecutar el comando nos dirigimos a la raíz de nuestro proyecto y ejecutamos el comando pip install -r requirements.txt

Una vez ejecutado se nos instalarán todos los componentes necesarios, una vez han terminado estos procedemos a instalar postgresSQL y crear el usuario decide para la base de datos "decide". Para crear el usuario  y la base de datos basta con utilizar estos comandos:

sudo su - postgres

psql -c "create user decide with password 'decide'"

psql -c "create database decide owner decide"

psql -c "ALTER USER decide CREATEDB"

Una vez ejecutados los comandos descritos anteriormente nos desplazamos a al directorio "/decide" y ejecutamos el siguiente comando para las migraciones:

./manage.py migrate

Después utilizamos el siguiente para la creación de un superusuario, al utilizarlo nos pedirá un usuario y una contraseña que será de usu personal para cada miembro:

./manage.py createsuperuser

Por último ya podemos probar decide y lanzar los tests con los siguientes comandos: 

./manage.py runserver

./manage.py test

# Gestión de incidencias 

Para llevar la gestión de incidencias de nuestro proyecto, primero que todo hemos creado un tablero Kanban dentro de la pestaña "Projects" de nuestro repositorio en GitHub. Dentro del tablero, hemos creado cuatro estados por los que irán pasando las diferentes incidencias o tareas del proyecto: To Do, In Progress, In Review y Done.

* **To Do**: Es el primer estado por el que pasa una issue. Aquí crearemos las issues siguiendo una plantilla para que todas sean homogéneas y llevar un control. La plantilla es la siguiente: 

1. Título: Definición de la tarea de manera resumida para que, a simple vista, sepamos sobre que trata la issue.
2. Descripción: Describe el motivo de la creación de la issue y lo que se pretende hacer o solucionar.
3. Asignación: Se coloca el miembro o miembros de del equipo que se van a encargar de trabajar en la issue.
4. Labels: Clasificar la Issue con las etiquetas que se han definido de acuerdo a la opinión de los miembros del equipo. Las labels (etiquetas) que se pueden usar según lo hemos definido son las siguientes:

Enhacement: utilizada para desarrollar una nueva funcionalidad que mejore el desarrollo de decide.

Test: utilizada para desarrollar los tests de una funcionalidad o parte del código para aumentar la cobertura.

Documentation: utilizada para desarrollar una tarea de documentación.

Bug: utilizada para corregir un fallo que haya surgido en el proyecto. Las denominadas con esta etiqueta deben de llevar además otra etiqueta que designe la prioridad de la issue. Son las siguientes:

Incidencia prioridad 1: La tarea debe realizarse con la mayor brevedad posible.

Incidencia prioridad 2: La tarea debe realizarse próximamente.

Incidencia prioridad 3: La tarea debe realizarse en algún momento del proyecto.

5. Milestone: el fin de un milestone es tener agrupadas todas las tareas dentro de un periodo de tiempo definido e importante para el proyecto. En nuestro caso, hemos creado 2 milestone durante el desarrollo del proyecto: M2 y M3.

* **In Progress**: Las issues que se encuentran en este estado designan que actualmente el miembro asignada a ella está trabajando en ella y se encuentra en desarrollo.

* **In Review**: Las issues que se encuentran dentro de esta nota están en estado pendiente de revisión por los demás compañeros que no están encargadas de realizar la issue es decir, el miembro que ha realizado la issue la ha establecido como terminada pero antes debe de pasar por unas revisiones por parte de los compañeros para dar el visto bueno y poder pasarla a terminada definitivamente.

* **Done**: Todas las issues que se encuentra en Done significan que ya han sido evaluadas por los demás compañeros y todos han verificado que no hay ningún problema y todo está Ok. Una vez estén aquí las issues, la rama en la que se ha realizado en el caso de que haya sido necesario, estaría preparada para ser mergeada en nuestra rama develop del proyecto incluyéndose así a la rama de integración de las nuevas funcionalidades del proyecto.

# Gestión del código fuente

En el apartado del código fuente se ha acordado entre todos los miembros del equipo tanto las funcionalidades que se van a implementar, como el formato que se va a utilizar a la hora de realizar un commit, para ello cada miembro del equipo se ha instalado una plantilla, la cual a la hora de ejecutar el comando git commit automáticamente le aparece la siguiente plantilla:

(Tipo Commit) Cabecera
----------------------
Descripción

Respecto a la gestión del código, hemos optado por la creación de dos ramas principales, "master" en la cual se suben los cambios realizados a lo largo de cada sprint funcionales y testeados listos para el despliegue y otra rama principal "develop" a la cual cada desarrollador con la ayuda y revisión del resto subirá sus cambios una vez se haya garantizado su correcto funcionamiento. En cuanto a la creación de ramas, una vez se le ha asignado una tarea a un miembro, se crea una nueva Issue de la forma descrita en el apartado gestión de incidencias, esa nueva Issue tiene un identificador único que será utilizado para describir el nombre de la rama que implementa esa tarea, de modo que si se crea una Issue para implementar el algoritmo ley simple (feature) con id #22, el nombre de la rama será feature/task-22. En esa rama el desarrollador irá realizando los cambios que el vea convenientes mediante git commit y git push, una vez ha comprobado que funciona correctamente los demás miembros del grupo revisan el trabajo realizado y posteriormente esa rama se mergea con develop con el fin de evitar subir código defectuoso a dicha rama. Las herramientas utilizadas para llevar a cabo la gestión del código fuente han sido GitKraken, Visual Studio Code y su propia terminal.


# Integración Continua

La integración continua tiene el objetivo principal de comprobar el funcionamiento de nuestra aplicación desarrollada haciendo uso de distintas herramientas para la validación. Las herramientas usadas son las siguientes:

* **Travis:** herramienta de integración continua para comprobar el funcionamiento de la aplicación. Comprueba que los tests realizados en la aplicación funcionan correctamente.

* **Codacy:** herramienta que revisa la cobertura del código y nos da información sobre la calidad del código.

* **Github Actions:** creación de un archivo django.yml dentro del directorio .django/workflows ubicado en el proyecto en el que se coloca una seria de instrucciones para hacer un build, es decir, comprueba que como en Travis que todos los tests realizados en el proyecto funcionan correctamente.

A continuación explicaremos con más detalle cada una de las herramientas y su utilidad en el proyecto.

## Travis

Para la implementación y sincronización con Travis, hay que tener creado y subidos a GitHub unos archivos. Estos archivos indican a Travis los pasos a seguir para comprobar el funcionamiento de nuestros sistema. Los diferentes pasos a seguir se ubican dentro del fichero .travis.yml. Este archivo está ubicado: [.travis.yml](https://github.com/AlvarofbUS/decide-single-picacho/blob/master/.travis.yml)

En él, se definen varios parámetros como **language** que define el tipo de lenguaje que va a usar el proyecto como su versión, que se muestra en el parámetro **python**. También se muestra el tipo de entorno, en el parámetro **env**, que en nuestro caso es Django. Podemos ver también la base de datos que estamos usando, en nuestro caso postgres, además de ciertos parámetros como su versión o el puerto. Para terminar todo el tema de configuración antes de realizar el tema de la instalación instalaremos las dependencias definidas en el archivo requirements.txt y la de codacy.

Para Codacy será necesario agregar un parámetro definido como **CODACY_PROJECT_TOKEN** en las variables de entorno de Travis y también la añadiremos dentro de los secrets de nuestro repositorio de GitHub. Esto hará que a la hora de ejecutar los comandos sea posible hacerlo. Antes de que se lancen los tests, primero debemos de configurar el archivos travis_local_settings.py, crear usuario y la base de datos. Después de esto, se ejecuta un comando para ver si la aplicación pasa los tests creados en el proyecto. 

Todo esto que hemos hecho anteriormente, podemos ver si ha ido todo correctamente o no dentro de la siguiente página [Travis](https://app.travis-ci.com/github/AlvarofbUS/decide-single-picacho) donde la ejecución en Travis mostrará un **Passed** o **Failed** dependiendo de si todo lo ejecutado anteriormente ha funcionado o ha habido algún error y, en este último caso, muestra en que parte de las acciones definidas ha fallado.

## Codacy

El fin de usar esta herramienta es tener en todo momento el control del código fuente. Esta aplicación nos va varios datos útiles, como que code smells posee nuestro código, que corrigiéndolos, tendremos un código mucho más limpio, como la cobertura de nuestros tests, que nos dará una información muy útil para saber que ficheros (modelos, views, etc) debemos de seguir creando tests para poder mejorar nuestra cobertura de nuestro proyecto. Además, podemos ver problemas, complejidad, duplicidad, etc.

Codacy se ejecuta cuando se realiza la construcción de Travis, llegando el reporte de cobertura de pruebas a Codacy cuando finaliza el build de Travis. Además, también se activa cuando realizamos un pull-request o merge en cualquier rama del repositorio del código.


## GitHub Actions

Para acceder a GitHub Actions accedemos desde la pestaña de Actions de nuestro repositorio. En esta pestaña podemos ver si nuestro build o deploy configurados en el archivo [django.yml](https://github.com/AlvarofbUS/decide-single-picacho/blob/master/.github/workflows/django.yml) se han ejecutado correctamente. En este archivo hemos definido un build y un deploy (sólo en el caso de que la rama sea master que realizaría un despliegue en caso de que el build haya sido correcto) y en este caso, lo que nos interesa es la parte de build. Este build hará la misma función que hace Travis explicado anteriormente, comprobar que los tests hechos en el proyecto funcionan correctamente.

En este fichero hemos definido varios pasos, como el con que acción se activaría, que podemos verlo en el parámetro **on** y que hemos colocado que se active en el caso de que hagamos un push en las ramas. Además, hemos definido que versión de ubuntu usa y que versiones de python usaremos. En nuestro caso, hemos definido la versión 3.5 y 3.8 de Python que se ejecutarán paralelamente. Tras esto, hemos definido un servicio postgres junto con su usuario, contraseña del usuario, nombre de la base de datos y un puerto. 

Seguido de esto, hemos definido una serie de pasos como instalar dependencias (línea 31 para psycopg2, línea 34-36), acceder a la carpeta decide para hacer las migraciones y tras esto, realizar un comando para la ejecución de test y poder ver su cobertura de código (línea 40). Tras esto, manda el reporte a Codacy dando por finalizado el build. Si todo ha sido correcto veremos un Success una ver terminado el proceso y, en caso contrario, veremos en que parte de los pasos de nuestros build ha fallado junto con un Failed. 



# Propuesta de cambio
En este apartado se va a explicar como realizar una propuesta de cambio, la cual podría ser la implementación de un algoritmo en postprocesado, la implementación que mejore la funcionalidad de decide, etc.. Para realizar una propuesta de cambio, primero vamos al repositorio "/decide-single-picacho" y obtenemos la URL, que utilizaremos para clonar con git clone en nuestro ordenador. Posteriormente se modificarán los archivos que dependen del dispositivo como el local_settings.py
Una vez realizado lo anterior nos creamos una rama utilizando git branch, la cual utilizaremos con git checkout. Después cuando se haya cambiado de rama podemos empezar a modificar los archivos del repositorio para hacer el cambio deseado.

A continuación, se comprueba que el cambio realizado funciona correctamente y no da ningún error, para lo cual usamos el comando git commit, en el cual se explicará brevemente dicho cambio, y luego se usará git push para subirlo a la rama de nuestro repositorio.
Cuando no haya ningún cambio más que hacer y pase todos los tests, es hora de usar el comando git merge para así unir nuestra rama con la rama principal de desarrollo "develop".

# Conclusión y trabajos futuros
## Conclusiones
En este proyecto se ha implementado nuevas funciones a una página web orientada a la realización de votaciones.

En primer lugar, se llevó a cabo el análisis e interpretación del software y del entorno ya existente, con el objetivo de averiguar qué nuevas funcionalidades se van a implementar en este. Una vez definidas las funcionalidades, se les comunicaron al profesor y se empezó con la implementación de estas en el software existente, para ello se dividieron y distribuyeron las diferentes tareas entre los miembros del equipo. 

Durante los trabajos de implementación de estas nuevas funcionalidades, uno de los miembros del equipo abandonó el proyecto. Esto supuso que se tuviera que hacer una nueva reorganización de las tareas a desempeñar y hubo que priorizar las funcionalidades, ya que debido a la reducción del equipo no se podían abarcar todas.

Asimismo, se han desarrollado reuniones para poner en común los avances de las diferentes ramas de trabajo y discutir las dependencias entre estas. Una vez terminadas las funcionales, se ha procedido a hacer el testeo correspondiente de cada funcionalidad.

A lo largo de todo el proyecto, se ha encontrado con una dificultad común; el uso de unas tecnologías y entorno no utilizado por los miembros del equipo con anterioridad, como son: Django y Docker. Además al ser un proyecto ya existente, fue necesario entender y aprender cómo modificarlo correctamente.
## Mejoras propuestas a futuro
 * Implementación de una interfaz donde se pueda acceder a todas las funcionalidades del proyecto sin escribir ninguna URL, lo que permitiría una navegación más fácil por decide, consiguiendo una mejor experiencia para el usuario.
 * Implementación de un bot de telegram en el cual se puedan hacer votaciones utilizando los servicios de decide, esto permitiría un más fácil acceso del publico a la aplicación web.
 * Añadir más tipo de votaciones como la paridad lo cual ayudaría a dar un servicio más completo.
 * Permitir la exportación de los resultados en diferentes formatos (.pdf, .doc, .xlsx, etc.).




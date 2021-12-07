# **Decide-single-picacho**
***
* Grupo 2
* Curso escolar: 2021/2022
* Asignatura: Evolución y gestión de la configuración
## Miembros del grupo:
***
* [Frías Balbuena, Álvaro](https://github.com/AlvarofbUS)
* [Chacón Romero, Luís](https://github.com/luicharom10)
* [Excoffier, Valentin](https://github.com/Balouze)
* [Romero Caro, Manuel Antonio](https://github.com/manromcar2)
***
## Enlaces de interés
* [Repositorio del código](https://github.com/AlvarofbUS/decide-single-picacho)
***
# Resumen ejecutivo
***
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





# Introducción

La dinámica de trabajo vino dada por una toma de decisiones en común y un reparto de las tareas que se iban originando conforme avanzaba el desarrollo de la aplicación. Además, se llevaron a cabo sesiones de puesta en común todas las semanas para fusionar los progresos y establecer los nuevos objetivos. Así, las integraciones se realizaron durante estas reuniones en el equipo del CEO.

# Documentación

Del mismo modo, la documentación y las decisiones que se debían tomar han sido consensuadas principalmente durante las sesiones de prácticas en clase y ocasionalmente en reuniones adicionales. En este caso, la documentación se ha redactado desde el equipo del CXO.

# Layouts

Una vez generados los diseños iniciales durante la fase de documentación, se hizo un reparto de los _layouts_ que debía trasladar a la aplicación cada uno tratando de que aquellos que contaran con elementos comunes fueran desarrollados por la misma persona para que fuese más sencillo el reutilizar los _fragments_. El reparto realizado, tomando como referencia las asignaciones numéricas de la documentación de [_screen mockups_](https://github.com/davidggondelludc/Trackify/wiki/2.-Screen-mockups), es la siguiente:

* CEO: 9, 10 y 11
* CXO: 5
* CDO: 4 y 8
* CTO: 7
* COO: 3 y 6

# Lógica

Como se comentaba anteriormente, para el desarrollo de la parte lógica se han ido repartiendo tareas concretas a completar, pero se pueden distinguir dos equipos atendiendo a las APIs involucradas: Spotify y Google Maps. Aunque, eventualmente también se ha intervenido en determinados desarrollos del otro equipo (por ejemplo, para crear el usuario en Firebase una vez se autentifica uno nuevo).

## Spotify

Encargado de la conectividad con la API de Spotify. Incluye, además del trabajo con playlists para recuperarlas, recuperar sus canciones y crearlas, el apartado de autentificación (que se realiza contra Spotify). Además, también ha estado a cargo de la intercepción de excepciones y comprobación de la conectividad a internet.

Conformado por: CDO y CXO.

## Mapas

Encargado de la conectividad con la API de Google Maps y con Firebase. Muestra las rutas en la localización del usuario, permite crear rutas compartiendo una playlist y ofrece al usuario la posibilidad de ver sus rutas y acceder a las personas que sigue.

Conformado por: CEO, CTO y COO.

# Vídeo y presentación

Se realizan en conjunto durante una reunión general.

# Conclusiones

En todo momento ha habido coordinación en el equipo y se han tomado las decisiones en conjunto. Más allá de intervenir en las tareas de desarrollo designadas, se han tratado de respetar los roles asignados inicialmente.

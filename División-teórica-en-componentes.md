En un principio, salvo mejoras posteriores, no se prevé hacer uso de _Services_ o _Content Providers_.
En cuanto a _Broadcast Receivers_, necesitaremos vigilar:

* Modo avión: Pérdida de conexiones GPS e Internet, puede haber problemas para ofrecer todas las funcionalidades de la aplicación.
* GPS: Cambio en la conexión GPS puede habilitar o deshabilitar ciertas funcionalidades de la aplicación.
* Conexión a Internet: Pérdida de conexión a Internet, puede haber problemas para ofrecer todas las funcionalidades de la aplicación.

***

2. Landing page (with some instructions) and Spotify Sign Up.

![2 2-Main-Landing](https://user-images.githubusercontent.com/79662531/156573860-a36806e0-b552-404d-827a-f1156a7bf2f7.png)

onCreate(): Comprueba la autentificación y redirige a la pantalla de _landing_ si se da el caso de estar iniciada la sesión.

***

6. Checking playlists on your current position (map tab).

![2 8-Main-Routes](https://user-images.githubusercontent.com/79662531/156574289-f675f3ec-6e61-457b-ae43-a2d4b5e3d5dc.png)

onCreate(): Es preciso comprobar que el GPS está activo y, de no ser así, solicitárselo al usuario.

onPause(), onStop() y onDestroy(): Liberaremos el recurso del GPS para que otras aplicaciones puedan hacer uso de él.

***

7. Sharing a playlist on a route.

![2 10-Main-AddRoute](https://user-images.githubusercontent.com/79662531/156574337-c1ef3acd-2a42-4bee-8677-a641eb507477.png)

Nota: No será preciso tener el GPS activo en esta pantalla.

onPause(), onStop() y onDestroy(): Liberaremos el recurso del GPS para que otras aplicaciones puedan hacer uso de él en caso de que esté activo.

***

9. User shared playlists and followed users (user tab).

![2 12-Main-Following](https://user-images.githubusercontent.com/79662531/156574536-e906a80b-d3eb-46f9-909b-4ee9b5acbdf8.png)

Nota: Este es el componente que hace uso de la cámara.

***

En aquellas pantallas que requieran interacción con APIs externas será preciso vigilar los hilos paralelos que se encargan de la conexión por si fuera necesario cerrarlos en el caso de acceder al estado onDestroy().

***





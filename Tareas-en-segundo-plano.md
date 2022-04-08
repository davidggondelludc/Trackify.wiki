2. Landing page (with some instructions) and Spotify Sign Up.

Corrutina -> Petición para la autentificación.

![2 2-Main-Landing](https://user-images.githubusercontent.com/79662531/156573860-a36806e0-b552-404d-827a-f1156a7bf2f7.png) 
![2 3-Main-Spotify terms](https://user-images.githubusercontent.com/79662531/156573938-4df31bb8-a66e-4c67-a848-b572380839e6.png)

***

3. Landing on playlists tab.

Corrutina -> Petición para recuperar las playlists.

![2 4-Main-Playlists](https://user-images.githubusercontent.com/79662531/156574006-ddd6d6e0-8946-4898-acca-a50720b63589.png)

***

4. Check content of a private playlist and a public playlist. & 8. Check content of a proposed playlist.

Corrutina -> Recuperar contenido de una playlist

![2 5-Main-Songs private playlist](https://user-images.githubusercontent.com/79662531/156574085-bbbd4657-faa9-463a-8fc4-f2228b50cf01.png) ![2 6-Main-Songs public playlist](https://user-images.githubusercontent.com/79662531/156574109-68e336e0-1593-413c-b890-456c86e1d04b.png)

![2 9-Main-Playlist friend](https://user-images.githubusercontent.com/79662531/156574446-e8a31d6e-cf24-4d7c-9474-eadee01002f6.png)

***

5. From step 3 we can move to create a playlist.

Corrutina -> Búsqueda de canciones

Corrutina -> Creación de la playlist contra la API de Spotify

![2 7-Main-Create Playlists](https://user-images.githubusercontent.com/79662531/156574239-10cc2e04-4f2e-44b1-bc09-f3ebd2d120ac.png)

***

6. Checking playlists on your current position (map tab).

Corrutina -> Petición contra la BBDD para recuperar las playlists en tu posición.

![2 8-Main-Routes](https://user-images.githubusercontent.com/79662531/156574289-f675f3ec-6e61-457b-ae43-a2d4b5e3d5dc.png)

***

7. Sharing a playlist on a route.

Corrutina -> Guardar la ruta junto con la playlist compartida.

![2 10-Main-AddRoute](https://user-images.githubusercontent.com/79662531/156574337-c1ef3acd-2a42-4bee-8677-a641eb507477.png)

***

9. User shared playlists and followed users (user tab).

Corrutina -> Recuperar las rutas compartidas.

Corrutina -> Recuperar los usuarios seguidos.

![2 11-Main-User](https://user-images.githubusercontent.com/79662531/156574526-ee573202-dea5-4ab8-a7d2-4f1df1112a51.png) 
![2 12-Main-Following](https://user-images.githubusercontent.com/79662531/156574536-e906a80b-d3eb-46f9-909b-4ee9b5acbdf8.png)

***

10. Checking playlists from a followed user.

Corrutina -> Recuperar las playlists compartidas por un usuario.

![2 14-Main-Follower](https://user-images.githubusercontent.com/79662531/156574613-340d99c3-d9f9-4070-8dc2-a0f4809f4dfb.png)

***

* Todas aquellas pantallas con un mapa necesitan una corrutina para cargarlo.

***
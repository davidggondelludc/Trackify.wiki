Seleccionamos Firebase para guardar información sobre el usuario y las rutas. Se trata de una base de datos NoSQL con el siguiente esquema:

```
user: id (String) {
    followers: (Long)
    following: [user (document reference)]
    routes: [route (document reference)]
}

route: id (String) {
    coordinates: [{latitud (Long), longitud (Long)}]
    creator: user -> id (String)
    firstLat: (Long)
    firstLong: (Long)
    name: (String)
    playlistId: (String)
}
```

* Usuario

Del usuario guardamos el id proporcionado por Spotify, el número de seguidores (_followers_), una referencia a los usuarios que sigue (_following_) y una referencia a las rutas que ha creado (_routes_).

* Ruta

De las rutas guardamos un id autogenerado, las coordenadas de la ruta con pares latitud y longitud (_coordinates_), el id del usuario que ha creado la ruta (_creator_), la latitud (_firstLat_) y la longitud (_firstLong_) de la primera coordenada para hacer más sencillo el proceso de filtrado, el nombre de la ruta (_name_) y el id de Spotify de la playlist asociada a la ruta (_playlistId_).
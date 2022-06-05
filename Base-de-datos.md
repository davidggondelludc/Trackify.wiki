Seleccionamos Firebase para guardar información sobre el usuario y las rutas. Se trata de una base de datos NoSQL con el siguiente esquema:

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
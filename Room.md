# Room
Para el manejo de datos se utilizó la biblioteca de persistencia [Room](https://developer.android.com/topic/libraries/architecture/room.html), la cual brinda una capa de abstracción de SQLite que permite acceder a la base de datos sin problemas y, al mismo tiempo, aprovechar toda la potencia de SQLite.

El esquema de base de datos que se utilizó fue el siguiente:

![image](https://user-images.githubusercontent.com/40800776/79078969-b5e64e80-7cd1-11ea-949c-82548c274b2c.png)

En la tabla tracks se almacena la información correspondiente a cada uno de los tracks, como llave primaría se encuentra el **id** y, el campo **track_id** es marcado como _unique_.

En la tabla artist se almacenan los diferentes artistas con los datos proporcionados por el API, como llave primaría se encuentra el **id** y, el campo **artist_id** es marcado como _unique_.

En la tabla ArtistTrack se almacena la relación que se tiene entre el Track y el Artist. 

## DAO  

Mediante los objetos DAO se realizan diferentes operaciones que permiten obtener información de la base de datos Room, a continuación se enuncian los DAO creados y las operaciones que se realizan con cada uno de ellos.
**TrackDao:**  
Mediante este DAO se realizan las siguientes operaciones:
- Obtener los track limitada a una cantidad dependiendo el número de página.
- Insertar un nuevo track
- Insertar una lista de Tracks
- Eliminar todos los Tracks

**ArtistDao**  
Mediante este DAO se realizan las siguientes operaciones:
- Obtener todos los artist
- Obtener un artist por el id
- Insertar un nuevo artist
- Insertar una lista de artist
- Eliminar todos los artists

**ArtistTrackDao**  
Mediante este DAO se realizan las siguientes operaciones:
- Obtener un artist por el mbid de un track
- Obtener la cantidad de canciones asociadas a un artist mediante el mbid
- Insertar un nuevo ArtistTrack
- Insertar una lista de ArtistTrack
- Eliminar todos los ArtistTrack

_Para las operaciones de insercción ser realiza el marcado con la estrategía de `OnConflictStrategy.REPLACE` para que en caso de que se presente un problema se reemplacen dichos datos por los nuevos._
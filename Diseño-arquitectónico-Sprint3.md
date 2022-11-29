# Diseño arquitectónico

## Aplicación 
- Nombre de la aplicación: **_Vinilos_**
- Versión: **v.1.0.0**
- Versión Android mínima soportada: Lollipop

### Descripción

El auge de las plataformas digitales de música como Spotify, va en incremento un grupo de personas que disfrutan de escuchar música que se encuentran en formatos tradicionales como los discos en vinilo. Esta es la razón de ser de Vinilos-mobile, una aplicación móvil que proporciona al aficionado la posibilidad de compartir sus álbumes, artistas y canciones favoritas. Se puede hacer uso de la app a través de dos tipos de perfiles de usuarios: visitantes y coleccionistas.

En la información del coleccionista se incluye su nombre, información de contacto y sus artistas favoritos. Por otro lado los visitantes pueden revisar toda la información anterior, la facultad de agregar álbumes es inherente a las acciones de los coleccionistas.

### Funcionalidades Core

A continuación se presenta el listado inicial con las funcionalidades presentadas por el sistema, este listado pretende plantear una base inicial de los escenarios que serán probados y analizados:

| ID |    Nombre   | Descripción | 
|:--------------:|:--------------------:|:--------------------:|
| HU01         | Consultar catálogo de álbumes | Muestra el catálogo de álbumes para ver aquellos que están disponibles | 
| HU02         | Consultar información detallada de un álbum   |  Muestra la información detallada de un álbum, como lo es su nombre, cover, fecha de publicación, descripción, género y record label |
| HU03         | Consultar el listado de artistas | Muestra el listado actual de artistas disponibles en la aplicación |
| HU04         | Consultar la información detallada de un artista | Como usuario visitante quiero ver el detalle de un artista para ampliar la información sobre él.|
| HU05         | Consultar listado de coleccionistas | Como usuario visitante quiero consultar el listado de coleccionistas para seleccionar el que mas me interese.|
| HU06         | Consultar información detallada de un coleccionista | Como usuario visitante quiero ver el detalle de un coleccionista para conocer sus gustos musicales|
| HU07         | Crear un álbum | Como coleccionista quiero agregar un álbum al listado. |
| HU08         | Asociar tracks con un álbum | Como coleccionista quiero agregar tracks a un álbum para actualizar el catalogo. |

### Diagrama de componentes

![Diagramas Vinilos Mobile-Componentes drawio](https://user-images.githubusercontent.com/98927955/202871537-f5af55fa-e1bd-4ad8-a9a5-4e21efdfaf82.png)

### Diagrama de clases

TODO: Actualizar

```mermaid
classDiagram

class Album {
  -albumId: Int
  -name: String
  -cover: String
  -releaseDate: String
  -description: String
  -genre: String
  -recordLabel: RECORD_LABEL 
}

class AlbumDetail

class Track {
  -id: Int
  -name: String
  -duration: String
}

class Performer {
  <<Abstract>>
  -id: Int
  -name: String
  -image: String
  -description: String
}

class PerformerDetail 
<<Abstract>> PerformerDetail 

class Comment {
  -id: Int
  -description: String
  -rating: String
}

class Band {
  -creationDate: String
}

class BandDetail {
  -creationDate: String
}

class Musician {
  -birthDate: String
}

class MusicianDetail {
  -birthDate: String
}

class Collector {
  -collectorId: Int
  -name: String
  -telephone: String
  -email: String
}

class CollectorDetail

class CollectorAlbum {
  -id: Int
  -price: Float
  -status: String
}

AlbumDetail --|> Album
AlbumDetail --> "1..*" Track
AlbumDetail --> "0..*" Comment

Performer --> "0..*" Album
PerformerDetail --|> Performer
Band --|> Performer
Musician --|> Performer
BandDetail --|> PerformerDetail
MusicianDetail --|> PerformerDetail

CollectorDetail --|> Collector
CollectorDetail --> "0..*" CollectorAlbum
CollectorDetail --> "0..*" Comment
CollectorDetail --> "0..*" Performer : favoritePerformers
CollectorAlbum --> "1" Album           
            
```

### Diagrama de paquetes

![Diagramas Vinilos Mobile-Paquetes drawio](https://user-images.githubusercontent.com/98927955/202871548-1a86135c-cf12-4982-933d-3ebbeeb8df1e.png)

### Modelo de GUI

TODO: Actualizar

![Diagramas Vinilos Mobile Sprint2-Modelo GUI drawio](https://user-images.githubusercontent.com/98656582/202852839-04dd643b-aa9c-481c-959e-e7ba92c79146.png)

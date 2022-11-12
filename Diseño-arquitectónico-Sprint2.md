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


### Diagrama de componentes

![image](https://user-images.githubusercontent.com/98656582/201493496-341236eb-1a5e-4d18-85d0-e05368d04339.png)

### Diagrama de clases

```mermaid
classDiagram

    
    ArtistsDetail  --|>  Artists
    ArtistsDetail  --> "1..*" Album
    CollectorArtist --> "1" Artists
    CollectorDetail -- "*" CollectorArtist
    CollectorDetail --|> Collector
    CollectorDetail -- "*" CollectorAlbum
    CollectorAlbum --> "1" Album
    AlbumDetail --|> Album
    AlbumDetail --> "1..*" Track
    
    class Album{
      -name: String
      -cover: String
      -description: String
      -releaseDate: Date
      -genre: GENRE
      - recordLabel: RECORD_LABEL
      }
    
    class AlbumDetail {

    }

    class Track{
        -name: String
        -duration: String
    }

    class Collector{
        -name: String
        -telephone: Number
        -email: String
    }

    class CollectorDetail {

    }

    class CollectorArtist{

    }

    class Artists{
       -name: String
       -image: String
       -description: String 
    }

    class ArtistsDetail{

    }
            
            
```

### Diagrama de paquetes

![image](https://user-images.githubusercontent.com/98656582/201493506-9de36ed2-d894-4579-b8fc-bc4e86198838.png)

### Modelo de GUI
![image](https://user-images.githubusercontent.com/98656582/201494125-14bfd604-35f9-401b-a595-aa6a0262d99d.png)


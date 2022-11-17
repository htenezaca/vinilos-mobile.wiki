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

![imagen](https://user-images.githubusercontent.com/98656893/198929232-7f74955b-db86-4478-ad58-1932b47fcfdd.png)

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

![imagen](https://user-images.githubusercontent.com/98656893/198930117-642bff5d-270e-48aa-8e8d-f0b5e246784a.png)

### Modelo de GUI

![Diagramas Vinilos Mobile Sprint2-Modelo GUI drawio](https://user-images.githubusercontent.com/98656582/202557133-185fd7e1-a760-45f4-97ca-ee023620b16e.png)



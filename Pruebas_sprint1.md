## Aplicación bajo pruebas
### Nombre de la aplicación

### _Vinilos_

### Versión

v.1.0.0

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

![ModeloGUI_Sprint1 drawio](https://user-images.githubusercontent.com/98656582/198753622-bc527966-c8c3-44b5-92b3-6b944217ed98.png)


## Contexto de la estrategia de pruebas

### Objetivos

Los objetivos principales del período de pruebas es probar la parte funcional de la aplicación teniendo en cuenta los flujos de navegabilidad y  que las funcionalidades de las HU descritas tengan un correcto funcionamiento, haciendo énfasis a la detección de defectos. Lo antes dicho se puede especificar en los siguientes objetivos:

1. Ejecutar los flujos principales de la aplicación detallados en el listado de funcionalidades para el Sprint 1.
2. Detectar defectos en las funcionalidades de la aplicación Vinilos a construir en este sprint.
3. Encontrar y solucionar errores previo a la entrega, por medio de la implementación de pruebas.
4. Generar la primera versión del inventario de pruebas por medio de pruebas manuales exploratorias.

### Duración de la estrategia de pruebas

La iteración de pruebas se desarrollará en 2 semanas correspondientes al Sprint 1, empezando en la semana del 24 de Octubre del 2022 al 04 de Noviembre del 2022.

### Presupuesto de pruebas
Para la realización de las pruebas se cuenta con cuatro ingenieros de pruebas entre junior y semi senior en esta área, lo cual equivale alrededor de 1 año de experiencia de cada ingeniero, se contará con la disponibilidad de 8 horas/persona por semana (esta cantidad de horas no tiene en cuenta el tiempo de desarrollo de las funcionalidades).

#### Recursos humanos

##### Listado de personal

| Personal |    Disponibilidad (horas)   | Experiencia |
|:--------------:|:--------------------:|:------------:|
| Automatizador 1 |   8   | Semi senior |
| Automatizador 2 |   8   | Semi senior |
| Automatizador 3 |   8   | Junior |
| Automatizador 4 |   8   | Junior |


#### Recursos computacionales

El listado de dispositivos con los que se cuentan para la realización de las pruebas se lista a continuación:

##### Hardware

| Nombre |    Disponibilidad (horas)   | SO | RAM (GB)|
|:--------------:|:--------------------:|:---------:|:---------:|
| Máquina 1  |   8    | Win | 16 |
| Máquina 2  |   8    | Linux | 32 |
| Máquina 3  |   8    | Win | 16 |
| Máquina 4  |   8    | Linux | 16 |

Además, se usarán dispositivos Android para probar la aplicación móvil

| Nombre |    Disponibilidad (horas)   | Android version | Android API |
|:--------------:|:--------------------:|:---------:|:---------:|
| Emulador 1  |  8    | 11 | 30 |
| Emulador 2  |  8    | 11 | 30 |
| Emulador 3  |  8    | 11 | 30 |
| Emulador 4  |  8    | 11 | 30 |


En principio se cuenta con la máquina dedicada de cada automatizador, como cada uno esta disponible <--> horas se tiene este tiempo también disponible por máquina. 

Por otro lado se lista los software y servicios disponibles para probar la plataforma.

| Nombre |    Precio   | Tipo | Link |
|:--------------:|:--------------------:|:--------------------:|:--------------------:|
| Espresso |    $0   | E2E Testing | https://developer.android.com/training/testing/espresso |

#### Recursos Económicos para la contratación de servicios/personal**

Para esta estrategia de pruebas no se cuenta con recursos económicos dedicados para tercerizar tareas ya que se cuenta con testers in-house.

### T.N.T (Técnica, Niveles y Tipos) de pruebas

En la siguiente tabla se presenta las técnicas, niveles y tipos de pruebas que serán utilizados para cumplir con los objetivos propuestos:

| Nivel |  Tipo | Técnica | Objetivo |
|:--------------:|:--------------------:|:--------------------:|:--------------------:|
| Sistema    |   E2E, Funcionales    | Automatizadas | 1, 2, 3 |
| Aceptación |   Funcionales, caja negra, positivas y negativas    | Manuales | 4 |

* **Objetivo 1** _Ejecutar los flujos principales de la aplicación detallados en el listado de funcionalidades para el Sprint 1._
Para ejecutar los principales flujos de la aplicación se utiliza pruebas manuales y E2E automatizadas. De esta forma, se puede probar mediante dos opciones que los flujos de la aplicación estén funcionando de acuerdo a lo requerido.


* **Objetivo 2** _Detectar defectos en las funcionalidades de la aplicación Vinilos a construir en este sprint._
Para detectar defectos el primer paso es ejecutar pruebas manuales exploratorias negativas, con el fin de encontrar posibles defectos usando datos inválidos o secuencias de pasos que tengan una complejidad alta. Luego de lo anterior, se automatizan pruebas E2E para poner a prueba los flujos de las funcionalidades, para comprobar si en efecto la aplicación falla o si tiene algún medio con el que proporciona feedback o recuperación al usuario. Por ultimo, se realizan con el uso de datos aleatorios, de esta manera ponemos a prueba a la app ante diferentes entradas que pueden causar fallas en la aplicación.


* **Objetivo 3** _Encontrar y solucionar errores previo a la entrega por medio de la implementación de pruebas._
De ser el caso en el cuál se encuentre defectos con las pruebas realizadas se reportarán los incidentes a los desarrolladores para que solucionen los errores previo a la entrega de manera que el funcionamiento de lo entregado sea validando y verificando, bajo los requerimientos.

* **Objetivo 4** _Generar la primera versión del inventario de pruebas por medio de pruebas manuales exploratorias._ 
Una vez desarrollado el set de pruebas se puede documentar un banco de pruebas que se pueden tomar en cuenta para mantener la calidad y que la experiencia de usuario sea la mejor.


### Distribución de esfuerzo

Se planea utilizar como patrón la pirámide de automatización contemplando para esta estrategia la realización de pruebas manuales y pruebas de extremo a extremo.

Las siguientes tablas presentan la distribución de tareas que desarrollará cada automatizador durante cada semana, especificando las horas invertidas:

##### Semana 1
| Tarea |  Ingeniero 1 | Ingeniero 2 | Ingeniero 3 | Ingeniero 4|
|:--------------:|:--------------------:|:--------------------:|:--------------------:|:--------------------:|
| Planeación                                  | 2 | 2 | 2 | 2 |
| Elaboración de estrategia de pruebas        | 2 | 2 | 2 | 2 |
| Configuración del ambiente de desarrollo    | 1 | 1 | 1 | 1 |
| Inicio desarrollo de funcionalidades        | 3 | 3 | 3 | 3 |

##### Semana 2
| Tarea |  Ingeniero 1 | Ingeniero 2 | Ingeniero 3 | Ingeniero 4|
|:--------------:|:--------------------:|:--------------------:|:--------------------:|:--------------------:|
| Finalización desarrollo de funcionalidades | 3 | 3 | 3 | 3 |
| Elaboración de pruebas usando Espresso     | 3 | 3 | 3 | 3 |
| Análisis y documentación de resultados     | 1 | 1 | 1 | 1 |
| Cierre de Sprint y retrospectiva           | 1 | 1 | 1 | 1 |


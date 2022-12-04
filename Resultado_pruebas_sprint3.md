# Resultado de Estrategia

Los siguientes son las pruebas que realizamos, siguiendo [la estrategia](Pruebas-sprint3)

## Rendimiento (Micro-optimizaciones, evitar ARN, uso de memoria)

Para ver un resumen de los esfuerzos para cumplir el objetivo 5 de la estrategia de pruebas:

> Mantener un alto nivel de desempeño de la aplicación

Puede leer [**el reporte de Micro-optimizaciones**](Micro-sprint3)

## T.N.T (Técnica, Niveles y Tipos) de pruebas

En la siguiente tabla se presenta las técnicas, niveles y tipos de pruebas que fueron utilizados para cumplir con los objetivos propuestos:

| Nivel       |  Tipo                                           | Técnica                         | Estilo             | Objetivo |
|:-----------:|:-----------------------------------------------:|:-------------------------------:|:------------------:|:--------:|
| Sistema     | E2E, Funcionales                                | Automatizadas                   | Continuas          | 1, 2, 3  |
| Unidad      | Caja blanca                                     | Manuales (Micro-optimizaciones) | Continuas          | 5        |
| Aceptación  | Funcionales, caja negra, positivas y negativas  | Manuales                        | Final de iteración | 4        |
| Sistema     | No funcionales (Overdrawing)                    | Manuales (dispositivos físicos) | Final de iteración | 4, 5     |
| Sistema     | No funcionales (Perfilamiento)                  | Manuales (Android Studio)       | Final de iteración | 5        |
| Sistema     | Reconocimiento, exploratorias (positivas)       | Automatizadas                   | Final de iteración | 2, 3     |
| Sistema     | Accesibilidad (Funcionales y no funcionales)    | Automatizadas                   | Final de iteración | 2, 3     |

# Inventario

## Pruebas E2E funcionales realizadas a nivel de sistema de manera automatizada

| Nivel       |  Tipo                                           | Técnica                         | Estilo             | Objetivo |
|:-----------:|:-----------------------------------------------:|:-------------------------------:|:------------------:|:--------:|
| Sistema     | E2E, Funcionales                                | Automatizadas                   | Continuas          | 1, 2, 3  |

* Esquema y resultados de las pruebas **E2E** realizadas con **Espresso**

1. **WelcomeTest:**
   * showMenu: validar visibilidad de logo y botones de selección para Invitado y Coleccionista
   * showCollects: validar visibilidad de lista desplegable de Coleccionistas y el botón de ingresar

      ![image](https://user-images.githubusercontent.com/98656582/202600511-06a568ba-3222-4345-a44a-ad158dad573d.png)

2. **AlbumTest: funcionalidad de album** [ * _HU01 Consultar catálogo de álbumes_, * _HU02 Consultar información detallada de un álbum_ ]
   * listAlbums: ingresar como invitado y confirmar la visibilidad de la vista catálogo a través del chequeo de descendientes de tipo album_list    
   * detailAlbum: ingresar como invitado, seleccionar un album del listado, y confirmar la visibilidad de la descripción, año y genero del album seleccionado.
   * addTrack: ingresar como invitado, seleccionar un album del listado, ver su detalle, presionar el botón de agregar canción, generar datos aleatorios para el nombre y duración de la canción, y confirmar la visibilidad de la nueva canción en la lista de canciones del álbum.
   * addAlbum: ingresar como invitado, presionar el botón de agregar álbum, generar datos aleatorios para todos los campos del formulario, y confirmar la visibilidad del nuevo álbum en el listado de álbumes.

      
        ![image](https://user-images.githubusercontent.com/9699804/205494055-a3e1cd9b-de07-4a78-a21d-c950da62c5eb.png)


**TODO: Incluir los test de crear un Álbum y de asociar un track al album**

3. **PerformerTest: funcionaliad de artistas** [ * _HU03 Consultar el listado de artistas_, * _HU04 Consultar la información detallada de un artista_ ]
   * listPerformers: ingresar como invitado y confirmar la visibilidad de la lista de artistas a través del chequeo de la existencia de nombres de artista
   * performerDetailBand: ingresar como invitado, navegar hasta el detalle de un artista tipo banda y confirmar la visibilidad y el contenido del nombre, descripción e imágen del artista tipo banda seleccionado
   * performerDetailMusician: ingresar como invitado, navegar hasta el detalle de un artista tipo músico y confirmar la visibilidad y el contenido del nombre, descripción e imágen del artista tipo músico seleccionado
   * performerDetailNavigationToAlbum: ingresar como invitado, navegar hasta el detalle de un artista, seleccionar un album, y validar la navegación hacia un album desde el detalle de un artista

      ![image](https://user-images.githubusercontent.com/9699804/202876068-082b0062-2470-48ec-9385-45201319a078.png)

4. **CollectorTest:** [ * _HU05 Consultar listado de coleccionistas_, * _HU06 Consultar la información detallada de coleccionista_ ]
   1. listCollectors: ingresar como invitado y confirmar la visibilidad de la lista de coleccionistas a través del chequeo de la existencia de nombres de coleccionista
   2. collectorDetail: ingresar como invitado, seleccionar un coleccionista del listado, y confirmar la visibilidad del nombre del coleccionista seleccionado

      ![image](https://user-images.githubusercontent.com/98656582/202600591-11c2dce1-cd8c-409b-84d3-2e67ecca386a.png)

## Pruebas de caja blanca a nivel de unidad realizadas de manera manual para aplicar Micro-optimizaciones

| Nivel       |  Tipo                                           | Técnica                         | Estilo             | Objetivo |
|:-----------:|:-----------------------------------------------:|:-------------------------------:|:------------------:|:--------:|
| Unidad      | Caja blanca                                     | Manuales (Micro-optimizaciones) | Continuas          | 5        |

* Esquema y resultados de las pruebas

La documentación de estas pruebas se encuentra en una página dedicada [Micro-optimizaciones](Micro-sprint2)

## Pruebas de aceptación de tipo funcional realizadas de manera manual

| Nivel       |  Tipo                                           | Técnica                         | Estilo             | Objetivo |
|:-----------:|:-----------------------------------------------:|:-------------------------------:|:------------------:|:--------:|
| Aceptación  | Funcionales, caja negra, positivas y negativas  | Manuales                        | Final de iteración | 4        |

* Esquema y resultados de las pruebas

| Identificador de la prueba | Fecha | Autor/Tester | Funcionalidad | Requerimiento<br>(Func., No func.) | Tipo de escenario<br>(Positivo, Negativo, Mix) | Nombre del escenario | Enlace a video de la prueba | Errores encontrados<br> (Id de las incidencias) |
|:-----:|:-------:|:-------:|:-----:|:-------:|:-------:|:------:|:-------:|:-----:|
| T01  | 06/11/2022 | Hector Tenezaca | HU01 Consultar catálogo de álbumes como invitado | Funcional | Positivo | Listar álbumes | [link](https://www.loom.com/share/813b62d03bc449018a26f94d96432165) | N/A |
| T02  | 06/11/2022 | Hector Tenezaca | HU03 Consultar el listado de artistas como invitado | Funcional | Positivo | Listar artistas|[link](https://www.loom.com/share/cc7a79ab32ae4c0f92db888b0ae07289) | Tarda más de lo normal en pintarse los elementos |
| T03 | 06/11/2022 | Hector Tenezaca | Navegar mediante la Botton navbar hacia Listados de álbumes, coleccionistas y artistas | Funcional | Positivo | Navegar entre catálogos | [link](https://www.loom.com/share/a527ede3356f4bc495fe8d47f5e57ce9) | N/A |
| T04 | 06/11/2022 | Hector Tenezaca | HU02 Consultar información detallada de un álbum | Funcional | Positivo | Visualizar detalle de álbum | [link](https://www.loom.com/share/0d5eec510be5477086693144b9fe3db0) | N/A  |
| T05 | 18/11/2022 | Javier López | HU04 Consultar la información detallada de un artista | Funcional | Positivo | Visualizar detalle de artista | [link](https://www.loom.com/share/9216c4a1037142e5ac1f6db59acbd55a) |  |
| T06 | 18/11/2022 | Alejandro Santamaría | HU05 Consultar listado de coleccionistas | Funcional  | Positivo | Listar coleccionistas | [link](https://www.loom.com/share/8a8d041c53fb40e8be931b409c2b6b98) | N/A |
| T07 | 18/11/2022 | Ronald Lugo| HU06 Consultar la información detallada de un coleccionista | Funcional | Positivo | Visualizar detalle de coleccionista | [link](https://www.loom.com/share/b147b2f05c3f424f89731c21c5205edb) | N/A |
| T08 | 18/11/2022 | Javier López | Navegar entre las opciones de la portada | Funcional | Positivo | Portada | [link](https://www.loom.com/share/6ec4ff0cc17c454ebaa124db5b43a2db) | N/A |
| T08 | 23/11/2022 | Alejandro Santamaría | H07 Agregar un álbum al listado. | Funcional | Positivo | Crear un álbum | [link](https://user-images.githubusercontent.com/98656582/205471855-0716e4c1-b149-4480-a4bf-3c5a9a919ab8.mp4) | N/A |
| T10 | 27/11/2022 | Javier López | H08 Agregar tracks a un álbum para actualizar el catalogo.| Funcional | Positivo | Asociar un track a un album | [link](https://www.loom.com/share/d43d3c8ee57b4c709c4aef7658e39eca) | N/A |

## Pruebas de OverDrawing a nivel de Sistema de tipo no funcional realizadas de manera manual

| Nivel       |  Tipo                                           | Técnica                         | Estilo             | Objetivo |
|:-----------:|:-----------------------------------------------:|:-------------------------------:|:------------------:|:--------:|
| Sistema     | No funcionales (Overdrawing)                    | Manuales (dispositivos físicos) | Final de iteración | 4, 5     |

* Esquema y resultados de las pruebas

Dentro las pruebas de overdrawing en una primera instancia, encontramos que los botones del Bottom navbar se pintaban con color Pink dentro de la gama de colores que se presenta en la figura 1.

_Figura 1. Escala de colores para representar el overdrawn de los elementos visuales_
![image](https://user-images.githubusercontent.com/98656582/202594218-65136897-a9f1-472c-b356-f7746e9106e9.png)

La siguiente imagen es una muestra del estado anterior de la app y específicamente de la bottom navbar, en donde sus botones se pintaban de rosado luego de presionarlos para realizar la navegación la estrategia que usamos fue quitar el fondo de las imágenes para evitar el overdrawing.

### Resultados

| Funcionalidad                  | Link                                                                                                          |
|--------------------------------|---------------------------------------------------------------------------------------------------------------|
| **Portada**                    | [link](https://user-images.githubusercontent.com/98656582/202599439-08210a60-a585-42c4-982c-6e53bf35c12f.mp4) |
| **Lista de álbumes**           | [link](https://user-images.githubusercontent.com/98656582/202599460-fb367893-aac1-4e9c-9e78-273f01ef0b34.mp4) |
| **Detalle de álbumes**         | [link](https://user-images.githubusercontent.com/98656582/202599483-9fb11292-9c53-4178-956f-24b4f344e2a9.mp4) |
| **Lista de coleccionistas**    | [link](https://user-images.githubusercontent.com/98656582/202599501-a3f2c103-5e4c-4f94-8d5c-ccf4af5f091e.mp4) |
| **Detalle de coleccionista**   | [link](https://user-images.githubusercontent.com/98656582/202599516-2544428f-c5ab-4c34-b334-d51f244f4510.mp4) |
| **Lista de artistas**          | [link](https://user-images.githubusercontent.com/98656582/202599536-32fe4954-e5ed-47e2-a76c-becf2337cde1.mp4) |
| **Detalle de artistas**        | [link](https://user-images.githubusercontent.com/98656582/202881079-4390f241-b705-4e78-98cf-992be3cd82c3.mp4) |
| **Navegación entre catálogos** | [link](https://user-images.githubusercontent.com/98656582/202599546-5f292f90-5c41-43e8-a6af-c09258a7fd35.mp4) |
| **Creación de Álbum** | [link](https://user-images.githubusercontent.com/98656582/205471941-0bea05cf-a564-4b59-b82e-247e62f3673e.mp4) |
| **Asociar un track a álbum**| [link](https://user-images.githubusercontent.com/98656582/205471948-19859eec-9ec4-43ac-b144-6592c8479a87.mp4) |

## Pruebas de Perfilamiento a nivel de Sistema de tipo no funcional realizadas de manera manual

| Nivel       |  Tipo                                           | Técnica                         | Estilo             | Objetivo |
|:-----------:|:-----------------------------------------------:|:-------------------------------:|:------------------:|:--------:|
| Sistema     | No funcionales (Perfilamiento)                  | Manuales (Android Studio)       | Final de iteración | 5        |

* Esquema y resultados de las pruebas

El perfilamiento se documenta en la [página de perfilamiento](Perfilamiento---Sprint-3)

## Pruebas de Reconocimiento a nivel de Sistema de tipo positivo realizadas de manera automatizada con Monkeys y Firebase

| Nivel       |  Tipo                                           | Técnica                         | Estilo             | Objetivo |
|:-----------:|:-----------------------------------------------:|:-------------------------------:|:------------------:|:--------:|
| Sistema     | Reconocimiento, exploratorias (positivas)       | Automatizadas                   | Final de iteración | 2, 3     |

* Esquema y resultados de las pruebas

El resultado de las pruebas de reconocimiento se documenta en la [página de pruebas de reconocimiento](Pruebas-de-reconocimiento)

## Pruebas de Accesibilidad a nivel de Sistema de tipo funcional y no funcional de manera automatizada

| Nivel       |  Tipo                                           | Técnica                         | Estilo             | Objetivo |
|:-----------:|:-----------------------------------------------:|:-------------------------------:|:------------------:|:--------:|
| Sistema     | Accesibilidad (Funcionales y no funcionales)    | Automatizadas                   | Final de iteración | 2, 3     |

El resultado de las pruebas de accesibilidad se documenta en la [página de pruebas de accesibilidad](Accesibilidad)


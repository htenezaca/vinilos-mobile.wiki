# Resultado de Estrategia

# Inventario

Los siguientes son las pruebas que realizamos, siguiendo [la estrategia](Pruebas_sprint2)

## Manuales Exploratorias

Los escenarios de pruebas:


| Identificador de la prueba | Fecha | Autor/Tester | Funcionalidad | Requerimiento<br>(Func., No func.) | Tipo de escenario<br>(Positivo, Negativo, Mix) | Nombre del escenario | Enlace a video de la prueba | Errores encontrados<br> (Id de las incidencias) |
|:-----:|:-------:|:-------:|:-----:|:-------:|:-------:|:------:|:-------:|:-----:|
| T01  | 06/11/2022 | Hector Tenezaca | HU01 Consultar catálogo de álbumes como invitado | Funcional | Positivo | Listar albumes | [link](https://www.loom.com/share/55f982956898495e92c68eec84b361a7) |  |
| T02  | 06/11/2022 | Hector Tenezaca | HU03 Consultar el listado de artistas como invitado | Funcional | Positivo | Listar artistas | [link](https://www.loom.com/share/0bd719f26ef348acae9fc3a8a8ab767a) | La interfaz no se parece completamente al modelo GUI presentado |
| T03 | 06/11/2022 | Hector Tenezaca | Navegar mediante la Botton navbar hacia Listados de álbumes y artistas | Funcional | Positivo | Navegar entre catálogos | [link](https://www.loom.com/share/5b4a9de1a7244297aa026ce1a554d2c9) |  |
| T04 | 06/11/2022 | Hector Tenezaca | HU02 Consultar información detallada de un álbum | Funcional | Positivo | Visualizar detalle de álbum | [link](https://www.loom.com/share/855163590cee42a58fd71fe16a3db2ca) |  |
| T05 | 18/11/2022 |  | HU04 Consultar la información detallada de un artista | Funcional | Positivo | Visualizar detalle de artista | |  |
| T06 | 18/11/2022 |  | HU05 Consultar listado de coleccionistas | Funcional  | Positivo | Listar coleccionistas |  |  |
| T07 | 18/11/2022 |  | HU06 Consultar la información detallada de un coleccionista | Funcional | Positivo | Visualizar detalle de coleccionista |  |  |
| T08 | 18/11/2022 | | Navegar mediante la Botton navbar hacia Listados de artistas y coleccionistas | Funcional | Positivo | Navegar entre catálogos |  |  |


## E2E

Se realizaron con Espresso

1. AlbumTest: funcionalidad de album
   1. Listado: revisar que aparezca el catálogo
   2. Detalle: navegar hasta el detalle y ver que aparezca el contenido
2. ArtistTest: funcionaliad de artistas.
   1. Listado: revisar que aparezca el catalogo
   2. Detalle: navegar hasta el detalle y ver que aparezca el contenido
3. WelcomeTest:
   1. Menu: revisar que sale el menu
   2. Collectors: Revisar que aparecen la lista collectors
4. CollectorTest:
   1. Listado: revisar que aparezca el catálogo
   2. Detalle: navegar hasta el detalle y ver que aparezca el contenido




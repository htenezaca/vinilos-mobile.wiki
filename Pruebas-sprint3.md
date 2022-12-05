# Estrategia de pruebas

## Aplicación bajo pruebas
### Nombre de la aplicación: **_Vinilos_**
### Versión: **v.1.0.0**
``` Versión Android mínima soportada: Lollipop ```

### Descripción

El auge de las plataformas digitales de música como Spotify, va en incremento un grupo de personas que disfrutan de escuchar música que se encuentran en formatos tradicionales como los discos en vinilo. Esta es la razón de ser de Vinilos-mobile, una aplicación móvil que proporciona al aficionado la posibilidad de compartir sus álbumes, artistas y canciones favoritas. Se puede hacer uso de la app a través de dos tipos de perfiles de usuarios: visitantes y coleccionistas.

En la información del coleccionista se incluye su nombre, información de contacto y sus artistas favoritos. Por otro lado los visitantes pueden revisar toda la información anterior, la facultad de agregar álbumes es inherente a las acciones de los coleccionistas.

### Funcionalidades Core

A continuación se presenta el listado inicial con las funcionalidades presentadas por el sistema, este listado pretende plantear una base inicial de los escenarios que serán probados y analizados:

|  ID  |                        Nombre                       |                                                             Descripción                                                             |
|:----:|:---------------------------------------------------:|:-----------------------------------------------------------------------------------------------------------------------------------:|
| HU01 |            Consultar catálogo de álbumes            |                                Muestra el catálogo de álbumes para ver aquellos que están disponibles                               |
| HU02 |     Consultar información detallada de un álbum     | Muestra la información detallada de un álbum, como lo es su nombre, cover, fecha de publicación, descripción, género y record label |
| HU03 |           Consultar el listado de artistas          |                                  Muestra el listado actual de artistas disponibles en la aplicación                                 |
| HU04 |   Consultar la información detallada de un artista  |                   Como usuario visitante quiero ver el detalle de un artista para ampliar la información sobre él.                  |
| HU05 |         Consultar listado de coleccionistas         |            Como usuario visitante quiero consultar el listado de coleccionistas para seleccionar el que mas me interese.            |
| HU06 | Consultar información detallada de un coleccionista |                  Como usuario visitante quiero ver el detalle de un coleccionista para conocer sus gustos musicales                 |
| HU07 | Crear un álbum |                  Como coleccionista quiero agregar un álbum al listado                |
| HU08 | Asociar tracks con un álbum	 |                  Como coleccionista quiero agregar tracks a un álbum para actualizar el catalogo             |

## Contexto de la estrategia de pruebas

### Objetivos

Los objetivos principales del período de pruebas es probar la parte funcional de la aplicación teniendo en cuenta los flujos de navegabilidad y  que las funcionalidades de las HU descritas tengan un correcto funcionamiento, haciendo énfasis a la detección de defectos. Lo antes dicho se puede especificar en los siguientes objetivos:

1. Testear mediante pruebas E2E los flujos principales de la aplicación detallados en el listado de funcionalidades para el Sprint
2. Detectar defectos en las funcionalidades de la aplicación Vinilos a construir en este sprint.
3. Encontrar y solucionar errores previo a la entrega, por medio de la implementación de pruebas.
4. Generar la primera versión del inventario de pruebas por medio de pruebas manuales exploratorias
5. Mantener un alto nivel de desempeño de la aplicación 

### Supuestos
* No hay destinado presupuesto para tercerización
* El enfoque de pruebas es transversal al sistema
* Se requiere optimizar la curva de aprendizaje en las herramientas de automatización seleccionadas
* Cada iteración define el alcance de funcionalidades que brindan mayor valor al cliente

### Duración de la estrategia de pruebas

La iteración de pruebas se desarrollará en 2 semanas correspondientes al Sprint 3, empezando en la semana del 21 noviembre del 2022 al 4 de Diciembre del 2022.

### Presupuesto de pruebas
Para la realización de las pruebas se cuenta con cuatro ingenieros de pruebas entre junior y semi senior en esta área, lo cual equivale alrededor de 1 año de experiencia de cada ingeniero, se contará con la disponibilidad de 8 horas/persona por semana (esta cantidad de horas no tiene en cuenta el tiempo de desarrollo de las funcionalidades).

#### Recursos humanos

##### Listado de personal

|       Personal       | Disponibilidad (horas) | Experiencia |
|:--------------------:|:----------------------:|:-----------:|
|    Hector Tenezaca   |            8           | Semi senior |
| Alejandro Santamaría |            8           | Semi senior |
|     Javier Lopez     |            8           |    Junior   |
|      Ronald Lugo     |            8           |    Junior   |


#### Recursos computacionales

El listado de dispositivos con los que se cuentan para la realización de las pruebas se lista a continuación:

##### Hardware

|   Nombre  | Disponibilidad (horas) |   SO  | RAM (GB) |
|:---------:|:----------------------:|:-----:|:--------:|
| Máquina 1 |            8           | Linux |    32    |
| Máquina 2 |            8           |  Win  |    16    |
| Máquina 3 |            8           | Linux |    16    |
| Máquina 4 |            8           |  Win  |     8    |

Además, se usarán dispositivos Android para probar la aplicación móvil

|     Nombre    | Disponibilidad (horas) |    Android version   | Android API |
|:-------------:|:----------------------:|:--------------------:|:-----------:|
| Dispositivo 1 |            8           |          13          |      33     |
| Emulador 1    |            8           |          13          |      33     |
| Dispositivo 2 |            8           |          11          |      33     |
| Emulador 2    |            8           |       Lollipop       |      30     |


En principio se cuenta con la máquina dedicada de cada automatizador, como cada uno esta disponible 8 horas se tiene este tiempo también disponible por máquina. 

Por otro lado se lista los software y servicios disponibles para probar la plataforma.

|  Nombre          | Precio |     Tipo    |                           Link                                        |
|:----------------:|:------:|:-----------:|:---------------------------------------------------------------------:|
| Espresso         |   $0   | E2E Testing | [link](https://developer.android.com/training/testing/espresso)               | 
| adb shell monkey |   $0   | monkey      | [link](https://developer.android.com/studio/test/other-testing-tools/monkey)  |
| Firebase         |   $0   | monkey      | [link](https://firebase.google.com/)                                         | 
| Accesibility Scanner |  $0  |  Analizador dinámico | [link](https://play.google.com/store/apps/detailsid=com.google.android.apps.accessibility.auditor&hl=en_US&gl=US) |
| TalkBack |   $0  |  Lector de pantalla | [link](https://support.google.com/accessibility/android/answer/6283677?hl=es-419) |
| Android Lint |  $0  | Analizador estático | [link](https://developer.android.com/studio/write/lint?hl=es-419#:~:text=La%20herramienta%20lint%20comprueba%20los,la%20accesibilidad%20y%20la%20internacionalizaci%C3%B3n.) |

#### Recursos Económicos para la contratación de servicios/personal**

Para esta estrategia de pruebas no se cuenta con recursos económicos dedicados para tercerizar tareas ya que se cuenta con testers in-house.

### T.N.T (Técnica, Niveles y Tipos) de pruebas

En la siguiente tabla se presenta las técnicas, niveles y tipos de pruebas que serán utilizados para cumplir con los objetivos propuestos:

| Nivel       |  Tipo                                           | Técnica                         | Estilo             | Objetivo |
|:-----------:|:-----------------------------------------------:|:-------------------------------:|:------------------:|:--------:|
| Sistema     | E2E, Funcionales por cada historia de usuario   | Automatizadas                   | Continuas          | 1, 2, 3  |
| Unidad      | Caja blanca (desempeño)                         | Manuales (Micro-optimizaciones) | Continuas          | 5        |
| Aceptación  | Funcionales, caja negra, positivas y negativas  | Manuales                        | Final de iteración | 4        |
| Sistema     | No funcionales (Overdrawing)                    | Manuales (dispositivos físicos) | Final de iteración | 4, 5     |
| Sistema     | No funcionales (Perfilamiento)                  | Manuales (Android Studio)       | Final de iteración | 5        |
| Sistema     | Reconocimiento, exploratorias (positivas)       | Automatizadas                   | Final de iteración | 2, 3     |
| Sistema     | Accesibilidad (Funcionales y no funcionales)    | Automatizadas                   | Final de iteración | 2, 3     |

* **Objetivo 1** _Testear mediante pruebas E2E los flujos principales de la aplicación detallados en el listado de funcionalidades para el Sprint 1._
Para ejecutar los principales flujos de la aplicación se utiliza pruebas manuales y E2E automatizadas. De esta forma, se puede probar mediante dos opciones que los flujos de la aplicación estén funcionando de acuerdo a lo requerido.

* **Objetivo 2** _Detectar defectos en las funcionalidades de la aplicación Vinilos a construir en este sprint._
Para detectar defectos el primer paso es ejecutar pruebas manuales exploratorias negativas, con el fin de encontrar posibles defectos usando datos inválidos o secuencias de pasos que tengan una complejidad alta. Luego de lo anterior, se automatizan pruebas E2E para poner a prueba los flujos de las funcionalidades, para comprobar si en efecto la aplicación falla o si tiene algún medio con el que proporciona feedback o recuperación al usuario. Por ultimo, se realizan con el uso de datos aleatorios, de esta manera ponemos a prueba a la app ante diferentes entradas que pueden causar fallas en la aplicación.

* **Objetivo 3** _Encontrar y solucionar errores previo a la entrega por medio de la implementación de pruebas._
De ser el caso en el cuál se encuentre defectos con las pruebas realizadas se reportarán los incidentes a los desarrolladores para que solucionen los errores previo a la entrega de manera que el funcionamiento de lo entregado sea validando y verificando, bajo los requerimientos.

* **Objetivo 4** _Generar la primera versión del inventario de pruebas por medio de pruebas manuales exploratorias._ 
Una vez desarrollado el set de pruebas se puede documentar un banco de pruebas que se pueden tomar en cuenta para mantener la calidad y que la experiencia de usuario sea la mejor.

* **Objetivo 5** _Mantener un alto nivel de desempeño de la aplicación_
En cada sprint, se realizan pruebas de desempeño respecto a la interfaz gráfica, la gestión del procesamiento, memoria, energía, y calidad de código, con el fin de optimizar la aplicación continuamente

**Nota:** El detalle de las pruebas a realizar en cada caso, se registran inicialmente en el siguiente documento y posteriormente se actualizan con los resultados [Pruebas Sprint 2](https://github.com/htenezaca/vinilos-mobile/wiki/Resultado_pruebas_sprint2)

**Nota:** El **análisis de desempeño** surge a partir de las pruebas de unidad y de sistema orientadas al desempeño de la aplicación. Se documenta en la página de [perfilamiento](Perfilamiento---Sprint-2)

### Distribución de esfuerzo

Se planea utilizar como patrón la pirámide de automatización contemplando para esta estrategia, principalmente, la realización de pruebas manuales y pruebas de extremo a extremo.

Las siguientes tablas presentan la distribución de tareas que desarrollará cada automatizador durante cada semana, especificando las horas invertidas:

##### Iteración 1
|                   Tarea                  | Ingeniero 1 | Ingeniero 2 | Ingeniero 3 | Ingeniero 4 |
|:----------------------------------------:|:-----------:|:-----------:|:-----------:|:-----------:|
|                Planeación                |      2      |      2      |      2      |      2      |
|   Elaboración de estrategia de pruebas   |      2      |      2      |      2      |      2      |
| Configuración del ambiente de desarrollo |      1      |      1      |      1      |      1      |
|   Inicio desarrollo de funcionalidades   |      3      |      3      |      3      |      3      |

##### Iteración 2
|                    Tarea                   | Ingeniero 1 | Ingeniero 2 | Ingeniero 3 | Ingeniero 4 |
|:------------------------------------------:|:-----------:|:-----------:|:-----------:|:-----------:|
| Finalización desarrollo de funcionalidades |      3      |      3      |      3      |      3      |
|   Elaboración de pruebas usando Espresso   |      3      |      3      |      3      |      3      |
|   Análisis y documentación de resultados   |      1      |      1      |      1      |      1      |
|      Cierre de Sprint y retrospectiva      |      1      |      1      |      1      |      1      |

##### Iteración 3
|                    Tarea                          | Ingeniero 1 | Ingeniero 2 | Ingeniero 3 | Ingeniero 4 |
|:-------------------------------------------------:|:-----------:|:-----------:|:-----------:|:-----------:|
| Finalización desarrollo de funcionalidades        |      6      |      6      |      0      |      0      |
|   Elaboración de pruebas usando Monkey y Firebase |      0      |      0      |      6      |      0      |
|   Elaboración de pruebas de accesibilidad         |      0      |      0      |      0      |      6      |
|   Análisis y documentación de resultados          |      2      |      2      |      2      |      2      |
|      Cierre de Sprint y retrospectiva             |      1      |      1      |      1      |      1      |

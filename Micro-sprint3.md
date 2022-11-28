# Rendimiento

En búsqueda de satisfacer el objetivo 5 de la [estrategia de pruebas](./Pruebas-sprint3):

> _Mantener un alto nivel de desempeño de la aplicación_

Aplicamos las siguientes micro optimizaciones.

## Micro-optimizaciones

El siguiente grupo presenta eliminación de recursos innecesarios, reducción de repintado (propiedades en la vista), usar recyclerViews para el manejo de listas, y uso de estructura de datos más eficientes en memorias.

| # | Impacto |                                Descripción                               |                     Evidencias                     |
|:-:|:-------:|:------------------------------------------------------------------------:|:--------------------------------------------------:|
| 1 | General |     Se configura android:baselineAligned="false" en los LinearLayouts    |       [Antes][@2antes], [Después][@2despues]       |
| 2 | General | Se configura android:background="@null" para remover fondos innecesarios |       [Antes][@3antes], [Después][@3despues]       |
| 3 | Memoria |                   Uso de Recycler View para las listas                   | [Implementación inicial][@4implementación inicial] |
| 4 | Memoria |                        Uso de Array en vez de List                       | [Evidencia][@list-array] |

Las anteriores en general reducen el gasto de recursos del sistema, especialmente memoria, lo que hace **menos común errores de tipo ARN**, y permitiendo ganar puntos ante los usuarios por mayor rápidez.

## Corrutinas

Implementación de corrutinas.

| # |     Impacto     |                       Descripción                      |                          Fuente                          |
|:-:|:---------------:|:------------------------------------------------------:|:--------------------------------------------------------:|
| 1 | Rendimiento/CPU | Se aplica corrutinas para la gestión de los viewModels | [Antes][@1antesCorrutina], [Después][@1despuesCorrutina] |
| 2 | Rendimiento/CPU |    Se convierten los llamados de las API a corutinas   |                [Evidencia][@corutines-api]               |

Las corrutinas introducen hilos de ejecución que permiten que la aplicación no se bloquee mientras se ejecutan tareas demoradas (IO intensive), como las llamadas a las API, lo que permite que la aplicación sea más fluida y no se vea tan afectada por el tiempo de respuesta de las API.

## Cache

Implementación de cache.

| # |              Impacto              |                      Descripción                      |            Fuente           |
|:-:|:---------------------------------:|:-----------------------------------------------------:|:---------------------------:|
| 1 | Tiempo de Respuesta, Uso de datos | Se hace un LRU cache de los datos que devuelve el API |     [Evidencia][@cache]     |

El cache presenta rendimientos muy notables, sobre todo porque los mismos recursos son presentados en diferentes vistas, lo que permite que la aplicación no tenga que hacer llamados a la API para obtener los mismos datos, lo que reduce el uso de datos y el tiempo de respuesta. **Además habilita modo fuera de linea (sin internet)**, una vez los datos se han obtenido.

[@cache]: https://github.com/htenezaca/vinilos-mobile/pull/73
[@1despuesCorrutina]: https://github.com/htenezaca/vinilos-mobile/blob/develop/app/src/main/java/com/example/vinilos_mobile/view/AlbumListFragment.kt#L55-L64
[@1antesCorrutina]: https://github.com/htenezaca/vinilos-mobile/blob/main/app/src/main/java/com/example/vinilos_mobile/view/AlbumListFragment.kt#L55-L60
[@corutines-api]: https://github.com/htenezaca/vinilos-mobile/pull/70
[@4implementación inicial]: https://github.com/htenezaca/vinilos-mobile/blob/develop/app/src/main/res/layout/fragment_album_list.xml#L10-L19
[@3despues]: https://github.com/htenezaca/vinilos-mobile/blob/develop/app/src/main/res/layout/fragment_nav_bar.xml#L17
[@3antes]: https://github.com/htenezaca/vinilos-mobile/blob/main/app/src/main/res/layout/fragment_nav_bar.xml#L9-L16
[@2despues]: https://github.com/htenezaca/vinilos-mobile/blob/develop/app/src/main/res/layout/fragment_album_detail.xml#L9
[@2antes]: https://github.com/htenezaca/vinilos-mobile/blob/main/app/src/main/res/layout/fragment_album_detail.xml#L35-L39
[@list-array]: https://github.com/htenezaca/vinilos-mobile/pull/76

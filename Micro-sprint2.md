## Micro-optimizaciones

| # | Impacto |                                Descripción                               |                     Evidencias                     |
|:-:|:-------:|:------------------------------------------------------------------------:|:--------------------------------------------------:|
| 1 | Memoria |              Se deja de usar mutable arrays por arrays puros             |       [Antes][@1antes], [Después][@1despues]       |
| 2 | General |     Se configura android:baselineAligned="false" en los LinearLayouts    |       [Antes][@2antes], [Después][@2despues]       |
| 3 | General | Se configura android:background="@null" para remover fondos innecesarios |       [Antes][@3antes], [Después][@3despues]       |
| 4 | Memoria |                   Uso de Recycler View para las listas                   | [implementación inicial][@4implementación inicial] |
| 5 | Memoria |                        Uso de Array en vez de List                       | [Evidencia][@list-array] |

## Corrutinas

| # |     Impacto     |                       Descripción                      |                          Fuente                          |
|:-:|:---------------:|:------------------------------------------------------:|:--------------------------------------------------------:|
| 1 |     Memoria     | Se aplica corrutinas para la gestión de los viewModels | [Antes][@1antesCorrutina], [Después][@1despuesCorrutina] |
| 2 | Rendimiento/CPU |    Se convierten los llamados de las API a corutinas   |                [Evidencia][@corutines-api]               |

## Cache

| # |              Impacto              |                      Descripción                      |            Fuente           |
|:-:|:---------------------------------:|:-----------------------------------------------------:|:---------------------------:|
| 1 | Tiempo de Respuesta, Uso de datos | Se hace un LRU cache de los datos que devuelve el API |     [Evidencia][@cache]     |

[@cache]: https://github.com/htenezaca/vinilos-mobile/pull/73
[@1despuesCorrutina]: https://github.com/htenezaca/vinilos-mobile/blob/develop/app/src/main/java/com/example/vinilos_mobile/view/AlbumListFragment.kt#L55-L64
[@1antesCorrutina]: https://github.com/htenezaca/vinilos-mobile/blob/main/app/src/main/java/com/example/vinilos_mobile/view/AlbumListFragment.kt#L55-L60
[@corutines-api]: https://github.com/htenezaca/vinilos-mobile/pull/70
[@4implementación inicial]: https://github.com/htenezaca/vinilos-mobile/blob/develop/app/src/main/res/layout/fragment_album_list.xml#L10-L19
[@3despues]: https://github.com/htenezaca/vinilos-mobile/blob/develop/app/src/main/res/layout/fragment_nav_bar.xml#L17
[@3antes]: https://github.com/htenezaca/vinilos-mobile/blob/main/app/src/main/res/layout/fragment_nav_bar.xml#L9-L16
[@2despues]: https://github.com/htenezaca/vinilos-mobile/blob/develop/app/src/main/res/layout/fragment_album_detail.xml#L9
[@2antes]: https://github.com/htenezaca/vinilos-mobile/blob/main/app/src/main/res/layout/fragment_album_detail.xml#L35-L39
[@1despues]: https://github.com/htenezaca/vinilos-mobile/blob/ee65d461a1eddf05728a021ddcf12c6e74826040/app/src/main/java/com/example/vinilos_mobile/model/repository/VinilosRepository.kt#L61
[@1antes]: https://github.com/htenezaca/vinilos-mobile/blob/c0c11000461d3132013df0a2cbb808014d11ac8b/app/src/main/java/com/example/vinilos_mobile/model/repository/VinilosRepository.kt#L73
[@list-array]: https://github.com/htenezaca/vinilos-mobile/pull/76

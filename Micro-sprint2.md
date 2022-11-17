
| # | Impacto |                   Descripción                   |                 Fuente                 |
|:-:|:-------:|:-----------------------------------------------:|:--------------------------------------:|
| 1 | Memoria | Se deja de usar mutable arrays por arrays puros | [antes][@1antes], [después][@1despues] |
| 2 | Memoria | Se aplica corrutinas para la gestión de los viewModels | [antes][@2antes], [después][@2despues] |
| 3 | | Se configura android:baselineAligned="false" en los LinearLayouts | [antes][@3antes], [después][@3despues] |
| 4 | | Se configura android:background="@null" para remover fondos innecesarios | [antes][@4antes], [después][@4despues] |
| 5 | Memoria | Uso de Recycler View para las listas | [implementación inicial][@5implementación inicial] |


[@5implementación inicial]: https://github.com/htenezaca/vinilos-mobile/blob/develop/app/src/main/res/layout/fragment_album_list.xml#L10-L19
[@4despues]: https://github.com/htenezaca/vinilos-mobile/blob/develop/app/src/main/res/layout/fragment_nav_bar.xml#L17
[@4antes]: https://github.com/htenezaca/vinilos-mobile/blob/main/app/src/main/res/layout/fragment_nav_bar.xml#L9-L16
[@3despues]: https://github.com/htenezaca/vinilos-mobile/blob/develop/app/src/main/res/layout/fragment_album_detail.xml#L9
[@3antes]: https://github.com/htenezaca/vinilos-mobile/blob/main/app/src/main/res/layout/fragment_album_detail.xml#L35-L39
[@2despues]: https://github.com/htenezaca/vinilos-mobile/blob/develop/app/src/main/java/com/example/vinilos_mobile/view/AlbumListFragment.kt#L55-L64
[@2antes]: https://github.com/htenezaca/vinilos-mobile/blob/main/app/src/main/java/com/example/vinilos_mobile/view/AlbumListFragment.kt#L55-L60
[@1despues]: https://github.com/htenezaca/vinilos-mobile/blob/ee65d461a1eddf05728a021ddcf12c6e74826040/app/src/main/java/com/example/vinilos_mobile/model/repository/VinilosRepository.kt#L61
[@1antes]: https://github.com/htenezaca/vinilos-mobile/blob/c0c11000461d3132013df0a2cbb808014d11ac8b/app/src/main/java/com/example/vinilos_mobile/model/repository/VinilosRepository.kt#L73
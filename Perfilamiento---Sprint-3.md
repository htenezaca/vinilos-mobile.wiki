# Perfilamiento Sprint 3

Se realiza el perfilamiento a partir de las siguientes tres versiones:

* Main: versión sprint 1 - antes de corutinas
  * rama: **main**
* Antes: versión funcional antes de aplicar Micro-optimizaciones
  * rama: **feature/hu04-musician-detail**
* Después: versión funcional después de aplicar Micro-optimizaciones
  * rama: **develop**

Micro-optimizaciones:
* Se define el TNT asociado al desempeño y la aplicación explícita de Micro-optimizaciones en la [Estrategia de pruebas](Pruebas-sprint3)
* Se documenta en las siguiente página las [Micro-optimizaciones aplicadas](Micro-sprint3)

## Perfilamiento

**Flujo de prueba**
1. Abrir aplicación
2. Ingresar como visitante
3. Listado de albumes: realizar scroll hasta el último album
4. Seleccionar el primer album
5. Detalle de album: realizar scroll del listado de tracks
6. Agregar un track al álbum
7. Listado de albumes: Dar clic en el icono para agregar un álbum
8. Seleccionar "coleccionistas" del menú inferior
9. Listado de coleccionistas: realizar scroll hasta el último coleccionista
10. Seleccionar el primer coleccionista
11. Detalle de coleccionista: realizar scroll 
12. Seleccionar "artistas" del menú inferior
13. Listado de artistas: realizar scroll hasta el último artista
14. Seleccionar el primer artista
15. Detalle de artista: realizar scroll a la descripción
16. Detalle de artista: realizar scroll al listado de albumes asociados al artista

**Pasos para ejecutar el perfilador**
1. Iniciar Android Studio 
2. Iniciar conexión con dispositivo/emulador
3. Ubicar código del repositorio en la rama antes/después correspondiente y lanzar en la barra superior "Sync project with Gradle File"
4. Iniciar perfilamiento del App en el dispositivo/emulador seleccionado en la barra superior: "Profiler App" - _verificar selección de app y device_

   Esperar hasta el mensaje "Launch succeeded"

5. Seleccionar en la barra inferior: "App inspection" / Network Inspector (inicia inspección)
6. Seleccionar en la barra inferior: "Profiler" / seleccionar "Memory"
7. Seleccionar "record java/kotlin allocations" y clic en botón "Record"
8. Ejecutar flujo previamente definido
9. Detener "Stop java/kotlin allocations" (botón circular rojo)
10. Detener "Stop Profiler" (botón cuadrado rojo)
11. Abrir "Allocation Records" / Seleccionar "Table" / ordenar descendentemente por columna "Allocations"
10. Tomar screenshots de:
    * CPU
    * Network
    * Memory
    * Record java/kotlin allocations (table y visualizations)
        * "Allocation Records" / Seleccionar "Table" / ordenar descendentemente por columna "Total count"
    * Energy
11. Cerrar la Android Studio para liberar memoria e iniciar siguiente perfilador con similares condiciones

### Desde Emulador
* Características del dispositivo 

| Dispositivo                | CPU         | Memoria          | Versión android           |
|----------------------------|-------------|------------------|---------------------------|
| Pixel_3a_API_33_x86_64     | 8 cpu.ncore | 1536 MB          |            13             |

* Resultados


### Desde dispositivo físico #1
* Características del dispositivo 

| Dispositivo                | API level         | Android version  |
|----------------------------|-------------------|------------------|
| Galaxy S10                 | 31                |         11       |

* Aplicaciones que estuvieron abiertas durante el perfilamiento:

- Slack
- Shazam
- Configuraciones de teléfono


* Resultados

#### Red

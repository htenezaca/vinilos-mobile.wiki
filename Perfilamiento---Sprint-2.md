# Perfilamiento Sprint 2

Se realiza el perfilamiento a partir de las siguientes dos versiones:

* Antes: versión funcional antes de aplicar Micro-optimizaciones
* Después: versión funcional después de aplicar Micro-optimizaciones

Micro-optimizaciones:
* Se define el TNT asociado al desempeño y la aplicación explícita de Micro-optimizaciones en la [Estrategia de pruebas](Pruebas-sprint2)
* Se documenta en las siguiente página las [Micro-optimizaciones aplicadas](Micro-sprint2)

## Perfilamiento

**Flujo de prueba**
1. Abrir aplicación
2. Ingresar como visitante
3. Listado de albumes: realizar scroll hasta el último album
4. Seleccionar el primer album
5. Detalle de album: realizar scroll del listado de tracks
6. Seleccionar "coleccionistas" del menú inferior
7. Listado de coleccionistas: realizar scroll hasta el último coleccionista
8. Seleccionar el primer coleccionista
9. Detalle de coleccionista: realizar scroll 
10. Seleccionar "artistas" del menú inferior
11. Listado de artistas: realizar scroll hasta el último artista
12. Seleccionar el primer artista
13. Detalle de artista: realizar scroll a la descripción
14. Detalle de artista: realizar scroll al listado de albumes asociados al artista

**Pasos para ejecutar el perfilador**
1. Iniciar Android Studio 
2. Iniciar conexión con dispositivo/emulador
3. Ubicar código del repositorio en la rama antes/después correspondiente
4. Iniciar perfilamiento del App en el dispositivo/emulador seleccionado haciendo clic en "Profiler App" - _verificar selección de app y device_
5. Seleccionar "App inspection" / Network / iniciar debug
6. Seleccionar sección "Memory"
7. Seleccionar "record java/kotlin allocations" y clic en botón "Record"
8. Ejecutar flujo previamente definido
9. Detener "Record"
10. Tomar screenshots de:
  * CPU
  * Network
  * Memory
  * Record java/kotlin allocations (table y visualizations)
  * Energy

### Desde Emulador
* Características del dispositivo 

| Dispositivo                | CPU       | Memoria          | Versión android           |
|----------------------------|-----------|------------------|---------------------------|
| xxx                        |           |                  |                           |

* Resultados

| Sección                                | Antes            | Después              | Análisis                   |
|----------------------------------------|------------------|----------------------|----------------------------|
| CPU                                    |                  |                      |                            |
| Red                                    |                  |                      |                            |
| Memoria                                |                  |                      |                            |
| java/kotlin allocations - table        |                  |                      |                            |
| java/kotlin allocations - allocations  |                  |                      |                            |
| Energía                                |                  |                      |                            |




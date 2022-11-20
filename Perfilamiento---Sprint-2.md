# Perfilamiento Sprint 2

Se realiza el perfilamiento a partir de las siguientes dos versiones:

* Main: versión sprint 1 - antes de corutinas
  * rama: **main**
* Antes: versión funcional antes de aplicar Micro-optimizaciones
  * rama: **feature/hu04-musician-detail**
* Después: versión funcional después de aplicar Micro-optimizaciones
  * rama: **develop**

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

| Sección                                | Antes            | Después              | Análisis                   |
|----------------------------------------|------------------|----------------------|----------------------------|
| CPU                                    |                  |                      |                            |
| Red                                    |                  |                      |                            |
| Memoria                                |                  |                      |                            |
| java/kotlin allocations - table        |                  |                      |                            |
| Energía                                |                  |                      |                            |

Antes

#### Red
**Main**
![image](https://user-images.githubusercontent.com/98927955/202890645-1c3a344a-7b54-46b0-96b3-b7c31c5ac609.png)
**Antes**
![image](https://user-images.githubusercontent.com/98927955/202889572-79cd024b-61ed-46c8-9ad3-59ec4ceed416.png)
**Después**
![image](https://user-images.githubusercontent.com/98927955/202890146-cc5ab1fe-0442-4f8a-9f08-4ebd5212ff7e.png)

#### CPU
**Main**
![image](https://user-images.githubusercontent.com/98927955/202890711-2ab50e94-c21b-4c39-87b7-de901adbabfb.png)
**Antes**
![image](https://user-images.githubusercontent.com/98927955/202889724-73efb57e-c6dc-42bc-ab88-4df0d6cdc3a2.png)
**Después**
![image](https://user-images.githubusercontent.com/98927955/202890220-8430b560-7ee9-44ed-9641-33b0644c93d5.png)

#### Memoria
**Main**
![image](https://user-images.githubusercontent.com/98927955/202890749-ff4b763e-26ab-4bb0-bb55-8de21b761d47.png)
**Antes**
![image](https://user-images.githubusercontent.com/98927955/202889752-a332a0e1-2c27-488c-bf48-86dd3c7c7347.png)
**Después**
![image](https://user-images.githubusercontent.com/98927955/202890364-2761fa25-95ac-4b57-8362-dfed4f6c4d50.png)

#### java/kotlin allocations
**Main**
![image](https://user-images.githubusercontent.com/98927955/202890796-3f0c2cb0-800b-494d-b0af-ef6535d19d5d.png)
**Antes**
![image](https://user-images.githubusercontent.com/98927955/202889890-0e24e089-168d-4106-a239-761011836738.png)
**Después**
![image](https://user-images.githubusercontent.com/98927955/202890327-02f90887-c642-4045-92c3-51ad74d0d2f7.png)

#### Energy
**Main**
![image](https://user-images.githubusercontent.com/98927955/202890823-21f403be-71c4-402d-8834-d0c227f0eb46.png)
**Antes**
![image](https://user-images.githubusercontent.com/98927955/202889920-d19175ce-2adb-4c71-ada8-2a84ff4a33d1.png)
**Después**
![image](https://user-images.githubusercontent.com/98927955/202890369-2a9baa25-f941-4980-a30f-3cd500e6955b.png)


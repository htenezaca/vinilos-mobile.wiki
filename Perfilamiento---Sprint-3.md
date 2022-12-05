# Perfilamiento Sprint 3

Se realiza el perfilamiento a partir de las siguientes tres versiones:

* Sprint 2: versión de 6 HU sin accesibilidad
  * rama: **main**
* Sprint 3: versión de 8 HU con accesibilidad
  * rama: **main**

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

**Sprint 2**

_Connection View_

![image](https://user-images.githubusercontent.com/98656582/205475473-f988fb26-9241-4a1b-8db6-920bd80d187f.png)


_Thread view_

![image](https://user-images.githubusercontent.com/98656582/205475490-7307b7bb-8dc1-43bc-b6ab-62520326261a.png)

**Sprint 3**

_Connection View_

![image](https://user-images.githubusercontent.com/98656582/205475776-c4d4c236-3593-410e-bbed-26dad4be68b7.png)


_Thread view_

![image](https://user-images.githubusercontent.com/98656582/205475778-48b13c67-d435-40bb-b3b8-b572099336e7.png)

_Análisis de Red_

* El comportamiento en la red tiene sus cambios respecto al segundo sprint  el pico máximo casi alcanza 12 KB/s, mientras que en el comportamiento del tercer sprint el pico más alto alcanza alcanza un valor cercano de 32 KB/s.
* Los dos escenarios describen una variación en el flujo de pasos y se representan en las gráficas.
* El primer pico se mantiene en los dos escenarios y tiene sentido porque la variación del flujo de pasos en esa etapa no sufre cambios.

### CPU

**Sprint 2**

![image](https://user-images.githubusercontent.com/98656582/205476275-e81db63d-c52d-4b73-a6dd-230a91e688f0.png)

**Sprint 3**
![imagen](https://user-images.githubusercontent.com/98656893/205521991-350c0339-3c2b-4882-8b4b-ef14c05263c0.png)

_Análisis de CPU_

* Sobre el porcentaje de CPU que ocupa la app, se visualiza los dos escenarios el consumo de CPU se mantiene en 3%.
* Respecto al número de threads existe una disminución en el segundo escenario de un valor 50 a 49 threads.
* Aunque el incremento del número de interaciones en el escenario 2 es evidente el número de threads disminuyó.

### Memoria

**Sprint 2**

![image](https://user-images.githubusercontent.com/98656582/205476567-c3c2587e-9224-4474-a2a9-c47dee361587.png)

**Sprint 3**

![image](https://user-images.githubusercontent.com/98656582/205476575-8678e47b-e83e-4990-ac1d-9c4695a844e3.png)

_Análisis de Memoria_

*  En este apartado se identifica de forma clara una variación de casi 20MB entre estos dos escenarios, el escenario que consume mayor cantidad de memoría corresponde al de la implementación de las 8HU con casi 194MB mientras que el primer escenario consume alrededor de 174MB al momento de completar el flujo.

* Algo que también puede influir en el incremento de memoria en el segundo escenario es que se cuenta con mayor número de datos.

### java/kotlin allocations

**Sprint 2**

![image](https://user-images.githubusercontent.com/98656582/205477010-e582d082-81f6-40af-a767-1a7b813ae4ea.png)

**Sprint 3**

![image](https://user-images.githubusercontent.com/98656582/205477013-b3e41b06-da1b-442f-b2d8-2991b34cc67f.png)

_Análisis de java/kotlin allocations_

* El número de allocations varia entre el sprint 2 y sprint 3 de 23.817 a 270.985 respectivamente y mientras la dealocaciones en el primer escenario es 0 en el segundo es de 131.483
* La diferencia de consumo en allocations entre el primer y segundo escenario en la parte del código es de 2MB.
* Mientras en el sprint 2 se ejecuta por dos oportunidades el Garbage collector, en el segundo escenario correspondiente al tercer sprint se ejecuta por 5 ocasiones. 

### Energía

**Sprint 2**

![image](https://user-images.githubusercontent.com/98656582/205477220-368ed2a2-eee5-480c-9c72-6e4c0896cad2.png)

**Sprint 3**

![image](https://user-images.githubusercontent.com/98656582/205477226-5c3ec575-41b3-4836-8e66-d232ee25bd62.png)

_Análisis de energía_

* En general el consumo de energía se mantiene en un nivel bajo, lo único por destacar es el pico de energñia durante la ejecución del segundo escenario, que sin llegar a medium si logra superar el nivel de light.

## Conclusiones
* La inclusión de funcionalidades de CREATE a través de formularios, genera un impacto principalmente en energía y memoria, no obstante no es un gran impacto y esto gracias a que se continuaron usando las microoptimizaciones aplicadas en el sprint 2.
* Los eventos de interacción de formularios y digitación, generan provocaron un mayor esfuerzo a la app

### Desde Emulador
* Características del dispositivo 

| Dispositivo                | CPU         | Memoria          | Versión android           |
|----------------------------|-------------|------------------|---------------------------|
| Pixel_3a_API_33_x86_64     | 8 cpu.ncore | 1536 MB          |            13             |

* Resultados

#### Red
**Sprint 2**
![image](https://user-images.githubusercontent.com/98927955/202890146-cc5ab1fe-0442-4f8a-9f08-4ebd5212ff7e.png)
**Sprint 3**
![image](https://user-images.githubusercontent.com/98927955/205497104-d474aeff-95ba-400a-8ff8-064c9c95da2d.png)

Análisis:
* Se mantiene un bajo consumo de red en los diferentes escenarios con un pico alto en la lectura inicial de álbumes
* La inclusión de funcionalidades de crear álbum y agregar track, no generaron mayor impacto en consumo de red, como se esperaba

#### CPU
**Sprint 2**
![image](https://user-images.githubusercontent.com/98927955/202890220-8430b560-7ee9-44ed-9641-33b0644c93d5.png)
**Sprint 3**
![image](https://user-images.githubusercontent.com/98927955/205497241-4a2b147f-a31c-4831-8d52-37d72f9da696.png)

Análisis:
* El consumo de CPU tuvo un incremento importante con la inclusión de las funcionalidades de crear álbum y agregar track. Se observaron los picos más altos al registrar la fecha de lanzamiento de un álbum a través del datepicker
* Respecto a las demás funcionalidades se mantuvo un porcentaje similar de consumo
* En términos generales, la carga de cpu de la app aumentó

#### Memoria
**Sprint 2**
![image](https://user-images.githubusercontent.com/98927955/202890364-2761fa25-95ac-4b57-8362-dfed4f6c4d50.png)
**Sprint 3**
![image](https://user-images.githubusercontent.com/98927955/205497320-8d0e448f-384f-4509-aa8c-7d0ae2a3b54e.png)

Análisis:
* El consumo de memoria aumentó considerablemente a partir de la inclusión de las funcionalidades de crear album y agregar track
* El consumo de memoria sobrepaso los 256Mb que había sido el techo en el sprint 2, sin embargo su pico máximo fue de 270Mb
* Se observó alto consumo al momento de crear un álbum, principalmente en la utilidad del datepicker

#### java/kotlin allocations
**Sprint 2**
![image](https://user-images.githubusercontent.com/98927955/202890327-02f90887-c642-4045-92c3-51ad74d0d2f7.png)
**Sprint 3**
![image](https://user-images.githubusercontent.com/98927955/205497375-993ff1da-0470-4f14-b2a9-097d00fa05f0.png)

Análisis:
* En sintonía con el análisis de memoría general, se observan varios eventos del Garbage Collector en diferentes momentos de la navegación de la app
* La cantidad de elementos tuvo un crecimiento bastante alto, sin embargo, se observa que el profiler lo incrementa en el tiempo. Siendo que el Sprint 3 tiene dos funcionalidades de edición que consumen mucho más tiempo que las lecturas de información, se relaciona este número de manera proporcional

#### Energy
**Sprint 2**
![image](https://user-images.githubusercontent.com/98927955/202890369-2a9baa25-f941-4980-a30f-3cd500e6955b.png)
**Sprint 3**
![image](https://user-images.githubusercontent.com/98927955/205497434-918ae2fa-f1df-4166-b025-d7cfe386215e.png)

Análisis:
* El consumo de energía no sufrió cambios significativos
* Mantiene un bajo consumo de energía

### Desde dispositivo físico #2
* Características del dispositivo 

| Dispositivo                | API level         | Android version  |
|----------------------------|-------------------|------------------|
| Google Pixel 4A(5G)        | 31                |         13       |

* Resultados

#### Red

**Sprint 2**

_Connection View_
![imagen](https://user-images.githubusercontent.com/98656893/205517510-92ef3d05-18ea-4324-8cfc-93c01c106164.png)

_Thread view_
![imagen](https://user-images.githubusercontent.com/98656893/205517524-8ec72a53-56f1-4864-b03a-06d0417a02d6.png)

**Sprint 3**

_Connection View_
![imagen](https://user-images.githubusercontent.com/98656893/205518455-fa314906-c1b0-49d3-b7d0-f6294b3dea36.png)

_Thread view_
![imagen](https://user-images.githubusercontent.com/98656893/205518474-c648dc22-64d0-4285-9fb5-9426686a8694.png)

_Análisis de Red_

* El consumo de red se mantiene bajo en general, a excepción de picos puntuales presentes en ambas versiones.
* Las pocas diferencias se dan debido a la adición de nuevas funcionalidades que consumen recursos en red.

### CPU

**Sprint 2**
![imagen](https://user-images.githubusercontent.com/98656893/205517687-68e43f05-57aa-4428-b57c-ed22a84c7d58.png)

**Sprint 3**
![imagen](https://user-images.githubusercontent.com/98656893/205521951-93894f3d-ac98-470e-a0c5-aa7ee21c72d6.png)

_Análisis de CPU_

* El consumo medio de la app en ambas versiones se mantiene por debajo de 10%, con picos máximos cercanos a 25%.
* La cantidad de threads usados en ambas versiones se estabiliza cerca a los 50.

### Memoria

**Sprint 2**
![imagen](https://user-images.githubusercontent.com/98656893/205517761-e3f27707-b638-445b-b8ed-3fba0f93530f.png)

**Sprint 3**
![imagen](https://user-images.githubusercontent.com/98656893/205521085-1c11f5c5-6dd2-479b-a5dc-bce1ce12771b.png)

_Análisis de Memoria_

* Se nota un pequeño aumeto en la cantidad de memoria consumida por la aplicación.

### java/kotlin allocations

**Sprint 2**
![imagen](https://user-images.githubusercontent.com/98656893/205517829-624e2ed8-4f6b-47e0-9f43-dbd4467c3039.png)

**Sprint 3**
![imagen](https://user-images.githubusercontent.com/98656893/205521112-b6f8e143-ba34-4217-82ad-a9c31130cb1a.png)

_Análisis de java/kotlin allocations_

* Se puede identificar un aumeno claro en deallocations, que pasó de ser 0 en todos los items a tener items con hasta 16.000 deallocations.
* El garbage collector se ejecuta una vez más en el sprint 2 (2 ejecucuines) que en el sprint 3 (1 ejecución) a pesar que en el sprint 3 el consumo de memoria es un poco mayor.

### Energía

**Sprint 2**
![imagen](https://user-images.githubusercontent.com/98656893/205517882-330ddb94-24ef-4fb0-b0c2-ce1fdc6a7f53.png)

**Sprint 3**
![imagen](https://user-images.githubusercontent.com/98656893/205521142-7f4aa91f-0d7b-4ef6-b944-ce16b30c4ce9.png)

_Análisis de energía_

*En líneas generales, el consumo de energía se mantiene bajo, con algunos picos que llegan cerca al tope de "light", cabe anotar que estos picos son más frecentes para la versión del sprint 3.

## Conclusiones
* La inclusión de funcionalidades de CREATE a través de formularios, genera un impacto leve principalmente en energía y memoria, sin embargo no es un gran impacto en parte gracias a que se continuaron usando las microoptimizaciones aplicadas en el sprint 2.
* Los eventos relacionados a la manipulación de formularios y digitación, generan provocaron un mayor esfuerzo a la app
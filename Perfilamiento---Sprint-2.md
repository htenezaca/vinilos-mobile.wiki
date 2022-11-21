# Perfilamiento Sprint 2

Se realiza el perfilamiento a partir de las siguientes tres versiones:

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

#### Red
**Main**
![image](https://user-images.githubusercontent.com/98927955/202890645-1c3a344a-7b54-46b0-96b3-b7c31c5ac609.png)
**Antes**
![image](https://user-images.githubusercontent.com/98927955/202889572-79cd024b-61ed-46c8-9ad3-59ec4ceed416.png)
**Después**
![image](https://user-images.githubusercontent.com/98927955/202890146-cc5ab1fe-0442-4f8a-9f08-4ebd5212ff7e.png)

Análisis:
* Se observa un comportamiento similar en el consumo de red en los diferentes escenarios
* Sin embargo, el tráfico de red es reducido, por lo cual no se espera tener un cambio significativo con las micro-optimizaciones

#### CPU
**Main**
![image](https://user-images.githubusercontent.com/98927955/202890711-2ab50e94-c21b-4c39-87b7-de901adbabfb.png)
**Antes**
![image](https://user-images.githubusercontent.com/98927955/202889724-73efb57e-c6dc-42bc-ab88-4df0d6cdc3a2.png)
**Después**
![image](https://user-images.githubusercontent.com/98927955/202890220-8430b560-7ee9-44ed-9641-33b0644c93d5.png)

Análisis:
* Frente a main, el número de hilos se redujo significativamente, de 72 a 50 
* Entre antes y después hay un comportamiento similar respecto al uso de cpu, no se evidencian cambios significativos
* Sin embargo, el consumo de cpu de la app es muy bajo, alrededor del 40% en su pico más alto, con tendencia entre el 5% y 10%, y el consumo de cpu de otros procesos llega a un pico de aproximadamente del 90% al inicio (que relacionamos a la carga generada por el perfilador), sin embargo en adelante el consumo de cpu es mínimo como la app
* Por lo anterior, interpretamos que el consumo de cpu por parte de la app es óptimo, por lo cual no se espera tener cambios significativos con las micro-optimizaciones

#### Memoria
**Main**
![image](https://user-images.githubusercontent.com/98927955/202890749-ff4b763e-26ab-4bb0-bb55-8de21b761d47.png)
**Antes**
![image](https://user-images.githubusercontent.com/98927955/202889752-a332a0e1-2c27-488c-bf48-86dd3c7c7347.png)
**Después**
![image](https://user-images.githubusercontent.com/98927955/202890364-2761fa25-95ac-4b57-8362-dfed4f6c4d50.png)

Análisis:
* El consumo de memoria de main y antes es similar, por lo que al implementar las nuevas funcionalidades el consumo de memoria permaneció en el mismo nivel
* El consumo de memoria de antes vs después, refleja una reducción gráfica significativa del consumo de memoria. Se observa que la línea punteada superior que sirve como límite está en 256MB en ambos casos, evidenciando que antes había una tendencia cercana al límite de los 256MB, sin embargo después, se observa una tendencia más alejada de los 256MB, aproximadamente rondando los 200Mb
* Se observa una reducción de casi 50Mb, que representa una reducción de casi un 20% respecto a antes

#### java/kotlin allocations
**Main**
![image](https://user-images.githubusercontent.com/98927955/202890796-3f0c2cb0-800b-494d-b0af-ef6535d19d5d.png)
**Antes**
![image](https://user-images.githubusercontent.com/98927955/202889890-0e24e089-168d-4106-a239-761011836738.png)
**Después**
![image](https://user-images.githubusercontent.com/98927955/202890327-02f90887-c642-4045-92c3-51ad74d0d2f7.png)

Análisis:
* Se observa un comportamiento similar en los tres casos
* No se observan diferencias significativas en la distribución de allocations, ni en el orden de los elementos que tienen mayor cantidad de asignaciones
* Se observa una oportunidad para analizar en mayor detalle en la siguiente iteración e identificar nuevos candidatos de micro-optimización 

#### Energy
**Main**
![image](https://user-images.githubusercontent.com/98927955/202890823-21f403be-71c4-402d-8834-d0c227f0eb46.png)
**Antes**
![image](https://user-images.githubusercontent.com/98927955/202889920-d19175ce-2adb-4c71-ada8-2a84ff4a33d1.png)
**Después**
![image](https://user-images.githubusercontent.com/98927955/202890369-2a9baa25-f941-4980-a30f-3cd500e6955b.png)

Análisis:
* Se observa una reducción significativa del consumo de energía frente al sprint anterior
* Entre antes y después se observa un comportamiento similar del consumo de energía, pico alto al inicio con un rápido descenso y una constante de consumo bajo de energía
* No se identifican diferencias significativas en el consumo de energía entre antes y después
* Sin embargo, el consumo de energía es muy bajo, por lo cual interpretamos como una app óptima en consumo de energía, por lo cual no se esperan reducciones significativas

## Conclusiones
* La aplicación presenta un desempeño óptimo frente al consumo de red, cpu y energía
* El comportamiento óptimo en red, cpu y energía, limita identificar cambios significativos en el desempeño al aplicar Micro-optimizaciones, lo cual no indica que las Micro-optimizaciones no sean efectivas, solo que la ventana de oportunidad es reducida en estos aspectos
* El consumo de memoria es el aspecto que refleja los valores más altos de consumo de la app, por lo cual es el aspecto donde se observó mayor reducción de consumo después de aplicar las Micro-optimizaciones
* La memoria y los allocations, son los aspectos candidatos a guiar las próximas Micro-optimizaciones de mayor prioridad

## Perfilamiento desde dispositivo físico

[perfilamiento_dispositivoFisico.pdf](https://github.com/htenezaca/vinilos-mobile/files/10051035/perfilamiento_dispositivoFisico.pdf)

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
**Main**
![image](https://user-images.githubusercontent.com/98656582/202936576-8846afbc-aaec-437c-a053-fb28e82bd72e.png)
![image](https://user-images.githubusercontent.com/98656582/202936614-bb7a24ea-d14e-48bd-a437-81b945a57831.png)

**Antes**
![image](https://user-images.githubusercontent.com/98656582/202936637-7d3b4e19-d247-4e61-9d33-635d86c6b8df.png)
![image](https://user-images.githubusercontent.com/98656582/202936645-bb197e27-0cf7-463c-8580-0614ea65a2e6.png)

**Después**
![image](https://user-images.githubusercontent.com/98656582/202936658-7452b376-7d55-4432-8d0e-455eddb73e3f.png)
![image](https://user-images.githubusercontent.com/98656582/202936680-a29a1cd8-9ac8-4269-9d2a-16e06440bd16.png)

Análisis:

- Se identifica un comportamiento similar en el consumo de red en los dos últimos escenarios el pico más grande bordea los 12KB/s mientras que,
- En el primer escenario, el pico más alto llega a 2,5KB/s
- Después de analizar estos picos y dejándolos de lado podemos decir que el comportamiento es similar en los tres escenarios

#### CPU
**Main**
![image](https://user-images.githubusercontent.com/98656582/202936738-f92837ca-1262-4497-b32b-3c3619959d9c.png)

**Antes**
![image](https://user-images.githubusercontent.com/98656582/202936750-03dd89fa-3d16-4c5b-ace5-8c2d91ad8216.png)

**Después**
![image](https://user-images.githubusercontent.com/98656582/202936770-4070fe08-44b3-4901-bdbd-ac7063a310bc.png)


Análisis:
- Sobre el porcentaje de CPU que ocupa la app, se visualiza que en el primer escenario llega hasta 8% mientras que en las dos escenarios siguientes el consumo de CPU se mantiene en 3%.
- Respecto al número de threads existe una disminución en el segundo y tercer escenario de un valor 12 threads respecto al primero el cual se establece en un valor de 62 threads.
- Mediante las micro optimizaciones no se tiene cambios en el uso de CPU

#### Memoria
**Main**
![image](https://user-images.githubusercontent.com/98656582/202936877-5b5af15e-8081-4d1d-9b98-7a1c1e658389.png)

**Antes**
![image](https://user-images.githubusercontent.com/98656582/202936883-7e183971-61c8-40bb-9294-2237881015f7.png)

**Después**
![image](https://user-images.githubusercontent.com/98656582/202936889-09a6dd4b-0471-4844-8c2f-64ff53303d9e.png)

Análisis:
- Tal vez este sea el hito más importante dentro de las micro-optimizaciones, ya que si comparamos el segundo y tercer escenario hay una disminución de 199,2 MB a 174,3 MB, al rededor 25 MB.
- No es propicio comparar el segundo y el primer escenario ya que en el segundo escenario se encuentran implementadas mas funcionalidades.

#### java/kotlin allocations
**Main**
![image](https://user-images.githubusercontent.com/98656582/202936915-006374aa-d6ac-45a7-b6d4-99634a0d767e.png)
![image](https://user-images.githubusercontent.com/98656582/202936931-946266c5-a77c-49da-bc37-532c36c6fdf2.png)

**Antes**
![image](https://user-images.githubusercontent.com/98656582/202936941-909de9db-88d8-4ce4-b1a6-262dbf60b2a6.png)
![image](https://user-images.githubusercontent.com/98656582/202936960-39e7c46e-5024-46ed-83af-157cb0f7fac2.png)


**Después**
![image](https://user-images.githubusercontent.com/98656582/202936965-0ceae951-fb38-45d2-a3d9-59b9c4c33bfa.png)
![image](https://user-images.githubusercontent.com/98656582/202936975-da0402fd-aadb-4064-967e-9347d19303c1.png)


Análisis:
- Se observa que en los tres escenarios se ejecutan dos veces los garbage collector.
- El análisis que cabe dentro de este apartado es la diferencia de consumo en allocations entre el segundo y tercer escenario en la parte del código con un valor de 3MB entre estos dos, los otros apartados pudieron sufrir sesgos así que no sería justo una comparación a diferencia de que si se realizaron micro optimizaciones y eso afecta directamente al código.

#### Energy
**Main**
![image](https://user-images.githubusercontent.com/98656582/202936990-cdcefeea-161b-401c-b26f-c61b2fcac7a6.png)

**Antes**
![image](https://user-images.githubusercontent.com/98656582/202937002-b053ba90-8753-4c11-85b8-c4897372b663.png)

**Después**
![image](https://user-images.githubusercontent.com/98656582/202937013-ab2c2ad8-1d98-47c0-8ff9-77cde2fc305b.png)


Análisis:
- Se observa una reducción significativa del consumo de energía entre el segundo y tercer escenario
- Entre el primer escenario y el segundo se observa un comportamiento similar del consumo de energía, pico alto al inicio con un rápido descenso y una constante de consumo bajo de energía
- Sin embargo, el consumo de energía es muy bajo, no pasa del nivel *Light*

**Conclusiones**

- La aplicación presenta un desempeño óptimo frente al consumo de red, cpu y energía
- Las micro-optimizaciones tiene un efecto directo y significativo especialmente en el uso de memoria.
- Las micro-optimizaciones no tuvieron efecto directo en el uso de CPU como lo hubiéramos esperado.
- Las corrutinas tienen impacto en el uso de CPU que hace la aplicación

### Desde dispositivo físico #2
* Características del dispositivo 

| Dispositivo                | API level         | Android version  |
|----------------------------|-------------------|------------------|
| Google Pixel 4a (5G)       | 31                |        13        |


* Resultados

#### Red
**Main**
![imagen](https://user-images.githubusercontent.com/98656893/202944458-ec1dd094-407a-4deb-a5e4-8794ef630bb0.png)

**Antes**
![imagen](https://user-images.githubusercontent.com/98656893/202944484-a697ae84-8b57-4d3a-958c-4a0e3b27a28c.png)

**Después**
![imagen](https://user-images.githubusercontent.com/98656893/202944493-065fdd65-cb70-49b8-94ae-671bc56cbd74.png)

Análisis:

- Se identifica un comportamiento similar en el consumo de red en los dos últimos escenarios el pico más grande bordea los 12KB/s mientras que,
- En el primer escenario, el pico más alto llega a 2,5KB/s
- Después de analizar estos picos y dejándolos de lado podemos decir que el comportamiento es similar en los tres escenarios

#### CPU
**Main**
![image](https://user-images.githubusercontent.com/98656582/202936738-f92837ca-1262-4497-b32b-3c3619959d9c.png)

**Antes**
![image](https://user-images.githubusercontent.com/98656582/202936750-03dd89fa-3d16-4c5b-ace5-8c2d91ad8216.png)

**Después**
![image](https://user-images.githubusercontent.com/98656582/202936770-4070fe08-44b3-4901-bdbd-ac7063a310bc.png)


Análisis:
- Sobre el porcentaje de CPU que ocupa la app, se visualiza que en el primer escenario llega hasta 8% mientras que en las dos escenarios siguientes el consumo de CPU se mantiene en 3%.
- Respecto al número de threads existe una disminución en el segundo y tercer escenario de un valor 12 threads respecto al primero el cual se establece en un valor de 62 threads.
- Mediante las micro optimizaciones no se tiene cambios en el uso de CPU

#### Memoria
**Main**
![image](https://user-images.githubusercontent.com/98656582/202936877-5b5af15e-8081-4d1d-9b98-7a1c1e658389.png)

**Antes**
![image](https://user-images.githubusercontent.com/98656582/202936883-7e183971-61c8-40bb-9294-2237881015f7.png)

**Después**
![image](https://user-images.githubusercontent.com/98656582/202936889-09a6dd4b-0471-4844-8c2f-64ff53303d9e.png)

Análisis:
- Tal vez este sea el hito más importante dentro de las micro-optimizaciones, ya que si comparamos el segundo y tercer escenario hay una disminución de 199,2 MB a 174,3 MB, al rededor 25 MB.
- No es propicio comparar el segundo y el primer escenario ya que en el segundo escenario se encuentran implementadas mas funcionalidades.

#### java/kotlin allocations
**Main**
![image](https://user-images.githubusercontent.com/98656582/202936915-006374aa-d6ac-45a7-b6d4-99634a0d767e.png)
![image](https://user-images.githubusercontent.com/98656582/202936931-946266c5-a77c-49da-bc37-532c36c6fdf2.png)

**Antes**
![image](https://user-images.githubusercontent.com/98656582/202936941-909de9db-88d8-4ce4-b1a6-262dbf60b2a6.png)
![image](https://user-images.githubusercontent.com/98656582/202936960-39e7c46e-5024-46ed-83af-157cb0f7fac2.png)


**Después**
![image](https://user-images.githubusercontent.com/98656582/202936965-0ceae951-fb38-45d2-a3d9-59b9c4c33bfa.png)
![image](https://user-images.githubusercontent.com/98656582/202936975-da0402fd-aadb-4064-967e-9347d19303c1.png)


Análisis:
- Se observa que en los tres escenarios se ejecutan dos veces los garbage collector.
- El análisis que cabe dentro de este apartado es la diferencia de consumo en allocations entre el segundo y tercer escenario en la parte del código con un valor de 3MB entre estos dos, los otros apartados pudieron sufrir sesgos así que no sería justo una comparación a diferencia de que si se realizaron micro optimizaciones y eso afecta directamente al código.

#### Energy
**Main**
![image](https://user-images.githubusercontent.com/98656582/202936990-cdcefeea-161b-401c-b26f-c61b2fcac7a6.png)

**Antes**
![image](https://user-images.githubusercontent.com/98656582/202937002-b053ba90-8753-4c11-85b8-c4897372b663.png)

**Después**
![image](https://user-images.githubusercontent.com/98656582/202937013-ab2c2ad8-1d98-47c0-8ff9-77cde2fc305b.png)


Análisis:
- Se observa una reducción significativa del consumo de energía entre el segundo y tercer escenario
- Entre el primer escenario y el segundo se observa un comportamiento similar del consumo de energía, pico alto al inicio con un rápido descenso y una constante de consumo bajo de energía
- Sin embargo, el consumo de energía es muy bajo, no pasa del nivel *Light*

**Conclusiones**

- La aplicación presenta un desempeño óptimo frente al consumo de red, cpu y energía
- Las micro-optimizaciones tiene un efecto directo y significativo especialmente en el uso de memoria.
- Las micro-optimizaciones no tuvieron efecto directo en el uso de CPU como lo hubiéramos esperado.
- Las corrutinas tienen impacto en el uso de CPU que hace la aplicación
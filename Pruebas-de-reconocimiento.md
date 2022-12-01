# Pruebas de reconocimiento

## Monkey

### Contexto

Se realizan pruebas de reconocimiento a través de la herramienta "adb shell monkey" con el objetivo de identificar fallas en el funcionamiento de la app al exponerla ante diferentes eventos aleatorios como eventos táctiles, de movimiento, de bola de seguimiento, de navegación, de sistema, pulsaciones de teclas, entre otros 

### Procedimiento

* sincronizar la rama del repositorio que contiene el código a testear. En este caso se selecciona la rama "develop" vigente
* sincronizar Gradle
* generar apk: Build / Build Bundle(s)/APK(s) / Build APK(s)
* clic en el link _locate_ del mensaje de finalización para ubicar el APK generado
* abrir pestaña _Terminal_ en _Android Studio_
* ir a la ruta donde se ubica el APK
* confirmar conexión con el dispositivo físico o emulador

  `adb devices`

* instalar APK en el dispositivo

  `adb install app-debug.apk`

* ejecutar prueba básica de monkey
  
  `adb shell monkey -p com.example.vinilos_mobile -v 100`

* confirmar la correcta ejecución

### Versión de prueba

* Aplicación: vinilos-mobile
* Rama: develop
* Commit: a91e1be _a91e1be086d68e3b7cca373a13b7cb3e17620a19_

### Tests ejecutados

Test  | Descripción  | Comando  | Resultado  | Fixs detectados  | Video  |
------|--------------|----------|------------|------------------|--------|
10.000 eventos  | - ejecución masiva de 10.000 eventos <br>- verbosidad alta <br>- 5 milisegundos entre eventos  | `adb.exe shell monkey -p com.example.vinilos_mobile --throttle 5 --monitor-native-crashes --kill-process-after-error -v -v 10000` | el consumo masivo del back en heroku genera un bloqueo en el dispositivo, generando indisponibilidad de la url del back, por lo cual se genera el error **Unable to resolve host "vinilos-backend.herokuapp.com"**  | [fix-89](https://github.com/htenezaca/vinilos-mobile/issues/89) | [monkey-1](https://uniandes-my.sharepoint.com/:v:/g/personal/r_lugoq_uniandes_edu_co/EcpGsx6B9Z9Dnup6oHs-oKgB3r7sRWCFYF1K837m2IKe4A?e=vILZzA) |
1.000 eventos  | - ejecución masiva de 1.000 eventos <br>- verbosidad alta <br>- 50 milisegundos entre eventos  | `adb.exe shell monkey -p com.example.vinilos_mobile --throttle 50 --monitor-native-crashes --kill-process-after-error -v -v 1000` | - el proceso logra finalizar satisfactoriamente <br>- los milisegundos agregados permiten evidenciar globalmente el recorrido del monkey <br>- no se detectan fix |  | [monkey-2](https://uniandes-my.sharepoint.com/:v:/g/personal/r_lugoq_uniandes_edu_co/EQvV-TXauG1MmBlvuW9wAAYB5od03J51qRBDwUZtWm113g?e=8PcOa7) |
1.000 eventos  | - ejecución masiva de 1.000 eventos <br>- verbosidad normal <br>- 50 milisegundos entre eventos  | `adb.exe shell monkey -p com.example.vinilos_mobile --throttle 50 --monitor-native-crashes --kill-process-after-error -v 1000` | - el proceso logra finalizar satisfactoriamente <br>- los milisegundos agregados permiten evidenciar globalmente el recorrido del monkey <br>- no se detectan fix <br>- se identifica que es recomendable cerrar la aplicación al iniciar cada nueva prueba, para tener un punto de partida conocido al momento de obtener un fix y una semilla |  | [monkey-3](https://uniandes-my.sharepoint.com/:v:/g/personal/r_lugoq_uniandes_edu_co/ERmSXZdhsFdGiCDOQ5U5ZCEBnm1m33QjL72O_h1f4tbtJA?e=Zg072J) |
10.000 eventos en ciclos de 1.000 | - ejecución masiva de 10.000 eventos en ciclos de 1.000 para evitar el bloqueo de heroku <br>- verbosidad normal <br>- 5 milisegundos entre eventos <br>- se incluye un comando adb para cerrar la aplicación al inicio de cada ciclo, garantizando un punto de inicio conocido  | `for ($i = 0; $i -lt 10; $i++) { adb.exe shell monkey -p com.example.vinilos_mobile --throttle 5 --monitor-native-crashes --kill-process-after-error -v 1000; adb.exe shell am force-stop com.example.vinilos_mobile }` | - los milisegundos configurados permiten la ejecución del monkey de manera eficiente <br>- se detecta error en el paquete 'com.breel.wallpapers' el cual es un paquete diferente al objetivo de la prueba <br>- se evidencia un alto porcentaje visual de eventos fuera de la aplicación | [fix-88](https://github.com/htenezaca/vinilos-mobile/issues/88) <br>[fix-90](https://github.com/htenezaca/vinilos-mobile/issues/90) | [monkey-4](https://uniandes-my.sharepoint.com/:v:/g/personal/r_lugoq_uniandes_edu_co/EQGTNBHUIQRJjZMfZtFhWpcB_YDRIqtbyu8F_KFMt_xDAA?e=qKoZ2Q) |
10.000 eventos en ciclos de 1.000 con porcentaje de eventos personalizados | - ejecución masiva de 10.000 eventos en ciclos de 1.000 para evitar el bloqueo de heroku <br>- verbosidad normal <br>- 5 milisegundos entre eventos <br>- se incluye un comando adb para cerrar la aplicación al inicio de cada ciclo, garantizando un punto de inicio conocido <br>- personalización en el porcentaje de eventos, priorizando los que tienen mayor relación con la aplicación (eventos táctiles [20%], movimiento [20%], trackball [15%], navegación [15%])  | `for ($i = 0; $i -lt 10; $i++) { adb.exe shell monkey -p com.example.vinilos_mobile --throttle 5 --pct-touch 20 --pct-motion 20 --pct-trackball 15 --pct-nav 15 --pct-majornav 10 --pct-app switch 10 --pct-syskeys 5 --pct-anyevent 5 --monitor-native-crashes --kill-process-after-error -v 1000` }  | - los milisegundos configurados permiten la ejecución del monkey de manera eficiente <br>- la priorización establecida evidencia mayor tasa de eventos dentro de la aplicación <br>- el proceso finaliza satisfactoriamente sin errores | | [monkey-5](https://uniandes-my.sharepoint.com/:v:/g/personal/r_lugoq_uniandes_edu_co/ET6AmgiR1T9Aulvha6FWjDYBqx3MHCxDTneAcCE_x3HXmg?e=hVYOlH) |

### Workaronds
* el bloqueo de heroku ante la masividad de peticiones ocurre a nivel del dispositivo, generando bloqueo posteriormente incluso al realizar navegación manual de la app. El workaround es crear un nuevo device en el emulador
* el workaround para lograr generar gran cantidad de eventos (ej: 10.000) es lanzar un ciclo de peticiones con menor cantidad de eventos (ej: 10 ciclos de 1.000 eventos c/u)

### Análisis y conclusiones

* en etapa de reconocimiento y exploración, es importante considerar los siguientes puntos para procurar la replicabilidad de los errores detectados, con el objetivo de lograr validar su correcto funcionamiento posteriormente a su solución:
  * versión de la app: rama y commit de prueba
  * iniciar cada prueba con un estado de app conocido, ya que al realizarlo de manera secuencial el punto de inicio podría ser desconocido y de esa forma la semilla no tendría la utilidad esperada
  * mitigar factores externos como latencia o disponibilidad de la red
  * procurar la disponibilidad de recursos externos, como la API del back, ante peticiones masivas
  * procurar replicar estado de recursos de disco o memoria
* consideraciones del comando `adb shell monkey`
  * el parámetro `-p` indica el paquete a evaluar para evitar que por aleatoriedad se generen eventos fuera de la aplicación, sin embargo, se evidenció que por defecto el monkey tiende a generar eventos que exploran fuera de la aplicación, tardando en regresar a la misma, por lo cual se recomienda el uso del comando complementándolo con estrategias adicionales
  * el parámetro `-v` genera mayor verbosidad (detalle) del proceso. Para las pruebas realizadas no se observó una diferencia significativa o relevante para el análisis. Posiblemente al analizar un error en particular tenga mayor utilidad
  * el parámetro `--throttle` indica el tiempo de delay en milisegundos entre eventos. Este tiempo es de mucha utilidad cuando se desea personalizar la velocidad de la prueba, o evidenciar el comportamiento de la app durante la prueba
  * los parámetros `--pct-***` son muy útiles para personalizar los eventos de acuerdo al funcionamiento de la app ya que permite direccionar la prueba hacia los eventos que tienen mayor probabilidad de ocurrencia y que pueden impactar en la app, sin descartar otros eventos que en teoría no afectan su funcionamiento 
* consideraciones en fix detectados
  * es importante analizar los resultados para identificar en que paquete se genera y si tiene o no afectación en la app puesta a prueba, ya que por la aleatoriedad de monkey, pueden detectarse errores que no son propios de la app
  * respecto a la capacidad del back para soportar peticiones masivas, se tienen dos puntos de vista
  * desde la perspectiva de lograr obtener resultados replicables, es relevante que el back soporte la masividad de peticiones ocasionadas por monkeys, ya que factores como límites de concurrencia, o máximos de peticiones por minuto, entre otros, pueden reducir la posibilidad de replicar un error
  * desde la perspectiva del uso de la app, una falla inesperada del back genera una excepción que la app debe administrar para brindar información al usuario, y procurar una buena experiencia aún en estos casos

## Firebase

### Contexto 

Se realizan pruebas de reconocimiento a través de la herramienta "firebase" de Gooble con el objetivo de identificar fallas en el funcionamiento de la app al exponerla ante diferentes eventos aleatorios 

### Procedimiento

* crear proyecto en TestLab
* cargar apk generado
* seleccionar dispositivos de prueba

### Versión de prueba

* Aplicación: vinilos-mobile
* Rama: develop
* Commit: a91e1be _a91e1be086d68e3b7cca373a13b7cb3e17620a19_
* Artefacto de prueba: apk
* Dispositivos seleccionados:
  * Pixel 5, nivel de API 30
  * Nexus 6, virtual, nivel de API 22
  * Pixel 7 Pro, nivel de API 33
  * SM-F926UI, nivel de API 31

### Tests ejecutados

| Dispositivo   | Nivel de API        | Objetivo de la prueba                                        | Resultado                             | Fix | Video | 
|---------------|---------------------|--------------------------------------------------------------|---------------------------------------|--|--|  
| Pixel 5       | 30                  | Dispositivo default en Firebase                              | Correcto + hallazgos de accesibilidad (2 advertencias, 6 problemas menores, 2 sugerencias) | [fix-91](https://github.com/htenezaca/vinilos-mobile/issues/91) | [link video](https://uniandes-my.sharepoint.com/:v:/g/personal/r_lugoq_uniandes_edu_co/ESRuScDHaixOsnqTg48ruuoB0zVyuVYMXgS-KK_5VIhHHw?e=yE9nyo) | 
| Nexus 6       | 22 (Lollipop)       | Comprobar funcionamiento en la versión mínima esperada       | Error al ingresar como coleccionista  | [fix-92](https://github.com/htenezaca/vinilos-mobile/issues/92) | [link video](https://uniandes-my.sharepoint.com/:v:/g/personal/r_lugoq_uniandes_edu_co/EUVQ-aAVtWxHtRvHnVcd400B9pfuV0-agztRo8R0FjZ8Ag?e=KDwRLu) |
| Pixel 7 Pro   | 33 (última versión) | Comprobar funcionamiento en la versión más reciente          | Correcto + hallazgos de accesibilidad (2 advertencias, 13 problemas menores, 3 sugerencias) | [fix-93](https://github.com/htenezaca/vinilos-mobile/issues/93) | [link video](https://uniandes-my.sharepoint.com/:v:/g/personal/r_lugoq_uniandes_edu_co/EWWA7pKkk1tLjyI14HP9rxcB_jQR03G8merF4pojLRTO9g?e=MSUQeo) |
| SM-F926UI     | 30                  | Comprobar funcionamiento en dispositivo con doble pantalla   | Correcto + hallazgos de accesibilidad (2 advertencias, 11 problemas menores) | [fix-93](https://github.com/htenezaca/vinilos-mobile/issues/94) | [link video](https://uniandes-my.sharepoint.com/:v:/g/personal/r_lugoq_uniandes_edu_co/ETUaZEaWK4dLpIX59_G3DmkBqhhgv81et8aMvyh9e-S7_A?e=H126Fy) |

#### Resultados 

![image](https://user-images.githubusercontent.com/98927955/205169781-9f1cd554-e0db-4ee5-bd33-c7cb557327b3.png)

![image](https://user-images.githubusercontent.com/98927955/205171044-ed88ea69-1952-43e6-83e4-00d20cf37875.png)

#### Ejemplo de resultado en Pixel 5 (default Firebase)

![image](https://user-images.githubusercontent.com/98927955/205159666-4de5e224-f123-483c-8547-75a47e881e9d.png)

* clúster de dispositivos 

![image](https://user-images.githubusercontent.com/98927955/205160216-f4e8d179-9e07-4b0a-9d65-30b21edbe60e.png)

* imagenes de dispositivo 1

![image](https://user-images.githubusercontent.com/98927955/205159972-63f488ad-d1d3-41bd-812f-71a9ea15e1fc.png)

* resultados

![image](https://user-images.githubusercontent.com/98927955/205160508-3fc1e5f3-693a-4bee-ae02-f6c38a2878cb.png)

* rendimiento

![image](https://user-images.githubusercontent.com/98927955/205161180-46bfa6c2-dac6-4035-b76c-e219fbca24bc.png)
![image](https://user-images.githubusercontent.com/98927955/205161243-28282e01-86bd-40cd-8fd7-f9aceab2e474.png)

* accesibilidad

![image](https://user-images.githubusercontent.com/98927955/205161361-7925e727-f313-412e-ba3a-3fe0e205bc46.png)

![image](https://user-images.githubusercontent.com/98927955/205161625-ea8d72df-0109-40d3-8e8e-ae5553e4c62a.png)

ejemplo de detalle 

![image](https://user-images.githubusercontent.com/98927955/205162513-8a85790a-4629-410f-b371-a830f4848396.png)

* resultados en bucket

[bucket Cloud Storage](https://console.cloud.google.com/storage/browser/test-lab-mkit9x1amp5k6-nn7r1j4k27zi4/web-build_20221201_h0e2/redfin-30-en_US-portrait;tab=objects?authuser=0&prefix=&forceOnObjectsSortingFiltering=false)

### Análisis y conclusiones

* Firebase contiene una amplia gama de dispositivos que facilitan la oportunidad de probar la app en diferentes contextos de dispositivos físicos/virtuales, con diferentes características técnicas, múltiples niveles de API, y con posibilidad de personalización de la prueba
* El comportamiento de la app en general fue satisfactorio en el flujo **visitante** el cual corresponde a las historias de usuario desarrolladas a la fecha, las pruebas fueron satisfactorias en los 3 dispositivos
* El flujo de error que arrojó uno de los dispositivos se generó al ingresar como coleccionista, en donde se debe corregir el control de errores
* En términos de accesibilidad los resultados fueron similares, con algunas particularidades como:
  * En la versión mínima Lollipop el comportamiento fue similar al API 30
  * El API 33 (más reciente) fue el que tuvo un comportamiento extraño en el color de fondo de la app, ya que lo dejó en negro y no en blanco, generando así la mayor cantidad de problemas menores por tema de contraste
  * las advertencias indican validar tamaño de objetos táctiles y etiquetas de contenido
  * los problemas menores están asociados a contraste bajo
  * las sugerencias están asociadas a etiquetas de contenido y a textView con tamaño fijo
* El rendimiento en todos los dispositivos fue muy similar y acorde al perfilamiento
* En dispositivos donde se amplia la pantalla, debe contemplarse la adaptación de la app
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

### tests ejecutados

Test  | Descripción  | Comando  | Resultado  | Fixs detectados  | Video  |
------|--------------|----------|------------|------------------|--------|
10.000 eventos  | - ejecución masiva de 10.000 eventos <br>- verbosidad alta <br>- 5 milisegundos entre eventos  | `adb.exe shell monkey -p com.example.vinilos_mobile --throttle 5 --monitor-native-crashes --kill-process-after-error -v -v 10000` | el consumo masivo del back en heroku genera un bloqueo en el dispositivo, generando indisponibilidad de la url del back, por lo cual se genera el error **Unable to resolve host "vinilos-backend.herokuapp.com"**  | [fix-89](https://github.com/htenezaca/vinilos-mobile/issues/89) | [monkey-1](https://uniandes-my.sharepoint.com/:v:/g/personal/r_lugoq_uniandes_edu_co/EcpGsx6B9Z9Dnup6oHs-oKgB3r7sRWCFYF1K837m2IKe4A?e=vILZzA) |
1.000 eventos  | - ejecución masiva de 1.000 eventos <br>- verbosidad alta <br>- 50 milisegundos entre eventos  | `adb.exe shell monkey -p com.example.vinilos_mobile --throttle 50 --monitor-native-crashes --kill-process-after-error -v -v 1000` | - el proceso logra finalizar satisfactoriamente <br>- los milisegundos agregados permiten evidenciar globalmente el recorrido del monkey <br>- no se detectan fix |  | [monkey-2](https://uniandes-my.sharepoint.com/:v:/g/personal/r_lugoq_uniandes_edu_co/EQvV-TXauG1MmBlvuW9wAAYB5od03J51qRBDwUZtWm113g?e=8PcOa7) |
1.000 eventos  | - ejecución masiva de 1.000 eventos <br>- verbosidad normal <br>- 50 milisegundos entre eventos  | `adb.exe shell monkey -p com.example.vinilos_mobile --throttle 50 --monitor-native-crashes --kill-process-after-error -v 1000` | - el proceso logra finalizar satisfactoriamente <br>- los milisegundos agregados permiten evidenciar globalmente el recorrido del monkey <br>- no se detectan fix <br>- se identifica que es recomendable cerrar la aplicación al iniciar cada nueva prueba, para tener un punto de partida conocido al momento de obtener un fix y una semilla |  | [monkey-3](https://uniandes-my.sharepoint.com/:v:/g/personal/r_lugoq_uniandes_edu_co/ERmSXZdhsFdGiCDOQ5U5ZCEBnm1m33QjL72O_h1f4tbtJA?e=Zg072J) |
10.000 eventos en ciclos de 1.000 | - ejecución masiva de 10.000 eventos en ciclos de 1.000 para evitar el bloqueo de heroku <br>- verbosidad normal <br>- 5 milisegundos entre eventos <br>- se incluye un comando adb para cerrar la aplicación al inicio de cada ciclo, garantizando un punto de inicio conocido  | `for ($i = 0; $i -lt 10; $i++) { adb.exe shell monkey -p com.example.vinilos_mobile --throttle 5 --monitor-native-crashes --kill-process-after-error -v 1000; adb.exe shell am force-stop com.example.vinilos_mobile }` | - los milisegundos configurados permiten la ejecución del monkey de manera eficiente <br>- se detecta error en el paquete 'com.breel.wallpapers' el cual es un paquete diferente al objetivo de la prueba <br>- se evidencia un alto porcentaje visual de eventos fuera de la aplicación | [fix-88](https://github.com/htenezaca/vinilos-mobile/issues/88) <br>[fix-90](https://github.com/htenezaca/vinilos-mobile/issues/90) | [monkey-4](https://uniandes-my.sharepoint.com/:v:/g/personal/r_lugoq_uniandes_edu_co/EQGTNBHUIQRJjZMfZtFhWpcB_YDRIqtbyu8F_KFMt_xDAA?e=qKoZ2Q) |
10000 eventos en ciclos de 1000 con porcentaje de eventos personalizados | - ejecución masiva de 10.000 eventos en ciclos de 1.000 para evitar el bloqueo de heroku <br>- verbosidad normal <br>- 5 milisegundos entre eventos <br>- se incluye un comando adb para cerrar la aplicación al inicio de cada ciclo, garantizando un punto de inicio conocido <br>- personalización en el porcentaje de eventos, priorizando los que tienen mayor relación con la aplicación (eventos táctiles [20%], movimiento [20%], trackball [15%], navegación [15%])  | `for ($i = 0; $i -lt 10; $i++) { adb.exe shell monkey -p com.example.vinilos_mobile --throttle 5 --pct-touch 20 --pct-motion 20 --pct-trackball 15 --pct-nav 15 --pct-majornav 10 --pct-app switch 10 --pct-syskeys 5 --pct-anyevent 5 --monitor-native-crashes --kill-process-after-error -v 1000` }  | - los milisegundos configurados permiten la ejecución del monkey de manera eficiente <br>- la priorización establecida evidencia mayor tasa de eventos dentro de la aplicación <br>- el proceso finaliza satisfactoriamente sin errores | | [monkey-5](https://uniandes-my.sharepoint.com/:v:/g/personal/r_lugoq_uniandes_edu_co/ET6AmgiR1T9Aulvha6FWjDYBqx3MHCxDTneAcCE_x3HXmg?e=hVYOlH) |



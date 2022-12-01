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





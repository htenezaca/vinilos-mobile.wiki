# Accesibilidad
La estrategia es iniciar con la implementación de características de accesibilidad a las HU construidas en los sprints anteriores, para que a través de los hallazgos se construyan las HU planificadas para este sprint ya con la incorporación de las buenas prácticas para favorecer la accesibilidad. 
Se han realizado modificaciones a partir de los hallazgos y sugerencias realizadas mediante el uso de herramientas como:
- [Accesibility Scanner](https://play.google.com/store/apps/details?id=com.google.android.apps.accessibility.auditor&hl=en&gl=US)
- [TalkBack](https://support.google.com/accessibility/android/answer/6283677?hl=es-419)
- [Android Lint](https://developer.android.com/studio/write/lint?hl=es-419)

## Estado previo a la incorporación de las prácticas para favorecer a la accesibilidad.
Estos datos serán tomados de la rama Main en el momento que se creó el release de la entrega del sprint 2. 

### Resultados de la Herramienta Accesibility Scanner
Si bien el estado anterior de la aplicación ya contaba con una intención fuerte de mantener buena visibilidad, contraste, fuente vectorizada, buenas prácticas en el diseño de los layouts, no fue hasta ejecutar 

**Reporte 1**
A continuación tienes una lista de elementos que puedes retocar para mejorar la accesibilidad de vinilos-mobile. Cada elemento se corresponde con un área contorneada de la captura de pantalla adjunta.

_Contraste de la imagen_
com.example.vinilos_mobile:id/imageWelcomeView
La relación de contraste de la imagen es 2,77. Esta relación se basa en un color de primer plano estimado de #FF6F34 y un color de fondo estimado de #FFFFFF. ¿Por qué no aumentas esta relación a 3,00 o a un valor superior?

_Contraste del texto_
com.example.vinilos_mobile:id/userIsGuestButton
La relación de contraste del texto del elemento es 2,82. Esta cifra se basa en un color de primer plano estimado de #FFFFFF y un color de fondo estimado de #FF6C2F. Te recomendamos que aumentes la relación de contraste del texto de ese elemento a 3,00 o a un valor superior.

_Contraste del texto_
com.example.vinilos_mobile:id/userIsCollectorButton
La relación de contraste del texto del elemento es 2,82. Esta cifra se basa en un color de primer plano estimado de #FF6C2F y un color de fondo estimado de #FFFFFF. Te recomendamos que aumentes la relación de contraste del texto de ese elemento a 3,00 o a un valor superior.

_Ajuste de texto_
com.example.vinilos_mobile:id/fragmentContainerWelcomeView
Prueba a modificar los LayoutParams para permitir que el texto se amplíe.

![image](https://user-images.githubusercontent.com/98656582/204161908-9658a012-6423-4693-8d19-87521ac69e7a.png)



### Resultados de la Herramienta TalkBack

## Estado luego de realizar las modificaciones.



### Resultados de la Herramienta Lint

# Accesibilidad
La estrategia es **iniciar con la implementación de características de accesibilidad a las HU construidas en los sprints anteriores**, para que a través de los hallazgos se construyan las HU planificadas para este sprint ya con la incorporación de las buenas prácticas para favorecer la accesibilidad. 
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


![image](https://user-images.githubusercontent.com/98656582/204162207-08c2cbb3-6562-477c-9ef7-f5dcc34d3bc9.png)

**Reporte 2**

A continuación tienes una lista de elementos que puedes retocar para mejorar la accesibilidad de vinilos-mobile. Cada elemento se corresponde con un área contorneada de la captura de pantalla adjunta.

_Ajuste de texto_

com.example.vinilos_mobile:id/title
Prueba a modificar los LayoutParams para permitir que el texto se amplíe.

_Contraste de la imagen_

com.example.vinilos_mobile:id/buttonIconAlbums
La relación de contraste de la imagen es 2,82. Esta relación se basa en un color de primer plano estimado de #FFFFFF y un color de fondo estimado de #FF6C2F. ¿Por qué no aumentas esta relación a 3,00 o a un valor superior?

![image](https://user-images.githubusercontent.com/98656582/204162352-0c0b2f76-0fd5-4173-b242-d1a5dd8ae7e6.png)

**Reporte 3**

A continuación tienes una lista de elementos que puedes retocar para mejorar la accesibilidad de vinilos-mobile. Cada elemento se corresponde con un área contorneada de la captura de pantalla adjunta.

Contraste de la imagen
com.example.vinilos_mobile:id/buttonIconAlbums
La relación de contraste de la imagen es 2,82. Esta relación se basa en un color de primer plano estimado de #FFFFFF y un color de fondo estimado de #FF6C2F. ¿Por qué no aumentas esta relación a 3,00 o a un valor superior?

Contraste del texto
com.example.vinilos_mobile:id/album_description_title
La relación de contraste del texto del elemento es 2,82. Esta cifra se basa en un color de primer plano estimado de #FF6C2F y un color de fondo estimado de #FFFFFF. Te recomendamos que aumentes la relación de contraste del texto de ese elemento a 3,00 o a un valor superior. Es posible que este elemento solo sea parcialmente visible en un contenedor desplazable.

Contraste del texto
com.example.vinilos_mobile:id/tracks_title
La relación de contraste del texto del elemento es 2,82. Esta cifra se basa en un color de primer plano estimado de #FF6C2F y un color de fondo estimado de #FFFFFF. Te recomendamos que aumentes la relación de contraste del texto de ese elemento a 3,00 o a un valor superior. Es posible que este elemento solo sea parcialmente visible en un contenedor desplazable.

Ajuste de texto
com.example.vinilos_mobile:id/album_description_title
Prueba a modificar los LayoutParams para permitir que el texto se amplíe. Es posible que este elemento solo sea parcialmente visible en un contenedor desplazable.

Ajuste de texto
com.example.vinilos_mobile:id/tracks_title
Prueba a modificar los LayoutParams para permitir que el texto se amplíe. Es posible que este elemento solo sea parcialmente visible en un contenedor desplazable.

_Ajuste de texto_

com.example.vinilos_mobile:id/tack_name
Prueba a modificar los LayoutParams para permitir que el texto se amplíe.

_Ajuste de texto_

com.example.vinilos_mobile:id/tack_duration
Prueba a modificar los LayoutParams para permitir que el texto se amplíe.

_Ajuste de texto_

com.example.vinilos_mobile:id/tack_name
Prueba a modificar los LayoutParams para permitir que el texto se amplíe. Es posible que este elemento solo sea parcialmente visible en un contenedor desplazable.

_Ajuste de texto_

com.example.vinilos_mobile:id/tack_duration
Prueba a modificar los LayoutParams para permitir que el texto se amplíe. Es posible que este elemento solo sea parcialmente visible en un contenedor desplazable.

![image](https://user-images.githubusercontent.com/98656582/204162444-4e161a27-6c48-4dab-87c1-4bfed0121ab5.png)

**Reporte 4**

A continuación tienes una lista de elementos que puedes retocar para mejorar la accesibilidad de vinilos-mobile. Cada elemento se corresponde con un área contorneada de la captura de pantalla adjunta.

_Ajuste de texto_

com.example.vinilos_mobile:id/list_collector_name
Prueba a modificar los LayoutParams para permitir que el texto se amplíe.

_Contraste de la imagen_

com.example.vinilos_mobile:id/collectorImageView
La relación de contraste de la imagen es 2,82. Esta relación se basa en un color de primer plano estimado de #FF6C2F y un color de fondo estimado de #FFFFFF. ¿Por qué no aumentas esta relación a 3,00 o a un valor superior?

_Contraste de la imagen_

com.example.vinilos_mobile:id/collectorImageView
La relación de contraste de la imagen es 2,82. Esta relación se basa en un color de primer plano estimado de #FF6C2F y un color de fondo estimado de #FFFFFF. ¿Por qué no aumentas esta relación a 3,00 o a un valor superior?

_Contraste de la imagen_

com.example.vinilos_mobile:id/buttonIconCollectors
La relación de contraste de la imagen es 2,82. Esta relación se basa en un color de primer plano estimado de #FFFFFF y un color de fondo estimado de #FF6C2F. ¿Por qué no aumentas esta relación a 3,00 o a un valor superior?

![image](https://user-images.githubusercontent.com/98656582/204162529-9abefae9-5bb3-43d8-8aab-b71ece7c3e04.png)


**Reporte 5**

A continuación tienes una lista de elementos que puedes retocar para mejorar la accesibilidad de vinilos-mobile. Cada elemento se corresponde con un área contorneada de la captura de pantalla adjunta.

_Ajuste de texto_

com.example.vinilos_mobile:id/textPerformesCollectors
Te recomendamos que especifiques el tamaño del texto en píxeles escalados (sp).

_Ajuste de texto_

com.example.vinilos_mobile:id/collectorName
Te recomendamos que especifiques el tamaño del texto en píxeles escalados (sp).

_Contraste de la imagen_

com.example.vinilos_mobile:id/collectorImageView
La relación de contraste de la imagen es 1,51. Esta relación se basa en un color de primer plano estimado de #FF6C2F y un color de fondo estimado de #FFA985. ¿Por qué no aumentas esta relación a 3,00 o a un valor superior?

_Contraste de la imagen_

com.example.vinilos_mobile:id/buttonIconCollectors
La relación de contraste de la imagen es 2,82. Esta relación se basa en un color de primer plano estimado de #FFFFFF y un color de fondo estimado de #FF6C2F. ¿Por qué no aumentas esta relación a 3,00 o a un valor superior?

_Contraste del texto_

com.example.vinilos_mobile:id/collectorName
La relación de contraste del texto del elemento es 3,87. Esta cifra se basa en un color de primer plano estimado de #754E3D y un color de fondo estimado de #FFA985. Te recomendamos que aumentes la relación de contraste del texto de ese elemento a 4,50 o a un valor superior.

_Contraste del texto_

com.example.vinilos_mobile:id/collectorPhone
La relación de contraste del texto del elemento es 3,87. Esta cifra se basa en un color de primer plano estimado de #754E3D y un color de fondo estimado de #FFA985. Te recomendamos que aumentes la relación de contraste del texto de ese elemento a 4,50 o a un valor superior.

_Contraste del texto_

com.example.vinilos_mobile:id/collectorEmail
La relación de contraste del texto del elemento es 3,87. Esta cifra se basa en un color de primer plano estimado de #754E3D y un color de fondo estimado de #FFA985. Te recomendamos que aumentes la relación de contraste del texto de ese elemento a 4,50 o a un valor superior.

_Ajuste de texto_

com.example.vinilos_mobile:id/favorite_performers_collector_list
Prueba a modificar los LayoutParams para permitir que el texto se amplíe.

![image](https://user-images.githubusercontent.com/98656582/204162723-60c51b64-6ead-489b-9dd2-469cf5995d0b.png)

**Reporte 6**

A continuación tienes una lista de elementos que puedes retocar para mejorar la accesibilidad de vinilos-mobile. Cada elemento se corresponde con un área contorneada de la captura de pantalla adjunta.

_Ajuste de texto_

com.example.vinilos_mobile:id/list_artist_name
Prueba a modificar los LayoutParams para permitir que el texto se amplíe.

_Contraste de la imagen_

com.example.vinilos_mobile:id/buttonIconArtists
La relación de contraste de la imagen es 2,82. Esta relación se basa en un color de primer plano estimado de #FFFFFF y un color de fondo estimado de #FF6C2F. ¿Por qué no aumentas esta relación a 3,00 o a un valor superior?

![image](https://user-images.githubusercontent.com/98656582/204162826-b73c4978-62f6-44ac-ba89-ca71fcd0f072.png)

**Reporte 7**

A continuación tienes una lista de elementos que puedes retocar para mejorar la accesibilidad de vinilos-mobile. Cada elemento se corresponde con un área contorneada de la captura de pantalla adjunta.

_Contraste de la imagen_

com.example.vinilos_mobile:id/buttonIconArtists
La relación de contraste de la imagen es 2,82. Esta relación se basa en un color de primer plano estimado de #FFFFFF y un color de fondo estimado de #FF6C2F. ¿Por qué no aumentas esta relación a 3,00 o a un valor superior?

_Contraste del texto_

com.example.vinilos_mobile:id/tracks_title
La relación de contraste del texto del elemento es 2,82. Esta cifra se basa en un color de primer plano estimado de #FF6C2F y un color de fondo estimado de #FFFFFF. Te recomendamos que aumentes la relación de contraste del texto de ese elemento a 3,00 o a un valor superior.

_Ajuste de texto_

com.example.vinilos_mobile:id/tracks_title
Prueba a modificar los LayoutParams para permitir que el texto se amplíe.

![image](https://user-images.githubusercontent.com/98656582/204162909-95954d2b-5ac2-4a28-bfc3-1fa583620876.png)


### Resultados de la Herramienta TalkBack

[link](https://uniandes-my.sharepoint.com/:v:/g/personal/r_lugoq_uniandes_edu_co/EbWLdDLZl-5Gp3EkggVH7EoB5qYWQZLb0WCXO-EUJNb4cg?e=NqX9Qa)

### Resultados de la Herramienta Lint


![image](https://user-images.githubusercontent.com/98656582/204167880-c3390a5a-1dcb-4313-a9d5-2b6ad922861a.png)


## Estado luego de realizar las modificaciones.

### Resultados de la Herramienta Accesibility Scanner

**Reporte**

![image](https://user-images.githubusercontent.com/98656582/204169763-6e27f1fd-c7fe-45d2-92e9-703e391cc9bf.png)

A continuación tienes una lista de elementos que puedes retocar para mejorar la accesibilidad de vinilos-mobile. Cada elemento se corresponde con un área contorneada de la captura de pantalla adjunta.

_Contraste de la imagen_
com.example.vinilos_mobile:id/album_list_image_view
La relación de contraste de la imagen es 2,47. Esta relación se basa en un color de primer plano estimado de #75B37C y un color de fondo estimado de #FFFFFF. ¿Por qué no aumentas esta relación a 3,00 o a un valor superior?

![image](https://user-images.githubusercontent.com/98656582/204170304-e7548c10-ac62-4fd7-9f56-fe1f5d5cd33f.png)


### Resultados de la Herramienta TalkBack

[link](https://uniandes-my.sharepoint.com/:v:/g/personal/r_lugoq_uniandes_edu_co/EWrcXxPmBWhHp9bQwf7dZx8BNLBpWHwwRQtVoQFdj-lpoQ)

### Resultados de la Herramienta Lint

![image](https://user-images.githubusercontent.com/98656582/204168202-be1a2b43-9852-485f-9616-10df08e2e2bf.png)

## Implementación de las HU restantes con características de accesibilidad.

Este es el caso de la HU07 y HU08 donde se evalúa mediante las diferentes herramientas el estado de lo que se desea incluir a la aplicación para hacerlo dentro del marco de conocimientos y técnicas para favorecer a la accesibilidad.

### Resultados de la herramienta Accesibility Scanner para la HU07

_TODO_  Presentar los resultados de la herramienta

### Resultados de la herramienta Accesibility Scanner para la HU08
Se presencia una sola sugerencia, que no afecta a la accesibilidad y que luego de incluir las recomendaciones de la herramienta, la sugerencia persiste.

**Reporte**

A continuación tienes una lista de elementos que puedes retocar para mejorar la accesibilidad de vinilos-mobile. Cada elemento se corresponde con un área contorneada de la captura de pantalla adjunta.

_Ajuste de texto_

Prueba a modificar los LayoutParams para permitir que el texto se amplíe.

![image](https://user-images.githubusercontent.com/98656582/204428237-dc62cf91-eea6-4970-a1e6-735bc267e72e.png)


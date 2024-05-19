# Objetivo
Realizamos un perfilamiento al finalizar el desarrollo del Sprint 3 con el objetivo de analizar el performance alcanzado por el app una vez han sido incluidas las mejoras y micro optimizaciones sugeridas en el contenido del curso para estas dos semanas al igual que las historias implementadas en el sprint 3 _**HU-05**_, _**HU-06**_, y **_HU-08_**.
 

* **HU-05**: Para esta historia de usuario se evalúa el performance de la aplicación haciendo uso de los distintos componentes con los que un usuario puede interactuar cuando ingresa como visitante o coleccionista y selecciona la opción de ver coleccionistas. Adicional a esto, durante la ejecución de la prueba se interactúa con el buscador de coleccionistas que se tiene en la parte superior de la pantalla con el objetivo de evaluar el performance y el consumo de CPU y Memoria cuando se filtra una lista de coleccionistas obteniendo como resultado 0 registros, 1 registro y más de 1 registro.

* **HU-06**: Para esta historia de usuario se evalúa el performance de la aplicación analizando el consumo de CPU y Memoria cuando un usuario desea ver el detalle de uno de los coleccionistas que visualizan en el app. Durante la ejecución del análisis se accede al detalle de distintos coleccionistas para ver como cambia el consumo de recursos dependiendo del contenido que conforma a estos.


* **HU-08**: Para esta historia de usuario se evalúa el performance de la aplicación cuando un usuario de tipo coleccionista desea hacer uso de la funcionalidad que permite asociar tracks con un álbum. Dentro del análisis se interactúa con cada uno de los componentes que conforman el formulario de asociar tracks con los álbumes principalmente con el data lists para seleccionar el album y los campos de texto para ajustar la duración del track y el nombre.

De igual forma para analizar de una mejor manera el performance de la aplicación, el perfilamiento fue ejecutado en los mismos dispositivos en los que se ejecutó el perfilamiento previo al desarrollo de este sprint, a saber: 

* Dispositivo Xiaomi M2101K7BL - Xioami Redmi Note 11. Android 13
* Dispositivo Samsung SM-A013M - Android 10
* Dispositivo Huawei P30 Pro - Android 10.0
* Dispositivo Samsung S10 - Android 11
***
***

## Ejecución del Perfilamiento en Dispositivo Xiaomi M2101K7BL - Xioami Redmi Note 11. Android 13
### HU-05
Durante la ejecución del análisis de perfilamiento para la HU-05 en este dispostivo se logró evidenciar lo siguiente:  
* **Porcentaje CPU Máximo alcanzado:** %
* **Memoria Máxima consumida:** mb
* **Memoria Mínima consumida:** mb
<br>
Despues de las micro optimizaciones en cuanto a refactorizacion de codigo, manejo de caches, entre otras, se observa que para la misma navegacion en los albumes se obtiene una reducción considerable del 26% en memoria maxima consumida, asi mismo, el uso de memoria se ve mucho mas estable a lo largo del tiempo para la misma navegación sobre el listado de albumes, logrando un consumo bajo de ram de 155mb
<br>
A continuación se adjunta una imagen de la ejecución del análisis de perfilamiento para esta historia de usuario:


### HU-06
Durante la ejecución del análisis de perfilamiento para la HU-02 en este dispostivo se logró evidenciar lo siguiente:  
* **Porcentaje CPU Máximo alcanzado:** 38%
* **Memoria Máxima consumida:** 156mb
* **Memoria Mínima consumida:** 85mb

* Al realizar micro optimizaciones sobre esta Hu y adicionalmente al guardar datos en cache, se logra una reducción de uso de memoria considerable, pasando a un máximo de 156mb, es decir un 16%, asi mismo, el uso de memoria se ve mucho mas estable a lo largo del tiempo para la misma navegación sobre el detalle de albumes, logrando un consumo promedio de memporia de 130mb

A continuación se adjunta una imagen de la ejecución del análisis de perfilamiento para esta historia de usuario:


### HU-08
Durante la ejecución del análisis de perfilamiento para la HU-03 en este dispostivo se logró evidenciar lo siguiente:  
* **Porcentaje CPU Máximo alcanzado:** 17%
* **Memoria Máxima consumida:** 110mb
* **Memoria Mínima consumida:** 85mb

* Esta hu se implementa y se agregan de forma inmediata las micro optimizaciones, se observa un uso de cpu bajo y un consumo de memoria estable alrededor de 115mb, presentando un pico máximo de 110mb. Esto indica que la presentación de la pantalla de navegación del listado de artistas se encuentra optimizada de manera adecuada para el dispositivo presentado.

A continuación se adjunta una imagen de la ejecución del análisis de perfilamiento para esta historia de usuario:


***
## Ejecución del Perfilamiento en Dispositivo Samsung SM-A013M - Android 10
### HU-05
Durante la ejecución del análisis de perfilamiento para la HU-01 en este dispostivo se logró evidenciar lo siguiente:  
* **Porcentaje CPU Máximo alcanzado:** %
* **Memoria Máxima consumida:** mb
* **Memoria Mínima consumida:** mb

A continuación se adjunta una imagen de la ejecución del análisis de perfilamiento para esta historia de usuario:


### HU-06
Durante la ejecución del análisis de perfilamiento para la HU-02 en este dispostivo se logró evidenciar lo siguiente:  
* **Porcentaje CPU Máximo alcanzado:** %
* **Memoria Máxima consumida:** mb
* **Memoria Mínima consumida:** mb

A continuación se adjunta una imagen de la ejecución del análisis de perfilamiento para esta historia de usuario:


### HU-08
Durante la ejecución del análisis de perfilamiento para la HU-03 en este dispostivo se logró evidenciar lo siguiente:  
* **Porcentaje CPU Máximo alcanzado:** %
* **Memoria Máxima consumida:** mb
* **Memoria Mínima consumida:** mb

A continuación se adjunta una imagen de la ejecución del análisis de perfilamiento para esta historia de usuario:


***
## Ejecución del Perfilamiento en Dispositivo Huawei P30 Pro - Android 10.0
### HU-05
Durante la ejecución del análisis de perfilamiento para la HU-01 en este dispostivo se logró evidenciar lo siguiente:  
* **Porcentaje CPU Máximo alcanzado:** 
* **Memoria Máxima consumida:** 
* **Memoria Mínima consumida:** 

A continuación se adjunta una imagen de la ejecución del análisis de perfilamiento para esta historia de usuario:


### HU-06
Durante la ejecución del análisis de perfilamiento para la HU-02 en este dispostivo se logró evidenciar lo siguiente:  
* **Porcentaje CPU Máximo alcanzado:** 
* **Memoria Máxima consumida:** 
* **Memoria Mínima consumida:** 

A continuación se adjunta una imagen de la ejecución del análisis de perfilamiento para esta historia de usuario:


### HU-08
Durante la ejecución del análisis de perfilamiento para la HU-03 en este dispostivo se logró evidenciar lo siguiente:  
* **Porcentaje CPU Máximo alcanzado:** 
* **Memoria Máxima consumida:** 
* **Memoria Mínima consumida:** 

A continuación se adjunta una imagen de la ejecución del análisis de perfilamiento para esta historia de usuario:


***
## Ejecución del Perfilamiento en Dispositivo Samsung S10 - Android 11
### HU-05
Durante la ejecución del análisis de perfilamiento para la HU-01 en este dispostivo se logró evidenciar lo siguiente:  
* **Porcentaje CPU Máximo alcanzado:** 
* **Memoria Máxima consumida:** 
* **Memoria Mínima consumida:** 

A continuación se adjunta una imagen de la ejecución del análisis de perfilamiento para esta historia de usuario:



### HU-06
Durante la ejecución del análisis de perfilamiento para la HU-02 en este dispostivo se logró evidenciar lo siguiente:  
* **Porcentaje CPU Máximo alcanzado:** 
* **Memoria Máxima consumida:** 
* **Memoria Mínima consumida:** 

A continuación se adjunta una imagen de la ejecución del análisis de perfilamiento para esta historia de usuario:



### HU-08
Durante la ejecución del análisis de perfilamiento para la HU-03 en este dispostivo se logró evidenciar lo siguiente:  
* **Porcentaje CPU Máximo alcanzado:** 
* **Memoria Máxima consumida:** 
* **Memoria Mínima consumida:** 

A continuación se adjunta una imagen de la ejecución del análisis de perfilamiento para esta historia de usuario:




***
***
# Conclusiones
Al realizar el perfilamiento con las 3 historias de usuario del sprint 3 podemos concluir lo siguiente: 

* Para las historias **HU-05** y **HU-06** que se desarrollaron y se implementaron con las micro optimizaciones, se observa que su comportamiento en cuanto a consumo de recursos como memoria es muy estable, asi mismo se observa bajos picos de CPU inclusive en dispositivos con bajos recursos. Por ejemplo en el dispositivo Samsung SM-A013M se observa un consumo bajo de recursos y un perfil de pocos picos en el uso de CPU, lo cual indica que estas optimizaciones ayudan a que dispositivos antiguos ejecuten la aplicación de manera correcta.


* Para las historias **HU-08** que se desarrollo incluyendo las micro optimizaciones de forma directa, se evidencia un uso de cpu bajo y un consumo de memoria estable por ejemplo  para el dispositivo Samsung SM-A013M alrededor de 70mb , presentando un pico máximo de 74mb. La pantalla de agregar album se enfoca en unicamente recibir datos para almacenarlos como un nuevo album, sin embargo, la ejecución de la aplicación en esta pantalla es bastante estable y utiliza pocos recursos.

* Para todas las Hus del release 3, no se observa que la aplicación falle por errores de falta de memoria o se quede esperando por peticiones de red.


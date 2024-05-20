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
* **Porcentaje CPU Máximo alcanzado:** 37%
* **Memoria Máxima consumida:** 140mb
* **Memoria Mínima consumida:** 70mb
<br>
Despues de las micro optimizaciones en cuanto a refactorizacion de codigo, manejo de caches, entre otras, se observa que para la misma navegacion en los coleccionistas se obtiene un bajo consumo de meoria, asi mismo, su perfil se estable a lo largo del tiempo para la misma navegación sobre el listado de coleccionistas alrededor de 130mb, logrando un consumo bajo de ram. Asi mismo no se observan picos de uso de cpu aun cuando se buscan coleccionistas
<br>
A continuación se adjunta una imagen de la ejecución del análisis de perfilamiento para esta historia de usuario:

![image](https://github.com/cczapatat/isoftapps-moviles-misw4203/assets/142317192/e49654c2-f7bf-4cbe-bfaf-08388a16afbc)


### HU-06
Durante la ejecución del análisis de perfilamiento para la HU-02 en este dispostivo se logró evidenciar lo siguiente:  
* **Porcentaje CPU Máximo alcanzado:** 32%
* **Memoria Máxima consumida:** 140mb
* **Memoria Mínima consumida:** 85mb

* Al realizar micro optimizaciones sobre esta Hu y adicionalmente al guardar datos en cache, se logra una reducción de uso de memoria considerable, pasando a un máximo de 140mb, asi mismo, el uso de memoria se ve mucho mas estable a lo largo del tiempo para la misma navegación sobre el detalle de coleccionistas. Se observan bajos picos de cpu cada vez que se ingresa al detalle.

A continuación se adjunta una imagen de la ejecución del análisis de perfilamiento para esta historia de usuario:
![image](https://github.com/cczapatat/isoftapps-moviles-misw4203/assets/142317192/1d3fba44-c58b-405d-82d5-5e9714ffce3e)


### HU-08
Durante la ejecución del análisis de perfilamiento para la HU-03 en este dispostivo se logró evidenciar lo siguiente:  
* **Porcentaje CPU Máximo alcanzado:** 36%
* **Memoria Máxima consumida:** 136mb
* **Memoria Mínima consumida:** 85mb

* Esta hu se implementa y se agregan de forma inmediata las micro optimizaciones, se observa un uso de cpu bajo y un consumo de memoria estable alrededor de 130mb, presentando un pico máximo de 136mb. Esto indica que la presentación de la pantalla de navegación de asociar tracks a un album se encuentra optimizada de manera adecuada para el dispositivo presentado.

A continuación se adjunta una imagen de la ejecución del análisis de perfilamiento para esta historia de usuario:
![image](https://github.com/cczapatat/isoftapps-moviles-misw4203/assets/142317192/a0654a41-8a83-45d6-8e80-d74ec2dc623b)


***
## Ejecución del Perfilamiento en Dispositivo Samsung SM-A013M - Android 10
### HU-05
Durante la ejecución del análisis de perfilamiento para la HU-01 en este dispostivo se logró evidenciar lo siguiente:  
* **Porcentaje CPU Máximo alcanzado:** 69%
* **Memoria Máxima consumida:** 127mb
* **Memoria Mínima consumida:** 57mb

* Esta HU se prueba en un dispositivo de bajos recursos, y se observa la ejecución de Garbage collector una vez se sale de la pantalla de login, una vez se entra en el listado de coleccionistas, se observa bajo uso de cpu y el consumo de memoria de forma estable.

A continuación se adjunta una imagen de la ejecución del análisis de perfilamiento para esta historia de usuario:
![image](https://github.com/cczapatat/isoftapps-moviles-misw4203/assets/142317192/23072881-28c4-4a56-9f9b-d7b99037420a)


### HU-06
Durante la ejecución del análisis de perfilamiento para la HU-02 en este dispostivo se logró evidenciar lo siguiente:  
* **Porcentaje CPU Máximo alcanzado:** 53%
* **Memoria Máxima consumida:** 102mb
* **Memoria Mínima consumida:** 56mb

* Esta HU se prueba en el dispositivo de bajos recursos y una vez la pantalla se encuentra en el detalle de coleccionistas, el consumo de memoria se estabiliza alrededor de 100mb y el uso de cpu disminuye.

A continuación se adjunta una imagen de la ejecución del análisis de perfilamiento para esta historia de usuario:
![image](https://github.com/cczapatat/isoftapps-moviles-misw4203/assets/142317192/fd85dce8-bcf2-496b-a813-9e6ad2d7dd6e)


### HU-08
Durante la ejecución del análisis de perfilamiento para la HU-03 en este dispostivo se logró evidenciar lo siguiente:  
* **Porcentaje CPU Máximo alcanzado:** 51%
* **Memoria Máxima consumida:** 105mb
* **Memoria Mínima consumida:** 57mb

* Esta HU se monitorea en un dispositivo de bajos recursos y se evidencia un consumo de memoria estable alrededor de 100mb, asi mismo unos picos bajos de uso de cpu cada vez que se añade un nuevo track al album.

A continuación se adjunta una imagen de la ejecución del análisis de perfilamiento para esta historia de usuario:
![image](https://github.com/cczapatat/isoftapps-moviles-misw4203/assets/142317192/26084e99-305d-402c-b2c9-4c108ff09d85)


***
## Ejecución del Perfilamiento en Dispositivo Huawei P30 Pro - Android 10.0
### HU-05
Durante la ejecución del análisis de perfilamiento para la HU-05 en este dispostivo se logró evidenciar lo siguiente:  
* **Porcentaje CPU Máximo alcanzado:** 31%
* **Memoria Máxima consumida:** 140MB
* **Memoria Mínima consumida:** 61,4MB

<br>
Despues de las micro optimizaciones en cuanto a refactorizacion de codigo, manejo de caches, entre otras, se observa que para la misma navegacion en los coleccionistas se obtiene un bajo consumo de memoria, asi mismo, su perfil se estable a lo largo del tiempo para la misma navegación sobre el listado de coleccionistas alrededor de 140mb, logrando un consumo bajo de ram. Asimismo no se observan picos anomalos de uso de cpu aun cuando se buscan coleccionistas logrando como maximo valor un 31% de consumo. 
<br>

A continuación se adjunta una imagen de la ejecución del análisis de perfilamiento para esta historia de usuario:
![image](https://github.com/cczapatat/isoftapps-moviles-misw4203/assets/140226923/877911a5-eccd-4cbc-91b8-7647d1af5f2a)



### HU-06
Durante la ejecución del análisis de perfilamiento para la HU-06 en este dispostivo se logró evidenciar lo siguiente:  
* **Porcentaje CPU Máximo alcanzado:** 34%
* **Memoria Máxima consumida:** 137,2MB
* **Memoria Mínima consumida:** 56,8MB

* Para esta HU se logra observar que el haber implementado micro optimizaciones como el uso del cache manager para el almacenamiento en memoria de los detalles de los colleccionistas haciendo que el consumo de cpu sea mínimo y sea menor a 15%. Cuando se carga la primera activity de la aplicación es donde se logra el mayor consumo en CPU de la app logrando un pico de 34%

A continuación se adjunta una imagen de la ejecución del análisis de perfilamiento para esta historia de usuario:
![Screenshot 2024-05-19 at 21 25 24](https://github.com/cczapatat/isoftapps-moviles-misw4203/assets/140226923/486e7b80-79c8-4403-8bf3-1007bbafadff)


### HU-08
Durante la ejecución del análisis de perfilamiento para la HU-08 en este dispositivo se logró evidenciar lo siguiente:  
* **Porcentaje CPU Máximo alcanzado:** 34%
* **Memoria Máxima consumida:** 113,4MB
* **Memoria Mínima consumida:** 60,8MB

Para esta HU el análisis de perfilamiento realizado en este dispositivo denota un mínimo consumo de memoria y cpu. Consideramos que el hacer uso de una pantalla en la que no se tiene mayor contenido ayudan a dicho consumo mínimo. De igual forma se observa que el consumo de cpu y energía es estable durante la ejecución. 

A continuación se adjunta una imagen de la ejecución del análisis de perfilamiento para esta historia de usuario:
![Screenshot 2024-05-19 at 21 26 43](https://github.com/cczapatat/isoftapps-moviles-misw4203/assets/140226923/b422fe3e-7e03-42bb-a4ac-d75a07cc17d1)


***
## Ejecución del Perfilamiento en Dispositivo Xiaomi Pocox3 Pro - Android 12
### HU-05
Durante la ejecución del análisis de perfilamiento para la HU-05 en este dispostivo se logró evidenciar lo siguiente:  
* **Porcentaje CPU Máximo alcanzado: 42%
* **Memoria Máxima consumida: 189 MB
* **Memoria Mínima consumida: 95.7 MB

Al iniciar la aplicación se observa picos de CPU los cuales se normalizan a medidad que se usa la aplicación, al igual que el consumo de memoria tomando como referencia el uso de las técnicas de uso de cache y pintado ajustado a las necesidades. 

A continuación se adjunta una imagen de la ejecución del análisis de perfilamiento para esta historia de usuario:
<img width="1776" alt="image" src="https://github.com/cczapatat/isoftapps-moviles-misw4203/assets/142272491/391d86d6-6d78-4a97-a2bf-c0765fe1892d">


### HU-06
Durante la ejecución del análisis de perfilamiento para la HU-06 en este dispostivo se logró evidenciar lo siguiente:  
* **Porcentaje CPU Máximo alcanzado: 35%
* **Memoria Máxima consumida:  141 MB
* **Memoria Mínima consumida:  133 MB

Durante el uso de la aplicación se observa un consumo lineal de recursos, sin picos o anomalias, teniendo como base el uso de las estrategias de cache.

A continuación se adjunta una imagen de la ejecución del análisis de perfilamiento para esta historia de usuario:
<img width="1761" alt="image" src="https://github.com/cczapatat/isoftapps-moviles-misw4203/assets/142272491/21def714-0094-4343-9722-fbfc0a491fc7">


### HU-08
Durante la ejecución del análisis de perfilamiento para la HU-08 en este dispostivo se logró evidenciar lo siguiente:  
* **Porcentaje CPU Máximo alcanzado:  35%
* **Memoria Máxima consumida: 172 MB
* **Memoria Mínima consumida: 136 MB

Se observa un consumo lineal estable solo, se observa pequeños picos cuando se generan los mensajes de advertencia de los formularios al momento de validar el añadir un nuevo track.

A continuación se adjunta una imagen de la ejecución del análisis de perfilamiento para esta historia de usuario:
<img width="1766" alt="image" src="https://github.com/cczapatat/isoftapps-moviles-misw4203/assets/142272491/0e21ad62-e0c3-4b94-be55-23c221b0ed9d">



***
***
# Conclusiones
Al realizar el perfilamiento con las 3 historias de usuario del sprint 3 podemos concluir lo siguiente: 

* Para las historias **HU-05** y **HU-06** que se desarrollaron y se implementaron con las micro optimizaciones, se observa que su comportamiento en cuanto a consumo de recursos como memoria es muy estable, asi mismo se observa bajos picos de CPU inclusive en dispositivos con bajos recursos. Por ejemplo en el dispositivo Samsung SM-A013M se observa un consumo bajo de recursos y un perfil de pocos picos en el uso de CPU, lo cual indica que estas optimizaciones ayudan a que dispositivos antiguos ejecuten la aplicación de manera correcta.


* Para las historias **HU-08** que se desarrollo incluyendo las micro optimizaciones de forma directa, se evidencia un uso de cpu bajo y un consumo de memoria estable por ejemplo  para el dispositivo Samsung SM-A013M alrededor de 100mb , presentando un pico máximo de 102mb. La pantalla de agregar track al album se enfoca en unicamente recibir datos para asociar a un nuevo album, sin embargo, la ejecución de la aplicación en esta pantalla es bastante estable y utiliza pocos recursos.

* Para todas las Hus del release 3, no se observa que la aplicación falle por errores de falta de memoria o se quede esperando por peticiones de red.


# Objetivo
Realizamos un perfilamiento al finalizar el desarrollo del Sprint 2 con el objetivo de analizar el performance alcanzado por el app una vez han sido incluidas las mejoras y micro optimizaciones sugeridas en el contenido del curso para estas dos semanas al igual que las historias implementadas en el sprint 1 (_**HU-01_** y _**HU-02_**) como la implementación de las historias de usuario _**HU-04**_, _**HU-05**_, y **_HU-06_**. 
El analisis de performance para las historias de usuario **_HU-01_** y **_HU-02_** fue el mismo que se realizó en el [perfilamiento previo al desarrollo de este sprint](Perfilamiento-de-la-App-Previo-al-desarrollo-del-Sprint-2). Para el analisis de perfilamiento de las historias _**HU-04**_, _**HU-05**_, y **_HU-06_** se tuvo en cuenta lo siguiente 

* **HU-04**: Para esta historia de usuario se evalúa el performance de la aplicación haciendo uso de los distintos componentes con los que un usuario puede interactuar cuando ingresa como visitante o coleccionista y selecciona la opción de ver artistas. Adicional a esto, durante la ejecución de la prueba se interactúa con el buscador de artistas que se tiene en la parte superior de la pantalla con el objetivo de evaluar el performance y el consumo de CPU y Memoria cuando se filtra una lista de artistas obteniendo como resultado 0 registros, 1 registro y más de 1 registro.

* **HU-05**: Para esta historia de usuario se evalúa el performance de la aplicación analizando el consumo de CPU y Memoria cuando un usuario desea ver el detalle de uno de los artistas que visualiza en el app. Durante la ejecución del análisis se accede al detalle de distintos artistas para ver como cambia el consumo de recursos dependiendo del contenido que conforma a estos.


* **HU-07**: Para esta historia de usuario se evalúa el performance de la aplicación cuando un usuario de tipo coleccionista desea hacer uso de la funcionalidad que permite crear álbumes. Dentro del análisis se interactúa con cada uno de los componentes que conforman el formulario de creación de álbumes principalmente con los data lists para seleccionar el género y la disquera así como con el data picker que permite seleccionar la fecha de lanzamiento

De igual forma para analizar de una mejor manera el performance de la aplicación, el perfilamiento fue ejecutado en los mismos dispositivos rn los que se ejecutó el perfilamiento previo al desarrollo de este sprint, a saber: 
* Dispositivo Xiaomi M2102J20SG - Xioami Poco X3 Pro. Android 12
* Dispositivo Xiaomi M2101K7BL - Xioami Redmi Note 11. Android 13
* Dispositivo Samsung SM-A013M - Android 10
* Dispositivo Huawei P30 Pro - Android 10.0
* Dispositivo Samsung S10 - Android 11
***
***
## Ejecución del Perfilamiento en Dispositivo Xiaomi M2102J20SG - Xioami Poco X3 Pro. Android 12
### HU-01
Durante la ejecución del análisis de perfilamiento para la HU-01 en este dispostivo se logró evidenciar lo siguiente:  
* **Porcentaje CPU Máximo alcanzado:** XXX
* **Memoria Máxima consumida:** XXX
* **Memoria Mínima consumida:** XXX

A continuación se adjunta una imagen de la ejecución del análisis de perfilamiento para esta historia de usuario:
********(Adjuntar imagen)********
### HU-02
Durante la ejecución del análisis de perfilamiento para la HU-02 en este dispostivo se logró evidenciar lo siguiente:  
* **Porcentaje CPU Máximo alcanzado:** XXX
* **Memoria Máxima consumida:** XXX
* **Memoria Mínima consumida:** XXX

A continuación se adjunta una imagen de la ejecución del análisis de perfilamiento para esta historia de usuario:
********(Adjuntar imagen)********
### HU-03
Durante la ejecución del análisis de perfilamiento para la HU-03 en este dispostivo se logró evidenciar lo siguiente:  
* **Porcentaje CPU Máximo alcanzado:** XXX
* **Memoria Máxima consumida:** XXX
* **Memoria Mínima consumida:** XXX

A continuación se adjunta una imagen de la ejecución del análisis de perfilamiento para esta historia de usuario:

********(Adjuntar imagen)********

### HU-04
Durante la ejecución del análisis de perfilamiento para la HU-04 en este dispostivo se logró evidenciar lo siguiente:  
* **Porcentaje CPU Máximo alcanzado:** XXX
* **Memoria Máxima consumida:** XXX
* **Memoria Mínima consumida:** XXX

A continuación se adjunta una imagen de la ejecución del análisis de perfilamiento para esta historia de usuario:
********(Adjuntar imagen)********
### HU-07
Durante la ejecución del análisis de perfilamiento para la HU-07 en este dispostivo se logró evidenciar lo siguiente:  
* **Porcentaje CPU Máximo alcanzado:** XXX
* **Memoria Máxima consumida:** XXX
* **Memoria Mínima consumida:** XXX

A continuación se adjunta una imagen de la ejecución del análisis de perfilamiento para esta historia de usuario:
********(Adjuntar imagen)********

***
## Ejecución del Perfilamiento en Dispositivo Xiaomi M2101K7BL - Xioami Redmi Note 11. Android 13
### HU-01
Durante la ejecución del análisis de perfilamiento para la HU-01 en este dispostivo se logró evidenciar lo siguiente:  
* **Porcentaje CPU Máximo alcanzado:** 36%
* **Memoria Máxima consumida:** 155mb
* **Memoria Mínima consumida:** 69mb
<br>
Despues de las micro optimizaciones en cuanto a refactorizacion de codigo, manejo de caches, entre otras, se observa que para la misma navegacion en los albumes se obtiene una reducción considerable del 26% en memoria maxima consumida, asi mismo, el uso de memoria se ve mucho mas estable a lo largo del tiempo para la misma navegación sobre el listado de albumes, logrando un consumo bajo de ram de 155mb
<br>
A continuación se adjunta una imagen de la ejecución del análisis de perfilamiento para esta historia de usuario:
![image](https://github.com/cczapatat/isoftapps-moviles-misw4203/assets/142317192/e4c0213f-506c-4721-a1d2-73f9da222d26)
### HU-02
Durante la ejecución del análisis de perfilamiento para la HU-02 en este dispostivo se logró evidenciar lo siguiente:  
* **Porcentaje CPU Máximo alcanzado:** 38%
* **Memoria Máxima consumida:** 156mb
* **Memoria Mínima consumida:** 85mb

* Al realizar micro optimizaciones sobre esta Hu y adicionalmente al guardar datos en cache, se logra una reducción de uso de memoria considerable, pasando a un máximo de 156mb, es decir un 16%, asi mismo, el uso de memoria se ve mucho mas estable a lo largo del tiempo para la misma navegación sobre el detalle de albumes, logrando un consumo promedio de memporia de 130mb

A continuación se adjunta una imagen de la ejecución del análisis de perfilamiento para esta historia de usuario:
![image](https://github.com/cczapatat/isoftapps-moviles-misw4203/assets/142317192/647971e7-27d2-449e-a0b6-5771805b24e3)
### HU-03
Durante la ejecución del análisis de perfilamiento para la HU-03 en este dispostivo se logró evidenciar lo siguiente:  
* **Porcentaje CPU Máximo alcanzado:** 17%
* **Memoria Máxima consumida:** 110mb
* **Memoria Mínima consumida:** 85mb

* Esta hu se implementa y se agregan de forma inmediata las micro optimizaciones, se observa un uso de cpu bajo y un consumo de memoria estable alrededor de 115mb, presentando un pico máximo de 110mb. Esto indica que la presentación de la pantalla de navegación del listado de artistas se encuentra optimizada de manera adecuada para el dispositivo presentado.

A continuación se adjunta una imagen de la ejecución del análisis de perfilamiento para esta historia de usuario:

![image](https://github.com/cczapatat/isoftapps-moviles-misw4203/assets/142317192/4d790793-c655-4c94-93e7-39af588599aa)

### HU-04
Durante la ejecución del análisis de perfilamiento para la HU-04 en este dispostivo se logró evidenciar lo siguiente:  
* **Porcentaje CPU Máximo alcanzado:** 26%
* **Memoria Máxima consumida:** 120mb
* **Memoria Mínima consumida:** 84mb

* Esta hu se implementa y se agregan de forma inmediata las micro optimizaciones, se observa un uso de cpu bajo y un consumo de memoria estable alrededor de 110mb, presentando un pico máximo de 120mb.
Se evidencia un consumo optimo de recursos al momento de ver el detalle de los artistas.

A continuación se adjunta una imagen de la ejecución del análisis de perfilamiento para esta historia de usuario:
![image](https://github.com/cczapatat/isoftapps-moviles-misw4203/assets/142317192/05d67438-b6a1-46a2-9ffc-ef97454ed119)


### HU-07
Durante la ejecución del análisis de perfilamiento para la HU-07 en este dispostivo se logró evidenciar lo siguiente:  
* **Porcentaje CPU Máximo alcanzado:** 18%
* **Memoria Máxima consumida:** 118mb
* **Memoria Mínima consumida:** 50mb

* Esta hu se implementa y se agregan de forma inmediata las micro optimizaciones, se observa un uso de cpu bajo y un consumo de memoria estable alrededor de 110mb, presentando un pico máximo de 118mb. Por lo cual la pantalla de creación de albumes se encuentra optimizada de forma satisfactorias.

A continuación se adjunta una imagen de la ejecución del análisis de perfilamiento para esta historia de usuario:
![image](https://github.com/cczapatat/isoftapps-moviles-misw4203/assets/142317192/39dc70c1-cedc-4fad-a3e1-e5731ebbc07e)

***
## Ejecución del Perfilamiento en Dispositivo Samsung SM-A013M - Android 10
### HU-01
Durante la ejecución del análisis de perfilamiento para la HU-01 en este dispostivo se logró evidenciar lo siguiente:  
* **Porcentaje CPU Máximo alcanzado:** 63%
* **Memoria Máxima consumida:** 120mb
* **Memoria Mínima consumida:** 57mb

A continuación se adjunta una imagen de la ejecución del análisis de perfilamiento para esta historia de usuario:
![image](https://github.com/cczapatat/isoftapps-moviles-misw4203/assets/142317192/00f6eed7-6fca-4bdc-bbcb-fec0b734c962)
### HU-02
Durante la ejecución del análisis de perfilamiento para la HU-02 en este dispostivo se logró evidenciar lo siguiente:  
* **Porcentaje CPU Máximo alcanzado:** 41%
* **Memoria Máxima consumida:** 112mb
* **Memoria Mínima consumida:** 34mb

A continuación se adjunta una imagen de la ejecución del análisis de perfilamiento para esta historia de usuario:
![image](https://github.com/cczapatat/isoftapps-moviles-misw4203/assets/142317192/bfe1d0fc-e517-4109-b61b-f24781741c07)

### HU-03
Durante la ejecución del análisis de perfilamiento para la HU-03 en este dispostivo se logró evidenciar lo siguiente:  
* **Porcentaje CPU Máximo alcanzado:** 51%
* **Memoria Máxima consumida:** 88mb
* **Memoria Mínima consumida:** 36mb

A continuación se adjunta una imagen de la ejecución del análisis de perfilamiento para esta historia de usuario:

![image](https://github.com/cczapatat/isoftapps-moviles-misw4203/assets/142317192/308ac565-7c8e-47db-8f2f-5bf7e5247249)

### HU-04
Durante la ejecución del análisis de perfilamiento para la HU-04 en este dispostivo se logró evidenciar lo siguiente:  
* **Porcentaje CPU Máximo alcanzado:** 42%
* **Memoria Máxima consumida:** 85mb
* **Memoria Mínima consumida:** 44mb

A continuación se adjunta una imagen de la ejecución del análisis de perfilamiento para esta historia de usuario:
![image](https://github.com/cczapatat/isoftapps-moviles-misw4203/assets/142317192/77013a61-bc91-42e2-9700-6bdf331d5835)

### HU-07
Durante la ejecución del análisis de perfilamiento para la HU-07 en este dispostivo se logró evidenciar lo siguiente:  
* **Porcentaje CPU Máximo alcanzado:** 41%
* **Memoria Máxima consumida:** 72mb
* **Memoria Mínima consumida:** 34mb

A continuación se adjunta una imagen de la ejecución del análisis de perfilamiento para esta historia de usuario:
![image](https://github.com/cczapatat/isoftapps-moviles-misw4203/assets/142317192/16d5241a-eaa2-4c0b-b2ce-b4882b22bb37)

## Ejecución del Perfilamiento en Dispositivo Huawei P30 Pro - Android 10.0
### HU-01
Durante la ejecución del análisis de perfilamiento para la HU-01 en este dispostivo se logró evidenciar lo siguiente:  
* **Porcentaje CPU Máximo alcanzado:** 29%
* **Memoria Máxima consumida:** 140MB
* **Memoria Mínima consumida:** 54,6MB

A continuación se adjunta una imagen de la ejecución del análisis de perfilamiento para esta historia de usuario:
<img width="1658" alt="Screenshot 2024-05-10 at 05 16 38" src="https://github.com/cczapatat/isoftapps-moviles-misw4203/assets/140226923/9a02c2c1-0829-411e-8e14-6466e4d46d5d">

### HU-02
Durante la ejecución del análisis de perfilamiento para la HU-02 en este dispostivo se logró evidenciar lo siguiente:  
* **Porcentaje CPU Máximo alcanzado:** 17%
* **Memoria Máxima consumida:** 150,3MB
* **Memoria Mínima consumida:** 119MB

A continuación se adjunta una imagen de la ejecución del análisis de perfilamiento para esta historia de usuario:
<img width="1660" alt="Screenshot 2024-05-10 at 05 33 53" src="https://github.com/cczapatat/isoftapps-moviles-misw4203/assets/140226923/68be1330-898c-4c04-90f8-63fc200139a7">

### HU-03
Durante la ejecución del análisis de perfilamiento para la HU-03 en este dispostivo se logró evidenciar lo siguiente:  
* **Porcentaje CPU Máximo alcanzado:** 9%
* **Memoria Máxima consumida:** 165MB
* **Memoria Mínima consumida:** 160,3MB

A continuación se adjunta una imagen de la ejecución del análisis de perfilamiento para esta historia de usuario:
<img width="836" alt="Screenshot 2024-05-10 at 05 49 00" src="https://github.com/cczapatat/isoftapps-moviles-misw4203/assets/140226923/0977ee73-41d3-4d8b-8a7d-a8b3bc11653f">

### HU-04
Durante la ejecución del análisis de perfilamiento para la HU-04 en este dispostivo se logró evidenciar lo siguiente:  
* **Porcentaje CPU Máximo alcanzado:** 11%
* **Memoria Máxima consumida:** 180,6MB
* **Memoria Mínima consumida:** 144,1MB

A continuación se adjunta una imagen de la ejecución del análisis de perfilamiento para esta historia de usuario:
<img width="831" alt="Screenshot 2024-05-10 at 05 49 18" src="https://github.com/cczapatat/isoftapps-moviles-misw4203/assets/140226923/c0022e8e-4479-4858-ab73-d4ba64b705dd">

### HU-07
Durante la ejecución del análisis de perfilamiento para la HU-07 en este dispostivo se logró evidenciar lo siguiente:  
* **Porcentaje CPU Máximo alcanzado:** 18%
* **Memoria Máxima consumida:** 177MB
* **Memoria Mínima consumida:** 128MB

A continuación se adjunta una imagen de la ejecución del análisis de perfilamiento para esta historia de usuario:
<img width="1669" alt="Screenshot 2024-05-10 at 05 51 56" src="https://github.com/cczapatat/isoftapps-moviles-misw4203/assets/140226923/4142f18d-7af9-4ec2-ad2b-0be78a65ba1b">

***
## Ejecución del Perfilamiento en Dispositivo Samsung S10 - Android 11
### HU-01
Durante la ejecución del análisis de perfilamiento para la HU-01 en este dispostivo se logró evidenciar lo siguiente:  
* **Porcentaje CPU Máximo alcanzado:** 21%
* **Memoria Máxima consumida:** 171MB
* **Memoria Mínima consumida:** 95MB

A continuación se adjunta una imagen de la ejecución del análisis de perfilamiento para esta historia de usuario:

![image](https://github.com/cczapatat/isoftapps-moviles-misw4203/assets/142464807/6c9b5eee-e5ae-40ea-8a01-e014c6eb6621)

### HU-02
Durante la ejecución del análisis de perfilamiento para la HU-02 en este dispostivo se logró evidenciar lo siguiente:  
* **Porcentaje CPU Máximo alcanzado:** 26%
* **Memoria Máxima consumida:** 180MB 
* **Memoria Mínima consumida:** 94.4MB

A continuación se adjunta una imagen de la ejecución del análisis de perfilamiento para esta historia de usuario:

![image](https://github.com/cczapatat/isoftapps-moviles-misw4203/assets/142464807/19a16f71-2f91-4c8b-832f-596157c448ff)


### HU-03
Durante la ejecución del análisis de perfilamiento para la HU-03 en este dispostivo se logró evidenciar lo siguiente:  
* **Porcentaje CPU Máximo alcanzado:** 24%
* **Memoria Máxima consumida:** 132MB
* **Memoria Mínima consumida:** 91.2MB

A continuación se adjunta una imagen de la ejecución del análisis de perfilamiento para esta historia de usuario:

![image](https://github.com/cczapatat/isoftapps-moviles-misw4203/assets/142464807/becf7164-233e-4b55-8bbf-20cfada07639)



### HU-04
Durante la ejecución del análisis de perfilamiento para la HU-04 en este dispostivo se logró evidenciar lo siguiente:  
* **Porcentaje CPU Máximo alcanzado:** 33%
* **Memoria Máxima consumida:** 150MB
* **Memoria Mínima consumida:** 95.7%

A continuación se adjunta una imagen de la ejecución del análisis de perfilamiento para esta historia de usuario:

![image](https://github.com/cczapatat/isoftapps-moviles-misw4203/assets/142464807/3d222ff5-f1d1-4f3f-845c-b0ae13c29668)



### HU-07
Durante la ejecución del análisis de perfilamiento para la HU-07 en este dispostivo se logró evidenciar lo siguiente:  
* **Porcentaje CPU Máximo alcanzado:** 18&
* **Memoria Máxima consumida:** 150.5MB
* **Memoria Mínima consumida:** 90.6MB


A continuación se adjunta una imagen de la ejecución del análisis de perfilamiento para esta historia de usuario:

![image](https://github.com/cczapatat/isoftapps-moviles-misw4203/assets/142464807/c8544156-034d-43fb-9aae-170b2ca2928a)



***
***
# Conclusiones
Al hacer un compartivo de la ejecución de este perfilamiento con el [ejecutado previo al desarrollo de este sprint](Perfilamiento-de-la-App-Previo-al-desarrollo-del-Sprint-2), podemos concluir lo siguiente: 

* Para las historias **HU-01** y **HU-02** en general se puede observar una mejora significativa en cuanto al consumo de memoria que realiza la aplicacion durante su ejecucion tener un consumo de recursos estables y no tan oscilante. Consideramos que esto se debe prinipalmente a las micro optimizaciones realizadas para el manejo de caché de imagenes y evitar un consumo reiterativo del backend. 

* Para las historias **HU-03** y **HU-04** que se desarrollaron y se implementaron con las micro optimizaciones, se observa que su comportamiento en cuanto a consumo de recursos como memoria es muy estable, asi mismo se observa bajos picos de CPU inclusive en dispositivos con bajos recursos. Por ejemplo en el dispositivo Samsung SM-A013M se observa un consumo bajo de recursos y un perfil de pocos picos en el uso de CPU, lo cual indica que estas optimizaciones ayudan a que dispositivos antiguos ejecuten la aplicación de manera correcta.


* Para las historias **HU-07** que se desarrollo incluyendo las micro optimizaciones de forma directa, se evidencia un uso de cpu bajo y un consumo de memoria estable por ejemplo  para el dispositivo Samsung SM-A013M alrededor de 70mb , presentando un pico máximo de 74mb. La pantalla de agregar album se enfoca en unicamente recibir datos para almacenarlos como un nuevo album, sin embargo, la ejecución de la aplicación en esta pantalla es bastante estable y utiliza pocos recursos.

* Para todas las Hus del release 2, no se observa que la aplicación falle por errores de falta de memoria o se quede esperando por peticiones de red.


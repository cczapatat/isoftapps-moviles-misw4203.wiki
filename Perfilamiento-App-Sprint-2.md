# Perfilamiento de la App Previo al desarrollo del Sprint 2
Realizamos un perfilamiento previo a realizar las mejoras y micro optimizaciones sugeridas en el contenido del curso para las semanas 5 y 6 así como la implementación de las historias de usuario _**HU-04**_, _**HU-05**_, y _**HU-06**_. Por lo tanto, este perfilamiento previo hace un análisis de performance de las historias de usuario **_HU-01_** y **_HU-02_**:

* **HU-01**: Para esta historia de usuario se evalúa el performance de la aplicación haciendo uso de los distintos componentes con los que un usuario puede interactuar cuando ingresa como visitante o coleccionista y selecciona la opción de ver álbumes. Adicional a esto, durante la ejecución de la prueba se interactúa con el buscador de albumes que se tiene en la parte superior de la pantalla con el objetivo de evaluar el performance y el consumo de CPU y Memoria cuando se filtra una lista de álbumes obteniendo como resultado 0 registros, 1 registro y mas de 1 registro. 

* **HU-02**: Para esta historia de usuario se evalúa el performance de la aplicacion analizando el consumo de CPU y Memoria cuando un usuario desea ver el detalle de uno de los álbumes que visualiza en el app. Durante la ejecución del análisis se accede al detalle de distintos albumes para ver como cambia el consumo de recursos dependiendo del contenido que conforma a estos.  

De igual forma para analizar de una mejor manera el performance de la aplicación, el perfilamiento fue ejecutado en los siguientes dispositivos: 
* Dispositivo Xiaomi M2102J20SG - Xioami Poco X3 Pro. Android 12
* Dispositivo Xiaomi M2101K7BL - Xioami Redmi Note 11. Android 13
* Dispositivo Samsung SM-A013M - Android 10
* Dispositivo Huawei P30 Pro - Android 10.0
* Dispositivo Samsung S10 - Android 11
***
***
## Ejecución del Perfilamiento en Dispositivo Xiaomi M2102J20SG - Xioami Poco X3 Pro. Android 12
### HU-01
CPU Max 26%
Memoria Max 173MB
Memoria Min 78MB
![image](https://github.com/cczapatat/isoftapps-moviles-misw4203/assets/142272491/928b6342-561f-49d1-9f75-ecd04de07472)
### HU-02
CPU Max 21%
Memoria Max 193MB
Memoria Min 93MB
![image](https://github.com/cczapatat/isoftapps-moviles-misw4203/assets/142272491/3149e171-6b70-412a-8fce-c7e08e2c7b0b)
***
## Ejecución del Perfilamiento en Dispositivo Xiaomi M2101K7BL - Xioami Redmi Note 11. Android 13
### HU-01
CPU Max 30%
Memoria Max 208MB
Memoria Min 125MB
![image](https://github.com/cczapatat/isoftapps-moviles-misw4203/assets/142317192/485b1c1d-7573-41a4-858c-ad5e65d53cda)

### HU-02
CPU Max 25%
Memoria Max 184MB
Memoria Min 120MB
![image](https://github.com/cczapatat/isoftapps-moviles-misw4203/assets/142317192/7ecdd1ae-dcb9-4475-b786-2a9ad705532e)
***
## Ejecución del Perfilamiento en Dispositivo Samsung SM-A013M - Android 10
### HU-01
CPU Max 61%
Memoria Max 150MB
Memoria Min 56MB
![image](https://github.com/cczapatat/isoftapps-moviles-misw4203/assets/142317192/3dde226c-a618-4d85-a4ca-6eeaf6dc2d96)

### HU-02
CPU Max 77%
Memoria Max 100MB
Memoria Min 30MB
![image](https://github.com/cczapatat/isoftapps-moviles-misw4203/assets/142317192/49359fd5-f700-452e-bf89-a90c71c11f95)
***
## Ejecución del Perfilamiento en Dispositivo Huawei P30 Pro - Android 10.0
### HU-01
Durante la ejecución del análisis de perfilamiento para la HU-01 en este dispostivo se logró evidenciar lo siguiente:  
* **Porcentaje CPU Máximo alcanzado:** 16%
* **Memoria Máxima consumida:** 152MB
* **Memoria Mínima consumida:** 152MB

A continuación se adjunta una imagen de la ejecución del análisis de perfilamiento para esta historia de usuario:

![Screenshot 2024-04-30 at 22 26 03](https://github.com/cczapatat/isoftapps-moviles-misw4203/assets/140226923/9d3cf680-570e-4e02-83f2-ff651b319c13)
### HU-02
Durante la ejecución del análisis de perfilamiento para la HU-01 en este dispostivo se logró evidenciar lo siguiente:  
* **Porcentaje CPU Máximo alcanzado:** 20%
* **Memoria Máxima consumida:** 178,7MB
* **Memoria Mínima consumida:** 50MB

A continuación se adjunta una imagen de la ejecución del análisis de perfilamiento para esta historia de usuario:
![Screenshot 2024-04-30 at 22 28 10](https://github.com/cczapatat/isoftapps-moviles-misw4203/assets/140226923/35918dce-1285-4fbe-a752-612a8e6cdfa4)
***
## Ejecución del Perfilamiento en Dispositivo Samsung S10 - Android 11
### HU-01
CPU Max 11%
Memoria Max 172MB
Memoria Min 57,5MB
![image](https://github.com/cczapatat/isoftapps-moviles-misw4203/assets/142464807/e516171f-2016-446e-8c21-a835758f0625)
### HU-02
CPU Max 43%
Memoria Max 185MB
Memoria Min 42,5MB

![image](https://github.com/cczapatat/isoftapps-moviles-misw4203/assets/142464807/4cf8da32-a566-4615-b904-a444a57a61f7)
--------
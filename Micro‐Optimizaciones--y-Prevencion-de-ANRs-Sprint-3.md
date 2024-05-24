# Micro-Optimizaciones Sprint 3
***

Adicional a las implementaciones y micro-optimizaciones realizadas en la entrega 2 ([link](https://github.com/cczapatat/isoftapps-moviles-misw4203/wiki/Micro%E2%80%90Optimizaciones-Sprint-2)), las siguientes fueron las micro-optimizaciones realizadas durante el desarrollo de las historias de usuario del Sprint 3: 
***

## Uso de Corrutinas para no bloquear el hilo principal y evitar ANRs

![Screenshot 2024-05-22 at 23 20 15](https://github.com/cczapatat/isoftapps-moviles-misw4203/assets/140226923/992e584f-9b35-467f-90c1-6a04ac6fea21)

Como se puede observar en la anterior imagen en el **NetworkServiceAdaptar** hacemos uso de corrutinas para hacer los respectivos llamados al servicio backend y de esta forma evitar blockear el hilo principal, lo que podria terminar en un mal performance o funcionamiento de la aplicacion. Asi, por ejemplo, en la funcion **addTrackToAlbum** se hace uso de una corrutina en la que se hace llamado al servicio post para agregar canciones y en caso de que el resultado de la peticion sea exitoso, se procede a mapear la respuesta obtenida en un JsonObject a un objeto de tipo **track**. Por lo contrario, si se obtiene error, se hace uso de la funcion **resumeWithException** del objeto context para retornar la exepcion obtenida. 
<br>
***

## Persistencia de Datos en BD Local Room en el App para mejorar el Desempeño

![Screenshot 2024-05-22 at 23 31 27](https://github.com/cczapatat/isoftapps-moviles-misw4203/assets/140226923/bfc4144c-05f6-4fc8-972d-9a355f0d65f3)

Como se puede observar en la anterior imagen para un mejor performance de la app, se hace la implementación del **CollectorDao** esto con el fin de persistir en una BD Local en el dispositivo las colecciones retornadas por el backend de vinilos. Esta interfaz tiene 2 funciones: la funcion **getAll**, mediante la cual se obtendrán todas las colleciones persistidas en la bd y la funcion **insertManyRow** por la cual será posible persistir en la bd todos los items retornados por el servicio backend de vinilos en la bd room local en al disposivo en el que ha sido instalada el app. 
<br>
***

## Obtención de Datos en BD Local Cuando no hay acceso a internet

![Screenshot 2024-05-22 at 23 12 51](https://github.com/cczapatat/isoftapps-moviles-misw4203/assets/140226923/024fd2cf-290a-4634-b446-105317e9a166)

Como se puede observar en la anterior imagen en el **CollectorDetailRepository** se hace la implementacion de la funcion **isInternetAvailable** con el objetivo de identificar si en el momento en que es invocada la funcion el dispositivo tiene acceso a internet o no para saber cual va a ser la fuente de la cual se van a obtener los datos. En caso de que haya tal conexion a internet, se invocará el llamado al servicio. De lo contrario se invocara a la funcion **getAll** del objeto *collectorAlbumDao* para retornar y por ende mostrar visualmente dicha data y de esta forma afectar lo menor posible la experiencia del usuario y garantizar el correcto funcionamiento del APP cuando no se tiene acceso a internet. 
<br>
***


# Como Evitar 
***

* Utilizamos en el Network Service Adaptarte a traves de la libreria Volley se hace uso de corrutinas con el objetivo de: 

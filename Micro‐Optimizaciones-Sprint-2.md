# Micro-Optimizaciones Sprint 2
***


***

## Micro-Optimizaciones sugeridas por Android Lint

Para visualizar los cambios ir al siguiente enlace de Pull Request: [Enlace](https://github.com/cczapatat/isoftapps-moviles-misw4203/pull/91)
***

***

## Micro-Optimizaciones por desarrollador

| Evitar re-pintar los menús de navegación, cuando se da click sobre el indice de la vista visible en momento |
|----|
| <table><thead><tr><th>Antes</th><th>Después</th></tr></thead><tbody><tr><td>![image](https://github.com/cczapatat/isoftapps-moviles-misw4203/assets/142272491/e2e1c6a7-7552-4940-bb0a-6791dcf568ca)</td><td>![image](https://github.com/cczapatat/isoftapps-moviles-misw4203/assets/142272491/3e6dd462-c2a8-4968-bd97-4e814d0ba171)</td></tr></tbody></table> |

| Uso de courutinas para solicitudes HTTP |
|----|
| <table><thead><tr><th>Antes</th><th>Después</th></tr></thead><tbody><tr><td>![image](https://github.com/cczapatat/isoftapps-moviles-misw4203/assets/142272491/3b1ca123-e42d-4b44-a91b-d24038451026)</td><td>![image](https://github.com/cczapatat/isoftapps-moviles-misw4203/assets/142272491/758c5ad0-cdc5-4e1c-950c-777e6d04be7d)</td></tr></tbody></table> |

| Eliminación de importaciones no utilizadas |
|----|
| <table><thead><tr><th>Antes</th><th>Después</th></tr></thead><tbody><tr><td>![image](https://github.com/cczapatat/isoftapps-moviles-misw4203/assets/142272491/781b5ddf-e625-4e98-92d4-e7cb368bf69f)</td><td>![image](https://github.com/cczapatat/isoftapps-moviles-misw4203/assets/142272491/c4d503a8-f289-48ca-9511-703db6028b88)</td></tr></tbody></table> |

| Eliminación de variables sin proposito corto, reemplazables |
|----|
| <table><thead><tr><th>Antes</th><th>Después</th></tr></thead><tbody><tr><td>![image](https://github.com/cczapatat/isoftapps-moviles-misw4203/assets/142272491/921346e5-2609-42fa-901b-8df5421dc537)</td><td>![image](https://github.com/cczapatat/isoftapps-moviles-misw4203/assets/142272491/6d50add8-57e9-467f-8652-11844acb449f)</td></tr><tr><td></td><td></td></tr><tr><td>
![Screenshot 2024-05-07 at 21 56 17](https://github.com/cczapatat/isoftapps-moviles-misw4203/assets/140226923/5b21b02a-d287-4fdf-b50c-a2f73dc82b40)</td><td>![Screenshot 2024-05-07 at 21 56 24](https://github.com/cczapatat/isoftapps-moviles-misw4203/assets/140226923/ccecf331-5613-4aa0-801c-e0aa67ddea02)</td></tr></tbody></table> |
| <table><tbody><tr><td>![image](https://github.com/cczapatat/isoftapps-moviles-misw4203/assets/142272491/ae7db68d-77c7-44ad-9a3a-77322fced124)</td><td>![image](https://github.com/cczapatat/isoftapps-moviles-misw4203/assets/142272491/c7e13e83-4c99-4295-bed4-bdc648a5a2d9)</td></tr></tbody></table> |


| Declaracion de variables fuera del for loop para getAlbums |
|----|
| <table><thead><tr><th>Antes</th><th>Después</th></tr></thead><tbody><tr><td>![image](https://github.com/cczapatat/isoftapps-moviles-misw4203/assets/142317192/fb37665d-6fab-47bf-9341-209b76f7081c)</td><td>![image](https://github.com/cczapatat/isoftapps-moviles-misw4203/assets/142317192/1062b720-247d-4021-b4fd-e502998efe9e)</td></tr></tbody></table> |

| Declaracion de variables fuera del for loop para getAlbumById |
|----|
| <table><thead><tr><th>Antes</th><th>Después</th></tr></thead><tbody><tr><td>![image](https://github.com/cczapatat/isoftapps-moviles-misw4203/assets/142317192/c4d988b8-d304-4ccd-a04e-2c27fa2de3e2)</td><td>![image](https://github.com/cczapatat/isoftapps-moviles-misw4203/assets/142317192/b75b1542-9d9e-4ced-8b85-adaff780b824)
</td></tr></tbody></table> |

| Declaracion de variables fuera del for loop para getArtists |
|----|
| <table><thead><tr><th>Antes</th><th>Después</th></tr></thead><tbody><tr><td>![image](https://github.com/cczapatat/isoftapps-moviles-misw4203/assets/142317192/f1d4c64c-edf7-4643-8dc9-2fa54d2b3c67)</td><td>![image](https://github.com/cczapatat/isoftapps-moviles-misw4203/assets/142317192/c698b8d3-1cd6-464f-88db-8359b1008f96)</td></tr></tbody></table> |

| Eliminacion de Import no usados |
|----|
| <table><thead><tr><th>Antes</th><th>Después</th></tr></thead><tbody><tr><td>
![Screenshot 2024-05-07 at 21 38 01](https://github.com/cczapatat/isoftapps-moviles-misw4203/assets/140226923/62f49bc5-f03f-48f5-a7c1-1f636be7b3c3)</td><td>![Screenshot 2024-05-07 at 21 38 07](https://github.com/cczapatat/isoftapps-moviles-misw4203/assets/140226923/753a23d5-50d6-4518-acb6-707c4309ee01)</td></tr></tbody></table> |

| Solo filtrar albumes cuando la longitud del Query String es mayor o igual a 3 caracteres |
|----|
| <table><thead><tr><th>Antes</th><th>Después</th></tr></thead><tbody><tr><td>
![Screenshot 2024-05-07 at 21 37 32](https://github.com/cczapatat/isoftapps-moviles-misw4203/assets/140226923/571631b9-dfe0-4bb2-a9d6-2fdfd8a3cc33)</td><td>![Screenshot 2024-05-07 at 21 37 37](https://github.com/cczapatat/isoftapps-moviles-misw4203/assets/140226923/df3455ad-84bb-4263-bc10-c3f7c1539a28)</td></tr></tbody></table> |

| Solo filtrar artistas cuando la longitud del Query String es mayor o igual a 3 caracteres |
|----|
| <table><thead><tr><th>Antes</th><th>Después</th></tr></thead><tbody><tr><td>
![Screenshot 2024-05-07 at 21 56 48](https://github.com/cczapatat/isoftapps-moviles-misw4203/assets/140226923/c62d8751-9cee-4ae8-9ddd-f0214874668b)</td><td>![Screenshot 2024-05-07 at 21 56 53](https://github.com/cczapatat/isoftapps-moviles-misw4203/assets/140226923/9844a0a4-b440-4ab0-a039-b7045f2032d6)</td></tr></tbody></table> |

| Se eliminan propiedades de data class no utilizadas en el app |
|----|
| <table><thead><tr><th>Antes</th><th>Después</th></tr></thead><tbody><tr><td>![image](https://github.com/cczapatat/isoftapps-moviles-misw4203/assets/142272491/68735935-b600-4db8-a460-097505bc3ddd)</td><td>![image](https://github.com/cczapatat/isoftapps-moviles-misw4203/assets/142272491/cd98ccc1-5267-4bad-99ce-e40d15fb054b)</td></tr></tbody></table> |
| <table><thead><tr><th>Antes</th><th>Después</th></tr></thead><tbody><tr><td>![image](https://github.com/cczapatat/isoftapps-moviles-misw4203/assets/142272491/968c3439-70ea-41e5-abc6-f3f49ee3e22f)</td><td>![image](https://github.com/cczapatat/isoftapps-moviles-misw4203/assets/142272491/cb28e207-d64a-4d20-81d8-9fd1aac2589d)</td></tr></tbody></table> |

| Uso de cache sobre imagenes - Creación de PicassoWrapper |
|----|
| <table><thead><tr><th>Antes</th><th>Después</th></tr></thead><tbody><tr><td></td><td>![image](https://github.com/cczapatat/isoftapps-moviles-misw4203/assets/142272491/1ca54e0e-55d7-4388-975c-362275be3542)</td></tr><tr><td>![image](https://github.com/cczapatat/isoftapps-moviles-misw4203/assets/142272491/c6f2e0ff-f35b-40b9-8fca-57dabd2d1c06)</td><td>![image](https://github.com/cczapatat/isoftapps-moviles-misw4203/assets/142272491/2c2f4423-0246-458e-801c-1a0849df9bc7)</td></tr></tbody></table> |
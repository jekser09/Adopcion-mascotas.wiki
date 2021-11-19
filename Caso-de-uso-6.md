## Identificación

| Campo| Información|
| -----| ---- |
| Autor | Johand Castro - 28/09/2021 |
| Nombre | Manejo de información de las mascotas (eliminar) |
| Descripción | El programa es capaz de buscar la información y eliminarla.|
| Datos entrada | id, nombre |
| Datos salida | N/A |
| Actor | Administrador|
| Requerimiento  base  | Requerimiento 4 |
| Precondiciones  | Estar autenticado como usuario administrador |
| Postcondiciones | N/A |
| Mockup| pendiente |

## Flujo

| Actor | Sistema|
| -----| ---- |
| 1. Busca la información de la mascota a través del "id" o "nombre" de la mascota |  |
| 2. Rellena los campos correspondientes | |
| 3. presiona el botón "Buscar"| 4. Validar que los campos no estén vacíos |
| | 6.validar que los datos existan |
| | 7. busca la información |
| | 8. muestra la información |
| | 9. Habilita el botón "Eliminar" |
| 10. Presiona el botón "Eliminar" | 11. Borra la información de la persistencia |
| | 12. Persiste la información actualizada |



## Excepciones

| Paso | Solución|
| -----| ---- |
| 1. Los datos son vacíos | 1.1 No busca |
| | 1.2 Mensaje en pantalla "Campos vacíos"|
| 2. No existen los datos | 2.1 No busca|
| |2.2 Mensaje en pantalla "Esta información no existe" |

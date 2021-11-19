## Identificación

| Campo| Información|
| -----| ---- |
| Autor | Johand Castro - 28/09/2021 |
| Nombre | Manejo de información de las mascotas (editar) |
| Descripción | El programa es capaz de buscar la información y modificarla.|
| Datos entrada | vacunas, fotos, enfermedades |
| Datos salida | N/A |
| Actor | Administrador|
| Requerimiento  base  | Requerimiento 4|
| Precondiciones  | nombre, enfermedades, Autenticarse como usuario administrador |
| Postcondiciones | N/A |
| Mockup| pendiente |

## Flujo

| Actor | Sistema|
| -----| ---- |
| 1. Busca la información de la mascota a través del "id" o "nombre" de la mascota |  |
| 2. Rellena los campos correspondientes | |
| 3. presiona el botón "Buscar"| 4. Validar que los campos no estén vacíos |
| | 5. validar que los datos existan |
| | 6. busca la información |
| | 7. muestra la información |
| | 8. Habilita los campos |
| 9. Rellena los campos correspondientes | |
| 10. Presiona el botón "actualizar" | 11. Validar que los campos no estén vacíos |
| | 12. validar que el tipo de datos sean correctos |
| | 13. Actualizar la información en persistencia |
| | 14. Persistir la información |
| | 15. Mensaje de éxito "Cambios realizados" |
| | 16. Mostrar mensaje en pantalla |

## Excepciones

| Paso | Solución|
| -----| ---- |
| 1. Los datos son vacíos | 1.1.1 No busca |
| | 1.1.2 Mensaje en pantalla "Campos vacíos"|
| | 1.2.1 No Edita |
| | 1.2.2 Mensaje en pantalla "Campos vacíos"|
| 2. Tipo de dato incorrecto | 2.1 No Edita |
| | 2.2 Mensaje en pantalla "Datos incorrectos-"|
| 3. No existen los datos | 3.1.1 No busca|
| |3.1.2 Mensaje en pantalla "Esta información no existe" |
| | 3.2.1 No Edita |
| | 3.2.2 Mensaje en pantalla "Esta información no existe"|
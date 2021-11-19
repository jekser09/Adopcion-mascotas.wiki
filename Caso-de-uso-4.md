## Identificación

| Campo| Información|
| -----| ---- |
| Autor | Johand Castro - 28/09/2021 |
| Nombre | Manejo de información de las mascotas (visualizar) |
| Descripción | El programa es capaz de buscar la información y mostrarla.|
| Datos entrada | id, Nombre|
| Datos salida | N/A |
| Actor | Adoptante, Administrador |
| Requerimiento  base  | Requerimiento 4|
| Precondiciones  | Autenticado como usuario adoptante o usuario administrador |
| Postcondiciones | N/A |
| Mockup | pendiente |

## Flujo

| Actor | Sistema |
| ----- | ------- |
| 1. Busca la información de la mascota a través del "id" o "nombre" de la mascota |  |
| 2. Rellena los campos correspondientes | |
| 3. presiona el botón "Buscar"| 4. Validar que los campos no estén vacíos |
||5. validar que los datos existan |
||6. busca la información |
||7. muestra la información |

## Excepciones

| Paso | Solución|
| -----| ---- |
| 1. Los datos son vacíos | 1.1. No busca |
| | 1.2. Mensaje en pantalla "Campos vacíos"|
| 2. No existen los datos | 2.1 No busca|
| |2.2 Mensaje en pantalla "Esta información no existe" |
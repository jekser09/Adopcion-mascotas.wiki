## Identificación

| Campo| Información|
| -----| ---- |
| Autor | Johand Castro - 28/09/2021 |
| Nombre | Almacenar información de las mascotas|
| Descripción | Se deberá llenar los campos correspondientes al formulario para almacenar la información de las mascotas: Nombre, id generado automáticamente, tipo de animal, raza, vacunas, enfermedades, edad, fecha de ingreso y fecha en la que es adoptada (Este campo solo será rellenado cuando se produzca la adopción), persistir la información; todos los campos deben estar diligenciados obligatoriamente porque esta información es importante para efectuar una adopción|
| Datos entrada| Nombre, Tipo de animal, Raza, Vacunas, Enfermedades, Edad|
| Datos salida| N/A |
| Actor | Administrador|
| Requerimiento  base  | 3 |
| Precondiciones  | Autenticarse como "Administrador", estar en la pestaña "agregar mascota" |
| Postcondiciones | N/A |
| Mockup| pendiente |

## Flujo

| Actor | Sistema|
| -----| ---- |
| 1. Digita los datos |  |
| 2. Hacer clic sobre botón "Registrar"| 3. Validar que los datos no estén vacíos|
| | 4. validar que el tipo de datos sea correcto|
| | 5. Persistir la información, y devolver mensaje de éxito |
| | 6. mensaje "mascota agregada" |
| | 7. Mostrar mensaje pantalla|

## Excepciones

| Paso | Solución |
| ---- | -------- |
| 1. Los datos no son vacíos | 1.1. No almaceno|
||1.2. Mensaje en pantalla "Campos vacíos"|
| 2.El tipo de datos ingresado es incorrecto|2.1 NO almaceno|
||2.2. Mensaje en pantalla "tipos de datos incorrectos" |
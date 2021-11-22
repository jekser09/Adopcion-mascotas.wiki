## Identificación

| Campo| Información|
| -----| ---- |
| Autor | Johand Castro - 28/09/2021 |
| Nombre | Almacenar información del usuario|
| Descripción | Se deberá llenar los campos correspondientes al formulario para la creación de un usuario adoptante: cedula, nombre completo, dirección, email, contraseña, edad, foto, id mascota (este dato solo se agregara en el caso de que el usuario adopte una mascota) y persistir la información, todos los campos deben estar diligenciados obligatoriamente porque esta información es importante para efectuar una adopción, cuando la información esté persistida esta misma le servirá para acceder a la aplicación como usuario "adoptante" y el cual tendrá la capacidad de visualizar la lista de mascotas, visualizar, rellenar y enviar el formulario para que se le habiliten las adopciones y generar solicitudes de adopción|
| Datos entrada| No. Cedula, Nombre Completo, Dirección, Email, Contraseña, Foto |
| Datos salida| N/A |
| Actor | Usuario "Adoptante" |
| Requerimiento  base  | 2 y 7 |
| Precondiciones  | Estar en la pestaña de registro |
| Postcondiciones | N/A |
| Mockup| ![Mockups registro](https://user-images.githubusercontent.com/90292836/137999569-fd70f63c-9f9f-4edf-bd7e-b1456543b12f.jpg) |

## Flujo

| Actor | Sistema |
| ---*- | ------- |
| 1. Digita los datos |  |
| 2. Hacer clic sobre botón "Registrar"| 3. Validar que los datos no estén vacíos|
||4. Persistir la información, y devolver mensaje de éxito |
||5. Mostrar en pantalla el mensaje de éxito |

## Excepciones

| Paso | Solución |
| ---- | -------- |
| 1. Los datos están vacíos | 1.1. No almacena|
||1.2. Mensaje en pantalla "Campos vacíos"|
| 2. Tipo de datos incorrecto| 2.1 No almacena|
||2.2 Mensaje en pantalla "Datos incorrectos"|
## Identificación

| Campo| Información|
| -----| ---- |
| Autor | Johand Castro - 28/09/2021 |
| Nombre | Creación de perfiles (Empleado) |
| Descripción | Este perfil será creado por un usuario "administrador", en la ventana correspondiente se rellenará la siguiente información del empleado nombre completo, email, Cedula (Id) y contraseña; este usuario será capaz de visualizar la lista de mascotas, visualizar la lista de formularios y aprobarlos o desaprobarlos y también podrá visualizar la lista de solicitudes de adopción y podrá aprobarlas o desaprobarlas |
| Datos entrada | Nombre, email, cedula (Id), contraseña |
| Datos salida | N/A |
| Actor | Administrador |
| Requerimiento  base  | Requerimiento 6 |
| Precondiciones  | Estar autenticado como usuario administrador|
| Postcondiciones | N/A |
| Mockup| pendiente |

## Flujo

| Actor | Sistema|
| -----| ---- |
| 1. Rellenar los campos de inicio de sesión | 2. Validar que los campos no estén vacíos |
||3. Validar que los datos ingresados existan |
||4. Mostrar Pantalla del usuario administrador |
| 5. Ingresar a la pestaña "Nuevo empleado"| 6. mostrar pestaña "Nuevo empleado" |
| 6. Rellenar los campos correspondientes ||
| 7. Presionar el botón "Agregar" | 8.Validar que los campos no este vacíos |
||9. Validar que el tipo de datos sean correctos |
||10. Validar que el Id no sea repetido |
||11. Persistir la información |
||12. mensaje "Empleado Agregado con éxito" |
||13. Mostrar mensaje en pantalla |

## Excepciones

| Paso | Solución |
| ---- | ---- |
| 1. Los datos son vacíos | 1.1.1 No autentica |
||1.1.2 Mensaje en pantalla "Campos vacíos" |
||1.2.1 No Guarda |
||1.2.2 Mensaje en pantalla "Campos vacíos" |
| 2. No existen los datos | 2.1 No autentica |
||2.2 mensaje "Esta información no existe" |
||2.3 mostrar mensaje en pantalla |
| 3. Tipo de dato incorrecto | 3.1 No guarda |
||3.2 mensaje "Dato incorrecto por favor cámbielo" |
||3.3 mostrar mensaje en pantalla |
| 4. Id repetido | 4.1 No guarda |
||4.2 mensaje "Esta identificación ya existe" |
||4.3 mostrar mensaje en pantalla |
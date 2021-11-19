## Identificación

| Campo| Información|
| -----| ---- |
| Autor | Johand Castro - 28/09/2021 |
| Nombre | Creación de perfiles (Administrador) |
| Descripción | Para la creación de este perfil el programa debe tener un perfil previamente definido por el desarrollador para poder modificar sus datos de autenticación|
| Datos entrada | id, contraseña |
| Datos salida | N/A |
| Actor | Usuario |
| Requerimiento  base  | Requerimiento 6 |
| Precondiciones  | Autenticarse con los datos preestablecidos del desarrollador |
| Postcondiciones | N/A |
| Mockup| ![Mockups-Sesión Iniciada-Admin](https://user-images.githubusercontent.com/90292836/139343178-8038b0f9-4863-47cd-b971-20d867976f42.jpg) |

## Flujo

| Actor | Sistema|
| -----| ---- |
| 1. Rellenar los campos de inicio de sesión | 2. Validar que los campos no estén vacíos |
||3. Validar que los datos ingresados existan |
||4. Mostrar Pantalla del usuario administrador |

## Excepciones

| Paso | Solución |
| ---- | ---- |
| 1. Los datos son vacíos | 1.2 No autentica |
||1.3 Mensaje en pantalla "Campos vacíos"|
| 2. No existen los datos | 2.1 No autentica |
||2.2 "Esta información no existe" |
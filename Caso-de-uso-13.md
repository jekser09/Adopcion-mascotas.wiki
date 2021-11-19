## Identificación
| Campo | Información|
| ----- | ---------- |
| Autor | Johand Castro - 28/09/2021 |
| Nombre | Aprobación de adopción |
| Descripción | Un usuario "Empleado" o "Administrador" Podrá visualizar la lista de solicitudes de adopción y tendrá la capacidad aprobarla o desaprobarla, cuando revise la solicitud de adopción podrá visualizar la información del usuario que realizo la solicitud y la información de la mascota solicitada |
| Datos entrada| N/A |
| Datos salida| N/A |
| Actor | Usuario "Adoptante" |
| Requerimiento  base  | 8 |
| Precondiciones  | Estar autenticado como usuario "Administrador" o "Empleado" |
| Postcondiciones | N/A |
| Mockup | pendiente |

## Flujo

| Actor | Sistema |
| ----- | ------- |
| 1. Se autentica como "Administrador" o "empleado" |  |
| 2. Ingresa a la pestaña adopciones | 3. Muestra la lista de solicitudes de adopción |
| 4. Selecciona la solicitud deseada | 5. Muestra la información del adoptante y de la mascota |
| 6. Presiona el botón "aprobar"  | 7. Mensaje de éxito "Adopción realizada" |
||8. Mostrar mensaje en pantalla |
||9. Asocia la mascota adoptada al usuario "adoptante" correspondiente |
||10. Mensaje de información "Tu solicitud ha sido aprobada felicidades" |
||11. Mostrar mensaje en pantalla cuando se autentique el usuario "Adoptante correspondiente" |



## Excepciones

| Paso | Solución |
| ---- | -------- |
| N/A | N/A |
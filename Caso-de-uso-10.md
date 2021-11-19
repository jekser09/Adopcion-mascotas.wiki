## Identificación
| Campo | Información|
| ----- | ---------- |
| Autor | Johand Castro - 28/09/2021 |
| Nombre | Aprobación de formulario |
| Descripción | Cuando un usuario se autentica como "empleado" o "administrador" podrá visualizar una pestaña llamada "Formularios pendientes", allí habrá una lista de los formularios enviados por los usuarios "adoptante" y podrá dar clic a cualquier formulario para visualizar la información enviada  y tendrá la opción de aprobar o desaprobar dicho formulario. |
| Datos entrada| N/A|
| Datos salida| N/A |
| Actor | Usuario Empleado |
| Requerimiento  base  | 5 |
| Precondiciones  | Estar autenticado como usuario "Empleado" o "Administrador" |
| Postcondiciones | Si el formulario es aprobado por el "empleado" o "administrador" se la habilitaran las solicitudes de adopción al usuario asociado al formulario |
| Mockup | pendiente |

## Flujo

| Actor | Sistema |
| ----- | ------- |
| 1. Se autentica como "empleado" o "administrador |  |
| 2. Hacer clic sobre la pestaña "Formularios pendientes" | 3. Valida que exista como mínimo un formulario pendiente |
||4. Muestra la lista de formularios pendientes |
| 5. Hace clic en el formulario que desea visualizar | 6. Muestra la información |
| 7. Presiona el botón "aprobar" | 8. Habilita las solicitudes de adopción para el usuario asociado al formulario |
||9. Mensaje de éxito "Información aprobada" |
||10. Mostrar Mensaje en pantalla |
||11. Deshabilitar pestaña del formulario en el usuario "adoptante" correspondiente |

## Excepciones

| Paso | Solución |
| ---- | -------- |
| 1. No existen formularios pendientes | 1.1. mensaje "Sin formularios pendientes" |
||1.2 mostrar mensaje en pantalla |
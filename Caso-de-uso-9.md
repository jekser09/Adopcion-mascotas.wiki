## Identificación
| Campo | Información|
| ----- | ---------- |
| Autor | Johand Castro - 28/09/2021 |
| Nombre | Formulario de adopción |
| Descripción | Se deberá rellenar un formulario obligatorio que será aprobado o desaprobado por un usuario administrador o empleado con el fin de autorizar o no que un usuario adoptante pueda generar una solicitud de adopción, en esta pestaña también habrá un enlace para descargar un compromiso de adopción; la siguiente información será solicitada en el formulario: Foto del Documento de identidad cedula, documento que demuestre que la persona es dueña de la casa donde vive, fotos de el lugar donde viviría la mascota, documentos que demuestren que la persona posee el dinero para sustentar el cuidado de la mascota y el compromiso de adopción firmado|
| Datos entrada| Foto del Documento de identidad (cedula), documento que demuestre que la persona es dueña de la casa donde vive, fotos de el lugar donde viviría la mascota, documentos que demuestren que la persona posee el dinero para sustentar el cuidado de la mascota, compromiso de adopción firmado |
| Datos salida| N/A |
| Actor | Usuario adoptante |
| Requerimiento  base  | 5 |
| Precondiciones  | Estar autenticado como usuario "adoptante" |
| Postcondiciones | Si la información suministrada en el formulario es aprobada el usuario podrá generar solicitudes de adopción, en caso contrario esta opción permanecerá deshabilitada |
| Mockup | pendiente |

## Flujo

| Actor | Sistema |
| ----- | ------- |
| 1. Rellena los campos correspondientes |  |
| 2. Hacer clic sobre el botón "Enviar formulario"| 3. Validar que los campos no estén vacíos|
||4. persistir la información |
||5. mensaje "formulario enviado" |
||6. Mostrar mensaje en pantalla |
||7. Deshabilitar pestaña del formulario |

## Excepciones

| Paso | Solución |
| ---- | -------- |
| 1. Los datos están vacíos | 1.1. No almacena |
||1.2 Mensaje "Campos vacíos" |
||1.3 mostrar mensaje en pantalla |
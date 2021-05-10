### Agendar y guardar una cita
## Identificación
|Campo|Información|
|----|----|
|Autor |SikeAdore - 21/04/2021|
|Nombre | Agendar y guardar| 
|Descripción | Agendar una cita capturando los datos del cliente, seleccionando la fecha, seleccionando la hora dependiendo de la disponibilidad, el tipo de cita se selecciona de una lista de opciones y se selecciona la opción de si pertenece o no el paciente a la EPS| 
|Datos de entrada |Nombre del paciente, Documento de identidad del paciente, Fecha de la cita, Hora de la cita y si pertenece o no a la EPS|
|Datos de salida |N/A |
|Actor |Usuario |
|Requerimiento base |RQ_001 |
|Precondiciones |Cargar la lista de los tipos de cita y las horas disponibles de cada fecha|
|Postcondiciones |Regresar a la pantalla que lo invocó |
|Mockup| ![AgendarCita](https://user-images.githubusercontent.com/82914965/115658033-97139280-a2fd-11eb-8283-16a7d82339c3.PNG)|

## Flujo 
|Actor |Sistema |
|------|--------|
|1.Registrar los datos de entrada||
|2.Hacer click sobre el botón "Agendar Cita"||
||3.Validar que los datos no estén vacíos |
||4.Validar que la fecha sea la de hoy o mayor y que la hora sea este disponible |
||5.Persistir la información y dar el mensaje de éxito |
||6.Regresar a la pantalla principal |

## Excepciones
|Paso |Solución |
|-----|---------|
|3.Los datos son vacíos |3.1.No almacena|
||3.2.Mensaje "Campos incompletos"|
||3.3.Volver a la ventana de Agendar Cita|
|Hacer click sobre el botón "Cancelar" |Cerrar la ventana de Agendar Cita y volver a la pantalla principal|
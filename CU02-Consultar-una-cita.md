### Consultar una cita
## Identificación
|Campo |Información |
|----|----|
|Autor |SikeAdore - 21/04/2021|
|Nombre | Consulta citas| 
|Descripción |Consultar la o las citas que se encuentran agendadas de un paciente mediante el documento de identidad, mostrando la fecha programada para la cita, la especialidad de la misma y si tiene algún costo. | 
|Datos de entrada |Documento de identidad del paciente|
|Datos de salida |N/A |
|Actor |Usuario |
|Requerimiento base |RQ_003 |
|Precondiciones |N/A|
|Postcondiciones |Mostrar en una ventana los datos de la cita |
|Mockup| ![Capture](https://user-images.githubusercontent.com/82914965/116617622-ac8f4a80-a903-11eb-9f87-8f09ddd58756.PNG)|
|Mockup ventana mostrar datos|![Consultar](https://user-images.githubusercontent.com/82914965/116617962-14459580-a904-11eb-9f17-8a9f61ae261c.PNG)|

## Flujo 
|Actor |Sistema |
|------|--------|
|1.Registrar el dato de entrada||
|2.Hacer click sobre el botón de buscar (lupa)|3.Validar que los datos no estén vacíos |
||4.Buscar en la base de datos todas las citas que coincidan con el documento |
||5.Cargar los datos de la o las citas encontradas una tabla |
|6.Seleccionar la cita a consultar y dar click en el botón "Consultar"| 7.Cargar los datos de la cita seleccionada en una nueva ventana|

## Excepciones
|Paso |Solución |
|-----|---------|
|3.Los datos son vacíos |3.1.No almacena|
||3.2.Mensaje "Campos incompletos"|
||3.3.Volver a la ventana de Agendar Cita|
|Hacer click sobre el botón "Cancelar" |Cerrar la ventana de Agendar Cita y volver a la pantalla principal|
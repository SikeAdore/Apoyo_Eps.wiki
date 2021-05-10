### Consultar una cita
## Identificación
|Campo |Información |
|----|----|
|Autor |SikeAdore - 21/04/2021|
|Nombre |Modificar una cita| 
|Descripción |Consultar la o las citas que se encuentran agendadas de un paciente mediante el documento de identidad del paciente. Seleccionar una cita que se encuentra agendada de un paciente, permitiendo el cambio de nombre, documento fecha, hora, especialidad y si pertenece o no a la EPS. | 
|Datos de entrada |Documento de identidad del paciente, nombre, fecha, hora, especialidad, si pertenece o no a la EPS|
|Datos de salida |N/A |
|Actor |Usuario |
|Requerimiento base |RQ_007 |
|Precondiciones |N/A|
|Postcondiciones |Guardar las modificaciones hechas en una cita |
|Mockup| ![Capture](https://user-images.githubusercontent.com/82914965/116617622-ac8f4a80-a903-11eb-9f87-8f09ddd58756.PNG)|
|Mockup ventana mostrar datos|![Consultar](https://user-images.githubusercontent.com/82914965/116617962-14459580-a904-11eb-9f17-8a9f61ae261c.PNG)|

## Flujo 
|Actor |Sistema |
|------|--------|
|1.Registrar el dato de entrada||
|2.Hacer click sobre el botón de buscar (lupa)|3.Validar que los datos no estén vacíos |
||4.Buscar en la base de datos todas las citas que coincidan con el documento |
||5.Cargar los datos de la o las citas encontradas en la tabla "Citas Agendadas" |
|6.Seleccionar la cita a consultar de la tabla "Citas Agendadas" y dar click en el botón "Consultar" | 7.Cargar los datos de la cita seleccionada en una nueva ventana|

## Excepciones
|Paso |Solución |
|-----|---------|
|3.El dato es vacío |3.1.Noo busca|
||3.2.Mensaje "Campo incompleto"|
||3.3.Volver a la ventana de Consultar Cita|

### Consultar una cita
## Identificación
|Campo |Información |
|----|----|
|Autor |SikeAdore - 21/04/2021|
|Nombre |Modificar una cita| 
|Descripción |Consultar la o las citas que se encuentran agendadas de un paciente mediante el documento de identidad del paciente. Seleccionar una cita que se encuentra agendada de un paciente, permitiendo el cambio de nombre, documento, fecha, hora, especialidad y si pertenece o no a la EPS. | 
|Datos de entrada |Documento de identidad del paciente, nombre, fecha, hora, especialidad, si pertenece o no a la EPS|
|Datos de salida |N/A |
|Actor |Usuario |
|Requerimiento base |RQ_007 |
|Precondiciones |N/A|
|Postcondiciones |Guardar las modificaciones hechas en una cita |
|Mockup| ![image](https://user-images.githubusercontent.com/82914965/117736215-bdba4000-b1bc-11eb-8b28-88381c2106c0.png)|


## Flujo 
|Actor |Sistema |
|------|--------|
|1.Registrar el dato de entrada (Documento de identidad del paciente)||
|2.Hacer click sobre el botón de buscar (lupa)||
||3.Validar que los datos no estén vacíos|
||4.Buscar en la base de datos todas las citas que coincidan con el documento |
||5.Cargar los datos de la o las citas encontradas en la tabla "Citas Agendadas" |
|6.Seleccionar la cita a consultar de la tabla "Citas Agendadas" y dar click en el botón "Consultar" ||
||7.Cargar los datos de la cita seleccionada en una nueva ventana (Modificar cita)|
|8.Registrar los datos a modificar (Documento de identidad del paciente, nombre, fecha, hora, especialidad, si pertenece o no a la EPS)||
|9.Dar click sobre el botón "Guardar"||
||10.Validar que los datos no estan vacíos|
||11.Validar que la fecha sea la de hoy o mayor y que la hora sea este disponible |
||12.Persistir la información y dar el mensaje de éxito |
||13.Regresar a la pantalla principal |


## Excepciones
|Paso |Solución |
|-----|---------|
|3.El dato es vacío (ventana consulta) |3.1.Noo busca|
||3.2.Mensaje "Campo incompleto"|
||3.3.Volver a la ventana de Consultar Cita|
|4.El dato es vacío (ventana consulta) |3.1.Noo busca|
||4.2.Mensaje "Campo incompleto"|
||4.3.Volver a la ventana de Modificar Cita|

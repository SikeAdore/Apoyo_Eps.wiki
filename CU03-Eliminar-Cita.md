### Eliminar una cita
## Identificación
|Campo |Información |
|----|----|
|Autor |SikeAdore - 21/04/2021|
|Nombre | Eliminar Cita| 
|Descripción |Consultar la o las citas que se encuentran agendadas de un paciente mediante el documento de identidad del paciente. Seleccionar la cita deseada y eliminarla. | 
|Datos de entrada |Documento de identidad del paciente|
|Datos de salida |N/A |
|Actor |Usuario |
|Requerimiento base |RQ_004 |
|Precondiciones |N/A|
|Postcondiciones |Enviar un mensaje de que se ha eliminado la cita seleccionada |
|Mockup| ![Capture](https://user-images.githubusercontent.com/82914965/116617622-ac8f4a80-a903-11eb-9f87-8f09ddd58756.PNG)|


## Flujo 
|Actor |Sistema |
|------|--------|
|1.Ingresar el dato de entrada (Documento de identidad del paciente)||
|2.Hacer click sobre el botón de buscar (lupa)||
||3.Validar que los datos no estén vacíos |
||4.Buscar en la base de datos todas las citas que coincidan con el documento |
||5.Cargar los datos de la o las citas encontradas en la tabla "Citas Agendadas" |
|6.Seleccionar la cita a consultar de la tabla "Citas Agendadas" y dar click en el botón "Eliminar" ||
||7.Eliminar los datos de la cita de la base de datos. |

## Excepciones
|Paso |Solución |
|-----|---------|
|3.El dato es vacío |3.1.Noo busca|
||3.2.Mensaje "Campo incompleto"|
||3.3.Volver a la ventana de Consultar Cita|

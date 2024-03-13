### Identificación

***
|       Campo         |             Información      |   
|--------------------------------|-------------------------------|
|  Autor       |    Jennifer López - 12/03/2024  |
|  Nombre        |  Consultar disponibilidad de citas médicas   |
|   Descripción     |  El afiliado puede consultar la disponibilidad de citas medicas de una determinada sede, ya sea realizando una búsqueda por datos del médico como el nombre, el sistema debe mostrar la sugerencia de la fecha, la hora de la cita y el nombre del médico disponibles|
|   Datos de entrada       | nombre, dirección de la sede y nombre del médico   |
|   Datos de salida        |  fecha, hora de la cita y nombre del médico  |
|    Actor       |   Afiliado       |
|    Requerimiento base |   RQ-04   |
|    Precondiciones | El afiliado debe estar registrado y autenticado en el sistema |
|    Postcondiciones |     N/A    |
| Mockup | N/A |

### Flujo

***
|       Actor         |             Sistema      |   
|--------------------------------|-------------------------------|
|  1. Hace clic sobre el botón "Consultar disponibilidad"    |                  |  
|      |  2. Se consulta en la BD el nombre de la sede, su dirección, las fechas disponibles y el nombre del médico          |  
|      |  3. Se carga en pantalla los campos correspondientes al nombre de la sede, la dirección de la sede y el nombre del médico      |
|4. Diligencia los campos anteriormente mencionados, que son cargados en pantalla por el sistema (nombre y dirección de la sede, nombre del médico)|    |
|       |   5. Se consulta en la BD las fechas disponibles    |  
|      | 6. Se carga en pantalla la sugerencia de fechas disponibles relacionadas al nombre del médico seleccionado  |


### Excepciones

***
|       Paso       |             Solución      |   
|--------------------------------|-------------------------------|
| 1. Se puede perder la conexión a la BD         | Generar un mensaje de perdida de conexión, intente más tarde |
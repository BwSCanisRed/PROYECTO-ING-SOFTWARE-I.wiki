### Identificación

***
|       Campo         |             Información      |   
|--------------------------------|-------------------------------|
|  Autor       |    Jennifer López - 12/03/2024  |
|  Nombre        |  Agendar cita médica |
|   Descripción     |  El sistema debe permitir agendar una cita medica con los siguientes datos: nombre y dirección de la sede, nombre y número de identificación del médico, nombre, número de identificación, teléfono y correo del afiliado, fecha, hora, especialidad y valor de la factura de la cita médica. Al aceptar la cita se enviará un correo al afiliado de confirmación de la cita programada con los mismos datos anteriormente mencionados, dicha cita debe ser adicionada a la agenda del médico. |
|   Datos de entrada       |  N/A   |
|   Datos de salida        |  nombre y dirección de la sede, nombre y número de identificación del médico, nombre, número de identificación, teléfono y correo del afiliado, fecha, hora, especialidad y valor de la factura de la cita médica |
|    Actor       |    Afiliado      |
|    Requerimiento base |  RQ-05  |
|    Precondiciones | El afiliado debe estar activo en un proceso de solicitud de cita médica   |
|    Postcondiciones |     La cita es agendada y se envía correo de confirmación al afiliado   |
| Mockup |     |

### Flujo

***
|       Actor         |             Sistema      |   
|--------------------------------|-------------------------------|
|      | 2. Se carga previamente los datos seleccionados correspondientes al CU3, que son las sedes, la especialidad, la fecha de cita y el nombre del médico seleccionados
|  1. Da clic en el botón "Agendar cita"    |                  |  
|      | 2. Se consulta en la BD y se actualiza la información   |  
|      | 3. Se carga en pantalla los resultados de la cita agendada como confirmación  |
|  1. Da clic en el botón "Finalizar"    | 

### Excepciones

***
|       Paso       |             Solución      |   
|------|-------------------------------|
|  1. Otro afiliado puede haber agendado la misma cita antes de que está se culminará, perdiendo así el agendamiento      | Mensaje "Lo sentimos, está cita ya no está disponible" |
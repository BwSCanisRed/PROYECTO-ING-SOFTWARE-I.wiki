### Identificación

***
|       Campo         |             Información      |   
|--------------------------------|-------------------------------|
|  Autor       |    Jennifer López - 05/03/2024  |
|  Nombre        |  Agendar cita médica |
|   Descripción     |  El sistema debe permitir agendar una cita medica con los siguientes campos: nombre y dirección de la sede, nombre y número de identificación del médico, nombre, número de identificación, teléfono y correo del afiliado, fecha, hora, especialidad y valor de la factura de la cita médica. Al aceptar la cita se enviará un correo al afiliado de confirmación de la cita programada con los mismos datos anteriormente mencionados, dicha cita debe ser adicionada a la agenda del médico. |
|   Datos de entrada       |  N/A   |
|   Datos de salida        |  sed_descripcion - sed_direccion - med_nombre - med_id - pac_nombre - pac_id - pac_telefono - pac_correo - cit_fecha - cit_hora - es_descripcion - fac_valor |
|    Actor       |    Afiliado      |
|    Requerimiento base |  RQ-05  |
|    Precondiciones | El afiliado debe estar activo en un proceso de solicitud de cita médica   |
|    Postcondiciones |     N/A    |
| Mockup | N/A |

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
|--------------------------------|-------------------------------|
|          |  |
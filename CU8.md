### Identificación

***
|       Campo         |             Información      |   
|--------------------------------|-------------------------------|
|  Autor       |    Jennifer López - 05/03/2024  |
|  Nombre        |  Asignar cita programada al médico   |
|   Descripción     | El sistema debe permitir agendar una cita medica con los siguientes campos: nombre y dirección de la sede, nombre y número de identificación del médico, nombre, número de identificación, teléfono y correo del afiliado, fecha, hora, especialidad y valor de la factura de la cita médica. Al aceptar la cita se enviará un correo al afiliado de confirmación de la cita programada con los mismos datos anteriormente mencionados, dicha cita debe ser adicionada a la agenda del médico.  |
|   Datos de entrada       |  N/A  |
|   Datos de salida        |  sed_descripcion - sed_direccion - med_nombre - med_id - pac_nombre - pac_id - pac_telefono - pac_correo - cit_fecha - cit_hora - es_descripcion|
|    Actor       |   Afiliado   |
|    Requerimiento base |   RQ-05   |
|    Precondiciones |  El afiliado debe estar en el proceso de agendamiento de cita  |
|    Postcondiciones |     N/A    |
| Mockup | N/A |

### Flujo

***
|       Actor         |             Sistema      |   
|--------------------------------|-------------------------------|
| 1. Da clic en el botón "Finalizar"     |                  |  
|      | 2. Se carga automaticamente el agendamiento de la cita medica con los datos correspodientes (ed_descripcion - sed_direccion - pac_nombre - pac_id - pac_telefono - pac_correo - cit_fecha - cit_hora - es_descripcion) al rol "médico" y al médico respectivo   |  

### Excepciones

***
|       Paso       |             Solución      |   
|--------------------------------|-------------------------------|
| 1. Erro de conexión con la BD y la cita agendada no se actualiza    | Generar un mensaje de "Error" |
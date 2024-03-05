### Identificación

***
|       Campo         |             Información      |   
|--------------------------------|-------------------------------|
|  Autor       |    Jennifer López - 05/03/2024  |
|  Nombre        |  Enviar correo electrónico de confirmación de cita   |
|   Descripción     | El sistema debe permitir agendar una cita medica con los siguientes campos: nombre y dirección de la sede, nombre y número de identificación del médico, nombre, número de identificación, teléfono y correo del afiliado, fecha, hora, especialidad y valor de la factura de la cita médica. Al aceptar la cita se enviará un correo al afiliado de confirmación de la cita programada con los mismos datos anteriormente mencionados, dicha cita debe ser adicionada a la agenda del médico.  |
|   Datos de entrada       |  N/A  |
|   Datos de salida        |  sed_descripcion - sed_direccion - med_nombre - med_id - pac_nombre - pac_id - pac_telefono - pac_correo - cit_fecha - cit_hora - es_descripcion - fac_valor |
|    Actor       |    Afiliado      |
|    Requerimiento base |   RQ-05   |
|    Precondiciones |  El afiliado debe estar en el proceso de agendamiento de cita  |
|    Postcondiciones |     N/A    |
| Mockup | N/A |

### Flujo

***
|       Actor         |             Sistema      |   
|--------------------------------|-------------------------------|
| 1. Da clic en el botón "Finalizar"     |                  |  
|      |  2. Se carga en la pantalla un mensaje "Su cita medica ha sido agendada satisfactoriamente, enviaremos un correo de confirmación con todos los datos de la cita programada a su correo electrónico registrado"     |  
|      |  3. Se envía correo automático al afiliado con los datos correspondientes  |

### Excepciones

***
|       Paso       |             Solución      |   
|--------------------------------|-------------------------------|
|          |  |
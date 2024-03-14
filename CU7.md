### Identificación

***
|       Campo         |             Información      |   
|--------------------------------|-------------------------------|
|  Autor       |    Jennifer López - 12/03/2024  |
|  Nombre        |  Enviar correo electrónico de confirmación de cita   |
|   Descripción     | Al aceptar la cita médica se enviará un correo al afiliado como confirmación del agendamiento de la cita programada con los mismos datos con los que se generó el agendamiento: nombre y dirección de la sede, nombre y número de identificación del médico, nombre, número de identificación, teléfono y correo del afiliado, fecha, hora, especialidad y valor de la factura de la cita médica, dicha cita debe ser adicionada a la agenda del médico.  |
|   Datos de entrada       |  N/A  |
|   Datos de salida        |  nombre y dirección de la sede, nombre y número de identificación del médico, nombre, número de identificación, teléfono y correo del afiliado, fecha, hora, especialidad y valor de la factura de la cita médica |
|    Actor       |    Afiliado      |
|    Requerimiento base |   RQ-05   |
|    Precondiciones |  El afiliado debe estar en el proceso de agendamiento de cita  |
|    Postcondiciones |     Envío de confirmación de la cita programada al afiliado  |
| Mockup |    |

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
|--------|---------------|
|   1. El correo ingresado al momento del registro del afiliado es erróneo o no existe, por lo tanto, no es posible enviar un correo de confirmación de cita       | El sistema debe verificar el correo al momento del registro del usuario |
### Identificación

***
|       Campo         |             Información      |   
|--------------------------------|-------------------------------|
|  Autor       |    Jennifer López - 29/02/2024  |
|  Nombre        |    Solicitar cita médica |
|   Descripción     |  El afiliado puede solicitar una cita en 1 de las 6 sedes, en los horarios disponibles de 7am - 8pm y Sábados hasta las 3pm   |
|   Datos de entrada       |   N/A   |
|   Datos de salida        |  nombre de la sede, dirección de la sede, fecha y hora de la cita  |
|    Actor       |      Paciente / Afiliado     |
|    Requerimiento base |     N/A    |
|    Precondiciones |  El afiliado debe estar autenticado  |
|    Postcondiciones |     N/A    |
| Mockup | N/A |

### Flujo

***
|       Actor         |             Sistema      |   
|--------------------------------|-------------------------------|
|  1. Hace clic sobre el botón Cita      |                  |  
|       |  2. Se consulta en la BD los datos de las sedes disponibles                |
|       |  3. Se carga en la pantalla el nombre y la dirección de la sede                |  
|  3. Hace clic sobre la sede que desea seleccionar     |                  |  
|       |  4. Se consultan las fechas de citas disponibles de la sede seleccionada              |
|       |  5. Se consulta en la BD los datos de las sedes disponibles                |
|       |  6. El sistema sugerirá el primer espacio de agenda disponible al afiliado               |
|  7. Hace clic sobre el horario de la cita que desea agendar    |                  |  

### Excepciones

***
|       Paso       |             Solución      |   
|--------------------------------|-------------------------------|
|   1. Al consultar los datos se puede presentarse demora        |      Generar un mensaje de espera   |   

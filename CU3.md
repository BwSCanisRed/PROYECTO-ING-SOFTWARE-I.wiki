### Identificación

***
|       Campo         |             Información      |   
|--------------------------------|-------------------------------|
|  Autor       |    Jennifer López - 29/02/2024  |
|  Nombre        |    Solicitar cita médica |
|   Descripción     |  El afiliado puede solicitar una cita médica, seleccionando la sede a la que desea asistir, visualizando información relacionada al nombre de la sede y la dirección, así mismo, podrá seleccionar los horarios disponibles para la atención relacionando la fecha y la hora (de 7am - 8pm y Sábados hasta las 3pm)   |
|   Datos de entrada       |   N/A   |
|   Datos de salida        |  sed_descripcion - sed_direccion - cit_fecha - cit_hora  |
|    Actor       |      Paciente / Afiliado     |
|    Requerimiento base |     RQ-02   |
|    Precondiciones |  El afiliado debe estar registrado  |
|    Postcondiciones |     N/A    |
| Mockup | N/A |

### Flujo

***
|       Actor         |             Sistema      |   
|--------------------------------|-------------------------------|
|  1. Hace clic sobre el botón "Solicitar cita"     |                  |  
|       |  2. Se consulta en la BD los datos de las sedes disponibles                |
|       |  3. Se carga en la pantalla el nombre y la dirección de la sede        |  
|  4. Hace clic sobre la sede que desea seleccionar     |                  |  
|       |  5. Se consulta la especialidad de la cita   |                 |  
|       |  5. Se consultan las fechas de citas disponibles de la sede seleccionada  |
|       |  6. El sistema sugerirá el primer espacio de agenda disponible al afiliado  |
|  6. Hace clic sobre el horario de la cita que desea agendar    |                  |  

### Excepciones

***
|       Paso       |             Solución      |   
|--------------------------------|-------------------------------|
|   1. Al consultar los datos se puede presentarse demora        |      Generar un mensaje de espera   |   

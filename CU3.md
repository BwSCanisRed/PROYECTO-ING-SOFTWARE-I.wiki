### Identificación

***
|       Campo         |             Información      |   
|--------------------------------|-------------------------------|
|  Autor       |    Jennifer López - 29/02/2024  |
|  Nombre        |    Solicitar cita médica |
|   Descripción     |  El afiliado puede solicitar una cita médica, seleccionando la sede a la que desea asistir, visualizando información relacionada al nombre de la sede y la dirección, así mismo, podrá seleccionar la especialidad, los horarios disponibles para la atención (de 7am - 8pm y Sábados hasta las 3pm)  y el médico tratante |
|   Datos de entrada       |   N/A   |
|   Datos de salida        |  sed_descripcion - sed_direccion - es_descripcion - cit_fecha - cit_hora  - med_nombre |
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
|  5. Hace clic sobre la especialidad que desea seleccionar     |  
|       |  5. Se consultan las fechas de citas disponibles y el nombre del médico tratante de la sede seleccionada  |
|       |  6. El sistema sugerirá el primer espacio de agenda disponible al afiliado  |
|       |  7. Se carga en pantalla las fechas de citas disponibles y el nombre del médico  |
|  8. Selecciona la opción de cita que desea     | |

### Excepciones

***
|       Paso       |             Solución      |   
|--------------------------------|-------------------------------|
|   1. Al consultar los datos se puede presentarse demora        |      Generar un mensaje de espera   |   

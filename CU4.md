### Identificación

***
|       Campo         |             Información      |   
|--------------------------------|-------------------------------|
|  Autor       |    Jennifer López - 05/03/2024  |
|  Nombre        |  Sugerir la primera fecha de agenda disponible   |
|   Descripción     | El sistema ha de sugerir el primer espacio de agenda disponible al afiliado, esto incluye la fecha y hora de la cita medica y el nombre del médico tratante  |
|   Datos de entrada       |  N/A  |
|   Datos de salida        |   cit_fecha - cit_hora - med_nombre  |
|    Actor       |   Paciente / Afiliado      |
|    Requerimiento base |    RQ-03  |
|    Precondiciones |  El afiliado debe estar en un proceso activo de solicitud de cita médica  |
|    Postcondiciones |     N/A    |
| Mockup | N/A |

### Flujo

***
|       Actor         |             Sistema      |   
|--------------------------------|-------------------------------|
| 1. Hace clic sobre el botón "Sugerir fechas"     |                  |  
|      |  2. Se consulta en la BD las fechas disponibles y el nombre del médico  |  
|      | 3. Se carga en pantalla las fechas disponibles y el nombre del médico |

### Excepciones

***
|       Paso       |             Solución      |   
|--------------------------------|-------------------------------|
|  1. Se puede perder la conexión a la BD   | Generar un mensaje de perdida de conexión, intente más tarde |
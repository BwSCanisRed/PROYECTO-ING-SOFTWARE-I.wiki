### Identificación

***
|       Campo         |             Información      |   
|--------------------------------|-------------------------------|
|  Autor       |    Jennifer López - 14/03/2024  |
|  Nombre        |  Sugerir la primera fecha de agenda disponible   |
|   Descripción     | El sistema ha de sugerir el primer espacio de agenda disponible al afiliado, esto incluye la fecha y hora de la cita medica y el nombre del médico tratante, este paso solo será posible si el afiliado esta realizando una solicitud de cita medica o consultando la disponibilidad de la misma, esto quiere decir, que el afiliado debe seleccionar el nombre y la dirección de la sede a la que desea asistir y la especialidad de la cita |
|   Datos de entrada       | Nombre y dirección de la sede, especialidad de la cita |
|   Datos de salida        | Fecha, hora de la cita medica y nombre del médico |
|    Actor       |   Paciente / Afiliado      |
|    Requerimiento base |    RQ-03  |
|    Precondiciones |  El afiliado debe estar en un proceso activo de solicitud o consulta de cita médica  |
|    Postcondiciones |     El afiliado visualiza las opciones de citas sugeridas por el sistema    |
| Mockup |[Sugerir fechas](https://github.com/BwSCanisRed/PROYECTO-ING-SOFTWARE-I/assets/149101372/6d7b81d4-4c88-4df9-9e35-47cfb320c4c4)|

### Flujo

***
|       Actor         |             Sistema      |   
|--------------------------------|-------------------------------|
| 1. Hace clic sobre el botón "Sugerir fechas disponibles"||
|      | 3. Se valida que los datos relacionados al nombre, la dirección de la sede y la especialidad de la cita no estén vacíos |
|      |  2. Se consulta en la BD las fechas y horas disponibles, con el nombre del médico según los datos seleccionados anteriormente (nombre, dirección de la sede y especialidad de la cita) |  
|      | 3. Se carga en pantalla las fechas disponibles y el nombre del médico |

### Excepciones

***
|       Paso       |             Solución      |   
|--------------------------------|-------------------------------|
|  1. Se puede perder la conexión a la BD   | Generar un mensaje de perdida de conexión, intente más tarde |
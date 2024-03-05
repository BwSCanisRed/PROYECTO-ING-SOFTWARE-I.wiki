### Identificación

***
|       Campo         |             Información      |   
|--------------------------------|-------------------------------|
|  Autor       |    Jennifer López - 05/03/2024  |
|  Nombre        |  Consultar disponibilidad de citas médicas   |
|   Descripción     |  El afiliado puede consultar la disponibilidad de citas medicas de una determinada sede, ya sea realizando una búsqueda por datos del médico como el nombre o por fecha sugerida. |
|   Datos de entrada       | sede_descripcion - sede_direccion - med_nombre   |
|   Datos de salida        |  cit_fecha - cit_hora - med_nombre  |
|    Actor       |   Afiliado       |
|    Requerimiento base |   RQ-04   |
|    Precondiciones | El afiliado debe estar registrado y autenticado en el sistema |
|    Postcondiciones |     N/A    |
| Mockup | N/A |

### Flujo

***
|       Actor         |             Sistema      |   
|--------------------------------|-------------------------------|
|  1. Hace clic sobre el botón "Consultar disponibilidad"    |                  |  
|      |  2. Se consulta en la BD el nombre de la sede, su dirección, las fechas disponibles y el nombre del médico          |  
|      |  3. Se carga en pantalla los campos nombre de la sede, dirección y el nombre del médico            |
|  4. Diligencia los campos correspondientes  |                 |
|       |   5. Se consulta en la BD las fechas disponibles        |  
|      | 6. Se carga en pantalla la sugerencia de fechas disponibles relacionadas al nombre del médico seleccionado  |


### Excepciones

***
|       Paso       |             Solución      |   
|--------------------------------|-------------------------------|
| 1. Se puede perder la conexión a la BD         | Generar un mensaje de perdida de conexión, intente más tarde |
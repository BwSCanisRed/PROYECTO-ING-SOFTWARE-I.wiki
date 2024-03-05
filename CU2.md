### Identificación

***
|       Campo         |             Información      |   
|--------------------------------|-------------------------------|
|  Autor       |    Jennifer López - 05/03/2024  |
|  Nombre        |   Ingresar al sistema (afiliado) |
|   Descripción  | Se debe permitir a cualquier afiliado vigente el ingreso al sistema, llenando a través de un formulario los datos solicitados, tales como tipo de identificación, número de identificación y contraseña  |
|   Datos de entrada       |  pac_tipoid - pac_id - pac_contraseña  |
|   Datos de salida        |  N/A  |
|    Actor       |    Paciente / Afiliado       |
|    Requerimiento base |   RQ-01   |
|    Precondiciones |  El afiliado debe estar en estado (vigente) y registrado en el sistema  |
|    Postcondiciones |     N/A    |
| Mockup | N/A |

### Flujo

***
|       Actor         |             Sistema      |   
|--------------------------------|-------------------------------|
| 1. Hace clic sobre el botón "Ingresar"     |                  |  
|  |  2. Se carga en pantalla los campos tipo y numero de identificación, contraseña |  
| 3. Llena los datos correspondientes     |                 |
| 4. Da clic en "Ingresar"    |                 |
|       |  5. Se consulta la BD    |  
|      |   6. Se le asigna el rol "Afiliado"            |
|   |   7. Se carga en pantalla la interfaz de usuario con el rol "Afiliado" |    

### Excepciones

***
|       Paso       |             Solución      |   
|--------------------------------|-------------------------------|
|   1. Al ingresar los datos erróneamente, el sistema no lograría verificar la coincidencia de los datos, por lo tanto, no permitir el ingreso al sistema      | Generar un mensaje "Inténtelo de nuevo, el numero de identificación o la contraseña es erróneo" |
### Identificación

***
|       Campo         |             Información      |   
|--------------------------------|-------------------------------|
|  Autor       |    Jennifer López - 14/03/2024  |
|  Nombre        |   Ingresar al sistema (afiliado) |
|   Descripción  | Se debe permitir a cualquier afiliado vigente el ingreso al sistema, llenando los siguientes datos tales como tipo de identificación, número de identificación y contraseña, una vez se valida que los datos ingresados son correctos se despliega la interfaz de usuario correspondiente al rol "Afiliado" |
|   Datos de entrada       |  Tipo, número de identificación y contraseña  |
|   Datos de salida        |  Mensaje de Bienvenida  |
|    Actor       |    Paciente / Afiliado - Médico - Consultor       |
|    Requerimiento base |   RQ-01   |
|    Precondiciones |  CU1, El usuario debe estar en estado (vigente) y haberse registrado previamente en el sistema  |
|    Postcondiciones |     El usuario tiene acceso al sistema para empezar a gestionar sus citas medicas    |
| Mockup |[Ingresar al sistema](https://github.com/BwSCanisRed/PROYECTO-ING-SOFTWARE-I/assets/149101372/27bc6174-66e1-447c-a113-c0a7849d3f88)|

### Flujo

***
|       Actor         |             Sistema      |   
|--------------------------------|-------------------------------|
| 1. Hace clic sobre el botón "Iniciar sesión"     |                  |  
|  |  2. Se carga en pantalla los campos tipo, número de identificación y contraseña |  
| 3. Llena los datos correspondientes al tipo, número de identificación y contraseña solicitados   |                 |
| 4. Da clic en "Ingresar"    |                 |
|       |  5. Se consulta la BD la coincidencia de los datos ingresados con la BD  |  
|      |   6. Si coinciden los datos, Se le asigna el rol, en este caso el rol es "Afiliado"  |
|   |   7. Se carga en pantalla un mensaje de Bienvenida y la interfaz de usuario correspondiente al rol "Afiliado" |    

### Excepciones

***
|       Paso       |             Solución      |   
|--------------------------------|-------------------------------|
|   1. Al ingresar los datos erróneamente, el sistema no lograría verificar la coincidencia de los datos, por lo tanto, no permitir el ingreso al sistema      | Generar un mensaje "Inténtelo de nuevo, el numero de identificación o la contraseña es erróneo" |
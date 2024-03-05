### Identificación

***
|       Campo         |             Información      |   
|--------------------------------|-------------------------------|
|  Autor       |    Jennifer López - 05/03/2024  |
|  Nombre        |    Registrar al afiliado vigente en el sistema |
|   Descripción     |  Se debe permitir a cualquier afiliado el registro al sistema  con datos como: (numero de identificación, nombre, fecha de nacimiento , celular, dirección, correo, genero y contraseña) si y solo si, este se encuentra vigente en el sistema de lo contrario no podrá ser registrado  |
|   Datos de entrada       |  pac_nombre - pac_id - pac_celular - pac_dirección - pac_fechanac - pac_correo - pac_genero - pac_contraseña  |
|   Datos de salida        |  N/A  |
|    Actor       |      Paciente / Afiliado     |
|    Requerimiento base |    RQ-12   |
|    Precondiciones |  El afiliado debe estar en estado "vigente"  |
|    Postcondiciones |     N/A    |
| Mockup | N/A |

### Flujo

***
|       Actor         |             Sistema      |   
|--------------------------------|-------------------------------|
|  1. Hace clic sobre el botón Registrarse     |                  |  
|      |   2. Se carga en pantalla los siguientes datos: numero de identificación, nombre, fecha de nacimiento , celular, dirección, correo, genero y contraseña             |  
| 3. Llena el formulario con los datos básicos solicitados      |                 |
| 4. Hace clic sobre el botón Finalizar     |                 |
|       |   5. Se consulta la persistencia de los datos básicos           |  
|      |  6. Se comparan los datos ingresados en el formulario con los datos de la persistencia                |  
|       |  7.  Si coinciden, el sistema consulta el estado del afiliado           |
|       |  8. Si el estado es "vigente", aprueba el registro de usuario         |
|      |  9. Se carga en pantalla un mensaje de "Registro satisfactorio"  |  

### Excepciones

***
|       Paso       |             Solución      |   
|--------------------------------|-------------------------------|
|   1. Al ingresar los datos erróneamente, el sistema no lograría verificar la coincidencia de los datos, por lo tanto, no permitir el registro       | Generar un mensaje de aviso "Esta seguro de que desea continuar" al presionar el botón Finalizar |   
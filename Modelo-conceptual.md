![Diagrama Proyecto Ing Software](https://github.com/BwSCanisRed/PROYECTO-ING-SOFTWARE-I/assets/149101372/99a76324-3962-45d6-af4b-d99459360ed0)

|          Concepto        |             Descripción            |       Observaciones        |
|--------------------------------|-------------------------------|-------------------|
|   Rol     |   Representa los roles que puede tener el usuario    | Los roles pueden ser Medico o Paciente / Afiliado     |
|  Paciente / Afiliado     |   Persona vinculada a la EPS Nuestra Salud SAS.    |   Tiene la capacidad de solicitar, cancelar y listar citas médicas   |
|  Médico    |   Profesional de la salud vinculado a la EPS con la responsabilidad de atender citas médicas.   |  Puede ver su agenda, registrar observaciones sobre la atención y cambiar el estado de la cita  |
|  Sede   |   Ubicación física disponible para prestar el servicio de salud.    |   Puede tener múltiples sedes y abarcar el horario de atención específico.    |
|  Consultorio    |   Espacio físico donde se realizan las consultas médicas.    |  Pueden haber muchos consultorios    |
|  Cita     |   Reserva de tiempo para la atención médica en una sede específica.  |      |
|  Factura     |   Pago mínimo requerido para la prestación del servicio de cita medica    |      |
|  Especialidad    |   Tipo de servicio que ofrece la EPS Nuestra Salud SAS.     |   Puede ser: Medicina general, odontología, etc.   |

|          Relaciones        |             Descripción            |
|--------------------------------|-------------------------------|
| Rol - Médico | Relaciona al médico con su rol, un rol puede tener muchos médicos  |
| Rol - Paciente / Afiliado | Relaciona al afiliado con su rol, un rol puede tener muchos pacientes o afiliados  |
| Especialidad - Médico | Relaciona la posible especialidad que asumirá el médico, una especialidad puede tener muchos médicos  |
| Médico - Consultorio | Relaciona el espacio dispuesto para las consultas y los médicos que las ocuparan, un consultorio pueden tener muchos médicos |
| Médico - Sede | Relaciona las sedes dispuesta para prestar el servicio de salud con los médicos, una sede puede tener muchos médicos  |
| Paciente / Afiliado - Cita | Relaciona la cantidad de citas que puede tener un paciente, en este caso un paciente puede tener muchas citas  |
| Médico - Cita | Relaciona la cantidad de citas a las que está asociado un médico, un médico puede tener muchas citas para atender  |
| Factura - Cita | Relaciona la cantidad de citas a las que está asociada una factura, en este caso una cita solo puede tener una factura  |
| Consultorio - Sede | Relaciona las sedes con sus consultorios, una sede puede tener muchos consultorios  |

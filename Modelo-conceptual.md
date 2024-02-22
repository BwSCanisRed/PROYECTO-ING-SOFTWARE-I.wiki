
![modelo Conceptual SAG](https://github.com/BwSCanisRed/PROYECTO-ING-SOFTWARE-I/assets/159402863/c8e795e5-8fa4-4097-add7-2b35950eaeee)


|          Código                |             Descripción       |       Observacion        |  
|--------------------------------|-------------------------------|-------------------|
| Afiliado | Persona vinculada a la EPS Nuestra Salud SAS con la capacidad de solicitar, cancelar y listar citas médicas. |  El estado del afiliado puede ser "vigente" o "no vigente", dependiendo de su situación actual en la EPS. |  
| Médico| Profesional de la salud vinculado a la EPS con la responsabilidad de atender citas médicas y registrar observaciones sobre la atención.| El estado del médico puede ser "vinculado" o "no vinculado". |
| Cita| Reserva de tiempo para la atención médica en una sede específica. Incluye fecha, hora, estado y observaciones.|- El estado de la cita puede ser "programada", "cancelada" o "realizada". |
| Sede | Ubicación física donde se realizan las consultas médicas. Puede tener múltiples inmuebles y abarcar el horario de atención específico.| La sede abarca la información geográfica y el horario de atención, eliminando la necesidad de una entidad separada para el horario. |
| Inmueble |Espacio físico dentro de una sede que puede contener consultorios y servicios como laboratorio clínico. | Cada sede puede tener múltiples inmuebles.|
| Informe de Citas |Reporte que proporciona información sobre el número de citas canceladas por sede, la sede que atiende a más pacientes y el médico con más citas efectivas. |  El informe brinda datos clave para evaluar la eficiencia y la demanda en las diferentes sedes y con respecto al desempeño de los médicos.| 
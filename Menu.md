[[Home]] - [[Menu]]

El menú debe disponer de las siguientes opciones:

# Como usuaria autorizada quiero acceder al listado de contadores/puntos de agua para ver los que hay creados
A DESARROLLAR

# Como usuaria autorizada quiero acceder al listado de contadores/puntos de agua para exportar la información de los que hay creados.
A DESARROLLAR

# Como usuaria autorizada quiero desde el listado poder dar de alta un nuevo contador/punto de agua.
## DESCRIPCIÓN
Desde el listado debería esxisitr una funcionalidad para iniciar el proceso de alta de un contador/punto de agua, el alta de un contador/punto de agua implica:

DATOS DE PERSONA
- idUsuario (ID secuencial interno para gestión de Olga y Rosabel)
- nombre
- apellidos
- dni
- refCatastral
- coordenadasGPS
- numPersonasCensadas 
- numPersonasFlotantes (flotantes son personas no censadas)
- idContador (interno para gestión en la app)
- referenciaContador es el numero de serie que identifica al contador, actualmente no en uso porque hay previsión por normativa de cambio de contadores a telemetría y cambiarían ,pero hay que tenerlo en cuenta.

## ACEPTACIÓN
- 

# Como usuaria autorizada quiero desde el listado poder dar de baja un nuevo contador/punto de agua (dar de baja no es eliminar)

 CONTADORES -> Permitirá acceder al alta de un contador, en la que se podrá elegir una persona existente o crear una nueva.

* LIBROS -> Se tratará de listados, de Mantenimientos/Limpiezas/Analíticas/Contadores que permitirán actuar de CRUD para acceder a crear nuevos registros, eliminar registros, visualizarlos/filtrarlo y exportarlos.

* PROVEEDORES -> Permitirá dar de alta un proveedor incluyendo la información de contacto del mismo y un campo d texto libre en el que indicar la información de los proveedores de este. Se ha descartado salvo necesidad expresa montar una jerarquía o vincular proveedores.

* Plantilla de registro (fichas) -> Permitirá la creación de una plantilla y asociar a esta un recordatorio (opcional porque puede esar asociada a una actividad no recurrente), en caso de no existir ya la periodicidad deseada ej. mensual, se podrá crear en el mismo proceso.

* RECORDATORIOS de registro -> Permitirá la creación de diferentes tipos de recurrencias (ej. cada dos días, semanal, quincenal, mensual, trimestral, anual...) para los recordatorios.


NOTA: Considerar si se dispondrá de un CRUD de gestión de los recordatorios/plantillas o se darán de alta directamente en BBDD en esta fase.




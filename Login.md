[[Home]] > [[Login]]

# Yo como persona que quiere/puede ser elegible de acceder al sistema quiero saber como puedo obtener mi usuario
**A DESARROLLAR**, puede ser simplemente "Pedírselo a la junta", "Llama a Rosabel"...

# Yo como persona que puede acceder al sistema necesito saber como llego/obtengo a la aplicación
** A DESARROLLAR** Puede ser un QR/email/comunicación con la "URL" para abrir y/o descargar la app... 

<img width="264" height="508" alt="image" src="https://github.com/user-attachments/assets/865acf3f-2eaa-41b9-b83c-451866f40de6" />

# Yo como persona que accede al sistema necesito identificarme en la aplicación mediante email y contraseña (REQUERIDO)
## DESCRIPCIÓN
Se ha considerado que toda persona debería tener un email con el que poder garantizar el acceso.
## ACEPTACIÓN
* Si el resultado es exitoso (usuario y contraseña correctos) debe mostrar la página de inicio
* Si el resultado es fallido (usuario y/o contraseña incorrectos) debe mostrar un mensaje de que los datos introducidos no son correctos sin detallar si el fallo está en el usuario o en la contraseña.
* Si el resultado es un error del sistema se debe controlar y mostrar un mensaje de error personalizado.

# Yo como persona que accede al sistema necesito poder recuperar mi contraseña (WISH)
## DESCRIPCIÓN
Debería poder introducir mi dirección de correo electrónico para poder recibir un correo con un enlace a una página en la que pueda introducir la nueva contraseña de acceso.
## ACEPTACIÓN
- Si el resultado es exitoso (la dirección de correo existe) se debe enviar el mensaje para inciar el flujo y mostra run mensaje "Se ha enviado un mensaje a la dirección de correo indicada para que pueda actualizar su contraseña"
- Si el resultado es fallido (la dirección de correo no existe) no se hace nada y se muestra un mensaje "Si la dirección de correo electrónico facilitada está registrada se enviará un correo para que pueda actualizar su contraseña"
* Si el resultado es un error del sistema se debe controlar y mostrar un mensaje de error personalizado.

# Yo como persona que accede al sistema debo tener limitado el acceso a las funcionalidades atendiendo a mi perfil (REQUERIDO)
## DESCRIPCIÓN
- **superadministradora**: Perona administradora de tenants
- **administradora**: Persona administradora de una Comunidad de agua
- **gestora**: Persona autorizada a realizar determinados registros o actividades.
- **usuaria**: Persona que pertenece a la Comunidad de agua y que potencialmente en el futuro podría tener acceso a sus datos o a registrar su información (ej. lectura de contadores)
- **inspectora**: Persona externa que requiere consultar información del sistema ej. Libro de registro del depósito (ver Glosario).

NOTA: Está pendiente definir por cada rol a que features tendrá acceso y a que tiempo de operación lectura/edición/borrado. Debería al menos cuburse el rol de admninistradora y gestora, pudiendo diferenciars esta entre la operación de registro de lectura de contadores o registro de incidencias.

## ACEPTACIÓN
- Si el resultado es exitoso (estoy dada de alta y tengo permisos configurados) se muestras aquellas funcionalidades a las que tengo acceso.
- Si el resultado es fallido (estoy dada de alta pero no tengo permisos) no se muestran funcionalidades y se muestra un mensaje que indicando que no "hay funcionalidades diopsonibles para usarse".
* Si el resultado es un error del sistema se debe controlar y mostrar un mensaje de error personalizado.

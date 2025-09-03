[[Home]] > [[Inicio]]

<img width="274" height="515" alt="image" src="https://github.com/user-attachments/assets/128a5215-3715-4d4c-a849-9bfc0ef89d04" />
<img width="274" height="515" alt="image" src="https://github.com/user-attachments/assets/bea9614e-45f7-43d9-b199-8cf059608718" />

# Yo como persona autorizada quiero realizar un NUEVO REGISTRO que me permita introducir la información de una actividad sin necesidad de crear un recordatorio en la agenda. 
## DESCRIPCIÓN
Ej. lectura de un contador que implica introducir información de la persona, fecha de lectura, )Disponer de un elemento que permita iniciar un nuevo registro. Cuando se inicie este flujo:
1. Se preguntara a la usuaria por el tipo de registro que desea realizar entre los existentes:
> * Incidencia
> * Analítica
> * Lectura de contador
> * Mantenimiento
> * Limpieza

NOTA: No se ha deterinado si dentro de cada tipología es necesario contar con más de una plantilla.

## ACEPTACIÓN
- Si el resultado es exitoso (autorizada) debe mostrar el "botón" que permita iniciar el flujo de selección del tipo de registro.
- Si el resultado es fallido (no autorizada) no se mostrará el "botón" NUEVO REGISTRO.
- Si el resultado es un error del sistema se debe controlar y mostrar un mensaje de error personalizado.


NOTA: Se ha valorado si diferenciar entre Incidencia y el resto de actividades, pero se ha decidido dejarlo unificado.
2. Tras seleccionar el tipo se recuperará la ficha (template de información asociada al tipo de registro seleccionado).

# Yo como persona autorizada quiero disponer de una "agenda" de las actividades que hay que realizar en el sistema de gestión del agua mediante recordatorios programados.
## DESCRIPCIÓN
Habrá un componente de tipo agenda que permita reducir la carga de información en pantalla:
* Si existen INCIDENCIAS muestre un componente plegado que contenga las incidencias abiertas. Si no hay ninguna incidencia no se muestra el elemento.
* Si existen TAREAS muestre un componente plegado que contenga las tareas abiertas. Ej. Se crea una tarea con o sin fecha de vencimiento que no se ha terminado como vallar los manantiales o instalar un sensor de cloro. Si no hay ninguna tarea no se muestra el elemento.
* Si existen RECORDATORIOS vencidos contenga estos recordatorios que no se hayan descartado o completado. Ej. había programado par ayer una analítica en el depósito pero la persona estaba enferma y no pudo realizar el registro. Si no hay ningún recordatorio vencido no se muestra el elemento.


NOTA: Considerar que dependiendo del tipo de actividad a la que esté autorizada la guia me mostrará más o menos 


## ACEPTACIÓN
- Si el resultado es exitoso 
- Si el resultado es fallido
- Si el resultado es un error del sistema se debe controlar y mostrar un mensaje de error personalizado.

# Yo como persona autorizada quiero registrar una Incidencia/Analítica/Mantenimiento/Limpieza desde el recordatorio del calendario.
## DESCRIPCIÓN
Al pulsar el recordatorio del calendario me llevará a la pantalla de registro de la plantilla asociada a esa actividad para rellenar los datos.

## ACEPTACIÓN
- Si el resultado es exitoso (ej. se han registrado los datos correctamente) me devolverá a la pantalla de inicio y el recordatorio desaparecerá
- Si el resultado es fallido (ej. no. se han registrado los datos correctamente) me mantendrá en la pantalla de la plantilla de registro y aparecerá un mensaje indicando "No ha sido posible guardar la información, por favor inténtalo de nuevo o contacta con Agus o Nacho :P". La información se debe mantener en los campos para que se pueda intentar guardar los cambios de nuevo.
- Si el resultado es un error del sistema se debe controlar y mostrar un mensaje de error personalizado.

# Yo como persona autorizada quiero registrar una Lectura de contador desde el recordatorio del calendario.
## DESCRIPCIÓN
El componente en el caso de las lecturas de contador es diferente e indica el numero de contadores que hay que leer y va actualizando cuantos se han leído tipo 25/110. 

## ACEPTACIÓN
- Al pulsar el recordatorio del calendario me llevará a la pantalla de registro de la plantilla asociada a esa actividad para rellenar los datos y si guardar la información tiene éxito, siempre que queden contadores por registrar, me dará la opción de registrar otra lectura y también la opción de volver al inicio sin continuar las lectura (ej. hoy leo 40 y mañana 60). Si además se han completado todos los elementos, el recordatorio desaparecerá.
- Si el resultado es fallido (ej. no. se han registrado los datos correctamente) me mantendrá en la pantalla de la plantilla de registro y aparecerá un mensaje indicando "No ha sido posible guardar la información, por favor inténtalo de nuevo o contacta con Agus o Nacho :P". La información se debe mantener en los campos para que se pueda intentar guardar los cambios de nuevo.
- Si el resultado es un error del sistema se debe controlar y mostrar un mensaje de error personalizado.

# Yo como persona autorizada quiero acceder a un menu que me permita realizar navegar a otras funcionalidades.
## DESCRIPCIÓN
El menú debe disponer de las siguientes opciones:
* CONTADORES -> Permitirá acceder al alta de un contador, en la que se podrá elegir una persona existente o crear una nueva.
* LIBROS -> Se tratará de listados, de Mantenimientos/Limpiezas/Analíticas/Contadores que permitirán actuar de CRUD para acceder a crear nuevos registros, eliminar registros, visualizarlos/filtrarlo y exportarlos.
* PROVEEDORES -> Permitirá dar de alta un proveedor incluyendo la información de contacto del mismo y un campo d texto libre en el que indicar la información de los proveedores de este. Se ha descartado salvo necesidad expresa montar una jerarquía o vincular proveedores.
* Plantilla de registro (fichas) -> Permitirá la creación de una plantilla y asociar a esta un recordatorio (opcional porque puede esar asociada a una actividad no recurrente), en caso de no existir ya la periodicidad deseada ej. mensual, se podrá crear en el mismo proceso.
* RECORDATORIOS de registro -> Permitirá la creación de diferentes tipos de recurrencias (ej. cada dos días, semanal, quincenal, mensual, trimestral, anual...) para los recordatorios.

NOTA: Considerar si se dispondrá de un CRUD de gestión de los recordatorios/plantillas o se darán de alta directamente en BBDD en esta fase.

## ACEPTACIÓN
- Si el resultado es exitoso devuelve al listado
- Si el resultado es fallido mantiene la información y permite reintentar
- Si el resultado es un error del sistema se debe controlar y mostrar un mensaje de error personalizado.


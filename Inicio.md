[[Home]] > [[Inicio]]

<img width="274" height="515" alt="image" src="https://github.com/user-attachments/assets/c4cd1e3c-3b66-42ce-8591-5f2de28f6624" />
<img width="274" height="515" alt="image" src="https://github.com/user-attachments/assets/653646fc-18a3-4b6a-a49e-430d44348f89" />

# Yo como persona autorizada quiero realizar un NUEVO REGISTRO que me permita introducir la información de una actividad sin necesidad de crear un recordatorio en la agenda. 
## DESCRIPCIÓN
Ej. lectura de un contador que implica introducir información de la persona, fecha de lectura, )Disponer de un elemento que permita iniciar un nuevo registro. Cuando se inicie este flujo:
1. Se preguntara a la usuaria por el tipo de registro que desea realizar entre los existentes:
> * Incidencia
> * Analítica
> * Lectura de contador
> * Mantenimiento
> * Limpieza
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
NOTA: Considerar si se dispondrá de un CRUD de gestión de los recordatorios y se darán de alta directamente en BBDD en esta fase.

## ACEPTACIÓN
- Si el resultado es exitoso 
- Si el resultado es fallido
- Si el resultado es un error

# YCUQ 
## DESCRIPCIÓN
## ACEPTACIÓN
- Si el resultado es exitoso 
- Si el resultado es fallido
- Si el resultado es un error

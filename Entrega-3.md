# Incorporación de mensajes de error, experiencia de usuario y administración de proceso, subproceso y documentos
_Se agrega la funcionalidad de alta, baja y modificación de proceso, subproceso y documentos._

## Mejoras

_Corrección del issue levantado en la entrega 2 en el cuál se pedía evitar repetición de variable headers._

_Incorporación de map para la validación de los filtros de búsqueda._

_Se incorporo a todos los módulos notificaciones de error y confirmación_

_Mejoras en la experiencia de usuario_

## Administración de proceso:
_Se incorporó el alta de documento desde la aplicación. Se creó la pantalla de alta y los servicios con los que se guarda en el backend_


## Administración de subproceso:

_Se avanzó en la creación de la pantalla de alta de subprocesos._

## Adminsitración de documentos:

_Se avanzó en las pantallas de creación de documentos_

***
### Caso de uso Alta de Proceso

* Paso 1 - El usuario ingresa a la aplicación.
* Paso 2 – El usuario presiona el botón administrar.
* Paso 3 – El sistema muestra una lista desplegable con diferentes opciones de creación. 
* Paso 4 - El usuario elige la opción “**+ Proceso**”.
* Paso 5 – El sistema le muestra una ventana para crear un nuevo proceso. 
* Paso 6 - El usuario debe ingresar una descripción que no supere los 37 caracteres.
* Paso 7 – El sistema le mostrara un mensaje verde indicando que la descripción es correcta y habilita el botón enviar.
* Paso 8 – El usuario presiona el botón enviar. 
* Paso 9 – El sistema muestra un mensaje indicando que el alta se realizó correctamente.
* Paso 10 -  El usuario presionado el botón “aceptar”.
* Paso 11 – El sistema cierra el cartel y deja la ventana disponible para crear otro proceso.

**Caso de uso Alta de Proceso flujo alternativo 1 (Proceso duplicado)**
* Paso 7.1 –El sistema detecta que el proceso ya fue dado de alta, muestra un mensaje en rojo que indicará que el proceso ya existe y no se habilitará el botón enviar.

**Caso de uso Alta de Proceso flujo alternativo 2 (Error en el backend al dar de alta el proceso).**
* Paso 9.1 – El sistema muestra un mensaje de error en una ventana emergen.
* Paso 9.2 – El usuario presiona el botón aceptar.
* Paso 9.3 – El sistema deja la ventana disponible para volver a enviar.

***

## Diagrama de caso de uso Alta de proceso:

![DiagramaCasoDeUso](https://github.com/Pablo-Avalos/GestorDocumental_Documentacion/blob/master/CasosDeUso/proceso.jpg).
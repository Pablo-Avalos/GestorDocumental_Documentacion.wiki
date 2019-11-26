# Trabajo realizado en entrega 4

## Incorporaciones y cambios en frontend

* Solución de issue de filtros de búsqueda por cuit y cuil.
* Se agrega la funcionalidad de alta de clientes con validaciones de cuit y cuil.
* Incorporación de pagina home.
* Incorporación de iconos en la barra de navegación de la aplicación.
* Cambios en el header.
* Incorporación de contenedor en todas las pantallas y ajuste de la misma para que mantengan una estética en común.
* Centrado de visor de pdf en pestaña administrar.
* Cambios en general para adaptar el front a los cambios en los servicios del backend.

## Incorporaciones y cambios en backend

* Cambios en el backend de mapeo de cliente en documento digital y documento digital en cliente.
* Cambios en el backend de mapeo de proceso en subproceso y de subproceso en proceso.
* Cambios en backend en la forma de obtener procesos.
* Cambios en los servicios get de proceso, subproceso, documento digital.
* Incorporación de servicios para obtener clientes, eliminar cliente y guardar cliente.
* Incorporación de servicios para eliminar subproceso, proceso.

## Casos de uso nuevos

### Caso de uso Alta de Tipo Documental
El usuario entra al portal, presiona el botón administrar y se muestra una lista desplegable con diferentes opciones de creación. El usuario debe elegir la opción “**+ Documento**” y aparece una ventana para crear un nuevo tipo de documento. El usuario debe ingresar una descripción que no supere los 37 caracteres y luego si el tipo documental ya fue dado de alta, apareceré un mensaje en rojo que indicará que el tipo documental ya existe, en caso que el tipo documental aun no exista, se mostrara un pequeño mensaje verde indicando que la descripción es correcta y a la vez se habilitará el botón enviar, una vez que se presiona el botón enviar aparecerá un mensaje de confirmación y una vez presionado el botón “aceptar” se cerrará dicho cartel y la ventana quedará disponible en  caso que se desee crear otro tipo documental. 

### Caso de uso Alta de Proceso
El usuario entra al portal, presiona el botón administrar y se muestra una lista desplegable con diferentes opciones de creación. El usuario debe elegir la opción “**+ Proceso**” y aparece una ventana para crear un nuevo proceso. El usuario debe ingresar una descripción que no supere los 37 caracteres y luego si el proceso ya fue dado de alta, apareceré un mensaje en rojo que indicará que el proceso ya existe, en caso que el proceso aun no exista, se mostrara un pequeño mensaje verde indicando que la descripción es correcta y a la vez se habilitará el botón enviar, una vez que se presiona el botón enviar aparecerá un mensaje de confirmación y una vez presionado el botón “aceptar” se cerrará dicho cartel y la ventana quedará disponible en  caso que se desee crear otro proceso. 


### Caso de uso Alta de Cliente
El usuario entra al portal, presiona el botón administrar y se muestra una lista desplegable con diferentes opciones de creación. El usuario debe elegir la opción “**+ Cliente**” y aparece una ventana para crear un nuevo cliente. El usuario debe ingresar un numero de cliente (cuit o cuil) que tenga 11 caracteres y comience con 20,23,27 o … para cuit y con 30,32 y 33 para cuil, además debe ser una secuencia validad según la fórmula de cuit o cuil.  El usuario también deberá ingresar una razón social que no supere los 37 caracteres y luego si cliente ya fue dado de alta o el cuit o cuil no sean válidos, apareceré un mensaje en rojo que indicará que el cliente ya existe o el cliente no es válido según corresponda, en caso que el cliente aun no exista, se mostrara un pequeño mensaje verde indicando que la descripción y número de cliente son correctos y a la vez se habilitará el botón enviar, una vez que se presiona el botón enviar aparecerá un mensaje de confirmación y una vez presionado el botón “aceptar” se cerrará dicho cartel y la ventana quedará disponible en  caso que se desee crear otro cliente. 


### Caso de uso Alta de Subproceso
El usuario entra al portal, presiona el botón administrar y se muestra una lista desplegable con diferentes opciones de creación. El usuario debe elegir la opción “**+ Subproceso**” y aparece una ventana para crear un nuevo proceso. El usuario debe ingresar un proceso existente y si este es valido, se mostrara un mensaje de color verde indicando que el proceso es valido. El usuario debe ingresar una descripción que no supere los 37 caracteres y luego si el subproceso ya fue dado de alta, apareceré un mensaje en rojo que indicará que el subproceso ya existe, en caso que el subproceso aun no exista, se mostrara un pequeño mensaje verde indicando que la descripción es correcta. El usuario deberá seleccionar los tipos documentales que tendrá el nuevo subproceso y para ello, la aplicación mostrara una lista que tendrá todos los tipos documentales existentes en ese momento. En este punto se podrá elegir todos los documentos mediante la opción “seleccionar todo” o solo algunos documentos seleccionando los tipos documentales deseados. Una vez que todos los parámetros ingresados pasen las validadciones, se habilitará el botón enviar y al presionarlo aparecerá un mensaje de confirmación y una vez presionado el botón “aceptar” se cerrará dicho cartel y la ventana quedará disponible en  caso que se desee crear otro subproceso. 

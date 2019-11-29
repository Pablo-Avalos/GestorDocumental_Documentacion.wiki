# Casos de uso

## Búsqueda de documentos por proceso

* Paso 1 - El usuario ingresa a la aplicación
* Paso 2 - El usuario selecciona la solapa digitalizar
* Paso 3 - El sistema le provee los procesos disponibles
* Paso 4 - El usuario elige el proceso para el que va a digitalizar
* Paso 5 - El sistema provee una lista de subprocesos del proceso elegido
* Paso 6 - El usuario elige el subproceso para el cual va a digitalizar
* Paso 7 - El sistema habilita el botón buscar
* Paso 8 - El usuario elige una operación 
* Paso 9 - El usuario presiona el botón buscar 
* Paso 10 - El sistema le muestra una lista de documentos que cumplen con los criterios de la búsqueda
* Paso 11 - El usuario presiona en la lista sobre el documento que quiere ver
* Paso 12 - El sistema muestra el documento en una venta emergente (también dará la posibilidad de descargar, navegar, rotar y ajustar el pdf)
* Paso 13 - El usuario visualiza el documento y luego cierra la ventana.

### Búsqueda de documentos por proceso Flujo alternativo (operación desconocida) 
* Paso 8.1 El usuario deja vacío el campo operación 
* Paso 9 - El usuario presiona el botón buscar 
* Paso 10 - El sistema le muestra una lista de documentos que cumplen con los criterios de la búsqueda
* Paso 11 - El usuario presiona en la lista sobre el documento que quiere ver
* Paso 12 - El sistema muestra el documento en una venta emergente (también daré la posibilidad de descargar, navegar, rotar y ajustar el pdf)
* Paso 13 - El usuario visualiza el documento y luego cierra la ventana.

***

## Búsqueda de documento por cliente

_El usuario ingresa a la aplicación, selecciona la solapa **digital** e ingresa el cuit o cuil del cliente. Una vez ingresado este filtro, el usuario presiona el botón buscar y a continuación aparece una lista de documentos que cumplen con los criterios de la búsqueda. El usuario presiona en la lista sobre el documento que desea y el mismo se abre en una ventana emergente dentro de la aplicación para que pueda visualizarse el documento._

## Digitalizar documento

El usuario ingresa a la aplicación y selecciona la solapa de **digitalizar** y presiona en el botón "seleccionar archivo", elige el pdf que desea digitalizar y presiona el botón "abrir". Una vez que el cliente visualiza el pdf en la aplicación selecciona un proceso, subproceso, tipo documental y una operación, posteriormente debe elegir un cliente ingresado manualmente el cuit o cuil y debe validar que el mismo exista, si este existe debe presionar el botón enviar y el documento queda digitalizado.  

## Diagrama de casos de uso
![DiagramaCasoDeUso](https://github.com/Pablo-Avalos/GestorDocumental_Documentacion/blob/master/CasosDeUso/digitalizadoydigitalizar.jpg).

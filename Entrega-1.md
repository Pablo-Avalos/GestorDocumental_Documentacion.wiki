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

## Búsqueda por cuil de cliente

* Paso 1 - El usuario ingresa a la aplicación
* Paso 2 - El usuario selecciona la solapa digitalizado
* Paso 3 - El usuario seleciona busqueda por cliente 
* Paso 4 - El sistema da las opciones de busqueda por cuit o cuil
* Paso 5 - El usuario elige buscar por cuil
* Paso 6 - El usuario ingresa el cuil del cliente
* Paso 7 - El sistema valida el cuil y habilita el boton buscar
* Paso 8 - El usuario presiona el botón buscar
* Paso 9 - El sistema muestra una lista de documentos
* Paso 10 - El usuario presiona en la lista sobre el documento que quiere visualizar 
* Paso 12 - El sistema muestra el documento en una venta emergente (tambien dara la posibilidad de descargar, navegar, rotar y ajustar el pdf)
* Paso 13 - El usuario visualiza el documento y luego cierra la ventana.

### Búsqueda por cliente (flujo alternativo)
Paso 7.1 - El sistema muestra un mensaje que el cuil ingresado no es valido y no habilita el boton buscar

***

## Búsqueda por cuit de cliente

* Paso 1 - El usuario ingresa a la aplicación
* Paso 2 - El usuario selecciona la solapa digitalizado
* Paso 3 - El usuario seleciona busqueda por cliente 
* Paso 4 - El sistema da las opciones de busqueda por cuit o cuil
* Paso 5 - El usuario elige buscar por cuit
* Paso 6 - El usuario ingresa el cuit del cliente
* Paso 7 - El sistema valida el cuit y habilita el boton buscar
* Paso 8 - El usuario presiona el botón buscar
* Paso 9 - El sistema muestra una lista de documentos
* Paso 10 - El usuario presiona en la lista sobre el documento que quiere visualizar 
* Paso 12 - El sistema muestra el documento en una venta emergente (tambien dara la posibilidad de descargar, navegar, rotar y ajustar el pdf)
* Paso 13 - El usuario visualiza el documento y luego cierra la ventana.

### Búsqueda por cliente (flujo alternativo)
Paso 7.1 - El sistema muestra un mensaje que el cuit ingresado no es valido y no habilita el boton buscar

***

## Digitalización de documento

* Paso 1 - El usuario ingresa a la aplicación 
* Paso 2 - El usuario selecciona la solapa de digitalizar
* Paso 3 - El sistema muestra la pantalla con el botón "seleccionar archivo"
* Paso 3 - El usuario presiona en el botón "seleccionar archivo"
* Paso 4 - El usuario elige el pdf que va a digitalizar
* Paso 5 - El usuario presiona el botón "abrir"
* Paso 6 - El sistema muestra el pdf en la ventana de digitalización
* Paso 7 - El usuario selecciona un proceso, subproceso,tipo documental, operación, cliente
* Paso 8 - El sistema valida que el cliente exista y habilita el botón enviar
* Paso 9 - El usuario presiona el botón enviar
* Paso 10 - El sistema envía el documento y muestra un mensaje indicando que se guardo correctamente
* Paso 11 - El usuario presiona aceptar
* Paso 12 - El sistema deja la venta disponible para digitalizar un nuevo documento.

### Digitalización de documento (flujo alternativo)
Paso 8.1 - El sistema muestra un mensaje indicando que el cliente no existe y no habilita el botón enviar 

***

## Diagrama de casos de uso
![DiagramaCasoDeUso](https://github.com/Pablo-Avalos/GestorDocumental_Documentacion/blob/master/CasosDeUso/digitalizadoydigitalizar.jpg).

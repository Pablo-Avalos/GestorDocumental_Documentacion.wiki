# Incorporación de funcionalidad de guarda y visualización de documentos
_Para la guarda y búsqueda de documentos se utiliza el base64 del pdf._

## Guarda de documentación:
_Los documentos se guardan a partir de un base64 que se obtiene del pdf que llega por servicio desde el frontend. Cuando se recibe el pdf, se genera el base64 y se guarda en la base en un campo de tipo longblob._


## Búsqueda de documentación:

_Los documentos se recuperar a partir del id digital que tiene asociado un base64 que se obtiene de la base de datos. Cuando se reciben en el frontend, estos documento se vuelven a armar y se muestran en un iFrame._

_Se agregó también en el visor de documentos la posibilidad de rotar, descargar, imprimir, navegar, ajustar, hacer zoom mas y menos al documento._

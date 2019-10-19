# Incorporación de funcionalidad de guarda y visualización de documentos
_Para cumplir con esta funcionalidad, se utilizo el base64 detallado en la entrega 2_

## Problema con el FTP:
_Para realizar el ftp, se esperaba generar el pdf en una carpeta temporal para luego mover al servidor el documento llamando a los métodos nativos de ftp. El problema que surgió fue que al crear el documento en el temporal, ubuntu no terminaba de generar el mismo hasta que no se abría el directorio en el que se encontraba el documento, por este motivo se enviaba por ftp un documento mal formado y al descargar el documento desde filezilla no se visualizaba o se visualizaba con menos contenido que el original._
### # Resumen y Objetivo
Este documento fue generado como una explicacion, primero para mí un programador de sistemas y luego para otros programadores para entender el concepto de factura electronica y su implementacion a nivel técnico. Favor de reportar cualquier inconsistencia, mejora, etc.

> **AVISO**: El autor o autores del contenido de este sitio web no se hacen responsables del uso de esta información, de su veracidad, ni de cualquier acción o responsabilidad originada por la información y/o código fuente proporcionado en este sitio web. Es responsabilidad de usted como lector verificar que la información contenida en este sitio web sea válida, vigente y correcta. Este sitio web solo sirve para fines informativos. La información aqui contenida NO fue escrita por un contador público.

### A nivel programación, ¿Qué es una Factura Electrónica?
Básicamente es un documento de texto en formato [[XML|http://es.wikipedia.org/wiki/Extensible_Markup_Language]], el cual representa dentro de su contenido, a un comprobante fiscal digital (que puede ser una factura, un recibo de honorarios, etc). Cabe señalar que este documento XML tiene ciertas etiquetas de seguridad para hacerlo unico e inalterable, los cuales vienen a ser el "Sello Digital" que es un código único generado por el "Certificado Digital" del contribuyente emisor y que sirve para verificar que el contenido del XML (la factura) no haya sido modificado manualmente (si lo fué, el Sello Digital no coincidirá al ser validado el comprobante).

Esta factura electronica, un comprobante fiscal digital, "CFD" (de ahora en delante), se puede enviar al cliente (receptor) en su formato nativo de XML, y opcionalmente en una representación impresa de la misma, aunque con solo enviar el archivo XML correcto de la factura se habrá cumplido con la obligación ante el SAT.

### ¿Cuales son los pasos para generar la factura electrónica?
Previamente de contar, como emisor de la factura electrónica con todos los requisitos para poder emitirlas, a nivel técnico los pasos para generar la factura electrónica son los siguientes:

1. Procesar el certificado otorgado por el SAT para obtener la Vigencia y el Numero de Serie.
2. Convertir a su lenguaje de programación usado las estructuras definidas por el XSD del CFD en la version a usar, ya sea la 2.0 o 3.2, 3.3, etc.
3. Ya con estas estructuras definidas en su lenguaje de programación, es necesario "crear" o llenar el elemento "Comprobante" del documento XML con los datos de su factura asegurandose de seguir todas las reglas semánticas propias del XML y de los elementos y atributos para dicho XML definidos por el SAT (detallados en el Anexo 20).
4. Ya que se haya terminado el XML, el cual tiene los elementos "sello" y "certificado" vacios se procede a generar la "Cadena Original", ya sea manualmente y siguiendo las reglas del Anexo 20 o bien transformando el XML usando los archivos XSLT de transformacion proveidos por el SAT.
5. Una vez que se tiene la [[Cadena Original]], [[se "sella" la factura|Como-generar-el-sello-digital]].
6. Ya que se tenga calculado el "sello" se asigna su valor al elemento del mismo nombre del tag "Comprobante" y se guarda el XML final como la factura
7. ¡Listo! el archivo XML generado se guarda y esta es la factura electrónica.

Cabe señalar que es importante [[que se valide la factura electrónica|Como validar mi factura electronica]], sobre todo al principio que se hacen pruebas para verificar que se esta generando correctamente el archivo.
 

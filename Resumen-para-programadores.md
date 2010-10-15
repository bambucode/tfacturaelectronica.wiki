Este documento fue generado como una explicacion, primero para mí, luego para otros programadores para entender el concepto de factura electronica y su implementacion a nivel de programación.

** AVISO: El autor o autores del contenido de este sitio web nos hacemos responsables del uso de esta información, de su veracidad, ni cualquier acción o responsabilidad originada por la misma. Es responsabilidad del lector verificar que la información contenida en este sitio web sea válida y correcta. Este sitio web solo sirve para fines informativos. La información aqui contenida NO fue escrita por un contador público. **

# A nivel programación, ¿Qué es una Factura electrónica?
Basicamente es un documento XML, el cual representa dentro de su contenido, a un comprobante fiscal digital (que puede ser una factura, un recibo de honorarios, etc). Cabe señalar que este documento XML, que es un archivo de texto comun y corriente, tiene ciertas propidades o elementos de seguridad para hacerlo unico e inalterable, los cuales vienen a ser el "Sello Digital" que es un código único generado por el "Certificado Digital" del contribuyente emisor y que sirve para verificar que el contenido del XML (la factura) no haya sido modificado manualmente (si lo fué, el Sello Digital será diferente).

Esta factura electronica, un comprobante fiscal digital, "CFD" (de ahora en delante), se puede enviar al cliente (receptor) en dicho formato XML, y opcionalmente en una representación impresa de la misma, aunque con solo enviar el archivo XML correcto de la factura se habrá cumplido con la obligación ante el SAT.

# Factura Electronica (clase TFacturaElectronica)
Esta es la clase principal que representa, valga la reduncancia una factura electronica, que a su vez es un Comprobante Fiscal Digital. Como cualquier factura normal de papel, tiene propiedades y metodos comunes como lo son: Cliente, Emisor, Articulos o Conceptos, Total, Impuestos, etc.

Estos metodos y propiedades son definidos oficialmente en el [[XSD|http://es.wikipedia.org/wiki/XML_Schema]] definido por el SAT en la liga de la version 2.0. Esto lo hace el SAT para que se pueda evolucionar el formato de la factura digital para extenderlo, por ello incluso ya ha implementado la version 3.0 del mismo la cual extiende a la version CFD v2.0.


## Glosario de terminos
* XML
* Sello Digital
* Certificado Digital

 

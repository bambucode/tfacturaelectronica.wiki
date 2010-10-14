Este documento fue generado como una explicacion, primero para mí, luego para otros programadores para entender el concepto de factura electronica y su implementacion a nivel de programacion y de este proyecto.

**A nivel programación, ¿Qué es una Factura electrónica?**
Basicamente es un documento XML, el cual representa dentro de su contenido, a un comprobante fiscal digital (que puede ser una factura, un recibo de honorarios, etc). Cabe señalar que este documento XML, que es un archivo de texto comun y corriente, tiene ciertas propidades o elementos de seguridad para hacerlo unico e inalterable, los cuales vienen a ser el "Sello Digital" que es un código único 

**Factura Electronica (TFacturaElectronica)**
Esta es la clase principal que representa, valga la reduncancia una factura electronica, que a su vez es un Comprobante Fiscal Digital. Como cualquier factura normal de papel, tiene propiedades y metodos comunes como lo son: Cliente, Emisor, Articulos o Conceptos, Total, Impuestos, etc.

Estos metodos y propiedades son definidos oficialmente en el [[XSD|http://es.wikipedia.org/wiki/XML_Schema]] definido por el SAT en la liga de la version 2.0. Esto lo hace el SAT para que se pueda evolucionar el formato de la factura digital para extenderlo, por ello incluso ya ha implementado la version 3.0 del mismo la cual extiende a la version CFD v2.0.
 

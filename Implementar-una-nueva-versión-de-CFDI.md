Una vez que el SAT publica una nueva versión de CFDI publica una serie de documentos útiles a nivel programación, principalmente:

* Estructura del CFDI a través de un archivo XML Schema Definition (archivo XSD)
* Archivos de transformación XSLT

Con estos archivos podremos implementar una nueva versión de CFDI en la librería. Los pasos son los siguientes:

### 1. Genererar las clases que hagan referencia a la estructura del nuevo XML
Haciendo uso de la herramienta XML Data Binding de Delphi, creamos las clases necesarias para poder llenar el XML directamente desde una instancia de Delphi, para ello creamos la clase de la siguiente manera:

1. Ingresamos a `File...`, `New...`, `XML Data Binding`
2. Ingresamos como parámetro la definición del XSD (Ejemplo: cfdv33.xsd)
3. Modificamos los nombres auto-generados por Delphi para seguir la siguiente convención:

* `IXMLComprobante`, cambiar por `IXMLComprobanteV33` para distinguir las versiones a nivel código.
* Todas las clases que comiencen con `IXMLComprobante` renombrarlas para que comiencen igual que el punto anterior, por ejemplo `IXMLComprobante_Emisor` por `IXMLComprobanteV33_Emisor`


### Verificar convenciones
Para facilitar el uso de diferentes versiones de CFD/I en la librería deberás corroborar que la nueva clase que acabes de generar siga las siguientes convenciones:

* La interfase del comprobante debe llamarse `IComprobanteFiscal%Version%`, por ejemplo `IComprobanteFiscalV33`
* Toda referencia auto-generada por Delphi que sea `IXMLComprobante` deberá cambiarse por `IComprobanteFiscal%Version%` por ejemplo, en lugar de llamarse `IXMLComprobante_Emisor`, deberá llamarse `IComprobanteFiscalV33_Emisor`.
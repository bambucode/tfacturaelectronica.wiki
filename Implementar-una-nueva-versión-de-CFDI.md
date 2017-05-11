Una vez que el SAT publica una nueva versión de CFDI publica una serie de documentos útiles a nivel programación, principalmente:

* Estructura del CFDI a través de un archivo XML Schema Definition (archivo XSD)
* Archivos de transformación XSLT

Con estos archivos podremos implementar una nueva versión de CFDI en la librería. Los pasos son los siguientes:

### 1. Genererar las clases que hagan referencia a la estructura del nuevo XML
Haciendo uso de la herramienta XML Data Binding de Delphi, creamos las clases necesarias para poder llenar el XML directamente desde una instancia de Delphi, para ello creamos la clase de la siguiente manera:

1. Ingresamos a `File...`, `New...`, `XML Data Binding`
2. Ingresamos como parámetro la definición del XSD (Ejemplo: cfdv33.xsd)
3. Modificamos la clases, métodos y nombres auto generados por las convenciones indicadas más abajo.
4. Guardamos el archivo recién generado en el subdirectorio `Versiones\` del proyecto con su respectivo nombre y convención: `Facturacion.Comprobante%Version%.pas`, por ejemplo: `Facturacion.ComprobanteV33.pas`.


### Implementar convenciones esperadas por la librería

Para facilitar el uso de diferentes versiones de CFD/I en la librería deberás corroborar que la nueva clase que acabes de generar siga las siguientes convenciones:

1. La interfase del comprobante debe llamarse `IComprobanteFiscal%Version%`, por ejemplo `IComprobanteFiscalV33`
2. Toda referencia auto-generada por Delphi que sea `IXMLComprobante` deberá cambiarse por `IComprobanteFiscal%Version%` por ejemplo, en lugar de llamarse `IXMLComprobante_Emisor`, deberá llamarse `IComprobanteFiscalV33_Emisor` (Ejemplo).
3. Cambiar los nombres de las clases que implementan las interfaces por los nombres de la convención, por ejemplo, cambiar `TXMLComprobante` por `TComprobanteFiscalV33`. (Nótese la T del principio) (Ejemplo).
4. Cambiar los nombres de los métodos auto generados de creación y lectura de comprobantes, por ejemplo `GetComprobante` por `GetComprobanteFiscal%Version%.`, `NewComprobante` por `NewComprobanteFiscalV33` y `LoadComprobante` por `LoadComprobanteFiscalV33` (Ejemplo)
5. Implementar método `establecerAtributosDeCFDI` con la siguiente implementación (Ejemplo):

```pascal
procedure establecerAtributosDeCFDI(comprobante: IComprobanteFiscalV33);
begin
  comprobante.SetAttribute('xmlns:xsi', 'http://www.w3.org/2001/XMLSchema-instance');
  comprobante.SetAttribute('xsi:schemaLocation', 'http://www.sat.gob.mx/cfd/3 http://www.sat.gob.mx/sitio_internet/cfd/3/cfdv33.xsd');
  comprobante.Version := '3.3';
end;
```

**NOTA**: Verificar llenar los valores correctos de `schemaLocation`, `Version`, etc. según la version del CFDI que se esté implementado.

6. Mandar llamar metodo `establecerAtributosDeCFDI` en el método `AfterConstruction` para que se llenen las propiedades de forma correspondiente (Ejemplo).
7. Cambiar interface "padre" del comprobante por `IComprobanteFiscal` (Ejemplo).
8. Incluir el Namespace de `cfdi:` en las rutinas de lectura/creación del CFDI (Ejemplo)
9. Incluir el Namespace de `cfdi:` en las rutinas de creaciones de nodos hijo (ItemTags) (Ejemplo)
10. Implementar el método `AsignarTimbre` el cual deberá anexar el nodo XML del TimbreFiscalDigital al comprobante (Ejemplo).

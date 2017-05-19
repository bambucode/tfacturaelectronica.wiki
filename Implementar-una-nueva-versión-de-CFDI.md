Una vez que el SAT publica una nueva versión de CFDI publica una serie de documentos útiles a nivel programación ([Anexo 20](http://www.sat.gob.mx/informacion_fiscal/factura_electronica/Paginas/Anexo_20_version3.3.aspx)), principalmente:

* Estructura del CFDI a través de un archivo XML Schema Definition (archivo XSD)
* Archivos de transformación XSLT

Con estos archivos podremos implementar una nueva versión de CFDI en la librería. Los pasos son los siguientes:

### 1. Genererar las clases que hagan referencia a la estructura del nuevo XML
Haciendo uso de la herramienta XML Data Binding de Delphi, creamos las clases necesarias para poder llenar el XML directamente desde una instancia de Delphi, para ello creamos la clase de la siguiente manera:

1. Ingresamos a `File...`, `New...`, `XML Data Binding`
2. Ingresamos como parámetro la definición del XSD (Ejemplo: cfdv33.xsd)
3. Guardamos el archivo recién generado en el subdirectorio `Versiones\` del proyecto con su respectivo nombre y convención: `Facturacion.Comprobante%Version%.pas`, por ejemplo: `Facturacion.ComprobanteV33.pas`. ([Ejemplo](https://github.com/bambucode/tfacturaelectronica/pull/82/commits/dabaf6443c174da07501e2275a517eb77409be8e))

![](https://github.com/bambucode/tfacturaelectronica/blob/master/docs/data_binding_cfdi33.png)

#### Implementar convenciones esperadas por la librería

Para facilitar el uso de diferentes versiones de CFD/I en la librería deberás corroborar que la nueva clase que acabes de generar siga las siguientes convenciones:

1. La interfase del comprobante debe llamarse `IComprobanteFiscal%Version%`, por ejemplo `IComprobanteFiscalV33`
2. Toda referencia auto-generada por Delphi que sea `IXMLComprobante` deberá cambiarse por `IComprobanteFiscal%Version%` por ejemplo, en lugar de llamarse `IXMLComprobante_Emisor`, deberá llamarse `IComprobanteFiscalV33_Emisor` ([Ejemplo](https://github.com/bambucode/tfacturaelectronica/pull/82/commits/6c75d5cd34bb8d8b92695678a5c7a7a04d35633a)).
3. Cambiar los nombres de las clases que implementan las interfaces por los nombres de la convención, por ejemplo, cambiar `TXMLComprobante` por `TComprobanteFiscalV33`. (Nótese la T del principio) ([Ejemplo](https://github.com/bambucode/tfacturaelectronica/pull/82/commits/0f0e61e148b19740e99dd765b508593b74c36977)).
4. Cambiar los nombres de los métodos auto generados de creación y lectura de comprobantes, por ejemplo `GetComprobante` por `GetComprobanteFiscal%Version%.`, `NewComprobante` por `NewComprobanteFiscalV33` y `LoadComprobante` por `LoadComprobanteFiscalV33` ([Ejemplo](https://github.com/bambucode/tfacturaelectronica/pull/82/commits/37c4bc62295787690bc2f6411a630b47f00cf1b6))
5. Implementar método `establecerAtributosDeCFDI` con la siguiente implementación ([Ejemplo](https://github.com/bambucode/tfacturaelectronica/pull/82/commits/c7a6638f7fdd0b33b59ff6bc1f05a984c52cd1d9)):

```pascal
procedure establecerAtributosDeCFDI(comprobante: IComprobanteFiscalV33);
var
  documentoBase: IXMLDocument;
const
  _NODO_XSI     = 'xmlns:xsi';
  _NODO_SL      = 'xsi:schemaLocation';
  _NODO_VERSION = 'Version';
begin
  // Agregamos la auto identacion
  comprobante.OwnerDocument.Options := [doNodeAutoCreate, doAttrNull, doAutoPrefix, doNamespaceDecl, doNodeAutoIndent];

  if (comprobante.AttributeNodes.FindNode(_NODO_XSI) = nil) then
      comprobante.SetAttribute(_NODO_XSI,
                               'http://www.w3.org/2001/XMLSchema-instance');

  if (comprobante.AttributeNodes.FindNode(_NODO_SL) = nil) then
    comprobante.SetAttribute(_NODO_SL,
                            'http://www.sat.gob.mx/cfd/3 http://www.sat.gob.mx/sitio_internet/cfd/3/cfdv33.xsd');

  if (comprobante.AttributeNodes.FindNode(_NODO_VERSION) = nil) then
    comprobante.Version := '3.3';
end;
```

**NOTA**: Verificar llenar los valores correctos de `schemaLocation`, `Version`, etc. según la version del CFDI que se esté implementado.

6. Mandar llamar metodo `establecerAtributosDeCFDI` en el método `AfterConstruction` para que se llenen las propiedades de forma correspondiente ([Ejemplo](https://github.com/bambucode/tfacturaelectronica/pull/82/commits/2065ef717fabd03803e89007346ce15f16b13196)).
7. Cambiar interface "padre" del comprobante por `IComprobanteFiscal` ([Ejemplo](https://github.com/bambucode/tfacturaelectronica/pull/82/commits/6642ec1635ddc0b37677c1cfde7035f15638f53e)).
8. Incluir el Namespace de `cfdi:` en las rutinas de lectura/creación del CFDI ([Ejemplo](https://github.com/bambucode/tfacturaelectronica/pull/82/commits/c2dc6056df6c0bb4fe4edfc687a2647000f0ada0))
9. Incluir el Namespace de `cfdi:` en las rutinas de creaciones de nodos hijo (ItemTags) ([Ejemplo](https://github.com/bambucode/tfacturaelectronica/pull/82/commits/c5a6a45f5fc383227f0e041fbf0267184da17252))

### 2. Genererar clase para manejo del Timbre Fiscal Digital
Al igual que se hizo para el XML del Comprobante, haremos una clase usando el XML Data Binding Wizard de Delphi leyendo el archivo XSD que corresponda al Timbre Fiscal Digital, por ejemplo `TimbreFiscalDigitalv11.xsd` para la versión 3.3. Los pasos son los siguientes:

1. Crear la clase usando el XML Data Binding Wizard con el XSD correspondiente del Timbre Fiscal Digital. ([Ejemplo](https://github.com/bambucode/tfacturaelectronica/pull/88/commits/bcc45f10ba202e4d725a7397869d9f7c1e616f4a)) 
2. Cambiar los nombres auto-generados para seguir la convención, por ejemplo `IXMLTimbreFiscalDigital` por `ITimbreFiscalDigitalV32` ([Ejemplo](https://github.com/bambucode/tfacturaelectronica/pull/88/commits/b0d33e5e11a9378ead808997ee4c26667b2d0a79))
3. Cambiar los nombres de los métodos de creación y lectura del timbre para incluir la versión, por ejemplo `GetTimbreFiscalDigital` por `GetTimbreFiscalDigitalV33` ([Ejemplo](https://github.com/bambucode/tfacturaelectronica/pull/88/commits/b0d33e5e11a9378ead808997ee4c26667b2d0a79)) 
4. Incluir el Namespace de `tfd` en los métodos de creación y lectura del XML del timbre ([Ejemplo](https://github.com/bambucode/tfacturaelectronica/pull/88/commits/6bd147b5c6c52a46f1b71dabc5f739fca1545433))
5. Editar la interfase y clase correspondiente al nodo `Complemento` y agregar los métodos para la lectura del TimbreFiscal. ([Ejemplo](https://github.com/bambucode/tfacturaelectronica/pull/88/commits/1e39b1ef1be08ec6e7d79d8fa7b26d9b6ca886f2)):

```pascal
function GetTimbreFiscalDigital: ITimbreFiscalDigitalV33;
procedure SetTimbreFiscalDigital(const Value: ITimbreFiscalDigitalV33);
property TimbreFiscalDigital: ITimbreFiscalDigitalV33 read GetTimbreFiscalDigital write SetTimbreFiscalDigital;
```

6. Agregar el registro del TimbreFiscalDigital como "hijo" del nodo complemento ([Ejemplo](https://github.com/bambucode/tfacturaelectronica/pull/90/commits/8b3e744f7113c5112169cdc650350b4ba941aafc))
7. Agregar la funcionalidad para los métodos Set y Get del TimbreFiscalDigital ([Ejemplo](https://github.com/bambucode/tfacturaelectronica/pull/90/commits/bebc189d48058afa582e65f20e611a4f21eae26d))
8. Implementar el método `AsignarTimbre` el cual deberá anexar el nodo XML del TimbreFiscalDigital al comprobante ([Ejemplo](https://github.com/bambucode/tfacturaelectronica/pull/82/commits/8b9d7e7b831b1b4b9be31ef0da544f644aba5aa7), [Ejemplo 2](https://github.com/bambucode/tfacturaelectronica/pull/88/commits/1e39b1ef1be08ec6e7d79d8fa7b26d9b6ca886f2#diff-7e54236f4717a262da10c88526d55119R987)).

### 3. Genererar las clases auxiliares
El paso final consiste en crear las instancias correspondientes para generar la Cadena Original, el Sello y el Código de Barras Bi dimensional de acuerdo a la versión. El proceso de generación es muy sencillo, puedes ver cómo se generaron las diferentes clases para la versión 3.2:

* [Crear clase TGeneradorDeCadenaOriginal](https://github.com/bambucode/tfacturaelectronica/pull/90/commits/34ac761b1b2f00e74a4b4d2aba5564910a005d24)
* [Crear clase TGeneradorDeSellos](https://github.com/bambucode/tfacturaelectronica/pull/90/commits/9e0f1670d4a0eee16744e368b0e395ef1f0fd25c)
* [Crear clase TGeneradorCBB](https://github.com/bambucode/tfacturaelectronica/pull/90/commits/507095051645073e74d28ff27ad1e3ded1bb7044)
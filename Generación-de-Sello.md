Los pasos para generar el "Sello" de un CFDI son los siguientes:

1. Obtener la Cadena Original del CFDI y verificar sea correcta.
2. Usando una rutina o proceso realizar la digestión de la Cadena Original usando el algoritmo indicado (MD5 para CFD 2.0, SHA1 para CFDI 3.2 y SHA256 para CFDI 3.3).
3. Realizar la conversión de la digestión del Paso #2 a un Base 64 para que solo contenga caracteres imprimibles.

## Solución de problemas

### 1. Verificar que la Cadena Original sea la correcta
Debido a que comenzamos con la Cadena Original, es importante verificar que esta cadena sea la correcta. Para ello podemos usar una herramienta externa la cual sepamos con certeza que genera la Cadena Original de forma válida. Por ejemplo podemos usar un CFDI ejemplo previamente sellado y timbrado y procesarlo a través de la herramienta [ValidaCFD](http://www.validacfd.com/validacfd/) para obtener la Cadena Original como se muestra en la figura:

![Comparación de Cadena Original con ValidaCFD](https://github.com/bambucode/tfacturaelectronica/raw/master/docs/comparar_cadena_original_validacfd.png)

Adicionalmente podemos usar [ésta pagina de Solución Factible](http://solucionfactible.com/sfic/capitulos/timbrado/cadena_original.jsp#herramientaCO) para comparar los resultados propios con los de dicha página para encontrar diferencias.
 
Posteriormente copiamos la Cadena Original que estamos procesando nosotros y la generada por ValidaCFD y usando alguna herramienta (como Beyond Compare) corroborar que sea la misma. Si no lo es, buscar las diferencias y corregirlas.

### 2. Corroborar que la rutina/proceso de digestión sea correcto
Corroborar que el proceso de digestión sea el correcto:

* MD5 para CFD 2.0
* SHA1 para CFDI 3.2 (depreciado a partir de 1 de Julio de 2017)
* SHA256 para CFDI 3.3 (1 de Julio de 2017 -)

Para ello podemos corroborar que la digestión es correcta usando el [Certificado de Pruebas del SAT](cert.com) y la herramienta OpenSSL:

```openssl dgst -sha256 -sign AAA010101AAA.pem texto.txt | openssl enc -base64 -A > resultado.txt```

Aqui debemos corroborar que la salida de nuestro algoritmo de digestión sea el mismo que el contenido en el archivo `resultado.txt` generado por OpenSSL.

### 3. Verificar que la Cadena Original esté en UTF8
Es importante señalar que la codificación de la Cadena Original debe estar en UTF8, para ello debes de manejar el tipo `RawByteString` en versiones recientes de Delphi y `UTF8String` en versiones anteriores (Delphi 2007 y anteriores).

Es importante señalar que en las versiones más recientes de Delphi, XE en delante, el tipo `String` es sinónimo de `UnicodeString` el cual por default es UTF-16. Así que si tienes el siguiente código, no funcionará:

```
var
   cadenaOriginal : RawByteString;
begin
   cadenaOriginal := '||3.3|A|123|2017-04-26T09:31:14|01|20001000000200001428|Credito...';
```

El valor de `cadenaOriginal` no será válido puesto que es UTF-16. Para hacerlo funcionar deberás convertirlo primero en UTF8.
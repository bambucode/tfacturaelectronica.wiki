El procedimiento para generar el sello digital consiste en lo siguiente:

### Requisitos
* Contar con la llave privada del emisor (archivo .key)
* Contar con la clave para abrir la llave privada.
* Haber obtenido la Cadena Original de la Factura Electrónica.
	
### Procedimiento paso a paso
1. Codificar en [[UTF8|http://es.wikipedia.org/wiki/UTF-8]] la [[Cadena Original]].
2. Hacer una "digestion"/"hashing" usando el algoritmo MD5 (para CFD 2.0/2.2) o SHA1 (para CFDI 3.2) y SHA256 (para CFDI 3.3).
3. Al resultado de dicha "digestión" encriptarlo usando la llave privada usando el algoritmo RSA (Archivo con extension .key)
4. Al resultado convertirlo a una cadena imprimible (usando [[base64|http://es.wikipedia.org/wiki/Base64]]).

El resultado en formato "base64" es el "Sello Digital". Ejemplo: `J6sK6mbjwFjTTuJn1vzc11JgcYufGSgDN19s9eGIPAZPwrUxTkNQt2yjpsVHBFxS8JA66S/JLRM32CgoqXCjMOGq3ac7bpDxUK+Yj8GTsYN1xBV5nzeM5tyO2+GpNgYjhSEOggLPd/kYomxDqEHARFwhkYsCz1VmwTeoGfLpE0fCjuiW/s5h0PePYkPl8VmC+gzNbi2fJtnBBLgv008d+Vq0lpAcW1aaK3pLkLYkVQpu0qis5sq7TSONaotVm4o0QYXvMmuQ4JHFe+ExB6avo9HGgJVHeqONwR5XKbWaxGHeLJxFkYCcxgzc3Pj2URwcDeM486mrCa5JqoTfOx9Qvw=`
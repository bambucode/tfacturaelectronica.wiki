Los pasos para generar el "Sello" de un CFDI son los siguientes:

1. Obtener la Cadena Original del CFDI y verificar sea correcta.
2. Usando una rutina o proceso realizar la digestión de la Cadena Original usando el algoritmo indicado (MD5 para CFD 2.0, SHA1 para CFDI 3.2 y SHA256 para CFDI 3.3).
3. Realizar la conversión de la digestión del Paso #2 a un Base 64 para que solo contenga caracteres imprimibles.

## Solución de problemas

### 1. Verificar que la Cadena Original sea la correcta
Debido a que comenzamos con la Cadena Original, es importante verificar que esta cadena sea la correcta. Para ello podemos usar una herramienta externa la cual sepamos con certeza que genera la Cadena Original de forma válida. Por ejemplo podemos usar un CFDI ejemplo previamente sellado y timbrado y procesarlo a través de la herramienta ValidaCFD para obtener la Cadena Original como se muestra en la figura:

[IMG CADENA VALIDACFD]
 
Posteriormente copiamos la Cadena Original que estamos procesando nosotros y la generada por ValidaCFD y usando alguna herramienta (como Beyond Compare) corroborar que sea la misma.

### 2. Corroborar que la rutina/proceso de digestión sea correcto
Corroborar que el proceso de digestión sea el correcto:

* MD5 para CFD 2.0
* SHA1 para CFDI 3.2 (depreciado a partir de 1 de Julio de 2017)
* SHA256 para CFDI 3.3 (1 de Julio de 2017 -)

Para ello podemos corroborar que la digestión es correcta usando el [Certificado de Pruebas del SAT](cert.com) y la herramienta OpenSSL:

```openssl dgst -sha256 -sign AAA010101AAA.pem texto.txt | openssl enc -base64 -A > resultado.txt```

Aqui debemos corroborar que la salida de nuestro algoritmo de digestión sea el mismo que el contenido en el archivo `resultado.txt` generado por OpenSSL.


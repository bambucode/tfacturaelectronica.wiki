La "Cadena Original" es la interpretación de una parte de la factura (en formato XML) definida por el SAT la cual consiste en convertir la factura a un texto con las siguientes características:

* Serie de atributos de la factura
* Separados por pipes (`|`)

Ejemplo de "Cadena Original":

```text
||3.3|A|487248521|2017-05-12T10:36:51|01|20001000000300022817|Credito a 30 dias|100.00|0.00|MXN|1.00|116.00|I|PUE|76030|VOC990129I26|RADIOGRAFIAS INDUSTRIALES DEL CENTRO AC|601|MTI0806042N7|Juan & José & 'Niño' & "Niña"|G01|52161529|1|1|EA|PZA|Concepto No 1|100.00|100.00|0.00|16.00||
```

El procedimiento exacto para su generación se describe a detalle en el [Anexo 20 del SAT](http://www.sat.gob.mx/informacion_fiscal/factura_electronica/Documents/Gu%C3%ADaAnexo20.pdf).

### Solución de problemas
En caso de algún problema con la generación de la cadena original se debe consultar el XSLT de generación de la cadena original que corresponda a la versión del CFDI.

Adicionalmente se puede consultar (ésta pagina)[http://solucionfactible.com/sfic/capitulos/timbrado/sello.jsp] para comparar los resultados propios con los de dicha página para encontrar diferencias.
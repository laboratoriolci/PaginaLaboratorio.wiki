# Fabricación de circuitos impresos

Actualmente el laboratorio tiene la posibilidad de fabricar circuitos impresos utilizando los siguientes métodos

[Método químico](https://github.com/laboratoriolci/PaginaLaboratorio/wiki/En-desarrollo-...)      
[Método mecánico](https://github.com/laboratoriolci/PaginaLaboratorio/wiki/En-desarrollo-...)

Por el momento no disponemos de PTH,ni serigrafía de componentes



# ¿Como mandar a fabricar una placa?
Envíe un mail con el pedido de fabricación, o consulta a:
*  laboratoriolci@gmail.com

Definir si tiene una preferencia por el método químico o el método mecánico (más rápido). Consultar por disponibilidad de los mismos.

Adjuntar los siguientes archivos:

* Gerber del bottom.
* Gerber del top (en el caso que sea doble faz).
* Gerber del edge cut.
* Drill file
* PDF o PS del bottom en negativo.
* PDF o PS del top en negativo (en el caso que sea doble faz).
En NEGATIVO se invierten los colores. Las zonas con cobre deberían verse de color
blanco y las zonas sin cobre de color negro.

En caso de solicitar el agregado de Solder Mask (Mascara Antisoldante) al PCB se deberan adjuntar tambien los archivos:
*B_Mask.gbr [GERBER]
+F_Mask.gbr [GERBER] (Si el PCB es doble faz)

Recibirá una respuesta con la cotización del trabajo.

# Especificaciones

El tamaño máximo de placa que se puede hacer es de 29cm x 19cm. 
Los materiales utilizados son en simple faz FR2/FR4 y en doble faz FR4.

**IMPORTANTE**
Para circuitos doble faz: En el caso que se desee encargar una placa
doble faz, se debe tener en cuenta que el laboratorio no cuenta con el proceso de PTH
(Plated Through Hole). Para pasar de bottom a top, utilizar una vía (que deberá ser rellenada
con algún metal) y no los terminales de los componentes.


Pistas (tamaños máximos):

* 12 mils de ancho de pista.
* 12 mils de separación entre pistas.
* 12 mils de separación entre pads y pistas.
* Diámetro del pad o vía= Diámetro del agujero(0,7mm) + 24 mils. = 52 mils

Agujeros:
Se cuenta con los siguientes tamaños de mechas para realizar los agujeros en la placa:
* 0,7mm
* 0,8mm
* 1mm
* 1,1mm
* 1,2mm
* 1,4mm
* 1,3mm
* 3mm

Mecha de corte: Para realizar el corte de la placa, se utiliza una mecha de 2,4 mm, la cual
puede utilizarse también para hacer agujeros más grandes que los tamaños de mecha
especificados previamente (para hacer esto, el agujero debe figurar no como un agujero, sino
como borde.

**Recomendaciones generales:**
* Aunque el laboratorio especifica que puede realizar pistas de 12mils, y en algunos casos
puede llegar a 10mils. Se recomienda hacer pistas en lo posible mas anchas, por ejemplo
20mils. En caso de que se necesite llegar a un integrado con pistas mas finitas o mas juntas,
es posible hacerlo, pero si el diseño lo permite es conveniente hacerlas mas anchas al
alejarse del footprint del integrado.
* También es recomendable configurar las zonas de relleno para que dejen un margen
cómodo, esto evita corto circuitos molestos para reparar.
* Agregar texto legible en ambas caras del circuito evita errores de dibujos invertidos, ya que
el texto debería leerse bien en el momento de la fabricación.


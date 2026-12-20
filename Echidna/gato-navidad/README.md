# Gato de Navidad

![Gato vestido de Papá Noel](prueba-traje.png)

Versión navideña de [Happy Halloween!](../Happy_Halloween_25/README.md), pensada para que el alumnado se inicie con la placa Echidna sin necesidad de programar. Una postal interactiva, conectada a la placa en modo MkMk, permite vestir a un gato virtual: al tocar cada zona de la postal cambia una parte del personaje.

El alumnado carga el proyecto en EchidnaML, prepara la postal con materiales conductores, la conecta a la placa con pinzas de cocodrilo y prueba combinaciones. Cuando el gato está a su gusto, dibuja y colorea el diseño en la postal.

## Postal

![Postal Merry Christmas](Postal%20Merry%20Christmas.png)

[Descarga la postal en PDF](Postal%20Merry%20Christmas.pdf) (dos postales por hoja)

Cada círculo de la postal se conecta a una entrada MkMk de la placa:

| Zona de la postal | Entrada en el programa | Qué cambia |
| --- | --- | --- |
| HAT | i0 | Gorro: Papá Noel, elfo, cuernos de reno, chistera, estrella, lazo, gorro de lana u orejeras |
| EYES | i1 | Ojos |
| BODY | i2 | Color del gato (cabeza, cuerpo y cola a la vez) |
| COSTUME | i3 | Traje: Papá Noel, elfo, reno, muñeco, árbol, galleta, jersey feo o pingüino |
| ACCESSORIES | i4 | Accesorio: bufanda, regalo, collar de cascabeles, bastón, chocolate, luces enredadas o pescado |

Cada toque pasa a la opción siguiente. Los gorros, los trajes y los accesorios incluyen también la opción de no llevar nada.

## Proyecto en EchidnaML

Al pulsar la bandera verde suena "Jingle Bells", empieza a nevar y el gato aparece sin vestir. El botón DONE de la pantalla muestra el diseño terminado.

[Descarga el archivo .sb3 para EchidnaML](Gato%20navidad.sb3)

## Licencia

Merry Christmas!, de @lobo_tic, es obra derivada del proyecto de Scratch [Halloween Cat Dress Up](https://scratch.mit.edu/projects/245744567), de ipzy, que se encuentra bajo licencia CC BY-SA, y se distribuye bajo la misma licencia.

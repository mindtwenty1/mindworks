# Cómo se ve

!!! warning "Esta página tiene spoilers"
    Enumera lo que La Maraña le hace a tu pantalla y a tus oídos. Si quieres que te sorprenda, sáltatela.

![Las copias lejanas se deshacen en texturas faltantes y color plano.](../img/tangle-missing-textures.webp)

*Las copias lejanas se deshacen en texturas faltantes y color plano.*

La Maraña empeora mientras más te quedas. Llega a su máxima intensidad después de unos 15 minutos. El cielo de carne y venas y la niebla que respira están ahí desde el primer segundo y solo se hacen más fuertes.

![Una calle gris bajo un cielo de hilos](../img/tangle-grey-street.webp)
*Plana y gris, con hilos arriba.*

## Lo que ves

| Efecto | Cómo se ve |
|---|---|
| Cielo de carne | Venas y carne en vez de cielo |
| Niebla que respira | La niebla se cierra y luego se retira. El cielo se queda despejado |
| Neuronas | En el cielo, muriendo una por una |
| Hilos | Cuelgan entre las casas. Pasa a través de uno y tienes un destello cálido y desteñido de un recuerdo. Algunos están rotos y cuelgan |
| Figuras de contorno | Personas que son solo contornos pálidos, con el mundo viéndose a través. Siempre te miran y se desvanecen cuando te acercas |
| Placas | Una costra gris que crece sobre las casas |
| Gris | Por 8 a 20 segundos, todo el mundo se vuelve plano y gris |
| Texturas faltantes | Bloques de casas lejanas se vuelven magenta y negro, o un color plano. Acércate y se arreglan |
| Agujeros | Manchas negras en los muros y pisos de las casas |
| Casas estiradas | Puertas del doble de alto, ventanas hundidas, escaleras y cercas corridas a un lado |
| Fotos | Tus propias fotos cuelgan en los muros. Toda persona en ellas no tiene rostro |
| Cúpula de cráneo | Una cúpula que se cierra sobre todo |
| Momentos congelados | La vista se congela un momento en un cuadro granulado y desteñido |
| Bordes con retraso | Una segunda vista se queda atrás en los bordes |
| Giro borroso | Girar la cabeza emborrona la vista |
| Apagones | La pantalla se pone negra. Cuando se aclara, miras hacia otro lado |
| Brújula | Apunta fijo a nada, y luego a otra cosa |
| Animales | Descoloridos |
| Inventario | Ábrelo y tu figura siempre mira hacia otro lado del mouse |

Algo de esto puedes suavizarlo en el menú de Efectos de pantalla. Mira [Comandos y configuración](../config.md). Las texturas faltantes no están en ese menú.

![Un eco tuyo, borroso, bajo casas boca abajo](../img/tangle-echo.webp)
*Un eco tuyo.*

??? warning "Spoiler: el orden de aparición"
    Cada efecto empieza en un nivel visual. Sube con cada minuto y con qué tan mal está tu enfermedad.

    | Nivel | Qué empieza |
    |---|---|
    | 0 | Cielo de carne, niebla que respira |
    | 0.10 | Neuronas |
    | 0.15 | Hilos |
    | 0.20 | Figuras de contorno |
    | 0.25 | Placas |
    | 0.30 | Gris plano |
    | 0.35 | Texturas faltantes |
    | 0.40 | Agujeros |
    | 0.45 | Casas estiradas |
    | 0.50 | Fotos |
    | 0.55 | Cúpula de cráneo |
    | 0.65 | Momentos congelados |
    | 0.70 | Bordes con retraso |

    Nivel = 0.05 + 0.15 x enfermedad + minutos / 15 x (0.4 + 0.5 x enfermedad). La enfermedad va de 0 a 1.

??? warning "Spoiler: texturas faltantes"
    | Cosa | Valor |
    |---|---|
    | Qué bloques | Bloques sólidos de casas lejanas, dibujados como cubos un poco más grandes sobre el bloque real |
    | Aspecto | Magenta y negro, o un color plano de mapa con sombreado. Mitad y mitad según la posición del bloque |
    | A 20 bloques o menos de una casa | Ninguno |
    | 20 a 70 bloques | Sube de 0 a 60% de sus bloques. Se queda en 60% más allá |
    | Más de 160 bloques de tu casa real | Al menos 15% se queda roto, incluso de cerca |
    | Al acercarte | 12 bloques se arreglan cada 10 ticks |
    | Alcance | 96 bloques |
    | Claridad | Lo reduce a cero |

    Solo ocurre en el cliente.

??? warning "Spoiler: los otros aspectos"
    | Efecto | Números |
    |---|---|
    | Hilos | El destello dura 8 ticks, como máximo una vez cada 10 segundos. Un tercio están rotos. Dos hebras torcidas se unen hasta a 56 bloques |
    | Figuras de contorno | A 28 a 56 bloques en las calles. Una a 16 bloques o menos se desvanece y aparece de pie en otro lugar |
    | Placas | Repartidas en casas a 40 bloques o menos, 1 bloque por cada 2 segundos por casa. Empiezan en ventanas, puertas, camas y lámparas. Una casa que viste antes está más cubierta. Solo en tu pantalla |
    | Neuronas | Células nerviosas unidas por hilos con chispas. Mueren una a la vez, hasta 80% después de 20 minutos, y se quedan muertas |
    | Gris plano | Cada 45 a 150 segundos, se mantiene 8 a 20 segundos, se desvanece en 40 ticks |
    | Agujeros | Hasta 3 por casa a 48 bloques o menos. Nada cae |
    | Casas estiradas | Se hace una vez, la primera vez que llegas a 48 bloques. Todas las puertas del doble de alto, 60% de las ventanas hundidas 2 bloques, 70% de escaleras, losas, cercas, mesas de trabajo, atriles y macetas corridas 2 a 3 bloques |
    | Fotos | Una por casa, hasta 6 a 40 bloques, de 1.4 bloques de ancho. Las fotos que sostienes en la mano también no tienen rostro |
    | Momentos congelados | Cada 40 a 120 segundos, durante 10 ticks |
    | Bordes con retraso | La segunda vista va 1 segundo atrás |
    | Giro borroso | Llega a su pico en 320 grados por segundo, se desvanece despacio, y el enfoque regresa cuando dejas de girar |
    | Niebla que respira | Hacia adentro hasta 24 bloques y hacia afuera hasta 64, cada 12 segundos |
    | Apagones | Cada 60 a 180 segundos, no con una pantalla abierta. Negro por 2 segundos. A la mitad te giras 90 a 270 grados, cambian tu inclinación y tu casilla de la barra, y la hora del día salta |
    | Multitud | La primera visita en un mundo tiene 14 figuras de contorno. Cada visita posterior tiene 2 menos, hasta 1. Dentro de una visita, una se va cada 3 minutos, hasta la mitad. Las visitas se cuentan en `mindworks/tangle_visits/` |

![A veces los bloques pierden sus texturas y todo se vuelve gris plano.](../img/tangle-flat-grey.webp)

*A veces los bloques pierden sus texturas y todo se vuelve gris plano.*

## Lo que oyes

Viejas canciones de Minecraft vuelven en pedazos. Una aparece rota, casi se aclara, luego se desarma y desaparece. Cuanto más tiempo estés perdido, más cortas y débiles son. De vez en cuando suenan unos segundos espeluznantes de un disco en tu cabeza, un recuerdo incompleto.

Entre ellas oyes un zumbido grave, golpes y crujidos de las puertas y cofres de las copias, pasos que se acercan por detrás, un susurro detrás de la cabeza y un lamento lejano. Los sonidos vienen del lado equivocado.

Cerca de la casa real el zumbido se calma. Es una forma más de saber que estás cerca.

??? warning "Spoiler: el ambiente"
    Cada 8 a 25 segundos pasa algo a tu alrededor, a menudo justo después de que el zumbido baja unos segundos. Golpes y crujidos vienen de puertas y cofres a 8 a 24 bloques. Si te quedas cerca de una casa el tiempo suficiente, sus cofres y puertas empiezan a sacudirse solos, sin ninguna figura. Cualquier sonido puede reflejarse hacia ti a la misma distancia, así que los pasos a tu izquierda se oyen a tu derecha. Cuando El Olvido nota a un amigo, sube una oleada y corta en silencio.

## Chat de voz

Con Simple Voice Chat, una frase que alguien dijo antes suena detrás de ti cada 40 a 90 segundos, convertida en susurro. Las voces de extraños salen aplastadas y desde 4 a 10 bloques de donde están de verdad.

Un amigo parado cerca del Fuego de claridad oye de vez en cuando una frase salir de las llamas, repetida cuatro veces, desvaneciéndose cada vez.

??? warning "Spoiler: los números"
    | Cosa | Valor |
    |---|---|
    | Largo de la frase | 0.6 a 3 segundos, como máximo 8 guardadas por jugador |
    | Voz | Un susurro en el color de voz del hablante |
    | Al revés | 30% sale al revés, o palabra por palabra al revés |
    | Posición | Justo detrás de tu cabeza |
    | Fuego | Habla a los amigos a 10 bloques o menos cada 12 a 25 segundos, con volumen 1, 0.55, 0.3 y 0.15 |
    | Voz desconocida | Aplastada a 24 niveles, descarta 16% de los cuadros, salta a un nuevo punto a 4 a 10 bloques cada 3 segundos |

## La cámara

La cámara muestra SIN SEÑAL, con un siseo como el de un televisor sin señal, y no toma nada.

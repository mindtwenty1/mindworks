# Cámara y fotos

Tienes una cámara desde el principio. No ocupa un espacio de objetos.

![Una pared de cuadros que cambiaron de motivo](img/paintings.webp)
*Los cuadros también cambian cuando empiezas a olvidar.*

## Teclas

| Tecla | Qué hace |
|---|---|
| ++v++ | Levanta la cámara, presiona otra vez para guardarla |
| Atacar (clic izquierdo) | Toma una foto |
| Rueda | Zoom, hasta x4 |
| ++g++ | Abre tus fotos |
| ++o++ | Configuración de Mindworks |
| Mantén ++left-alt++ | Libera el cursor |

Puedes cambiarlas todas en Controles, en la sección Mindworks. Cinco segundos después de entrar a un mundo, un aviso arriba a la derecha te dice cómo abrir la cámara, hasta que la abras una vez. La primera vez que levantes la cámara aparece un aviso que dice "Tu cámara: Presiona V para abrirla". Con la cámara levantada, una barra de ayuda muestra las teclas: disparar, rueda para hacer zoom, selfie, cursor y guardar.

La vista selfie es la tecla de perspectiva normal de vainilla (F5, si no la cambiaste). Mindworks no tiene una tecla propia para ella.

Mantén ++left-alt++ y el cursor se libera, con dos botones: "Configuración" arriba a la izquierda y "Fotos" arriba a la derecha. Al soltar, se cierra. ++o++ abre la pantalla de Mindworks. Si el servidor no ofrece nada que configurar, aparece "Este servidor no tiene nada que configurar de Mindworks".

## Fotos

Presiona ++g++ para ver lo que tomaste. La ventana se llama "Fotos". Si todavía no tienes ninguna, dice "Aún no hay fotos. Saca la cámara y haz clic para tomar una." Navega con las flechas izquierda y derecha.

??? warning "Spoiler: la galería"
    Las fotos se acomodan en una cuadrícula de 4 por 3 por página, de la más nueva a la más vieja. Haz clic en una para verla grande. Los botones de flecha y las teclas izquierda y derecha pasan a la siguiente foto o cambian de página. Las miniaturas se dibujan como las recuerdas una vez por cada apertura. Una foto que vuelvas a abrir en menos de 5 segundos se ve igual. Con la enfermedad alta, una foto abierta se vuelve a dibujar cada pocos segundos.

Cada foto tiene dos versiones.

| Versión | Lo que ves |
|---|---|
| Como se tomó | La escena tal como era de verdad |
| Como la recuerdas | Como la recuerdas ahora. Se vuelve a dibujar cada vez que la miras, así que cambia |

Cuando la enfermedad es leve, desaparecen cosas pequeñas. Falta un bloque, hay pasto de otro bioma, tu casa está en otro bosque, la cama es de otro color, la puerta queda un bloque más allá.

Más adelante, las ventanas se tapian. La gente mira hacia otro lado o hacia el cielo, y sus caras se borran. Casi al final, alguien de la foto lleva la piel de un desconocido, aparece una figura que no estaba, y tu casa se ve abandonada.

Las fotos muestran su imagen cuando las sostienes en primera persona como un mapa, en la descripción, en marcos de objetos y en los espacios del inventario. Cada jugador ve la imagen según su propio estado, tan gris y desvanecida como su propia pantalla. Un amigo al que se la das la ve tal como es.

Una foto impresa se vuelve a dibujar "como la recuerdas" para quien la mire. Con la enfermedad alta, cambia de golpe mientras está abierta. Las fotos no se acumulan.

Tus mascotas siempre se ven nítidas. Las mascotas con nombre mantienen su etiqueta en la imagen. Una mascota solo cuenta como parte de la toma si está cerca del centro del encuadre.

Las fotos se guardan por mundo en `mindworks/photos/` dentro de la carpeta de tu juego. El PNG guardado siempre muestra la escena real. "Como la recuerdas" solo existe en tu pantalla.

??? warning "Spoiler: límites"
    | Límite | Valor |
    |---|---|
    | Zoom | Hasta x4, 15% por cada muesca de la rueda, con una etiqueta como "x1.5" |
    | Tamaño de foto | 640 por 480 |
    | Tamaño de impresión | El PNG tiene que caber en 48 KB, o aparece "Esta foto es demasiado grande para imprimirla" |
    | "Una foto para guardar" | Una mascota a 64 bloques o menos cuenta como cerca |

??? warning "Spoiler"
    Desde la mitad en adelante, las personas y los animales de tus fotos "como las recuerdas" se giran para mirar a la cámara.

    Casi al final, tu casa en la versión recordada se deteriora: agujeros en las paredes, telarañas, musgo, paneles rotos, puertas entreabiertas, muebles desaparecidos y todo más oscuro. Los cuadros dentro de las fotos también cambian.

## Impresión

En la galería tienes tres botones más.

| Botón | Resultado |
|---|---|
| "Eliminar" | Borra la foto y su escena |
| "Como se tomó" / "Como la recuerdas" | Cambia la versión |
| "Imprimir" | Cuesta un papel y da un objeto llamado "Foto" |

Sin papel aparece "Necesitas papel para imprimirla". Una foto enorme da "Esta foto es demasiado grande para imprimirla". Una buena impresión dice "Impresa". Una foto de cámara impresa sigue llamándose "Foto". Te calma cuando una de tus propias mascotas aparece en la toma, tenga nombre o no.

La forma rápida: agáchate y usa un papel sobre tu mascota con nombre (a 8 bloques o menos). Eso se convierte en "Foto de *nombre*", con la nota "Sostenerla te calma, aunque esté lejos." Tomarle una foto con la cámara también da "Le tomaste una foto a *nombre*".

## Pestaña de canciones

Junto a Fotos hay una pestaña de Canciones. Renombra un disco de música en un yunque con el nombre de su canción y se guarda ahí, así puedes escucharla completa cuando quieras. Mira [Canciones](songs.md).

## En La Maraña

La cámara muestra SIN SEÑAL ahí, con un siseo como el de un televisor sin señal, y no toma nada.

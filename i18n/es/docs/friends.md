# Jugar con amigos

El mod está hecho para jugarse con amigos. Uno de ustedes puede vivirla mientras los demás acompañan, o varios pueden vivirla al mismo tiempo.

![Dos figuras paradas en el pasto gris](img/shadow-far.webp)
*A veces, las personas que te rodean se ven así.*

## Acompañar

Si eliges "Acompañar a otros", nunca te pasa nada raro. Ves el mundo tal como es. Tu presencia sigue contando: cuando estás cerca de un amigo que la vive, a él le avanza más despacio y retrocede un poco.

![¿De verdad es esa persona?](img/friend-copy.webp)

*¿De verdad es esa persona?*

## Ayuda que funciona

| Haz esto | Por qué |
|---|---|
| Quédate cerca, a unos 16 bloques | Es la mayor ayuda que hay |
| Ilumina su casa, duerme de noche, mantenlo alimentado | Cuidados básicos |
| Déjale algo que renombraste en un yunque | Se vuelve un recuerdo que lo calma cuando lo sostiene, y nunca olvida su nombre |
| Ayúdale a domesticar una mascota | Las mascotas ayudan, y en La Maraña una mascota puede guiarlo a casa |

!!! warning
    No te vayas de golpe después de pasar tiempo juntos. Le duele por un rato.

## Cuando no te reconocen

En el punto más bajo te ven como una sombra, con siete copias de ti paradas en círculo. Tienen que mirarte la cara fijamente durante unos segundos para reconocerte. Quédate quieto frente a ellos y déjalos.

Si activan los avisos (`/mindworks share true`, o el interruptor "Avisar a mis amigos" en la pantalla de Mindworks), recibes pistas.

| Cuándo | Mensaje |
|---|---|
| Barra de acción | "*nombre* no te reconoce en este momento" |
| Barra de acción, después | "*nombre* vuelve a reconocerte" |
| Cuando lo miras | "*nombre* probablemente no puede reconocerte" |

Como acompañante nunca te distorsionas, y siempre cuentas como ayuda. Dos jugadores que eligieron vivirla y están cerca uno del otro también se ayudan. En el punto más bajo solo cuentan los amigos que el otro jugador ya reconoció.

El modo creativo y el de espectador pausan la enfermedad para quien esté en ellos.

## La pantalla de Mindworks

El botón del menú de pausa abre "Experiencias de Mindworks". Ahí eliges "Vivir la experiencia" o "Acompañar a otros", y el interruptor "Avisar a mis amigos" está debajo.

El interruptor está apagado por defecto. Cuando está encendido, otros jugadores pueden saber cómo estás, por ejemplo cuando no los reconoces o te pierdes de noche. Cuando está apagado, nadie ve nada de tu experiencia. Pulsa "Listo" para conservar tu elección, o "Cancelar" para salir.

## Chat de voz

Con Simple Voice Chat, un amigo que no te reconoce te oye deformado y desde otro lugar. Cuando vuelve a reconocerte, suenas normal.

## Cuando se pierden

Si se duermen y despiertan en La Maraña, puedes ir a buscarlos. Mira [Amigos perdidos](tangle/multiplayer.md).

??? warning "Spoiler: cuando desapareces para ellos"
    Desaparecerás para ellos una tarde entera, y no es algo que pase una sola vez. La primera vez llega después de una hora de juego aproximadamente, y la primera visita a La Maraña también cuenta. Después puede volver a pasar tras unas seis horas más de juego sin una visita a La Maraña. Si salen de La Maraña sin encontrar casa, la siguiente llega antes. El servidor puede cambiarlo con `vanish_frequency`.

    Solo empieza por la tarde (ticks 6000 a 8000, de mediodía a eso de las 2 p. m.), en el mundo normal, cuando otro jugador está a 48 bloques o menos y tú estás despierto. Cuando pasa el intervalo, espera a esa ventana. Afecta a todos los demás jugadores del servidor, incluidos los que entran después, y sobrevive a reconexiones y reinicios.

    Solo un jugador a la vez pierde a sus amigos, y el siguiente empieza 30 a 60 minutos después del último. Si salen de La Maraña sin encontrar casa, el siguiente llega después de 20 minutos de juego, y cada fallo posterior lo acorta a tres cuartos, nunca menos de 10 minutos. Encontrar casa borra eso.

    Empieza con un golpe: su enfermedad sube de golpe el equivalente a 2 minutos, y sigue subiendo mientras estás fuera si ningún amigo está cerca. Termina cuando ha dormido al menos 2.5 segundos, cuando apaga la enfermedad, o sola después de 25 minutos en línea. Solo regresas cuando no te está mirando (fuera de 75 grados, detrás de un muro o a más de 32 bloques), en 30 segundos como máximo. Si juega solo, la misma regla de la hora lo lleva a La Maraña la primera noche que duerma después, pero solo por encima de 60%.

    No te pueden ver, oír ni leer en el chat, pero tú sí los ves. Si ellos compartieron su estado, te avisan: "*nombre* ya no te reconoce. Para él no estás aquí. Quédate cerca. Pasa cuando duerme." Cuando termina: "*nombre* vuelve a reconocerte."

    Mientras estás fuera por ellos, no se pueden hacer daño, tus sonidos y partículas no les llegan, no apareces en su lista de jugadores, y no cuentas como compañía ni como apoyo. Tus bloques dentro de 64 bloques aparecen tarde. Los objetos que sueltas llegan desde cualquier lugar después de 3 a 7 segundos cada uno.

    Un letrero que colocas queda sin verse durante 30 a 60 segundos, y una sombra escribe las mismas palabras en otro letrero cercano. Las palabras que agregas a un letrero existente aparecen 30 a 60 segundos tarde. Tus líneas anteriores del chat desaparecen de su chat como si nunca se hubieran escrito, y vuelven contigo. Tu nombre aparece en blanco donde lo leerían, y un mensaje que era solo tu nombre sale como "...". No suena música para ellos hasta que vuelves.

    A las personas cerca de ellos se les avisa en el chat cuando empieza, y si compartes, "*nombre* probablemente no puede reconocerte" aparece en la barra de acción cuando te miran a 32 bloques o menos.

    Quédate cerca de ellos. Tus bloques les aparecen tarde, y una sombra reescribe tus letreros. Esa noche entrarán a La Maraña, así que prepárate para seguirlos.

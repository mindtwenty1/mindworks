# Comandos y configuración

## Comandos para todos

| Comando | Qué hace |
|---|---|
| `/mindworks consent mindworks_dementia:dementia true` | Eliges vivirla. Nadie puede elegirla por otra persona |
| `/mindworks consent mindworks_dementia:dementia false` | Dejas de vivirla. Borra todo |
| `/mindworks share true` | Tus amigos reciben pequeñas pistas sobre tu estado (apagado por defecto) |
| `/mindworks status` | Muestra lo que elegiste vivir |

Para operadores (nivel de permiso 2 o más, o un jugador individual con trucos) también muestra `severity`, `peak` y `floor` de cada enfermedad, además de `distress`, `calm` y los anclajes de mascota.

Las respuestas dicen cosas como "Elegiste vivir *nombre*. Puedes dejarlo cuando quieras.", "Dejaste de vivir *nombre*.", "Ahora tus amigos pueden saber cómo estás." y "Nada de tu experiencia se mostrará a otros jugadores." Los acompañantes ven "Eres acompañante: ves el mundo tal como es, y tu presencia ayuda a los demás." Un nombre incorrecto da "Experiencia desconocida", y una enfermedad que el servidor desactivó da "*nombre* no está disponible en este servidor."

El botón "Mindworks" del menú de pausa hace lo mismo, con botones.

## Configuración del servidor

El archivo es `config/mindworks/server.properties`. Se crea en el primer inicio, y las claves que falten se agregan.

| Clave | Valor por defecto | Significado |
|---|---|---|
| `illnesses` | `*` | Qué enfermedades pueden elegir los jugadores. `*` son todas, vacío significa que todos solo pueden acompañar |
| `chat_echoes` | `true` | Las líneas del chat se recuerdan mal en La Maraña |
| `shadow_frequency` | `1.0` | Qué tan seguido aparecen las sombras. `0` las apaga, `0.5` es la mitad |
| `shadow_max` | `3` | Máximo de sombras a la vez |
| `night_frequency` | `1.0` | Qué tan seguido una mala noche lleva a alguien a La Maraña. `0` lo apaga. Un valor más alto también acorta el tiempo de espera entre noches |
| `vanish_frequency` | `1.0` | Qué tan seguido los amigos desaparecen para alguien. `0` lo apaga |

El archivo se lee una sola vez, al iniciar el servidor. Edítalo y reinicia el servidor. En un jugador individual, vuelve a abrir el mundo. Los ajustes de eco del chat y de sombras se envían a cada jugador al entrar. La clave antigua `tangle_frequency` se pasa a `night_frequency` y `vanish_frequency`, y se elimina. `shadow_max` también se limita según el nivel de enfermedad. Los números negativos se vuelven 0, y los números no válidos regresan al valor por defecto con una advertencia en el registro. Si una enfermedad se desactiva, los jugadores conservan su elección y regresa cuando se vuelva a activar.

## Cliente

Debajo del botón Mindworks está "Efectos de pantalla" ("Apaga cualquier efecto que te resulte incómodo"). Cinco funcionan en el mundo normal.

| Efecto | Qué hace |
|---|---|
| Bordes borrosos | Los bordes de la pantalla se difuminan conforme empeora |
| Visión doble | En el punto más bajo, una segunda imagen lenta se desliza sobre la vista |
| Pulso | Con estrés, los bordes se oscurecen con tu latido, con una sacudida al asustarte |
| Caída fantasma | En un abismo, la vista cae por el borde |
| Tiempo perdido | El sol corre y todo alrededor se apura (es por tiempo, no tienes que quedarte quieto) |

![Bordes con retraso en La Maraña](img/tangle-echo.webp)
*Bordes con retraso en La Maraña.*

Siete son solo para [La Maraña](tangle/index.md).

| Efecto | Qué hace |
|---|---|
| Giro borroso | Girar la cabeza emborrona la vista |
| Bordes con retraso | Una segunda vista se queda atrás en los bordes |
| Momentos congelados | La vista se congela medio segundo de vez en cuando |
| Tiempo acelerado | Los días corren, van hacia atrás o saltan entre mediodía y medianoche |
| Destellos | Tocar un hilo da un destello brillante |
| Cielo que late | Las venas del cielo laten con tu corazón |
| Niebla que respira | La niebla se acerca y se aleja |

## Teclas

Todas están en Controles, en "Mindworks".

| Acción | Tecla |
|---|---|
| Cámara | ++v++ |
| "Cámara: fotos" | ++g++ |
| "Cámara: configuración de Mindworks" | ++o++ |
| "Cámara: liberar el cursor" | Mantén ++left-alt++ |

## Archivos del cliente

Tus elecciones están en `config/mindworks/`: `disclaimer.properties`, `effects.properties`, `tutorial-camera.done` y una carpeta `friends/` con las skins que toman prestadas las sombras. Borra `tutorial-camera.done` para volver a ver el consejo de la cámara. Borra `disclaimer.properties` para volver a ver el aviso. La pantalla de consentimiento no es un archivo, el servidor recuerda tu elección.

Las fotos, la memoria de objetos, los ecos y tu cama de casa se guardan por mundo en `mindworks/` dentro de la carpeta de tu juego, bajo `sp_` más el nombre del guardado, o `mp_` más la dirección del servidor. Borrar un archivo ahí reinicia esa memoria. `tangle_visits/` cuenta tus visitas a La Maraña. La memoria de objetos, los ecos y la casa solo se registran mientras tengas la enfermedad.

Las líneas de la barra de acción del mod se quedan en pantalla más tiempo que las de vainilla.

## Idiomas

Inglés, ruso y español (de España y de Latinoamérica) son oficiales. Hay borradores para alemán, francés, italiano, portugués (Brasil), neerlandés, polaco, ucraniano, turco, árabe, hindi, indonesio, vietnamita, japonés, coreano y chino. Si quieres ayudar a traducir, pregunta en [Discord](https://discord.gg/rtnxz2KpF6).

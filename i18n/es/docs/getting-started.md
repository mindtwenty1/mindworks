# Primeros pasos

## Lo que necesitas

Dos mods. Core es la base compartida, Dementia es la enfermedad en sí.

| Mod | Descarga |
|---|---|
| Mindworks Core | [CurseForge](https://www.curseforge.com/projects/1753301) |
| Mindworks: Dementia | [CurseForge](https://www.curseforge.com/projects/1753308) |

| Minecraft | Cargadores | Cargador mínimo |
|---|---|---|
| 1.21.1 | Fabric | 0.16.0, más Fabric API |
| 1.21.1 | NeoForge | 21.1.248 |
| 1.20.1 | Fabric | 0.16.0, más Fabric API |
| 1.20.1 | Forge | 47 |
| 1.20.1 | NeoForge | - |

Forge y NeoForge no necesitan nada más.

Desde 2026.11.0901, el cargador y la versión de Minecraft aparecen en el nombre del archivo jar, como `mindworks-dementia-fabric-1.21.1-<version>.jar`.

[Simple Voice Chat](https://modrinth.com/plugin/simple-voice-chat) (2.6.0 o más reciente) es opcional. Si está instalado, el mod también lo usa. Los amigos que no reconoces suenan mal, y en La Maraña frases viejas regresan detrás de ti.

## Un jugador o servidor

Funcionan los dos. En multijugador, el servidor y cada jugador necesitan los mods. Realms no soporta mods, así que no funciona ahí.

## Primer inicio

La primera vez que intentas entrar a un mundo con el mod, aparece una pantalla titulada "Antes de jugar Mindworks".

![La pantalla "Antes de jugar Mindworks". Lee hasta el final y "Entiendo" se desbloquea.](img/screen-disclaimer-es.webp)

*La pantalla "Antes de jugar Mindworks". Lee hasta el final y "Entiendo" se desbloquea.*

Aparece en estos casos:

| Cuándo | También con juego rápido |
|---|---|
| Antes de "Crear mundo nuevo" | - |
| Antes de abrir un mundo guardado | Sí |
| Antes de entrar a un servidor (lista o conexión directa) | Sí |

Tiene las secciones "Sobre Mindworks", "Si esto te resulta familiar" y una para la demencia, "¿Quién eres? - demencia". Baja hasta el final ("Lee hasta el final") y "Entiendo" se desbloquea después de una breve cuenta regresiva.

| Botón | Qué hace |
|---|---|
| Líneas de ayuda | Abre findahelpline.com |
| Volver (o ++escape++) | Te saca sin entrar |

Cada sección se guarda por separado, y los efectos siguen bloqueados hasta que aceptes. Si instalas otro módulo después, se agrega su sección y la pantalla vuelve a aparecer.

??? warning "Spoiler: la cuenta regresiva"
    "Entiendo" se desbloquea 5 segundos después de llegar al final del texto. Dice "Entiendo (5)" y va contando.

### Experiencias de Mindworks

Cuando el mundo aparece en pantalla, se abre sola una segunda pantalla: "Experiencias de Mindworks". Tiene una fila por cada enfermedad que ofrece el mundo, sin nada seleccionado de antemano. "Listo" permanece bloqueado hasta que respondas todas las filas.

![La pantalla "Experiencias de Mindworks". Elige vivirlo o apoyar a otros.](img/screen-consent-es.webp)

*La pantalla "Experiencias de Mindworks". Elige vivirlo o apoyar a otros.*

El texto dice que nada empieza a menos que lo elijas. Si la cierras sin pulsar "Listo", sigues como acompañante, y vuelve a preguntar la próxima vez que entres. Si el mundo no ofrece nada, o juegas en vainilla, nunca te preguntan.

Más adelante puedes abrirla otra vez con el botón **Mindworks** del menú de pausa, y muestra tu elección actual. Cada fila tiene dos opciones.

| Elección | Qué pasa |
|---|---|
| Vivir la experiencia | Obtienes la enfermedad. Empieza leve y crece despacio mientras juegas. |
| Acompañar a otros | Ves el mundo tal como es, y tu presencia ayuda a los amigos que eligieron vivirla. |

Puedes cambiarlo en cualquier momento desde el botón del menú de pausa, o con `/mindworks consent mindworks_dementia:dementia false`.

## Efectos de pantalla

Algunos efectos pueden resultar incómodos (desenfoque, visión doble, destellos, caídas). En la pantalla de Mindworks hay un menú **Efectos de pantalla** donde puedes apagar cualquiera de ellos. El juego funciona igual sin ellos.

### Cómo apagar uno

1. Presiona ++esc++. En el menú de pausa, haz clic en **Mindworks**, arriba a la izquierda.

![El menú de pausa. El botón Mindworks está arriba a la izquierda.](img/screen-pause-es.webp)

*El menú de pausa. El botón Mindworks está arriba a la izquierda.*

2. En "Experiencias de Mindworks", haz clic en **Efectos de pantalla...**, arriba a la derecha.

![La pantalla Experiencias de Mindworks. Efectos de pantalla... está arriba a la derecha.](img/screen-consent-es.webp)

*La pantalla Experiencias de Mindworks. Efectos de pantalla... está arriba a la derecha.*

3. Haz clic en un efecto hasta que diga **NO**. Luego haz clic en **Aceptar**.

![Efectos de pantalla. Aquí Visión doble está apagado.](img/screen-effects-es.webp)

*Efectos de pantalla. Aquí Visión doble está apagado.*

El cambio se guarda en tu computadora y sirve en todos los mundos.

## Compatibilidad { #compatibility }

| Mod | Funciona | Notas |
|---|---|---|
| Fabric API | Obligatorio en Fabric | Las versiones de Forge y NeoForge no necesitan nada extra |
| Simple Voice Chat | Opcional | Solo se usa si está instalado |
| Sodium, Embeddium | Sí | Pequeños parches ocultan bien las copias de casas en La Maraña, y solo se aplican si esos mods están |
| Iris y shaders | Sí | Los efectos pasan por la canalización normal del juego. Eso es todo lo que se ha probado |
| SkinsRestorer, skins en modo sin conexión | Sí | Las sombras copian la skin que muestra la lista de jugadores |

El contenido de otros mods encaja por sí solo. Pinturas, biomas y árboles de otros mods, maderas para las casas de sombras, discos de música y mascotas domesticables también cuentan.

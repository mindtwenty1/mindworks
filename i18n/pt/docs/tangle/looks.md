# Como é

!!! warning "Esta página é um spoiler"
    Ela lista o que o Emaranhado faz com sua tela e com seus ouvidos. Se você quer se surpreender, pule.

![As cópias distantes se desfazem em texturas faltando e cor chapada.](../img/tangle-missing-textures.webp)

*As cópias distantes se desfazem em texturas faltando e cor chapada.*

O Emaranhado piora quanto mais tempo você fica. Ele chega à força total depois de uns 15 minutos. O céu de carne e a névoa que respira estão lá desde o primeiro segundo e só ficam mais fortes.

![Uma rua cinza sob um céu de fios](../img/tangle-grey-street.webp)
*Plana e cinza, com fios no alto.*

## O que você vê

| Efeito | Como é |
|---|---|
| Céu de carne | Veias e carne em vez de céu |
| Névoa que respira | A névoa se fecha e recua. O céu continua limpo |
| Neurônios | No céu, morrendo um por um |
| Fios | Pendem entre as casas. Passe por um e você tem um clarão quente e desbotado de uma lembrança. Alguns estão partidos e pendem |
| Figuras de contorno | Pessoas que são só contornos pálidos, com o mundo aparecendo através. Sempre olham para você e somem quando você chega perto |
| Placas | Uma crosta cinza que cresce sobre as casas |
| Cinza | Por 8 a 20 segundos o mundo inteiro fica plano e cinza |
| Texturas ausentes | Blocos de casas distantes ficam magenta e preto, ou uma cor chapada. Chegue perto e voltam ao normal |
| Buracos | Manchas pretas nas paredes e pisos das casas |
| Casas esticadas | Portas duas vezes mais altas, janelas afundadas, escadas e cercas deslizadas para longe |
| Fotos | Suas próprias fotos penduradas nas paredes. Cada pessoa nelas não tem rosto |
| Cúpula de caveira | Uma cúpula se fechando sobre tudo |
| Momentos congelados | A visão congela por um momento num quadro granulado e desbotado |
| Bordas atrasadas | Uma segunda visão fica para trás nas bordas |
| Giro borrado | Virar a cabeça borra a visão |
| Apagões | A tela fica preta. Quando clareia, você está virado para outro lado |
| Bússola | Aponta sem parar para lugar nenhum, depois para outra coisa |
| Animais | Desbotados, sem cor |
| Inventário | Abra e sua figura sempre olha para longe do mouse |

Parte disso você pode suavizar no menu Efeitos de tela. Veja [Comandos e configuração](../config.md). Texturas ausentes não estão nesse menu.

![Um eco de você, borrado, sob casas de cabeça para baixo](../img/tangle-echo.webp)
*Um eco de você.*

??? warning "Spoiler: a ordem em que chegam"
    Cada efeito começa em um nível de visual. Ele sobe a cada minuto e conforme a doença piora.

    | Nível | O que começa |
    |---|---|
    | 0 | Céu de carne, névoa que respira |
    | 0,10 | Neurônios |
    | 0,15 | Fios |
    | 0,20 | Figuras de contorno |
    | 0,25 | Placas |
    | 0,30 | Cinza |
    | 0,35 | Texturas ausentes |
    | 0,40 | Buracos |
    | 0,45 | Casas esticadas |
    | 0,50 | Fotos |
    | 0,55 | Cúpula de caveira |
    | 0,65 | Momentos congelados |
    | 0,70 | Bordas atrasadas |

    Nível = 0,05 + 0,15 x doença + minutos / 15 x (0,4 + 0,5 x doença). A doença vai de 0 a 1.

??? warning "Spoiler: texturas ausentes"
    | Coisa | Valor |
    |---|---|
    | Quais blocos | Blocos sólidos de casas distantes, desenhados como cubos um pouco maiores por cima do bloco real |
    | Aparência | Magenta e preto, ou uma cor chapada de mapa com sombra. Metade e metade pela posição do bloco |
    | A até 20 blocos de uma casa | Nenhum |
    | 20 a 70 blocos | Sobe de 0 a 60% dos blocos. Fica em 60% além disso |
    | Mais de 160 blocos da sua casa de verdade | Pelo menos 15% continuam quebrados, mesmo de perto |
    | Chegando perto | 12 blocos são consertados a cada 10 ticks |
    | Alcance | 96 blocos |
    | Lucidez | Reduz tudo a zero |

    Só no cliente.

??? warning "Spoiler: os outros efeitos"
    | Efeito | Números |
    |---|---|
    | Fios | O clarão dura 8 ticks, no máximo uma vez a cada 10 segundos. Um terço está partido. Dois fios torcidos se ligam a até 56 blocos |
    | Figuras de contorno | A 28 a 56 blocos nas ruas. Uma a até 16 blocos some e reaparece em outro lugar |
    | Placas | Espalhadas por casas a até 40 blocos, 1 bloco a cada 2 segundos por casa. Começam em janelas, portas, camas e lâmpadas. Uma casa que você viu antes fica mais coberta. Só na sua tela |
    | Neurônios | Células nervosas ligadas por fios com faíscas. Morrem uma de cada vez, até 80% depois de 20 minutos, e ficam mortas |
    | Cinza | A cada 45 a 150 segundos, mantido por 8 a 20 segundos, some em 40 ticks |
    | Buracos | Até 3 por casa a até 48 blocos. Nada cai dentro |
    | Casas esticadas | Feito uma vez quando você chega a até 48 blocos pela primeira vez. Todas as portas duas vezes mais altas, 60% das janelas afundadas 2 blocos, 70% das escadas, lajes, cercas, mesas de trabalho, atris e vasos de flor deslizadas 2 a 3 blocos |
    | Fotos | Uma por casa, até 6 a até 40 blocos, 1,4 bloco de largura. Fotos que você segura na mão também não têm rosto |
    | Momentos congelados | A cada 40 a 120 segundos, por 10 ticks |
    | Bordas atrasadas | A segunda visão fica 1 segundo atrás |
    | Giro borrado | Chega a 320 graus por segundo, some devagar, e o foco volta quando você para |
    | Névoa que respira | Para dentro até 24 blocos e para fora até 64, a cada 12 segundos |
    | Apagões | A cada 60 a 180 segundos, nunca com uma tela aberta. Preto por 2 segundos. No meio, você é virado 90 a 270 graus, sua inclinação e slot da barra mudam e a hora do dia pula |
    | Multidão | A primeira visita num mundo tem 14 figuras de contorno. Cada visita seguinte tem 2 a menos, até 1. Dentro de uma visita, uma some a cada 3 minutos, até metade. As visitas são contadas em `mindworks/tangle_visits/` |

![Às vezes os blocos perdem as texturas e tudo fica cinza chapado.](../img/tangle-flat-grey.webp)

*Às vezes os blocos perdem as texturas e tudo fica cinza chapado.*

## O que você ouve

Músicas antigas do Minecraft voltam em pedaços. Uma surge quebrada, quase se acerta, depois se desfaz e some. Quanto mais tempo você está perdido, mais curtas e fracas elas ficam. De vez em quando alguns segundos assustadores de um disco soam na sua cabeça, como uma lembrança incompleta.

Entre elas você ouve um zumbido grave, batidas e rangidos das portas e baús das cópias, passos vindo por trás de você, um sussurro atrás da sua cabeça e um uivo distante. Os sons vêm do lado errado.

Perto da casa de verdade o zumbido se acalma. É mais uma forma de saber que você está perto.

??? warning "Spoiler: o ambiente"
    A cada 8 a 25 segundos algo acontece ao seu redor, muitas vezes logo depois que o zumbido cai por alguns segundos. Batidas e rangidos vêm de portas e baús a 8 a 24 blocos de distância. Fique perto de uma casa por tempo suficiente e os baús e portas dela começam a chacoalhar sozinhos, sem figura nenhuma. Qualquer som pode ser espelhado através de você na mesma distância, então passos à sua esquerda são ouvidos à direita. Quando o Esquecimento nota um amigo, uma onda sobe e corta para o silêncio.

## Chat de voz

Com o Simple Voice Chat, uma frase que alguém disse antes toca atrás de você a cada 40 a 90 segundos, transformada em sussurro. Vozes de desconhecidos saem esmagadas e de 4 a 10 blocos de distância de onde realmente estão.

Um amigo parado perto do Fogo da Lucidez ouve de vez em quando uma frase sair das chamas, repetida quatro vezes, desaparecendo a cada vez.

??? warning "Spoiler: os números"
    | Coisa | Valor |
    |---|---|
    | Duração da frase | 0,6 a 3 segundos, no máximo 8 guardadas por jogador |
    | Voz | Um sussurro na cor de voz de quem falou |
    | Invertida | 30% saem de trás para frente, ou palavra por palavra de trás para frente |
    | Posição | Logo atrás da sua cabeça |
    | Fogo | Fala com amigos a até 10 blocos a cada 12 a 25 segundos, com volume 1, 0,55, 0,3 e 0,15 |
    | Voz desconhecida | Esmagada para 24 níveis, descarta 16% dos quadros, pula para um novo lugar a 4 a 10 blocos a cada 3 segundos |

## A câmera

Ela mostra SEM SINAL, chia como uma TV sem sinal e não tira nada.

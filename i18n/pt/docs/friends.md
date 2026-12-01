# Jogando com amigos

O mod foi feito para amigos. Um de vocês pode viver a experiência enquanto os outros apoiam, ou vários podem vivê-la ao mesmo tempo.

![Duas figuras paradas na grama cinza](img/shadow-far.webp)
*Às vezes as pessoas ao seu redor parecem assim.*

## Apoiando

Se você escolher "Apoiar os outros", nada estranho acontece com você. Você vê o mundo como ele é. Sua presença ainda conta: quando você está perto de um amigo que vive a experiência, a doença cresce mais devagar para ele e recua um pouco.

![É mesmo essa pessoa?](img/friend-copy.webp)

*É mesmo essa pessoa?*

## Ajuda que funciona

| Faça | Por quê |
|---|---|
| Fique por perto, uns 16 blocos | É a maior ajuda que existe |
| Ilumine a casa deles, durma de noite, mantenha-os alimentados | Cuidado básico |
| Largue para eles algo que você renomeou na bigorna | Vira uma lembrança que acalma quando eles seguram, e eles nunca esquecem o nome dela |
| Ajude-os a domesticar um pet | Pets ajudam, e no Emaranhado um pet pode guiá-los para casa |

!!! warning
    Não vá embora de repente depois de passar um tempo juntos. Isso machuca eles por um tempo.

## Quando eles não reconhecem você

No pior ponto, você parece uma sombra para eles, com sete cópias de você formando um círculo. Eles precisam olhar direto para o seu rosto por alguns segundos para reconhecer você. Fique parado na frente deles e deixe que olhem.

Se eles ativarem o compartilhamento (`/mindworks share true`, ou o botão "Avisar os amigos" na tela do Mindworks), você recebe dicas.

| Quando | Mensagem |
|---|---|
| Barra de ação | "*nome* não reconhece você agora" |
| Barra de ação, depois | "*nome* reconhece você de novo" |
| Você olha para eles | "*nome* provavelmente não consegue reconhecer você" |

Você nunca fica distorcido como apoiador, e sempre conta como ajuda. Dois jogadores que aceitaram e ficam perto um do outro se ajudam também. No pior ponto, só contam os amigos que o outro jogador já reconheceu.

Modo criativo e espectador pausam a doença para quem estiver neles.

## A tela do Mindworks

O botão do menu de pausa abre "Experiências do Mindworks". Lá você escolhe "Viver" ou "Apoiar os outros", e o botão "Avisar os amigos" fica embaixo.

O botão vem desligado por padrão. Quando está ligado, outros jogadores podem ser avisados de como você está, como quando você não reconhece eles ou está perdido à noite. Quando está desligado, nada da sua experiência é mostrado a ninguém. Aperte "Pronto" para manter a escolha ou "Cancelar" para sair.

## Chat de voz

Com o Simple Voice Chat, um amigo que não reconhece você ouve você quebrado e vindo do lugar errado. Quando ele se lembra de você, você soa normal.

## Quando eles estão perdidos

Se eles dormirem e acordarem no Emaranhado, você pode entrar atrás deles. Veja [Amigos perdidos](tangle/multiplayer.md).

??? warning "Spoiler: quando você some para eles"
    Você vai sumir para eles por uma tarde inteira, e isso não acontece uma vez só. A primeira vez vem depois de uns 60 minutos de jogo, e a primeira visita ao Emaranhado conta também. Depois disso pode acontecer de novo após cerca de seis horas de jogo sem uma visita ao Emaranhado. Se eles saírem do Emaranhado sem achar o caminho de casa, a próxima vem mais cedo. O servidor pode mudar isso com `vanish_frequency`.

    Só começa à tarde (ticks 6000 a 8000, do meio-dia por volta das 14h), no overworld, quando outro jogador está a até 48 blocos e você está acordado. Depois que o intervalo acaba, ela espera por essa janela. Acontece com todos os outros jogadores do servidor, inclusive os que entrarem depois, e sobrevive a reconexões e reinícios.

    Só um jogador por vez perde os amigos, e o próximo começa 30 a 60 minutos depois do último. Se eles saírem do Emaranhado sem achar o caminho de casa, a próxima vem depois de 20 minutos de jogo, e cada nova falha reduz para três quartos, nunca abaixo de 10 minutos. Achar o caminho de casa zera isso.

    Começa com um choque: a doença deles sobe de uma vez o equivalente a 2 minutos, e continua subindo enquanto estiverem fora, se nenhum amigo estiver perto. Termina quando eles dormiram pelo menos 2,5 segundos, quando desligam a doença, ou sozinho depois de 25 minutos online. Você só volta quando eles não estão olhando para o seu lado (fora de 75 graus, atrás de uma parede ou a mais de 32 blocos), em no máximo 30 segundos. Se jogarem sozinhos, a mesma regra de horas os leva na primeira noite em que dormirem depois disso, mas só acima de 60%.

    Eles não veem, não ouvem nem leem seu chat, mas você consegue vê-los. Se eles compartilharam o estado, você é avisado: "*nome* não reconhece mais você. Para ele você não está aqui. Fique perto dele. Passa quando ele dormir." Quando acaba: "*nome* conhece você de novo."

    Enquanto você está fora por eles, os dois não podem se machucar, seus sons e partículas não chegam até eles, você some da lista de jogadores deles, e você não conta como companhia nem apoio. Seus blocos a até 64 blocos aparecem com atraso. Itens que você larga vêm de qualquer lugar depois de 3 a 7 segundos cada.

    Uma placa que você coloca fica invisível por 30 a 60 segundos, e uma sombra escreve as mesmas palavras em outra placa por perto. Palavras que você acrescenta a uma placa existente aparecem 30 a 60 segundos depois. Suas mensagens antigas no chat somem do chat deles como se nunca tivessem sido escritas, e voltam com você. Seu nome fica em branco onde eles o leriam, e uma mensagem que era só o seu nome sai como "...". Nenhuma música toca para eles até você voltar.

    As pessoas perto deles são avisadas no chat quando começa, e, se você compartilhar, "*nome* provavelmente não consegue reconhecer você" aparece na barra de ação quando elas olham para você a até 32 blocos.

    Fique perto deles. Seus blocos aparecem para eles com atraso, suas placas são reescritas por uma sombra. Naquela noite eles vão entrar no Emaranhado, então esteja pronto para segui-los.

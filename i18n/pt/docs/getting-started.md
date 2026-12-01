# Começando

## O que você precisa

Dois mods. O Core é a base compartilhada, e o Dementia é a própria doença.

| Mod | Download |
|---|---|
| Mindworks Core | [CurseForge](https://www.curseforge.com/projects/1753301) |
| Mindworks: Dementia | [CurseForge](https://www.curseforge.com/projects/1753308) |

| Minecraft | Loaders | Loader mínimo |
|---|---|---|
| 1.21.1 | Fabric | 0.16.0, mais a Fabric API |
| 1.21.1 | NeoForge | 21.1.248 |
| 1.20.1 | Fabric | 0.16.0, mais a Fabric API |
| 1.20.1 | Forge | 47 |
| 1.20.1 | NeoForge | - |

Forge e NeoForge não precisam de mais nada.

Desde a versão 2026.11.0901, o loader e a versão do Minecraft ficam no nome do arquivo jar, como `mindworks-dementia-fabric-1.21.1-<versão>.jar`.

[Simple Voice Chat](https://modrinth.com/plugin/simple-voice-chat) (2.6.0 ou mais recente) é opcional. Se estiver instalado, o mod também o usa. Amigos que você não reconhece soam errado, e no Emaranhado frases antigas voltam por trás de você.

## Um jogador ou servidor

Os dois funcionam. No multiplayer, o servidor e todos os jogadores precisam dos mods. O Realms não aceita mods, então não funciona lá.

## Primeiro lançamento

Na primeira vez que você tentar entrar num mundo com o mod, aparece uma tela com o título "Antes de jogar Mindworks".

![A tela "Antes de jogar Mindworks". Leia até o fim e "Entendi" é liberado.](img/screen-disclaimer-pt.webp)

*A tela "Antes de jogar Mindworks". Leia até o fim e "Entendi" é liberado.*

Ela aparece nestes lugares:

| Onde | Também no jogo rápido |
|---|---|
| Antes de "Criar Novo Mundo" | - |
| Antes de abrir um mundo salvo | Sim |
| Antes de entrar num servidor (lista ou conexão direta) | Sim |

Ela tem as seções "Sobre o Mindworks", "Se isso parece familiar" e uma para a demência, "Quem é você? - demência". Role até o fim ("Leia até o fim") e "Eu entendo" é liberado depois de uma contagem curta.

| Botão | O que faz |
|---|---|
| Buscar ajuda | Abre findahelpline.com |
| Voltar (ou ++escape++) | Tira você da tela sem entrar |

Cada seção é salva separadamente, e os efeitos ficam bloqueados até você aceitar. Se instalar outro módulo depois, a seção dele é adicionada e a tela volta.

??? warning "Spoiler: a contagem"
    "Eu entendo" é liberado 5 segundos depois que você chega ao fim do texto. Ele mostra "Eu entendo (5)" e vai contando.

### Experiências do Mindworks

Quando o mundo já estiver na tela, outra tela abre sozinha: "Experiências do Mindworks". Ela tem uma linha para cada doença que o mundo oferece, sem nada marcado. "Pronto" fica travado até você responder todas as linhas.

![A tela "Experiências do Mindworks". Escolha viver a experiência ou apoiar os outros.](img/screen-consent-pt.webp)

*A tela "Experiências do Mindworks". Escolha viver a experiência ou apoiar os outros.*

O texto diz que nada começa a menos que você escolha. Se fechar sem apertar "Pronto", você continua como apoiador, e ela pergunta de novo na próxima vez que entrar. Se o mundo não oferecer nada, ou se você jogar no vanilla, ela nunca aparece.

Depois, você pode abri-la de novo pelo botão **Mindworks** no menu de pausa, e ela mostra sua escolha atual. Cada linha tem duas opções.

| Escolha | O que acontece |
|---|---|
| Viver | Você fica com a doença. Ela começa leve e cresce devagar enquanto você joga. |
| Apoiar os outros | Você vê o mundo como ele é, e sua presença ajuda os amigos que escolheram viver a experiência. |

Você pode mudar isso a qualquer momento pelo botão do menu de pausa, ou com `/mindworks consent mindworks_dementia:dementia false`.

## Efeitos de tela

Alguns efeitos podem incomodar (borrão, visão dupla, clarões, queda). Na tela do Mindworks existe um menu **Efeitos de tela** onde você pode desligar qualquer um deles. O jogo funciona sem eles.

### Como desligar um

1. Aperte ++esc++. No menu de pausa, clique em **Mindworks**, no canto superior esquerdo.

![O menu de pausa. O botão Mindworks fica no canto superior esquerdo.](img/screen-pause-pt.webp)

*O menu de pausa. O botão Mindworks fica no canto superior esquerdo.*

2. Em "Experiências do Mindworks", clique em **Efeitos de tela...**, no canto superior direito.

![A tela Experiências do Mindworks. Efeitos de tela... fica no canto superior direito.](img/screen-consent-pt.webp)

*A tela Experiências do Mindworks. Efeitos de tela... fica no canto superior direito.*

3. Clique em um efeito até aparecer **Não**. Depois clique em **Concluído**.

![Efeitos de tela. Aqui Visão dupla está desligado.](img/screen-effects-pt.webp)

*Efeitos de tela. Aqui Visão dupla está desligado.*

A mudança fica salva no seu computador e vale para todos os mundos.

## Compatibilidade

| Mod | Funciona | Observações |
|---|---|---|
| Fabric API | Obrigatória no Fabric | As versões Forge e NeoForge não precisam de nada extra |
| Simple Voice Chat | Opcional | Só é usado se estiver instalado |
| Sodium, Embeddium | Sim | Pequenos ajustes escondem direito as cópias de casas no Emaranhado, e só são aplicados quando esses mods estão presentes |
| Iris e shaders | Sim | Os efeitos passam pelo pipeline normal do jogo. Isso é tudo o que foi testado |
| SkinsRestorer, skins em modo offline | Sim | As sombras copiam a skin que aparece na lista de jogadores |

Conteúdo de outros mods se encaixa sozinho. Pinturas, biomas e árvores de mods, tipos de madeira para casas de sombras, discos de música e pets domesticáveis de mods, tudo isso conta.

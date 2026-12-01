# Comandos e configuração

## Comandos para todos

| Comando | O que faz |
|---|---|
| `/mindworks consent mindworks_dementia:dementia true` | Aceita viver a experiência. Ninguém aceita por outra pessoa |
| `/mindworks consent mindworks_dementia:dementia false` | Recusa. Apaga tudo |
| `/mindworks share true` | Amigos recebem pequenas dicas sobre seu estado (desligado por padrão) |
| `/mindworks status` | Mostra no que você aceitou |

Para operadores (nível de permissão 2 ou mais, ou jogador único com trapaças ativas), ele também mostra `severity`, `peak` e `floor` de cada doença, além de `distress`, `calm` e as âncoras do pet.

As respostas dizem coisas como "Você escolheu viver *nome*. Pode parar a qualquer momento.", "Você deixou de viver *nome*.", "Agora seus amigos podem saber como você está." e "Nada da sua experiência será mostrado a outros jogadores." Apoiadores veem "Você é um apoiador: vê o mundo como ele é, e sua presença ajuda os outros." Um nome errado dá "Experiência desconhecida", e uma doença que o servidor desligou dá "*nome* não está disponível neste servidor."

O botão "Mindworks" no menu de pausa faz o mesmo com botões.

## Configuração do servidor

O arquivo é `config/mindworks/server.properties`. Ele é criado na primeira vez que o servidor inicia, e as chaves que faltam são adicionadas.

| Chave | Padrão | Significado |
|---|---|---|
| `illnesses` | `*` | Quais doenças os jogadores podem escolher. `*` são todas, vazio significa que todos só podem apoiar |
| `chat_echoes` | `true` | Linhas do chat ficam mal lembradas no Emaranhado |
| `shadow_frequency` | `1.0` | Com que frequência as sombras aparecem. `0` desliga, `0.5` é a metade |
| `shadow_max` | `3` | Máximo de sombras ao mesmo tempo |
| `night_frequency` | `1.0` | Com que frequência uma noite ruim leva alguém ao Emaranhado. `0` desliga. Valor maior também encurta o intervalo entre as noites |
| `vanish_frequency` | `1.0` | Com que frequência amigos somem para alguém. `0` desliga |

O arquivo é lido uma vez quando o servidor inicia. Edite e reinicie o servidor. No single player, reabra o mundo. As configurações de eco e sombra do chat são enviadas a cada jogador quando ele entra. A chave antiga `tangle_frequency` é movida para `night_frequency` e `vanish_frequency` e removida. `shadow_max` também é limitado pelo nível da doença. Números negativos viram 0 e valores inválidos voltam ao padrão, com um aviso no log. Se uma doença for desligada, os jogadores mantêm a escolha e ela volta quando for ligada de novo.

## Cliente

Abaixo do botão Mindworks há "Efeitos de tela" ("Desative qualquer efeito que te incomode"). Cinco funcionam no overworld.

| Efeito | O que faz |
|---|---|
| Bordas borradas | As bordas da tela ficam borradas conforme piora |
| Visão dupla | No pior ponto, uma segunda imagem lenta desliza sobre a visão |
| Pulsação | Sob estresse, as bordas escurecem com o seu batimento, com um tranco num susto |
| Queda fantasma | Num buraco, a visão cai pela borda |
| Tempo perdido | O sol corre e tudo ao redor se apressa (é cronometrado, você não precisa ficar parado) |

![Bordas atrasadas no Emaranhado](img/tangle-echo.webp)
*Bordas atrasadas no Emaranhado.*

Sete são só para [o Emaranhado](tangle/index.md).

| Efeito | O que faz |
|---|---|
| Giro borrado | Virar a cabeça borra a visão |
| Bordas atrasadas | Uma segunda visão fica para trás nas bordas |
| Momentos congelados | A visão congela por meio segundo de vez em quando |
| Tempo acelerado | Os dias correm, voltam ou pulam entre meio-dia e meia-noite |
| Clarões | Tocar num fio dá um clarão forte |
| Céu que pulsa | As veias no céu pulsam com o seu coração |
| Névoa que respira | A névoa se fecha e recua |

## Teclas

Todas estão em Controles, na seção "Mindworks".

| Ação | Tecla |
|---|---|
| Câmera | ++v++ |
| "Câmera: fotos" | ++g++ |
| "Câmera: configurações do Mindworks" | ++o++ |
| "Câmera: liberar o cursor" | Segure ++left-alt++ |

## Arquivos do cliente

Suas escolhas ficam em `config/mindworks/`: `disclaimer.properties`, `effects.properties`, `tutorial-camera.done` e uma pasta `friends/` com as skins que as sombras pegam emprestadas. Apague `tutorial-camera.done` para ver a dica da câmera de novo. Apague `disclaimer.properties` para ver o aviso de novo. A tela de consentimento não é um arquivo, o servidor guarda sua escolha.

Fotos, memória de itens, ecos e sua cama de casa ficam por mundo em `mindworks/` na pasta do jogo, sob `sp_` mais o nome do save, ou `mp_` mais o endereço do servidor. Apagar um arquivo ali zera essa memória. `tangle_visits/` conta suas visitas ao Emaranhado. Memória de itens, ecos e casa só registram enquanto você tem a doença.

As mensagens da barra de ação do mod ficam na tela mais tempo do que as do vanilla.

## Idiomas

Inglês, russo e espanhol (Espanha e América Latina) são oficiais. Há rascunhos para alemão, francês, italiano, português (Brasil), holandês, polonês, ucraniano, turco, árabe, hindi, indonésio, vietnamita, japonês, coreano e chinês. Se quiser ajudar a traduzir, pergunte no [Discord](https://discord.gg/rtnxz2KpF6).

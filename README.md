# Projeto Figueira

MOBA em terceira pessoa, de 2 contra 2 ou 3 contra 3, numa floresta medieval: dois reinos, torres,
castelos, tropas e magias que se combinam. É um protótipo em desenvolvimento, gratuito, e vai ter bugs.

## Baixar

**Versão 0.1.0-0ebfe01**, de 22/12/2026

| Sistema | Arquivo | Tamanho |
|---|---|---|
| Windows 10 e 11 (64 bits) | [Baixar para Windows](https://github.com/JoaoManieri/projeto-figueira-downloads/releases/download/0.1.0-0ebfe01/figueira-0.1.0-0ebfe01-windows.zip) | 286 MB |
| Linux (64 bits) | [Baixar para Linux](https://github.com/JoaoManieri/projeto-figueira-downloads/releases/download/0.1.0-0ebfe01/figueira-0.1.0-0ebfe01-linux.tar.gz) | 277 MB |

As versões anteriores mais recentes ficam em [Releases](https://github.com/JoaoManieri/projeto-figueira-downloads/releases). Para jogar juntos, todos
precisam estar na mesma versão: o jogo baixa a nova sozinho quando você abre o menu.

## Como abrir

- **Windows:** extraia o zip inteiro numa pasta e abra `figueira.exe`. Como o jogo não é assinado, o
  Windows pode mostrar "O Windows protegeu o computador": clique em **Mais informações** e depois em
  **Executar assim mesmo**. Se o menu não abrir, instale o
  [WebView2 Runtime](https://developer.microsoft.com/microsoft-edge/webview2/) da Microsoft.
- **Linux:** extraia e rode `./figueira.sh`. Precisa do WebKitGTK 4.1 (no Ubuntu e no Debian,
  `sudo apt install libwebkit2gtk-4.1-0`).

As teclas e o passo a passo para jogar com amigos estão no `LEIA-ME.txt`, dentro do pacote.

## Novidades

### 22/12/2026

- **Conta:** agora o jogo pede uma conta, com nome, data de nascimento, e-mail, nick e senha. Os outros jogadores só veem o seu nick, e dá para trocá-lo depois. Marque "Lembrar neste computador" para entrar direto.
- **Histórico:** cada partida que termina fica guardada, com vitória, ouro, abates, dano e o melhor jogador. Partidas contra bots contam à parte.
- **Menu novo:** mais escuro, com fotos novas que trocam sozinhas, e ajustado ao tamanho da janela.
- **Interface nova na partida:** a barra do herói, o placar do topo, o minimapa, a loja, o inventário, o cofre, o placar e o fim de partida foram redesenhados, com ícones novos para as magias e os cajados. No inventário, o seu herói aparece em 3D com o que está vestindo.
- **Tamanho da HUD:** escolha entre Pequena, Normal, Grande e Muito grande, ou ajuste fino. Na partida, vá em Esc, Configurações, Interface e veja a tela mudar enquanto escolhe.
- **Mapa novo:** o minimapa e o mapa grande (tecla M) agora são a arena pintada vista de cima, com ícones novos, o retrato de cada herói e os nomes dos lugares. A árvore que cai ou queima some do mapa.
- **Cofre:** o dragão saiu das compras.
- **Configurações no menu:** áudio, vídeo, controles e interface, sem precisar entrar numa partida.
- **Começo da partida online:** agora ela só começa quando o mapa carregou para todos, dos dois lados. A tela de carregamento mostra quem falta, e uma contagem de 3, 2, 1 larga todo mundo junto, com o relógio e as ondas no zero.
- **Sala:** a partida precisa de alguém (ou um bot) em cada reino, e a sala diz o que falta para começar. Se alguém sai ou trava no carregamento, os outros não ficam mais presos esperando.
- **Desempenho:** o jogo ficou mais leve, principalmente nas batalhas com muitas tropas. No Muito baixo a placa de vídeo trabalha cerca de um quarto a menos.
- **Sem travadas na luta:** a primeira magia de cada elemento, a chegada dos chefes e a primeira tropa de cada tipo não congelam mais o jogo.
- **Segurar o FPS:** se a partida ficar abaixo de 60 FPS por alguns segundos, o jogo alivia o visual sozinho e devolve quando sobrar folga. Dá para desligar nas configurações de vídeo.
- **Carregamento:** a tela "Carregando…" não fica mais parada para sempre em alguns computadores, entrar na partida ficou mais rápido e o download diminuiu.
- **Linux:** agora o jogo abre pelo `figueira.sh`, que evita engasgos quando um aparelho USB reconecta.
- **Loja e inventário:** abrem e respondem mais rápido.
- **Atualização automática:** a partir desta versão, o jogo baixa a próxima sozinho. O andamento aparece no botão "Buscar jogo"; no fim, é só clicar em "Reiniciar".
- **Música de chefe:** quando a luta com um chefe começa, entra uma música de guerra, com uma transição suave. Com o chefe vencido, ela vai sumindo e volta o tema do jogo.
- **Tema do jogo:** uma música nova, triste e épica, acompanha a partida fora das lutas.
- **Sons:** 43 sons novos e mais realistas: espadas, escudos, arcos, passos, tropas, fogo, pedra, raio, torres, golem, dragão, forja, caverna e túneis.

### 21/12/2026 (noite)

- **Cristal do reino:** o objetivo agora é o cristal, na praça do castelo. Derrube as duas torres, abra a muralha ou o portão e quebre o cristal inimigo para vencer.
- **Castelo:** a loja e a forja ficam lado a lado na praça, e o portão se abre para a passagem das tropas.
- **Dia e noite:** a partida alterna cinco minutos de dia e cinco de noite, com janelas e lanternas acesas. A caverna da Pedra acompanha.
- **Qualidade automática:** na primeira abertura o jogo mede o seu computador e escolhe a qualidade gráfica. Dá para refazer nas configurações de vídeo.
- **Desempenho:** os modelos ocupam bem menos memória de vídeo, o que ajuda placas de 2 GB.
- **Câmera do aliado:** enquanto você espera para renascer, a câmera segue um aliado vivo. Clique ou aperte Espaço para trocar.
- **Cajado de Pedra:** segure o Shift para carregar o impulso e ir mais longe (recarga de 2 s). A Barreira de pedra agora barra todos: heróis, tropas e chefes.
- **Cajado de Raio:** o ataque básico não atravessa mais paredes ao saltar de um inimigo para outro.

[Ver todas as novidades](NOVIDADES.md)

## Conferir o download

SHA-256 dos arquivos desta versão:

```
ef52cc542eb0e1bc39a70bec171b3fce06d8f77d0509945ea159fe1149cdd75e  figueira-0.1.0-0ebfe01-windows.zip
2cd88c309555c6eed5bc05fb8fb9b3262ced5f7b0e3f6403353ab0b2802d2a74  figueira-0.1.0-0ebfe01-linux.tar.gz
```

## Achou um bug?

[Abra uma issue](https://github.com/JoaoManieri/projeto-figueira-downloads/issues) contando o que aconteceu e a versão, que aparece no canto do menu.
Não anexe a pasta de registros do jogo: ela tem apelidos, o código da sala e dados do computador.

Os registros ficam só no seu computador. Ao abrir o menu, o jogo consulta esta página para saber se há
versão nova. Ao jogar online, o apelido, o herói e os dados da partida
passam pelo servidor do jogo, que também vê o seu endereço IP.

## Créditos

Gratuito para baixar e jogar. Feito com o [Godot Engine](https://godotengine.org) e com música, sons,
ícones e modelos de vários autores: veja [CREDITOS.md](CREDITOS.md) e [LICENCAS.txt](LICENCAS.txt). Os
materiais de terceiros seguem essas licenças; o restante é do Projeto Figueira.

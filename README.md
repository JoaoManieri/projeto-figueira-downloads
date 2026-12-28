# Projeto Figueira

MOBA em terceira pessoa, de 2 contra 2 ou 3 contra 3, numa floresta medieval: dois reinos, torres,
castelos, tropas e magias que se combinam. É um protótipo em desenvolvimento, gratuito, e vai ter bugs.

## Trailer

https://github.com/user-attachments/assets/08c60a8b-5c10-4ee3-8f91-9bce9dae0333

O vídeo começa sem som: ligue no alto-falante do player.

## Baixar

**Versão 0.1.0-1a8c0c6**, de 24/12/2026

| Sistema | Arquivo | Tamanho |
|---|---|---|
| Windows 10 e 11 (64 bits) | [Baixar para Windows](https://github.com/JoaoManieri/projeto-figueira-downloads/releases/download/0.1.0-1a8c0c6/figueira-0.1.0-1a8c0c6-windows.zip) | 503 MB |
| Linux (64 bits) | [Baixar para Linux](https://github.com/JoaoManieri/projeto-figueira-downloads/releases/download/0.1.0-1a8c0c6/figueira-0.1.0-1a8c0c6-linux.tar.gz) | 493 MB |

As versões anteriores mais recentes ficam em [Releases](https://github.com/JoaoManieri/projeto-figueira-downloads/releases). Para jogar juntos, todos
precisam estar na mesma versão: o jogo baixa a nova sozinho quando você abre o menu.

## O jogo em dois minutos

Trailer narrado, com as classes, os elementos, os chefes e o cerco ao castelo:

https://github.com/user-attachments/assets/2498fc76-2612-410f-a3b1-4fc1a7d0870f

<sub>Músicas: Kingsfall e Mjolnir, de Alexander Nakarada ([creatorchords.com](https://creatorchords.com)), licença
[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/), em trechos editados para o trailer. A voz da narração é sintética.</sub>

## Como abrir

- **Windows:** extraia o zip inteiro numa pasta e abra `figueira.exe`. Como o jogo não é assinado, o
  Windows pode mostrar "O Windows protegeu o computador": clique em **Mais informações** e depois em
  **Executar assim mesmo**. Se o menu não abrir, instale o
  [WebView2 Runtime](https://developer.microsoft.com/microsoft-edge/webview2/) da Microsoft.
- **Linux:** extraia e rode `./figueira.sh`. Precisa do WebKitGTK 4.1 (no Ubuntu e no Debian,
  `sudo apt install libwebkit2gtk-4.1-0`).

As teclas e o passo a passo para jogar com amigos estão no `LEIA-ME.txt`, dentro do pacote.

## Novidades

### 24/12/2026

- **Cavaleiro, a segunda classe:** agora dá para jogar de armadura, com espada e escudo. Ele chega perto, segura a linha de frente e abre caminho para o Mago. Escolha a classe no Perfil ou na sua linha do lobby, antes de marcar Pronto. Os quatro heróis jogam com as duas classes.
- **Espada e escudo:** o botão esquerdo golpeia, e o terceiro golpe da sequência é o mais forte. Segure o direito para erguer o escudo: ele corta boa parte do dano que vem da frente e para os tiros antes de chegarem a quem está atrás. O que cai do céu ou brota do chão, ele não segura.
- **Fôlego:** cada golpe no escudo gasta a barra que fica embaixo da vida. Se ela acaba, o escudo cai por alguns segundos. Com o escudo erguido, o botão esquerdo dá um empurrão.
- **Um poder na tecla 1:** o Cavaleiro usa um elemento só, comprado na loja, e o poder sai na hora. A Pedra puxa os inimigos para perto. O Gelo ergue uma passarela para correr por cima da briga. O Raio salta até um inimigo ou um aliado. O Fogo guarda no escudo o dano que segurou e devolve numa explosão.
- **Marca elemental:** o poder do Cavaleiro deixa o símbolo do elemento em cima do inimigo. Quando um aliado acerta esse inimigo com outro elemento, a marca estoura e o acerto causa 40 de dano a mais. Mago e Cavaleiro rendem mais juntos.
- **Kits dos chefes:** na forja do castelo, o item de um chefe vira um cajado para o Mago ou uma espada e um escudo novos para o Cavaleiro. São quatro kits, cada um com golpe, passiva e visual próprios.
- **Ultimates do Cavaleiro (tecla R):** a Arena de Pedra fecha você e os inimigos perto entre paredes. O Inverno Absoluto congela quem está em volta. O Caminho de Lava queima os inimigos numa faixa reta à sua frente. A Queda do Trovão sobe ao céu e cai em um herói que o seu reino esteja vendo no mapa. O amuleto do elemento deixa cada uma maior.
- **Tela do Cavaleiro:** ele tem quadros próprios para o poder, a ultimate e a passiva, e a ajuda do começo da partida mostra as teclas dele.
- **Assistência vale ouro:** quem ajuda a derrubar um herói inimigo ganha 40 de ouro, nas duas classes.
- **Menos tempo preso:** quem acabou de se soltar e é preso de novo fica só metade do tempo. Vale para as duas classes.
- **Bots das duas classes:** o bot entra com a classe que falta no reino, então sempre que dá há um Mago e um Cavaleiro de cada lado.
- **Pulo nas cercas:** parado colado numa cerca ou mureta, o herói agora pula assim que você anda para a frente, nas duas classes.
- **Cavaleiro e as cercas:** o salto do Raio e a passarela do Gelo passam por cima dela sem parar no meio, e o empurrão de escudo não acerta mais quem está longe, do outro lado.

### 23/12/2026 (noite)

- **Ouro da vila:** a renda da vila agora cai direto no cofre do reino dono, a cada segundo. O carregador com o saco de ouro saiu do jogo.
- **Cercas da vila:** não dá mais para passar por dentro delas. Andando ou correndo contra a cerca, o herói pula; tiros e magias passam entre as ripas. Aldeões e tropas dão a volta pela porteira.

[Ver todas as novidades](NOVIDADES.md)

## Conferir o download

SHA-256 dos arquivos desta versão:

```
e207ef88fa0b16eb3346777a140d761b4253b6212638fea0a0839d2f2abe24f6  figueira-0.1.0-1a8c0c6-windows.zip
8f1bda2a61bc5c865830cbb42a7fc43e6397a8abb2b9b1752e82f3ca0b69edcc  figueira-0.1.0-1a8c0c6-linux.tar.gz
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

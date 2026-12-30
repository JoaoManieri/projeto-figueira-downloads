# Projeto Figueira

MOBA em terceira pessoa, de 2 contra 2 ou 3 contra 3, numa floresta medieval: dois reinos, torres,
castelos, tropas e magias que se combinam. É um protótipo em desenvolvimento, gratuito, e vai ter bugs.

## Trailer

https://github.com/user-attachments/assets/08c60a8b-5c10-4ee3-8f91-9bce9dae0333

O vídeo começa sem som: ligue no alto-falante do player.

## Baixar

**Versão 0.1.0-9f81f10**, de 30/12/2026

| Sistema | Arquivo | Tamanho |
|---|---|---|
| Windows 10 e 11 (64 bits) | [Baixar para Windows](https://github.com/JoaoManieri/projeto-figueira-downloads/releases/download/0.1.0-9f81f10/figueira-0.1.0-9f81f10-windows.zip) | 508 MB |
| Linux (64 bits) | [Baixar para Linux](https://github.com/JoaoManieri/projeto-figueira-downloads/releases/download/0.1.0-9f81f10/figueira-0.1.0-9f81f10-linux.tar.gz) | 498 MB |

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

### 30/12/2026

- **Bots com três dificuldades:** Fácil, Normal e Difícil. No lobby, quem hospeda escolhe na linha de cada bot; na partida contra bots, você escolhe a dos adversários e a dos aliados. Nenhum deles ganha vida, dano ou ouro a mais: o que muda é a mão e a cabeça.
- **Bots que jogam o jogo todo:** eles chamam o escudeiro e o mandam de volta, decidem quando vale enfrentar um chefe, emboscam o outro time na volta dele e combinam magias entre si e com você, de Mago ou de Cavaleiro.
- **Chefe com um bot aliado:** se você vai a um chefe, ele vai junto ou diz por que não vai. O item do chefe é seu, a não ser que você não o queira.
- **Torres mais fortes:** entrar embaixo da torre inimiga agora custa caro. Contra heróis ela causa 50 de dano a cada meio segundo; as tropas também apanham mais. Espere a sua onda chegar.
- **Pausa na partida contra bots:** pausar não aumenta mais o tempo para renascer.
- **Efeitos do Ultra:** a qualidade Ultra ganhou nuvens que mudam de cor com a hora, raios de sol entre as árvores, luz no ar em volta das lanternas à noite, reflexo de verdade nos lagos, neve com ondas e grão, pegadas, poeira nos pés, relevo no chão, desfoque ao virar a câmera depressa e cores de cinema. Cada um liga e desliga em Configurações, aba Vídeo, em "Efeitos do Ultra".
- **Alto também melhora:** a neve detalhada, o brilho do gelo e da pedra e a poeira nos pés já vêm ligados no Alto. Do Médio para baixo nada muda.
- **Jogo mais leve:** mais quadros por segundo na batalha, principalmente nos computadores mais fracos, com o mesmo visual.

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

[Ver todas as novidades](NOVIDADES.md)

## Conferir o download

SHA-256 dos arquivos desta versão:

```
fb936b221e2b83b264bad3441ec93ef8b3d41f6423352a45555fb0b5d2e50d7c  figueira-0.1.0-9f81f10-windows.zip
22111b6fe8bed431d9eb088187378f96238661648753c8971ce63d62abe6c1fd  figueira-0.1.0-9f81f10-linux.tar.gz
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

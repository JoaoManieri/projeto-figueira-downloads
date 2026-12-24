# Projeto Figueira

MOBA em terceira pessoa, de 2 contra 2 ou 3 contra 3, numa floresta medieval: dois reinos, torres,
castelos, tropas e magias que se combinam. É um protótipo em desenvolvimento, gratuito, e vai ter bugs.

## Baixar

**Versão 0.1.0-2dd2dd9**, de 24/12/2026

| Sistema | Arquivo | Tamanho |
|---|---|---|
| Windows 10 e 11 (64 bits) | [Baixar para Windows](https://github.com/JoaoManieri/projeto-figueira-downloads/releases/download/0.1.0-2dd2dd9/figueira-0.1.0-2dd2dd9-windows.zip) | 463 MB |
| Linux (64 bits) | [Baixar para Linux](https://github.com/JoaoManieri/projeto-figueira-downloads/releases/download/0.1.0-2dd2dd9/figueira-0.1.0-2dd2dd9-linux.tar.gz) | 454 MB |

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

### 23/12/2026 (noite)

- **Ouro da vila:** a renda da vila agora cai direto no cofre do reino dono, a cada segundo. O carregador com o saco de ouro saiu do jogo.
- **Cercas da vila:** não dá mais para passar por dentro delas. Andando ou correndo contra a cerca, o herói pula; tiros e magias passam entre as ripas. Aldeões e tropas dão a volta pela porteira.

### 23/12/2026

- **Castelo novo:** o castelo de cada reino foi refeito em pedra escura, com torres de telhado pontudo, um rio em curva em volta e a ponte como entrada. O pátio ganhou praça, jardim com a figueira dourada, loja e ferraria novas, e o salão tem trono, cofre e teto alto.
- **Portão do castelo:** a muralha do castelo não quebra mais. Para chegar ao cristal é preciso derrubar o portão, e ele cai de verdade. A muralha externa do reino continua quebrando como antes.
- **Quartel fora do castelo:** as tropas agora saem do quartel, ao lado da estrada, e chegam um pouco mais cedo à luta.
- **Torres de defesa novas,** no mesmo estilo do castelo, que desabam em poeira quando caem.
- **Acampamentos goblins:** um de cada lado do mapa, no meio da mata. Três goblins e um chefe dão ouro a quem os derruba, e um bônus para os heróis que limpam o acampamento.
- **Montanha do Gelo refeita:** penhasco, gruta e um pátio na frente do palácio, com um guardião novo no salão antes da Rainha do Gelo e uma luta nova contra ela.
- **Dar item a um aliado:** o item não some mais quando um dos dois é quem hospeda a sala.
- **Barras de vida:** a de um portão ou de uma torre feridos continua na tela quando você chega bem perto.
- **Mapa:** o minimapa e o mapa grande foram pintados de novo com tudo isso.

[Ver todas as novidades](NOVIDADES.md)

## Conferir o download

SHA-256 dos arquivos desta versão:

```
a37272d23c6f00d9c3c96275ace27747ecd7982476179bc64b288174b8e314c3  figueira-0.1.0-2dd2dd9-windows.zip
73ef18e8ea0cdfa220554b490cae32d0c22e632003f32a250256debcb1c52708  figueira-0.1.0-2dd2dd9-linux.tar.gz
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

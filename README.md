# Projeto Figueira

MOBA em terceira pessoa, de 2 contra 2 ou 3 contra 3, numa floresta medieval: dois reinos, torres,
castelos, tropas e magias que se combinam. É um protótipo em desenvolvimento, gratuito, e vai ter bugs.

## Trailer

https://github.com/user-attachments/assets/08c60a8b-5c10-4ee3-8f91-9bce9dae0333

O vídeo começa sem som: ligue no alto-falante do player.

## Baixar

**Versão 0.1.0-fd88502**, de 01/01/2027

| Sistema | Arquivo | Tamanho |
|---|---|---|
| Windows 10 e 11 (64 bits) | [Baixar para Windows](https://github.com/JoaoManieri/projeto-figueira-downloads/releases/download/0.1.0-fd88502/figueira-0.1.0-fd88502-windows.zip) | 564 MB |
| Linux (64 bits) | [Baixar para Linux](https://github.com/JoaoManieri/projeto-figueira-downloads/releases/download/0.1.0-fd88502/figueira-0.1.0-fd88502-linux.tar.gz) | 554 MB |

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

### 01/01/2027 (noite)

**Tutoriais**

- **As armas dos chefes agora estão no tutorial da sua classe:** depois do Golem, uma parte nova ensina as armas de Fogo, Raio e Gelo, com o golpe e a ultimate de cada uma. Antes era um tutorial separado. Quem já tinha terminado o da classe continua com tudo aberto.
- **Instruções mais claras:** o texto acompanha o que o seu aliado está fazendo, o inimigo derrotado se levanta no lugar da luta em vez de voltar ao castelo, e a seta não fica mais escondida atrás do quadro.

### 01/01/2027 (tarde)

**Peregrino**

- **Ergue as tropas caídas:** de noite, as tropas do seu reino que morrem na estrada podem deixar uma marca no chão. Abra a área de cura em cima dela por 1 segundo, e a tropa volta como zumbi, lutando por você até amanhecer. São até 4 de cada vez por reino, e os bots também sabem fazer isso.
- **Uma cena nova no tutorial**, com narração, ensina a erguer as tropas.

**Armas dos chefes**

- **Ultimates do Assassino e do Peregrino:** cada arma de chefe dessas duas classes dá uma ultimate própria na tecla R, mais forte com o amuleto do mesmo elemento. O tutorial Armas dos chefes ensina todas.
- **Roupa do elemento:** com a arma de um chefe, a roupa do Assassino e a do Peregrino viram rocha, gelo, brasa ou tempestade. O Assassino ganha braçadeiras de lâminas; o Peregrino, um halo.
- **Itens nas ultimates:** nas quatro classes, os itens que você compra deixam a ultimate mais forte, e o amuleto do elemento soma mais 20%.

**Cavaleiro**

- **Corrida:** a espada vai baixa, com a ponta para a frente, e não parece mais arrastada.

**Som**

- **Músicas próprias:** dois temas feitos para o jogo tocam no menu principal e, na partida, à noite, fora das lutas.
- **Tutoriais com narração:** uma voz acompanha você nos tutoriais das quatro classes e nos de A guerra, Economia, Chefes e Armas dos chefes. A legenda continua na tela. O volume fica em Configurações, em "Narração", e dá para ficar só com o texto.

[Ver todas as novidades](NOVIDADES.md)

## Conferir o download

SHA-256 dos arquivos desta versão:

```
61ab1a2fb3f49cc24842322ac177fec874503bddb28067e7b579c8c5b6b54b17  figueira-0.1.0-fd88502-windows.zip
83374e55292ed94d8e5a5c8c7247f3ea23acad9b16593d00972ce199e655df5a  figueira-0.1.0-fd88502-linux.tar.gz
```

## Achou um bug?

[Abra uma issue](https://github.com/JoaoManieri/projeto-figueira-downloads/issues) contando o que aconteceu e a versão, que aparece no canto do menu.
Não anexe a pasta de registros do jogo: ela tem apelidos, o código da sala e dados do computador.

Os registros ficam só no seu computador. Ao abrir o menu, o jogo consulta esta página para saber se há
versão nova. Ao jogar online, o apelido, o herói e os dados da partida
passam pelo servidor do jogo, que também vê o seu endereço IP. Numa sala com código, quem hospeda e cada
amigo se ligam direto quando dá, e um fica sabendo o endereço IP do outro; para isso o jogo consulta um servidor
da Cloudflare ou do Google. Dá para desligar em **Configurações → Interface → Rede**.
A sua conta guarda os dados do cadastro e o histórico das suas partidas, com a data, os números e quem jogou
cada uma. **Os amigos que você aceitou veem os seus números e esse histórico.** Uma partida aparece
também para quem jogou nela e para os amigos dessas pessoas. Do cadastro, os outros só veem o apelido. A lista de amigos guarda na sua conta quem é seu
amigo, os pedidos de amizade e quem você bloqueou. Com a conta aberta, o jogo avisa o servidor, sozinho e de
tempos em tempos, se você está no menu, numa sala ou em partida (no treino e contra bots também). Só os amigos
que você aceitou veem isso, e só o de agora: o servidor não grava, e ninguém vê quando você abriu o jogo pela última
vez, só a data das partidas do histórico.

## Créditos

Gratuito para baixar e jogar. Feito com o [Godot Engine](https://godotengine.org) e com música, sons,
ícones e modelos de vários autores: veja [CREDITOS.md](CREDITOS.md) e [LICENCAS.txt](LICENCAS.txt). Os
materiais de terceiros seguem essas licenças; o restante é do Projeto Figueira.

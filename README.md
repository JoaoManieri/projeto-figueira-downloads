# Projeto Figueira

MOBA em terceira pessoa, de 2 contra 2 ou 3 contra 3, numa floresta medieval: dois reinos, torres,
castelos, tropas e magias que se combinam. É um protótipo em desenvolvimento, gratuito, e vai ter bugs.

## Trailer

https://github.com/user-attachments/assets/08c60a8b-5c10-4ee3-8f91-9bce9dae0333

O vídeo começa sem som: ligue no alto-falante do player.

## Baixar

**Versão 0.1.0-4be6b0d**, de 01/01/2027

| Sistema | Arquivo | Tamanho |
|---|---|---|
| Windows 10 e 11 (64 bits) | [Baixar para Windows](https://github.com/JoaoManieri/projeto-figueira-downloads/releases/download/0.1.0-4be6b0d/figueira-0.1.0-4be6b0d-windows.zip) | 538 MB |
| Linux (64 bits) | [Baixar para Linux](https://github.com/JoaoManieri/projeto-figueira-downloads/releases/download/0.1.0-4be6b0d/figueira-0.1.0-4be6b0d-linux.tar.gz) | 528 MB |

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

### 01/01/2027

**Aprenda a jogar**

- **Tutoriais das quatro classes:** Mago, Cavaleiro, Peregrino e Assassino, cada um com quatro partes, do primeiro golpe à luta contra outros jogadores. Ele continua de onde você parou.
- **A guerra:** como se vence uma partida, da primeira onda ao cristal: torres, muralha, catapulta e a noite.
- **Economia:** de onde vem o ouro e onde gastar: árvore de itens, cofre do reino, escudeiro, reforços, vilarejos e goblins.
- **Chefes:** os golpes do Golem, do Elemental do Trovão, da Rainha do Gelo e do Dragão, e o caminho do item até a forja.
- **Armas dos chefes:** as quatro armas da sua classe, usadas na prática.

Estes quatro servem para qualquer classe, em qualquer ordem. Por enquanto, todos os tutoriais são só com texto, sem narração.

**Menu novo**

- **Jogar:** com amigos de um lado, contra bots do outro.
- **Tutoriais:** todos num lugar só, com o que você já fez e onde parou.
- **Wiki:** todos os itens, com preço e efeito, e as quatro classes com as habilidades.
- **Testes:** o campo de treino, as arenas e as bancadas de teste.
- **De volta ao lugar:** ao sair de um tutorial, de um mapa ou de uma partida contra bots, o menu abre na página de onde você saiu.
- **O Perfil mudou de lugar:** ele abre pelo seu nome, no canto de cima.

**Com os amigos**

- **Amigos online no lobby:** ao lado do código da sala aparece quem está no jogo agora. Um clique em "Convidar", e o amigo que aceita cai direto na sala, sem código.

**No mapa**

- **Guardião de Pedra mais difícil:** o minotauro da caverna anda mais rápido, emenda golpes em ordem sorteada e corre pela linha no chão atrás de quem foge para trás: saia para o lado. Com metade da vida, ele ruge e acende. Continua deixando o Cinturão de pedra.

### 31/12/2026

**Classes novas**

- **Peregrino, a classe de apoio:** um monge com um livro. O botão esquerdo lança uma folha de luz, e segurar o direito abre uma área que cura quem está perto de você. Cada anel vira uma página do livro, nas teclas 1, 2 e 3, e as páginas gastam mana.
- **Assassino, a classe das duas foices:** à noite ele fica invisível sozinho, e o primeiro golpe de surpresa dói mais. Torres, lanternas e o Peregrino inimigo o revelam. Segure e solte o botão direito para avançar cortando. Cada foice leva um elemento, nas teclas 1 e 2.

**Itens e ferreiro**

- **Árvore de itens:** compre peças baratas e junte-as em itens melhores, até os mais fortes, que mudam o seu jeito de jogar. Alguns têm uma habilidade para usar. São seis espaços, nas teclas 4 a 9.
- **Largar e pegar itens:** com o inventário aberto, arraste um item para fora da mochila. Qualquer herói, até inimigo, pega com E. Ele some em 60 segundos.
- **A forja arma o reino inteiro:** quando alguém forja o item de um chefe, cada jogador do reino pega a sua arma no ferreiro, e trocar é de graça.

**Com os amigos**

- **Lista de amigos:** adicione pelo apelido, veja quem está no menu, numa sala ou em partida, e convide para a sua sala com um clique.
- **Perfil dos amigos:** clique num amigo para ver partidas, vitórias, K/D/A, MVPs, tempo de jogo e o histórico dele. Só os amigos que você aceitou veem o seu.
- **Criar sala:** este botão toma o lugar de "Buscar jogo". A partida online roda no computador de um de vocês, e os outros entram pelo convite ou pelo código. Quem cria a sala manda nela e pode completar as vagas com bots.
- **Menos atraso:** quando dá, o jogo liga os jogadores direto ao computador de quem hospeda, e os outros heróis se movem com menos trancos. Dá para desligar a ligação direta em Configurações, aba Interface, em "Rede".
- **Colegas no minimapa:** os retratos do seu time aparecem em cima do minimapa, e ficam cinza com a contagem até renascer.

**No mapa**

- **Guardião de Pedra:** um mini chefe novo dorme no salão da caverna e deixa o Cinturão de pedra.
- **Guardião de Gelo mais difícil:** ele anda mais rápido, emenda golpes em ordem sorteada, solta uma onda de gelo em quem só rola para longe e, com metade da vida, ruge e acende as runas.
- **Torres que avisam:** um círculo no chão mostra o alcance da torre inimiga e fica vermelho quando ela mira em você. A bola de fogo agora segue o alvo, e a vida só cai quando ela chega.
- **Tropas que revidam:** a tropa que apanha de perto de um herói vira para ele e chama até duas colegas. Afaste-se da estrada, e ela volta ao caminho dela.
- **Cair de alto machuca:** pular do pátio da montanha do Gelo custa uns 20% da vida. A queda nunca mata, e descer voando ou com uma habilidade continua de graça.
- **A fonte do castelo cura:** chegue perto da fonte na muralha do seu castelo, fora de combate, para recuperar a vida aos poucos, de graça.
- **Objetivo na tela:** o topo mostra o que falta derrubar até o cristal, e um aro dourado no mapa marca o que vale a pena agora.

**Heróis e partida**

- **Estamina no rolamento:** a barra cheia dá três rolamentos seguidos e volta aos poucos. Correndo, ela não enche.
- **Queda do Trovão:** a ultimate do Cavaleiro de Raio agora deixa escolher, lá do céu, em quem cair.
- **Roupa do Mago acesa:** com a arma de um chefe, os frisos da roupa brilham na cor do elemento.
- **Poção de vida aos poucos:** ela continua devolvendo 200 de vida, mas agora em 5 segundos. Beba um pouco antes de precisar.
- **Coração de pedra sem peso:** quem carrega o item do golem anda, corre e rola normalmente.
- **Renascer demora mais no fim da partida:** até os 10 minutos nada muda; depois o tempo cresce, até 45 segundos.

**Tutorial e menu**

- **Tutorial:** aprenda jogando, no botão "Tutorial" do Início. O do Mago tem quatro capítulos e continua de onde você parou. As outras classes têm um treino curto e uma partida guiada.
- **Escolha os bots:** clique no retrato de um bot no lobby para trocar o herói dele. Na partida contra bots, "Escolher os bots" define o herói e a classe de cada um.
- **Esc no Início:** pergunta se você quer fechar o jogo.

As duas classes novas, os itens e vários números ainda estão em teste. Conte o que achou forte ou fraco demais.

[Ver todas as novidades](NOVIDADES.md)

## Conferir o download

SHA-256 dos arquivos desta versão:

```
050ebad9c76708e3d71ae1725e474a8b15da94d65703225e35b58b8276cb387f  figueira-0.1.0-4be6b0d-windows.zip
a592a24b1a7b9793dbd22f700efbed2e202ff4b805a986d60ff10046f2bd0599  figueira-0.1.0-4be6b0d-linux.tar.gz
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

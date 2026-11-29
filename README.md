# Simulador de Técnico de Voleibol
Trabalho avaliativo apresentado para o curso de Programação Orientada a 
Objetos da Universidade Federal de Pelotas.
## Introdução
O projeto é um simulador de partidas de vôlei para terminal, programado em
Python. Os players atuam como técinos, um para cada time. As jogadas dos
jogadores tem resultado aleatório, mas influenciado pelos atributos do jogador.
Você monta times (ou usa os de exemplo), faz substituições e pede tempo, suas
decisões influenciam no jogo, mas não o resolvem sozinhas.
## Simplificações em relação ao vôlei real
Algumas simplificações foram realizadas:
- Os times só funcionam na formação tática 5×1 de vôlei, que é quase
  hegemônica nos jogos profissionais, então não é possível criar times que
  funcionem em 4×2 ou 6×0.
- Não há faltas de rede, de rodízio, toque na bola, nem por mais de três toques
  por time.
- Cada time só pontua quando o outro comete um erro.
## Preenchimento dos times
Ao criar um time, cada técnico irá preencher uma série de informações:
1. Nomes de seus times.
2. Seus próprios nomes.
3. Carácterística dos jogadores, que são:
   - Nome.
   - Número da camisa.
   - Função na 5×1 (levantador, oposto, ponteiro, central ou líbero).
   - Atributo de ataque, de 0 a 100.
   - Atributo de passe, de 0 a 100.
   - Atributo de levantamento, de 0 a 100.
   - Atributo de saque, de 0 a 100.
   - Atributo de bloqueio, de 0 a 100.

Algumas regras devem ser seguidas durante o preenchimento:
1. Os titulares seguem o padrão 5x1: 1 levantador, 1 oposto, 2 ponteiros, 2
   centrais e 1 líbero. O simulador recusa uma posição que já está completa
   entre os titulares, e depois organiza os jogadores na ordem correta da
   quadra sozinho. Os reservas podem ser de qualquer posição, mas só entram no
   lugar de alguém da mesma posição.
2. A soma de todos atributos de um jogador são pode ultrapassar 300.
3. Um time tem de 7 a 12 jogadores, sem números de camisa repetidos.

Após a criação dos times a partida começa.
### Funções dos jogadores
| Posição        | Papel no jogo                                              |
| -------------- | ---------------------------------------------------------- |
| Levantador     | levanta a bola para os atacantes                           |
| Oposto         | atacante (ataca pela saída de rede)                        |
| Ponteiro       | passa, defende e ataca (pela entrada na rede ou do fundo)  |
| Central        | bloqueia e ataca pelo meio                                 |
| Líbero         | especialista em passe e defesa, não ataca                  |

O sétimo jogador é o líbero, que entra no lugar do central sempre que ele vai
para a linha de fundo e sai quando o central voltaria para a rede. Quando o
líbero está em quadra, o sétimo passa a ser o central que ele substituiu.
## Na partida
### Regras
- A partida é melhor de 5 sets: vence quem ganhar 3 sets.
- Cada set vai até 25 pontos, com diferença mínima de 2.
- Se a partida chegar a 2 sets para cada lado, o set decisivo (tie-break) vai
  até 15 pontos.
- Quando o time que recebeu o saque ganha o ponto, ele conquista o saque e
  rotaciona. Quando o time que sacou ganha, ele continua sacando.
- No início de cada set, o primeiro saque alterna entre os times.
### Técnicos
Os dois técnicos jogam no mesmo teclado, cada um com o seu grupo de teclas:
| Ação                   | Time 1 | Time 2 |
| ---------------------- | :----: | :----: |
| Pedir tempo            |   `1`  |   `4`  |
| Pedir substituição     |   `2`  |   `5`  |
| Ver informações do time|   `3`  |   `6`  |
- Quando apertar: a qualquer momento durante a partida. Os pedidos são
  atendidos antes do próximo saque.
- Windows: a tecla é lida na hora. Linux/macOS: é preciso apertar `Enter`
  depois da tecla (por exemplo, `1` e `Enter`).
- Tempo: descansa os jogadores em quadra. Se os dois técnicos pedirem tempo
  no mesmo ponto, só um é atendido.
- Substituição: o jogo mostra a tabela do time e pergunta o número da camisa
  de quem sai e de quem entra. Os dois precisam ter a mesma função. Digite um
  número negativo ou aperte `Enter` sem digitar nada para cancelar.
- Informações: mostra a tabela do time (jogadores em quadra, sétimo e reservas,
  com o cansaço de cada um).
### Fluxo de jogadas
As jogadas seguem um fluxo específico:
1. Saque.
2. Recepção.
3. Levantamento.
4. Ataque.
5. Defesa.
6. Repete a partir do levantamento.

O fluxo é fixo.
### Cansaço
O cansaço é como um outro atributo dos jogadores, então está limitado no
intervalo [0, 1]. O cansaço atua nos jogadores da seguinte forma:
- Jogadores em quadra cansam um pouco a cada lance.
- Sacar, atacar e bloquear (os "pulos") cansam mais.
- O sétimo e os reservas descansam enquanto estão fora.
- Um tempo reduz bastante o cansaço de todos os jogadores em quadra.
- Substituir um jogador exausto por um reserva descansado é a principal
  ferramenta do técnico.
## Funcionamento do simulador
### Qualidade de uma jogada
Toda jogada (saque, recepção, levantamento, ataque, bloqueio e defesa) gera uma
qualidade entre 0 e 100, sorteada de uma distribuição beta. Um erro acontece
quando a qualidade fica abaixo de 30.
### Distribuição Beta
A média da distribuição de probabilidade beta é:

$$
\mu=\frac{\alpha}{\alpha+\beta}
$$

E o desvio padrão pode ser escrito como:

$$
\sigma=\sqrt{\frac{\mu(1-\mu)}{\alpha+\beta+1}}
$$

Perceba que quanto maior a soma $\alpha+\beta$ menor é o desvio padrão,
utilizando um valor fixo para essa soma podemos manter $\sigma$ em um valor
seguro. O valor escolhido foi $\alpha+\beta=20$. Para manter esse valor
definimos que $\alpha$ não pode exceder $20$ e $\beta=20-\alpha$.

Dessa forma:

$$
\mu=\frac{\alpha}{20}
$$ 

E $\alpha$ passa a atuar de maneira diretamente proporcional na média, sem
alterar o desvio padrão. Isso é importante pois conseguimos dividir a atuação
de $\alpha$ e $\beta$, passando a ser:

$$
\alpha:\text{habilidade do jogador (define a média)}
$$
$$
\beta:\text{modificador de cansaço (diminui a média)}
$$

Para fazer isso basta somar um fator de cansaço em $\beta$:

$$
\beta=(20-\alpha)+\frac{2}{3}\cdot\text{cansaço}
$$

Isso faz com que $\alpha+\beta>20$ diminuindo o desvio padrão, mas essa
diferença é pouco relevante.

A distribuição beta fica indefinida nas extremidades quando $\alpha<1$ ou
$\beta<1$, então por segurança definimos 1,2 como valor mínimo para essas
variáveis.
### Habilidade de cada jogador
A habilidade do jogador ao executar uma ação é uma combinação do atributo do
jogador com a qualidade da jogada anterior:
| Jogada       | Habilidade                                                     |
| ------------ | -------------------------------------------------------------- |
| Saque        | $\text{saque}$                                                 |
| Recepção     | $(3\cdot\text{passe}+2\cdot(100-\text{saque adversário}))\ /\ 5$|
| Levantamento | $(3\cdot\text{levantamento}+2\cdot\text{passe aliado})\ /\ 5$  |
| Ataque       | $(3\cdot\text{ataque}+2\cdot\text{levantamento aliado})\ /\ 5$ |
| Bloqueio     | $(2\cdot\text{bloqueio}+5\cdot(100-\text{ataque adversário}))\ /\ 7$|
| Defesa       | $(3\cdot\text{passe}+\text{bloqueio aliado}+4\cdot(100-\text{ataque adversário}))\ /\ 8$|

### Quem executa cada jogada
O jogador de cada ação é sorteado com pesos que dependem da posição (um peso
maior significa mais chance de ser escolhido). Quem acabou de passar não
levanta, assim como quem levantou não ataca.
| Ação         | Levantador | Oposto | Ponteiro | Central | Líbero |
| ------------ | :--------: | :----: | :------: | :-----: | :----: |
| Recepção     |    0,5     |  1,5   |    45    |    3    |   50   |
| Levantamento |     70     |   1    |     6    |    8    |   15   |
| Ataque       |      5     |   40   |    35    |   20    |    0   |
| Defesa       |     14     |   16   |    25    |    5    |   40   |
 
Na defesa, quem bloqueou naquele lance não defende.
## Diagrama de classes UML
```mermaid
 classDiagram
direction TB
    class Posicao {
        <<enumeration>>
        LEVANTADOR = 1
        OPOSTO = 2
        PONTEIRO = 3
        CENTRAL = 4
        LIBERO = 5
    }

    class AreaAtaque {
        <<enumeration>>
        ENTRADA = 1
        MEIO = 2
        SAIDA = 3
        FUNDO = 4
    }

    class Jogador {
        -float _FATOR_CANSACO
        +int MAXIMO_ATRIBUTOS
        -int _SOMA_ALPHA_BETA
        +int TAMANHO_ATRIBUTOS
        +str nome
        +int camisa
        +Posicao posicao
        +float ataque
        +float passe
        +float levantamento
        +float saque
        +float bloqueio
        +float cansaco
        +__init__(nome: str, camisa: int, posicao: Posicao, ataque: float, passe: float, levantamento: float, saque: float, bloqueio: float): void
        -_medir_qualidade(alpha: float): float
        +sacar(): float
        +receber(saque_oponente: float): float
        +levantar(passe_aliado: float): float
        +atacar(levantamento_aliado: float): float
        +bloquear(ataque_oponente: float): float
        +defender(ataque_oponente: float, bloqueio_aliado: float): float
        +cansar(valor: int): void
        +descansar(valor: int): void
    }

    class Tecnico {
        +int TEMPOS
        +int SUBSTITUICOES
        +__init__(nome: str): void
        +str nome
        +int tempos_restantes
        +int substituicoes_restantes
        +bool quer_substituir
        +bool quer_tempo
        +pedir_substituicao(): void
        +pedir_tempo(): void
    }

    class Time {
        +int MAXIMO_JOGADORES
        +int MINIMO_JOGADORES
        +__init__(nome: str, jogadores: list~Jogador~, tecnico: Tecnico): void
        +str nome
        +list~Jogador~ jogadores
        +list~Jogador~ em_quadra
        +Jogador setimo
        +list~Jogador~ reservas
        +Tecnico tecnico
        +list~Posicao~ posicionamento_base
        +rodar(): void
        +entra_libero(): void
        +entra_central(): void
        +substituir(jogador_entrando: Jogador, jogador_saindo: Jogador): void
        +escolher_sacador(): Jogador
        +escolher_receptor(): Jogador
        +escolher_levantador(passador: Jogador): Jogador
        +escolher_atacante(levantador: Jogador): tuple~Jogador, AreaAtaque~
        +escolher_bloqueadores(area_ataque: AreaAtaque): list~Jogador~
        +escolher_defensor(bloqueadores: list~Jogador~): Jogador
    }

    class Placar {
        +int PONTOS_SET
        +int PONTOS_TIE_BREAK
        +int SETS_PARA_VENCER
        +int VANTAGEM_PARA_VENCER
        +list~Time~ times
        +dict~Time, int~ pontos
        +dict~Time, int~ sets
        +__init__(times: list~Time~): void
        +aumentar_pontos(time: Time): void
        +aumentar_sets(time: Time): void
        +zerar_pontos(): void
        +set_em_andamento(): bool
        +partida_em_andamento(): bool
    }

    class Interface{
        +int LARGURA_INTERFACE
        -float _PAUSA
        -float _PAUSA_PONTO
        -dict~str, list~ _frases
        -list~str~ _bloqueios
        -list~int~ _limites
        -str _formato_time
        -str _formato_placar
        -str _formato_comandos
        +__init__(): void
        -_nivel_qualidade(qualidade: float): int
        +narrar(acao: str, jogador: Jogador, qualidade: float, errou: bool): void
        +narrar_bloqueio(bloqueadores: list~Jogador~, qualidade: float): void
        +mostrar_placar(placar: Placar, time_sacador: Time): void
        +mostrar_ponto(time: Time): void
        +mostrar_fim_set(placar: Placar, vencedor: Time): void
        +mostrar_fim_partida(placar: Placar): void
        -_linha_tabela(jogador: Jogador): str
        +mostrar_time(time: Time): void
        +mostrar_tempo(time: Time): void
        +mostrar_substituicao(time: Time, entrando: Jogador, saindo: Jogador): void
        -_perguntar_numero(pergunta: str, jogadores: list~Jogador~): Optional~Jogador~
        +perguntar_substituicao(time: Time): tuple~Optional~Jogador~, Optional~Jogador~~
        +mostrar_comandos(tecnico: Tecnico, placar: Placar): void
        +ler_teclas(): list~str~
    }

    class Partida {
        -int _CANSACO_PULO
        -int _CONSTANTE_CANSACO
        -int _CONSTANTE_DESCANSO
        -int _DESCANSO_TEMPO
        -int _LIMIAR_ERRO
        +Placar placar
        +Interface interface
        +list~Time~ times
        +__init__(placar: Placar, interface: Interface): void
        +Time time_sacador
        +Time primeiro_sacador
        +Time time_atacante
        +Time time_defensor
        -dict~str, list~ _comandos
        -_tempo(): void
        -_conferir_teclas(): void
        -_atender_pedidos(): void
        -_atualizar_cansaco(): void
        -_errou_jogada(acao: str, jogador: Jogador, qualidade: float): bool
        -_jogar_moeda(): int
        -_organizar_time_atacante(): void
        -_aconteceu_ponto(time_pontuou: Time): void
        -_disputar_rally(qualidade_saque: float): void
        -_disputar_ponto(): void
        +disputar_partida(): void
    }

    Partida "1" --> "1" Placar : atualiza
    Partida "1" --> "1" Interface : exibe pela
    Partida "1" --> "2" Time : times
    Placar "1" --> "2" Time : times
    Time "1" o-- "7..12" Jogador : jogadores
    Time "1" --> "1" Tecnico : tecnico
    Jogador "1" --> "1" Posicao : posicao
    Time ..> Posicao
    Time ..> AreaAtaque
    Interface ..> Jogador
    Interface ..> Time
    Interface ..> Placar
    Interface ..> Tecnico
    Interface ..> Posicao

    class Posicao:::roxoClaro
    class AreaAtaque:::cinzaClaro
    class Jogador:::amareloClaro
    class Tecnico:::vermelhoClaro
    class Time:::azulClaro
    class Placar:::verdeClaro
    class Partida:::rosaClaro
    class Interface:::laranjaClaro

    classDef rosaClaro fill:#fce7f3,stroke:#f472b6,stroke-width:2px,color:#831843
    classDef azulClaro fill:#e0f2fe,stroke:#38bdf8,stroke-width:2px,color:#0c4a6e
    classDef verdeClaro fill:#dcfce7,stroke:#4ade80,stroke-width:2px,color:#14532d
    classDef amareloClaro fill:#fef9c3,stroke:#facc15,stroke-width:2px,color:#713f12
    classDef roxoClaro fill:#f3e8ff,stroke:#c084fc,stroke-width:2px,color:#1e1b4b
    classDef cinzaClaro fill:#f3f4f6,stroke:#9ca3af,stroke-width:2px,color:#1f2937
    classDef vermelhoClaro fill:#fee2e2,stroke:#f87171,stroke-width:2px,color:#7f1d1d
    classDef laranjaClaro fill:#ffedd5,stroke:#fb923c,stroke-width:2px,color:#7c2d12
```
## Como rodar
1. Baixe a Python 3.10 ou superior.
2. Baixe o projeto, clonando o repositório ou extraindo.
3. A pasta `modules` precisa estar ao lado do `main.py`.
```text
simulador_tecnico/
├── main.py
└── modules/
    ├── __init__.py
    ├── interface.py
    └── simulador.py
```
3. Execute `main.py` a partir de `simulador_tecnico`.
```bash
cd simulador_tecnico
python main.py
```
## Colaboradores
- [Martin](https://github.com/MartinSjr01)
- [Thomas](https://github.com/avilathomas)
- [Isabelle](https://github.com/bellemichielin)
- [Murilo](https://github.com/muriloeichholz)

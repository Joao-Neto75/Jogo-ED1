# CandyMatch

Jogo de combinar três ou mais gemas iguais (estilo *match-3*), feito em Java com [libGDX](https://libgdx.com/).
Trabalho da unidade 3 da disciplina **Estruturas de Dados 1**.

As estruturas de dados avaliadas (lista encadeada, pilha, fila, busca e ordenação) foram implementadas do zero,
sem usar as versões prontas do Java.

## Requisitos

- **JDK 17 ou mais recente**: só isso. o Gradle **não** precisa estar instalado, pois o projeto traz o
  wrapper (`gradlew`), que baixa a versão certa sozinho na primeira execução.
- Windows ou Linux.

Para conferir o Java instalado:

```bash
java -version
```

Se não tiver o JDK 17:

| Sistema | Como instalar |
| --- | --- |
| Windows | Baixe o instalador do [Eclipse Temurin 17](https://adoptium.net/temurin/releases/?version=17) e marque a opção de configurar o `JAVA_HOME` |
| Ubuntu / Debian | `sudo apt install openjdk-17-jdk` |
| Arch / CachyOS | `sudo pacman -S jdk17-openjdk` |

## Como rodar

Na pasta do projeto:

| | Linux | Windows (PowerShell ou CMD) |
| --- | --- | --- |
| Jogar | `./gradlew desktop:run` | `.\gradlew.bat desktop:run` |
| Rodar os testes | `./gradlew test` | `.\gradlew.bat test` |
| Jogar no terminal (sem gráficos) | `./gradlew :core:runConsole --console=plain` | `.\gradlew.bat :core:runConsole --console=plain` |

A primeira execução demora alguns minutos, porque baixa as dependências. As seguintes são rápidas.

### Gerar um executável (`.jar`)

Para levar o jogo para outro computador, gere um único arquivo com tudo dentro:

```bash
./gradlew desktop:dist          # Windows: .\gradlew.bat desktop:dist
```

O arquivo fica em `desktop/build/libs/CandyMatch.jar`. Em qualquer máquina com Java 17:

```bash
java -jar CandyMatch.jar
```

O ranking e a partida salva são gravados na pasta de onde o jogo foi aberto.

### Pelo IntelliJ IDEA

1. **File → Open** e escolha a pasta do projeto. Quando perguntar, abra como projeto **Gradle**.
2. No painel **Gradle** (lateral direita), rode **desktop → Tasks → application → run**, ou abra
   `desktop/.../IniciarJogo.java` e clique na seta verde ao lado do `main`.

### Ranking de exemplo

O `ranking.txt` não vai para o repositório, porque o jogo o reescreve a cada partida. Para começar com 5 nomes no
ranking (útil para demonstrar a busca), copie o exemplo antes de abrir o jogo:

| Abrindo por | Linux | Windows (PowerShell) |
| --- | --- | --- |
| Seta verde do IntelliJ ou `java -jar` na raiz | `cp ranking-exemplo.txt ranking.txt` | `Copy-Item ranking-exemplo.txt ranking.txt` |
| `gradlew desktop:run` | `cp ranking-exemplo.txt assets/ranking.txt` | `Copy-Item ranking-exemplo.txt assets\ranking.txt` |

## Como jogar

- Troque duas gemas vizinhas para formar uma linha ou coluna com 3 ou mais iguais.
- Gemas novas caem do topo e podem formar combinações sozinhas (cascata), que valem pontos multiplicados.
- Atinja a meta de pontos do nível antes de acabarem as jogadas.

| Ação | Mouse | Teclado |
| --- | --- | --- |
| Trocar gemas | Clicar em uma e depois na vizinha, ou arrastar | — |
| Desfazer jogada | Botão **Desfazer** | `U` ou `Z` |
| Dica | Botão **Dica** | `H` ou `D` |
| Ligar/desligar o som | — | `M` |
| Voltar ao menu (salva a partida) | Botão **Menu** | `Esc` |

A partida em andamento é salva ao voltar ao menu ou ao fechar a janela; use **Continuar** no menu para retomá-la.

## Estruturas de dados

| Requisito | Onde está | Uso no jogo |
| --- | --- | --- |
| Vetor / Matriz | `modelo/Tabuleiro` | Tabuleiro 8×8 (`Gema[][]`) |
| Generic | `estruturas/`, `algoritmos/` | Todas as estruturas e algoritmos usam tipo genérico `<T>` |
| Lista encadeada | `estruturas/ListaEncadeada` | Combinações de cada rodada e ranking carregado do arquivo |
| Pilha | `estruturas/Pilha` | Botão Desfazer |
| Fila | `estruturas/Fila` | Animações da cascata na ordem certa |
| Busca | `algoritmos/Buscador` | Binária: buscar jogador no ranking. Sequencial: dica |
| Ordenação | `algoritmos/Ordenador` | MergeSort do ranking (por pontos e por nome) |
| Arquivos | `arquivos/` | Níveis, ranking e partida salva em `.txt` |

Os caminhos partem de `core/src/main/java/br/ed1/candymatch/`.

## Estrutura do projeto

```text
core/                 o jogo (independente de plataforma)
  estruturas/         ListaEncadeada, Pilha, Fila
  algoritmos/         Ordenador (MergeSort) e Buscador
  modelo/             gema, tabuleiro, nível, jogada...
  logica/             regras: Partida, combinações, gravidade, dica, ranking
  arquivos/           leitura e gravação dos .txt
  visual/ e telas/    desenho, animações, sons e telas
desktop/              abre a janela no PC (classe IniciarJogo)
assets/               níveis, fonte e sons
```

Para criar um nível novo, adicione `assets/niveis/nivel7.txt` no mesmo formato dos outros. Ele aparece no menu sem
precisar mudar o código.

## Créditos

- Fonte [Noto Sans](https://fonts.google.com/noto/specimen/Noto+Sans), licença SIL Open Font License (`assets/fontes`).
- Efeitos sonoros gerados pelo script `scripts/gerar_sons.py`.

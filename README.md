# Tradutor de Statechart para SMV/NuSMV

Tradutor, escrito em Python, que converte modelos de **statechart** descritos em um formato textual para módulos da linguagem **SMV**, aceita pelo verificador de modelos **NuSMV**. Com ele, é possível verificar propriedades (CTL) de um sistema reativo sem escrever o código SMV à mão.

Projeto desenvolvido como Trabalho de Conclusão de Curso em Ciência da Computação no IFMG, Campus Formiga.

- **Autor:** Lucas Antônio Nogueira Silva
- **Orientador:** Mário Luiz Rodrigues Oliveira

## Como funciona

O tradutor segue a estrutura de um compilador *source-to-source*:

```
arquivo .txt  →  Léxico  →  Sintático  →  Árvore (AST)  →  Tradutor (Visitor)  →  arquivo .smv
 (statechart)    (tokens)   (descida        (14 tipos        (um bloco de           (módulo
                             recursiva)      de nó)           tradução por nó)       NuSMV)
```

- **Front-end:** analisador léxico, analisador sintático de descida recursiva (uma função por regra da gramática) e árvore sintática abstrata.
- **Back-end:** o tradutor percorre a árvore com o padrão **Visitor** e gera o módulo NuSMV. Cada nível da hierarquia do statechart vira uma variável de estado no NuSMV.
- **Verificação semântica:** antes de gerar o arquivo, o tradutor confere se o modelo é coerente e, se houver erro, mostra uma mensagem e não gera a saída.

## Estrutura do repositório

| Arquivo / pasta | Descrição |
|---|---|
| `lexico.py` | Analisador léxico (autômato que gera os tokens) |
| `token.py` | Tipos de token |
| `sintatico.py` | Analisador sintático de descida recursiva |
| `no.py` | Nós da árvore sintática abstrata |
| `tradutor.py` | Tradutor para NuSMV (padrão Visitor) e verificação semântica |
| `main.py` | Programa principal |
| `exemple/` | Exemplos de statechart (entrada, arquivos `.txt`) |
| `saida/` | Módulos NuSMV gerados (saída, arquivos `.smv`) |

## Requisitos

- Python 3
- [NuSMV](https://nusmv.fbk.eu/) (apenas para verificar os modelos gerados)

## Como usar

### 1. Traduzir um statechart

Coloque o arquivo do modelo na pasta `exemple/` e execute, na pasta do projeto:

```bash
python main.py nome_do_exemplo
```

O nome pode ser dado com ou sem a extensão `.txt`. Se for omitido, o programa pergunta. Por exemplo:

```bash
python main.py Interruptor
```

O resultado é gravado em `saida/Interruptor.smv`. Se o arquivo já existir, é criado um novo, como `Interruptor_1.smv`.

### 2. Verificar no NuSMV

Para verificar propriedades, acrescente as linhas `SPEC` ao final do arquivo `.smv` gerado e execute o NuSMV pelo terminal, na pasta do arquivo:

```bash
NuSMV Semaforo.smv
```

O NuSMV mostra, para cada propriedade, se ela é verdadeira (`is true`) ou falsa (`is false`). Se for falsa, mostra um contraexemplo.

Exemplos de propriedades:

```smv
SPEC AG (state = Piscando -> modo = intermitente)
SPEC AG (EF state = Vermelho)
```

## Linguagem de entrada

Um statechart tem declarações de variáveis, eventos, estados e transições:

```
statechart Interruptor {

    events {
        event ligar;
        event desligar;
    }

    states {
        initial state Desligado;
        state Ligado;
    }

    transitions {
        Desligado -> Ligado on ligar;
        Ligado -> Desligado on desligar;
    }
}
```

- **Variáveis:** `bool`, `int [min..max]` e enumerações, sempre com domínio finito, com valor inicial.
- **Estados:** simples, compostos (com subestados) e paralelos (com regiões), com ações de entrada e saída.
- **Transições:** `origem -> destino on evento when guarda / ações;`

Os exemplos completos estão na pasta `exemple/`.

## Saída gerada

Para o Interruptor, o tradutor gera:

```smv
MODULE main

IVAR
    event : {none, ligar, desligar};

VAR
    state : {Desligado, Ligado};

ASSIGN
    init(state) := Desligado;

    next(state) :=
        case
            state = Desligado & event = ligar : Ligado;
            state = Ligado & event = desligar : Desligado;
            TRUE : state;
        esac;
```

- Cada transição vira uma cláusula do `case` de `next(...)`.
- Estados compostos e regiões paralelas ganham uma variável própria (`<nome>_state`), com o valor `inativo` quando o estado pai não está ativo.
- Transições de mesma origem e evento com guardas sobrepostas geram um conjunto de destinos, como `{CaminhoA, CaminhoB}`, para o NuSMV explorar todas as opções.

## Monografia
 - https://repositorio.ifmg.edu.br/items/cedbe2f4-e140-4b4a-b445-cb50c78ad4ef

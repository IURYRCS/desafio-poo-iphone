# Desafio POO — Modelagem do iPhone (Trilha Java Básico DIO)

Projeto desenvolvido como parte do bootcamp da **Digital Innovation One**, módulo de POO da trilha de Java Básico (expert: Gleyson Sampaio).

## O desafio

Com base no vídeo de lançamento do **iPhone (2007)**, modelar em UML e implementar em Java os três papéis apresentados por Steve Jobs no palco:

- **Reprodutor Musical** (um iPod widescreen com controles por toque)
- **Aparelho Telefônico** (um celular revolucionário)
- **Navegador na Internet** (um dispositivo inovador de comunicação pela internet)

A proposta é representar cada papel como uma **interface** e fazer a classe `iPhone` **implementar as três**, demonstrando polimorfismo e abstração.

## Diagrama UML

```mermaid
classDiagram
    class ReprodutorMusical {
        <<interface>>
        +tocar()
        +pausar()
        +selecionarMusica(String musica)
    }

    class AparelhoTelefonico {
        <<interface>>
        +ligar(String numero)
        +atender()
        +iniciarCorreioVoz()
    }

    class NavegadorInternet {
        <<interface>>
        +exibirPagina(String url)
        +adicionarNovaAba()
        +atualizarPagina()
    }

    class iPhone {
        +tocar()
        +pausar()
        +selecionarMusica(String musica)
        +ligar(String numero)
        +atender()
        +iniciarCorreioVoz()
        +exibirPagina(String url)
        +adicionarNovaAba()
        +atualizarPagina()
    }

    iPhone ..|> ReprodutorMusical
    iPhone ..|> AparelhoTelefonico
    iPhone ..|> NavegadorInternet
```

## Estrutura do projeto

```
desafio-poo-iphone/
├── ReprodutorMusical.java    # interface
├── AparelhoTelefonico.java   # interface
├── NavegadorInternet.java    # interface
├── iPhone.java               # classe que implementa as 3 interfaces + main
└── README.md
```

## Como executar

Pré-requisito: JDK instalado (Java 8+).

```bash
javac *.java
java iPhone
```

### Saída esperada

```
Música selecionada: Bohemian Rhapsody - Queen
Tocando música...
Música pausada.
Ligando para (11) 99999-0000...
Atendendo chamada.
Iniciando correio de voz.
Abrindo página: https://www.dio.me
Nova aba adicionada.
Página atualizada.
```

## Conceitos exercitados

- Abstração — cada papel foi modelado como uma interface com contrato claro.
- Polimorfismo — uma única classe `iPhone` assume três papéis diferentes.
- Interfaces (`interface`, `implements`).
- Sobrescrita de métodos com `@Override`.
- Modelagem UML com Mermaid.

## Autor

**Iury Rodrigues Correia de Siqueira** — [@IURYRCS](https://github.com/IURYRCS)

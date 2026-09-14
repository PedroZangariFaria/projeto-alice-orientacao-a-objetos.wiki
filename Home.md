# Animação em Alice — Conceitos de Orientação a Objetos

Trabalho da disciplina **Projeto de Software** — Faculdade de Computação e Informática, Bacharelado em Ciência da Computação, Universidade Presbiteriana Mackenzie.

Esta wiki reúne os quatro entregáveis do trabalho: o storyboard da animação, o planejamento da implementação no Alice, o arquivo do projeto e o vídeo com a explicação dos conceitos de Orientação a Objetos aprendidos.

---

## Integrantes

| Nome | RA |
|---|---|
| Pedro Zangari Faria | 10736900 |
| Laura Yumi Rodrigues Shiguemori | 10735619 |
| *(completar se houver mais integrantes)* | |

**Turma:** 04N

---

## Entregáveis

| # | Entregável | Página |
|---|---|---|
| 1 | Storyboard | [1. Storyboard](1.-Storyboard) |
| 2 | Planejamento da Implementação | [2. Planejamento da Implementação](2.-Planejamento-da-Implementacao) |
| 3 | Arquivo do projeto Alice | [3. Projeto Alice](3.-Projeto-Alice) |
| 4 | Vídeo com a explicação dos conceitos de OO | [4. Vídeo](4.-Video) |

---

## Resumo da animação

Um pedestre caminha por uma rua. Um carro se aproxima por trás e buzina; ele se assusta, mas não tem tempo de sair do caminho e é atingido pelo veículo. Já atingido, reclama — "Ai!" — e em seguida é arremessado, gritando enquanto voa pelo ar, até cair no asfalto.

A cena é curta de propósito: o objetivo não é a história, e sim **exercitar os conceitos de Orientação a Objetos** — classes e objetos, herança, encapsulamento, métodos (procedimentos e funções), parâmetros, passagem de mensagem, polimorfismo e eventos — usando o Alice como ambiente de programação orientada a objetos por meio de animação.

**Duração:** cerca de 15 segundos.

---

## Fundamentação

O trabalho se apoia no material de apoio da disciplina (*A01 — Abstrações e Modelos*). A ideia central é a de **abstração**: segundo Booch (2007), "uma abstração denota as características essenciais de um objeto que o distinguem de todos os outros tipos de objetos"; e, para Shaw (1989), uma boa abstração enfatiza os detalhes importantes para o observador e suprime os irrelevantes.

No Alice isso fica visível já na montagem da cena. O objeto `carro` não é um carro real — é um **modelo** que guarda apenas o essencial para a animação: posição, orientação, dimensões, cor, a capacidade de se mover e de exibir um balão de fala. Motor, combustível e câmbio foram suprimidos porque são irrelevantes para a perspectiva do espectador. A rua, pelo mesmo motivo, é uma caixa achatada e pintada de cinza: de longe, é uma rua.

---

## Referências

- BERZINS, V.; GRAY, M.; NAUMANN, D. *Abstraction-Based Software Development*. Communications of the ACM, v. 29, n. 5, p. 403, 1986.
- BOOCH, G. *Object-oriented analysis and design with applications*. 3. ed. Addison-Wesley, 2007.
- DAHL, O.; DIJKSTRA, E.; HOARE, C. A. R. *Structured Programming*. London: Academic Press, 1972.
- SHAW, M. *Larger Scale Systems Require Higher-Level Abstractions*. Proceedings of the Fifth International Workshop on Software Specification and Design. IEEE Computer Society, 1989.

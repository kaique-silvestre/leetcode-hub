# LeetCode Squad - Algoritmos e Estrutura de Dados

Repositorio dedicado ao estudo colaborativo de algoritmos e preparacao para entrevistas de codigo usando o LeetCode.

A proposta deste repositorio e permitir que cada membro resolva os desafios em sua propria linguagem de preferencia (C#, Java, Python, etc.), mantendo os enunciados centralizados para consulta do grupo.

---

## Estrutura de Pastas

O repositorio esta organizado para que cada integrante tenha total autonomia sobre seu codigo, evitando conflitos no Git (merge conflicts), enquanto compartilhamos os enunciados dos desafios na pasta principal.

.
├── README.md                 <-- Guia e regras do repositorio
├── .gitignore                <-- Ignora arquivos de build de C#, Java e Python
│
├── enunciados/               <-- Pasta central com os enunciados dos desafios
│   ├── 001-two-sum.md
│   ├── 002-add-two-numbers.md
│   └── ...
│
├── bruno/                    <-- Espaco do Bruno
│   ├── 001-two-sum.cs
│   └── ...
│
├── portela/                  <-- Espaco do Joãocs
│   ├── 001-two-sum.py
│   └── ...
│
└── [nome-do-membro]/         <-- Espaco individual dos demais integrantes
    └── ...

---

## Como Funciona o Fluxo de Trabalho

### 1. Enunciados Centralizados (/enunciados)
* Antes ou durante a resolucao, criamos um arquivo na pasta enunciados/ nomeado com o numero e o nome do problema (ex: 001-two-sum.md).
* O arquivo deve conter o link do LeetCode, o nivel de dificuldade (Easy, Medium, Hard) e um resumo rapido do problema.

### 2. Espaco Individual (/[seu-nome])
* Cada integrante possui uma pasta raiz com seu proprio nome.
* Voce pode organizar seus codigos salvando apenas o arquivo-fonte (ex: .cs, .py, .java).
* Dica de boas praticas: Adicione no topo do seu codigo os comentarios sobre a complexidade de tempo e espaco da sua solucao.

  // Time Complexity: O(n)
  // Space Complexity: O(n)

---

## Como Executar os Codigos Localmente (Sem Criar Projetos Inteiros)

Para manter o repositorio leve, salvamos apenas o codigo-fonte. Voce pode rodar seus arquivos individualmente pelo terminal:

* Python:
  python solution.py

* Java (Java 11+):
  java Solution.java

* C# / .NET (Com dotnet-script):
  dotnet script Solution.cs

---

## Tabela de Progresso do Grupo

| # | Desafio | Dificuldade | Enunciado | Integrantes que Resolveram |
|---|---|---|---|---|
| 001 | Two Sum | Easy | [Ver Enunciado](./enunciados/001-two-sum.md) | Bruno, Portela |
| 002 | Add Two Numbers | Medium | [Ver Enunciado](./enunciados/002-add-two-numbers.md) | Bruno |

---

## Regras da Casa
1. Nada de bin/, obj/ ou .class: Certifique-se de que o .gitignore esta ignorando arquivos gerados por compilacao.
2. Commit limpo: Faca commits descritivos (ex: feat(bruno): resolve 001-two-sum em csharp).
3. Compare as abordagens: De tempos em tempos, abram as solucoes uns dos outros nas pastas individuais para ver como o mesmo problema foi resolvido em linguagens diferentes.
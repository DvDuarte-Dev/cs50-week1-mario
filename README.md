# CS50 — Mario

Programa desenvolvido como parte do curso CS50 de Harvard.

Este projeto solicita a altura da pirâmide ao usuário e imprime no terminal uma meia-pirâmide usando o caractere `#`.

---

## 📌 Descrição

O programa utiliza a biblioteca do CS50 para capturar a entrada do usuário e imprime uma pirâmide de altura definida dinamicamente.

O usuário deve inserir um valor inteiro positivo, e o programa desenha a estrutura linha por linha.

### Exemplo de execução:

```c
#include <cs50.h>
#include <stdio.h>

void print_row(int bricks);

int main(void)
{
    // prompt the user for height (int)
    int height;
    do
    {
        height = get_int("Height: ");
    }
    while (height < 1);

    // prompt pyramid of that height
    for (int i = 1; i <= height; i++)
    {
        // print row based on witched row
        print_row(i);
    }
}

// Given a number of bricks, print that number of bricks
void print_row(int bricks)
{
    for (int i = 0; i < bricks; i++)
    {
        printf("#");
    }
    printf("\n");
}

```
---

🧠 Conceitos praticados

- Entrada de dados com get_int

- Estruturas de repetição (for e do...while)

- Modularização com funções

- Saída formatada com printf

- Lógica de construção de padrões

- Compilação e execução no terminal

---

🛠️ Tecnologias utilizadas

- Linguagem C

- CS50 Library

- GCC (compilador)

---

▶️ Como executar

No terminal do CS50:

```c
make mario
./mario
```
<img width="273" height="174" alt="Captura de tela 2026-03-02 174344" src="https://github.com/user-attachments/assets/15db1de8-931b-4883-8cd6-cb1122cf7ea3" />


# 🧮 Programação Imperativa em C

> *"Em C, nada acontece por acaso. Cada byte tem dono, e cada endereço tem uma história."*

Um repositório de estudo que documenta a minha jornada na disciplina de **Programação Imperativa** da PUCPR, dos primeiros tipos e variáveis até **memória dinâmica, listas encadeadas, recursão e árvores binárias de busca**. Cada pasta registra uma camada nova de conhecimento sobre como um programa em C se relaciona com a memória do computador, e este README se concentra em explicar os **conceitos** por trás de cada uma delas.

> ⚠️ Este repositório está em constante atualização conforme a disciplina avança.

---

## 📑 Sumário

- [🎯 Visão Geral](#-visão-geral)
- [📊 O Repositório em Números](#-o-repositório-em-números)
- [🧰 Tecnologias Utilizadas](#-tecnologias-utilizadas)
- [🧠 Parte Conceitual](#-parte-conceitual)
- [🧩 Mapa da Memória](#-mapa-da-memória)
- [🔧 Parte Técnica](#-parte-técnica)
- [🎓 Problemas e Preparação (PBLs e Estudo)](#-problemas-e-preparação-pbls-e-estudo)
- [🪤 Armadilhas e Aprendizados](#-armadilhas-e-aprendizados)
- [📚 Glossário](#-glossário)
- [✅ Conferências Realizadas](#-conferências-realizadas)
- [📁 Estrutura do Repositório](#-estrutura-do-repositório)
- [🚀 Como Executar](#-como-executar)
- [⏳ Evolução do Projeto](#-evolução-do-projeto)
- [👥 Autor](#-autor)

---

## 🎯 Visão Geral

O repositório reúne os exemplos vistos em sala, os exercícios resolvidos, uma revisão, seis PBLs (aprendizagem baseada em problemas) e uma pasta de estudo para provas. A organização por aulas permite acompanhar a evolução de forma linear, e cada pasta de aula se divide em exemplos, com o que foi visto em sala, e exercícios, com o que foi construído depois.

A progressão tem uma lógica clara. Primeiro vêm os **tipos** e o controle de fluxo, que descrevem o que o programa calcula. Depois vêm os **ponteiros**, as estruturas e as strings, que mostram **onde** cada dado vive na memória. Por fim, a disciplina trata de **persistência em arquivos**, recursão e **estruturas dinâmicas** como vetores que crescem, listas e árvores, nas quais o programador passa a ser responsável por pedir e devolver memória.

```mermaid
flowchart TD
    subgraph F["Fundamentos"]
        A1["Aula 1<br/>Tipos e constantes"] --> A2["Aula 2<br/>Controle de fluxo"]
    end
    subgraph M["Dados e memória"]
        A3["Aula 3<br/>Ponteiros e vetores"] --> A4["Aula 4<br/>Structs e funções"] --> A5["Aula 5<br/>Strings"] --> A6["Aula 6<br/>Bits"]
    end
    subgraph E["Persistência e estruturas"]
        A7["Aula 7<br/>Arquivos"] --> A8["Aula 8<br/>Recursão"] --> A9["Aula 9<br/>Memória dinâmica e listas"] --> A10["Aula 10<br/>Árvores binárias"]
    end
    A2 --> A3
    A6 --> A7
```

---

## 📊 O Repositório em Números

| 📦 Item | 🔢 Valor |
|---|---|
| Aulas | 10 |
| PBLs | 6 |
| Pastas de revisão e de estudo | 2 |
| Programas em C | 92 |
| Arquivos de cabeçalho (`.h`) | 4 |
| Linhas de código | 2.751 |
| Período dos commits | 06/08/2026 a 11/11/2026 |
| Commits | 78 |
| Programas que compilam sem nenhum aviso | 76 de 92 |

---

## 🧰 Tecnologias Utilizadas

![C](https://img.shields.io/badge/C-00599C?style=for-the-badge&logo=c&logoColor=white)
![GCC](https://img.shields.io/badge/GCC-A42E2B?style=for-the-badge&logo=gnu&logoColor=white)
![Visual Studio](https://img.shields.io/badge/MSVC-5C2D91?style=for-the-badge&logo=visualstudio&logoColor=white)
![VS Code](https://img.shields.io/badge/VS_Code-007ACC?style=for-the-badge&logo=visual-studio-code&logoColor=white)
![Windows](https://img.shields.io/badge/Windows-0078D6?style=for-the-badge&logo=windows&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white)
![GitHub](https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white)

O desenvolvimento acontece no **VS Code** com o compilador da Microsoft (`cl.exe`) configurado em `.vscode/tasks.json`, e todo o código usa apenas a biblioteca padrão de C (`stdio.h`, `stdlib.h`, `string.h`, `stdbool.h`, `math.h` e `ctype.h`).

---

## 🧠 Parte Conceitual

### ⚙️ Tipos e constantes, o contrato com a máquina (aula 1)

Em C, um tipo não é uma etiqueta, e sim um **tamanho em bytes** com uma regra de interpretação. O operador `sizeof` mostra isso na prática, e a diferença entre `int`, `unsigned int`, `short` e `long` é a diferença entre faixas de valores que cabem em cada variável. Esse contrato explica comportamentos que surpreendem no começo, como a divisão entre dois inteiros descartar a parte decimal mesmo quando o resultado é guardado em um `float`, porque a conta é feita antes da atribuição.

A aula 1 também compara três formas de dar nome a um valor fixo. O `#define` é uma substituição de texto feita pelo **pré-processador** antes da compilação e não tem tipo nem endereço. O `const` cria uma variável de verdade, com tipo e endereço, que o compilador impede de alterar. E o `enum`, visto na aula seguinte, cria um conjunto limitado de nomes para valores inteiros, adequado a domínios discretos como os dias da semana. Escolher entre os três é decidir quanto de verificação o compilador deve fazer por você.

Outro exercício da aula mostra como transformar entrada em número. Lendo um algarismo de cada vez, o valor é montado com `n = n * 10 + d`, a mesma lógica posicional que sustenta qualquer sistema de numeração.

### 🔀 Controle de fluxo (aula 2)

O fluxo de um programa imperativo se resume a três ideias, que são **sequência**, **decisão** e **repetição**. A aula 2 explorou a repetição em suas quatro formas, com `for` (quando o número de voltas é conhecido, inclusive com duas variáveis de controle), `while` (quando a condição vem antes), `do-while` (quando o corpo precisa rodar ao menos uma vez) e `while (true)` com `break` (quando a saída depende de um evento, como o usuário digitar um valor especial).

A decisão múltipla ficou com o `switch`, combinado ao `enum` para dar nomes legíveis aos casos. Um detalhe conceitual importante é o **fallthrough**, em que um `case` sem `break` continua no seguinte. Usado de propósito, ele permite agrupar vários casos em uma única ação, como tratar de segunda a sexta como dias de trabalho. Usado sem querer, é fonte clássica de erros, e por isso o `default` e o `break` merecem atenção em todo `switch`.

Os exercícios traduzem fórmulas em laços, como a série harmônica, o fatorial, os números pares e uma calculadora de quatro operações. A moral comum é a de que todo laço tem uma **condição de parada** que precisa ser alcançável, ideia que volta com força na recursão.

### 🎯 Ponteiros e vetores (aula 3)

Esta é a aula em que a memória deixa de ser invisível. Toda variável vive em um **endereço**, e um **ponteiro** é uma variável cujo valor é um endereço. Dois operadores resumem a ideia. O `&` obtém o endereço de uma variável, e o `*` acessa o conteúdo guardado em um endereço. Ao imprimir uma variável `x`, o ponteiro `y` que aponta para ela, o endereço `&x` e o endereço do próprio ponteiro `&y`, fica claro que há duas camadas distintas, o **valor** e o **lugar** onde ele mora.

Os vetores completam o quadro. Um vetor é um **bloco contíguo** de elementos do mesmo tipo, e por isso o nome do vetor pode ser usado como um ponteiro para o primeiro elemento. Isso permite a **aritmética de ponteiros**, em que `p + 1` avança um elemento (e não um byte), e `p - v` informa a posição de `p` dentro do vetor `v`. O tamanho de um vetor declarado no próprio código sai de `sizeof(vetor) / sizeof(elemento)`, conta que deixa de funcionar quando o vetor é passado a uma função, momento em que só resta o endereço.

A aula também apresentou dois jeitos de obter um vetor de tamanho escolhido pelo usuário. O vetor de tamanho variável (`int A[n]`) vive na pilha e some sozinho ao fim da função, enquanto o `malloc` reserva memória no **monte** e exige um `free` correspondente. Os exercícios cobriram soma de vetores, inversão, palíndromos, busca com posição, valores únicos, ordenação com `qsort` e média e desvio padrão.

O `qsort` introduz outra ideia importante, a do **comparador**. A função recebe dois `const void *`, converte para o tipo real e devolve um número negativo, zero ou positivo, e é assim que a biblioteca consegue ordenar qualquer tipo de dado sem conhecê-lo.

### 🧱 Estruturas e funções (aula 4)

A `struct` agrupa em um único registro dados de tipos diferentes, como a matrícula, o curso, o ano de entrada e o IRA de um estudante, e o `typedef` dá a esse registro um nome próprio. Vetores de structs, como os quatro pontos de uma curva, são a forma mais simples de representar uma tabela de dados em memória, e é o primeiro passo rumo a estruturas mais elaboradas.

O foco da aula, porém, foi a **função**, e o conceito central foi a diferença entre as formas de comunicar dados a ela.

| 📬 Forma | 💡 O que acontece | 🧪 Onde aparece |
|---|---|---|
| Variáveis globais | Todas as funções enxergam e alteram os mesmos dados, o que é prático e perigoso | Exemplo 3, com `ler`, `somar` e `imprimir` |
| Parâmetros e retorno | A função recebe **cópias** e devolve um resultado, sem efeito colateral | Exemplo 4, com `diferenca` |
| Ponteiro como saída | A função recebe um endereço e escreve o resultado nele | Exemplo 7, com `tangente(x, &y)` |
| Vetor como parâmetro | O vetor chega como endereço, então a função altera o original | Exemplo 8, com `inverter` |

Os dois últimos exemplos tratam de organização. A **declaração** (protótipo) anuncia a assinatura de uma função antes do uso, e a **definição** traz o corpo. O exemplo 10 leva a ideia ao limite com **compilação separada**, em que uma função é definida em um arquivo e usada em outro, e o **ligador** (*linker*) as une no executável final.

### 🔤 Strings (aula 5)

C não tem um tipo texto. Uma string é um **vetor de `char` terminado pelo caractere nulo `'\0'`**, e todas as funções da biblioteca dependem desse marcador para saber onde o texto acaba. Daí a diferença entre `sizeof`, que informa os bytes reservados para o vetor, e `strlen`, que conta os caracteres até o `'\0'`.

A leitura de texto é um bom estudo de segurança. O `scanf("%s")` para no primeiro espaço, o `gets` não tem como saber o tamanho do destino e por isso foi removido do padrão C11, e o `fgets` recebe o limite de bytes e é a opção segura, com o cuidado de guardar também a quebra de linha quando ela cabe. Já a cópia e a concatenação, com `strcpy` e `strcat`, só são seguras se o destino for grande o bastante.

O exemplo marcado como **IMPORTANTE** na aula resume o conceito mais sutil do capítulo. Um `char material[] = "Concreto"` é um vetor com **cópia modificável** do texto, e um ponteiro pode percorrê-lo com `p++`. Já um `char *cidade = "Curitiba"` aponta para um **literal**, que fica em região somente de leitura, e tentar alterar uma letra dele é comportamento indefinido. Os exercícios aplicaram a ideia em operações sobre conjuntos de caracteres (concatenação, interseção e diferença) e na contagem das bases de uma sequência de DNA.

### 🔢 Bits (aula 6)

Por baixo de todo tipo existem bits. Os operadores bit a bit (`&`, `|`, `~`, `<<`) permitem examinar e montar esses bits diretamente. A técnica central é a da **máscara**. Para saber se o bit `i` está ligado, cria-se o valor `1 << i` e aplica-se `&` com o número, o que isola aquele bit. Percorrendo `i` do mais significativo ao menos significativo, a função `showbitschar` imprime a representação binária de qualquer caractere, e a conta `sizeof(char) * 8` converte bytes em bits.

A aula também mostrou como os computadores representam números negativos. No **complemento de dois**, o oposto de um número é obtido invertendo todos os bits e somando 1, de modo que `~x + 1` vale `-x`. Com isso, subtrair vira somar, e a mesma circuitaria atende às duas operações. As pastas de exercícios desta aula e das seguintes estão preparadas como esqueletos para as próximas resoluções.

### 💾 Arquivos (aula 7 e pasta Estudo)

Um programa que só usa a memória esquece tudo ao terminar, e os arquivos resolvem isso. O ciclo é sempre o mesmo, em que `fopen` devolve um ponteiro `FILE *` (ou `NULL` se falhar, o que **sempre** deve ser conferido), as funções de leitura ou escrita trabalham sobre ele e `fclose` encerra. O **modo** de abertura define o que é permitido, como `"w"` para escrever (apagando o conteúdo anterior) e `"r"` para ler.

A distinção conceitual mais importante é entre **texto** e **binário**. Com `fprintf` e `fscanf`, os números viram caracteres legíveis, e o valor 123 ocupa três bytes de texto. Com `fwrite` e `fread`, os bytes da memória são copiados como estão, e um `int` ocupa o tamanho de um `int`, o que torna a leitura mais rápida e o tamanho do registro previsível. A pasta **Estudo** explora essa diferença, inclusive lendo um arquivo executável como uma sequência de inteiros, e a **aula 9** usa a leitura em duas passadas, contando os valores de um arquivo antes de reservar o espaço para eles.

### 🔁 Recursão (aula 8)

Uma função recursiva resolve um problema chamando **a si mesma** para uma versão menor dele. Toda recursão correta precisa de duas peças, o **caso base**, que responde sem chamar ninguém, e o **passo recursivo**, que reduz o problema na direção do caso base. No fatorial, `f(0)` devolve 1 e `f(x)` devolve `x * f(x - 1)`. Na somatória, três casos tratam o zero, os positivos e os negativos, cada um em direção ao zero.

A recursão funciona graças à **pilha de chamadas**. Cada chamada reserva seu próprio espaço para variáveis, e as chamadas só retornam em ordem inversa. O exemplo de escrever uma string ao contrário aproveita exatamente isso. A função chama a si mesma para o restante do texto **antes** de imprimir o caractere atual, de modo que as impressões acontecem na volta, do último caractere para o primeiro, sem nenhum vetor auxiliar.

A aula terminou preparando o terreno para o **merge sort**, o exemplo clássico de **divisão e conquista**. A ideia é dividir o vetor ao meio, ordenar cada metade recursivamente e **intercalar** as duas metades já ordenadas. O exemplo da aula junta dois vetores em um terceiro e ordena o resultado, o que prepara a etapa de intercalação, e o PBL 08 entrega o algoritmo completo.

### 🧮 Memória dinâmica (aula 9)

Até aqui o tamanho dos dados era decidido ao escrever o código. A aula 9 introduziu o **monte** (*heap*), região da memória onde o programa pede espaço em tempo de execução com `malloc` (espaço bruto), `calloc` (espaço zerado) e `realloc` (alterar o tamanho de um bloco) e o devolve com `free`. Dois cuidados acompanham toda alocação. O primeiro é conferir se o retorno é `NULL`, pois o sistema pode negar a memória, e o segundo é liberar o que foi alocado, porque a memória esquecida é um **vazamento** (*memory leak*).

O exemplo do **vetor dinâmico** mostra o padrão mais importante da aula, o **crescimento geométrico**. Quando a quantidade de elementos atinge a capacidade, a capacidade **dobra** com `realloc`. Dobrar, em vez de somar uma unidade, faz com que o custo total das cópias seja proporcional ao número de elementos, e cada inserção custa em média o mesmo, mesmo com cópias ocasionais. O `realloc` é feito sobre um **ponteiro temporário**, porque se ele falhar e o resultado fosse atribuído direto ao ponteiro original, o bloco antigo seria perdido.

### 🔗 Listas encadeadas (aula 9)

A lista encadeada é a alternativa ao vetor. Cada **nó** guarda um dado e um ponteiro para o próximo, e o último aponta para `NULL`. O exemplo da aula modela planetas com nome, raio, distância do Sol e o ponteiro `proximo`, e o operador `->` acessa os campos através de um ponteiro.

| ⚖️ Operação | 📏 Vetor dinâmico | 🔗 Lista encadeada |
|---|---|---|
| Acessar o elemento da posição `i` | Direto, em um passo | Percorrendo `i` nós |
| Inserir no início | Mover todos os elementos | Ligar um nó novo, em um passo |
| Crescer | Reservar bloco maior e copiar | Alocar apenas o nó novo |
| Uso de memória | Contíguo, com folga na capacidade | Um ponteiro extra por nó |

Liberar uma lista exige um cuidado clássico, que a pasta Estudo treina de forma não recursiva. É preciso **guardar o endereço do próximo nó antes de chamar `free` no atual**, pois depois do `free` o nó deixa de existir e ler `x->proximo` seria um erro.

### 🌳 Árvores binárias de busca (aula 10)

A árvore é a generalização da lista em que cada nó tem **dois** filhos. Na **árvore binária de busca**, vale uma regra, a de que tudo à esquerda de um nó é menor que ele e tudo à direita é maior ou igual. Essa regra faz da busca um jogo de eliminação, em que cada comparação descarta uma das subárvores, e o custo passa a ser proporcional à **altura**. Em uma árvore equilibrada isso significa algo próximo de `log n` passos, mas a árvore comum não se equilibra sozinha, e uma sequência já ordenada a transforma em uma lista.

Os algoritmos são curtos porque a estrutura é recursiva. A inserção compara o novo valor com o nó atual e desce para a esquerda ou para a direita até achar um espaço vazio. O percurso **em ordem** (esquerda, raiz, direita) visita os valores em ordem crescente, de modo que a árvore ordena os dados enquanto os guarda.

### 🪄 Ponteiros para função (PBL 08 e PBL 10)

Os dois últimos PBLs usam uma ideia poderosa, a de passar o **critério de comparação como parâmetro**. O merge sort do PBL 08 recebe um ponteiro para função e, com o mesmo algoritmo, ordena as pessoas por código ou por nome, trocando apenas a função de comparação. O PBL 10 faz o mesmo com as árvores, e é o mesmo princípio do comparador do `qsort` visto na aula 3.

### 🧭 Árvore como índice (PBL 10)

O PBL 10 apresenta a ideia de usar árvores como **índices**. Os dados ficam em um vetor dinâmico, e cada árvore guarda apenas a **posição** de cada pessoa no vetor, e não uma cópia dela. Com isso, duas árvores diferentes, uma por código e outra por altura, ordenam os mesmos dados sem duplicá-los. É a mesma estratégia dos índices de um banco de dados, e a base do projeto TACO • NutriData.

### 🧱 Modularização (PBL 04)

O PBL 04 divide um sistema acadêmico em arquivos com responsabilidades separadas, que são os tipos (`Estudantes.h`), a leitura, a classificação e o relatório, com uma função `main` enxuta que só chama cada etapa. Cada cabeçalho usa um **include guard** (`#ifndef`, `#define` e `#endif`), que impede o mesmo arquivo de ser incluído duas vezes. A prática comum em projetos maiores é o cabeçalho conter só as **declarações** e um arquivo `.c` conter as definições, e este PBL, por ser pequeno, coloca tudo nos cabeçalhos.

### 🛡️ Programação defensiva

Alguns hábitos atravessam as aulas e fazem diferença. Conferir o retorno de `fopen` e de `malloc` antes de usá-los, usar `snprintf` para copiar texto limitando ao tamanho do campo (como na revisão), marcar com `const` os parâmetros que a função só lê, e compilar com `-Wall -Wextra` para que o compilador aponte dúvidas antes que elas virem erros em execução.

---

## 🧩 Mapa da Memória

O conceito que une quase toda a disciplina é a divisão da memória em duas regiões. A **pilha** guarda as variáveis locais e some sozinha quando a função termina. O **monte** guarda o que foi pedido com `malloc` e só desaparece com `free`. Os ponteiros que ficam na pilha são os que apontam para os dados no monte.

```mermaid
flowchart LR
    subgraph PILHA["Pilha (stack), liberada sozinha"]
        N["int n"]
        V["int *v"]
        L["Planeta *lista"]
    end
    subgraph MONTE["Monte (heap), liberado com free"]
        VET["vetor dinâmico<br/>10, 20, 30, 40"]
        P1["nó 1"] --> P2["nó 2"] --> P3["nó 3"] --> FIM["NULL"]
    end
    V --> VET
    L --> P1
```

---

## 🔧 Parte Técnica

### 🔀 Aula 2, `enum` com `switch` e casos agrupados

```c
enum Dia{SEGUNDA, TERCA, QUARTA, QUINTA, SEXTA, SABADO, DOMINGO};

switch(dia_semana) {
    case SEGUNDA: case TERCA: case QUARTA: case QUINTA: case SEXTA:
        puts("trabalho");
        break;
    case SABADO:
        puts("compras");
        break;
    case DOMINGO:
        puts("descanso");
        break;
    default:
        puts("ERRO!");
        break;
}
```

### 🎯 Aula 3, aritmética de ponteiros e `qsort`

```c
int *v = (int *) malloc(n * sizeof(int));        // vetor escolhido pelo usuário no monte

int result = -1;
for(int *p = v; p < v + n; p++){                  // percorre com ponteiro
    if(*p == x){
        result = p - v;                           // posição = distância até o início
        break;
    }
}
free(v);                                          // devolve a memória
```

```c
int comparar(const void *a, const void *b){
    int x = *(const int *) a;                     // converte void* para o tipo real
    int y = *(const int *) b;
    return x - y;                                 // negativo, zero ou positivo
}

qsort(vv, n, sizeof(int), comparar);
```

### 🧱 Aula 4, ponteiro como saída e vetor como parâmetro

```c
void tangente(double x, double* y){
    *y = sin(x) / cos(x);                         // escreve o resultado no endereço recebido
}

tangente(a, &b);                                  // b é alterado pela função
```

```c
void inverter(float numeros[], int N){
    int meio = N / 2;
    for(int i = 0, j = N-1; i < meio; i++, j--){  // duas pontas se encontram no meio
        float temp = numeros[i];
        numeros[i] = numeros[j];
        numeros[j] = temp;
    }
}
```

### 🔤 Aula 5, vetor de caracteres e ponteiro

```c
char material[] = "Concreto";                     // cópia modificável do texto
char* p = material;
putchar(*p);                                      // C
p++;
putchar(*p);                                      // o
p = &material[4];
putchar(*p);                                      // r
```

### 🔢 Aula 6, máscara de bits e complemento de dois

```c
void showbitschar(char A){
    int len = sizeof(char) * 8;                   // bytes viram bits
    for(int i = (len - 1); i >= 0; i--){
        char B = 1 << i;                          // máscara com só o bit i ligado
        if(A & B){
            putchar('1');
        } else{
            putchar('0');
        }
    }
    putchar('\n');
}

int x = 7;
int y = ~x + 1;                                   // complemento de dois, y vale -7
```

### 💾 Aula 7, escrita e leitura formatadas

```c
FILE *arquivo = fopen("dados.txt", "w");          // abre para escrita
if(arquivo != NULL){                              // sempre conferir
    fprintf(arquivo, "temperatura: %d\n", 15);
    fclose(arquivo);
}
```

### 🔁 Aula 8, recursão

```c
int f(int x){
    int resultado;
    if(x == 0){
        resultado = 1;                            // caso base
    } else{
        resultado = x * f(x - 1);                 // passo recursivo
    }
    return resultado;
}
```

### 🧮 Aula 9, vetor dinâmico que dobra a capacidade

```c
if(quantidade == capacidade){
    capacidade = capacidade * 2;                  // crescimento geométrico
    int *tamp = realloc(vetor, capacidade * sizeof(int));
    if(tamp == NULL){                             // realloc falhou
        free(vetor);                              // o bloco antigo continua válido
        return 1;
    }
    vetor = tamp;                                 // só atribui depois de conferir
}
```

### 🔗 Aula 9, lista encadeada de planetas

```c
typedef struct Planeta{
    char nome[16];
    double raio;
    double distancia_do_sol;
    struct Planeta *proximo;                      // aponta para o nó seguinte
} Planeta;

Planeta *marte = calloc(1, sizeof(Planeta));      // zerado, o proximo começa NULL
marte -> proximo = terra;                         // inserção no início da lista
```

### 🌳 Aula 10, nó e inserção na árvore

```c
typedef struct Nodo Nodo;
struct Nodo{
    int valor;            // dado armazenado em cada nó
    Nodo* esquerda;       // raiz da subárvore à esquerda
    Nodo* direito;        // raiz da subárvore à direita
};
Nodo* arvore = NULL;      // árvore inicialmente vazia
```

A inserção compara o novo valor com o nó atual. Valores menores descem para a esquerda, e valores iguais ou maiores descem para a direita, até encontrar um espaço vazio onde o novo nó, alocado com `calloc`, é ligado.

### 🧹 Estudo, liberação não recursiva de uma lista

```c
void liberar(Planeta* x){
    while(x != NULL){
        Planeta* aux = x->proximo;                // guarda o próximo ANTES do free
        free(x);
        x = aux;
    }
}
```

### 🛡️ Revisão, cópia segura e parâmetro `const`

```c
void preencher(Veiculo* v, const char* marca /* ... */){
    snprintf(v->marca, MAX_MARCA, "%s", marca);   // nunca escreve além do campo
}

void imprimir(const Veiculo* v){                  // const, a função só lê
    /* ... */
}
```

---

## 🎓 Problemas e Preparação (PBLs e Estudo)

### 🧩 PBLs

Os PBLs são atividades de **aprendizagem baseada em problemas**, que juntam vários conceitos de uma vez.

| 🧪 PBL | 🎯 Tema | 🧠 Conceitos praticados |
|---|---|---|
| **PBL 01** | Fundamentos de tipos | Faixa de valores com e sem sinal, `sizeof`, endereço de uma variável, leitura com `scanf("%3d")` e `%lf`, aritmética com `char` (`'A' + 5` vira `'F'`). Inclui um desafio no estilo da Maratona SBC |
| **PBL 02** | Problema no estilo Maratona SBC | Leitura de eventos, diferença absoluta entre valores consecutivos, uma `flag` booleana e saída `Y` ou `N` |
| **PBL 04** | Sistema acadêmico | Modularização em cabeçalhos, `struct`, include guards, passagem de ponteiros como saída e relatório formatado |
| **PBL 05** | Grupos de caracteres | Percurso com dois índices, alocação com `malloc` e `free` e soma com `long long` |
| **PBL 08** | Merge sort | Recursão, divisão e conquista, vetor auxiliar, estabilidade da ordenação e ponteiro para função como critério |
| **PBL 10** | Árvores de indexação | Vetor dinâmico, duas árvores binárias de busca como índices, ponteiros para função e desempate de chaves |

O **PBL 08** lê a lista de uma família em `familia.txt`, com `fgets` e `sscanf`, e ordena as dez pessoas duas vezes com o mesmo `mergeSort`, uma por código e outra por nome. A estabilidade vem de um detalhe pequeno, o `<=` na comparação, que mantém na ordem original os elementos considerados iguais.

O **PBL 10** é o mais completo. Ele guarda as pessoas em um vetor dinâmico que começa com capacidade 8 e dobra, e monta duas árvores. Uma árvore é ordenada por código e a outra por altura, com **desempate pelo código** para que a ordem seja sempre previsível. Na base de exemplo, as três pessoas com 175,0 m de altura aparecem na ordem dos códigos 2, 3 e 7. Ao final, o programa libera as duas árvores e a lista.

### 📝 Estudo para provas

A pasta **Estudo** guarda exercícios no formato de prova, com o enunciado em comentário.

| 📄 Arquivo | 🎯 Enunciado | 🧠 Conceito |
|---|---|---|
| `P1` | Escrever e ler números em arquivo de texto e em arquivo binário | Diferença entre `fprintf` e `fwrite`, e modos de abertura |
| `P2` | Escrever em um arquivo binário todos os dados de um vetor de `double` | `fwrite(valores, K, N, dados)` com `K = sizeof(double)` e `N` calculado pelo tamanho do vetor |
| `P3` | Escrever uma função **não recursiva** que libera todos os nós de uma lista | Guardar o próximo nó antes do `free` |

---

## 🪤 Armadilhas e Aprendizados

Estudar C é também aprender a reconhecer os erros que o compilador não impede. Os casos abaixo apareceram no código do repositório e foram reproduzidos, e cada um ensina um conceito.

| 📍 Onde | 🐞 O que acontece | 💡 O conceito por trás |
|---|---|---|
| Aula 8, exemplo 3 | O texto é percorrido até `'/0'` em vez de `'\0'`. A comparação nunca é verdadeira, a recursão não termina e o programa estoura a pilha | O terminador de string é o caractere `'\0'`, e `'/0'` é uma constante de vários caracteres |
| Aula 9, exemplo 2 | Em `if(vendas = NULL)` o `=` atribui `NULL` ao ponteiro e a condição vira falsa. O tratamento de erro nunca roda e o bloco alocado se perde | Diferença entre atribuição (`=`) e comparação (`==`), e uma das causas de vazamento de memória |
| Aula 2, exercício 2 | Na troca de duas letras, a terceira atribuição foi escrita como `aux = y` em vez de `y = aux`. Para a entrada `c b a` a saída é `a - b - a` e uma letra se perde | Trocar dois valores exige três atribuições, e a variável auxiliar precisa devolver o valor guardado |
| Aula 4, exemplo 6 | O contador só avança quando encontra um múltiplo de 3. Se o valor inicial não é múltiplo, o laço nunca termina | Todo laço precisa de uma condição de parada alcançável |
| Aula 9, exemplo da lista | Os nós alocados com `calloc` não são liberados no fim do programa | Toda alocação deve ter um `free`, e o contraste está no vetor dinâmico e no PBL 10, que liberam tudo |
| Aula 3 (exercício 8) e aula 4 (exemplo 5) | `sqrt` e `pow` são usadas sem `#include <math.h>`, e o compilador avisa de declaração implícita | Declarar funções antes de usar, e incluir o cabeçalho correto |
| Aula 3, exercício 6 | O comparador devolve `x - y` | Prático, mas a subtração pode estourar o `int` com valores muito grandes, e comparar com `<` e `>` é mais seguro |
| Aula 10, exemplo | O código não tem `main`, chama `buscar` onde a função se chama `busca` e usa funções antes de declará-las | O exemplo é um trecho de aula, e com os nomes corrigidos e um `main` a árvore funciona normalmente |

Há ainda um ponto de organização. O repositório versiona **56 arquivos gerados pelo compilador** (`.exe`, `.obj`, `.pdb` e `.ilk`), que ocupam praticamente todos os cerca de 49 MB do repositório (49,2 MB de 49,4 MB). Um arquivo `.gitignore` com essas extensões deixaria o histórico mais leve e evitaria subir binários de uma máquina para outra.

---

## 📚 Glossário

| 🔤 Termo | 💡 Significado |
|---|---|
| **Endereço** | Posição de uma variável na memória, obtida com `&` |
| **Ponteiro** | Variável que guarda um endereço, acessada com `*` |
| **Aritmética de ponteiros** | Somar ou subtrair de um ponteiro avançando em elementos, e não em bytes |
| **Pilha (stack)** | Região da memória das variáveis locais, liberada sozinha ao fim da função |
| **Monte (heap)** | Região da memória das alocações dinâmicas, liberada só com `free` |
| **Vazamento de memória** | Bloco alocado que nunca é liberado e fica inacessível |
| **Struct** | Registro que agrupa dados de tipos diferentes |
| **Protótipo** | Declaração da assinatura de uma função antes de seu uso |
| **Ligador (linker)** | Programa que une os arquivos compilados em um único executável |
| **Terminador nulo** | Caractere `'\0'`, que marca o fim de uma string |
| **Máscara de bits** | Valor usado com `&` para isolar bits específicos de um número |
| **Complemento de dois** | Representação de negativos em que `-x` equivale a `~x + 1` |
| **Caso base** | Situação em que a recursão responde sem se chamar de novo |
| **Pilha de chamadas** | Sequência de chamadas ativas de função, desfeita em ordem inversa |
| **Divisão e conquista** | Estratégia de dividir o problema, resolver as partes e combinar os resultados |
| **Lista encadeada** | Sequência de nós ligados por ponteiros, cada um apontando para o próximo |
| **Árvore binária de busca** | Árvore em que os menores ficam à esquerda e os maiores à direita |
| **Altura da árvore** | Maior número de nós entre a raiz e uma folha, que define o custo da busca |
| **Ponteiro para função** | Variável que guarda o endereço de uma função, usada para passar critérios |
| **Include guard** | Trio `#ifndef`, `#define` e `#endif` que evita inclusão duplicada de um cabeçalho |

---

## ✅ Conferências Realizadas

O código foi compilado e executado em cópias do repositório durante a escrita deste README, com `gcc 13` e os verificadores de memória AddressSanitizer, UBSan e LeakSanitizer. Essas conferências não fazem parte do repositório.

| 🔍 O que foi conferido | 📋 Resultado |
|---|---|
| Compilação dos 92 programas com `-Wall -Wextra` | 76 sem aviso, 15 com avisos e 1 com erro, o exemplo 2 da aula 3, que redeclara uma variável para ilustrar a sintaxe |
| Exercícios das aulas 6 a 10 | 9 arquivos contêm só os `#include`, esqueletos prontos para as próximas resoluções |
| Fatorial e somatória (aula 8) | `f(4)` devolve 24 e a somatória devolve 10 para 4 e -10 para -4 |
| Junção de vetores (aula 8) | As entradas `4 3 2 1` e `8 7 6 5` resultam em `1, 2, 3, 4, 5, 6, 7, 8` |
| Vetor dinâmico (aula 9) | Cresce corretamente com `realloc` e termina sem vazamentos |
| Árvore binária (aula 10) | Com um `main` de teste e os nomes corrigidos, a inserção de `50 30 70 20 40 60 80 30` gera a saída em ordem `20 30 30 40 50 60 70 80`, e a busca acha o 60 e não acha o 65 |
| PBL 04 | O relatório marca aprovados e reprovados corretamente com a regra da nota 7 |
| PBL 05 | A entrada `aabaaaca` devolve 5 |
| PBL 08 | Ordena as 10 pessoas por código e por nome |
| PBL 10 | Ordena por código e por altura, com desempate pelo código, sem erros de memória nem vazamentos |
| Estudo, `P3` | A liberação não recursiva da lista termina sem vazamentos |
| Armadilhas da seção anterior | Todas foram reproduzidas, incluindo o estouro de pilha, o laço infinito, o vazamento e a troca incompleta |

---

## 📁 Estrutura do Repositório

```text
Programacao_Imperativa_C/
├── .vscode/
│   └── tasks.json                        # Tarefas de compilação com cl.exe
├── aula_1/
│   ├── Exemplos/                         # Tipos e variáveis, #define e const
│   └── PBL_01/                           # Primeiro exercício
├── aula_2/
│   ├── enum/ e const/                    # Enumerações e constantes
│   └── Exercicio_1 a Exercicio_7/        # Laços, calculadora, série harmônica, fatorial
├── aula_3/
│   ├── exemplos/ (4)                     # Ponteiros e vetores
│   └── exercicios/ (8)                   # Palíndromo, busca, qsort, desvio padrão
├── aula_4/
│   └── aula/ (10 exemplos)               # Structs, funções e compilação separada
├── aula_5/
│   ├── aula/ (10 exemplos)               # Strings e ponteiros
│   └── exercicios/ (5)                   # Conjuntos de caracteres e DNA
├── aula_6/                               # Operações com bits
├── aula_7/                               # Arquivos de texto
├── aula_8/                               # Recursão e intercalação
├── aula_9/
│   ├── aula/                             # Vetor dinâmico, lista e struct
│   └── exercicios/
├── aula_10/                              # Árvore binária de busca
├── Revisao/                              # Struct Veiculo, snprintf e const
├── Estudo/
│   ├── P1/                               # Texto e binário
│   ├── P2/                               # Escrita binária de vetor
│   └── P3/                               # Liberação não recursiva de lista
├── PBLs/
│   ├── PBL_01/                           # Fundamentos e desafio SBC
│   ├── PBL_02/                           # Problema no estilo Maratona SBC
│   ├── PBL_04/                           # Sistema acadêmico modular (Tipos e Funcoes)
│   ├── PBL_05/                           # Grupos de caracteres
│   ├── PBL_08/                           # Merge sort com familia.txt
│   └── PBL-10/                           # Árvores de indexação com familia.txt
└── README.md
```

---

## 🚀 Como Executar

Cada programa é independente, e os comandos abaixo valem para o **GCC** em Linux, macOS ou Windows (MinGW).

```bash
git clone https://github.com/ViniNovack/Programacao_Imperativa_C.git
cd Programacao_Imperativa_C/aula_8/aula/exemplo_1

gcc -Wall -Wextra -std=c11 -g3 exemplo_1.c -o exemplo
./exemplo
```

Alguns casos pedem atenção especial.

- **Programas que usam `math.h`** (como `sin`, `cos`, `pow` e `sqrt`) precisam do `#include <math.h>` e, no GCC, da opção `-lm` ao final do comando.
- **Programas com mais de um arquivo**, como o exemplo 10 da aula 4, recebem todos os `.c` no comando, por exemplo `gcc main.c main2.c -o exemplo`.
- **O PBL 04** inclui os cabeçalhos de `Tipos` e `Funcoes` por caminho relativo, então deve ser compilado de dentro da pasta `PBL_04`, com `gcc Sistema_Academico.c -o sistema`.
- **Programas que leem arquivos**, como os PBLs 08 e 10, procuram `familia.txt` na pasta de execução, então devem ser rodados de dentro da pasta correspondente. O PBL 10 também aceita o caminho do arquivo como argumento.
- **Programas que leem do teclado** esperam os valores na ordem do enunciado, e é possível alimentá-los por redirecionamento, como `printf "8\naabaaaca\n" | ./pbl_05`.

No **VS Code**, a tarefa de compilação padrão (`Ctrl + Shift + B`) usa o compilador `cl.exe` da Microsoft, que precisa ser aberto a partir do *Developer Command Prompt for Visual Studio*. O comando equivalente é `cl /Zi /EHsc /nologo /Fe:programa.exe arquivo.c`.

---

## ⏳ Evolução do Projeto

O histórico de commits mostra o ritmo do semestre, com um conceito novo a cada poucas semanas.

| 📅 Data | 🚩 Marco |
|---|---|
| 06/08/2026 | Primeiro commit e aula 1, tipos e constantes |
| 20 a 25/08/2026 | Aula 2, controle de fluxo com `enum` e `switch` |
| 27/08 a 02/09/2026 | Aula 3, ponteiros e vetores |
| 03 a 07/09/2026 | Aula 4, structs e funções, com os PBLs 01, 02 e 04 |
| 10/09/2026 | Aula 5, strings, e PBL 05 em 13/09 |
| 24/09 a 06/10/2026 | Revisão dos conceitos |
| 08 a 19/10/2026 | Aulas 6 e 7, bits e arquivos |
| 15/10/2026 | Aula 8, recursão |
| 22 a 26/10/2026 | Aula 9, memória dinâmica e listas, e PBL 08 |
| 29 e 30/10/2026 | Aula 10, árvores binárias, e PBL 10 |
| 10 e 11/11/2026 | Pasta Estudo, com os exercícios no formato de prova |

---

## 👥 Autor

<div align="center">

<table>
  <tr>
    <td align="center">
      <a href="https://github.com/ViniNovack">
        <img src="https://github.com/ViniNovack.png" width="100px" style="border-radius: 50%;" alt="ViniNovack"/>
        <br/>
        <sub><b>Vinícius Jimenez Novack</b></sub>
      </a>
      <br/>
      <a href="https://github.com/ViniNovack">
        <img src="https://img.shields.io/badge/ViniNovack-181717?style=flat-square&logo=github&logoColor=white"/>
      </a>
    </td>
  </tr>
</table>

*Feito com muita dedicação ⚙️*

</div>

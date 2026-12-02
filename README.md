# java-code-interview: módulo 0 (setup e fundamentos)

Primeiro módulo de uma trilha de estudo de **Java**. O nome do repositório indica o objetivo de longo prazo, a preparação para entrevistas técnicas. Este módulo cobre o **ambiente** (projeto criado no IntelliJ IDEA) e os **fundamentos da linguagem**: variáveis, operadores e condicionais.

Cada arquivo é um programa independente, com seu próprio `main`, pensado para ser lido e executado isoladamente.

---

## Conteúdo

| Arquivo | Conceito | O que o programa faz |
|---|---|---|
| [`Main.java`](src/Main.java) | Verificação do ambiente | Modelo gerado pelo IntelliJ: imprime uma saudação e um laço de 1 a 5, usado para testar execução e depuração |
| [`OlaJava.java`](src/OlaJava.java) | Primeiro programa | Imprime uma frase com `System.out.println` |
| [`VariaveisBasicas.java`](src/VariaveisBasicas.java) | Variáveis e tipos primitivos | Declara `String`, `int` e `double` e monta uma frase por concatenação |
| [`OperadoresBasicos.java`](src/OperadoresBasicos.java) | Operadores aritméticos | Aplica `+`, `-`, `*`, `/` e `%` sobre dois inteiros |
| [`CondicionaisBasicas.java`](src/CondicionaisBasicas.java) | Estrutura `if / else` | Decide se um número é par ou ímpar com o operador `%` |

## Os conceitos em detalhe

### Variáveis e tipos (`VariaveisBasicas`)

```java
String nome = "Vinicius França";
int idade = 24;
double altura = 1.77;
System.out.println("O Candidato: " + nome + " Tem " + idade + " Anos ...");
```

Java é **fortemente tipado**: toda variável tem um tipo declarado. `int` guarda inteiros, `double` guarda decimais de ponto flutuante e `String` guarda texto (um objeto, não um tipo primitivo). O operador `+` concatena texto com os valores.

### Operadores (`OperadoresBasicos`)

Com `a = 10` e `b = 4`:

| Expressão | Resultado | Observação |
|---|---|---|
| `a + b` | `14` | soma |
| `a - b` | `6` | subtração |
| `a * b` | `40` | multiplicação |
| `a / b` | `2` | **divisão inteira**: entre dois `int`, a parte decimal é descartada |
| `a % b` | `2` | resto da divisão |

O ponto que mais pega iniciantes é a divisão `10 / 4`: o resultado é `2`, não `2,5`. Para obter `2,5`, pelo menos um operando precisa ser `double`.

### Condicionais (`CondicionaisBasicas`)

```java
if (numero % 2 == 0) {
    System.out.println("Par");
} else {
    System.out.println("Impar");
}
```

Um número é par quando o resto da divisão por 2 é zero. É um exercício clássico de entrevista e uma boa porta de entrada para o uso do `%`.

## Como rodar

**Pré-requisito:** um JDK recente instalado. Nenhum recurso moderno da linguagem é usado.

**Pelo IntelliJ IDEA:** abra a pasta como projeto e execute o `main` do arquivo desejado.

**Pelo terminal:**

```bash
javac -d out src/*.java
java -cp out OlaJava
java -cp out VariaveisBasicas
java -cp out OperadoresBasicos
java -cp out CondicionaisBasicas
```

## Organização

```
java-code-interview/
├── modulo-0-setup.iml     # configuração do módulo no IntelliJ
└── src/
    ├── Main.java
    ├── OlaJava.java
    ├── VariaveisBasicas.java
    ├── OperadoresBasicos.java
    └── CondicionaisBasicas.java
```

Todos os arquivos ficam no pacote padrão (sem `package`), o que simplifica o início. Em projetos maiores, o passo seguinte é organizar o código em pacotes, como nos repositórios [Inheritance](https://github.com/VFSVINI/Inheritance) e [OnePiece](https://github.com/VFSVINI/OnePiece).

## Próximos módulos naturais

Laços (`for`, `while`), arrays e coleções (`ArrayList`, `Map`), métodos, orientação a objetos e, por fim, os problemas clássicos de lógica cobrados em entrevistas.

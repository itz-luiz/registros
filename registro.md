# 30/04 - Capítulos 9.3 e 9.4

* Sobrecarga: Possui o mesmo nome dentro do mesmo ambiente de referenciamento.

```c++
int quad(int x);
double quad(double x);
```

* Subprograma genérico: Pode ser aplicado em tipos diferentes de dados.

```c++
template <T>
T qua(T x);
```

```c
#define MAX(x , y) ((x) > (y) ? (y) : (x))
```

* Fechamento: Subprogramas aninhados[1] + referenciamento.

* Locais: Variáveis definidas pelo subprograma.

## Observações

[1] Prática de colocar uma estrutura de controle, bloco de função ou código, dentro de uma outra de mesma função

`Ex:`
```c
if(condição) {
    if(condição 2){
        ...
    }
}
```

<br></br>

# 05/05 - Capítulo 9.5

* In mode: O parâmetro formal recebe o dado do parâmetro real correspondente.
<center>
    <img src="img/in-mode.png">
</center>

* Out mode: O parâmetro formal transmite o valor para o parâmetro real

<center>
    <img src="img/out-mode.png">
</center>

* Inout mode: In mode e out mode

<center>
    <img src="img/inout-mode.png">
</center>

`Ex:`
```c
void f1(int a);
void f2(int* out);
void f3(int* inout);
```

* Modelos: Ou o valor é copiado, ou o acesso é fornecido.

* Passagem por valor: O valor do parâmetro real é utilizado para instanciar o parâmetro formal.

\+ Rápido\
\- Memória

* Passagem por resultado: Nenhum valor é passado para o subpograma. O valor é transmitido através do parâmetro formal antes do fim da chamada.

```c#
void Fixer(out int x, out int y) {
    x = 17;
    y = 35;
}
// ...
f.Fixer(out a, out a);
```

\+ Rápido\
\- Memória

* Passagem de valor-resultado: Combinação da passagem por valor e por resultado.

* Passagem por referência: Transmite o endereço/acesso à variável real

\+ Não há duplicação de memória e rápido\
\- Confiabilidade

* Passagem por nome: O parâmetro formal é "textualmente" substituído pelo real no corpo do subprograma.

```c
#define MAX(x , y) ((x) > (y) ? (y) : (x))
```

```c
result = sub1(1);
```

```c
double sin(x);
    double x;
    {...}
```
```c
double sin(double x) {
    ...
}
```

<br></br>

# 07/05 - Capítulos 9.6 - 9.9

```c
float (*pfun)(float, int);
void qsort(void* v, size_t n, size_t b, int(*cmp)(void*, void*));
```

```javascript
function sub1() {
    var x;
    
    function sub2() {
        alert(x);
    }
    
    function sub3() {
        var x = 3;
        sub4(sub2);
    }

    function sub4(sub x) {
        var x = 4;
        subX();
    }

    x = 1; sub3();
}
```

* Shallow: O ambiente de referenciamento da declaração de quem chamou.\
sub2 &larr; sub4 &rArr; x = 4

* Deep: O ambiente de referenciamento do subprograma.\
sub2 &larr; sub1 &rArr; x = 1

* ad hoc: O ambiente de referenciamento de quando foi parâmetro real.\
sub2 &larr; sub3 &rArr; x = 3
___
* Shallow não é "interessante" para escopo estático com aninhamento de funções.

```c
int myfun2(int, int);
int (*pfun2)(int, int);

pfun2 = myfun2; // pfun2(1, 2);
```
&rarr; Passagem sempre in mode

* Sobrecarga: Tem o mesmo nome que um outro subprograma.\
&rarr; Deve ter protocolo distinto: mesmo nome, mas ordem, #, tipos dos parâmetros diferentes, retornos diferentes, etc.\
&rarr; Coerção dos parâmetros pode prejudicar a resolução da ambiguidade.

```c++
int pow(double x);
int pow(int x);
// ...
int x = pow(2);
```

<br></br>

# 12/05 - Capítulo 9.10

* Subprograma polimórfico: Usa parâmetros de diferentes tipos em ativações diferentes.

    * Ad hoc &equiv; Sobrecarga
    * Subtipo: Variável do tipo T pode acessar qualquer objeto T ou outro tipo derivado.
    * Paramétrico: Parâmetros genéricos que esão utilizados para descrever os tipos dos parâmetros.

    ```c++
    template <class Type>
    Type max(Type first, Type second) {
        return first > second ? first : second;
    }
    ```

    ```c
    #define MAX(first, second) ((first) > (second) ? (first) : (second));
    ```
    
    max(x++, y) != MAX(x++, y)
 
    ```python
    def __add__ (self, second):
        return Complex(self.real + second.real, self.imag + second.imag)
    ```

    ```c++
    Complex operator + (Complex &second) {
        return Complex(real + second.real, imag + second.imag);
    }
    ```
<br>

* Closure (Fechamento): Subprograma e ambiente de referenciamento onde foi definido.

```javascript
function makeAdder(x) {
    return function(y) { return x + y; }
}

var add10 = makeAdder(10);
var add5 = makeAdder(5);
```

add10(20) = 30\
add5(20) = 25

* Corrotinas: Unidade simétrica de controle. Pode possuir vários pontos de entrada, que são controladas pela corrotinas.

```
sub col1() {
    ...
    resume co2();
    ...
    resume co3();
    ...
}
```
&emsp; &emsp; Deve manter o histórico das ativações, e variáveis locais devem ser estáticas.

<center>
    <img src="img/corrotina-1.png">
</center>

<center>
    <img src="img/corrotina-2.png">
</center>

<br></br>

# 19/05 - Capítulo 11

* Abstração: Representação "mínima" de uma entidade.

* Processo: Provê uma forma de especificar um processo, sem descrever os detalhes.

* Tipo Abstrato de Dados (TAD): Fechamento que inclui a representação de um tipo específico de dados, e os subprogramas que o manipulam (ex: Objeto).

* Usuário
    1. Permitir "esconder" variáveis declaradas
    2. Manipular os objetos do tipo

* Getters & Setters
    1. Manuntenibilidade
    2. Imposição de requisitos (setter)
    3. Read-only (getters)

* "Esconder" em C++: private, protected != public

* Funções: Construtor e Destrutor

```c++
class Stack {
    private:
        int n;
        ...
    public:
        stack() { ... }
        ~stack() { ... }
        ...
}
```
```c++
template <typenmae T>
class Stack {
    private:
        T* ptr;
        int n;
    ...
}
```
Exemplo em C :
```h
struct Stack {
    ...
}

struct Stack; // .h
```
```c
struct Stack {
    ...
}; // .c
```

```c++
namespace ift {
    class Image {
        private:
            int x, y, z;
        
        public:
            Image(int l, int a, int p);
            ~Image();
            ...
    }
}

// using namespace ift;\
// ~~ift::~~ Image img(5,5,1);
```

<br></br>

# 21/05 - Capítulo 12.1 - 12.3

* Orientação a objetods: TADs, Herança e Amarração dinâmica.

* Sem herança:
    1. TADs são independentes
    2. Modificações são necessárias

* Com herança: TAD pode acessar os dados e funcionalidades de outros tipos e modificá-los.

* Objetos em POO = classe Instância da TAD = Objeto

* Comunicação é feita por mensagem &ne; chamada de subprograma

* Filha &ne; Pai
    1. Classe filha tem mais métodos / atributos que o pai
    2. Classe filha pode modificar o comportamento dos métodos (Sobrescrita)
    3. Classe pai define atributos privados

* Dois tipo de variáveis e de métodos:
    * Variáveis: Instância e classe

```java
class Pilha {
    private int n;

    public Pilha(int tam) {
        n = tam;
    }
}
```

* Métodos: Instância e classe.

* Herança Simples: A subclasse herda de uma única classe.

* Herança Composta: A subclasse herda de mais de uma classe.

```java
Professor p = new Pessoa();
```

* Método abstrato e classe abstrata.

* Princípio da substituição: A linguagem permite trocar a variável por uma ancestral sem afetar o comportamento.

<br></br>

# 26/05 - Capítulo 13

* Concorrência:
    1. Instrução
    2. Declaração
    3. Unidade
    4. Programa

* Eficiência e portabilidade.

* Escalável: A velocidade cresce a medida que mais processadores estiverem disponíveis.

* Concorrência física: Se tem mais de um processador &rarr; unidades podem executar simultaneamente.

* Concorrência lógica: Troca de execuções em um único processador.

* Multithread: Programa possui mais de uma thread de controle.

<br>

<center>
    <img src="img/fork-join.png">
</center>

<br>

```c
// build-essentials -lgomp
#pragma omp parallel for
    for(int i=0; i < 10; i++) {
        printf("%d\n", i);
    }
```

* Razões:
    1. Eficiência
    2. Speed up
    3. Nova perspectiva
    4. Distribuída

* Tarefa: Unidade de programa que pode estar em concorrência com outras unidades (ex: processo).

* Funções servem como tarefas, que são executadas por threads.

* Tarefa vs subprograma:
    1. Chamada
    2. Espera
    3. Retorno

* Heavyweight: Executa em seu próprio endereçamento\
Lightweight: Executa em um endereço compartilhado

* Tarefas disjuntas: Não há comunicação ou interferência entre elas.

* Sincronização: Controla a ordem de execução das tarefas.
    * Cooperação: A espera B para ser executada.
    * Competição: A e B competem por um recurso.

* Produtor & Consumidor

<center>
    <img src="img/produtor-consumidor.png">
</center>

* Condição de corrida: Duas ou mais tarefas competem pelo acesso ao recurso compartilhado, podendo alterar o comportamento do programa.

<center>
    <img src="img/condicao-corrida.png">
</center>

* Semáforo, Monitor, Mensagem

<br></br>

# 28/05 - Capítulo 14

```c
float div(float a, float b, struct err* msg);

struct err* div(float a, float b, float* res);
struct err* gloabal;
```

* Exceção: Ocorrência de um evento inesperado (positivo ou negativo) detectado ou pelo hardware ou pelo software, e requer uma manipulação especializada.

* Tratamento de exceção: Feito por um gerenciador de exceção quando esta ocorrer.

```c
float div(float a, float b) {
    if(b == 0) goto divzeroerr;
    return a/b;
divzeroerr:
    printf("b é zero!");
    global = ERRO_DIV_ZERO;
    return 0;
}
```

* O lançamento de exceções (throw) permite que a mesma possa ser resolvida em outra unidade, seja estática ou dinâmica.

A throws Excepetion E\
B &rarr; A

```c++
try {
    // código possível de erro
} catch (parametro formal) {
    // Gerenciamento
} catch (parametro formal) {
    // Gerenciamento
}
```

* Programação convencional: O código especifica a ordem de execução (é bem definida).

* Orientação a Eventos: Partes do programa são executados em tempos imprevisíveis, geralmente iniciados pela interação do usuário.

* Evento: Notificação de que algo ocorreu, e é gerenciado por um trecho de código em "resposta" ao evento.

```java
ButtonGroup p = new ButtonGroup();
JRadioButton b1 = new JRadioButton();
p.add(b1);
```

<center>
    <img src="img/evento.jpg">
</center>

```java
public class RadioB extends JPanel implements ItemListener {
    private JTextField txt;
    private Font boldFont;
    private JRadioButton bold;
    private ButtonGroup group;

    public RadioB() {
        ...
    }

    public void itemStateChanged(ItemEvent e) {
        if(bold.isSelected()) {
            txt.setFont(boldFont);
        }
    }

    ...
}
```

<br></br>

# 02/06 - Capítulo 15

* Domínio e Imagem

<center>
    <img src="img/dominio-imagem.jpg">
</center>

* A avaliação de funçoes matemáticas é realizada através de recursões e expressões adicionais.

```c
for(int i=0; i<n; i++) sum += i;
...
int fun(int n) {
    return (n == 0) ? 0 : n + fun(n-1);
}
```

* Como nao possuem efeitos colaterais e não dependem de valores externos, a função garante a mesma saída.

* Não existe o conceito de variáveis na matemática e em linguagem funcional pura.

* Notação Lambda

<center>
    <img src="img/notacao-lambda.png">
</center>

* Fornece um meio de definir funções anônimas.

* Expressão lambda: especifica os parâmetros e o mapeamento da função.

Lambda Calculus
> &lambda;(x) x * x * x\
> (&lambda;(x) x * x * x) (2)

* Fornece um meio para especificar funções, como aplica-lás e recursão.

* Função de primeira ordem: Função que recebe uma ou mais funções em parâmetros, ou provê uma função como resultado.\
Ex: Composição

> (&lambda;(f, g, x)(f(g(x)))) (a, b, 2) &rarr; (a * b (2))\
> (&lambda;(x) x * x)(2, 4) &rarr; (4, 16)

* Lazy e Early evaluation

```Haskell
fact n
    | n == 0 = 1
    | n == 1 = 1
    | n > 1 = n + fact(n-1)
```
```Haskell
foo [] = []
foo (h:t) = foo[b | b <- t, b < h]
            ++ [h] ++
            foo[b | b <- t, b < h]
```

<br></br>

# 09/06 - Capítulo 16

* Paradigma lógico (ou declarativo): Utiliza da forma de lógica simbólica como meio de programação.

* Cálculo de Predicados:
    * Predicado: Declaração lógica que pode ser verdadeiro ou falso.
    
    * Lógica simbólica: Representar proposições, relações entre proposições e como inferir proposições.
    
    * Proposições:
        1. Atômica
        2. Composta

    > man(jake)\
    > like(bob, steak)\
    > f(x,y) :- man(x), like(x,y)
    
    * Operadores:
        * Negação: &not; ! &sim;
        * Conjunção: &wedge; && $\cap$
        * Disjunção: &vee; || $\cup$
        * Equivalência: &equiv;
        * Implicação (condicional): &rarr; &larr; &sup; &sub;

    * Quantificadores:
        1. Universal (&forall;)
        2. Existencial (&exist;)

    * Forma clausal:\
    &emsp; A1 &wedge; A2 &wedge; A3 &wedge; ... An &rarr; B1 &vee; B2 &vee; B3 &vee; ... Bn\
    &emsp; antecedente &rarr; consequência

    * Resolução\
    &emsp; parent(bob, jake) &rarr; father(bob, jake) &vee; mother(bob, jake)\
    &emsp; father(bob, jake) &wedge; father(jake, fred) &rarr; grandfather(bob, fred)\
    &there4;
    &emsp; parent(bob, jake) &wedge; father(jake, fred) &rarr; mother(bob, jake) &vee; grandfather(bob, fred)

    * Refutação completa: Habilidade em detectar inconsistências em um conjunto de proposições.

    * Cláusula de Horn:
        1. Possui uma proposição atômica como antecedente
        2. O antecedente é vazio\
    likes(bob, trout) &larr; likes(bob, fish) &wedge; fish(trout)\
    father(bob, jake)

    * Linguagens imperativas e funcionais\
    $\hookrightarrow$ O que deve ser feito e como\
    Paradigma lógico\
    $\hookrightarrow$ O que quer descobrir
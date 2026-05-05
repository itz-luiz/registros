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

<br>

# 05/05 - Capítulo 9.5

* In mode: O parâmetro formal recebe o dado do parâmetro real correspondente.

![img](img/in-mode.png)

* Out mode: O parâmetro formal transmite o valor para o parâmetro real

![img](img/out-mode.png)

* Inout mode: In mode e out mode

![img](img/inout-mode.png)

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
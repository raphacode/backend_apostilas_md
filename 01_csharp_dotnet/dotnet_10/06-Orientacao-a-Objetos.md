# Capítulo 6 — Orientação a Objetos (Completo)

> 🧭 **Navegação:** [⬅ Anterior](05-Colecoes-Array-List-IEnumerable.md) · [📚 Índice](00-Index.md) · [Próximo ➡](07-Modificadores-e-Static.md)
> <br>Anterior: _Capítulo 5 — Coleções: Arrays, List e IEnumerable_
> <br>Próximo: _Capítulo 7 — Modificadores de Acesso e static_

## Sumário do capítulo

_Clique em qualquer item para ir direto à seção. Em cada seção há um link “Voltar ao sumário”._

- [6.1 O que é Orientação a Objetos?](#61-o-que-é-orientação-a-objetos)
  - [6.1.1 Vantagens da OO](#611-vantagens-da-oo)
- [6.2 Classes e Objetos](#62-classes-e-objetos)
  - [6.2.1 Classe = molde / planta](#621-classe--molde--planta)
  - [6.2.2 Objeto = instância / casa construída](#622-objeto--instância--casa-construída)
  - [6.2.3 Exemplo](#623-exemplo)
- [6.3 Atributos (campos e propriedades)](#63-atributos-campos-e-propriedades)
  - [6.3.1 Campos (fields)](#631-campos-fields)
  - [6.3.2 Propriedades (properties) — o jeito "C#"](#632-propriedades-properties--o-jeito-c)
  - [6.3.3 Por que propriedades em vez de campos?](#633-por-que-propriedades-em-vez-de-campos)
  - [6.3.4 Propriedade só de leitura](#634-propriedade-só-de-leitura)
- [6.4 Métodos](#64-métodos)
  - [6.4.1 `this`](#641-this)
- [6.5 Construtores](#65-construtores)
  - [6.5.1 Regras de construtores](#651-regras-de-construtores)
- [6.6 Encapsulamento](#66-encapsulamento)
  - [6.6.1 Analogia](#661-analogia)
  - [6.6.2 Em código](#662-em-código)
- [6.7 Herança](#67-herança)
  - [6.7.1 Quando faz sentido?](#671-quando-faz-sentido)
  - [6.7.2 Sintaxe](#672-sintaxe)
  - [6.7.3 Vocabulário](#673-vocabulário)
  - [6.7.4 Construtor com herança](#674-construtor-com-herança)
  - [6.7.5 Cuidado com herança](#675-cuidado-com-herança)
- [6.8 Polimorfismo](#68-polimorfismo)
  - [6.8.1 Sobrescrita de métodos (`virtual` / `override`)](#681-sobrescrita-de-métodos-virtual--override)
  - [6.8.2 Onde está a mágica?](#682-onde-está-a-mágica)
  - [6.8.3 Por que isso é genial?](#683-por-que-isso-é-genial)
- [6.9 Abstração](#69-abstração)
  - [6.9.1 Em código](#691-em-código)
  - [6.9.2 Em uma frase](#692-em-uma-frase)
- [6.10 Os 4 pilares da OO (revisão visual)](#610-os-4-pilares-da-oo-revisão-visual)
- [6.11 Exemplo completo](#611-exemplo-completo)
- [6.12 Resumo do capítulo](#612-resumo-do-capítulo)
- [6.13 Exercícios](#613-exercícios)


> "Programar é modelar a realidade." Orientação a Objetos (OO) é a forma mais usada no mundo de **organizar essa modelagem**. Este capítulo é o coração da apostila — leia com calma, releia se precisar.

---

## 6.1 O que é Orientação a Objetos?

[⬆ Voltar ao sumário](#sumário-do-capítulo)

Imagine que você quer criar um sistema para uma **escola**. Nesse sistema existem:

- **Alunos** (com nome, idade, matrícula).
- **Professores** (com nome, matéria que leciona).
- **Disciplinas** (com nome, carga horária).

Cada um deles tem **dados** (atributos) e **comportamentos** (ações). Aluno **estuda**, professor **dá aula**, disciplina **gera notas**.

A **Orientação a Objetos** é uma forma de programar onde a gente **modela esses elementos do mundo real como "objetos"** dentro do código, com seus dados e comportamentos juntos, em **classes**.

### 6.1.1 Vantagens da OO

- **Organização**: cada coisa tem seu lugar.
- **Reutilização**: você cria uma classe e usa em vários lugares.
- **Facilidade de manutenção**: mudou uma regra de negócio? Você sabe exatamente onde mexer.
- **Modela o mundo real** de forma intuitiva.

---

## 6.2 Classes e Objetos

[⬆ Voltar ao sumário](#sumário-do-capítulo)

### 6.2.1 Classe = molde / planta

Uma **classe** é uma **definição abstrata**. É como a **planta de uma casa**: descreve o que tem na casa, mas não é a casa em si.

### 6.2.2 Objeto = instância / casa construída

Um **objeto** é uma **instância** dessa classe. É a **casa real**, construída a partir da planta.

### 6.2.3 Exemplo

```csharp
public class Aluno
{
    public string Nome;
    public int Idade;

    public void Estudar()
    {
        Console.WriteLine($"{Nome} está estudando.");
    }
}
```

Isso é **a classe** `Aluno`. Não há nenhum aluno ainda — só uma definição.

Agora vamos **criar um objeto** (instanciar):

```csharp
Aluno maria = new Aluno();
maria.Nome = "Maria";
maria.Idade = 20;
maria.Estudar(); // "Maria está estudando."

Aluno joao = new Aluno();
joao.Nome = "João";
joao.Idade = 22;
joao.Estudar(); // "João está estudando."
```

`maria` e `joao` são **objetos diferentes**, criados a partir da **mesma classe**.

> A palavra **`new`** é o que cria um novo objeto na memória.

---

## 6.3 Atributos (campos e propriedades)

[⬆ Voltar ao sumário](#sumário-do-capítulo)

**Atributos** são os **dados** que um objeto guarda.

### 6.3.1 Campos (fields)

Forma simples e direta:

```csharp
public class Aluno
{
    public string Nome;
    public int Idade;
}
```

### 6.3.2 Propriedades (properties) — o jeito "C#"

Em C#, é **muito mais comum** usar **propriedades** em vez de campos públicos. Propriedades parecem campos, mas permitem **controlar leitura e escrita**:

```csharp
public class Aluno
{
    public string Nome { get; set; }
    public int Idade { get; set; }
}
```

`{ get; set; }` é uma propriedade automática:
- `get` = pode ler.
- `set` = pode escrever.

Você usa **igual a um campo**:

```csharp
Aluno maria = new Aluno();
maria.Nome = "Maria";        // chama o set
Console.WriteLine(maria.Nome); // chama o get
```

### 6.3.3 Por que propriedades em vez de campos?

Porque você pode **adicionar lógica** depois, sem quebrar quem usa a classe:

```csharp
public class Aluno
{
    private string _nome;

    public string Nome
    {
        get { return _nome; }
        set
        {
            if (string.IsNullOrWhiteSpace(value))
                throw new ArgumentException("Nome não pode ser vazio");
            _nome = value;
        }
    }
}
```

Agora a classe **valida** o nome ao definir.

### 6.3.4 Propriedade só de leitura

```csharp
public string Codigo { get; }
```

Só pode ser definida no construtor. Depois, ninguém modifica.

---

## 6.4 Métodos

[⬆ Voltar ao sumário](#sumário-do-capítulo)

**Métodos** são os **comportamentos** do objeto.

```csharp
public class Aluno
{
    public string Nome { get; set; }
    public List<double> Notas { get; set; } = new List<double>();

    public double CalcularMedia()
    {
        if (Notas.Count == 0) return 0;

        double soma = 0;
        foreach (double nota in Notas)
            soma += nota;

        return soma / Notas.Count;
    }

    public bool EstaAprovado()
    {
        return CalcularMedia() >= 7;
    }
}
```

Uso:

```csharp
Aluno aluno = new Aluno { Nome = "Maria" };
aluno.Notas.Add(8);
aluno.Notas.Add(7.5);
aluno.Notas.Add(9);

Console.WriteLine(aluno.CalcularMedia());   // 8.16
Console.WriteLine(aluno.EstaAprovado());    // true
```

> A sintaxe `new Aluno { Nome = "Maria" }` é o **inicializador de objeto** — atribui propriedades já na criação.

### 6.4.1 `this`

Dentro de um método ou propriedade, `this` significa "**este objeto**". Útil quando há ambiguidade:

```csharp
public class Aluno
{
    public string Nome { get; set; }

    public void DefinirNome(string nome)
    {
        this.Nome = nome; // o "this." deixa claro qual é qual
    }
}
```

---

## 6.5 Construtores

[⬆ Voltar ao sumário](#sumário-do-capítulo)

**Construtor** é um método especial que executa **quando o objeto é criado** (no `new`). Serve para inicializar o objeto.

```csharp
public class Aluno
{
    public string Nome { get; set; }
    public int Idade { get; set; }

    // Construtor
    public Aluno(string nome, int idade)
    {
        Nome = nome;
        Idade = idade;
    }
}

// Uso:
Aluno maria = new Aluno("Maria", 20);
```

### 6.5.1 Regras de construtores

- Tem o **mesmo nome da classe**.
- **Não tem tipo de retorno** (nem `void`).
- Pode ter **vários** (sobrecarga):

```csharp
public Aluno() { }                            // sem parâmetros
public Aluno(string nome) { Nome = nome; }    // só nome
public Aluno(string nome, int idade)          // ambos
{
    Nome = nome;
    Idade = idade;
}
```

Se você **não declarar nenhum** construtor, o C# cria automaticamente um construtor vazio.

---

## 6.6 Encapsulamento

[⬆ Voltar ao sumário](#sumário-do-capítulo)

**Encapsulamento** é o pilar mais importante da OO. Significa: **esconder os detalhes internos** e **expor apenas o necessário**.

### 6.6.1 Analogia

Pense num **carro**. Você usa o **volante**, o **acelerador** e o **freio** (a "interface" do carro). Você **não precisa saber** como funciona o motor, a injeção eletrônica, o ABS. Tudo isso está **encapsulado**.

Se a Volkswagen mudar o motor amanhã, **você dirige igual**. Porque o que está exposto (interface) não mudou.

### 6.6.2 Em código

❌ **Sem encapsulamento** (ruim):

```csharp
public class ContaBancaria
{
    public double Saldo;  // qualquer um pode mexer livremente
}

ContaBancaria conta = new ContaBancaria();
conta.Saldo = -1_000_000; // OPA! Saldo negativo? Que absurdo.
```

✅ **Com encapsulamento** (bom):

```csharp
public class ContaBancaria
{
    public double Saldo { get; private set; }  // ler todo mundo, escrever só a classe

    public void Depositar(double valor)
    {
        if (valor <= 0)
            throw new ArgumentException("Valor deve ser positivo");
        Saldo += valor;
    }

    public void Sacar(double valor)
    {
        if (valor <= 0)
            throw new ArgumentException("Valor deve ser positivo");
        if (valor > Saldo)
            throw new InvalidOperationException("Saldo insuficiente");
        Saldo -= valor;
    }
}
```

Agora **ninguém consegue colocar saldo inválido**. A classe controla seu próprio estado.

> **Regra de ouro:** atributos quase sempre `private` (ou `private set`). Métodos públicos são a "interface" da classe.

---

## 6.7 Herança

[⬆ Voltar ao sumário](#sumário-do-capítulo)

**Herança** permite criar uma classe que **herda** características de outra.

### 6.7.1 Quando faz sentido?

Quando uma classe é **um tipo específico** de outra. Pense em "**é um/uma**":

- Cachorro **é um** Animal.
- Carro **é um** Veículo.
- Gerente **é um** Funcionário.

### 6.7.2 Sintaxe

```csharp
public class Animal
{
    public string Nome { get; set; }

    public void Comer()
    {
        Console.WriteLine($"{Nome} está comendo.");
    }
}

public class Cachorro : Animal   // Cachorro herda de Animal
{
    public void Latir()
    {
        Console.WriteLine($"{Nome} está latindo!");
    }
}
```

Uso:

```csharp
Cachorro rex = new Cachorro();
rex.Nome = "Rex";  // herdado de Animal
rex.Comer();       // herdado
rex.Latir();       // próprio
```

### 6.7.3 Vocabulário

- **Classe base** (ou **superclasse**): a "pai" — `Animal`.
- **Classe derivada** (ou **subclasse**): a "filha" — `Cachorro`.

### 6.7.4 Construtor com herança

A classe filha precisa "**chamar**" o construtor do pai com `base`:

```csharp
public class Animal
{
    public string Nome { get; set; }

    public Animal(string nome)
    {
        Nome = nome;
    }
}

public class Cachorro : Animal
{
    public string Raca { get; set; }

    public Cachorro(string nome, string raca) : base(nome)
    {
        Raca = raca;
    }
}
```

### 6.7.5 Cuidado com herança

Herança é **poderosa, mas perigosa**. Use **só quando for "é um/uma" de verdade**. Se for só "tem um/uma", use **composição** (um atributo do tipo da outra classe).

> **Regra prática:** prefira composição a herança.

---

## 6.8 Polimorfismo

[⬆ Voltar ao sumário](#sumário-do-capítulo)

**Polimorfismo** = "muitas formas". Significa que **o mesmo método pode se comportar de jeitos diferentes** em classes diferentes.

### 6.8.1 Sobrescrita de métodos (`virtual` / `override`)

Na classe pai, marque o método como `virtual`. Na filha, use `override`:

```csharp
public class Animal
{
    public string Nome { get; set; }

    public virtual void EmitirSom()
    {
        Console.WriteLine("Som genérico");
    }
}

public class Cachorro : Animal
{
    public override void EmitirSom()
    {
        Console.WriteLine("Au au!");
    }
}

public class Gato : Animal
{
    public override void EmitirSom()
    {
        Console.WriteLine("Miau!");
    }
}
```

### 6.8.2 Onde está a mágica?

```csharp
List<Animal> animais = new List<Animal>
{
    new Cachorro { Nome = "Rex" },
    new Gato { Nome = "Mimi" },
    new Cachorro { Nome = "Bob" }
};

foreach (Animal animal in animais)
{
    animal.EmitirSom();
    // Rex: Au au!
    // Mimi: Miau!
    // Bob: Au au!
}
```

A variável é do tipo `Animal`, mas C# chama o método **certo** de acordo com o objeto real. **Isso é polimorfismo.**

### 6.8.3 Por que isso é genial?

Você pode **adicionar um novo animal** (`Vaca`) sem mexer no código que percorre a lista. **O código fica aberto para extensão e fechado para modificação** (princípio aberto/fechado).

---

## 6.9 Abstração

[⬆ Voltar ao sumário](#sumário-do-capítulo)

**Abstração** é o ato de **focar no essencial e ignorar os detalhes**.

### 6.9.1 Em código

Quando você cria uma classe `Pagamento` com método `Pagar()`, não importa **como** ele paga (cartão? Pix? boleto?). O usuário da classe só se importa **que pague**.

A abstração se manifesta em C# de duas formas principais:

- **Classes abstratas** — base que não pode ser instanciada.
- **Interfaces** — contratos puros.

Vamos detalhar ambas no **Capítulo 8**, com calma.

### 6.9.2 Em uma frase

> Abstração = expor **o que** o objeto faz, não **como** ele faz.

---

## 6.10 Os 4 pilares da OO (revisão visual)

[⬆ Voltar ao sumário](#sumário-do-capítulo)

| Pilar              | Em uma frase                                |
| ------------------ | ------------------------------------------- |
| **Encapsulamento** | Esconder os detalhes; expor o necessário.   |
| **Herança**        | Reutilizar código entre classes "parentes". |
| **Polimorfismo**   | Mesmo método, comportamentos diferentes.    |
| **Abstração**      | Focar no essencial; esconder o complexo.    |

Decore esses 4. Você vai ouvir falar deles a vida inteira.

---

## 6.11 Exemplo completo

[⬆ Voltar ao sumário](#sumário-do-capítulo)

```csharp
public class Funcionario
{
    public string Nome { get; set; }
    public double SalarioBase { get; set; }

    public Funcionario(string nome, double salario)
    {
        Nome = nome;
        SalarioBase = salario;
    }

    public virtual double CalcularSalario()
    {
        return SalarioBase;
    }
}

public class Gerente : Funcionario
{
    public double Bonus { get; set; }

    public Gerente(string nome, double salario, double bonus)
        : base(nome, salario)
    {
        Bonus = bonus;
    }

    public override double CalcularSalario()
    {
        return SalarioBase + Bonus;
    }
}

public class Estagiario : Funcionario
{
    public Estagiario(string nome, double salario)
        : base(nome, salario) { }

    public override double CalcularSalario()
    {
        return SalarioBase * 0.5; // estagiário recebe metade
    }
}
```

Uso:

```csharp
List<Funcionario> equipe = new List<Funcionario>
{
    new Gerente("Maria", 5000, 2000),
    new Funcionario("João", 3000),
    new Estagiario("Ana", 2000)
};

foreach (Funcionario f in equipe)
{
    Console.WriteLine($"{f.Nome}: R$ {f.CalcularSalario():F2}");
}
// Maria: R$ 7000.00
// João: R$ 3000.00
// Ana: R$ 1000.00
```

---

## 6.12 Resumo do capítulo

[⬆ Voltar ao sumário](#sumário-do-capítulo)

- **Classe** é o molde; **objeto** é a instância concreta.
- **Atributos** são dados; **métodos** são comportamentos.
- **Propriedades** são a forma C# de expor atributos com controle.
- **Construtor** inicializa o objeto.
- **Encapsulamento** protege o estado interno.
- **Herança** permite reaproveitar código entre classes relacionadas.
- **Polimorfismo** permite que o mesmo método se comporte de jeitos diferentes.
- **Abstração** foca no essencial.

---

## 6.13 Exercícios

[⬆ Voltar ao sumário](#sumário-do-capítulo)

1. Crie uma classe `Pessoa` com `Nome`, `Idade` e um método `Apresentar()`.
2. Crie uma classe `ContaBancaria` com encapsulamento adequado: `Saldo` privado, métodos `Depositar`, `Sacar`, `Transferir`.
3. Crie uma hierarquia: `Veiculo` → `Carro`, `Moto`, `Caminhao`. Cada um com método `Acelerar()` polimórfico.
4. Crie uma classe `Produto` com `Nome` e `Preco`, e uma classe `ProdutoComDesconto : Produto` que sobrescreve a forma de calcular o preço.
5. Modele uma `Turma` que tem uma `List<Aluno>`. Crie métodos `AdicionarAluno`, `MediaDaTurma`, `Aprovados`.

---

➡️ **Próximo capítulo:**[Capítulo 7 — Modificadores de Acesso e `static`](07-Modificadores-e-Static.md)

---
[[1-index|Voltar para o index]]

---

> 🧭 **Navegação:** [⬅ Anterior](05-Colecoes-Array-List-IEnumerable.md) · [📚 Índice](00-Index.md) · [Próximo ➡](07-Modificadores-e-Static.md)
> <br>Anterior: _Capítulo 5 — Coleções: Arrays, List e IEnumerable_
> <br>Próximo: _Capítulo 7 — Modificadores de Acesso e static_

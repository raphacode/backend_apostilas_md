# Capítulo 2 — C# e .NET: Primeiros Passos

> 🧭 **Navegação:** [⬅ Anterior](01-Fundamentos-Programacao-e-Backend.md) · [📚 Índice](00-Index.md) · [Próximo ➡](03-Logica-de-Programacao-com-CSharp.md)
> <br>Anterior: _Capítulo 1 — Fundamentos de Programação e Backend_
> <br>Próximo: _Capítulo 3 — Lógica de Programação com C#_

## Sumário do capítulo

_Clique em qualquer item para ir direto à seção. Em cada seção há um link “Voltar ao sumário”._

- [2.1 As ferramentas que vamos usar](#21-as-ferramentas-que-vamos-usar)
  - [2.1.1 Editores recomendados](#211-editores-recomendados)
- [2.2 Instalando o .NET SDK](#22-instalando-o-net-sdk)
  - [2.2.1 Passo a passo](#221-passo-a-passo)
  - [2.2.2 Verificando a instalação](#222-verificando-a-instalação)
- [2.3 Instalando o Visual Studio Code](#23-instalando-o-visual-studio-code)
- [2.4 Seu primeiro programa: "Olá, mundo!"](#24-seu-primeiro-programa-olá-mundo)
  - [2.4.1 Passo 1: Criar uma pasta](#241-passo-1-criar-uma-pasta)
  - [2.4.2 Passo 2: Abrir o terminal nessa pasta](#242-passo-2-abrir-o-terminal-nessa-pasta)
  - [2.4.3 Passo 3: Criar um projeto C#](#243-passo-3-criar-um-projeto-c)
  - [2.4.4 Passo 4: Olhar o código gerado](#244-passo-4-olhar-o-código-gerado)
  - [2.4.5 Passo 5: Rodar o programa](#245-passo-5-rodar-o-programa)
- [2.5 Entendendo o que aconteceu](#25-entendendo-o-que-aconteceu)
  - [2.5.1 Modifique o programa](#251-modifique-o-programa)
- [2.6 A estrutura "completa" de um programa C#](#26-a-estrutura-completa-de-um-programa-c)
- [2.7 Comentários no código](#27-comentários-no-código)
- [2.8 Lendo dados do usuário](#28-lendo-dados-do-usuário)
  - [2.8.1 Explicando](#281-explicando)
- [2.9 Atalhos úteis no VS Code](#29-atalhos-úteis-no-vs-code)
- [2.10 Estrutura de pastas comum em um projeto](#210-estrutura-de-pastas-comum-em-um-projeto)
  - [2.10.1 O arquivo `.csproj`](#2101-o-arquivo-csproj)
- [2.11 Comandos `dotnet` básicos que você vai usar muito](#211-comandos-dotnet-básicos-que-você-vai-usar-muito)
- [2.12 Resumo do capítulo](#212-resumo-do-capítulo)
- [2.13 Exercícios](#213-exercícios)


> Hora de instalar as ferramentas e escrever seu primeiro programa em C#.

---

## 2.1 As ferramentas que vamos usar

[⬆ Voltar ao sumário](#sumário-do-capítulo)

Para programar em C#, você precisa de **três coisas**:

1. **O .NET SDK** — o "kit de desenvolvedor" que contém o compilador e tudo que precisa para criar projetos C#.
2. **Um editor de código** — um programa para escrever o código.
3. **Um terminal** — uma "tela preta" para dar comandos ao computador.

### 2.1.1 Editores recomendados

- **Visual Studio Code** (gratuito, leve, multiplataforma) — **vamos usar este na apostila**.
- **Visual Studio Community** (mais robusto, gratuito para uso pessoal, só Windows e Mac).
- **JetBrains Rider** (pago, muito bom).

---

## 2.2 Instalando o .NET SDK

[⬆ Voltar ao sumário](#sumário-do-capítulo)

### 2.2.1 Passo a passo

1. Acesse: <https://dotnet.microsoft.com/download>
2. Baixe a versão **.NET 10 (LTS)** ou superior.
3. Instale, clicando em "Avançar" até o fim.

### 2.2.2 Verificando a instalação

Abra um **terminal** (no Windows: pressione `Win + R`, digite `cmd`, Enter) e digite:

```bash
dotnet --version
```

Se aparecer algo como `10.0.100`, deu certo. Se der "comando não reconhecido", reinicie o computador e tente de novo.

---

## 2.3 Instalando o Visual Studio Code

[⬆ Voltar ao sumário](#sumário-do-capítulo)

1. Acesse: <https://code.visualstudio.com/>
2. Baixe e instale.
3. Abra o VS Code.
4. Vá em **Extensions** (ícone de quadradinhos na lateral, ou `Ctrl + Shift + X`).
5. Procure e instale:
   - **C# Dev Kit** (oficial da Microsoft)
   - **C#** (extensão base, geralmente já vem junto)

Pronto. Você está equipado para programar.

---

## 2.4 Seu primeiro programa: "Olá, mundo!"

[⬆ Voltar ao sumário](#sumário-do-capítulo)

Existe uma tradição na programação: o primeiro programa que se escreve em qualquer linguagem nova é o **"Olá, mundo!"**. Vamos respeitar a tradição.

### 2.4.1 Passo 1: Criar uma pasta

Crie uma pasta no seu computador chamada `meus-estudos-csharp`. Dentro dela, crie outra chamada `01-ola-mundo`.

### 2.4.2 Passo 2: Abrir o terminal nessa pasta

No VS Code, abra a pasta `01-ola-mundo` (`File > Open Folder`). Depois, abra o terminal integrado: `Ctrl + '` (crase) ou no menu **Terminal > New Terminal**.

### 2.4.3 Passo 3: Criar um projeto C#

No terminal, digite:

```bash
dotnet new console
```

Isso cria um **projeto de console** (programa de linha de comando). Você verá novos arquivos aparecerem na pasta:

- `Program.cs` — o arquivo de código principal.
- `01-ola-mundo.csproj` — o "manifesto" do projeto.

### 2.4.4 Passo 4: Olhar o código gerado

Abra o `Program.cs`. Você verá algo assim:

```csharp
// See https://aka.ms/new-console-template for more information
Console.WriteLine("Hello, World!");
```

Sim. Só isso. O .NET moderno deixou tudo bem enxuto.

### 2.4.5 Passo 5: Rodar o programa

No terminal:

```bash
dotnet run
```

Você verá:

```
Hello, World!
```

🎉 Parabéns. Você acabou de **executar seu primeiro programa em C#**.

---

## 2.5 Entendendo o que aconteceu

[⬆ Voltar ao sumário](#sumário-do-capítulo)

Vamos analisar a linha:

```csharp
Console.WriteLine("Hello, World!");
```

| Pedaço | O que é |
|---|---|
| `Console` | Uma "ferramenta" pronta do .NET para interagir com o terminal. |
| `.` (ponto) | Significa "entre dentro de". É como dizer "do `Console`, use o…". |
| `WriteLine` | Um **método** (uma "ação") que escreve uma linha de texto. |
| `("Hello, World!")` | O que se passa entre parênteses é o **argumento**: o texto a ser escrito. |
| `;` (ponto e vírgula) | **Toda instrução em C# termina com ponto e vírgula.** É como o ponto final na frase. |

### 2.5.1 Modifique o programa

Troque o texto:

```csharp
Console.WriteLine("Olá, mundo! Estou aprendendo C#!");
```

Salve (`Ctrl + S`) e rode novamente com `dotnet run`. O texto novo deve aparecer.

---

## 2.6 A estrutura "completa" de um programa C#

[⬆ Voltar ao sumário](#sumário-do-capítulo)

O que você viu acima é a forma **moderna** e **enxuta** (usando "top-level statements"). Mas é importante conhecer a forma **tradicional**, que você verá em muitos projetos:

```csharp
using System;

namespace MeuPrimeiroPrograma
{
    class Program
    {
        static void Main(string[] args)
        {
            Console.WriteLine("Olá, mundo!");
        }
    }
}
```

Vamos quebrar peça por peça (não precisa decorar agora — vai fazer sentido nos próximos capítulos):

| Linha | Significado |
|---|---|
| `using System;` | "Estou importando o pacote `System` para poder usar coisas como `Console`." |
| `namespace MeuPrimeiroPrograma` | Um "sobrenome" para organizar o código (evita conflitos de nomes). |
| `class Program` | Uma **classe** chamada `Program` (vamos aprofundar no Cap. 6). |
| `static void Main(string[] args)` | O **método principal** — o ponto onde o programa começa a executar. |
| `{` e `}` | Marcam o **início e o fim** de blocos de código. |

> Por enquanto, basta saber: **todo programa C# tradicional começa pelo método `Main`**. A versão moderna esconde isso, mas ele continua existindo "por baixo dos panos".

---

## 2.7 Comentários no código

[⬆ Voltar ao sumário](#sumário-do-capítulo)

**Comentários** são trechos que o compilador **ignora**. Servem para você explicar para si mesmo (ou para outros programadores) o que o código faz.

```csharp
// Isto é um comentário de uma linha

/* 
   Isto é um comentário
   de várias linhas.
*/

Console.WriteLine("Oi"); // Comentário no fim da linha
```

> **Use comentários com sabedoria.** Um bom código se explica sozinho pelo nome das variáveis e métodos. Comentário só serve para explicar o **porquê** de uma decisão, não o **o quê**.

---

## 2.8 Lendo dados do usuário

[⬆ Voltar ao sumário](#sumário-do-capítulo)

Vamos fazer um programa que **conversa** com o usuário:

```csharp
Console.WriteLine("Qual é o seu nome?");
string nome = Console.ReadLine();
Console.WriteLine($"Olá, {nome}! Bem-vindo ao C#!");
```

Rode com `dotnet run` e veja a mágica.

### 2.8.1 Explicando

- `Console.ReadLine()` — **lê** uma linha digitada pelo usuário.
- `string nome` — cria uma **variável** do tipo texto chamada `nome`.
- `$"Olá, {nome}!"` — o `$` no início faz com que `{nome}` seja **substituído pelo valor da variável**. Isso se chama **interpolação de strings**.

> Vamos aprofundar variáveis no próximo capítulo. Por ora, observe que **funcionou**.

---

## 2.9 Atalhos úteis no VS Code

[⬆ Voltar ao sumário](#sumário-do-capítulo)

| Atalho | Função |
|---|---|
| `Ctrl + S` | Salvar arquivo |
| `Ctrl + '` | Abrir/fechar terminal |
| `Ctrl + .` | **Ações rápidas / sugestões inteligentes** (decora esse, é vida!) |
| `Ctrl + /` | Comentar/descomentar linha |
| `F2` | Renomear variável/método em todo o projeto |
| `Ctrl + Shift + P` | Abrir paleta de comandos |
| `Alt + Shift + F` | Formatar o código |

> O `Ctrl + .` é especialmente importante. Ele oferece **sugestões automáticas**: criar um método que ainda não existe, importar um `using`, gerar um construtor… Use-o sempre.

---

## 2.10 Estrutura de pastas comum em um projeto

[⬆ Voltar ao sumário](#sumário-do-capítulo)

Quando você roda `dotnet new console`, aparecem estes itens:

```
01-ola-mundo/
├── bin/                    ← onde fica o programa compilado (ignore)
├── obj/                    ← arquivos temporários da compilação (ignore)
├── Program.cs              ← seu código principal
└── 01-ola-mundo.csproj     ← configuração do projeto
```

**As pastas `bin` e `obj` são geradas automaticamente.** Você nunca edita nada lá. Toda vez que você roda `dotnet build` ou `dotnet run`, elas são (re)criadas.

### 2.10.1 O arquivo `.csproj`

É um arquivo **XML** que descreve seu projeto: versão do .NET, dependências, configurações. Por enquanto não precisa mexer nele.

---

## 2.11 Comandos `dotnet` básicos que você vai usar muito

[⬆ Voltar ao sumário](#sumário-do-capítulo)

| Comando | O que faz |
|---|---|
| `dotnet new console` | Cria um projeto de console |
| `dotnet new webapi` | Cria uma API web (vamos usar na Parte IV) |
| `dotnet build` | Compila o projeto (verifica erros) |
| `dotnet run` | Compila **e** executa |
| `dotnet add package <nome>` | Adiciona uma biblioteca externa |
| `dotnet --info` | Mostra informações sobre a instalação do .NET |

---

## 2.12 Resumo do capítulo

[⬆ Voltar ao sumário](#sumário-do-capítulo)

- Instalamos o **.NET SDK** e o **VS Code**.
- Criamos um projeto com `dotnet new console`.
- Rodamos com `dotnet run`.
- Aprendemos sobre `Console.WriteLine`, `Console.ReadLine`, comentários e interpolação de strings.
- Conhecemos o atalho mágico **`Ctrl + .`**.

---

## 2.13 Exercícios

[⬆ Voltar ao sumário](#sumário-do-capítulo)

1. Crie um novo projeto chamado `02-saudacao` e escreva um programa que:
   - Pergunta o nome do usuário.
   - Pergunta a idade do usuário.
   - Imprime uma mensagem: `"Olá, [nome]! Você tem [idade] anos."`
2. Modifique o programa para perguntar também a cidade.
3. Use o `Ctrl + .` em alguma palavra do seu código e veja o que aparece. Não precisa aplicar nenhuma sugestão — só explore.

---

➡️ **Próximo capítulo:** [Capítulo 3 — Lógica de Programação com C#](03-Logica-de-Programacao-com-CSharp.md)

---
[[1-index|Voltar para o index]]

---

> 🧭 **Navegação:** [⬅ Anterior](01-Fundamentos-Programacao-e-Backend.md) · [📚 Índice](00-Index.md) · [Próximo ➡](03-Logica-de-Programacao-com-CSharp.md)
> <br>Anterior: _Capítulo 1 — Fundamentos de Programação e Backend_
> <br>Próximo: _Capítulo 3 — Lógica de Programação com C#_

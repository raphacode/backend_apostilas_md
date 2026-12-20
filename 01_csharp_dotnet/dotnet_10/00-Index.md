# Apostila Completa de Backend com C#

> Uma jornada do **absoluto zero** até a construção de **APIs profissionais** com C# e ASP.NET Core.
> Material didático para alunos iniciantes que **nunca programaram**.

---

## Como estudar esta apostila

1. **Leia em ordem.** Cada capítulo depende do anterior.
2. **Digite os exemplos.** Não copie e cole — digitar fixa o aprendizado.
3. **Faça os exercícios.** Eles estão no fim de cada capítulo.
4. **Não tenha pressa.** Backend é uma maratona, não corrida.
5. **Releia.** Conceitos novos só "caem a ficha" depois da segunda leitura.

---

## Como usar esta apostila

- **Achar um assunto:** use o **Sumário** abaixo, clique no capítulo e depois no item desejado. Quer ir direto a uma seção? Use o **Índice detalhado**.
- **Numeração:** o número diz onde você está. `4.2` = capítulo 4, seção 2. `15.3.1` = capítulo 15, seção 3, subseção 1.
- **Dentro de cada capítulo:** no começo há um *Sumário do capítulo* clicável; no fim de cada seção use **⬆ Voltar ao sumário**.
- **Navegar entre capítulos:** no topo e no fim de cada capítulo há os botões **⬅ Anterior · 📚 Índice · Próximo ➡**.
- **Dica:** no navegador, `Ctrl + F` procura qualquer palavra na página.

---

## Sumário

### Parte I — Fundamentos
- [Capítulo 1 — Fundamentos de Programação e Backend](01-Fundamentos-Programacao-e-Backend.md)
- [Capítulo 2 — C# e .NET: Primeiros Passos](02-CSharp-e-DotNet-Primeiros-Passos.md)

### Parte II — Lógica de Programação
- [Capítulo 3 — Lógica de Programação com C#](03-Logica-de-Programacao-com-CSharp.md)
- [Capítulo 4 — Métodos e Modularização](04-Metodos-e-Modularizacao.md)
- [Capítulo 5 — Coleções: Arrays, List e IEnumerable](05-Colecoes-Array-List-IEnumerable.md)

### Parte III — Orientação a Objetos
- [Capítulo 6 — Orientação a Objetos (Completo)](06-Orientacao-a-Objetos.md)
- [Capítulo 7 — Modificadores de Acesso e `static`](07-Modificadores-e-Static.md)
- [Capítulo 8 — Interfaces e Classes Abstratas](08-Interfaces-e-Classes-Abstratas.md)

### Parte IV — Backend e APIs
- [Capítulo 9 — Fundamentos de API e HTTP](09-Fundamentos-de-API-e-HTTP.md)
- [Capítulo 10 — Construindo uma API REST com ASP.NET Core](10-Construindo-API-REST-ASPNET-Core.md)
- [Capítulo 11 — Arquitetura: Controllers, Services, DTOs e Models](11-Arquitetura-Controllers-Services-DTOs-Models.md)

### Parte V — Qualidade
- [Capítulo 12 — Boas Práticas e Clean Code](12-Boas-Praticas-e-Clean-Code.md)

### Parte VI — Persistência e Segurança
- [Capítulo 13 — Entity Framework Core e PostgreSQL](13-Entity-Framework-Core-e-PostgreSQL.md)
- [Capítulo 14 — Autenticação com JWT](14-Autenticacao-JWT.md)

### Parte VII — Projeto Prático Final
- [Capítulo 15 — Construindo a Movies.API Passo a Passo](15-Construindo-Movies-API-Passo-a-Passo.md)

---

## Índice detalhado (todas as seções)

_Clique no item para ir direto ao assunto._

- **[Capítulo 1 — Fundamentos de Programação e Backend](01-Fundamentos-Programacao-e-Backend.md)**
  - [1.1 O que é programação?](01-Fundamentos-Programacao-e-Backend.md#11-o-que-é-programação)
  - [1.2 O que é Backend?](01-Fundamentos-Programacao-e-Backend.md#12-o-que-é-backend)
  - [1.3 Diferença entre Frontend e Backend](01-Fundamentos-Programacao-e-Backend.md#13-diferença-entre-frontend-e-backend)
  - [1.4 O que é C#?](01-Fundamentos-Programacao-e-Backend.md#14-o-que-é-c)
  - [1.5 O que é .NET?](01-Fundamentos-Programacao-e-Backend.md#15-o-que-é-net)
  - [1.6 Para que serve C# no Backend?](01-Fundamentos-Programacao-e-Backend.md#16-para-que-serve-c-no-backend)
  - [1.7 O que é uma aplicação backend?](01-Fundamentos-Programacao-e-Backend.md#17-o-que-é-uma-aplicação-backend)
  - [1.8 O que é um servidor?](01-Fundamentos-Programacao-e-Backend.md#18-o-que-é-um-servidor)
  - [1.9 O que é uma API?](01-Fundamentos-Programacao-e-Backend.md#19-o-que-é-uma-api)
  - [1.10 O que é Requisição e Resposta?](01-Fundamentos-Programacao-e-Backend.md#110-o-que-é-requisição-e-resposta)
  - [1.11 Resumo do capítulo](01-Fundamentos-Programacao-e-Backend.md#111-resumo-do-capítulo)
  - [1.12 Exercícios de fixação (sem código)](01-Fundamentos-Programacao-e-Backend.md#112-exercícios-de-fixação-sem-código)
- **[Capítulo 2 — C# e .NET: Primeiros Passos](02-CSharp-e-DotNet-Primeiros-Passos.md)**
  - [2.1 As ferramentas que vamos usar](02-CSharp-e-DotNet-Primeiros-Passos.md#21-as-ferramentas-que-vamos-usar)
  - [2.2 Instalando o .NET SDK](02-CSharp-e-DotNet-Primeiros-Passos.md#22-instalando-o-net-sdk)
  - [2.3 Instalando o Visual Studio Code](02-CSharp-e-DotNet-Primeiros-Passos.md#23-instalando-o-visual-studio-code)
  - [2.4 Seu primeiro programa: "Olá, mundo!"](02-CSharp-e-DotNet-Primeiros-Passos.md#24-seu-primeiro-programa-olá-mundo)
  - [2.5 Entendendo o que aconteceu](02-CSharp-e-DotNet-Primeiros-Passos.md#25-entendendo-o-que-aconteceu)
  - [2.6 A estrutura "completa" de um programa C#](02-CSharp-e-DotNet-Primeiros-Passos.md#26-a-estrutura-completa-de-um-programa-c)
  - [2.7 Comentários no código](02-CSharp-e-DotNet-Primeiros-Passos.md#27-comentários-no-código)
  - [2.8 Lendo dados do usuário](02-CSharp-e-DotNet-Primeiros-Passos.md#28-lendo-dados-do-usuário)
  - [2.9 Atalhos úteis no VS Code](02-CSharp-e-DotNet-Primeiros-Passos.md#29-atalhos-úteis-no-vs-code)
  - [2.10 Estrutura de pastas comum em um projeto](02-CSharp-e-DotNet-Primeiros-Passos.md#210-estrutura-de-pastas-comum-em-um-projeto)
  - [2.11 Comandos `dotnet` básicos que você vai usar muito](02-CSharp-e-DotNet-Primeiros-Passos.md#211-comandos-dotnet-básicos-que-você-vai-usar-muito)
  - [2.12 Resumo do capítulo](02-CSharp-e-DotNet-Primeiros-Passos.md#212-resumo-do-capítulo)
  - [2.13 Exercícios](02-CSharp-e-DotNet-Primeiros-Passos.md#213-exercícios)
- **[Capítulo 3 — Lógica de Programação com C#](03-Logica-de-Programacao-com-CSharp.md)**
  - [3.1 O que é uma variável?](03-Logica-de-Programacao-com-CSharp.md#31-o-que-é-uma-variável)
  - [3.2 Tipos de dados primitivos](03-Logica-de-Programacao-com-CSharp.md#32-tipos-de-dados-primitivos)
  - [3.3 Constantes](03-Logica-de-Programacao-com-CSharp.md#33-constantes)
  - [3.4 Operadores](03-Logica-de-Programacao-com-CSharp.md#34-operadores)
  - [3.5 Estruturas condicionais (`if`/`else`)](03-Logica-de-Programacao-com-CSharp.md#35-estruturas-condicionais-ifelse)
  - [3.6 `switch` — quando há muitas opções](03-Logica-de-Programacao-com-CSharp.md#36-switch--quando-há-muitas-opções)
  - [3.7 Laços de repetição (loops)](03-Logica-de-Programacao-com-CSharp.md#37-laços-de-repetição-loops)
  - [3.8 Conversão entre tipos](03-Logica-de-Programacao-com-CSharp.md#38-conversão-entre-tipos)
  - [3.9 Trabalhando com texto (`string`)](03-Logica-de-Programacao-com-CSharp.md#39-trabalhando-com-texto-string)
  - [3.10 Programa completo de exemplo](03-Logica-de-Programacao-com-CSharp.md#310-programa-completo-de-exemplo)
  - [3.11 Resumo do capítulo](03-Logica-de-Programacao-com-CSharp.md#311-resumo-do-capítulo)
  - [3.12 Exercícios](03-Logica-de-Programacao-com-CSharp.md#312-exercícios)
- **[Capítulo 4 — Métodos e Modularização](04-Metodos-e-Modularizacao.md)**
  - [4.1 O que é um método?](04-Metodos-e-Modularizacao.md#41-o-que-é-um-método)
  - [4.2 Anatomia de um método](04-Metodos-e-Modularizacao.md#42-anatomia-de-um-método)
  - [4.3 Métodos sem retorno (`void`)](04-Metodos-e-Modularizacao.md#43-métodos-sem-retorno-void)
  - [4.4 Múltiplos parâmetros e nomeados](04-Metodos-e-Modularizacao.md#44-múltiplos-parâmetros-e-nomeados)
  - [4.5 Parâmetros opcionais (com valores padrão)](04-Metodos-e-Modularizacao.md#45-parâmetros-opcionais-com-valores-padrão)
  - [4.6 Sobrecarga de métodos (overloading)](04-Metodos-e-Modularizacao.md#46-sobrecarga-de-métodos-overloading)
  - [4.7 Escopo de variáveis](04-Metodos-e-Modularizacao.md#47-escopo-de-variáveis)
  - [4.8 Passagem por valor vs. por referência](04-Metodos-e-Modularizacao.md#48-passagem-por-valor-vs-por-referência)
  - [4.9 Boas práticas de métodos](04-Metodos-e-Modularizacao.md#49-boas-práticas-de-métodos)
  - [4.10 Programa de exemplo completo](04-Metodos-e-Modularizacao.md#410-programa-de-exemplo-completo)
  - [4.11 Resumo do capítulo](04-Metodos-e-Modularizacao.md#411-resumo-do-capítulo)
  - [4.12 Exercícios](04-Metodos-e-Modularizacao.md#412-exercícios)
- **[Capítulo 5 — Coleções: Arrays, List e IEnumerable](05-Colecoes-Array-List-IEnumerable.md)**
  - [5.1 O problema que coleções resolvem](05-Colecoes-Array-List-IEnumerable.md#51-o-problema-que-coleções-resolvem)
  - [5.2 Arrays](05-Colecoes-Array-List-IEnumerable.md#52-arrays)
  - [5.3 `List<T>` — a coleção mais usada](05-Colecoes-Array-List-IEnumerable.md#53-listt--a-coleção-mais-usada)
  - [5.4 `IEnumerable<T>`](05-Colecoes-Array-List-IEnumerable.md#54-ienumerablet)
  - [5.5 Diferença entre `List<T>` e `IEnumerable<T>`](05-Colecoes-Array-List-IEnumerable.md#55-diferença-entre-listt-e-ienumerablet)
  - [5.6 Outras coleções importantes](05-Colecoes-Array-List-IEnumerable.md#56-outras-coleções-importantes)
  - [5.7 LINQ — consultar, filtrar e transformar coleções](05-Colecoes-Array-List-IEnumerable.md#57-linq--consultar-filtrar-e-transformar-coleções)
  - [5.8 Programa de exemplo](05-Colecoes-Array-List-IEnumerable.md#58-programa-de-exemplo)
  - [5.9 Resumo do capítulo](05-Colecoes-Array-List-IEnumerable.md#59-resumo-do-capítulo)
  - [5.10 Exercícios](05-Colecoes-Array-List-IEnumerable.md#510-exercícios)
- **[Capítulo 6 — Orientação a Objetos (Completo)](06-Orientacao-a-Objetos.md)**
  - [6.1 O que é Orientação a Objetos?](06-Orientacao-a-Objetos.md#61-o-que-é-orientação-a-objetos)
  - [6.2 Classes e Objetos](06-Orientacao-a-Objetos.md#62-classes-e-objetos)
  - [6.3 Atributos (campos e propriedades)](06-Orientacao-a-Objetos.md#63-atributos-campos-e-propriedades)
  - [6.4 Métodos](06-Orientacao-a-Objetos.md#64-métodos)
  - [6.5 Construtores](06-Orientacao-a-Objetos.md#65-construtores)
  - [6.6 Encapsulamento](06-Orientacao-a-Objetos.md#66-encapsulamento)
  - [6.7 Herança](06-Orientacao-a-Objetos.md#67-herança)
  - [6.8 Polimorfismo](06-Orientacao-a-Objetos.md#68-polimorfismo)
  - [6.9 Abstração](06-Orientacao-a-Objetos.md#69-abstração)
  - [6.10 Os 4 pilares da OO (revisão visual)](06-Orientacao-a-Objetos.md#610-os-4-pilares-da-oo-revisão-visual)
  - [6.11 Exemplo completo](06-Orientacao-a-Objetos.md#611-exemplo-completo)
  - [6.12 Resumo do capítulo](06-Orientacao-a-Objetos.md#612-resumo-do-capítulo)
  - [6.13 Exercícios](06-Orientacao-a-Objetos.md#613-exercícios)
- **[Capítulo 7 — Modificadores de Acesso e `static`](07-Modificadores-e-Static.md)**
  - [7.1 Modificadores de acesso — visão geral](07-Modificadores-e-Static.md#71-modificadores-de-acesso--visão-geral)
  - [7.2 `public` — visível em qualquer lugar](07-Modificadores-e-Static.md#72-public--visível-em-qualquer-lugar)
  - [7.3 `private` — visível só dentro da classe](07-Modificadores-e-Static.md#73-private--visível-só-dentro-da-classe)
  - [7.4 `internal` — visível só no mesmo projeto](07-Modificadores-e-Static.md#74-internal--visível-só-no-mesmo-projeto)
  - [7.5 `protected` — só na classe e nas filhas](07-Modificadores-e-Static.md#75-protected--só-na-classe-e-nas-filhas)
  - [7.6 Comparativo prático](07-Modificadores-e-Static.md#76-comparativo-prático)
  - [7.7 Boas práticas de visibilidade](07-Modificadores-e-Static.md#77-boas-práticas-de-visibilidade)
  - [7.8 `static` — pertence à classe, não ao objeto](07-Modificadores-e-Static.md#78-static--pertence-à-classe-não-ao-objeto)
  - [7.9 Classes `static`](07-Modificadores-e-Static.md#79-classes-static)
  - [7.10 `static` em métodos individuais](07-Modificadores-e-Static.md#710-static-em-métodos-individuais)
  - [7.11 `const` vs `static readonly`](07-Modificadores-e-Static.md#711-const-vs-static-readonly)
  - [7.12 Resumo do capítulo](07-Modificadores-e-Static.md#712-resumo-do-capítulo)
  - [7.13 Exercícios](07-Modificadores-e-Static.md#713-exercícios)
- **[Capítulo 8 — Interfaces e Classes Abstratas](08-Interfaces-e-Classes-Abstratas.md)**
  - [8.1 O que é uma Interface?](08-Interfaces-e-Classes-Abstratas.md#81-o-que-é-uma-interface)
  - [8.2 Características das interfaces](08-Interfaces-e-Classes-Abstratas.md#82-características-das-interfaces)
  - [8.3 Casos de uso reais de interfaces](08-Interfaces-e-Classes-Abstratas.md#83-casos-de-uso-reais-de-interfaces)
  - [8.4 O que é uma Classe Abstrata?](08-Interfaces-e-Classes-Abstratas.md#84-o-que-é-uma-classe-abstrata)
  - [8.5 Diferenças: Interface vs. Classe Abstrata](08-Interfaces-e-Classes-Abstratas.md#85-diferenças-interface-vs-classe-abstrata)
  - [8.6 Quando usar Interface vs. Classe Abstrata](08-Interfaces-e-Classes-Abstratas.md#86-quando-usar-interface-vs-classe-abstrata)
  - [8.7 Combinando os dois](08-Interfaces-e-Classes-Abstratas.md#87-combinando-os-dois)
  - [8.8 Dica de produtividade: `Ctrl + .`](08-Interfaces-e-Classes-Abstratas.md#88-dica-de-produtividade-ctrl--)
  - [8.9 Exemplo aplicado a Backend](08-Interfaces-e-Classes-Abstratas.md#89-exemplo-aplicado-a-backend)
  - [8.10 Resumo do capítulo](08-Interfaces-e-Classes-Abstratas.md#810-resumo-do-capítulo)
  - [8.11 Exercícios](08-Interfaces-e-Classes-Abstratas.md#811-exercícios)
- **[Capítulo 9 — Fundamentos de API e HTTP](09-Fundamentos-de-API-e-HTTP.md)**
  - [9.1 O que é uma API (revisão e aprofundamento)](09-Fundamentos-de-API-e-HTTP.md#91-o-que-é-uma-api-revisão-e-aprofundamento)
  - [9.2 O que é REST?](09-Fundamentos-de-API-e-HTTP.md#92-o-que-é-rest)
  - [9.3 HTTP — o protocolo da web](09-Fundamentos-de-API-e-HTTP.md#93-http--o-protocolo-da-web)
  - [9.4 Verbos HTTP](09-Fundamentos-de-API-e-HTTP.md#94-verbos-http)
  - [9.5 Status Codes](09-Fundamentos-de-API-e-HTTP.md#95-status-codes)
  - [9.6 JSON](09-Fundamentos-de-API-e-HTTP.md#96-json)
  - [9.7 Endpoints e Rotas](09-Fundamentos-de-API-e-HTTP.md#97-endpoints-e-rotas)
  - [9.8 Parâmetros — Route, Query, Body, Header](09-Fundamentos-de-API-e-HTTP.md#98-parâmetros--route-query-body-header)
  - [9.9 Como testar uma API?](09-Fundamentos-de-API-e-HTTP.md#99-como-testar-uma-api)
  - [9.10 Boas práticas em APIs REST](09-Fundamentos-de-API-e-HTTP.md#910-boas-práticas-em-apis-rest)
  - [9.11 Resumo do capítulo](09-Fundamentos-de-API-e-HTTP.md#911-resumo-do-capítulo)
  - [9.12 Exercícios (sem código)](09-Fundamentos-de-API-e-HTTP.md#912-exercícios-sem-código)
- **[Capítulo 10 — Construindo uma API REST com ASP.NET Core](10-Construindo-API-REST-ASPNET-Core.md)**
  - [10.1 O que é ASP.NET Core?](10-Construindo-API-REST-ASPNET-Core.md#101-o-que-é-aspnet-core)
  - [10.2 Criando o primeiro projeto](10-Construindo-API-REST-ASPNET-Core.md#102-criando-o-primeiro-projeto)
  - [10.3 Estrutura inicial do projeto](10-Construindo-API-REST-ASPNET-Core.md#103-estrutura-inicial-do-projeto)
  - [10.4 Entendendo o `Program.cs`](10-Construindo-API-REST-ASPNET-Core.md#104-entendendo-o-programcs)
  - [10.5 Criando o primeiro Controller](10-Construindo-API-REST-ASPNET-Core.md#105-criando-o-primeiro-controller)
  - [10.6 Anatomia do Controller](10-Construindo-API-REST-ASPNET-Core.md#106-anatomia-do-controller)
  - [10.7 Recebendo dados de diferentes lugares](10-Construindo-API-REST-ASPNET-Core.md#107-recebendo-dados-de-diferentes-lugares)
  - [10.8 Validação automática](10-Construindo-API-REST-ASPNET-Core.md#108-validação-automática)
  - [10.9 Testando com Swagger UI](10-Construindo-API-REST-ASPNET-Core.md#109-testando-com-swagger-ui)
  - [10.10 Configurações: `appsettings.json`](10-Construindo-API-REST-ASPNET-Core.md#1010-configurações-appsettingsjson)
  - [10.11 CORS — permitir chamadas do frontend](10-Construindo-API-REST-ASPNET-Core.md#1011-cors--permitir-chamadas-do-frontend)
  - [10.12 Exemplo: Adicionando logs](10-Construindo-API-REST-ASPNET-Core.md#1012-exemplo-adicionando-logs)
  - [10.13 O ciclo de vida de uma requisição](10-Construindo-API-REST-ASPNET-Core.md#1013-o-ciclo-de-vida-de-uma-requisição)
  - [10.14 Resumo do capítulo](10-Construindo-API-REST-ASPNET-Core.md#1014-resumo-do-capítulo)
  - [10.15 Exercícios](10-Construindo-API-REST-ASPNET-Core.md#1015-exercícios)
- **[Capítulo 11 — Arquitetura: Controllers, Services, DTOs e Models](11-Arquitetura-Controllers-Services-DTOs-Models.md)**
  - [11.1 O problema de "tudo no Controller"](11-Arquitetura-Controllers-Services-DTOs-Models.md#111-o-problema-de-tudo-no-controller)
  - [11.2 As camadas típicas](11-Arquitetura-Controllers-Services-DTOs-Models.md#112-as-camadas-típicas)
  - [11.3 Models (Entidades)](11-Arquitetura-Controllers-Services-DTOs-Models.md#113-models-entidades)
  - [11.4 DTOs (Data Transfer Objects)](11-Arquitetura-Controllers-Services-DTOs-Models.md#114-dtos-data-transfer-objects)
  - [11.5 Services (Camada de negócio)](11-Arquitetura-Controllers-Services-DTOs-Models.md#115-services-camada-de-negócio)
  - [11.6 Repositories (Acesso a dados)](11-Arquitetura-Controllers-Services-DTOs-Models.md#116-repositories-acesso-a-dados)
  - [11.7 Controller enxuto](11-Arquitetura-Controllers-Services-DTOs-Models.md#117-controller-enxuto)
  - [11.8 Injeção de Dependência](11-Arquitetura-Controllers-Services-DTOs-Models.md#118-injeção-de-dependência)
  - [11.9 Estrutura de pastas recomendada](11-Arquitetura-Controllers-Services-DTOs-Models.md#119-estrutura-de-pastas-recomendada)
  - [11.10 Tratamento de erros centralizado](11-Arquitetura-Controllers-Services-DTOs-Models.md#1110-tratamento-de-erros-centralizado)
  - [11.11 Exemplo completo de fluxo](11-Arquitetura-Controllers-Services-DTOs-Models.md#1111-exemplo-completo-de-fluxo)
  - [11.12 Resumo do capítulo](11-Arquitetura-Controllers-Services-DTOs-Models.md#1112-resumo-do-capítulo)
  - [11.13 Exercícios](11-Arquitetura-Controllers-Services-DTOs-Models.md#1113-exercícios)
- **[Capítulo 12 — Boas Práticas e Clean Code](12-Boas-Praticas-e-Clean-Code.md)**
  - [12.1 O que é Clean Code?](12-Boas-Praticas-e-Clean-Code.md#121-o-que-é-clean-code)
  - [12.2 Nomes — a regra mais importante](12-Boas-Praticas-e-Clean-Code.md#122-nomes--a-regra-mais-importante)
  - [12.3 Funções (métodos) curtas](12-Boas-Praticas-e-Clean-Code.md#123-funções-métodos-curtas)
  - [12.4 SRP — Single Responsibility Principle](12-Boas-Praticas-e-Clean-Code.md#124-srp--single-responsibility-principle)
  - [12.5 DRY — Don't Repeat Yourself](12-Boas-Praticas-e-Clean-Code.md#125-dry--dont-repeat-yourself)
  - [12.6 KISS — Keep It Simple, Stupid](12-Boas-Praticas-e-Clean-Code.md#126-kiss--keep-it-simple-stupid)
  - [12.7 YAGNI — You Aren't Gonna Need It](12-Boas-Praticas-e-Clean-Code.md#127-yagni--you-arent-gonna-need-it)
  - [12.8 Comentários: use com sabedoria](12-Boas-Praticas-e-Clean-Code.md#128-comentários-use-com-sabedoria)
  - [12.9 Tratamento de erros](12-Boas-Praticas-e-Clean-Code.md#129-tratamento-de-erros)
  - [12.10 Separação de responsabilidades em projeto](12-Boas-Praticas-e-Clean-Code.md#1210-separação-de-responsabilidades-em-projeto)
  - [12.11 Organização de arquivos e pastas](12-Boas-Praticas-e-Clean-Code.md#1211-organização-de-arquivos-e-pastas)
  - [12.12 Princípios SOLID — visão geral](12-Boas-Praticas-e-Clean-Code.md#1212-princípios-solid--visão-geral)
  - [12.13 Code review e linting](12-Boas-Praticas-e-Clean-Code.md#1213-code-review-e-linting)
  - [12.14 Por que pensar em manutenção?](12-Boas-Praticas-e-Clean-Code.md#1214-por-que-pensar-em-manutenção)
  - [12.15 Checklist de qualidade antes de "fechar" código](12-Boas-Praticas-e-Clean-Code.md#1215-checklist-de-qualidade-antes-de-fechar-código)
  - [12.16 Próximos passos na sua jornada](12-Boas-Praticas-e-Clean-Code.md#1216-próximos-passos-na-sua-jornada)
  - [12.17 Resumo do capítulo](12-Boas-Praticas-e-Clean-Code.md#1217-resumo-do-capítulo)
  - [12.18 Exercícios finais](12-Boas-Praticas-e-Clean-Code.md#1218-exercícios-finais)
  - [12.18.1 🎓 Encerramento](12-Boas-Praticas-e-Clean-Code.md#12181--encerramento)
- **[Capítulo 13 — Entity Framework Core e PostgreSQL](13-Entity-Framework-Core-e-PostgreSQL.md)**
  - [13.1 O que é um banco de dados relacional?](13-Entity-Framework-Core-e-PostgreSQL.md#131-o-que-é-um-banco-de-dados-relacional)
  - [13.2 O que é um ORM?](13-Entity-Framework-Core-e-PostgreSQL.md#132-o-que-é-um-orm)
  - [13.3 Instalando o PostgreSQL](13-Entity-Framework-Core-e-PostgreSQL.md#133-instalando-o-postgresql)
  - [13.4 Pacotes NuGet do EF Core](13-Entity-Framework-Core-e-PostgreSQL.md#134-pacotes-nuget-do-ef-core)
  - [13.5 String de Conexão](13-Entity-Framework-Core-e-PostgreSQL.md#135-string-de-conexão)
  - [13.6 DbContext — o coração do EF Core](13-Entity-Framework-Core-e-PostgreSQL.md#136-dbcontext--o-coração-do-ef-core)
  - [13.7 Mapeando entidades — pasta `Mappings/`](13-Entity-Framework-Core-e-PostgreSQL.md#137-mapeando-entidades--pasta-mappings)
  - [13.8 Migrations — versionando o banco de dados](13-Entity-Framework-Core-e-PostgreSQL.md#138-migrations--versionando-o-banco-de-dados)
  - [13.9 CRUD com EF Core — exemplos práticos](13-Entity-Framework-Core-e-PostgreSQL.md#139-crud-com-ef-core--exemplos-práticos)
  - [13.10 `AsNoTracking()` — leitura mais rápida](13-Entity-Framework-Core-e-PostgreSQL.md#1310-asnotracking--leitura-mais-rápida)
  - [13.11 Padrão usado no Movies.API](13-Entity-Framework-Core-e-PostgreSQL.md#1311-padrão-usado-no-moviesapi)
  - [13.12 Ordem de execução EF Core (resumo)](13-Entity-Framework-Core-e-PostgreSQL.md#1312-ordem-de-execução-ef-core-resumo)
  - [13.13 Resumo do capítulo](13-Entity-Framework-Core-e-PostgreSQL.md#1313-resumo-do-capítulo)
  - [13.14 Exercícios](13-Entity-Framework-Core-e-PostgreSQL.md#1314-exercícios)
- **[Capítulo 14 — Autenticação com JWT](14-Autenticacao-JWT.md)**
  - [14.1 Autenticação vs. Autorização](14-Autenticacao-JWT.md#141-autenticação-vs-autorização)
  - [14.2 O problema sem autenticação](14-Autenticacao-JWT.md#142-o-problema-sem-autenticação)
  - [14.3 O que é JWT?](14-Autenticacao-JWT.md#143-o-que-é-jwt)
  - [14.4 Pacotes NuGet](14-Autenticacao-JWT.md#144-pacotes-nuget)
  - [14.5 Configurando o JWT no `appsettings.json`](14-Autenticacao-JWT.md#145-configurando-o-jwt-no-appsettingsjson)
  - [14.6 Gerador de tokens — `JwtAuthManager`](14-Autenticacao-JWT.md#146-gerador-de-tokens--jwtauthmanager)
  - [14.7 Configurando o JWT no `Program.cs`](14-Autenticacao-JWT.md#147-configurando-o-jwt-no-programcs)
  - [14.8 Protegendo endpoints com `[Authorize]`](14-Autenticacao-JWT.md#148-protegendo-endpoints-com-authorize)
  - [14.9 Endpoint de login](14-Autenticacao-JWT.md#149-endpoint-de-login)
  - [14.10 Criptografando senhas](14-Autenticacao-JWT.md#1410-criptografando-senhas)
  - [14.11 Configurando OpenAPI e Swagger UI para JWT](14-Autenticacao-JWT.md#1411-configurando-openapi-e-swagger-ui-para-jwt)
  - [14.12 Fluxo completo (visual)](14-Autenticacao-JWT.md#1412-fluxo-completo-visual)
  - [14.13 Boas práticas com JWT](14-Autenticacao-JWT.md#1413-boas-práticas-com-jwt)
  - [14.14 Resumo do capítulo](14-Autenticacao-JWT.md#1414-resumo-do-capítulo)
  - [14.15 Exercícios](14-Autenticacao-JWT.md#1415-exercícios)
- **[Capítulo 15 — Construindo a Movies.API Passo a Passo](15-Construindo-Movies-API-Passo-a-Passo.md)**
  - [15.1 O que vamos construir](15-Construindo-Movies-API-Passo-a-Passo.md#151-o-que-vamos-construir)
  - [15.2 Princípio fundamental: ordem de criação](15-Construindo-Movies-API-Passo-a-Passo.md#152-princípio-fundamental-ordem-de-criação)
  - [15.3 Pré-requisitos](15-Construindo-Movies-API-Passo-a-Passo.md#153-pré-requisitos)
  - [15.4 Criando o projeto](15-Construindo-Movies-API-Passo-a-Passo.md#154-criando-o-projeto)
  - [15.4.1 ✅ Passo 1 — `Controllers/HealthCheck.cs`](15-Construindo-Movies-API-Passo-a-Passo.md#1541--passo-1--controllershealthcheckcs)
  - [15.4.2 ✅ Passo 2 — `Models/Movie.cs`](15-Construindo-Movies-API-Passo-a-Passo.md#1542--passo-2--modelsmoviecs)
  - [15.4.3 ✅ Passo 3 — `Models/User.cs`](15-Construindo-Movies-API-Passo-a-Passo.md#1543--passo-3--modelsusercs)
  - [15.4.4 ✅ Passo 4 — `Models/Login.cs`](15-Construindo-Movies-API-Passo-a-Passo.md#1544--passo-4--modelslogincs)
  - [15.4.5 ✅ Passo 5 — `Request/Movies/MovieCreateRequest.cs`](15-Construindo-Movies-API-Passo-a-Passo.md#1545--passo-5--requestmoviesmoviecreaterequestcs)
  - [15.4.6 ✅ Passo 6 — `Request/Movies/MovieUpdateRequest.cs`](15-Construindo-Movies-API-Passo-a-Passo.md#1546--passo-6--requestmoviesmovieupdaterequestcs)
  - [15.4.7 ✅ Passo 7 — `Request/Users/UserCreateRequest.cs`](15-Construindo-Movies-API-Passo-a-Passo.md#1547--passo-7--requestusersusercreaterequestcs)
  - [15.4.8 ✅ Passo 8 — `Request/Users/UserUpdateRequest.cs`](15-Construindo-Movies-API-Passo-a-Passo.md#1548--passo-8--requestusersuserupdaterequestcs)
  - [15.4.9 ✅ Passo 9 — `Request/Authentication/AuthRequest.cs`](15-Construindo-Movies-API-Passo-a-Passo.md#1549--passo-9--requestauthenticationauthrequestcs)
  - [15.4.10 ✅ Passo 10 — `Encrypt/PasswordEncryptor.cs`](15-Construindo-Movies-API-Passo-a-Passo.md#15410--passo-10--encryptpasswordencryptorcs)
  - [15.4.11 ✅ Passo 11 — `Authentication/JwtSettings.cs`](15-Construindo-Movies-API-Passo-a-Passo.md#15411--passo-11--authenticationjwtsettingscs)
  - [15.4.12 ✅ Passo 12 — `appsettings.json`](15-Construindo-Movies-API-Passo-a-Passo.md#15412--passo-12--appsettingsjson)
  - [15.4.13 ✅ Passo 13 — `Mappings/MovieMap.cs`](15-Construindo-Movies-API-Passo-a-Passo.md#15413--passo-13--mappingsmoviemapcs)
  - [15.4.14 ✅ Passo 14 — `Mappings/UserMap.cs`](15-Construindo-Movies-API-Passo-a-Passo.md#15414--passo-14--mappingsusermapcs)
  - [15.4.15 ✅ Passo 15 — `Authentication/JwtAuthManager.cs`](15-Construindo-Movies-API-Passo-a-Passo.md#15415--passo-15--authenticationjwtauthmanagercs)
  - [15.4.16 ✅ Passo 16 — `DatabaseContext/DataContext.cs`](15-Construindo-Movies-API-Passo-a-Passo.md#15416--passo-16--databasecontextdatacontextcs)
  - [15.4.17 ✅ Passo 17 — Migrations](15-Construindo-Movies-API-Passo-a-Passo.md#15417--passo-17--migrations)
  - [15.4.18 ✅ Passo 18 — `Interfaces/Repository/IRepositoryMovie.cs`](15-Construindo-Movies-API-Passo-a-Passo.md#15418--passo-18--interfacesrepositoryirepositorymoviecs)
  - [15.4.19 ✅ Passo 19 — `Interfaces/Repository/IRepositoryUser.cs`](15-Construindo-Movies-API-Passo-a-Passo.md#15419--passo-19--interfacesrepositoryirepositoryusercs)
  - [15.4.20 ✅ Passo 20 — `Services/MovieService.cs`](15-Construindo-Movies-API-Passo-a-Passo.md#15420--passo-20--servicesmovieservicecs)
  - [15.4.21 ✅ Passo 21 — `Services/UserService.cs`](15-Construindo-Movies-API-Passo-a-Passo.md#15421--passo-21--servicesuserservicecs)
  - [15.4.22 ✅ Passo 22 — `Controllers/MovieController.cs`](15-Construindo-Movies-API-Passo-a-Passo.md#15422--passo-22--controllersmoviecontrollercs)
  - [15.4.23 ✅ Passo 23 — `Controllers/LoginController.cs`](15-Construindo-Movies-API-Passo-a-Passo.md#15423--passo-23--controllerslogincontrollercs)
  - [15.4.24 ✅ Passo 24 — `Controllers/UserController.cs`](15-Construindo-Movies-API-Passo-a-Passo.md#15424--passo-24--controllersusercontrollercs)
  - [15.4.25 ✅ Passo 25 — `Program.cs` (POR ÚLTIMO)](15-Construindo-Movies-API-Passo-a-Passo.md#15425--passo-25--programcs-por-último)
  - [15.5 Rodando a aplicação](15-Construindo-Movies-API-Passo-a-Passo.md#155-rodando-a-aplicação)
  - [15.6 Testando o fluxo completo](15-Construindo-Movies-API-Passo-a-Passo.md#156-testando-o-fluxo-completo)
  - [15.7 Resumo da ordem de criação (cola rápida)](15-Construindo-Movies-API-Passo-a-Passo.md#157-resumo-da-ordem-de-criação-cola-rápida)
  - [15.8 Mapa de dependências (visual)](15-Construindo-Movies-API-Passo-a-Passo.md#158-mapa-de-dependências-visual)
  - [15.9 Erros comuns e soluções](15-Construindo-Movies-API-Passo-a-Passo.md#159-erros-comuns-e-soluções)
  - [15.10 Próximos passos](15-Construindo-Movies-API-Passo-a-Passo.md#1510-próximos-passos)
  - [15.11 Resumo do capítulo](15-Construindo-Movies-API-Passo-a-Passo.md#1511-resumo-do-capítulo)
  - [15.11.1 🎓 Parabéns!](15-Construindo-Movies-API-Passo-a-Passo.md#15111--parabéns)

---

## O que você vai aprender

- Pensar como um programador.
- Dominar a sintaxe e os recursos da linguagem **C#**.
- Entender profundamente **Orientação a Objetos**.
- Trabalhar com **coleções** de forma correta.
- Construir **APIs REST** profissionais com **ASP.NET Core**.
- Organizar projetos backend de forma **limpa e escalável**.
- Escrever **código de qualidade**, fácil de manter.
- Persistir dados em **PostgreSQL** com **Entity Framework Core**.
- Implementar **autenticação JWT** profissional.
- Construir, do zero, uma **API completa (Movies.API)** com banco, autenticação, OpenAPI e Swagger UI.

---

## Pré-requisitos

**Nenhum.** Sério. Esta apostila parte do zero absoluto. Tudo que você precisa é:

- Um computador (Windows, Mac ou Linux).
- Vontade de aprender.
- Paciência para praticar.

As ferramentas serão instaladas no Capítulo 2.

---

Bons estudos! 🚀 (figurinha de foguete autorizada só aqui no índice)

---
[⬆ Voltar ao topo](#apostila-completa-de-backend-com-c)  ·  [🗺️ Índice geral de todas as apostilas](../../INDICE-GERAL.md)


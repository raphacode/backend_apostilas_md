# Capítulo 15 — Construindo a Movies.API Passo a Passo

> 🧭 **Navegação:** [⬅ Anterior](14-Autenticacao-JWT.md) · [📚 Índice](00-Index.md) · Fim ➡
> <br>Anterior: _Capítulo 14 — Autenticação com JWT_

## Sumário do capítulo

_Clique em qualquer item para ir direto à seção. Em cada seção há um link “Voltar ao sumário”._

- [15.1 O que vamos construir](#151-o-que-vamos-construir)
  - [15.1.1 Stack](#1511-stack)
- [15.2 Princípio fundamental: ordem de criação](#152-princípio-fundamental-ordem-de-criação)
- [15.3 Pré-requisitos](#153-pré-requisitos)
  - [15.3.1 Comece por aqui: links oficiais](#1531-comece-por-aqui-links-oficiais)
  - [15.3.2 Antes de instalar](#1532-antes-de-instalar)
  - [15.3.3 Instalando e configurando o Visual Studio Community](#1533-instalando-e-configurando-o-visual-studio-community)
  - [15.3.4 Instalando e verificando os SDKs do .NET 8 e do .NET 10](#1534-instalando-e-verificando-os-sdks-do-net-8-e-do-net-10)
  - [15.3.5 Instalando o PostgreSQL na porta 5432](#1535-instalando-o-postgresql-na-porta-5432)
  - [15.3.6 Conferindo o serviço e configurando o pgAdmin 4](#1536-conferindo-o-serviço-e-configurando-o-pgadmin-4)
  - [15.3.7 Verificação final da preparação](#1537-verificação-final-da-preparação)
- [15.4 Criando o projeto](#154-criando-o-projeto)
  - [15.4.1 🅰️ Opção A — Pelo Visual Studio (recomendado para iniciantes)](#1541--opção-a--pelo-visual-studio-recomendado-para-iniciantes)
  - [15.4.2 🅱️ Opção B — Pelo terminal (CLI)](#1542--opção-b--pelo-terminal-cli)
  - [15.4.3 🛠️ Criando pastas no Visual Studio](#1543--criando-pastas-no-visual-studio)
  - [15.4.4 Estrutura final que vamos construir](#1544-estrutura-final-que-vamos-construir)
- [15.4.1 ✅ Passo 1 — `Controllers/HealthCheck.cs`](#1541--passo-1--controllershealthcheckcs)
  - [15.4.1.1 🧪 Teste **agora**, antes de continuar](#15411--teste-agora-antes-de-continuar)
- [15.4.2 ✅ Passo 2 — `Models/Movie.cs`](#1542--passo-2--modelsmoviecs)
- [15.4.3 ✅ Passo 3 — `Models/User.cs`](#1543--passo-3--modelsusercs)
- [15.4.4 ✅ Passo 4 — `Models/Login.cs`](#1544--passo-4--modelslogincs)
- [15.4.5 ✅ Passo 5 — `Request/Movies/MovieCreateRequest.cs`](#1545--passo-5--requestmoviesmoviecreaterequestcs)
- [15.4.6 ✅ Passo 6 — `Request/Movies/MovieUpdateRequest.cs`](#1546--passo-6--requestmoviesmovieupdaterequestcs)
- [15.4.7 ✅ Passo 7 — `Request/Users/UserCreateRequest.cs`](#1547--passo-7--requestusersusercreaterequestcs)
- [15.4.8 ✅ Passo 8 — `Request/Users/UserUpdateRequest.cs`](#1548--passo-8--requestusersuserupdaterequestcs)
- [15.4.9 ✅ Passo 9 — `Request/Authentication/AuthRequest.cs`](#1549--passo-9--requestauthenticationauthrequestcs)
- [15.4.10 ✅ Passo 10 — `Encrypt/PasswordEncryptor.cs`](#15410--passo-10--encryptpasswordencryptorcs)
- [15.4.11 ✅ Passo 11 — `Authentication/JwtSettings.cs`](#15411--passo-11--authenticationjwtsettingscs)
- [15.4.12 ✅ Passo 12 — `appsettings.json`](#15412--passo-12--appsettingsjson)
- [15.4.13 ✅ Passo 13 — `Mappings/MovieMap.cs`](#15413--passo-13--mappingsmoviemapcs)
- [15.4.14 ✅ Passo 14 — `Mappings/UserMap.cs`](#15414--passo-14--mappingsusermapcs)
- [15.4.15 ✅ Passo 15 — `Authentication/JwtAuthManager.cs`](#15415--passo-15--authenticationjwtauthmanagercs)
- [15.4.16 ✅ Passo 16 — `DatabaseContext/DataContext.cs`](#15416--passo-16--databasecontextdatacontextcs)
- [15.4.17 ✅ Passo 17 — Migrations](#15417--passo-17--migrations)
- [15.4.18 ✅ Passo 18 — `Interfaces/Repository/IRepositoryMovie.cs`](#15418--passo-18--interfacesrepositoryirepositorymoviecs)
- [15.4.19 ✅ Passo 19 — `Interfaces/Repository/IRepositoryUser.cs`](#15419--passo-19--interfacesrepositoryirepositoryusercs)
- [15.4.20 ✅ Passo 20 — `Services/MovieService.cs`](#15420--passo-20--servicesmovieservicecs)
- [15.4.21 ✅ Passo 21 — `Services/UserService.cs`](#15421--passo-21--servicesuserservicecs)
- [15.4.22 ✅ Passo 22 — `Controllers/MovieController.cs`](#15422--passo-22--controllersmoviecontrollercs)
- [15.4.23 ✅ Passo 23 — `Controllers/LoginController.cs`](#15423--passo-23--controllerslogincontrollercs)
- [15.4.24 ✅ Passo 24 — `Controllers/UserController.cs`](#15424--passo-24--controllersusercontrollercs)
- [15.4.25 ✅ Passo 25 — `Program.cs` (POR ÚLTIMO)](#15425--passo-25--programcs-por-último)
- [15.5 Rodando a aplicação](#155-rodando-a-aplicação)
- [15.6 Testando o fluxo completo](#156-testando-o-fluxo-completo)
  - [15.6.1 Etapa 1 — Verifique o HealthCheck](#1561-etapa-1--verifique-o-healthcheck)
  - [15.6.2 Etapa 2 — Crie um filme (público)](#1562-etapa-2--crie-um-filme-público)
  - [15.6.3 Etapa 3 — Crie um usuário (problema do "ovo e galinha")](#1563-etapa-3--crie-um-usuário-problema-do-ovo-e-galinha)
  - [15.6.4 Etapa 4 — Faça login](#1564-etapa-4--faça-login)
  - [15.6.5 Etapa 5 — Use o token](#1565-etapa-5--use-o-token)
- [15.7 Resumo da ordem de criação (cola rápida)](#157-resumo-da-ordem-de-criação-cola-rápida)
- [15.8 Mapa de dependências (visual)](#158-mapa-de-dependências-visual)
- [15.9 Erros comuns e soluções](#159-erros-comuns-e-soluções)
- [15.10 Próximos passos](#1510-próximos-passos)
- [15.11 Resumo do capítulo](#1511-resumo-do-capítulo)
- [15.11.1 🎓 Parabéns!](#15111--parabéns)


> Hora de juntar **TUDO**. Vamos construir, do zero ao deploy local, uma API completa de filmes com **PostgreSQL**, **Entity Framework Core**, **JWT**, **OpenAPI** e **Swagger UI**, exatamente na ordem que profissionais constroem.
>
> **Este capítulo é o projeto final da apostila.** Siga em ordem, sem pular nenhum passo.

---

## 15.1 O que vamos construir

[⬆ Voltar ao sumário](#sumário-do-capítulo)

A **Movies.API** terá:

- **Domínio público**: CRUD de filmes (`Movie`).
- **Domínio protegido**: CRUD de usuários (`User`) — exige JWT.
- **Login**: gera o JWT após validar usuário/senha.
- **HealthCheck**: endpoint para verificar se a API está no ar.

### 15.1.1 Stack

- **.NET 10** + **C# 14**
- **Entity Framework Core 10** + **PostgreSQL** (porta 5432)
- **JWT Bearer** para autenticação
- **OpenAPI nativo do ASP.NET Core** para documentar a API
- **Swagger UI** para documentação interativa e testes pelo navegador

---

## 15.2 Princípio fundamental: ordem de criação

[⬆ Voltar ao sumário](#sumário-do-capítulo)

> ⚠️ **Crie cada arquivo SOMENTE depois que tudo que ele depende já existir.**
>
> Os Controllers e o `Program.cs` ficam **por último**. Sempre.

Vamos seguir essa **ordem de 25 passos**. Cada arquivo é um passo. Não pule.

---

## 15.3 Pré-requisitos

[⬆ Voltar ao sumário](#sumário-do-capítulo)

### 15.3.1 Comece por aqui: links oficiais

Este passo a passo considera um computador com **Windows de 64 bits (x64)** e um usuário com permissão de administrador. Faça os downloads abaixo antes de criar a `Movies.API`:

| Ordem | Programa                    | Link oficial                                                           | O que baixar                                                                               |
| ----- | --------------------------- | ---------------------------------------------------------------------- | ------------------------------------------------------------------------------------------ |
| 1     | **Visual Studio Community** | <https://visualstudio.microsoft.com/pt-br/vs/community/>               | A edição **Community 2026**, versão `18.0` ou superior                                     |
| 2     | **SDK do .NET 8**           | <https://dotnet.microsoft.com/pt-br/download/dotnet/8.0>               | O instalador do **SDK 8.0** para Windows, e não apenas o Runtime                           |
| 3     | **SDK do .NET 10**          | <https://dotnet.microsoft.com/pt-br/download/dotnet/10.0>              | O instalador do **SDK 10.0** para Windows, e não apenas o Runtime                          |
| 4     | **PostgreSQL + pgAdmin 4**  | <https://www.enterprisedb.com/downloads/postgres-postgresql-downloads> | O instalador do PostgreSQL para **Windows x86-64**; o pgAdmin será selecionado dentro dele |

> 🎯 **Configuração obrigatória deste material**
>
> - SDKs que devem estar instalados: **.NET 8 e .NET 10**
> - SDK usado pelo projeto deste capítulo: **.NET 10**
> - Servidor: `localhost`
> - Porta do PostgreSQL: `5432`
> - Usuário do PostgreSQL: `postgres`
> - Senha do PostgreSQL: `123456`
> - Banco de dados: `movies`

> ⚠️ Instale **os dois SDKs**, 8 e 10. Eles funcionam lado a lado no mesmo computador: instalar o SDK 10 não substitui o SDK 8. Não confunda **SDK** com **Runtime**: o Runtime apenas executa aplicações; o SDK permite criar, compilar, executar e publicar projetos.

> ⚠️ Para desenvolver projetos .NET 10 pela interface, use o **Visual Studio Community 2026**, versão `18.0` ou superior. O Visual Studio 2022 pode trabalhar com versões anteriores do .NET, mas não é suficiente para criar este projeto com destino `net10.0`.

---

### 15.3.2 Antes de instalar

1. Salve seus trabalhos e feche terminais e instalações que estejam abertas.
2. Execute o **Windows Update** e reinicie o computador se houver atualização ou reinicialização pendente.
3. Confirme que sua conta pode autorizar a janela do **Controle de Conta de Usuário** do Windows.
4. Em **Configurações → Sistema → Sobre → Tipo de sistema**, confirme que aparece **sistema operacional de 64 bits, processador baseado em x64**. Este roteiro usa os instaladores x64 do .NET e do PostgreSQL.
5. Mantenha conexão com a internet durante a instalação do Visual Studio, porque o instalador baixa os componentes selecionados.

---

### 15.3.3 Instalando e configurando o Visual Studio Community

1. Abra <https://visualstudio.microsoft.com/pt-br/vs/community/>.
2. Clique no botão de download da edição **Community**.
3. Abra o arquivo baixado, normalmente chamado `VisualStudioSetup.exe` ou `vs_Community.exe`.
4. Quando o Windows perguntar se deseja permitir alterações no dispositivo, clique em **Sim**.
5. Leia os termos apresentados e clique em **Continuar** para abrir o **Visual Studio Installer**.
6. Se o instalador mostrar mais de uma versão disponível, selecione o **Visual Studio Community 2026**, versão `18.0` ou superior.
7. Na aba **Cargas de trabalho**, marque:
   - [x] **ASP.NET e desenvolvimento Web**
8. Abra a aba **Componentes individuais**, pesquise por `.NET SDK` e confirme que o componente de **SDK do .NET** está marcado. Dependendo da versão do Visual Studio Installer, o nome pode ser genérico ou podem aparecer componentes adicionais identificados por versão; mantenha marcados os componentes recomendados pela carga de trabalho. As instalações independentes dos SDKs 8 e 10 serão feitas e verificadas na próxima seção.
9. Mantenha os demais componentes padrão da carga de trabalho e clique em **Instalar**.
10. Aguarde o download e a instalação. Reinicie o Windows se o instalador solicitar.
11. Abra o **Visual Studio Community**. O login com uma conta Microsoft pode ser feito, mas não é obrigatório para iniciar o projeto.
12. No menu **Ajuda → Sobre o Microsoft Visual Studio**, confirme que a versão instalada começa com `18.` ou é superior.
13. Na tela inicial, clique em **Criar um novo projeto** e pesquise por `API Web do ASP.NET Core`.
14. Confirme que esse template aparece. Avance somente até a tela de seleção de Framework e confira se **.NET 8.0** e **.NET 10.0** estão disponíveis. Cancele a criação; esta etapa serve apenas para validar a instalação.

Se o template ou o .NET 10 não aparecer:

1. Feche o Visual Studio.
2. Abra **Visual Studio Installer** pelo menu Iniciar.
3. Atualize a instalação Community se a versão for anterior à `18.0`.
4. Clique em **Modificar**.
5. Marque **ASP.NET e desenvolvimento Web**, confirme o componente de **SDK do .NET** e conclua a modificação. Depois, repita as instalações e verificações dos SDKs 8 e 10 descritas na próxima seção.

---

### 15.3.4 Instalando e verificando os SDKs do .NET 8 e do .NET 10

Mesmo que o Visual Studio tenha instalado componentes do .NET, instale e verifique os dois SDKs para garantir que eles estejam disponíveis também no terminal.

#### Instalar o SDK do .NET 8

1. Abra <https://dotnet.microsoft.com/pt-br/download/dotnet/8.0>.
2. Localize a seção **Criar aplicativos — SDK**.
3. Na versão mais recente do **SDK 8.0**, localize a linha **Windows**.
4. Em **Instaladores**, clique em **x64**.
5. Abra o arquivo `.exe`, autorize a instalação, clique em **Instalar** e aguarde a conclusão.

#### Instalar o SDK do .NET 10

1. Abra <https://dotnet.microsoft.com/pt-br/download/dotnet/10.0>.
2. Localize a seção **Criar aplicativos — SDK**.
3. Na versão mais recente do **SDK 10.0**, localize a linha **Windows**.
4. Em **Instaladores**, clique em **x64**, a mesma arquitetura usada no SDK 8.
5. Abra o arquivo `.exe`, autorize a instalação, clique em **Instalar** e aguarde a conclusão.
6. Não desinstale o SDK 8. Os dois devem permanecer instalados lado a lado.

#### Verificar os dois SDKs

1. Feche e abra novamente o Visual Studio, o PowerShell e qualquer Prompt de Comando que já estivesse aberto. Isso atualiza o ambiente usado pelos programas.
2. Abra um novo **PowerShell** e execute:

```bash
dotnet --list-sdks
dotnet --version
dotnet --info
dotnet new webapi --help
```

O comando `dotnet --list-sdks` precisa mostrar pelo menos uma linha `8.0.xxx` e outra `10.0.xxx`. Exemplo de formato:

```text
8.0.xxx [C:\Program Files\dotnet\sdk]
10.0.xxx [C:\Program Files\dotnet\sdk]
```

Os números no lugar de `xxx` mudam conforme as atualizações. Fora de uma pasta controlada por um arquivo `global.json`, `dotnet --version` normalmente mostrará `10.0.xxx`, porque é o SDK mais novo. A confirmação decisiva de que **os dois** estão instalados é a saída de `dotnet --list-sdks`.

Configure também o certificado HTTPS de desenvolvimento que será usado pela API:

```bash
dotnet dev-certs https --trust
```

Quando o Windows solicitar confirmação para confiar no certificado, aceite. Esse certificado é somente para o desenvolvimento local.

Se `dotnet --list-sdks` não mostrar as duas famílias de versão:

1. Feche todos os terminais e reinicie o Windows.
2. Abra um novo PowerShell e repita `dotnet --list-sdks`.
3. Se ainda faltar `8.0.xxx`, execute novamente o instalador do SDK 8 e escolha **Reparar**, quando essa opção for apresentada.
4. Se ainda faltar `10.0.xxx`, execute novamente o instalador do SDK 10 e escolha **Reparar**, quando essa opção for apresentada.
5. Não prossiga até que as versões `8.0.xxx` e `10.0.xxx` apareçam na lista.

---

### 15.3.5 Instalando o PostgreSQL na porta 5432

Antes da instalação, abra o PowerShell e confira se a porta está livre:

```powershell
Get-NetTCPConnection -LocalPort 5432 -State Listen -ErrorAction SilentlyContinue
```

- Se o comando não mostrar nada, a porta `5432` está livre.
- Se mostrar uma linha, já existe um programa escutando nessa porta. **Não escolha outra porta e não prossiga com a instalação ainda.** Identifique e encerre ou reconfigure o programa conflitante com segurança. Depois, repita o comando e só continue quando ele não mostrar nenhuma linha, confirmando que a porta `5432` está livre.

Agora instale:

1. Abra <https://www.enterprisedb.com/downloads/postgres-postgresql-downloads>.
2. Escolha uma versão estável do PostgreSQL que ofereça instalador para **Windows x86-64**.
3. Baixe e abra o instalador `.exe` como administrador.
4. Na tela inicial do assistente, clique em **Next**.
5. Mantenha o diretório de instalação sugerido e clique em **Next**.
6. Na seleção de componentes, mantenha marcados:
   - [x] **PostgreSQL Server**
   - [x] **pgAdmin 4**
   - [x] **Command Line Tools**
   - [ ] **Stack Builder** é opcional e não será necessário neste projeto.
7. Mantenha o diretório de dados sugerido e clique em **Next**.
8. Na tela de senha do superusuário do banco:
   - **Password:** `123456`
   - **Retype password:** `123456`
9. Na tela **Port**, digite exatamente:

```text
5432
```

10. Na tela de localidade, mantenha **Default locale**.
11. Revise o resumo, clique em **Next** e aguarde a instalação.
12. Ao final, desmarque a abertura do **Stack Builder**, se essa opção aparecer, e clique em **Finish**.

> 🔒 A senha `123456` foi definida para manter todos os computadores da aula com a mesma configuração. Ela é fraca e deve ser usada **somente neste ambiente local de estudo**. Nunca use essa senha em produção ou em um banco exposto à internet.

---

### 15.3.6 Conferindo o serviço e configurando o pgAdmin 4

#### Conferir o serviço do PostgreSQL

1. Pressione `Win + R`.
2. Digite `services.msc` e pressione Enter.
3. Procure um serviço com nome semelhante a `postgresql-x64-XX`, em que `XX` representa a versão instalada.
4. Confirme:
   - **Status:** `Em execução`
   - **Tipo de inicialização:** `Automático`
5. Se estiver parado, clique com o botão direito no serviço e escolha **Iniciar**.

Você também pode conferir no PowerShell:

```powershell
Get-Service -Name "postgresql*"
Test-NetConnection -ComputerName localhost -Port 5432
```

No segundo comando, o resultado esperado é:

```text
TcpTestSucceeded : True
```

#### Abrir e conectar o pgAdmin 4

1. Abra **pgAdmin 4** pelo menu Iniciar.
2. Se ele solicitar uma **senha mestra**, lembre-se: essa senha protege as credenciais salvas dentro do pgAdmin e não é a senha do banco. Para este computador de estudo, você pode usar `123456` também para não se confundir.
3. No painel esquerdo, expanda **Servers**.
4. Se o servidor criado pelo instalador já aparecer, clique nele e informe a senha `123456`.
5. Se nenhum servidor aparecer, clique com o botão direito em **Servers → Register → Server...** e preencha:

| Aba | Campo | Valor |
|---|---|---|
| **General** | Name | `PostgreSQL local` |
| **Connection** | Host name/address | `localhost` |
| **Connection** | Port | `5432` |
| **Connection** | Maintenance database | `postgres` |
| **Connection** | Username | `postgres` |
| **Connection** | Password | `123456` |
| **Connection** | Save password | marcado |

Clique em **Save**. O servidor deve aparecer conectado no painel esquerdo.

#### Criar o banco `movies`

1. Expanda o servidor conectado.
2. Clique com o botão direito em **Databases → Create → Database...**.
3. Em **Database**, digite `movies`.
4. Em **Owner**, selecione `postgres`.
5. Clique em **Save**.
6. Expanda **Databases** e confirme que `movies` aparece na lista. Se necessário, clique com o botão direito em **Databases → Refresh**.
7. Clique no banco `movies`, abra **Tools → Query Tool**, digite e execute:

```sql
SHOW port;
SELECT current_user, current_database();
```

Os resultados esperados são:

- porta: `5432`
- usuário atual: `postgres`
- banco atual: `movies`

A connection string que será usada neste projeto é:

```text
Host=localhost;Port=5432;Database=movies;Username=postgres;Password=123456
```

> 💡 A porta `5432` é a porta do **PostgreSQL**. Ela não é a porta HTTPS da Movies.API. A API receberá outra porta local quando for executada pelo Visual Studio ou pelo comando `dotnet run`.

---

### 15.3.7 Verificação final da preparação

Antes de seguir, confirme do zero:

- [ ] O Visual Studio Community 2026, versão `18.0` ou superior, abre normalmente.
- [ ] O template **API Web do ASP.NET Core** aparece no Visual Studio.
- [ ] A carga de trabalho **ASP.NET e desenvolvimento Web** está instalada.
- [ ] O Visual Studio oferece os frameworks **.NET 8.0** e **.NET 10.0**.
- [ ] `dotnet --list-sdks` mostra uma versão `8.0.xxx` e uma versão `10.0.xxx`.
- [ ] `dotnet --version` mostra `10.0.xxx` fora de uma pasta com `global.json`.
- [ ] `dotnet new webapi --help` funciona.
- [ ] O certificado HTTPS de desenvolvimento foi confiado.
- [ ] O serviço do PostgreSQL está em execução.
- [ ] `Test-NetConnection localhost -Port 5432` mostra `TcpTestSucceeded : True`.
- [ ] O pgAdmin conecta em `localhost:5432` com usuário `postgres` e senha `123456`.
- [ ] O banco `movies` existe e pertence ao usuário `postgres`.
- [ ] `SHOW port;` retorna `5432`.

Se todos os itens estiverem corretos, o computador está pronto para criar e executar a Movies.API.

---

Antes de começar, confirme:

- [ ] **.NET 10 SDK** instalado: `dotnet --version` → `10.0.x`
- [ ] **PostgreSQL** rodando na porta `5432`
- [ ] usuário `postgres` / senha `123456`
- [ ] **Visual Studio 2022+** ou **VS Code com C# Dev Kit**
- [ ] **CLI do EF Core**:
  ```bash
  dotnet tool install --global dotnet-ef --version 10.0.8
  ```

---

## 15.4 Criando o projeto

[⬆ Voltar ao sumário](#sumário-do-capítulo)

Você pode criar o projeto de **duas maneiras**: pela **interface do Visual Studio** (mais visual, recomendado para iniciantes) ou pelo **terminal** (mais rápido, recomendado quando você já dominar). Escolha a que preferir — o resultado é o mesmo.

---

### 15.4.1 🅰️ Opção A — Pelo Visual Studio (recomendado para iniciantes)

#### Passo 1 — Abrir o Visual Studio e criar projeto

1. Abra o **Visual Studio 2022** (ou superior).
2. Na tela inicial, clique em **"Criar um novo projeto"**.

#### Passo 2 — Escolher o template "API Web do ASP.NET Core"

Na janela **"Criar um novo projeto"**:

1. No campo de busca, digite: `API Web do ASP.NET Core` (ou `ASP.NET Core Web API` se estiver em inglês).
2. Selecione o template **"API Web do ASP.NET Core"** (ícone azul com um globo). **Cuidado** para não confundir com:
   - ❌ **"ASP.NET Core API Web (native AOT)"** — versão avançada, não use.
   - ❌ **"Aplicativo Web ASP.NET Core (Razor Pages)"** — não é API.
   - ❌ **"App de Inicialização Aspire"** — projeto fullstack, não é o que queremos.
3. Confirme que os filtros estão marcados como **C#**, **API**, **Web API**.
4. Clique em **"Próximo"**.

> 💡 Veja na imagem: é o template com os marcadores **"C# / Linux / macOS / Windows / API / Nuvem / Serviço / Web / Web API"**.

#### Passo 3 — Configurar o projeto

Na tela **"Configurar seu novo projeto"**:

| Campo | Valor |
|---|---|
| **Nome do projeto** | `Movies.API` |
| **Local** | escolha uma pasta (ex.: `C:\dev\backend`) |
| **Nome da solução** | `Movies.API` (deixe igual) |
| **Colocar solução e projeto no mesmo diretório** | ✅ marcado (opcional, mas simplifica) |

Clique em **"Próximo"**.

#### Passo 4 — Informações adicionais

Na tela **"Informações adicionais"**, preencha **exatamente assim**:

| Campo | Valor |
|---|---|
| **Estrutura (Framework)** | **.NET 10.0 (Suporte de longo prazo)** |
| **Tipo de autenticação** | **Nenhum** (vamos implementar JWT manualmente) |
| **Configurar para HTTPS** | ✅ marcado |
| **Habilitar suporte a OpenAPI** | ✅ marcado (gera o documento OpenAPI; a tela Swagger UI será adicionada por pacote) |
| **Não usar instruções de nível superior** | ❌ desmarcado |
| **Usar controladores (desmarque para usar APIs mínimas)** | ✅ **MARCADO** (importantíssimo!) |
| **Inscrever-se no contêiner do .NET Aspire** | ❌ desmarcado |
| **Habilitar contêiner do Docker** | ❌ desmarcado |

Clique em **"Criar"**.

> ⚠️ **Atenção ao "Usar controladores"**: se ficar **desmarcado**, o projeto usará Minimal APIs e a apostila não vai funcionar como descrito. **Marque essa opção.**

#### Passo 5 — Limpar arquivos de exemplo

O Visual Studio cria alguns arquivos de demonstração. Apague-os:

- `Controllers/WeatherForecastController.cs` → clique com o botão direito → **Excluir**.
- `WeatherForecast.cs` (na raiz) → **Excluir**.

#### Passo 6 — Instalar os pacotes NuGet pela interface

1. No **Solution Explorer**, clique com o botão direito no projeto **Movies.API** → **"Gerenciar Pacotes NuGet..."**.
2. Vá na aba **"Procurar"**.
3. Para cada pacote abaixo:
   - Digite o nome no campo de busca.
   - Selecione o pacote oficial (autor: **Microsoft** ou **Npgsql**).
   - **No painel da direita**, troque a versão para a indicada.
   - Clique em **"Instalar"** e aceite os termos quando pedir.

| Pacote                                          | Versão     |
| ----------------------------------------------- | ---------- |
| `Microsoft.AspNetCore.Authentication.JwtBearer` | **10.0.8** |
| `Microsoft.AspNetCore.OpenApi`                 | **10.0.8**  |
| `Microsoft.EntityFrameworkCore`                 | **10.0.8**  |
| `Microsoft.EntityFrameworkCore.Design`          | **10.0.8**  |
| `Microsoft.IdentityModel.Tokens`                | **8.19.1** |
| `Npgsql.EntityFrameworkCore.PostgreSQL`         | **10.0.2**  |
| `Swashbuckle.AspNetCore.SwaggerUI`              | **10.2.1**  |
| `System.IdentityModel.Tokens.Jwt`               | **8.19.1** |

> 💡 Para conferir tudo depois, abra o arquivo `Movies.API.csproj` (clique duplo no nome do projeto) e veja a lista de `<PackageReference>`.

> ℹ️ O template do ASP.NET Core 10 normalmente já inclui `Microsoft.AspNetCore.OpenApi` quando você marca suporte a OpenAPI. Mesmo assim, deixar a versão explícita ajuda a padronizar a apostila inteira.

#### Passo 7 — Rodar para testar

Pressione **F5** (ou clique no botão verde ▶ **"https"** no topo). O Visual Studio deve:

1. Compilar o projeto.
2. Abrir o navegador na URL do Swagger UI (`https://localhost:7XXX/swagger`) depois da configuração inicial abaixo.

Se aparecer a tela do Swagger UI, está tudo certo. Pare a execução com **Shift+F5** e siga para o Passo 1 do tutorial (criar `Controllers/HealthCheck.cs`).

---

### 15.4.2 🅱️ Opção B — Pelo terminal (CLI)

Mais rápido, ideal depois que você já estiver acostumado:

```bash
mkdir backend
cd backend
dotnet new webapi -n Movies.API --use-controllers --framework net10.0
cd Movies.API
```

Apague os arquivos `WeatherForecastController.cs` e `WeatherForecast.cs` que vêm de exemplo.

#### Instalando os pacotes via CLI

```bash
dotnet add package Microsoft.AspNetCore.Authentication.JwtBearer --version 10.0.8
dotnet add package Microsoft.AspNetCore.OpenApi --version 10.0.8
dotnet add package Microsoft.EntityFrameworkCore --version 10.0.8
dotnet add package Microsoft.EntityFrameworkCore.Design --version 10.0.8
dotnet add package Microsoft.IdentityModel.Tokens --version 8.19.1
dotnet add package Npgsql.EntityFrameworkCore.PostgreSQL --version 10.0.2
dotnet add package Swashbuckle.AspNetCore.SwaggerUI --version 10.2.1
dotnet add package System.IdentityModel.Tokens.Jwt --version 8.19.1
```

#### Configuração inicial para abrir o Swagger UI

Antes de testar a tela `/swagger`, confira se o `Program.cs` inicial está neste formato. Mais adiante, no Passo 25, vamos substituir este arquivo pela versão completa com JWT, repositórios, services e autenticação:

```csharp
var builder = WebApplication.CreateBuilder(args);

builder.Services.AddControllers();
builder.Services.AddOpenApi();

var app = builder.Build();

if (app.Environment.IsDevelopment())
{
    app.MapOpenApi();
    app.UseSwaggerUI(options =>
    {
        options.SwaggerEndpoint("/openapi/v1.json", "Movies.API v1");
    });
}

app.UseHttpsRedirection();
app.UseAuthorization();
app.MapControllers();
app.Run();
```

Com isso, o documento OpenAPI fica em `/openapi/v1.json` e a interface interativa fica em `/swagger`. A diferença é importante: o ASP.NET Core 10 gera o documento; o pacote `Swashbuckle.AspNetCore.SwaggerUI` fornece a página de testes.

> 💡 **Dica híbrida**: você também pode criar o projeto pela interface (Opção A) e instalar os pacotes pelo terminal (rodando os comandos acima dentro da pasta do projeto, no Visual Studio acesse pela aba **"Exibir → Terminal"**).

---

### 15.4.3 🛠️ Criando pastas no Visual Studio

Para criar as pastas que vamos usar (`Models`, `Controllers`, `Services`, etc.):

1. **Solution Explorer** → clique com o botão direito no projeto.
2. **Adicionar → Nova Pasta**.
3. Digite o nome (ex.: `Models`) e pressione Enter.

Para criar **subpastas** (ex.: `Request/Movies`):

1. Clique direito na pasta `Request` → **Adicionar → Nova Pasta** → `Movies`.

Para criar **classes** dentro de uma pasta:

1. Clique direito na pasta → **Adicionar → Classe...**
2. Digite o nome (ex.: `Movie.cs`) e clique em **Adicionar**.

> 💡 **Atalho mais rápido**: clique direito → **Adicionar → Novo Item...** → escolha **"Classe"** → digite o nome → **Adicionar**.



### 15.4.4 Estrutura final que vamos construir

```
Movies.API/
├── Authentication/      ← JwtSettings.cs, JwtAuthManager.cs
├── Controllers/         ← HealthCheck, Movie, Login, User
├── DatabaseContext/     ← DataContext.cs
├── Encrypt/             ← PasswordEncryptor.cs
├── Interfaces/Repository/ ← IRepositoryMovie, IRepositoryUser
├── Mappings/            ← MovieMap.cs, UserMap.cs
├── Migrations/          ← gerado pelo EF Core
├── Models/              ← Movie.cs, User.cs, Login.cs
├── Request/
│   ├── Authentication/  ← AuthRequest.cs
│   ├── Movies/          ← MovieCreateRequest.cs, MovieUpdateRequest.cs
│   └── Users/           ← UserCreateRequest.cs, UserUpdateRequest.cs
├── Services/            ← MovieService.cs, UserService.cs
├── appsettings.json
└── Program.cs           ← ÚLTIMO!
```

---

## 15.4.1 ✅ Passo 1 — `Controllers/HealthCheck.cs`

[⬆ Voltar ao sumário](#sumário-do-capítulo)

> **O primeiro arquivo do projeto deve ser o HealthCheck.** Antes de qualquer Model, Service ou Controller de negócio, criamos um endpoint **simples e independente** que prova que a aplicação está de pé. Se este endpoint não responder, nada mais vai funcionar — então melhor descobrir agora.

Crie a pasta `Controllers/` (se ainda não existir) e dentro dela o arquivo `HealthCheck.cs`:

```csharp
using Microsoft.AspNetCore.Mvc;

namespace Movies.API.Controllers;

[ApiController]
[Route("api/[controller]")]
public class HealthCheck : ControllerBase
{
    [HttpGet]
    public IActionResult Check()
    {
        return Ok("The API is working!");
    }
}
```

| Método | Rota | Resposta |
|---|---|---|
| GET | `/api/HealthCheck` | `200 OK` `"The API is working!"` |

### 15.4.1.1 🧪 Teste **agora**, antes de continuar

1. Rode com **F5** (Visual Studio) ou `dotnet run` (CLI).
2. Abra `https://localhost:PORTA/swagger`.
3. Expanda **HealthCheck → GET `/api/HealthCheck`** → **Try it out** → **Execute**.
4. Esperado: status `200` com corpo `"The API is working!"`.

Funcionou? Pare a execução (**Shift+F5** ou Ctrl+C) e siga para o Passo 2.

> 💡 **Por que isso é o primeiro arquivo?** Porque ele **não depende de nada** — sem banco, sem JWT, sem Models. Se quebrar aqui, é problema de **infraestrutura** (template errado, pacote faltando, porta ocupada). Resolver isso agora é muito mais fácil do que descobrir lá no fim, depois de já ter escrito 20 arquivos.

---

## 15.4.2 ✅ Passo 2 — `Models/Movie.cs`

[⬆ Voltar ao sumário](#sumário-do-capítulo)

> Models são apenas representações de dados — não dependem de nada além da própria linguagem.

```csharp
namespace Movies.API.Models;

public class Movie
{
    public int Id { get; set; }
    public string Title { get; set; } = string.Empty;
    public string PosterUrl { get; set; } = string.Empty;
    public string Overview { get; set; } = string.Empty;

    public Movie() { }

    public Movie(string title, string posterUrl, string overview)
    {
        Title = title;
        PosterUrl = posterUrl;
        Overview = overview;
    }
}
```

> 💡 O **construtor sem parâmetros** é exigido pelo EF Core para reconstruir objetos vindos do banco.

---

## 15.4.3 ✅ Passo 3 — `Models/User.cs`

[⬆ Voltar ao sumário](#sumário-do-capítulo)

```csharp
namespace Movies.API.Models;

public class User
{
    public int Id { get; set; }
    public string Username { get; set; } = string.Empty;
    public string Password { get; set; } = string.Empty;

    public User() { }

    public User(string username, string password)
    {
        Username = username;
        Password = password;
    }
}
```

> 🔒 O `Password` aqui guardará o **hash** da senha — nunca o texto puro.

---

## 15.4.4 ✅ Passo 4 — `Models/Login.cs`

[⬆ Voltar ao sumário](#sumário-do-capítulo)

```csharp
namespace Movies.API.Models;

public class Login
{
    public string Username { get; set; } = string.Empty;
    public string Password { get; set; } = string.Empty;
}
```

> POCO simples para representar credenciais (não vai para o banco).

---

## 15.4.5 ✅ Passo 5 — `Request/Movies/MovieCreateRequest.cs`

[⬆ Voltar ao sumário](#sumário-do-capítulo)

> **DTOs (Request)** existem para separar o que **entra pela API** do que vai para o **banco**.

```csharp
namespace Movies.API.Request.Movies;

public class MovieCreateRequest
{
    public string Title { get; set; } = string.Empty;
    public string PosterUrl { get; set; } = string.Empty;
    public string Overview { get; set; } = string.Empty;
}
```

---

## 15.4.6 ✅ Passo 6 — `Request/Movies/MovieUpdateRequest.cs`

[⬆ Voltar ao sumário](#sumário-do-capítulo)

```csharp
namespace Movies.API.Request.Movies;

public class MovieUpdateRequest
{
    public string Title { get; set; } = string.Empty;
    public string PosterUrl { get; set; } = string.Empty;
    public string Overview { get; set; } = string.Empty;
}
```

> ⚠️ Sim, neste projeto Create e Update são iguais. Em projetos reais, podem ser diferentes (Update permite só alguns campos, por exemplo).

---

## 15.4.7 ✅ Passo 7 — `Request/Users/UserCreateRequest.cs`

[⬆ Voltar ao sumário](#sumário-do-capítulo)

```csharp
namespace Movies.API.Request.Users;

public class UserCreateRequest
{
    public string Username { get; set; } = string.Empty;
    public string Password { get; set; } = string.Empty;
}
```

---

## 15.4.8 ✅ Passo 8 — `Request/Users/UserUpdateRequest.cs`

[⬆ Voltar ao sumário](#sumário-do-capítulo)

```csharp
namespace Movies.API.Request.Users;

public class UserUpdateRequest
{
    public string Username { get; set; } = string.Empty;
    public string Password { get; set; } = string.Empty;
}
```

---

## 15.4.9 ✅ Passo 9 — `Request/Authentication/AuthRequest.cs`

[⬆ Voltar ao sumário](#sumário-do-capítulo)

```csharp
namespace Movies.API.Request.Login;   // ← namespace é "Login", não "Authentication"!

public class AuthRequest
{
    public string Username { get; set; } = string.Empty;
    public string Password { get; set; } = string.Empty;
}
```

> ⚠️ **Atenção peculiar**: o arquivo está em `Request/Authentication/`, mas o **namespace** é `Movies.API.Request.Login`. Isso é importante para o `LoginController` importar corretamente.

---

## 15.4.10 ✅ Passo 10 — `Encrypt/PasswordEncryptor.cs`

[⬆ Voltar ao sumário](#sumário-do-capítulo)

> **Criptografa senhas com SHA-256 + Base64.** Sempre antes de salvar, sempre antes de comparar.

```csharp
using System.Security.Cryptography;
using System.Text;

namespace Movies.API.Encrypt;

public static class PasswordEncryptor
{
    public static string EncryptPassword(string password)
    {
        if (string.IsNullOrEmpty(password))
            throw new ArgumentException("Senha não pode ser vazia");

        using var sha256 = SHA256.Create();
        var bytes = sha256.ComputeHash(Encoding.UTF8.GetBytes(password));
        return Convert.ToBase64String(bytes);
    }

    public static bool VerifyPassword(string password, string hashedPassword)
    {
        if (string.IsNullOrEmpty(password) || string.IsNullOrEmpty(hashedPassword))
            return false;

        var encryptedInput = EncryptPassword(password);
        return encryptedInput == hashedPassword;
    }
}
```

---

## 15.4.11 ✅ Passo 11 — `Authentication/JwtSettings.cs`

[⬆ Voltar ao sumário](#sumário-do-capítulo)

> POCO que **espelha** a seção `JwtSettings` do `appsettings.json`.

```csharp
namespace Movies.API.Authentication;

/// Classe que representa as configurações do JWT (JSON Web Token)
public class JwtSettings
{
   /// Chave secreta utilizada para assinar e validar os tokens JWT
    public string Key { get; set; } = string.Empty;
    /// Emissor do token - identifica quem criou o token
    public string Issuer { get; set; } = string.Empty;
    /// Audiência do token - identifica para quem o token é destinado
    public string Audience { get; set; } = string.Empty;
    /// Duração do token em minutos - define por quanto tempo o token será válido
    public double DurationMinutes { get; set; }
}
```

---

## 15.4.12 ✅ Passo 12 — `appsettings.json`

[⬆ Voltar ao sumário](#sumário-do-capítulo)

> Configurações da aplicação. **Estrutura precisa bater** com `JwtSettings`.

```json
{
  "Logging": {
    "LogLevel": {
      "Default": "Information",
      "Microsoft.AspNetCore": "Warning"
    }
  },
  "AllowedHosts": "*",
  "ConnectionStrings": {
    "DefaultConnection": "Host=localhost;Port=5432;Database=movies;Username=postgres;Password=123456"
  },
  "JwtSettings": {
    "Key": "YourStrongSecretKeyHere1234567890",
    "Issuer": "Movies.API",
    "Audience": "Movies.API",
    "DurationMinutes": 60
  }
}
```

> ⚠️ A `Key` precisa ter **pelo menos 32 caracteres**. Em produção, use uma chave aleatória forte.

---

## 15.4.13 ✅ Passo 13 — `Mappings/MovieMap.cs`

[⬆ Voltar ao sumário](#sumário-do-capítulo)

> Diz ao EF Core **como mapear** `Movie` para a tabela `movies`.

```csharp
using Microsoft.EntityFrameworkCore;
using Microsoft.EntityFrameworkCore.Metadata.Builders;
using Movies.API.Models;

namespace Movies.API.Mappings;

public class MovieMap : IEntityTypeConfiguration<Movie>
{
    public void Configure(EntityTypeBuilder<Movie> builder)
    {
        builder.ToTable("movies");
        builder.HasKey(x => x.Id);

        builder.Property(x => x.Id).HasColumnName("id");
        builder.Property(x => x.Title)
               .HasColumnName("title")
               .HasMaxLength(100)
               .IsRequired();
        builder.Property(x => x.PosterUrl)
               .HasColumnName("poster_url")
               .HasMaxLength(255)
               .IsRequired();
        builder.Property(x => x.Overview)
               .HasColumnName("overview")
               .IsRequired();
    }
}
```

---

## 15.4.14 ✅ Passo 14 — `Mappings/UserMap.cs`

[⬆ Voltar ao sumário](#sumário-do-capítulo)

```csharp
using Microsoft.EntityFrameworkCore;
using Microsoft.EntityFrameworkCore.Metadata.Builders;
using Movies.API.Models;

namespace Movies.API.Mappings;

public class UserMap : IEntityTypeConfiguration<User>
{
    public void Configure(EntityTypeBuilder<User> builder)
    {
        builder.ToTable("users");
        builder.HasKey(x => x.Id);

        builder.Property(x => x.Id).HasColumnName("id");
        builder.Property(x => x.Username)
               .HasColumnName("username")
               .HasMaxLength(50)
               .IsRequired();
        builder.Property(x => x.Password)
               .HasColumnName("password")
               .HasMaxLength(100)
               .IsRequired();
    }
}
```

---

## 15.4.15 ✅ Passo 15 — `Authentication/JwtAuthManager.cs`

[⬆ Voltar ao sumário](#sumário-do-capítulo)

> Gera o JWT assinado quando o login dá certo.

```csharp
using Microsoft.IdentityModel.Tokens;
using System.IdentityModel.Tokens.Jwt;
using System.Security.Claims;
using System.Text;

namespace Movies.API.Authentication;

public static class JwtAuthManager
{
    public static string GenerateToken(string userName)
    {
        IConfigurationRoot configuration = new ConfigurationBuilder()
            .SetBasePath(Directory.GetCurrentDirectory())
            .AddJsonFile("appsettings.json")
            .Build();

        var jwtSettings = configuration.GetSection("JwtSettings").Get<JwtSettings>()
            ?? throw new InvalidOperationException("JwtSettings não configurado");

        if (string.IsNullOrEmpty(jwtSettings.Key))
            throw new InvalidOperationException("JwtSettings.Key vazia");

        var key = Encoding.ASCII.GetBytes(jwtSettings.Key);

        var claims = new List<Claim>
        {
            new Claim(ClaimTypes.Name, userName)
        };

        var tokenDescriptor = new SecurityTokenDescriptor
        {
            Subject = new ClaimsIdentity(claims),
            Expires = DateTime.UtcNow.AddMinutes(jwtSettings.DurationMinutes),
            Issuer = jwtSettings.Issuer,
            Audience = jwtSettings.Audience,
            SigningCredentials = new SigningCredentials(
                new SymmetricSecurityKey(key),
                SecurityAlgorithms.HmacSha256)
        };

        var tokenHandler = new JwtSecurityTokenHandler();
        var token = tokenHandler.CreateToken(tokenDescriptor);
        return tokenHandler.WriteToken(token);
    }
}
```

---

## 15.4.16 ✅ Passo 16 — `DatabaseContext/DataContext.cs`

[⬆ Voltar ao sumário](#sumário-do-capítulo)

> O **coração da persistência**. Conecta a aplicação ao PostgreSQL.

```csharp
using Microsoft.EntityFrameworkCore;
using Movies.API.Mappings;
using Movies.API.Models;

namespace Movies.API.DatabaseContext;

public class DataContext : DbContext
{
    public DbSet<User> Users { get; set; }
    public DbSet<Movie> Movies { get; set; }

    protected override void OnConfiguring(DbContextOptionsBuilder optionsBuilder)
    {
        IConfigurationRoot configuration = new ConfigurationBuilder()
            .SetBasePath(Directory.GetCurrentDirectory())
            .AddJsonFile("appsettings.json")
            .Build();

        var connectionString = configuration.GetConnectionString("DefaultConnection");
        optionsBuilder.UseNpgsql(connectionString);
    }

    protected override void OnModelCreating(ModelBuilder modelBuilder)
    {
        modelBuilder.ApplyConfiguration(new UserMap());
        modelBuilder.ApplyConfiguration(new MovieMap());
    }
}
```

---

## 15.4.17 ✅ Passo 17 — Migrations

[⬆ Voltar ao sumário](#sumário-do-capítulo)

> Agora que `DataContext` + Mappings + Models existem, podemos gerar a migration.

```bash
dotnet ef migrations add DatabaseCreation
dotnet ef database update
```

Verifique no **pgAdmin**: as tabelas `movies` e `users` devem aparecer no banco `movies`.

> Se der erro:
> - PostgreSQL não está rodando? → Inicie o serviço.
> - Banco `movies` não existe? → Crie no pgAdmin.
> - Senha errada? → Confira o `appsettings.json`.

---

## 15.4.18 ✅ Passo 18 — `Interfaces/Repository/IRepositoryMovie.cs`

[⬆ Voltar ao sumário](#sumário-do-capítulo)

> **Contrato** que o `MovieService` vai implementar.

```csharp
using Movies.API.Models;
using Movies.API.Request.Movies;

namespace Movies.API.Interfaces.Repository;

public interface IRepositoryMovie
{
    bool Create(MovieCreateRequest movie);
    Movie? GetById(int id);
    bool Update(int id, MovieUpdateRequest movie);
    bool Delete(int id);
    List<Movie> GetAll();
}
```

---

## 15.4.19 ✅ Passo 19 — `Interfaces/Repository/IRepositoryUser.cs`

[⬆ Voltar ao sumário](#sumário-do-capítulo)

```csharp
using Movies.API.Models;
using Movies.API.Request.Users;

namespace Movies.API.Interfaces.Repository;

public interface IRepositoryUser
{
    bool Create(UserCreateRequest user);
    User? GetById(int id);
    bool Update(int id, UserUpdateRequest user);
    bool Delete(int id);
    IEnumerable<User> GetAll();
}
```

---

## 15.4.20 ✅ Passo 20 — `Services/MovieService.cs`

[⬆ Voltar ao sumário](#sumário-do-capítulo)

> Implementa o contrato e fala com o banco via `DataContext`.

```csharp
using Microsoft.EntityFrameworkCore;
using Movies.API.DatabaseContext;
using Movies.API.Interfaces.Repository;
using Movies.API.Models;
using Movies.API.Request.Movies;

namespace Movies.API.Services;

public class MovieService : IRepositoryMovie
{
    public bool Create(MovieCreateRequest request)
    {
        using var connection = new DataContext();
        try
        {
            var movie = new Movie(request.Title, request.PosterUrl, request.Overview);
            connection.Movies.Add(movie);
            connection.SaveChanges();
            return true;
        }
        catch (Exception ex)
        {
            Console.WriteLine(ex.Message);
            return false;
        }
    }

    public Movie? GetById(int id)
    {
        using var connection = new DataContext();
        try
        {
            return connection.Movies.AsNoTracking().FirstOrDefault(m => m.Id == id);
        }
        catch (Exception ex)
        {
            Console.WriteLine(ex.Message);
            return null;
        }
    }

    public bool Update(int id, MovieUpdateRequest request)
    {
        using var connection = new DataContext();
        try
        {
            var movie = connection.Movies.FirstOrDefault(m => m.Id == id);
            if (movie == null) return false;

            movie.Title = request.Title;
            movie.PosterUrl = request.PosterUrl;
            movie.Overview = request.Overview;
            connection.SaveChanges();
            return true;
        }
        catch (Exception ex)
        {
            Console.WriteLine(ex.Message);
            return false;
        }
    }

    public bool Delete(int id)
    {
        using var connection = new DataContext();
        try
        {
            var movie = connection.Movies.FirstOrDefault(m => m.Id == id);
            if (movie == null) return false;

            connection.Movies.Remove(movie);
            connection.SaveChanges();
            return true;
        }
        catch (Exception ex)
        {
            Console.WriteLine(ex.Message);
            return false;
        }
    }

    public List<Movie> GetAll()
    {
        using var connection = new DataContext();
        try
        {
            return connection.Movies.AsNoTracking().ToList();
        }
        catch (Exception ex)
        {
            Console.WriteLine(ex.Message);
            return new List<Movie>();
        }
    }
}
```

> 💡 **Padrões aplicados**:
> - `using var` → fecha conexão automaticamente.
> - `AsNoTracking()` em leituras → mais performance.
> - `try/catch` → API não quebra com exceções.

---

## 15.4.21 ✅ Passo 21 — `Services/UserService.cs`

[⬆ Voltar ao sumário](#sumário-do-capítulo)

> A **diferença chave** em relação ao `MovieService`: senha é **encriptada** antes de salvar.

```csharp
using Microsoft.EntityFrameworkCore;
using Movies.API.DatabaseContext;
using Movies.API.Encrypt;
using Movies.API.Interfaces.Repository;
using Movies.API.Models;
using Movies.API.Request.Users;

namespace Movies.API.Services;

public class UserService : IRepositoryUser
{
    public bool Create(UserCreateRequest request)
    {
        using var connection = new DataContext();
        try
        {
            var hash = PasswordEncryptor.EncryptPassword(request.Password);
            var user = new User(request.Username, hash);
            connection.Users.Add(user);
            connection.SaveChanges();
            return true;
        }
        catch (Exception ex)
        {
            Console.WriteLine(ex.Message);
            return false;
        }
    }

    public User? GetById(int id)
    {
        using var connection = new DataContext();
        try
        {
            return connection.Users.AsNoTracking().FirstOrDefault(u => u.Id == id);
        }
        catch (Exception ex)
        {
            Console.WriteLine(ex.Message);
            return null;
        }
    }

    public bool Update(int id, UserUpdateRequest request)
    {
        using var connection = new DataContext();
        try
        {
            var user = connection.Users.FirstOrDefault(u => u.Id == id);
            if (user == null) return false;

            user.Username = request.Username;
            user.Password = PasswordEncryptor.EncryptPassword(request.Password);
            connection.SaveChanges();
            return true;
        }
        catch (Exception ex)
        {
            Console.WriteLine(ex.Message);
            return false;
        }
    }

    public bool Delete(int id)
    {
        using var connection = new DataContext();
        try
        {
            var user = connection.Users.FirstOrDefault(u => u.Id == id);
            if (user == null) return false;

            connection.Users.Remove(user);
            connection.SaveChanges();
            return true;
        }
        catch (Exception ex)
        {
            Console.WriteLine(ex.Message);
            return false;
        }
    }

    public IEnumerable<User> GetAll()
    {
        using var connection = new DataContext();
        try
        {
            return connection.Users.AsNoTracking().ToList();
        }
        catch (Exception ex)
        {
            Console.WriteLine(ex.Message);
            return new List<User>();
        }
    }
}
```

---

## 15.4.22 ✅ Passo 22 — `Controllers/MovieController.cs`

[⬆ Voltar ao sumário](#sumário-do-capítulo)

```csharp
using Microsoft.AspNetCore.Mvc;
using Movies.API.Request.Movies;
using Movies.API.Services;

namespace Movies.API.Controllers;

[ApiController]
[Route("api/[controller]")]
public class MovieController : ControllerBase
{
    private readonly MovieService _service = new();

    [HttpPost]
    public IActionResult Create([FromBody] MovieCreateRequest request)
    {
        return _service.Create(request)
            ? Ok("Movie created with success!")
            : BadRequest("Failed to create movie");
    }

    [HttpGet("{id}")]
    public IActionResult GetById(int id)
    {
        var movie = _service.GetById(id);
        return movie == null ? NotFound() : Ok(movie);
    }

    [HttpPut("{id}")]
    public IActionResult Update(int id, [FromBody] MovieUpdateRequest request)
    {
        return _service.Update(id, request)
            ? Ok("Updated!")
            : BadRequest("Failed to update");
    }

    [HttpDelete("{id}")]
    public IActionResult Delete(int id)
    {
        return _service.Delete(id) ? Ok("Deleted!") : BadRequest("Failed to delete");
    }

    [HttpGet("get-all")]
    public IActionResult GetAll() => Ok(_service.GetAll());
}
```

> ℹ️ Note que **`MovieController` não tem `[Authorize]`** — está aberto.

---

## 15.4.23 ✅ Passo 23 — `Controllers/LoginController.cs`

[⬆ Voltar ao sumário](#sumário-do-capítulo)

```csharp
using Microsoft.AspNetCore.Mvc;
using Microsoft.EntityFrameworkCore;
using Movies.API.Authentication;
using Movies.API.DatabaseContext;
using Movies.API.Encrypt;
using Movies.API.Request.Login;

namespace Movies.API.Controllers;

[ApiController]
[Route("api/[controller]")]
public class LoginController : ControllerBase
{
    [HttpPost]
    public IActionResult Login([FromBody] AuthRequest request)
    {
        using var connection = new DataContext();

        var hash = PasswordEncryptor.EncryptPassword(request.Password);

        var user = connection.Users
            .AsNoTracking()
            .FirstOrDefault(u => u.Username == request.Username && u.Password == hash);

        if (user == null)
            return BadRequest("Login failed!");

        var token = JwtAuthManager.GenerateToken(user.Username);
        return Ok($"Login successfull! Jwt: {token}");
    }
}
```

---

## 15.4.24 ✅ Passo 24 — `Controllers/UserController.cs`

[⬆ Voltar ao sumário](#sumário-do-capítulo)

> 🔒 **Todo o controller é protegido por `[Authorize]`** — exige token JWT válido.

```csharp
using Microsoft.AspNetCore.Authorization;
using Microsoft.AspNetCore.Mvc;
using Movies.API.Request.Users;
using Movies.API.Services;

namespace Movies.API.Controllers;

[ApiController]
[Route("api/[controller]")]
[Authorize]
public class UserController : ControllerBase
{
    private readonly UserService _service = new();

    [HttpPost]
    public IActionResult Create([FromBody] UserCreateRequest request)
    {
        return _service.Create(request)
            ? Ok("User created with success!")
            : BadRequest("Failed");
    }

    [HttpGet("{id}")]
    public IActionResult GetById(int id)
    {
        var user = _service.GetById(id);
        return user == null ? NotFound() : Ok(user);
    }

    [HttpPut("{id}")]
    public IActionResult Update(int id, [FromBody] UserUpdateRequest request)
    {
        return _service.Update(id, request) ? Ok("Updated!") : BadRequest("Failed");
    }

    [HttpDelete("{id}")]
    public IActionResult Delete(int id)
    {
        return _service.Delete(id) ? Ok("Deleted!") : BadRequest("Failed");
    }

    [HttpGet("get-all")]
    public IActionResult GetAll() => Ok(_service.GetAll());
}
```

---

## 15.4.25 ✅ Passo 25 — `Program.cs` (POR ÚLTIMO)

[⬆ Voltar ao sumário](#sumário-do-capítulo)

> **Depende de TUDO acima.** Por isso é o último.

```csharp
using System.Text;
using Microsoft.AspNetCore.Authentication;
using Microsoft.AspNetCore.Authentication.JwtBearer;
using Microsoft.AspNetCore.OpenApi;
using Microsoft.IdentityModel.Tokens;
using Microsoft.OpenApi;
using Movies.API.Authentication;

var builder = WebApplication.CreateBuilder(args);

builder.Services.AddControllers();

// 1) JWT
var jwtSettings = builder.Configuration.GetSection("JwtSettings").Get<JwtSettings>()
    ?? throw new InvalidOperationException("JwtSettings não configurado");

builder.Services.AddAuthentication(JwtBearerDefaults.AuthenticationScheme)
    .AddJwtBearer(options =>
    {
        options.TokenValidationParameters = new TokenValidationParameters
        {
            ValidateIssuer = true,
            ValidateAudience = true,
            ValidateLifetime = true,
            ValidateIssuerSigningKey = true,
            ValidIssuer = jwtSettings.Issuer,
            ValidAudience = jwtSettings.Audience,
            IssuerSigningKey = new SymmetricSecurityKey(
                Encoding.UTF8.GetBytes(jwtSettings.Key))
        };
    });

// 2) OpenAPI com suporte a Bearer
builder.Services.AddOpenApi(options =>
{
    options.AddDocumentTransformer<BearerSecuritySchemeTransformer>();
});

var app = builder.Build();

if (app.Environment.IsDevelopment())
{
    app.MapOpenApi();
    app.UseSwaggerUI(options =>
    {
        options.SwaggerEndpoint("/openapi/v1.json", "Movies.API v1");
    });
}

app.UseHttpsRedirection();

// 3) ORDEM OBRIGATÓRIA: Authentication ANTES de Authorization
app.UseAuthentication();
app.UseAuthorization();

app.MapControllers();
app.Run();

internal sealed class BearerSecuritySchemeTransformer(
    IAuthenticationSchemeProvider authenticationSchemeProvider) : IOpenApiDocumentTransformer
{
    public async Task TransformAsync(
        OpenApiDocument document,
        OpenApiDocumentTransformerContext context,
        CancellationToken cancellationToken)
    {
        var authenticationSchemes = await authenticationSchemeProvider.GetAllSchemesAsync();

        if (!authenticationSchemes.Any(authScheme => authScheme.Name == JwtBearerDefaults.AuthenticationScheme))
            return;

        document.Components ??= new OpenApiComponents();
        document.Components.SecuritySchemes = new Dictionary<string, IOpenApiSecurityScheme>
        {
            [JwtBearerDefaults.AuthenticationScheme] = new OpenApiSecurityScheme
            {
                Type = SecuritySchemeType.Http,
                Scheme = "bearer",
                BearerFormat = "JWT",
                In = ParameterLocation.Header,
                Description = "Cole apenas o token JWT. A UI enviará o header Authorization: Bearer <token>."
            }
        };

        foreach (var pathItem in document.Paths.Values)
        {
            if (pathItem.Operations is null)
                continue;

            foreach (var operation in pathItem.Operations.Values)
            {
                operation.Security ??= [];
                operation.Security.Add(new OpenApiSecurityRequirement
                {
                    [new OpenApiSecuritySchemeReference(JwtBearerDefaults.AuthenticationScheme, document)] = []
                });
            }
        }
    }
}
```

Neste `Program.cs`, o documento OpenAPI é exposto em `/openapi/v1.json`. A tela `/swagger` vem do pacote `Swashbuckle.AspNetCore.SwaggerUI` e apenas consome esse documento. Como o esquema foi configurado como `type: http` e `scheme: bearer`, o botão **Authorize** espera o token puro; ele mesmo monta o header `Authorization: Bearer <token>`.

---

## 15.5 Rodando a aplicação

[⬆ Voltar ao sumário](#sumário-do-capítulo)

```bash
dotnet run
```

Acesse: <https://localhost:PORTA/swagger>

---

## 15.6 Testando o fluxo completo

[⬆ Voltar ao sumário](#sumário-do-capítulo)

### 15.6.1 Etapa 1 — Verifique o HealthCheck

`GET /api/HealthCheck` → deve responder `"The API is working!"`.

### 15.6.2 Etapa 2 — Crie um filme (público)

`POST /api/Movie`:
```json
{
  "title": "Matrix",
  "posterUrl": "https://exemplo.com/matrix.jpg",
  "overview": "Filme sobre realidade virtual"
}
```

`GET /api/Movie/get-all` → você verá o filme.

### 15.6.3 Etapa 3 — Crie um usuário (problema do "ovo e galinha")

`POST /api/User` exige autenticação. Mas você ainda não tem usuários para fazer login!

**Solução temporária**: insira um usuário manualmente no banco via pgAdmin:

```sql
-- Senha "123" hasheada em SHA256+Base64 = "pmWkWSBCL51Bfkhn79xPuKBKHz//H6B+mY6G9/eieuM="
INSERT INTO users (username, password)
VALUES ('admin', 'pmWkWSBCL51Bfkhn79xPuKBKHz//H6B+mY6G9/eieuM=');
```

> Em projetos reais, costuma-se **liberar temporariamente** o `POST /api/User` (com `[AllowAnonymous]`) ou criar um endpoint de **seed** público para o primeiro usuário.

### 15.6.4 Etapa 4 — Faça login

`POST /api/Login`:
```json
{ "username": "admin", "password": "123" }
```

Resposta:
```
Login successfull! Jwt: eyJhbGciOiJIUzI1NiIs...
```

### 15.6.5 Etapa 5 — Use o token

1. No Swagger UI, clique em **🔒 Authorize** no topo.
2. Cole somente o token: `eyJhbGciOiJIUzI1NiIs...` (sem a palavra `Bearer`).
3. Agora teste `GET /api/User/get-all` → deve listar os usuários.

Sem o token: `401 Unauthorized`. Com token expirado/inválido: também `401`.

---

## 15.7 Resumo da ordem de criação (cola rápida)

[⬆ Voltar ao sumário](#sumário-do-capítulo)

| # | Arquivo | Depende de |
|---|---|---|
| 1 | `Controllers/HealthCheck.cs` | nada (teste de saúde — **crie e teste primeiro**) |
| 2 | `Models/Movie.cs` | nada |
| 3 | `Models/User.cs` | nada |
| 4 | `Models/Login.cs` | nada |
| 5 | `Request/Movies/MovieCreateRequest.cs` | nada |
| 6 | `Request/Movies/MovieUpdateRequest.cs` | nada |
| 7 | `Request/Users/UserCreateRequest.cs` | nada |
| 8 | `Request/Users/UserUpdateRequest.cs` | nada |
| 9 | `Request/Authentication/AuthRequest.cs` | nada |
| 10 | `Encrypt/PasswordEncryptor.cs` | nada |
| 11 | `Authentication/JwtSettings.cs` | nada |
| 12 | `appsettings.json` | JwtSettings (estrutura) |
| 13 | `Mappings/MovieMap.cs` | Movie |
| 14 | `Mappings/UserMap.cs` | User |
| 15 | `Authentication/JwtAuthManager.cs` | JwtSettings |
| 16 | `DatabaseContext/DataContext.cs` | Models + Mappings |
| 17 | `Migrations/` (gerado) | DataContext |
| 18 | `Interfaces/Repository/IRepositoryMovie.cs` | Movie + Requests |
| 19 | `Interfaces/Repository/IRepositoryUser.cs` | User + Requests |
| 20 | `Services/MovieService.cs` | tudo acima de filmes |
| 21 | `Services/UserService.cs` | tudo + PasswordEncryptor |
| 22 | `Controllers/MovieController.cs` | MovieService |
| 23 | `Controllers/LoginController.cs` | DataContext + Encryptor + JwtManager + AuthRequest |
| 24 | `Controllers/UserController.cs` | UserService + JWT |
| 25 | `Program.cs` | **TUDO** |

---

## 15.8 Mapa de dependências (visual)

[⬆ Voltar ao sumário](#sumário-do-capítulo)

```
Models ──► Mappings ──► DataContext ──► Migrations
   │                          │
   │                          └────► Services ──► Controllers
   │                                    │              │
Requests ──────────────────────────────►│              │
                                                       │
JwtSettings ──► JwtAuthManager ────────────────────────┤
                                                       │
PasswordEncryptor ─────────────────────────────────────┤
                                                       ▼
                                                   Program.cs
```

---

## 15.9 Erros comuns e soluções

[⬆ Voltar ao sumário](#sumário-do-capítulo)

| Erro | Causa provável | Solução |
|---|---|---|
| `Connection refused` ao iniciar | PostgreSQL não está rodando | Inicie o serviço |
| `database "movies" does not exist` | Banco não criado | Crie via pgAdmin |
| `password authentication failed` | Senha errada | Confira `appsettings.json` |
| `No DbContext was found` no `dotnet ef` | Comando rodado da pasta errada | Rode da pasta do `.csproj` |
| Swagger UI sem botão "Authorize" | Transformador `BearerSecuritySchemeTransformer` não registrado no `AddOpenApi` | Reveja o `Program.cs` |
| `401 Unauthorized` mesmo com token | Token colado com `Bearer` no Swagger UI, token expirado ou chave diferente | No Swagger UI, cole só o JWT; em clientes manuais, envie `Authorization: Bearer <token>` |
| `IDX10720: Unable to create KeyedHashAlgorithm` | Chave JWT muito curta | Use ≥ 32 caracteres |

---

## 15.10 Próximos passos

[⬆ Voltar ao sumário](#sumário-do-capítulo)

Você acabou de construir uma API profissional. Daqui em diante, evolua-a:

1. **Validação de modelos** com Data Annotations (Cap. 10).
2. **Refatorar Services para usar DI** (`builder.Services.AddScoped<IRepositoryMovie, MovieService>()`).
3. **AutoMapper** para mapear DTO ↔ Model automaticamente.
4. **Migrar para BCrypt** em vez de SHA-256 puro.
5. **Adicionar paginação** em `GetAll`.
6. **Testes automatizados** com xUnit.
7. **Deploy** no Azure / AWS / Render.
8. **Frontend** (Vue, React, Angular) consumindo a API.

---

## 15.11 Resumo do capítulo

[⬆ Voltar ao sumário](#sumário-do-capítulo)

- Construímos uma API completa do zero ao funcional.
- Seguimos a **ordem de criação por dependência** — Controllers e `Program.cs` por último.
- Aplicamos **EF Core + PostgreSQL**, **JWT + OpenAPI + Swagger UI** e **camadas (Model, Mapping, Repository, Service, Controller)**.
- Vimos como testar tudo no Swagger UI.

---

## 15.11.1 🎓 Parabéns!

[⬆ Voltar ao sumário](#sumário-do-capítulo)

Você concluiu a apostila. Saiu do **zero absoluto** e chegou a uma **API profissional, autenticada, com banco de dados real e documentação interativa**.

Daqui pra frente: **construa, erre, conserte, repita**. É assim que se vira programador de verdade.

---

⬅️ **Voltar ao [Sumário](00-Index.md)**

---
[[1-index|Voltar para o index]]

---

> 🧭 **Navegação:** [⬅ Anterior](14-Autenticacao-JWT.md) · [📚 Índice](00-Index.md) · Fim ➡
> <br>Anterior: _Capítulo 14 — Autenticação com JWT_

---
title: Criar conta e projeto no Supabase
aliases: [Criar conta Supabase, Criar projeto Supabase]
tags: [supabase, conta, projeto, passo-a-passo]
modulo: 11
ordem: 2
---

# 11.2 🚀 Criar conta e projeto

> 🧭 **Navegação:** [⬅ Anterior](01-O-QUE-E-SUPABASE.md) · [📚 Índice](../INDICE.md) · [Próximo ➡](03-DADOS-DE-CONEXAO.md)
> <br>Anterior: _11.1 🧠 O que é o Supabase_
> <br>Próximo: _11.3 🔌 Dados de conexão_

## Sumário desta aula

_Clique em qualquer item para ir direto à seção. Em cada seção há um link “Voltar ao sumário”._

- [11.2.1 Passo 01 — Criar a conta](#1121-passo-01--criar-a-conta)
- [11.2.2 Passo 02 — Criar o projeto](#1122-passo-02--criar-o-projeto)
- [11.2.3 O que você deve ver no fim](#1123-o-que-você-deve-ver-no-fim)
- [11.2.4 Mapa do painel](#1124-mapa-do-painel)


Cada aluno cria **a sua própria conta**. Assim cada um tem o seu banco, sem mexer no do colega.

## 11.2.1 Passo 01 — Criar a conta

[⬆ Voltar ao sumário](#sumário-desta-aula)

1. Abra o navegador e entre em **supabase.com**.
2. Clique em **Start your project** (ou **Sign in** se já tiver conta).
3. Escolha como entrar:
   - **Continue with GitHub** (mais rápido para quem já tem GitHub), ou
   - **e-mail e senha**.
4. Se pedir, confirme o e-mail pela mensagem que chegar na sua caixa de entrada.

> [!NOTE] Organização
> O Supabase cria uma **organização** para a sua conta. Pode deixar o nome sugerido e o tipo **Personal**.

## 11.2.2 Passo 02 — Criar o projeto

[⬆ Voltar ao sumário](#sumário-desta-aula)

1. No painel, clique em **New project**.
2. Preencha:

| Campo | O que colocar |
|---|---|
| **Name** | `padaria` (nome livre) |
| **Database Password** | Clique em **Generate a password** ou crie uma forte |
| **Region** | Uma região próxima (a aula usou a dos EUA, `us-east`) |

3. Clique em **Create new project**.
4. Aguarde alguns minutos até o projeto ficar pronto.

> [!DANGER] Guarde a senha agora
> A **Database Password** aparece **uma vez**. Copie para um gerenciador de senhas ou anote em papel. Sem ela, o pgAdmin não conecta. Se perder, dá para redefinir em **Project Settings → Database**, mas isso é trabalho extra.

> [!TIP] Opções da tela de criação
> Na tela de criação existem caixas de opção sobre a **Data API** e sobre o **RLS automático**. Deixe as opções **padrão** e depois confira em [[08-SEGURANCA-RLS]].

## 11.2.3 O que você deve ver no fim

[⬆ Voltar ao sumário](#sumário-desta-aula)

- [ ] O painel do projeto aberto, com o nome `padaria`.
- [ ] No menu lateral esquerdo: **Table Editor**, **SQL Editor**, **Database**, **Authentication**, **Storage**.
- [ ] A senha guardada em lugar seguro.

## 11.2.4 Mapa do painel

[⬆ Voltar ao sumário](#sumário-desta-aula)

| Menu | Para quê |
|---|---|
| **Table Editor** | Ver e editar tabelas como planilha |
| **SQL Editor** | Escrever SQL no navegador |
| **Database** | Tabelas, extensões, conexões |
| **Authentication** | Usuários e login |
| **Storage** | Arquivos |
| **Project Settings → API Keys** | Chaves publishable e secret |

Próximo: [[03-DADOS-DE-CONEXAO]]

---

> 🧭 **Navegação:** [⬅ Anterior](01-O-QUE-E-SUPABASE.md) · [📚 Índice](../INDICE.md) · [Próximo ➡](03-DADOS-DE-CONEXAO.md)
> <br>Anterior: _11.1 🧠 O que é o Supabase_
> <br>Próximo: _11.3 🔌 Dados de conexão_

---
title: Conectar o pgAdmin ao Supabase
aliases: [Register Server Supabase, pgAdmin Supabase]
tags: [supabase, pgadmin, register-server, conexao]
modulo: 11
ordem: 4
---

# 11.4 🔗 Conectar o pgAdmin ao Supabase

> 🧭 **Navegação:** [⬅ Anterior](03-DADOS-DE-CONEXAO.md) · [📚 Índice](../INDICE.md) · [Próximo ➡](05-EXPORTAR-BANCO-LOCAL.md)
> <br>Anterior: _11.3 🔌 Dados de conexão_
> <br>Próximo: _11.5 📤 Exportar o banco local_

## Sumário desta aula

_Clique em qualquer item para ir direto à seção. Em cada seção há um link “Voltar ao sumário”._

- [11.4.1 Passo a passo (só mouse)](#1141-passo-a-passo-só-mouse)
- [11.4.2 Se der erro](#1142-se-der-erro)
- [11.4.3 Dicas](#1143-dicas)


Você vai **cadastrar um segundo servidor** no pgAdmin. O servidor local continua lá, intacto.

## 11.4.1 Passo a passo (só mouse)

[⬆ Voltar ao sumário](#sumário-desta-aula)

1. No pgAdmin, na árvore à esquerda, clique com o **botão direito em `Servers`**.
2. Escolha **Register → Server...**
3. Aba **General**:

| Campo | Valor |
|---|---|
| **Name** | `Supabase` |

4. Aba **Connection**:

| Campo | Valor |
|---|---|
| **Host name/address** | Host do pooler ([[03-DADOS-DE-CONEXAO]]) |
| **Port** | `5432` |
| **Maintenance database** | `postgres` |
| **Username** | `postgres.<ID-do-projeto>` |
| **Password** | A senha do banco |
| **Save password?** | Ligado (opcional) |

5. Clique em **Save**.
6. O servidor **Supabase** aparece na árvore. Abra **Supabase → Databases → postgres**.

```mermaid
flowchart TD
    S[Servers] --> L[PostgreSQL local]
    S --> SB[Supabase]
    SB --> D[Databases]
    D --> P[postgres]
    P --> SC[Schemas → public → Tables]
```

> [!SUCCESS] Como saber que deu certo
> Aparece **Supabase → Databases (1) → postgres** na árvore, sem mensagem de erro.

## 11.4.2 Se der erro

[⬆ Voltar ao sumário](#sumário-desta-aula)

| Mensagem | Causa | O que fazer |
|---|---|---|
| `Network is unreachable` | Você usou o host **direto** (IPv6) | Use o host do **Session pooler** |
| `password authentication failed` | Senha ou usuário errado | Confira se o usuário é `postgres.<ID>` e redigite a senha |
| `Tenant or user not found` | Usuário sem o ID do projeto | Use `postgres.<ID-do-projeto>` |

## 11.4.3 Dicas

[⬆ Voltar ao sumário](#sumário-desta-aula)

> [!TIP] Janela "Create - Server Group"
> Se abrir uma janela **Create - Server Group** sem querer, clique em **Close**. Você não precisa de grupo.

> [!TIP] Aviso "Request failed with status code 500"
> Um aviso vermelho com esse texto pode aparecer ao abrir ferramentas. Se o servidor está conectado, feche o aviso e abra de novo a aba do Query Tool.

Próximo: [[05-EXPORTAR-BANCO-LOCAL]]

---

> 🧭 **Navegação:** [⬅ Anterior](03-DADOS-DE-CONEXAO.md) · [📚 Índice](../INDICE.md) · [Próximo ➡](05-EXPORTAR-BANCO-LOCAL.md)
> <br>Anterior: _11.3 🔌 Dados de conexão_
> <br>Próximo: _11.5 📤 Exportar o banco local_

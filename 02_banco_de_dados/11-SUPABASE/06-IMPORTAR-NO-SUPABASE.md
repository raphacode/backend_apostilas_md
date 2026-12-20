---
title: Importar o arquivo no Supabase
aliases: [Rodar padaria.sql no Supabase, Importar padaria.sql]
tags: [supabase, importar, query-tool, pgadmin]
modulo: 11
ordem: 6
---

# 11.6 📥 Importar o `padaria.sql` no Supabase

> 🧭 **Navegação:** [⬅ Anterior](05-EXPORTAR-BANCO-LOCAL.md) · [📚 Índice](../INDICE.md) · [Próximo ➡](07-CONFERIR-MIGRACAO.md)
> <br>Anterior: _11.5 📤 Exportar o banco local_
> <br>Próximo: _11.7 ✅ Conferir a migração_

## Sumário desta aula

_Clique em qualquer item para ir direto à seção. Em cada seção há um link “Voltar ao sumário”._

- [11.6.1 Passo a passo](#1161-passo-a-passo)
- [11.6.2 Avisos que podem aparecer](#1162-avisos-que-podem-aparecer)
- [11.6.3 Para repetir do zero](#1163-para-repetir-do-zero)


Você vai abrir o arquivo dentro do **Query Tool do Supabase** e executar. Nada de copiar e colar.

> [!CAUTION] Confira o banco antes de executar
> Olhe o **título da aba** do Query Tool. Ele deve mostrar `postgres/postgres.<ID>@Supabase`. Se aparecer `padaria-b-max`, você abriu o Query Tool do banco **local**. Feche e abra no lugar certo. Esse é o mesmo cuidado de [[03-QUERY-TOOL-SEGURANCA]].

## 11.6.1 Passo a passo

[⬆ Voltar ao sumário](#sumário-desta-aula)

1. Na árvore, vá em **Supabase → Databases → postgres**.
2. Clique com o **botão direito** em `postgres` → **Query Tool**.
3. Confirme no título da aba: `...@Supabase`.
4. Clique no ícone de **pasta** (Open File), no topo do Query Tool.
5. Escolha o arquivo `padaria.sql`.
6. O conteúdo do arquivo aparece no editor.
7. **Apague a linha `\restrict ...`** (perto da linha 5). Se existir uma linha `\unrestrict ...` no final do arquivo (use **Ctrl+End**), apague também.
8. Aperte **F5** (ou clique no botão ▶ **Execute**).
9. Espere **Query returned successfully** na aba **Messages**.

```mermaid
flowchart LR
    A[Query Tool no Supabase] --> B[Open File: padaria.sql]
    B --> C[Apagar linhas com barra invertida]
    C --> D[F5]
    D --> E[Query returned successfully]
```

> [!NOTE] Linhas `\restrict`
> O `pg_dump` de versões recentes pode gerar linhas `\restrict` e `\unrestrict`. Elas são comandos do `psql`, não SQL, então o Query Tool não as entende.

## 11.6.2 Avisos que podem aparecer

[⬆ Voltar ao sumário](#sumário-desta-aula)

| Aviso | O que significa |
|---|---|
| `already exists` em algum objeto | Aviso, pode seguir |
| Erro em `CREATE TABLE` ou `INSERT` | Pare e chame o professor |

## 11.6.3 Para repetir do zero

[⬆ Voltar ao sumário](#sumário-desta-aula)

Se precisar rodar de novo, apague só as tabelas da Padaria antes:

```sql
DROP TABLE IF EXISTS itens_pedido, pedidos, produtos, clientes CASCADE;
```

> [!DANGER] `DROP` é destrutivo
> Confirme que você está no **Supabase** e no **seu** projeto. Reveja o [[01-CHECKLIST-SEGURANCA]] antes de qualquer `DROP`.

Próximo: [[07-CONFERIR-MIGRACAO]]

---

> 🧭 **Navegação:** [⬅ Anterior](05-EXPORTAR-BANCO-LOCAL.md) · [📚 Índice](../INDICE.md) · [Próximo ➡](07-CONFERIR-MIGRACAO.md)
> <br>Anterior: _11.5 📤 Exportar o banco local_
> <br>Próximo: _11.7 ✅ Conferir a migração_

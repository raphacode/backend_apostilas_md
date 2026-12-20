---
title: Conferir a migração
aliases: [Conferir Supabase, Contagem das tabelas]
tags: [supabase, conferencia, count, validacao]
modulo: 11
ordem: 7
---

# 11.7 ✅ Conferir a migração

> 🧭 **Navegação:** [⬅ Anterior](06-IMPORTAR-NO-SUPABASE.md) · [📚 Índice](../INDICE.md) · [Próximo ➡](08-SEGURANCA-RLS.md)
> <br>Anterior: _11.6 📥 Importar o padaria.sql no Supabase_
> <br>Próximo: _11.8 🔒 Segurança: RLS, senha e chaves_

## Sumário desta aula

_Clique em qualquer item para ir direto à seção. Em cada seção há um link “Voltar ao sumário”._

- [11.7.1 Ver as tabelas](#1171-ver-as-tabelas)
- [11.7.2 Contar as linhas](#1172-contar-as-linhas)
- [11.7.3 Testar uma consulta das aulas](#1173-testar-uma-consulta-das-aulas)
- [11.7.4 Conferir o banco conectado](#1174-conferir-o-banco-conectado)


Migrar não é terminar: é **provar** que os dados chegaram iguais.

## 11.7.1 Ver as tabelas

[⬆ Voltar ao sumário](#sumário-desta-aula)

1. Na árvore: **Supabase → Databases → postgres → Schemas → public → Tables**.
2. Clique com o botão direito em **Tables → Refresh**.
3. Devem aparecer: `clientes`, `itens_pedido`, `pedidos`, `produtos`.

## 11.7.2 Contar as linhas

[⬆ Voltar ao sumário](#sumário-desta-aula)

Abra um **Query Tool no Supabase** (confira `@Supabase` no título) e rode:

```sql
SELECT 'clientes' AS tabela, COUNT(*) FROM clientes
UNION ALL SELECT 'produtos', COUNT(*) FROM produtos
UNION ALL SELECT 'pedidos', COUNT(*) FROM pedidos
UNION ALL SELECT 'itens_pedido', COUNT(*) FROM itens_pedido;
```

> [!SUCCESS] Resultado esperado
> Rode a **mesma consulta** no banco local `padaria-b-max`. Os números precisam ser **idênticos**.

| Tabela | Local | Supabase | Igual? |
|---|---|---|---|
| `clientes` | | | [ ] |
| `produtos` | | | [ ] |
| `pedidos` | | | [ ] |
| `itens_pedido` | | | [ ] |

## 11.7.3 Testar uma consulta das aulas

[⬆ Voltar ao sumário](#sumário-desta-aula)

Use uma consulta de [[01-JOINS]] ou de [[03-GROUP-BY-AGREGACOES]] e compare o resultado com o local.

## 11.7.4 Conferir o banco conectado

[⬆ Voltar ao sumário](#sumário-desta-aula)

```sql
SELECT current_database() AS banco_conectado;
```

No Supabase o resultado é `postgres`.

> [!TIP] Se faltar linha
> Confira se você executou o arquivo **inteiro** (F5 sem selecionar parte do texto). Se só um trecho estiver selecionado, o pgAdmin executa apenas ele.

Próximo: [[08-SEGURANCA-RLS]]

---

> 🧭 **Navegação:** [⬅ Anterior](06-IMPORTAR-NO-SUPABASE.md) · [📚 Índice](../INDICE.md) · [Próximo ➡](08-SEGURANCA-RLS.md)
> <br>Anterior: _11.6 📥 Importar o padaria.sql no Supabase_
> <br>Próximo: _11.8 🔒 Segurança: RLS, senha e chaves_

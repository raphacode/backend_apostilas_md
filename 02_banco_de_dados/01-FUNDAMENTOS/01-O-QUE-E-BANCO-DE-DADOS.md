# 1.1 O que é banco de dados?

> 🧭 **Navegação:** [⬅ Anterior](../00-INICIO/02-PLANO-2-AULAS-14H.md) · [📚 Índice](../INDICE.md) · [Próximo ➡](02-TABELA-LINHA-COLUNA.md)
> <br>Anterior: _0.2 Plano — 2 aulas de 14h_
> <br>Próximo: _1.2 Tabela, linha, coluna e registro_

## Sumário desta aula

_Clique em qualquer item para ir direto à seção. Em cada seção há um link “Voltar ao sumário”._

- [1.1.1 SGBD](#111-sgbd)
- [1.1.2 Banco relacional](#112-banco-relacional)


Banco de dados é uma estrutura organizada para armazenar informações.

Exemplos:
- clientes;
- produtos;
- pedidos;
- estoque;
- fornecedores;
- pagamentos.

## 1.1.1 SGBD

[⬆ Voltar ao sumário](#sumário-desta-aula)
Sistema Gerenciador de Banco de Dados. Exemplos: PostgreSQL, MySQL, SQL Server, Oracle, SQLite.

## 1.1.2 Banco relacional

[⬆ Voltar ao sumário](#sumário-desta-aula)
Os dados ficam em tabelas relacionadas.

```text
clientes 1 ─── N pedidos
pedidos  1 ─── N itens_pedido
produtos 1 ─── N itens_pedido
```

Veja [[02-TABELA-LINHA-COLUNA]].

---

> 🧭 **Navegação:** [⬅ Anterior](../00-INICIO/02-PLANO-2-AULAS-14H.md) · [📚 Índice](../INDICE.md) · [Próximo ➡](02-TABELA-LINHA-COLUNA.md)
> <br>Anterior: _0.2 Plano — 2 aulas de 14h_
> <br>Próximo: _1.2 Tabela, linha, coluna e registro_

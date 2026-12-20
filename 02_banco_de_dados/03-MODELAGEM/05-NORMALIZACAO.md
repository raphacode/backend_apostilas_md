# 3.5 Normalização — visão prática

> 🧭 **Navegação:** [⬅ Anterior](04-TABELA-ASSOCIATIVA-N-N.md) · [📚 Índice](../INDICE.md) · [Próximo ➡](../04-SQL-BASICO/01-DDL-E-CONSTRAINTS.md)
> <br>Anterior: _3.4 Tabela associativa para N:N_
> <br>Próximo: _4.1 DDL e Constraints_

## Sumário desta aula

_Clique em qualquer item para ir direto à seção. Em cada seção há um link “Voltar ao sumário”._



Evite:

```text
pedido
cliente_nome
cliente_email
produto1
produto2
produto3
```

Prefira:

```text
clientes
pedidos
produtos
itens_pedido
```

Assim cada entidade possui sua própria tabela e os vínculos usam PK/FK.

A normalização ajuda a evitar duplicidade, inconsistência e manutenção difícil.

---

> 🧭 **Navegação:** [⬅ Anterior](04-TABELA-ASSOCIATIVA-N-N.md) · [📚 Índice](../INDICE.md) · [Próximo ➡](../04-SQL-BASICO/01-DDL-E-CONSTRAINTS.md)
> <br>Anterior: _3.4 Tabela associativa para N:N_
> <br>Próximo: _4.1 DDL e Constraints_

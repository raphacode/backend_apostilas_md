# 7.0 🏪 Projeto Banco `loja`

> 🧭 **Navegação:** [⬅ Anterior](../06-SQL-AVANCADO/05-DISTRIBUICAO-MODULO.md) · [📚 Índice](../INDICE.md) · [Próximo ➡](01-TABELA-CLIENTES.md)
> <br>Anterior: _6.5 Distribuindo produtos com módulo_
> <br>Próximo: _7.1 Tabela clientes_

## Sumário desta aula

_Clique em qualquer item para ir direto à seção. Em cada seção há um link “Voltar ao sumário”._

- [7.0.1 Tabelas](#701-tabelas)


```mermaid
erDiagram
    CLIENTES ||--o{ PEDIDOS : realiza
    PEDIDOS ||--|{ ITENS_PEDIDO : possui
    PRODUTOS ||--o{ ITENS_PEDIDO : aparece_em
```

## 7.0.1 Tabelas

[⬆ Voltar ao sumário](#sumário-desta-aula)
- [[01-TABELA-CLIENTES]]
- [[02-TABELA-PRODUTOS]]
- [[03-TABELA-PEDIDOS]]
- [[04-TABELA-ITENS-PEDIDO]]
- [[05-POPULAR-LOJA]]
- [[06-CONSULTAS-LOJA]]
- [[08-POPULAR-30-REGISTROS]]

---

> 🧭 **Navegação:** [⬅ Anterior](../06-SQL-AVANCADO/05-DISTRIBUICAO-MODULO.md) · [📚 Índice](../INDICE.md) · [Próximo ➡](01-TABELA-CLIENTES.md)
> <br>Anterior: _6.5 Distribuindo produtos com módulo_
> <br>Próximo: _7.1 Tabela clientes_

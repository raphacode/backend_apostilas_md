# 6.3 Subquery

> 🧭 **Navegação:** [⬅ Anterior](02-GENERATE-SERIES-MODULO-LPAD.md) · [📚 Índice](../INDICE.md) · [Próximo ➡](04-CROSS-JOIN-VALUES.md)
> <br>Anterior: _6.2 generate_series, %, LPAD, ::TEXT_
> <br>Próximo: _6.4 CROSS JOIN e VALUES_

## Sumário desta aula

_Clique em qualquer item para ir direto à seção. Em cada seção há um link “Voltar ao sumário”._



Subquery é uma consulta dentro de outra.

```sql
SELECT
    (SELECT COUNT(*) FROM clientes) AS total_clientes,
    (SELECT COUNT(*) FROM produtos) AS total_produtos,
    (SELECT COUNT(*) FROM pedidos) AS total_pedidos;
```

Cada subconsulta retorna um único valor.

`AS total_clientes` cria um nome amigável para a coluna resultante.

---

> 🧭 **Navegação:** [⬅ Anterior](02-GENERATE-SERIES-MODULO-LPAD.md) · [📚 Índice](../INDICE.md) · [Próximo ➡](04-CROSS-JOIN-VALUES.md)
> <br>Anterior: _6.2 generate_series, %, LPAD, ::TEXT_
> <br>Próximo: _6.4 CROSS JOIN e VALUES_

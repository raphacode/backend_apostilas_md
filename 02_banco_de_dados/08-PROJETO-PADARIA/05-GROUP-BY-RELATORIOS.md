# 8.5 Relatórios da Padaria

> 🧭 **Navegação:** [⬅ Anterior](04-JOINS-PADARIA.md) · [📚 Índice](../INDICE.md) · [Próximo ➡](06-DESAFIOS-PADARIA.md)
> <br>Anterior: _8.4 JOINs da Padaria_
> <br>Próximo: _8.6 Desafios da Padaria_

## Sumário desta aula

_Clique em qualquer item para ir direto à seção. Em cada seção há um link “Voltar ao sumário”._

- [8.5.1 Total de cada pedido](#851-total-de-cada-pedido)
- [8.5.2 Pedidos por cliente](#852-pedidos-por-cliente)
- [8.5.3 Produtos mais vendidos](#853-produtos-mais-vendidos)
- [8.5.4 Estoque por categoria](#854-estoque-por-categoria)
- [8.5.5 Clientes com pelo menos 2 pedidos](#855-clientes-com-pelo-menos-2-pedidos)
- [8.5.6 Menor preço de fornecedor por produto](#856-menor-preço-de-fornecedor-por-produto)


## 8.5.1 Total de cada pedido

[⬆ Voltar ao sumário](#sumário-desta-aula)
```sql
SELECT
    i.id_pedido,
    SUM(i.quantidade * i.preco_unit) AS total_pedido
FROM itens_pedido i
GROUP BY i.id_pedido
ORDER BY i.id_pedido;
```

## 8.5.2 Pedidos por cliente

[⬆ Voltar ao sumário](#sumário-desta-aula)
```sql
SELECT
    c.id_cliente,
    c.nome,
    COUNT(p.id_pedido) AS quantidade_pedidos
FROM clientes c
LEFT JOIN pedidos p
    ON p.id_cliente = c.id_cliente
GROUP BY
    c.id_cliente,
    c.nome
ORDER BY quantidade_pedidos DESC;
```

## 8.5.3 Produtos mais vendidos

[⬆ Voltar ao sumário](#sumário-desta-aula)
```sql
SELECT
    p.id_produto,
    p.nome,
    SUM(i.quantidade) AS unidades_vendidas
FROM produtos p
INNER JOIN itens_pedido i
    ON i.id_produto = p.id_produto
GROUP BY
    p.id_produto,
    p.nome
ORDER BY unidades_vendidas DESC;
```

## 8.5.4 Estoque por categoria

[⬆ Voltar ao sumário](#sumário-desta-aula)
```sql
SELECT
    c.nome AS categoria,
    SUM(p.estoque) AS estoque_total
FROM categorias c
INNER JOIN produtos p
    ON p.id_categoria = c.id_categoria
GROUP BY
    c.id_categoria,
    c.nome
ORDER BY estoque_total DESC;
```

## 8.5.5 Clientes com pelo menos 2 pedidos

[⬆ Voltar ao sumário](#sumário-desta-aula)
```sql
SELECT
    c.id_cliente,
    c.nome,
    COUNT(p.id_pedido) AS quantidade
FROM clientes c
INNER JOIN pedidos p
    ON p.id_cliente = c.id_cliente
GROUP BY
    c.id_cliente,
    c.nome
HAVING COUNT(p.id_pedido) >= 2;
```

## 8.5.6 Menor preço de fornecedor por produto

[⬆ Voltar ao sumário](#sumário-desta-aula)
```sql
SELECT
    p.id_produto,
    p.nome,
    MIN(pf.preco_compra) AS menor_preco_compra
FROM produtos p
INNER JOIN produto_fornecedor pf
    ON pf.id_produto = p.id_produto
GROUP BY
    p.id_produto,
    p.nome
ORDER BY menor_preco_compra;
```

---

> 🧭 **Navegação:** [⬅ Anterior](04-JOINS-PADARIA.md) · [📚 Índice](../INDICE.md) · [Próximo ➡](06-DESAFIOS-PADARIA.md)
> <br>Anterior: _8.4 JOINs da Padaria_
> <br>Próximo: _8.6 Desafios da Padaria_

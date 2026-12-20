# 7.6 Consultas do banco `loja`

> 🧭 **Navegação:** [⬅ Anterior](05-POPULAR-LOJA.md) · [📚 Índice](../INDICE.md) · [Próximo ➡](08-POPULAR-30-REGISTROS.md)
> <br>Anterior: _7.5 Popular completamente o banco loja_
> <br>Próximo: _7.8 Popular banco loja — 30 registros por tabela_

## Sumário desta aula

_Clique em qualquer item para ir direto à seção. Em cada seção há um link “Voltar ao sumário”._

- [7.6.1 Clientes](#761-clientes)
- [7.6.2 Produtos entre 100 e 500](#762-produtos-entre-100-e-500)
- [7.6.3 Clientes sem pedidos](#763-clientes-sem-pedidos)
- [7.6.4 Pedidos por cliente](#764-pedidos-por-cliente)
- [7.6.5 Total do pedido](#765-total-do-pedido)
- [7.6.6 Produtos mais vendidos](#766-produtos-mais-vendidos)


## 7.6.1 Clientes

[⬆ Voltar ao sumário](#sumário-desta-aula)
```sql
SELECT * FROM clientes ORDER BY id_cliente;
```

## 7.6.2 Produtos entre 100 e 500

[⬆ Voltar ao sumário](#sumário-desta-aula)
```sql
SELECT *
FROM produtos
WHERE preco BETWEEN 100 AND 500;
```

## 7.6.3 Clientes sem pedidos

[⬆ Voltar ao sumário](#sumário-desta-aula)
```sql
SELECT
    c.id_cliente,
    c.nome,
    c.sobrenome
FROM clientes c
LEFT JOIN pedidos p
    ON p.id_cliente = c.id_cliente
WHERE p.id_pedido IS NULL;
```

## 7.6.4 Pedidos por cliente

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

## 7.6.5 Total do pedido

[⬆ Voltar ao sumário](#sumário-desta-aula)
```sql
SELECT
    i.id_pedido,
    SUM(i.quantidade * i.preco_unit) AS total
FROM itens_pedido i
GROUP BY i.id_pedido
ORDER BY i.id_pedido;
```

## 7.6.6 Produtos mais vendidos

[⬆ Voltar ao sumário](#sumário-desta-aula)
```sql
SELECT
    p.id_produto,
    p.nome,
    SUM(i.quantidade) AS quantidade_vendida
FROM produtos p
INNER JOIN itens_pedido i
    ON i.id_produto = p.id_produto
GROUP BY
    p.id_produto,
    p.nome
ORDER BY quantidade_vendida DESC;
```

---

> 🧭 **Navegação:** [⬅ Anterior](05-POPULAR-LOJA.md) · [📚 Índice](../INDICE.md) · [Próximo ➡](08-POPULAR-30-REGISTROS.md)
> <br>Anterior: _7.5 Popular completamente o banco loja_
> <br>Próximo: _7.8 Popular banco loja — 30 registros por tabela_

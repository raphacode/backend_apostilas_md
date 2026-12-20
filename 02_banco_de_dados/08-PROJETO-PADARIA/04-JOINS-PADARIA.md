# 8.4 JOINs da Padaria

> 🧭 **Navegação:** [⬅ Anterior](03-POPULAR-PADARIA.md) · [📚 Índice](../INDICE.md) · [Próximo ➡](05-GROUP-BY-RELATORIOS.md)
> <br>Anterior: _8.3 Popular a Padaria_
> <br>Próximo: _8.5 Relatórios da Padaria_

## Sumário desta aula

_Clique em qualquer item para ir direto à seção. Em cada seção há um link “Voltar ao sumário”._

- [8.4.1 Pedido + cliente](#841-pedido--cliente)
- [8.4.2 Todos os clientes, mesmo sem pedido](#842-todos-os-clientes-mesmo-sem-pedido)
- [8.4.3 Produto + categoria](#843-produto--categoria)
- [8.4.4 Pedido completo](#844-pedido-completo)
- [8.4.5 N:N produto ↔ fornecedor](#845-nn-produto--fornecedor)


## 8.4.1 Pedido + cliente

[⬆ Voltar ao sumário](#sumário-desta-aula)
```sql
SELECT
    p.id_pedido,
    c.nome,
    c.sobrenome,
    p.status
FROM pedidos p
INNER JOIN clientes c
    ON c.id_cliente = p.id_cliente;
```

## 8.4.2 Todos os clientes, mesmo sem pedido

[⬆ Voltar ao sumário](#sumário-desta-aula)
```sql
SELECT
    c.id_cliente,
    c.nome,
    p.id_pedido
FROM clientes c
LEFT JOIN pedidos p
    ON p.id_cliente = c.id_cliente;
```

## 8.4.3 Produto + categoria

[⬆ Voltar ao sumário](#sumário-desta-aula)
```sql
SELECT
    p.id_produto,
    p.nome AS produto,
    c.nome AS categoria,
    p.preco
FROM produtos p
INNER JOIN categorias c
    ON c.id_categoria = p.id_categoria;
```

## 8.4.4 Pedido completo

[⬆ Voltar ao sumário](#sumário-desta-aula)
```sql
SELECT
    pe.id_pedido,
    cli.nome AS cliente,
    pro.nome AS produto,
    i.quantidade,
    i.preco_unit,
    i.quantidade * i.preco_unit AS subtotal
FROM pedidos pe
INNER JOIN clientes cli
    ON cli.id_cliente = pe.id_cliente
INNER JOIN itens_pedido i
    ON i.id_pedido = pe.id_pedido
INNER JOIN produtos pro
    ON pro.id_produto = i.id_produto
ORDER BY pe.id_pedido, pro.nome;
```

## 8.4.5 N:N produto ↔ fornecedor

[⬆ Voltar ao sumário](#sumário-desta-aula)
```sql
SELECT
    p.nome AS produto,
    f.razao_social AS fornecedor,
    pf.preco_compra,
    pf.prazo_dias
FROM produto_fornecedor pf
INNER JOIN produtos p
    ON p.id_produto = pf.id_produto
INNER JOIN fornecedores f
    ON f.id_fornecedor = pf.id_fornecedor
ORDER BY p.nome, pf.preco_compra;
```

---

> 🧭 **Navegação:** [⬅ Anterior](03-POPULAR-PADARIA.md) · [📚 Índice](../INDICE.md) · [Próximo ➡](05-GROUP-BY-RELATORIOS.md)
> <br>Anterior: _8.3 Popular a Padaria_
> <br>Próximo: _8.5 Relatórios da Padaria_

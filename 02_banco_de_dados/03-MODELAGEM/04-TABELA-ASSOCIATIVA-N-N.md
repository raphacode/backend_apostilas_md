# 3.4 Tabela associativa para `N:N`

> 🧭 **Navegação:** [⬅ Anterior](03-RELACIONAMENTOS.md) · [📚 Índice](../INDICE.md) · [Próximo ➡](05-NORMALIZACAO.md)
> <br>Anterior: _3.3 Relacionamentos_
> <br>Próximo: _3.5 Normalização — visão prática_

## Sumário desta aula

_Clique em qualquer item para ir direto à seção. Em cada seção há um link “Voltar ao sumário”._

- [3.4.1 PK composta](#341-pk-composta)
- [3.4.2 `ON DELETE CASCADE`](#342-on-delete-cascade)
- [3.4.3 `preco_unit`](#343-preco_unit)


```sql
CREATE TABLE itens_pedido (
    id_pedido BIGINT NOT NULL
        REFERENCES pedidos(id_pedido)
        ON DELETE CASCADE,

    id_produto BIGINT NOT NULL
        REFERENCES produtos(id_produto),

    quantidade INTEGER NOT NULL CHECK (quantidade > 0),

    preco_unit NUMERIC(10,2) NOT NULL CHECK (preco_unit >= 0),

    PRIMARY KEY (id_pedido, id_produto)
);
```

## 3.4.1 PK composta

[⬆ Voltar ao sumário](#sumário-desta-aula)
```sql
PRIMARY KEY (id_pedido, id_produto)
```

## 3.4.2 `ON DELETE CASCADE`

[⬆ Voltar ao sumário](#sumário-desta-aula)
Se o pedido for apagado, seus itens também são apagados.

## 3.4.3 `preco_unit`

[⬆ Voltar ao sumário](#sumário-desta-aula)
Preserva o preço praticado na data da venda, mesmo que o preço atual do produto mude.

---

> 🧭 **Navegação:** [⬅ Anterior](03-RELACIONAMENTOS.md) · [📚 Índice](../INDICE.md) · [Próximo ➡](05-NORMALIZACAO.md)
> <br>Anterior: _3.3 Relacionamentos_
> <br>Próximo: _3.5 Normalização — visão prática_

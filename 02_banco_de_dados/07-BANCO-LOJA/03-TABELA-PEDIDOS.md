# 7.3 Tabela `pedidos`

> 🧭 **Navegação:** [⬅ Anterior](02-TABELA-PRODUTOS.md) · [📚 Índice](../INDICE.md) · [Próximo ➡](04-TABELA-ITENS-PEDIDO.md)
> <br>Anterior: _7.2 Tabela produtos_
> <br>Próximo: _7.4 Tabela itens_pedido_

## Sumário desta aula

_Clique em qualquer item para ir direto à seção. Em cada seção há um link “Voltar ao sumário”._

- [7.3.1 Relação](#731-relação)


```sql
CREATE TABLE pedidos (
    id_pedido BIGSERIAL PRIMARY KEY,

    id_cliente BIGINT NOT NULL
        REFERENCES clientes(id_cliente),

    status VARCHAR(20) NOT NULL DEFAULT 'aberto'
        CHECK (
            status IN (
                'aberto',
                'pago',
                'enviado',
                'cancelado'
            )
        ),

    criado_em TIMESTAMPTZ NOT NULL DEFAULT now()
);
```

## 7.3.1 Relação

[⬆ Voltar ao sumário](#sumário-desta-aula)
```text
clientes 1 ─── N pedidos
```

A FK impede pedido para cliente inexistente.

---

> 🧭 **Navegação:** [⬅ Anterior](02-TABELA-PRODUTOS.md) · [📚 Índice](../INDICE.md) · [Próximo ➡](04-TABELA-ITENS-PEDIDO.md)
> <br>Anterior: _7.2 Tabela produtos_
> <br>Próximo: _7.4 Tabela itens_pedido_

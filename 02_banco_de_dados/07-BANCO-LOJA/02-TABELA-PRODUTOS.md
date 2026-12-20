# 7.2 Tabela `produtos`

> 🧭 **Navegação:** [⬅ Anterior](01-TABELA-CLIENTES.md) · [📚 Índice](../INDICE.md) · [Próximo ➡](03-TABELA-PEDIDOS.md)
> <br>Anterior: _7.1 Tabela clientes_
> <br>Próximo: _7.3 Tabela pedidos_

## Sumário desta aula

_Clique em qualquer item para ir direto à seção. Em cada seção há um link “Voltar ao sumário”._



```sql
CREATE TABLE produtos (
    id_produto BIGSERIAL PRIMARY KEY,
    nome VARCHAR(255) NOT NULL,
    preco NUMERIC(10,2) NOT NULL CHECK (preco >= 0),
    estoque INTEGER NOT NULL DEFAULT 0 CHECK (estoque >= 0),
    ativo BOOLEAN NOT NULL DEFAULT true,
    criado_em TIMESTAMPTZ NOT NULL DEFAULT now()
);
```

Regras:
- preço obrigatório e não negativo;
- estoque obrigatório e não negativo;
- ativo começa `true`;
- data automática.

---

> 🧭 **Navegação:** [⬅ Anterior](01-TABELA-CLIENTES.md) · [📚 Índice](../INDICE.md) · [Próximo ➡](03-TABELA-PEDIDOS.md)
> <br>Anterior: _7.1 Tabela clientes_
> <br>Próximo: _7.3 Tabela pedidos_

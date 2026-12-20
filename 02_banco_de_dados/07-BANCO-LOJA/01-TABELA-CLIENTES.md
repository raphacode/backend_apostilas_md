# 7.1 Tabela `clientes`

> 🧭 **Navegação:** [⬅ Anterior](00-BANCO-LOJA.md) · [📚 Índice](../INDICE.md) · [Próximo ➡](02-TABELA-PRODUTOS.md)
> <br>Anterior: _7.0 🏪 Projeto Banco loja_
> <br>Próximo: _7.2 Tabela produtos_

## Sumário desta aula

_Clique em qualquer item para ir direto à seção. Em cada seção há um link “Voltar ao sumário”._

- [7.1.1 Por quê?](#711-por-quê)


```sql
CREATE TABLE clientes (
    id_cliente BIGSERIAL PRIMARY KEY,
    nome VARCHAR(255) NOT NULL,
    sobrenome VARCHAR(255) NOT NULL,
    email VARCHAR(255) UNIQUE,
    telefone VARCHAR(20),
    criado_em TIMESTAMPTZ NOT NULL DEFAULT now()
);
```

## 7.1.1 Por quê?

[⬆ Voltar ao sumário](#sumário-desta-aula)
- `BIGSERIAL`: gera ID automaticamente.
- `PRIMARY KEY`: identifica cada cliente.
- `VARCHAR(255)`: texto variável.
- `NOT NULL`: nome e sobrenome obrigatórios.
- `UNIQUE`: e-mail não repete.
- e-mail sem `NOT NULL`: pode ser `NULL`.
- telefone é texto porque não fazemos cálculos com ele.
- `TIMESTAMPTZ DEFAULT now()`: data/hora automática.

---

> 🧭 **Navegação:** [⬅ Anterior](00-BANCO-LOJA.md) · [📚 Índice](../INDICE.md) · [Próximo ➡](02-TABELA-PRODUTOS.md)
> <br>Anterior: _7.0 🏪 Projeto Banco loja_
> <br>Próximo: _7.2 Tabela produtos_

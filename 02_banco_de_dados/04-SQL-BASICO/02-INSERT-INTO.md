# 4.2 `INSERT INTO`

> 🧭 **Navegação:** [⬅ Anterior](01-DDL-E-CONSTRAINTS.md) · [📚 Índice](../INDICE.md) · [Próximo ➡](03-SELECT-WHERE.md)
> <br>Anterior: _4.1 DDL e Constraints_
> <br>Próximo: _4.3 SELECT e filtros_

## Sumário desta aula

_Clique em qualquer item para ir direto à seção. Em cada seção há um link “Voltar ao sumário”._

- [4.2.1 Um registro](#421-um-registro)
- [4.2.2 Vários registros](#422-vários-registros)


## 4.2.1 Um registro

[⬆ Voltar ao sumário](#sumário-desta-aula)
```sql
INSERT INTO clientes (
    nome,
    sobrenome,
    email,
    telefone
)
VALUES (
    'Ana',
    'Silva',
    'ana@email.com',
    '21999990000'
);
```

## 4.2.2 Vários registros

[⬆ Voltar ao sumário](#sumário-desta-aula)
```sql
INSERT INTO produtos (nome, preco, estoque) VALUES
('Mouse', 59.90, 20),
('Teclado', 129.90, 10),
('Monitor', 899.00, 5);
```

Não precisamos informar `id_produto` se ele for `BIGSERIAL`, nem `criado_em` se houver `DEFAULT now()`.

---

> 🧭 **Navegação:** [⬅ Anterior](01-DDL-E-CONSTRAINTS.md) · [📚 Índice](../INDICE.md) · [Próximo ➡](03-SELECT-WHERE.md)
> <br>Anterior: _4.1 DDL e Constraints_
> <br>Próximo: _4.3 SELECT e filtros_

# 3.2 Primary Key e Foreign Key

> 🧭 **Navegação:** [⬅ Anterior](01-MODELAGEM-RELACIONAL.md) · [📚 Índice](../INDICE.md) · [Próximo ➡](03-RELACIONAMENTOS.md)
> <br>Anterior: _3.1 Modelagem relacional_
> <br>Próximo: _3.3 Relacionamentos_

## Sumário desta aula

_Clique em qualquer item para ir direto à seção. Em cada seção há um link “Voltar ao sumário”._

- [3.2.1 Primary Key](#321-primary-key)
- [3.2.2 Foreign Key](#322-foreign-key)


## 3.2.1 Primary Key

[⬆ Voltar ao sumário](#sumário-desta-aula)
```sql
id_cliente BIGSERIAL PRIMARY KEY
```

Identifica uma linha de forma única.

## 3.2.2 Foreign Key

[⬆ Voltar ao sumário](#sumário-desta-aula)
```sql
id_cliente BIGINT NOT NULL
REFERENCES clientes(id_cliente)
```

Impede um pedido apontar para cliente inexistente.

Exemplo:

```text
cliente 10 existe → pedido com id_cliente 10 ✅
cliente 999 não existe → pedido com id_cliente 999 ❌
```

---

> 🧭 **Navegação:** [⬅ Anterior](01-MODELAGEM-RELACIONAL.md) · [📚 Índice](../INDICE.md) · [Próximo ➡](03-RELACIONAMENTOS.md)
> <br>Anterior: _3.1 Modelagem relacional_
> <br>Próximo: _3.3 Relacionamentos_

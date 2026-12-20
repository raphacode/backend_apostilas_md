# 1.6 `TIMESTAMPTZ NOT NULL DEFAULT now()`

> 🧭 **Navegação:** [⬅ Anterior](05-NUMERIC-10-2.md) · [📚 Índice](../INDICE.md) · [Próximo ➡](../02-POSTGRESQL-PGADMIN/01-POSTGRESQL-E-PGADMIN.md)
> <br>Anterior: _1.5 NUMERIC(10,2)_
> <br>Próximo: _2.1 PostgreSQL, pgAdmin e Query Tool_

## Sumário desta aula

_Clique em qualquer item para ir direto à seção. Em cada seção há um link “Voltar ao sumário”._



```sql
criado_em TIMESTAMPTZ NOT NULL DEFAULT now()
```

- `TIMESTAMPTZ`: data e hora com tratamento de fuso;
- `DEFAULT now()`: preenche automaticamente;
- `NOT NULL`: impede ausência de valor.

Mesmo com `DEFAULT`, o `NOT NULL` protege contra tentativa explícita de inserir `NULL`.

---

> 🧭 **Navegação:** [⬅ Anterior](05-NUMERIC-10-2.md) · [📚 Índice](../INDICE.md) · [Próximo ➡](../02-POSTGRESQL-PGADMIN/01-POSTGRESQL-E-PGADMIN.md)
> <br>Anterior: _1.5 NUMERIC(10,2)_
> <br>Próximo: _2.1 PostgreSQL, pgAdmin e Query Tool_

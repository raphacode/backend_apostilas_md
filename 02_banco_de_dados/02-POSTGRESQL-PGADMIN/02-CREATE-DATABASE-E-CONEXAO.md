# 2.2 Criar e selecionar o database

> 🧭 **Navegação:** [⬅ Anterior](01-POSTGRESQL-E-PGADMIN.md) · [📚 Índice](../INDICE.md) · [Próximo ➡](03-QUERY-TOOL-SEGURANCA.md)
> <br>Anterior: _2.1 PostgreSQL, pgAdmin e Query Tool_
> <br>Próximo: _2.3 Query Tool e segurança_

## Sumário desta aula

_Clique em qualquer item para ir direto à seção. Em cada seção há um link “Voltar ao sumário”._

- [2.2.1 PostgreSQL não usa `USE loja`](#221-postgresql-não-usa-use-loja)
- [2.2.2 Confirmar o banco atual](#222-confirmar-o-banco-atual)


Abra o Query Tool conectado a um database existente, normalmente `postgres`.

```sql
CREATE DATABASE loja;
```

Atualize `Databases`.

## 2.2.1 PostgreSQL não usa `USE loja`

[⬆ Voltar ao sumário](#sumário-desta-aula)

No `psql`:
```text
\c loja
```

No pgAdmin, conecte a aba do Query Tool ao database `loja`.

## 2.2.2 Confirmar o banco atual

[⬆ Voltar ao sumário](#sumário-desta-aula)
```sql
SELECT current_database();
```

Isso **consulta**, não troca a conexão.

---

> 🧭 **Navegação:** [⬅ Anterior](01-POSTGRESQL-E-PGADMIN.md) · [📚 Índice](../INDICE.md) · [Próximo ➡](03-QUERY-TOOL-SEGURANCA.md)
> <br>Anterior: _2.1 PostgreSQL, pgAdmin e Query Tool_
> <br>Próximo: _2.3 Query Tool e segurança_

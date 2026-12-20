# 10.2 Cola SQL

> 🧭 **Navegação:** [⬅ Anterior](01-CHECKLIST-SEGURANCA.md) · [📚 Índice](../INDICE.md) · [Próximo ➡](03-CHECKLIST-SUPABASE.md)
> <br>Anterior: _10.1 Checklist de Segurança_
> <br>Próximo: _10.3 Checklist Supabase_

## Sumário desta aula

_Clique em qualquer item para ir direto à seção. Em cada seção há um link “Voltar ao sumário”._

- [10.2.1 Estrutura](#1021-estrutura)
- [10.2.2 CRUD](#1022-crud)
- [10.2.3 Filtros](#1023-filtros)
- [10.2.4 Ordenação/paginação](#1024-ordenaçãopaginação)
- [10.2.5 Relacionamentos](#1025-relacionamentos)
- [10.2.6 Agregações](#1026-agregações)
- [10.2.7 Segurança/integridade](#1027-segurançaintegridade)
- [10.2.8 Transação](#1028-transação)
- [10.2.9 PostgreSQL](#1029-postgresql)
- [10.2.10 Supabase](#10210-supabase)


## 10.2.1 Estrutura

[⬆ Voltar ao sumário](#sumário-desta-aula)
```sql
CREATE DATABASE
CREATE TABLE
ALTER TABLE
DROP TABLE
TRUNCATE TABLE
```

## 10.2.2 CRUD

[⬆ Voltar ao sumário](#sumário-desta-aula)
```sql
INSERT INTO
SELECT
UPDATE
DELETE
```

## 10.2.3 Filtros

[⬆ Voltar ao sumário](#sumário-desta-aula)
```sql
WHERE
ILIKE
BETWEEN
IN
IS NULL
```

## 10.2.4 Ordenação/paginação

[⬆ Voltar ao sumário](#sumário-desta-aula)
```sql
ORDER BY
LIMIT
OFFSET
```

## 10.2.5 Relacionamentos

[⬆ Voltar ao sumário](#sumário-desta-aula)
```sql
PRIMARY KEY
FOREIGN KEY
REFERENCES
INNER JOIN
LEFT JOIN
RIGHT JOIN
ON
```

## 10.2.6 Agregações

[⬆ Voltar ao sumário](#sumário-desta-aula)
```sql
COUNT
SUM
AVG
MIN
MAX
GROUP BY
HAVING
```

## 10.2.7 Segurança/integridade

[⬆ Voltar ao sumário](#sumário-desta-aula)
```sql
NOT NULL
UNIQUE
CHECK
DEFAULT
ON DELETE CASCADE
```

## 10.2.8 Transação

[⬆ Voltar ao sumário](#sumário-desta-aula)
```sql
BEGIN
COMMIT
ROLLBACK
```

## 10.2.9 PostgreSQL

[⬆ Voltar ao sumário](#sumário-desta-aula)
```sql
current_database()
generate_series()
LPAD()
CAST()
::TEXT
%
CROSS JOIN
```

## 10.2.10 Supabase

[⬆ Voltar ao sumário](#sumário-desta-aula)
```sql
SELECT current_database();
ALTER TABLE ... ENABLE ROW LEVEL SECURITY;
SELECT tablename, rowsecurity FROM pg_tables WHERE schemaname = 'public';
```

---

> 🧭 **Navegação:** [⬅ Anterior](01-CHECKLIST-SEGURANCA.md) · [📚 Índice](../INDICE.md) · [Próximo ➡](03-CHECKLIST-SUPABASE.md)
> <br>Anterior: _10.1 Checklist de Segurança_
> <br>Próximo: _10.3 Checklist Supabase_

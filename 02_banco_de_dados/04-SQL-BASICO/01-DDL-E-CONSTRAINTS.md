# 4.1 DDL e Constraints

> 🧭 **Navegação:** [⬅ Anterior](../03-MODELAGEM/05-NORMALIZACAO.md) · [📚 Índice](../INDICE.md) · [Próximo ➡](02-INSERT-INTO.md)
> <br>Anterior: _3.5 Normalização — visão prática_
> <br>Próximo: _4.2 INSERT INTO_

## Sumário desta aula

_Clique em qualquer item para ir direto à seção. Em cada seção há um link “Voltar ao sumário”._

- [4.1.1 DDL](#411-ddl)
- [4.1.2 Constraints](#412-constraints)


## 4.1.1 DDL

[⬆ Voltar ao sumário](#sumário-desta-aula)
Comandos de estrutura:

```sql
CREATE DATABASE
CREATE TABLE
ALTER TABLE
DROP TABLE
TRUNCATE TABLE
```

## 4.1.2 Constraints

[⬆ Voltar ao sumário](#sumário-desta-aula)

### `NOT NULL`
```sql
nome VARCHAR(255) NOT NULL
```

### `UNIQUE`
```sql
email VARCHAR(255) UNIQUE
```

Permite impedir duplicidade. Em PostgreSQL, múltiplos `NULL` podem existir.

### `CHECK`
```sql
estoque INTEGER CHECK (estoque >= 0)
```

### `DEFAULT`
```sql
ativo BOOLEAN NOT NULL DEFAULT true
```

### `PRIMARY KEY`
```sql
id_produto BIGSERIAL PRIMARY KEY
```

### `REFERENCES`
```sql
id_cliente BIGINT REFERENCES clientes(id_cliente)
```

---

> 🧭 **Navegação:** [⬅ Anterior](../03-MODELAGEM/05-NORMALIZACAO.md) · [📚 Índice](../INDICE.md) · [Próximo ➡](02-INSERT-INTO.md)
> <br>Anterior: _3.5 Normalização — visão prática_
> <br>Próximo: _4.2 INSERT INTO_

# 4.6 `DELETE`, `TRUNCATE` e `DROP`

> 🧭 **Navegação:** [⬅ Anterior](05-UPDATE-E-RISCOS.md) · [📚 Índice](../INDICE.md) · [Próximo ➡](../05-SQL-INTERMEDIARIO/01-JOINS.md)
> <br>Anterior: _4.5 UPDATE e riscos reais_
> <br>Próximo: _5.1 JOINs_

## Sumário desta aula

_Clique em qualquer item para ir direto à seção. Em cada seção há um link “Voltar ao sumário”._

- [4.6.1 `DELETE`](#461-delete)
- [4.6.2 `TRUNCATE`](#462-truncate)
- [4.6.3 `DROP`](#463-drop)


## 4.6.1 `DELETE`

[⬆ Voltar ao sumário](#sumário-desta-aula)
```sql
DELETE FROM clientes
WHERE id_cliente = 2;
```

Perigoso:

```sql
DELETE FROM clientes;
```

## 4.6.2 `TRUNCATE`

[⬆ Voltar ao sumário](#sumário-desta-aula)
Remove todas as linhas rapidamente.

```sql
TRUNCATE TABLE clientes;
```

Reiniciando sequências:

```sql
TRUNCATE TABLE clientes RESTART IDENTITY;
```

## 4.6.3 `DROP`

[⬆ Voltar ao sumário](#sumário-desta-aula)
Remove a estrutura:

```sql
DROP TABLE clientes;
```

> [!DANGER]
> `DROP` e `TRUNCATE` exigem muita atenção em ambiente real.

---

> 🧭 **Navegação:** [⬅ Anterior](05-UPDATE-E-RISCOS.md) · [📚 Índice](../INDICE.md) · [Próximo ➡](../05-SQL-INTERMEDIARIO/01-JOINS.md)
> <br>Anterior: _4.5 UPDATE e riscos reais_
> <br>Próximo: _5.1 JOINs_

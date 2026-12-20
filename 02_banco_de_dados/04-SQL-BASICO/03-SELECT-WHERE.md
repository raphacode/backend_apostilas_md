# 4.3 `SELECT` e filtros

> 🧭 **Navegação:** [⬅ Anterior](02-INSERT-INTO.md) · [📚 Índice](../INDICE.md) · [Próximo ➡](04-ORDER-LIMIT-OFFSET.md)
> <br>Anterior: _4.2 INSERT INTO_
> <br>Próximo: _4.4 ORDER BY, LIMIT e OFFSET_

## Sumário desta aula

_Clique em qualquer item para ir direto à seção. Em cada seção há um link “Voltar ao sumário”._

- [4.3.1 Todos](#431-todos)
- [4.3.2 Específico](#432-específico)
- [4.3.3 `IS NULL`](#433-is-null)
- [4.3.4 `ILIKE`](#434-ilike)
- [4.3.5 `BETWEEN`](#435-between)
- [4.3.6 `IN`](#436-in)


## 4.3.1 Todos

[⬆ Voltar ao sumário](#sumário-desta-aula)
```sql
SELECT * FROM clientes;
```

## 4.3.2 Específico

[⬆ Voltar ao sumário](#sumário-desta-aula)
```sql
SELECT *
FROM clientes
WHERE id_cliente = 1;
```

## 4.3.3 `IS NULL`

[⬆ Voltar ao sumário](#sumário-desta-aula)
```sql
SELECT *
FROM clientes
WHERE email IS NULL;
```

## 4.3.4 `ILIKE`

[⬆ Voltar ao sumário](#sumário-desta-aula)
```sql
SELECT *
FROM clientes
WHERE nome ILIKE 'a%';
```

```sql
SELECT *
FROM clientes
WHERE nome ILIKE '%r%';
```

## 4.3.5 `BETWEEN`

[⬆ Voltar ao sumário](#sumário-desta-aula)
```sql
SELECT *
FROM produtos
WHERE preco BETWEEN 100 AND 500;
```

## 4.3.6 `IN`

[⬆ Voltar ao sumário](#sumário-desta-aula)
```sql
SELECT *
FROM produtos
WHERE id_produto IN (1,3,5);
```

---

> 🧭 **Navegação:** [⬅ Anterior](02-INSERT-INTO.md) · [📚 Índice](../INDICE.md) · [Próximo ➡](04-ORDER-LIMIT-OFFSET.md)
> <br>Anterior: _4.2 INSERT INTO_
> <br>Próximo: _4.4 ORDER BY, LIMIT e OFFSET_

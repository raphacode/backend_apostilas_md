# 4.4 `ORDER BY`, `LIMIT` e `OFFSET`

> 🧭 **Navegação:** [⬅ Anterior](03-SELECT-WHERE.md) · [📚 Índice](../INDICE.md) · [Próximo ➡](05-UPDATE-E-RISCOS.md)
> <br>Anterior: _4.3 SELECT e filtros_
> <br>Próximo: _4.5 UPDATE e riscos reais_

## Sumário desta aula

_Clique em qualquer item para ir direto à seção. Em cada seção há um link “Voltar ao sumário”._

- [4.4.1 Ordenação](#441-ordenação)
- [4.4.2 `LIMIT`](#442-limit)
- [4.4.3 `OFFSET`](#443-offset)
- [4.4.4 Paginação](#444-paginação)


## 4.4.1 Ordenação

[⬆ Voltar ao sumário](#sumário-desta-aula)
```sql
SELECT *
FROM clientes
ORDER BY id_cliente ASC;
```

```sql
ORDER BY id_cliente DESC;
```

## 4.4.2 `LIMIT`

[⬆ Voltar ao sumário](#sumário-desta-aula)
```sql
LIMIT 10
```

Mostra no máximo 10 registros.

## 4.4.3 `OFFSET`

[⬆ Voltar ao sumário](#sumário-desta-aula)
```sql
OFFSET 20
```

Pula 20 antes de começar a mostrar.

## 4.4.4 Paginação

[⬆ Voltar ao sumário](#sumário-desta-aula)

Página 1:
```sql
LIMIT 10 OFFSET 0;
```

Página 2:
```sql
LIMIT 10 OFFSET 10;
```

Página 3:
```sql
LIMIT 10 OFFSET 20;
```

Fórmula:

```text
OFFSET = (pagina - 1) × tamanho_da_pagina
```

---

> 🧭 **Navegação:** [⬅ Anterior](03-SELECT-WHERE.md) · [📚 Índice](../INDICE.md) · [Próximo ➡](05-UPDATE-E-RISCOS.md)
> <br>Anterior: _4.3 SELECT e filtros_
> <br>Próximo: _4.5 UPDATE e riscos reais_

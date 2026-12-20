# 6.4 `CROSS JOIN` e `VALUES`

> 🧭 **Navegação:** [⬅ Anterior](03-SUBQUERY.md) · [📚 Índice](../INDICE.md) · [Próximo ➡](05-DISTRIBUICAO-MODULO.md)
> <br>Anterior: _6.3 Subquery_
> <br>Próximo: _6.5 Distribuindo produtos com módulo_

## Sumário desta aula

_Clique em qualquer item para ir direto à seção. Em cada seção há um link “Voltar ao sumário”._

- [6.4.1 `VALUES`](#641-values)
- [6.4.2 `CROSS JOIN`](#642-cross-join)


## 6.4.1 `VALUES`

[⬆ Voltar ao sumário](#sumário-desta-aula)
```sql
VALUES
    (1,0),
    (2,4),
    (3,8)
```

Com:
```sql
AS item(posicao, deslocamento)
```

vira conceitualmente:

| posicao | deslocamento |
|---:|---:|
| 1 | 0 |
| 2 | 4 |
| 3 | 8 |

## 6.4.2 `CROSS JOIN`

[⬆ Voltar ao sumário](#sumário-desta-aula)
Combina cada linha de uma origem com todas as linhas da outra.

70 pedidos × 3 linhas = 210 combinações.

```sql
FROM pedidos AS pedido
CROSS JOIN (
    VALUES
        (1,0),
        (2,4),
        (3,8)
) AS item(posicao, deslocamento)
```

---

> 🧭 **Navegação:** [⬅ Anterior](03-SUBQUERY.md) · [📚 Índice](../INDICE.md) · [Próximo ➡](05-DISTRIBUICAO-MODULO.md)
> <br>Anterior: _6.3 Subquery_
> <br>Próximo: _6.5 Distribuindo produtos com módulo_

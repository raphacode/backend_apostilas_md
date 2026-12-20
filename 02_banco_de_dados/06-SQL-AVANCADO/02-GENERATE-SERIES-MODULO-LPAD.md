# 6.2 `generate_series`, `%`, `LPAD`, `::TEXT`

> 🧭 **Navegação:** [⬅ Anterior](01-TRANSACOES.md) · [📚 Índice](../INDICE.md) · [Próximo ➡](03-SUBQUERY.md)
> <br>Anterior: _6.1 Transações_
> <br>Próximo: _6.3 Subquery_

## Sumário desta aula

_Clique em qualquer item para ir direto à seção. Em cada seção há um link “Voltar ao sumário”._

- [6.2.1 Série](#621-série)
- [6.2.2 `%` é módulo](#622--é-módulo)
- [6.2.3 Ciclo 1 a 10](#623-ciclo-1-a-10)
- [6.2.4 Conversão](#624-conversão)
- [6.2.5 `LPAD`](#625-lpad)
- [6.2.6 Concatenação](#626-concatenação)


## 6.2.1 Série

[⬆ Voltar ao sumário](#sumário-desta-aula)
```sql
SELECT *
FROM generate_series(1,10);
```

## 6.2.2 `%` é módulo

[⬆ Voltar ao sumário](#sumário-desta-aula)
É o resto da divisão.

```sql
12 % 10
```

Resultado:
```text
2
```

## 6.2.3 Ciclo 1 a 10

[⬆ Voltar ao sumário](#sumário-desta-aula)
```sql
((numero - 1) % 10) + 1
```

Produz:
```text
1,2,3,4,5,6,7,8,9,10,1,2...
```

## 6.2.4 Conversão

[⬆ Voltar ao sumário](#sumário-desta-aula)
```sql
numero::TEXT
```

equivale a:
```sql
CAST(numero AS TEXT)
```

## 6.2.5 `LPAD`

[⬆ Voltar ao sumário](#sumário-desta-aula)
```sql
LPAD(numero::TEXT, 2, '0')
```

```text
1 → 01
9 → 09
10 → 10
```

## 6.2.6 Concatenação

[⬆ Voltar ao sumário](#sumário-desta-aula)
```sql
'Silva' || ' ' || LPAD(1::TEXT, 2, '0')
```

Resultado:
```text
Silva 01
```

---

> 🧭 **Navegação:** [⬅ Anterior](01-TRANSACOES.md) · [📚 Índice](../INDICE.md) · [Próximo ➡](03-SUBQUERY.md)
> <br>Anterior: _6.1 Transações_
> <br>Próximo: _6.3 Subquery_

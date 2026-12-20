# 6.1 Transações

> 🧭 **Navegação:** [⬅ Anterior](../05-SQL-INTERMEDIARIO/05-JOIN-4-TABELAS.md) · [📚 Índice](../INDICE.md) · [Próximo ➡](02-GENERATE-SERIES-MODULO-LPAD.md)
> <br>Anterior: _5.5 JOIN com quatro tabelas_
> <br>Próximo: _6.2 generate_series, %, LPAD, ::TEXT_

## Sumário desta aula

_Clique em qualquer item para ir direto à seção. Em cada seção há um link “Voltar ao sumário”._

- [6.1.1 `BEGIN`](#611-begin)
- [6.1.2 `COMMIT`](#612-commit)
- [6.1.3 `ROLLBACK`](#613-rollback)
- [6.1.4 Exemplo](#614-exemplo)


## 6.1.1 `BEGIN`

[⬆ Voltar ao sumário](#sumário-desta-aula)
```sql
BEGIN;
```

Inicia a transação.

## 6.1.2 `COMMIT`

[⬆ Voltar ao sumário](#sumário-desta-aula)
```sql
COMMIT;
```

Confirma definitivamente.

## 6.1.3 `ROLLBACK`

[⬆ Voltar ao sumário](#sumário-desta-aula)
```sql
ROLLBACK;
```

Desfaz alterações ainda não confirmadas.

## 6.1.4 Exemplo

[⬆ Voltar ao sumário](#sumário-desta-aula)
```sql
BEGIN;

UPDATE clientes
SET telefone = '21999999999'
WHERE id_cliente = 1
RETURNING *;

-- correto:
COMMIT;

-- errado:
-- ROLLBACK;
```

Depois do `COMMIT`, o `ROLLBACK` não desfaz aquela transação.

---

> 🧭 **Navegação:** [⬅ Anterior](../05-SQL-INTERMEDIARIO/05-JOIN-4-TABELAS.md) · [📚 Índice](../INDICE.md) · [Próximo ➡](02-GENERATE-SERIES-MODULO-LPAD.md)
> <br>Anterior: _5.5 JOIN com quatro tabelas_
> <br>Próximo: _6.2 generate_series, %, LPAD, ::TEXT_

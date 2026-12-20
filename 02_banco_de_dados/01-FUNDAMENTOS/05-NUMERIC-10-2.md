# 1.5 `NUMERIC(10,2)`

> 🧭 **Navegação:** [⬅ Anterior](04-VARCHAR-CHAR-TEXT.md) · [📚 Índice](../INDICE.md) · [Próximo ➡](06-TIMESTAMPTZ.md)
> <br>Anterior: _1.4 VARCHAR, CHAR e TEXT_
> <br>Próximo: _1.6 TIMESTAMPTZ NOT NULL DEFAULT now()_

## Sumário desta aula

_Clique em qualquer item para ir direto à seção. Em cada seção há um link “Voltar ao sumário”._



```sql
preco NUMERIC(10,2) NOT NULL CHECK (preco >= 0)
```

- `10`: quantidade total de dígitos;
- `2`: casas decimais;
- `NOT NULL`: obrigatório;
- `CHECK (preco >= 0)`: impede preço negativo.

Maior valor positivo aproximado:

```text
99999999.99
```

Para dinheiro, `NUMERIC` é apropriado porque representa decimais com precisão exata.

---

> 🧭 **Navegação:** [⬅ Anterior](04-VARCHAR-CHAR-TEXT.md) · [📚 Índice](../INDICE.md) · [Próximo ➡](06-TIMESTAMPTZ.md)
> <br>Anterior: _1.4 VARCHAR, CHAR e TEXT_
> <br>Próximo: _1.6 TIMESTAMPTZ NOT NULL DEFAULT now()_

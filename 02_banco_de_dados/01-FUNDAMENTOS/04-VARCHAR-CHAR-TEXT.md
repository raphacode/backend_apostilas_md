# 1.4 `VARCHAR`, `CHAR` e `TEXT`

> 🧭 **Navegação:** [⬅ Anterior](03-TIPOS-DE-DADOS.md) · [📚 Índice](../INDICE.md) · [Próximo ➡](05-NUMERIC-10-2.md)
> <br>Anterior: _1.3 Tipos de dados_
> <br>Próximo: _1.5 NUMERIC(10,2)_

## Sumário desta aula

_Clique em qualquer item para ir direto à seção. Em cada seção há um link “Voltar ao sumário”._

- [1.4.1 `VARCHAR(n)`](#141-varcharn)
- [1.4.2 `CHAR(n)`](#142-charn)
- [1.4.3 `TEXT`](#143-text)
- [1.4.4 Regra prática](#144-regra-prática)


## 1.4.1 `VARCHAR(n)`

[⬆ Voltar ao sumário](#sumário-desta-aula)
Texto variável com limite máximo.

```sql
nome VARCHAR(255)
```

Ele não preenche o restante até 255.

## 1.4.2 `CHAR(n)`

[⬆ Voltar ao sumário](#sumário-desta-aula)
Comprimento fixo. Valores menores são preenchidos com espaços.

```text
CHAR(10) contendo ABC
→ ABC_______
```

No PostgreSQL, `CHAR` não deve ser tratado como escolha automática de otimização.

## 1.4.3 `TEXT`

[⬆ Voltar ao sumário](#sumário-desta-aula)
Texto variável sem limite declarado pelo desenvolvedor.

## 1.4.4 Regra prática

[⬆ Voltar ao sumário](#sumário-desta-aula)
- nome → `VARCHAR`;
- email → `VARCHAR`;
- descrição longa → `TEXT`;
- código realmente fixo → pode usar `CHAR`.

---

> 🧭 **Navegação:** [⬅ Anterior](03-TIPOS-DE-DADOS.md) · [📚 Índice](../INDICE.md) · [Próximo ➡](05-NUMERIC-10-2.md)
> <br>Anterior: _1.3 Tipos de dados_
> <br>Próximo: _1.5 NUMERIC(10,2)_

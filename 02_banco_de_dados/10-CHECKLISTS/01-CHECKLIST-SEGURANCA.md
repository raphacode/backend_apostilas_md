# 10.1 Checklist de Segurança

> 🧭 **Navegação:** [⬅ Anterior](../09-EXERCICIOS/01-GABARITO-BASE.md) · [📚 Índice](../INDICE.md) · [Próximo ➡](02-COLA-SQL.md)
> <br>Anterior: _9.1 Gabarito-base_
> <br>Próximo: _10.2 Cola SQL_

## Sumário desta aula

_Clique em qualquer item para ir direto à seção. Em cada seção há um link “Voltar ao sumário”._



Antes de `UPDATE`:
- [ ] Estou no database correto?
- [ ] Conferi `SELECT current_database();`?
- [ ] Testei o `WHERE` com `SELECT`?
- [ ] Sei quantas linhas serão alteradas?
- [ ] Selecionei o `WHERE` junto?
- [ ] Posso usar `BEGIN`?

Antes de `DELETE`:
- [ ] Existe `WHERE`?
- [ ] Existem FKs?
- [ ] Existe `ON DELETE CASCADE`?
- [ ] Entendo o efeito em cascata?

Antes de `TRUNCATE`/`DROP`:
- [ ] É banco de teste?
- [ ] Tenho backup?
- [ ] Tenho certeza?

---

> 🧭 **Navegação:** [⬅ Anterior](../09-EXERCICIOS/01-GABARITO-BASE.md) · [📚 Índice](../INDICE.md) · [Próximo ➡](02-COLA-SQL.md)
> <br>Anterior: _9.1 Gabarito-base_
> <br>Próximo: _10.2 Cola SQL_

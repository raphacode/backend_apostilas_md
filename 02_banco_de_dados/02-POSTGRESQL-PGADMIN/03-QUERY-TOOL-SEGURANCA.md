# 2.3 Query Tool e segurança

> 🧭 **Navegação:** [⬅ Anterior](02-CREATE-DATABASE-E-CONEXAO.md) · [📚 Índice](../INDICE.md) · [Próximo ➡](04-BACKUP-SEGURO-E-RESTAURACAO.md)
> <br>Anterior: _2.2 Criar e selecionar o database_
> <br>Próximo: _2.4 Backup seguro e restauração no PostgreSQL_

## Sumário desta aula

_Clique em qualquer item para ir direto à seção. Em cada seção há um link “Voltar ao sumário”._

- [2.3.1 Atenção à seleção](#231-atenção-à-seleção)


Uma aba pode estar conectada em:

```text
movies/postgres@postgres
```

enquanto outra está em:

```text
loja/postgres@postgres
```

Clicar em `loja` na árvore não necessariamente altera uma aba já aberta.

## 2.3.1 Atenção à seleção

[⬆ Voltar ao sumário](#sumário-desta-aula)
Se você selecionar:

```sql
UPDATE clientes
SET telefone = '21999999999'
```

mas deixar o `WHERE` fora da seleção, todas as linhas podem ser alteradas.

Sempre confira a conexão no topo da aba.

---

> 🧭 **Navegação:** [⬅ Anterior](02-CREATE-DATABASE-E-CONEXAO.md) · [📚 Índice](../INDICE.md) · [Próximo ➡](04-BACKUP-SEGURO-E-RESTAURACAO.md)
> <br>Anterior: _2.2 Criar e selecionar o database_
> <br>Próximo: _2.4 Backup seguro e restauração no PostgreSQL_

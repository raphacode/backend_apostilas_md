# 3.3 Relacionamentos

> 🧭 **Navegação:** [⬅ Anterior](02-PRIMARY-KEY-FOREIGN-KEY.md) · [📚 Índice](../INDICE.md) · [Próximo ➡](04-TABELA-ASSOCIATIVA-N-N.md)
> <br>Anterior: _3.2 Primary Key e Foreign Key_
> <br>Próximo: _3.4 Tabela associativa para N:N_

## Sumário desta aula

_Clique em qualquer item para ir direto à seção. Em cada seção há um link “Voltar ao sumário”._

- [3.3.1 `1:1`](#331-11)
- [3.3.2 `1:N`](#332-1n)
- [3.3.3 `N:N`](#333-nn)


## 3.3.1 `1:1`

[⬆ Voltar ao sumário](#sumário-desta-aula)
Um registro se relaciona com no máximo um do outro lado.

```text
usuario 1 ─── 1 perfil
```

## 3.3.2 `1:N`

[⬆ Voltar ao sumário](#sumário-desta-aula)
```text
cliente 1 ─── N pedidos
```

## 3.3.3 `N:N`

[⬆ Voltar ao sumário](#sumário-desta-aula)
```text
pedido N ─── N produto
```

Não implementamos diretamente. Criamos tabela associativa:

```text
pedido 1 ─── N itens_pedido N ─── 1 produto
```

Veja [[04-TABELA-ASSOCIATIVA-N-N]].

---

> 🧭 **Navegação:** [⬅ Anterior](02-PRIMARY-KEY-FOREIGN-KEY.md) · [📚 Índice](../INDICE.md) · [Próximo ➡](04-TABELA-ASSOCIATIVA-N-N.md)
> <br>Anterior: _3.2 Primary Key e Foreign Key_
> <br>Próximo: _3.4 Tabela associativa para N:N_

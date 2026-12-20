# 8.1 Modelagem da Padaria

> 🧭 **Navegação:** [⬅ Anterior](00-PROJETO-PADARIA.md) · [📚 Índice](../INDICE.md) · [Próximo ➡](02-CRIAR-BANCO-PADARIA.md)
> <br>Anterior: _8.0 🥖 Projeto Final — Padaria_
> <br>Próximo: _8.2 Criar o database e as tabelas da Padaria_

## Sumário desta aula

_Clique em qualquer item para ir direto à seção. Em cada seção há um link “Voltar ao sumário”._

- [8.1.1 Cliente → Pedido](#811-cliente--pedido)
- [8.1.2 Categoria → Produto](#812-categoria--produto)
- [8.1.3 Pedido ↔ Produto](#813-pedido--produto)
- [8.1.4 Produto ↔ Fornecedor](#814-produto--fornecedor)


## 8.1.1 Cliente → Pedido

[⬆ Voltar ao sumário](#sumário-desta-aula)
```text
1:N
```

## 8.1.2 Categoria → Produto

[⬆ Voltar ao sumário](#sumário-desta-aula)
```text
1:N
```

## 8.1.3 Pedido ↔ Produto

[⬆ Voltar ao sumário](#sumário-desta-aula)
```text
N:N
```

Resolvido por `itens_pedido`.

## 8.1.4 Produto ↔ Fornecedor

[⬆ Voltar ao sumário](#sumário-desta-aula)
```text
N:N
```

Resolvido por `produto_fornecedor`.

Uma tabela associativa pode guardar atributos do relacionamento, por exemplo:
- preço de compra;
- prazo de entrega.

---

> 🧭 **Navegação:** [⬅ Anterior](00-PROJETO-PADARIA.md) · [📚 Índice](../INDICE.md) · [Próximo ➡](02-CRIAR-BANCO-PADARIA.md)
> <br>Anterior: _8.0 🥖 Projeto Final — Padaria_
> <br>Próximo: _8.2 Criar o database e as tabelas da Padaria_

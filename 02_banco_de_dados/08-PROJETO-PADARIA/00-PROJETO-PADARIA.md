# 8.0 🥖 Projeto Final — Padaria

> 🧭 **Navegação:** [⬅ Anterior](../07-BANCO-LOJA/08-POPULAR-30-REGISTROS.md) · [📚 Índice](../INDICE.md) · [Próximo ➡](01-MODELAGEM-PADARIA.md)
> <br>Anterior: _7.8 Popular banco loja — 30 registros por tabela_
> <br>Próximo: _8.1 Modelagem da Padaria_

## Sumário desta aula

_Clique em qualquer item para ir direto à seção. Em cada seção há um link “Voltar ao sumário”._

- [8.0.1 Objetivo](#801-objetivo)


## 8.0.1 Objetivo

[⬆ Voltar ao sumário](#sumário-desta-aula)
Modelar e consultar uma padaria com:

- clientes;
- categorias;
- produtos;
- pedidos;
- itens de pedido;
- fornecedores;
- relação N:N produto ↔ fornecedor.

```mermaid
erDiagram
    CLIENTES ||--o{ PEDIDOS : realiza
    CATEGORIAS ||--o{ PRODUTOS : classifica
    PEDIDOS ||--|{ ITENS_PEDIDO : possui
    PRODUTOS ||--o{ ITENS_PEDIDO : vendido_em
    PRODUTOS ||--o{ PRODUTO_FORNECEDOR : possui
    FORNECEDORES ||--o{ PRODUTO_FORNECEDOR : fornece
```

Arquivos:
- [[01-MODELAGEM-PADARIA]]
- [[02-CRIAR-BANCO-PADARIA]]
- [[03-POPULAR-PADARIA]]
- [[04-JOINS-PADARIA]]
- [[05-GROUP-BY-RELATORIOS]]
- [[06-DESAFIOS-PADARIA]]

---

> 🧭 **Navegação:** [⬅ Anterior](../07-BANCO-LOJA/08-POPULAR-30-REGISTROS.md) · [📚 Índice](../INDICE.md) · [Próximo ➡](01-MODELAGEM-PADARIA.md)
> <br>Anterior: _7.8 Popular banco loja — 30 registros por tabela_
> <br>Próximo: _8.1 Modelagem da Padaria_

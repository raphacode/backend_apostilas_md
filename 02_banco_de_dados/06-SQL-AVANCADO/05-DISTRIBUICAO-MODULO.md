# 6.5 Distribuindo produtos com módulo

> 🧭 **Navegação:** [⬅ Anterior](04-CROSS-JOIN-VALUES.md) · [📚 Índice](../INDICE.md) · [Próximo ➡](../07-BANCO-LOJA/00-BANCO-LOJA.md)
> <br>Anterior: _6.4 CROSS JOIN e VALUES_
> <br>Próximo: _7.0 🏪 Projeto Banco loja_

## Sumário desta aula

_Clique em qualquer item para ir direto à seção. Em cada seção há um link “Voltar ao sumário”._

- [6.5.1 Pedido 1](#651-pedido-1)
- [6.5.2 Pedido 2](#652-pedido-2)


```sql
INNER JOIN produtos AS produto
    ON produto.id_produto =
       ((pedido.id_pedido - 1 + item.deslocamento) % 12) + 1
```

Objetivo: gerar IDs entre 1 e 12.

## 6.5.1 Pedido 1

[⬆ Voltar ao sumário](#sumário-desta-aula)
Deslocamentos 0, 4 e 8:
```text
produto 1
produto 5
produto 9
```

## 6.5.2 Pedido 2

[⬆ Voltar ao sumário](#sumário-desta-aula)
```text
produto 2
produto 6
produto 10
```

O `% 12` faz o ciclo voltar ao início depois do 12.

> [!WARNING]
> Essa técnica é excelente para dados de teste controlados, mas presume IDs contínuos de 1 a 12.

---

> 🧭 **Navegação:** [⬅ Anterior](04-CROSS-JOIN-VALUES.md) · [📚 Índice](../INDICE.md) · [Próximo ➡](../07-BANCO-LOJA/00-BANCO-LOJA.md)
> <br>Anterior: _6.4 CROSS JOIN e VALUES_
> <br>Próximo: _7.0 🏪 Projeto Banco loja_

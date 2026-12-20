# 4.5 `UPDATE` e riscos reais

> 🧭 **Navegação:** [⬅ Anterior](04-ORDER-LIMIT-OFFSET.md) · [📚 Índice](../INDICE.md) · [Próximo ➡](06-DELETE-TRUNCATE-DROP.md)
> <br>Anterior: _4.4 ORDER BY, LIMIT e OFFSET_
> <br>Próximo: _4.6 DELETE, TRUNCATE e DROP_

## Sumário desta aula

_Clique em qualquer item para ir direto à seção. Em cada seção há um link “Voltar ao sumário”._

- [4.5.1 Correto](#451-correto)
- [4.5.2 Perigoso](#452-perigoso)
- [4.5.3 Regra de ouro](#453-regra-de-ouro)
- [4.5.4 Danos possíveis em empresas](#454-danos-possíveis-em-empresas)
- [4.5.5 Não altere PK sem necessidade](#455-não-altere-pk-sem-necessidade)


## 4.5.1 Correto

[⬆ Voltar ao sumário](#sumário-desta-aula)
```sql
UPDATE clientes
SET telefone = '21999566120'
WHERE id_cliente = 1;
```

## 4.5.2 Perigoso

[⬆ Voltar ao sumário](#sumário-desta-aula)
```sql
UPDATE clientes
SET telefone = '21999566120';
```

Sem `WHERE`, todas as linhas são alteradas.

## 4.5.3 Regra de ouro

[⬆ Voltar ao sumário](#sumário-desta-aula)
Antes do `UPDATE`, teste o mesmo filtro:

```sql
SELECT *
FROM clientes
WHERE id_cliente = 1;
```

Depois:

```sql
UPDATE clientes
SET telefone = '21999566120'
WHERE id_cliente = 1
RETURNING *;
```

## 4.5.4 Danos possíveis em empresas

[⬆ Voltar ao sumário](#sumário-desta-aula)
- preços errados;
- contatos sobrescritos;
- estoque incorreto;
- dados históricos alterados;
- pedidos associados ao cliente errado;
- indisponibilidade;
- prejuízo financeiro.

## 4.5.5 Não altere PK sem necessidade

[⬆ Voltar ao sumário](#sumário-desta-aula)
```sql
UPDATE clientes
SET id_cliente = 500
WHERE id_cliente = 1;
```

Evite isso.

---

> 🧭 **Navegação:** [⬅ Anterior](04-ORDER-LIMIT-OFFSET.md) · [📚 Índice](../INDICE.md) · [Próximo ➡](06-DELETE-TRUNCATE-DROP.md)
> <br>Anterior: _4.4 ORDER BY, LIMIT e OFFSET_
> <br>Próximo: _4.6 DELETE, TRUNCATE e DROP_

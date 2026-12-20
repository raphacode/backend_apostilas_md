# 🗺️ Índice da Apostila PostgreSQL

> Use este índice para achar qualquer assunto sem rolar a página. Clique no item e você vai direto ao lugar.

## Como usar esta apostila

- **Numeração:** `4.2` = módulo 4, aula 2. `4.2.1` = módulo 4, aula 2, seção 1.
- **Dentro de cada aula:** há um *Sumário desta aula* no topo e o link **⬆ Voltar ao sumário** em cada seção.
- **Entre aulas:** use **⬅ Anterior · 📚 Índice · Próximo ➡** no topo e no fim de cada aula.
- **Primeira vez?** Comece pelo módulo 0 e siga a ordem. Os módulos 7 e 8 são práticos (Loja e Padaria) e o 11 leva o banco para a nuvem (Supabase).
- **Dica:** `Ctrl + F` procura qualquer palavra na página.

---


## Módulo 0 — Início

- **[0.0 🐘 Apostila Completa PostgreSQL](00-INICIO/00-INICIO-AQUI.md)**
  - [0.0.1 Caminho](00-INICIO/00-INICIO-AQUI.md#001-caminho)
- **[0.1 🧠 Mapa Geral](00-INICIO/01-MAPA-GERAL.md)**
- **[0.2 Plano — 2 aulas de 14h](00-INICIO/02-PLANO-2-AULAS-14H.md)**
  - [0.2.1 Aula 1](00-INICIO/02-PLANO-2-AULAS-14H.md#021-aula-1)
  - [0.2.2 Aula 2](00-INICIO/02-PLANO-2-AULAS-14H.md#022-aula-2)

## Módulo 1 — Fundamentos

- **[1.1 O que é banco de dados?](01-FUNDAMENTOS/01-O-QUE-E-BANCO-DE-DADOS.md)**
  - [1.1.1 SGBD](01-FUNDAMENTOS/01-O-QUE-E-BANCO-DE-DADOS.md#111-sgbd)
  - [1.1.2 Banco relacional](01-FUNDAMENTOS/01-O-QUE-E-BANCO-DE-DADOS.md#112-banco-relacional)
- **[1.2 Tabela, linha, coluna e registro](01-FUNDAMENTOS/02-TABELA-LINHA-COLUNA.md)**
- **[1.3 Tipos de dados](01-FUNDAMENTOS/03-TIPOS-DE-DADOS.md)**
  - [1.3.1 Texto](01-FUNDAMENTOS/03-TIPOS-DE-DADOS.md#131-texto)
  - [1.3.2 Inteiros](01-FUNDAMENTOS/03-TIPOS-DE-DADOS.md#132-inteiros)
  - [1.3.3 Decimal exato](01-FUNDAMENTOS/03-TIPOS-DE-DADOS.md#133-decimal-exato)
  - [1.3.4 Booleano](01-FUNDAMENTOS/03-TIPOS-DE-DADOS.md#134-booleano)
  - [1.3.5 Data/hora](01-FUNDAMENTOS/03-TIPOS-DE-DADOS.md#135-datahora)
- **[1.4 `VARCHAR`, `CHAR` e `TEXT`](01-FUNDAMENTOS/04-VARCHAR-CHAR-TEXT.md)**
  - [1.4.1 `VARCHAR(n)`](01-FUNDAMENTOS/04-VARCHAR-CHAR-TEXT.md#141-varcharn)
  - [1.4.2 `CHAR(n)`](01-FUNDAMENTOS/04-VARCHAR-CHAR-TEXT.md#142-charn)
  - [1.4.3 `TEXT`](01-FUNDAMENTOS/04-VARCHAR-CHAR-TEXT.md#143-text)
  - [1.4.4 Regra prática](01-FUNDAMENTOS/04-VARCHAR-CHAR-TEXT.md#144-regra-prática)
- **[1.5 `NUMERIC(10,2)`](01-FUNDAMENTOS/05-NUMERIC-10-2.md)**
- **[1.6 `TIMESTAMPTZ NOT NULL DEFAULT now()`](01-FUNDAMENTOS/06-TIMESTAMPTZ.md)**

## Módulo 2 — PostgreSQL e pgAdmin

- **[2.1 PostgreSQL, pgAdmin e Query Tool](02-POSTGRESQL-PGADMIN/01-POSTGRESQL-E-PGADMIN.md)**
  - [2.1.1 Servidor não é database](02-POSTGRESQL-PGADMIN/01-POSTGRESQL-E-PGADMIN.md#211-servidor-não-é-database)
- **[2.2 Criar e selecionar o database](02-POSTGRESQL-PGADMIN/02-CREATE-DATABASE-E-CONEXAO.md)**
  - [2.2.1 PostgreSQL não usa `USE loja`](02-POSTGRESQL-PGADMIN/02-CREATE-DATABASE-E-CONEXAO.md#221-postgresql-não-usa-use-loja)
  - [2.2.2 Confirmar o banco atual](02-POSTGRESQL-PGADMIN/02-CREATE-DATABASE-E-CONEXAO.md#222-confirmar-o-banco-atual)
- **[2.3 Query Tool e segurança](02-POSTGRESQL-PGADMIN/03-QUERY-TOOL-SEGURANCA.md)**
  - [2.3.1 Atenção à seleção](02-POSTGRESQL-PGADMIN/03-QUERY-TOOL-SEGURANCA.md#231-atenção-à-seleção)
- **[2.4 Backup seguro e restauração no PostgreSQL](02-POSTGRESQL-PGADMIN/04-BACKUP-SEGURO-E-RESTAURACAO.md)**
  - [2.4.1 Objetivos da aula](02-POSTGRESQL-PGADMIN/04-BACKUP-SEGURO-E-RESTAURACAO.md#241-objetivos-da-aula)
  - [2.4.2 O que é backup?](02-POSTGRESQL-PGADMIN/04-BACKUP-SEGURO-E-RESTAURACAO.md#242-o-que-é-backup)
  - [2.4.3 Antes de começar](02-POSTGRESQL-PGADMIN/04-BACKUP-SEGURO-E-RESTAURACAO.md#243-antes-de-começar)
  - [2.4.4 Formatos de backup](02-POSTGRESQL-PGADMIN/04-BACKUP-SEGURO-E-RESTAURACAO.md#244-formatos-de-backup)
  - [2.4.5 Criando um backup no pgAdmin](02-POSTGRESQL-PGADMIN/04-BACKUP-SEGURO-E-RESTAURACAO.md#245-criando-um-backup-no-pgadmin)
  - [2.4.6 Criando o backup pelo terminal](02-POSTGRESQL-PGADMIN/04-BACKUP-SEGURO-E-RESTAURACAO.md#246-criando-o-backup-pelo-terminal)
  - [2.4.7 Restaurando com segurança](02-POSTGRESQL-PGADMIN/04-BACKUP-SEGURO-E-RESTAURACAO.md#247-restaurando-com-segurança)
  - [2.4.8 Como conferir a restauração](02-POSTGRESQL-PGADMIN/04-BACKUP-SEGURO-E-RESTAURACAO.md#248-como-conferir-a-restauração)
  - [2.4.9 Checklist final](02-POSTGRESQL-PGADMIN/04-BACKUP-SEGURO-E-RESTAURACAO.md#249-checklist-final)
  - [2.4.10 Exercício prático](02-POSTGRESQL-PGADMIN/04-BACKUP-SEGURO-E-RESTAURACAO.md#2410-exercício-prático)

## Módulo 3 — Modelagem

- **[3.1 Modelagem relacional](03-MODELAGEM/01-MODELAGEM-RELACIONAL.md)**
- **[3.2 Primary Key e Foreign Key](03-MODELAGEM/02-PRIMARY-KEY-FOREIGN-KEY.md)**
  - [3.2.1 Primary Key](03-MODELAGEM/02-PRIMARY-KEY-FOREIGN-KEY.md#321-primary-key)
  - [3.2.2 Foreign Key](03-MODELAGEM/02-PRIMARY-KEY-FOREIGN-KEY.md#322-foreign-key)
- **[3.3 Relacionamentos](03-MODELAGEM/03-RELACIONAMENTOS.md)**
  - [3.3.1 `1:1`](03-MODELAGEM/03-RELACIONAMENTOS.md#331-11)
  - [3.3.2 `1:N`](03-MODELAGEM/03-RELACIONAMENTOS.md#332-1n)
  - [3.3.3 `N:N`](03-MODELAGEM/03-RELACIONAMENTOS.md#333-nn)
- **[3.4 Tabela associativa para `N:N`](03-MODELAGEM/04-TABELA-ASSOCIATIVA-N-N.md)**
  - [3.4.1 PK composta](03-MODELAGEM/04-TABELA-ASSOCIATIVA-N-N.md#341-pk-composta)
  - [3.4.2 `ON DELETE CASCADE`](03-MODELAGEM/04-TABELA-ASSOCIATIVA-N-N.md#342-on-delete-cascade)
  - [3.4.3 `preco_unit`](03-MODELAGEM/04-TABELA-ASSOCIATIVA-N-N.md#343-preco_unit)
- **[3.5 Normalização — visão prática](03-MODELAGEM/05-NORMALIZACAO.md)**

## Módulo 4 — SQL Básico

- **[4.1 DDL e Constraints](04-SQL-BASICO/01-DDL-E-CONSTRAINTS.md)**
  - [4.1.1 DDL](04-SQL-BASICO/01-DDL-E-CONSTRAINTS.md#411-ddl)
  - [4.1.2 Constraints](04-SQL-BASICO/01-DDL-E-CONSTRAINTS.md#412-constraints)
- **[4.2 `INSERT INTO`](04-SQL-BASICO/02-INSERT-INTO.md)**
  - [4.2.1 Um registro](04-SQL-BASICO/02-INSERT-INTO.md#421-um-registro)
  - [4.2.2 Vários registros](04-SQL-BASICO/02-INSERT-INTO.md#422-vários-registros)
- **[4.3 `SELECT` e filtros](04-SQL-BASICO/03-SELECT-WHERE.md)**
  - [4.3.1 Todos](04-SQL-BASICO/03-SELECT-WHERE.md#431-todos)
  - [4.3.2 Específico](04-SQL-BASICO/03-SELECT-WHERE.md#432-específico)
  - [4.3.3 `IS NULL`](04-SQL-BASICO/03-SELECT-WHERE.md#433-is-null)
  - [4.3.4 `ILIKE`](04-SQL-BASICO/03-SELECT-WHERE.md#434-ilike)
  - [4.3.5 `BETWEEN`](04-SQL-BASICO/03-SELECT-WHERE.md#435-between)
  - [4.3.6 `IN`](04-SQL-BASICO/03-SELECT-WHERE.md#436-in)
- **[4.4 `ORDER BY`, `LIMIT` e `OFFSET`](04-SQL-BASICO/04-ORDER-LIMIT-OFFSET.md)**
  - [4.4.1 Ordenação](04-SQL-BASICO/04-ORDER-LIMIT-OFFSET.md#441-ordenação)
  - [4.4.2 `LIMIT`](04-SQL-BASICO/04-ORDER-LIMIT-OFFSET.md#442-limit)
  - [4.4.3 `OFFSET`](04-SQL-BASICO/04-ORDER-LIMIT-OFFSET.md#443-offset)
  - [4.4.4 Paginação](04-SQL-BASICO/04-ORDER-LIMIT-OFFSET.md#444-paginação)
- **[4.5 `UPDATE` e riscos reais](04-SQL-BASICO/05-UPDATE-E-RISCOS.md)**
  - [4.5.1 Correto](04-SQL-BASICO/05-UPDATE-E-RISCOS.md#451-correto)
  - [4.5.2 Perigoso](04-SQL-BASICO/05-UPDATE-E-RISCOS.md#452-perigoso)
  - [4.5.3 Regra de ouro](04-SQL-BASICO/05-UPDATE-E-RISCOS.md#453-regra-de-ouro)
  - [4.5.4 Danos possíveis em empresas](04-SQL-BASICO/05-UPDATE-E-RISCOS.md#454-danos-possíveis-em-empresas)
  - [4.5.5 Não altere PK sem necessidade](04-SQL-BASICO/05-UPDATE-E-RISCOS.md#455-não-altere-pk-sem-necessidade)
- **[4.6 `DELETE`, `TRUNCATE` e `DROP`](04-SQL-BASICO/06-DELETE-TRUNCATE-DROP.md)**
  - [4.6.1 `DELETE`](04-SQL-BASICO/06-DELETE-TRUNCATE-DROP.md#461-delete)
  - [4.6.2 `TRUNCATE`](04-SQL-BASICO/06-DELETE-TRUNCATE-DROP.md#462-truncate)
  - [4.6.3 `DROP`](04-SQL-BASICO/06-DELETE-TRUNCATE-DROP.md#463-drop)

## Módulo 5 — SQL Intermediário

- **[5.1 JOINs](05-SQL-INTERMEDIARIO/01-JOINS.md)**
  - [5.1.1 `INNER JOIN`](05-SQL-INTERMEDIARIO/01-JOINS.md#511-inner-join)
  - [5.1.2 `LEFT JOIN`](05-SQL-INTERMEDIARIO/01-JOINS.md#512-left-join)
  - [5.1.3 `RIGHT JOIN`](05-SQL-INTERMEDIARIO/01-JOINS.md#513-right-join)
- **[5.2 INNER, LEFT e RIGHT JOIN — passo a passo](05-SQL-INTERMEDIARIO/02-JOINS-DETALHADOS.md)**
  - [5.2.1 clientes](05-SQL-INTERMEDIARIO/02-JOINS-DETALHADOS.md#521-clientes)
  - [5.2.2 pedidos](05-SQL-INTERMEDIARIO/02-JOINS-DETALHADOS.md#522-pedidos)
  - [5.2.3 INNER](05-SQL-INTERMEDIARIO/02-JOINS-DETALHADOS.md#523-inner)
  - [5.2.4 LEFT](05-SQL-INTERMEDIARIO/02-JOINS-DETALHADOS.md#524-left)
  - [5.2.5 RIGHT](05-SQL-INTERMEDIARIO/02-JOINS-DETALHADOS.md#525-right)
  - [5.2.6 Clientes sem pedidos](05-SQL-INTERMEDIARIO/02-JOINS-DETALHADOS.md#526-clientes-sem-pedidos)
- **[5.3 `GROUP BY` e agregações](05-SQL-INTERMEDIARIO/03-GROUP-BY-AGREGACOES.md)**
  - [5.3.1 `COUNT`](05-SQL-INTERMEDIARIO/03-GROUP-BY-AGREGACOES.md#531-count)
  - [5.3.2 `SUM`](05-SQL-INTERMEDIARIO/03-GROUP-BY-AGREGACOES.md#532-sum)
  - [5.3.3 `AVG`](05-SQL-INTERMEDIARIO/03-GROUP-BY-AGREGACOES.md#533-avg)
  - [5.3.4 `MIN`](05-SQL-INTERMEDIARIO/03-GROUP-BY-AGREGACOES.md#534-min)
  - [5.3.5 `MAX`](05-SQL-INTERMEDIARIO/03-GROUP-BY-AGREGACOES.md#535-max)
  - [5.3.6 Pedidos por cliente](05-SQL-INTERMEDIARIO/03-GROUP-BY-AGREGACOES.md#536-pedidos-por-cliente)
- **[5.4 `WHERE` x `HAVING`](05-SQL-INTERMEDIARIO/04-WHERE-HAVING.md)**
  - [5.4.1 `WHERE`](05-SQL-INTERMEDIARIO/04-WHERE-HAVING.md#541-where)
  - [5.4.2 `HAVING`](05-SQL-INTERMEDIARIO/04-WHERE-HAVING.md#542-having)
  - [5.4.3 Exemplo](05-SQL-INTERMEDIARIO/04-WHERE-HAVING.md#543-exemplo)
- **[5.5 JOIN com quatro tabelas](05-SQL-INTERMEDIARIO/05-JOIN-4-TABELAS.md)**
  - [5.5.1 Por que pode retornar nada?](05-SQL-INTERMEDIARIO/05-JOIN-4-TABELAS.md#551-por-que-pode-retornar-nada)
  - [5.5.2 Diagnóstico](05-SQL-INTERMEDIARIO/05-JOIN-4-TABELAS.md#552-diagnóstico)

## Módulo 6 — SQL Avançado

- **[6.1 Transações](06-SQL-AVANCADO/01-TRANSACOES.md)**
  - [6.1.1 `BEGIN`](06-SQL-AVANCADO/01-TRANSACOES.md#611-begin)
  - [6.1.2 `COMMIT`](06-SQL-AVANCADO/01-TRANSACOES.md#612-commit)
  - [6.1.3 `ROLLBACK`](06-SQL-AVANCADO/01-TRANSACOES.md#613-rollback)
  - [6.1.4 Exemplo](06-SQL-AVANCADO/01-TRANSACOES.md#614-exemplo)
- **[6.2 `generate_series`, `%`, `LPAD`, `::TEXT`](06-SQL-AVANCADO/02-GENERATE-SERIES-MODULO-LPAD.md)**
  - [6.2.1 Série](06-SQL-AVANCADO/02-GENERATE-SERIES-MODULO-LPAD.md#621-série)
  - [6.2.2 `%` é módulo](06-SQL-AVANCADO/02-GENERATE-SERIES-MODULO-LPAD.md#622--é-módulo)
  - [6.2.3 Ciclo 1 a 10](06-SQL-AVANCADO/02-GENERATE-SERIES-MODULO-LPAD.md#623-ciclo-1-a-10)
  - [6.2.4 Conversão](06-SQL-AVANCADO/02-GENERATE-SERIES-MODULO-LPAD.md#624-conversão)
  - [6.2.5 `LPAD`](06-SQL-AVANCADO/02-GENERATE-SERIES-MODULO-LPAD.md#625-lpad)
  - [6.2.6 Concatenação](06-SQL-AVANCADO/02-GENERATE-SERIES-MODULO-LPAD.md#626-concatenação)
- **[6.3 Subquery](06-SQL-AVANCADO/03-SUBQUERY.md)**
- **[6.4 `CROSS JOIN` e `VALUES`](06-SQL-AVANCADO/04-CROSS-JOIN-VALUES.md)**
  - [6.4.1 `VALUES`](06-SQL-AVANCADO/04-CROSS-JOIN-VALUES.md#641-values)
  - [6.4.2 `CROSS JOIN`](06-SQL-AVANCADO/04-CROSS-JOIN-VALUES.md#642-cross-join)
- **[6.5 Distribuindo produtos com módulo](06-SQL-AVANCADO/05-DISTRIBUICAO-MODULO.md)**
  - [6.5.1 Pedido 1](06-SQL-AVANCADO/05-DISTRIBUICAO-MODULO.md#651-pedido-1)
  - [6.5.2 Pedido 2](06-SQL-AVANCADO/05-DISTRIBUICAO-MODULO.md#652-pedido-2)

## Módulo 7 — Banco Loja

- **[7.0 🏪 Projeto Banco `loja`](07-BANCO-LOJA/00-BANCO-LOJA.md)**
  - [7.0.1 Tabelas](07-BANCO-LOJA/00-BANCO-LOJA.md#701-tabelas)
- **[7.1 Tabela `clientes`](07-BANCO-LOJA/01-TABELA-CLIENTES.md)**
  - [7.1.1 Por quê?](07-BANCO-LOJA/01-TABELA-CLIENTES.md#711-por-quê)
- **[7.2 Tabela `produtos`](07-BANCO-LOJA/02-TABELA-PRODUTOS.md)**
- **[7.3 Tabela `pedidos`](07-BANCO-LOJA/03-TABELA-PEDIDOS.md)**
  - [7.3.1 Relação](07-BANCO-LOJA/03-TABELA-PEDIDOS.md#731-relação)
- **[7.4 Tabela `itens_pedido`](07-BANCO-LOJA/04-TABELA-ITENS-PEDIDO.md)**
- **[7.5 Popular completamente o banco `loja`](07-BANCO-LOJA/05-POPULAR-LOJA.md)**
  - [7.5.1 Conferência](07-BANCO-LOJA/05-POPULAR-LOJA.md#751-conferência)
- **[7.6 Consultas do banco `loja`](07-BANCO-LOJA/06-CONSULTAS-LOJA.md)**
  - [7.6.1 Clientes](07-BANCO-LOJA/06-CONSULTAS-LOJA.md#761-clientes)
  - [7.6.2 Produtos entre 100 e 500](07-BANCO-LOJA/06-CONSULTAS-LOJA.md#762-produtos-entre-100-e-500)
  - [7.6.3 Clientes sem pedidos](07-BANCO-LOJA/06-CONSULTAS-LOJA.md#763-clientes-sem-pedidos)
  - [7.6.4 Pedidos por cliente](07-BANCO-LOJA/06-CONSULTAS-LOJA.md#764-pedidos-por-cliente)
  - [7.6.5 Total do pedido](07-BANCO-LOJA/06-CONSULTAS-LOJA.md#765-total-do-pedido)
  - [7.6.6 Produtos mais vendidos](07-BANCO-LOJA/06-CONSULTAS-LOJA.md#766-produtos-mais-vendidos)
- **[7.8 Popular banco `loja` — 30 registros por tabela](07-BANCO-LOJA/08-POPULAR-30-REGISTROS.md)**
  - [7.8.1 Resultado esperado](07-BANCO-LOJA/08-POPULAR-30-REGISTROS.md#781-resultado-esperado)
  - [7.8.2 Ordem de execução](07-BANCO-LOJA/08-POPULAR-30-REGISTROS.md#782-ordem-de-execução)
  - [7.8.3 Script de população](07-BANCO-LOJA/08-POPULAR-30-REGISTROS.md#783-script-de-população)
  - [7.8.4 Conferência das quantidades](07-BANCO-LOJA/08-POPULAR-30-REGISTROS.md#784-conferência-das-quantidades)
  - [7.8.5 Conferência dos relacionamentos](07-BANCO-LOJA/08-POPULAR-30-REGISTROS.md#785-conferência-dos-relacionamentos)
  - [7.8.6 Consulta extra: total por pedido](07-BANCO-LOJA/08-POPULAR-30-REGISTROS.md#786-consulta-extra-total-por-pedido)

## Módulo 8 — Projeto Padaria

- **[8.0 🥖 Projeto Final — Padaria](08-PROJETO-PADARIA/00-PROJETO-PADARIA.md)**
  - [8.0.1 Objetivo](08-PROJETO-PADARIA/00-PROJETO-PADARIA.md#801-objetivo)
- **[8.1 Modelagem da Padaria](08-PROJETO-PADARIA/01-MODELAGEM-PADARIA.md)**
  - [8.1.1 Cliente → Pedido](08-PROJETO-PADARIA/01-MODELAGEM-PADARIA.md#811-cliente--pedido)
  - [8.1.2 Categoria → Produto](08-PROJETO-PADARIA/01-MODELAGEM-PADARIA.md#812-categoria--produto)
  - [8.1.3 Pedido ↔ Produto](08-PROJETO-PADARIA/01-MODELAGEM-PADARIA.md#813-pedido--produto)
  - [8.1.4 Produto ↔ Fornecedor](08-PROJETO-PADARIA/01-MODELAGEM-PADARIA.md#814-produto--fornecedor)
- **[8.2 Criar o database e as tabelas da Padaria](08-PROJETO-PADARIA/02-CRIAR-BANCO-PADARIA.md)**
  - [8.2.1 Database](08-PROJETO-PADARIA/02-CRIAR-BANCO-PADARIA.md#821-database)
  - [8.2.2 Tabelas](08-PROJETO-PADARIA/02-CRIAR-BANCO-PADARIA.md#822-tabelas)
- **[8.3 Popular a Padaria](08-PROJETO-PADARIA/03-POPULAR-PADARIA.md)**
  - [8.3.1 Conferência](08-PROJETO-PADARIA/03-POPULAR-PADARIA.md#831-conferência)
- **[8.4 JOINs da Padaria](08-PROJETO-PADARIA/04-JOINS-PADARIA.md)**
  - [8.4.1 Pedido + cliente](08-PROJETO-PADARIA/04-JOINS-PADARIA.md#841-pedido--cliente)
  - [8.4.2 Todos os clientes, mesmo sem pedido](08-PROJETO-PADARIA/04-JOINS-PADARIA.md#842-todos-os-clientes-mesmo-sem-pedido)
  - [8.4.3 Produto + categoria](08-PROJETO-PADARIA/04-JOINS-PADARIA.md#843-produto--categoria)
  - [8.4.4 Pedido completo](08-PROJETO-PADARIA/04-JOINS-PADARIA.md#844-pedido-completo)
  - [8.4.5 N:N produto ↔ fornecedor](08-PROJETO-PADARIA/04-JOINS-PADARIA.md#845-nn-produto--fornecedor)
- **[8.5 Relatórios da Padaria](08-PROJETO-PADARIA/05-GROUP-BY-RELATORIOS.md)**
  - [8.5.1 Total de cada pedido](08-PROJETO-PADARIA/05-GROUP-BY-RELATORIOS.md#851-total-de-cada-pedido)
  - [8.5.2 Pedidos por cliente](08-PROJETO-PADARIA/05-GROUP-BY-RELATORIOS.md#852-pedidos-por-cliente)
  - [8.5.3 Produtos mais vendidos](08-PROJETO-PADARIA/05-GROUP-BY-RELATORIOS.md#853-produtos-mais-vendidos)
  - [8.5.4 Estoque por categoria](08-PROJETO-PADARIA/05-GROUP-BY-RELATORIOS.md#854-estoque-por-categoria)
  - [8.5.5 Clientes com pelo menos 2 pedidos](08-PROJETO-PADARIA/05-GROUP-BY-RELATORIOS.md#855-clientes-com-pelo-menos-2-pedidos)
  - [8.5.6 Menor preço de fornecedor por produto](08-PROJETO-PADARIA/05-GROUP-BY-RELATORIOS.md#856-menor-preço-de-fornecedor-por-produto)
- **[8.6 Desafios da Padaria](08-PROJETO-PADARIA/06-DESAFIOS-PADARIA.md)**

## Módulo 9 — Exercícios

- **[9.0 Exercícios](09-EXERCICIOS/00-LISTA-DE-EXERCICIOS.md)**
  - [9.0.1 Básico](09-EXERCICIOS/00-LISTA-DE-EXERCICIOS.md#901-básico)
  - [9.0.2 Intermediário](09-EXERCICIOS/00-LISTA-DE-EXERCICIOS.md#902-intermediário)
  - [9.0.3 Avançado](09-EXERCICIOS/00-LISTA-DE-EXERCICIOS.md#903-avançado)
- **[9.1 Gabarito-base](09-EXERCICIOS/01-GABARITO-BASE.md)**
  - [9.1.1 1:N](09-EXERCICIOS/01-GABARITO-BASE.md#911-1n)
  - [9.1.2 N:N](09-EXERCICIOS/01-GABARITO-BASE.md#912-nn)

## Módulo 10 — Checklists

- **[10.1 Checklist de Segurança](10-CHECKLISTS/01-CHECKLIST-SEGURANCA.md)**
- **[10.2 Cola SQL](10-CHECKLISTS/02-COLA-SQL.md)**
  - [10.2.1 Estrutura](10-CHECKLISTS/02-COLA-SQL.md#1021-estrutura)
  - [10.2.2 CRUD](10-CHECKLISTS/02-COLA-SQL.md#1022-crud)
  - [10.2.3 Filtros](10-CHECKLISTS/02-COLA-SQL.md#1023-filtros)
  - [10.2.4 Ordenação/paginação](10-CHECKLISTS/02-COLA-SQL.md#1024-ordenaçãopaginação)
  - [10.2.5 Relacionamentos](10-CHECKLISTS/02-COLA-SQL.md#1025-relacionamentos)
  - [10.2.6 Agregações](10-CHECKLISTS/02-COLA-SQL.md#1026-agregações)
  - [10.2.7 Segurança/integridade](10-CHECKLISTS/02-COLA-SQL.md#1027-segurançaintegridade)
  - [10.2.8 Transação](10-CHECKLISTS/02-COLA-SQL.md#1028-transação)
  - [10.2.9 PostgreSQL](10-CHECKLISTS/02-COLA-SQL.md#1029-postgresql)
  - [10.2.10 Supabase](10-CHECKLISTS/02-COLA-SQL.md#10210-supabase)
- **[10.3 Checklist Supabase](10-CHECKLISTS/03-CHECKLIST-SUPABASE.md)**

## Módulo 11 — Supabase

- **[11.0 ☁️ Módulo Supabase — Levando a Padaria para a nuvem](11-SUPABASE/00-SUPABASE-INICIO.md)**
  - [11.0.1 🎯 Objetivo](11-SUPABASE/00-SUPABASE-INICIO.md#1101--objetivo)
  - [11.0.2 🧰 Antes de começar](11-SUPABASE/00-SUPABASE-INICIO.md#1102--antes-de-começar)
  - [11.0.3 🗺️ Caminho do módulo](11-SUPABASE/00-SUPABASE-INICIO.md#1103--caminho-do-módulo)
  - [11.0.4 ⏱️ Plano de aula sugerido (120 min)](11-SUPABASE/00-SUPABASE-INICIO.md#1104--plano-de-aula-sugerido-120-min)
  - [11.0.5 📎 Material de apoio](11-SUPABASE/00-SUPABASE-INICIO.md#1105--material-de-apoio)
- **[11.1 🧠 O que é o Supabase](11-SUPABASE/01-O-QUE-E-SUPABASE.md)**
  - [11.1.1 🏠 Local x ☁️ Supabase](11-SUPABASE/01-O-QUE-E-SUPABASE.md#1111--local-x--supabase)
  - [11.1.2 🧩 O que vem dentro do Supabase](11-SUPABASE/01-O-QUE-E-SUPABASE.md#1112--o-que-vem-dentro-do-supabase)
  - [11.1.3 📊 Hierarquia](11-SUPABASE/01-O-QUE-E-SUPABASE.md#1113--hierarquia)
  - [11.1.4 💸 Limites do plano gratuito](11-SUPABASE/01-O-QUE-E-SUPABASE.md#1114--limites-do-plano-gratuito)
  - [11.1.5 🔑 Chaves de API (você vai ver na aula)](11-SUPABASE/01-O-QUE-E-SUPABASE.md#1115--chaves-de-api-você-vai-ver-na-aula)
  - [11.1.6 ✅ Resumo](11-SUPABASE/01-O-QUE-E-SUPABASE.md#1116--resumo)
- **[11.2 🚀 Criar conta e projeto](11-SUPABASE/02-CRIAR-CONTA-E-PROJETO.md)**
  - [11.2.1 Passo 01 — Criar a conta](11-SUPABASE/02-CRIAR-CONTA-E-PROJETO.md#1121-passo-01--criar-a-conta)
  - [11.2.2 Passo 02 — Criar o projeto](11-SUPABASE/02-CRIAR-CONTA-E-PROJETO.md#1122-passo-02--criar-o-projeto)
  - [11.2.3 O que você deve ver no fim](11-SUPABASE/02-CRIAR-CONTA-E-PROJETO.md#1123-o-que-você-deve-ver-no-fim)
  - [11.2.4 Mapa do painel](11-SUPABASE/02-CRIAR-CONTA-E-PROJETO.md#1124-mapa-do-painel)
- **[11.3 🔌 Dados de conexão](11-SUPABASE/03-DADOS-DE-CONEXAO.md)**
  - [11.3.1 Onde encontrar](11-SUPABASE/03-DADOS-DE-CONEXAO.md#1131-onde-encontrar)
  - [11.3.2 O que anotar](11-SUPABASE/03-DADOS-DE-CONEXAO.md#1132-o-que-anotar)
  - [11.3.3 Por que Session pooler?](11-SUPABASE/03-DADOS-DE-CONEXAO.md#1133-por-que-session-pooler)
  - [11.3.4 Anotação para a aula](11-SUPABASE/03-DADOS-DE-CONEXAO.md#1134-anotação-para-a-aula)
- **[11.4 🔗 Conectar o pgAdmin ao Supabase](11-SUPABASE/04-CONECTAR-PGADMIN.md)**
  - [11.4.1 Passo a passo (só mouse)](11-SUPABASE/04-CONECTAR-PGADMIN.md#1141-passo-a-passo-só-mouse)
  - [11.4.2 Se der erro](11-SUPABASE/04-CONECTAR-PGADMIN.md#1142-se-der-erro)
  - [11.4.3 Dicas](11-SUPABASE/04-CONECTAR-PGADMIN.md#1143-dicas)
- **[11.5 📤 Exportar o banco local](11-SUPABASE/05-EXPORTAR-BANCO-LOCAL.md)**
  - [11.5.1 Por que Plain + INSERT?](11-SUPABASE/05-EXPORTAR-BANCO-LOCAL.md#1151-por-que-plain--insert)
  - [11.5.2 Passo a passo](11-SUPABASE/05-EXPORTAR-BANCO-LOCAL.md#1152-passo-a-passo)
  - [11.5.3 Como o banco da aula é](11-SUPABASE/05-EXPORTAR-BANCO-LOCAL.md#1153-como-o-banco-da-aula-é)
  - [11.5.4 Checklist](11-SUPABASE/05-EXPORTAR-BANCO-LOCAL.md#1154-checklist)
- **[11.6 📥 Importar o `padaria.sql` no Supabase](11-SUPABASE/06-IMPORTAR-NO-SUPABASE.md)**
  - [11.6.1 Passo a passo](11-SUPABASE/06-IMPORTAR-NO-SUPABASE.md#1161-passo-a-passo)
  - [11.6.2 Avisos que podem aparecer](11-SUPABASE/06-IMPORTAR-NO-SUPABASE.md#1162-avisos-que-podem-aparecer)
  - [11.6.3 Para repetir do zero](11-SUPABASE/06-IMPORTAR-NO-SUPABASE.md#1163-para-repetir-do-zero)
- **[11.7 ✅ Conferir a migração](11-SUPABASE/07-CONFERIR-MIGRACAO.md)**
  - [11.7.1 Ver as tabelas](11-SUPABASE/07-CONFERIR-MIGRACAO.md#1171-ver-as-tabelas)
  - [11.7.2 Contar as linhas](11-SUPABASE/07-CONFERIR-MIGRACAO.md#1172-contar-as-linhas)
  - [11.7.3 Testar uma consulta das aulas](11-SUPABASE/07-CONFERIR-MIGRACAO.md#1173-testar-uma-consulta-das-aulas)
  - [11.7.4 Conferir o banco conectado](11-SUPABASE/07-CONFERIR-MIGRACAO.md#1174-conferir-o-banco-conectado)
- **[11.8 🔒 Segurança: RLS, senha e chaves](11-SUPABASE/08-SEGURANCA-RLS.md)**
  - [11.8.1 Ligar o RLS (Row Level Security)](11-SUPABASE/08-SEGURANCA-RLS.md#1181-ligar-o-rls-row-level-security)
  - [11.8.2 Senha fora do Git](11-SUPABASE/08-SEGURANCA-RLS.md#1182-senha-fora-do-git)
  - [11.8.3 As duas chaves](11-SUPABASE/08-SEGURANCA-RLS.md#1183-as-duas-chaves)
  - [11.8.4 Checklist de segurança](11-SUPABASE/08-SEGURANCA-RLS.md#1184-checklist-de-segurança)
- **[11.9 🎮 Desafios do módulo Supabase](11-SUPABASE/09-DESAFIOS-SUPABASE.md)**
  - [11.9.1 Desafios](11-SUPABASE/09-DESAFIOS-SUPABASE.md#1191-desafios)
  - [11.9.2 👑 Boss](11-SUPABASE/09-DESAFIOS-SUPABASE.md#1192--boss)
  - [11.9.3 🧪 Teste da sequência](11-SUPABASE/09-DESAFIOS-SUPABASE.md#1193--teste-da-sequência)
  - [11.9.4 Bônus](11-SUPABASE/09-DESAFIOS-SUPABASE.md#1194-bônus)
  - [11.9.5 Save Point](11-SUPABASE/09-DESAFIOS-SUPABASE.md#1195-save-point)

---

[⬆ Voltar ao topo](#como-usar-esta-apostila) · [🗺️ Índice geral de todas as apostilas](../INDICE-GERAL.md)

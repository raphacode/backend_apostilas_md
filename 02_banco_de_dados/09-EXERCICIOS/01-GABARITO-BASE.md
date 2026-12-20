# 9.1 Gabarito-base

> 🧭 **Navegação:** [⬅ Anterior](00-LISTA-DE-EXERCICIOS.md) · [📚 Índice](../INDICE.md) · [Próximo ➡](../10-CHECKLISTS/01-CHECKLIST-SEGURANCA.md)
> <br>Anterior: _9.0 Exercícios_
> <br>Próximo: _10.1 Checklist de Segurança_

## Sumário desta aula

_Clique em qualquer item para ir direto à seção. Em cada seção há um link “Voltar ao sumário”._

- [9.1.1 1:N](#911-1n)
- [9.1.2 N:N](#912-nn)


## 9.1.1 1:N

[⬆ Voltar ao sumário](#sumário-desta-aula)
```sql
CREATE TABLE autores (
    id_autor BIGSERIAL PRIMARY KEY,
    nome VARCHAR(255) NOT NULL
);

CREATE TABLE livros (
    id_livro BIGSERIAL PRIMARY KEY,
    id_autor BIGINT NOT NULL REFERENCES autores(id_autor),
    titulo VARCHAR(255) NOT NULL
);
```

## 9.1.2 N:N

[⬆ Voltar ao sumário](#sumário-desta-aula)
```sql
CREATE TABLE alunos (
    id_aluno BIGSERIAL PRIMARY KEY,
    nome VARCHAR(255) NOT NULL
);

CREATE TABLE cursos (
    id_curso BIGSERIAL PRIMARY KEY,
    nome VARCHAR(255) NOT NULL
);

CREATE TABLE aluno_curso (
    id_aluno BIGINT NOT NULL REFERENCES alunos(id_aluno),
    id_curso BIGINT NOT NULL REFERENCES cursos(id_curso),
    PRIMARY KEY (id_aluno, id_curso)
);
```

---

> 🧭 **Navegação:** [⬅ Anterior](00-LISTA-DE-EXERCICIOS.md) · [📚 Índice](../INDICE.md) · [Próximo ➡](../10-CHECKLISTS/01-CHECKLIST-SEGURANCA.md)
> <br>Anterior: _9.0 Exercícios_
> <br>Próximo: _10.1 Checklist de Segurança_

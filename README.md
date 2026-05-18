# TEMPLATE_SEMINARIOS

Template público para apresentações de seminários em LaTeX Beamer.

O repositório contém um modelo `main.tex` configurado com o tema Madrid, suporte a português brasileiro, comandos matemáticos auxiliares e uma estrutura inicial de slides para apresentações acadêmicas. Também inclui imagens usadas no modelo, como o logotipo da UnB (`unb.eps`) e uma figura em `IMAGES/erast.jpg`, além de um PDF compilado (`main.pdf`).

## Uso

Edite o arquivo `main.tex` para substituir as informações do título, aluno, orientador, data e conteúdo dos slides.

Para compilar, use uma distribuição LaTeX com suporte a Beamer, por exemplo:

```bash
pdflatex main.tex
```

O arquivo `.gitignore` já está configurado para ignorar arquivos auxiliares gerados durante a compilação LaTeX.

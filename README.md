# Template modular em LaTeX — Projeto Final Ilum

Este projeto reorganiza o template em arquivos menores, para facilitar leitura, manutenção e ajustes finos.

## Estrutura

- `main.tex`: arquivo principal do projeto.
- `Settings/`: configurações globais.
  - `Packages.tex`: pacotes utilizados.
  - `Layout.tex`: margens, espaçamento e fonte principal.
  - `Metadata.tex`: dados editáveis da capa e ajustes finos do rodapé.
  - `Commands.tex`: comandos auxiliares reutilizáveis.
  - `Background.tex`: cabeçalho e rodapé gráficos aplicados a todas as páginas.
- `Pages/`: páginas especiais.
  - `Cover.tex`: definição da capa.
  - `Guidelines.tex`: página de orientações.
- `Chapters/`: conteúdo do projeto, separado por seções.
- `Images/`: imagens fixas do template.

## Como editar

1. Altere os campos da capa em `Settings/Metadata.tex`.
2. Ajuste posição/largura/tamanho do rodapé também em `Settings/Metadata.tex`.
3. Edite o texto de cada seção nos arquivos dentro de `Chapters/`.
4. Caso queira ajustar a capa, altere `Pages/Cover.tex`.

## Compilação

Use **XeLaTeX**.

Exemplo:

```bash
xelatex main.tex
```

ou com `latexmk`:

```bash
latexmk -pdf main.tex
```

## Observação

O template mantém a lógica visual do arquivo anterior, mas com organização modular. Isso facilita trocar seções, ajustar o rodapé, revisar a capa e manter o projeto limpo ao longo do desenvolvimento.

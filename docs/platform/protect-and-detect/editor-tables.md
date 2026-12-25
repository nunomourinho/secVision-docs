# Tabelas no editor

Os campos com editor da plataforma aceitam tabelas: o sumário, a descrição de cada referência e o texto de cada recomendação dos relatórios de recomendações, e o corpo dos documentos do SGSI. Uma tabela pode ser colada do Excel, do Word ou de uma página web, ou criada de raiz, e segue para a pré-visualização, a impressão e o Word.

```{video} 374-tabelas-no-editor
```

## Acesso

As tabelas não têm ecrã próprio: aparecem no editor de texto dos ecrãs que o usam.

- **Detetar** > **IOC & Intelligence** > **Relatórios de Recomendações** — o sumário, as referências e as recomendações de cada relatório (ver {doc}`/wazuh/software-and-cve-search`).
- **Proteger** > **SGSI** > as listas de documentos (políticas, procedimentos, planos) — o corpo de cada documento (ver {doc}`isms-documents`).

## Finalidade

Um levantamento de sistemas afetados, uma matriz de responsabilidades ou uma lista de prazos são, por natureza, tabelas. Colados como texto corrido, perdem as colunas e deixam de se ler. Com o editor a aceitar tabelas, o levantamento entra tal como foi feito, e chega ao relatório final ou ao documento aprovado sem ser escrito duas vezes.

## Colar uma tabela


1. Copie a tabela no Excel, no Word ou numa página web.
2. Clique no campo com editor, no ponto onde a quer, e cole (**Ctrl+V**).

A tabela entra com as linhas, as colunas e o texto das células. **A apresentação colada não entra**: cores, fundos, tipos de letra e larguras de coluna ficam de fora, e a tabela ajusta-se ao texto, para caber no ecrã e na página A4 do Word. A linha de cabeçalho de uma folha de Excel chega como uma linha normal: marque-a como cabeçalho na barra **Tabela:** (abaixo).

## Criar uma tabela de raiz

O botão **Inserir tabela** da barra do editor cria uma tabela de três linhas por três colunas, com linha de cabeçalho. A tecla **Tab** passa à célula seguinte, e **Shift+Tab** volta à anterior.

## A barra «Tabela:»

Com o cursor numa célula, aparece na barra do editor o grupo **Tabela:**, com os botões:

| Botão | O que faz |
|---|---|
| **Linha acima** / **Linha abaixo** | acrescenta uma linha antes ou depois da do cursor |
| **Coluna à esquerda** / **Coluna à direita** | acrescenta uma coluna antes ou depois da do cursor |
| **Apagar linha** / **Apagar coluna** | apaga a linha ou a coluna do cursor |
| **Primeira linha como cabeçalho** | liga ou desliga a linha de cabeçalho (negrito, com fundo) |
| **Juntar células selecionadas** | só aparece com várias células selecionadas: arraste o rato por cima delas |
| **Dividir célula** | só aparece numa célula juntada: volta a separá-la |
| **Apagar tabela** | apaga a tabela inteira |

Fora de uma tabela, o grupo não aparece.

## No Word, na impressão e de volta

- A **pré-visualização** e a **impressão** do relatório mostram a tabela como no editor.
- No **Word** exportado, a tabela sai com bordas, a linha de cabeçalho repete-se em cada página e as células de cabeçalho levam fundo cinzento.
- Num documento do SGSI, **⋯** > **Importar Word corrigido** traz as tabelas do corpo de volta, com as células juntas e a linha de cabeçalho: é pelo fundo cinzento que a célula volta a ser de cabeçalho. Num ficheiro escrito de raiz, fora da plataforma, as tabelas são quase sempre a capa e os metadados, e ficam de fora; o ecrã diz quantas.

## Em imagens

Fotogramas do vídeo, pela ordem do trabalho.

```{figure} /_static/img/374-tabelas-no-editor/01.jpg
:alt: Detetar > IOC & Intelligence > Relatórios de Recomendações

**Detetar > IOC & Intelligence > Relatórios de Recomendações** — Em Relatórios de Recomendações, cria-se um relatório para o alerta.
```

```{figure} /_static/img/374-tabelas-no-editor/02.jpg
:alt: Colar a tabela copiada do Excel · sistemas fictícios

**Colar a tabela copiada do Excel · sistemas fictícios** — No sumário, escreve-se uma frase de contexto e cola-se a tabela copiada da folha de Excel, com Ctrl+V.
```

```{figure} /_static/img/374-tabelas-no-editor/03.jpg
:alt: A barra «Tabela:»

**A barra «Tabela:»** — Com o cursor numa célula, aparece a barra Tabela.
```

```{figure} /_static/img/374-tabelas-no-editor/04.jpg
:alt: Guardar

**Guardar** — Guardar grava o sumário com a tabela.
```

```{figure} /_static/img/374-tabelas-no-editor/05.jpg
:alt: Descarregar .docx

**Descarregar .docx** — A tabela segue para a pré-visualização, para a impressão e para o Word.
```

```{figure} /_static/img/374-tabelas-no-editor/06.jpg
:alt: Proteger > SGSI > Procedimentos

**Proteger > SGSI > Procedimentos** — Nos documentos do SGSI é igual.
```

## Resumo

- Cola tabelas do Excel, do Word e de páginas web, ou cria-as de raiz.
- Acrescenta e apaga linhas e colunas, junta e divide células, e marca o cabeçalho.
- Segue para a pré-visualização, a impressão e o Word, e volta do Word com o cabeçalho.
- Cores, fundos, larguras de coluna e imagens não entram no editor.
- Um campo pode ter até 900 mil caracteres. Acima disso, a plataforma recusa a gravação e diz porquê, em vez de cortar o texto a meio de uma tabela.

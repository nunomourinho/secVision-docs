# Tabelas no editor

```{video} 374-tabelas-no-editor
```

## O que é e porque interessa

Um levantamento de sistemas afetados, uma matriz de responsabilidades ou uma lista de prazos são, por natureza, tabelas. Colados como texto corrido, perdem as colunas e deixam de se ler — e alguém acaba por escrever tudo outra vez.

Os campos com editor da plataforma aceitam **tabelas**: coladas do Excel, do Word ou de uma página web, ou criadas de raiz. A tabela segue tal como está para a pré-visualização, a impressão e o Word.

## Como funciona na prática

Imagina que chega um alerta crítico sobre o FortiOS, o sistema das firewalls Fortinet.

1. A equipa de redes do Instituto Politécnico de Vila Nova responde com uma folha de Excel: uma firewall por linha, com a versão, a exposição e a prioridade.
2. A técnica de segurança cria um relatório de recomendações, copia a folha e cola-a no sumário (**Ctrl+V**). Entra como tabela, com as linhas e as colunas.
3. Na barra **Tabela:**, marca a primeira linha como cabeçalho, acrescenta uma firewall que faltava e junta duas células para escrever «por confirmar».
4. Descarrega o Word para a direção. Ninguém escreveu o levantamento duas vezes.

## Como usar (passo a passo)

**Acesso:** as tabelas não têm ecrã próprio — aparecem no editor de texto dos ecrãs que o usam:

- **Detetar** > **IOC & Intelligence** > **Relatórios de Recomendações** — o sumário, as referências e as recomendações de cada relatório (ver {doc}`/wazuh/software-and-cve-search`);
- **Proteger** > **SGSI** > as listas de documentos (políticas, procedimentos, planos) — o corpo de cada documento (ver {doc}`isms-documents`).

### 1. Colar uma tabela

1. Copie a tabela no Excel, no Word ou numa página web.
2. Clique no campo com editor, no ponto onde a quer, e cole (**Ctrl+V**).

A tabela entra com as linhas, as colunas e o texto das células. **A apresentação colada não entra**: cores, fundos, tipos de letra e larguras de coluna ficam de fora, e a tabela ajusta-se ao texto, para caber no ecrã e na página A4 do Word. A linha de cabeçalho de uma folha de Excel chega como uma linha normal: marque-a como cabeçalho na barra **Tabela:** (abaixo).

### 2. Criar uma tabela de raiz

O botão **Inserir tabela** da barra do editor cria uma tabela de três linhas por três colunas, com linha de cabeçalho. A tecla **Tab** passa à célula seguinte, e **Shift+Tab** volta à anterior.

### 3. A barra «Tabela:»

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

### 4. No Word, na impressão e de volta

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

## Regras importantes e o porquê

- **A apresentação colada não entra: cores, fundos, tipos de letra e larguras de coluna.** A tabela ajusta-se ao texto, para caber no ecrã e na página A4. Uma folha larga, com as larguras originais, sairia cortada no Word.
- **A linha de cabeçalho do Excel chega como uma linha normal.** O Excel não diz qual é o cabeçalho; marca-se na barra **Tabela:**, e é essa marca que faz a linha repetir-se em cada página do Word.
- **No Word, a linha de cabeçalho repete-se em cada página.** Numa tabela longa, cada página continua a dizer o que é cada coluna.
- **As células de cabeçalho levam fundo cinzento no Word.** É por esse fundo que, ao importar de volta um Word corrigido, a célula volta a ser de cabeçalho.
- **Num Word escrito de raiz, fora da plataforma, as tabelas ficam de fora ao importar.** Quase sempre são a capa e os metadados, que não pertencem ao corpo; o ecrã diz quantas ficaram de fora, para nada se perder em silêncio.
- **As imagens continuam fora do editor.** O editor guarda texto e estrutura; as imagens anexam-se à parte.
- **Um campo leva até 900 mil caracteres.** Acima disso a plataforma recusa a gravação e diz porquê, em vez de cortar o texto a meio de uma tabela — o que estragaria o documento sem ninguém dar por isso.

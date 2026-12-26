# O levantamento e o relatório intercalar

```{video} 376-levantamento-e-relatorio-intercalar
```

## O que é e porque interessa

Antes de uma auditoria de certificação, as entidades fazem um **levantamento**: medida a medida, o que já está implementado, o que está a meio e o que falta. Feito em Word, esse levantamento fica longe dos números da plataforma e acaba escrito duas vezes; e a direção, a meio do trabalho, pede um ponto de situação que ninguém tem à mão.

O **diagnóstico de preparação** responde na língua do levantamento, aceita as respostas de um ficheiro, e dá um **relatório intercalar** a qualquer momento.

## Como funciona na prática

Imagina que o Instituto Politécnico de Vila Nova se prepara para a certificação pelas medidas do Quadro Nacional de Referência para a Cibersegurança.

1. Planeia uma auditoria com a finalidade **Diagnóstico de preparação**, e a checklist traz uma pergunta por medida.
2. Para cada medida, a equipa responde na escala do levantamento — implementada, parcialmente, não implementada, ou ainda por determinar — e escreve o que viu nas cinco caixas da pergunta.
3. A equipa de informática já tinha respondido a parte das perguntas noutra auditoria, e traz essas respostas num ficheiro JSON. A plataforma mostra primeiro o que mudaria, e só grava o que se confirmar.
4. A meio do trabalho, a direção pede um ponto de situação: o **Relatório DOCX** sai logo, marcado como intercalar, com o sumário, os indicadores e o gráfico por função.

### A escala do levantamento

Num **diagnóstico**, cada pergunta tem os botões da escala do levantamento preliminar, além de **Observação** e **Não aplicável**. A escala é um rótulo sobre os veredictos de sempre, não um veredicto novo: por isso os números contam exatamente como antes.

| Sigla | Significado | Veredicto que grava |
|---|---|---|
| **I** | Implementada | conforme |
| **PI** | Parcialmente implementada | não conforme **menor** |
| **NI** | Não implementada | não conforme **maior** |
| **ND** | Não determinado nesta fase | por verificar |

Numa auditoria de **conformidade**, os botões continuam a ser os veredictos (conforme, não conforme maior ou menor, observação, não aplicável).

## Como usar (passo a passo)

**Acesso:** **Governar** > **Auditoria e Melhoria** > **Auditorias internas**, numa auditoria aberta (ver {doc}`internal-audit`).

### 1. As cinco caixas de cada pergunta

Cada pergunta tem cinco caixas de texto, as colunas de um levantamento em Word:

1. **Situação atual** — o que se constatou, sem juízo.
2. **Evidência consultada** — onde se viu (consolas, documentos, registos). Fica ao lado da prova anexada: a maior parte do que o auditor vê não está no cofre de evidências.
3. **Insuficiência** — o que falta. É este o texto que segue para a **não conformidade** quando o achado é promovido, ou para a **ação de adoção**, num diagnóstico.
4. **Necessidade identificada** (diagnóstico) ou **Oportunidade de melhoria** (conformidade) — o que se sugere. Numa auditoria de conformidade o auditor não prescreve a correção da não conformidade: essa sai da análise de causa de quem a trata.
5. **Observações** — o que não cabe nas outras, e o que já estava escrito nas auditorias anteriores.

Num diagnóstico, as quatro primeiras estão sempre à vista; numa auditoria de conformidade abrem-se a pedido, ou sozinhas quando já têm texto. A ação de adoção de um achado de diagnóstico nasce com a necessidade (ou a insuficiência) já escrita, para editar.

**Confirmação (unidades):** as unidades orgânicas a quem cabe confirmar e agir sobre a pergunta. É uma ligação ao registo de unidades, não texto: escolhe-se da lista, e só aparecem unidades ativas. Uma unidade com perguntas a confirmar não se apaga — desativa-se.

### 2. A checklist em papel

O **PDF preenchível** (botão **Inquérito PDF**) leva as cinco caixas por pergunta, aos pares, e, num diagnóstico, as opções **I / PI / NI** em vez de veredicto e gravidade; em branco é ND. As unidades da confirmação não vão ao papel. Um PDF emitido antes desta versão só tem a caixa de notas, e continua a importar-se: as caixas que não tem não apagam nada do que está no ecrã.

A opção **Incluir as respostas já dadas** faz sair o PDF pré-preenchido com o que já está na plataforma, para rever no papel o que se respondeu no ecrã. Continua importável: o que voltar sem alteração lê-se como `igual` e não escreve nada.

### 3. A checklist em JSON

Para preencher a checklist com outra ferramenta, um programa ou um colega sem conta:

- **Exportar JSON** descarrega-a inteira, desde que a auditoria esteja aberta (mesmo concluída). Cada pergunta leva o veredicto, a gravidade, num diagnóstico a `escala` (`I`, `PI`, `NI`, `ND`), os cinco textos (`situacao`, `evidencia_texto`, `insuficiencia`, `recomendacao`, `nota`), as `unidades` da confirmação pelo nome e, só para leitura, os títulos da prova ligada.
- **Importar JSON** traz as respostas de volta, só com a auditoria **em curso**. Primeiro lê e mostra, pergunta a pergunta, o que está no ecrã e o que vem no ficheiro, com o estado `nova`, `igual` ou `colide`. **As colisões chegam desmarcadas**: escrever por cima de uma resposta dada no ecrã tem de ser deliberado. **Aplicar N** grava as marcadas.

Regras da importação:

- uma chave que se retire do ficheiro não mexe no que está na plataforma; um texto a `null` apaga-o;
- num diagnóstico pode escrever só a `escala` (por exemplo `"PI"`), sem veredicto nem gravidade; se escrever os dois e não baterem, a linha vem inválida e diz porquê;
- uma unidade cujo nome não exista no registo (ou esteja desativada) fica de fora, com um aviso — nada é criado no registo de unidades;
- cada linha encontra a sua pergunta pelo `id` e, se este for de outra auditoria, pela norma, código e pergunta — o que permite responder a outra auditoria com as mesmas perguntas;
- o ficheiro não se arquiva: fica registado quem aplicou cada resposta, e quando.

### 4. O relatório, mesmo a meio

Os botões **Relatório DOCX** e **Relatório PDF** existem a partir do momento em que a auditoria é aberta. Os dois trazem o mesmo conteúdo, contado pela mesma fonte:

1. **sumário executivo**, escrito a partir dos números — taxa de conformidade, o que falta verificar, achados maiores e menores, as funções mais frágeis e as mais robustas;
2. **indicadores** por função do NIST CSF (Governar, Identificar, Proteger, Detetar, Responder, Recuperar) e por norma;
3. **gráfico de teia de aranha** da conformidade por função;
4. os achados, as observações e as conclusões;
5. em anexo, a **checklist com as perguntas e as respostas**.

A conformidade conta-se **por pergunta**: conformes ÷ (conformes + não conformes + observações). Não aplicável e por verificar ficam fora do denominador, que vai sempre escrito ao lado da percentagem. Uma pergunta cujo controlo não tem função do NIST CSF na norma conta no total, aparece como «sem função atribuída» e fica fora do gráfico; com menos de três funções avaliadas o gráfico não se desenha, e o relatório diz porquê.

Com a auditoria **em curso**, o relatório diz-se **intercalar** — na capa, num aviso com o número de perguntas por verificar, no rodapé e no nome do ficheiro. Estes números são derivados no momento e **não entram** na conformidade declarada.

## Em imagens

Fotogramas do vídeo, pela ordem do trabalho.

```{figure} /_static/img/376-levantamento-e-relatorio-intercalar/01.jpg
:alt: Governar > Auditoria e melhoria > Auditorias internas

**Governar > Auditoria e melhoria > Auditorias internas** — Em Auditorias internas, Planear auditoria.
```

```{figure} /_static/img/376-levantamento-e-relatorio-intercalar/02.jpg
:alt: A checklist do diagnóstico

**A checklist do diagnóstico** — Cada pergunta tem os quatro botões da escala, e ainda observação e não aplicável.
```

```{figure} /_static/img/376-levantamento-e-relatorio-intercalar/03.jpg
:alt: As cinco caixas de texto

**As cinco caixas de texto** — Cada pergunta tem cinco caixas, as colunas de um levantamento em Word.
```

```{figure} /_static/img/376-levantamento-e-relatorio-intercalar/04.jpg
:alt: Exportar JSON

**Exportar JSON** — Para preencher a checklist noutra ferramenta, com um programa, ou por um colega sem conta, Exportar JSON descarrega-a inteira: cada pergunta com a escala, os cinco textos e as unidades, pelo nome.
```

```{figure} /_static/img/376-levantamento-e-relatorio-intercalar/05.jpg
:alt: Importar JSON · respostas escritas para o vídeo

**Importar JSON · respostas escritas para o vídeo** — A equipa de informática preencheu o levantamento num ficheiro destes, a partir de outra auditoria com as mesmas perguntas.
```

```{figure} /_static/img/376-levantamento-e-relatorio-intercalar/06.jpg
:alt: Ler primeiro, gravar depois

**Ler primeiro, gravar depois** — Nada é gravado ainda.
```

```{figure} /_static/img/376-levantamento-e-relatorio-intercalar/07.jpg
:alt: Relatório DOCX

**Relatório DOCX** — Os botões Relatório DOCX e Relatório PDF existem desde que a auditoria é aberta.
```

```{figure} /_static/img/376-levantamento-e-relatorio-intercalar/08.jpg
:alt: O relatório gerado, aberto no LibreOffice e mostrado em imagem

**O relatório gerado, aberto no LibreOffice e mostrado em imagem** — Com a auditoria ainda em curso, o relatório diz-se intercalar: na capa, no aviso com as perguntas por verificar, no rodapé e no nome do ficheiro.
```

## Regras importantes e o porquê

- **A escala do levantamento é um rótulo sobre os veredictos de sempre.** Implementada grava conforme, parcialmente uma não conformidade menor, não implementada uma maior. Assim os números contam exatamente como antes, e nada do que já estava declarado muda.
- **A evidência consultada escreve-se numa caixa própria.** A maior parte do que se vê numa visita não fica anexada, e um auditor vai perguntar onde se viu.
- **Numa auditoria de conformidade, o auditor não prescreve a correção.** A caixa chama-se «Oportunidade de melhoria»: a correção da não conformidade sai da análise de causa de quem a trata, não do auditor.
- **A confirmação liga às unidades do registo, não a texto livre.** Só aparecem as ativas, e uma unidade com perguntas a confirmar não se apaga, desativa-se — para a decisão não perder o dono.
- **Ao importar JSON, lê-se primeiro e grava-se depois; as colisões chegam desmarcadas.** Escrever por cima de uma resposta dada no ecrã tem de ser deliberado.
- **Uma chave retirada do ficheiro não mexe no que está na plataforma; só `null` apaga.** Um ficheiro incompleto não pode apagar respostas por esquecimento.
- **Uma unidade cujo nome não exista fica de fora, com um aviso.** Um ficheiro não cria unidades no registo.
- **O ficheiro não se arquiva, mas fica registado quem aplicou cada resposta, e quando.** É esse registo que prova de onde veio cada resposta.
- **Um PDF pré-preenchido continua importável, e o que volta sem alteração não escreve nada.** Rever no papel não pode gerar mudanças fantasma.
- **A conformidade conta-se por pergunta, com o denominador escrito ao lado.** Não aplicável e por verificar ficam fora do denominador; sem ele à vista, uma percentagem alta sobre poucas perguntas parecia um bom resultado.
- **Com menos de três funções avaliadas, o gráfico não se desenha, e o relatório diz porquê.** Uma teia de aranha com dois pontos engana mais do que informa.
- **Os números intercalares não entram na conformidade declarada.** São calculados no momento, como ponto de situação, e não como resultado.

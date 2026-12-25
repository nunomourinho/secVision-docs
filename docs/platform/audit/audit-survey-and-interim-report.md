# O levantamento e o relatório intercalar

Num diagnóstico de preparação responde-se na escala do levantamento preliminar (implementada, parcialmente implementada, não implementada, não determinado), com cinco caixas de texto por pergunta e as unidades que confirmam. A checklist pode sair e voltar em JSON, e os relatórios em Word e PDF existem desde que a auditoria é aberta.

```{video} 376-levantamento-e-relatorio-intercalar
```

## Acesso

**Governar** > **Auditoria e Melhoria** > **Auditorias internas**, numa auditoria aberta (ver {doc}`internal-audit`).

<!-- figuras: capturas/auditoria-levantamento -->

## A escala do levantamento

Num **diagnóstico**, cada pergunta tem os botões da escala do levantamento preliminar, além de **Observação** e **Não aplicável**. A escala é um rótulo sobre os veredictos de sempre, não um veredicto novo: por isso os números contam exatamente como antes.

| Sigla | Significado | Veredicto que grava |
|---|---|---|
| **I** | Implementada | conforme |
| **PI** | Parcialmente implementada | não conforme **menor** |
| **NI** | Não implementada | não conforme **maior** |
| **ND** | Não determinado nesta fase | por verificar |

Numa auditoria de **conformidade**, os botões continuam a ser os veredictos (conforme, não conforme maior ou menor, observação, não aplicável).

## As cinco caixas de cada pergunta

Cada pergunta tem cinco caixas de texto, as colunas de um levantamento em Word:

1. **Situação atual** — o que se constatou, sem juízo.
2. **Evidência consultada** — onde se viu (consolas, documentos, registos). Fica ao lado da prova anexada: a maior parte do que o auditor vê não está no cofre de evidências.
3. **Insuficiência** — o que falta. É este o texto que segue para a **não conformidade** quando o achado é promovido, ou para a **ação de adoção**, num diagnóstico.
4. **Necessidade identificada** (diagnóstico) ou **Oportunidade de melhoria** (conformidade) — o que se sugere. Numa auditoria de conformidade o auditor não prescreve a correção da não conformidade: essa sai da análise de causa de quem a trata.
5. **Observações** — o que não cabe nas outras, e o que já estava escrito nas auditorias anteriores.

Num diagnóstico, as quatro primeiras estão sempre à vista; numa auditoria de conformidade abrem-se a pedido, ou sozinhas quando já têm texto. A ação de adoção de um achado de diagnóstico nasce com a necessidade (ou a insuficiência) já escrita, para editar.

**Confirmação (unidades):** as unidades orgânicas a quem cabe confirmar e agir sobre a pergunta. É uma ligação ao registo de unidades, não texto: escolhe-se da lista, e só aparecem unidades ativas. Uma unidade com perguntas a confirmar não se apaga — desativa-se.

## A checklist em papel

O **PDF preenchível** (botão **Inquérito PDF**) leva as cinco caixas por pergunta, aos pares, e, num diagnóstico, as opções **I / PI / NI** em vez de veredicto e gravidade; em branco é ND. As unidades da confirmação não vão ao papel. Um PDF emitido antes desta versão só tem a caixa de notas, e continua a importar-se: as caixas que não tem não apagam nada do que está no ecrã.

A opção **Incluir as respostas já dadas** faz sair o PDF pré-preenchido com o que já está na plataforma, para rever no papel o que se respondeu no ecrã. Continua importável: o que voltar sem alteração lê-se como `igual` e não escreve nada.

## A checklist em JSON

Para preencher a checklist com outra ferramenta, um programa ou um colega sem conta:

- **Exportar JSON** descarrega-a inteira, desde que a auditoria esteja aberta (mesmo concluída). Cada pergunta leva o veredicto, a gravidade, num diagnóstico a `escala` (`I`, `PI`, `NI`, `ND`), os cinco textos (`situacao`, `evidencia_texto`, `insuficiencia`, `recomendacao`, `nota`), as `unidades` da confirmação pelo nome e, só para leitura, os títulos da prova ligada.
- **Importar JSON** traz as respostas de volta, só com a auditoria **em curso**. Primeiro lê e mostra, pergunta a pergunta, o que está no ecrã e o que vem no ficheiro, com o estado `nova`, `igual` ou `colide`. **As colisões chegam desmarcadas**: escrever por cima de uma resposta dada no ecrã tem de ser deliberado. **Aplicar N** grava as marcadas.

Regras da importação:

- uma chave que se retire do ficheiro não mexe no que está na plataforma; um texto a `null` apaga-o;
- num diagnóstico pode escrever só a `escala` (por exemplo `"PI"`), sem veredicto nem gravidade; se escrever os dois e não baterem, a linha vem inválida e diz porquê;
- uma unidade cujo nome não exista no registo (ou esteja desativada) fica de fora, com um aviso — nada é criado no registo de unidades;
- cada linha encontra a sua pergunta pelo `id` e, se este for de outra auditoria, pela norma, código e pergunta — o que permite responder a outra auditoria com as mesmas perguntas;
- o ficheiro não se arquiva: fica registado quem aplicou cada resposta, e quando.

## O relatório, mesmo a meio

Os botões **Relatório DOCX** e **Relatório PDF** existem a partir do momento em que a auditoria é aberta. Os dois trazem o mesmo conteúdo, contado pela mesma fonte:

1. **sumário executivo**, escrito a partir dos números — taxa de conformidade, o que falta verificar, achados maiores e menores, as funções mais frágeis e as mais robustas;
2. **indicadores** por função do NIST CSF (Governar, Identificar, Proteger, Detetar, Responder, Recuperar) e por norma;
3. **gráfico de teia de aranha** da conformidade por função;
4. os achados, as observações e as conclusões;
5. em anexo, a **checklist com as perguntas e as respostas**.

A conformidade conta-se **por pergunta**: conformes ÷ (conformes + não conformes + observações). Não aplicável e por verificar ficam fora do denominador, que vai sempre escrito ao lado da percentagem. Uma pergunta cujo controlo não tem função do NIST CSF na norma conta no total, aparece como «sem função atribuída» e fica fora do gráfico; com menos de três funções avaliadas o gráfico não se desenha, e o relatório diz porquê.

Com a auditoria **em curso**, o relatório diz-se **intercalar** — na capa, num aviso com o número de perguntas por verificar, no rodapé e no nome do ficheiro. Estes números são derivados no momento e **não entram** na conformidade declarada.

## Resumo

- O diagnóstico responde na escala do levantamento; os números contam como antes.
- Cinco caixas por pergunta e as unidades que confirmam, no ecrã, no PDF (sem as unidades) e no JSON.
- O JSON lê primeiro e grava depois, com as colisões desmarcadas.
- O relatório intercalar sai a qualquer momento, em Word ou PDF, e não mexe na conformidade declarada.

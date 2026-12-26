# Notificações

```{video} 372-as-notificacoes
```

## O que é e porque interessa

Uma máquina do Instituto que tenta falar com um servidor malicioso não pode esperar que alguém abra a plataforma no dia seguinte: quanto mais cedo se sabe, menos tempo o atacante tem. E um alerta de um fornecedor sobre uma falha crítica também não deve ficar à espera.

As **notificações** levam os alertas a quem os deve ler — no telemóvel, pelo **ntfy** ou pelo **Gotify**, ou na ferramenta da equipa, por **webhook** —, com o detalhe que cada canal pode levar sem pôr nada em risco.

## Como funciona na prática

Imagina o administrador do Instituto Politécnico de Vila Nova e uma técnica de segurança.

1. O administrador cria um **canal**, o caminho por onde as mensagens saem: um tópico ntfy da equipa de segurança. Como esse tópico é público, decide que leva só o **detalhe mínimo**.
2. A técnica subscreve o evento **Máquina interna contactou um IoC**, por esse canal, **logo que chega**.
3. Alguém importa a exportação da firewall da última hora, e um posto tentou chegar a um servidor malicioso.
4. Um minuto depois, o telemóvel da técnica toca. A mensagem diz que aconteceu, quantas ligações e se a firewall deixou passar alguma — sem dizer que máquina foi. Para isso, a técnica abre a plataforma.

O outro evento, **Artigo novo num feed**, funciona da mesma forma, e serve, por exemplo, para receber às 09:00 e às 17:00 um resumo dos alertas da Microsoft e da Fortinet.

## Como usar (passo a passo)

**Acesso:**

- **Governar** > **Integrações** > **Notificações** — os canais (administrador);
- **Detetar** > **IOC & Intelligence** > **As minhas notificações** — as subscrições de cada pessoa.

### 1. Os canais (administrador)

Um canal é um sítio para onde as mensagens saem: um **tópico ntfy**, uma **aplicação Gotify** ou um **webhook** que recebe JSON. Sem canal, a página das subscrições diz que não há onde enviar.

**O que pode sair por cada canal** é uma decisão do administrador, canal a canal, sem valor por omissão:

- num canal de detalhe **completo** sai tudo o que a pessoa pôs no texto;
- num canal de detalhe **mínimo** (por exemplo, um ntfy.sh público), os campos que identificam máquinas saem como «(omitido neste canal)», mesmo que a pessoa os tenha posto no texto. A lista de canais diz o detalhe de cada um.

### 2. As minhas notificações

A escolha é **de cada pessoa**: cada uma tem as suas subscrições e o seu histórico, e não vê os dos colegas.

**Nova subscrição.** Escolha o evento e o canal, e afine com os filtros:

- **Máquina interna contactou um IoC** — só **operador** ou **admin**, porque nomeia máquinas internas, como a lista da {doc}`firewall-activity`. Para o visualizador aparece desligado, com a razão. Chega **quando se importa** uma exportação do FortiAnalyzer, não em tempo real: uma mensagem por máquina e por dia, com os IoC contactados, o número de ligações, as portas e a política. Quando a firewall **deixou passar** alguma ligação, a mensagem sobe à prioridade máxima. Filtros: as **políticas**, as **redes internas** (em CIDR, por exemplo `10.20.0.0/16`), **só ligações permitidas** e um **mínimo de ligações** por máquina e dia. Reimportar o mesmo ficheiro não repete mensagens. Até 20 máquinas numa importação chegam uma a uma; mais do que isso, numa só mensagem.
- **Artigo novo num feed** — qualquer papel. Escolha os **feeds** (nenhum = todos), os **tipos** (Alertas, Outbreak…) e, se quiser, **palavras** que tenham de aparecer no título ou no texto (sem distinguir acentos nem maiúsculas: `microsoft`, `fortinet`, `cve-2026`). Uma subscrição nova recebe só o que chegar daqui em diante.

**Quando chega.** Cada subscrição tem o seu ritmo:

- **Logo que chega** — sai no minuto seguinte; é o que o formulário propõe para a firewall. Muitos de uma vez (mais de 20 máquinas, ou mais de 5 artigos) chegam numa só mensagem.
- **Um resumo de tantas em tantas horas** — de 1, 2, 4, 6, 12 ou 24 horas.
- **Um resumo a horas certas** — até seis horas por dia, por exemplo `09:00` e `17:00`, que é o que o formulário propõe para os feeds.

Um resumo junta numa mensagem tudo o que chegou desde o anterior, com a prioridade do mais grave. Se nada chegou, não sai nada. As horas são as do servidor.

**O texto da mensagem.** O formulário traz o texto do modelo e, por cima, os **campos** que o evento tem — para a firewall: a máquina, o IP interno, se passou ou foi bloqueado, os IoC, quantos eventos, as portas, a política, o dia, das… às…; para os feeds: o feed, o título, a data, os tipos, o resumo e a ligação. Clique num campo para o pôr no texto, onde está o cursor. Por baixo, **Assim fica** mostra a mensagem com valores de exemplo, à medida que escreve. **Repor o modelo** volta ao texto de origem. Um campo que não existe é recusado, a dizer quais há; para escrever uma chaveta, `{{` ou `}}`.

**Desativar e apagar.** **Desativar** pára os envios sem perder os filtros; ao reativar, o que se juntou enquanto esteve desligada não é enviado. **Apagar** tira a subscrição; o histórico do que já foi enviado fica.

**O histórico.** Por baixo, os últimos envios: **Enviado**, **Na fila** (as mensagens saem no minuto seguinte; uma falha do canal volta a tentar sozinha, até cinco vezes ao longo de cerca de cinco horas), **Falhou** ou **Não enviado** — com a razão ao passar o rato: o canal foi desativado, a conta perdeu o papel que o evento pede, ou se está na instância de teste, que nunca envia para fora.

## Em imagens

Fotogramas do vídeo, pela ordem do trabalho.

```{figure} /_static/img/372-as-notificacoes/01.jpg
:alt: Governar > Integrações > Notificações

**Governar > Integrações > Notificações** — Em Governar, Integrações, Notificações, o administrador cria um canal: o nome, o tipo, o endereço do tópico ntfy e, se for preciso, o token.
```

```{figure} /_static/img/372-as-notificacoes/02.jpg
:alt: Detetar > IOC & Intelligence > As minhas notificações

**Detetar > IOC & Intelligence > As minhas notificações** — Em As minhas notificações, Nova subscrição: o evento, máquina interna contactou um IoC, e o canal.
```

```{figure} /_static/img/372-as-notificacoes/03.jpg
:alt: Quando chega

**Quando chega** — Quando chega: logo que chega, que é o que se propõe para a firewall, um resumo de tantas em tantas horas, ou um resumo a horas certas, por exemplo às nove e às cinco, que é o que se propõe para os feeds.
```

```{figure} /_static/img/372-as-notificacoes/04.jpg
:alt: A mensagem

**A mensagem** — O texto vem do modelo, e por cima estão os campos do evento: a máquina, o endereço interno, os IoC, as portas, a política.
```

```{figure} /_static/img/372-as-notificacoes/05.jpg
:alt: Enviados para mim

**Enviados para mim** — Importada mais uma hora de registos da firewall, com o mesmo posto a tentar outra vez, a notificação nasceu.
```

## Regras importantes e o porquê

- **O detalhe de cada canal é decisão do administrador, sem valor por omissão.** Obriga a pensar: um tópico ntfy público é lido por quem souber o nome dele, e uma mensagem com o nome de um posto comprometido dizia a um atacante exatamente onde ir.
- **Num canal de detalhe mínimo, os campos que identificam máquinas saem como «(omitido neste canal)», mesmo que estejam no texto.** O canal manda mais do que o texto, para que um engano na escrita não fure a regra.
- **O evento da firewall é só para operador ou admin.** Nomeia máquinas internas, e por trás delas pessoas, como a lista da {doc}`firewall-activity`. Para o visualizador aparece desligado, com a razão.
- **Cada pessoa vê só as suas subscrições e o seu histórico.** O que cada um recebe é escolha sua, e não é assunto dos colegas.
- **O evento da firewall chega ao importar, não em tempo real.** A plataforma lê exportações: a notificação nasce quando os registos entram.
- **Importar outra vez o mesmo ficheiro não repete mensagens.** Corrigir uma importação não pode encher o telemóvel de alertas iguais.
- **Quando a firewall deixou passar uma ligação, a mensagem sobe à prioridade máxima.** Uma ligação cortada é a lista a trabalhar; uma que passou é um posto que pode já estar a falar com o atacante.
- **Muitos de uma vez chegam numa só mensagem.** Mais de 20 máquinas, ou mais de 5 artigos, numa avalanche de notificações, faziam o telemóvel inútil.
- **Um resumo sem nada não sai.** Uma mensagem a dizer «nada a reportar» ensina a ignorar as mensagens.
- **Uma subscrição nova recebe só o que chegar daqui em diante; reativar não envia o que se juntou.** Ninguém quer receber de uma vez os artigos de um mês.
- **Uma falha do canal volta a tentar sozinha, até cinco vezes, ao longo de cerca de cinco horas.** Um serviço em baixo uns minutos não pode fazer perder um alerta.
- **A instância de teste nunca envia para fora.** O histórico mostra «Não enviado», com a razão.
- **Criar, alterar e apagar subscrições fica na trilha de auditoria**; apagar uma subscrição não apaga o histórico do que já foi enviado.

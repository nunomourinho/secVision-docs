# Atividade na firewall

Publicar a lista de IOC não diz se ela trabalha. O separador **Atividade na firewall** lê o que a firewall registou ao aplicá-la — os logs do FortiAnalyzer das políticas que usam os feeds — e diz quantas ligações foram cortadas, por que IOC, e **que máquinas internas tentaram chegar a um**.

```{video} 365-atividade-na-firewall
```

## Acesso

**Detetar** > **IOC & Intelligence** > **Indicadores de Compromisso**, separador **Atividade na firewall** (operador para importar e para ver os endereços internos).


## O que entra

Uma exportação de logs do **FortiAnalyzer**: **Log View** > **Traffic**, filtrada pelas políticas que usam os feeds deste módulo (por exemplo `policyname=IOCS_BLOCK_*`), descarregada em texto ou em CSV, comprimida (`.gz`) ou não, de qualquer tamanho. O navegador comprime o que não vier comprimido e envia-o em partes pequenas (menos de 1 MB), com a percentagem enviada no ecrã, e o servidor lê-o por fases, com as linhas já lidas a contar.

> **O FortiAnalyzer corta cada exportação nas 100 000 linhas**, e o nome do ficheiro continua a dizer o período pedido. Uma exportação de «03/12 a 10/12» pode trazer meia hora. A pré-visualização mostra as duas janelas lado a lado — a pedida e a real, do primeiro ao último evento — e avisa quando o ficheiro bate no tecto. Para ter o período todo, exporte em fatias mais curtas; podem sobrepor-se, porque cada evento traz o identificador que a firewall lhe deu e conta uma só vez.

## Importar

Escolhe-se o ficheiro e a plataforma mostra, sem gravar nada, o que leu. Marca-se:

- **que políticas contam** — as já declaradas vêm marcadas; uma política que aparece pela primeira vez vem desmarcada, porque o nome de uma política é escolha de quem administra a firewall e não se adivinha;
- **que interfaces dão para a Internet** — decidem o sentido quando o endereço não está na lista: origem externa é **entrada** (alguém de fora procurou-nos a partir de um IOC), destino externo é **saída** (uma máquina nossa tentou chegar a um IOC). Quando o endereço está na lista, é ele que decide.

A frase por baixo das escolhas diz quantos eventos ficam de entrada, de saída e sem sentido, e muda à medida que se marca. **Importar** relê o ficheiro e grava; as escolhas ficam guardadas para a importação seguinte.

> **Enganou-se nas escolhas? Importe outra vez.** Depois de importar, o botão passa a **Importar outra vez (substitui)**: os resultados dessa importação são apagados e gravados de novo com as escolhas de agora — não se somam. O mesmo vale para o mesmo ficheiro escolhido outra vez noutro dia. **Fechar** apaga o ficheiro do servidor; um que fique esquecido é apagado ao fim de 24 horas.

## O painel

Com o filtro de período, sentido e política:

| O quê | Para que serve |
|---|---|
| **Cobertura** | o tempo de logs efetivamente importado. Todos os números valem para essa cobertura, não para o período inteiro — e por baixo de cada dia do gráfico diz-se quanto dele está coberto |
| **Ligações bloqueadas**, de entrada e de saída | o trabalho da lista, e quantos endereços internos foram visados |
| **IOC com mais atividade** | com o estado de cada um na lista de hoje: ativo, expirado (a firewall continuava a bloqueá-lo) ou fora da lista, e o aviso quando um IOC marcado para monitorizar foi bloqueado. Por baixo de cada IP vem **porque está na lista**: a descrição que tem na Gestão e a origem (Manual, DNS, Emergência, Vigia Web, ASN) |
| **Máquinas internas que tentaram chegar a um IOC** | o sinal mais importante do ecrã: um posto que contacta infraestrutura maliciosa pode estar comprometido. Com o nome que o inventário lhe dá, quando o encontra |
| **Reputação de um IOC** | o ícone ao lado de cada IP de IOC abre um menu com a AlienVault OTX, o VirusTotal, o DomainTools Whois, a AbuseIPDB, o Shodan, o GreyNoise, o Cisco Talos, o IBM X-Force, o Spamhaus, o URLhaus, o Censys e o IPinfo, cada um num separador novo, e um botão que abre os três primeiros de uma vez. São só ligações: a plataforma não consulta nada, e o endereço segue do seu navegador para o serviço que abrir. Os endereços internos não têm ícone, para que um posto nunca saia para fora por engano |
| **Importações** | cada ficheiro, a janela pedida e a real, os eventos novos e os repetidos |

## Em imagens

Fotogramas do vídeo, pela ordem do trabalho.

```{figure} /_static/img/365-atividade-na-firewall/01.jpg
:alt: Detetar > IOC & Intelligence > Indicadores de Compromisso > Atividade na firewall

**Detetar > IOC & Intelligence > Indicadores de Compromisso > Atividade na firewall** — No separador Atividade na firewall, importa-se uma exportação do FortiAnalyzer: em Log View, Traffic, filtrada pelas políticas que usam os feeds da plataforma, em texto ou em CSV, comprimida ou não, de qualquer tamanho.
```

```{figure} /_static/img/365-atividade-na-firewall/02.jpg
:alt: A exportação · encenada, contra a lista de IOC de teste

**A exportação · encenada, contra a lista de IOC de teste** — O navegador comprime o ficheiro e envia-o em partes pequenas.
```

```{figure} /_static/img/365-atividade-na-firewall/03.jpg
:alt: As políticas e as interfaces

**As políticas e as interfaces** — Marcam-se as políticas que aplicam a lista.
```

```{figure} /_static/img/365-atividade-na-firewall/04.jpg
:alt: Importar

**Importar** — Importar relê o ficheiro e grava.
```

```{figure} /_static/img/365-atividade-na-firewall/05.jpg
:alt: O painel

**O painel** — O painel começa pela cobertura: o tempo de registos efetivamente importado.
```

```{figure} /_static/img/365-atividade-na-firewall/06.jpg
:alt: IOC com mais atividade

**IOC com mais atividade** — IOC com mais atividade mostra cada endereço com o estado na lista de hoje: ativo, expirado, ou fora da lista.
```

```{figure} /_static/img/365-atividade-na-firewall/07.jpg
:alt: Máquinas internas que tentaram chegar a um IOC

**Máquinas internas que tentaram chegar a um IOC** — E o sinal mais importante do ecrã: as máquinas internas que tentaram chegar a um IOC, com o nome que o inventário lhes dá.
```

```{figure} /_static/img/365-atividade-na-firewall/08.jpg
:alt: A reputação de um IOC

**A reputação de um IOC** — O ícone ao lado de cada IOC abre doze serviços de reputação, como a AlienVault OTX, o VirusTotal e a AbuseIPDB, cada um num separador novo.
```

## Resumo

- Lê os logs do FortiAnalyzer contra a lista de IOC de hoje, e diz se a lista trabalha.
- Aponta as máquinas internas que tentaram chegar a um IOC — o sinal de um posto possivelmente comprometido. Com uma subscrição, chega também ao telemóvel: ver {doc}`notifications`.
- **Os endereços internos são para operador.** Identificam um posto de trabalho; estão cifrados na base, e o visualizador vê quantas máquinas são, não quais.
- Os eventos podem ser apagados ao fim de seis meses pela regra «Eventos da firewall contra a lista de IOC» dos prazos de conservação, desligada por omissão.
- Nesta versão lê o formato do FortiAnalyzer; outras firewalls não.

# Atividade na firewall

```{video} 365-atividade-na-firewall
```

## O que é e porque interessa

A plataforma publica uma lista de endereços maliciosos — os indicadores de compromisso (IOC) — e a firewall usa-a para cortar ligações. Mas publicar a lista não diz se ela está a trabalhar, nem se alguma máquina de dentro já está a falar com quem não devia.

O separador **Atividade na firewall** lê os registos que a firewall guardou ao aplicar a lista e responde às duas perguntas: **o que a lista cortou**, e **que máquinas internas tentaram chegar a um IOC** — o sinal de um posto que pode estar comprometido.

## Como funciona na prática

Imagina que um posto da secretaria do Instituto Politécnico de Vila Nova abre um anexo infetado.

1. O programa malicioso tenta logo contactar o servidor de quem o controla (o chamado servidor de *comando e controlo*). Esse endereço está na lista de IOC.
2. A firewall corta a ligação e regista o corte no **FortiAnalyzer**, o arquivo de registos da firewall.
3. A equipa exporta do FortiAnalyzer os registos da última hora e importa-os aqui.
4. O painel mostra o posto da secretaria em **Máquinas internas que tentaram chegar a um IOC**. É por ele que a equipa começa: isolá-lo, examiná-lo, limpá-lo.

A diferença entre os dois sentidos é o que dá valor ao ecrã. Uma ligação **de fora para dentro** cortada é a lista a fazer o seu trabalho: alguém lá fora procurou o Instituto a partir de um endereço malicioso. Uma ligação **de dentro para fora** é um aviso: uma máquina da casa tentou falar com infraestrutura maliciosa, e isso raramente acontece por acaso.

Os registos usados no vídeo foram encenados para a formação, com endereços reservados para documentação.

## Como usar (passo a passo)

**Acesso:** **Detetar** > **IOC & Intelligence** > **Indicadores de Compromisso**, separador **Atividade na firewall**. Importar e ver os endereços internos exige o papel de operador.

### 1. O que entra

Uma exportação de logs do **FortiAnalyzer**: **Log View** > **Traffic**, filtrada pelas políticas que usam os feeds deste módulo (por exemplo `policyname=IOCS_BLOCK_*`), descarregada em texto ou em CSV, comprimida (`.gz`) ou não, de qualquer tamanho. O navegador comprime o que não vier comprimido e envia-o em partes pequenas (menos de 1 MB), com a percentagem enviada no ecrã, e o servidor lê-o por fases, com as linhas já lidas a contar.

> **O FortiAnalyzer corta cada exportação nas 100 000 linhas**, e o nome do ficheiro continua a dizer o período pedido. Uma exportação de «03/12 a 10/12» pode trazer meia hora. A pré-visualização mostra as duas janelas lado a lado — a pedida e a real, do primeiro ao último evento — e avisa quando o ficheiro bate no tecto. Para ter o período todo, exporte em fatias mais curtas; podem sobrepor-se, porque cada evento traz o identificador que a firewall lhe deu e conta uma só vez.

### 2. Importar

Escolhe-se o ficheiro e a plataforma mostra, sem gravar nada, o que leu. Marca-se:

- **que políticas contam** — as já declaradas vêm marcadas; uma política que aparece pela primeira vez vem desmarcada, porque o nome de uma política é escolha de quem administra a firewall e não se adivinha;
- **que interfaces dão para a Internet** — decidem o sentido quando o endereço não está na lista: origem externa é **entrada** (alguém de fora procurou-nos a partir de um IOC), destino externo é **saída** (uma máquina nossa tentou chegar a um IOC). Quando o endereço está na lista, é ele que decide.

A frase por baixo das escolhas diz quantos eventos ficam de entrada, de saída e sem sentido, e muda à medida que se marca. **Importar** relê o ficheiro e grava; as escolhas ficam guardadas para a importação seguinte.

> **Enganou-se nas escolhas? Importe outra vez.** Depois de importar, o botão passa a **Importar outra vez (substitui)**: os resultados dessa importação são apagados e gravados de novo com as escolhas de agora — não se somam. O mesmo vale para o mesmo ficheiro escolhido outra vez noutro dia. **Fechar** apaga o ficheiro do servidor; um que fique esquecido é apagado ao fim de 24 horas.

### 3. O painel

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

## Regras importantes e o porquê

- **Uma política que aparece pela primeira vez chega desmarcada.** O nome das políticas é escolha de quem administra a firewall. Se a plataforma adivinhasse, podia contar tráfego que nada tem a ver com a lista, e os números deixavam de querer dizer alguma coisa.
- **Os números valem para a cobertura importada, não para o período pedido.** O FortiAnalyzer corta cada exportação nas 100 000 linhas. Se os números se apresentassem como do período inteiro, uma hora em falta parecia uma hora calma. Por isso a cobertura vem primeiro, e cada dia do gráfico diz quanto dele está coberto.
- **Fatias sobrepostas contam cada evento uma vez.** Cada evento traz o identificador que a firewall lhe deu; exportar em fatias mais curtas, para cobrir o período todo, não duplica nada.
- **Importar outra vez substitui, não soma.** Quem se enganou nas políticas ou nas interfaces corrige e importa de novo, sem contar os mesmos eventos duas vezes.
- **Fechar apaga o ficheiro do servidor; um esquecido é apagado ao fim de 24 horas.** Os registos trazem endereços internos, e não devem ficar esquecidos no disco.
- **Os endereços internos são só para operador.** Identificam postos de trabalho, e por trás deles pessoas. Estão cifrados na base; o visualizador vê quantas máquinas são, não quais.
- **A reputação abre-se por ligação, e os endereços internos não têm ícone.** A plataforma não consulta nada por si: o endereço segue do seu navegador para o serviço que abrir. Sem ícone nos internos, um posto do Instituto nunca vai parar a um serviço externo por engano.
- **A plataforma não liga à firewall.** Lê as exportações que lhe dão, por isso não precisa de credenciais da firewall nem lhe pode mudar nada. Nesta versão lê só o formato do FortiAnalyzer.
- **Apontar uma máquina não a limpa.** A resposta ao incidente continua a ser da equipa. Uma subscrição pode avisar o telemóvel sempre que uma importação encontre uma máquina destas: ver {doc}`notifications`.
- **Os eventos podem ser apagados ao fim de seis meses**, pela regra «Eventos da firewall contra a lista de IOC» dos prazos de conservação, desligada por omissão: guardar registos com endereços internos para sempre não se justifica, mas a decisão é da organização.

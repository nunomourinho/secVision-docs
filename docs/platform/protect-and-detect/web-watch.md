# Vigia Web

```{video} 366-a-vigia-web
```

Esta página trata do circuito principal. As outras três páginas da Vigia Web tratam do que conta como prova em cada servidor ({doc}`web-watch-evidence`), de como rever e desfazer ({doc}`web-watch-review`) e da recolha, incluindo os servidores atrás de um proxy reverso ({doc}`web-watch-collection`). O guia completo vai com o produto, em `documentacao/vigia-web-passo-a-passo.md`.

## O que é e porque interessa

Todos os dias, programas automáticos batem à porta dos servidores web à procura de uma falha: `GET /.env` (um ficheiro que costuma guardar senhas), `GET /.git/config`, `GET /boaform/admin/formLogin` (routers), `GET /ISAPI/…` (câmaras). O servidor recusa, e o Wazuh levanta um alerta — mas um alerta, sozinho, não trava ninguém: o mesmo endereço volta amanhã, a outro servidor.

A **Vigia Web** transforma esses alertas em bloqueios. Junta-os por endereço IP, reconhece os ataques com **padrões de deteção** e, depois de uma pessoa confirmar, põe os endereços na lista de IoC que a firewall bloqueia — em toda a rede.

## Como funciona na prática

Imagina um endereço, algures na Internet, que pede `/.env` aos dois servidores públicos do Instituto Politécnico de Vila Nova.

1. Os servidores recusam (nenhum serve esse ficheiro) e o Wazuh levanta um alerta por cada pedido.
2. A Vigia Web recolhe os alertas e junta-os por endereço: em **Por endereço IP** vê-se o país, o programa que o endereço declarou, os pedidos e os servidores onde bateu.
3. A técnica cria um **padrão de deteção** — «o caminho começa por `/.env`» — que reconhece este tipo de pedido, venha de quem vier.
4. O padrão propõe o endereço; a técnica confirma em **Por confirmar**.
5. Cerca de 30 segundos depois, o endereço está no ficheiro que a firewall vai buscar, e é cortado em todos os servidores do Instituto — não só naqueles onde foi visto.

### Os conceitos

| Termo | Significado |
|---|---|
| **Alerta** | o que o Wazuh levanta quando um servidor web responde com erro: a regra 31101 «Web server 400 error code» e as restantes do grupo `accesslog` |
| **Evento** | um alerta guardado na plataforma: IP de origem, servidor, método, caminho, código de resposta e hora. O mesmo alerta, lido duas vezes, é um só evento |
| **Padrão de deteção** | a descrição de um pedido de ataque — por exemplo «o caminho começa por `/.env`» — e o que fazer com os IPs que o fazem |
| **Proposta** | um IP que um padrão apanhou e que espera decisão |
| **IoC** | a entrada na lista de indicadores, publicada nos feeds que a firewall lê |

**O bloqueio vale para toda a rede.** Um IP na lista é cortado pela firewall em todos os servidores, não apenas naquele onde o alerta nasceu. É por isso que a plataforma é exigente quanto ao que conta como prova.

### As palavras primeiro, o código ao lado

O ecrã diz o que o servidor respondeu em palavras, com o código HTTP em letra pequena ao lado:

| No ecrã | Código | Quer dizer |
|---|---|---|
| **entregue** | 2xx | o servidor entregou o que foi pedido: num pedido suspeito, ou a página é legítima ou o ataque resultou |
| **redirecionado** | 3xx | o servidor mandou o visitante para outro endereço |
| **recusado** | 4xx | o caminho não existe, ou o acesso foi recusado: o resultado normal de quem procura falhas |
| **falha do servidor** | 5xx | o servidor falhou ao tratar o pedido |
| **recusado num servidor, entregue noutro** | — | o caso grave: o que o atacante não encontrou num lado, encontrou no outro |
| **pedido invulgarmente longo** | — | a linha registada passa o tamanho indicado (parâmetros ou cabeçalhos de milhares de caracteres) |

Os países levam a bandeira, servida pela própria plataforma, com o nome ao lado. O país vem de uma **base local** (DB-IP «IP to Country Lite», CC BY 4.0, descarregada pelo `update.sh` uma vez por mês) ou do Wazuh, quando o alerta o traz: nenhum IP é enviado para fora para o saber.

### Os sub-separadores

A Vigia Web tem oito sub-separadores e abre no primeiro, **Histórico**. Cada um começa com **Para que serve isto?**: o que se vê, quando usar e o que se pode decidir lá. Vem aberto na primeira visita.

| Sub-separador | Para quê | Página |
|---|---|---|
| **Histórico** | o que entrou, saiu ou mudou na lista e nos padrões, por data | {doc}`web-watch-review` |
| **Por endereço IP** | cada IP, o que fez e a sua situação; criar padrões | esta |
| **Por país** | os IPs por país; retirar em massa e desativar falsos positivos | {doc}`web-watch-review` |
| **Padrões de deteção** | sugestões do sistema, os padrões, ações em massa | {doc}`web-watch-evidence` |
| **Pedidos entregues** | os caminhos com resposta 2xx que um padrão contém | {doc}`web-watch-review` |
| **Por confirmar** | decidir as propostas de um padrão | esta |
| **Servidores** | o perfil de cada servidor e os proxies reversos | {doc}`web-watch-evidence`, {doc}`web-watch-collection` |
| **Recolha de alertas** | de onde vêm os alertas, as regras lidas, a configuração | {doc}`web-watch-collection` |

## Como usar (passo a passo)

**Acesso:** **Detetar** > **IOC & Intelligence** > **Indicadores de Compromisso**, separador **Vigia Web** (operador). A Vigia Web abre também diretamente num sub-separador pelo endereço, por exemplo `/ioc?tab=ataques&sub=ip`.

### 1. A recolha

Os alertas web do Wazuh entram em **Recolha de alertas**:

- **do Indexer**, a cada 15 minutos (o intervalo é do administrador) ou com **Recolher agora**; cada leitura começa onde a anterior acabou;
- **de um ficheiro**: o «On demand report» do Wazuh (**Discover** > **Reporting**), em xlsx ou CSV, com as colunas `agent.name`, `data.srcip` e `full_log`. A pré-visualização diz quantas linhas, IPs e servidores traz, antes de gravar.

Um alerta que veio do Indexer e voltou num ficheiro, ou dois ficheiros que se sobrepõem, contam uma só vez. **O Wazuh só alerta erros**: o que o servidor serviu com sucesso não chega como alerta.

### 2. Por endereço IP

Cada IP aparece com o país, o user agent (o programa que declarou), os alertas e os servidores. Num ecrã largo é uma linha de tabela; quando a coluna da página tem menos de 1024 px (num telemóvel, ou num portátil com a barra lateral aberta), passa a um cartão, com a mesma informação.

- **O que este IP fez** tem duas partes. Em cima, **Por classificar**: os pedidos que nenhum padrão reconhece ainda, com o que o servidor respondeu e os botões **+ padrão de deteção** e **avaliar com IA**. Em baixo, **Já reconhecido por N padrão(ões)**: os três padrões que apanham mais alertas desse IP e **+ mais N**.
- **Situação** diz se o IP já está na lista de bloqueio (e até quando), na lista de confiança, se é um endereço reservado, e se algum pedido foi entregue.
- **Ver os N pedidos diferentes** (ou **Abrir e classificar**) abre todos os pedidos do IP numa janela, com pesquisa no caminho e na linha de log inteira (**A linha de log contém**), e permite criar padrões para vários pedidos de uma vez, com pré-visualização obrigatória e uma segunda confirmação.

Os filtros: **Servidor** (uma lista com procura), **O que o servidor respondeu** (2xx, 3xx, 4xx, 5xx), **Só honeypots**, **Classificação** (*já reconhecidos por um padrão* ou *com pedidos por classificar* — o que falta decidir) e **Tamanho do pedido**. Os indicadores do topo não mudam com os filtros: são o total do período.

**Avaliar com IA.** Em cada pedido, o prompt leva os alertas do Wazuh desse pedido — user agent, linha de log, IP mascarado, e se chegou a um honeypot —; a resposta colada dá a probabilidade de ser malicioso, e a avaliação fica ao lado do pedido como pastilha (**IA 85%**). Como em todos os pedidos à IA da plataforma, o texto sai anonimizado.

### 3. O padrão de deteção

**+ padrão de deteção**, ao lado de um pedido, abre o formulário numa janela, já preenchido com o pedido (o caminho exato, o método e a tecnologia provável), sem sair do IP.

- **Nome** e **Tipo**: um pedido (método e caminho), um user agent, uma regra do Wazuh, ou o varrimento num honeypot.
- **Onde conta como prova**: universal, uma tecnologia, só num servidor, só num honeypot, ou em qualquer honeypot. Um pedido visto num só servidor abre com «só no servidor X»; ver {doc}`web-watch-evidence`.
- **Método** (vazio = qualquer) e **O caminho…** *é exatamente*, *começa por*, *contém* ou *acaba em* uma **Expressão**. Não há expressões regulares: o caminho é escrito pelo atacante.
- **Códigos de resposta** e **Tamanho da linha de log**, opcionais.
- **Ação na lista** (bloquear ou monitorizar), **Dias na lista** (60 por omissão), **Mínimo de pedidos por IP** e **Modo**.

**Pré-visualizar** mostra, sem gravar, que IPs e que caminhos o padrão apanharia, em que servidores, quantos estão na whitelist e que servidores ficaram de fora e porquê. Um padrão largo (que apanhe `GET /`, um navegador comum fora de um honeypot, uma regra genérica do Wazuh) não é recusado: mostra os avisos, e grava-se se quem o grava os aceitar; fica registado quem aceitou e quando.

> **Por omissão, nenhum IP entra na lista sem ser confirmado.** Um padrão nasce em *proposta*. Só o **administrador** o pode pôr em *automático* — os IPs passam então a entrar a cada recolha. Mesmo aí há um tecto: se um padrão apanhar numa só leitura mais IPs do que o configurado (500 por omissão), não escreve nenhum e avisa.

### 4. Por confirmar

Escolhe-se um padrão e vêem-se os IPs que ele propõe. Marcam-se (**Marcar todas**) e usa-se **Bloquear** (ou **Monitorizar**, conforme o padrão) ou **Rejeitar**, com o motivo. A confirmação volta a calcular as propostas no servidor: um IP que entretanto entrou na whitelist não é escrito. Acima de 500 IPs, a confirmação corre por lotes, com o progresso no ecrã.

As regras da lista são as de sempre: **a whitelist nunca entra**, nem um endereço privado ou reservado; **o prazo nunca encurta**; e um IP já aceite só volta a ser proposto se voltar a atacar depois da decisão e o prazo que tem já não chegar. Um IP rejeitado não volta a ser proposto por esse padrão.

### 5. O que sai

Os IPs entram na lista de IoC — e por isso no feed `enderecos_ip_a_bloquear.txt` que a firewall lê, cerca de 30 segundos depois —, cada um com uma descrição como *Padrão «Ficheiros .env» (GET /.env…) detetado em eventos-ipvn (honeypot) — 3 pedidos, 25/12/2026*. Em **Gestão**, o filtro **Origem: Vigia Web** mostra-os, e cada um leva a marca *Vigia Web* na linha.

## Em imagens

Fotogramas do vídeo, pela ordem do trabalho.

```{figure} /_static/img/366-a-vigia-web/01.jpg
:alt: Painel do Wazuh > Threat Hunting · pedidos encenados, endereços de documentação

**Painel do Wazuh > Threat Hunting · pedidos encenados, endereços de documentação** — No painel do Wazuh, os alertas dos servidores web do Instituto.
```

```{figure} /_static/img/366-a-vigia-web/02.jpg
:alt: Detetar > IOC & Intelligence > Indicadores de Compromisso > Vigia Web

**Detetar > IOC & Intelligence > Indicadores de Compromisso > Vigia Web** — No SecVision, em Indicadores de Compromisso, o separador Vigia Web abre com a explicação em cinco passos.
```

```{figure} /_static/img/366-a-vigia-web/03.jpg
:alt: Recolha de alertas

**Recolha de alertas** — A plataforma lê os alertas do Indexer do Wazuh sozinha, a cada quinze minutos, e cada leitura começa onde a anterior acabou.
```

```{figure} /_static/img/366-a-vigia-web/04.jpg
:alt: Por endereço IP

**Por endereço IP** — Em Por endereço IP, cada endereço que fez pedidos suspeitos, com o país, o programa que declarou, os alertas e os servidores.
```

```{figure} /_static/img/366-a-vigia-web/05.jpg
:alt: + padrão de deteção

**+ padrão de deteção** — Ao lado do pedido do ficheiro .env, mais padrão de deteção abre o formulário já preenchido.
```

```{figure} /_static/img/366-a-vigia-web/06.jpg
:alt: Pré-visualizar

**Pré-visualizar** — Pré-visualizar mostra, sem gravar nada, quantos endereços e que pedidos o padrão apanharia, e em que servidores.
```

```{figure} /_static/img/366-a-vigia-web/07.jpg
:alt: Por confirmar

**Por confirmar** — Em Por confirmar, escolhe-se o padrão, e aparecem os endereços que ele propõe.
```

```{figure} /_static/img/366-a-vigia-web/08.jpg
:alt: Gestão · Origem Vigia Web

**Gestão · Origem Vigia Web** — Em Gestão, o filtro Origem Vigia Web mostra os endereços que os padrões puseram na lista.
```

```{figure} /_static/img/366-a-vigia-web/09.jpg
:alt: Feeds

**Feeds** — Cerca de trinta segundos depois, os feeds regeneram-se, e o endereço está no ficheiro dos endereços a bloquear, que a firewall vai buscar.
```

## Regras importantes e o porquê

- **Os padrões propõem; uma pessoa confirma.** Um padrão nasce em *proposta*, e nenhum IP entra na lista sem confirmação. Como o bloqueio vale para a rede toda, um padrão mal escrito podia cortar utilizadores legítimos, e ninguém dava por isso até chegarem as queixas.
- **Só o administrador põe um padrão em automático — e mesmo aí há um tecto.** Automático é confiar no padrão por completo, uma decisão de quem responde pela rede. Se um padrão apanhar numa só leitura mais IPs do que o configurado (500 por omissão), não escreve nenhum e avisa: é sinal de que apanha demais.
- **Um padrão largo não é recusado, mas fica registado quem o aceitou.** Há casos legítimos para padrões largos; a plataforma avisa, e a responsabilidade fica escrita.
- **A whitelist ganha sempre, e um endereço privado ou reservado nunca entra.** Parceiros e a própria rede interna nunca podem ser cortados por engano. A confirmação volta a calcular as propostas no servidor, por isso um IP que entrou na whitelist entretanto não é escrito.
- **Cada IP fica na lista um prazo (60 dias por omissão), e o prazo nunca encurta.** Os endereços na Internet mudam de dono: um bloqueio para sempre acabaria por cortar inocentes. Se dois padrões apanharem o mesmo IP, fica o prazo maior, para que um padrão novo não liberte antes do tempo quem outro decidiu bloquear.
- **Um IP rejeitado não volta a ser proposto por esse padrão.** A mesma decisão não se toma duas vezes, e o motivo fica escrito.
- **Não há expressões regulares no caminho.** O caminho é escrito pelo atacante; uma expressão regular mal pensada podia ser usada contra o próprio ecrã, ou apanhar muito mais do que se queria.
- **O país vem de uma base instalada no servidor.** Nenhum IP é enviado para fora só para se saber de onde é.
- **O IP e o pedido do atacante ficam em claro; a lista por IP é para operador.** São infraestrutura do atacante, como a própria lista de IoC; o visualizador vê as contagens, não a lista.
- **O Wazuh só alerta erros.** Um ataque que resultou (resposta 2xx) não chega como alerta; só se vê pelos arquivos do Wazuh, em **Pedidos entregues** ({doc}`web-watch-review`).
- **Os alertas podem ser apagados ao fim de seis meses**, pela regra «Alertas web do Wazuh (padrões de ataque)» dos prazos de conservação, desligada por omissão. As decisões e os IoC ficam, porque são eles que explicam a lista.

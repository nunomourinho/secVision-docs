# Vigia Web: a recolha

```{video} 369-a-vigia-web-a-recolha
```

Ver primeiro {doc}`web-watch`.

## O que é e porque interessa

A Vigia Web só vê o que o Wazuh lhe dá. Quando um servidor não aparece, ou aparece com os endereços errados, os ataques a esse servidor passam sem ninguém os ver — e nada no ecrã principal o diz.

A **Recolha de alertas** mostra o que chega, o que fica de fora e porquê, e corrige o caso mais traiçoeiro: os servidores atrás de um **proxy reverso**, cujos pedidos parecem todos vir do proxy.

## Como funciona na prática

Imagina a intranet do Instituto Politécnico de Vila Nova, que só recebe pedidos através de um proxy reverso — um servidor intermediário, na zona desmilitarizada, que recebe os pedidos da Internet e os passa à intranet.

1. No registo de acessos da intranet, **todos** os pedidos parecem vir do proxy.
2. Um atacante pede `/.env` à intranet. A Vigia Web atribui o pedido ao proxy — que nunca se pode bloquear, porque é por ele que passa toda a gente — e o atacante verdadeiro nunca é proposto.
3. Declara-se o proxy em **Servidores** > **Proxies reversos**. A partir daí, quando a linha vem do proxy, lê-se o campo `X-Forwarded-For`, onde o proxy escreve quem falou com ele.
4. **Reatribuir** passa os pedidos já recolhidos para o endereço real, e o atacante aparece em **Por endereço IP**.

### O caminho de um alerta

1. O **agente** do servidor lê o registo de acessos (`access.log` do nginx ou do Apache, ou os logs do IIS) — se tiver o bloco `<localfile>` que lhe diz onde está.
2. O **gestor** aplica as regras: a 31101 «Web server 400 error code» e as irmãs do grupo `accesslog`.
3. A **Vigia Web** lê do Indexer os alertas das regras escolhidas, a cada 15 minutos ou com **Recolher agora**; cada leitura começa onde a anterior acabou.

Um alerta sem endereço de origem, ou sem pedido HTTP legível (como o IIS em formato W3C, que não traz o pedido na forma que a Vigia Web lê), fica de fora — e é contado.

## Como usar (passo a passo)

**Acesso:** **Detetar** > **IOC & Intelligence** > **Indicadores de Compromisso**, separador **Vigia Web**, sub-separadores **Recolha de alertas** e **Servidores** (operador; a configuração e a escolha das regras são do administrador). Ver primeiro {doc}`web-watch`.

### 1. Regras do Wazuh lidas

**Perguntar ao Indexer** mostra, regra a regra (no último dia, 7 ou 30 dias), quantos alertas com IP de origem estão no Indexer, quantos a plataforma guardou, quantos IPs e em que servidores. Se uma regra está no Indexer com muitos alertas e guardados poucos, o problema é a recolha; se não aparece de todo, os alertas não estão no Indexer que esta plataforma lê. As regras legíveis que ainda não se leem aparecem como sugestão, e o administrador escolhe os **grupos lidos** e as **regras lidas uma a uma**.

> O Wazuh só alerta o que uma regra apanha. A 31101 e as irmãs são de erros (4xx), por isso um 2xx só chega como alerta se for lida uma regra que dispare em respostas de sucesso, como a 31106 «A web attack returned code 200». Os restantes 2xx vêm dos arquivos, em **Pedidos entregues** ({doc}`web-watch-review`).

### 2. Recolhas anteriores e o que ficou de fora

Cada leitura, com os alertas lidos e os novos. A coluna **Ignorados** diz quantos alertas ficaram de fora; **porquê?** abre o motivo (sem IP de origem, ou sem pedido HTTP legível), em que servidores, por que regras, e um exemplo com os campos que faltaram.

### 3. Agentes do Wazuh que não aparecem aqui

Responde a «este servidor tem agente e não aparece na Vigia Web». **Perguntar ao Wazuh** cruza cada agente que o gestor conhece com os alertas dele no Indexer (no último dia, 7 ou 30 dias) e com o que a Vigia Web guardou, e diz a razão mais provável:

| Razão | O que fazer |
|---|---|
| **Alertas web por guardar** | tem alertas nas regras lidas e nada guardado: a recolha ignorou-os ou ainda não leu esse período |
| **Alertas com IP noutras regras** | acrescente-as em **Regras do Wazuh lidas**, se forem de acessos web |
| **Sem alertas com IP de origem** | o Wazuh não está a analisar os logs de acesso desse servidor: falta o `<localfile>` do `access.log` ou dos logs do IIS no agente |
| **Nenhum alerta** | nenhum, de regra nenhuma |

Só lê. Sem a API do gestor, a lista é a dos agentes que o Indexer viu, e o ecrã diz que é essa.

### 4. Servidores atrás de um proxy reverso

Um servidor interno que só recebe pedidos através de um proxy (um nginx na DMZ, um balanceador) regista o IP do **proxy** como origem de todos eles. Sem mais nada, a Vigia Web atribuía ao proxy o `/.env` do atacante: o IP do proxy aparecia nos alertas, e o atacante verdadeiro nunca era proposto.

Em **Servidores** > **Proxies reversos**, **Declarar um proxy reverso**:

- **Nome** — por exemplo, «nginx da DMZ».
- **Endereços com que os servidores internos o veem** — o IP (ou a gama CIDR) que aparece no início das linhas de log dos servidores internos. Só quando a linha vem de um destes endereços se lê o `X-Forwarded-For`, da direita para a esquerda; à esquerda do último proxy, qualquer um escreve o que quiser, e não se acredita.
- **Agente Wazuh do próprio proxy** (opcional) — se o proxy também manda o seu access log ao Wazuh, cada pedido aparece duas vezes. Declarado o agente, a cópia do proxy (o mesmo IP, método e caminho, a menos de 2 segundos) conta **uma vez**, e fica a do servidor interno, porque é lá que o perfil honeypot/normal se aplica. O que o proxy bloqueou e nunca chegou ao servidor interno continua a contar, com o proxy como servidor.

Depois de declarar:

- o IP do proxy **nunca é proposto** para a lista de bloqueio (nas propostas aparece como **proxy reverso**) e deixa de abrir alertas por estar na lista de confiança;
- os pedidos **já recolhidos** continuam com o IP do proxy até alguém decidir: **Ver o que mudaria** diz quantas linhas passam ao IP real, sem escrever nada, e **Reatribuir** aplica — relê as linhas guardadas e refaz as contagens desses dias;
- os **alertas abertos** sobre o IP do proxy aparecem listados; **Fechar** marca-os como vistos, com a nota do porquê. Nada se fecha sozinho;
- uma linha do proxy **sem** `X-Forwarded-For` fica com o IP do proxy, que não é proposto, e o cartão do proxy conta-as.

**Para o log trazer o `X-Forwarded-For`:** no proxy nginx, `proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;`; no servidor interno, acrescente `"$http_x_forwarded_for"` ao fim do `log_format` (o `log_format main` de origem do nginx já o faz), **ou** registe o IP real logo no início da linha com `set_real_ip_from <endereço do proxy>;` e `real_ip_header X-Forwarded-For;`. No Apache, `mod_remoteip` (`RemoteIPHeader X-Forwarded-For`, `RemoteIPInternalProxy`) ou `"%{X-Forwarded-For}i"` no fim do `LogFormat`. **Como configurar o log do servidor interno**, no fundo da secção, mostra os mesmos exemplos. Declarar, reatribuir e fechar alertas fica na trilha.

### 5. Configuração

Em **Recolha de alertas**, o administrador muda o intervalo da recolha, a janela das propostas (30 dias por omissão), o tecto do modo automático (500 IPs por leitura), o número de caminhos do varrimento e as listas de **O que conta como largo demais**. A recolha, quando falha a ligação ao Wazuh, retoma onde ficou na leitura seguinte.

## Em imagens

Fotogramas do vídeo, pela ordem do trabalho.

```{figure} /_static/img/369-a-vigia-web-a-recolha/01.jpg
:alt: Vigia Web > Recolha de alertas > Regras do Wazuh lidas

**Vigia Web > Recolha de alertas > Regras do Wazuh lidas** — Em Recolha de alertas, Regras do Wazuh lidas pergunta ao Indexer, regra a regra, quantos alertas com endereço de origem lá estão, e quantos a plataforma guardou.
```

```{figure} /_static/img/369-a-vigia-web-a-recolha/02.jpg
:alt: Recolhas anteriores

**Recolhas anteriores** — Em Recolhas anteriores, cada leitura, com os alertas lidos, os novos e os ignorados.
```

```{figure} /_static/img/369-a-vigia-web-a-recolha/03.jpg
:alt: Agentes do Wazuh que não aparecem aqui

**Agentes do Wazuh que não aparecem aqui** — Agentes do Wazuh que não aparecem aqui responde a uma pergunta frequente: este servidor tem agente, porque não aparece?
```

```{figure} /_static/img/369-a-vigia-web-a-recolha/04.jpg
:alt: Servidores > Proxies reversos

**Servidores > Proxies reversos** — A intranet do Instituto só recebe pedidos através de um nginx na zona desmilitarizada.
```

```{figure} /_static/img/369-a-vigia-web-a-recolha/05.jpg
:alt: Ver o que mudaria · Reatribuir

**Ver o que mudaria · Reatribuir** — Os pedidos já recolhidos continuam com o endereço do proxy até alguém decidir.
```

```{figure} /_static/img/369-a-vigia-web-a-recolha/06.jpg
:alt: Por endereço IP

**Por endereço IP** — Em Por endereço IP, o atacante verdadeiro aparece agora, com os pedidos que fez à intranet.
```

## Regras importantes e o porquê

- **O `X-Forwarded-For` só se lê quando a linha vem do endereço do proxy declarado.** Qualquer cliente pode escrever esse campo num pedido; só o proxy de confiança o preenche a sério.
- **Lê-se da direita para a esquerda, até ao último proxy.** À esquerda dele, um atacante escreve o que quiser — e, se se acreditasse, podia pôr na lista de bloqueio o endereço de um inocente.
- **Com o agente do proxy declarado, o mesmo pedido conta uma vez.** Fica a cópia do servidor interno, porque é lá que o perfil honeypot/normal se aplica. Contar duas vezes inflacionava os números e as propostas.
- **O proxy nunca é proposto para bloqueio.** Bloqueá-lo cortava a intranet a toda a gente.
- **Os pedidos já recolhidos só mudam quando alguém reatribui.** Mudar o passado é uma decisão: **Ver o que mudaria** vem antes, sem escrever nada. Os alertas abertos sobre o proxy também não se fecham sozinhos.
- **Um alerta sem endereço de origem, ou sem pedido legível, fica de fora — e é contado.** Ignorar em silêncio esconderia o problema; a contagem e o «porquê?» dizem onde está.
- **A Vigia Web só lê: não muda a configuração dos agentes nem dos servidores web.** Quem administra cada servidor é que a aplica; o ecrã mostra o que pôr.
- **Quando a ligação ao Wazuh falha, a recolha retoma onde ficou.** Nenhum período se perde por uma falha de rede.
- **Declarar, reatribuir e fechar alertas fica na trilha de auditoria**, para se saber quem mudou a atribuição dos pedidos, e quando.

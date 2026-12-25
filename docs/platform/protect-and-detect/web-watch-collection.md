# Vigia Web: a recolha

De onde vêm os alertas da Vigia Web: as regras do Wazuh que se leem, o que cada recolha deixou de fora e porquê, os servidores que têm agente e não aparecem, e os servidores atrás de um proxy reverso, cujos pedidos passam a contar para quem os fez — e uma vez só.

```{video} 369-a-vigia-web-a-recolha
```

Ver primeiro {doc}`web-watch`.

## Acesso

**Detetar** > **IOC & Intelligence** > **Indicadores de Compromisso**, separador **Vigia Web**, sub-separadores **Recolha de alertas** e **Servidores** (operador; a configuração e a escolha das regras são do administrador).


## O caminho de um alerta

1. O **agente** do servidor lê o registo de acessos (`access.log` do nginx ou do Apache, ou os logs do IIS) — se tiver o bloco `<localfile>` que lhe diz onde está.
2. O **gestor** aplica as regras: a 31101 «Web server 400 error code» e as irmãs do grupo `accesslog`.
3. A **Vigia Web** lê do Indexer os alertas das regras escolhidas, a cada 15 minutos ou com **Recolher agora**; cada leitura começa onde a anterior acabou.

Um alerta sem endereço de origem, ou sem pedido HTTP legível (como o IIS em formato W3C, que não traz o pedido na forma que a Vigia Web lê), fica de fora — e é contado.

## Regras do Wazuh lidas

**Perguntar ao Indexer** mostra, regra a regra (no último dia, 7 ou 30 dias), quantos alertas com IP de origem estão no Indexer, quantos a plataforma guardou, quantos IPs e em que servidores. Se uma regra está no Indexer com muitos alertas e guardados poucos, o problema é a recolha; se não aparece de todo, os alertas não estão no Indexer que esta plataforma lê. As regras legíveis que ainda não se leem aparecem como sugestão, e o administrador escolhe os **grupos lidos** e as **regras lidas uma a uma**.

> O Wazuh só alerta o que uma regra apanha. A 31101 e as irmãs são de erros (4xx), por isso um 2xx só chega como alerta se for lida uma regra que dispare em respostas de sucesso, como a 31106 «A web attack returned code 200». Os restantes 2xx vêm dos arquivos, em **Pedidos entregues** ({doc}`web-watch-review`).

## Recolhas anteriores e o que ficou de fora

Cada leitura, com os alertas lidos e os novos. A coluna **Ignorados** diz quantos alertas ficaram de fora; **porquê?** abre o motivo (sem IP de origem, ou sem pedido HTTP legível), em que servidores, por que regras, e um exemplo com os campos que faltaram.

## Agentes do Wazuh que não aparecem aqui

Responde a «este servidor tem agente e não aparece na Vigia Web». **Perguntar ao Wazuh** cruza cada agente que o gestor conhece com os alertas dele no Indexer (no último dia, 7 ou 30 dias) e com o que a Vigia Web guardou, e diz a razão mais provável:

| Razão | O que fazer |
|---|---|
| **Alertas web por guardar** | tem alertas nas regras lidas e nada guardado: a recolha ignorou-os ou ainda não leu esse período |
| **Alertas com IP noutras regras** | acrescente-as em **Regras do Wazuh lidas**, se forem de acessos web |
| **Sem alertas com IP de origem** | o Wazuh não está a analisar os logs de acesso desse servidor: falta o `<localfile>` do `access.log` ou dos logs do IIS no agente |
| **Nenhum alerta** | nenhum, de regra nenhuma |

Só lê. Sem a API do gestor, a lista é a dos agentes que o Indexer viu, e o ecrã diz que é essa.

## Servidores atrás de um proxy reverso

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

## Configuração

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

## Resumo

- Diz, regra a regra, o que está no Indexer e o que foi guardado, e porque ficaram alertas de fora.
- Explica porque falta um servidor que tem agente.
- Atrás de um proxy reverso, conta o pedido para quem o fez, e uma vez só; o proxy nunca é proposto.
- Só lê: não muda a configuração dos agentes nem dos servidores web.

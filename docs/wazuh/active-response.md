# Resposta Ativa — detetar e parar sem cortar a rede

Detetar um ataque não é pará-lo. O Wazuh pode, quando uma regra dispara, agir sozinho e bloquear o
endereço do atacante na firewall — a isto chama-se **resposta ativa**. Esta página explica como o
SecVision faz esse bloqueio de forma **segura**: em duas camadas, sem nunca cortar, por engano, o
tráfego legítimo da própria rede — os endereços internos, o proxy reverso ou a whitelist.

```{video} 527-resposta-ativa-duas-camadas
```

## O que é e porque interessa

Imagine um ataque ao servidor web, ao IIS. A regra que o deteta sabe o endereço de origem do pedido,
e o instinto é simples: bloquear esse endereço na firewall. Mas há uma armadilha, e é muito comum.

Muitos servidores não estão expostos diretamente à Internet. À frente deles há um **proxy reverso** —
uma máquina que recebe os pedidos de fora e os encaminha para dentro. Para o IIS, todos os pedidos
parecem vir do proxy. Então o endereço que ele regista, e que a regra vê, é o do proxy, e não o do
verdadeiro atacante. Se o bloqueássemos, estaríamos a bloquear o próprio proxy — e, com ele, o site
inteiro, para toda a gente, por causa de um único atacante.

O mesmo problema existe com qualquer **endereço interno** da rede — uma máquina da própria casa — ou
com um endereço que alguém, de propósito, pôs numa lista de confiança, a **whitelist**. Bloquear
qualquer um destes por reflexo causa um problema maior do que o ataque.

## Como funciona: duas camadas, e uma exceção à mão

A resposta do SecVision foi pensada em camadas, e é isto que a torna segura:

- **No host — imediato.** O agente bloqueia o atacante na firewall do próprio servidor com o `netsh`,
  no instante em que a regra dispara. É rápido, mas local: só protege a máquina atacada.
- **Na rede — de fundo.** A [Vigia Web](../platform/protect-and-detect/web-watch.md) bloqueia o atacante na firewall da rede toda.
  É a camada que resolve de verdade o problema do proxy, porque descobre quem está mesmo por trás do
  pedido, pelo cabeçalho `X-Forwarded-For`.
- **A emergência — à mão.** Para bloquear à força um endereço interno ou da whitelist, existe a lista
  de emergência. É uma decisão humana, deliberada, nunca um automatismo.

**Nenhuma das duas camadas automáticas toca, alguma vez, num endereço interno, no proxy ou na
whitelist.**

### A camada do host, travada

A deteção de partida é a regra **31173**, que apanha o ataque NemesIIS ao IIS — uma falha grave no
motor do servidor web, que permite a um atacante correr código sem sequer se autenticar.

O truque para não bloquear quem não se deve está numa segunda regra, a **regra de exceção** (id
100199). Ela reconhece os endereços internos — as gamas privadas da rede — e os isentos, que são a
whitelist e os proxies declarados. Quando o atacante é um desses, a exceção fica com o alerta em vez
da 31173. E como a resposta ativa, o `netsh`, está ligada à **31173**, e não à exceção, o bloqueio
simplesmente não acontece. A isto chama-se *absorver* o alerta.

Prova-se sem atacar nada, com a ferramenta `wazuh-logtest` do próprio Wazuh:

- um ataque NemesIIS de um endereço **interno** (por exemplo `10.10.99.61`) fica na regra **100199**,
  de nível 10 — o alerta existe, mas o `netsh` não é chamado;
- o mesmo ataque de um endereço **externo** (por exemplo `203.0.113.50`) fica na regra **31173**, de
  nível 12 — e essa, sim, dispara o bloqueio.

Interno, não. Externo, sim.

### A lista-segura

As gamas internas que a regra de exceção conhece, mais a **whitelist** e os **proxies declarados**,
têm um nome no SecVision: a **lista-segura**. É, literalmente, a lista do que o bloqueio imediato
nunca toca. As gamas internas estão sempre escritas na regra, de raiz — por isso os endereços
internos ficam protegidos mesmo que ninguém se lembre de sincronizar. A sincronização só acrescenta a
whitelist e os proxies.

### A camada da rede — a Vigia Web

A [Vigia Web](../platform/protect-and-detect/web-watch.md) é a segunda camada. Quando um proxy encaminha um pedido, acrescenta-lhe o
cabeçalho `X-Forwarded-For`, que diz qual era o endereço original. A Vigia Web lê esse cabeçalho,
descobre o verdadeiro atacante por trás do proxy, e põe o endereço dele na lista de indicadores a
bloquear — que a firewall da organização lê e corta, na rede toda. E continua a poupar a whitelist e
os internos: em vez de os bloquear, abre um aviso para uma pessoa decidir.

## Como usar

O ecrã está em **Proteger › SOC › Resposta Ativa**. Mostra as duas camadas lado a lado, cada uma num
cartão, com o seu estado. Para um administrador, há três botões:

- **Aplicar no gestor** — cria no gestor Wazuh a regra de exceção, o comando `netsh` e a ligação à
  deteção, valida a configuração e reinicia o gestor, num só gesto.
- **Sincronizar a lista-segura** — depois de mexer na whitelist ou nos proxies, reescreve a regra de
  exceção no gestor com os endereços de agora.
- **Ativar o bloqueio na rede** — cria o padrão da Vigia Web para o ataque NemesIIS, em modo
  automático.

O mesmo ecrã traz um **diagnóstico, agente a agente**. Para cada máquina, diz se está ligada ao
gestor, se tem a resposta ativa ativada no próprio agente, e se recolhe o registo do IIS; e o botão
**Correr diagnóstico** faz uma prova sintética, como a do `wazuh-logtest`, para confirmar que toda a
cadeia de deteção dispara. Um agente que fica verde deteta e tem por onde bloquear; se algum ficar a
vermelho, o ecrã diz porquê e como corrigir.

Para que o bloqueio imediato funcione, o agente precisa de ter a resposta ativa ativada. O perfil de
agente predefinido já a deixa ligada; veja os [modos do agente](agent-modes-on-windows.md) e o
[reparar e atualizar agentes](repair-and-update-agents.md) se precisar de a repor numa máquina antiga.

### A whitelist e a lista de emergência

Os endereços de confiança veem-se em **Detetar › IOC › Indicadores de Compromisso**, no separador
**Whitelist**: os que o SecVision deriva sozinho do catálogo (os endereços dos próprios sistemas) e os
que uma pessoa acrescentou à mão. Qualquer um destes, se fizer um pedido que pareça um ataque, gera um
alerta para se ver, mas nunca é bloqueado, nem no host, nem na rede.

A **lista de emergência** está no separador **Gestão** do mesmo ecrã. São entradas manuais,
permanentes, com o selo vermelho **Emergência**, que passam à frente de tudo — da whitelist e dos
internos. É a forma deliberada de bloquear à força um endereço de dentro, quando se sabe que está
comprometido. Precisamente porque corta mesmo a rede interna, é sempre uma decisão de uma pessoa.

```{admonition} Num servidor Wazuh novo
:class: tip

Ao apontar o SecVision a um gestor Wazuh acabado de instalar, carregue em **Aplicar no gestor** e em
**Ativar o bloqueio na rede** uma vez. A partir daí, as duas camadas ficam de pé, e o diagnóstico
confirma que cada agente deteta e tem por onde bloquear.
```

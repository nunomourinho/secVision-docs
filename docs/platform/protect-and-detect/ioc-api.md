# IOC enviados por outros sistemas — o webservice

```{video} 371-o-webservice-dos-ioc
```

## O que é e porque interessa

Os ataques não esperam pelo horário de expediente. Um sistema de resposta automática (um SOAR, ou um script que reage a um alerta) precisa de bloquear um endereço já, de madrugada, sem acordar ninguém.

O **webservice dos IoC** deixa outros sistemas pôr endereços na mesma lista que a firewall lê — com as mesmas regras da casa, e com o administrador a decidir o que cada sistema pode fazer.

## Como funciona na prática

Imagina que às três da manhã o sistema de resposta do Instituto Politécnico de Vila Nova deteta alguém a tentar adivinhar senhas do correio, milhares de vezes.

1. Chama o webservice: «este endereço, durante dez dias, por força bruta ao correio».
2. A plataforma confere três coisas: a **chave** do cliente, se o pedido vem de um **endereço autorizado**, e se o endereço a bloquear está na **whitelist**.
3. Está tudo bem: o endereço entra na lista com o motivo, e a firewall corta-o na leitura seguinte.
4. De manhã, a equipa vê em **Pedidos** o que o sistema fez e porquê; em **Gestão**, o endereço aparece com o motivo e o prazo.

Quem decide se o endereço é **bloqueado ou só monitorizado** não é o sistema de resposta: é o administrador, quando cria o cliente.

## Como usar (passo a passo)

**Acesso:** **Detetar** > **IOC & Intelligence** > **Indicadores de Compromisso**, separador **Configurações**, bloco **Clientes da API** (administrador).

### 1. Criar um cliente

1. **Novo cliente**: o nome do sistema que vai chamar, a ação (bloquear ou monitorizar), os IPs ou gamas de onde pode chamar, e uma descrição por omissão (o nome da lista, por exemplo).
2. Ao gravar aparece a **chave**, com um exemplo de chamada. **É mostrada uma única vez** — copie-a para a configuração do outro sistema. Perdida, roda-se (**Rodar chave**), e a anterior deixa de funcionar no mesmo instante.
3. Um cliente que deixa de ser usado **desativa-se** — não se apaga, porque os pedidos que fez continuam a explicar porque um IP está na lista. **Pedidos** mostra-os, um a um.

### 2. O que acontece a cada pedido

- O pedido só é aceite com a chave do cliente e **a partir dos endereços autorizados**.
- Se o IP já está na lista, **fica o prazo maior**: pedir 3 dias para um IP que expira daqui a 10 não encurta nada. Uma entrada de emergência continua sem expiração. Um pedido para monitorizar um IP que já está bloqueado não o despromove.
- Um endereço privado ou reservado é recusado, com o motivo.
- Um pedido sobre um endereço da **whitelist** não é registado. Abre um alerta, com o motivo que o outro sistema deu, no topo do separador **Whitelist**, e aparece uma pastilha «alertas IoC» na barra de cima. Um operador lê-o, decide — se for para bloquear, tira o endereço da whitelist e importa-o à mão — e marca-o como visto, com uma nota. O alerta fica no histórico (**Vistos**).

> **Atrás de um proxy:** se os pedidos chegam ao SecVision através de um proxy reverso que não é o nginx da própria máquina, o administrador do servidor declara o endereço desse proxy em `IOC_API_PROXIES` (ver `IOC.md`); sem isso, todos os pedidos parecem vir do proxy, e o pedido conta para quem o fez uma só vez.

## Em imagens

Fotogramas do vídeo, pela ordem do trabalho.

```{figure} /_static/img/371-o-webservice-dos-ioc/01.jpg
:alt: Indicadores de Compromisso > Configurações > Clientes da API

**Indicadores de Compromisso > Configurações > Clientes da API** — Em Configurações, Clientes da API, só para o administrador.
```

```{figure} /_static/img/371-o-webservice-dos-ioc/02.jpg
:alt: A chave, uma única vez

**A chave, uma única vez** — Ao gravar, aparece a chave, com um exemplo de chamada.
```

```{figure} /_static/img/371-o-webservice-dos-ioc/03.jpg
:alt: Pedidos

**Pedidos** — Pedidos mostra-os, um a um.
```

```{figure} /_static/img/371-o-webservice-dos-ioc/04.jpg
:alt: Gestão

**Gestão** — Em Gestão, o endereço está na lista, com o motivo que o sistema de resposta deu e o prazo de dez dias.
```

```{figure} /_static/img/371-o-webservice-dos-ioc/05.jpg
:alt: Whitelist · alertas

**Whitelist · alertas** — No topo da Whitelist, o alerta do pedido recusado, com o motivo, e na barra de cima uma pastilha de alertas IoC.
```

## Regras importantes e o porquê

- **A ação é do cliente, decidida pelo administrador.** O pedido não a pode mudar: um sistema a quem só se deu licença para vigiar nunca bloqueia nada.
- **A chave é mostrada uma única vez.** A plataforma guarda só uma impressão dela: quem conseguisse ler a base de dados não ficava com uma chave utilizável. Perdida, roda-se (**Rodar chave**), e a anterior deixa de funcionar no mesmo instante.
- **Cada cliente só chama dos endereços autorizados.** Uma chave roubada não serve de outro sítio.
- **Um pedido sobre um endereço da whitelist não é registado: abre um alerta.** A whitelist foi uma decisão humana, e um sistema automático não a ultrapassa. Um operador lê o alerta e decide; se for para bloquear, tira o endereço da whitelist e importa-o à mão.
- **O prazo nunca encurta, e monitorizar não despromove.** Pedir 3 dias para um IP que expira daqui a 10 não encurta nada, e um pedido para monitorizar não tira o bloqueio a quem já estava bloqueado. Uma entrada de emergência continua sem expiração.
- **Endereços privados ou reservados são recusados, com o motivo.** Bloquear a própria rede seria um ataque feito por nós.
- **Um cliente desativa-se, não se apaga.** Os pedidos que fez continuam a explicar porque cada endereço está na lista.
- **Atrás de um proxy reverso, o administrador do servidor declara-o** em `IOC_API_PROXIES` (ver `IOC.md`). Sem isso, todos os pedidos parecem vir do proxy, e a autorização por endereço deixa de servir.
- **Cada pedido fica registado**, e o Histórico da Vigia Web mostra a origem **API** ({doc}`web-watch-review`).

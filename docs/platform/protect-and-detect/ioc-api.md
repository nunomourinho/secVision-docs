# IOC enviados por outros sistemas — o webservice

Um sistema de resposta (um SOAR, um script que reage a um alerta) pode pôr um endereço IP na lista de IoC sem passar pelo ecrã: manda o endereço, o número de dias e o motivo. Quem decide se o IP é **bloqueado ou só monitorizado** não é esse sistema — é o administrador, ao criar o cliente da API.

```{video} 371-o-webservice-dos-ioc
```

## Acesso

**Detetar** > **IOC & Intelligence** > **Indicadores de Compromisso**, separador **Configurações**, bloco **Clientes da API** (administrador).


## Criar um cliente

1. **Novo cliente**: o nome do sistema que vai chamar, a ação (bloquear ou monitorizar), os IPs ou gamas de onde pode chamar, e uma descrição por omissão (o nome da lista, por exemplo).
2. Ao gravar aparece a **chave**, com um exemplo de chamada. **É mostrada uma única vez** — copie-a para a configuração do outro sistema. Perdida, roda-se (**Rodar chave**), e a anterior deixa de funcionar no mesmo instante.
3. Um cliente que deixa de ser usado **desativa-se** — não se apaga, porque os pedidos que fez continuam a explicar porque um IP está na lista. **Pedidos** mostra-os, um a um.

## O que acontece a cada pedido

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

## Resumo

- Outros sistemas põem um IP na lista por N dias, com o motivo; a ação é a do cliente, decidida pelo administrador.
- Cada cliente tem a sua chave, mostrada uma vez, e só chama dos endereços autorizados.
- O prazo nunca encurta, a emergência fica, e a whitelist nunca é ultrapassada: abre um alerta para uma pessoa decidir.
- Cada pedido fica registado, e o histórico da Vigia Web mostra a origem **API** ({doc}`web-watch-review`).

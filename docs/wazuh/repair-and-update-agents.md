# Reparar e atualizar os agentes

A fila do **Instalar agente Wazuh** só mostra os sistemas em `GAP`. Uma máquina que **já tem** agente — e que o tem avariado, desligado ou numa versão mais antiga do que a do gestor — está no segundo separador do mesmo ecrã, **Com agente — reparar e atualizar**. Há dois caminhos: a **atualização pelo gestor (WPK)** e a **reparação pelo comando**.

```{video} 522-reparar-e-atualizar-agentes
```

Tudo foi feito no Wazuh de teste do laboratório, com um agente 4.13.1 real e um gestor 4.14.10, dos dois lados: no SecVision e na lista de agentes do painel do Wazuh.

<!-- figuras: img/522-reparar-e-atualizar-agentes -->

## Acesso

**Proteger** > **Instalar agente Wazuh**, separador **Com agente — reparar e atualizar**.

## A lista

**Entra:** os sistemas do catálogo com agente associado, e o gestor Wazuh configurado (as credenciais da API no **Wazuh Explorer**).

Em cima, a versão do **gestor** e a do **depósito** da rede VPN. Por baixo, por sistema, o **estado** que o gestor dá ao agente (ligado, desligado, nunca ligou, ou *não existe no gestor*) e a **versão do agente**. *Desatualizado* é um agente abaixo da versão do gestor: é calculado ao abrir o ecrã, nunca guardado. Os filtros **Desatualizados** e **Sem ligação** mostram o que precisa de atenção; **Atualizar lista** volta a perguntar ao gestor.

## Atualizar pelo gestor (WPK)

*Administrador.* Escolhem-se os sistemas e confirma-se. O gestor descarrega o pacote WPK da versão **dele** (nunca acima: um agente mais novo do que o gestor não se liga) de `packages.wazuh.com` e envia-o pelo canal do agente, que reinicia sozinho. Cada linha diz depois «a atualizar…», «atualizado» ou porque falhou, em português.

Falha, e diz-o, quando:

- o gestor não tem Internet;
- o agente está desligado;
- o **perfil do agente** desliga as atualizações remotas — o perfil «Bloqueado» fá-lo de propósito (ver {doc}`agent-modes-on-windows`). Para esses, é o segundo caminho.

> A atualização pelo gestor é a única operação sobre o gestor Wazuh que funciona também no ambiente de teste: a plataforma pede ao gestor, nunca à máquina, e o pacote chega pelo canal que o próprio agente já tem aberto.

## Reparar / reinstalar pelo comando

**Reparar / reinstalar** abre a mesma janela do **Iniciar Integração**, em modo de reparação. No separador **Rede VPN** escolhe-se o que fazer ao agente que lá está:

- **Instalar** — o comportamento de sempre; se o agente da máquina for mais antigo do que o do depósito, é atualizado por cima.
- **Reinstalar por cima, mantendo o registo** — volta a instalar o pacote por cima do agente avariado; a chave, o ID no Wazuh e o histórico ficam.
- **Reinstalar do zero, com um registo novo** — pede o **nome do sistema escrito** e, ao gerar o comando, **apaga já** o agente no gestor e devolve o sistema a `GAP`. O comando põe de lado a chave antiga (renomeia-a, não a apaga) e regista o agente de novo; quando ele aparecer, o sistema volta a `Monitorizado` sozinho.

No separador **Agente Wazuh**, o script de sempre já instala por cima (desfaz primeiro a configuração imutável); em modo de reparação propõe a **versão do gestor** em vez da do Agent Builder.

## O depósito acompanha o gestor

Na montagem da rede VPN ({doc}`private-network`), **Publicar os instaladores** envia ao depósito o pacote do Wazuh da **versão do gestor**, descarregado de `packages.wazuh.com` e conferido pelo checksum que a Wazuh publica ao lado dele. Quando o gestor sobe de versão, o passo diz «Agente Wazuh no depósito: 4.14.10 · gestor: 4.14.11» e oferece **Atualizar o depósito**, com confirmação; os servidores instalados ou reparados daí em diante recebem a versão nova, e os pacotes da anterior saem do depósito. Sem o gestor a responder, só se publica a versão em que o SecVision foi provado.

## Resumo

- A lista mostra, por sistema, o estado e a versão do agente face ao gestor.
- O gestor atualiza os agentes até à versão dele, nunca acima; o perfil «Bloqueado» recusa, de propósito.
- A reparação pelo comando reinstala por cima (mantendo o registo) ou do zero (com registo novo).
- Cada pedido de atualização ou de reinstalação do zero fica na trilha de auditoria.
- A reparação pelo comando precisa do executável do agente **0.6.0** ou mais recente no depósito: **Publicar os instaladores** de novo depois de atualizar o SecVision.

# Reparar e atualizar os agentes

```{video} 522-reparar-e-atualizar-agentes
```

Tudo o que se vê no vídeo foi feito no laboratório, com um agente real na versão 4.13.1 e um gestor Wazuh na 4.14.10, e mostrado dos dois lados: no SecVision e no painel do Wazuh.

## O que é e porque interessa

O agente do Wazuh é o vigilante que vive dentro de cada servidor: vê o que lá acontece e conta-o ao gestor. Com o tempo, o gestor sobe de versão, um agente fica para trás, outro desliga-se ou avaria — e o servidor deixa de ser vigiado sem que ninguém dê por isso, porque nada falha à vista.

O separador **Com agente — reparar e atualizar** serve para dar por isso e para pôr cada agente outra vez em dia, a partir da plataforma, sem ir máquina a máquina.

## Como funciona na prática

Imagina o Instituto Politécnico de Vila Nova. O gestor Wazuh foi atualizado para a versão 4.14.10, mas o agente da **aplicação-004** ficou na 4.13.1. O agente continua a funcionar, mas sem as correções e as regras de deteção novas: é um servidor vigiado com os olhos da versão anterior.

1. O administrador abre o separador e o filtro **Desatualizados** mostra-lhe a aplicação-004.
2. Escolhe-a e pede ao gestor que a atualize. O gestor descarrega um pacote de atualização (chamado **WPK**) e envia-o pelo **mesmo canal** por onde o agente já lhe manda os eventos. Ninguém precisa de entrar na máquina, nem de abrir uma porta nova na firewall.
3. O agente instala o pacote e **reinicia sozinho**. Durante um ou dois minutos o servidor não manda eventos; a linha diz «o agente está a reiniciar…» e espera.
4. O agente volta a ligar-se na 4.14.10, com o **mesmo identificador e o mesmo histórico**: os alertas antigos continuam ligados a ele.

Quando este caminho não serve — o agente avariou, está desligado, ou o perfil dele recusa atualizações à distância — há um segundo: **reparar pelo comando**, como numa instalação.

## Como usar (passo a passo)

**Acesso:** **Proteger** > **Instalar agente Wazuh**, separador **Com agente — reparar e atualizar**. É preciso ter o gestor Wazuh configurado (as credenciais da API no **Wazuh Explorer**): é a ele que a plataforma pergunta o estado e a versão de cada agente.

### 1. Ver o estado dos agentes

Em cima aparecem a versão do **gestor** e a do **depósito** da rede VPN. Por baixo, cada sistema do catálogo com agente, com o **estado** que o gestor lhe vê (ligado, desligado, nunca ligou, ou «não existe no gestor») e a **versão** do agente.

- **Desatualizados** deixa só os agentes abaixo da versão do gestor.
- **Sem ligação** deixa só os que não estão ligados — muitas vezes são os mais urgentes, porque desses o gestor não está a receber nada.
- **Atualizar lista** volta a perguntar ao gestor.

### 2. Atualizar pelo gestor (WPK)

*Só o administrador.* Marcam-se os sistemas, carrega-se em **Atualizar pelo gestor (WPK)** e confirma-se. A confirmação existe porque cada agente vai reiniciar e, durante esse tempo, o servidor fica sem vigilância.

Cada linha diz depois:

- **a atualizar…** — o gestor está a enviar e a instalar o pacote;
- **o agente está a reiniciar…** — é normal e dura um ou dois minutos: o agente desliga-se para arrancar na versão nova;
- **atualizado** — o agente já voltou a ligar-se na versão do gestor;
- ou **porque falhou**, em português, com o que fazer a seguir.

Se ao fim de dez minutos o agente ainda não tiver voltado, a linha diz para ir ver a máquina: ou está desligada, ou alguma coisa impediu o agente de arrancar, e aí é o segundo caminho.

### 3. Reparar / reinstalar pelo comando

**Reparar / reinstalar** abre a mesma janela do **Iniciar Integração**, em modo de reparação:

- no separador **Agente Wazuh**, o script de sempre instala por cima do que lá está e já propõe a **versão do gestor**;
- no separador **Rede VPN**, quando a rede privada está montada, escolhe-se o que fazer:
  - **Instalar** — o comportamento de sempre; se o agente da máquina for mais antigo do que o do depósito, é atualizado por cima;
  - **Reinstalar por cima, mantendo o registo** — volta a pôr o pacote sobre o agente avariado; a chave, o identificador e o histórico ficam;
  - **Reinstalar do zero, com um registo novo** — o último recurso, para quando o próprio registo está estragado.

### 4. Manter o depósito em dia

Na montagem da rede VPN ({doc}`private-network`), **Publicar os instaladores** põe no depósito o pacote do Wazuh da versão do gestor. Quando o gestor sobe de versão, o passo avisa («Agente Wazuh no depósito: 4.14.10 · gestor: 4.14.11») e oferece **Atualizar o depósito**, com confirmação.

## Em imagens

Fotogramas do vídeo, pela ordem do trabalho.

```{figure} /_static/img/522-reparar-e-atualizar-agentes/01.jpg
:alt: Painel do Wazuh > Endpoints · agente do laboratório na 4.13.1

**Painel do Wazuh > Endpoints · agente do laboratório na 4.13.1** — Primeiro, o ponto de partida no painel do Wazuh: a aplicação-004 está na 4.13.1, e o gestor na 4.14.10.
```

```{figure} /_static/img/522-reparar-e-atualizar-agentes/02.jpg
:alt: Proteger > Instalar agente Wazuh > Com agente — reparar e atualizar

**Proteger > Instalar agente Wazuh > Com agente — reparar e atualizar** — No SecVision, no ecrã da integração dos agentes, abre-se o separador Com agente, reparar e atualizar.
```

```{figure} /_static/img/522-reparar-e-atualizar-agentes/03.jpg
:alt: Atualizar pelo gestor (WPK)

**Atualizar pelo gestor (WPK)** — Escolhe-se o sistema e carrega-se em Atualizar pelo gestor.
```

```{figure} /_static/img/522-reparar-e-atualizar-agentes/04.jpg
:alt: A atualizar…

**A atualizar…** — A linha diz a atualizar.
```

```{figure} /_static/img/522-reparar-e-atualizar-agentes/05.jpg
:alt: Atualizado

**Atualizado** — Atualizado quer dizer que o agente já voltou a ligar-se na versão do gestor.
```

```{figure} /_static/img/522-reparar-e-atualizar-agentes/06.jpg
:alt: Reparar / reinstalar

**Reparar / reinstalar** — Para um agente avariado, Reparar, reinstalar abre a janela da integração em modo de reparação.
```

```{figure} /_static/img/522-reparar-e-atualizar-agentes/07.jpg
:alt: Painel do Wazuh > Endpoints

**Painel do Wazuh > Endpoints** — De volta ao painel do Wazuh, a aplicação-004 está na 4.14.10, ligada, com o mesmo identificador e o mesmo histórico.
```

## Regras importantes e o porquê

- **A atualização vai até à versão do gestor, nunca acima.** Um agente mais novo do que o gestor não se liga. Atualizar «a mais» deixava o servidor sem vigilância, que é o contrário do que se queria.
- **O perfil «Bloqueado» recusa a atualização à distância, de propósito.** Esse perfil fecha tudo o que se pode mudar no agente a partir de fora: se alguém tomasse conta do gestor, não conseguia usar este canal para instalar o que quisesse nos servidores. O preço é que esses agentes se atualizam pelo comando, com alguém à frente da máquina (ver {doc}`agent-modes-on-windows`).
- **«Desatualizado» calcula-se cada vez que o ecrã abre, nunca se guarda.** A versão de um agente muda sem a plataforma saber — basta alguém atualizá-lo à mão. Um valor guardado ontem podia estar errado hoje, e o filtro mostraria servidores que já não precisam, ou esconderia os que precisam.
- **Reinstalar do zero pede o nome do sistema escrito.** Ao gerar o comando, a plataforma **apaga já** o agente no gestor. Escrever o nome funciona como uma segunda chave: evita apagar o servidor errado com um clique distraído.
- **Depois do «do zero», o sistema volta a GAP.** Até o agente novo se registar, ninguém está a vigiar aquele servidor, e o painel não deve fingir o contrário. Quando o agente novo aparecer, o sistema volta a **Monitorizado** sozinho.
- **A chave antiga não se apaga: põe-se de lado.** O comando muda-lhe o nome em vez de a destruir, para se poder voltar atrás se a reinstalação correr mal.
- **O depósito acompanha o gestor.** Sem isso, uma reparação pelo comando instalaria outra vez a versão antiga. O pacote é conferido pelo código de verificação (*checksum*) que a Wazuh publica ao lado dele: um ficheiro alterado pelo caminho é recusado. Sem o gestor a responder, publica-se só a versão em que o SecVision foi provado, porque é a única de que se sabe que funciona.
- **A reparação pelo comando precisa do executável do agente da plataforma na versão 0.6.0 ou mais recente.** As versões anteriores não sabem reinstalar por cima nem do zero. Depois de atualizar o SecVision, volte a **Publicar os instaladores**.
- **Cada pedido fica na trilha de auditoria** — quem atualizou ou reinstalou do zero, que sistema, e quando — para se poder responder a essa pergunta numa auditoria ou depois de um incidente.
- **No ambiente de teste, a atualização pelo gestor funciona.** É a única operação sobre o gestor Wazuh que lá corre, porque a plataforma pede ao gestor de teste, nunca à máquina, e o pacote viaja pelo canal que o agente já tem aberto.

# Resposta Ativa: parar o ataque, e não só vê-lo

Um alerta diz que alguém está a atacar, mas não o impede. A resposta ativa é a parte que age: quando
uma regra do Wazuh apanha o ataque, o endereço do atacante é bloqueado logo, no servidor atacado, na
rede toda, ou nos dois.

## O que é e porque interessa

Imagine um ataque às três da manhã. O Wazuh vê-o e escreve um alerta. Até alguém o ler, o atacante
continua a tentar. Com uma resposta ativa, o endereço dele fica bloqueado antes de a equipa chegar.

Bloquear sem cuidado também faz estragos. Muitos servidores estão atrás de um *proxy* reverso, uma
máquina que recebe os pedidos de fora e os encaminha para dentro. O servidor vê todos os pedidos a
chegar com o endereço do *proxy*. Se bloqueasse esse endereço, cortava o acesso a toda a gente por
causa de um só atacante. Por isso o SecVision nunca bloqueia endereços internos, *proxies* declarados
nem os da *whitelist*.

## Como funciona na prática

Um robô da Internet começa a adivinhar utilizadores do servidor `ficheiros-01` por SSH. À oitava
tentativa em dois minutos, o Wazuh dispara a regra 5712. A partir daí acontecem duas coisas:

- **No servidor atacado**, o agente fecha a *firewall* da própria máquina a esse endereço. É imediato
  e desfaz-se sozinho ao fim do tempo escolhido, por exemplo meia hora.
- **Na rede toda**, o endereço entra na lista que a *firewall* da organização lê. Demora uns minutos,
  mas protege também os servidores que o robô ainda não tentou.

As duas camadas são independentes: pode ligar só uma. Nos ataques web, quem trata da rede é a
[Vigia Web](../platform/protect-and-detect/web-watch.md), porque sabe quem está atrás do *proxy*.

Cada par «regra do Wazuh e o que se faz com o atacante» chama-se uma **resposta ativa**. O SecVision
traz seis modelos prontos:

| Modelo | Regra | O que apanha |
|---|---|---|
| NemesIIS (IIS) | 31173 | O ataque NemesIIS ao IIS, logo ao primeiro pedido |
| Força bruta SSH: utilizadores que não existem | 5712 | Oito tentativas em dois minutos |
| Força bruta SSH: palavras-passe erradas | 5763 | Oito tentativas em dois minutos |
| Ataques web: injeção SQL repetida | 31152 | Oito tentativas em dois minutos |
| Ataques web comuns repetidos | 31153 | Dez tentativas em dois minutos |
| Ataques web: XSS repetido | 31154 | Dez tentativas em dois minutos |

## Como usar

O ecrã está em **Proteger › SOC › Resposta Ativa**. Um visualizador pode ver, um operador pode correr
o diagnóstico, e só um administrador cria, liga e aplica.

### Criar uma resposta

1. Carregue em **Nova resposta ativa** e escolha um modelo.
2. Escolha os sistemas a bloquear (Windows, Linux ou os dois), durante quanto tempo no servidor e
   durante quantos dias na rede.
3. Carregue em **Provar e criar**.

### Usar uma regra sua

1. Em «Partir de», escolha **Outra regra do Wazuh…**.
2. Escreva o número da regra e uma linha de registo que a faça disparar. No lugar do endereço do
   atacante, escreva `{IP}`.
3. Carregue em **Provar**. Se a regra conta tentativas repetidas, aumente as **Repetições** até a
   prova ficar verde.
4. Carregue em **Provar e criar**.

### Aplicar no Wazuh

Enquanto a barra do topo disser «Há alterações por aplicar», o bloqueio nos servidores ainda não
mudou. Carregue em **Aplicar no gestor**. O Wazuh reinicia uma vez, e os agentes voltam dentro de um
minuto.

### Confirmar que bloqueia

Em **Diagnóstico por agente**, carregue em **Correr diagnóstico**. Para cada servidor, diz se cada
resposta bloqueia no servidor, na rede, nas duas ou em nenhuma, e porquê. Se um agente tiver a
resposta ativa desligada, veja [Reparar e atualizar agentes](repair-and-update-agents.md).

As **Execuções recentes** mostram quem fez disparar cada resposta. «Poupado» quer dizer que o endereço
é da casa: ficou o alerta, e não se bloqueou.

## Regras importantes, e porque existem

- **Nada se liga sem prova.** O SecVision passa a linha de exemplo pelo Wazuh antes de gravar, sem
  atacar nada. Uma regra que não traga o endereço do atacante seria aceite e nunca bloquearia nada,
  sem dar erro. É por isso que o *login* falhado do Windows não serve: o Wazuh guarda-lhe o endereço
  noutro campo.
- **Gravar não mexe logo no Wazuh.** Cada aplicação reinicia o gestor, e durante esses segundos não se
  recolhe nada. Assim pode preparar várias alterações e aplicá-las de uma vez.
- **Se o Wazuh recusar a configuração, volta tudo ao que estava**, e o gestor não reinicia.
- **Mudou a *whitelist* ou os *proxies*?** A barra volta a dizer «por aplicar». Aplique, para o Wazuh
  passar a poupar os endereços novos.
- **Desativar não apaga.** O bloqueio no servidor sai ao aplicar. Os endereços que já estavam na lista
  da rede ficam até ao fim do prazo, para não soltar quem atacou há pouco. Para tirar um já, use
  **Detetar › IOC › Gestão**: o SecVision respeita essa decisão e não o volta a pôr.
- **Um ataque vindo de dentro dá um aviso, e não um bloqueio.** Com o bloqueio na rede ligado, o aviso
  aparece em **Detetar › IOC › Whitelist**. Pode ser uma máquina comprometida, e pede que alguém vá ver.
- **As respostas que outra pessoa escreveu no Wazuh não se alteram.** Aparecem à parte, com um aviso
  se puderem cortar a rede interna.

Para bloquear à força um endereço interno, existe a **lista de emergência**, em **Detetar › IOC ›
Gestão**. É sempre uma pessoa que decide, porque corta mesmo a rede interna.

## Vídeo

O vídeo foi gravado com a versão anterior, que só tratava o ataque NemesIIS. A explicação do problema do
*proxy* e das duas camadas continua certa, mas o ecrã mudou: siga os passos desta página.

```{video} 527-resposta-ativa-duas-camadas
```

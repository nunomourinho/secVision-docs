# Vigia Web: rever e desfazer

```{video} 368-a-vigia-web-rever-e-desfazer
```

Ver primeiro {doc}`web-watch` e {doc}`web-watch-evidence`.

## O que é e porque interessa

Um padrão de deteção criado à pressa pode apanhar quem não devia — e um utilizador legítimo bloqueado na firewall simplesmente deixa de conseguir trabalhar. Desfazer tem de ser tão seguro como bloquear: com prova, com pré-visualização, e a saber quem decidiu.

A Vigia Web tem quatro instrumentos para isso: o **Histórico**, **Por país**, os **Pedidos entregues** (as respostas que o servidor deu com sucesso) e as **ações em massa** sobre os padrões.

## Como funciona na prática

Imagina que o caminho `/ServletAPI/selfService` dava muitos erros no sítio do Instituto Politécnico de Vila Nova.

1. Alguém criou um padrão de deteção para esse caminho e confirmou os endereços que ele propôs.
2. Na manhã seguinte, funcionários do Instituto não conseguem entrar na aplicação.
3. O **Histórico** mostra o que aconteceu: que endereços entraram na lista, por que padrão, e quem confirmou. **Por país** confirma a suspeita: há endereços de Portugal na lista de bloqueio.
4. Os **Pedidos entregues** dão a prova: o mesmo caminho, `/ServletAPI/selfService/login`, foi entregue com sucesso a muitos utilizadores. Os erros eram da aplicação — a página de entrada esgotava o tempo e respondia que não existia.
5. A partir dessa prova, propõe-se o desbloqueio: o padrão fica desativado e os endereços saem da lista, depois de pré-visualizar e confirmar.

Os pedidos do vídeo foram encenados, com endereços reservados para documentação, e o padrão errado foi criado de propósito, para mostrar como se desfaz.

## Como usar (passo a passo)

**Acesso:** **Detetar** > **IOC & Intelligence** > **Indicadores de Compromisso**, separador **Vigia Web**, sub-separadores **Histórico**, **Por país**, **Pedidos entregues** e **Padrões de deteção** (operador). Ver primeiro {doc}`web-watch` e {doc}`web-watch-evidence`.

### 1. Histórico

O que aconteceu à lista de bloqueio e aos padrões de deteção, do mais recente para o mais antigo:

- IPs que **entraram**, que tiveram o **prazo prolongado** ou foram **alterados** (ação, prazo, emergência), que **saíram** e que **expiraram**;
- padrões **criados**, **ativados**, **desativados** e **alterados**.

Regista a lista toda, venha a mudança de onde vier, e diz a **origem**: um padrão (aceite à mão ou em automático), a Gestão à mão, uma importação, a emergência, um ASN, a resolução DNS, a API, **Por país**, um falso positivo, uma resposta 2xx legítima ou uma ação em massa. Diz também quem decidiu, a nota e o antes → depois.

- **Procurar** aceita um IP (ou o início dele), o nome de um padrão ou um texto da nota.
- Há filtros por evento, origem, padrão e período; as páginas são de 50.
- Clicar num IP abre a janela dos pedidos dele; **só este** deixa só os eventos desse IP.
- As expirações não ficam gravadas: calculam-se do prazo de cada IP e aparecem no dia seguinte ao último dia.
- O que aconteceu antes desta versão foi **reconstruído** do que os dados já guardavam e vem marcado «reconstruído»; as mudanças intermédias que nada guardou não aparecem.

O Histórico é de operador, porque diz quem decidiu.

### 2. Por país

Os países de onde vieram os IPs da janela, com quantos IPs, quantos alertas e quantos desses IPs estão na lista de IoC. Os de país desconhecido ficam numa linha à parte. O país vem de uma base local (DB-IP «IP to Country Lite») ou do Wazuh: nenhum IP é enviado para fora. Sem base instalada, o ecrã diz que falta e como a obter.

Escolher um país mostra os IPs dele, com os mesmos filtros de **Por endereço IP**; **← todos os países** volta atrás.

**Desativar falsos positivos a partir de um IP.** A janela de cada IP tem a secção **Padrões de deteção que apanharam este IP**. Marque **falso positivo** num ou mais (as caixas chegam desmarcadas) e use **Desativar N marcado(s) como falso(s) positivo(s)…**: esses padrões ficam desativados e saem da lista os IPs que eles puseram, este incluído. Há pré-visualização, e a decisão fica com o motivo «falso positivo». Se o IP também foi posto na lista por um padrão que não marcou, o ecrã diz que continua lá por esse.

**Retirar IPs da lista em massa.** Na lista de um país, marque os IPs (só os que estão na lista têm caixa; **Marcar os N desta página que estão na lista** marca a página) e use **Retirar da lista os N marcado(s)…**, ou **Retirar da lista todos os IPs de <país>…**. A pré-visualização separa os IPs que já nenhum padrão apanha, que saem sem mais, dos que algum padrão ativo ainda deteta; para estes **sugere desativar** os padrões, um a um, e nenhum vem marcado. Os IPs **não** vão para a whitelist: saem da lista de IoC e dos feeds, e **voltam** se um padrão ativo os voltar a detetar, com alertas posteriores à retirada. Os de emergência ficam.

### 3. Pedidos entregues

Os caminhos que tiveram resposta **2xx** no mesmo servidor onde um padrão de deteção apanhou erros, e que contêm a expressão desse padrão. Por exemplo, `/ServletAPI/selfService/login` com 200, num servidor onde o padrão `/ServletAPI/selfService` apanhou 404 que eram, afinal, tempos de espera esgotados da aplicação.

O Wazuh só alerta os 4xx e 5xx; os 2xx vêm do índice **`wazuh-archives-*`**, lido de cada vez que a recolha corre ou com **Ler os pedidos entregues agora**. Para isso o gestor tem de guardar todos os eventos (`logall_json`) e enviá-los para o Indexer; se não o fizer, o ecrã diz que falta.

> **Um 2xx tanto pode ser uma página legítima como um ataque que resultou.** Por isso aqui nada é automático: marque como legítimo só o que reconhece como parte da aplicação; o que não reconhece, trate-o como um possível incidente.

1. Escolha os caminhos que reconhece como da aplicação (a caixa do cabeçalho, ou **Marcar os N desta página**, escolhe a página; a escolha guarda-se ao mudar de página).
2. **Marcar como legítimos**, ou **Marcar como legítimos e propor o desbloqueio…**.
3. A proposta lista os padrões ativos que esses caminhos contêm, com a prova, e **nenhum vem marcado**: marque **desativar** nos que aceita.
4. A pré-visualização diz que IPs saem da lista e quais ficam, porque outro padrão ativo também os bloqueou. A emergência fica.
5. **Desativar e desbloquear…** e **Sim, desativar…**: os padrões ficam desativados, com a pastilha «falso positivo (2xx)», e os IPs saem da lista e dos feeds, sem whitelist.

As sugestões contidas num caminho marcado legítimo mostram «provável falso positivo». **A mesma prova aparece nas outras vistas**: onde quer que um padrão apareça, um padrão com 2xx no servidor onde apanhou erros mostra a pastilha **«entregue em <servidor>»**; clicar nela abre esta lista só com esse padrão.

### 4. O caso grave: recusado num servidor, entregue noutro

Quando o mesmo pedido aparece em mais de um servidor, a resposta vem **por servidor** (`eventos-ipvn: recusado 404 · www-ipvn: entregue 200`), com o entregue a vermelho. Quando foi recusado num servidor e entregue noutro, leva a marca **recusado num servidor, entregue noutro** e passa para o topo da linha e da janela do IP. É o caso grave: o atacante encontrou num servidor o que procurava. Não é um falso positivo — trate-o como um possível incidente. Um redirecionamento (3xx) é quase sempre para HTTPS ou para o login e não fica a vermelho.

### 5. Ações em massa sobre os padrões

Em **Padrões de deteção**, marcar padrões (a caixa do cabeçalho marca a página; **Marcar todos os N filtrados** marca todos os que o filtro deixa ver) abre as ações em massa: mudar o **tempo de bloqueio**, o **modo** ou a **ação**, cada uma com pré-visualização e um «Sim» que repete o que vai acontecer. Mudar a ação pode valer também para os IPs que esses padrões já puseram na lista (os de emergência e os expirados ficam de fora). Pôr em automático, ou mudar a ação de um automático, é só do administrador. Acima de 200 padrões, a ação corre por lotes de 200, com «lote k de N».

**Desfazer uma classificação excessiva.** **Retirar os IPs da lista…**, nas ações em massa ou na linha de um padrão:

1. tira da lista de IoC e dos feeds os IPs que esses padrões lá puseram;
2. deixa cada IP rejeitado no padrão que o pôs, para não voltar a ser proposto por ele;
3. se ficar marcado «desativar também» (como vem por omissão), desativa os padrões.

**Desativar**, sozinho, só faz o padrão deixar de propor: os IPs que já pôs ficam na lista até expirarem. Com um IP inteiro no filtro, cada padrão que o pôs na lista mostra **Retirar este IP**.

**Retirar e não voltar a propor** — nas **Por confirmar**, na linha de um IP aceite ou já na lista, e em **Gestão**, ao apagar um IoC que um padrão lá pôs (**Sim, e não voltar a propor**) — apaga o IoC, rejeita o IP no padrão e em todos os que o tinham aceitado, e regenera os feeds.

## Em imagens

Fotogramas do vídeo, pela ordem do trabalho.

```{figure} /_static/img/368-a-vigia-web-rever-e-desfazer/01.jpg
:alt: Vigia Web > Histórico

**Vigia Web > Histórico** — O Histórico é o primeiro sub-separador.
```

```{figure} /_static/img/368-a-vigia-web-rever-e-desfazer/02.jpg
:alt: Vigia Web > Por país

**Vigia Web > Por país** — Em Por país, os países de onde vieram os endereços, com quantos alertas e quantos estão na lista.
```

```{figure} /_static/img/368-a-vigia-web-rever-e-desfazer/03.jpg
:alt: Vigia Web > Pedidos entregues

**Vigia Web > Pedidos entregues** — Em Pedidos entregues, os caminhos que o servidor entregou com sucesso, no mesmo servidor onde um padrão apanhou erros, e que contêm a expressão desse padrão.
```

```{figure} /_static/img/368-a-vigia-web-rever-e-desfazer/04.jpg
:alt: Marcar como legítimos e propor o desbloqueio

**Marcar como legítimos e propor o desbloqueio** — Marcar como legítimos e propor o desbloqueio lista os padrões ativos que contêm esse caminho, com a prova.
```

```{figure} /_static/img/368-a-vigia-web-rever-e-desfazer/05.jpg
:alt: Recusado num servidor, entregue noutro

**Recusado num servidor, entregue noutro** — Mas um pedido entregue nem sempre é inocente.
```

```{figure} /_static/img/368-a-vigia-web-rever-e-desfazer/06.jpg
:alt: Histórico · origem resposta 2xx legítima

**Histórico · origem resposta 2xx legítima** — De volta ao Histórico, com a origem resposta 2xx legítima: os endereços que saíram, com a decisão e quem a tomou.
```

## Regras importantes e o porquê

- **Nada é desativado nem desbloqueado sem pré-visualização e confirmação.** Desfazer à pressa é tão perigoso como bloquear à pressa: a pré-visualização diz quem sai da lista e quem fica, porque outro padrão ativo também o apanhou.
- **Nenhum padrão vem marcado para desativar.** A plataforma mostra a prova, mas desativar um padrão é uma decisão, e é da pessoa.
- **Um 2xx tanto pode ser uma página legítima como um ataque que resultou.** Por isso nos Pedidos entregues nada é automático: marca-se como legítimo só o que se reconhece como parte da aplicação.
- **Recusado num servidor e entregue noutro vai para o topo, a vermelho.** É o sinal de que o atacante encontrou num servidor o que procurava noutro. Não é um falso positivo: trata-se como um possível incidente.
- **Um IP retirado da lista não vai para a whitelist.** Se mais tarde voltar a fazer alguma coisa suspeita, com alertas novos, volta a ser proposto. A whitelist é para os endereços que nunca devem entrar, e isso é outra decisão.
- **Os IPs da emergência ficam.** Foram postos à mão numa situação grave; uma ação em massa não os pode tirar por arrasto.
- **Desativar, sozinho, só faz o padrão deixar de propor.** Os IPs que ele já pôs ficam na lista até expirarem; para os tirar, há **Retirar os IPs da lista…**, que também os deixa rejeitados nesse padrão, para não voltarem.
- **O Histórico regista tudo, venha de onde vier, e é de operador.** Saber o que entrou, saiu ou mudou, e quem decidiu, é o que permite confiar na lista e responder a quem pergunte porque foi bloqueado. É de operador porque diz quem decidiu.
- **As expirações não ficam gravadas: calculam-se do prazo de cada IP.** Aparecem no dia seguinte ao último dia; guardá-las seria guardar uma data que o próprio prazo já diz.
- **O que aconteceu antes desta versão vem marcado «reconstruído».** Foi refeito do que os dados guardavam; as mudanças intermédias que nada guardou não aparecem, e o Histórico não as inventa.
- **Pôr em automático, ou mudar a ação de um automático, é só do administrador** — também nas ações em massa.

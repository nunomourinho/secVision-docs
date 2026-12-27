# Honeypots

Um honeypot é uma máquina que finge ser um servidor da organização, para que quem ataca se denuncie
antes de chegar aos servidores verdadeiros. Esta página explica o que é, como o SecVision o instala e
o liga ao Wazuh, e porque é que os endereços que lá tentam entrar acabam bloqueados na firewall.

## O que é e porque interessa

Imagine um corredor com várias portas. Uma delas é falsa: tem fechadura, tem placa, mas atrás não há
nada. Ninguém da casa tem razão para a abrir. Quem a tenta forçar mostra, só com isso, ao que vem.

Um honeypot é essa porta. Tem SSH, uma página web, uma base de dados MySQL, um Redis, um servidor de
correio, partilhas de ficheiros, e nenhum é verdadeiro. Responde de forma convincente, com a ajuda de
um modelo de inteligência artificial que corre na própria máquina, e mostra ficheiros-isco:
credenciais da AWS, chaves SSH, cópias de bases de dados, todas falsas.

A vantagem é a certeza. Num servidor verdadeiro, mil tentativas de login podem ser um utilizador que
se esqueceu da palavra-passe. Num honeypot, uma tentativa basta: ninguém legítimo lá tem conta.

## Como funciona na prática

Imagine que a equipa de segurança instala um honeypot na DMZ com o nome `honeypot-dmz-01`. Às três
da manhã acontece isto:

1. Um robô da Internet liga-se à porta 22 e experimenta `root` com seis palavras-passe diferentes.
   O honeypot aceita a sexta e mostra-lhe uma *shell* falsa.
2. O robô escreve `cat /root/.aws/credentials`. Recebe credenciais falsas, preparadas como isco.
3. Tenta descarregar um programa com `wget http://…/x.sh`. O honeypot finge que o descarregou, mas
   não vai buscar nada: regista só o endereço de onde o robô o queria trazer.

Cada passo fica escrito numa linha de registo na máquina do honeypot. O agente Wazuh lê essas linhas
e leva-as ao gestor. As regras do SecVision põem cada linha numa de duas categorias:

- **sondagem**: alguém ligou e leu o cartão de visita do serviço. Também o fazem os motores de busca
  e os projetos que medem a Internet, por isso uma sondagem sozinha não prova má intenção;
- **ação**: alguém tentou fazer alguma coisa (um login, um comando, uma injeção SQL, ler um
  ficheiro-isco, descarregar malware, usar uma ferramenta MCP). Isto já é um ataque.

De cinco em cinco minutos, o SecVision lê as ações e põe o endereço IP do robô na lista de IoC a
bloquear, por 30 dias. A firewall, que lê os feeds de IoC, bloqueia-o **na rede toda**, e não só no
honeypot: o mesmo robô deixa de conseguir chegar aos servidores verdadeiros.

Na **Gestão** de IoC, o endereço aparece com o selo **Honeypot** e o nome do honeypot que o
bloqueou, e o filtro **Origem: Honeypot** mostra só esses.

O vídeo mostra este caminho inteiro no laboratório: um ataque a sério a partir de outra máquina da
mesma rede, e dois atacantes da Internet simulados com endereços reservados para documentação.

```{video} 526-bloquear-quem-ataca-o-honeypot
```

```{figure} /_static/img/526-bloquear-quem-ataca-o-honeypot/06.jpg
:alt: Painel do Wazuh > Threat Hunting: os alertas de ação do honeypot

Painel do Wazuh > Threat Hunting: os alertas de ação do honeypot.
```

```{figure} /_static/img/526-bloquear-quem-ataca-o-honeypot/08.jpg
:alt: Proteger > SOC > Honeypots > Bloqueio dos IPs: bloqueado, aviso da whitelist e privado recusado

Proteger > SOC > Honeypots > Bloqueio dos IPs: bloqueado, aviso da whitelist e privado recusado.
```

```{figure} /_static/img/526-bloquear-quem-ataca-o-honeypot/09.jpg
:alt: IOC > Gestão: o endereço na lista a bloquear, com a origem Honeypot

IOC > Gestão: o endereço na lista a bloquear, com a origem Honeypot.
```

```{figure} /_static/img/526-bloquear-quem-ataca-o-honeypot/10.jpg
:alt: IOC > Whitelist: o aviso do honeypot sobre um endereço da casa

IOC > Whitelist: o aviso do honeypot sobre um endereço da casa.
```

## Como usar, passo a passo

**Proteger** > **SOC** > **Honeypots**

1. **Prepare as regras, uma vez.** Em **Regras no Wazuh**, carregue em **Preparar as regras**. O
   SecVision cria um registo de deteção com as regras do honeypot e com dez linhas de exemplo. Abra-o
   em [Regras de deteção](detection-rules.md) e aplique-o. Esse ecrã faz a cópia de segurança, a
   validação, o reinício do gestor e o teste com os exemplos, e repõe o que lá estava se algo falhar.

   ```{video} 524-as-regras-do-honeypot
   ```

   ```{figure} /_static/img/524-as-regras-do-honeypot/01.jpg
   :alt: Painel do Wazuh > Ruleset Test, antes: o evento é lido, mas nenhuma regra do honeypot dispara

   Painel do Wazuh > Ruleset Test, antes: o evento é lido, mas nenhuma regra do honeypot dispara.
   ```

   ```{figure} /_static/img/524-as-regras-do-honeypot/10.jpg
   :alt: Painel do Wazuh > Ruleset Test, depois: o ficheiro-isco lido dispara a regra do honeypot, com nível 12

   Painel do Wazuh > Ruleset Test, depois: o ficheiro-isco lido dispara a regra do honeypot, com nível 12.
   ```

2. **Escolha a máquina.** Tem de ser uma máquina dedicada, sem dados nem serviços reais: Debian 12 ou
   13, Ubuntu 22.04 ou 24.04, Rocky, Alma ou RHEL 9, em x86_64, com 4 GB de RAM (2 GB sem a IA) e
   8 GB livres em disco.
3. **Gere o comando.** Em **Instalar um honeypot**:
   - dê-lhe um nome;
   - escolha os protocolos que quer que ele finja ter;
   - escolha a porta nova do SSH verdadeiro;
   - diga se quer respostas geradas pela IA local.

   Depois carregue em **Gerar o comando**. O comando é válido durante uma hora.
4. **Corra o comando na máquina,** numa sessão com terminal (por exemplo, `ssh -t`). O instalador
   pergunta cinco coisas, uma de cada vez, e explica cada uma antes de perguntar:
   1. instalar o *Docker* do repositório oficial;
   2. passar o SSH verdadeiro para a porta nova;
   3. levantar o honeypot;
   4. instalar o agente Wazuh pela rede privada (VPN);
   5. mandar o agente ler os registos do honeypot.

   No fim escreve um evento de teste, que prova que o caminho até ao gestor funciona.

   ```{video} 525-instalar-um-honeypot
   ```

   ```{figure} /_static/img/525-instalar-um-honeypot/06.jpg
   :alt: Proteger > SOC > Honeypots > Instalar um honeypot: o comando gerado e as cinco perguntas

   Proteger > SOC > Honeypots > Instalar um honeypot: o comando gerado e as cinco perguntas.
   ```

   ```{figure} /_static/img/525-instalar-um-honeypot/13.jpg
   :alt: O instalador, no terminal da máquina: «Conseguiu entrar pela porta nova?»

   O instalador, no terminal da máquina: «Conseguiu entrar pela porta nova?».
   ```

   ```{figure} /_static/img/525-instalar-um-honeypot/19.jpg
   :alt: O resumo do instalador

   O resumo do instalador.
   ```

5. **Confirme.** Passados alguns minutos, a lista mostra o agente **Ligado** e a hora do
   **autoteste**. Em **Opções** pode mudar os dias de bloqueio, ou passar a bloquear também as
   sondagens.

   ```{figure} /_static/img/525-instalar-um-honeypot/20.jpg
   :alt: Proteger > SOC > Honeypots: o honeypot ligado, com a hora do último autoteste

   Proteger > SOC > Honeypots: o honeypot ligado, com a hora do último autoteste.
   ```

## Regras importantes e o porquê de existirem

**O SecVision nunca instala nada sozinho.** Gera um comando que expira ao fim de uma hora, e o
instalador pede autorização para cada passo, com «não» como resposta por omissão. Sem uma pessoa ao
terminal, recusa-se a correr. Um honeypot muda muito a máquina e abre portas à Internet, e isso tem
de ser uma decisão de quem a administra, tomada passo a passo.

**Uma máquina dedicada, nunca um servidor de produção.** O honeypot atrai ataques de propósito. Num
servidor com dados reais, abria a porta a quem devia denunciar. Por isso o instalador recusa correr
num gestor Wazuh e no servidor do SecVision.

**O SSH verdadeiro só sai da porta 22 depois de confirmar.** Os atacantes procuram SSH na 22. Para o
SSH falso ficar lá, o verdadeiro passa para outra porta. O instalador põe-no a escutar nas duas e
pede-lhe que abra outra sessão pela porta nova. Só fecha a 22 quando disser que conseguiu entrar.
Assim nunca fica trancado fora da máquina. Se disser que não, o SSH falso fica na 2222 e o resto
continua.

**Um endereço da whitelist não é bloqueado: fica um aviso.** Se um endereço da casa, ou de um sistema
do catálogo, ataca um honeypot, bloqueá-lo na firewall podia cortar um serviço da própria
organização. Também pode querer dizer que essa máquina foi comprometida. As duas hipóteses pedem uma
pessoa, por isso o aviso aparece em **Inteligência** > **IOC** > **Whitelist** e na pastilha da barra
de cima.

**Os endereços privados e reservados nunca se bloqueiam.** Bloquear um `10.x` ou um `192.168.x` na
firewall podia cortar a rede interna. Um ataque vindo de dentro é um caso para a resposta a
incidentes, e não uma linha da lista de IoC.

**Um IP que alguém retirou da lista não volta pelo mesmo honeypot.** Se uma pessoa decidiu que aquele
endereço não devia ser bloqueado, o honeypot não a desautoriza no ciclo seguinte. O fim natural do
prazo não conta como retirar: se o endereço voltar a atacar depois de expirar, volta a ser bloqueado.

**As sondagens não se bloqueiam por omissão.** Ligar a uma porta e ler o cartão de visita é o que
fazem os motores de busca e os projetos que medem a Internet. Bloqueá-los a todos enchia a lista de
IoC sem ganho. Ligue a opção só num honeypot onde nem isso devia acontecer, por exemplo um que esteja
numa rede interna.

**Nada do que o atacante escreve sai da máquina.** A IA do honeypot corre na própria máquina. O
honeypot não denuncia endereços a plataformas externas e não descarrega o malware que o atacante tenta
trazer: regista só o endereço de onde o tentou trazer.

**Para desfazer,** corra `sudo bash /opt/secvision-honeypot/honeypot-instalar.sh --remover`. O
instalador pergunta antes de parar os contentores e antes de tirar a leitura do agente. Os registos,
o *Docker* e o agente ficam. O SSH também não volta sozinho para a 22, porque isso deixava a máquina
sem SSH falso e com o verdadeiro exposto de novo. O guia do administrador explica como o voltar à 22.

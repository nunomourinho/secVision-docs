# Vigia Web: o que conta como prova

```{video} 367-a-vigia-web-o-que-conta-como-prova
```

Ver primeiro {doc}`web-watch`, com o circuito principal da Vigia Web.

## O que é e porque interessa

O mesmo pedido não diz o mesmo em todos os servidores. `GET /wp-login.php` num sítio feito em WordPress é um funcionário a entrar; num servidor que não tem WordPress é um programa à procura de uma falha. E como a Vigia Web bloqueia em **toda a rede**, um pedido mal interpretado num servidor cortava um visitante legítimo em todos.

Por isso cada servidor tem um **perfil** — o que serve e o que lá é normal — e cada padrão de deteção diz **onde conta como prova**.

## Como funciona na prática

Imagina dois servidores do Instituto Politécnico de Vila Nova:

- o **www**, o sítio principal, feito em WordPress — lá, pedir `/wp-login.php` é o dia a dia dos funcionários;
- o **eventos**, uma cópia estática do sítio dos eventos, sem PHP nem WordPress — lá, ninguém tem razão nenhuma para pedir essa página.

1. Declara-se o **eventos** como **honeypot** (um servidor-isco: nada além do seu sítio é legítimo) e o **www** como **normal, serve WordPress**.
2. Um endereço pede `/wp-login.php` ao **eventos**. Num honeypot, conta como prova: o padrão propõe-no.
3. Confirmado, fica bloqueado em toda a rede — incluindo no **www**, onde já não poderá tentar a sorte.
4. O mesmo pedido feito ao **www** por um funcionário não conta: lá, o WordPress é servido.

### Onde conta como prova

| O padrão é… | Honeypot | Normal que **não** serve a tecnologia | Normal que a serve | Sem perfil |
|---|---|---|---|---|
| **universal** (`.env`, `.git/`, cópias da base de dados, `wp-config`, routers, câmaras…) | conta | conta | conta | conta |
| **de uma tecnologia** (WordPress, PHP, Nextcloud, phpMyAdmin, Joomla, Drupal, Apache, Tomcat, IIS, CGI) | conta | conta | não conta | não conta |
| **só no honeypot X** | conta **só no X**, e só enquanto for honeypot | não conta | não conta | não conta |
| **só no servidor X** (um ou mais) | conta **só nos servidores escolhidos**, seja qual for o papel | idem | idem | idem |
| **em qualquer honeypot** | conta em todos os honeypots, os de hoje e os que vierem a ser | não conta | não conta | não conta |
| **varrimento** | conta | não conta | não conta | não conta |

### Os tipos de padrão

| Tipo | Apanha |
|---|---|
| **um pedido** | o método e o caminho (*é exatamente*, *começa por*, *contém*, *acaba em*), opcionalmente os códigos de resposta e o tamanho da linha de log |
| **user agent** | o cliente que o pedido declara, sem distinguir maiúsculas — por exemplo `artex-enrich/` (o ARTEX), `sqlmap`, `Nikto`. O sistema sugere-os quando aparecem nos alertas. Um que apanhe um navegador ou um cliente comum (`python-requests`) só é aceite num honeypot |
| **uma regra do Wazuh** | os alertas de uma regra (31103 injeção de SQL, 31106 ataque com resposta 200…); os IPs desses alertas passam a ser propostos |
| **varrimento num honeypot** | o IP que pede a um honeypot 5 ou mais caminhos diferentes com erro (o número é configurável). A página de entrada e os pedidos que qualquer motor de busca faz (`robots.txt`, `favicon.ico`, `sitemap.xml`…) não contam |

**Só no servidor X.** Em **Onde conta como prova**, os primeiros da lista são os servidores onde o pedido foi detetado. Conta sempre nesses servidores, qualquer que seja o papel, e em nenhum outro. **+ padrão de deteção** num pedido visto num só servidor já vem assim preenchido. **+ acrescentar servidor** junta outros servidores ao mesmo padrão («só nos servidores X, Y»), e o × tira-os. Serve, por exemplo, para uma página legítima noutros servidores que, pedida ao honeypot, é um scan — `/start.php`: só é bloqueado quem a pediu ao honeypot, e o bloqueio vale para a rede toda.

## Como usar (passo a passo)

**Acesso:** **Detetar** > **IOC & Intelligence** > **Indicadores de Compromisso**, separador **Vigia Web**, sub-separadores **Servidores** e **Padrões de deteção** (operador). Ver primeiro {doc}`web-watch`, com o circuito principal.

### 1. O perfil dos servidores — sub-separador «Servidores»

Cada servidor que aparece nos alertas mostra os pedidos por tecnologia que lá se viram. Um servidor **sem perfil** avisa quantos pedidos de tecnologia ficam por contar. **Declarar perfil** permite escolher:

- **honeypot** — um servidor onde nada além do seu sítio é legítimo (um clone estático, por exemplo). Todos os padrões contam, incluindo o varrimento;
- **normal**, com as tecnologias que serve. Declarar WordPress, Nextcloud, phpMyAdmin, Joomla ou Drupal implica PHP, que aparece marcado como *(implícito)*;
- **sem perfil** — o estado inicial. Só contam os padrões universais: a plataforma não sabe ainda o que lá é normal, e não arrisca.

Uma **nota** opcional diz porquê, para quem vier depois. Declarar ou mudar um perfil não reescreve nada: as propostas recalculam-se logo, e um IP já na lista fica lá. Se um servidor deixar de ser honeypot, os padrões «só no honeypot X» deixam de contar em lado nenhum, e o ecrã avisa ao gravar o perfil.

Quando a prova veio de um honeypot, a descrição na lista de IoC di-lo: «detetado em *servidor* (honeypot)». As descrições escritas antes desta versão dizem «(servidor isco)», o nome anterior.

### 2. As sugestões do sistema — sub-separador «Padrões de deteção»

No topo, as **sugestões do sistema**:

- **assinaturas conhecidas** de scanners e ataques que apareceram nos alertas dos servidores onde contam, cada uma com o porquê e exemplos;
- pedidos **frequentes num honeypot** (o mesmo pedido feito por 5 ou mais IPs) — só dos honeypots: num servidor normal, um erro frequente é muitas vezes uma ligação partida, não um ataque;
- o **varrimento**, logo que há um honeypot.

Cada cartão diz o que o padrão faria aceite tal como está (ação, dias na lista, modo e onde conta). **Aceitar…** abre o padrão já preenchido, para escolher onde conta, a ação, os dias e o modo, e pré-visualizar antes de gravar. **Dispensar** tira a sugestão. Uma sugestão contida num caminho que foi marcado como legítimo em **Pedidos entregues** mostra «provável falso positivo».

### 3. A pré-visualização diz o que fica de fora

**Pré-visualizar** mostra os IPs e os pedidos que o padrão apanharia e em que servidores, e também que servidores ficaram de fora e porquê («sem perfil», «serve WordPress», «não é um dos servidores escolhidos»). Um padrão largo não é recusado: mostra os avisos (por exemplo, um navegador comum fora de um honeypot, ou `GET /`), e grava-se se quem o grava os aceitar. As listas que decidem esses avisos editam-se em **Recolha de alertas** > **O que conta como largo demais** (administrador).

### 4. A lista dos padrões

Por baixo das sugestões, os padrões, com quantos IPs apanham e quantos estão na lista, e os **filtros**: nome ou descrição, endereço IP (mostra os padrões que o apanham e os que já o puseram na lista), servidor, dias na lista, modo, ação e estado. A lista tem páginas de 50; marcar padrões abre as **ações em massa** — ver {doc}`web-watch-review`.

## Em imagens

Fotogramas do vídeo, pela ordem do trabalho.

```{figure} /_static/img/367-a-vigia-web-o-que-conta-como-prova/01.jpg
:alt: Vigia Web > Servidores

**Vigia Web > Servidores** — Em Servidores, cada servidor que aparece nos alertas, com os pedidos por tecnologia que lá se viram.
```

```{figure} /_static/img/367-a-vigia-web-o-que-conta-como-prova/02.jpg
:alt: Declarar perfil · honeypot

**Declarar perfil · honeypot** — O servidor eventos é um clone estático do sítio dos eventos do Instituto: não tem formulários nem PHP.
```

```{figure} /_static/img/367-a-vigia-web-o-que-conta-como-prova/03.jpg
:alt: Declarar perfil · normal

**Declarar perfil · normal** — O servidor www é o sítio do Instituto, feito em WordPress.
```

```{figure} /_static/img/367-a-vigia-web-o-que-conta-como-prova/04.jpg
:alt: Padrões de deteção > Sugestões do sistema

**Padrões de deteção > Sugestões do sistema** — Em Padrões de deteção, no topo, as sugestões do sistema: assinaturas conhecidas de scanners e de ataques que apareceram nos alertas, cada uma com o porquê, e o que faria se fosse aceite tal como está.
```

```{figure} /_static/img/367-a-vigia-web-o-que-conta-como-prova/05.jpg
:alt: Um padrão de tecnologia · phpMyAdmin

**Um padrão de tecnologia · phpMyAdmin** — A sugestão do phpMyAdmin, a ferramenta de administração de bases de dados, é de tecnologia: só conta onde não é servida.
```

```{figure} /_static/img/367-a-vigia-web-o-que-conta-como-prova/06.jpg
:alt: Um padrão por user agent

**Um padrão por user agent** — Alguns programas identificam-se no próprio pedido, no user agent.
```

```{figure} /_static/img/367-a-vigia-web-o-que-conta-como-prova/07.jpg
:alt: Só no servidor onde foi visto

**Só no servidor onde foi visto** — A página /start.php existe em muitos sítios legítimos.
```

```{figure} /_static/img/367-a-vigia-web-o-que-conta-como-prova/08.jpg
:alt: Novo padrão de deteção · varrimento num honeypot

**Novo padrão de deteção · varrimento num honeypot** — Por fim, o varrimento: um padrão especial, que propõe o endereço que pede ao honeypot cinco ou mais caminhos diferentes com erro.
```

## Regras importantes e o porquê

- **Um servidor sem perfil só deixa contar os padrões universais.** É como todos começam: a plataforma ainda não sabe o que lá é normal, e prefere deixar passar a bloquear visitantes legítimos. O ecrã avisa quantos pedidos de tecnologia ficam por contar, para se saber o que se perde.
- **Um padrão de tecnologia só conta onde ela não é servida.** Onde o WordPress existe, pedi-lo é uso normal, não prova.
- **O varrimento só conta num honeypot.** Num sítio verdadeiro, um visitante curioso ou um motor de busca também pede muitos caminhos diferentes. A página de entrada e o que qualquer motor de busca pede (`robots.txt`, `favicon.ico`…) nunca contam.
- **Os pedidos frequentes só se sugerem a partir de honeypots.** Num servidor normal, um erro frequente é muitas vezes uma ligação partida, não um ataque.
- **Um user agent comum (um navegador, `python-requests`) só é aceite num honeypot.** Fora dele apanharia pessoas reais.
- **Declarar implica PHP quando a tecnologia o usa.** WordPress, Nextcloud, phpMyAdmin, Joomla e Drupal são escritos em PHP: quem os serve serve PHP, e esquecê-lo faria contar como ataque o que é uso normal.
- **Declarar ou mudar um perfil não reescreve nada.** As propostas recalculam-se logo, e um IP já na lista fica lá: decisões tomadas não se desfazem por mudar uma etiqueta.
- **Deixar de ser honeypot avisa ao gravar.** Os padrões «só no honeypot X» deixam de contar em lado nenhum, e isso tem de ser uma escolha consciente.
- **A nota do perfil diz porquê, para quem vier depois.** Daqui a um ano, ninguém se lembrará de porque o eventos era honeypot.
- **A pré-visualização diz que servidores ficaram de fora, e porquê.** Um padrão que não conta onde se esperava é quase sempre um perfil por declarar.

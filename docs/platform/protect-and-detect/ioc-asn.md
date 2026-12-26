# Organizações (ASN)

```{video} 370-organizacoes-por-asn
```

## O que é e porque interessa

As organizações que varrem a Internet usam centenas de endereços, e vão-nos trocando. Bloqueá-los um a um, à medida que aparecem na Vigia Web, nunca acaba: quando se bloqueia um, já outro está a bater à porta.

O separador **Organizações (ASN)** bloqueia a organização inteira de uma vez, pelas redes que ela própria anuncia na Internet, e mantém essa lista em dia sozinho.

## Como funciona na prática

Na Internet, cada organização anuncia as suas redes sob um **número de sistema autónomo (ASN)**. É como o código de uma empresa no registo comercial: as redes mudam, o código fica. A Censys, uma empresa que varre a Internet inteira todos os dias, é o **AS398324**, e tem mais dois.

Imagina que a equipa do Instituto Politécnico de Vila Nova decide que não quer ser varrida pela Censys.

1. Em vez de bloquear endereços soltos, escreve «censys» e carrega em **Procurar**: aparecem os três ASN, com o titular de cada um.
2. Confirma pelo titular e escolhe-os. **Pré-visualizar** pergunta ao **RIPEstat**, um serviço público do RIPE NCC, que prefixos cada ASN anuncia, e mostra o estado de cada um.
3. **Importar** põe os prefixos na lista de IoC como gamas — e a firewall passa a cortá-los.
4. Todos os dias às 05:50 a plataforma pergunta outra vez. Se a Censys anunciar uma rede nova, ela entra sozinha; se deixar de anunciar uma, essa expira.

## Como usar (passo a passo)

**Acesso:** **Detetar** > **IOC & Intelligence** > **Indicadores de Compromisso**, separador **Organizações (ASN)** (operador).

### 1. O que entra

O número do ASN (`398324` ou `AS398324`) **ou o nome da organização** (`censys`). A lista de prefixos e a pesquisa vêm do **RIPEstat**, um serviço público do RIPE NCC, sem chave: o servidor precisa de saída para `stat.ripe.net`. Na instalação de teste a consulta é recusada, como todas as que saem para serviços externos.

### 2. Passo a passo

0. **Procurar pelo nome**, quando não se sabe o número — escreve-se parte do nome (pelo menos três letras) e carrega-se em **Procurar**. Aparecem os ASN cujo nome registado contém esse texto, com o titular e a marca *já registado* nos que já lá estão. **Nenhum vem escolhido**: a pesquisa compara texto, e um nome genérico traz organizações sem relação — confirme pelo titular. Uma organização tem muitas vezes mais do que um ASN: «censys» devolve três (AS398324, AS398705 e AS398722). Escolhem-se os que interessam e carrega-se em **Pré-visualizar N ASN**.
1. **Pré-visualizar** — mostra o titular do ASN (para confirmar que é a organização certa) e cada prefixo, com o estado e o motivo. Nada é gravado neste passo.
   - **novo** e **já na lista** chegam marcados; nos que já lá estão, só se estende a validade;
   - **largo** (mais de 65 536 endereços, menos de /16) chega **desmarcado**: bloquear uma gama assim é uma decisão;
   - **whitelist / catálogo** (sobrepõe um endereço da whitelist ou de um sistema nosso), **privado**, **emergência** e **IPv6** nunca entram. A lista de IoC e os feeds só publicam gamas IPv4; os prefixos IPv6 são contados e nomeados.
2. Escolher a **ação** (bloquear ou monitorizar) e a **validade**, e **Importar**. A plataforma volta a consultar o RIPEstat: um prefixo que deixou de ser anunciado entretanto não entra, e diz-se. Com vários ASN, a ação e a validade valem para todos; se um falhar, os outros ficam importados.

Os prefixos desmarcados ficam **excluídos**: as atualizações não os trazem de volta («voltar a incluir» desfaz isso). Apagar um prefixo em **Gestão** tem o mesmo efeito.

### 3. A lista mantém-se sozinha

Todos os dias às 05:50 (ou com **Atualizar**), cada ASN ativo é consultado de novo: os prefixos que continuam anunciados ficam com a validade renovada, e os novos que passam as regras entram. Um prefixo largo novo fica **à espera** de decisão, sem entrar. Um prefixo que o ASN deixou de anunciar deixa de ser renovado e **expira sozinho** no fim da validade; **Desativar** o ASN faz o mesmo a todos. Se o RIPEstat estiver em baixo, nada desaparece: o erro fica na lista e os prefixos mantêm a validade que tinham.

### 4. O que sai

Os prefixos entram na lista de IoC como gamas `cidr` — e por isso nos feeds da firewall —, cada um com a nota *Prefixo anunciado pelo AS398324 (CENSYS-ARIN-01), segundo o RIPEstat, visto a …*, que se vê em **Gestão** com o filtro **Origem: ASN**.

## Em imagens

Fotogramas do vídeo, pela ordem do trabalho.

```{figure} /_static/img/370-organizacoes-por-asn/01.jpg
:alt: Detetar > IOC & Intelligence > Indicadores de Compromisso > Organizações (ASN)

**Detetar > IOC & Intelligence > Indicadores de Compromisso > Organizações (ASN)** — No separador Organizações, ASN, indica-se o número do ASN, ou o nome da organização.
```

```{figure} /_static/img/370-organizacoes-por-asn/02.jpg
:alt: Procurar · recusado na instância de teste

**Procurar · recusado na instância de teste** — Procurar pelo nome devolve os ASN cujo nome contém esse texto, com o titular, e nenhum vem escolhido: um nome genérico traz organizações sem relação, e confirma-se pelo titular.
```

```{figure} /_static/img/370-organizacoes-por-asn/03.jpg
:alt: ASN registados

**ASN registados** — Em ASN registados, cada organização, com a ação, a validade e quantos prefixos estão na lista.
```

```{figure} /_static/img/370-organizacoes-por-asn/04.jpg
:alt: Gestão · Origem ASN

**Gestão · Origem ASN** — Em Gestão, o filtro Origem ASN mostra os prefixos, como gamas, cada um com a nota de onde veio: o ASN, o titular, o RIPEstat e a data.
```

## Regras importantes e o porquê

- **Procurar pelo nome não escolhe nada.** A pesquisa compara texto, e um nome genérico traz organizações sem relação nenhuma. Confirma-se pelo titular.
- **Nada entra sem pré-visualização.** Bloquear redes inteiras é uma decisão grande, e a pré-visualização mostra exatamente que prefixos e com que estado.
- **Um prefixo largo (mais de 65 536 endereços) chega desmarcado.** Bloquear uma gama assim é uma decisão que alguém tem de tomar de olhos abertos. Nas atualizações diárias, um prefixo largo novo fica à espera, sem entrar.
- **Um prefixo que toque a whitelist ou o catálogo nunca entra; nem um privado ou de emergência.** Bloqueá-lo cortava um parceiro ou um sistema da própria casa.
- **Importar volta a consultar o RIPEstat.** Um prefixo que deixou de ser anunciado entre a pré-visualização e a importação não entra: a decisão é tomada sobre o que é verdade naquele momento.
- **O que deixa de ser anunciado expira sozinho.** Essa rede pode ter passado para outro dono, e bloqueá-la para sempre cortava inocentes.
- **Um prefixo desmarcado ou apagado fica excluído.** As atualizações diárias não o trazem de volta: a decisão da pessoa ganha à rotina. **Voltar a incluir** desfaz isso.
- **Com o RIPEstat em baixo, nada desaparece.** Uma falha do serviço não pode abrir a porta: o erro fica à vista, e os prefixos mantêm a validade que tinham.
- **Só gamas IPv4.** A lista de IoC e os feeds só publicam IPv4; os prefixos IPv6 são contados e nomeados, para se saber o que fica de fora.
- **Um ASN não é tudo o que a organização usa.** Os endereços que ela aluga em clouds de terceiros (AWS, Azure, Google) estão no ASN da cloud, e bloqueá-lo levaria consigo serviços legítimos.
- **Na instalação de teste, a consulta ao RIPEstat é recusada**, como todas as que saem para serviços externos: a instância de teste não fala com o mundo.

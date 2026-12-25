# Feeds: atualizar, verificar e consultar

Três novidades dos **Feeds de Segurança**: pedir uma leitura e vê-la avançar feed a feed; passar a barreira anti-bot de um site num navegador do servidor, ou colar o RSS à mão; e, antes de escrever um relatório, perguntar se a tecnologia de um alerta existe na organização — sem gravar nada.

```{video} 373-os-feeds-ler-verificar-e-consultar
```

Ver primeiro {doc}`security-feeds`.

## Acesso

**Detetar** > **IOC & Intelligence** > **Feeds de Segurança**.


## Atualizar

Os feeds são lidos sozinhos com a frequência que o administrador escolhe; quem é **operador** ou **admin** pode pedir uma leitura já, em **Atualizar feeds**. Enquanto corre, a página mostra a barra de progresso, o feed que está a ler e, feed a feed, quantos artigos novos trouxe ou o erro que deu — um feed que falha não pára os outros. Só corre uma leitura de cada vez: se alguém (ou o agendamento) já a pediu, o botão fica desligado e vê-se o progresso dessa. No fim a lista recarrega e fica a linha **Última actualização**, com os artigos novos e os feeds com erro (clique para ver qual e porquê). O visualizador vê o progresso e essa linha, sem o botão. O pedido fica na trilha de auditoria (`feed.atualizacao_pedida`).

## Verificação necessária

Alguns sites protegem-se com uma barreira anti-bot — os **Eventos** e as **Notícias** do CNCS estão atrás da DiamWall — e só deixam passar depois de uma pessoa resolver uma verificação (um clique num mosaico animado, ou arrastar pedras para o espaço vazio). Esses feeds não aparecem como erro: aparecem à parte, com «N feeds pedem verificação» e o botão **Resolver verificação** (operador ou admin).

O botão abre uma janela com o ecrã de um navegador que corre **no servidor**, não no seu: a barreira decide pela rede e pelo navegador de quem pede, e quem pede os feeds é o servidor. É um ambiente de trabalho remoto: um Chromium normal, que mexe com o rato e o teclado, e que só consegue chegar ao site do feed.

1. Resolva a verificação.
2. Quando o site deixar passar (vê o RSS em vez do desafio), carregue em **Já passei**.
3. A janela diz quantos artigos entraram em cada feed do mesmo site, e a **passagem** fica guardada (cifrada) para as leituras seguintes, as agendadas incluídas, enquanto o site a aceitar. Quando deixar de aceitar, o feed volta a pedir verificação.

Se carregar em **Já passei** antes de o site deixar passar, a janela diz-lho e o navegador volta a abrir onde estava. Só corre uma verificação de cada vez; fecha-se ao fim de 10 minutos, ou cerca de 20 segundos depois de fechar o separador. **O navegador do servidor só existe enquanto a janela está aberta**: ao fechá-la (ou ao passar), é fechado, e a memória que ocupava — cerca de 420 MB — volta ao servidor. Abrir e resolver ficam na trilha (`feed.verificacao_aberta`, `feed.verificacao_resolvida`).

- Se a barreira disser que o acesso está bloqueado, sem nada em que clicar, o site recusa o endereço do servidor, e só o responsável pelo site o pode autorizar: use **Colar o RSS**.
- Se a janela disser que o navegador do servidor não está disponível, falta o Chromium, o ecrã virtual (Xvfb) ou o servidor de VNC (x11vnc): o `update.sh` instala-os.
- Na instância de teste, a verificação é recusada.

## Colar o RSS à mão

Quando o servidor não consegue ler um feed — a verificação no servidor não passa, ou o feed dá erro —, ao lado do feed aparece também **Colar o RSS** (operador ou admin; nos feeds com erro, abra primeiro a lista dos erros).

1. A janela mostra o link do feed: abra-o no **seu** navegador e resolva a verificação, se aparecer.
2. Veja o código-fonte (**Ctrl+U**), selecione tudo (**Ctrl+A**), copie (**Ctrl+C**) e cole na caixa.
3. **Pré-visualizar** diz quantos artigos reconheceu, quantos são novos e quantos já existiam, e não grava nada.
4. **Importar** grava só os novos, sem duplicar.

Artigos cujo link aponta para outro site ficam de fora e são contados, para um RSS colado no feed errado não ir parar a outro canal. Se colar a página de verificação em vez do feed, a janela diz-lho. A importação fica na trilha (`feed.importacao_manual`); a data da **Última actualização** não muda, porque não foi uma leitura do servidor.

## Que ativos podem ser afetados?

Antes de escrever um relatório, o botão da lupa (ao lado de **Adicionar a um relatório**) responde se a tecnologia anunciada existe na organização. **É só uma consulta: nada do que se procura fica guardado** — nem a pesquisa, nem os resultados, nem nenhuma associação. Tem os mesmos três separadores do relatório:

- **Por nome / IP** — procura no catálogo de segurança pelo nome, tipo, descrição ou IP.
- **Por software / CVE** — procura nos agentes Wazuh. Os CVE que o artigo cita já vêm preenchidos (no máximo 20; se houver mais, diz quantos ficaram de fora); sem CVE, escreva o software e a versão. Agentes que não pertencem a nenhum sistema do catálogo são nomeados, mas ligá-los faz-se no **Catálogo de Segurança**.
- **Por exposição (Shodan/Censys)** — só operador ou admin. **Correspondência local** procura a tecnologia nos varrimentos InternetDB já feitos às gamas públicas, não gasta nada e diz o que esse motor não vê; **Abrir no shodan.io** e **Abrir no Censys** abrem a pesquisa no site, com a sua sessão. A pesquisa pela API paga não está aqui: faça-a no separador do relatório.

No rodapé fica quantos sistemas do catálogo o separador encontrou, e dois caminhos: **Adicionar a um relatório**, ou **Arquivar — tecnologia não presente**, que abre o arquivo com esse motivo já escolhido e o que consultou escrito no complemento. Na trilha de auditoria fica apenas que houve uma consulta de exposição (`shodan.consulta`) e quantos resultados deu — sem endereços.

## Em imagens

Fotogramas do vídeo, pela ordem do trabalho.

```{figure} /_static/img/373-os-feeds-ler-verificar-e-consultar/01.jpg
:alt: Detetar > IOC & Intelligence > Feeds de Segurança · Atualizar feeds

**Detetar > IOC & Intelligence > Feeds de Segurança · Atualizar feeds** — Os feeds são lidos sozinhos, com a frequência que o administrador escolhe.
```

```{figure} /_static/img/373-os-feeds-ler-verificar-e-consultar/02.jpg
:alt: O feed com erro · Colar o RSS

**O feed com erro · Colar o RSS** — Aqui, o feed do CERT.PT aparece à parte, protegido pela barreira, com Resolver verificação e, ao lado, Colar o RSS, para quando o servidor não consegue ler o feed.
```

```{figure} /_static/img/373-os-feeds-ler-verificar-e-consultar/03.jpg
:alt: Que ativos podem ser afetados?

**Que ativos podem ser afetados?** — Este alerta da CISA junta quatro vulnerabilidades exploradas.
```

```{figure} /_static/img/373-os-feeds-ler-verificar-e-consultar/04.jpg
:alt: Por exposição (Shodan/Censys)

**Por exposição (Shodan/Censys)** — Por exposição procura a tecnologia nos endereços públicos do Instituto: a correspondência local, nos varrimentos já feitos, sem gastar nada, ou a pesquisa aberta no Shodan ou no Censys, com a sessão de cada pessoa.
```

## Resumo

- **Atualizar feeds** com progresso, feed a feed; um feed com erro não pára os outros.
- A verificação anti-bot resolve-se num navegador do servidor, que só existe enquanto a janela está aberta; em alternativa, cola-se o RSS.
- **Que ativos podem ser afetados?** consulta sem gravar, por nome, por CVE e por exposição, com o Shodan e o Censys.
- Os feeds de notificação: um artigo novo num feed escolhido pode chegar ao telemóvel — ver {doc}`notifications`.

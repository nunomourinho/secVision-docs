# Indicadores de compromisso (IOC)

Os indicadores de compromisso (endereços IP, gamas e domínios maliciosos) bloqueados ou monitorizados pela organização e os ficheiros consultados pelas firewalls e pelo SIEM.

```{video} 356-indicadores-de-compromisso
```

```{note}
**O que mudou desde esta gravação.** O vídeo mostra cinco separadores. Desde dezembro de 2026 há oito: **Atividade na firewall** ({doc}`firewall-activity`), **Vigia Web** ({doc}`web-watch`) e **Organizações (ASN)** ({doc}`ioc-asn`) juntaram-se aos cinco de sempre. A **Gestão** ganhou o filtro de origem **Vigia Web** e **ASN**, abre filtrada em **Estado: Ativo** e mostra a hora de inserção; a **Whitelist** recebe os alertas dos pedidos da API; e as **Configurações** têm o tempo de bloqueio por omissão em duas zonas e os **clientes da API** ({doc}`ioc-api`).
```

## Acesso

**Detetar** > **IOC & Intelligence** > **Indicadores de Compromisso**

```{figure} /_static/capturas/ioc/menu.jpg
:alt: Menu lateral: Detetar > IOC & Intelligence > Indicadores de Compromisso

Caminho de acesso no menu lateral. Os números indicam a ordem dos cliques.
```

## Finalidade

Os indicadores podem ter diversas origens: um boletim do CERT.PT, um relatório de incidente ou o MISP. Este ecrã responde ao controlo 5.7 da ISO/IEC 27001 (inteligência de ameaças). Os indicadores devem chegar às firewalls e ao SIEM, com validade definida, e nunca devem bloquear um sistema da própria organização.

## Separadores

```{figure} /_static/capturas/ioc/separadores-1.jpg
:alt: Os cinco separadores do ecrã, cada um uma tarefa diferente

Os cinco separadores do ecrã, cada um com uma função distinta.
```

No ecrã, encontra os seguintes separadores:

1. **Importar:** Introdução de indicadores.
2. **Gestão:** Lista dos indicadores ativos.
3. **Feeds:** Ficheiros publicados para as firewalls e o SIEM.
4. **Atividade na firewall:** O que a firewall fez com a lista, a partir dos logs do FortiAnalyzer — ver {doc}`firewall-activity`.
5. **Vigia Web:** Os ataques aos servidores web, dos alertas do Wazuh à lista de bloqueio — ver {doc}`web-watch`.
6. **Organizações (ASN):** Os prefixos de uma organização inteira, a partir do seu ASN — ver {doc}`ioc-asn`.
7. **Whitelist:** Endereços e domínios que nunca devem ser bloqueados.
8. **Configurações:** Prazos, endereço base e clientes da API.

## Importar

```{figure} /_static/capturas/ioc/importar-1.jpg
:alt: O separador Importar: os formatos, a descrição e os indicadores

O separador **Importar**: formatos, descrição e indicadores.
```

No ecrã, encontra os seguintes elementos:

1. **Formatos aceites:** CSV (`valor,ação`), formato de relatório (linhas com traço de um boletim) e lista simples.
2. **Descrição:** Campo obrigatório que identifica a origem dos indicadores.
3. Botão **Importar ficheiro:** Carrega um ficheiro `.csv` ou `.txt`.
4. **Indicadores:** Campo para colar a lista.

**Como importar:** Cole a lista ou carregue um ficheiro, preencha a descrição e confirme. Os valores podem estar em formato *defanged*, como `site[.]perigoso[.]pt`, habitual nos boletins; a plataforma repõe os pontos. As ações válidas são `bloquear` e `monitorizar`; numa lista sem ação, a plataforma solicita a sua indicação.

**A tabela da FortiGuard.** A importação aceita também a tabela «Indicators of Compromise» de um alerta *Outbreak* da FortiGuard: copia-se a página inteira e cola-se. Entram só as linhas de IP e de domínio em estado ativo, e a ação é pedida no fim. As linhas de URL, de correio eletrónico e de ficheiros, e os indicadores inativos, aparecem no resultado como não importados, com o motivo. Uma linha cujo valor não tem forma de IP, de gama ou de domínio é recusada, nunca gravada.

A validade de cada importação corresponde ao prazo padrão (definido em **Configurações**) e pode ser alterada no momento da importação. A reimportação não gera duplicados: um indicador com a mesma ação é atualizado.

```{figure} /_static/capturas/ioc/emergencia-1.jpg
:alt: O Bloqueio de Emergência, mais abaixo no mesmo separador

O **Bloqueio de Emergência**, no mesmo separador.
```

1. **Bloqueio de Emergência:** Destinado a incidentes em curso, como um C2 confirmado.
2. **Indicadores de emergência:** Registados como **permanentes**, sem validade, até ao desbloqueio manual.
3. **Bloquear também na firewall de cada servidor:** Corta o endereço dentro da própria rede, mesmo que seja interno. Veja [a lista de emergência](../../wazuh/active-response.md#a-lista-de-emergência-bloquear-uma-máquina-da-casa).

## Gestão

```{figure} /_static/capturas/ioc/gestao-2.jpg
:alt: O separador Gestão: as contagens, os filtros e a lista

O separador **Gestão**: contagens, filtros e lista.
```

No ecrã, encontra os seguintes elementos:

1. **Contagens:** Por tipo e ação; filtram a lista quando selecionadas.
2. **Filtros.**
3. **Seleção em massa:** Permite apagar ou alterar a data de expiração de vários indicadores em simultâneo.
4. **Ações por linha:** O escudo ativa a emergência, o lápis edita e o caixote apaga.

A lista abre filtrada em **Estado: Ativo** — o que os feeds estão a publicar, incluindo o que expira hoje —, e **Limpar** volta a isso; «Todos» escolhe-se no seletor. O filtro **Origem** separa *Manual*, *Resolvido por DNS*, *Emergência*, **Vigia Web** (os postos por um padrão de deteção, marcados *Vigia Web* na linha) e **ASN** (os prefixos de uma organização, marcados com o número). Por baixo do número de cada cartão está de que origem vem; um clique numa origem filtra a lista por ela. A coluna **Inserido em** mostra a data e a hora e, por baixo, quando o indicador foi alterado pela última vez. Apagar ou alterar um IoC chega à firewall em cerca de 30 segundos. Ao apagar um IoC que um padrão da Vigia Web lá pôs, **Sim, e não voltar a propor** impede que os padrões o voltem a pôr.

A lista apresenta a ação, a validade e a origem de cada indicador. A coluna da expiração indica os dias restantes ou, se o indicador já tiver expirado, «há X dias». Os indicadores expirados deixam de constar dos feeds.

## Feeds

```{figure} /_static/capturas/ioc/feeds-2.jpg
:alt: O separador Feeds: o endereço base e um ficheiro por tipo e ação

O separador **Feeds**: endereço base e um ficheiro por tipo e ação.
```

No ecrã, encontra os seguintes elementos:

1. **Endereço base dos feeds.**
2. **Ficheiro de feed:** Cada cartão corresponde a um ficheiro, com os botões **Abrir** e **Copiar URL**.
3. Botão **Copiar URL:** Copia o endereço do ficheiro.

São publicados oito ficheiros de texto, com um valor por linha: os IP e os domínios a bloquear e a monitorizar, as versões resolvidas por DNS e as versões consolidadas. Os ficheiros são gerados diariamente às 2h, ou manualmente, e publicados na porta **8081**, para consulta pelas firewalls, pelo EDR e pelo SIEM.

O botão **Regenerar agora** mostra o progresso real, do clique até ao fim: quantos domínios já foram verificados no DNS e quantos dos oito ficheiros já foram gerados, e os erros que acontecerem (por exemplo, uma geração já em curso). Depois de uma importação grande, é aqui que se confirma que os feeds foram de facto regenerados.

```{important}
**A porta 8081 não exige autenticação:** um equipamento de rede que obtém uma lista não suporta início de sessão. Apenas as firewalls devem ter acesso a esta porta; restrinja o acesso na rede.
```

## Whitelist

```{figure} /_static/capturas/ioc/whitelist-2.jpg
:alt: A whitelist automática, derivada do catálogo de segurança

A whitelist automática, derivada do catálogo de segurança.
```

No ecrã, encontra os seguintes elementos:

1. **Whitelist automática:** IP e domínios dos sistemas do catálogo de segurança e IP resolvidos desses domínios.
2. Botão **Resolver domínios:** Repete de imediato a resolução dos domínios.

A whitelist contém os endereços que nunca devem ser bloqueados, mesmo que constem de um feed.

```{figure} /_static/capturas/ioc/whitelist-manual-1.jpg
:alt: A whitelist manual, mais abaixo

A whitelist manual.
```

1. **Whitelist manual:** Para os restantes casos, como um parceiro ou um serviço na nuvem.
2. **IP ou domínio:** Campo de introdução, acompanhado de uma nota com o motivo.

Quando um indicador importado coincide com a whitelist, a plataforma apresenta um aviso no topo de todos os ecrãs até à decisão. No topo do separador aparecem também os **pedidos da API** (e os padrões da Vigia Web em automático) que tentaram bloquear um endereço da whitelist: um operador lê-os, decide e marca-os como vistos, com uma nota — ver {doc}`ioc-api`.

## Configurações

```{figure} /_static/capturas/ioc/configuracoes-2.jpg
:alt: O separador Configurações

O separador **Configurações**.
```

No ecrã, encontra os seguintes elementos:

1. **Prazo de validade padrão.**
2. **Validade dos IP resolvidos por DNS.**
3. **URL base dos feeds.**

O **tempo de bloqueio por omissão** tem duas zonas: a dos padrões novos da Vigia Web (60 dias; só o administrador o muda) e a dos restantes endereços importados à mão. Para o administrador há ainda os **clientes da API** ({doc}`ioc-api`).

## Resumo

- A importação aceita qualquer origem, incluindo o formato *defanged* dos boletins.
- Os indicadores ativos são publicados em ficheiros de texto na porta 8081, para as firewalls e o SIEM.
- A whitelist impede o bloqueio indevido dos sistemas da própria organização.
- Ver também {doc}`detection-and-threats` e {doc}`/platform/administration/misp`.

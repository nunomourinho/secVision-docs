# Redes por VLAN e segregação

```{video} 375-redes-por-vlan
```

## O que é e porque interessa

Separar a rede em partes — servidores, postos de trabalho, interfaces de gestão, salas de aula — impede que um posto comprometido chegue diretamente aos servidores. Mas só se protege o que se sabe onde está, e é exatamente isso que um auditor pergunta.

A vista **Por VLAN** do Inventário de Redes mostra em que rede está cada equipamento do Catálogo de Segurança, aponta o que não bate certo e gera o **relatório Word de segregação**, que serve de evidência.

## Como funciona na prática

Uma **VLAN** (rede local virtual) é uma rede separada dentro dos mesmos comutadores — como andares diferentes do mesmo edifício, cada um com a sua porta. No Instituto Politécnico de Vila Nova, os servidores, os postos, as interfaces de gestão e as salas de aula estão em VLAN diferentes.

Imagina que vem aí a auditoria ao controlo 8.22 da ISO/IEC 27001, a segregação de redes.

1. A técnica abre **Por VLAN** e vê, VLAN a VLAN, que equipamentos estão em cada rede, com o nível e o estado de cada um.
2. No fim da lista, **Sem IP registado** aponta a impressora da Reprografia: ninguém registou o endereço dela, por isso não se sabe em que rede está.
3. A técnica completa a ficha da impressora no catálogo.
4. **Relatório Word** gera o documento de segregação, com o diagrama, que vai para o auditor como evidência.

## Como usar (passo a passo)

**Acesso:** **Identificar** > **Inventário** > **Inventário de Redes**, botão **Por VLAN** (ao lado de **Tabela**).

### 1. A vista Por VLAN

O inventário aparece em acordeão:

1. **Cada VLAN** abre nas suas redes, com o número de redes e de equipamentos.
2. **Cada rede** abre nos equipamentos do Catálogo de Segurança cujo endereço lá cai. Cada equipamento leva o nível (N1–N4), o estado (**Monitorizado** ou **GAP**) e os endereços nessa rede, e abre o catálogo filtrado por ele.
3. **Expandir tudo** e **Recolher tudo** abrem e fecham todas as VLAN e redes. A pesquisa da página filtra também esta vista.

O endereço de um equipamento vem dos IPs escritos na ficha do sistema e dos ativos importados que lhe estão ligados: é o mesmo critério do filtro **Rede** do catálogo. Um equipamento com endereço em duas redes aparece nas duas (um servidor com uma placa na rede de servidores e outra na rede de gestão). Um equipamento com endereço em duas redes sobrepostas (um /16 e um /24 dentro dele) aparece também nas duas, e a rede di-lo.

### 2. O que não bate certo

No fim da vista há dois grupos à parte:

- **Fora das redes inventariadas** — equipamentos com endereço que não cai em nenhuma rede do inventário. Ou falta a rede, ou o endereço do catálogo está desatualizado.
- **Sem IP registado** — sistemas sem endereço na ficha nem em nenhum ativo importado ligado, de que não se sabe a rede. A ligação **Abrir no catálogo com o filtro «Sem IP registado»** abre o **Catálogo de Segurança** com esse filtro de rede já escolhido (a mesma opção existe no seletor **Rede: Todas** do catálogo), para se completar a ficha de cada um.

### 3. O relatório Word de segregação

O botão **Relatório Word** gera o documento de segregação de redes e equipamentos:

1. um **resumo**, com as VLAN, as redes, os equipamentos e quantos estão em GAP;
2. o **diagrama de segregação** — uma zona por VLAN, uma caixa por rede, uma pastilha por equipamento, verde se monitorizado e vermelha se em GAP;
3. uma tabela por rede, com os equipamentos e os endereços;
4. os equipamentos fora das redes inventariadas;
5. os equipamentos sem IP registado;
6. os pares de redes sobrepostas e o método.

## Em imagens

Fotogramas do vídeo, pela ordem do trabalho.

```{figure} /_static/img/375-redes-por-vlan/01.jpg
:alt: Identificar > Inventário > Inventário de Redes

**Identificar > Inventário > Inventário de Redes** — Em Identificar, Inventário, Inventário de Redes, a tabela mostra as redes inventariadas, com a gama de endereços e a VLAN de cada uma.
```

```{figure} /_static/img/375-redes-por-vlan/02.jpg
:alt: Por VLAN

**Por VLAN** — Cada VLAN abre nas suas redes, e cada rede nos equipamentos do Catálogo de Segurança cujo endereço lá cai.
```

```{figure} /_static/img/375-redes-por-vlan/03.jpg
:alt: Fora das redes inventariadas

**Fora das redes inventariadas** — No fim, Fora das redes inventariadas junta os equipamentos com endereço que não cai em nenhuma rede.
```

```{figure} /_static/img/375-redes-por-vlan/04.jpg
:alt: Sem IP registado

**Sem IP registado** — Depois, Sem IP registado: os sistemas sem endereço na ficha nem em nenhum ativo importado, de que não se sabe a rede.
```

```{figure} /_static/img/375-redes-por-vlan/05.jpg
:alt: Relatório Word

**Relatório Word** — O botão Relatório Word gera o documento de segregação de redes e equipamentos.
```

```{figure} /_static/img/375-redes-por-vlan/06.jpg
:alt: O relatório gerado, aberto no LibreOffice e mostrado em imagem

**O relatório gerado, aberto no LibreOffice e mostrado em imagem** — Abre com um resumo e com o diagrama de segregação: uma zona por VLAN, uma caixa por rede, e uma pastilha por equipamento, verde se monitorizado, vermelha se em GAP.
```

## Regras importantes e o porquê

- **O endereço vem da ficha do sistema e dos ativos importados ligados a ele.** É o mesmo critério do filtro **Rede** do catálogo, para que os dois ecrãs nunca digam coisas diferentes.
- **Um equipamento com endereço em duas redes aparece nas duas.** Está mesmo nas duas — por exemplo, um servidor com uma placa na rede de servidores e outra na de gestão — e é por ele que uma rede pode chegar à outra. Também aparece nas duas quando as redes se sobrepõem, e a rede di-lo.
- **Fora das redes e sem IP aparecem à parte, no fim.** São o que o auditor procura: ou falta a rede no inventário, ou a ficha está errada. Os dois casos pedem correção antes de gerar o relatório.
- **O relatório é tirado do inventário no momento em que se carrega no botão.** É uma fotografia daquele dia, e é assim que serve de evidência.
- **O relatório descreve o que está inventariado.** Não lê a configuração dos comutadores nem as regras de filtragem entre as VLAN: se o inventário estiver errado, o relatório também está.
- **Só endereços IPv4.** As redes inventariadas e os ativos importados são IPv4.
- Ver também {doc}`view-the-estate`, secção «Redes», e {doc}`security-catalogue`.

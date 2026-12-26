# Vários decoders e várias regras

```{video} 523-varios-decoders-e-regras
```

## O que é e porque interessa

Para o Wazuh alertar sobre uma aplicação, tem de saber ler os registos dela. Quando a aplicação escreve o mesmo evento de duas maneiras, ou quando o que interessa é a **repetição** de um evento e não cada um, uma só regra não chega.

Um registo das **Regras de Deteção** pode juntar vários decoders e várias regras, que se aplicam e se removem de uma vez. E o XML que já existe entra com **Colar XML direto**, sem passar pela inteligência artificial.

## Como funciona na prática

Imagina o portal de serviços do Instituto Politécnico de Vila Nova (`ipvn-portal`, uma aplicação fictícia).

1. A versão antiga escreve as autenticações falhadas em português; a nova, em inglês. São precisos **dois decoders**, um por variante, filhos de um decoder comum ao programa.
2. Uma falha sozinha é alguém que se enganou na senha. Por isso há uma **regra de base**, que regista cada falha, e uma **regra de frequência** por cima dela, que alerta quando o mesmo endereço falha três vezes em dois minutos — o sinal de um ataque de força bruta.
3. A equipa do portal já escreveu o XML. A técnica cola-o com **Colar XML direto**, valida e aplica.
4. No **Ruleset Test** do Wazuh, as duas variantes passam a ser lidas, e à terceira falha dispara o alerta de nível 10.

A página {doc}`detection-rules` mostra o caminho com a IA. Esta mostra o caso de vários blocos num só registo, no Wazuh de teste.

### O conceito

- Um **decoder** ensina o Wazuh a ler um formato de linha: onde está o utilizador, onde está o endereço de origem. Duas variantes do mesmo evento pedem dois decoders, filhos de um decoder comum ao programa.
- Uma **regra de base** alerta cada evento. Uma **regra de frequência** (`frequency`, `timeframe`, `if_matched_sid`) alerta a repetição: por exemplo, três autenticações falhadas do mesmo endereço em dois minutos, o sinal de um ataque de força bruta.
- Os decoders e as regras de um caso destes são **uma só deteção**: aplicam-se e removem-se juntos.

## Como usar (passo a passo)

**Acesso:** **Proteger** > **SOC** > **Regras de Deteção** (operador).

### 1. Colar o XML

1. Na caixa do alerta ou da linha de log, cole as **linhas de exemplo** — uma de cada variante. Ao aplicar, a plataforma corre-as no logtest do gestor, até dez linhas.
2. Na caixa da resposta, cole o XML (decoders e regras, com o `<group>` à volta das regras).
3. Carregue em **Colar XML direto**. Os `<decoder>` vão para o campo **Decoder(s)** e as regras para o campo **Regra(s) de deteção**. O botão só fica ativo quando o texto não tem etiquetas por repor (o caminho com a IA usa **Separar componentes**).

### 2. O que muda ao aplicar

Os campos **Decoder(s)** e **Regra(s) de deteção** aceitam vários blocos. Ao aplicar:

- cada regra recebe um **id livre do gestor**, e as referências entre elas (`if_sid`, `if_matched_sid`) passam para o id novo — a regra de frequência continua a apontar para a de base. Os ids do próprio Wazuh, como o 31100, ficam como estão;
- os decoders passam a chamar-se `secvision-det-<n.º>-<nome>`, e o `parent` e o `decoded_as` acompanham a mudança;
- o `<group name="…">` à volta das regras junta-se ao grupo de cada uma;
- o logtest corre até dez linhas do exemplo.

**Validar tudo** confere o XML de cada bloco antes de tocar no gestor. **Aplicar ao Wazuh** faz, por esta ordem, a cópia de salvaguarda, a escrita, a validação, o reinício do gestor e a verificação. No **Histórico**, o registo mostra todos os ids de regra que o gestor lhe deu, e a contagem de disparos soma os de todas.

### 3. No Wazuh, antes e depois

No painel do Wazuh, **Ruleset Test** mostra o que o gestor faz com cada linha:

- **antes**, nenhuma das duas variantes tem decoder («No decoder matched»);
- **depois**, as duas são descodificadas, com o utilizador (`dstuser`) e o endereço (`srcip`), e a regra de base dispara em cada uma. À terceira falha do mesmo endereço em dois minutos dispara a regra de frequência, com o nível 10.

## Em imagens

Fotogramas do vídeo, pela ordem do trabalho.

```{figure} /_static/img/523-varios-decoders-e-regras/01.jpg
:alt: Painel do Wazuh > Ruleset Test · aplicação fictícia

**Painel do Wazuh > Ruleset Test · aplicação fictícia** — No painel do Wazuh, o Ruleset Test mostra o que o gestor faz com uma linha.
```

```{figure} /_static/img/523-varios-decoders-e-regras/02.jpg
:alt: Proteger > SOC > Regras de Deteção

**Proteger > SOC > Regras de Deteção** — No SecVision, em Proteger, SOC, Regras de Deteção, colam-se primeiro as linhas de exemplo, uma de cada variante.
```

```{figure} /_static/img/523-varios-decoders-e-regras/03.jpg
:alt: Colar XML direto

**Colar XML direto** — Desta vez, o XML já existe: foi escrito pela equipa que mantém o portal.
```

```{figure} /_static/img/523-varios-decoders-e-regras/04.jpg
:alt: Decoder(s) e Regra(s) de deteção

**Decoder(s) e Regra(s) de deteção** — Os três decoders ficam no campo dos decoders, e as duas regras, com o grupo à volta, no campo das regras.
```

```{figure} /_static/img/523-varios-decoders-e-regras/05.jpg
:alt: Validar tudo

**Validar tudo** — Validar tudo confere o XML de cada bloco antes de tocar no gestor.
```

```{figure} /_static/img/523-varios-decoders-e-regras/06.jpg
:alt: Aplicar ao Wazuh

**Aplicar ao Wazuh** — Aplicar ao Wazuh faz, por esta ordem, a cópia de salvaguarda, a escrita, a validação, o reinício do gestor e a verificação.
```

```{figure} /_static/img/523-varios-decoders-e-regras/07.jpg
:alt: O gestor reinicia

**O gestor reinicia** — O reinício do gestor demora.
```

```{figure} /_static/img/523-varios-decoders-e-regras/08.jpg
:alt: Aplicada

**Aplicada** — A deteção ficou aplicada, e o logtest correu as linhas de exemplo.
```

```{figure} /_static/img/523-varios-decoders-e-regras/09.jpg
:alt: Painel do Wazuh > Ruleset Test

**Painel do Wazuh > Ruleset Test** — De volta ao Ruleset Test, as mesmas cinco linhas.
```

## Regras importantes e o porquê

- **Os decoders e as regras de uma deteção aplicam-se e removem-se juntos.** Uma regra de frequência sem a de base, ou sem o decoder que lê a linha, ficaria no gestor sem nunca disparar.
- **Decoders filhos irmãos levam `<prematch>`.** Quando um decoder tem vários filhos, o Wazuh escolhe o primeiro cujo `prematch` corresponde à linha. Sem ele, fica com o primeiro e nunca experimenta o segundo: a segunda variante deixa de ser lida, sem erro nenhum.
- **Cada regra recebe um id livre do gestor, e as referências acompanham.** Dois registos com o mesmo número apagavam-se um ao outro; a regra de frequência continua a apontar para a de base. Os ids do próprio Wazuh, como o 31100, ficam como estão.
- **Os decoders ganham um nome próprio** (`secvision-det-<n.º>-<nome>`), e o `parent` e o `decoded_as` acompanham — para não colidirem com decoders de outros registos.
- **Colar XML direto só fica ativo quando o texto não tem etiquetas por repor.** Um texto que ainda traz as etiquetas da anonimização veio da IA, e esse tem o seu próprio caminho (**Separar componentes**).
- **Validar tudo confere o XML antes de tocar no gestor.** Um XML partido nunca chega ao gestor.
- **Aplicar faz cópia, escreve, valida, reinicia e verifica — por esta ordem.** Se a validação falhar, a cópia volta e o motivo vem escrito.
- **A aplicação mexe no gestor real e reinicia-o.** Durante uns instantes o gestor não recebe eventos. Para experimentar primeiro, o lugar é o **Wazuh Rule Studio**, com o seu gestor de ensaio (ver {doc}`ai-classification-and-studio`).

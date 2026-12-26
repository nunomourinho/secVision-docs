# Os falsos positivos do Windows Update

```{video} 521-falsos-positivos-do-windows-update
```

## O que é e porque interessa

Quando o Windows se atualiza, o Wazuh alerta em cada binário do sistema que muda. São alertas verdadeiros, mas não pedem ação — e uma equipa habituada a ignorá-los acaba por ignorar também o que importa.

O modelo **FIM: Windows Update (TiWorker)** do ecrã de falsos positivos separa a atualização do Windows de uma alteração que merece atenção, sem silenciar os ficheiros que um atacante também troca.

## Como funciona na prática

Imagina a atualização cumulativa de novembro num Windows 11 do Instituto Politécnico de Vila Nova.

1. O Wazuh levanta **11 alertas de integridade**, em binários como `cmd.exe`, `lsass.exe` e `sethc.exe` — exatamente os que um atacante troca. Silenciá-los pelo nome do ficheiro seria silenciar também o atacante.
2. Com o **whodata** ligado, cada alerta diz que processo escreveu: os 11 foram escritos pelo **TiWorker.exe**, o processo da atualização do Windows, dentro da pasta `WinSxS`, onde só o próprio Windows escreve.
3. A técnica cola um desses alertas no ecrã de falsos positivos, escolhe o modelo medido no laboratório e aplica-o.
4. Na atualização seguinte, as escritas do TiWorker verdadeiro já não alertam. Um programa falso chamado `TiWorker.exe`, noutra pasta, continua a alertar.

A página {doc}`false-positives` mostra o ecrã de falsos positivos, e a página {doc}`whodata` a receita para as atualizações em Linux. Esta é a metade Windows, medida numa atualização real e provada num Windows 10, no laboratório e no Wazuh de teste.

### O conceito

Medimos uma atualização cumulativa real num Windows 11 (KB5132061, 24/11/2026): **11 alertas de integridade** (regra 550), em binários do sistema como `cmd.exe`, `lsass.exe`, `schtasks.exe` e `sethc.exe`. São os ficheiros que a configuração de origem do Wazuh vigia em `System32`, e são exatamente os que um atacante troca. Por isso **não se pode silenciar pelo nome do ficheiro**.

Com o whodata ligado, o alerta diz que processo escreveu. Os 11 foram escritos pelo mesmo: o **TiWorker.exe**, o processo da atualização do Windows, com o caminho completo, dentro da pasta `WinSxS` do Windows, onde só o próprio Windows escreve. É por aí que a regra separa as coisas:

```xml
<rule id="__RULE_ID__" level="1">
  <if_group>syscheck</if_group>
  <field name="process_name" type="pcre2">(?i)^c:\x5cwindows\x5cwinsxs\x5camd64_microsoft-windows-servicingstack_[a-z0-9._]+\x5ctiworker\.exe$</field>
  <description>FIM: alteração feita pelo TiWorker do Windows Update (servicing stack em WinSxS).</description>
</rule>
```

- A barra vai como `\x5c`: com `\\` o Wazuh trata as barras antes do pcre2 e a regra não casa (medido).
- O caminho é ancorado do princípio ao fim: um `TiWorker.exe` noutra pasta, como `C:\windows_winsxs\…`, que qualquer utilizador cria na raiz do C:, não casa.
- Nível 1 e não 0: o evento continua nos arquivos e conta no histórico.

## Como usar (passo a passo)

### 1. Informação a solicitar

| Informação | Responsável |
|---|---|
| Que servidores têm o whodata ligado | administrador de cada servidor |
| A autorização para mudar as regras do gestor Wazuh | responsável de cibersegurança |
| Quando correm as atualizações do Windows | administrador de sistemas |

O modelo só funciona nas máquinas com o whodata ligado, porque sem ele o alerta não diz o processo. Aplicar uma regra muda o gestor Wazuh de todos.

### 2. O alerta, no Wazuh

**Wazuh** > **Threat Hunting** > **Events**

```{figure} /_static/img/521-falsos-positivos-do-windows-update/01.jpg
:alt: Alertas de integridade do Windows 11 escritos pelo TiWorker

Os alertas da atualização cumulativa, no painel do Wazuh.
```

No painel do Wazuh, procure os alertas de integridade da máquina escritos pelo TiWorker:

```text
rule.groups : syscheck and agent.name : "win11" and syscheck.audit.process.name : *TiWorker*
```

```{figure} /_static/img/521-falsos-positivos-do-windows-update/02.jpg
:alt: O processo que escreveu, com o caminho completo

O processo que escreveu, com o caminho completo, dentro do WinSxS.
```

Abra um deles: o campo `syscheck.audit.process.name` tem o processo que escreveu, com o caminho completo. No separador **JSON**, copie o documento do alerta.

### 3. A regra, no SecVision

**Proteger** > **SOC** > **Falsos Positivos**

```{figure} /_static/img/521-falsos-positivos-do-windows-update/03.jpg
:alt: O alerta colado no ecrã de falsos positivos

O alerta colado: a regra 550, um ficheiro que mudou.
```

Cole o alerta. A plataforma lê a regra que disparou: a **550**, um ficheiro que mudou.

```{figure} /_static/img/521-falsos-positivos-do-windows-update/04.jpg
:alt: O modelo FIM Windows Update (TiWorker)

O modelo da atualização do Windows.
```

Não é preciso pedir a regra a ninguém: há modelos medidos no laboratório. Escolha **FIM: Windows Update (TiWorker)** e **Validar sintaxe**.

```{figure} /_static/img/521-falsos-positivos-do-windows-update/05.jpg
:alt: Testar permissões e aplicar

Testar as permissões e aplicar.
```

Escolha **Testar permissões** e **Aplicar ao Wazuh**.

```{figure} /_static/img/521-falsos-positivos-do-windows-update/06.jpg
:alt: A regra a ser aplicada

A plataforma guarda uma cópia das regras, escreve a nova, valida-a e reinicia o gestor.
```

A plataforma guarda uma cópia das regras, escreve a nova, valida-a no próprio gestor e reinicia-o.

```{figure} /_static/img/521-falsos-positivos-do-windows-update/07.jpg
:alt: Regra aplicada

Regra aplicada.
```

### 4. O efeito, no Wazuh

Para ver o efeito, fizemos duas coisas num Windows 10 com o whodata ligado:

- o Windows ligou uma funcionalidade (o Telnet Client), e o TiWorker verdadeiro escreveu um binário novo em `System32` (`telnet.exe`, que a configuração de origem vigia: o `net.exe$` casa pelo fim do nome);
- um programa falso, também chamado `TiWorker.exe`, mas numa pasta fora do `WinSxS`, escreveu no ficheiro `hosts`.

```{figure} /_static/img/521-falsos-positivos-do-windows-update/08.jpg
:alt: Um só alerta de integridade nos minutos seguintes, o do TiWorker falso

Nos minutos seguintes, um só alerta: o do TiWorker falso.
```

De volta ao Wazuh, nos minutos seguintes, nesse Windows 10, há **um só alerta de integridade**. A escrita do TiWorker verdadeiro já não alerta: a regra baixou-a a nível 1, abaixo do limiar dos alertas, e fica só nos arquivos. Aplicar a regra reinicia o gestor: os eventos dessa janela podem chegar com uns minutos de atraso, quando o agente volta a ligar-se. O alerta que ficou é o do programa falso: o nome é TiWorker, mas o caminho não é o do Windows.

## Regras importantes e o porquê

- **A regra ancora-se ao caminho completo do TiWorker, do princípio ao fim, e não ao nome.** Um atacante dá ao seu programa o nome que quiser; um `TiWorker.exe` noutra pasta, como `C:\windows_winsxs\…`, que qualquer utilizador cria na raiz do C:, não casa.
- **A barra vai escrita como `\x5c`.** Com `\\`, o Wazuh trata as barras antes do pcre2 e a regra não casa (medido): pareceria aplicada, e não fazia nada.
- **Baixa para nível 1, não para 0.** O evento continua nos arquivos e conta no histórico, se um dia for preciso investigar.
- **Aplicar guarda uma cópia, valida no gestor e só então o reinicia.** Uma regra mal escrita nunca deixa o gestor parado: se a validação falhar, a cópia volta. Como muda o gestor de todos, precisa da autorização do responsável de cibersegurança.
- **Aplicar reinicia o gestor.** Os eventos dessa janela podem chegar com uns minutos de atraso, quando os agentes voltam a ligar-se.
- **Só funciona nas máquinas com o whodata.** Sem ele, o alerta não diz que processo escreveu, e não há como separar.
- **O que a própria atualização do Windows trouxer passa.** O modelo separa quem escreveu, não o que foi escrito — o mesmo limite de qualquer atualização, também em Linux.
- **As instalações pelo `msiexec` continuam a alertar.** Não foram medidas, e na dúvida o alerta fica.

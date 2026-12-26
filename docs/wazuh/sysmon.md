# O Sysmon, à parte

```{video} 519-o-sysmon-a-parte
```

## O que é e porque interessa

O evento 4688 do Windows diz quem executou cada processo e quem o lançou. Numa investigação, às vezes é preciso mais: saber se o programa é um malicioso conhecido, e seguir a cadeia de processos sem confundir um processo de hoje com outro de ontem.

Para isso há o **Sysmon**, da Microsoft. Mas é um programa a mais na máquina — e cada programa a mais é mais uma coisa que pode falhar ou ser atacada. Por isso fica num instalador à parte, opcional, que pergunta antes de cada passo e diz como se desfaz.

## Como funciona na prática

Imagina a mesma ação suspeita da página {doc}`process-evidence-on-windows`, num Windows 10 do Instituto Politécnico de Vila Nova: um PowerShell lança uma linha de comandos que escreve no ficheiro `hosts`.

1. Com o Sysmon, o evento chega ao Wazuh com o **SHA256** do programa — a impressão digital dele, que se compara com listas de programas maliciosos.
2. Traz também o **ProcessGuid** do processo pai: um identificador que nunca se repete, ao contrário do número do processo.
3. Uma regra de origem do Wazuh já o assinala: um PowerShell que lançou uma linha de comandos.

Tudo foi feito num **Windows 10 22H2** real do laboratório, com o agente do SecVision 0.5.9, e mostrado no SecVision, na consola da máquina e no painel do Wazuh.

### O conceito

O Sysmon acrescenta:

- o **SHA256** de cada executável lançado, que se pode comparar com listas de programas maliciosos;
- o **ProcessGuid**, um identificador de processo que não se repete, ao contrário do número do processo, para seguir a cadeia de processos sem ambiguidade;
- os ficheiros criados nas pastas onde se instala o arranque automático.

Mas é um serviço e um controlador a mais no Windows. **O instalador do agente nunca o instala**: fica num instalador à parte, `sysmon-preparar.ps1`, que se corre só onde for preciso.

A configuração que o instalador põe é mínima de propósito, e a pessoa vê-a antes de dizer sim:

| Evento | O quê |
|---|---|
| 1 | processos criados, com o SHA256 e o processo pai |
| 2 | datas de ficheiros alteradas |
| 11 | ficheiros criados na pasta de arranque, nas tarefas agendadas e nos controladores, e scripts criados (`.ps1`, `.bat`, `.vbs`, `.hta`) |
| 13 | escritas nas chaves de arranque automático (`Run`) e de serviços |

Sem a rede (evento 3), o fim de processos (5) e o carregamento de bibliotecas (7): são os que mais volume fazem.

## Como usar (passo a passo)

### 1. Informação a solicitar

| Informação | Responsável |
|---|---|
| Que máquinas precisam do Sysmon | responsável de cibersegurança |
| A autorização para instalar software na máquina | administrador da máquina |
| A aceitação da licença da Sysinternals | quem decide as licenças na organização |

Instalar o Sysmon aceita a licença da Sysinternals, da Microsoft, em nome da máquina.

### 2. O instalador, no SecVision

**Proteger** > **SOC** > **Falsos Positivos**

```{figure} /_static/img/519-o-sysmon-a-parte/01.jpg
:alt: O instalador do Sysmon ao lado dos do whodata, com o SHA256

O instalador do Sysmon, opcional, com o SHA256 para conferir.
```

Quando um alerta de integridade colado no ecrã não diz o processo (a máquina não tem whodata), o ecrã mostra os instaladores interativos. Ao lado dos do whodata está o do Sysmon, **Instalador do Sysmon (opcional) — Windows (.ps1)**. Ao descarregá-lo, o SecVision mostra o SHA256, para o conferir na máquina com `Get-FileHash sysmon-preparar.ps1`. O instalador também fica no depósito da rede privada.

### 3. Instalar, com autorização

Na máquina, numa janela do PowerShell como administrador

```{figure} /_static/img/519-o-sysmon-a-parte/02.jpg
:alt: O inventário do instalador do Sysmon

O inventário, só com leituras.
```

Corra o instalador:

```powershell
.\sysmon-preparar.ps1
```

Primeiro o inventário, só com leituras: o Sysmon não está instalado, e o agente Wazuh ainda não lê o seu canal. Sem uma consola visível, o instalador recusa: não há opção para responder sim a tudo.

```{figure} /_static/img/519-o-sysmon-a-parte/03.jpg
:alt: Descarregar o Sysmon da Microsoft e conferir a assinatura

Descarregar e conferir.
```

A primeira pergunta: descarregar o Sysmon do site da Microsoft (`download.sysinternals.com`). Não vem com o SecVision: a licença não deixa redistribuí-lo. Antes de correr o que quer que seja, o instalador confere a **assinatura Authenticode**: tem de ser válida e emitida à Microsoft Corporation. Se não for, não instala nada.

```{figure} /_static/img/519-o-sysmon-a-parte/04.jpg
:alt: A configuração do Sysmon e a pergunta da licença

A configuração, à vista, e a licença.
```

A seguir, a configuração que vai ser instalada, à vista, e a pergunta: responder `s` aceita a licença da Sysinternals e instala o Sysmon (`Sysmon64.exe -accepteula -i`).

```{figure} /_static/img/519-o-sysmon-a-parte/05.jpg
:alt: O canal do Sysmon no agente Wazuh e o resumo

Enviar ao gestor, e o resumo.
```

Por fim, o canal do Sysmon (`Microsoft-Windows-Sysmon/Operational`) no agente Wazuh, para os eventos chegarem ao gestor: o instalador acrescenta ao `ossec.conf` um bloco assinado (`secvision:sysmon`), reinicia o agente e confirma no `ossec.log` que o canal é lido. Se não confirmar, tira o bloco.

O resumo diz como se desfaz:

1. `C:\Windows\Sysmon64.exe -u` desinstala o serviço e o controlador;
2. apague `C:\Windows\Sysmon64.exe`, que não se apaga a si próprio;
3. tire o bloco `secvision:sysmon` do `ossec.conf` e reinicie o agente (`net stop WazuhSvc` e `net start WazuhSvc`).

### 4. O evento, no Wazuh

Repetimos a ação suspeita da página {doc}`process-evidence-on-windows`: na sessão do administrador, um PowerShell lança uma linha de comandos que escreve no ficheiro `hosts`.

**Wazuh** > **Threat Hunting** > **Events**

```{figure} /_static/img/519-o-sysmon-a-parte/06.jpg
:alt: O evento 1 do Sysmon da linha de comandos no painel do Wazuh

O evento 1 do Sysmon, com o SHA256 e o identificador do processo pai.
```

```text
agent.name : "win10" and data.win.system.eventID : 1 and data.win.eventdata.image : *cmd.exe*
```

Uma regra de origem do Wazuh já o assinala (92004, «Powershell process spawned Windows command shell instance»). Além do que o 4688 já dizia, o evento traz:

- `data.win.eventdata.hashes`: o SHA256 do executável;
- `data.win.eventdata.parentProcessGuid`: o identificador do processo pai, o mesmo que identifica o PowerShell no seu próprio evento.

## Regras importantes e o porquê

- **O instalador do agente nunca instala o Sysmon.** É um serviço e um controlador a mais no Windows: instala-se só onde fizer falta, com o instalador à parte.
- **Descarrega-se da Microsoft, não vem com o SecVision.** A licença da Sysinternals não deixa redistribuí-lo.
- **A assinatura Authenticode é conferida antes de correr.** Tem de ser válida e da Microsoft Corporation; se não for, nada é instalado, e um ficheiro trocado pelo caminho nunca chega a correr.
- **Responder sim aceita a licença em nome da máquina.** Por isso a configuração aparece à vista antes da pergunta, e convém confirmar quem decide as licenças na organização.
- **Sem consola visível, o instalador recusa: não há opção para responder sim a tudo.** Instalar software numa máquina é uma decisão que alguém toma a olhar para ela.
- **A configuração é mínima: sem a rede, o fim de processos e as bibliotecas.** São os eventos que mais volume fazem; com eles, o gestor ficava afogado e o que importa perdia-se.
- **Se o canal não chegar ao gestor, o instalador tira o bloco do agente.** Uma configuração a meio, que não funciona, é pior do que nenhuma.
- **Um Sysmon já instalado não é mexido.** Pode ter sido configurado por outra equipa, e o instalador não o estraga. Para uma versão nova, desinstala-se e corre-se o instalador outra vez — um caminho que ainda não foi medido. Para mudar a configuração, `Sysmon64.exe -c` com o ficheiro que o instalador deixou em `ProgramData\SecVision`.
- **O resumo diz como se desfaz:** `Sysmon64.exe -u`, apagar o executável (que não se apaga a si próprio) e tirar o bloco `secvision:sysmon` do agente — sem ficar nada para trás.

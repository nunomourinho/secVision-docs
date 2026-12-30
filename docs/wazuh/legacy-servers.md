# Servidores Windows antigos

O agente normal do SecVision não corre num Windows anterior ao Server 2016. Há dois caminhos:

- **Windows XP, Server 2003, 7, 8, 8.1 e Server 2008 R2, 2012 e 2012 R2:** o **agente legado**. O servidor entra na rede privada como os outros.
- **Linux muito antigo e Windows 2000:** uma **ponte**.

```{video} 514-servidores-windows-antigos-pela-ponte
```

## Acesso

**Proteger** > **Instalar agente Wazuh** > **Iniciar Integração**, e **Rede VPN** > **Convites** > **Avançado**

## O agente legado

O agente normal é escrito em Go, e o Go deixou de suportar estes Windows na versão 1.21. O agente legado é o mesmo programa, compilado com o **go-legacy-win7**, uma versão do Go mantida por terceiros que mantém esse suporte. Foi preciso também corrigir uma biblioteca do Tailscale que parava qualquer Windows anterior ao 10. Foi provado num Windows Server 2008 R2 sem atualizações: o servidor entrou na rede privada, e o agente Wazuh 4.14 ficou ligado ao gestor por ela.

**Porque foi compilado uma só vez.** O compilador é de terceiros. Para que um problema futuro desse projeto não chegue aos seus servidores, a versão ficou fixada pelo sha256, e o executável guardado com um manifesto que diz o compilador, a correção e a versão do agente. Uma mudança no agente não chega ao legado sozinha.

**64 ou 32 bits.** Há duas versões do mesmo executável: `secvision-agente-windows-legado-amd64.exe` (64 bits) e `secvision-agente-windows-legado-386.exe` (32 bits). O Windows Server 2008 R2, 2012 e 2012 R2 só existem em 64 bits; a versão de 32 bits é para o Windows 7, 8 e 8.1 de 32 bits. Para saber qual é a da máquina, numa consola `cmd`: `wmic os get osarchitecture`. As duas instalam o mesmo agente Wazuh, porque a Wazuh publica um só instalador para Windows, que serve as duas arquiteturas.

**Como instalar:**

1. Em **Rede VPN** > **Convites** > **Avançado**, gere o token da máquina.
2. Estes Windows não têm o PowerShell moderno, e muitos não negociam TLS 1.2: descarregue o executável da arquitetura da máquina noutra máquina e copie-o para o servidor.
3. Numa consola `cmd` como administrador, confira-o: `certutil -hashfile <nome do executável> SHA256` tem de dar o sha256 que o ecrã mostra para essa versão.
4. Na pasta do executável, cole o comando «Windows antigo» dessa versão.

**Windows XP e Windows Server 2003.** Têm uma terceira versão, `secvision-agente-windows-legado-xp.exe`. É de 32 bits e serve também o 2003 de 64 bits. Instala-se da mesma maneira, com duas diferenças:

- o XP e o 2003 não calculam o sha256 sozinhos, por isso confira-o na máquina onde descarregou o ficheiro, antes de o copiar;
- o *whodata* e a evidência de processos do Wazuh não existem nestes Windows, porque precisam da auditoria que só chegou com o Vista. O instalador avisa disso.

Antes do primeiro uso, confira o executável no VirusTotal, na coluna **VirusTotal** dos instaladores.

Um servidor sem atualizações da Microsoft continua sem elas: a rede privada leva-o ao gestor, mas não o torna seguro.

## Como o Windows 2003 e o XP passaram a ter agente

O Go deixou o Windows XP e o 2003 em 2018, e o cliente da rede privada nasceu depois disso. Num Windows Server 2003 R2, o Windows recusava logo o agente legado: o programa declara que precisa do Windows 7, e usa funções que só existem desde o Vista.

Por isso a versão XP/2003 é compilada com um **fork** do mesmo Go, feito para o SecVision a partir de um projeto público que já seguia este caminho. Cada alteração foi lida antes de entrar, e as que estavam erradas ficaram de fora. A regra é sempre a mesma: quando falta uma função do Vista, o programa usa a maneira antiga de fazer a mesma coisa.

A prova foi feita no próprio servidor. Cada falha que apareceu foi medida e corrigida, até o 2003 entrar na rede privada como serviço e voltar sozinho depois de reiniciar. O agente Wazuh atual (4.14) instalou-se e ficou ligado ao gestor. As alterações ficam guardadas no código do SecVision, em texto revisto, com o porquê de cada uma. O manifesto do executável diz com que alterações foi feito.

O Windows XP é da mesma família do 2003 e usa o mesmo executável. Ainda não foi experimentado num XP verdadeiro.

## Porque não usam o comando único

- O agente normal do SecVision precisa do Windows Server 2016 ou mais recente (o legado, acima, não).
- O comando único pede o PowerShell moderno e o protocolo TLS 1.2, que estes sistemas não têm.
- O Wazuh ainda tem um agente para eles (versão 4.3), mas esse agente não sabe entrar na rede privada.

## A ponte

Uma **ponte** é uma máquina Linux da mesma rede, com o agente do SecVision em modo ponte. Recebe a ligação do servidor antigo e leva-a pela rede privada até ao gestor. Instala-se em **Rede VPN** > **Convites** > **Avançado** > **Instalar numa máquina**: nome da máquina, **Esta máquina é uma ponte**, o endereço dela na rede local e as **origens permitidas** (sem origens não arranca, porque deixava qualquer máquina da rede usá-la).

## Em cada servidor antigo

1. Em **Iniciar Integração**, o separador do agente Wazuh propõe o script certo para o sistema operativo do catálogo: **Windows Server 2008 R2 (.bat)** (serve também o 2012 R2) ou **Windows Server 2003 (.bat)**.
2. O endereço do gestor que o script leva é o **da ponte**; define-se no Agent Builder.
3. No servidor, o script e o pacote do agente antigo (`wazuh-agent.msi`, 4.3.10) ficam na mesma pasta: estes sistemas não descarregam nada.
4. Corre-se o script. Atualiza os certificados, instala o agente, aplica as limitações do perfil e inicia o serviço.

## Sistemas em que foi provado

| Sistema | Estado |
|---|---|
| Windows Server 2012 R2 | Provado pela ponte: o agente fica Active no gestor. |
| Windows Server 2008 R2 | Provado pela ponte: o agente fica Active no gestor. |
| Windows Server 2003 R2 | Pela ponte: ligado uma vez em laboratório; **uma segunda instalação de ensaio não ficou ligada** (o pacote deixou o endereço do gestor a `0.0.0.0`): por esclarecer. |
| Windows Server 2003 R2 (32 bits) | Provado com o **agente legado XP/2003**: entra na rede privada, o agente Wazuh 4.14 fica Active no gestor e volta sozinho depois de reiniciar. |
| Windows Server 2008 R2 e 2012 R2 | Provados com o **agente legado**: o agente Wazuh 4.14 fica Active no gestor. |

## Limites

- Ligar um servidor antigo ao Wazuh dá visibilidade, não o torna seguro: estes sistemas já não recebem correções do fabricante, e o melhor é substituí-los.
- A ligação do agente ao sistema do catálogo faz-se à mão: o SecVision só liga sozinho os servidores instalados pelo comando único.
- O Linux muito antigo vai também pela ponte, mas não foi testado.

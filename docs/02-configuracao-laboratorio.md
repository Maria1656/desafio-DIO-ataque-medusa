# 02 — Configuração do Laboratório e Reconhecimento

Este documento detalha a infraestrutura virtualizada utilizada no desafio, o isolamento de rede adotado e os procedimentos iniciais de conectividade, reconhecimento e enumeração de serviços.

> ⚠️ **Aviso:** Todos os procedimentos descritos foram realizados exclusivamente em um ambiente de laboratório local, isolado e controlado. Nunca execute varreduras ou testes de autenticação em sistemas sem autorização explícita.

---

## 1. Arquitetura do Ambiente Virtualizado

O laboratório foi estruturado no **Oracle VirtualBox**, utilizando uma rede no modo **Host-Only** para garantir que o tráfego gerado pelos testes permaneça restrito às máquinas virtuais do laboratório, sem exposição à internet ou à rede física externa.

### Componentes do Laboratório

| Componente | Função no Laboratório | Endereço IP | Observações |
| :--- | :--- | :--- | :--- |
| **VirtualBox** | Hipervisor / ambiente de virtualização | — | Gerencia as VMs e a rede isolada Host-Only |
| **Kali Linux** | Máquina atacante / estação de auditoria | `[IP DO KALI]` | Executa Nmap, Medusa, Enum4linux e SMBClient |
| **Metasploitable 2** | Máquina alvo intencionalmente vulnerável | `192.168.56.101` | Executa serviços FTP, SSH, HTTP (DVWA) e SMB (Samba) |
| **DVWA** | Aplicação web vulnerável (alvo HTTP) | `http://192.168.56.101/dvwa/login.php` | Hospedada no servidor Apache do Metasploitable 2 |

> 📌 **Nota sobre os endereços IP:** Nas anotações originais do estudo, houve um registro duplicado indicando o mesmo IP (`192.168.56.101`) tanto para o Metasploitable 2 quanto para o Kali Linux. As evidências de terminal obtidas durante os testes (`ping`, `nmap`, `ftp`, `medusa` e `smbclient`) comprovam que **`192.168.56.101`** corresponde ao servidor alvo **Metasploitable 2** (identificado pelo hostname `METASPLOITABLE` e interface VirtualBox `08:00:27:BD:34:46`). Como não há captura de `ifconfig`/`ip a` do Kali Linux nas anotações, o IP da máquina atacante é mantido como **`[IP DO KALI]`** (na mesma sub-rede Host-Only `192.168.56.0/24`).

### Diagrama da Arquitetura

```mermaid
flowchart LR
    subgraph VB["Oracle VirtualBox — Rede Isolada (Host-Only)"]
        direction LR
        KALI["Kali Linux\n(Atacante / Auditoria)\nIP: [IP DO KALI]"]
        NET(("Rede Host-Only\n192.168.56.0/24"))
        META["Metasploitable 2\n(Alvo Vulnerável)\nIP: 192.168.56.101\n\n• 21/tcp: FTP (vsftpd 2.3.4)\n• 22/tcp: SSH (OpenSSH 4.7p1)\n• 80/tcp: HTTP (Apache / DVWA)\n• 139,445/tcp: SMB (Samba 3.0.20)"]

        KALI <-->|"Nmap, FTP, HTTP, Enum4linux,\nMedusa, SMBClient"| NET
        NET <--> META
    end
```

---

## 2. Verificação de Conectividade (`ping`)

Antes de iniciar a enumeração de serviços, verificou-se a comunicação em camada de rede entre o Kali Linux e o Metasploitable 2 utilizando o utilitário `ping`:

```bash
ping -c 3 192.168.56.101
```

### Explicação dos Parâmetros
- `ping`: envia pacotes ICMP *Echo Request* para testar alcançabilidade e latência até o destino.
- `-c 3`: limita o envio a exatamente 3 pacotes, evitando execução contínua no terminal.
- `192.168.56.101`: endereço IP do alvo (Metasploitable 2).

### Resultado Observado
Na execução registrada em `15/12/2026`, todos os **3 pacotes transmitidos foram recebidos** (`0% packet loss`), com tempo médio de resposta (`rtt avg`) de `6.722 ms` e `ttl=64`, confirmando conectividade ativa dentro da rede Host-Only.

---

## 3. Reconhecimento e Enumeração com Nmap

Com o alvo acessível, foi executada uma varredura direcionada com o **Nmap** para identificar o estado das principais portas associadas aos serviços de interesse e suas respectivas versões:

```bash
nmap -sV -p 21,22,80,445,139 192.168.56.101
```

### Explicação dos Parâmetros
- `nmap`: executa o mapeamento de portas e serviços na rede.
- `-sV`: ativa a detecção de versão (*Service/Version Detection*), identificando qual software e versão respondem em cada porta aberta.
- `-p 21,22,80,445,139`: restringe a varredura às portas mais relevantes para os cenários do desafio (FTP, SSH, HTTP e SMB/NetBIOS).
- `192.168.56.101`: endereço IP do alvo Metasploitable 2.

### Saída Obtida e Interpretação

![Teste de ping e varredura Nmap no Metasploitable 2](../images/ambiente/ping-e-nmap-metasploitable.png)
*Figura 1 — Verificação de conectividade com `ping -c 3` e varredura de versões com `nmap -sV` no alvo `192.168.56.101`.*

A transcrição fiel da saída encontra-se em [results/nmap-scan.txt](../results/nmap-scan.txt). Os serviços identificados foram:

| Porta / Protocolo | Estado | Serviço | Versão Identificada | Relevância no Desafio |
| :--- | :--- | :--- | :--- | :--- |
| `21/tcp` | `open` | `ftp` | `vsftpd 2.3.4` | Alvo do **Teste 1** (Força bruta em FTP) |
| `22/tcp` | `open` | `ssh` | `OpenSSH 4.7p1 Debian 8ubuntu1` | Serviço de acesso remoto ativo (mapeado na auditoria) |
| `80/tcp` | `open` | `http` | `Apache httpd 2.2.8 ((Ubuntu) DAV/2)` | Hospeda o **DVWA**, alvo do **Teste 2** |
| `139/tcp` | `open` | `netbios-ssn` | `Samba smbd 3.X - 4.X` | Suporte a NetBIOS/SMB, alvo do **Teste 3** |
| `445/tcp` | `open` | `netbios-ssn` | `Samba smbd 3.X - 4.X` | Serviço SMB direto, alvo do **Teste 3** |

A varredura também identificou o endereço MAC `08:00:27:BD:34:46 (Oracle VirtualBox virtual NIC)` e sistema operacional baseado em Linux, confirmando que se tratava da máquina virtual alvo no VirtualBox.

---

## 4. Verificação Manual do Serviço FTP

Para confirmar se a porta `21/tcp` estava aceitando conexões interativas antes da automação com o Medusa, realizou-se um teste manual com o cliente `ftp`:

```bash
ftp 192.168.56.101
```

Na captura registrada ([images/ftp/verificacao-ftp.png](../images/ftp/verificacao-ftp.png)), o servidor respondeu com o banner `220 (vsFTPd 2.3.4)`, solicitou usuário e senha, retornou `530 Login incorrect.` para uma tentativa manual incorreta e encerrou a sessão com o comando `quit` (`221 Goodbye.`). Isso confirmou que o serviço estava ativo e apto para o teste de força bruta.

---

## 5. Evidências Pendentes na Pasta `images/ambiente/`

Caso queira complementar futuramente o portfólio com capturas da interface gráfica do VirtualBox e da configuração de rede do Kali Linux, adicione em `images/ambiente/`:
- Captura das configurações das VMs no VirtualBox (Kali Linux e Metasploitable 2).
- Captura da configuração de rede **Host-Only** no VirtualBox.
- Captura do comando `ip a` ou `ifconfig` no Kali Linux confirmando o endereço `[IP DO KALI]`.

---

> ⬅️ Anterior: [01 — Conceitos de Brute Force](./01-conceitos-brute-force.md) | ➡️ Próximo: [03 — Testes e Resultados](./03-testes-e-resultados.md)

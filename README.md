# 🔐 Simulação de Ataques de Força Bruta com Medusa e Kali Linux

Documentação técnica e prática desenvolvida durante o desafio de **Cibersegurança da DIO (Digital Innovation One)**, explorando reconhecimento de serviços, ataques de força bruta, *Password Spraying*, análise de limitações em formulários web e medidas de mitigação em um laboratório virtualizado isolado.

> ⚠️ **Aviso Legal e Ético:** Este projeto possui finalidade **exclusivamente educacional**. Todas as técnicas, comandos, *wordlists* e evidências documentadas foram executadas em um ambiente de laboratório local controlado e isolado (VirtualBox em rede *Host-Only*), utilizando máquinas intencionalmente vulneráveis. **Nunca utilize essas técnicas contra sistemas ou redes sem autorização explícita.**

---

## 📑 Sumário

- [Apresentação e Objetivos](#-apresentação-e-objetivos)
- [Estrutura do Repositório](#-estrutura-do-repositório)
- [Fundamentação Teórica](#-fundamentação-teórica)
- [Ferramentas Utilizadas](#-ferramentas-utilizadas)
- [Configuração do Laboratório](#-configuração-do-laboratório)
- [Reconhecimento e Enumeração](#-reconhecimento-e-enumeração)
- [Teste 1 — Força Bruta em FTP](#-teste-1--força-bruta-em-ftp)
- [Teste 2 — Formulário Web DVWA](#-teste-2--formulário-web-dvwa)
- [Teste 3 — Enumeração SMB e Password Spraying](#-teste-3--enumeração-smb-e-password-spraying)
- [Resultados, Dificuldades e Evidências](#-resultados-dificuldades-e-evidências)
- [Recomendações de Mitigação](#-recomendações-de-mitigação)
- [Conclusão](#-conclusão)
- [Referências](#-referências)

---

## 🎯 Apresentação e Objetivos

Este repositório reúne as anotações, comandos, *wordlists* didáticas, saídas de ferramentas e capturas de tela obtidas no desafio prático **"Simulando um Ataque de Brute Force de Senhas com Medusa e Kali Linux"** da formação em Cibersegurança da DIO.

### Objetivos da Atividade
- Compreender o funcionamento de ataques de força bruta em diferentes serviços e protocolos.
- Aprender a utilizar o **Medusa** em auditorias controladas de autenticação.
- Praticar reconhecimento e enumeração de serviços com **Nmap** e **Enum4linux**.
- Compreender e simular a técnica de **Password Spraying** em ambiente SMB.
- Documentar fielmente testes, limitações técnicas (como falsos positivos em formulários web) e validações.
- Identificar vulnerabilidades associadas a credenciais fracas e propor medidas de mitigação.

---

## 📂 Estrutura do Repositório

```text
desafio-DIO-ataque-medusa/
│
├── README.md                              # Documentação principal do projeto
├── LICENSE                                # Licença MIT
├── .gitignore                             # Arquivos e artefatos ignorados no versionamento
│
├── docs/                                  # Documentação complementar aprofundada
│   ├── 01-conceitos-brute-force.md        # Pentest, modelos de autorização e técnicas de ataque
│   ├── 02-configuracao-laboratorio.md     # Arquitetura VirtualBox, rede Host-Only e Nmap
│   ├── 03-testes-e-resultados.md          # Detalhamento dos testes FTP, DVWA e SMB
│   └── 04-mitigacoes-e-conclusao.md       # Controles defensivos e síntese final
│
├── wordlists/                             # Listas didáticas usadas no laboratório
│   ├── users.txt                          # Usuários para os testes FTP e DVWA
│   ├── passwords.txt                      # Senhas para os testes FTP e DVWA
│   ├── smb_users.txt                      # Usuários enumerados no alvo SMB
│   └── senhas_spray.txt                   # Senhas comuns para Password Spraying
│
├── images/                                # Evidências visuais organizadas por etapa
│   ├── tipos-ataque-brute-force.png       # Diagrama conceitual dos tipos de ataque
│   ├── ambiente/                          # Conectividade, Nmap e configurações de VM/rede
│   ├── ftp/                               # Verificação FTP e resultado com Medusa
│   ├── dvwa/                              # Capturas do cenário DVWA (pendente de inclusão)
│   └── smb/                               # Enum4linux, Medusa SMB e validação com SMBClient
│
└── results/                               # Saídas registradas de ferramentas
    ├── nmap-scan.txt                      # Transcrição fiel da varredura Nmap
    └── enum4linux-output.txt              # Trecho observado e espaço para saída completa
```

---

## 📚 Fundamentação Teórica

> 📖 Para o aprofundamento completo sobre tipos e fases de Pentest (PTES), modelos de autorização (*Stateless*, *Stateful* e *Federada*) e comparativo com outras ferramentas (Hydra, Ncrack, John the Ripper, WPScan e Patator), consulte [docs/01-conceitos-brute-force.md](docs/01-conceitos-brute-force.md).

### O que é Pentest?
O **Pentest (*Penetration Test*)** é um teste de invasão **autorizado**, regido por escopo e contrato, cujo objetivo é detectar e explorar vulnerabilidades em redes, sistemas e aplicações para validar a eficácia dos mecanismos de defesa existentes e orientar correções.

### O que é Brute Force?
**Brute Force (Força Bruta)** é um método de ataque em que se testam, de forma automatizada, combinações possíveis de credenciais (usuário e senha, chaves ou tokens) até encontrar uma combinação válida. Em vez de explorar falhas complexas de software, esse ataque se apoia em **senhas fracas, credenciais padrão, reutilização de senhas e ausência de limites de tentativas**.

![Tipos de ataques de força bruta](images/tipos-ataque-brute-force.png)
*Classificação entre Ataque de Dicionário, Ataque de Força Bruta Pura (Permutação) e Ataque Híbrido.*

### Principais Métodos e Diferenças

| Método | Como Funciona | Principal Diferença |
| :--- | :--- | :--- |
| **Dictionary Attack (Ataque de Dicionário)** | Testa palavras e senhas presentes em uma lista pré-definida (*wordlist*) com termos comuns, nomes, datas ou vazamentos. | Muito mais rápido que a força bruta pura, porém limitado ao conteúdo da lista. |
| **Brute Force Puro (Permutação)** | Testa **todas** as combinações possíveis de caracteres dentro de um alfabeto e comprimento definidos. | Garante cobertura total das combinações possíveis, mas torna-se inviavelmente lento para senhas longas. |
| **Ataque Híbrido** | Combina dicionário e força bruta, partindo de palavras da lista e aplicando mutações (*Mangling Rules*) ou junção de listas. | Amplia a cobertura em relação ao dicionário simples sem o custo total da permutação pura. |
| **Password Spraying** | Testa **uma mesma senha comum contra várias contas diferentes** antes de avançar para a próxima senha. | Evita o bloqueio por tentativas excessivas em uma única conta (*account lockout*). |
| **Credential Stuffing** | Utiliza **credenciais reais vazadas/roubadas** de um serviço para tentar acessar outros serviços. | Explora diretamente a reutilização de senhas pelos usuários em múltiplas plataformas. |

---

## 🛠️ Ferramentas Utilizadas

| Ferramenta | Finalidade no Projeto |
| :--- | :--- |
| **Kali Linux** | Distribuição Linux voltada à segurança ofensiva utilizada como máquina atacante/auditora. |
| **Medusa** | Auditor de autenticação modular e paralelo de código aberto usado para testes de força bruta em rede (FTP, HTTP e SMB). |
| **Nmap** | Ferramenta de mapeamento de rede usada para identificar portas abertas e versões de serviços no alvo. |
| **Metasploitable 2** | Máquina virtual Linux intencionalmente vulnerável utilizada como alvo controlado no laboratório. |
| **DVWA** | *Damn Vulnerable Web Application* — aplicação web vulnerável hospedada no Metasploitable 2 para testes de login HTTP. |
| **Enum4linux** | Ferramenta de enumeração para serviços Windows/Samba usada para descobrir usuários e informações via SMB. |
| **SMBClient** | Cliente SMB utilizado para validar na prática o acesso aos compartilhamentos após a descoberta de credenciais. |
| **VirtualBox** | Hipervisor utilizado para criar e isolar as máquinas virtuais em rede *Host-Only*. |

---

## 🧪 Configuração do Laboratório

> 📖 Detalhes adicionais sobre a infraestrutura e os comandos iniciais estão em [docs/02-configuracao-laboratorio.md](docs/02-configuracao-laboratorio.md).

O ambiente foi montado no **VirtualBox** com duas máquinas virtuais conectadas a uma rede **Host-Only**, garantindo comunicação exclusivamente local e isolada da internet:

- **Kali Linux:** máquina responsável pela execução das ferramentas de reconhecimento, enumeração e ataque (`[IP DO KALI]`).
- **Metasploitable 2:** máquina alvo vulnerável que executa os serviços FTP, SSH, HTTP e SMB (`192.168.56.101`).
- **DVWA:** aplicação web vulnerável acessível via HTTP no próprio servidor Apache do Metasploitable 2 (`http://192.168.56.101/dvwa/login.php`).

> 📌 **Nota sobre os endereços IP:** As anotações originais do estudo apresentavam uma duplicidade indicando `192.168.56.101` tanto para o Kali Linux quanto para o Metasploitable 2. A análise das capturas de tela de terminal (`ping`, `nmap`, `ftp`, `medusa` e `smbclient`) confirma que **`192.168.56.101`** é o endereço IP do **Metasploitable 2**. Como não há captura de `ip a`/`ifconfig` exibindo o IP da interface do Kali Linux, ele é referenciado nesta documentação como **`[IP DO KALI]`**.

```mermaid
flowchart LR
    subgraph VB["VirtualBox — Rede Isolada Host-Only (192.168.56.0/24)"]
        KALI["Kali Linux\n(Máquina Auditora)\nIP: [IP DO KALI]"]
        NET(("Rede Host-Only"))
        META["Metasploitable 2\n(Alvo Vulnerável)\nIP: 192.168.56.101\n\n• 21/tcp FTP (vsftpd 2.3.4)\n• 22/tcp SSH (OpenSSH 4.7p1)\n• 80/tcp HTTP (Apache / DVWA)\n• 139,445/tcp SMB (Samba)"]

        KALI <-->|"Reconhecimento e Testes"| NET
        NET <--> META
    end
```

---

## 🔍 Reconhecimento e Enumeração

### 1. Verificação de Conectividade (`ping`)
```bash
ping -c 3 192.168.56.101
```
- `-c 3`: envia exatamente 3 pacotes ICMP *Echo Request* para confirmar que o alvo responde na rede.
- **Resultado:** 3 pacotes transmitidos, 3 recebidos, `0% packet loss` (latência média de `6.722 ms`).

### 2. Identificação de Serviços com Nmap
```bash
nmap -sV -p 21,22,80,445,139 192.168.56.101
```
- `-sV`: ativa a detecção de versão dos serviços em execução nas portas abertas.
- `-p 21,22,80,445,139`: seleciona as portas principais dos serviços de interesse (FTP, SSH, HTTP e NetBIOS/SMB).

![Conectividade com ping e varredura de serviços com Nmap](images/ambiente/ping-e-nmap-metasploitable.png)
*Execução de `ping -c 3` e `nmap -sV -p 21,22,80,445,139 192.168.56.101` a partir do Kali Linux.*

### Portas Relevantes e Interpretação
A saída completa observada está transcrita em [results/nmap-scan.txt](results/nmap-scan.txt):
- `21/tcp open ftp` — `vsftpd 2.3.4` (alvo do Teste 1).
- `22/tcp open ssh` — `OpenSSH 4.7p1 Debian 8ubuntu1` (serviço remoto ativo identificado na auditoria).
- `80/tcp open http` — `Apache httpd 2.2.8 ((Ubuntu) DAV/2)` (hospeda o DVWA, alvo do Teste 2).
- `139/tcp` e `445/tcp open netbios-ssn` — `Samba smbd 3.X - 4.X (workgroup: WORKGROUP)` (alvos do Teste 3).

### 3. Verificação Manual do Serviço FTP
```bash
ftp 192.168.56.101
```
Confirmou o banner `220 (vsFTPd 2.3.4)` e a solicitação interativa de credenciais; após a verificação, a sessão foi encerrada com `quit`.

---

## 🎯 Teste 1 — Força Bruta em FTP

### Objetivo
Avaliar se o serviço FTP (`vsftpd 2.3.4`) aceita credenciais fracas ou padrão por meio de ataques automatizados paralelos com o Medusa.

### Criação das Wordlists
> ⚠️ **Aviso:** Todas as *wordlists* deste repositório contêm apenas credenciais fictícias e didáticas para uso exclusivo em laboratório, não devendo ser usadas contra sistemas reais.

No terminal do Kali Linux, as listas foram criadas com:
```bash
echo -e "user\nmsfadmin\nadmin\nroot" > users.txt
echo -e "123456\npassword\nqwerty\nmsfadmin" > pass.txt
```
Neste repositório, os mesmos conteúdos estão versionados em [wordlists/users.txt](wordlists/users.txt) e [wordlists/passwords.txt](wordlists/passwords.txt).

### Execução do Módulo FTP no Medusa
```bash
medusa -h 192.168.56.101 -U users.txt -P pass.txt -M ftp -t 6
```
- `-h 192.168.56.101`: endereço IP do alvo.
- `-U users.txt`: arquivo com a lista de usuários.
- `-P pass.txt`: arquivo com a lista de senhas.
- `-M ftp`: módulo de ataque para o protocolo FTP.
- `-t 6`: quantidade de *threads* simultâneas utilizadas no teste.

### Análise e Evidências

| Evidência 1 — Verificação manual do FTP | Evidência 2 — Resultado do Medusa no FTP |
| :---: | :---: |
| ![Verificação manual do FTP](images/ftp/verificacao-ftp.png) | ![Resultado do Medusa no FTP](images/ftp/medusa-ftp-resultado.png) |
| *Banner `220 (vsFTPd 2.3.4)` e encerramento com `quit`.* | *Retorno `ACCOUNT FOUND` para `msfadmin:msfadmin`.* |

A captura comprova a identificação da credencial válida:
```text
2026-12-15 16:53:39 ACCOUNT FOUND: [ftp] Host: 192.168.56.101 User: msfadmin Password: msfadmin [SUCCESS]
```

---

## 🌐 Teste 2 — Formulário Web DVWA

### Sobre o DVWA e Funcionamento do Formulário
O **DVWA (*Damn Vulnerable Web Application*)** é uma aplicação web vulnerável voltada ao estudo de segurança ofensiva e defensiva, acessada no laboratório pelo caminho `192.168.56.101/dvwa/login.php`. Seu formulário envia usuário e senha via requisição HTTP `POST` para validação no servidor.

### Análise da Requisição POST no Navegador (DevTools)
Para mapear os campos esperados pelo módulo HTTP do Medusa, seguiu-se o fluxo no navegador:
1. Abrir o **DevTools (`F12`)** na aba **Network**.
2. Realizar uma tentativa de login no formulário `/dvwa/login.php`.
3. Selecionar a primeira requisição de método **POST** e inspecionar a aba **Request**.
4. Identificar os parâmetros enviados no corpo da requisição: `username`, `password` e `Login=Login`.

### Utilização do Módulo HTTP do Medusa
```bash
medusa -h 192.168.56.101 -U users.txt -P pass.txt -M http \
-m PAGE:'/dvwa/login.php' \
-m FORM:'username=^USER^&password=^PASS^&Login=Login' \
-m FAIL:'Login failed' -t 6
```
- `-m PAGE:'/dvwa/login.php'`: define o caminho da página de login no servidor.
- `-m FORM:'username=^USER^&password=^PASS^&Login=Login'`: define o corpo da requisição `POST`, substituindo `^USER^` e `^PASS^` pelos itens das *wordlists*.
- `-m FAIL:'Login failed'` *(anotado nas notas como `-m 'FAIL-Login failed'`)**: especifica a mensagem de erro retornada pela aplicação quando o login falha.
- Para inspecionar outros parâmetros suportados pelo módulo HTTP do Medusa: `medusa -M http -q`.

### Mecanismos de Proteção e Limitações (Falsos Positivos)
Durante o estudo foram identificados mecanismos de proteção presentes em aplicações web modernas que dificultam esse tipo de ataque:
- **Token CSRF** (*Cross-Site Request Forgery*);
- **Valores únicos por sessão** e **cookies obrigatórios**;
- **Limites de tentativas de acesso**;
- **CAPTCHA**.

**Dificuldade crítica observada (Falsos Positivos):** quando a resposta de falha do formulário (`Login failed`) não é interpretada corretamente pelo módulo HTTP do Medusa — por conta de redirecionamentos, cabeçalhos, estrutura HTML ou sessão —, a ferramenta pode **interpretar uma tentativa inválida como uma autenticação bem-sucedida**, gerando **falsos positivos**.

> ℹ️ Não há evidências visuais comprovando autenticação bem-sucedida no cenário DVWA nas anotações originais; portanto, esse cenário é registrado destacando suas limitações técnicas.

---

## 🧩 Teste 3 — Enumeração SMB e Password Spraying

### Conceito de SMB
O **SMB (*Server Message Block*)** é um protocolo de rede utilizado para compartilhamento de arquivos, pastas, impressoras e autenticação em ambientes Windows e Linux (via **Samba**).

### 1. Enumeração de Usuários com Enum4linux
```bash
enum4linux -a 192.168.56.101 | tee enum4_output.txt
```
- `-a`: executa todas as técnicas de enumeração disponíveis no `enum4linux`.
- `| tee enum4_output.txt`: exibe o resultado na tela e grava simultaneamente no arquivo `enum4_output.txt` (lido posteriormente com `less enum4_output.txt`).

![Enumeração de usuários com Enum4linux](images/smb/enum4linux-usuarios.png)
*Trecho da enumeração exibindo usuários válidos do servidor (`user`, `msfadmin`, `service`, entre outros). Veja também [results/enum4linux-output.txt](results/enum4linux-output.txt).*

### 2. Criação das Wordlists para Password Spraying
Com base nos usuários reais descobertos, foram criadas listas específicas ([wordlists/smb_users.txt](wordlists/smb_users.txt) e [wordlists/senhas_spray.txt](wordlists/senhas_spray.txt)):
```bash
echo -e "user\nmsfadmin\nservice" > smb_users.txt
echo -e "password\n123456\nWelcome123\nmsfadmin" > senhas_spray.txt
```

### 3. Execução do Módulo `smbnt` no Medusa
```bash
medusa -h 192.168.56.101 -U smb_users.txt -P senhas_spray.txt -M smbnt -t 2 -T 50
```
- `-U`: arquivo com a lista de usuários enumerados.
- `-P`: arquivo com a lista de senhas comuns (*Password Spraying*).
- `-M smbnt`: módulo do Medusa para autenticação em serviços SMB.
- `-t 2`: define 2 *threads* simultâneas por alvo.
- `-T 50`: define até 50 hosts testados em paralelo.

![Medusa SMB ACCOUNT FOUND](images/smb/medusa-smb-account-found.png)
*Retorno `ACCOUNT FOUND` indicando credencial válida e acesso permitido ao compartilhamento `ADMIN$`.*

### Interpretação do Achado e Validação com SMBClient
O Medusa registrou o seguinte achado em `17/12/2026`:
```text
2026-12-17 14:22:45 ACCOUNT FOUND: [smbnt] Host: 192.168.56.101 User: msfadmin Password: msfadmin [SUCCESS (ADMIN$ - Access Allowed)]
```
Enquanto o Medusa aponta a descoberta provável da credencial (`ACCOUNT FOUND`) e o indício de acesso administrativo (`ADMIN$ - Access Allowed`), a **validação prática** foi realizada em seguida com o cliente `smbclient`:

```bash
smbclient -L //192.168.56.101 -U msfadmin
```

![Validação com SMBClient](images/smb/smbclient-validacao.png)
*Listagem de compartilhamentos do servidor `METASPLOITABLE` (`print$`, `tmp`, `opt`, `IPC$`, `ADMIN$`, `msfadmin`) confirmando a credencial.*

---

## 📊 Resultados, Dificuldades e Evidências

| Cenário | Ferramenta | Objetivo | Resultado |
| :--- | :--- | :--- | :--- |
| **FTP** | Medusa | Testar credenciais | Credencial `msfadmin:msfadmin` identificada com retorno `ACCOUNT FOUND ... [SUCCESS]` (comprovado em [medusa-ftp-resultado.png](images/ftp/medusa-ftp-resultado.png)). |
| **DVWA** | Medusa | Testar formulário web | Documentadas as limitações técnicas (tokens CSRF, cookies, CAPTCHA) e o risco de **falsos positivos** quando a mensagem de falha não é interpretada corretamente; sem evidência de sucesso comprovado. |
| **SMB** | Enum4linux + Medusa | Enumerar usuários e testar credenciais | Usuários enumerados (`user`, `msfadmin`, `service`); achado `ACCOUNT FOUND` (`msfadmin:msfadmin`, `ADMIN$ - Access Allowed`) pelo Medusa e validado na prática listando compartilhamentos via `SMBClient`. |

### Estado das Evidências nas Pastas de Imagens
- `images/ambiente/`: contém a captura de conectividade e varredura Nmap ([ping-e-nmap-metasploitable.png](images/ambiente/ping-e-nmap-metasploitable.png)). *(Pendentes: prints da configuração das VMs no VirtualBox, rede Host-Only e `ip a`/`ifconfig` do Kali Linux).*
- `images/ftp/`: completo com [verificacao-ftp.png](images/ftp/verificacao-ftp.png) e [medusa-ftp-resultado.png](images/ftp/medusa-ftp-resultado.png).
- `images/dvwa/`: diretório preparado ([.gitkeep](images/dvwa/.gitkeep)) aguardando capturas da página de login, DevTools/Network, requisição POST e execução do Medusa.
- `images/smb/`: contém [enum4linux-usuarios.png](images/smb/enum4linux-usuarios.png), [medusa-smb-account-found.png](images/smb/medusa-smb-account-found.png) e [smbclient-validacao.png](images/smb/smbclient-validacao.png). *(Pendente: print opcional da criação das wordlists no terminal).*

> 📖 Confira a narrativa passo a passo completa dos três cenários em [docs/03-testes-e-resultados.md](docs/03-testes-e-resultados.md).

---

## 🛡️ Recomendações de Mitigação

> 📖 Veja o mapeamento completo entre achados e controles em [docs/04-mitigacoes-e-conclusao.md](docs/04-mitigacoes-e-conclusao.md).

1. **Senhas fortes e exclusivas:** eliminar senhas padrão e evitar reutilização entre sistemas para neutralizar ataques de dicionário e *Credential Stuffing*.
2. **Autenticação multifator (MFA):** adiciona uma segunda camada de verificação que impede o acesso mesmo quando a senha é descoberta.
3. **Limitação de tentativas de autenticação:** restringir a taxa de requisições (*rate limiting*) por IP/usuário em serviços de rede e aplicações web.
4. **Bloqueio temporário de contas:** aplicar políticas equilibradas de bloqueio após múltiplas falhas, combinadas com alertas para tentativas distribuídas (*Password Spraying*).
5. **CAPTCHA em formulários web:** dificultar automação em páginas de login expostas, em conjunto com tokens CSRF e validação de sessão.
6. **Monitoramento de logs:** centralizar registros de falha e sucesso de autenticação para auditoria e resposta rápida a incidentes.
7. **Detecção de comportamentos suspeitos:** adotar soluções com correlação de eventos, análise comportamental e IA para identificar anomalias em tempo real.
8. **Segmentação de rede:** isolar redes internas e administrativas para conter movimentação lateral após eventuais comprometimentos iniciais.
9. **Restrição de exposição de serviços SMB e FTP:** nunca expor SMB diretamente à internet, desabilitar enumeração anônima/SMBv1 e substituir FTP por protocolos criptografados (SFTP/FTPS).
10. **Auditorias periódicas:** executar varreduras e testes de segurança recorrentes para identificar credenciais fracas e portas expostas antes de agentes maliciosos.

---

## 🎓 Conclusão

A prática com **Kali Linux** e **Medusa** demonstrou de maneira concreta como falhas simples de configuração — como senhas padrão, enumeração anônima de usuários em SMB e ausência de limites de tentativas — podem comprometer serviços críticos rapidamente.

Ao mesmo tempo, as dificuldades enfrentadas no cenário web (DVWA) mostraram que ferramentas automatizadas baseadas em tentativa e erro não são infalíveis: interpretar incorretamente respostas HTTP pode gerar **falsos positivos**, tornando indispensável a análise técnica crítica e a validação manual dos achados (como realizado com o **SMBClient** no teste de SMB).

Mesmo em um cenário atual com soluções avançadas baseadas em comportamento e Inteligência Artificial, compreender os fundamentos desses ataques é essencial para estruturar defesas em profundidade baseadas em **senhas fortes, MFA, monitoramento contínuo de logs, segmentação de rede e auditorias regulares**.

---

## 📚 Referências

- **DIO — Desafio de Brute Force com Medusa e Kali Linux** (Formação em Cibersegurança)
- **Kali Linux:** https://www.kali.org/
- **Medusa:** http://www.foofus.net/jmk/medusa/medusa.html
- **DVWA (Damn Vulnerable Web Application):** http://www.dvwa.co.uk/
- **Nmap Reference Guide:** https://nmap.org/book/
- **GitHub Docs:** https://docs.github.com/

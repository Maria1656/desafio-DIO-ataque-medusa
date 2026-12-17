# 03 — Testes Realizados, Evidências e Dificuldades

Este documento detalha os três cenários práticos executados com **Kali Linux**, **Medusa**, **Enum4linux** e **SMBClient** contra o ambiente controlado do **Metasploitable 2** (`192.168.56.101`) e da aplicação **DVWA**.

> ⚠️ **Aviso sobre as wordlists:** Os arquivos disponíveis na pasta [`wordlists/`](../wordlists/) contêm exclusivamente credenciais fictícias e didáticas criadas para este laboratório. **Não utilize essas listas contra sistemas reais ou sem autorização.**

---

## 1. Preparação das Wordlists

*Wordlists* são arquivos de texto (`.txt`) em que cada linha representa uma tentativa de usuário ou senha a ser testada pela ferramenta de auditoria.

No laboratório, foram criadas listas enxutas diretamente via terminal para validar os fluxos de ataque sem gerar tráfego excessivo. Neste repositório, a lista de senhas do Teste 1 está organizada como [`wordlists/passwords.txt`](../wordlists/passwords.txt) (nas capturas de tela e comandos executados no Kali Linux, o arquivo foi nomeado `pass.txt`).

| Arquivo no Repositório | Nome no Terminal do Lab | Conteúdo | Cenário de Uso |
| :--- | :--- | :--- | :--- |
| [`wordlists/users.txt`](../wordlists/users.txt) | `users.txt` | `user`, `msfadmin`, `admin`, `root` | Testes 1 (FTP) e 2 (DVWA) |
| [`wordlists/passwords.txt`](../wordlists/passwords.txt) | `pass.txt` | `123456`, `password`, `qwerty`, `msfadmin` | Testes 1 (FTP) e 2 (DVWA) |
| [`wordlists/smb_users.txt`](../wordlists/smb_users.txt) | `smb_users.txt` | `user`, `msfadmin`, `service` | Teste 3 (SMB Password Spraying) |
| [`wordlists/senhas_spray.txt`](../wordlists/senhas_spray.txt) | `senhas_spray.txt` | `password`, `123456`, `Welcome123`, `msfadmin` | Teste 3 (SMB Password Spraying) |

---

## 2. Teste 1 — Força Bruta no Serviço FTP

### Objetivo
Avaliar a resistência do serviço FTP (`vsftpd 2.3.4`, porta `21/tcp`) a tentativas automatizadas de autenticação com credenciais fracas ou padrão.

### Procedimento Executado

1. **Verificação manual do serviço FTP:**
   ```bash
   ftp 192.168.56.101
   ```
   O serviço respondeu com `220 (vsFTPd 2.3.4)`, validando que estava ativo e aceitando logins (sessão encerrada em seguida com `quit`).

   ![Verificação manual do serviço FTP](../images/ftp/verificacao-ftp.png)
   *Figura 1 — Confirmação de atividade do serviço FTP (`vsFTPd 2.3.4`) em `192.168.56.101`.*

2. **Criação das wordlists:**
   ```bash
   echo -e "user\nmsfadmin\nadmin\nroot" > users.txt
   echo -e "123456\npassword\nqwerty\nmsfadmin" > pass.txt
   ```

3. **Execução do Medusa no módulo FTP:**
   ```bash
   medusa -h 192.168.56.101 -U users.txt -P pass.txt -M ftp -t 6
   ```

   **Parâmetros utilizados:**
   - `-h 192.168.56.101`: define o host alvo.
   - `-U users.txt`: informa o arquivo com a lista de usuários.
   - `-P pass.txt`: informa o arquivo com a lista de senhas (correspondente a `wordlists/passwords.txt`).
   - `-M ftp`: seleciona o módulo de ataque para o protocolo FTP.
   - `-t 6`: define o uso de 6 *threads* simultâneas para acelerar os testes.

### Análise do Resultado

![Execução e resultado do Medusa no serviço FTP](../images/ftp/medusa-ftp-resultado.png)
*Figura 2 — Resultado do Medusa v2.3 no módulo `ftp` identificando a credencial `msfadmin:msfadmin`.*

A execução realizada em `15/12/2026` comprovou a descoberta de credencial válida no serviço FTP:

```text
2026-12-15 16:53:39 ACCOUNT FOUND: [ftp] Host: 192.168.56.101 User: msfadmin Password: msfadmin [SUCCESS]
```

O teste demonstrou que, na ausência de limitação de tentativas ou bloqueio por IP e diante de credenciais padrão (`msfadmin` / `msfadmin`), o serviço FTP fica imediatamente vulnerável à descoberta automatizada.

---

## 3. Teste 2 — Ataque em Formulário Web (DVWA)

### O que é DVWA
O **DVWA (*Damn Vulnerable Web Application*)** é uma aplicação web em PHP/MySQL desenvolvida intencionalmente com falhas de segurança para treinamento em testes de intrusão e defesa de aplicações web. No ambiente Metasploitable 2, sua página de login foi acessada em:

```text
http://192.168.56.101/dvwa/login.php
```

### Análise da Requisição HTTP POST no Navegador
Diferentemente de serviços como FTP ou SMB, formulários web exigem o mapeamento dos campos enviados na requisição HTTP e do comportamento de resposta da aplicação:

1. No navegador, abriu-se o **DevTools (`F12`)** na aba **Network**.
2. Foi realizada uma tentativa de login na página `/dvwa/login.php`.
3. Inspecionou-se a primeira requisição com método **POST** (aba **Request**) para identificar os parâmetros enviados pelo formulário:
   - `username`
   - `password`
   - `Login=Login`

### Comando Utilizado com o Módulo HTTP do Medusa
Com base nos campos observados, o teste foi estruturado utilizando o módulo `http` do Medusa:

```bash
# Comando base anotado durante o estudo
medusa -h <ip> -U users.txt -P pass.txt -M http \
-m PAGE:'/dvwa/login.php' \
-m FORM:'username=^USER^&password=^PASS^&Login=Login' \
-m FAIL:'Login failed' -t [N]

# Exemplo aplicado ao laboratório
medusa -h 192.168.56.101 -U users.txt -P pass.txt -M http \
-m PAGE:'/dvwa/login.php' \
-m FORM:'username=^USER^&password=^PASS^&Login=Login' \
-m FAIL:'Login failed' -t 6
```

> 📌 **Nota sobre a sintaxe nas anotações:** Nas anotações originais, o último parâmetro foi registrado como `-m 'FAIL-Login failed'` (e com espaço após `FORM:`). Caso seja necessário validar todos os subparâmetros suportados pelo módulo HTTP na versão instalada do Medusa, utilize o comando de inspeção também registrado nas notas:
> ```bash
> medusa -M http -q
> ```

**Explicação dos parâmetros específicos do módulo `http`:**
- `-M http`: seleciona o módulo HTTP do Medusa.
- `-m PAGE:'/dvwa/login.php'`: especifica o caminho da página de autenticação no servidor web.
- `-m FORM:'username=^USER^&password=^PASS^&Login=Login'`: define o corpo da requisição `POST`, no qual `^USER^` e `^PASS^` são substituídos dinamicamente pelos itens das wordlists.
- `FAIL` (`'Login failed'`): define a *string* esperada na resposta HTTP quando a autenticação falha, para que o Medusa diferencie erros de possíveis acertos.

### Dificuldade Encontrada e Risco de Falsos Positivos
Uma limitação crítica observada durante a prática com formulários web foi a **interpretação incorreta da resposta de falha pelo Medusa**:
- Quando o texto indicado como indicador de erro (`Login failed`) não é correspondido corretamente na resposta analisada pelo módulo HTTP (por exemplo, devido a redirecionamentos `302`, formato da resposta HTML, cookies ou tokens de sessão), o Medusa **interpreta que não houve falha e marca a tentativa inválida como login bem-sucedido**.
- Isso gera **falsos positivos**, reforçando que resultados automatizados em aplicações web precisam sempre ser validados manualmente.

### Mecanismos de Proteção Identificados
Aplicações web modernas costumam empregar controles que dificultam ou inviabilizam ataques simples via ferramentas como o Medusa:
- **Token CSRF** (*Cross-Site Request Forgery*): exige um token dinâmico único a cada carregamento do formulário.
- **Valores únicos por sessão** e **cookies obrigatórios**.
- **Limitação de tentativas de acesso** (*rate limiting* / bloqueio temporário).
- **CAPTCHA** para impedir automação.

### Evidências e Status do Teste 2
Não há capturas de tela registradas no Notion para o cenário do DVWA e **não foi comprovada autenticação bem-sucedida** nesse teste. As evidências visuais (página de login, aba Network do DevTools, requisição POST e saída do Medusa) estão pendentes de inclusão na pasta [`images/dvwa/`](../images/dvwa/).

---

## 4. Teste 3 — Ataque em Cadeia: Enumeração SMB e Password Spraying

### Conceito de SMB
O **SMB (*Server Message Block*)** é um protocolo de rede utilizado originalmente em ambientes Microsoft para compartilhamento de arquivos, pastas, impressoras e autenticação de usuários. Em sistemas Linux, esse protocolo é implementado por meio do **Samba** (presente nas portas `139/tcp` e `445/tcp` do Metasploitable 2).

### Cenário Simulado
O cenário simulou a etapa posterior a uma intrusão inicial na rede interna (por exemplo, após um ataque de phishing): uma vez identificado um servidor SMB ativo, busca-se primeiro **enumerar usuários existentes** e, em seguida, aplicar **Password Spraying** (testar uma mesma senha comum em vários usuários) para evitar bloqueios por tentativas repetidas contra uma única conta.

### Etapa 1 — Enumeração com Enum4linux

```bash
enum4linux -a 192.168.56.101 | tee enum4_output.txt
```

**Parâmetros utilizados:**
- `-a`: executa todas as técnicas simples de enumeração disponíveis (usuários, compartilhamentos, políticas de senha, informações de grupo/domínio).
- `| tee enum4_output.txt`: exibe a saída em tempo real no terminal enquanto salva o conteúdo no arquivo `enum4_output.txt`.
- Para leitura paginada do arquivo salvo: `less enum4_output.txt`.

![Enumeração de usuários com Enum4linux](../images/smb/enum4linux-usuarios.png)
*Figura 3 — Trecho da enumeração de usuários retornada pelo `enum4linux` no alvo `192.168.56.101`.*

Entre os usuários listados na saída do `enum4linux` (trecho transcrito em [`results/enum4linux-output.txt`](../results/enum4linux-output.txt)), foram identificados, por exemplo: `user` (`rid: 0xbba`), `msfadmin` (`rid: 0xbb8`), `service` (`rid: 0xbbc`), além de contas de sistema como `root`, `postgres`, `mysql`, `ftp` e `tomcat55`.

### Etapa 2 — Criação das Wordlists para Password Spraying

A partir dos usuários reais identificados na etapa anterior e de uma lista curta de senhas comuns:

```bash
echo -e "user\nmsfadmin\nservice" > smb_users.txt
echo -e "password\n123456\nWelcome123\nmsfadmin" > senhas_spray.txt
```

### Etapa 3 — Password Spraying com Medusa (`smbnt`)

```bash
medusa -h 192.168.56.101 -U smb_users.txt -P senhas_spray.txt -M smbnt -t 2 -T 50
```

**Explicação dos parâmetros:**
- `-U smb_users.txt`: lista de usuários enumerados via `enum4linux`.
- `-P senhas_spray.txt`: lista de senhas comuns para testar em cada usuário.
- `-M smbnt`: módulo do Medusa para autenticação em serviços SMB/Windows/Samba.
- `-t 2`: define 2 *threads* de execução simultânea por host.
- `-T 50`: permite testar até 50 hosts em paralelo (quando há múltiplos alvos configurados).

![Resultado ACCOUNT FOUND do Medusa no serviço SMB](../images/smb/medusa-smb-account-found.png)
*Figura 4 — Retorno `ACCOUNT FOUND` no módulo `smbnt` com indicação de acesso ao compartilhamento `ADMIN$`.*

Em `17/12/2026`, o Medusa retornou o seguinte achado:

```text
2026-12-17 14:22:45 ACCOUNT FOUND: [smbnt] Host: 192.168.56.101 User: msfadmin Password: msfadmin [SUCCESS (ADMIN$ - Access Allowed)]
```

O retorno **`ACCOUNT FOUND`** indica que a combinação `msfadmin` / `msfadmin` autenticou no serviço SMB, e o complemento **`SUCCESS (ADMIN$ - Access Allowed)`** sinaliza que a conta possui permissão sobre o compartilhamento administrativo `ADMIN$`.

### Etapa 4 — Validação com SMBClient

É fundamental distinguir entre a **descoberta automatizada pela ferramenta de força bruta** (Medusa) e a **validação prática do acesso** em um cliente real do protocolo. Para confirmar que a credencial funcionava efetivamente no servidor Samba, utilizou-se o `smbclient`:

```bash
smbclient -L //192.168.56.101 -U msfadmin
```

*(Observação: nas anotações textuais do Notion havia um link com `.102` em parte do comando, porém a captura de tela real do terminal comprova a execução exata contra `//192.168.56.101`.)*

![Validação de acesso SMB com SMBClient](../images/smb/smbclient-validacao.png)
*Figura 5 — Listagem de compartilhamentos do Metasploitable obtida com `smbclient` usando o usuário `msfadmin`.*

Após informar a senha obtida, o `smbclient` listou os compartilhamentos disponíveis no servidor `METASPLOITABLE` (`Samba 3.0.20-Debian`, grupo `WORKGROUP`), incluindo `print$`, `tmp`, `opt`, `IPC$`, `ADMIN$` e `msfadmin`, confirmando de forma prática a validade e o alcance da credencial encontrada.

---

> ⬅️ Anterior: [02 — Configuração do Laboratório](./02-configuracao-laboratorio.md) | ➡️ Próximo: [04 — Mitigações e Conclusão](./04-mitigacoes-e-conclusao.md)

# 01 — Conceitos Fundamentais de Pentest e Ataques de Força Bruta

Este documento aprofunda a base teórica estudada durante a formação em Cibersegurança da DIO, reunindo os conceitos de **Testes de Invasão (Pentest)**, **modelos de autorização**, **técnicas de força bruta** e **ferramentas de auditoria de credenciais**.

---

## 1. O que é Pentest (Penetration Test)

O **Pentest** (*Penetration Test* ou Teste de Invasão) é uma avaliação de segurança autorizada que busca identificar, validar e explorar vulnerabilidades em redes, sistemas e aplicações, com o objetivo de medir a eficácia dos controles existentes e propor melhorias.

Diferentemente de uma invasão maliciosa, o Pentest é conduzido sob regras previamente acordadas em contrato entre a organização contratante e o profissional de segurança (hacker ético), delimitando escopo, prazos, limites técnicos e responsabilidades.

### Equipes e Abordagens

- **Red Team:** atua na simulação de ataques reais para testar a capacidade de detecção e resposta da organização.
- **Blue Team:** atua na defesa, monitoramento, detecção e remediação de ameaças.
- **Purple Team:** promove a integração entre Red e Blue Team para acelerar a melhoria contínua das defesas.

Quanto ao nível de conhecimento prévio sobre o alvo, o Pentest costuma ser classificado em:

| Modalidade | Conhecimento do Alvo | Característica Principal |
| :--- | :--- | :--- |
| **White Box** | Total | Acesso prévio a arquitetura, credenciais, código-fonte ou documentação. |
| **Grey Box** | Parcial | Simula um atacante com algumas informações internas ou acesso limitado. |
| **Black Box** | Nenhum | Simula um atacante externo sem conhecimento prévio da infraestrutura. |

### Fases do Pentest (Baseadas no Framework PTES)

1. **Interações iniciais:** definição de escopo, prazos, limites e regras de engajamento.
2. **Coleta de informações:** reconhecimento do alvo, incluindo técnicas de **OSINT** (*Open Source Intelligence*).
3. **Modelagem das ameaças:** identificação de ativos críticos, objetivos e possíveis vetores de ataque.
4. **Análise de vulnerabilidades:** descoberta de falhas e configurações inseguras em serviços, sistemas e usuários.
5. **Exploração:** tentativa controlada de validar se as vulnerabilidades encontradas permitem acesso indevido.
6. **Pós-exploração:** avaliação do impacto e do nível de privilégio obtido após o acesso inicial.
7. **Relatório:** documentação técnica e gerencial das evidências, riscos e recomendações de correção.

---

## 2. Modelos de Autorização e Autenticação

Antes de testar mecanismos de login, é importante compreender como aplicações e serviços validam identidade e mantêm sessões:

### Autorização Stateless
Modelo em que **cada decisão de permissão é tomada apenas com base no contexto da solicitação atual**, sem manter estado ou sessão do usuário armazenada no servidor. Como as informações de autenticação precisam acompanhar cada requisição, falhas de proteção de canal, tokens ou validação por requisição aumentam a superfície de exposição.

### Autorização Stateful
Modelo em que o **servidor mantém informações sobre a sessão do usuário entre as requisições**, armazenando o estado da interação no lado do servidor (analogia de um ingresso validado que libera a permanência em uma área). Em formulários web tradicionais, cookies de sessão e tokens vinculados à sessão costumam influenciar diretamente como ferramentas automatizadas interagem com o login.

### Autorização Federada
Modelo que permite ao usuário acessar serviços usando credenciais emitidas por um **provedor de identidade confiável (IdP)**, evitando criar e gerenciar senhas isoladas em cada aplicação (por exemplo, autenticação via conta Google).

---

## 3. Ataques de Força Bruta e Variações

Um ataque de **Brute Force (Força Bruta)** consiste em testar, de maneira automatizada e repetitiva, combinações possíveis de credenciais (usuário e senha, chaves ou tokens) até localizar uma combinação válida. Esse método não depende necessariamente de falhas complexas de software, mas explora **senhas fracas, credenciais padrão, reutilização de senhas e ausência de limites de tentativas**.

![Diagrama dos tipos de ataque de força bruta](../images/tipos-ataque-brute-force.png)
*Figura 1 — Classificação entre Ataque de Dicionário, Ataque de Força Bruta Pura (Permutação) e Ataque Híbrido.*

### 3.1 Ataque de Dicionário (*Dictionary Attack*)
Testa senhas presentes em uma lista pré-definida (*wordlist*) contendo palavras comuns, senhas padrão, nomes, datas ou combinações conhecidas de vazamentos. É muito mais rápido que a força bruta pura, porém limitado ao conteúdo da lista utilizada.

### 3.2 Força Bruta Pura (*Pure Brute Force* / Permutação)
Testa **todas** as combinações possíveis de um conjunto de caracteres até encontrar a senha correta. Garante cobertura teórica completa para um determinado alfabeto e tamanho, mas o tempo necessário cresce exponencialmente conforme a senha fica mais longa e complexa.

### 3.3 Ataque Híbrido (*Hybrid Attack*)
Combina as duas estratégias anteriores: parte de palavras de um dicionário e aplica variações ou extensões com caracteres adicionais para ampliar a cobertura sem perder tanta eficiência. Entre as técnicas associadas estão:
- **Mangling Rules:** conjunto de regras de mutação e complexidade aplicado sobre palavras-base (substituições como `a -> @`, inclusão de anos/datas, maiúsculas/minúsculas).
- **Junção de Listas:** combinação de múltiplas listas (por exemplo, lista de palavras comuns + lista de sufixos numéricos) para gerar novas candidatas.

### 3.4 Password Spraying
Ao contrário do Brute Force tradicional (que testa muitas senhas contra uma mesma conta), o **Password Spraying** testa **uma mesma senha comum contra várias contas diferentes**. Essa técnica busca contornar mecanismos de bloqueio por conta (*account lockout*) disparados após poucas falhas consecutivas em um único usuário.

### 3.5 Credential Stuffing
Explora o hábito de reutilização de senhas: o atacante utiliza pares reais de **usuário e senha vazados em um serviço** para tentar autenticar automaticamente em outras plataformas ou serviços corporativos.

---

## 4. Comparativo Entre os Métodos

| Método | Estratégia | Velocidade | Risco de Bloqueio por Conta | Cenário Típico de Uso |
| :--- | :--- | :--- | :--- | :--- |
| **Força Bruta Pura** | Testa todas as permutações de caracteres | Muito baixa (em senhas longas) | Muito alto | Senhas curtas ou chaves simples |
| **Ataque de Dicionário** | Testa lista pré-definida (*wordlist*) | Alta | Alto (se muitos testes por conta) | Auditoria de senhas comuns ou padrão |
| **Ataque Híbrido** | Dicionário + regras de mutação/junção | Média | Alto | Senhas baseadas em palavras com sufixos/variações |
| **Password Spraying** | Poucas senhas comuns em muitos usuários | Média/Controlada | Baixo (se espaçado) | Ambientes corporativos (AD/SMB) com política de lockout |
| **Credential Stuffing** | Credenciais vazadas de outros serviços | Alta | Médio/Alto | Aplicações web e serviços expostos sem MFA |

---

## 5. Ferramentas de Auditoria Estudadas no Kali Linux

Durante os estudos preparatórios do desafio, foram comparadas diferentes ferramentas presentes ou utilizáveis no ecossistema do Kali Linux:

- **Medusa:** ferramenta modular de código aberto para testes de autenticação por força bruta em **rede**, com suporte a execução paralela em múltiplos protocolos (FTP, HTTP, SMB, SSH, entre outros). Foi a ferramenta principal do laboratório.
- **Hydra (THC Hydra):** alternativa clássica e amplamente usada em pentests para ataques de força bruta em rede contra diversos serviços (SSH, FTP, HTTP/HTTPS, SMB, Telnet e bancos de dados).
- **Ncrack:** ferramenta voltada à auditoria de autenticação em serviços de rede com controle de velocidade e conexões, porém menos adaptável para formulários web complexos.
- **John the Ripper:** focado na auditoria e quebra **offline** de senhas a partir de **hashes** extraídos (não realiza ataques diretamente contra serviços em rede).
- **WPScan:** scanner especializado exclusivamente em sites desenvolvidos com **WordPress** (enumeração de usuários, plugins, temas e vulnerabilidades conhecidas).
- **Patator:** ferramenta modular bastante flexível para testes automatizados de autenticação, permitindo controle refinado de respostas, mas que exige maior domínio técnico na configuração dos módulos.

---

> ⬅️ Voltar para o [README principal](../README.md) | ➡️ Próximo: [02 — Configuração do Laboratório](./02-configuracao-laboratorio.md)

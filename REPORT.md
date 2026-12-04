# Projeto Medusa — Relatório Técnico de Auditoria

**Data:** 03/12/2026
**Ambiente:** Kali Linux + Metasploitable 2 + DVWA 1.0.7
**Alvo:** 192.168.56.103
**Escopo:** Laboratório privado e controlado
**Categoria:** Auditoria de autenticação e análise de segurança

---

## 1. Resumo executivo

O Projeto Medusa avaliou mecanismos de autenticação, exposição de serviços e configurações de segurança em um ambiente deliberadamente vulnerável.

Foram realizadas atividades de reconhecimento com Nmap, testes controlados de autenticação FTP, enumeração SMB e análise estática do código PHP do DVWA.

Os resultados confirmaram:

- Serviços legados expostos no alvo.
- Autenticação anônima FTP permitida.
- Credencial fraca válida no serviço FTP.
- Enumeração anônima de informações SMB.
- Listagem anônima do compartilhamento SMB `tmp`.
- SMBv1 habilitado e assinatura SMB desabilitada.
- Transmissão de credenciais por GET no formulário DVWA.
- Uso de MD5 e atraso fixo após falha no código PHP analisado.

O teste de autenticação SMB com Medusa foi inconclusivo e não é apresentado como sucesso ou falha definitiva.

## 2. Escopo e ambiente

| Componente | Descrição |
|---|---|
| Máquina de auditoria | Kali Linux |
| Máquina-alvo | Metasploitable 2 |
| Aplicação web | DVWA 1.0.7 |
| Rede | 192.168.56.0/24 |
| IP do alvo | 192.168.56.103 |

Ferramentas utilizadas:

- Nmap
- Medusa
- enum4linux
- smbclient
- Cliente FTP
- Navegador web
- Inspeção manual de código PHP

Todos os testes foram realizados no laboratório privado.

## 3. Evidências e resultados

### 3.1 Reconhecimento de serviços

O reconhecimento foi realizado com Nmap, utilizando detecção de versões e scripts padrão.

Principais serviços identificados:

| Porta | Serviço | Versão identificada |
|---|---|---|
| 21 | FTP | vsftpd 2.3.4 |
| 22 | SSH | OpenSSH 4.7p1 |
| 23 | Telnet | Telnet |
| 25 | SMTP | Postfix |
| 80 | HTTP | Apache 2.2.8 |
| 139/445 | SMB | Samba 3.0.20 |
| 3306 | MySQL | 5.0.51a |
| 5432 | PostgreSQL | 8.3.x |
| 5900 | VNC | VNC |
| 8180 | HTTP | Tomcat 5.5 |

**Evidência:** `evidence/scans/nmap-services-2026-12-03.txt`

**Impacto:** a presença de serviços legados aumenta a superfície de exposição e exige revisão de necessidade, configuração e atualização.

**Limitação:** identificação de versão não comprova, isoladamente, que um serviço seja explorável.

### 3.2 FTP — autenticação anônima

**Resultado confirmado:**

- Autenticação anônima aceita.
- Resposta do servidor: `230 Login successful`.
- Diretório inicial `/`.
- Nenhum arquivo foi listado durante a inspeção.

**Impacto:** acesso anônimo pode expor recursos que deveriam exigir autenticação.

**Limitação:** não foi comprovado acesso a arquivos sensíveis nem capacidade de escrita.

**Evidência:** `evidence/medusa-ftp.txt`

### 3.3 FTP — credencial fraca

Foi realizado um teste controlado com uma lista pequena de usuários e senhas fictícias do laboratório.

**Resultado confirmado:**

- O Medusa identificou uma autenticação válida para a conta FTP.
- A autenticação foi confirmada manualmente pelo cliente FTP.

**Impacto:** credenciais fracas podem permitir acesso não autorizado aos recursos disponíveis para uma conta.

**Limitação:** o teste utilizou encerramento no primeiro sucesso. Portanto, não representa validação de todas as combinações da lista.

**Evidência:** `evidence/medusa-ftp.txt`

### 3.4 SMB — enumeração e compartilhamentos

**Resultados confirmados:**

- Sessão anônima/guest aceita.
- Enumeração de nomes de contas.
- Compartilhamentos identificados: `print$`, `tmp`, `opt`, `IPC$` e `ADMIN$`.
- Listagem anônima do compartilhamento `tmp` permitida.
- Acesso à árvore do compartilhamento `opt` negado com `NT_STATUS_ACCESS_DENIED`.

**Impacto:** enumeração e acesso anônimo podem revelar informações sobre usuários e recursos internos.

**Limitação:** nomes enumerados não comprovam autenticação válida. A listagem de `tmp` não comprova acesso a dados sensíveis.

**Evidência:** `evidence/smb-anonymous-access.txt`

### 3.5 SMB — protocolo e assinatura

A inspeção identificou:

- SMBv1 habilitado.
- Samba 3.0.20-Debian.
- Assinatura de mensagens SMB desabilitada.
- Conta guest utilizada durante a inspeção.

**Impacto:** SMBv1 é legado e a ausência de assinatura reduz proteções importantes em determinados cenários de comunicação.

**Limitação:** a configuração identificada não comprova interceptação, adulteração de tráfego ou comprometimento.

**Evidência:** `evidence/scans/smb-security-2026-12-03.txt`

### 3.6 SMB — teste de autenticação com Medusa

Foi executado um teste controlado com o módulo `smbnt`.

**Resultado:**

- O módulo foi identificado.
- Foram observadas mensagens relacionadas à negociação de senha criptografada e assinaturas de segurança.
- Não foi obtida autenticação bem-sucedida.
- A validação cruzada da credencial FTP no SMB retornou `NT_STATUS_LOGON_FAILURE`.

**Impacto:** não foi demonstrado acesso SMB com a credencial testada.

**Limitação:** o comportamento de negociação do protocolo tornou o resultado do Medusa inconclusivo. Não é correto afirmar que todas as credenciais foram rejeitadas.

**Evidências:**
- `evidence/medusa-smb-spray-01.txt`
- `evidence/smb-credential-validation.txt`

### 3.7 DVWA — análise HTTP

Aplicação: DVWA 1.0.7.

Configuração observada:

- Security Level: HIGH.
- PHPIDS: DISABLED.

O formulário Brute Force utiliza o método GET e os parâmetros:

- `username`
- `password`
- `Login`

A resposta observada para autenticação inválida foi:

`Username and/or password incorrect.`

**Impacto:** credenciais transmitidas em URLs podem aparecer no histórico do navegador, logs e outros registros que armazenam URLs.

**Limitação:** HTTP 200 indica processamento da requisição, não autenticação bem-sucedida. Uma única tentativa não comprova resistência ou vulnerabilidade a tentativas repetidas.

**Evidências:**
- `evidence/dvwa-security.txt`
- `evidence/dvwa-brute-force-analysis.txt`

### 3.8 DVWA — análise estática do PHP

O código-fonte disponibilizado para o módulo Brute Force no nível HIGH foi analisado.

Achados:

1. Uso de `stripslashes()` e `mysql_real_escape_string()`.
2. Consulta SQL construída por concatenação de strings.
3. Aplicação de MD5 à senha.
4. Uso de `sleep(3)` após falha de autenticação.
5. Ausência de controle explícito de taxa de tentativas no trecho analisado.
6. Ausência de bloqueio de conta explícito no trecho analisado.
7. Inserção de `$user` e `$avatar` no HTML sem escape contextual.

**Impacto:**

- MD5 é inadequado para armazenamento moderno de senhas.
- Consultas concatenadas são uma prática insegura.
- Atraso fixo não substitui rate limiting.
- Saída HTML sem escape contextual pode criar risco de XSS se os valores forem controláveis.

**Limitação:** análise restrita ao trecho PHP fornecido. Não comprova exploração de SQL injection ou XSS nem representa auditoria completa da aplicação.

**Evidência:** código-fonte analisado e registro em `evidence/dvwa-brute-force-analysis.txt`.

## 4. Resumo dos achados

| Achado | Situação |
|---|---|
| Serviços legados expostos | Confirmado |
| Autenticação anônima FTP | Confirmado |
| Credencial fraca FTP | Confirmado |
| Enumeração SMB anônima | Confirmado |
| Listagem SMB `tmp` | Confirmado |
| Acesso SMB `opt` | Negado |
| SMBv1 habilitado | Confirmado |
| Assinatura SMB desabilitada | Confirmado |
| Autenticação SMB via Medusa | Inconclusiva |
| Credenciais via GET no DVWA | Confirmado |
| Uso de MD5 no PHP | Confirmado |
| Atraso fixo de três segundos | Confirmado |
| Rate limiting efetivo | Não demonstrado |
| XSS explorável | Não demonstrado |
| SQL injection explorável | Não demonstrado |

## 5. Recomendações de correção

### FTP

- Desabilitar autenticação anônima quando desnecessária.
- Exigir senhas fortes e exclusivas.
- Restringir permissões e acesso por rede.
- Preferir SFTP ou FTPS quando necessário.
- Monitorar autenticações e acessos.

### SMB

- Desabilitar SMBv1.
- Habilitar assinatura SMB conforme a compatibilidade.
- Desabilitar sessões guest desnecessárias.
- Restringir compartilhamentos e permissões.
- Atualizar Samba para uma versão suportada.

### Aplicação web

- Utilizar POST em vez de GET para envio de credenciais.
- Utilizar HTTPS.
- Substituir MD5 por `password_hash()` e `password_verify()`.
- Utilizar PDO ou MySQLi com consultas parametrizadas.
- Implementar rate limiting e monitoramento de tentativas.
- Aplicar escape contextual nas saídas HTML.
- Validar e restringir valores utilizados em atributos HTML.
- Atualizar PHP, Apache e dependências.

### Autenticação

- Limitação de tentativas por conta e origem.
- Atraso progressivo com limites adequados.
- Proteção contra enumeração de usuários.
- Registro e alerta de tentativas suspeitas.
- MFA para contas sensíveis.

## 6. Limitações gerais

- Ambiente deliberadamente vulnerável e isolado.
- Testes restritos ao alvo `192.168.56.103`.
- Não houve exploração de todos os serviços identificados.
- Não houve auditoria completa de todos os arquivos da aplicação.
- O teste SMB com Medusa foi inconclusivo.
- O teste FTP encerrou no primeiro sucesso.
- Não foram realizados testes de carga ou negação de serviço.
- Não foi demonstrado comprometimento de sistemas externos.

## 7. Conclusão

O Projeto Medusa demonstrou, em laboratório controlado, como configurações legadas e mecanismos fracos de autenticação podem aumentar a exposição de serviços e aplicações.

Os resultados mais relevantes foram a autenticação anônima FTP, a validação de uma credencial fraca no FTP, a enumeração SMB e a identificação de práticas inseguras no código PHP do DVWA.

O projeto também reforçou a importância de diferenciar resultados confirmados de resultados inconclusivos, evitando conclusões que não sejam sustentadas pelas evidências.

**Status:** auditoria laboratorial documentada.

**Projeto:** Medusa
**Categoria:** Cybersecurity / Blue Team / Authentication Security

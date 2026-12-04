# Medusa — Authentication Security Audit Lab

Laboratório prático de auditoria de autenticação e análise de segurança utilizando Kali Linux, Metasploitable 2 e Damn Vulnerable Web Application (DVWA).

O projeto documenta atividades de reconhecimento, enumeração de serviços, validação controlada de credenciais, análise de compartilhamentos SMB e inspeção de código PHP.

> **Aviso:** projeto exclusivamente educacional. Os testes foram realizados em ambiente virtual privado e controlado. Não utilize ferramentas ou técnicas contra sistemas sem autorização explícita.

## Objetivos

- Praticar reconhecimento de serviços com Nmap.
- Avaliar configurações de autenticação FTP.
- Identificar exposição de recursos SMB.
- Realizar testes controlados com Medusa.
- Analisar mecanismos de autenticação de aplicações web.
- Interpretar evidências e limitações técnicas.
- Produzir documentação técnica de segurança.

## Ambiente

| Componente | Configuração |
|---|---|
| Sistema de auditoria | Kali Linux |
| Sistema-alvo | Metasploitable 2 |
| Aplicação web | DVWA 1.0.7 |
| Rede | VirtualBox — rede privada |
| IP do alvo | `192.168.56.103` |
| Reconhecimento | Nmap |
| Testes de autenticação | Medusa |
| Enumeração SMB | enum4linux / smbclient |

## Estrutura do projeto

```text
medusa-kali-bruteforce-lab/
├── evidence/
│   ├── scans/
│   │   ├── nmap-services-2026-12-03.txt
│   │   └── smb-security-2026-12-03.txt
│   ├── screenshots/
│   ├── dvwa-brute-force-analysis.txt
│   ├── dvwa-security.txt
│   ├── medusa-ftp.txt
│   ├── medusa-smb-spray-01.txt
│   ├── smb-anonymous-access.txt
│   └── smb-credential-validation.txt
├── wordlists/
│   ├── passwords.txt
│   └── users.txt
├── README.md
└── REPORT.md
```

## Metodologia

### 1. Reconhecimento

Identificação de serviços e versões disponíveis no alvo por meio do Nmap.

### 2. Auditoria FTP

Verificação de autenticação anônima e validação controlada de credenciais fictícias do laboratório.

Resultados:

- Autenticação anônima aceita.
- Credencial fraca válida identificada.
- Autenticação confirmada manualmente.

### 3. Auditoria SMB

Enumeração de usuários e compartilhamentos.

Resultados:

- Sessão anônima/guest aceita.
- Compartilhamento `tmp` permitiu listagem.
- Compartilhamento `opt` negou acesso.
- SMBv1 identificado.
- Assinatura SMB desabilitada.

O teste de autenticação SMB com Medusa foi inconclusivo devido ao comportamento de negociação do protocolo.

### 4. Análise DVWA

Aplicação analisada: DVWA 1.0.7.

Configuração observada:

- Security Level: HIGH.
- PHPIDS: DISABLED.

Achados no código PHP do módulo Brute Force:

- Credenciais transmitidas por GET.
- Uso de MD5 para a senha.
- Consulta SQL construída por concatenação.
- Atraso fixo de três segundos após falha.
- Ausência de rate limiting explícito no trecho analisado.
- Saída HTML sem escape contextual.

## Principais resultados

| Área | Resultado |
|---|---|
| Reconhecimento | Serviços legados identificados |
| FTP | Login anônimo permitido |
| FTP | Credencial fraca validada |
| SMB | Enumeração anônima permitida |
| SMB | Listagem de `tmp` permitida |
| SMB | SMBv1 habilitado |
| SMB | Assinatura desabilitada |
| DVWA | Credenciais transmitidas via GET |
| DVWA | Uso de MD5 identificado |
| DVWA | Atraso fixo de três segundos |

## Limitações

- O teste SMB com Medusa foi inconclusivo.
- O teste FTP encerrou no primeiro sucesso.
- Identificação de versões não comprova exploração.
- A inspeção PHP abrangeu somente o trecho disponibilizado.
- Não foram realizados testes de negação de serviço.
- Nenhum sistema externo foi testado.

## Recomendações

- Desabilitar autenticação anônima desnecessária.
- Remover SMBv1 e habilitar assinatura SMB.
- Utilizar senhas fortes e autenticação multifator.
- Atualizar serviços e aplicações legadas.
- Utilizar `password_hash()` e `password_verify()`.
- Utilizar consultas parametrizadas.
- Implementar rate limiting.
- Utilizar HTTPS e POST para autenticação.
- Aplicar escape contextual de saída HTML.
- Monitorar tentativas de autenticação.

## Competências desenvolvidas

- Linux e administração de laboratório.
- Reconhecimento de serviços e portas.
- Auditoria de autenticação.
- Análise de FTP e SMB.
- Utilização de Nmap e Medusa.
- Análise estática de código PHP.
- Interpretação de evidências.
- Documentação técnica de segurança.

## Evidências

As saídas originais dos testes estão organizadas em `evidence/`.

Antes de publicar, remova cookies, tokens, sessões, credenciais e informações sensíveis.

O relatório técnico completo está em [`REPORT.md`](REPORT.md).

## Aviso legal

Este projeto foi desenvolvido para aprendizado e pesquisa em cibersegurança, exclusivamente em laboratório privado.

Qualquer utilização das ferramentas em sistemas de terceiros deve possuir autorização expressa e escopo definido.

---

**Projeto:** Medusa
**Categoria:** Cybersecurity / Blue Team / Authentication Security
**Status:** Laboratório documentado
**Data:** Dezembro de 2026

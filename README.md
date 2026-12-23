# Simulação de Ataques de Força Bruta com Kali Linux e Medusa

Projeto prático desenvolvido para o desafio da **DIO (Digital Innovation One)** com foco em segurança ofensiva e defensiva: simulação de ataques de força bruta e *password spraying* em ambiente controlado utilizando **Kali Linux**, **Medusa**, **Metasploitable 2** e **DVWA**, além da proposição de medidas de mitigação.

> [!CAUTION]
> **Aviso Ético:** Todos os testes e comandos documentados neste repositório foram executados exclusivamente em um **ambiente de laboratório isolado (máquinas virtuais em rede Host-Only)**, para fins estritamente educacionais. Nunca execute testes de invasão sem autorização explícita.

---

## 🎯 Objetivos de Aprendizagem

- Compreender ataques de força bruta em diferentes serviços (**FTP**, **Web Form / DVWA**, **SMB**);
- Utilizar o **Kali Linux** e a ferramenta **Medusa** para auditoria de segurança em ambiente controlado;
- Praticar enumeração de usuários e *password spraying*;
- Documentar evidências técnicas de forma clara e estruturada;
- Propor medidas práticas de mitigação e endurecimento (*hardening*).

---

## 🖥️ Topologia do Ambiente

O laboratório foi montado no **VirtualBox** com duas máquinas virtuais configuradas em rede isolada (**Placa Exclusiva de Hospedeiro / Host-Only**):

| Máquina Virtual | Função | Sistema / Aplicação | IP no Laboratório |
| :--- | :--- | :--- | :--- |
| **Atacante** | Execução dos testes | Kali Linux | `<IP_KALI>` |
| **Alvo** | Ambiente vulnerável | Metasploitable 2 + DVWA | `192.168.56.101` |

### Estrutura do Repositório

```text
dio-pentest-medusa-lab/
├── README.md
├── wordlists/
│   ├── usuarios.txt
│   └── senhas.txt
└── images/
    ├── 01-nmap-scan.png
    ├── 02-medusa-ftp.png
    ├── 03-dvwa-hydra.png
    ├── 04-dvwa-acesso.png
    ├── 05-smb-enum4linux.png
    └── 06-smb-spraying.png
```

---

## 🔍 Etapa 1: Reconhecimento Inicial

Antes de iniciar os ataques, foi verificada a conectividade entre as VMs (`ping`) e realizada uma varredura de portas com o **Nmap** para confirmar os serviços ativos no alvo:

```bash
nmap -sV -p 21,80,139,445 192.168.56.101
```

* `-sV`: detecta as versões dos serviços em execução.
* `-p 21,80,139,445`: restringe a varredura às portas dos serviços alvo (FTP, HTTP e SMB).

![Varredura Nmap](images/01-nmap-scan.png)

---

## ⚔️ Etapa 2: Cenários de Ataque Simulados

Foram utilizadas wordlists enxutas localizadas em [`wordlists/usuarios.txt`](wordlists/usuarios.txt) e [`wordlists/senhas.txt`](wordlists/senhas.txt) para validação rápida do laboratório.

### Cenário 1: Força Bruta em FTP (Porta 21)

Teste automatizado contra o serviço FTP do Metasploitable 2 utilizando o módulo `ftp` do Medusa:

```bash
medusa -h 192.168.56.101 -U wordlists/usuarios.txt -P wordlists/senhas.txt -M ftp -t 4
```

* `-h`: endereço IP do alvo.
* `-U` / `-P`: arquivos com listas de usuários e senhas.
* `-M ftp`: seleciona o módulo FTP.
* `-t 4`: define 4 *threads* simultâneas.

**Validação de acesso:** após identificar a credencial (`[SUCCESS]`), o acesso foi confirmado conectando diretamente ao servidor:

```bash
ftp 192.168.56.101
```

![Ataque Medusa FTP e Validação](images/02-medusa-ftp.png)

---

### Cenário 2: Força Bruta em Formulário Web – DVWA (Porta 80)

O **DVWA (Damn Vulnerable Web Application)** foi acessado em `http://192.168.56.101/dvwa`.

Durante os testes iniciais com o módulo `web-form` do Medusa contra `/dvwa/login.php`, foi observado o retorno `error code 302`, pois a página de login do DVWA responde com um redirecionamento HTTP `302 Found` (`Location: login.php` na falha e `Location: index.php` no sucesso) em vez de `200 OK`.

Para lidar nativamente com o redirecionamento `302` no formulário de login, foi utilizado o **Hydra** (`http-post-form`), verificando o redirecionamento para `index.php` (`S=index.php`):

```bash
hydra -L wordlists/usuarios.txt -P wordlists/senhas.txt 192.168.56.101 http-post-form "/dvwa/login.php:username=^USER^&password=^PASS^&Login=Login:S=index.php" -t 6
```

* `-L` / `-P`: listas de usuários e senhas.
* `http-post-form`: módulo do Hydra para formulários HTML enviados via POST.
* `^USER^` / `^PASS^`: marcadores onde o Hydra injeta cada usuário e senha testados.
* `S=index.php`: critério de sucesso indicando redirecionamento para `index.php`.
* `-t 6`: define 6 tarefas simultâneas.

![Hydra no Formulário Web DVWA](images/03-dvwa-hydra.png)

**Validação de acesso:** login efetuado com sucesso no painel do DVWA utilizando a senha descoberta.

![Acesso Validado no DVWA](images/04-dvwa-acesso.png)

---

### Cenário 3: Enumeração de Usuários e Password Spraying em SMB (Portas 139/445)

Diferente da força bruta tradicional, o **Password Spraying** testa poucas senhas comuns contra uma lista de vários usuários válidos, reduzindo a chance de bloqueio de contas.

**1. Enumeração de usuários com `enum4linux`:**

```bash
enum4linux -U 192.168.56.101
```

![Enumeração SMB com enum4linux](images/05-smb-enum4linux.png)

**2. Password Spraying com Medusa (`smbnt`):**

```bash
medusa -h 192.168.56.101 -U wordlists/usuarios.txt -p msfadmin -M smbnt
```

**3. Validação de acesso com `smbclient`:**

```bash
smbclient -L //192.168.56.101 -U msfadmin
```

![Password Spraying SMB e Validação](images/06-smb-spraying.png)

---

## 🛡️ Etapa 3: Recomendações de Mitigação

| Vetor / Serviço | Vulnerabilidade Explorada | Medidas de Mitigação Recomendadas |
| :--- | :--- | :--- |
| **FTP (Porta 21)** | Credenciais fracas, ausência de limite de tentativas e tráfego em texto claro | Substituir FTP por **SFTP/SCP**; desabilitar acesso anônimo; implementar **Fail2Ban** para bloquear IPs após falhas consecutivas; aplicar política de senhas fortes. |
| **Formulário Web (DVWA)** | Ausência de proteção contra automação e *brute force* | Implementar **Rate Limiting** e bloqueio temporário por IP/conta; adicionar **CAPTCHA** após tentativas falhas; habilitar **MFA (Autenticação Multifator)**; usar tokens anti-CSRF e HTTPS. |
| **SMB (Portas 139/445)** | Enumeração de usuários exposta e senhas previsíveis | Desabilitar **SMBv1** e restringir o protocolo à rede interna/VPN; habilitar **SMB Signing**; configurar **Account Lockout Policy** (bloqueio após *N* tentativas); impedir enumeração anônima (`restrict anonymous`). |

---

## 📚 Conclusão

A prática demonstrou na prática como credenciais fracas e serviços expostos sem controle de taxa de requisições facilitam o comprometimento de sistemas. Ao mesmo tempo, evidenciou que medidas simples de defesa em camadas — como bloqueio por tentativas, MFA, desativação de protocolos legados e senhas robustas — elevam drasticamente a resiliência do ambiente.

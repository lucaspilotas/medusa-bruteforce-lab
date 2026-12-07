# Lab de Pentest: Força Bruta com Medusa (Kali Linux + Metasploitable 2 + DVWA)

Laboratório prático de segurança ofensiva, montado em VirtualBox com rede
isolada (Host-only), simulando três cenários de ataque de força bruta
contra serviços e aplicações propositalmente vulneráveis. O projeto inclui
reconhecimento, execução dos ataques, validação do acesso obtido e
recomendações de mitigação para cada cenário.

> ⚠️ **Aviso:** este laboratório foi executado exclusivamente em ambiente
> isolado (rede host-only, sem acesso à internet durante os testes),
> contra máquinas intencionalmente vulneráveis (Metasploitable 2 e DVWA).
> As técnicas aqui descritas nunca devem ser aplicadas contra sistemas
> reais sem autorização explícita.

## Objetivo

Implementar, documentar e compartilhar um projeto prático utilizando Kali
Linux e a ferramenta Medusa, em conjunto com ambientes vulneráveis
(Metasploitable 2 e DVWA), para simular cenários de ataque de força bruta
e exercitar medidas de prevenção.

## Estrutura do repositório

```
.
├── README.md
├── wordlists/
│   ├── users.txt            # usuários de teste
│   ├── passwords.txt        # senhas de teste (força bruta)
│   └── spray_passwords.txt  # senhas comuns (password spraying)
├── scripts/
│   ├── dvwa_bruteforce.py   # força bruta no DVWA com suporte a token CSRF
│   └── smb_spray.sh         # automação do password spraying em SMB
└── images/                  # capturas de tela do laboratório
```

## Ambiente de testes

| VM | Função | IP |
|---|---|---|
| Kali Linux (usuário `lxavier`) | Máquina atacante | `192.168.56.101` |
| Metasploitable 2 | Alvo vulnerável (FTP, SMB, DVWA) | `192.168.56.XXX` *(preencher com o IP real)* |

- Ambas as VMs configuradas apenas com **Adapter 1 em modo Host-only**
  (VirtualBox Host-Only Ethernet Adapter), sem pastas compartilhadas,
  clipboard, drag-and-drop, USB ou porta serial habilitados.
- O NAT (Adapter 2) no Kali foi usado apenas temporariamente, para
  instalar o DVWA e suas dependências (Apache, MariaDB, PHP), e
  desativado antes da execução dos ataques — mantendo o laboratório
  isolado durante os testes.
- Conectividade validada com `ping` entre as VMs antes de iniciar.

## Cenário 1 — Força bruta em FTP (vsftpd)

### Reconhecimento

```bash
nmap -p 21 -sV 192.168.56.XXX
```

![Reconhecimento do serviço FTP](images/01-ftp-nmap.png)

### Ataque com Medusa

```bash
medusa -h 192.168.56.XXX -U wordlists/users.txt -P wordlists/passwords.txt -M ftp -t 4
```

![Execução do Medusa contra o FTP](images/02-ftp-medusa.png)

### Validação do acesso

```bash
ftp 192.168.56.XXX
```

![Login FTP validado com a credencial encontrada](images/03-ftp-login.png)

### Resultado

- Credencial encontrada: `USUARIO:SENHA` *(preencher)*
- Tempo aproximado de execução: *(preencher)*

### Mitigação recomendada

- Desabilitar login anônimo e remover usuários padrão de teste.
- Implementar bloqueio de conta após N tentativas falhas (ex.: `fail2ban`).
- Substituir FTP por SFTP/FTPS com autenticação baseada em certificados.
- Monitorar e alertar sobre múltiplas tentativas de login falhas
  (`/var/log/vsftpd.log`).

## Cenário 2 — Automação de tentativas em formulário web (DVWA)

### Reconhecimento do formulário

Identificação dos campos do formulário de login (`username`, `password`,
`Login`) e do token CSRF (`user_token`) via DevTools do navegador (F12 >
Network).

![Inspeção do formulário de login do DVWA](images/04-dvwa-form.png)

### Ataque

Com Medusa (módulo `web-form`):

```bash
medusa -h 192.168.56.XXX -U wordlists/users.txt -P wordlists/passwords.txt \
  -M web-form \
  -m FORM:"/dvwa/login.php:username=^USER^&password=^PASS^&Login=Login:F=Login failed" \
  -T 4
```

Ou, quando o DVWA exige renovação do token CSRF a cada tentativa, com o
script auxiliar em Python:

```bash
python3 scripts/dvwa_bruteforce.py --host 192.168.56.XXX --user admin --wordlist wordlists/passwords.txt
```

![Execução do ataque contra o formulário do DVWA](images/05-dvwa-attack.png)

### Validação

![Login no DVWA com a credencial encontrada](images/06-dvwa-login.png)

### Resultado

- Credencial encontrada: `USUARIO:SENHA` *(preencher)*
- Nível de segurança do DVWA testado: *(Low / Medium / High)*

### Mitigação recomendada

- Implementar CAPTCHA após algumas tentativas falhas.
- Rate limiting por IP/usuário (ex.: ModSecurity ou middleware da aplicação).
- Bloqueio temporário de conta após tentativas consecutivas.
- Autenticação multifator (MFA).
- Garantir que tokens CSRF realmente invalidem sessões antigas a cada uso.

## Cenário 3 — Password spraying em SMB com enumeração de usuários

### Enumeração de usuários

```bash
nmap -p 139,445 --script smb-enum-users 192.168.56.XXX
enum4linux -U 192.168.56.XXX
```

![Enumeração de usuários via SMB](images/07-smb-enum.png)

### Password spraying

Diferente do brute force tradicional (muitas senhas por usuário), o
password spraying testa poucas senhas comuns contra muitos usuários,
reduzindo o risco de bloqueio de conta:

```bash
./scripts/smb_spray.sh 192.168.56.XXX wordlists/users.txt wordlists/spray_passwords.txt 30
```

![Execução do password spraying contra o SMB](images/08-smb-spray.png)

### Validação

```bash
smbclient -L //192.168.56.XXX -U usuario_encontrado%senha_encontrada
```

![Acesso validado via SMB](images/09-smb-access.png)

### Resultado

- Credencial encontrada: `USUARIO:SENHA` *(preencher)*

### Mitigação recomendada

- Política de bloqueio de conta (lockout threshold) com janela de observação.
- Desabilitar SMBv1 e enumeração anônima (`restrict anonymous`).
- Monitoramento de eventos de autenticação (SIEM) para detectar padrões de
  spraying (muitos usuários, poucas senhas, curto intervalo entre tentativas).
- Políticas de senha forte combinadas com MFA quando possível.

## Conclusão

Este laboratório permitiu exercitar, de forma controlada e isolada, os
principais vetores de ataque de força bruta (FTP, formulário web e SMB),
reforçando tanto a perspectiva ofensiva (reconhecimento com Nmap e uso do
Medusa) quanto a defensiva (políticas de bloqueio, MFA, monitoramento e
hardening de serviços). O exercício contribuiu para consolidar
conhecimentos práticos em segurança de redes, complementando a atuação
em suporte técnico com uma base mais sólida em testes de intrusão.

## Licença e uso responsável

Este material é fornecido apenas para fins educacionais em ambiente de
laboratório controlado. O autor não se responsabiliza pelo uso indevido
das técnicas aqui descritas.

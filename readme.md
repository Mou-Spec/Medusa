# ⚠️ Aviso Ético (Disclaimer)

> **Este projeto foi desenvolvido exclusivamente para fins educacionais**, em um ambiente de laboratório isolado e controlado (rede Host-Only no VirtualBox).
>
> Todos os testes foram realizados contra máquinas virtuais **intencionalmente vulneráveis** (Metasploitable 2 e DVWA), de minha propriedade, sem qualquer conexão com a internet.
>
> **Nunca realize ataques de força bruta contra sistemas sem autorização prévia e por escrito.** O uso indevido dessas técnicas é crime (no Brasil, conforme a Lei nº 12.737/2012 — Lei Carolina Dieckmann, e o Marco Civil da Internet). O autor não se responsabiliza por qualquer uso indevido deste material.

---

## 🎯 Objetivo

Demonstrar, na prática, como funcionam ataques de força bruta em diferentes serviços (FTP, Web e SMB), utilizando o **Medusa** no Kali Linux, além de propor medidas de mitigação para cada cenário.

---

## 🖥️ Ambiente do Laboratório

| Máquina | Sistema | IP | Função |
|---------|---------|-----|--------|
| Atacante | Kali Linux | `192.168.56.102` | Execução dos ataques |
| Alvo 1 | Metasploitable 2 | `192.168.56.101` | Alvo (FTP/SMB) |
| Alvo 2 | DVWA (em container/VM) | `192.168.56.101` | Alvo (Web) |

**Configuração de rede:** VirtualBox → `Host-Only Adapter`

### 🛠️ Ferramentas Utilizadas
- [Kali Linux](https://www.kali.org/)
- [Medusa](https://github.com/jmk-foofus/medusa)
- [DVWA](https://github.com/digininja/DVWA)


---

## 🚀 Cenários Executados

### 1️⃣ Força Bruta em FTP (Metasploitable 2)

**Wordlist utilizada:** `documents/users.txt` + `documents/passwords.txt`

**Comando executado:**
```bash
medusa -h 192.168.56.101 -M ftp -U users.txt -P passwords.txt -f 
```

-h: Especifica o alvo do ataque ou seja seu endereço IP, aqui sendo o Ip do Metasploitable 

-U: Aponta para um arquivo de texto que contém a lista de nomes do usuário a serem testados, um por linha

-P: Aponta para um arquivo de texto que contém a lista de senhas a serem testadas, uma por linha. 

-f: Diz ao Medusa para parar o ataque no alvo atual assim que encontrar a primeira combinação válida de usuário e senha. Sem essa flag, ele continuaria testando todas as outras combinações da sua lista

**Resultado Esperado:**
ACCOUNT FOUND: [ftp] Host: 192.168.56.101 User: msfadmin Password: msfadmin [SUCCESS]

**Validação de Sucesso:**
ftp 192.168.56.101
# Login com msfadmin / msfadmin

### 1️⃣ Password Spraying em SMB (Metasploitable 2)

O que é password spraying? Diferente do brute force tradicional (que testa muitas senhas contra um único usuário), o spraying testa uma (ou poucas) senhas comuns contra muitos usuários. Essa estratégia evita o bloqueio de conta (account lockout) e é especialmente eficaz em ambientes corporativos onde senhas fracas são reutilizadas.

**confirmando que as portas SMB estão abertas no alvo:**

```bash
nmap -p 139,445 192.168.56.101
```

**Enumeração do úsuario**

```bash
enum4linux -A 192.168.56.101 | tee enum_users.txt
```

-A: executa todas as verificações de enumeração de uma vez.

| tee enum_users.txt: exibe a saída na tela ao mesmo tempo em que salva no arquivo enum_users.txt.

**Ataque com Medusa (Password Spraying):**

```bash
medusa -h 192.168.56.101 -M smbnt -U users_enum.txt -p passwords.txt -t 2 -f
```

-t 2	: Reduz para 2 threads, tornando o ataque mais lento e discreto (evita sobrecarga e possíveis lockouts)

**Validação com smbclient:**

```bash
smbclient -L //192.168.56.101 -U msfadmin%msfadmin
```

-L //<IP>: lista os compartilhamentos disponíveis no alvo.

-U usuario%senha: autentica com a credencial descoberta (o % separa usuário e senha).


### 1️⃣ Bruteforce em Formulário Web (DVWA)

 o DVWA (Damn Vulnerable Web Application) é uma aplicação PHP/MySQL intencionalmente vulnerável. Pode ser acessado do seguinte método:

http://<IP>/dvwa

```bash
medusa -h 192.168.56.101 -U users.txt -P passwords.txt -M http \
  -m PAGE: '/dvwa/login.php' \
  -m FORM: 'username=^USER^&password=^PASS^&Login=Login' \
  -m 'FAIL = Login failed' -t 6
```

-m PAGE: '/dvwa/login.php'	É o Caminho (path) do formulário de login no servidor
-m FORM: 'username=^USER^&password=^PASS^&Login=Login'	São os Dados do formulário (método POST implícito). Os placeholders ^USER^ e ^PASS^ são substituídos dinamicamente pelo Medusa. &Login=Login corresponde ao botão de submit
-m 'FAIL = Login failed'	String de falha: o Medusa considera um acerto quando essa string não aparece na resposta


---

## 👤 Autor

**Seu Nome**
- [LinkedIn](https://www.linkedin.com/in/kauã-raphael-lemos-de-oliveira)
- [GitHub](https://github.com/Mou-Spec)

---



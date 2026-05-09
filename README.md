# Two-Factor-Authentication
Desenvolver um sistema de autenticação com dois fatores para aumentar a segurança no acesso dos usuários à aplicação.

# Sistema de Autenticação com Dois Fatores, 2FA

## Visão Geral

Este projeto tem como objetivo implementar um sistema de autenticação com dois fatores, 2FA, utilizando Java.

O sistema adiciona uma camada extra de segurança ao processo de login. Após informar usuário e senha corretamente, o usuário deverá confirmar sua identidade usando um segundo fator de autenticação, como um código gerado por aplicativo autenticador.

A solução foi pensada com base em fluxos comuns de autenticação utilizados por plataformas como Microsoft Authenticator, Google Authenticator e outros aplicativos compatíveis com TOTP.

---

## Objetivo

O objetivo principal do sistema é proteger contas de usuário contra acessos não autorizados, mesmo em cenários onde a senha tenha sido comprometida.

A autenticação em dois fatores reduz o risco de invasão, exigindo que o usuário comprove sua identidade por meio de mais de um fator:

- Algo que o usuário sabe, como senha.
- Algo que o usuário possui, como um aplicativo autenticador.
- Opcionalmente, códigos de recuperação para perda de acesso ao segundo fator.

---

## Tecnologias Utilizadas

- Java 21 ou superior
- Spring Boot
- Spring Security
- SQL SERVER
- JWT ou autenticação baseada em sessão
- TOTP, Time-Based One-Time Password
- QR Code para configuração do autenticador
- BCrypt ou algoritmo seguro para hash de senhas
- AES/GCM ou mecanismo equivalente para proteção de segredos sensíveis

---

## Funcionalidades Principais

### Login com senha

O sistema permite que o usuário realize login utilizando suas credenciais principais.

Fluxo básico:

1. O usuário informa login e senha.
2. O sistema valida as credenciais.
3. Caso o usuário não possua 2FA ativo, o acesso é concedido.
4. Caso o usuário possua 2FA ativo, o sistema solicita o segundo fator.
5. O acesso só é concedido após a validação correta do código 2FA.

---

### Ativação do 2FA

O usuário poderá ativar a autenticação em dois fatores na área de segurança da conta.

Fluxo de ativação:

1. O usuário solicita a ativação do 2FA.
2. O sistema gera uma chave secreta temporária.
3. O sistema gera um QR Code compatível com aplicativos autenticadores.
4. O usuário escaneia o QR Code no aplicativo autenticador.
5. O usuário informa o primeiro código gerado pelo app.
6. O sistema valida o código informado.
7. Se o código estiver correto, o 2FA é ativado.
8. O sistema gera códigos de recuperação.
9. Os códigos de recuperação são exibidos ao usuário uma única vez.

---

### Autenticação por aplicativo autenticador

O método principal de autenticação será baseado em TOTP.

O TOTP é um código temporário gerado com base em uma chave secreta e no horário atual. Normalmente, o código possui 6 dígitos e muda a cada 30 segundos.

Aplicativos compatíveis:

- Microsoft Authenticator
- Google Authenticator
- Authy
- 1Password
- Bitwarden
- Outros aplicativos compatíveis com TOTP

---

### Códigos de recuperação

Após ativar o 2FA, o sistema deverá gerar uma lista de códigos de recuperação.

Esses códigos funcionam como uma alternativa de acesso caso o usuário perca o acesso ao aplicativo autenticador, troque de celular ou não consiga gerar o código temporário.

Regras dos códigos de recuperação:

- Devem ser gerados automaticamente após a ativação do 2FA.
- Devem ser exibidos ao usuário apenas uma vez.
- Cada código poderá ser utilizado apenas uma vez.
- Os códigos devem ser armazenados de forma segura.
- O usuário poderá gerar uma nova lista de códigos.
- Ao gerar novos códigos, os códigos anteriores deverão ser invalidados.
- O uso de um código de recuperação deve ser registrado em auditoria.

Exemplo de códigos exibidos ao usuário:

```text
A9K2-LP81
Z7M4-QW29
P1X8-TY62
B8N3-KL55
M2Q9-RS14
T6V1-XZ80
H4D7-JA93
C5W8-PE20
L9Y2-MN77
Q3R6-UB41

# IMC – Controle do ADM

App para os ADMs de divisão do Insanos MC: lê o cadastro, as mensalidades e os boletos do mês no sistema oficial
e envia para o app da Regional, com prévia antes de qualquer envio.

Este repositório só tem os **instaladores** (em [Releases](../../releases)). Não tem código, senhas nem dados.

> **Versão de teste (v0.1).** Ainda sem instalador e sem assinatura digital: o Windows vai mostrar um aviso na
> primeira vez (veja o passo 2).

## Antes de começar

Você precisa de:

- **Windows 10 ou 11** com o **Microsoft Edge** (já vem no Windows).
- O seu **login e senha do sistema oficial** e acesso ao **código 2FA** (a imagem com o código que o sistema mostra).
- O **código de configuração** que começa com `IMC1.`, enviado pelo Daniel em conversa privada. Ele diz qual é a
  sua divisão e dá acesso ao app da Regional. **Não compartilhe esse código.**

## Instalação

1. Em [Releases](../../releases), baixe o arquivo **`IMC-AdmControle-win-x64.zip`** da versão mais recente.
2. Clique com o botão direito no arquivo → **Extrair tudo…** → escolha uma pasta (por exemplo, `Documentos\IMC-AdmControle`).
3. Abra a pasta e dê dois cliques em **`IMC-AdmControle.exe`**.
   - Se aparecer **"O Windows protegeu o computador"**: clique em **Mais informações** → **Executar assim mesmo**.
   - Dica: clique com o botão direito no `IMC-AdmControle.exe` → **Enviar para** → **Área de trabalho (criar atalho)**.

## Primeira vez no app

1. **Configurar**: cole o código `IMC1.…` e clique em **Salvar**. Deve aparecer *"Configurado para a divisão …"*.
2. **Entrar no sistema oficial**: digite o seu login e a sua senha. O Edge abre com eles preenchidos; **digite o
   código 2FA na janela do navegador**. Quando entrar, a janela fecha sozinha. Isso é feito **uma vez** por computador.
3. **Pasta dos arquivos** (opcional): em **Alterar pasta**, escolha onde salvar os arquivos. A sugestão é
   `Documentos\IMC\<sua divisão>`.

## Uso no dia a dia

| Card | O que faz |
|---|---|
| **Cadastro** | Lê as fichas dos integrantes da sua divisão. Faça pelo menos uma vez (traz os telefones). |
| **Mensalidades** | Escolha o mês → lê quem pagou e quem está pendente e prepara a mensagem do grupo. |
| **Boletos do mês** | **Ver boletos** mostra quem precisa de boleto (nada é emitido). **Emitir** pede confirmação, emite e abre a lista com um botão de WhatsApp por integrante. |

Depois de cada leitura, confira a aba **Prévia** e clique em **Enviar ao Base44** para atualizar o app da Regional.
**Copiar mensagem do grupo** e **Abrir pasta dos arquivos** ficam embaixo.

Enquanto o app trabalha, uma janela do Edge abre e navega sozinha: **não feche nem mexa nela** até o app terminar.

## Se algo der errado

- **"Sessão expirada" / pede o 2FA de novo**: clique em **Entrar no sistema oficial** e confirme o 2FA.
- Outro erro: copie o texto da aba **Registro** do app e envie para o Daniel.

## Seus dados

- Login e senha do sistema oficial e o código de configuração ficam no **Gerenciador de Credenciais do Windows**,
  só neste computador.
- A sessão do sistema oficial fica em `%LOCALAPPDATA%\IMC-AdmControle`.
- Os arquivos (CSV, JSON, mensagens, lista de boletos) têm **dados pessoais** dos integrantes: guarde numa pasta só
  sua e não compartilhe.
- **Sair** (no app) apaga login, senha e sessão do sistema oficial deste computador.

# StudyBabilonico — como instalar

1. Descompacte o .zip. No Chrome do computador, abra `chrome://extensions`, ligue o **Modo do desenvolvedor**, clique em **Carregar sem compactação** e escolha a pasta `StudyBabilonico`.
2. O ID deve ser `chhdcndhlcjpbgdhljmhlgmdmcicbnlo`.

## URLs para o Google Cloud (projeto 689233892135)

URI de redirecionamento autorizado, no cliente OAuth do tipo **Aplicativo da Web** (a barra final faz parte):

    https://chhdcndhlcjpbgdhljmhlgmdmcicbnlo.chromiumapp.org/

Onde colar: https://console.cloud.google.com/auth/clients?project=689233892135

Ativar as APIs:
- https://console.cloud.google.com/apis/library/calendar-json.googleapis.com?project=689233892135
- https://console.cloud.google.com/apis/library/gmail.googleapis.com?project=689233892135

Adicionar seu e-mail como usuário de teste: https://console.cloud.google.com/auth/audience?project=689233892135

Escopos (acesso a dados): https://console.cloud.google.com/auth/scopes?project=689233892135

    https://www.googleapis.com/auth/calendar.events
    https://www.googleapis.com/auth/calendar.calendarlist.readonly
    https://www.googleapis.com/auth/gmail.modify

"Origens JavaScript autorizadas" pode ficar vazio.

## Depois

Abra a extensão, vá em **Ajustes**, clique em **Testar IA** (a chave do Gemini já está no código, em `js/config.js`; não compartilhe o zip) e em **Conectar Google**.
Na tela "O Google não verificou este app", avance (o app é seu).
Ao classificar e-mails, remetente, assunto e um trecho são enviados ao Gemini.

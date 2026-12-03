# Painel da Casa

App para Fire TV / Fire Stick (e Android TV) que transforma a TV num painel da casa:
relógio, previsão do tempo, dólar e euro, notícias, jogos dos seus times (futebol e NBA),
Fórmula 1 e um porta-retratos com suas fotos.

## Instalar no Fire Stick

1. No Fire Stick, vá em **Configurações → Minha Fire TV → Opções do desenvolvedor** e ative
   **Instalar apps desconhecidos** (ou "Apps de fontes desconhecidas") para o app **Downloader**.
   Se "Opções do desenvolvedor" não aparecer: **Minha Fire TV → Sobre** e clique 7 vezes no nome do aparelho.
2. Instale o app **Downloader** pela loja da Amazon.
3. Abra o Downloader e digite o endereço:
   `https://github.com/RenanC11/painel-da-casa/releases/latest/download/painel-da-casa.apk`
4. Instale e abra o **Painel da Casa**.

Para atualizar, repita o passo 3: a versão nova instala por cima e mantém as configurações.

## Configurar pelo celular

Na primeira vez, a TV mostra um QR code. Com o celular no mesmo Wi-Fi, leia o código:
abre uma página onde você escolhe cidade, times, notícias, Fórmula 1 e envia fotos da galeria.
Para voltar a essa página depois, aperte **OK** no controle.

## Controle remoto

- **OK** ou **Menu**: configurações (com o QR code)
- **◀ ▶**: troca entre os times e a F1
- **▲ ▼**: passa as páginas de notícias
- **Voltar**: fecha as configurações / sai do app

## Como funciona

- O painel é uma página HTML (`app/src/main/assets/index.html`) exibida num WebView.
- O app roda um servidor local na porta 8765 só para a página do celular (`phone.html`),
  protegido por um código que vai dentro do QR code.
- Fontes de dados gratuitas: Open-Meteo (tempo), AwesomeAPI (câmbio), ESPN (jogos),
  Jolpica/Ergast (F1), RSS dos sites de notícias e Google Drive (fotos, opcional).
- Cada envio para a branch `main` gera um APK novo automaticamente (GitHub Actions) e publica em **Releases**.
- O APK é assinado com a chave `app/painel.keystore` (incluída de propósito, para que as atualizações
  instalem por cima). É um app de uso pessoal: não use essa chave para outros apps.

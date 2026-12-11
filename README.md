# Missão a Dois — Love Quest 💘

App instalável (PWA) que transforma tarefas do dia a dia de um casal em missões
em um mapa neon estilo jogo: aceitar a missão, ir até o local, enviar foto de
prova, ganhar XP e Love Coins e trocar por recompensas a dois.

Funciona em celular, tablet, Android e iOS a partir de um único link — sem
loja de aplicativos. Os dados (missões, XP, coins e histórico) ficam salvos
no próprio aparelho, via `localStorage`.

## Como instalar

**Android (Chrome):** abra o link do app e toque em **“Instalar o app”**
(ou menu ⋮ → *Instalar app / Adicionar à tela inicial*).

**iPhone / iPad (Safari):** abra o link, toque em **Compartilhar** →
**Adicionar à Tela de Início** → **Adicionar**.

Depois disso o ícone do Missão a Dois aparece junto dos outros apps e abre em
tela cheia.

## Como publicar no GitHub Pages

1. Crie um repositório público chamado **`missao-a-dois`** na conta
   [Hygorramos](https://github.com/Hygorramos).
2. Envie **todo o conteúdo desta pasta** (`index.html`,
   `manifest.webmanifest`, `sw.js`, `icons/` e este README) para a branch
   `main` do repositório — os arquivos ficam na raiz do repo.
3. No repositório, vá em **Settings → Pages** e, em *Build and deployment*,
   escolha **Deploy from a branch**, branch **`main`**, pasta **`/ (root)`**.
   Salve.
4. Em alguns minutos o app fica no ar em
   **https://hygorramos.github.io/missao-a-dois/** — é esse o link para
   divulgar e usar nos anúncios.

Todos os caminhos do app são relativos, então ele funciona nesse subpath
(`/missao-a-dois/`) sem nenhum ajuste. Para atualizar o app depois, basta
enviar os arquivos novos para a `main`; o service worker entrega a versão
nova na próxima abertura (se mudar arquivos do app shell, suba o número da
versão em `CACHE_NAME` no `sw.js`).

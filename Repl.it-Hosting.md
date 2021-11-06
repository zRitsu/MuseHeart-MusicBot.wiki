# Hospedando na Repl.it

*OBS: Será necessário criar/logar uma conta na repl.it (não será abordado essa parte no tutorial).

###

- 1 = Clique no botão abaixo (abra em nova aba ou janela) e aguarde:

[![Run on Repl.it](https://repl.it/badge/github/zRitsu/disnake-LL-music-bot.git)](https://repl.it/github/zRitsu/disnake-LL-music-bot.git)

- 2 = Clique no cadeado localizado na barra da esquerda para abrir a página das secrets.

![](https://cdn.discordapp.com/attachments/480195401543188483/903853110546542612/unknown.png)
<br/><br/>

- 3 = Caso apareça esse aviso da imagem, apenas clique em **Got it** (caso não, pule para o próximo passo).

![](https://cdn.discordapp.com/attachments/480195401543188483/903853798995394601/unknown.png)
<br/><br/>

- 4 = No campo Key digite o nome **TOKEN** e em value cole o Token do seu bot e em seguida clique em **Add new secret**.

![](https://cdn.discordapp.com/attachments/480195401543188483/903855391178362941/unknown.png)
<br/><br/>

- 5 = Agora clique em **Run** e aguarde o bot ligar normalmente (verifique no discord se ele fica online).
<br/><br/>

- 6 = Após o bot estar online e rodando normalmente, use o comando `@seubot syncguild` em um canal do seu servidor para sincronizar os comandos slash (para comandos globais use {seuprefix}syncglobal mas este demora 1h para fazer efeito e caso tenha usado o syncguild os comandos vão aparecer duplicados).
<br/>
Nota: `@seubot` = menção do seu bot

# Opcionais

### Alterar Prefixo do bot

- 1 = Na tela de secrets, em key digite **DEFAULT_PREFIX** e em value coloque o prefixo para o seu bot (não precisa ser exatamente o da imagem abaixo) e depois clique em **Add new secret**.

![](https://cdn.discordapp.com/attachments/480195401543188483/903856305792512040/unknown.png)
<br/><br/>


### Suporte ao spotify
Nota: você terá que ter em mãos o client_id e client_secret (caso não tenha, [clique aqui](https://github.com/zRitsu/disnake-LL-music-bot/wiki/Spotify-Keys) para ver o tutorial de como obté-los).

- 1 = Na tela de secrets, em key digite **SPOTIFY_CLIENT_ID** e em value cole o seu client id do spotify e em seguida clique em **Add new secret**.

![](https://cdn.discordapp.com/attachments/480195401543188483/903858983620706354/unknown.png)
<br/><br/>

- 2 = Na tela de secrets, em key digite **SPOTIFY_CLIENT_SECRET** e em value cole o seu client secret do spotify e em seguida clique em **Add new secret**.

![](https://cdn.discordapp.com/attachments/480195401543188483/903860032955891733/unknown.png)

### MongoDB para database
para obter o link de sua database para o passo abaixo [clique aqui](https://github.com/zRitsu/disnake-LL-music-bot/wiki/MongoDB-Tutorial) para ver o guia.
<br/>


- Na tela de secrets, em key digite **MONGO** e em value cole o link da sua database do mongoDB e em seguida clique em **Add new secret**.

![](https://cdn.discordapp.com/attachments/480195401543188483/903861623578591263/unknown.png)

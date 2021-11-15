# Hospedando na Repl.it

*OBS: Será necessário criar/logar uma conta na repl.it (não será abordado essa parte no tutorial).

*Não esqueça de pegar o token do bot no [portal do desenvolvedor](https://discord.com/developers/applications/)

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

- 6 = Após o bot estar online e rodando normalmente, use o comando `@seubot syncguild` em um canal do seu servidor para sincronizar os comandos slash (para comandos globais use {seuprefix}syncglobal mas este demora 1h para fazer efeito e caso tenha usado o syncguild os comandos vão aparecer duplicados). Nota: `@seubot` = menção do seu bot.

***

- Há algumas etapas opcionais para este método de hospedagem (alteração do prefixo de configuração inicial, suporte ao spotify, mongodb como database ao invés do arquivo database.json), [**clique aqui**](https://github.com/zRitsu/disnake-LL-music-bot/wiki/Repl.it-Hosting-(Opcionais)) para conferir o guia das etapas opcionais.
## Literal replies

If you want Sporks to literally say some text, rather than reformatting it, you can for example type: 

    @Sporks, twitch is <reply> twitch is a streaming service.

## Actions

Actions are replies that the bot will do as if it was performing that action. This is a holdover from the bot's IRC days, where this would actually be the IRC /ME command. In Sporks on Discord, the bot will enclose these types of replies in "*" characters, causing the text to appear in italics. For example:

    @Sporks, hug me is <action> hugs <who>

## Spoilers

You can use the literal ``<s>`` to insert a | symbol, which can be used two in a row to insert a spoiler. For example:

![A joke. Ha. Ha. Ha...](https://sporks.gg/images/sporks-joke.png)

## Showing a raw reply

If you want the bot to tell you what is literally defined in the database for a fact you can type

    @Sporks literal <keyword-here>

## Random selection of multiple choices

Within any response, you can use the text <nick> to represent the nickname of the person who is talking to the bot (this will not be a mention when the bot replies!) and you can separate multiple responses with a pipe symbol "|" and the bot will pick one at random when responding. for example:

    @Sporks, roll a dice is <reply>one|<reply>two|<reply>three|<reply>four|<reply>five|<reply>six
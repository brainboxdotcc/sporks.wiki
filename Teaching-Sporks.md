|Table of Contents                             |
|----------------------------------------------|
|  [Teaching Sporks a new Phrase](#Teaching-Sporks-a-new-Phrase)                     |
|  [Making the bot forget a phrase](#Making-the-bot-forget-a-phrase)                   |
|  [Other Commands](#Other-Commands)           |

## Teaching Sporks a new Phrase

The bot will learn from discord servers via declarative statements. e.g. if you say 

    twitch is playing up again

and sporks does not already know a response for 'twitch', then Sporks will learn this and put it into his database, so that if someone else later on asks about twitch by stating,

    @Sporks, twitch?

it will answer 

    I heard twitch is playing up again

Certain facts are locked against changing, but out of the over 1 million facts in the database the number locked is in single figures, so you are unlikely to encounter many.

As well as learning from **a *is* b** phrases, it will also learn from **"a was b"** or **"a likes b"**, etc.

## Giving Sporks Amnesia (Making the bot forget a phrase)

If Sporks has already learned a response to a phrase or key word, he will not wipe the old response to learn a new one. To do this you must first make Sporks forget the old phrase. You can make Sporks forget a phrase with:

    @Sporks, forget <keyword-here>

Sporks will then respond to confirm that he has forgotten the phrase.

## Other Commands

You can ask Sporks where he learned a phrase by asking: 

    @Sporks, who told you about <keyword-here>?

He will respond by letting you know who told you the phrase and when. Note that as Sporks is nearly 20 years old, some of the responses are extremely old and will be reflected in the times and dates shown here.

A status report can be obtained by asking the bot:

    @Sporks status

Note that Sporks will only talk on channels, and not in private message, and will only respond when mentioned, although it will silently learn all it observes. You can change the bot to responding to *all messages* on a channel by using the configuration settings via the [dashboard](https://sporks.gg).
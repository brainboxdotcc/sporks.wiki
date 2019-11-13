Here are some example scripts for use in channels:

## A simple swearword detector

    if (message.content.match(/shit/i)) {
        create_message(CHANNEL_ID, "@moderators " + author.username + " is swearing again :(");
    }

## A simple embed message

    create_embed(CHANNEL_ID, {
         "color":16711680,
         "description": "This is an embed with a colour"
    });

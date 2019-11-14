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

## A calculator script

Responds to !calc and simple math expressions

    var arr = message.content.split(' ', 2);
    if (arr[0] == '!calc') {
    		if (arr[1].match(/^([-+/*]\d+(\.\d+)?)*/)) {
    			create_message(CHANNEL_ID, arr[1] + " = " + eval(arr[1]));
            }
    }

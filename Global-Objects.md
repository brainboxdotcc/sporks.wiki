The following global objects are available at all times within your bot's JavaScript event:

## message

The message object contains the flollowing fields:

|field      |   content  |
|-----------|------------|
| content   | the content of the message |
| edited_timestamp | the time the message was last edited |
| id | the snowflake id of the message |
| mention_everyone | true if there is an @everyone mention in this message |
| nonce | a field used to determine if messages have been sent |
| pinned | true if this message is pinned |
| timestamp | timestamp of the message
| tts | true if this is a text-to-speech message |
| type | message type: Generally all messages received via this API will have a type of 0, meaning a channel message |

## channel

The channel object represents the channel the message occurred upon, and contains the following fields:

* dm
* id
* guild_id
* name
* nfsw

## author

The author object represents the author of the message, and contains the following fields:

* bot
* discriminator
* username
* guild_id
* id
* mfa_enabled
* verified

## mentions

The mentions object contains an array of user ids who were mentioned in the message. Note that these values, as with all ids in the scripting system, are strings.

## guild

The guild object contains the information about the guild Sporks is connected to, where the message arrived. The following fields are available:

* id
* member_count
* name
* owner
* region
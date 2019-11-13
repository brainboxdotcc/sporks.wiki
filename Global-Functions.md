The following functions are always available within the code of your javascript event:

## debuglog(text)

Outputs any parameters to the bot's debug console. Generally, you won't want to use this unless being asked to troubleshoot a problem with the bot's developer.

## find_user(snowflake_id)

When given a snowflake id as a string, representing a user on the current guild, this will return an object if that user can be found, containing the following fields:

|field      |   content  |
|-----------|------------|
| bot | True if the author is a bot. |
| discriminator | The user's discriminator value |
| username | The user's username |
| nickname | The user's nickname on the current guild, or an empty string if they have no nickname |
| avatar | A hash representing the location of the user's avatar |
| id | The user's snowflake unique id |
| mfa_enabled | True if the user is using multi-factor authentication |
| mention | A string that can be used to build a mention for the user |
| full_name | A combination of the user's username, a hash symbol (#) and the discriminator |

## find_channel(snowflake_id)

When given the snowflake id as a string of a channel on the current guild, returns the details of that channel as an object, with the following fields in the returned value:


|field      |   content  |
|-----------|------------|
| dm | True if the channel is a direct message channel. In all instances at present, this will be **false** |
| id | The snowflake id of the channel |
| parent_id | The snowflake id of the parent category |
| guild_id | The guild id of the guild this channel exists on |
| name | The name of the channel |
| type | The type of the channel, 0 for text channel. |
| nfsw | True if this channel is marked as NSFW |

## create_message(snowflake_id, message_text)

Creates and sends a message to the channel given in snowflake_id. The snowflake id must be a string, all values given by other functions in the API are already string values, so no conversion should be neccessary.

There is a limit of 5 outbound messages at present, per inbound event.

## create_embed(snowflake_id, embed_object)

Creates and sends an embed message to the given in snowflake_id. The snowflake id must be a string, all values given by other functions in the API are already string values, so no conversion should be neccessary.

There is a limit of 5 outbound messages at present, per inbound event.

The embed object is a complex object which is well documented on the [discord API documentation page](https://discordapp.com/developers/docs/resources/channel#embed-object).
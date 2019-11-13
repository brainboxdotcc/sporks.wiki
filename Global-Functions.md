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
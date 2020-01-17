|Table of Contents                             |
|----------------------------------------------|
|  [Configuration](#Configuration)                     |
|  [Enabling talkative mode](#Enabling-talkative-mode)                   |
|  [Enabling or disabling learning mode](#Enabling-or-disabling-learning-mode)           |
|  [Ignoring users](#Ignoring-users)             |
|  [Using the dashboard](#Using-the-dashboard)           |

## Configuration
Users with the manage messages permission on channel, or server owners can configure channel-specific bot settings. All such settings are documented on this page. You can view the settings for a channel using ``@Sporks config show`` as shown below:

![@Sporks config show](https://sporks.gg/images/sporks_config_show.png)

### Enabling talkative mode

When in talkative mode, the bot will reply to all channel messages it has a response for, regardless of if it is mentioned by a user. This is off by default, as many users will not want this feature. To enable it type:

![@Sporks config set talkative on](https://sporks.gg/images/sporks_talkative_on.png)

or, to disable talkative mode:

![@Sporks config set talkative off](https://sporks.gg/images/sporks_talkative_off.png)

#### Warning!

If you enable *talkative mode*, you are configuring the bot to explicitly not follow the expected [best practices for Discord bots](https://github.com/meew0/discord-bot-best-practices#best-practices-for-discord-bots). You may encounter unexpected side effects, annoy your users making them quit, or cause the end of the world.
**You have been warned!!!**

### Enabling or disabling learning mode

By default, Sporks will learn from all channels on your servers. For privacy you may decide you don't want the bot to learn on specific channels, to do this, run the following commands from within the channel in question:

![@Sporks config set learn off](https://sporks.gg/images/sporks_learn_off.png)

or to enable learning for a channel (the default), do:

![@Sporks config set learn on](https://sporks.gg/images/sporks_learn_on.png)

Note that if learning is disabled the bot can still respond to facts it already knows when addressed.

### Ignoring users

Each channel has an ignore list of users. You can add to, show and remove this list using @Sporks config ignore. To add a user to the ignore list:

    @Sporks config ignore add @username

To remove a user:

    @Sporks ignore del @username
If you wish to list the current entries in the list, simply issue the following command:

    @Sporks config ignore list

Users on the ignore list are completely ignored, this also includes any scripts you may be running on your bot. You don't need to add other bots to this list, as all other bots are ignored as standard and this can't be changed by a server owner.

## Using the dashboard

You can also configure any of these settings via the [fully featured web dashboard](https://sporks.gg/).

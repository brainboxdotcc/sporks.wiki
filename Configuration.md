|Table of Contents                             |
|----------------------------------------------|
|  [Configuration](#Configuration)                     |
|  [Enabling talkative mode](#Enabling-talkative-mode)                   |
|  [Enabling or disabling learning mode](#Enabling-or-disabling-learning-mode)           |
|  [Ignoring users](#Ignoring-users)             |
|  [Using the dashboard](#Using-the-dashboard)           |

## Configuration
Users with the manage messages permission on channel can configure channel-specific bot settings. For help on these settings, type

    @Sporks help config

### Enabling talkative mode

When in talkative mode, the bot will reply to all channel messages it has a response for, regardless of if it is mentioned by a user. This is off by default, as many users will not want this feature. To enable or disable it type:

    @Sporks config set talkative on

to enable the feature, or

    @Sporks config set talkative off

to disable it.

#### Warning!

If you enable *talkative mode*, you are configuring the bot to explicitly not follow the expected [best practices for Discord bots](https://github.com/meew0/discord-bot-best-practices#best-practices-for-discord-bots). You may encounter unexpected side effects, annoy your users making them quit, or cause the end of the world.
**You have been warned!!!**

### Enabling or disabling learning mode

By default, Sporks will learn from all channels on your servers. For privacy you may decide you don't want the bot to learn on specific channels, to do this, run the following commands from within the channel in question:

    @Sporks config set learn on

to enable learning (the default) or,

    @Sporks config set learn off

to disable learning. Note that if learning is disabled the bot can still respond to facts it already knows when addressed.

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

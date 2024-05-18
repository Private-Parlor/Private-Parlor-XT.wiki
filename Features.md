Private Parlor XT's most notable features, and how to use them, are described below.

## Localization

The system messages, log messages, and command descriptions seen in the bot are all pulled from files. One of the existing files in the `locales` folder can be chosen using the `locale` field in the `config.yaml` file.

Alternatively, a copy of a locale file can be made and edited to alter how the messages will appear. This edited file should be located in the same folder as the other locales, and the file can be chosen by updating the `locale` field with the file name, without the `.yaml` extension.

## Log Channel

As well as logging to the console and/or a file, log messages can be relayed to a Telegram channel.

To do this, the bot must first be an admin in the channel with the 'post messages' permission. When the `log_channel` field in the `config.yaml` file must is set to the ID of the channel, log messages will then be relayed to the channel. 

If the channel is private, this ID should start with `-100`.

## Setting or Disabling Message Lifespan

Over time, information about a message is forgotten by the program once the message is too old and expired. Once forgotten, the message can no longer be replied to, deleted, or interacted with in any way. The duration for which a message may exist is the message lifespan, and can be configured.

The default message lifespan is 24 hours, but can be made to be less or longer than that by setting the `message_lifespan` field in `config.yaml`. Message lifespan can be disabled all together, persisting messages until the bot restarts, by setting `message_lifespan` to `0`

Note that keeping track of messages uses up RAM; the program will use up more RAM keeping message around for longer than if they were kept around for less time.

As well, messages that are [48 hours old or older cannot be deleted](https://core.telegram.org/bots/api#deletemessage), but they can still be interacted with. For instance, if the `message_lifespan` is 72 hours, and a message is 48 hours old, it can still be replied to, but it cannot be removed or deleted for everyone in the chat. If a messages should be deleted, it should be deleted within 2 days.

## Database Message History

Because of the RAM requirements for keeping messages, the database can be used to store messages without using RAM.

Toggling the `database_history` field in `config.yaml` will store message information such as sender ID, receivers, and sent time in the SQLite database used for keeping track of users. This information will persist after a restart, and `message_lifespan` can be safely set to `0` to disable message expiration, keeping messages around forever.
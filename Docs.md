# Docs

This page will tell you everything you need to know!

>[!TIP]
> What does Chainableᵗᵐ mean?\
> This indicates that a function will return `self` so you can chain them

>[!TIP]
> The way headers are labelled here is the same way to get them in Godot\
> Eg. DiscordWebHook.Response\
>‎ ‎ ‎ ‎ ‎ ‎ ‎ ^^^^^^^^^^ ‎ ‎ ‎ ^^^^\
>‎ ‎ ‎‎ ‎ ‎ ‎ ‎  ‎ ‎ Global Class‎‎ ‎ ‎ ‎‎ ‎Local Class\
> This is done to not expose many classes to your Godot project keeping it clean!

## DiscordWebHook
### Enums
| Name                                | Value           | Description                                    |
|:------------------------------------|:----------------|:-----------------------------------------------|
| MESSAGE_FLAGS.SUPPRESS_EMBEDS       | 1<<2            | Do not include any embeds when serializing this message
| MESSAGE_FLAGS.SUPRESS_NOTIFICATIONS | 1<<12           | This message will not trigger push and desktop notifications
	
### Methods
> [!CAUTION]
> When sending emojis only custom emojis seem to work! The only way to send custom emojis with a poll is to send its id.
> To get a custom emoji's id by typing "\\:custom_emoji_name:" without the quotes. The number you see is the id of your custom emoji.

| Member          | Arguments         | Description                                                                | Returns              
|:----------------|:------------------|:---------------------------------------------------------------------------|:------------------------------
| message         | content: String   | The message contents (up to 2000 characters), Chainableᵗᵐ                  | [DiscordWebHook](https://github.com/TheLsbt/GodotDiscordWebHooks/wiki/Docs#discordwebhook)
| username        | username: String  | Override the default username of the webhook, Chainableᵗᵐ                  | [DiscordWebHook](https://github.com/TheLsbt/GodotDiscordWebHooks/wiki/Docs#discordwebhook)
| profile_picture | url: String       | Override the default avatar of the webhook, Chainableᵗᵐ                    | [DiscordWebHook](https://github.com/TheLsbt/GodotDiscordWebHooks/wiki/Docs#discordwebhook)
| tts             | tts: bool         | True if this is a TTS message, Chainableᵗᵐ                                 | [DiscordWebHook](https://github.com/TheLsbt/GodotDiscordWebHooks/wiki/Docs#discordwebhook)
| flags           | flags: int        | MESSAGE_FLAGS combined as a bitfield (VALUE1 ^ VALUE2), Chainableᵗᵐ        | [DiscordWebHook](https://github.com/TheLsbt/GodotDiscordWebHooks/wiki/Docs#discordwebhook)
| add_embed       |                   | Creates a DiscordWebHook.WebHookEmbed, and returns it                      | [DiscordWebHook.WebHookEmbed](https://github.com/TheLsbt/GodotDiscordWebHooks/wiki/Docs#discordwebhookwebhookenum)
| add_poll        | question: String, awnsers: PackedStringArray, duration: int, emojis: PackedStringArray = [], Chainableᵗᵐ | A poll | [DiscordWebHook](https://github.com/TheLsbt/GodotDiscordWebHooks/wiki/Docs#discordwebhook)
| post     |  | Posts the message| [DiscordWebHook.Response](https://github.com/TheLsbt/GodotDiscordWebHooks/wiki/Docs#discordwebhookresponse) 
| edit     | message_id: String | Edits the message at message_id using the current data | [DiscordWebHook.Response](https://github.com/TheLsbt/GodotDiscordWebHooks/wiki/Docs#discordwebhookresponse)
| delete    | message_id: String | Deletes the message at message_id, returns true if the delete was successful | bool
| Get       | message_id: String | Gets the message at message_id | [DiscordWebHook.Response](https://github.com/TheLsbt/GodotDiscordWebHooks/wiki/Docs#discordwebhookresponse)
| replace_using_response | response: [DiscordWebHook.Response](https://github.com/TheLsbt/GodotDiscordWebHooks/wiki/Docs#discordwebhookresponse)| Takes the properties and sets them from a response | [DiscordWebHook](https://github.com/TheLsbt/GodotDiscordWebHooks/wiki/Docs#discordwebhook)
| close_connection | | Closes the connection to discord | | void

> [!NOTE]
> You only need to call close connection when you no longer need it, there's no need to free a DiscordWebHook object because it is reference counted, see [Godot Doc's on RefCounted objects](https://docs.godotengine.org/en/latest/classes/class_refcounted.html)

## DiscordWebHook.Response
### Variables
| Variable          | Type                       | Description                                                           
|:------------------|:---------------------------|:---------------------------------------------
| code              | int                        | The response code
| headers           | Dictionary                 | The response headers
| error             |                            | An error stored in a string, to check for errors just type `if response.error != null`
| body              | PackedByteArray            | The body of the response, call `text()` to get a human readable version
| chunked           | bool                       | Indicates whether the massage was chunked, not used
| channel_id        | String                     | The channel id where the message was sent
| message_id        | String                     | The message id 
| message_content   | String                     | 
| message_embeds    | Array                      |
| message_tts       | bool                       |
| message_flags     | int                        |
| message_poll      | Dictionary                 | 

### Methods
| Member          | Arguments         | Description                                                                | Returns              
|:----------------|:------------------|:---------------------------------------------------------------------------|:------------------------------
| text            |                   | Coverts `body` into a string and returns it                                | String
| parse           |                   | Reads `body` as a Dictionary and parses the response from discord          | void

## DiscordWebHook.WebHookEmbed
> [!TIP]
> This class is a constant inside of [DiscordWebHook](https://github.com/TheLsbt/GodotDiscordWebHooks/wiki/Docs#discordwebhook)
### Methods
| Member          | Arguments                       | Description                                                           | Returns              
|:----------------|:--------------------------------|:----------------------------------------------------------------------|:--
| title           | title: String                   | Title of embed, Chainableᵗᵐ                                           | [DiscordWebHook.WebHookEmbed](https://github.com/TheLsbt/GodotDiscordWebHooks/wiki/Docs#discordwebhookwebhookenum)
| color           | color: Color                    | Color of embed, Chainableᵗᵐ                                           | [DiscordWebHook.WebHookEmbed](https://github.com/TheLsbt/GodotDiscordWebHooks/wiki/Docs#discordwebhookwebhookenum)
| description     | description: String             | Description of embed, Chainableᵗᵐ                                     | [DiscordWebHook.WebHookEmbed](https://github.com/TheLsbt/GodotDiscordWebHooks/wiki/Docs#discordwebhookwebhookenum)
| url             | url: String                     | Url of embed, Chainableᵗᵐ                                             | [DiscordWebHook.WebHookEmbed](https://github.com/TheLsbt/GodotDiscordWebHooks/wiki/Docs#discordwebhookwebhookenum)
| timestamp       | timestamp: String               | Timestamp of embed , must be a valid ISO8601 timestamp, Chainableᵗᵐ   | [DiscordWebHook.WebHookEmbed](https://github.com/TheLsbt/GodotDiscordWebHooks/wiki/Docs#discordwebhookwebhookenum)
| footer          | text: String, icon_url: String  | Footer of embed, Chainableᵗᵐ                                          | [DiscordWebHook.WebHookEmbed](https://github.com/TheLsbt/GodotDiscordWebHooks/wiki/Docs#discordwebhookwebhookenum)
| image           | url: String                     | Image of embed, Chainableᵗᵐ                                           | [DiscordWebHook.WebHookEmbed](https://github.com/TheLsbt/GodotDiscordWebHooks/wiki/Docs#discordwebhookwebhookenum)
| thumbnail       | url: String                     | Thumbnail of embed, Chainableᵗᵐ                                       | [DiscordWebHook.WebHookEmbed](https://github.com/TheLsbt/GodotDiscordWebHooks/wiki/Docs#discordwebhookwebhookenum)
| author          | name: String, url: String = "", icon_url: String = ""  | The embed author, Chainableᵗᵐ                  | [DiscordWebHook.WebHookEmbed](https://github.com/TheLsbt/GodotDiscordWebHooks/wiki/Docs#discordwebhookwebhookenum)
| add_field       | name: String, value: String, inline: bool   | Adds a field to the embed, `value` accepts markdown link, Chainableᵗᵐ | [DiscordWebHook.WebHookEmbed](https://github.com/TheLsbt/GodotDiscordWebHooks/wiki/Docs#discordwebhookwebhookenum)
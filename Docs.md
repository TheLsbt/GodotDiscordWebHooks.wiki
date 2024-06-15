# Docs

This page will tell you everything you need to know!

>[!TIP]
> Chainableᵗᵐ means that a function will return `self`

## DiscordWebHook
### Enums
| Name                                | Value           | Description                                    |
|:------------------------------------|:----------------|:-----------------------------------------------|
| MESSAGE_FLAGS.SUPPRESS_EMBEDS       | 1<<2            |
| MESSAGE_FLAGS.SUPRESS_NOTIFICATIONS | 1<<12           |
	
### Methods
> [!CAUTION]
> When sending emojis only custom emojis seem to work! The only way to send custom emojis with a poll is to send its id.
> Get a custom emoji's id by typing "\\:custom_emoji_name:" without the quotes. The number you see is the id of your custom emoji.

| Member          | Arguments         | Description                                                                | Returns              
|:----------------|:------------------|:---------------------------------------------------------------------------|:------------------------------
| message         | content: String   | The message contents (up to 2000 characters), Chainableᵗᵐ                  | [DiscordWebHook](https://github.com/TheLsbt/GodotDiscordWebHooks/wiki/Docs#discordwebhook)
| username        | username: String  | Override the default username of the webhook, Chainableᵗᵐ                  | [DiscordWebHook](https://github.com/TheLsbt/GodotDiscordWebHooks/wiki/Docs#discordwebhook)
| profile_picture | url: String       | Override the default avatar of the webhook, Chainableᵗᵐ                    | [DiscordWebHook](https://github.com/TheLsbt/GodotDiscordWebHooks/wiki/Docs#discordwebhook)
| tts             | tts: bool         | True if this is a TTS message, Chainableᵗᵐ                                 | [DiscordWebHook](https://github.com/TheLsbt/GodotDiscordWebHooks/wiki/Docs#discordwebhook)
| flags           | flags: int        | MESSAGE_FLAGS combined as a bitfield (VALUE1 ^ VALUE2), Chainableᵗᵐ        | [DiscordWebHook](https://github.com/TheLsbt/GodotDiscordWebHooks/wiki/Docs#discordwebhook)
| add_embed       |                   | Creates a DiscordWebHook.WebHookEmbed, and returns it                      | [DiscordWebHook.WebHookEmbed](https://github.com/TheLsbt/GodotDiscordWebHooks/wiki/Docs#discordwebhookwebhookenum)
| add_poll        | question: String, awnsers: PackedStringArray, duration: int, emojis: PackedStringArray = [], Chainableᵗᵐ | [DiscordWebHook](https://github.com/TheLsbt/GodotDiscordWebHooks/wiki/Docs#discordwebhook)
| post     |  | Posts the message| A poll! |  [DiscordWebHook](https://github.com/TheLsbt/GodotDiscordWebHooks/wiki/Docs#discordwebhook)
| edit     | message_id: String | Edits the message at message_id using the current data | [DiscordWebHook](https://github.com/TheLsbt/GodotDiscordWebHooks/wiki/Docs#discordwebhook)
| delete    | message_id: String | Deletes the message at message_id, returns true if the delete was successful | bool
| Get       | message_id: String | Gets the message at message_id | bool


## DiscordWebHook.Response
### Variables
| Variable          | Type                       | Description                                                           
|:------------------|:---------------------------|:---------------------------------------------
| code              |
| code              |
| code              |
| code              |

var : int = -1
	var headers: Dictionary = {}
	var body: PackedByteArray = []
	var error = null

	# Determine if this response was chunked
	var chunked := false

	var channel_id := ""
	var message_id := ""
	var message_content := ""
	var message_embeds: Array = []
	var message_tts := false
	var message_flags := 0
	var message_poll: Dictionary = {}



## DiscordWebHook.WebHookEnum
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
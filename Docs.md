# Docs

This page will tell you everything you need to know!

## DiscordWebHook
### Enums
| Name                                | Value           | Description                                    |
|:------------------------------------|:----------------|:-----------------------------------------------|
| MESSAGE_FLAGS.SUPPRESS_EMBEDS       | 1<<2            |
| MESSAGE_FLAGS.SUPRESS_NOTIFICATIONS | 1<<12           |
	
### Methods
#### message
 - Description: The message contents (up to 2000 characters), Chainableᵗᵐ
 - | Arguments           | Type         | Default         |
   |:--------------------|:-------------|:----------------|
   | Content             | String       |                 |
 - Returns: DiscordWebHook

| Member           | Arguments         | Description                                                                | Return Type              |
|:----------------|:-----------------|:------------------------------------------------------------------------------|:------------------------------
| message         | content: String   |                               | 
| username        | username: String  | Override the default username of the webhook                               |
| profile_picture | url: String       | Override the default avatar of the webhook                                 |
| tts             | tts: bool         | True if this is a TTS message                                              |
| flags           | flags: int        | MESSAGE_FLAGS combined as a bitfield (VALUE1 ^ VALUE2)                     |
| add_embed       |                   | Creates a DiscordWebHook.WebHookEmbed, and returns it                      | DiscordWebHook.WebHookEmbed
| add_poll        | question: String, awnsers: PackedStringArray, duration: int, emojis: PackedStringArray = []| See ## Poll for more | DiscordWebHook (Chainableᵗᵐ)


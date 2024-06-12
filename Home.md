Welcome to the DiscordWebHooks wiki!

> [!WARN]
> Be sure to check the [unsupported features](https://github.com/TheLsbt/DiscordWebHooks/wiki/Features/_edit#unsupported-features) to ensure that this is the right plugin for you.

## Installing this plugin
1. Download and install into a Godot project
2. Getting the webhook url
   1. ![Screenshot 2024-06-12 153035](https://github.com/TheLsbt/DiscordWebHooks/assets/141819348/51360b09-7a1a-4745-8328-98f40c494246)
   2. ![CreateWebhook](https://github.com/TheLsbt/DiscordWebHooks/assets/141819348/59954545-994d-4019-a78a-e9d7caad3f85)
   3. ![GettingWebhookUrl](https://github.com/TheLsbt/DiscordWebHooks/assets/141819348/b05af915-c95d-438f-92ec-6390dfbe442b)


3. [Sending a simple message](https://github.com/TheLsbt/DiscordWebHooks/wiki/Home/_edit#sending-a-simple-message)


## Sending a simple message
1. Create a new DiscordWebHook object.
```gdscript
 var webhook := DiscordWebHook.new(WEBHOOK_URL)
 webhook.set_content("Hello from godot!")
```
2. Now send your message and catch any errors
```gdscript
 var webhook := DiscordWebHook.new(WEBHOOK_URL)
 webhook.set_content("Hello from godot!")
 var response: DiscordWebHook.Response = await webhook.excecute()

 # Error detection
 if response.error == null:
  print("Message sent sucessfully")
 else:
  printerr(response.error)
```
![Screenshot 2024-06-12 150802](https://github.com/TheLsbt/DiscordWebHooks/assets/141819348/a637bf25-78ae-4c91-8b97-d06f8e79dcbb)

Now that you know how to send simple messages try [sending an embed](https://github.com/TheLsbt/DiscordWebHooks/wiki/Home/_edit#sending-an-embed)

## Sending an Embed
- Embeds require a bit more setup than normal messages
1. Create a new DiscordWebHook object
```gdscript
 var webhook := DiscordWebHook.new(WEBHOOK_URL)
```
2. Create a Embed object and set some options
```gdscript
 var webhook := DiscordWebHook.new(WEBHOOK_URL)

 # Create the embed object and set some properties
 var embed := DiscordWebHook.WebHookEmbed.new()
 webhook.add_embed(embed)
 embed.set_title("An awesome title") 
 embed.set_description("This is my embeds description")
 embed.set_color(Color.RED)
```
3. Now send your message and catch any errors
```gdscript
 var webhook := DiscordWebHook.new(WEBHOOK_URL)

 # Create the embed object and set some properties
 var embed := DiscordWebHook.WebHookEmbed.new()
 webhook.add_embed(embed)
 embed.set_title("An awesome title") 
 embed.set_description("This is my embeds description")
 embed.set_color(Color.RED)

 # Error detection
 if response.error == null:
  print("Message sent sucessfully")
 else:
  printerr(response.error)
```
![image](https://github.com/TheLsbt/DiscordWebHooks/assets/141819348/d0c18557-b0a7-4fee-9b0f-c0fb41ab0644)

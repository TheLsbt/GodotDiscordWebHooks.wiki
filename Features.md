# Unsupported features
> [!NOTE]
> Although these features are currently not supported, they may be implemented in future versions.

 - **Allowed Mentions Object**
   - The **Allowed Mention**'s object allows for more granular control over mentions without various hacks to the message content. This will always 
     validate against message content to avoid phantom pings (e.g. to ping everyone, you must still have @everyone in the message content), and check 
     against user/bot permissions.

 - **Attachment Object**
   - The Attachment Object is used to upload files with a message, as a whole file uploading is not supported and there is no reason to implement this 
     object. If in future updates uploading gets supported the Attachment Object will be added.
 
 - **Some embed features**
   - These are unsupported by discord itself and as such are nowhere to be found in the ****GodotDiscordWebHooks**** api.
   - For the webhook embed objects, you can set every field except type (it will be rich regardless of if you try to set it), provider, video, and any 
     height, width, or proxy_url values for images.
 - **Webhooks in threads**
   - Sending a webhook message in discord threads is not supported, this feature is very likely to be implemented.

# Supported features
 - **Message**
   - [x] Normal text
   - [x] tts message
   - [x] Webhook profile picture
   - [x] Webhook username
   - [x] Supressing notifications and embeds (Message Flags)

 - **Embed**
    - [x] Title
    - [x] Description
    - [x] Url
    - [x] Timestamp
    - [x] Color
    - [x] Footer
    - [x] Image
    - [x] Thumbnail
    - [x] Author
    - [x] Fields

 - **Poll**
   - [x] Creating a poll with questions and awnsers
   - [x] Duration

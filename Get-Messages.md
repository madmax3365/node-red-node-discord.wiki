A node with no inputs, and one output.  
Allows receiving notifications of incoming messages (reactions).  
It triggers whenever a message or reaction was received on Discord.  

## Node configuration

* **Name** - input node's name.
* **Token** - select bot token created via [Token node](https://github.com/madmax3365/node-red-node-discord/wiki/Token-node).
* **Disable DM** - prevent the bot from listening to direct messages.
* **Disable News channels** - do not listen to `news` channels.
* **Restrict to following channels** - input channel ids to listen to. The valid list format is `id, id, id`. Example - `24545154, 45488454,6578984`
* **Get message reactions** - listen to message reaction events.
* **Disable mention resolver** - do not resolve mentions in `messages` and `reactions`

## Node output

**For incoming message**
```typescript
{
  metadata: DiscordMessage;
  type: 'message';
}
```
[DiscordMessage definition](https://github.com/madmax3365/node-red-node-discord/wiki/API#discordmessage)

**For reactions**
```typescript
{
  metadata: DiscordReaction;
  type: 'reaction';
}
```
[DiscordReaction definition](https://github.com/madmax3365/node-red-node-discord/wiki/API#discordreaction)



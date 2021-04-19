API definitions for various objects used in the module.

## DiscordMessage
```typescript        
{
 id: string;
 content: string;
 author: DiscordUser;
 channel: DiscordBaseChannel;
 url: string;
 type?: MessageType;
 pinned: boolean;
 attachments: DiscordAttachment[];
 raw?: string;
}
```
[DiscordUser](https://github.com/madmax3365/node-red-node-discord/wiki/API#discorduser)  
[DiscordBaseChannel](https://github.com/madmax3365/node-red-node-discord/wiki/API#discordbasechannel)  
[MessageType (External link)](https://discord.js.org/#/docs/main/stable/typedef/MessageType)  
[DiscordAttachment](https://github.com/madmax3365/node-red-node-discord/wiki/API#discordattachment)


## DiscordReaction
```typescript        
{
 user: DiscordUser;
 emoji: DiscordEmoji;
 message: DiscordMessage;
 count: number | null;
 event: 'add' | 'remove';
}
```
[DiscordUser](https://github.com/madmax3365/node-red-node-discord/wiki/API#discorduser)  
[DiscordEmoji](https://github.com/madmax3365/node-red-node-discord/wiki/API#discordemoji)  
[DiscordMessage](https://github.com/madmax3365/node-red-node-discord/wiki/API#discordmessage)


## DiscordEmoji
```typescript
{
 id: string | null;
 name: string;
 identifier: string;
 stringRepresentation: string;
}
```

## DiscordUser
```typescript
{
 id: string;
 username: string | null;
 tag: string | null;
 avatar: string | null;
 defaultAvatarURL: string | null;
 type: 'bot' | 'user';
 createdAt: string;
 locale: string | null;
}
```

## RichEmbedArgs
```typescript
{
  title?: string;
  description?: string;
  url?: string;
  type:  'rich' | 'image' | 'video' | 'gifv' | 'article' | 'link';
  color?: ColorResolvable;
  timestamp?: number;
  footer?: {
    icon?: string;
    text: string;
  };
  provider?: {
    name: string;
    url: string;
  };
  thumbnail?: string;
  author?: {
    name: string;
    url?: string;
    iconUrl?: string;
  };
 attachments?: {
    name: string;
    attachment: string | Buffer | Stream;
  }[];
 field?: {
    name: string;
    value: string;
    inline?: boolean;
  };
 fields?: {
    name: string;
    value: string;
    inline?: boolean;
  }[];
}
```
[ColorResolvable (External link)](https://discord.js.org/#/docs/main/stable/typedef/ColorResolvable)


## DiscordBaseChannel
```typescript
{
 id: string;
 type: string;
 name: string | null; // null for DM
 createdAt: string;
}
```


## DiscordAttachment
```typescript
{
 id: string;
 name: string | null;
 size: number;
 url: string;
 proxyUrl: string;
}
```

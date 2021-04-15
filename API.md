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

## DiscordEmoji
```typescript
{
 id: string | null;
 name: string;
 identifier: string;
 stringRepresentation: string;
}
```

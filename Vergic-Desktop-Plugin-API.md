# Vergic Desktop Plugin API v1.0.0

### Legend
Name           | explanaition
------------   | -------------
guid           | A unique identifier ex. F2CB5845-12C9-4445-BB8C-FDF5BC3F5D69
conversationId | The guid of an ongoing conversation.
groupId        | The guid of a group.
timeStr        | A utc timestamp ex. 2015-11-04T12:09:38.153Z
rgbString      | A hexadecimal color code, ex #00FF00.


## Actions

Actions are commands sent to the vngage desktop. They are similar to what
an agent can do. Actions are dispatched using vergicDesktopPlugin.send command.
An action must be enabled in the plugin configuration and use the right format.


### setChatInputText
> puts text in the chat text field.

```javascript
action: 'setChatInputText'
conversationId: <conversationId>
msg: string
```
### sendChatMessage
> Sends chat message.

```javascript
action: 'sendChatMessage'
conversationId: <conversationId>
msg: string
```

### sendNote
> Adds note to conversation.
> 
> The note can include markdown.

```javascript
action: 'sendNote'
conversationId: <conversationId>
msg: string
```

## Subscriptions
The plugin will receive subscriptions that are enabled in the plugin
configuration. vergicDesktopPlugin.init starts the subscription listener.


### agentPresence
>The online status of the agent

```javascript
type: 'agentPresence'
presence: online/away
```
### agentGroups
>All groups available to the agent
>
>Only dispatched once

```javascript
type: 'agentGroups'
groups: {
	<groupId>: <groupInfoObject>
	...
}
```
>where a groupInfoObject looks like this
>
```javascript
{
	name: string
}
```

### agentActiveGroups
>Groups where the agent is participating

```javascript
type: 'agentActiveGroups'
groups: {
	<groupId>:true/false
	...
}
```

### conversationOpened
>A conversattion has been opened
>
```javascript
type: 'conversationOpened'
conversationId: <conversationId>,
panelColor: rgbString,
groupId: <groupId>,
```

### conversationClosed
>A conversattion has been closed

```javascript
type: 'conversationClosed',
conversationId: <conversationId>,
panelColor: rgbString,
groupId: <groupId>,
```


### conversationActive
> The current active conversation.
>
> The conversation where the agent is currently writing or interacting

```javascript
type: 'conversationActive'
conversationId: <conversationId>
```

### chatMessages
>Chat messages of a conversation
>The first time the subscription is dispatched, all the messages are sent
>and the porperty state is set to new
>
>Consecutive subscriptions contain new messages and the property state
>will be set to update


```javascript
type: 'chatMessages'
state: new/update
conversationId: <conversationId>,
messages: [
	<messagesObject>
	...
]
```

>where a messageObject looks like this
>
```javascript
{
	message: string,
	speaker: agent/visitor/other
	createdAt: <timeString>,
}
```

### caseInfo
```javascript
type: 'caseCreated'
conversationId: <conversationId>,
caseId: <caseId>
caseTypeId: <caseTypeId>
opportunityId: <opportunityId>
solutionId: <solutionId>
```

### visitorClaims
```javascript
type: 'visitorClaims'
conversationId: <conversationId>,
visitId:<visitId>
claims:[
	{type,values}
	...
]
```



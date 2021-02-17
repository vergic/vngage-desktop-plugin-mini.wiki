# Vergic Desktop Plugin API v1.x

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


### setChatInputText v1.0
> puts text in the chat text field.

```javascript
action: 'setChatInputText'
conversationId: <conversationId>
msg: string
```

### sendChatMessage v1.0
> Sends chat message.

```javascript
action: 'sendChatMessage'
conversationId: <conversationId>
msg: string
```

### sendActionMessage v1.0
> Sends an action message to the conversation.
>
> This requires an action mapped message

```javascript
action: 'sendActionMessage'
conversationId: <conversationId>
actionMessageName: string
actionData: object
```

### setSectionButtonState v1.0
> Sets the state of the plugin section button for a conversation.
>
>The buttonState can be enabled, active or disabled

```javascript
action: 'setSectionButtonState'
conversationId: <conversationId>
buttonState: string
```

### sendNote v1.2
> Adds note to conversation.
> 
> The note can include markdown.

```javascript
action: 'sendNote'
conversationId: <conversationId>
msg: string
```

### setCobrowsing v1.3
> Enters or exits co-browsing.
> 
> 

```javascript
action: 'setCobrowsing'
conversationId: <conversationId>
status: enter/exit
```

### notify v1.3
> Sends a notification that will show as a marker on the pinned plugin button.
> If showToast is set to true a toast will appear if the plugin is closed.
> The toast will display the text sent in the action.
> The notify action only works with a plugin that has display mode set to pinned. For other display modes it has no effect.

```javascript
action: 'notify'
text: string
showToast: true/false
```

## Subscriptions
The plugin will receive subscriptions that are enabled in the plugin
configuration. vergicDesktopPlugin.init starts the subscription listener.


### agentPresence v1.0
>The online status of the agent

```javascript
type: 'agentPresence'
presence: online/away
```

### agentGroups v1.0
>All groups available to the agent
>
>Only dispatched once

```javascript
type: 'agentGroups'
groups: {
	<groupId>: <groupInfoObject>,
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

### agentActiveGroups v1.0
>Groups where the agent is participating

```javascript
type: 'agentActiveGroups'
groups: {
	<groupId>: true/false,
	...
}
```

### conversationOpened v1.0
>A conversation has been opened
>
```javascript
type: 'conversationOpened'
conversationId: <conversationId>
panelColor: rgbString
groupId: <groupId>
conversationStatus: string
connectionStatus: string
visitId: <visitId>
```

### conversationClosed v1.0
>A conversattion has been closed

```javascript
type: 'conversationClosed'
conversationId: <conversationId>
panelColor: rgbString
groupId: <groupId>
```

### conversationActive v1.0
> The current active conversation.
>
> The conversation where the agent is currently writing or interacting

```javascript
type: 'conversationActive'
conversationId: <conversationId>
```

### conversationStatus v1.0
> The status of a conversation.
>
```javascript
type: 'conversationStatus'
conversationId: <conversationId>
status: string
```

### connectionStatus v1.0
> The connection status of a conversation.
>
```javascript
type: 'conversationStatus'
conversationId: <conversationId>
status: string
```

### chatMessages v1.0
>Chat messages of a conversation
>The first time the subscription is dispatched, all the messages are sent
>and the porperty state is set to new
>
>Consecutive subscriptions contain new messages and the property state
>will be set to update


```javascript
type: 'chatMessages'
state: new/update
conversationId: <conversationId>
messages: [
	<messagesObject>,
	...
]
```

>where a messageObject looks like this
>
```javascript
{
	message: string
	speaker: agent/visitor/other
	createdAt: <timeString>
}
```

### caseInfo v1.0
```javascript
type: 'caseCreated'
conversationId: <conversationId>
caseId: <caseId>
caseTypeId: <caseTypeId>
opportunityId: <opportunityId>
solutionId: <solutionId>
```

### visitorClaims v1.0
```javascript
type: 'visitorClaims'
conversationId: <conversationId>
visitId:<visitId>
claims:[
	{type, source, values},
	...
]
```

### webRTCInfo v1.0
>Info about webRTC
>
```javascript
type: 'webRTCInfo'
conversationId: <conversationId>
streamingServerURL: url
streamingServerAuthenticationHash: string
```

### sectionButtonClicked v1.0
>The plugin section button was clicked.
>
```javascript
type: 'sectionButtonClicked'
conversationId: <conversationId>
```

### agentInfo v1.1
>Info about the agent
>
>Only dispatched once
```javascript
type: 'agentInfo'
displayName: string
preferredEmail: string
externalIds: {
     key: value,
     ...
}
```

### conversationCoBrowsing v1.3
>This subscription is dispatched when co-browsing is entered or exited.
>conversationId is set if co-browsing was entered.
>conversationId is empty if co-browsing was exited.
```javascript
type: 'conversationCoBrowsing'
conversationId: <conversationId>
```

### pluginStatus v1.3
>This subscription is dispatched when a pinned plugin is opened or closed.
>This subscription only triggers if the plugin display mode is set to pinned

```javascript
type: 'pluginStatus'
status: open/closed
```

### currentConversationIds v1.3
>This subscription is dispatched when the number visible conversations changes.
>The ids will be empty if no conversations are visible.

```javascript
type: 'currentConversationIds'
ids: [<conversationId>, ...]
```




---
name: sinch-webhooks-triggers
description: "Show available webhook trigger types for Sinch Conversation API"
license: Apache-2.0
argument-hint: [--format=json|table]
user-invocable: true
disable-model-invocation: true
metadata:
  author: Sinch
  version: "1.0.0"
  category: Command
  generated-from: src/commands/api/webhooks/triggers.md
---
# Webhook Triggers Reference

Display all available webhook trigger types for the Sinch Conversation API. Use this as a reference when creating or updating webhooks.

**IMPORTANT: Do NOT generate script files. Do not call any API or tool. Simply display the trigger list below.**

## Input

No arguments required

Arguments: whatever the user typed after the command name, which may be nothing.

## Instructions

**Display the information directly - do not write code or scripts:**

1. Display the complete list of available webhook triggers with descriptions:

### Message Events
- `MESSAGE_DELIVERY` - Fired when a message is delivered to the recipient
- `MESSAGE_INBOUND` - Fired when an inbound message is received from a contact
- `MESSAGE_SUBMIT` - Fired when a message is submitted for sending
- `MESSAGE_INBOUND_SMART_CONVERSATION_REDACTION` - Fired for smart conversation redaction events

### Non-Message Events
- `EVENT_DELIVERY` - Fired when an event (e.g. composing indicator) is delivered
- `EVENT_INBOUND` - Fired when an inbound event is received from a contact

### Conversation Events  
- `CONVERSATION_START` - Fired when a new conversation is started
- `CONVERSATION_STOP` - Fired when a conversation is stopped
- `CONVERSATION_DELETE` - Fired when a conversation is deleted

### Contact Events
- `CONTACT_CREATE` - Fired when a new contact is created
- `CONTACT_DELETE` - Fired when a contact is deleted
- `CONTACT_MERGE` - Fired when contacts are merged
- `CONTACT_UPDATE` - Fired when a contact is updated
- `CONTACT_IDENTITIES_DUPLICATION` - Fired when duplicate contact identities are detected

### Opt-In/Opt-Out Events
- `OPT_IN` - Fired when a contact opts in for messages
- `OPT_OUT` - Fired when a contact opts out from messages

### Capability Events
- `CAPABILITY` - Fired when channel capability information is updated

### Channel Events
- `CHANNEL_EVENT` - Fired for various channel-specific events

### Other Events
- `SMART_CONVERSATIONS` - Fired for smart conversation analysis events
- `RECORD_NOTIFICATION` - Fired for record notification events

2. Provide usage examples for common trigger combinations

3. Link to official documentation for more details

## Examples

View all available triggers:
```
/sinch:api:webhooks:triggers
```

## Common Trigger Combinations

**Basic messaging webhook** (most common):
```
MESSAGE_DELIVERY,MESSAGE_INBOUND
```

**Full message lifecycle tracking**:
```
MESSAGE_SUBMIT,MESSAGE_DELIVERY,MESSAGE_INBOUND
```

**Conversation management**:
```
CONVERSATION_START,CONVERSATION_STOP,MESSAGE_INBOUND,MESSAGE_DELIVERY
```

**Opt-in/Opt-out management**:
```
OPT_IN,OPT_OUT,MESSAGE_INBOUND
```

**Comprehensive monitoring**:
```
MESSAGE_DELIVERY,MESSAGE_INBOUND,MESSAGE_SUBMIT,CONVERSATION_START,CONVERSATION_STOP,OPT_IN,OPT_OUT
```

## API Reference

- **Documentation**: https://developers.sinch.com/docs/conversation/api-reference/conversation/tag/Webhooks/
- **Webhook Events**: https://developers.sinch.com/docs/conversation/webhooks/

## Notes

- This list matches the trigger values accepted by the `create-webhook` and `update-webhook` tools from the `sinch`
  MCP server
- You can configure multiple triggers for a single webhook
- Not all channels support all event types
- Choose only the triggers you need to reduce unnecessary webhook traffic
- `MESSAGE_DELIVERY` and `MESSAGE_INBOUND` are the most commonly used triggers
- Use `CONVERSATION_START` and `CONVERSATION_STOP` for conversation lifecycle tracking

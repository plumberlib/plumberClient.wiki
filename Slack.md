Plumber integrates with [Slack's API](https://api.slack.com/)-specifically, the [Web API](https://api.slack.com/web) (for sending messages) and the [events API](https://api.slack.com/events-api) (for receiving messages). In order to use the Slack API:

1. [Create a new Slack app](https://api.slack.com/apps)
2. Copy the relevant credentials from the Slack Developers page to the Plumber Dashboard
    - Copy "Signing Secret" into "signingSecret"
    - Copy "Verification Token" into "token"
3. Configure the Webhooks
    - Under "Features" in the Slack Developers page, select "Incoming Webhooks"
    - Turn "activate incoming webhooks" on
4. Configure the permissions
    - Under "Features" in the Slack Developers page, select "OAuth & Permissions"
    - Scroll down to "scopes" and click "Add an OAuth Scope"
    - Enable the relevant permissions. For example: app_mentions:read, channels:history, channels:join, channels:read, chat:write, incoming-webhook
5. Configure the Events API
    - Under "Features" in the Slack Developers page, select "Event Subscriptions"
    - Turn "enable events" on
    - Copy the "Slack events endpoint" URL from the Plumber dashboard into "Request URL"
6. Configure the event subscriptions
    - Under "Features" in the Slack Developers page, select "Event Subscriptions"
    - Scroll down to "subscribe to bot events"
    - Enable the relevant permissions. For example: app_mention, message.channels

# Referencing the Web API
See [the Slack API documentation](https://api.slack.com/web#methods) for a list of methods. You can call any method by running `pipe.do('slack', payload)` where `payload` is a web method. For example, posting a message using [`chat.postMessage`](https://api.slack.com/methods/chat.postMessage):

```javascript
pipe.do('slack', {type: 'chat.postMessage', options: { channel: 'C1234567890', text: 'Hello world' } });
```

Note: we do not need to include `token` here; plumber automatically fills it in, as long as it was supplied in the Plumber Dashboard.

# The Events API
When you enable the events API in Slack, all you need to do is subscribe and Slack updates will automatically be pushed to your client. An example message (of type [`'message.channels'`](https://api.slack.com/events/message.channels)):

```javascript
"event": {
    "type": "message",
    "channel": "C024BE91L",
    "user": "U2147483697",
    "text": "Live long and prospect.",
    "ts": "1355517523.000005",
    "event_ts": "1355517523.000005",
    "channel_type": "channel"
}
```
    
Plumber integrates with [Slack's API](https://api.slack.com/)---specifically, the [Web API](https://api.slack.com/web) (for sending messages) and the [events API](https://api.slack.com/events-api) (for receiving messages). In order to use the Slack API:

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
    
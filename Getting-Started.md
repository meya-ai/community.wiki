# Getting Started


> The documentation is under construction. For now we encourage you to join the [#Meya Slack Community](https://erik62.typeform.com/to/tbakOR) for support issues and help.
>
> We're using [this Github repo](https://github.com/meya-ai/community/issues) for feature requests, bugs, questions and example bot source code.

Depending on:
1. how new your are to the **Meya Bot Platform**
2. your level of technical competence,
3. your preferred learning style 

You may want to [look at examples /w source code](https://github.com/meya-ai/community/tree/master/examples/), read docs, or dive right into [creating a bot](https://meya.ai/platform/new).

Although you don't need to know how to write code, you should be comfortable with some  concepts like [YAML](https://en.wikipedia.org/wiki/YAML), text matching, and flow-based design.

## Bot building
The basic steps and activities for building a bot include:
1. **Creating** a bot
  1. Choose a name, username, photo and description
2. **Adding** one or more features to the bot comprise of:
  1. Triggers (regex, keyword, wit.ai, etc)
  2. Flows (the steps or states the bot will traverse for the feature
  3. Components (either built-in or custom code that does some "work")
4. **Testing** the bot
  5. Test the triggers (does it fire?)
  6. Test the flows (do the steps happen and in the correct order?)
  7. Test each component (does your unit of code work?)
4. **Connecting** one or more messaging apps
  1. Twitter
  2. Slack
  3. Kik
  4. Telegram
  5. Twilio (SMS)
5. **Using** your bot
  1. Each bot gets a unique URL that you can share with your users
  2. Try it out in realistic settings to see if it works as intended and "feels right"
6. **Improving** your bot
  1. Add features
  2. Refine features
  3. Delete features

## What can Meya do?

### Meya does:
1. Support text based chat bots
2. Respond to text-based triggers
3. Accept input from the user as questions
4. Support multi-step flows or transactions
4. Store, retrieve and search data at the flow, user, or global scope
5. Run custom code components in Python or Node.js
6. Make API calls to web based services
7. Provide managed connections to popular chat apps
8. Host your bot's settings, code, and data in the cloud
9. Enable easy bot testing, either wholly or it's constituent parts

### Meya will soon:
1. Provide plug and play integrations to popular services like Trello, Google Calendar
2. Include code dependencies from `npm` and `pip`
3. Support photo uploads from chat clients
4. Render rich UI cards natively or as HTML
5. Respond to external triggers as a webhook
6. Handle two-sided contexts: ex. the bot brokers a request between a customer and business employee
7. Support more NLP plugins like AWS Machine Learning, GCE Machine Learning, and IBM Watson

### Meya doesn't:
1. Act as an omnipresent being that "just works"
2. Figure out the best user experience for your bot (that's up to you)
3. Message other users programmatically
4. Act as a general NLP processor that says the right thing at the right time
5. Directly learn from your users, although you can leverage machine learning with plugins, intent filters and your own models
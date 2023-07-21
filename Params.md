The `params` object is available in all actions and allows to conveniently parse the [Update](https://core.telegram.org/bots/api#update) object.

Fetch user's response:

```ruby
params.message_text # => the text of the message sent by user

params.callback_data # => the data associated with the callback button

params.inline_data # => the text of the inline query
```

Check for the commands:

```ruby
params.start? # => returns true if `/start` or `/startgroup` message received

params.command? # => returns true if the message received is a command
```

Fetch the [deep-link payload](https://core.telegram.org/bots/features#deep-linking):

```ruby
params.deep_link_payload
```

Utility methods:

```ruby
params.language_code # => language tag of the user's language; defaults to "en"

params.user_id # => unique identifier for this user or bot

params.username # => user's or bot's username

params.message # => the Message object (https://core.telegram.org/bots/api#message)
```

Use `[]` to access raw parameters:

```ruby
params["poll"]["is_anonymous"]
```

Previous: [Customization](Customization) Next: [Shared Step](Shared-Step)
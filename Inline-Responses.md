Telegram API allows to make requests in response to updates. This is possible if you're using webhooks.

First, enable inline mode on the Telegram client. You can use a shared step for this:

```ruby
class BaseAction < TelegramWorkflow::Action
  def shared
    client.inline = true
  end
end
```

Next, change your controller to respond with the result of `TelegramWorkflow.process` call:

```ruby
class TelegramWebhooksController < ApplicationController
  def create
    response = TelegramWorkflow.process(params)
    render json: response
  end
end
```

Inline mode might be used for high loaded bots which [are hitting limits](https://core.telegram.org/bots/faq#my-bot-is-hitting-limits-how-do-i-avoid-this) and are receiving 429 errors.

Keep it in in mind that it's not possible to send more than one request in a row while in inline mode:

```ruby
class MyAction < TelegramWorkflow::Action
  def initial
    client.inline = true

    on_redirect do
      client.send_message text: "first message" # => success
      client.send_message text: "second message" # => raises TelegramWorkflow::Errors::DoubleInlineRequest
    end
  end
end
```

Previous: [Uploading a file](Uploading-a-file) Next: [Testing](Testing)
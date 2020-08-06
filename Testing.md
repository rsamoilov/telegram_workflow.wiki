Require `telegram_workflow/rspec` to access testing helpers. Store then your tests under `spec/telegram_actions` or tag them with `type: :telegram_action`.

Testing utility provides `send_message` helper to emulate messages sent into the chat.

```ruby
# send a message
send_message message_text: "text"

# send CallbackQuery data
send_message callback_data: "data"

# send InlineQuery data
send_message inline_data: "data"

# customize the params
send_message { |params| params[:edited_channel_post] = { text: "message" } }
```

Also, `subject.client` and `subject.flow` spies are available.
Use `subject.client` to track calls to the API client inside your actions.
Use `subject.flow` to track redirects to other steps or actions.

Suppose we have the following action:

```ruby
class AskForBirthday < TelegramWorkflow::Action
  def initial
    on_redirect do
      client.send_message text: "What year is your birthday?"
    end

    on_message do
      Birthday.create! date: params.message_text
      redirect_to DisplayAge
    end
  end
end
```

Now, let's add some tests for this action:

```ruby
require "telegram_workflow/rspec"

RSpec.describe AskForBirthday, type: :telegram_action do
  it "asks for user's birthday" do
    expect(subject.client).to have_received(:send_message).with(text: "What year is your birthday?")
    expect {
      send_message message_text: "10/10/2000"
    }.to change { Birthday.count }.by(1)

    expect(subject.flow).to have_received(:redirect_to).with(DisplayAge)
  end
end
```

As you can see, testing utility starts the flow automatically, calling `initial` step on `described_class`.

Previous: [Inline Responses](Inline-Responses)
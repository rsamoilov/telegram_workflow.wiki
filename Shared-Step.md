You might want to have some logic cut out from the bot's workflow. For example, redirect to an inital action anytime a user sends `/cancel` command.
This can be done with a `shared` step.

All the [global objects](Public-API) can be accessed from the `shared` step.

The step definition should be available in all your actions. So define a base class for all your actions first:

```ruby
class BaseAction < TelegramWorkflow::Action
end
```

Then, add a shared step definition:

```ruby
class BaseAction < TelegramWorkflow::Action
  def shared
    if params.message_text == "/cancel"
      # redirect to initial action
    else
      super
    end
  end
end
```

It is important to call `super` in case there is no match. This will tell the gem that the shared step was not processed and a regular workflow should be continued.

Now inherit all your actions from `BaseAction`:

```ruby
class AskForBirthday < BaseAction
  ...
end
```

Also, shared step can be used to set things up on every update, e.g.:

```ruby
class BaseAction < TelegramWorkflow::Action
  def shared
    I18n.locale = params.language_code
    super
  end
end
```

Previous: [Params](Params) Next: [Uploading a file](Uploading-a-file)
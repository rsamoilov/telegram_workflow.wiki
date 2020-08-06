Use `TelegramWorkflow::InputFile` to upload a file:

```ruby
client.send_photo photo: TelegramWorkflow::InputFile.new("/Users/telegram/images/image1.jpg")
```

`filename` and `content_type` fields can be customized:

```ruby
file = StringIO.new("hello!")
client.send_document document: TelegramWorkflow::InputFile.new(file, filename: "hello.txt")
```

`TelegramWorkflow::InputFile` accepts instance of `String`, `StringIO`, `File` or `Pathname` as a file.

Previous: [Shared Step](Shared-Step) Next: [Inline Responses](Inline-Responses)
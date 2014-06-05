### Inbound and Outbound

Use `#get_messages` to retrieve messages (`:count` and `:offset` parameters 
control pagination). Access inbound messages by passing `:inbound => true` as
a parameter.

``` ruby
client.get_messages(count: 1, offset: 0)
# => [{:message_id=>"41f03342-xxxx-xxxx-xxxx-558caedb5e82", :to=>[{"Email"=>"info@wildbit.com", "Name"=>nil}], :cc=>[], :bcc=>[], :recipients=>["info@wildbit.com"], :received_at=>"2014-01-15T16:41:22.4533537-05:00", :from=>"\"Postmark\" <support@postmarkapp.com>", :subject=>"Good Luck With The Gem", :attachments=>[]}] 
```

Use `#get_message` to get details for a specific message using ID:

``` ruby
client.get_message('41f03342-xxxx-xxxx-xxxx-558caedb5e82')
# => {:text_body=>"...", :body=>"...", :message_id=>"41f03342-xxxx-xxxx-xxxx-558caedb5e82", :to=>[{"Email"=>"info@wildbit.com", "Name"=>nil}], :cc=>[], :bcc=>[], :recipients=>["info@wildbit.com"], :received_at=>"2014-01-15T16:41:22.4533537-05:00", :from=>"\"Postmark\" <support@postmarkapp.com>", :subject=>"Good Luck With The Gem", :attachments=>[]}
```

Use `#dump_message` to get the full message body:

``` ruby
client.dump_message('41f03342-xxxx-xxxx-xxxx-558caedb5e82')
# => {:body=>"..."}
```

There is also a handy `#messages` enumerator allowing you to easily manipulate big data arrays.

``` ruby
client.messages.lazy.select { |m| DateTime.parse(m[:received_at]).day.even? }.first(5)
# => [{...}, {...}]
```

You can get more details about the underlying endpoints and parameters they
accept in [Postmark Developer Docs](http://developer.postmarkapp.com/developer-messages.html).

### Accessing Opens

Use `#get_opens` to retrieve opens (`:count` and `:offset` parameters 
control pagination).

``` ruby
client.get_opens(count: 1, offset: 0)
```

Use `#get_opens_by_message_id` to access opens related to a specific message.

``` ruby
client.get_opens_by_message_id('41f03342-xxxx-xxxx-xxxx-558caedb5e82', count: 1, offset: 0)
```

There are also two enumerators serving the same purpose:

``` ruby
client.opens.take(3)
client.opens_by_message_id('41f03342-xxxx-xxxx-xxxx-558caedb5e82').first
```
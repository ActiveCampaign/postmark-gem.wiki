For these API requests you will need to use a server API token. 
Once you obtain it, you will need to use server API client.

``` java
server_token = 'xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx'
client = Postmark::ApiClient.new(<server token>, http_open_timeout: 15)
```

List sent messages.

``` ruby
client.get_messages(count: 1, offset: 0)

# => [{:message_id=>"41f03342-xxxx-xxxx-xxxx-558caedb5e82", :to=>[{"Email"=>"info@wildbit.com", "Name"=>nil}], :cc=>[], :bcc=>[], :recipients=>["info@wildbit.com"], :received_at=>"2014-01-15T16:41:22.4533537-05:00", :from=>"\"Postmark\" <support@postmarkapp.com>", :subject=>"Good Luck With The Gem", :attachments=>[]}] 
```

Retrieve single message details.

Use `get_message` to get details for a specific message using ID:

``` ruby
client.get_message('41f03342-xxxx-xxxx-xxxx-558caedb5e82')

# => {:text_body=>"...", :body=>"...", :message_id=>"41f03342-xxxx-xxxx-xxxx-558caedb5e82", :to=>[{"Email"=>"info@wildbit.com", "Name"=>nil}], :cc=>[], :bcc=>[], :recipients=>["info@wildbit.com"], :received_at=>"2014-01-15T16:41:22.4533537-05:00", :from=>"\"Postmark\" <support@postmarkapp.com>", :subject=>"Good Luck With The Gem", :attachments=>[]}
```

Retriveve single message dump content.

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

List processed messages.

``` ruby
client.get_messages(count: 1, offset: 0, inbound: true)
```

List single processed message details.

``` ruby
client.get_message('41f03342-xxxx-xxxx-xxxx-558caedb5e82', inbound: true)
```
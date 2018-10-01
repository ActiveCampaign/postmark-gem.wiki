You might want to save identifiers of messages you send. Postmark provides you
with a unique Message-ID, which you can
[use to retrieve bounces](http://blog.postmarkapp.com/post/24970994681/using-messageid-to-retrieve-bounces)
later. This example shows you how to access the Message-ID of a sent email message.

``` ruby
message = Mail.new
# ...
message.deliver
message['Message-ID']

# => cadba131-f6d6-4cfc-9892-16ee738ba54c

message.message_id
# => "cadba131-f6d6-4cfc-9892-16ee738ba54c"
```
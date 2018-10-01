With [Postmark](https://postmarkapp.com/) you can send email super easy. Before diving into this chapter, make sure you have checked out our [getting started page](https://github.com/wildbit/postmark-gem/wiki/Getting-Started).

To send a simple email, all you need is to create a mail message object, retrieve Postmark API client and send the message. You can validate the message by validating result of MessageResponse class.

For these API requests you will need to use a server API token. 
Once you obtain it, you will need to use server API client.

``` ruby
client = Postmark::ApiClient.new(<server token>, http_open_timeout: 15)
```

## Deliver a simple message

``` ruby
client.deliver(from: 'sheldon@bigbangtheory.com',
               to: 'Leonard Hofstadter <leonard@bigbangtheory.com>',
               subject: 'Re: Come on, Sheldon. It will be fun.',
               text_body: 'That\'s what you said about the Green Lantern.')

# => {:to=>"Leonard Hofstadter <leonard@bigbangtheory.com>", :submitted_at=>"2013-05-09T02:45:16.2059023-04:00", :message_id=>"b2b268e3-6a70-xxxx-b897-49c9eb8b1d2e", :error_code=>0, :message=>"OK"}
```

## Sending a message with tag

You can categorize outgoing email using the optional :tag property. If you use different tags for the different types of emails your application generates, you will be able to get detailed statistics for them through the Postmark user interface.

``` ruby
client.deliver(from: 'sheldon@bigbangtheory.com',
               to: 'Penny <penny@bigbangtheory.com>',
               subject: 'Re: You cleaned my apartment???',
               text_body: 'I couldn\'t sleep knowing that just outside my ' \
                     'bedroom is our living room and just outside our ' \
                     'living room is that hallway and immediately adjacent ' \
                     'to that hallway is this!',
               tag: 'confidential')

# => {:to=>"Penny <penny@bigbangtheory.com>", :submitted_at=>"2013-05-09T03:00:55.4454938-04:00", :message_id=>"34aed4b3-3a95-xxxx-bd1d-88064909cc93", :error_code=>0, :message=>"OK"}
```

## Sending a message with metadata

``` ruby
message = Mail.new do
  from            'leonard@bigbangtheory.com'
  to              'Dr. Sheldon Cooper <sheldon@bigbangtheory.com>'
  subject         'Have you seen these pictures of yours?'
  body            'You look like a real geek!'
  add_file        '1.jpeg'
  metadata        {"Example1"=>"value","Example2"=>"value"}

  delivery_method Mail::Postmark, :api_token => 'your-postmark-api-token'
end

message.deliver
# => #<Mail::Message:70185826686240, Multipart: true, Headers: <From: leonard@bigbangtheory.com>, <To: sheldon@bigbangtheory.com>, <Message-ID: ba644cc1-b5b1-4bcb-aaf8-2f290b5aad80>, <Subject: Have you seen these pictures of yours?>, <Content-Type: multipart/mixed; boundary=--==_mimepart_5121f9f1ec653_12c53fd569035ad817726>>
```

## Sending a message with open tracking enabled

Notice that we set track_opens field to true, to enable open tracking for this message.

``` ruby
message = Mail.new do
  from            'sheldon@bigbangtheory.com'
  to              'Leonard Hofstadter <leonard@bigbangtheory.com>'
  subject         'Re: What, to you, is a large crowd?'

  content_type    'text/html; charset=UTF-8'
  body            '<p>Any group big enough to trample me to death. General ' \
                  'rule of thumb is 36 adults or 70 children.</p>'

  track_opens     true 

  delivery_method Mail::Postmark, :api_token => 'your-postmark-api-token'
end

message.deliver

# => #<Mail::Message:70355902117460, Multipart: false, Headers: <From: sheldon@bigbangtheory.com>, <To: leonard@bigbangtheory.com>, <Message-ID: 3a9370a2-6c24-4304-a03c-320a54cc59f7>, <Subject: Re: What, to you, is a large crowd?>, <Content-Type: text/html; charset=UTF-8>>
``` 

## Sending a message with link tracking enabled

Setting up link tracking is easy. All you need to to is set the message to track links with setting tracking type to: 

* html
* text
* html_and_text

This will allow Postmark to track emails in text, html body of your message or both.

Notice that we set track_links field to :html_and_text, to enable link tracking for both plain text and html parts for this message.

``` ruby
message = Mail.new do
  from            'sheldon@bigbangtheory.com'
  to              'Leonard Hofstadter <leonard@bigbangtheory.com>'
  subject         'Re: What, to you, is a large crowd?'

  text_part do
    body          'Any group big enough to trample me to death. General rule of thumb is 36 adults or 70 children - http://www.example.com.'
  end

  html_part do
    content_type  'text/html; charset=UTF-8'
    body          '<p>Any group big enough to trample me to death. ' \
                  'General <a href="http://www.example.com">rule of thumb</a> is 36 adults or 70 ' \
                  'children.</p>'
  end

  track_links     :html_and_text

  delivery_method Mail::Postmark, :api_token => 'your-postmark-api-token'
end

message.deliver

# => #<Mail::Message:70355902117460, Multipart: true, Headers: <From: sheldon@bigbangtheory.com>, <To: leonard@bigbangtheory.com>, <Message-ID: 1a1370a1-6c21-4304-a03c-320a54cc59f7>, <Subject: Re: What, to you, is a large crowd?>, <Content-Type: multipart/alternative; boundary=--==_mimepart_58380d6029b17_20543fd48543fa14977a>, <TRACK-LINKS: HtmlAndText>>

## Sending a message with attachments

``` ruby
message = Mail.new do
  from            'leonard@bigbangtheory.com'
  to              'Dr. Sheldon Cooper <sheldon@bigbangtheory.com>'
  subject         'Have you seen these pictures of yours?'
  body            'You look like a real geek!'
  add_file        '1.jpeg'

  delivery_method Mail::Postmark, :api_token => 'your-postmark-api-token'
end

message.attachments['sheldon.jpeg'] = File.read('2.jpeg')

message.deliver

# => #<Mail::Message:70185826686240, Multipart: true, Headers: <From: leonard@bigbangtheory.com>, <To: sheldon@bigbangtheory.com>, <Message-ID: ba644cc1-b5b1-4bcb-aaf8-2f290b5aad80>, <Subject: Have you seen these pictures of yours?>, <Content-Type: multipart/mixed; boundary=--==_mimepart_5121f9f1ec653_12c53fd569035ad817726>>
```

You can also make an attachment inline:

```message.attachments.inline['sheldon.jpeg'] = File.read('2.jpeg')```

Then simply use Mail::Part#url method to reference it from your email body.

```<p><img src="<%= message.attachments['sheldon.jpeg'].url %>" alt="Dr. Sheldon Cooper"></p>```

## Sending message to multiple recipients

Posmark Java library allows you to specify in detail to which recipients you want to send emails. It allows you to specify recipient type (To:, Cc:, Bcc:) , and to specify full name or recipients too. Let's checkout some examples how to set them up.

Sending email to recipients with full names included with email address:

``` java
// create email message
Message message = new Message("from@example.com", "andrew@example.com", "Hello from Postmark!", "Hello body");

// set recipients with full name by using Hash Maps
HashMap<String, String> to = new HashMap<>();
to.put("John Smith", "john@example.com");
to.put("Milan Gornik", "milan@example.com");

HashMap<String, String> cc = new HashMap<>();
cc.put("Andrew Teken", "andrew@example.com");

message.setTo(to);
message.setCc(cc);

// Deliver message with full name recipients
client.deliverMessage(message);
``` 

Sending email to array of recipient email addresses.

``` java
// create email message
Message message = new Message("from@example.com", "andrew@example.com", "Hello from Postmark!", "Hello body");

// set a simple list of recipients
ArrayList<String> to = new ArrayList<>();
to.add("derek@example.com");
to.add("matt@example.com");

message.setTo(to);

// Deliver message with array of recipients
client.deliverMessage(message);

``` 

## Deliver email in batches

Sometimes you would like to send many emails at once. Postmark allows you to do that by sending array of emails in batches. In order to do that, check out the following code example:

``` java

// create array of email messages
ArrayList<Message> messages = new ArrayList<>();
messages.add(new Message("from@example.com", "milan@example.com", "Hello from Postmark!", "Hello body"));
messages.add(new Message("from@example.com", "artem@example.com", "Hello from Postmark again!", "Hello body"));

// Deliver messages by batch
ArrayList<MessageResponse> responses = client.deliverMessage(messages);
``` 



       
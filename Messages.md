For these API requests you will need to use a server API token. 
Once you obtain it, you will need to use server API client.

``` java
server_token = 'xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx'
client = Postmark::ApiClient.new(<server token>, http_open_timeout: 15)
```

List sent messages.

``` java 
// outbound messages
OutboundMessages messages = client.getMessages(Parameters.init().build("count", 4).build("offset", 0));
String messageId = messages.getMessages().get(0).getMessageId();
```

Retrieve single message details.

``` java
// outbound message details
OutboundMessageDetails message = client.getMessageDetails(messageId);
System.out.println(message.getReceivedAt());
```

Retriveve single message dump content.

``` java
// outbound message dump
OutboundMessageDump messageDump = client.getMessageDump(messageId);
System.out.println(message.getBody());
```

List processed messages.

``` java
// inbound messages
InboundMessages inboundMessages = client.getInboundMessages(Parameters.init().build("count", 6).build("offset", 0));
messageId = inboundMessages.getInboundMessages().get(0).getMessageId();
System.out.println(inboundMessages.getInboundMessages().get(0).getDate());
```

List single processed message details.

``` java
// inbound message details
InboundMessageDetails inboundMessageDetails = client.getInboundMessageDetails(messageId);
System.out.println(inboundMessageDetails.getHeaders());
```

Retry failed inbound message.

``` java
// retry inbound message
String response = client.retryFailedInboundMessage(messageId);
```

Bypass inbound message.

``` java
// bypass inbound message
String response = client.bypassInboundMessage(messageId);
```
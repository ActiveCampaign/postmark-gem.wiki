For these API requests you will need to use a account API token. 
Once you obtain it, you will need to use account API client.

``` java
AccountApiClient client = Postmark.getAccountApiClient(<account token>);
```

You can easily list and manage all sender signatures within your account.

``` java
// list sender signatures
Signatures senders = client.getSenderSignatures(Parameters.init().build("count",6).build("offset",0));
Integer senderId = senders.getSenderSignatures().get(0).getId();
```

Retrieve sender signature details.

``` java
// list sender signature details
SignatureDetails senderDetails = client.getSenderSignatureDetails(senderId);
System.out.println(senderDetails.getConfirmed());
```

Create a new sender signature.

``` java
SignatureToCreate signature = new SignatureToCreate();
signature.setFromEmail("from@example.com");
signature.setName("John Smith");
signature.setReplyToEmail("reply@example.com");

// create sender signature
SignatureDetails senderDetails = client.createSenderSignature(signature);
Integer senderId = senderDetails.getId();
```

Update sender signature.

``` java
SignatureToCreate signature = new SignatureToCreate();
signature.setName("Matt Smith");

// update sender signature
SignatureDetails senderDetails = client.setSenderSignature(senderId, signature);
```

Delete existing sender signature.

``` java
// delete sender signature
String response = client.deleteSenderSignature(senderId);
```
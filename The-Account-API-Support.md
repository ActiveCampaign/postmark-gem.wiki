The postmark gem also helps you to communicate with the [Postmark Account API](https://postmarkapp.com/developer/user-guide/managing-your-account). To get started you will need an account-wise access token which you can find on the [API Tokens](https://account.postmarkapp.com/api_tokens) tab in your Postmark account. When you have it, create an instance of `Postmark::AccountApiClient` like shown below:

``` ruby
client = Postmark::AccountApiClient.new(token, secure: true)
```

The second optional argument for the Account API client is the options hash. The options of a primary interest are:

* `http_open_timeout` — time to wait for a TCP connection to be established to the Postmark API (in seconds, default 5).
* `http_read_timeout` — time to wait for one block to be read from the Postmark API response (in seconds, default 15).
* `secure` — a boolean flag to enable SSL (`true` or `false`, default `false`).

### Managing Sender Signatures

The client allows you to automate your sender signatures’ management. For example, use the code below to [get a list](https://postmarkapp.com/developer/api/signatures-api#list-sender-signatures) of first N signatures:

``` ruby
client.get_signatures(offset: 0, count: 30)
# => [{:domain=>"wildbit.com", :email_address=>"info@wildbit.com", :reply_to_email_address=>"", :name=>"Wildbit", :confirmed=>true, :id=>2}]
```

Get a signatures enumerator:

``` ruby
client.signatures.map { |s| s[:id] }
# => [2]

client.signatures.lazy.select { |s| s[:domain] == 'wildbit.com' }.first(2)
# => [{:domain=>"wildbit.com", :email_address=>"info@wildbit.com", :reply_to_email_address=>"", :name=>"Wildbit", :confirmed=>true, :id=>2}]

client.signatures.size # Lazily evaluated on Ruby 2.0.0 and above, not supported on legacy Ruby versions
# => 1

client.signatures.count # Calculates a count through iteration
# => 1
```

[Create new](https://postmarkapp.com/developer/api/signatures-api#create-signature) signatures:

``` ruby
client.create_sender(name: 'Postmark', from_email: 'support@postmarkapp.com')
# => {:domain=>"postmarkapp.com", :email_address=>"support@postmarkapp.com", :reply_to_email_address=>"", :name=>"Postmark", :confirmed=>false, ..., :id=>1}
```

[Update existing](https://postmarkapp.com/developer/api/signatures-api#edit-signature) signatures:

``` ruby
client.update_sender(1, name: 'Postmarkapp')
# => {:domain=>"wildbit.com", :email_address=>"support@postmarkapp.com", :reply_to_email_address=>"", :name=>"Postmarkapp", :confirmed=>false, ..., :id=>1}
```

[Get details](https://postmarkapp.com/developer/api/signatures-api#sender-signature) for a signature:

``` ruby
client.get_sender(1)
# => {:domain=>"wildbit.com", :email_address=>"support@postmarkapp.com", ... }
```

[Check on SPF](https://postmarkapp.com/developer/api/signatures-api#verify-spf) verification status:

``` ruby
client.verified_sender_spf?(129549)
# => true 
```

[Re-send](https://postmarkapp.com/developer/api/signatures-api#resend-confirmation) confirmation email for a signature:

``` ruby
client.resend_sender_confirmation(1)
# => {:error_code=>0, :message=>"Confirmation email for Sender Signature support@postmarkapp.com was re-sent."} 
```

[Request DKIM record](https://postmarkapp.com/developer/api/signatures-api#request-dkim) renewal:

``` ruby
client.request_new_sender_dkim(1)
# => {:dkim_text_value => '', ...}
```

[Delete](https://postmarkapp.com/developer/api/signatures-api#delete-signature) a signature:

``` ruby
client.delete_signature(1)
# => {:error_code=>0, :message=>"Signature support@postmarkapp.com removed."}
```



For these API requests you will need to use a account API token. 
Once you obtain it, you will need to use account API client.

``` ruby
account_token = 'xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx'
client = Postmark::AccountApiClient.new(account_token, secure: true)
```

You can easily list and manage all sender signatures within your account.

### List sender signatures

``` ruby
client.get_signatures(offset: 0, count: 30)

# => [{:domain=>"example.com", :email_address=>"info@example.com", :reply_to_email_address=>"", :name=>"My Business", :confirmed=>true, :id=>2}]
```

Get a signatures enumerator:

``` ruby
client.signatures.map { |s| s[:id] }
# => [2]

client.signatures.lazy.select { |s| s[:domain] == 'example.com' }.first(2)
# => [{:domain=>"example.com", :email_address=>"info@example.com", :reply_to_email_address=>"", :name=>"My Business", :confirmed=>true, :id=>2}]

client.signatures.size # Lazily evaluated on Ruby 2.0.0 and above, not supported on legacy Ruby versions
# => 1

client.signatures.count # Calculates a count through iteration
# => 1
```

### Retrieve sender signature details

``` ruby
client.get_sender(1)
# => {:domain=>"example.com", :email_address=>"support@postmarkapp.com", ... }
```

### Create a new sender signature

``` ruby
client.create_sender(name: 'Postmark', from_email: 'support@postmarkapp.com')

# => {:domain=>"postmarkapp.com", :email_address=>"support@postmarkapp.com", :reply_to_email_address=>"", :name=>"Postmark", :confirmed=>false, ..., :id=>1}
```

### Update sender signature

``` ruby
client.update_sender(1, name: 'Postmarkapp')

# => {:domain=>"example.com", :email_address=>"support@postmarkapp.com", :reply_to_email_address=>"", :name=>"Postmarkapp", :confirmed=>false, ..., :id=>1}
```

**Delete existing sender signature**

``` ruby
client.delete_signature(1)

# => {:error_code=>0, :message=>"Signature support@postmarkapp.com removed."}
```

### Resend confirmation email

[Re-send](https://postmarkapp.com/developer/api/signatures-api#resend-confirmation) confirmation email for a signature:

``` ruby
client.resend_sender_confirmation(1)

# => {:error_code=>0, :message=>"Confirmation email for Sender Signature support@postmarkapp.com was re-sent."} 
```

### Request new Sender DKIM

``` ruby
client.request_new_sender_dkim(1)

# => {:dkim_text_value => '', ...}
```
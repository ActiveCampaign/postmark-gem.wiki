For these API requests you will need to use a server API token. 
Once you obtain it, you will need to use server API client.

``` ruby
server_token = 'xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx'
client = Postmark::ApiClient.new(server_token)
```

### Get list of available suppressions

``` ruby
suppressions = client.get_suppressions_dump(:outbound)

suppressions.first
# => {:email_address=>"john@example.com", :suppression_reason=>"HardBounce", :origin=>"Recipient", :created_at=>"2019-08-20T05:53:40-04:00"}
```

### Create suppressions

You can create new suppressions by providing a message stream on a server and array of email addresses to suppress.

``` ruby
client.create_suppressions(:outbound, ['john@example.com', 'smith@example.com'])

# => [{:email_address=>"john@example.com", :status=>"Suppressed"}, {:email_address=>"smith@example.com", :status=>"Suppressed"}]
``` 

### Delete suppressions

``` ruby
client.delete_suppressions(:outbound, ['john@example.com', 'smith@example.com'])

# => [{:email_address=>"john@example.com", :status=>"Deleted"}, {:email_address=>"smith@example.com", :status=>"Deleted"}]
``` 
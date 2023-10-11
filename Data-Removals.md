https://postmarkapp.com/developer/api/data-removals-api

For these API requests you will need to use the account API token. 

``` ruby
account_token = "xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx"
client = Postmark::AccountApiClient.new(account_token)
```

### Create a Data Removal request

``` ruby
client.request_data_removal(
  requested_for: "recipient@example.com", 
  requested_by: "admin@example.com", 
  notify_when_completed: true
)

# => { id: 1234, status: "Pending" }
```


### Check a Data Removal request status

``` ruby
client.get_data_removal_status(1234)

# => { id: 1234, status: "Done" }
```
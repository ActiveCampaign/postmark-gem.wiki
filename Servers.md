For these API requests you will need to use a account API token. 
Once you obtain it, you will need to use account API client.

``` ruby
account_token = 'xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx'
client = Postmark::AccountApiClient.new(account_token, secure: true)
```

Get server by ID

``` ruby
client.get_server(1)

# => { "ID": 1,"Name": "Staging Testing", "Color": "Red" ...}
``` 

Create server

``` ruby
client.create_server({
  "Name": "Staging Testing",
  "Color": "red",
  "SmtpApiActivated": true,
  "RawEmailEnabled": false
})
``` 

Update server

``` ruby
client.update_server(1, {
  "Name": "Staging Testing",
  "Color": "red",
  "SmtpApiActivated": true,
  "RawEmailEnabled": false
})
``` 

Get list of servers

``` ruby
client.get_servers(count: 1, offset:0)
``` 
Delete a server

``` ruby
client.delete_server(1)
``` 

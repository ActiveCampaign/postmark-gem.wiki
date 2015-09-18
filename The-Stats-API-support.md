The full API documentation for the Stats API can be found [on the Postmark site](http://developer.postmarkapp.com/developer-api-stats.html).

The Stats API uses the server-level API client.

``` ruby
your_server_token = 'xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx'
client = Postmark::ApiClient.new(your_token_token)
```

### Get stats totals

The `#get_stats_totals` method will get the total number of Sent, Opened, Bounced, etc emails for the time period. [Full API documentation](http://developer.postmarkapp.com/developer-api-stats.html#overview) for this method.

``` ruby
client.get_stats_totals(tag: 'welcome', fromdate: '2015-09-01', todate: '2015-09-30')

{
  :sent=>5234,
  :bounced=>35,
  :smtp_api_errors=>6,
  :bounce_rate=>0.669,
  :spam_complaints=>0,
  :spam_complaints_rate=>0.0,
  :tracked=>2338,
  :opens=>1260,
  :unique_opens=>588,
  :with_client_recorded=>556,
  :with_platform_recorded=>588,
  :with_read_time_recorded=>588
}
```

### Get stats counts

The `#get_stats_counts` method takes two arguments:
  * symbol for the kind of stat to get: `:sends`, `:bounces`, `:spam`, `:tracked`, and `:opens`
  * optional hash for arguments: `:tag`, `:fromdate`, `:todate`, and `:type`

``` ruby
client.get_stats_counts(:sends, fromdate: '2015-09-15')

{
  :days => [
    {:date => "2015-09-15", :sent => 9 }, 
    {:date => "2015-09-16", :sent => 3 }, 
    {:date => "2015-09-17", :sent => 7 }, 
    {:date => "2015-09-18", :sent => 1 }
  ], 
  :sent => 20
}
```

The `:type` argument can be used when getting `:opens` stats to get specific opens stats:
  * `:platforms` - Break down opens by desktop, mobile, or webmail.
  * `:emailclients` - Break down opens by email clients.
  * `:readtimes` - Break down opens by how long emails were read.

``` ruby
client.get_stats_counts(:opens, fromdate: '2015-09-15', type: :emailclients)

{
  :days => [
    {:date => "2015-09-15", :gmail => 3 }, 
    {:date => "2015-09-16", :gmail => 1 }, 
    {:date => "2015-09-17", :gmail => 5 }
  ], 
  :gmail => 9
}
```
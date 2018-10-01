## Inbound Rules

To [create a new trigger inbound rule trigger](https://postmarkapp.com/developer/api/inbound-rules-triggers-api#create-trigger), use `#create_trigger` method.

``` ruby
api_client.create_trigger(:inbound_rules, :rule => "example.com")
# => {:rule=>"example.com", :id=>43}
```

To [remove a trigger by ID](https://postmarkapp.com/developer/api/inbound-rules-triggers-api#delete-single-trigger), use `#delete_trigger` method.

``` ruby
api_client.delete_trigger(:inbound_rules, 42)
# => {:error_code=>0, :message=>"Rule someone@example.com removed."}
```
To [access all created triggers](https://postmarkapp.com/developer/api/inbound-rules-triggers-api#list-triggers) of a specified type, use `#triggers` enumerator.

``` ruby
api_client.triggers(:inbound_rules).take(3)
# => [{:rule=>"example.com", :id=>43}]
```
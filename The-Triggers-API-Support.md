You can use a `Postmark::ApiClient` instance to manage Triggers. 

## Tag Triggers

To [create a new trigger](http://developer.postmarkapp.com/developer-triggers.html#create-trigger-tag) of a specified type, use `#create_trigger` method.

``` ruby
api_client.create_trigger(:tags, :match_name => "my-tag", :track_opens => true)
# => {:id=>42, :match_name=>"my-tag", :track_opens=>true}
```

To [get a trigger’s details by ID](http://developer.postmarkapp.com/developer-triggers.html#get-trigger-tag), use `#get_triggers` method.

``` ruby
api_client.get_trigger(:tags, 42)
# => {:id=>42, :match_name=>"my-tag", :track_opens=>true} 
```

To [update a trigger by ID](http://developer.postmarkapp.com/developer-triggers.html#update-trigger-tag), use `#update_trigger` method.

``` ruby
api_client.update_trigger(:tags, 42, :match_name => "my-tag-renamed", :track_opens => true)
# => {:id=>42, :match_name=>"my-tag-renamed", :track_opens=>true}
```

To [remove a trigger by ID](http://developer.postmarkapp.com/developer-triggers.html#delete-trigger-tag), use `#delete_trigger` method.

``` ruby
api_client.delete_trigger(:tags, 42)
# => {:error_code=>0, :message=>"Tag 42 removed."} 
```

To [access all created triggers](http://developer.postmarkapp.com/developer-triggers.html#search-triggers) of a specified type, use `#triggers` enumerator.

``` ruby
api_client.triggers(:tags).take(20)
# => [{:id=>42, :match_name=>"my-tag-renamed", :track_opens=>true}]
```

## Inbound Rules

To [create a new trigger inbound rule trigger](https://postmarkapp.com/developer/api/inbound-rules-triggers-api#create-trigger), use `#create_trigger` method.

``` ruby
api_client.create_trigger(:tags, :match_name => "my-tag", :track_opens => true)
# => {:id=>42, :match_name=>"my-tag", :track_opens=>true}
```

To [get a trigger’s details by ID](http://developer.postmarkapp.com/developer-triggers.html#get-trigger-tag), use `#get_triggers` method.

``` ruby
api_client.get_trigger(:tags, 42)
# => {:id=>42, :match_name=>"my-tag", :track_opens=>true} 
```

To [update a trigger by ID](http://developer.postmarkapp.com/developer-triggers.html#update-trigger-tag), use `#update_trigger` method.

``` ruby
api_client.update_trigger(:tags, 42, :match_name => "my-tag-renamed", :track_opens => true)
# => {:id=>42, :match_name=>"my-tag-renamed", :track_opens=>true}
```

To [remove a trigger by ID](http://developer.postmarkapp.com/developer-triggers.html#delete-trigger-tag), use `#delete_trigger` method.

``` ruby
api_client.delete_trigger(:tags, 42)
# => {:error_code=>0, :message=>"Tag 42 removed."} 
```

To [access all created triggers](http://developer.postmarkapp.com/developer-triggers.html#search-triggers) of a specified type, use `#triggers` enumerator.

``` ruby
api_client.triggers(:tags).take(20)
# => [{:id=>42, :match_name=>"my-tag-renamed", :track_opens=>true}]
```
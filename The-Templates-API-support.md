The full API documentation can be found [on the Postmark site](http://developer.postmarkapp.com/developer-api-templates.html).

For full documentation about our templating language, [you can read the project wiki page](https://github.com/wildbit/mustachio/wiki).

The Templates API uses the server-level API client.

``` ruby
your_server_token = 'xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx'
client = Postmark::ApiClient.new(your_token_token)
```

### Sending an email with template

The `#deliver_with_template` method accepts almost all the same options as the regular `#deliver` method with a few differences. First, you don't include `:text_body`, `:html_body`, or `:subject` as that data will be generated from your template. You will need to include `:template_id` or `:template_alias` for the template you want to use and `:template_model` which is a hash containing the variables your template requires. The minimum request info required would look like:

``` ruby
client.deliver_with_template(from: 'sheldon@bigbangtheory.com',
                             to: 'Penny <penny@bigbangtheory.com>',
                             template_id: 123,
                             template_model: {
                               name: 'Penny',
                               message: 'Bazinga!'
                             })
```

You can still include the other fields that `#deliver` accepts such as `:attachments`, `:tag`, `:track_opens`, and others. You can view the full list of options here: http://developer.postmarkapp.com/developer-api-templates.html#email-with-template

### Sending many emails with templates

When you have many templated emails to send at once (e.g., you need to alert multiple users on an event), the `#deliver_in_batches_with_templates` method can come in handy. Provide it with an array of message attributes accepted by `#deliver_with_template` and it will send them all in batches of size `Postmark::ApiClient#max_batch_size`.

``` ruby
messages = [
  {
    template_id: 42,
    to: 'alice@example.org',
    # other attributes
  },
  {
    template_id: 43,
    to: 'bob@example.org',
    # other attributes
  },
  # ...
]
client.deliver_in_batches_with_templates(messages)

# => [{:to=>"alice@example.org", :submitted_at=>"2018-03-14T09:56:50.4288265-04:00", :message_id=>"59fdb4f9-xxxx-xxxx-xxxx-b2ec518f3892", :error_code=>0, :message=>"OK"}, {:error_code=>1101, :message=>"The 'TemplateId' associated with this request is not valid or was not found."}]
```

### Getting templates

You can list your templates by using the `#get_templates` methods, with `:count` and `:offset` to paginate through.

``` ruby
total_count, templates = client.get_templates(count: 2, offset: 0)

templates.first
# => {:active=>true, :template_id=>1, :name=>"Welcome email", :alias=>nil}
```

We also provide an enumerator interface at `#templates`.

``` ruby
client.templates.lazy.select { |t| t[:name].start_with?("Onboarding") }
``` 

### Getting a single template

You can get the full template information by using the `#get_template` method. You can identify the template by either its `:template_id` or `:alias`.

``` ruby
client.get_template(1)

# => {:name=>"Welcome", :template_id=>1, :subject=>"Hello from {{product}}!", :html_body=>nil, :text_body=>"This is {{product}} email.", :associated_server_id=>1, :active=>true, :alias=>nil}
``` 

### Creating a template

To create a template, you can use `#create_template`.

``` ruby
client.create_template(name:'Welcome', 
                       alias: 'welcome-v2',
                       subject: 'Welcome email', 
                       html_body: '<html><body>Welcome, {{name}}!</body></html>', 
                       text_body: 'Welcome, {{name}}!')
# => {:template_id=>2, :alias=>"welcome-v2", :name=>"Welcome", :active=>true}
```

### Updating a template

To update a template, you can use `#update_template`. You can identify the updated template by either its `:template_id` or `:alias`.

``` ruby
client.update_template('welcome-v2', name: 'Welcome to our product')

# => {:template_id=>2, :alias=>"welcome-v2", :name=>"Welcome to our product", :active=>true}
```

### Deleting a template

To delete a template, you can use `#delete_template`. You can identify the deleted template by either its `:template_id` or `:alias`.

``` ruby
client.delete_template(2)

# => {:error_code=>0, :message=>"Template 2 removed."}
```

### Validating a template

We also have an API endpoint to validate an example template provided and also provide an example structure for the template model to provide when sending with this template. Full information about this endpoint can be found [at the Postmark API docs](http://developer.postmarkapp.com/developer-api-templates.html#validate-template).

``` ruby
client.validate_template(html_body: '<html><body>Welcome to {{product}}, {{name}}!</body></html>')

# => {:all_content_is_valid=>true, :html_body=>{:content_is_valid=>true, :validation_errors=>[], :rendered_content=>"<html><head></head><body>Welcome to product_Value, name_Value!</body></html>"}, :text_body=>nil, :subject=>nil, :suggested_template_model=>{"product"=>"product_Value", "name"=>"name_Value"}}

client.validate_template(subject: '{{#each}}')

# => {:all_content_is_valid=>false, :html_body=>nil, :text_body=>nil, :subject=>{:content_is_valid=>false, :validation_errors=>[{:message=>"The 'each' block being opened requires a model path to be specified in the form '{#each <name>}'.", :line=>1, :character_position=>1}], :rendered_content=>nil}, :suggested_template_model=>nil}
```
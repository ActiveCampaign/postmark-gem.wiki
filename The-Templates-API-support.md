The full API documentation can be found [on the Postmark site](http://developer.postmarkapp.com/developer-api-templates.html).

The Templates API uses the server-level API client.

``` ruby
your_server_token = 'xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx'
client = Postmark::ApiClient.new(your_token_token)
```

### Sending an email with template

The `#deliver_with_template` method accepts almost all the same options as the regular `#deliver` method with a few differences. First, you don't include `:text_body`, `:html_body`, or `:subject` as that data will be generated from your template. You will need to include `:template_id`, which is the id of the template you want to use and `:template_model` which is a hash containing the variables your template requires. The minimum request info required would look like:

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

### Getting templates

You can list your templates by using the `#get_templates` methods, with `:count` and `:offset` to paginate through.

``` ruby
total_count, templates = client.get_templates(count: 2, offset: 0)

templates.first
# => {:active=>true, :template_id=>1, :name=>"Welcome email"}
```

We also provide an enumerator interface at `#templates`.

``` ruby
client.templates.lazy.select { |t| t[:name].start_with?("Onboarding") }
``` 

### Getting a single template

You can get the full template information by using the `#get_template` method.

``` ruby
client.get_template(1)

# => {:name=>"Welcome", :template_id=>1, :subject=>"Hello from {{product}}!", :html_body=>nil, :text_body=>"This is {{product}} email.", :associated_server_id=>1, :active=>true}
``` 

### Creating a template

To create a template, you can use `#create_template`.

``` ruby
client.create_template(name:'Welcome', 
                       subject: 'Welcome email', 
                       html_body: '<html><body>Welcome, {{name}}!</body></html>', 
                       text_body: 'Welcome, {{name}}!')
# => {:template_id=>2, :name=>"Welcome", :active=>true}
```

### Updating a template

To update a template, you can use `#update_template`.

``` ruby
client.update_template(2, name: 'Welcome to our product')

# => {:template_id=>2, :name=>"Welcome to our product", :active=>true}
```

### Deleting a template

To delete a template, you can use `#delete_template`.

``` ruby
client.delete_template(2)

# => {:error_code=>0, :message=>"Template 2 removed."}
```

### Validating a template
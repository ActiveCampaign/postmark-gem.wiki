Getting started with [Postmark](https://postmarkapp.com/) is very easy. In order to start using the full potential of Postmark Ruby Gem, you will need to:

* [Signup for a new account](https://account.postmarkapp.com/sign_up)
* Retrieve a **Server API token**, from one of the servers you created in your account
* Retrieve an **Account API token** (optional)
* Create a [sender signature](https://account.postmarkapp.com/signatures/new)

Account API token is needed only for admins, for managing account details like domains, signatures, etc.
To read more about tokens, check out our [developer docs](https://postmarkapp.com/developer/api/overview#authentication).

### Sending your first email

Sending email with [Postmark](https://postmarkapp.com/) is super easy, check out the following code example.

``` ruby
server_token = 'xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx'
client = Postmark::ApiClient.new('server token', http_open_timeout: 15)

client.deliver(from: 'sheldon@bigbangtheory.com',
               to: 'Leonard Hofstadter <leonard@bigbangtheory.com>',
               subject: 'Re: Come on, Sheldon. It will be fun.',
               text_body: 'That\'s what you said about the Green Lantern.')

# => {:to=>"Leonard Hofstadter <leonard@bigbangtheory.com>", :submitted_at=>"2013-05-09T02:45:16.2059023-04:00", :message_id=>"b2b268e3-6a70-xxxx-b897-49c9eb8b1d2e", :error_code=>0, :message=>"OK"}
```

Some useful options are:

* `secure` (`true` or `false`): set to false to disable SSL connection.
* `http_read_timeout` (positive number): limit HTTP read time to `n` seconds.
* `http_open_timeout` (positive number): limit HTTP open time to `n` seconds.
* `proxy_host` (string): proxy address to use.
* `proxy_port` (positive number): proxy port to use.
* `proxy_user` (string): proxy user.
* `proxy_pass` (string): proxy password.

Please note that in in the code example above you need to retrieve `server_token` from your account, and you need to change `from address` to a verified signature, you created in your account.

Next, we will check out [more advanced sending techniques](https://github.com/wildbit/postmark-gem/wiki/Email-sending) and other API features. Check out our wiki pages sidebar for details.

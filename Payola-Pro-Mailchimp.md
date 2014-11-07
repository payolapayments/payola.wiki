Automatically adds customers to a Mailchimp list after purchase.

## Installation

Make sure you have your Payola Pro source line in your Gemfile.

Add this line to your application's Gemfile:

    gem 'payola-mailchimp'

And then execute:

    $ bundle

## Usage

`Payola::Mailchimp` requires two environment variables:

* `MAILCHIMP_API_KEY`: your API key
* `MAILCHIMP_LIST_ID`: The ID of the list you want to add customers to

There are four config settings you can manipulate:

* `list_id` is a callable that takes the sale and returns a Mailchimp list ID. By default this just returns the value in the env var.
* `merge_vars` is a callable that takes the sale and returns a hash of merge vars to associate with your customer. The key is the uppercase symbol of the merge var name. So, if you have `*|FNAME|*`, you would say `{ FNAME: "John" }`
* `update_existing` is a boolean. `true` means to update existing records, `false` means to ignore them. Default is `true`.
* `double_optin` is a boolean. `true` means to send an opt-in confirmation to the customer before adding them to the list. `false` means silently add them. Default is `false`.

```ruby
Payola::Mailchimp.configure do |config|
  config.list_id = lambda { |sale| ... }
  config.merge_vars = lambda { |sale| ... }
  config.update_existing = true
  config.double_optin = false
end
```

**Note:** these config options are on `Payola::Mailchimp`, not `Payola`.

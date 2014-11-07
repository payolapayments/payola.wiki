This integrates [Mixpanel](https://mixpanel.com) into your application. Upon a successful charge, Payola will create a Person in Mixpanel, track the charge and attach it to that person, and also track an event.

## Installation

Make sure you have your Payola Pro source line in your Gemfile.

Add this line to your application's Gemfile:

    gem 'payola-mixpanel'

And then execute:

    $ bundle

## Usage

Add a `MIXPANEL_ACCOUNT_ID` environment variable that has your account ID. You can configure three optional callables. All three take the sale as their only argument:

* `unique_id`: the unique Mixpanel ID for this person. By default, this is the sale's `owner_id` or the sale's `guid` if there is no owner assigned.
* `person_attributes`: Return a hash of things to associate with the person. By default, this will return a hash containing the special `$email` and `$created` variables that Mixpanel requires, set to the sale's `email` and `created_at`, respectively. If you set this, make sure to include those two variables.
* `charge_attributes`: Anything you want to associate with the charge in Mixpanel should go here. By default, it sets a `Product` variable to the product's permalink.

```ruby
Payola::Mixpanel.configure do |config|
  config.unique_id = lambda { |sale| ... }
  config.person_attributes = lambda { |sale| ... }
  config.charge_attributes = lambda { |sale| ... }
end
```

**Note:** these settings are on `Payola::Mixpanel`, not on `Payola`.

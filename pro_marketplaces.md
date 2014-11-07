# Payola Marketplace

This implements Stripe Connect-based marketplaces on top of Payola.


## Getting Started

To get started, make sure you have your Payola Pro gem source in your Gemfile. Then, add `payola-marketplace` to your Gemfile:

```ruby
gem 'payola-marketplace'
```

Run bundle install, the installer, and migrations:

```bash
$ bundle install
$ rails generate payola:marketplace:install
$ rake db:migrate
```

## Connecting Vendors

Payola Marketplace implements a new model named `Payola::MarketplaceVendor`. This vendor object holds all of the Stripe information for a particular connected account. To create a new vendor, drop the `connect` partial into an authenticated view:

```rhtml
<%= render 'payola/marketplace/connect' %>
```

This partial has two options:

* `text`, defaults to "Connect with Stripe"
* `button_class`, defaults to `stripe-connect`.

You can set the button class to anything you like, but there are four provided defaults:

* `stripe-connect`: the default blue button for light backgrounds
* `stripe-connect dark`: the default blue button for dark backgrounds
* `stripe-connect light-blue`: a light blue button for light backgrounds
* `stripe-connect light-blue dark`: a light blue button for dark backgrounds

### Post-connect redirect

After a successful Stripe connect, Payola Marketplace will put the new vendor's ID into the session as `:payola_marketplace_vendor_id` and then redirect to a URL of your choosing. By default, this is `/`, but you can configure it in your `payola` initializer like this:

```ruby
Payola::Marketplace.configure do |config|
  config.redirect_path = '/your/redirect/path'
end
```

The controller at this path needs to associate the new Vendor with whatever authorization system your application uses. For devise, this may look something like:

```ruby
class AssociateVendorController < ApplicationController
  def index
    vendor = Payola::MarketplaceVendor.find(
      session[:payola_marketplace_vendor_id]
    )
    
    current_user.vendor = vendor
    current_user.save!

    vendor.vendorable = current_user
    vendor.save!

    redirect_to '/some/other/path'
  end
end
```

## Making Charges

To make charges as a vendor, your products need to use the `Payola::MarketplaceSellable` concern instead of the `Payola::Sellable` concern and add a `vendor_id` to your model:

```bash
$ rails g migration AddVendorToYourSellable vendor_id:integer
$ rake db:migrate
```

```ruby
class YourSellable
  include Payola::MarketplaceSellable
end
```

When you create products, set the `vendor` to the appropriate `Payola::MarketplaceVendor`. When a sellable has a populated `vendor` attribute, all of the normal Payola mechanisms will use the vendor's publishable key and secret key to make charges instead of your own.

### Application Fees

To collect an application fee, set the `application_fee` configuration to a callable that returns a positive integer:

```ruby
Payola::Marketplace.configure do |config|
  config.application_fee = lambda do |sale|
    (sale.amount * 0.05).to_i
  end
end
```

If you encounter unexpected or seemingly buggy behaviour when working with Payola, please check the following:

- Stripe dashboard setup to send events to your app's Stripe webhooks URL ending `/payola/events`
- The webhooks URL is visible on the public internet
- Made changes to `config/initializers/payola.rb` or the environment variables? Always do the following to ensure the latest changes are picked up:
  * Stop Spring application preloader with `bin/spring stop`
  * Restart server

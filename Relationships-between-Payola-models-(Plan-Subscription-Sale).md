# Relationships between Payola models

[has_many](https://github.com/payolapayments/payola/search?utf8=%E2%9C%93&q=has_many&type=)

[belongs_to](https://github.com/payolapayments/payola/search?utf8=%E2%9C%93&q=belongs_to&type=)

## Plan.rb (Payola::Plan)
`has_many :subscriptions`

## Subscription.rb (Payola::Subscription)
`has_many :sales`

`belongs_to :plan`

`belongs_to :owner`

## Sale.rb (Payola::Sale)
`belongs_to :product`

`belongs_to :owner`
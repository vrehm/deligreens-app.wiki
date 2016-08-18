
Seems to work

# Order Model :


` a = 0rder.create(user: User.first, amount: 0)
`

=> 
id: 2,
user_id: 1,
amount: 0,
current_order: true,
pending_order: false,
validate_order: false,
created_at: Thu, 18 Aug 2016 10:42:37 UTC +00:00,
updated_at: Thu, 18 Aug 2016 10:42:37 UTC +00:00>

a.user.last_name 
=> Geitner

# Order_item

`
b = OrderItem.new(product: Product.first, order: Order.last)
`
=> #<OrderItem:0x007fb331b3b3e8
id: nil,
product_id: 3,
order_id: 2,
quantity: nil,
created_at: nil,
updated_at: nil>


`b.product.user.last_name
`-> "Geitner"

`b.order.user.last_name
`Geitner
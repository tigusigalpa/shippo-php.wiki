The Order resource allows you to manage orders for fulfillment.

## Create an Order

To create a new order, you can use the `create()` method:

```php
$order = $shippo->orders()->create([
    'to_address' => [
        'name' => 'John Doe',
        'street1' => '215 Clayton St.',
        'city' => 'San Francisco',
        'state' => 'CA',
        'zip' => '94117',
        'country' => 'US',
    ],
    'line_items' => [
        [
            'title' => 'T-Shirt',
            'quantity' => 1,
            'total_price' => '20.00',
            'currency' => 'USD',
        ],
    ],
]);
```

## Retrieve an Order

To retrieve an existing order, use the `retrieve()` method with the order's `objectId`:

```php
$order = $shippo->orders()->retrieve('your_order_object_id');
```

## List Orders

To list all orders, use the `list()` method. You can also provide pagination parameters:

```php
$orders = $shippo->orders()->list(['results' => 10, 'page' => 2]);
```

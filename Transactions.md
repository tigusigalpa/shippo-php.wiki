The Transaction resource allows you to create (purchase) shipping labels and retrieve transaction details.

## Create a Transaction (Purchase a Label)

To purchase a shipping label, you need to create a transaction with the `rate` object ID. The `create()` method will return a `Transaction` object with the label URL and tracking number.

```php
$transaction = $shippo->transactions()->create([
    'rate' => 'your_rate_object_id',
    'label_file_type' => 'PDF',
    'async' => false,
]);
```

## Retrieve a Transaction

To retrieve an existing transaction, use the `retrieve()` method with the transaction's `objectId`:

```php
$transaction = $shippo->transactions()->retrieve('your_transaction_object_id');
```

## List Transactions

To list all transactions, use the `list()` method. You can also provide pagination parameters:

```php
$transactions = $shippo->transactions()->list(['results' => 10, 'page' => 2]);
```

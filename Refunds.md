# Refunds

The Refunds resource allows you to request refunds for unused shipping labels.

## Create a Refund

To request a refund for an unused shipping label, you can use the `create()` method with the transaction's `objectId`:

```php
$refund = $shippo->refunds()->create('your_transaction_object_id');
```

## Retrieve a Refund

To retrieve an existing refund, use the `retrieve()` method with the refund's `objectId`:

```php
$refund = $shippo->refunds()->retrieve('your_refund_object_id');
```

## List Refunds

To list all refunds, use the `list()` method. You can also provide pagination parameters:

```php
$refunds = $shippo->refunds()->list(['results' => 10, 'page' => 2]);
```

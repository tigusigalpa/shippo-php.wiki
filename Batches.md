The Batch resource allows you to create and manage batch shipments for bulk label creation.

## Create a Batch

To create a new batch, you can use the `create()` method:

```php
$batch = $shippo->batches()->create([
    'default_carrier_account'    => 'your_carrier_account_id',
    'default_servicelevel_token' => 'usps_priority',
    'label_filetype'             => 'PDF_4x6',
]);
```

## Add Shipments to a Batch

To add shipments to an existing batch, use the `addShipments()` method with the batch's `objectId` and an array of shipment `objectId`s:

```php
$shippo->batches()->addShipments('your_batch_object_id', [
    'shipment_object_id_1',
    'shipment_object_id_2',
]);
```

## Purchase a Batch

To purchase all labels in a batch, use the `purchase()` method with the batch's `objectId`:

```php
$result = $shippo->batches()->purchase('your_batch_object_id');
```

## Retrieve a Batch

To retrieve an existing batch, use the `retrieve()` method with the batch's `objectId`:

```php
$batch = $shippo->batches()->retrieve('your_batch_object_id');
```

## List Batches

To list all batches, use the `list()` method. You can also provide pagination parameters:

```php
$batches = $shippo->batches()->list(['results' => 10, 'page' => 2]);
```

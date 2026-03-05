The Shipment resource allows you to create and list shipments, and retrieve shipping rates.

## Create a Shipment

To create a new shipment, you need to provide the `address_from`, `address_to`, and `parcels` data. The `create()` method will return a `Shipment` object with a list of available rates.

```php
$shipment = $shippo->shipments()->create([
    'address_from' => [
        'name' => 'Sender Name',
        'street1' => '123 Main St',
        'city' => 'San Francisco',
        'state' => 'CA',
        'zip' => '94103',
        'country' => 'US',
    ],
    'address_to' => [
        'name' => 'Recipient Name',
        'street1' => '456 Oak Ave',
        'city' => 'Los Angeles',
        'state' => 'CA',
        'zip' => '90001',
        'country' => 'US',
    ],
    'parcels' => [
        [
            'length' => '5',
            'width' => '5',
            'height' => '5',
            'distance_unit' => 'in',
            'weight' => '2',
            'mass_unit' => 'lb',
        ],
    ],
]);
```

## Retrieve a Shipment

To retrieve an existing shipment, use the `retrieve()` method with the shipment's `objectId`:

```php
$shipment = $shippo->shipments()->retrieve('your_shipment_object_id');
```

## List Shipments

To list all shipments, use the `list()` method. You can also provide pagination parameters:

```php
$shipments = $shippo->shipments()->list(['results' => 10, 'page' => 2]);
```

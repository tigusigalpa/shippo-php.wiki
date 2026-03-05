The Manifest resource allows you to create and retrieve end-of-day shipping manifests.

## Create a Manifest

To create a new manifest, you can use the `create()` method:

```php
$manifest = $shippo->manifests()->create([
    'carrier_account' => 'your_carrier_account_id',
    'shipment_date'   => '2024-07-22T10:00:00Z',
]);
```

## Retrieve a Manifest

To retrieve an existing manifest, use the `retrieve()` method with the manifest's `objectId`:

```php
$manifest = $shippo->manifests()->retrieve('your_manifest_object_id');
```

## List Manifests

To list all manifests, use the `list()` method. You can also provide pagination parameters:

```php
$manifests = $shippo->manifests()->list(['results' => 10, 'page' => 2]);
```
]);
```
```

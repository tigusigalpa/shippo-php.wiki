The Parcel resource allows you to create, retrieve, and list parcel templates.

## Create a Parcel Template

To create a new parcel template, you can use the `create()` method:

```php
$parcel = $shippo->parcels()->create([
    'length'        => '10',
    'width'         => '8',
    'height'        => '4',
    'distance_unit' => 'in',
    'weight'        => '5',
    'mass_unit'     => 'lb',
]);
```

## Retrieve a Parcel Template

To retrieve an existing parcel template, use the `retrieve()` method with the parcel's `objectId`:

```php
$parcel = $shippo->parcels()->retrieve('your_parcel_object_id');
```

## List Parcel Templates

To list all parcel templates, use the `list()` method. You can also provide pagination parameters:

```php
$parcels = $shippo->parcels()->list(['results' => 10, 'page' => 2]);
```
```
```
```

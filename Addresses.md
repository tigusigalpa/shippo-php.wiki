The Address resource allows you to manage postal addresses. You can create, retrieve, list, update, delete, and validate addresses.

## Create an Address

To create a new address, you can use the `create()` method:

```php
$address = $shippo->addresses()->create([
    'name' => 'John Doe',
    'street1' => '215 Clayton St.',
    'city' => 'San Francisco',
    'state' => 'CA',
    'zip' => '94117',
    'country' => 'US',
    'phone' => '+1 555 341 9393',
    'email' => 'john@example.com',
]);
```

## Retrieve an Address

To retrieve an existing address, use the `retrieve()` method with the address's `objectId`:

```php
$address = $shippo->addresses()->retrieve('your_address_object_id');
```

## List Addresses

To list all addresses, use the `list()` method. You can also provide pagination parameters:

```php
$addresses = $shippo->addresses()->list(['results' => 10, 'page' => 2]);
```

## Update an Address

To update an existing address, use the `update()` method with the address's `objectId` and the new data:

```php
$updatedAddress = $shippo->addresses()->update('your_address_object_id', [
    'name' => 'Jane Doe',
]);
```

## Delete an Address

To delete an address, use the `delete()` method with the address's `objectId`:

```php
$shippo->addresses()->delete('your_address_object_id');
```

## Validate an Address

To validate an address, use the `validate()` method:

```php
$validatedAddress = $shippo->addresses()->validate([
    'street1' => '215 Clayton St.',
    'city' => 'San Francisco',
    'state' => 'CA',
    'zip' => '94117',
    'country' => 'US',
]);
```

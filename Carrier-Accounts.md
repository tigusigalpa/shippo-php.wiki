The Carrier Account resource allows you to manage your carrier accounts connected to Shippo.

## Create a Carrier Account

To add a new carrier account, you can use the `create()` method:

```php
$carrierAccount = $shippo->carrierAccounts()->create([
    'carrier'    => 'ups',
    'account_id' => 'your_ups_account_number',
    'parameters' => [
        'first_name' => 'John',
        'last_name'  => 'Doe',
        // ... other required parameters
    ],
    'active'     => true,
]);
```

## Retrieve a Carrier Account

To retrieve an existing carrier account, use the `retrieve()` method with the carrier account's `objectId`:

```php
$carrierAccount = $shippo->carrierAccounts()->retrieve('your_carrier_account_object_id');
```

## List Carrier Accounts

To list all carrier accounts, use the `list()` method. You can also provide pagination parameters:

```php
$carrierAccounts = $shippo->carrierAccounts()->list(['results' => 10, 'page' => 2]);
```

## Update a Carrier Account

To update an existing carrier account, use the `update()` method with the carrier account's `objectId` and the new data:

```php
$updatedCarrierAccount = $shippo->carrierAccounts()->update('your_carrier_account_object_id', [
    'active' => false,
]);
```

The Customs resource allows you to create customs items and declarations for international shipments.

## Create a Customs Item

To create a new customs item, you can use the `createItem()` method:

```php
$customsItem = $shippo->customs()->createItem([
    'description'    => 'T-Shirt',
    'quantity'       => 2,
    'net_weight'     => '0.5',
    'mass_unit'      => 'lb',
    'value_amount'   => '20.00',
    'value_currency' => 'USD',
    'origin_country' => 'US',
]);
```

## Create a Customs Declaration

To create a new customs declaration, you can use the `createDeclaration()` method:

```php
$customsDeclaration = $shippo->customs()->createDeclaration([
    'contents_type'        => 'MERCHANDISE',
    'contents_explanation' => 'T-Shirts',
    'non_delivery_option'  => 'RETURN',
    'certify'              => true,
    'certify_signer'       => 'John Doe',
    'items'                => [$customsItem['object_id']],
]);
```

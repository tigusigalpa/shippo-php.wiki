The Rate resource allows you to retrieve and list shipping rates for a shipment.

## Retrieve a Rate

To retrieve a specific rate, use the `retrieve()` method with the rate's `objectId`:

```php
$rate = $shippo->rates()->retrieve('your_rate_object_id');
```

## List Rates for a Shipment

To list all rates for a specific shipment, use the `list()` method with the shipment's `objectId`:

```php
$rates = $shippo->rates()->list('your_shipment_object_id');
```

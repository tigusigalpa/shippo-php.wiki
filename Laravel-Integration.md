The Shippo PHP SDK provides seamless integration with the Laravel framework, including a service provider, facade, and configuration file.

## Service Provider

The package includes a service provider that is automatically registered using Laravel's package auto-discovery feature. The service provider handles the registration of the `Shippo` client in the service container.

## Facade

A `Shippo` facade is also provided for convenient, static-like access to the SDK's functionality. You can use the facade to access all of the API resources.

### Example

```php
use Tigusigalpa\Shippo\Laravel\Facades\Shippo;

// Create a shipment using the facade
$shipment = Shippo::shipments()->create([...]);
```

## Configuration

To customize the SDK's configuration, you can publish the configuration file using the following command:

```bash
php artisan vendor:publish --tag=shippo-config
```

This will create a `config/shippo.php` file in your application. You can then set the configuration values in your `.env` file.

For more information on the available configuration options, please see the [[Configuration]] page.

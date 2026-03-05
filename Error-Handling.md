The Shippo PHP SDK provides a comprehensive exception hierarchy to make it easy to handle errors in a granular way. All exceptions extend the base `ShippoException` class.

## Exception Hierarchy

*   `ShippoException`: The base exception class for all SDK errors.
*   `AuthenticationException`: Thrown when there is an issue with your API token (HTTP 401).
*   `ValidationException`: Thrown when the data you provided is invalid (HTTP 400, 422).
*   `RateLimitException`: Thrown when you have exceeded your API rate limit (HTTP 429). The SDK has built-in automatic retry logic with exponential backoff for this exception.
*   `NotFoundException`: Thrown when the requested resource is not found (HTTP 404).
*   `ServerException`: Thrown when there is an error on Shippo's servers (HTTP 5xx).

## Handling Exceptions

Here is an example of how to use a `try-catch` block to handle the different types of exceptions:

```php
use Tigusigalpa\Shippo\Exceptions\AuthenticationException;
use Tigusigalpa\Shippo\Exceptions\RateLimitException;
use Tigusigalpa\Shippo\Exceptions\ValidationException;
use Tigusigalpa\Shippo\Exceptions\NotFoundException;
use Tigusigalpa\Shippo\Exceptions\ServerException;
use Tigusigalpa\Shippo\Exceptions\ShippoException;

try {
    $address = $shippo->addresses()->create([...]);
} catch (AuthenticationException $e) {
    // Invalid API token
    echo "Authentication failed: {$e->getMessage()}";
} catch (ValidationException $e) {
    // Invalid data provided
    echo "Validation error: {$e->getMessage()}";
    print_r($e->getResponse());
} catch (RateLimitException $e) {
    // Rate limit exceeded (automatically retried)
    echo "Rate limited. Retry after: {$e->getRetryAfter()} seconds";
} catch (NotFoundException $e) {
    // Resource not found
    echo "Not found: {$e->getMessage()}";
} catch (ServerException $e) {
    // Shippo server error
    echo "Server error: {$e->getMessage()}";
} catch (ShippoException $e) {
    // Any other Shippo error
    echo "Error: {$e->getMessage()}";
}
```
```\n```

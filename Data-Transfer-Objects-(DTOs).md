The Shippo PHP SDK uses strongly-typed Data Transfer Objects (DTOs) for all API responses. This ensures that you can rely on the structure of the data returned by the API and helps to prevent common errors.

This section provides a reference for all the DTOs used in the SDK.

## Address

The `Address` DTO represents a postal address.

| Property         | Type     | Description                                         |
| ---------------- | -------- | --------------------------------------------------- |
| `objectId`       | `string` | The unique identifier of the address.               |
| `name`           | `string` | The name of the recipient.                          |
| `street1`        | `string` | The first line of the address.                      |
| `street2`        | `string` | The second line of the address.                     |
| `city`           | `string` | The city.                                           |
| `state`          | `string` | The state or province.                              |
| `zip`            | `string` | The postal code.                                    |
| `country`        | `string` | The two-letter country code.                        |
| `phone`          | `string` | The phone number.                                   |
| `email`          | `string` | The email address.                                  |
| `isComplete`     | `bool`   | Whether the address is complete.                    |
| `validationStatus`| `ValidationStatus` | The validation status of the address.      |

## Shipment

The `Shipment` DTO represents a shipment.

| Property       | Type    | Description                                         |
| -------------- | ------- | --------------------------------------------------- |
| `objectId`     | `string`| The unique identifier of the shipment.              |
| `addressFrom`  | `array` | The sender's address.                               |
| `addressTo`    | `array` | The recipient's address.                            |
| `parcels`      | `array` | An array of parcel data.                            |
| `rates`        | `array` | An array of available shipping rates.               |

## Rate

The `Rate` DTO represents a shipping rate.

| Property         | Type     | Description                                         |
| ---------------- | -------- | --------------------------------------------------- |
| `objectId`       | `string` | The unique identifier of the rate.                  |
| `amount`         | `string` | The cost of the rate.                               |
| `currency`       | `string` | The currency of the rate.                           |
| `provider`       | `string` | The shipping provider (e.g., `USPS`, `FedEx`).      |
| `servicelevel_name`| `string` | The name of the service level (e.g., `Priority Mail`). |

## Transaction

The `Transaction` DTO represents a purchased shipping label.

| Property         | Type     | Description                                         |
| ---------------- | -------- | --------------------------------------------------- |
| `objectId`       | `string` | The unique identifier of the transaction.           |
| `rate`           | `string` | The object ID of the rate used for the transaction. |
| `labelUrl`       | `string` | The URL of the shipping label.                      |
| `trackingNumber` | `string` | The tracking number for the shipment.               |

## Tracking

The `Tracking` DTO represents the tracking status of a shipment.

| Property          | Type     | Description                                         |
| ----------------- | -------- | --------------------------------------------------- |
| `carrier`         | `string` | The shipping carrier.                               |
| `trackingNumber`  | `string` | The tracking number.                                |
| `trackingStatus`  | `string` | The current tracking status.                        |
| `trackingHistory` | `array`  | An array of tracking history events.                |
| `eta`             | `string` | The estimated time of arrival.                      |

## Parcel

The `Parcel` DTO represents a parcel template.

| Property      | Type     | Description                                         |
| ------------- | -------- | --------------------------------------------------- |
| `objectId`    | `string` | The unique identifier of the parcel template.       |
| `length`      | `string` | The length of the parcel.                           |
| `width`       | `string` | The width of the parcel.                            |
| `height`      | `string` | The height of the parcel.                           |
| `distance_unit`| `string` | The unit of measurement for the dimensions.         |
| `weight`      | `string` | The weight of the parcel.                           |
| `mass_unit`   | `string` | The unit of measurement for the weight.             |

## PaginatedCollection

The `PaginatedCollection` DTO represents a paginated list of resources.

| Property   | Type    | Description                                         |
| ---------- | ------- | --------------------------------------------------- |
| `count`    | `int`   | The total number of items in the collection.        |
| `next`     | `?string` | The URL for the next page of results.               |
| `previous` | `?string` | The URL for the previous page of results.           |
| `results`  | `array` | An array of the items on the current page.          |

The `tigusigalpa/shippo-php` package is designed with a modern, modular, and PSR-compliant architecture to provide a flexible and developer-friendly experience.

## PSR Compliance

The SDK adheres to the following PSR standards, ensuring interoperability with a wide range of PHP projects and libraries:

*   **PSR-4:** Autoloading
*   **PSR-7:** HTTP Message Interface
*   **PSR-12:** Extended Coding Style
*   **PSR-17:** HTTP Factories
*   **PSR-18:** HTTP Client Interface

## Core Components

The SDK is composed of several core components that work together to provide a seamless integration with the Shippo API.

### 1. Configuration (`src/Config.php`)

The `Config` class is a readonly, immutable object that holds the configuration for the SDK. It supports both test and live modes and allows for configurable retry logic and timeouts.

### 2. HTTP Client (`src/Client.php`)

The `Client` class is a PSR-18 compliant HTTP client abstraction that handles all communication with the Shippo API. It includes automatic retry logic with exponential backoff, comprehensive error handling, and rate limit management.

### 3. Main SDK Class (`src/Shippo.php`)

The `Shippo` class is the main entry point for the SDK. It provides a fluent interface for accessing all of the API resources and includes a factory method for easy instantiation.

### 4. Exception Hierarchy (`src/Exceptions/`)

The SDK has a comprehensive exception hierarchy that makes it easy to handle errors in a granular way. All exceptions extend the base `ShippoException` class.

### 5. Data Transfer Objects (DTOs) (`src/DTOs/`)

The SDK uses strongly-typed Data Transfer Objects (DTOs) for all API responses. This ensures that you can rely on the structure of the data returned by the API and helps to prevent common errors.

### 6. Enums (`src/Enums/`)

The SDK uses enums for predefined values such as `ObjectState`, `ValidationStatus`, and `LabelFileType`.

### 7. Resource Classes (`src/Resources/`)

Each of the 12 Shippo API resources is represented by a dedicated resource class. These classes handle the specific logic for each resource and are accessible as methods on the main `Shippo` client instance.

## Laravel Integration (`src/Laravel/`)

The SDK provides seamless integration with the Laravel framework, including a service provider, facade, and configuration file.

*   **Service Provider:** The service provider is automatically registered and handles the registration of the `Shippo` client in the service container.
*   **Facade:** A `Shippo` facade is provided for convenient, static-like access to the SDK's functionality.
*   **Configuration:** The configuration file can be published to the `config` directory for easy customization.

## Design Decisions

The SDK was designed with the following principles in mind:

*   **Modularity:** Each component is designed to be as independent as possible, making the SDK easy to maintain and extend.
*   **Developer Experience:** The SDK is designed to be easy to use and provides a fluent and consistent interface.
*   **Reliability:** The SDK has a comprehensive test suite and uses static analysis to ensure code quality and reliability.
*   **Flexibility:** The SDK is HTTP client agnostic and can be used in any PHP project, with or without a framework.
"))

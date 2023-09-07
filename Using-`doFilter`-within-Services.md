The `doFilter` function offers a seamless way to preprocess and manage the execution of methods within your Service classes, especially when called from a Resource. The magic of `doFilter` ensures that specific attributes associated with a method are handled appropriately, and in cases like the `Transactional` attribute, guarantees that the method's logic is wrapped safely within a database transaction.

### Basic Usage:

1.  **Define Your Service Class**:

First, create your Service with methods that might need preprocessing, validation, or transaction management.

```php
namespace your\namespace;

class YourService {
    #[\infrastructure\core\attributes\Autowired]
    private AnotherService $anotherService;

    #[YourAttribute]
    #[\infrastructure\core\attributes\Transactional]
    public function yourServiceMethod($param1, $param2) {
        // Your method logic
    }
}
```

In this example, `YourAttribute` represents some preprocessing logic that runs before the main method. The `Transactional` attribute ensures transactional safety for the method's execution. The `Autowired` attribute showcases dependency injection, injecting `AnotherService` into `YourService`.

2.  **Call Service Method from Your Resource using `doFilter`**:

Your Resource should initiate the Service, and instead of directly invoking the service method, it should utilize `doFilter`.
```php
namespace your\namespace;

class YourResource {
    #[\infrastructure\core\attributes\Autowired]
    private YourService $yourService;

    public function yourResourceMethod($param1, $param2) {
        return doFilter($this->yourService, 'yourServiceMethod', [$param1, $param2]);
    }
}
```

### Benefits:

-   **Attribute-Driven Logic**: With `doFilter`, any logic defined in your attributes, whether for validation, preprocessing, or other purposes, is executed seamlessly before the main service method logic.
    
-   **Transactional Safety in Services**: Ensure database transactional safety directly in your services by simply marking methods with the `Transactional` attribute.
    
### Tips:

-   Always ensure custom attributes contain the necessary `execute` method to run the attribute's core logic.
    
-   The `Transactional` attribute requires that your database supports transactions and potentially savepoints, depending on your DBMS.
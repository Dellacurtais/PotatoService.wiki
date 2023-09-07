## Resources in PotatoService

Resources in PotatoService act as the main entry point for handling incoming requests. They define how different endpoints in your application should behave, bridging the gap between incoming HTTP requests and your application's business logic.

### Registering a New Resource:

When you add a new Resource to your application, ensure that you register it within the runner. This step ensures that your application is aware of the resource and can route incoming requests to it.

To register a resource, update the `application/runner/Main.php`:

```php
Routes::registerResources([
    DemoQueryResource::class,
    // Add other resources as needed
]);
```

### Mapping Routes with Attributes:

PotatoService offers a declarative way to define routes using the `#[Route]` attribute. Instead of configuring routes in separate files or methods, you can annotate methods directly in your resource classes.

Example:

```php
#[Route(route: 'Home', code: StatusCode::OK, type: HttpRequest::GET, headers: [ContentType::CONTENT_JS])]
public function exampleRouting(DemoResquest $demoResquest) {
    $this->testeService->execute();
}
``` 

The above example maps the `/Home` endpoint to the `exampleRouting` method, specifying that it responds to `GET` requests and returns a JavaScript content type.

### Mapping and Validating Request Data:

Incoming request data, such as parameters from `POST` or `GET` methods, can be structured and validated using dedicated classes. By extending the `MapRequest` class, you can leverage attribute-based validation to ensure data integrity and correctness.

Example:

```php
class DemoResquest extends MapRequest {
    #[MinLength(5)]
    public ?string $nome;
    
    #[NotBlank]
    public ?string $sobrenome;
}
```

In this example, `DemoResquest` ensures that the `nome` field has a minimum length of 5 and that the `sobrenome` field is not blank. This structured approach simplifies validation and offers a clear contract on what data is expected by your endpoints.

### Conclusion:

Resources in PotatoService are a fundamental building block for creating web applications or APIs. By utilizing attribute-based route definitions and structured request data, developers can create clear, maintainable, and robust endpoints that seamlessly integrate with the rest of the application.
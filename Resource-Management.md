To map requests by resource and initialize them, use the runner. When adding a new Resource file, update application/runner/Main.php to include the resource class:

```php
Routes::registerResources([
	DemoQueryResource::class
]);
```

For route mapping in your resource file, use the #[Route] attribute. Example:

```php
#[Route(route: 'Home', code: StatusCode::OK, type: HttpRequest::GET, headers: [ ContentType::CONTENT_JS ])]
public function exampleRouting(DemoResquest $demoResquest){
	$this->testeService->execute();
}
```

To map request input data (e.g., Post, Get), create a class extending MapRequest. This allows for attribute-based input validation:

```php
class DemoResquest extends MapRequest { 
	#[MinLength(5)]
	public ?string $nome;
	
	#[NotBlank]
	public ?string $sobrenome;
}
```
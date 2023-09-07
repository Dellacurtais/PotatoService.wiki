# About PotatoService
1.  **Layered Architecture**: PotatoService is structured into distinct layers (Application, Domain, and Infrastructure), facilitating a separation of concerns, leading to more organized and maintainable code.
    
2.  **Simplified Configuration**: The ability to configure the project and its dependencies via `.env` and `composer.json` files streamlines initial setup and ongoing maintenance.
    
3.  **Resource Management**: The setup allows for easy mapping of requests to specific resources, providing a structured way to manage endpoints and associated logic.
    
4.  **Flexible Routing**: The `#[Route]` annotation offers a declarative way to define routes, making the code more readable and easier to follow.
    
5.  **Integrated Validation**: The ability to craft request classes with embedded validation attributes (like `#[MinLength]` and `#[NotBlank]`) simplifies input checking and aids in maintaining data integrity.
    
6.  **Service System**: The clear separation between business logic (in the domain) and application logic promotes neat organization and better code reuse.
    
7.  **Exception Handling**: The framework has integrated handling for business and server exceptions, assisting in providing valuable feedback in case of issues.
    
8.  **Simplified Data Modeling**: With the use of the Eloquent ORM, efficient data model creation and management are possible.
    
9.  **Rich Attribute System**: Several attributes are available for various purposes, ranging from routing to validation, caching, and dependency injection.
    
10.  **Interactive Console**: The integrated console allows for the execution of specific commands, making tasks like migrations, caching operations, and other backend-related functions more accessible.
    
11.  **Extensibility**: The framework's design appears to be built with extensibility in mind. For instance, adding new commands to the console is straightforward, and the attribute system can be expanded as needed.
    

In summary, PotatoService offer a robust combination of essential features for web development, coupled with a well-thought-out architecture that promotes coding best practices and efficiency.

## Wiki:

* [Exception Handling](https://github.com/Dellacurtais/PotatoService/wiki/Exception-Handling)
* [Resource Management](https://github.com/Dellacurtais/PotatoService/wiki/Resource-Management)
* [Services](https://github.com/Dellacurtais/PotatoService/wiki/Services)
* [Models](https://github.com/Dellacurtais/PotatoService/wiki/Models)
* [Using `doFilter` within Services](https://github.com/Dellacurtais/PotatoService/wiki/Using-%60doFilter%60-within-Services)
* [Attributes](https://github.com/Dellacurtais/PotatoService/wiki/Attributes)
* [Console Usage Guide](https://github.com/Dellacurtais/PotatoService/wiki/Console-Usage-Guide)

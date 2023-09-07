## Attributes in PotatoService

Attributes in PotatoService introduce a declarative approach to programming, allowing developers to embed metadata directly into the code. This system provides clarity and reduces boilerplate by enabling behaviors to be attached directly to classes, methods, or properties.

### Core Attributes:

PotatoService offers a set of core attributes that aid in various functionalities:

-   `#[Route]`: **Resource Exclusive**
    
    -   **Purpose**: Maps methods in Resources to specific routes.
-   `#[Transactional]`: **Resource, Services with doFilter**
    
    -   **Purpose**: Ensures that methods run within a database transaction. If any exception occurs during the method's execution, a rollback is triggered.
    -   **Compatibility**: Tested with MySQL.
-   `#[Cache]`: **Resource Exclusive**
    
    -   **Purpose**: Caches the output response of a Resource method, improving performance for frequently accessed routes.
-   `#[Autowired]`: **For Resources & Services**
    
    -   **Purpose**: Manages dependency injection, allowing for automatic instantiation and provision of dependencies.

### Validation Attributes:

Validation attributes in PotatoService provide a way to enforce specific constraints on data. These can be particularly useful when processing input data from requests or when working with database entities.

By implementing the `iValidation` interface, you can create custom validation attributes tailored to your needs. However, PotatoService comes bundled with a rich set of validation attributes that cater to most common requirements. These attributes can be applied to both `EntityModel` and `MapQuest`:

-   `#[AssertFalse]`: Ensures the value is `false`.
-   `#[AssertTrue]`: Ensures the value is `true`.
-   `#[Decimal]`: Validates that the value is a decimal number.
-   `#[Email]`: Confirms the value is a valid email format.
-   `#[Future]`: Checks if a date value is in the future.
-   `#[FutureOrPresent]`: Validates if a date is in the future or the present.
-   `#[Max]`: Asserts a maximum value.
-   `#[Min]`: Asserts a minimum value.
-   `#[MinLength]`: Sets a minimum length constraint.
-   `#[MaxLength]`: Sets a maximum length constraint.
-   `#[Negative]`: Ensures the value is negative.
-   `#[NegativeOrZero]`: Validates the value is negative or zero.
-   `#[NotBlank]`: Ensures the value is not blank.
-   `#[NotEmpty]`: Confirms the value is not empty.
-   `#[NotNull]`: Validates the value is not `null`.
-   `#[Numeric]`: Checks if the value is numeric.
-   `#[Password]`: Validates a password based on specific criteria.
-   `#[Past]`: Checks if a date value is in the past.
-   `#[PastOrPresent]`: Validates if a date is in the past or the present.
-   `#[Pattern]`: Confirms the value matches a specific pattern (regex).
-   `#[PositiveOrZero]`: Ensures the value is positive or zero.
-   `#[Url]`: Validates the value is a valid URL format.

### Conclusion:

Attributes in PotatoService are powerful tools that help in crafting clean, efficient, and self-explanatory code. By utilizing these metadata markers, developers can ensure that the system behaves as expected, while also benefiting from reduced boilerplate and enhanced readability.
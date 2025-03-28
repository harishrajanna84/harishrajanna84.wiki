## Key Features in ASP.NET Core Web API

### Creating RESTful APIs
- **What**: RESTful APIs follow REST architecture, enabling stateless, scalable, and flexible interactions.
- **Why**: To make web services performative and interoperable across various clients and servers.
- **How**: Define endpoints to perform CRUD (Create, Read, Update, Delete) operations using HTTP methods like GET, POST, PUT, DELETE with ASP.NET Core controllers.

### Minimal APIs (for lightweight services)
- **What**: A streamlined approach to building APIs with a reduced number of files and dependencies.
- **Why**: Ideal for microservices or when building small, quick services with an emphasis on minimal overhead.
- **How**: Use ASP.NET Core with .NET 6 and later to define HTTP methods directly in the `Program.cs` file without needing a controller.

### Traditional Controllers (ApiController Attribute)
- **What**: Structured API endpoints using the `ApiController` attribute in controllers.
- **Why**: To automatically handle HTTP 400 responses, enable model validation, and apply routing conventions.
- **How**: Decorate your controller class with `[ApiController]` and use `[Route]` to specify endpoint routes.

### Serialization & Deserialization
- **What**: Convert data objects into JSON format (serialization) and JSON into data objects (deserialization).
- **Why**: To facilitate data exchange between client and server in a standardized manner.
- **How**: Utilize `System.Text.Json` or `Newtonsoft.Json` libraries for handling JSON data in ASP.NET Core.

#### System.Text.Json
- **What**: The default JSON serialization library for ASP.NET Core.
- **Why**: Offers better performance than `Newtonsoft.Json`.
- **How**: Specify serialization options in `Startup.cs` or `Program.cs`.

#### Newtonsoft.Json
- **What**: A popular alternative JSON library for compatibility.
- **Why**: Provides extensive configuration, custom converters, and backward compatibility.
- **How**: Add the package `Microsoft.AspNetCore.Mvc.NewtonsoftJson` and configure services to use it.

### Filters & Middleware
- **What**: Mechanisms to run code before/after request processing.
- **Why**: Enhance cross-cutting concerns like logging, authentication, or error handling.
- **How**: Implement custom middleware or ASP.NET filters like `ActionFilterAttribute`.

#### Action Filters
- **What**: Attributes for operations to be executed before and after an action.
- **Why**: To perform tasks like logging, authorization checks, or custom response modification.
- **How**: Override `OnActionExecuting` and `OnActionExecuted` methods in a custom filter class.

#### Global Exception Handling Middleware
- **What**: Middleware for handling application-wide exceptions.
- **Why**: Ensures centralized and consistent error responses.
- **How**: Use `app.UseExceptionHandler()` in the `Startup.cs` configure method.

### Response Caching & Rate Limiting
- **What**: Techniques to improve API performance and prevent abuse.
- **Why**: To enhance the efficiency of APIs and safeguard against excessive requests.
- **How**: Utilize `Polly` and built-in `ResponseCaching` middleware or add configurations in `Startup.cs`.

### API Versioning
- **What**: Strategies to manage different versions of your APIs.
- **Why**: To provide clients with access to new features without breaking existing ones.
- **How**: Use `Microsoft.AspNetCore.Mvc.Versioning` package to configure versioning through URL, query string, or headers.
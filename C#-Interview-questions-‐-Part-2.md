Welcome to the harishrajanna84 wiki!


-   **What is boxing and unboxing in C#?**
    -      Boxing: Converting a value type (e.g., `int`, `bool`) to a reference type (e.g., `object`).
        -      Creates an object on the heap that contains the value.
        -      Used when a value type needs to be treated as an object.
        -   Scenario: Storing different value types in a single `ArrayList` (though generics are preferred now).
        ```csharp
        int i = 123;
        object o = i; // Boxing
        ```
    -      Unboxing: Converting a reference type (previously boxed) back to a value type.
        -      Retrieves the value from the heap and assigns it to a value type variable.
        -      Requires an explicit cast.
        -   Scenario: Retrieving an integer value from a boxed object.
        ```csharp
        object o = 123;
        int i = (int)o; // Unboxing
        ```
    -   Performance impact: Boxing and unboxing involve heap allocations and type checks, which can affect performance, especially in tight loops.

-   **Explain Factory and Abstract Factory method.**
    -   **Factory Method:**
        -      A creational design pattern.
        -      Defines an interface for creating an object, but lets subclasses decide which class to instantiate.
        -      Used when a class cannot anticipate the type of objects it needs to create.
        -   Scenario: Creating different types of loggers (file logger, database logger) based on configuration.
        ```csharp
        public abstract class Logger
        {
            public abstract void Log(string message);
        }

        public class FileLogger : Logger
        {
            public override void Log(string message) { /* File logging */ }
        }

        public abstract class LoggerFactory
        {
            public abstract Logger CreateLogger();
        }

        public class FileLoggerFactory : LoggerFactory
        {
            public override Logger CreateLogger() { return new FileLogger(); }
        }
        ```
    -   **Abstract Factory:**
        -      A creational design pattern.
        -      Provides an interface for creating families of related or dependent objects without specifying their concrete classes.
        -      Used when a system needs to be independent of how its products are created, composed, and represented.
        -   Scenario: Creating UI elements for different operating systems (Windows, macOS).
        ```csharp
        public interface IButton { }
        public interface ITextBox { }
        public interface IGUIFactory { IButton CreateButton(); ITextBox CreateTextBox(); }

        public class WindowsButton : IButton { }
        public class MacButton : IButton { }
        public class WindowsTextBox : ITextBox { }
        public class MacTextBox : ITextBox { }

        public class WindowsFactory : IGUIFactory { public IButton CreateButton() { return new WindowsButton(); } public ITextBox CreateTextBox() { return new WindowsTextBox(); } }
        public class MacFactory : IGUIFactory { public IButton CreateButton() { return new MacButton(); } public ITextBox CreateTextBox() { return new MacTextBox(); } }
        ```

-   **Explain LINQ.**
    -      Language Integrated Query.
    -      A set of extensions that allows you to query collections of objects using a syntax similar to SQL.
    -      Provides a consistent way to work with various data sources (arrays, lists, databases, XML).
    -      Reduces boilerplate code and improves readability.
    -   Scenario: Filtering and sorting a list of products.
        ```csharp
        List<Product> products = GetProducts();
        var expensiveProducts = products
            .Where(p => p.Price > 100)
            .OrderBy(p => p.Name)
            .ToList();
        ```

-   **Explain MVC pattern.**
    -      Model-View-Controller is an architectural pattern.
    -   **Model:** Represents the application's data and business logic.
    -   **View:** Presents the data to the user and handles user interaction.
    -   **Controller:** Acts as an intermediary between the Model and View, handling user input and updating the Model and View.
    -   Promotes separation of concerns.
    -   Improves code organization and maintainability.
    -   Scenario: A web application for managing products.
        -      Model: `Product` class and database access logic.
        -      View: Razor views for displaying product lists and details.
        -      Controller: `ProductController` handling requests to create, read, update, and delete products.

-   **What is routing in MVC and how to do it.**
    -      Routing maps incoming HTTP requests to specific controller actions.
    -      Defines URL patterns and specifies which controller and action should handle each pattern.
    -      Configured in `Program.cs` or `Startup.cs`.
    -   Attribute Routing:
        -      Uses attributes to define routes directly on controllers and actions.
        -      Provides fine-grained control.
        ```csharp
        [Route("products")]
        public class ProductsController : Controller
        {
            [HttpGet("{id}")]
            public IActionResult GetProduct(int id) { /* ... */ }
        }
        ```
    -   Conventional Routing:
        -      Uses a predefined set of route templates.
        -      Configured in `Program.cs` or `Startup.cs`.
        ```csharp
        app.MapControllerRoute(
            name: "default",
            pattern: "{controller=Home}/{action=Index}/{id?}");
        ```

-   **How to perform validation in MVC.**
    -   Data Annotations:
        -      Attributes that define validation rules on model properties.
        -      `[Required]`, `[Range]`, `[EmailAddress]`, etc.
        -   Scenario: Validating a user registration form.
        ```csharp
        public class RegisterViewModel
        {
            [Required]
            [EmailAddress]
            public string Email { get; set; }
            [Required]
            [MinLength(6)]
            public string Password { get; set; }
        }
        ```
    -   `ModelState.IsValid`:
        -      Checks if the model is valid based on the defined validation rules.
        -      Used in controller actions.
        ```csharp
        [HttpPost]
        public IActionResult Register(RegisterViewModel model)
        {
            if (ModelState.IsValid)
            {
                // Process registration
            }
            return View(model); // Return the form with validation errors.
        }
        ```
    -   Custom Validation:
        -      Implement `IValidatableObject` or create custom validation attributes for more complex validation logic.

-   **What are Before-filter and After-filter in MVC?**
    -   Filters are classes that run before or after action methods.
    -   **Before-filter (Action Filters):**
        -      Run before the action method is executed.
        -      Used for tasks like authentication, authorization, logging, and input validation.
        -   Scenario: Authenticating a user before accessing a protected resource.
        ```csharp
        public class AuthenticateAttribute : ActionFilterAttribute
        {
            public override void OnActionExecuting(ActionExecutingContext context)
            {
                if (!context.HttpContext.User.Identity.IsAuthenticated)
                {
                    context.Result = new UnauthorizedResult();
                }
            }
        }
        ```
    -   **After-filter (Result Filters):**
        -      Run after the action method is executed, but before the result is sent to the client.
        -      Used for tasks like modifying the result, logging, and adding headers.
        -   Scenario: Adding a custom header to the response.
        ```csharp
        public class AddHeaderAttribute : ResultFilterAttribute
        {
            public override void OnResultExecuting(ResultExecutingContext context)
            {
                context.HttpContext.Response.Headers.Add("X-Custom-Header", "MyValue");
            }
        }
        ```
    -   They provide a way to add cross-cutting concerns to your web application.
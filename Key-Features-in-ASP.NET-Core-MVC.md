- **Key Features in ASP.NET Core MVC (Real-World Web Application Scenarios)**

    -   **Controllers & Actions:**
        -      Controllers are classes that handle HTTP requests.
        -      Actions are methods within controllers that respond to specific requests.
        -      Scenario: Handling user registration.
            ```csharp
            public class AccountController : Controller
            {
                public IActionResult Register()
                {
                    return View(); // Display registration form
                }

                [HttpPost]
                public IActionResult Register(RegisterViewModel model)
                {
                    if (ModelState.IsValid)
                    {
                        // Process registration (e.g., save to database)
                        return RedirectToAction("Login");
                    }
                    return View(model); // Return the form with validation errors.
                }
            }
            ```

    -   **Attribute Routing ([Route], [HttpGet], [HttpPost], etc.):**
        -      Defines URL patterns for actions.
        -      Provides fine-grained control over routing.
        -   Scenario: API endpoints with versioning.
            ```csharp
            [Route("api/v{version:apiVersion}/products")]
            [ApiController]
            [ApiVersion("1.0")]
            public class ProductsController : ControllerBase
            {
                [HttpGet("{id}")]
                public IActionResult GetProduct(int id)
                {
                    // ...
                    return Ok(product);
                }
            }
            ```

    -   **Action Results (JsonResult, ViewResult, FileResult):**
        -      Represents the result of an action.
        -      `JsonResult` returns JSON data (API endpoints).
        -   `ViewResult` renders a Razor view (web pages).
        -   `FileResult` returns a file to the client (downloads).
        -   Scenario: Downloading a generated PDF report.
            ```csharp
            public IActionResult DownloadReport()
            {
                // ... generate PDF
                return File(pdfBytes, "application/pdf", "report.pdf");
            }
            ```
        -   Scenario: returning json from an API.
            ```csharp
            public JsonResult GetProductJson(int id)
            {
                var product = new { Id = id, Name = "Example Product" };
                return new JsonResult(product);
            }
            ```

    -   **Returning IActionResult vs ActionResult<T>:**
        -   `IActionResult` allows returning various result types.
        -   `ActionResult<T>` provides type safety and better API documentation (Swagger).
        -   Scenario: API endpoint returning a product or a 404 error.
            ```csharp
            [HttpGet("{id}")]
            public ActionResult<Product> GetProduct(int id)
            {
                var product = GetProductFromDatabase(id);
                if (product == null)
                {
                    return NotFound();
                }
                return product;
            }
            ```

    -   **Views & Razor:**
        -      Razor syntax allows embedding C# code in HTML.
        -      Creates dynamic web pages.
        -   Scenario: displaying product details.
            ```razor
            @model Product

            <h1>@Model.Name</h1>
            <p>Price: @Model.Price</p>
            ```

    -   **Tag Helpers & View Components: Reusable UI elements.**
        -   Tag Helpers: Enhance HTML elements with server-side logic.
        -   View Components: Reusable UI components with their own logic.
        -   Scenario: displaying a product rating component.
            ```csharp
            // View Component
            public class RatingViewComponent : ViewComponent
            {
                public IViewComponentResult Invoke(int rating)
                {
                    return View(rating);
                }
            }
            ```
            ```razor
            //Usage in a razor view
            @await Component.InvokeAsync("Rating", new { rating = Model.Rating })
            ```

    -   **Partial Views & Layouts: Code reuse and modular design.**
        -   Partial Views: Reusable view segments.
        -   Layouts: Shared page structure.
        -   Scenario: displaying a common header and footer.
            ```razor
            // _Layout.cshtml
            <!DOCTYPE html>
            <html>
            <head>
                <title>@ViewData["Title"]</title>
            </head>
            <body>
                <partial name="_Header" />
                @RenderBody()
                <partial name="_Footer" />
            </body>
            </html>
            ```

    -   **ViewData, ViewBag, and TempData: Passing data across requests.**
        -   `ViewData`: Dictionary for passing data from controller to view.
        -   `ViewBag`: Dynamic wrapper around `ViewData`.
        -   `TempData`: Stores data for the next request (redirects).
        -   Scenario: displaying a success message after a redirect.
            ```csharp
            public IActionResult UpdateProfile()
            {
                // ... update profile
                TempData["SuccessMessage"] = "Profile updated successfully.";
                return RedirectToAction("Profile");
            }

            public IActionResult Profile()
            {
                string message = TempData["SuccessMessage"] as string;
                if (!string.IsNullOrEmpty(message))
                {
                    ViewBag.SuccessMessage = message;
                }
                return View();
            }
            ```

    -   **Strongly Typed Views (@model keyword):**
        -      Views are strongly typed to a specific model.
        -      Provides compile-time type checking.
        -   Scenario: displaying user details.
            ```razor
            @model User

            <h1>@Model.Username</h1>
            <p>Email: @Model.Email</p>
            ```

    -   **Model Binding & Validation:**
        -      Model binding automatically maps request data to model properties.
        -      Validation ensures data integrity.
        -   Scenario: validating user input in a form.
            ```csharp
            [HttpPost]
            public IActionResult CreateProduct(Product model)
            {
                if (ModelState.IsValid)
                {
                    // ...
                }
                return View(model);
            }
            ```

    -   **Binding data from Query, Route, Form, Body, or Custom Providers:**
        -   Flexibility to bind data from various sources.
        -   Scenario: binding data from a JSON request body.
            ```csharp
            [HttpPost]
            public IActionResult UpdateProduct([FromBody] Product product)
            {
                // ...
            }
            ```

    -   **Data Annotations ([Required], [Range], [EmailAddress]):**
        -      Declarative validation rules.
        -      Reduces boilerplate code.
        -   Scenario: validating a user's email and password.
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

    -   **Custom Model Binders for complex objects:**
        -      Handles complex data binding scenarios.
        -      Scenario: binding a complex object from a custom data format.
            ```csharp
            public class CustomDateModelBinder : IModelBinder
            {
                public Task BindModelAsync(ModelBindingContext bindingContext)
                {
                    // ... custom date parsing logic
                }
            }
            ```
            ```csharp
            [ModelBinder(BinderType = typeof(CustomDateModelBinder))]
            public DateTime CustomDate {get; set;}
            ```
## ASP.NET MVC

**What:** A framework for building web applications following the Model-View-Controller architectural pattern.

**Why:** Provides separation of concerns (business logic, presentation, user interaction), leading to more maintainable, testable, and organized code.

**How:** Requests are routed to Controllers, which interact with Models (data), and then select Views (UI) to render the response.

## Controllers & Actions

**What:**
* **Controllers:** Classes that handle incoming HTTP requests.
* **Actions:** Public methods within a Controller that execute in response to a specific request.

**Why:** Controllers are the entry points for user interaction, and Actions define the specific operations that can be performed.

**How:** Routing maps incoming URLs to specific Controller-Action pairs. Actions process data, interact with services, and return Action Results.

## Attribute Routing ([Route], [HttpGet], [HttpPost], etc.)

**What:** A way to define URL patterns (routes) directly on Controllers and Actions using attributes.

**Why:** Provides more control and clarity over URL structure compared to convention-based routing, especially for complex scenarios.

**How:** Decorate Controllers and Actions with attributes like `[Route("api/products")]`, `[HttpGet]`, `[HttpPost]`, etc., to define how they are accessed.

## Action Results (JsonResult, ViewResult, FileResult)

**What:** Objects returned by Action methods that represent the response to an HTTP request.

**Why:** Abstract away the details of generating different types of responses (JSON data, HTML views, files).

**How:** Return specific Action Result types:
    * `JsonResult`: Serializes data to JSON.
    * `ViewResult`: Renders a Razor view.
    * `FileResult`: Sends a file to the client.
    * Others like `RedirectResult`, `ContentResult`, etc.

## Returning IActionResult vs ActionResult<T> - Views & Razor

**What:**
* `IActionResult`: An interface that all Action Result types implement. Provides flexibility in returning various response types.
* `ActionResult<T>`: A generic class that wraps an `IActionResult` and also provides compile-time type safety for successful results (e.g., returning a specific model with a `ViewResult`).
* **Views:** Razor markup files (`.cshtml`) that define the UI structure and presentation.
* **Razor:** A templating engine that allows embedding C# code within HTML to dynamically generate web pages.

**Why:**
* `IActionResult`: Offers flexibility in Action method return types.
* `ActionResult<T>`: Enhances type safety and code clarity, especially when returning specific data with views.
* **Views & Razor:** Separate presentation logic from business logic, enabling dynamic UI generation.

**How:**
* Actions return `IActionResult` or `ActionResult<T>`.
* `ViewResult` (often returned implicitly by `View()`) renders a `.cshtml` file.
* Razor syntax (`@`) allows embedding C# code within `.cshtml` files to display data passed from the Controller.

## Tag Helpers & View Components ? Reusable UI elements.

**What:**
* **Tag Helpers:** Server-side components that participate in the rendering of HTML elements in Razor views. They extend existing HTML tags with server-side functionality.
* **View Components:** Reusable UI logic and rendering logic encapsulated in a C# class. They are similar to partial views but with their own controller-like logic.

**Why:** Promote code reuse and create modular, maintainable UI elements with server-side behavior. Tag Helpers provide a more HTML-friendly way to interact with server-side logic.

**How:**
* **Tag Helpers:** Enabled in `_ViewImports.cshtml`. Use attributes on standard HTML tags (e.g., `<input asp-for="PropertyName" class="form-control" />`).
* **View Components:** Create a class inheriting from `ViewComponent`, implement an `InvokeAsync` method to handle logic and return a `ViewComponentResult` (rendering a specific view). Invoke them in Razor views using `<vc:ComponentName />`.

## Partial Views & Layouts ? Code reuse and modular design.

**What:**
* **Partial Views:** Reusable Razor view snippets that can be rendered within other views.
* **Layouts:** Master page templates that provide a consistent structure (header, footer, navigation) for multiple views.

**Why:** Reduce code duplication, improve maintainability, and create a consistent look and feel across the application.

**How:**
* **Partial Views:** Create `.cshtml` files (often prefixed with `_`). Render them in other views using `@Html.Partial("_PartialName", Model)` or `<partial name="_PartialName" model="Model" />`.
* **Layouts:** Create a `_Layout.cshtml` file (typically in the `Shared` folder). Views specify the layout to use via `@{ Layout = "_Layout"; }`. The `@RenderBody()` helper in the layout renders the content of the specific view.

## ViewData, ViewBag, and TempData ? Passing data across requests.

**What:** Mechanisms for passing data between Controllers and Views, and across multiple requests (in the case of TempData).

**Why:** Necessary to provide data from the server-side logic to the UI for rendering.

**How:**
* **ViewData:** A dictionary (`ViewData["Key"] = value;`). Data is loosely typed and requires casting in the View.
* **ViewBag:** A dynamic property (`ViewBag.PropertyName = value;`). Provides a more convenient, dynamically typed way to pass data. Internally uses `ViewData`.
* **TempData:** A dictionary (`TempData["Key"] = value;`) that stores data temporarily between consecutive HTTP requests (e.g., after a redirect). Useful for displaying success/error messages. Data is typically cleared after being read.

## Strongly Typed Views (@model keyword) Razor Components in Blazor

**What:**
* **Strongly Typed Views:** Razor views that declare the specific type of model they expect using the `@model` directive at the top.
* **Razor Components in Blazor:** (Not directly in ASP.NET MVC, but a related concept for reusable UI in Blazor) Reusable UI components built with C# and Razor that run on the client-side (Blazor WebAssembly) or server-side (Blazor Server).

**Why:**
* **Strongly Typed Views:** Provide compile-time type checking, better IntelliSense support, and reduced runtime errors when accessing model properties in the View.
* **Razor Components (Blazor):** Enable building interactive and dynamic web UIs with C# and .NET, offering a component-based architecture.

**How:**
* **Strongly Typed Views:** Add `@model YourNamespace.YourModelType` at the beginning of the `.cshtml` file. Access model properties directly (e.g., `@Model.PropertyName`).
* **Razor Components (Blazor):** Create `.razor` files containing markup and C# logic. They have parameters and event handlers, and can be nested to build complex UIs.

## Model Binding & Validation

**What:**
* **Model Binding:** The process of mapping data from HTTP requests (form data, query string, route parameters) to the parameters of Controller Action methods or properties of model objects.
* **Validation:** The process of ensuring that the data received from the client meets certain rules and constraints before being processed.

**Why:** Simplifies data handling from requests and ensures data integrity.

**How:**
* **Model Binding:** ASP.NET Core automatically attempts to bind request data based on parameter names and types. You can use attributes like `[FromQuery]`, `[FromRoute]`, `[FromBody]`, `[FromForm]` to explicitly specify the data source.
* **Validation:** Use Data Annotations (attributes in `System.ComponentModel.DataAnnotations` namespace, e.g., `[Required]`, `[EmailAddress]`, `[Range]`) on model properties. ASP.NET Core automatically performs validation and provides `ModelState` to check for errors in the Controller and View.

## Binding data from Query, Route, Form, Body, or Custom providers.

**What:** Different sources from which Model Binding can retrieve data.

**Why:** Web applications receive data in various ways, and Model Binding needs to handle these different sources.

**How:**
* **Query:** Data in the URL query string (e.g., `?id=123`). Bound by default or using `[FromQuery]`.
* **Route:** Data embedded in the URL pattern defined by routing (e.g., `/products/{id}`). Bound by default for route parameters or using `[FromRoute]`.
* **Form:** Data submitted via HTML forms (typically in `POST` requests). Bound by default or using `[FromForm]`.
* **Body:** Data sent in the request body (often JSON or XML in API requests). Bound using `[FromBody]`. Requires appropriate formatters to be configured.
* **Custom Providers:** You can create custom model binders to handle specific data binding scenarios not covered by the built-in providers. This involves implementing the `IModelBinder` interface.
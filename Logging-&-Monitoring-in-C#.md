## 1. Logging & Monitoring

**What:**

* **Logging:** The process of recording events, messages, and data points that occur within an application during its execution. These logs create a historical record of the application's behavior.
* **Monitoring:** The continuous observation and analysis of an application's performance, health, and resource utilization in real-time or near real-time. It involves collecting and visualizing metrics, logs, and traces to gain insights into the system's state.

**Why:**

* **Debugging and Troubleshooting:** Logs are essential for diagnosing errors, understanding the sequence of events leading to a problem, and identifying the root cause of issues in production or development.
* **Performance Analysis:** Monitoring helps identify performance bottlenecks, resource constraints (CPU, memory, disk), and areas for optimization.
* **Security Auditing:** Logs can track user actions, security-related events, and potential breaches, aiding in security investigations and compliance.
* **Business Insights:** Logs and monitoring data can provide insights into user behavior, feature usage, and application adoption, informing business decisions.
* **Proactive Issue Detection:** Monitoring can trigger alerts when thresholds are breached, allowing for intervention before users are significantly impacted.
* **Understanding System Behavior:** Over time, logs and monitoring data build a comprehensive picture of how the application behaves under various conditions and loads.

**How:**

* **Logging:**
    * **Choosing a Logging Framework:** Select a suitable logging library (e.g., built-in `ILogger<T>`, Serilog, NLog).
    * **Inserting Log Statements:** Strategically place log calls throughout the codebase to record relevant information at different severity levels (Trace, Debug, Information, Warning, Error, Critical).
    * **Configuring Sinks/Targets:** Define where the logs should be written (e.g., console, files, databases, cloud logging services).
    * **Formatting Log Messages:** Structure log messages to include relevant context (timestamp, source, thread ID, user ID, etc.).
    * **Log Levels:** Use appropriate log levels to control the verbosity of the logs in different environments.
* **Monitoring:**
    * **Collecting Metrics:** Gather key performance indicators (KPIs) like request latency, error rates, CPU utilization, and memory consumption.
    * **Setting up Monitoring Tools:** Utilize APM tools (like Application Insights), infrastructure monitoring platforms, or custom dashboards to visualize metrics and logs.
    * **Defining Alerts:** Configure alerts based on critical metrics to be notified of potential issues.
    * **Health Checks:** Implement health checks to allow monitoring systems to determine the availability and basic functionality of the application.
    * **Distributed Tracing (explained later):** Track requests as they propagate through different services in a distributed system.

## 2. Built-in Logging (ILogger<T>)
**What:**

* `ILogger<T>` is an interface provided by the `Microsoft.Extensions.Logging` library. It's the built-in logging abstraction in ASP.NET Core and .NET. It provides a standardized way to write logs within your application. The generic type parameter `T` is typically the class where the logger is being used, which helps categorize logs.

**Why:**

* **Standardization:** Provides a consistent logging API across different parts of your application, enabling easy switching or extension of the underlying logging implementation.
* **Dependency Injection (DI) Integration:** Designed to work seamlessly with .NET's built-in DI container. You can easily inject `ILogger<T>` instances into your classes.
* **Configuration:** Logging behavior (e.g., minimum log level, output targets) can be configured through `appsettings.json` or programmatically.
* **Extensibility:** Supports various built-in log providers (Console, Debug, EventSource) and allows for third-party logging providers.
* **Structured Logging Support (Basic):** While primarily message-based, it supports basic structured logging through string interpolation with named parameters.

**How:**

1.  **Inject `ILogger<T>`:**

    ```csharp
    public class MyService
    {
        private readonly ILogger<MyService> _logger;

        public MyService(ILogger<MyService> logger)
        {
            _logger = logger;
        }

        public void DoSomething(string input)
        {
            _logger.LogInformation("Processing input: {Input}", input);
            try
            {
                // ... some operation ...
            }
            catch (Exception ex)
            {
                _logger.LogError(ex, "An error occurred: {Input}", input);
            }
        }
    }
    ```

2.  **Use Logging Methods:**

    * `LogTrace()`
    * `LogDebug()`
    * `LogInformation()`
    * `LogWarning()`
    * `LogError()`
    * `LogCritical()`

3.  **Configure Logging in `Program.cs`:**

    ```csharp
    public static IHostBuilder CreateHostBuilder(string[] args) =>
        Host.CreateDefaultBuilder(args)
            .ConfigureLogging(logging =>
            {
                logging.ClearProviders();
                logging.AddConsole();
                logging.AddDebug();
            })
            .ConfigureWebHostDefaults(webBuilder =>
            {
                webBuilder.UseStartup<Startup>();
            });
    ```

4.  **Configure Logging in `appsettings.json`:**

    ```json
    {
      "Logging": {
        "LogLevel": {
          "Default": "Information",
          "Microsoft": "Warning",
          "YourNamespace": "Debug"
        }
      }
    }
    ```

## 3. Structured Logging with Serilog, NLog
**What:**

* **Structured Logging:** An approach where log events are treated as structured data, not just plain text. This involves capturing log messages with properties (key-value pairs) for easier querying and analysis.
* **Serilog and NLog:** Popular third-party .NET logging libraries that emphasize structured logging. They offer syntax for capturing properties directly within log messages and support various "sinks" for outputting logs in a structured format.

**Why:**

* **Enhanced Querying and Filtering:** Structured logs allow you to easily search and filter logs based on specific properties (e.g., find all errors with a specific `OrderId`).
* **Improved Analysis:** Structured data is easier for log analysis tools to parse and aggregate, enabling more sophisticated dashboards, visualizations, and alerting.
* **Reduced Parsing Overhead:** Structured logs are already in a machine-readable format, reducing the processing required by logging systems.
* **Contextual Information:** Easily include relevant context as properties in your logs, making debugging and analysis more efficient.
* **Extensive Sink Support:** Serilog and NLog have a wide range of sinks for writing structured logs to various destinations.

**How (Serilog example):**

1.  **Install NuGet Packages:** Install `Serilog` and sink packages (e.g., `Serilog.Sinks.Console`, `Serilog.Sinks.File`).

2.  **Configure Serilog in `Program.cs`:**

    ```csharp
    using Serilog;

    public class Program
    {
        public static int Main(string[] args)
        {
            Log.Logger = new LoggerConfiguration()
                .MinimumLevel.Information()
                .WriteTo.Console()
                .WriteTo.File("logs/myapp.txt", rollingInterval: RollingInterval.Day)
                .Enrich.FromLogContext()
                .CreateLogger();

            try
            {
                Log.Information("Starting web host");
                CreateHostBuilder(args).Build().Run();
                return 0;
            }
            catch (Exception ex)
            {
                Log.Fatal(ex, "Host terminated unexpectedly");
                return 1;
            }
            finally
            {
                Log.CloseAndFlush();
            }
        }

        public static IHostBuilder CreateHostBuilder(string[] args) =>
            Host.CreateDefaultBuilder(args)
                .UseSerilog();
    }
    ```

3.  **Use `ILogger<T>`:**

    ```csharp
    public class MyComponent
    {
        private readonly ILogger<MyComponent> _logger;

        public MyComponent(ILogger<MyComponent> logger)
        {
            _logger = logger;
        }

        public void ProcessOrder(int orderId, decimal amount, string customerId)
        {
            _logger.Information(
                "Processing order {OrderId} for customer {CustomerId} with amount {Amount:C}",
                orderId,
                customerId,
                amount
            );
        }
    }
    ```

4.  **View Structured Logs:** When logs are written to a structured sink (e.g., Seq), you can see and query the properties.

* NLog follows a similar pattern.

## 4. Distributed Tracing (OpenTelemetry, Zipkin, Jaeger)
**What:**

* **Distributed Tracing:** A technique to profile and monitor requests as they travel through a distributed system (e.g., microservices). It tracks the journey of a single request across multiple services.
* **Spans and Traces:** A **trace** is the complete journey of a request. It consists of **spans**, each representing a unit of work within a service.
* **OpenTelemetry:** An open-source observability framework providing a standardized way to collect telemetry data (traces, metrics, logs).
* **Zipkin and Jaeger:** Popular open-source distributed tracing systems used to collect, store, and visualize trace data.

**Why:**

* **Understanding Request Flow:** Visualizes how requests move between services in complex systems.
* **Identifying Performance Bottlenecks:** Pinpoints which service or operation is causing latency.
* **Debugging Inter-Service Issues:** Provides context for errors by showing the sequence of calls.
* **Service Dependency Mapping:** Can automatically generate diagrams of service dependencies.
* **Root Cause Analysis:** Quickly identifies the origin of problems that span multiple services.

**How (OpenTelemetry and Jaeger example):**

1.  **Install OpenTelemetry NuGet Packages.**

2.  **Configure OpenTelemetry in `Program.cs`:**

    ```csharp
    using OpenTelemetry.Resources;
    using OpenTelemetry.Trace;

    public static IHostBuilder CreateHostBuilder(string[] args) =>
        Host.CreateDefaultBuilder(args)
            .ConfigureServices(services =>
            {
                services.AddOpenTelemetryTracing(builder =>
                {
                    builder.ResourceBuilder = ResourceBuilder.CreateDefault().AddService(ThisAssembly.GetName().Name);
                    builder.AddAspNetCoreInstrumentation();
                    builder.AddHttpClientInstrumentation();
                    builder.AddJaegerExporter(options =>
                    {
                        options.AgentHost = "localhost";
                        options.AgentPort = 6831;
                    });
                });
            })
            .ConfigureWebHostDefaults(webBuilder =>
            {
                webBuilder.UseStartup<Startup>();
            });
    ```

3.  **Instrumentation:** OpenTelemetry automatically instruments common frameworks. You can create custom spans using the `ActivitySource` and `Activity` APIs.

    ```csharp
    using System.Diagnostics;

    public class MyService
    {
        private static readonly ActivitySource ActivitySource = new("MyApplication.MyService");

        public async Task DoSomethingAsync()
        {
            using var activity = ActivitySource.StartActivity("ProcessingData");
            activity?.SetTag("input.length", 100);
            try
            {
                await Task.Delay(50);
                activity?.AddEvent(new ActivityEvent("DataProcessed"));
            }
            catch (Exception ex)
            {
                activity?.SetStatus(ActivityStatusCode.Error, ex.Message);
                throw;
            }
        }
    }
    ```

4.  **Run a Backend:** Set up Jaeger or Zipkin.

5.  **View Traces:** Access the Jaeger or Zipkin UI to see the timeline of spans for each request.

## 5. Application Performance Monitoring (APM) with Application Insights
**What:**

* **Application Performance Monitoring (APM):** Monitoring application performance and availability. APM tools collect metrics, logs, traces, and exceptions.
* **Application Insights:** An Azure-based APM service that provides monitoring capabilities for applications.

**Why:**

* **End-to-End Visibility:** Provides a holistic view of application performance.
* **Automatic Instrumentation:** Often provides automatic instrumentation for common frameworks.
* **Performance Issue Detection:** Identifies slow requests, bottlenecks, and high resource consumption.
* **Failure Analysis:** Tracks exceptions and provides details for debugging.
* **User Behavior Insights:** Tracks user sessions and page views.
* **Alerting and Notifications:** Allows setting up alerts for performance metrics.
* **Integration with Azure:** Integrates with other Azure services.

**How:**

1.  **Create an Application Insights Resource in Azure.**

2.  **Install the `Microsoft.ApplicationInsights.AspNetCore` NuGet package.**

3.  **Configure Application Insights in `Program.cs`:**

    ```csharp
    public static IHostBuilder CreateHostBuilder(string[] args) =>
        Host.CreateDefaultBuilder(args)
            .ConfigureWebHostDefaults(webBuilder =>
            {
                webBuilder.UseStartup<Startup>();
                webBuilder.ConfigureAppConfiguration((hostingContext, config) =>
                {
                    config.AddApplicationInsights(hostingContext.Configuration["APPLICATIONINSIGHTS_CONNECTIONSTRING"]);
                });
            });
    ```

    In `Startup.cs`:

    ```csharp
    public void ConfigureServices(IServiceCollection services)
    {
        services.AddApplicationInsightsTelemetry();
        // ...
    }
    ```

4.  **Automatic Telemetry Collection:** Application Insights collects data like HTTP requests, exceptions, performance counters, dependencies, and traces.

5.  **Custom Telemetry:** You can track custom events, metrics, and traces using `TelemetryClient`.
6. Exception Handling Middleware & Global Error Handling**What:**

* **Exception Handling Middleware:** A component in the ASP.NET Core pipeline that can intercept and handle exceptions that occur during the processing of an HTTP request. Middleware sits between the incoming request and the application's code.
* **Global Error Handling:** A strategy for handling exceptions that are not caught by specific `try-catch` blocks within the application code, providing a centralized way to manage errors and return consistent responses to the client.

**Why:**

* **Centralized Error Management:** Avoids repetitive `try-catch` blocks in every controller action.
* **Consistent Error Responses:** Ensures that the application returns standardized error messages and HTTP status codes to the client.
* **Improved Code Readability:** Keeps controller code clean by moving exception handling logic to a separate layer.
* **Logging of Exceptions:** Provides a central place to log all unhandled exceptions.
* **User-Friendly Error Pages:** Can be used to display custom error pages to the user.
* **Decoupling:** Separates error handling logic from business logic.

**How:**

1.  **Exception Handling Middleware (using `UseExceptionHandler`):**

    In `Program.cs`:

    ```csharp
    public void Configure(IApplicationBuilder app, IWebHostEnvironment env)
    {
        if (env.IsDevelopment())
        {
            app.UseDeveloperExceptionPage();
        }
        else
        {
            app.UseExceptionHandler("/Error"); // Route for handling errors
            app.UseHsts();
        }

        app.UseHttpsRedirection();
        app.UseStaticFiles();
        app.UseRouting();
        app.UseAuthorization();
        app.UseEndpoints(endpoints =>
        {
            endpoints.MapControllerRoute(
                name: "default",
                pattern: "{controller=Home}/{action=Index}/{id?}");
        });
    }
    ```

    Create an Error Controller:

    ```csharp
    using Microsoft.AspNetCore.Mvc;
    using Microsoft.Extensions.Logging;

    public class ErrorController : Controller
    {
        private readonly ILogger<ErrorController> _logger;

        public ErrorController(ILogger<ErrorController> logger)
        {
            _logger = logger;
        }

        [Route("/Error")]
        public IActionResult Index()
        {
            var exceptionHandlerPathFeature =
                HttpContext.Features.Get<Microsoft.AspNetCore.Diagnostics.IExceptionHandlerPathFeature>();

            if (exceptionHandlerPathFeature?.Error is Exception exception)
            {
                _logger.LogError(exception, "An unhandled exception occurred.");
                // You can customize the error response here
                return Problem(detail: "An unexpected error occurred.", statusCode: 500); // Return a Problem Details response
            }

            return View("Error"); // Or return a default error view.
        }
    }
    ```

2.  **Global Error Handling with Custom Middleware:**

    Create a custom middleware:

    ```csharp
    using Microsoft.AspNetCore.Http;
    using Microsoft.Extensions.Logging;
    using System;
    using System.Net;
    using System.Text.Json;
    using System.Threading.Tasks;

    public class GlobalExceptionHandlerMiddleware
    {
        private readonly RequestDelegate _next;
        private readonly ILogger<GlobalExceptionHandlerMiddleware> _logger;

        public GlobalExceptionHandlerMiddleware(RequestDelegate next, ILogger<GlobalExceptionHandlerMiddleware> logger)
        {
            _next = next;
            _logger = logger;
        }

        public async Task Invoke(HttpContext context)
        {
            try
            {
                await _next(context);
            }
            catch (Exception error)
            {
                await HandleExceptionAsync(context, error, _logger);
            }
        }

        private static async Task HandleExceptionAsync(HttpContext context, Exception error, ILogger logger)
        {
            var response = context.Response;
            response.ContentType = "application/json";
            var responseModel = new ErrorResponse();

            switch (error)
            {
                case ApplicationException ex:
                    response.StatusCode = (int)HttpStatusCode.BadRequest;
                    responseModel.Message = ex.Message;
                    break;
                case KeyNotFoundException ex:
                    response.StatusCode = (int)HttpStatusCode.NotFound;
                    responseModel.Message = ex.Message;
                    break;
                default:
                    response.StatusCode = (int)HttpStatusCode.InternalServerError;
                    responseModel.Message = "Internal Server Error";
                    break;
            }

            logger.LogError(error, "An unhandled exception occurred: {ErrorMessage}", responseModel.Message);
            var result = JsonSerializer.Serialize(responseModel);
            await response.WriteAsync(result);
        }

        // Define a class for Error Response
        private class ErrorResponse
        {
            public string Message { get; set; } = "An error occurred";
        }
    }
    ```

    Register the middleware in `Program.cs`:

    ```csharp
    public void Configure(IApplicationBuilder app)
    {
        app.UseMiddleware<GlobalExceptionHandlerMiddleware>();
        // ...
    }
    ```

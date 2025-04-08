Dependency Injection (DI) is a **design pattern** in .NET (and other frameworks) **where objects receive their dependencies (other objects they need to function) from an outside source rather than creating them themselves**.

Think of it like this: Instead of a car building its own engine, wheels, and steering wheel, these parts are provided to the car factory.
_Ex: KIA car engine is manufactured by Hyundai which is KIA's parent company._

### Key benefits of DI:
* **Reduced Coupling**: Classes become less dependent on concrete implementations of their dependencies, making them easier to change and test independently.
* **Increased Testability**: Dependencies can be easily replaced with mock or test implementations during unit testing.
* **Improved Maintainability**: Code becomes more modular and easier to understand and modify.
* **Enhanced Reusability**: Components can be reused in different parts of the application or even in other applications.


### How it works in .NET:

* **Dependencies** are defined as **interfaces** or **abstract classes**. This allows for different concrete implementations to be injected.
* **Services** (classes with dependencies) declare their dependencies through their constructors, properties, or method parameters.
* **A DI container** (built-in or third-party) manages the creation and lifetime of dependency objects.
* When a service needs a dependency, the DI container provides the required instance.


### C# code sample for this DI
```csharp
using Microsoft.Extensions.DependencyInjection;
using System;

// 1. Define an Interface for the Dependency
public interface ILogger
{
    void Log(string message);
}

// 2. Implement a Concrete Dependency
public class ConsoleLogger : ILogger
{
    public void Log(string message)
    {
        Console.WriteLine($"[Console] {message}");
    }
}

// Another Concrete Dependency (for demonstration)
public class FileLogger : ILogger
{
    public void Log(string message)
    {
        System.IO.File.AppendAllText("log.txt", $"[File] {message}{Environment.NewLine}");
    }
}

// 3. Class that Depends on the Abstraction (ILogger)
public class UserService
{
    private readonly ILogger _logger;

    // Constructor Injection: The dependency is injected through the constructor
    public UserService(ILogger logger)
    {
        _logger = logger ?? throw new ArgumentNullException(nameof(logger));
    }

    public void CreateUser(string username)
    {
        // Logic to create a user...
        _logger.Log($"User '{username}' created.");
    }
}

public class Program
{
    public static void Main(string[] args)
    {
        // 4. Configure the Dependency Injection Container
        var serviceProvider = new ServiceCollection()
            .AddTransient<ILogger, ConsoleLogger>() // Register ConsoleLogger as the implementation for ILogger
            // .AddTransient<ILogger, FileLogger>()   // Uncomment to use FileLogger instead
            .AddTransient<UserService>()           // Register UserService, whose dependency will be resolved
            .BuildServiceProvider();

        // 5. Resolve and Use the Dependent Service
        var userService = serviceProvider.GetService<UserService>();

        if (userService != null)
        {
            userService.CreateUser("JohnDoe");
        }

        Console.WriteLine("Press any key to exit...");
        Console.ReadKey();
    }
}
```
### Explanation of the Code:

* **ILogger Interface**: This defines a contract for logging functionality. UserService depends on this abstraction, not a specific concrete implementation.

* **ConsoleLogger and FileLogger**: These are concrete implementations of the ILogger interface. ConsoleLogger logs to the console, and FileLogger logs to a file.

* **UserService**: This class has a dependency on ILogger. Instead of creating an instance of a specific logger within UserService, it receives an ILogger instance through its constructor. This is constructor injection.

Program.Main (Dependency Injection Container Configuration):

* **ServiceCollection**: This is part of the Microsoft.Extensions.DependencyInjection library and acts as the DI container.
.AddTransient<ILogger, ConsoleLogger>(): This registers the ConsoleLogger as the service to be provided whenever an ILogger dependency is requested. Transient means a new instance of ConsoleLogger will be created each time it's resolved. You could easily switch to FileLogger by commenting out this line and uncommenting the next one.
.AddTransient<UserService>(): This registers the UserService. The DI container will automatically resolve its dependencies (in this case, ILogger) when an instance of UserService is requested.
.BuildServiceProvider(): This builds the service provider, which is the actual container that can resolve dependencies.
Program.Main (Resolving and Using the Service):

* **serviceProvider.GetService<UserService>()**: This asks the DI container to create and provide an instance of UserService. The container looks at the constructor of UserService, sees it needs an ILogger, and then provides the registered implementation (in this case, ConsoleLogger).
* **userService.CreateUser("JohnDoe")**: The UserService then uses the injected _logger to log the user creation, without needing to know the specific type of logger it's working with.

### Key DI Concepts Illustrated:
* **Abstraction**: Using the ILogger interface.
* **Dependency**: UserService depends on ILogger.
* **Injection**: The ILogger instance is injected into UserService through its constructor.
* **Container**: ServiceCollection and ServiceProvider manage the creation and provision of dependencies.

This example demonstrates a basic implementation of Dependency Injection in .NET using the built-in Microsoft.Extensions.DependencyInjection library, which is commonly used in ASP.NET Core and other .NET applications.
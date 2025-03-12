Welcome to the harishrajanna84 wiki!

- **How do you enable logging to web application.**
    - Use built-in logging providers like `Microsoft.Extensions.Logging`.
    - Configure logging in `Program.cs` or `Startup.cs` (depending on .NET version).
    - Utilize dependency injection to inject `ILogger<T>` into your classes.
    - Configure logging levels (e.g., Information, Warning, Error).
    - Output logs to various sinks (e.g., console, file, database, Azure Application Insights).
    - Example (in `Program.cs` for .NET 6+):

    ```csharp
    var builder = WebApplication.CreateBuilder(args);

    builder.Logging.AddConsole(); // Add console logging
    builder.Logging.AddDebug();   // Add debug logging

    var app = builder.Build();

    // ...

    var logger = app.Services.GetRequiredService<ILogger<Program>>();
    logger.LogInformation("Application started.");
    ```

- **Explain Abstract factory in detail.**
    - A creational design pattern.
    - Provides an interface for creating families of related or dependent objects without specifying their concrete classes.
    - Encapsulates a group of individual factories that have a common theme.
    - Used when a system needs to be independent of how its products are created, composed, and represented.
    - Promotes loose coupling.
    - Involves defining an abstract factory interface and concrete factory classes that implement it.
    - Each concrete factory produces a family of related products.

- **What is the use of singleton.**
    - Ensures that a class has only one instance and provides a global point of access to it.
    - Used when exactly one object is needed to coordinate actions across the system.
    - Useful for managing shared resources, configurations, or logging.
    - Reduces namespace pollution.
    - Controls concurrent access to shared resources.

- **Give example of singleton.**
    ```csharp
    public sealed class Logger
    {
        private static readonly Lazy<Logger> lazy = new Lazy<Logger>(() => new Logger());

        public static Logger Instance { get { return lazy.Value; } }

        private Logger() { }

        public void Log(string message)
        {
            Console.WriteLine($"Log: {message}");
        }
    }

    // Usage:
    Logger.Instance.Log("Application started");
    ```

- **How singleton works in multithread environment.**
    - Use `Lazy<T>` for thread-safe initialization (as shown in the example).
    - Use `lock` statements or double-checked locking to prevent race conditions in older implementations.
    - Static constructors are also thread-safe in .NET.
    - `Lazy<T>` uses internal locking mechanisms to ensure only one instance is created.

- **Explain MVC.**
    - Model-View-Controller is an architectural pattern.
    - **Model:** Represents the application's data and business logic.
    - **View:** Presents the data to the user and handles user interaction.
    - **Controller:** Acts as an intermediary between the Model and View, handling user input and updating the Model and View.
    - Promotes separation of concerns.
    - Improves code organization and maintainability.

- **How is MVVM different from MVC.**
    - **MVVM (Model-View-ViewModel):**
        - **Model:** Similar to MVC, represents the data and business logic.
        - **View:** Similar to MVC, but data binding is heavily used.
        - **ViewModel:** Acts as an abstraction of the View, exposing data and commands that the View can bind to.
        - Uses data binding to connect the View and ViewModel.
        - Improves testability and maintainability.
    - **MVC:**
        - Controller handles direct manipulation of the model and view.
        - Less data binding.
        - Typically used in web applications.
    - MVVM is commonly used in WPF, UWP, and Xamarin/MAUI.

- **What is the difference between Interface and Abstract.**
    - **Interface:**
        - Defines a contract that classes must implement.
        - Cannot contain implementation details (except default interface methods in C# 8.0+).
        - All members are implicitly public.
        - A class can implement multiple interfaces.
    - **Abstract Class:**
        - Can contain implementation details.
        - Can have abstract and non-abstract members.
        - Can have access modifiers (public, protected, private).
        - A class can inherit from only one abstract class.
        - Used for providing a base class with common functionality.

- **Can we include class inside a class (inner class).**
    - Yes, it's called a nested class or inner class.
    - Used to group related classes together.
    - Can have access modifiers.
    - Can access members of the outer class.
    - Example:

    ```csharp
    public class OuterClass
    {
        public class InnerClass
        {
            public void InnerMethod() { }
        }
    }
    ```

- **Is it possible to nest class inside an interface.**
    - Yes, interfaces can contain nested classes, structs, enums, and other interfaces.
    - Nested classes in interfaces are implicitly public and static.
    - Example:

    ```csharp
    public interface IMyInterface
    {
        public class NestedClass
        {
            public void NestedMethod() { }
        }
    }
    ```

- **What is sealed in C#.**
    - A sealed class cannot be inherited.
    - A sealed method cannot be overridden.
    - Used to prevent further modification of a class or method.
    - Improves performance by preventing virtual method calls.

- **What is difference between LinkedList and ArrayList. Which is efficient?**
    - **LinkedList:**
        - Stores elements in a doubly-linked list.
        - Elements are not stored in contiguous memory locations.
        - Efficient for insertions and deletions in the middle of the list.
        - Less efficient for random access.
    - **ArrayList (List<T>):**
        - Stores elements in a dynamically resizable array.
        - Elements are stored in contiguous memory locations.
        - Efficient for random access.
        - Less efficient for insertions and deletions in the middle of the list.
    - **Efficiency:**
        - `LinkedList` is efficient for insertion/deletion.
        - `ArrayList` (`List<T>`) is efficient for random access.

- **How do you iterate in a linked list.**
    - Using a `foreach` loop:

    ```csharp
    LinkedList<int> linkedList = new LinkedList<int>();
    foreach (int item in linkedList)
    {
        Console.WriteLine(item);
    }
    ```
    - Using a `LinkedListNode<T>` and traversing:

    ```csharp
    LinkedListNode<int> node = linkedList.First;
    while (node != null)
    {
        Console.WriteLine(node.Value);
        node = node.Next;
    }
    ```

- **What is HashSet.**
    - A collection that contains unique elements.
    - Implemented as a hash table.
    - Provides fast lookup, insertion, and deletion operations.
    - Elements are not stored in any particular order.

- **When not to use HashSet.**
    - When you need to maintain the order of elements.
    - When you need to store duplicate elements.
    - When you need to access elements by index.

- **What is exception handling.**
    - A mechanism for handling runtime errors or exceptions.
    - Uses `try`, `catch`, and `finally` blocks.
    - `try` block contains code that might throw an exception.
    - `catch` block handles specific exceptions.
    - `finally` block contains code that is always executed, regardless of whether an exception is thrown.
    - Improves application robustness and reliability.
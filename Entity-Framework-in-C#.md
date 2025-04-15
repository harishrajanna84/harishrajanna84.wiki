
# Entity Framework in C#

## What?

Entity Framework (EF) is an **Object-Relational Mapper (ORM)** for .NET applications. It simplifies database interactions by allowing developers to work with data using **C# objects** instead of SQL queries. EF enables **automatic database management** like CRUD (Create, Read, Update, Delete) operations.

## Why?

- **Reduces boilerplate code** – No need to write SQL queries manually.
- **Improves maintainability** – Code is easier to understand and modify.
- **Supports multiple databases** – Works with SQL Server, MySQL, PostgreSQL, etc.
- **Enables code-first approach** – Define database schema via C# classes instead of SQL scripts.
- **Handles relationships** – Manages primary keys, foreign keys, and navigation properties seamlessly.

## How?

### 1. Install Entity Framework

For .NET Framework projects, install the Entity Framework package:

```powershell
Install-Package EntityFramework
```

### 2. Create a Model Class
Define an entity that represents a database table:

```csharp
public class Student
{
    public int Id { get; set; }
    public string Name { get; set; }
}
```

### 3. Create a DbContext Class
The DbContext class acts as a bridge between the C# application and the database.
```csharp
public class AppDbContext : DbContext
{
    public DbSet<Product> Products { get; set; }
}
```

### 4. Perform Database Operations
```csharp
using (var context = new AppDbContext())
{
    var product = new Product { Name = "Laptop", Price = 999.99M };
    context.Products.Add(product);
    context.SaveChanges();
}
```

# Entity Framework Core in C#
## What?
Entity Framework Core (EF Core) is a lightweight, cross-platform, and modern version of Entity Framework. It is open-source and supports both .NET Core and .NET applications.

## Why?
* Cross-platform support – Works on Windows, Linux, and macOS.

* Better performance – More efficient and lightweight than EF6.

* Modular architecture – Uses NuGet packages for features you need.

* More database providers – Supports SQL Server, SQLite, PostgreSQL, MySQL, etc.

## How?
### 1. Install EF Core
For a .NET Core or .NET project, install the necessary packages:

```powershell
dotnet add package Microsoft.EntityFrameworkCore
dotnet add package Microsoft.EntityFrameworkCore.SqlServer
dotnet add package Microsoft.EntityFrameworkCore.Tools
```

## 2. Define Entity Model

```csharp
public class Employee
{
    public int Id { get; set; }
    public string Name { get; set; }
    public string Position { get; set; }
}
```

## 3. Create DbContext

```csharp
public class AppDbContext : DbContext
{
    public DbSet<Employee> Employees { get; set; }
    protected override void OnConfiguring(DbContextOptionsBuilder optionsBuilder)
    {
       optionsBuilder.UseSqlServer("Your_Connection_String");
    }
}
```

## 4. Apply Migrations and Create Database

```powershell
dotnet ef migrations add InitialCreate
dotnet ef database update
```

## 5. Perform Database Operations

```csharp
using (var context = new AppDbContext())
{
var employee = new Employee { Name = "John Doe", Position = "Manager" };
context.Employees.Add(employee);
context.SaveChanges();
}
```

# Key Differences: EF vs EF Core
| Feature                        | Entity Framework (EF)               | Entity Framework Core (EF Core)             |
|-------------------------------|-------------------------------------|---------------------------------------------|
| Platform Support              | .NET Framework only                 | .NET Core, .NET 5+, and .NET Framework      |
| Cross-Platform                | ❌ Not supported                     | ✅ Supported                                 |
| Performance                   | Moderate                            | Improved performance                        |
| Modularity                    | Monolithic                          | Lightweight and extensible                  |
| LINQ Support                  | Basic                               | Advanced and more optimized                 |
| Database Providers            | Limited (mainly SQL Server)         | Extensive (SQL Server, MySQL, PostgreSQL, etc.) |
| Migration Support             | Available                           | Available with enhancements                 |
| Mapping Features              | Mature and stable                   | Evolving with frequent updates              |
| Change Tracking               | Supported                           | More efficient                              |
| Lazy Loading                  | Built-in                            | Supported (requires package + config)       |
| Owned Entity Types            | ❌ Not available                     | ✅ Supported                                 |
| Cosmos DB Support             | ❌ Not available                     | ✅ Supported                                 |
| Open Source                   | ❌ Partially                         | ✅ Fully open source                         |

EF Core is recommended for new applications, while EF6 is used in older projects that still run on the .NET Framework.
